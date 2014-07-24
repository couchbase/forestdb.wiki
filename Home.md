# ForestDB

ForestDB is a fast key-value storage engine that is based on Hierarchical B+-Tree based Trie, called HB+-Trie, and was written in C++ and developed by Couchbase Caching and Storage Team to provide a scalable and high performance storage layer for [Couchbase NoSQL database](http://www.couchbase.com).

ForestDB can support efficient indexing and retrieval on a large number of variable-length keys, in terms of block device I/O operations. As discussed in [Performance](https://github.com/couchbaselabs/forestdb/wiki/Performance-Results) section, it especially shows much better I/O performance in Solid-State Drives (SSDs). We have tested ForestDB on various server OS environments (Centos, Ubuntu, Mac OS x, Windows) and mobile OSs (iOS, Android)

## Contents

This wiki page mainly explains ForestDB overview, public APIs, implementation, integration into [Couchbase Lite](http://www.couchbase.com/mobile), performance results, and the future work:

- [Overview](https://github.com/couchbaselabs/forestdb/wiki/Overview)

- [Public APIs](https://github.com/couchbaselabs/forestdb/wiki/Public-APIs)

- [Tools](https://github.com/couchbaselabs/forestdb/wiki/Tools)

- [Implementation Details](https://github.com/couchbaselabs/forestdb/wiki/Implementation-Details)

- [Bindings to Other Languages](https://github.com/couchbaselabs/forestdb/wiki/Bindings-to-Other-Languages)

- [Integration into Couchbase Lite](https://github.com/couchbaselabs/forestdb/wiki/Integration-into-Couchbase-Lite)

- [Performance Results](https://github.com/couchbaselabs/forestdb/wiki/Performance-Results)

- [Future Work](https://github.com/couchbaselabs/forestdb/wiki/Future-Work)

## Releases
* ForestDB 1.0 Beta released (Aug, 2014)

## License
ForestDB is currently licensed by [Apache 2.0 license](https://github.com/couchbaselabs/forestdb/blob/master/LICENSE).

## Code Contribution

