# Install MQTT Server (apache-activemq)

## Install Java JRE
### Ubuntu
apt-get install default-jre
### CentOS
yum install java-1.8.0-openjdk

## Install MQTT Server
```
wget https://archive.apache.org/dist/activemq/5.15.2/apache-activemq-5.15.2-bin.tar.gz
tar zxvf apache-activemq-5.15.2-bin.tar.gz 
cd ~/apache-activemq-5.15.2/bin
chmod 755 activemq
./activemq start
```

### Change the admin password
vi ~/apache-activemq-5.15.2/conf/jetty-realm.properties

### Verify ports
vi ~/apache-activemq-5.15.2/conf/activemq.xml 

### Start the server
cd ~/apache-activemq-5.15.2/bin

./activemq start