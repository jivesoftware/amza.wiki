## Amza’s architecture

At its core, Amza is a collection of total-ordered, distributed, replicated logs. Replication of a log is achieved using the [epidemic (gossip) protocol](https://en.wikipedia.org/wiki/Gossip_protocol). Each log has an intrinsic [elected leader](https://github.com/jivesoftware/aquarium) which can be leveraged or ignored depending on the use case or desired data consistency. One of several different implementations of an in-memory or persistent index can be overlaid on top of each log to enable required use cases.

#### Clusters and members

An Amza cluster consists of one or more logical members (or nodes), each with a unique identifier. A member is an instance of the Amza process running on a physical host. In general, we recommend running a single member per host, but this is not a strict requirement. Each member additionally has a host:port attribute for addressing by other members of the cluster. Discovery of members and their host:port addresses (as well as host:port changes) is a configurable mechanism but is most readily achieved through use of a [Routing-bird](https://github.com/jivesoftware/routing-bird) implementation such as that offered by [Upena](https://github.com/jivesoftware/upena).

Additionally, each member can specify __datacenter__ and __rack__ attributes to provide insight into the location of the host’s physical hardware. The combination of datacenter and rack identifiers is commonly referred to as a __zone__. These identifiers are used to ensure high availability in the event of power, switch, or other zone failures.

#### Partitions and rings

All data in Amza is logically __partitioned__ and assigned to a named __ring__. The size of the ring (usually 3) denotes the replication factor of its partitions. When using datacenter and rack attributes, replicas of a partition have guaranteed distribution across physical zones.

A partition is created with client-prescribed properties such as durability, consistency, index type, and compression. These properties can be modified at any time, but may require a __compaction__ to take effect (see below).

![Partitions and Rings](https://github.com/jivesoftware/amza/wiki/images/partitions-and-rings.png)

#### System partitions

All information used to comprise a cluster is stored in a series of __system partitions__. These partitions are first-class partitions that belong to a maximal __system ring__, of which all nodes are a member. They are backed by in-memory indexes (concurrent skip lists), but unlike data partitions they do not make use of the Delta WAL (see below).

The following is a comprehensive list of system partitions and their utility:

 * Node_index: Describes instances and their host:port attributes.
 * Ring_index: Describes rings and their members.
 * Region_index: Describes data partitions and whether they are disabled or deleted.
 * Region_properties: Describes the properties for each data partition.
 * Highwater_mark_index: Describes replication status. Non-replicated (local state).
 * Partition_version_index: Describes the logical version and stripe version of each partition for each replica member.
 * Aquarium_state_index: Describes the leadership state of partition members. Ephemeral (non-persistent).
 * Aquarium_liveliness_index: Describes the liveliness (interconnectivity and heartbeats) of nodes with respect to one another. Ephemeral (non-persistent).

## ## Replication

Each partition is replicated using the epidemic (gossip) protocol among its ring members. The “factor” of gossip is generally dependent on the size of the ring, and is minimally the number of nodes required to achieve the configured write consistency. This number is generally referred to as the __take-from-factor__.

Replication is achieved via three steps:

1. Long poll for changes.
1. Take the changes.
1. Acknowledge the changes. 

Each node maintains an active connection to any neighboring nodes with which it shares one or more common rings. When a node receives new data, it immediately notifies a subset of its neighbors (based on take-from-factor) over the active connection, indicating the partition and highest available __transaction ID__. It continues to notify these neighbors at intervals until they ACK the change. If the change is not ACKed (unresponsive neighbors) enough times to achieve consistency within a configured timeout, the epidemic escalates to additional neighbors until consistency can be achieved. The epidemic diminishes to its normal state as designated neighbors once again become responsive.

The diagram below depicts a three-node ring with a take-from-factor of 1 in normal and escalated epidemic modes.

![Replication](https://github.com/jivesoftware/amza/wiki/images/replication.png)

To take changes from a neighbor, a node requests all changes as of the last transaction ID observed from that neighbor. The “taken” node effectively replays its WAL to the taker from the requested transaction ID.

Because transaction IDs are internally sequenced, they are informative only of the node from which they were taken. As an optimization, any time a node takes changes from a neighbor, it writes a __highwater mark__ for that neighbor describing the highest taken transaction ID onto its own WAL for that partition. These highwater marks are then delivered alongside normal changes, hinting to downstream takers that they have effectively taken changes from an upstream node to the given transaction ID. This behavior allows nodes to inherit highwaters very near to those of their immediate neighbors, avoiding excessive replays in the event of epidemic escalation.

When persisting taken changes, a node operates with the same behavior as a normal write, save one important difference: the version of the original payload is preserved (see “Writing to a partition” below). Once applied, the change then continues to propagate to downstream neighbors. Any taken changes that are outdated (or same-dated) are ignored, ending the cycle of propagation.

#### Durability

Each partition is configured with one of the following durability guarantees:

 * fsync_always: Every transaction requires an fsync before a success code is returned to the client.
 * fsync_async: A success code is returned to the client without an fsync, but a background fsync is requested. A background thread performs the fsync on a configured interval (default 1 second).
 * fsync_never: A success code is returned to the client without an fsync, and no fsync is requested.
 * ephemeral: Behaves the same as fsync_never, but additionally qualifies that data need not survive a restart of the instance (e.g. non-persistent caches).

Note: All transactions are appended to a shared log (known as the __Delta WAL__). If a transaction is written for “Partition A” at __fsync_async__, but a subsequent transaction is written for “Partition B” to the shared log at __fsync_always__ before the background thread has run, then the background fsync request is deemed satisfied and no additional fsync is performed.

#### Consistency

In general, consistency is achieved by routing a write to a node, which then blocks until the change is taken and acknowledged by enough additional nodes.

Configured consistency is treated as a minimal requirement to ensure consistent repairs (e.g. in the event of node loss and recovery). Reads and writes can always be performed at stronger compatible consistency levels, as outlined below.

The following consistency levels are supported:

 * Leader
 *  * Client routing
 *  *  * Writes are routed to the elected node. No synchronous replication is performed.
 *  *  * Reads are routed to the elected node.
 *  * Leader election can only be achieved by taking fully from the most recent leader.
 *  * Compatibility
 *  *  * Writes: leader, leader_plus_one, leader_quorum, leader_all, write_all_read_one
 *  *  * Reads: leader, write_one_read_all
 * Leader_plus_one
 *  * Client routing
 *  *  * Writes are routed to the elected node. Each write is synchronously replicated to at least one other node.
 *  *  * Reads are routed to the elected node. If the elected node is unavailable then reads are routed to all other nodes and merged by the client.
 *  * Leader election is achieved by taking fully either from the most recent leader or from all other nodes.
 *  * Compatibility
 *  *  * Writes: leader_plus_one, leader_quorum, leader_all, write_all_read_one
 *  *  * Reads: leader, leader_plus_one, write_one_read_all
 * Leader_quorum
 *  * Client routing
 *  *  * Writes are routed to the elected node. Each write is synchronously replicated to enough additional nodes to constitute a quorum.
 *  *  * Reads are routed to the elected node. If the elected node is unavailable then reads are routed to a quorum of available nodes and merged by the client.
 *  * Leader election is achieved by taking fully either from the most recent leader or from enough nodes to constitute a quorum.
 *  * Compatibility
 *  *  * Writes: leader_quorum, leader_all, write_all_read_one
 *  *  * Reads: leader, leader_quorum, quorum, write_one_read_all
 * Leader_all
 *  * Client routing
 *  *  * Writes are routed to the elected node. Each write is synchronously replicated to all other nodes.
 *  *  * Reads are routed to the elected node. If the elected node is unavailable then reads are routed to any available node.
 *  * Leader election is unrestricted.
 *  * Compatibility
 *  *  * Writes: leader_all, write_all_read_one
 *  *  * Reads: (any)
 * Quorum
 *  * Client routing
 *  *  * Writes are routed to any available node. Each write is synchronously replicated to enough additional nodes to constitute a quorum.
 *  *  * Reads are routed to a quorum of available nodes and merged by the client.
 *  * Compatibility
 *  *  * Writes: leader_quorum, leader_all, quorum, write_all_read_one
 *  *  * Reads: quorum, write_one_read_all
 * Write_all_read_one
 *  * Client routing
 *  *  * Writes are routed any available node. Each write is synchronously replicated to all other nodes.
 *  *  * Reads are routed to any available node.
 *  * Compatibility
 *  *  * Writes: leader_all, write_all_read_one
 *  *  * Reads: (any)
 * Write_one_read_all
 *  * Client routing
 *  *  * Writes are routed to any available node. No synchronous replication is performed.
 *  *  * Reads are routed to all nodes and merged by the client.
 *  * Compatibility
 *  *  * Writes: (any)
 *  *  * Reads: write_one_read_all
 * None
 *  * Client routing
 *  *  * Writes are routed to any available node. No synchronous replication is performed.
 *  *  * Reads are routed to any available node.
 *  * Compatibility
 *  *  * Writes: (any)
 *  *  * Reads: (any)

Attempts to write to or read from a partition with an incompatible (weaker) consistency are turned away by the service. While neither safe nor encouraged, reads are explicitly permitted at consistency “none” should a client deliberately wish to ignore consistency requirements at read time.

