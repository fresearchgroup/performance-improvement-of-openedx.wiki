## Reasons to migrate to MariaDB
* MariaDB development is more open and vibrant i.e all the development decisions can be reviewed and   debated on a public mailing list for all the bugs present in the  the public bug tracking list. Also,   contributing to MariaDB with patches is easy and patch flow is transparent in the fully public and   up-to-date code repository.  
* Quicker and more transparent security releases.  
* More number of cutting edge features.   
For example GIS features were introduced already in the 5.3 series of MariaDB, which makes storing   coordinates and querying location data easy.   
* Dynamic column support (MariaDB only) is interesting because it allows for NoSQL type functionality,   and thus one single database interface can provide both SQL and “not only SQL” for diverse software project   needs.  
* More storage engines and better performance.  
  
**By default,the storage engine of MySQL/MariaDB is InnoDB.**
 
Storage Engines which are also included in the MariaDB Source and binary packages (other than those present   in MySQL) are:    
* ColumnStore    
* RocksDB    
* Aria    
* FederatedX    
* OQGRAPH    
* SphinxSE    
* TokuDB (in MariaDB 5.5 and later)    
* CONNECT (in MariaDB 10.0 and later)   
* SEQUENCE (in MariaDB 10.0 and later)    
* Spider and Cassandra (in MariaDB 10.0 and later)  

