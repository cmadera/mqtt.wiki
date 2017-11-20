# Welcome to the MQTT wiki!

## Install MQTT Server
wget https://archive.apache.org/dist/activemq/5.15.0/apache-activemq-5.15.0-bin.tar.gz

tar zxvf apache-activemq-5.15.2-bin.tar.gz 

cd apache-activemq-5.15.2/bin

chmod 755 activemq

./activemq start

### Change the admin password
cd conf/

vi conf/jetty-realm.properties

### Verify the ports
vi activemq.xml 

### Start the server
cd ../bin

./activemq start


## Configure Storage 
### Install MQTT module for NodeJS
`npm install mqtt --save`

### Install MYSQL module for NodeJS
`npm install mysql`

### Install PM2 module for NodeJS
`sudo npm install pm2 -g`

http://pm2.io/

### Query for Statistics
SELECT DATE_FORMAT(dt, "%Y%m%d%k") hora, nm_topic,  min(vl_message) mini, max(vl_message) maxi, format(avg(vl_message),2) avgi 
  FROM measures
 group by nm_topic, DATE_FORMAT(dt, "%Y%m%d%k") 