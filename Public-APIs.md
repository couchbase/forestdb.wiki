Public APIs
===========
The examples of ForestDB APIs described in this page are based on C language. The basic indexing unit of ForestDB is a ***document*** that consists of key, metadata, and body, where each of which is an arbitrary length of byte stream. Documents are internally stored in a lexicographically sorted order of key by default.


Creating & Opening A Database
-----------------------------
Each ForestDB instance has a unique name, that is used as a prefix of path-names for corresponding DB files. The following example shows how to create and open a DB instance. Note that the default configuration creates a new DB file if it does not exist.

```C
#include <assert.h>
#include "libforestdb/forestdb.h"

fdb_handle *db;
fdb_status status;
fdb_config config;

config = fdb_get_default_config();
status = fdb_open(&db, "/tmp/db_filename", &config);
assert(status == FDB_RESULT_SUCCESS);
...

```

Almost all ForestDB API calls return their results as `fdb_status` type. The return value will be `FDB_RESULT_SUCCESS` if the call succeeded. Otherwise, the value has an error number defined in [fdb_errors.h][fdb_errors]


Closing A Database
------------------
If you want to close a DB handle, call `fdb_close` as follows:

```C
fdb_handle *db;
fdb_status status;
...

status = fdb_close(db);
assert(status == FDB_RESULT_SUCCESS);
```

Note that the global resources such as block cache and file management data still reside in memory for fast restart, even after closing the DB handle. If you want to completely terminate ForestDB library, call `fdb_shutdown` API as follows:

```C
fdb_status status;
...

status = fdb_shutdown();
assert(status == FDB_RESULT_SUCCESS);
```


Creating A Document
-------------------
As we aforementioned, ForestDB performs indexing on a per-document basis. To create a document, you can use `fdb_doc_create` API call.

```C
...
fdb_doc *doc;
fdb_status status;

status = fdb_doc_create(&doc, "foo", 4, "00", 3, "bar", 4);
assert(status == FDB_RESULT_SUCCESS);
...
```

Note that each field can be empty:

```C
fdb_doc *doc1, *doc2, *doc3;
fdb_status status;

status = fdb_doc_create(&doc1, "foo", 4, NULL, 0, NULL, 0);
status = fdb_doc_create(&doc2, NULL, 0, NULL, 0, NULL, 0);
status = fdb_doc_create(&doc3, "bar", 4, NULL, 0, "baz", 4);
```

Changing A Document's Contents
-------------------------------
If you want to change the metadata or body of a document, call `fdb_doc_update` API:
```C
...
fdb_doc *doc;
fdb_status status;

status = fdb_doc_create(&doc, "foo", 4, "00", 3, "bar", 4);
assert(status == FDB_RESULT_SUCCESS);
status = fdb_doc_update(&doc, "11", 3, "baz", 4);
assert(status == FDB_RESULT_SUCCESS);
...
```
This example modifies the metadata and body of the document `doc` from `00` and `bar` to `11` and `baz`, respectively.


Destroying A Document
---------------------
To free a document, just call `fdb_doc_free`:
```C
fdb_doc *doc;
fdb_status status;
...

status = fdb_doc_free(doc);
assert(status == FDB_RESULT_SUCCESS);
```


Inserting A Document Into A Database
------------------------------------
The following example shows how to insert a document into a DB instance:
```C
fdb_handle *db;
fdb_doc *doc;
fdb_status status;
...

status = fdb_doc_create(&doc, "foo", 4, "00", 3, "bar", 4);
status = fdb_set(db, doc);
status = fdb_commit(db, FDB_COMMIT_NORMAL);
status = fdb_doc_free(doc);
...
```

`fdb_set` API inserts a document into a DB instance. You have to invoke `fdb_commit` to commit the update of the DB instance. `fdb_commit` API internally calls `fsync` to synchronously write the dirty data into the disk. Without calling `fdb_commit`, the document would be lost after closing the DB handle or system failure. 

If a document that has the same key already exists, ForestDB overwrites it with new document. The document once inserted into the DB should be freed if it is not used anymore, since its contents are copied into the DB.

