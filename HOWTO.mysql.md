## MySQL

## MySQL Administration
* [mysqladmin commands](http://www.tecmint.com/mysqladmin-commands-for-database-administration-in-linux/)

### mysqladmin
```bash
# set root password
mysqladmin -u root password 'xyz123'

# change root password
mysqladmin -u root -p123456 password 'xyz123'

# check if server is running
mysqladmin -u root -p ping

# check mysql version
mysqladmin -u root -p version

# create database
mysqladmin -u root -p create databasename
```
### mysql
```bash
# login as root user
mysql -u root -p

# remote login from different host
# for this to work may need to add "bind-address = 192.168.0.252"
# to /etc/mysql/my.cnf
mysql -h 192.168.252 -u root -p
mysql -h 192.168.252 -u test -p
```
### mysql CLI
```bash
# show current database
mysql> select database();

# change to mysql database
mysql> use mysql;

# create database
# CREATE DATABASE [IF NOT EXISTS] db_name [CHARACTER SET charset] [COLLATE collation];
mysql> create database mydb character set utf8 collate utf8_general_ci;

# Show database creation
mysql> show create database mydb\G

# User Management

# show users
mysql> select user,host,password from user;

# create user
mysql> CREATE USER 'newuser'@'localhost' IDENTIFIED BY 'password';

# grant all permissions to user on all databases;
mysql> GRANT ALL PRIVILEGES ON *.* TO 'newuser'@'localhost';
mysql> flush privileges;

# grant all permissions to user on specific database (newdatabase)
mysql> GRANT ALL PRIVILEGES ON newdatabase.* TO 'newuser'@'localhost';
mysql> flush privileges;

# show user permissions (grants)
mysql> show grants for 'newuser'@'localhost';

# change user password
mysql> set password for 'newuser'@'localhost' = password('abc789');
mysql> flush privileges;

```





