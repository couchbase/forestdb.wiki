Public APIs
===========
The examples of ForestDB APIs described in this page are based on C language. The basic indexing unit of ForestDB is a *document* that consists of key, metadata, and body, where each of which is an arbitrary length of byte stream. Documents are internally stored in a lexicographically sorted order of key by default.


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

To insert a document, just call `fdb_set`. You have to invoke `fdb_commit` to commit the update into the DB. If not, the document would be lost after closing the DB or system failure. If a document that has the same key already exists, ForestDB overwrites it with new document. The document once inserted into the DB should be freed if it is not used anymore, since its contents are copied into the DB.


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

Sequence number is a monotonic counter for each DB instance, and is increased at every mutation (i.e., insert, update, delete). It is defined as `fdb_seqnum_t` type, and each document includes `offset` field whose value is given at update operation. To get a document using sequence number, create an empty document, assign a sequence number to it, and call `fdb_get_byseq`:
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
status = fdb_doc_free(doc);
...
```


Writing A Batch of Documents Into A Database
--------------------------------------------
To commit more than one document write at once, call `fdb_set` for each document and then invoke `fdb_commit` at the end:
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

Note that documents deleted using `fdb_del` are not physically removed at that time, and ForestDB lazily purges those documents after the period configured in `fdb_config`. Although the deleted documents cannot be retrieved by `fdb_get` or `fdb_get_byseq` API call, but you can still read their metadata by calling `fdb_get_metaonly` or `fdb_get_metaonly_byseq` until they are purged from the DB.



Retrieving A Document Using Its Disk Offset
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



Simplified Key-Value Operations
-------------------------------
ForestDB provides simplified key-value operations, for those who do not want to use document-releated features such as sequence number, and metadata. There are three APIs for key-value operations: `fdb_set_kv`, `fdb_get_kv`, and `fdb_del_kv`.

To insert a key-value pair, call `fdb_set_kv`:
```C
fdb_handle *db;
fdb_status status;
...

status = fdb_set_kv(db, "foo", 4, "bar", 4);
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
...

status = fdb_get_kv(db, "foo", 4, &value, &value_len);
...
```



[fdb_errors]:https://github.com/couchbaselabs/forestdb/blob/master/include/libforestdb/fdb_errors.h