### Asynchronous Write
If you want to write data to disk asynchronously, ForestDB supports an option for asynchronous commit mode in `fdb_config`. The following example shows how to write a document and commit the update asynchronously. Note that `fdb_commit` should be called even though the DB instance is opened with asynchronous option.
```C
fdb_handle *db;
fdb_doc *doc;
fdb_status status;
fdb_config config;

config = fdb_get_default_config();
config.durability_opt = FDB_DRB_ASYNC;
status = fdb_open(&db, "/tmp/db_filename", &config);
...

status = fdb_doc_create(&doc, "foo", 4, "00", 3, "bar", 4);
status = fdb_set(db, doc);
status = fdb_commit(db, FDB_COMMIT_NORMAL);
status = fdb_doc_free(doc);
...
```

### Writing A Batch of Documents
To commit more than one document update at once, call `fdb_set` for each document and then invoke `fdb_commit` at the end:
```C
fdb_handle *db;
fdb_doc *doc1, *doc2, *doc3;
fdb_status status;
...

status = fdb_set(db, doc1);
status = fdb_set(db, doc2);
status = fdb_set(db, doc3);
status = fdb_commit(db, FDB_COMMIT_NORMAL);
...
```

### Bulk Load
If you want to load more than thousands of documents at once, `wal_flush_before_commit` option in `fdb_config` is useful. This option flushes WAL entries into HB+trie before `fdb_commit` API is called in order to restrict the overall memory consumption by WAL indexes. `fdb_commit` has only to be invoked once at the end of the bulk load.
```C
fdb_handle *db;
fdb_status status;
fdb_config config;

config = fdb_get_default_config();
config.wal_flush_before_commit = true;
status = fdb_open(&db, "/tmp/db_filename", &config);

... (do bulk write) ...

status = fdb_commit(db, FDB_COMMIT_NORMAL);
...
```

### Document Compression
Documents can be stored as a compressed form when they are written in the disk. ForestDB provides a compression option in `fdb_config`, that compresses and decompresses the body of documents using [Snappy][snappy] library. You can enable the option as follows:
```C
fdb_handle *db;
fdb_status status;
fdb_config config;

config = fdb_get_default_config();
config.compress_document_body = true;
status = fdb_open(&db, "/tmp/db_filename", &config);
...
```


Retrieving A Document From A Database
-------------------------------------

ForestDB provides two kinds of retrieval methods: retrieval by key and retrieval by sequence number. If you want to get a document using its key, create a document with empty meta and body fields, and call `fdb_get`:
```C
fdb_handle *db;
fdb_doc *doc;
fdb_status status;
...

status = fdb_doc_create(&doc, "foo", 4, NULL, 0, NULL, 0);
status = fdb_get(db, doc);
...

status = fdb_doc_free(doc);
...
```
If the target document is found, then the meta and body fields of `doc` will be filled with those of the corresponding document.

Sequence number is a monotonic counter for each DB instance, that is starting from 1 and increased at every mutation (i.e., insert, update, delete). It is defined as `fdb_seqnum_t` type, and each document contains `offset` field whose value is given at update operation. To get a document using sequence number, create an empty document, assign a sequence number to it, and call `fdb_get_byseq`:
```C
fdb_handle *db;
fdb_doc *doc1, *doc2;
fdb_status status;
fdb_seqnum_t seqnum;
...

status = fdb_doc_create(&doc1, "foo", 4, "00", 3, "bar", 4);
status = fdb_set(db, doc1);
seqnum = doc1->seqnum;
status = fdb_commit(db, FDB_COMMIT_NORMAL);
status = fdb_doc_free(doc1);
...

status = fdb_doc_create(&doc2, NULL, 0, NULL, 0, NULL, 0);
doc2->seqnum = seqnum;
status = fdb_get_byseq(db, doc2);
...

status = fdb_doc_free(doc2);
...
```


Reading Metadata of A Document
------------------------------
For getting a document's metadata only excluding its body, ForestDB provides two operations: `fdb_get_metaonly` and `fdb_get_metaonly_byseq`. Their usage is same as those of `fdb_get` and `fdb_get_byseq`:
```C
fdb_handle *db;
fdb_doc *doc;
fdb_status status;
...

status = fdb_doc_create(&doc, "foo", 4, NULL, 0, NULL, 0);
status = fdb_get_metaonly(db, doc);
...
```

```C
fdb_handle *db;
fdb_doc *doc;
fdb_status status;
fdb_seqnum_t seqnum;
...

status = fdb_doc_create(&doc, NULL, 0, NULL, 0, NULL, 0);
doc->seqnum = seqnum;
status = fdb_get_metaonly_byseq(db, doc);
...
```

