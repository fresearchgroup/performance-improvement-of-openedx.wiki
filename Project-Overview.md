### Software Used  
  

The following softwares have been used to develop, modify and test MariaDB:
* MariaDB 
* RocksDB plugin for MariaDB
* Mozilla Firefox
* Apache JMeter 3.2
* Plugin Manager for Apache JMeter
* Spawner Data Generator  
  
**All these software are Open Source and freely available.**  
  
The Operating System that we used was Ubuntu 16.04 LTE.  
The various dependencies for the build and execution of the source are as follows:  
* Apache JMeter 3.2 requires JDK8 or above to run.
* MariaDB version should be 10.2 or higher, to include support for RocksDB plugin.  
  
### General Constraints  
  

MariaDB and JMeter have some limitations which include the following. (**Note that these are necessary for successful processing of the software.**)
For changes made in the jmeter or jmeter.properties file to take effect, JMeter needs to be restarted.  
Similarly, MariaDB has to be restarted after making changes in the my.cnf file, for the changes to take effect.  
Memory may need to be managed after continuous use of JMeter.  
#### Goals and Guidelines
The main goal behind this project is to check the feasibility of RocksDB as an alternate to the InnoDB Storage Engine.  
* Benchmark the two instances of the database, record the changes observed and do a relative study of feasibility under different scenarios.  
* To provide the user with knowledge about the functionality to be used under different conditions.  
  
### Technologies Used  
  
#### Java  
**It is a platform independent and object oriented language.**  
  
Java is used in a wide variety of computing platforms from embedded devices and mobile phones on the low end, to enterprise servers and supercomputers on the high end.  
Apache JMeter uses Java platform for the development process.  
* **JDBC:** JMeter uses Java Database Connection for interacting with databases at the backend.  
* **JMS:** Java Message Service is used by JMeter to exchange messages between clients.  
* **Java Mail API:** Apache JMeter uses Java mail APIto use mail services through Jmeter.  
* **AWT/Swings:** Java AWT and Swings has been used in JMeter to generate the user interface.  
* **Socket Connection:** JMeter uses socket connection packages to implement different protocols. 
 
 


