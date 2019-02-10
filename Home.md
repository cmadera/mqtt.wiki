# Welcome to the MQTT wiki!

1. [Install MQTT-Server](https://github.com/cmadera/mqtt/wiki/MQTT-Server)
2. [Configure MySql on CentOS](https://github.com/cmadera/mqtt/wiki/Configure-MySql-on-CentOS)
3. Configure Timezone
`timedatectl set-timezone America/Sao_Paulo`


## Configure Storage 
### Install MQTT module for NodeJS
`npm install mqtt --save`

### Install MYSQL module for NodeJS
`npm install mysql`

### Install PM2 module for NodeJS
`sudo npm install pm2 -g`

http://pm2.io/

### Query for Statistics
```
SELECT DATE_FORMAT(dt, "%Y%m%d%k") hora, nm_topic,  min(vl_message) mini, max(vl_message) maxi, format(avg(vl_message),2) avgi 
  FROM measures
 group by nm_topic, DATE_FORMAT(dt, "%Y%m%d%k") 
```

### Json
https://stackoverflow.com/questions/44990517/displaying-json-data-in-chartjs

https://www.codementor.io/codementorteam/how-to-use-json-files-in-node-js-85hndqt32