In the case of `fdb_get_metaonly_byseq`, both key and metadata are returned by calling the API.



Retrieving A Document Using Disk Offset
-------------------------------------------
Documents also can be retrieved by their disk offset. The offset is defined as a 64-bit unsigned integer type, and each document contains `offset` field whose value is given by `fdb_set`, `fdb_get`, `fdb_get_byseq`, `fdb_get_metaonly`, and `fdb_get_metaonly_byseq` API calls. To get a document using disk offset, create an empty document, assign a disk offset to it, and call `fdb_get_byoffset`:

```C
#include <stdint.h>
...

fdb_handle *db;
fdb_doc *doc1, *doc2;
fdb_status status;
uint64_t offset;
...

status = fdb_doc_create(&doc1, "foo", 4, "00", 3, "bar", 4);
status = fdb_set(db, doc1);
offset = doc1->offset;
...

status = fdb_doc_create(&doc2, NULL, 0, NULL, 0, NULL, 0);
doc2->offset = offset;
status = fdb_get_byoffset(db, doc2);
...
```


Deleting A Document From A Database
-----------------------------------
Removal operation is similar to retrieval operation. The following example shows how to delete a document:
```C
fdb_handle *db;
fdb_doc *doc;
fdb_status status;
...

status = fdb_doc_create(&doc, "foo", 4, NULL, 0, NULL, 0);
status = fdb_del(db, doc);
status = fdb_commit(db, FDB_COMMIT_NORMAL);
status = fdb_doc_free(doc);
...
```

### Adjusting Purging Interval
Note that documents deleted using `fdb_del` are not physically removed at that time, and ForestDB lazily purges those documents after the period configured in `fdb_config`. Although the deleted documents cannot be retrieved by `fdb_get` or `fdb_get_byseq` API call, but you can still read their metadata by calling `fdb_get_metaonly` or `fdb_get_metaonly_byseq` until they are purged from the DB.

You can change the purging interval defined in `fdb_config` as follows:
```C
fdb_handle *db;
fdb_status status;
fdb_config config;

config = fdb_get_default_config();
config.purging_interval = 3600;
status = fdb_open(&db, "/tmp/db_filename", &config);
...
```
The unit of the purging interval is in second, and deleted documents are immediately purged at the right next compaction if it is set to zero.



WAL Flush Threshold
-------------------
Document updates in ForestDB are first logged in WAL, and reflected into HB+trie next. WAL entries are automatically flushed when `fdb_commit` is called, and the total number of documents in WAL exceeds a configured threshold in `fdb_config`. The default value is 4,096 documents, and you can change the threshold as follows:
```C
fdb_handle *db;
fdb_status status;
fdb_config config;

config = fdb_get_default_config();
config.wal_threshold = 65536;
status = fdb_open(&db, "/tmp/db_filename", &config);
...
```

### Manually Flushing WAL Entries
If you want to manually flush WAL entries before it reaches the threshold, call `fdb_commit` with `FDB_COMMIT_MANUAL_WAL_FLUSH` option as follows:
```C
fdb_handle *db;
fdb_status status;
...

status = fdb_commit(db, FDB_COMMIT_MANUAL_WAL_FLUSH);
...
```


Simplified Key-Value Operations
-------------------------------
ForestDB provides simplified key-value operations, for those who do not want to use document-related features such as sequence number, and metadata. There are three APIs for key-value operations: `fdb_set_kv`, `fdb_get_kv`, and `fdb_del_kv`.

To insert a key-value pair, call `fdb_set_kv`:
```C
fdb_handle *db;
fdb_status status;
...

status = fdb_set_kv(db, "foo", 4, "bar", 4);
status = fdb_commit(db, FDB_COMMIT_NORMAL);
...
```

By calling `fdb_get_kv`, you can get a value corresponding to a key:
```C
fdb_handle *db;
fdb_status status;
void *value;
size_t value_len;
...

status = fdb_get_kv(db, "foo", 4, &value, &value_len);
...

free(value);
```
You should free the value returned from `fdb_get_kv` API by calling `free`.

Key-value pairs can be deleted using `fdb_del_kv` API:
```C
fdb_handle *db;
fdb_status status;
...

status = fdb_del_kv(db, "foo", 4);
status = fdb_commit(db, FDB_COMMIT_NORMAL);
...
```

