# Installation of Monitoring Pillar  
 
##Pre-Installation Operations  
Before move on you need to install `Java OpenJDK`:  
``yum install java-1.7.0-openjdk``  

Check the installation and the version with the command `java -version`.
    
Search the path of the installation (usually something like `/usr/lib/jvm/java-1.7.0-openjdk-1.7.0.79-2.5.5.2.el7_1.x86_64`) and add it in `/etc/environment`:
```
JAVA_HOME=/usr/lib/jvm/java-1.7.0-openjdk-1.7.0.79-2.5.5.2.el7_1.x86_64/
```   
  
Source the file   
``. /etc/environment``  
and the check with   
``echo $JAVA_HOME``  
if the path is correctly set.    
  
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
   
  
## Environmental Variable   
  
Copy the path from your preferred installation and then edit the file `/etc/environment`:  
``vi /etc/environment``  
In this file, add the following line:
``JBOSS_HOME="/opt/jboss-as-7.1.1.Final "``  
That should be enough to set the environment variable. Now reload this file:  
``source /etc/environment``  
Test it by executing:  
``echo $JBOSS_HOME``  

