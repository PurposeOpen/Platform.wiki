## MySQL server installation steps

### Install MySQL
`sudo apt-get update && sudo apt-get upgrade`  
`sudo apt-get install mysql-server mysql-client`  

### Configure MySQL to be available for remote TCP connections
- Edit /etc/mysql/my.cnf and comment out the bind_address setting
- Execute the following queries:  
`GRANT ALL ON *.* to root@'%' IDENTIFIED BY '<root password>';`  
`FLUSH PRIVILEGES;`