Since those key-value pairs are internally converted and stored as documents, they are compatible with the original APIs such as `fdb_set`, and `fdb_get`. The following example gets the body of a document inserted using `fdb_set`, by calling `fdb_get_kv` API.
```C
fdb_handle *db;
fdb_doc *doc;
fdb_status status;
void *value;
size_t value_len;
...

status = fdb_doc_create(&doc1, "foo", 4, "00", 3, "bar", 4);
status = fdb_set(db, doc1);
status = fdb_commit(db, FDB_COMMIT_NORMAL);
...

status = fdb_get_kv(db, "foo", 4, &value, &value_len);
...
```


Using Iterators
---------------
ForestDB supports iterator feature which traverses a DB instance in a sorted order of key or sequence number. `fdb_iterator_init` and `fdb_iterator_sequence_init` create an iterator for key and sequence number, respectively:
```C
fdb_handle *db,
fdb_iterator *itr_key, *itr_seq;
fdb_status status;
...

status = fdb_iterator_init(db, &itr_key,
                           NULL, 0, NULL, 0,
                           FDB_ITR_NONE);
assert(status == FDB_RESULT_SUCCESS);
...

status = fdb_iterator_sequence_init(db, &itr_seq,
                                    0, 0, FDB_ITR_NONE);
assert(status == FDB_RESULT_SUCCESS);
...
```

You can assign a specific range to the iterator, by passing **start** and **end** values of the range. The following example creates an iterator traversing from key `aaa` to key `zzz`:
```C
...
status = fdb_iterator_init(db, &itr_key,
                           "aaa", 4, "zzz", 4,
                           FDB_ITR_NONE);
...
```
If you pass `NULL` as the **start** key, the iterator traverses from the beginning of the DB instance. The iterator terminates at the end of the DB instance, if the **end** key is `NULL`. If the **start** key does not exist in the DB instance, the iterator begins from the smallest key that is greater than the **start** key. If the **end** key does not exist in the DB instance, the iterator ends at the greatest key that is smaller than the **end** key.

`fdb_iterator_sequence_init` follows the same semantics. The example below shows how to create an iterator for the range of sequence number from 10 to 20:
```C
...
status = fdb_iterator_sequence_init(db, &itr_key,
                                    10, 20, FDB_ITR_NONE);
...
```

Once an iterator is created, you can get the documents from the iterator using `fdb_iterator_next` API, regardless of the type of the iterator. `fdb_iterator_next` returns `FDB_RESULT_SUCCESS` if the next document for the iterator exists. If not, that means that the iterator reaches the end of its range so that the iterator should be closed using `fdb_iterator_close` API:
```C
fdb_handle *db,
fdb_doc *doc;
fdb_iterator *itr_key;
fdb_status status;
...

status = fdb_iterator_init(db, &itr_key,
                           NULL, 0, NULL, 0,
                           FDB_ITR_NONE);
while(fdb_iterator_next(itr_key, &doc) == FDB_RESULT_SUCCESS) {
    ...
    fdb_doc_free(doc);
}
status = fdb_iterator_close(itr_key);
...
```

```C
fdb_handle *db,
fdb_doc *doc;
fdb_iterator *itr_seq;
fdb_status status;
...

status = fdb_iterator_sequence_init(db, &itr_seq,
                                    0, 0, FDB_ITR_NONE);
while(fdb_iterator_next(itr_seq, &doc) == FDB_RESULT_SUCCESS) {
    ...
    fdb_doc_free(doc);
}
status = fdb_iterator_close(itr_seq);
...
```

If you want to move an iterator forward to get a document for a specific key, call `fdb_iterator_seek` API:
```C
fdb_iterator *itr_key;
fdb_status status;
...

status = fdb_iterator_seek(itr_key, "car", 4);
...
```
If the given key does not exist, `fdb_iterator_seek` returns the smallest key greater than the given key.


Getting Information of A DB Instance
------------------------------------
You can get a brief information about a DB instance using `fdb_get_dbinfo` API call:
```C
fdb_handle *db;
fdb_info info;
fdb_status status;
...

status = fdb_get_dbinfo(db, &info);
```

