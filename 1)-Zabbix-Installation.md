# Zabbix installation 

## Installation of Zabbix 2.2.x on CentOS 7    
  
We are going to install zabbix server, zabbix  web front-end and mysql db.    
Download the repository for zabbix  
``rpm -i http://repo.zabbix.com/zabbix/2.2/rhel/7/x86_64/zabbix-release-2.2-1.el7.noarch.rpm``  
and update the system   
``yum update``    
  
Now install `zabbix-server` and `zabbix-web-frontend`:  
``yum install -y zabbix-server-mysql.x86_64 zabbix-web-mysql.noarch``  

**NOTE**Manca esplicitamente l'installazione del database  
To install `mysql` first install `epel` repository  
``yum install -y epel-release.noarch``  
and than   
``yum install -y mysql-community-server.x86_64``    
  
In order to set the password for the database   
``/usr/bin/mysql_secure_installation``  
and replay yes to all other questions.
      
Edit timezone in `/etc/httpd/conf.d/zabbix` on your own time zone:  
`php_value date.timezone Europe/London`    
Restart the `httpd`:  
``service httpd restart``    
  
To create the zabbix scheme sign in mysql:  
``mysql -u root -p``
and in the MySQL console do:
```
mysql> create database zabbix character set utf8;
mysql> grant all privileges on zabbix.* to 'zabbix'@'localhost' identified by 'password';
mysql> flush privileges;
```  
Back in the shell we load the Zabbix SQL in the database we just created:  
```
mysql -u zabbix -p $zabbix_pwd < /usr/share/doc/zabbix-server-mysql-2.2.9/create/schema.sql
mysql -u zabbix -p $zabbix_pwd < /usr/share/doc/zabbix-server-mysql-2.2.9/create/images.sql
mysql -u zabbix -p $zabbix_pwd < /usr/share/doc/zabbix-server-mysql-2.2.9/create/data.sql
```  
It may take a while.  
Now the web interface of zabbix should be     




