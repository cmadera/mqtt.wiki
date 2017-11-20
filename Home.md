# Welcome to the mqtt wiki!

## GPIO for RPI
`npm install rpi-gpio`

## Install MQTT module for NodeJS
`npm install mqtt --save`

## Install MYSQL module for NodeJS
`npm install mysql`

## Install PM2 module for NodeJS
`sudo npm install pm2 -g`

http://pm2.io/


SELECT DATE_FORMAT(dt, "%Y%m%d%k") hora, nm_topic,  min(vl_message) mini, max(vl_message) maxi, format(avg(vl_message),2) avgi 
  FROM measures
 group by nm_topic, DATE_FORMAT(dt, "%Y%m%d%k") 