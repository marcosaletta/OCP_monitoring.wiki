# Installation of Monitoring Pillar  
 
##Pre-Installation Operations  
Before move on you need to install `Java OpenJDK`:  
``yum install java-1.7.0-openjdk``  
  
  
## JBOSS  
  
Move inside `/opt` and do  
``wget http://download.jboss.org/jbossas/7.1/jboss-as-7.1.1.Final/jboss-as-7.1.1.Final.zip``  
  
Install `unzip` (if not already present)  
``yum install unzip``  
and use it on the previous file
``unzip jboss-as-7.1.1.Final.zip``  
  
Now you need to modify the permission of the folder `/opt/jboss-as-7.1.1.Final`  
``chmod 777 –R /opt/jboss-as-7.1.1.Final``  
To complete the installation verify if you can start `jboss`  
```  
cd /opt/jboss-as-7.1.1.Final/bin  
./standalone.sh
```    
and stop it.  
  

