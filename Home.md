# Welcome to ForestDB wiki!

ForestDB is a fast key-value storage engine that is based on Hierarchical B+-Tree based Trie, called HB+-Trie, and was written in C++ and developed by Couchbase Caching and Storage Team to provide a scalable and high performance storage layer for Couchbase NoSQL database.

ForestDB can support efficient indexing and retrieval on a large number of variable-length keys, in terms of block device I/O operations. As discussed in [Performance](https://github.com/couchbaselabs/forestdb/wiki/performance) section, it especially shows much better IO performance in Solid-State Drives (SSDs). We have tested ForestDB on various server OS environments (Centos, Ubuntu, Mac OS x, Windows) and mobile OSs (iOS, Android)

## Contents

This wiki page mainly explains ForestDB overview, its public APIs, application to [Couchbase Lite](http://www.couchbase.com/mobile), performance results, and the future work:

- [Overview](https://github.com/couchbaselabs/forestdb/wiki/overview)

- [Public APIs](https://github.com/couchbaselabs/forestdb/wiki/apis)

- [Bindings to Other Languages](https://github.com/couchbaselabs/forestdb/wiki/bindings_to_other_languages)

- [Application to Couchbase Lite](https://github.com/couchbaselabs/forestdb/wiki/application_couchbase_lite)

- [Performance Results](https://github.com/couchbaselabs/forestdb/wiki/performance)

- [Future Work](https://github.com/couchbaselabs/forestdb/wiki/future_work)
 