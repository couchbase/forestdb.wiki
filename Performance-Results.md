## Introduction

We first evaluate the performance of ForestDB on a physical server with respect to initial loading time, read and write throughput, write amplification, and so forth, and compare them with LevelDB version 1.15, and RocksDB version 3.1. For fair comparisons, we have implemented a benchmark program generating Couchbase Server’s storage APIs, and API-wrapping layers for each DB are used to convert the operations into their own operations. Note that the results shown in this page are the first round of our benchmark tests, and we will share more results in various use cases later when they become available.

As another evaluation, we compare the performance of ForestDB with SQLite on a mobile device. As SQLite is a relational database library, we create a single table on SQLite 3.7.11 for a fair comparison with a single ForestDB instance. More details are shown and discussed in the sections below.

## Server-Side Performance
### Evaluation Setup

The evaluation has been performed on a 64-bit machine running Centos 6.5 (Linux 2.6.32), equipped with Intel® Xeon® E5-2620 @ 2.00 GHz CPU (6 cores, 12 threads, 15 MB L3 cache), 32 GB RAM, and Crucial M4 512GB SSD (M4-CT512M4SSD2), where the disk is formatted using the Ext4 file system.

We initialized each database instance using 100 million documents whose key size is 32 bytes and value size is approximately 1KB. The total working set size is around 90 GB, which is about 3x larger than the RAM capacity, thus the performance is mostly bounded by disk I/O.

Each database library is configured as follows (the rest of configurations are set up using their default values):

* LevelDB
    * Snappy compression is disabled
    * Write buffer size: 256 MB (initial load), 4 MB (otherwise)
    * LRU buffer cache size: 8 GB
* RocksDB
    * Snappy compression is disabled
    * Write buffer size: 256 MB (initial load), 4 MB (otherwise)
    * Maximum number of background compaction threads: 8
    * Maximum number of background memtable flushes: 8
    * Maximum number of write buffers: 8
    * LRU buffer cache size: 8 GB
* ForestDB
    * Snappy compression is disabled
    * WAL size: 4,096 documents (corresponding to ~4 MB of write buffer size in LevelDB or RocksDB)
    * Block buffer cache size: 8 GB (Note that ForestDB’s block cache is not a high-level document cache, but just an alternative to the OS page cache. It caches data on a block (page) basis, thus differs from the cache structures in LevelDB or RocksDB.)

### Initial Load

We first evaluate the total elapsed time and the total amount of disk writes during the initialization of each database instance using 100 million documents. Documents are inserted in a random order, where each write (put) operation is performed asynchronously in all three database instances. We do not disable compaction for both ForestDB and RocksDB. In ForestDB, we turned on ‘_wal_flush_before_commit_’ option, and a commit operation is called only once at the end of the initial load.

In LevelDB and RocksDB, document insertions are sequentially logged first, and then merged into SSTables. This background merge process degrades the overall throughput and latency for a long time even though the initial load is already done. We denote the elapsed time and disk writes required for the merge process after the completion of the initial load as red bars in the graphs below. It might be arguable whether this merging overhead should be accounted in the initial load performance or not. However, a database instance should be in an ordered state with respect to its primary index key when the initial load is completed, so that it can be operational instantly to support CRUD (Create, Read, Update, Delete) operations efficiently.

The results show that ForestDB takes 106 minutes to load 100 million documents, and incurs 244 GB disk writes which is 2.7x larger than the total data size.

