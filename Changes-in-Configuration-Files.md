# Changes Made to Configuration Files  
## **MySQL Configuration**  

### Changes to the InnoDB Engine  
Open MariaDB's _my.cnf_ file using you favourite text editor  
  
**Path to File:**  _/home/ubuntu/etc/mysql/my.cnf_  
  
Changes should be made to the following parameters:  
  
  
`innodb_buffer_pool_size`  
`innodb_log_file_size`  
`innodb_buffer_pool_instances`  
`max_connections`  
`innodb_spin_wait_delay`  
  
Also, the following row needs to be uncommented  
**(Note that this step is essential to run RocksDB)**   
 
`binlog_format=ROW`  
  
Add the following line before `skip-external-locking`  

`plugin-load-add=ha_rocksdb.so`   
 
This is done so that the MySQLServer is able to read the RocksDB plugin.
***
## Changes to JMeter
  
### Changes to the _jmeter.properties_ file    
Open the _jmeter.properties_ file using you favourite text editor 
  
**Path to File:**  _/home/ubuntu/apache-jmeter-3.2/bin_  
  
The following lines should be appended to the end of the file:  
  
  
`CookieManager.delete_null_cookies=false`  
`CookieManager.save.cookies=true`  
`jmeter.save.saveservice.url=true`  
`jmeter.save.saveservice.requestHeaders=true`  
  
### Changes to the _user.properties_ file    
Open the _user.properties_ file using you favourite text editor 
  
**Path to File:**  _/home/ubuntu/apache-jmeter-3.2/bin_  
  
The follow  lines should be appended to the end of the files:  
  
  
`httpclient4.retrycount=1`  
`hc.parameters.file=hc.parameters`  
  
### Changes to the _hc.parameters_ file    
Open the _user.properties_ file using you favourite text editor 
  
**Path to File:**  _/home/ubuntu/apache-jmeter-3.2/bin_  
  
The follow  lines should be appended to the end of the files:  
  
  
`http.connection.stalecheck$Boolean=true `  
