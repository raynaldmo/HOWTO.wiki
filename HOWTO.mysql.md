## MySQL

## MySQL Administration
* [mysqladmin commands](http://www.tecmint.com/mysqladmin-commands-for-database-administration-in-linux/)
```
Config file: /etc/mysql/my.cnf
Init script: /etc/init.d/mysql
MySQL server default port : 3306

# set root password
mysqladmin -u root password 'xyz123'

# change root password
mysqladmin -u root -p123456 password 'xyz123'

# check if server is running
mysqladmin -u root -p ping

# check mysql version
mysqladmin -u root -p version

# create database
$ mysqladmin -u root -p create databasename
```

## MySQL Monitor (CLI)
### Logging in
```
# login as root user
$ mysql -u root -p

# login as anonymous user
$ mysql
$ mysql -h localhost

# remote login from different host
# for this to work may need to add "bind-address = 192.168.0.252"
# to /etc/mysql/my.cnf

$ mysql -h 192.168.252 -u root -p
$ mysql -h 192.168.252 -u test -p
```
### Keyboard shortcuts
```
  Up arrow or CTL-P       - Recall previous line
  Down arrow or CTL-N     - Recall next line
  Left arrow or CTL-B     - Move cursor left
  Right arrow or CTL-F    - Move cursor right
  Escape b                - Move backward one word
  Escape f                - Move forward one word
  CTL-A                   - Move cursor to beginning of line
  CTL-E                   - Move cursor to end of line
  CTL-D                   - Delete character under cursor
  Delete                  - Delete character to left of cursor
  Escape D                - Delete word
  CTL-K                   - Erase everything from cursor to end of line

Type \c to clear (cancel) a multi-line statement

mysql> SELECT NOW(),
    -> VERSION(),
    -> \c
mysql>
```

### User Management
```
# change to mysql database
mysql> use mysql;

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



# show current database
mysql> select database();

# change to mysql database
mysql> use mysql;

# create database
# CREATE DATABASE [IF NOT EXISTS] db_name [CHARACTER SET charset] [COLLATE collation];
mysql> create database mydb character set utf8 collate utf8_general_ci;

# Show database creation
mysql> show create database mydb\G







Batch Mode
$ mysql -h host -u user -p < batch-file

OR

mysql> source batch-file
mysql> \. batch-file
Importing Data
- Load table data from (tab delimited) file

mysql> LOAD DATA LOCAL INFILE '/path/file.txt' INTO TABLE table_name;
Exporting Data
- To export tables as csv file use the following:

$ echo "select * from vendors" | mysql -B -uroot -p crashcourse | sed s/\\t/,/g
vendors.csv

- Import into mongodb:

$ mongoimport -d crashcourse -c vendors --type csv --headerline < vendors.csv

Useful Show Commands
- Show databases
mysql> show databases;

- Show currently selected database
mysql> select database();

- Show (current) database tables
mysql> show tables;

- Show structure of database table
mysql> describe table_name;
mysql> show columns from table_name

help show
show status
show create database database_name
show create table table_name
show grants
show errors
show warnings
show table status\G
show table status like 'table_name'\G








