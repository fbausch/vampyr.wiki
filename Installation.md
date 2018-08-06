To get Vampyr clone this repository or download a certain version as ZIP file.

You will need the RocksDB tool [ldb](https://github.com/facebook/rocksdb/wiki/Administration-and-Data-Access-Tool). To get it, clone the [RocksDB repository](https://github.com/facebook/rocksdb) or download a certain version as ZIP file. Check you have the [necessary dependencies installed](https://github.com/facebook/rocksdb/blob/master/INSTALL.md).
Build the tool by executing:

`DEBUG_LEVEL=0 make ldb`

The tool will be available under `./ldb`

Make sure that you have Python 3 installed. Vampyr does not work with Python 2.