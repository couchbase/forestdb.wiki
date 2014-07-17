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

Note that metadata or body field can be empty:

```C
fdb_doc *doc;
fdb_status status;

status = fdb_doc_create(&doc, "foo", 4, NULL, 0, NULL, 0);
```


Destroying A Document
---------------------
To free a document, just call `fdb_doc_free`.

```C
fdb_doc *doc;
fdb_status status;
...

status = fdb_doc_free(doc);
assert(status == FDB_RESULT_SUCCESS);
```


Inserting A Document Into A Database
----------------------------------
The following example shows how to insert a document into a DB instance:
```C
fdb_handle *db;
fdb_doc *doc;
fdb_status status;
...

status = fdb_doc_create(&doc, "foo", 4, "00", 3, "bar", 4);
status = fdb_set(db, doc);
status = fdb_doc_free(doc);
...
```

The document once inserted into the DB should be freed if it is not used anymore, since its contents are copied into the DB.

Retrieving A Document From A Database
-------------------------------------




[fdb_errors]:https://github.com/couchbaselabs/forestdb/blob/master/include/libforestdb/fdb_errors.h



