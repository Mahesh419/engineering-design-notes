Partitioning (Sharding)
Replication alone is not enough for very large datasets or high query throughput. Partitioning breaks data into smaller pieces so each record belongs to exactly one partition. Different systems use different names (shard, region, tablet, vnode, vBucket), but the idea is the same.

Main use is scalability: data spreads across many disks and query load across many processors. Each partition acts like a small independent database. Works for both OLTP and analytical systems.

Partitioning and replication can be combined. Each partition can have a leader and followers across nodes. A node can lead some partitions and follow others. Partitioning choices are mostly independent of replication choices.

Goal of Partitioning
Spread data and load evenly. If distribution is uneven, we get skew. A partition with too much load is called a hot spot.

Simplest method (random assignment) distributes evenly but requires querying all nodes to find data. Better partitioning needed.

Partitioning by Key Range
Assigns continuous key ranges to partitions (like a paper encyclopedia). If partition boundaries are known, the correct node is easy to find.

Data distribution is rarely uniform, so boundaries must adapt to the data. Can be manual or automatic. Used in Bigtable, HBase, RethinkDB, old MongoDB versions.

Keys can be stored in sorted order within each partition. Good for range scans (e.g., fetching sensor readings over a time interval). Multi-column concatenated indexes also work well.

Downside: if keys follow a pattern (like timestamps), all writes hit the “current” range and create a hot spot. Fix is to change key structure, e.g., prefix timestamp with sensor name so writes are spread across sensors. Range queries then need a separate scan per sensor.

Partitioning by Hash of Key
Hashing the key spreads data evenly and avoids many hot spots. A good hash function makes similar keys distribute randomly. Common functions: MD5, FNV, etc. (language default hashes not suitable because they vary between processes).

Each partition gets a range of hash values, and keys go to the partition matching their hash range. Can use evenly spaced or pseudorandom boundaries (consistent hashing). However, consistent hashing is rarely used correctly in databases; better to think of this as simple hash partitioning.

Downside: hash partitioning loses key order. Range scans become impossible because adjacent keys are spread across partitions. Systems like MongoDB (hash mode), Riak, Voldemort, Couchbase cannot do primary-key range scans. Cassandra uses a hybrid: only the first part of a compound key is hashed, others form a sorted index within the partition.

This allows patterns like (user_id, timestamp) so all updates of a user stay in one partition ordered by time.

Skewed Workloads and Hot Spots
Hashing reduces but cannot eliminate hot spots. If all reads/writes target a single key (e.g., celebrity with millions of followers), all requests still go to one partition.

Applications must handle such extreme skew. Common fix: add a random number suffix/prefix to the hot key so writes spread across many keys. Example: append two-digit random number to split load across 100 keys.

Downside: reads must merge all the split keys and extra bookkeeping is required to know which keys are split. Only useful for extremely hot keys.

Future systems may handle skew automatically, but currently applications must design for it.

Partitioning and Secondary Indexes

• Primary-key based partitioning is simple  
  – The DB uses the primary key to decide which partition holds the record  
  – Reads/writes always go to that one specific partition  
  – Works perfectly if you only access data by primary key  

• Secondary indexes complicate partitioning  
  – A secondary index lets you search by non-primary fields (color, userId, make, etc.)  
  – These fields don’t map cleanly to the partition key  
  – Example: “find all red cars” → red cars may be spread across partitions  
  – This makes index partitioning harder  


Two Approaches to Partitioning Secondary Indexes  
1) Document-partitioned index (local index)  
2) Term-partitioned index (global index)


Document-Partitioned (Local) Indexes

• Partitioning is done by document ID  
  – Example: IDs 0–499 go to partition 0, 500–999 to partition 1, etc.

• Each partition maintains its own secondary index  
  – Example: partition 0 keeps its own list of red cars; partition 1 keeps its own list  
  – No coordination with other partitions for index updates

• Writes are simple  
  – When a document changes, only its own partition’s index needs updating  
  – Add/update/delete affects only one partition  
  – This makes writes cheap and scalable  

• Reads require scatter/gather  
  – Data matching a query (e.g., color:red) may exist in every partition  
  – Client must query all partitions → gather results → merge  
  – More partitions → higher chance of slow nodes → tail latency amplification  

• Common usage  
  – MongoDB, Cassandra, Elasticsearch, SolrCloud, Riak, VoltDB  
  – Works well but can be expensive for read-heavy workloads  
  – Hard when queries must combine multiple secondary indexes (e.g., color + make)


Term-Partitioned (Global) Indexes

• Index is global and covers all partitions’ data together  
• The index itself is partitioned based on the search term  
  – Example: terms a–r in partition 0, s–z in partition 1  
  – So color:red always goes to one specific index partition

• Reads are efficient  
  – Query directly the partition that stores the term  
  – No scatter/gather  
  – Great for fast search workloads

• Writes are more complex  
  – Updating a single document may need writes to multiple index partitions  
    (e.g., color:red is in one partition; make:honda is in another)  
  – Would require distributed transactions to keep indexes perfectly up to date  
  – Most systems instead do asynchronous index updates  
    → small delay before the index reflects the new data

• Practical behavior  
  – DynamoDB: global secondary indexes updated within “fraction of a second”  
  – But delays increase under network failures or system faults  

• Used in  
  – DynamoDB GSI, Riak Search, Oracle global indexes  