The return type is `fdb_info` that contains information as follows:

 - `filename`: The filename of the DB instance.
 - `new_filename`: The name of new file, if the DB instance is being compacted.
 - `last_seqnum`: The last sequence number of the DB instance.
 - `doc_count`: The approximate total number of documents stored in the DB instance.
 - `space_used`: The approximate space occupied by live data in the DB instance.
 - `file_size`: The total size of the DB file.


Creating A Snapshot
-------------------
ForestDB can create a snapshot of a specific DB instance, using a sequence number that corresponds to one of commits that have been persisted in the same database instance. The following example shows how to create a snapshot:
```C
fdb_handle *db, *snapshot,
fdb_status status;
fdb_info info;
fdb_seqnum_t seqnum;
...

status = fdb_commit(db, FDB_COMMIT_NORMAL);
status = fdb_get_dbinfo(db, &info);
seqnum = info.last_seqnum;
status = fdb_snapshot_open(db, &snapshot, seqnum);
...

status = fdb_close(snapshot);
```
A snapshot is treated as a read-only DB handle, thus it has to be closed using `fdb_close` API call when it is not necessary anymore.


Rollback
--------
You can rollback a DB instance to a specific point represented by a sequence number that corresponds to one of commits, same as in snapshot. `fdb_rollback` API reverts a DB instance as follows:
```C
fdb_handle *db,
fdb_status status;
fdb_info info;
fdb_seqnum_t seqnum;
...

status = fdb_commit(db, FDB_COMMIT_NORMAL);
status = fdb_get_dbinfo(db, &info);
seqnum = info.last_seqnum;
...

status = fdb_rollback(&db, seqnum);
...
```
Note that all other mutations of the DB instance are blocked while the rollback operation is being performed.


Using Transactions
------------------
ForestDB supports transactional features which makes it possible to atomically update a batch of documents. You can begin a transaction using `fdb_begin_transaction` API, and commit dirty updates by calling `fdb_end_transaction` API. The following code represents a simple example of the use of transaction, that atomically updates `doc1` and `doc2`:
```C
fdb_handle *db;
fdb_doc *doc1, *doc2;
fdb_status status;
...

status = fdb_begin_transaction(db, FDB_ISOLATION_READ_COMMITTED);
status = fdb_set(db, doc1);
status = fdb_set(db, doc2);
status = fdb_end_transaction(db, FDB_COMMIT_NORMAL);
...
```
There are two isolation levels supported by the current version of ForestDB:

- `FDB_ISOLATION_READ_COMMITTED`: Begin a transaction with **read committed** isolation level. Dirty updates (i.e., uncommitted updates) by other transactions are not visible.
- `FDB_ISOLATION_READ_UNCOMMITTED`: Begin a transaction with **read uncommitted** isolation level. Dirty updates by other transactions are visible.

If you want to revert all dirty updates after `fdb_begin_transaction`, invoke `fdb_abort_transaction` instead of `fdb_end_transaction`:
```C
fdb_handle *db;
fdb_doc *doc1, *doc2;
fdb_status status;
...

status = fdb_begin_transaction(db, FDB_ISOLATION_READ_COMMITTED);
status = fdb_set(db, doc1);
status = fdb_set(db, doc2);
status = fdb_abort_transaction(db);
...
```


Multi-Threaded Accesses
-----------------------
Since ForestDB is based on MVCC model, concurrent read and update operations do not block each other. All ForestDB operations are thread-safe, but you should open separate DB handles of a DB instance for each thread. ForestDB does not guerantee the thread-safety if multiple threads share one DB handle. The following example shows how to concurrently access to a DB instance:

 * Thread 1

```C
fdb_handle *db_thread1;
fdb_status status;
fdb_config config;
...

status = fdb_open(&db_thread1, "/tmp/db_filename", &config);
...

status = fdb_close(db_thread1);

```

 * Thread 2

```C
fdb_handle *db_thread2;
fdb_status status;
fdb_config config;
...

status = fdb_open(&db_thread2, "/tmp/db_filename", &config);
...

status = fdb_close(db_thread2);
```
Each thread accesses to the same DB instance `/tmp/db_filename` using their own DB handle `db_thread1` and `db_thread2`, and they do not need to grab a lock on the shared DB instance when they invoke ForestDB operations.


