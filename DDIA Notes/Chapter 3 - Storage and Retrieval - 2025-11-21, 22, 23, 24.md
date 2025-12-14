Indexes improve performance of reads but slow down writes because every new entry has to update the index. 

2 Popular structures
1. Log structured
2. B trees

Log structured
Data stored as a log. Simply like appending to a text file. But since this is not very effective in terms of reading indexing is introduced.
1. Hash indexes - Maintain hashmap for each key. Hashmap contains the bit offset for the particular keys location. But the since the hashmap is stored in the RAM there is a memory limitation.
2. SSTables (Sorted String Tables) - We keep the keys sorted as strings in the memory. And update the values rather an appending. This table is called as a memtable. This is self balancing structure like a red black tree. When the memory is not becoming sufficient we write this to the disk. This is called as a SSTable. Old SSTables are merged together like in merge sort and a compacted segment is created in the disk with latest values which is done via a background process. Then old SSTables can be deleted. Issue is if the server crash before writing to the disk the data in the memtable is lost. To avoid this we can use a simple log appending records method (write-ahead log - WAL). Though this is not efficient it is not a problem since this is only used to create the memtable if the server crash. Writes go to memtable → memtable flushes to SSTable when full → background compaction merges old SSTables → WAL provides crash recovery.
3. LSM Trees (Log Structured Merge) - This is highly efficient in writing since it is happening in the memory. Reads might be slow since it has to check memtable first then SSTables from new to old until the value is found. Using a structure of SSTables like mentioned above is what LSM Trees does.

B-Trees
B trees are the more popular approach for creating indexes. This is a tree of pages. Each page can be identified with an address in the disk and contains references to other pages with specific boundaries.
![[Pasted image 20251122224323.png]]

Each page is usually 4KB or sometimes larger. And each page contains hundreds of references to child pages. This number of references in a page is called as branching factor. When reading, the tree is traversed within the correct boundaries and the leaf node is obtained. When a new record is being added to the tree, again tree is traversed and is added to the correct place. If the page is full the leaf page is broken into 2 pages and the parent page is updated with the new references. When inserting a value, the whole page is re-written to the same location. And writing the whole page can be risky, because if the server crash then data will be corrupted. Especially in cases where a page is split into 2 and parent page is being updated. Therefore in order to avoid this B-tree uses a Write Ahead Log (WAL), which is a log with each operation append to the end of the log. This is used to bring the tree back to a stable state after a crash.

B-Trees vs LSM Trees

B trees usually has to write to the disk at least twice, once to the WAL then writing the page. One write resulting in multiple writes to the disk is called as write amplification. And SSDs can only write limited number of times before wearing out. This can be an issue with B trees. Where as LSM Trees are causing less write amplification.

B trees usually leaves some space in the pages and can be written in anywhere in the disk. Therefore B trees sometimes results in taking more space in the disk than LSM Trees since LSM Trees are removing old fragments after compaction and due to fragmentation.

Since LSM Trees has multiple write operations such as writing memtable to the disk and compaction operations sometimes a read request has to wait until an ongoing compaction is finished since resources are limited. Though this is not a common scenario this can happen in the higher percentiles.

Furthermore if compaction rate is not configured properly in a high write throughput scenario then more and more segments will grow in the db until running out of disk space.

At the end of the day there is no good for all solution. The correct structure for each case should be verified empirically.

Other indexes (secondary indexing)
Main issue is that the keys are not unique in a secondary index. 2 ways to handle this.
1. Make it a list or rows (ex: USA -> [1, 3, 7])
2. Append the row id and make it unique (ex: (USA,1), (USA, 3), (USA, 7))

When value is stored in an index, this is done in either of 2 ways.
1. Save the actual row in the index
2. Save a reference to the row in the index
In the case where a reference is saved, where the actual data is saved is called as a heap file. Heap file saves data in no particular order. This is useful when there are multiple secondary indexes to avoid duplication. When a value is updating if the new value is not larger than the existing value it can be saved in the same location. If not it needs to be moved into a new location and all indexes needs to be updated with the new location or a redirect pointer needs to be placed in the old location. 
For some read heavy scenarios this hop to heap file can be expensive. Therefore sometimes they save the value in the index itself. This is called as a clustered index. In MySQL creates primary index as a clustered index. Using a mix is called as a covering index or a index with included columns where some columns are saved with the index allowing some queries to be answered from the index itself. In here, duplication needs to managed, additional storage and write overhead needs to be managed.

Multi column indexes - Most common implementation is called a concatenated list where the key is implemented by concatenating several column values. Index definition specify in which order the columns are concatenated.

Fuzzy indexes - They allow to do text searches with a certain edit distance. Lucene is such a database. Edit distance 1 means one letter is misplaced, added or removed. This is also using a SSTable like structure for the term dictionary.

Saving in disk compared to saving in memory had 2 main advantages. Durability of the disk and cost per gigabyte. With RAM becoming cheaper this argument has eroded. But still RAM based DBs such as memcache, Redis cannot guarantee durability. Redis offers weak durability with asynchronous disk writes. But RAM based dbs offer much better performance since it doesn't have to manage the overhead of keeping data in a structure which is easy disk reads and writes. In memory data structures perform much faster.

Transaction processing - This doesn't need to have ACID properties. It just means allowing a client to make reads and writes unlike in batch processing which runs periodically

Usual access pattern of a database is read, write or update few records using a key. This is called as online transaction processing (OLTP). When it comes data analytics this pattern is different. Usually it scans over a large data set and return an aggregation from those data. This pattern is called as online analytics processing (OLAP)

OLTP vs OLAP
- Main read pattern for OLTP is small number of records per query fetched by a key. For OLAP this is an aggregation of a large dataset
- Write pattern for OLTP is random access low latency writes based on user inputs. For OLAP this is either bulk imports, ETL pipelines or event streams
- State of data for OLTP is latest state of the data. For OLAP this is the history of events that happened

Usually OLTP databases are not used for analytics because they need to work with low latency to serve client requests. Therefore data warehouses are created with all OLTP data which are loaded into a separate database. A data warehouse is a read only copy of all the OLTP data and the process of loading those data is called as Extract-Transform-Load (ETL). When loading these data to a data warehouse the data models used in OLTP databases are not really suitable for OLAP databases. Therefore they are using data models such as start and snowflake.

Star model - This contains a fact table which might contain hundreds of rows and each record represents an event which happened at some point. Ex: A sale of a product. The fact table will contain attributes such as price for easier calculation of profit margins. And also it will have foreign keys to other dimension tables such as product, date, promotion, etc. Each of these tables will contain the full amount of data about each product and etc. With the fact table in the middle and dimension tables around it, it is called as the start model. Snowflake is an extension of star model, it has sub dimensions as well. Snowflake model is more normalised than start model.

Column oriented storage - In OLTP databases each row is stored closer to each other with data right next to each other. Therefore when joining using a foreign key the row/document is loaded into the memory, perform the join and returns the data. But analytics databases each row contains 100s of data and each table have millions of rows which doesn't perform well with the same storage model. Therefore instead it is using a column oriented storage model. Which means each column is stored together, because when querying, analytics queries often query few number of columns only. But in this model we need to ensure that same row order is maintained in each column file. 

To further enhance column oriented storage they can be compressed using bit maps.