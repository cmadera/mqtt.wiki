

```
   sudo yum install wget
   wget http://repo.mysql.com/mysql-community-release-el7-5.noarch.rpm
   sudo rpm -ivh mysql-community-release-el7-5.noarch.rpm
   sudo yum update
   sudo yum install mysql-server
   sudo systemctl start mysqld
   sudo mysql_secure_installation
   mysql -u root -p
```