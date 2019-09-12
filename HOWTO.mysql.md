Table of Contents  
=================  
  
      * [MySQL](#mysql)  
      * [MySQL Administration](#mysql-administration)  
      * [MySQL Monitor (CLI)](#mysql-monitor-cli)  
         * [Logging in](#logging-in)  
         * [Keyboard Shortcuts](#keyboard-shortcuts)  
         * [CLI Help](#cli-help)  
         * [Batch Mode](#batch-mode)  
         * [User Management](#user-management)  
         * [Importing Data](#importing-data)  
         * [Exporting Data](#exporting-data)  
         * [Common Commands](#common-commands)  
      * [Relational Database Concepts](#relational-database-concepts)  
         * [Relational Database Design](#relational-database-design)  
            * [Normalization](#normalization)  
            * [Data Relationships](#data-relationships)  
            * [Design Steps](#design-steps)  
               * [First Normal Form (1NF)](#first-normal-form-1nf)  
               * [Second Normal Form (2NF)](#second-normal-form-2nf)  
               * [Third Normal Form (3NF)](#third-normal-form-3nf)  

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
# for this to work may need to add "bind-address = 192.168.0.1"
# to /etc/mysql/my.cnf

$ mysql -h 192.168.0.1 -u root -p
$ mysql -h 192.168.0.1 -u test -p

# log in with all options specified
$ mysql --host=192.168.0.1 --port=57777 --user=test \ 
  --password=test  --database=test
```
### Keyboard Shortcuts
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

### CLI Help
```
# get list of CLI commands
mysql> help
...
List of all MySQL commands:
Note that all text commands must be first on line and end with ';'
?         (\?) Synonym for `help'.
clear     (\c) Clear the current input statement.
connect   (\r) Reconnect to the server. Optional arguments are db and host.
...
status    (\s) Get status information from the server.
...

# get server status
mysql> status

# get help on commands
mysql> help contents
mysql> help data manipulation
mysql> help show
mysql> help show databases
```

### Batch Mode
* Use _Batch mode_ to read in and execute a list of commands from a file
```
$ cat count_users.sql
use mysql;
SELECT count(*) from user;

# from shell
# batch file is count_users.sql
$ mysql -h host -u user -p < <full-path>/count_users.sql 

# from CLI
mysql> source <full-path>/count_users.sql
mysql> \. <full-path>/count_users.sql
```

### User Management
```
# change to mysql database
# mysql database is used to store information about users & MySQL related config/status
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

### Importing Data
```
# Load table data from (tab delimited) file
mysql> LOAD DATA LOCAL INFILE '/path/file.txt' INTO TABLE table_name;
```

### Exporting Data
```
# export tables as CSV file 
# from shell
$ echo "select * from vendors" | mysql -B -uroot -p crashcourse | sed s/\\t/,/g
vendors.csv
```

### Common Commands
```
# show version
mysql> select version();

# show databases
mysql> show databases;

# show currently selected database
mysql> select database();

# change to mysql database
mysql> use mysql;

# show database creation
mysql> show create database mydb\G

# show (current) database tables
mysql> show tables;

# show structure of database table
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
```

## Relational Database Concepts
* A _**Relational Database**_ is just a _collection of data stored in tables_
_with links between the tables_

* Database _**Schema**_ is the set of tables, relationship between tables and 
table structure of those tables in a database.

* A table consists of _**rows and columns**_, both of which hold data

* Each _**table column**_ is assigned a specific data type
  * The data type determines what kind of data the column is allowed to hold
  * Specifying the column data type helps to maintain the integrity of the data

* A _**row is a record in the table**_ - the record is composed of a single set of  
the columns defined for the table.

* The **Primary Key** of a table is a column or set of columns whose value(s)  
_uniquely identify every row in a table_

* _**Foreign Keys(s)**_ in a table is/are column(s) in one table that contains  
the primary key value from another table
  * Foreign keys are used for data integrity 

* Table _**Join**_ is a mechanism used to associate tables when query-ing data  
from tables
  * Used with the **SELECT** statement

### Relational Database Design
#### Normalization
* _**Normalization**_ is a process of reducing data redundancies in a database
* A database before normalization is one that has not been broken down  
logically into smaller, more manageable tables.
* Normalization provides the following benefits to a database
  * Greater overall database organization
  * Reduction of redundant data
  * Data consistency within the database
  * A much more flexible database design
  * A better handle on database security
  * Reinforcement of the concept of referential integrity

* There are a series of rules called _**Normal Forms**_ that help define the  
organization of the database

#### Data Relationships
* Data relationships refers to how data in one table relates to the  
data in another table.

* There are three types of relationships  
  * one-to-one
  * one-to-many
  * many-to-many
  * (a fourth is un-related)

* Avoid defining tables with many-to-many relationships
  * Re-design these types of tables with multiple tables with one-to-many relationships

#### Design Steps
* First step to creating and using a database is to define the database  
structure - i.e. _**database schema**_

* Second step is to identify/create a Primary Key
  * Primary KEY
    * Always has a value.
    * Value never changes
    * Unique value for each row in table
    * Cannot have NULL value

* Third step - proceed with _**Normalization**_ process

##### First Normal Form (1NF)
* Every table in the database must have the following two qualities to be in 1NF
  * Each column must contain only one value
  * No table can have same data repeated across multiple columns
    * if so put repeating column groups into their own table

##### Second Normal Form (2NF)
* Database must already be in First Normal Form (1NF)
* No column should have non-key item that is the same in multiple rows

##### Third Normal Form (3NF)
* Database must already be in Second Normal Form (2NF)
* In each table all non-key columns are mutually independent
  * you know this is not true if changing the value in one table column requires  
    changing the value in another table column)


