# RocksDB v/s InnoDB  
**Advantages of InnoDB:**  
**_1. Data integrity and foreign key constraints:_** Foreign keys are used to establish a relationship between columns in one table and those in another.  
Example: Let us assume that we create a student-application in which library books are loaned to members. In such a database, a foreign key constraint would check that a member exists before a book is checked out by them.Similarly, one can not remove a user until their books are returned.  
**_2. Transactions:_** InnoDB tables support transactions. A transaction allows multiple SQL commands to be treated as a single and reliable unit.  
Example: Let us consider a banking application in which a transaction consists of sending  money from one account   to another. The transaction would only be committed if both accounts were altered successfully. If anything failed,   the database would be rolled-back to a previous state.  
**_3. Row-level locking:_** InnoDB uses row-level locking, rather than using a table-level one. On inserting,   updating or deleting a row, only changes to the +Tree index:  B+Tree indexes get fragmented if not inserted   sequentially and fragmentation increases 30~50% additional space.  
InnoDB compression has a large space overhead. InnoDB compresses per page basis. For example, even though InnoDB   compression could compress data from 16KB to 5KB (68.75% reduction), it actually uses 8KB, so compression
efficiency deteriorates from 68.75% to 50%.
<a href="url"><img src="Images/SpaceCompressionInnoDB.png" align="left" height="48" width="48" ></a>
[[Images/SpaceCompressionInnoDB.png | width:40 height:50]]

