# Zabbix installation 

## Installation of Zabbix 2.2.x on CentOS 7    
    
  
``rpm -i http://repo.zabbix.com/zabbix/2.2/rhel/7/x86_64/zabbix-release-2.2-1.el7.noarch.rpm``  
  
``yum update``    
  
To install `zabbix-server` and `zabbix-web-frontend`:  
``yum install -y zabbix-server-mysql.x86_64 zabbix-web-mysql.noarch``  

**NOTE**Manca esplicitamente l'installazione del database  
  
To install `mysql` first install `epel` repository  
``yum install -y epel-release.noarch``  
and than   
``yum install -y mysql-community-server.x86_64``    
  
In order to set the password for the database   
``/usr/bin/mysql_secure_installation``  

    




