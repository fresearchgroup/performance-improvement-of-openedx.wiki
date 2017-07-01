# Installation
***
### This document provides shall provide a step-by-step guide to install the following software:

* **OpenEdx Devstack**:

* **MariaDB 10.2**: Here are the commands to install MariaDB on your Ubuntu system:
     ```
     1. sudo apt-get install software-properties- common
     ```
     ```
     2. sudo apt-key adv -- recv-keys -- keyserver hkp://keyserver.ubuntu.com:800xF1656F24C74CD1D8  
     ```
     ```
     3.sudo add-apt-repository 'deb [arch=amd64,i386,ppc64el] http://mirrors.neusoft.edu.cn/mariadb/repo/10.2/ubuntu 
       xenial main'
     ```
     ```
     4. sudo apt update
     ```
     ```
     5. sudo apt install mariadb-server
     ```
     
     After installing MariaDB, you need to add the following lines to the bottom of your sources.list file 
 
     **Path:** _home/ubuntu/etc/apt/sources.list_  
     ```
     deb[arch=amd64,i386]http://mirrors.neusoft.edu.cn/mariadb/repo/10.2/ubuntu
     ```
     ```
     xenial main deb-src http://mirrors.neusoft.edu.cn/mariadb/repo/10.2/ubuntu xenial main
     ```
     **Note: Create a backup of your sources.list file to be on the safe side**
     
  * Steps to install RocksDB plugin:
     ```
     sudo apt install mariadb-plugin-rocksdb
     ```
     The only configuration needed to enable the plugin is add the following command in the [server],[mysqld] or [mariadb]    
     section of my.cnf file present in etc/mysql.
     ```
     plugin-load- add=ha_rocksdb.so
     ```
     And the restart MariaDB.
   
 * **Apache-jmeter-3.2**:
     
     1.Download the Binaries distribution in tgz archive from-
     http://jmeter.apache.org/download_jmeter.cgi?Preferred=http%3A%2F%2Fwww-eu.apache.org%2Fdist%2Feu.apache.org%2Fdist%2F
  
     2.Instead of installing various plugins manually. Install Plugins Manager once and it will do it all for you:installing,up
     grading and uninstalling.
  
     Download the Plugins Manager JAR file from https://jmeter-plugins.org/downloads/all/ and extract it into JMeter's lib/ext
     directory.
     
     3.MySQL provides connectivity for client applications developed in the Java programming language with MySQL Connector/J,
     a driver that implements the Java Database Connectivity (JDBC) API. MySQL Connector/J is distributed as a .zip .tar.gz
     archive,available for download from https://dev.mysql.com/downloads/connector/j/3.1.html.

     Install the Connector/J package using the binary distribution. The binary distribution provides the easiest method for 
     installation.
     
     * Select version as 5.0.8
     * Select operating system as platform independent.
     * Download the .zip archive and extract it in apache-jmeter- 3.2/bin/lib directory.
     