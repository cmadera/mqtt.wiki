Welcome to the mqtt wiki!


SELECT DATE_FORMAT(dt, "%Y%m%d%k") hora, nm_topic, 
       min(vl_message) mini, max(vl_message) maxi, format(avg(vl_message),2) avgi 
  FROM measures
 group by nm_topic, DATE_FORMAT(dt, "%Y%m%d%k") 