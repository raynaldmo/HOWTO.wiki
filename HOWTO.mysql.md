Table of Contents  
=================  
  
   * [Table of Contents](#table-of-contents)  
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
      * [SQL Command Types](#sql-command-types)  
         * [Data Definition Language (DDL)](#data-definition-language-ddl)  
         * [Data Manipulation Language (DML)](#data-manipulation-language-dml)  
         * [Data Query Language (DQL)](#data-query-language-dql)  
         * [Data Control Language (DCL)](#data-control-language-dcl)  
         * [Data Administration Commands](#data-administration-commands)  
         * [Transactional Control Commands](#transactional-control-commands)  
      * [Database Objects](#database-objects)  
         * [Database and Table Names](#database-and-table-names)  
         * [Character Sets](#character-sets)  
         * [Collation](#collation)  
         * [Database](#database)  
            * [Database Level Operations](#database-level-operations)  
         * [Tables](#tables)  
         * [Storage Engines](#storage-engines)  
         * [Data Types](#data-types)  
      * [Integrity Constraints](#integrity-constraints) 
# MySQL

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

## SQL Command Types
* The main SQL command categories are
  * Data Definition Language (DDL)
  * Data Manipulation Language (DML)
  * Data Query Language (DQL)
  * Data Control Language (DCL)
  * Data Administration Commands
  * Transactional Control Commands

### Data Definition Language (DDL)
* Data Definition Language (DDL) enables a database user to create and 
restructure database objects, such as the creation or the deletion of a table
* DDL commands include
```
CREATE TABLE
ALTER TABLE
DROP TABLE
CREATE INDEX
ALTER INDEX
DROP INDEX
CREATE VIEW
DROP VIEW
```

### Data Manipulation Language (DML)
* Data Manipulation Language (DML) is the part of SQL used to manipulate data  
within objects of a relational database.
* The three basic DML commands are
```
INSERT
UPDATE
DELETE
```

### Data Query Language (DQL)
* Data Query Language (DQL) is the most concentrated focus of SQL for modern  
relational database users
* The basic DQL command is ```SELECT```
* The ```SELECT``` command, accompanied by many options and clauses, is used to  
compose queries against a relational database.
* A _**query**_ is an inquiry to the database for information

### Data Control Language (DCL)
* Data control commands in SQL enable you to control access to data within  
the database. These commands are normally used to create objects related to 
user access and also control the distribution of privileges among users.
* Some data control commands are as follows:
```
ALTER PASSWORD
GRANT
REVOKE
CREATE SYNONYM
```
### Data Administration Commands
* Data administration commands enable the user to perform audits and perform  
analyses on operations within the database. They can also be used to help   
analyze system performance.
* Data administration is much more specific to each SQL implementation  
than are those core commands of the SQL language.
* Two general data administration commands are as follows:
```
START AUDIT
STOP AUDIT
```

### Transactional Control Commands
* In addition to the previously introduced categories of commands,  
there are commands that enable the user to manage database transactions:
```
COMMIT          Saves database transactions
ROLLBACK        Undo database transactions
SAVEPOINT       Creates points within groups of transactions in which to ROLLBACK
SET TRANSACTION Places a name on a transaction
```

## Database Objects
* A database object is any defined object in a database that is used to store  
or reference data
* Some examples of database objects are:
  * Tables
  * Views
  * Clusters
  * Sequences
  * Indexes
  * Synonyms
  * (the database itself can also be considered as an object)

### Database and Table Names
* Database and table name case sensitivity depends on host OS
* For UNIX they are case sensitive, for Windows they're case insensitive
* Alias names are case sensitive
* For the most part, column, index names etc. are case insensitive
* **Best practice**
  * Create database names and tables in lowercase

### Character Sets
* MySQL supports multiple _**character sets**_ 
* Character sets can be specified independently at the server, database,  
table, column, or string constant level

### Collation
* Collation (or collating sequence) refers to how characters are sorted  
(from lowest to highest) within the given _**character set**_
* Example
```
ASCII collating sequence, the characters are in the following sequence from
lowest value to highest value:

. . . 0123456789 . . . ABC . . . XYZ . . . abc . . . xyz . . .
```
* Show available character sets and collation
```
SHOW CHARACTER SET;
SHOW COLLATION;
SHOW COLLATION LIKE 'utf8%';
```
* Show current character set and collation:
```
SHOW VARIABLES LIKE 'character\_set\_%';
SHOW VARIABLES LIKE 'collation\_%';
```

* Set character set and collation
```
CHARSET charset
COLLATE collation
```

### Database
#### Database Level Operations
* Switch to a database
```
USE db_name;
```

* Create database
```
CREATE DATABASE [IF NOT EXISTS] db_name [CHARACTER SET charset] [COLLATE collation];

CREATE DATABASE mydb CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
```

* Show database creation
```
SHOW CREATE DATABASE mydb\G
```

* Drop database
```
DROP DATABASE mydb;
```

* Alter database
```
ALTER DATABASE [db_name] [CHARACTER SET charset] [COLLATE collation];
```

### Tables
* Tables are the primary storage objects for data in a relational database
  * In its simplest form, a table consists of row(s) and column(s), both of which hold data
  * A table takes up physical space in a database and can be permanent or temporary

* A table is composed of various columns - with each column having _**attributes**_
  * Attributes are
    * Column name
    * Data type 
    * Constraints - NOT NULL values, primary keys, foreign keys, and unique values

### Storage Engines
* MySQL supports several different types of storage engines used for managing  
different types of tables
* The two most common storage engines are _**InnoDB**_ and _**MyISAM**_
```
SHOW ENGINES\G
*************************** 1. row ***************************
      Engine: InnoDB
     Support: DEFAULT
     Comment: Supports transactions, row-level locking, and foreign keys
Transactions: YES
          XA: YES
  Savepoints: YES
...
*************************** 8. row ***************************
      Engine: MyISAM
     Support: YES
     Comment: MyISAM storage engine
Transactions: NO
          XA: NO
  Savepoints: NO
...
```

### Data Types
* The SQL Standard defines seven general categories of types of data
```
CHARACTER,
NATIONAL CHARACTER,
BINARY,
NUMERIC,
BOOLEAN,
DATETIME,
INTERVAL
```

## Integrity Constraints
* Integrity constraints _**ensure accuracy and consistency of data**_ in a relational
database
* Data integrity is handled in a relational database through the concept of  
_**referential integrity**_

* Many types of integrity constraints play a role in referential integrity (RI)
  * **Primary Key**
    * Primary Key is a column or set of columns whose value(s) uniquely identify  
      every row in a table
    * No two table rows can have the same Primary Key
    * If a record is inserted with an existing Primary Key value, insert will fail  
      and _"Duplicate Key"_ error will be generated

  * **Unique Column (Unique Key)**
    * A Unique Column (also called Unique Key or Unique Index) constraint in a table  
      is similar to Primary Key in that the value in that column for all table rows 
      must have a unique value
    * A Unique Key can be placed on any column and on multiple columns
    * A _"Duplicate Key"_ error will result if a table row is inserted with a column  
      value that is the same the existing Unique Key

  * **Foreign Key**
    * A Foreign Key is a column in one table that contains the Primary Key value  
      from another table
    * _**This linkage defines the relationship between the tables**_
    * A Foreign Key establishes a parent-child relationship between two or more  
      tables
    * Each child table's Foreign Key is the parent table's Primary Key
```
// Example 1

CREATE TABLE posts (
  post_id       INTEGER UNSIGNED  NOT NULL  AUTO_INCREMENT,
  post_title    VARCHAR(50)       NOT NULL,
  post_text     TEXT              NOT NULL,
  post_date     TIMESTAMP         DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (post_id)
) ENGINE=MyISAM

CREATE TABLE comments(
  post_id       INTEGER UNSIGNED  NOT NULL,
  user_id       INTEGER UNSIGNED  NOT NULL,
  post_comment  VARCHAR(255)      NOT NULL,
  comment_date  TIMESTAMP         DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(user_id),
  FOREIGN KEY (post_id) REFERENCES posts (post_id)
) ENGINE=InnoDB

```
* For a value to be inserted for post_id in comments table, a value for post_id
in posts table must exist
* Likewise, for a value to be removed for post_id in the parent table, all corresponding  
values for post_id must be removed from the child table

```
// Example 2

CREATE TABLE parent
(
  par_id    INT NOT NULL,
  PRIMARY KEY (par_id)
) ENGINE = INNODB;

CREATE TABLE child
(
  par_id    INT NOT NULL,
  child_id  INT NOT NULL,
  PRIMARY KEY (par_id, child_id),
  FOREIGN KEY (par_id) REFERENCES parent (par_id)
    ON DELETE CASCADE
    ON UPDATE CASCADE
) ENGINE = INNODB;
```

* The foreign key in this case uses ON DELETE CASCADE to specify that when a row  
is deleted from the parent table, MySQL also should remove child rows with a  
matching par_id value automatically.

* ON UPDATE CASCADE indicates that if a parent row par_id value is changed,  
MySQL also should change any matching par_id values in the child table to the  
new value

* **NOT NULL Constraint**
* This constraint disallows a NULL value in a column
  * NULL is generally the default for a column - this allows a NULL  
    value in the column
  * If NOT NULL is specified, valid data is required in the column

* **Check Constraint**
* CHK constraints check the validity of data entered a into a table column
* Check constraints provide back-end database edits,  
  although edits are commonly found in the front-end application as well
* General edits restrict values that can be entered into columns or objects,
  whether within the database or on a front-end application
* The check constraint is a way of providing another protective layer for the data