Rebalancing Partitions

• Needed when  
  – Data grows  
  – Load increases  
  – Nodes are added/removed  
  – A node fails and others must take over

• Goals of rebalancing  
  – Fair load distribution  
  – System keeps serving reads/writes during rebalance  
  – Minimal data movement (expensive to move data across nodes)  

Why Hash mod N Is a Bad Partitioning Strategy

• If partition = hash(key) mod N  
  – When N changes (node added/removed), almost every key gets a new partition  
  – Causes massive reshuffling of data  
  – Not practical for scaling  
  – Makes rebalancing extremely expensive  
  
Fixed Number of Partitions
• Create many more partitions than nodes upfront  
  – Example: 10 nodes but 1000 partitions  
  – Each node gets ~100 partitions
• Adding a node  
  – New node “steals” some partitions from each existing node  
  – Only entire partitions move; boundaries remain the same
• Benefits  
  – Decouples keys from nodes  
  – Limited data movement  
  – Nodes can be reloaded without touching partition key logic  
  – Easy to handle uneven hardware (give more partitions to stronger nodes)
• Drawbacks  
  – Number of partitions fixed forever  
  – Hard to pick the right number early  
  – Very large partitions slow down recovery; too many partitions increase overhead  
  – Partition size grows with dataset size  
• Used by  
  – Riak, ElasticSearch, Couchbase, Voldemort  

Dynamic Partitioning (Split/Merge)
• Used mainly in key-range partitioning systems  
• When a partition grows too large → split into two partitions  
• When partitions shrink too much → merge  
• Benefits  
  – Number of partitions grows with data size  
   → small DB = few partitions  
   → large DB = many partitions  
  – Keeps each partition within manageable size limits  
  – Balances load better over time
• Issue: empty DB starts with one partition  
  – All writes hit a single node until the first split happens  
  – Others stay idle  
  – Mitigation: pre-splitting (requires knowing expected key ranges)
• Used in  
  – HBase, MongoDB (both range and hash)  

Partitioning Proportional to Number of Nodes (Cassandra Model)
• Cassandra/Ketama approach: fixed number of partitions per node (e.g., 256)  
• Adding a node  
  – The node randomly picks some existing partitions to split  
  – Takes half of each selected partition  
  – After redistribution, load becomes even  
• Hash-based partitioning required  
• Keeps partition sizes more stable as cluster grows  
• Based on consistent hashing principles  

Automatic vs Manual Rebalancing
• Automatic  
  – System moves partitions when it thinks load is imbalanced  
  – Less work for administrators  
  – Risky: may start rebalancing at very bad times  
  – Combined with automatic failure detection → may cause cascading failures  
    (slow node → mistaken as dead → triggers rebalance → adds even more load)
• Manual or semi-manual  
  – System suggests changes but admin approves  
  – More predictable and safer  
  – Used by Couchbase, Riak, Voldemort  

 Request Routing
- After partitioning data across multiple nodes, clients must know which node owns the partition for a given key. Since partitions are rebalanced over time, this mapping is constantly changing and needs to be tracked.

- This routing problem is part of **service discovery**, common in any distributed, highly available system. Many companies have custom or open-source solutions for this.

- Three main approaches to routing:
  - Clients can send requests to **any node** (often through a load balancer). If that node owns the partition, it handles the request; if not, it forwards the request to the correct node and returns the result.
  - A dedicated **routing tier** receives all client requests, determines the correct node using partition metadata, and forwards requests accordingly. It only routes—does not process data.
  - **Clients become partition-aware** and directly connect to the correct node without intermediaries.

- The main difficulty: the routing component (client, node, or routing tier) must always know the **current assignment of partitions to nodes**. If not kept in sync, requests may be routed incorrectly.

- Keeping this cluster metadata consistent is hard because it requires **distributed consensus**, which is complex to implement correctly.

- Many distributed systems use **ZooKeeper** for coordination:
  - Nodes register themselves in ZooKeeper.
  - ZooKeeper stores the authoritative partition→node mapping.
  - Routing tiers or clients subscribe to updates.
  - ZooKeeper notifies subscribers when nodes join/leave or partitions move.

- Examples using ZooKeeper:
  - LinkedIn Espresso (via Helix)
  - HBase, SolrCloud, Kafka
  - MongoDB uses its own config servers + mongos routing tier instead of ZooKeeper.

- Systems without ZooKeeper:
  - Cassandra and Riak use a **gossip protocol** to share cluster state. Clients can contact any node, and that node forwards the request internally.
  - Couchbase does not automatically rebalance; it uses a routing tier called **moxi**, which updates routing info from cluster nodes.

- Even with routing tiers or random-node routing, clients still need IP addresses. Since node addresses change slower than partition assignments, **DNS** is usually enough.

Parallel Query Execution
- NoSQL systems generally support simple key-based reads and writes (plus scatter/gather queries for secondary indexes). These queries do not require complex distributed execution.

- **MPP (Massively Parallel Processing)** relational databases support much more complex queries: joins, groupings, filters, aggregations, etc.

- The MPP query optimizer breaks a large query into many execution stages, distributes these stages across multiple nodes, and runs them **in parallel**.

- This design is very effective for analytical workloads that involve scanning large portions of data.

- Parallel query execution is a specialized, commercially important field. More techniques are discussed in Chapter 10, with additional detailed references provided in the book.