Compaction
----------
As ForestDB uses append-only style disk logging, the overall space occupied by a DB instance is getting larger with more mutations. This fragmented DB instance should be compacted to reclaim the invalid space used by stale data. You can manually compact a DB instance using `fdb_compact` API:
```C
fdb_handle *db;
fdb_status status;
fdb_config config;
...

status = fdb_open(&db, "/tmp/db_filename", &config);
...

status = fdb_compact(db, "/tmp/db_filename2");
...
```
After compaction, the previous file `/tmp/db_filename` is removed and new file `/tmp/db_filename2` is created. All DB handles referring to the DB instance automatically change their information to point to the new file, thus it is not necessary to close the existing DB handles and open the new file.

Note that you do not need to manually compact the DB instance in auto-compaction mode, but still manual compaction is possible by calling `fdb_compact` API by passing `NULL` filename as follows:
```C
fdb_handle *db;
fdb_status status;
fdb_config config;
...

config = fdb_get_default_config();
config.compaction_mode = FDB_COMPACTION_AUTO;
status = fdb_open(&db, "/tmp/db_filename", &config);
...

status = fdb_compact(db, NULL);
...
```

DB instances that created under auto-compaction mode cannot be opened under manual-compaction mode, and vice versa. To open a DB instance based on different compaction mode, it has to switch its compaction mode using `fdb_switch_compaction_mode` API:
```C
fdb_handle *db;
fdb_status status;
fdb_config config;
...

config = fdb_get_default_config();
config.compaction_mode = FDB_COMPACTION_AUTO;
status = fdb_open(&db, "/tmp/db_filename", &config);
...

status = fdb_switch_compaction_mode(db, FDB_COMPACTION_MANUAL, 0);
status = fdb_close(db);

config.compaction_mode = FDB_COMPACTION_MANUAL;
status = fdb_open(&db, "/tmp/db_filename", &config);
...
```
`fdb_switch_compaction_mode` also can be used for changing the compaction threshold for the given DB instance whose compaction mode is currently auto-compaction. The following example changes the compaction threshold of the DB instance from 30 to 50:
```C
fdb_handle *db;
fdb_status status;
fdb_config config;
...

config = fdb_get_default_config();
config.compaction_mode = FDB_COMPACTION_AUTO;
config.compaction_threshold = 30;
status = fdb_open(&db, "/tmp/db_filename", &config);
...

status = fdb_switch_compaction_mode(db, FDB_COMPACTION_AUTO, 50);
...
```


Using Custom Comparison Function
--------------------------------
ForestDB supports pluggable custom comparison function for both fixed-size primitive type keys and variable-length keys. Custom comparison functions get two pointers for corresponding keys, `key1` and `key2` for example, and return zero if two keys are equal, negative value if `key1 < key2`, positive value if `key1 > key2`.

The following code represents an example that uses a custom comparison function for `double` primitive type:

* Custom comparison function for `double` type:
```C
int _cmp_double(void *key1_ptr, void *key2_ptr)
{
    double key1, key2;
    key1 = *(double *)key1_ptr;
    key2 = *(double *)key2_ptr;

    if (key1 < key2) return -1;
    else if (key1 > key2) return 1;
    else return 0;
}
```
```C
fdb_handle *db;
fdb_doc *doc;
fdb_status status;
fdb_config config;
double key;
void *value;
size_t value_len;
...

config = fdb_get_default_config();
config.cmp_fixed = _cmp_double;
status = fdb_open(&db, "/tmp/db_filename", &config);
...

status = fdb_doc_create(&doc,
                        (void *)&key, sizeof(double),
                        NULL, 0, value, value_len);
status = fdb_set(db, doc);
status = fdb_doc_free(doc);
...
```

The next example shows how to define and use a custom comparison function for variable-length keys:

* Custom comparison function that compares only last four bytes in each key:
```C
int _cmp_substring(void *key1, size_t keylen1,
                   void *key2, size_t keylen2)
{
    if (keylen1 < 4 || keylen2 < 4) return 0;

    return memcmp((char*)key1 + keylen1 - 4,
                  (char*)key2 + keylen2 - 4, 4);
}
```
```C
fdb_handle *db;
fdb_status status;
fdb_config config;
...

config = fdb_get_default_config();
config.cmp_variable = _cmp_substring;
status = fdb_open(&db, "/tmp/db_filename", &config);
...
```


[fdb_errors]:https://github.com/couchbaselabs/forestdb/blob/master/include/libforestdb/fdb_errors.h
[snappy]:https://code.google.com/p/snappy/