![Total elapsed time for the initial load](https://cloud.githubusercontent.com/assets/381108/3653908/81fa80f8-115e-11e4-85e0-8bd95c5e883e.png)

![Total amount of disk writes for the initial load](https://cloud.githubusercontent.com/assets/381108/3653910/8445c188-115e-11e4-9737-0a94bbe8634d.png)

### Read-Only Performance

We measure the read performance by varying the number of reader threads from one to eight. Each reader thread simultaneously reads documents in a random order, and we compute the total operations per second. The read performance of ForestDB is scalable with the number of reader threads, but saturated at some level because it is bounded by the disk throughput. Note that the maximum 4KB read IOPS of Crucial M4 512GB SSD is 40K. Therefore, the random read throughput cannot be greater than that maximum IOPS.

![Read-only performance](https://cloud.githubusercontent.com/assets/381108/3653911/86098a72-115e-11e4-9726-805d9e4d7f30.png)

### Write-Only Performance

In order to assess write performance, we randomly update a batch of documents using a single writer thread, varying the write batch size from 1 to 256. Every batch of updates is written into disk synchronously. For a fair comparison, we set the write buffer size of RocksDB and LevelDB to 4 MB, which almost corresponds to 4096 documents of the WAL size in ForestDB (but it is still advantageous to RocksDB because RocksDB maintains up to 8 write buffers).

The write throughput of ForestDB becomes better as the write batch size gets larger. We also measure the write amplification per document update, and ForestDB requires 7x-20x more disk writes to synchronously update a document on average. Note that the measured average write amplifications of RocksDB and LevelDB are 31x-35x and 166x-387x, respectively.

![Write-only performance](https://cloud.githubusercontent.com/assets/381108/3653912/87b461b2-115e-11e4-84e8-d2524eda727e.png)

![Write amplification](https://cloud.githubusercontent.com/assets/381108/3653913/8a54c312-115e-11e4-80b5-6eb414be7c09.png)

### Mixed Workload Performance (Fixed Ratio)

We evaluate the overall performance of each database instance using mixed workloads. The write batch size is fixed to 16 documents, and the ratio of write operations to the total operations is set to 20%. This means that both reader and writer threads would wait the others to strictly maintain the given Read/Write ratio.

We use a single writer thread, and change the number of reader threads from one to eight. All operations are occurred in a random order, where every write batch operation is performed synchronously.

![Performance with bounded mixed load](https://cloud.githubusercontent.com/assets/381108/3653915/8d0582fe-115e-11e4-8c25-114a4fa2934d.png)

### Mixed Workload Performance (Unrestricted Ratio)

Finally, we evaluate the performance under the mixed load again, but the Read/Write ratio is not restricted at this time. As in the previous evaluation, we use a single writer thread and multiple reader threads. All reader and writer threads continuously read or write documents in their maximum capacity. All operations are occurred in a random order, and each write batch operation is performed synchronously. Note that the write batch size is fixed to 256 documents in this evaluation.

![Performance with unbounded mixed load](https://cloud.githubusercontent.com/assets/381108/3653917/91c4f31a-115e-11e4-9c42-0e232fbed224.png)

## Mobile-Side Performance
### Evaluation Setup

The evaluation has been performed on the Nexus 5 device running Android KitKat 4.4.2, which has Qualcomm Snapdragon 800 MSM8974 processor (quad core, 2260 MHz, Krait 400) and 2GB RAM.

We initially loaded 1M documents into each database instance with a key size ranged from 8 to 32 bytes and a value size 256 bytes. Each database library is configured as follows (the rest of configurations are set up using their default values):

* SQLite
    * Journal mode: WAL
    * WAL size: 4096 pages
    * Cache size: 2000 pages
* ForestDB
    * Snappy compression is disabled
    * WAL size: 4096 documents
    * Block buffer cache size: 128 MB

For fair comparisons with ForestDB, a single table with two columns (key, value) is created on SQLite. Note that increasing the cache size on SQLite does not show significant differences in our tests because the OS page cache is still used for caching SQLite pages.

### Read-Only Performance

We measure the time taken for retrieving 80K records randomly among 1M records. The graphs below show the comparisons between ForestDB and SQLite with respect to different key lengths (i.e., 8 bytes, 16 bytes, 32 bytes).

![Mobile read-only performance](https://cloud.githubusercontent.com/assets/381108/3668673/bfde8062-1222-11e4-89d6-abb4d3be052c.png)

ForestDB read performance is up to 8 times faster than SQLite. Especially, SQLite takes more time if a value is also retrieved along with its key. 

### Write-Only Performance

We measure the time taken for updating 80K records randomly among 1M records by varying a batch size (minimum: 1, maximum: 20). The following graphs show the comparisons between ForestDB and SQLite:

![Mobile write-only performance with key length 8 bytes](https://cloud.githubusercontent.com/assets/381108/3668675/c261c5b0-1222-11e4-8073-c3524c4e01e6.png)

![Mobile write-only performance with key length 16 bytes](https://cloud.githubusercontent.com/assets/381108/3668677/c3f870e0-1222-11e4-9ca1-df3c43cf61e7.png)

![Mobile write-only performance with key length 32 bytes](https://cloud.githubusercontent.com/assets/381108/3668679/c56ba758-1222-11e4-927c-7c9786903f2c.png)

As shown, ForestDB shows much better (up to 2.3 times faster) write performance than SQLite as the batch size gets larger. When the batch size is very small (e.g., one in this case), ForestDB performs worse because it incurs more write amplification than SQLite due to its append-only storage model.

### Mixed Workload Performance

For a mixed workload, two separate threads are used to read and update 80K records randomly among 1M records, respectively. We measure the time taken for completing these two threads. The graphs below show the comparisons between ForestDB and SQLite.

![Mobile mixed workload performance](https://cloud.githubusercontent.com/assets/381108/3668680/c7f82f50-1222-11e4-93e0-38e843bc10c0.png)

ForestDB shows much faster performance (up to 7 times) than SQLite in all mixed workload tests performed.