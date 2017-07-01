## InnoDB
### Advantages of InnoDB: 
* **Data integrity and foreign key constraints:** Foreign keys are used to establish a relationship between columns in one table and those in another.  
Example: Let us assume that we create a student-application in which library books are loaned to members. In such a database, a foreign key constraint would check that a member exists before a book is checked out by them.Similarly, one can not remove a user until their books are returned.  
* **Transactions:** InnoDB tables support transactions. A transaction allows multiple SQL commands to be treated as a single and reliable unit.  
Example: Let us consider a banking application in which a transaction consists of sending  money from one account   to another. The transaction would only be committed if both accounts were altered successfully. If anything failed,   the database would be rolled-back to a previous state.  
* **Row-level locking:** InnoDB uses row-level locking, rather than using a table-level one. On inserting,   updating or deleting a row, only changes to the +Tree index:  B+Tree indexes get fragmented if not inserted   sequentially and fragmentation increases 30~50% additional space.  
* **InnoDB compression has a large space overhead:** InnoDB compresses per page basis. For example, even though InnoDB   compression could compress data from 16KB to 5KB (68.75% reduction), it actually uses 8KB, so compression efficiency deteriorates from 68.75% to 50%.
<p align=center>
[[Images/SpaceCompressionInnoDB.png | width=600px]]
</p>  

* **InnoDB adopts "update in place" architecture:** Even on updating a single record, an entire page where the row is  
 present,  becomes dirty, and the dirty page has to be written back to storage.
<p> </p>
<p align=center>
[[Images/WriteAmpInnoDB.png | width=600px]]
</p>

### Where to use InnoDB:
* InnoDB is the most viable option if one has to create a reliable data-driven web application.  
* InnoDB is certainly the best choice for online shops, financial applications or any project where data   integrity is essential. Defining tables is more complex, but the application will be more robust and will   most probably need less server-side code.  
## RocksDB:
* RocksDB is a C++ library providing an embedded key-value store, where keys and values are arbitrary   byte streams. It was developed at Facebook based on LevelDB and provides backwards-compatible support for   LevelDB APIs.
* RocksDB is optimized for Flash with extremely low latencies. RocksDB uses a Log Structured Database   Engine for storage,which is written entirely in C++.  
* RocksDB features highly flexible configuration settings that may be tuned to run on a variety of   production environments, including pure memory, Flash, hard disks or HDFS. It supports various compression   algorithms and good tools for production support and debugging.  
### Features of RocksDB: 
* Designed for application servers wanting to store up to a few terabytes of data on locally attached Flash   drives or in RAM.
* Optimized for storing small to medium size key-values on fast storage -- flash devices or in-memory.  
* Scales linearly with number of CPUs so that it works well on processors with many cores.  
 
### Advantages of RocksDB are:
* **Compression Efficiency:** One of the biggest reasons RocksDB compresses better than InnoDB is that it   does   not use fixed page sizes. When a page is compressed to 5 KB, it will use only 5 KB of storage,   compared   with 8 KB with InnoDB.    
* **Append only and compaction:** RocksDB uses a smaller number of sequential reads and writes because   access   patterns for writes are maintained in a persistent key-value store based on LSM. RocksDB database   uses   "Append Only" model, thus edits are written to WAL, then periodically merged with SST files. Less   storage   I/O capacity per update is needed since small number of random reads and writes are used, unlike   indexing   structures.    
<p> </p>
<p align=center>
[[Images/WALRocksDB.png | width=250px | height=400px ]]
<p> </p>

* **Prefix key encoding:** RocksDB trims identical prefix bytes when possible, which can save a lot of space.   When using multi-column indexes, very often first few bytes are the identical to previous index entry. Then   RocksDB optimizes space by not storing duplicate prefix byte stream.
<p> </p>
<p align=center>
[[Images/PrefixKetRocksDB.png | width=250px | height=400px ]]
<p> </p>  

* **Zero- filling Metadata:** RocksDB has metadata per key/value, whereas InnoDB has metadata per record.   InnoDB metadata is 13 bytes per record with 6 bytes for the transaction identifier and 7 bytes for the    rollback pointer, and is not compressed. RocksDB metadata consists of a 7 byte sequence identifier and 1   byte operation type identifier, and is compressed. RocksDB also replaces the sequence identifier with the   value zero when it is not needed to resolve multi-version concurrency control (MVCC) visibility. 
<p> </p>
<p align=center>
[[Images/ZeroFillMetaRocksDB.png | width=250px | height=400px ]]
<p> </p>
  
### MyRocks limitations:  
* Online DDL is not supported,but fast alter table and drop indexes are supported.  
* Exchange Partition is not supported in MyRocks.  
* Lack of savepoint support.  
* **Transportable Tablespace**, **Foreign Key**, **Spatial Index**, and **Fulltext Index**   are not supported.  
* Statement based binary logging may cause data inconsistency between master and slave   because MyRocks does not support Next-Key Locking.  
* "*_bin" (e.g. latin1_bin) or binary collation should be used on CHAR/VARCHAR indexed   columns. Bydefault, MyRocks prevents creating indexes with non-binary collations (including latin1).   
* Either **ORDER BY DESC or ASC** is slow. This is because of "Prefix Key Encoding" feature in RocksDB.   


