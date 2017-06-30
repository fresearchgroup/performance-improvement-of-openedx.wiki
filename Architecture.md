**MariaDB's Architecture**:

The MySQL pluggable storage engine architecture enables a database user to select a specialized storage engine for a 
particular application need while being completely shielded from the need to manage any specific application coding 
requirements. The server architecture isolates the program user and the Database Administrator from all of the low-level 
implementation details at the storage level, providing a consistent and easy application model and API.
 
![Image](https://rockplace.co.kr/rockplace/common/img/img/product_mariadb_img.jpg)
<img src="https://rockplace.co.kr/rockplace/common/img/img/product_mariadb_img.jpg" width="48">
 
The pluggable storage engine architecture provides a standard set of management and support services that are common among all underlying storage engines. The storage engines themselves are the components of the database server that actually perform actions on the underlying data that is maintained at the physical server level. A major benefit of using specific storage engines is that only the features required for  a particular application are delivered, and therefore you have less system overhead in the database, with the end result being more efficient and higher database performance.

**RocksDB Storage Engine A
