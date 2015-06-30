# Zabbix installation 

## Installation of Zabbix 2.2.x on CentOS 7    
  
We are going to install zabbix server, zabbix  web front-end and mysql db.    
Download the repository for zabbix  
```
rpm -i http://repo.zabbix.com/zabbix/2.4/rhel/7/x86_64/zabbix-release-2.4-1.el7.noarch.rpm
```  
and update the system   
``yum update``    
  
Now install `zabbix-server` and `zabbix-web-frontend`:  
``yum install -y zabbix-server.x86_64 zabbix-web-mysql.noarch``  

**NOTE**Manca esplicitamente l'installazione del database  
To install `mysql` first create the repository  
``rpm -Uvh http://dev.mysql.com/get/mysql-community-release-el7-5.noarch.rpm``  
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
mysql> grant all privileges on zabbix.* to 'zabbix'@'localhost' identified by '$zabbix_pwd';
mysql> flush privileges;
```  
where `$zabbix_pwd` is the password you have chosen for the table.
Back in the shell we load the Zabbix SQL in the database we just created:  
```
mysql -u zabbix -p$zabbix_pwd zabbix < /usr/share/doc/zabbix-server-mysql-2.4.5/create/schema.sql
mysql -u zabbix -p$zabbix_pwd zabbix < /usr/share/doc/zabbix-server-mysql-2.4.5/create/images.sql
mysql -u zabbix -p$zabbix_pwd zabbix < /usr/share/doc/zabbix-server-mysql-2.4.5/create/data.sql
```  
It may take a while.  
**NOTE** there must be no space between `-p` and the password.   
   
Set in `/etc/zabbix/zabbix_server.conf` database user and password:  
```  
DBName=zabbix
...
DBUser=zabbix  
...  
DBPassword=$zabbix_pwd   
```  
  
**IMPORTANT:**  Installing `zabbix-server` on CentOS you can find some problem in get the server running fine.  
The reason is the package `gnutls`, that have a version different (newer) form the `3.1.18` required by zabbix.
In this case you can use use directly  
``rpm -Uvh --force  ftp://bo.mirror.garr.it/pub/1/slc/centos/7.0.1406/updates/x86_64/Packages/gnutls-3.1.18-10.el7_0.x86_64.rpm``    
or you can download it from `https://github.com/marcosaletta/OCP_monitoring`
Than restart the service using `service zabbix-server` restart.  
  
### Front-end access  
  
**Nota** Nella guida sembra che l'accesso venga effettuato utilizzando l'utente root invece che zabbix  
  
Go to the URL: `http://<IP_seerver>:80/zabbix/`, that will  redirect you at URL `http://<IP_seerver>:80/zabbix/setup.php`.  
Press the `Next` button and than check the pre-requirements.  
Press next again and set the connections datas:  
```
User=zabbix
Password=$zabbix_pwd 
```  
If pressing `Test connection` the replay is OK, press next.  
Fill in `Name` field the name for the installation and press next, than press next again in the following page for starting the installation. Now you can press finish and you will go back to login page.  
  
**NOTE** For the first login the credentials are:  
```
Username=admin
Password=zabbix
```  
  
### Change username and password  
  
Log in using the above credentials and than clik on `Administration -> Users -> Zabbix administrator -> users -> Admin -> Change Password`.  
Now you can set and save the new password. Log out and in with the new password.   
  
  
## Zabbix-agent installation on host nodes  
  
As done in the previous chapter, install zabbix repository 
`rpm -i http://repo.zabbix.com/zabbix/2.2/rhel/6/x86_64/zabbix-release-2.2-1.el6.noarch.rpm`  
  
**NOTE:** The host nodes can have different OS, make sure to download the appropriate `zabbix-release` rpm  
    
Install `zabbix-agent`  
`yum install zabbix-agent.x86_64`    
  
Edit `vi /etc/zabbix/zabbix_agentd.conf` in order to allow auto-registration between agents and server. In the file set  
```  
ServerActive=$zabbix_server_IP   
``` 
  
   
   
  
**NOTA COSE APERTE**  
1)Procedura per notificare il web service   
2)Una volta che gli host sono stati trovati che template vanno agganciati   
3)Come ci agganciamo a ceilometer  
4)Queste istruzioni sono per la IaaS, e zabbix metrics (o viceversa)  
5)Ma come diamo accesso agli utenti (utenti creati uno per uno? tramite pillar?)  
6)Fare test con Perugia   
     
