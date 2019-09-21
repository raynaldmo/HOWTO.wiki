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
      * [DML Commands](#dml-commands)  
         * [INSERT command](#insert-command)  
         * [UPDATE command](#update-command)  
         * [DELETE command](#delete-command)  
      * [Queries (DQL)](#queries-dql)  
         * [Basic Retrieval](#basic-retrieval)  
         * [Sorting Data](#sorting-data)  
         * [Filtering Data](#filtering-data)  
            * [Comparison](#comparison)  
            * [BETWEEN (Range)](#between-range)  
            * [IN (Membership)](#in-membership)  
            * [LIKE (Pattern Match)](#like-pattern-match)  
            * [IS NULL](#is-null)  
         * [Wildcard Filtering](#wildcard-filtering)  
         * [Regex Filtering](#regex-filtering)  
         * [Aliases](#aliases)  
            * [Column Aliases](#column-aliases)  
         * [Table Aliases](#table-aliases)  
      * [Query Functions](#query-functions)  
         * [Aggregate Functions](#aggregate-functions)  
            * [COUNT(), SUM() and AVG()](#count-sum-and-avg)  
            * [MAX()](#max)  
   * [What was the largest line item total for order 100 ?](#what-was-the-largest-line-item-total-for-order-100-)  
   * [What was the smallest line item total for order 100 ?](#what-was-the-smallest-line-item-total-for-order-100-)  
   * [How many different products were ordered on order number 100,](#how-many-different-products-were-ordered-on-order-number-100)  
   * [Get total value of all orders, tabulate by OrderNumber](#get-total-value-of-all-orders-tabulate-by-ordernumber)  
      * [Date and Time Manipulation](#date-and-time-manipulation)  
   * [List vendors and the number of products they sell](#list-vendors-and-the-number-of-products-they-sell)  
   * [Show all orders and the grand total of each order](#show-all-orders-and-the-grand-total-of-each-order)  
   * [Show each customer and order date the customer full name and the total cost](#show-each-customer-and-order-date-the-customer-full-name-and-the-total-cost)  
   * [Show customer(s), order number and order date of orders &gt;= 20K;](#show-customers-order-number-and-order-date-of-orders--20k)  
   * [Display for each product the product name and the total sales](#display-for-each-product-the-product-name-and-the-total-sales)  
   * [List all customers that have 40 or more orders](#list-all-customers-that-have-40-or-more-orders)  
   * [Show states on the west coast of U.S. where the total of the orders is greater](#show-states-on-the-west-coast-of-us-where-the-total-of-the-orders-is-greater)  
      * [Multiple Table Queries](#multiple-table-queries)  
         * [Query Joins](#query-joins)  
   * [Show Ingredient List for Irish Stew](#show-ingredient-list-for-irish-stew)  
   * [Show Main course or Dessert recipes](#show-main-course-or-dessert-recipes)  
   * [Show orders for a particular customer (CustomerID 1001)](#show-orders-for-a-particular-customer-customerid-1001)  
   * [Show order information for a particular order (OrderNumber 931)](#show-order-information-for-a-particular-order-ordernumber-931)  
   * [Show orders for a particular date](#show-orders-for-a-particular-date)  
   * [Display all orders, the products in each order, and the amount owed](#display-all-orders-the-products-in-each-order-and-the-amount-owed)  
   * [Show monthly order totals](#show-monthly-order-totals)  
   * [List employees and the customers for whom they booked an order](#list-employees-and-the-customers-for-whom-they-booked-an-order)  
   * [Show vendors and the products they supply us](#show-vendors-and-the-products-they-supply-us)  
   * [Show products and quantity ordered](#show-products-and-quantity-ordered)  
   * [List customers with no bookings](#list-customers-with-no-bookings)  
   * [Display agents who haven’t booked an entertainer.](#display-agents-who-havent-booked-an-entertainer)  
   * [Generate mailing list of customers and vendors](#generate-mailing-list-of-customers-and-vendors)  
   * [Generate list of vendors with products &lt; 20.00 combined with vendors 1,6,10](#generate-list-of-vendors-with-products--2000-combined-with-vendors-1610)  
   * [Multiple where clause version of above](#multiple-where-clause-version-of-above)  
   * [Show count of Customers, Employees, Products and Vendors](#show-count-of-customers-employees-products-and-vendors)  
   * [Display a combined list of customers and entertainers](#display-a-combined-list-of-customers-and-entertainers)  
   * [Find employees with same last name](#find-employees-with-same-last-name)  
   * [Find all products made by vendor(s) who make(s) Trek 9000 Mountain Bike](#find-all-products-made-by-vendors-who-makes-trek-9000-mountain-bike)  
      * [Subqueries](#subqueries)  
   * [Show total number of orders placed by each customer](#show-total-number-of-orders-placed-by-each-customer)  
   * [Show last order date for each customer](#show-last-order-date-for-each-customer)  
   * [List vendors and a count of the products they sell](#list-vendors-and-a-count-of-the-products-they-sell)  
   * [Find customers of who ordered Eagle FS-3 Mountain Bike (ProductNumber 2)](#find-customers-of-who-ordered-eagle-fs-3-mountain-bike-productnumber-2)  
   * [Find customer names of who ordered Eagle FS-3 Mountain Bike (ProductNumber 2)](#find-customer-names-of-who-ordered-eagle-fs-3-mountain-bike-productnumber-2)  
   * [Same as above but use INNER JOIN](#same-as-above-but-use-inner-join)  
   * [List customers and all the details from their last order](#list-customers-and-all-the-details-from-their-last-order)  
   * [Show me recipes that have beef or garlic](#show-me-recipes-that-have-beef-or-garlic)  
   * [Show year and month order totals for each customer](#show-year-and-month-order-totals-for-each-customer)  
      * [Indexes](#indexes)  
         * [Index Types](#index-types)  
            * [Add Index](#add-index)  
            * [Drop Index](#drop-index)  
         * [Index Tips](#index-tips)  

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
* A _**Relational Database**_ is a _collection of data stored in tables_
_with links between the tables_

* A database _**Schema**_ is the set of tables, table structure and the relationship 
between tables in a database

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
  * _**Foreign keys are used for data integrity**_ 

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
* A database object stores or references data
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

## DML Commands
* Data Manipulation Commands include ```INSERT```, ```UPDATE``` and ```DELETE``` commands

### ```INSERT``` command
* Use ```INSERT``` command to add row(s) to a database table
* Two main versions of INSERT statement
  * Use ```VALUES``` keyword
  * Use ```SELECT``` clause to load row(s) of data into target table

* Use ```VALUES``` keyword to insert data
  * All column names must be specified
* Note: If ```PRIMARY KEY``` is set to auto-increment, it can omitted when  
inserting new rows
```
INSERT INTO table (column, ...)
    VALUES ( values [, values... ])
```
* Add new employee to Employees table
```
INSERT INTO Employees
   (EmpFirstName, EmpLastName,
   EmpStreetAddress, EmpCity, EmpState,
   EmpZipCode, EmpAreaCode, EmpPhoneNumber)
VALUES ('Susan', 'Metters',
   '16547 NE 132nd St', 'Woodinville', 'WA',
   '98072', 425, '555-7825');
```
* Add multiple employees to Employees table
```
INSERT INTO Employees
   (EmpFirstName, EmpLastName,
   EmpStreetAddress, EmpCity, EmpState,
   EmpZipCode, EmpAreaCode, EmpPhoneNumber)
VALUES (1011, 'Alaina', 'Hallmark', 'Route 2, Box 203B',
   'Woodinville', 'WA', '98072', 425, '555-2631'),
  (1012, 'Liz', 'Keyser', '13920 S.E. 40th Street',
   'Bellevue', 'WA', '98006', 425, '555-2556');
```

* Use ```SELECT``` clause to insert data
```
INSERT INTO table (column, ...) SELECT clause
```

* Add customer David Smith to Employee table
```
INSERT INTO Employees
   (EmpFirstName, EmpLastName, EmpStreetAddress,
      EmpCity, EmpState, EmpZipCode,
      EmpAreaCode, EmpPhoneNumber)
   SELECT c.CustFirstName,
      c.CustLastName,
      c.CustStreetAddress,
      c.CustCity,
      c.CustState, Customers.CustZipCode,
      c.CustAreaCode,
      c.CustPhoneNumber
   FROM Customers as c
   WHERE (c.CustFirstName = 'David')
   AND (c.CustLastName = 'Smith');
```

* Add new product 'Hot Dog Spinner', retail price = $895, category 'Bike'
```
INSERT INTO Products
(ProductName, RetailPrice, CategoryID)
SELECT 'Hot Dog Spinner' AS ProductName,
895 AS RetailPrice, CategoryID
FROM Categories
WHERE CategoryDescription = 'Bikes'
```

* Archive all orders and order details for orders placed before January 1, 2013.
* Step 1 - Archive data from Orders table
```
INSERT INTO Orders_Archive
   SELECT OrderNumber, OrderDate, ShipDate,
      CustomerID, EmployeeID, OrderTotal
   FROM Orders
   WHERE OrderDate < '2013-01-01';
```
* Step 2 - Archive data from Order_Details table  
    (note use of subquery in WHERE clause
```
INSERT INTO Order_Details_Archive
   SELECT OrderNumber, ProductNumber,
      QuotedPrice, QuantityOrdered
   FROM Order_Details
   WHERE Order_Details.OrderNumber IN
      (SELECT OrderNumber
       FROM Orders
       WHERE Orders.OrderDate < '2013-01-01');
```
### ```UPDATE``` command
* Use ```UPDATE``` command to change the values in one or more columns  
and in one or more rows
* You can put only the target table after the ```UPDATE``` keyword, so if other  
tables are needed subquery must be used that returns the columns
needed to link back to the target table

* Syntax
```
UPDATE table            # only target table is allowed (no JOINs)
SET column=value, ...
[WHERE clause]
[LIMIT n]
```

* Increase retail price by 4 percent for clothing products (category 3)
```
UPDATE Products
SET RetailPrice = RetailPrice * 1.04
WHERE CategoryID = 3;
```

* Same as above but more meaningful filter using subquery
```
UPDATE Products
SET RetailPrice = RetailPrice * 1.04
WHERE CategoryID =
  (select CategoryID
    from Categories
    where CategoryDescription like 'Cloth%');
```

* Update OrderTotals column to Orders table
```
UPDATE Orders
SET OrderTotal =
   (SELECT SUM(QuantityOrdered * QuotedPrice)
   FROM Order_Details
   WHERE Order_Details.OrderNumber =
   Orders.OrderNumber);
```

* Reduce the quoted price by 2 percent for orders shipped more than  
30 days after the order date

* Step 1 - Find all orders shipped more than 30 days after order date
```
select o.OrderNumber,ProductNumber,QuotedPrice,(QuotedPrice * 0.98) as DiscountPrice,
OrderDate,ShipDate
from Orders as o join Order_Details as od
on (o.OrderNumber = od.OrderNumber)
where datediff(ShipDate ,OrderDate) > 30;
+-------------+---------------+-------------+---------------+------------+------------+
| OrderNumber | ProductNumber | QuotedPrice | DiscountPrice | OrderDate  | ShipDate   |
+-------------+---------------+-------------+---------------+------------+------------+
|         291 |             1 |     1140.00 |     1117.2000 | 2012-10-28 | 2012-12-01 |
|         291 |            14 |      133.00 |      130.3400 | 2012-10-28 | 2012-12-01 |
|         291 |            30 |       41.00 |       40.1800 | 2012-10-28 | 2012-12-01 |
....

|         904 |            17 |       45.00 |       44.1000 | 2013-02-22 | 2013-03-27 |
|         904 |            30 |       45.00 |       44.1000 | 2013-02-22 | 2013-03-27 |
|         904 |            38 |      166.00 |      162.6800 | 2013-02-22 | 2013-03-27 |
+-------------+---------------+-------------+---------------+------------+------------+
29 rows in set (0.00 sec)
```

* Step 2 - Check list of order numbers
```
select OrderNumber from Orders
where datediff(ShipDate,OrderDate) > 30;
+-------------+
| OrderNumber |
+-------------+
|         291 |
|         371 |
|         387 |
|         571 |
|         796 |
|         871 |
|         904 |
+-------------+
7 rows in set (0.00 sec)
```

* Step 3 - Perform UPDATE
```
update Order_Details
set QuotedPrice = QuotedPrice * 0.98
where OrderNumber in
  (select OrderNumber from Orders
    where datediff(ShipDate,OrderDate) > 30);

Query OK, 29 rows affected, 6 warnings (0.04 sec)
Rows matched: 29  Changed: 29  Warnings: 6
```

* Step 4 - Check results
```
select o.OrderNumber,ProductNumber,QuotedPrice,OrderDate,ShipDate
from Orders as o join Order_Details as od
on (o.OrderNumber = od.OrderNumber)
where datediff(ShipDate ,OrderDate) > 30;
+-------------+---------------+-------------+------------+------------+
| OrderNumber | ProductNumber | QuotedPrice | OrderDate  | ShipDate   |
+-------------+---------------+-------------+------------+------------+
|         291 |             1 |     1117.20 | 2012-10-28 | 2012-12-01 |
|         291 |            14 |      130.34 | 2012-10-28 | 2012-12-01 |
|         291 |            30 |       40.18 | 2012-10-28 | 2012-12-01 |
...

|         904 |            17 |       44.10 | 2013-02-22 | 2013-03-27 |
|         904 |            30 |       44.10 | 2013-02-22 | 2013-03-27 |
|         904 |            38 |      162.68 | 2013-02-22 | 2013-03-27 |
+-------------+---------------+-------------+------------+------------+
29 rows in set (0.01 sec)
```

### ```DELETE``` command
* Use ``DELETE``` command to delete row(s) to database table
* Syntax
```
DELETE FROM table [WHERE clause]
```

* Delete orders that have a zero order total
* Step 1 - List orders that meet criteria
```
SELECT * FROM orders WHERE OrderTotal = 0;
+-------------+------------+------------+------------+------------+------------+
| OrderNumber | OrderDate  | ShipDate   | CustomerID | EmployeeID | OrderTotal |
+-------------+------------+------------+------------+------------+------------+
|         198 | 2012-10-07 | 2012-10-09 |       1002 |        703 |       0.00 |
|         216 | 2012-10-11 | 2012-10-11 |       1016 |        707 |       0.00 |
|         305 | 2012-10-31 | 2012-11-04 |       1013 |        708 |       0.00 |
...

|         689 | 2013-01-14 | 2013-01-15 |       1015 |        705 |       0.00 |
|         753 | 2013-01-27 | 2013-01-29 |       1013 |        701 |       0.00 |
|         816 | 2013-02-08 | 2013-02-11 |       1011 |        701 |       0.00 |
+-------------+------------+------------+------------+------------+------------+
11 rows in set (0.00 sec)
```

* Step 2 - Perform delete
```
DELETE FROM orders WHERE OrderTotal = 0
Query OK, 11 rows affected (0.02 sec)
```

* Step 3 - Verify
```
SELECT * FROM Orders WHERE OrderTotal = 0;
Empty set (0.00 sec)
```

* Delete all orders that have no items ordered
```
DELETE FROM Orders
WHERE OrderNumber NOT IN
  (SELECT OrderNumber
    FROM Order_Details);
```

* Delete customers who haven’t placed an order
```
DELETE FROM Customers
WHERE CustomerID NOT IN
  (SELECT CustomerID
    FROM Orders);
```

* Delete vendors who do not provide any products
```
DELETE FROM Vendors
WHERE VendorID NOT IN
  (SELECT VendorID
    FROM Product_Vendors);
```

## Queries (DQL)
* **Note:** Databases used in query examples is from book _SQL Queries for Mere Mortals_  
sales database
```
use sales;
show tables;
+---------------------+
| Tables_in_sales     |
+---------------------+
| Categories          |
| Customers           |
| Employees           |
| Order_Details       |
| Orders              |
| Product_Vendors     |
| Products            |
| Vendors             |
| ztblMonths          |
| ztblPriceRanges     |
| ztblPurchaseCoupons |
| ztblSeqNumbers      |
+---------------------+
```

* SELECT Clauses and Their Sequence
```
Clause  Description

SELECT    Columns or expressions to be returned
FROM      Table to retrieve data from	[Only if selecting data from a table]
WHERE     Row-level filtering
GROUP BY  Group specification
HAVING    Group-level filtering
ORDER BY  Output sort order
LIMIT     Number of rows to retrieve

SELECT col1,col2...
FROM table
WHERE  conditions to satisfy
GROUP BY col1,col2
ORDER BY col1, col2
LIMIT [x], y // x is optional skip number
```

### Basic Retrieval
* A _**value expression**_ is a column reference, a literal value, an
arithmetic expression or value created by a _**Query Function**_
```
describe Products;
+--------------------+---------------+------+-----+---------+-------+
| Field              | Type          | Null | Key | Default | Extra |
+--------------------+---------------+------+-----+---------+-------+
| ProductNumber      | int(11)       | NO   | PRI | 0       |       |
| ProductName        | varchar(50)   | YES  |     | NULL    |       |
| ProductDescription | varchar(100)  | YES  |     | NULL    |       |
| RetailPrice        | decimal(15,2) | YES  |     | 0.00    |       |
| QuantityOnHand     | smallint(6)   | YES  |     | 0       |       |
| CategoryID         | int(11)       | YES  | MUL | 0       |       |
+--------------------+---------------+------+-----+---------+-------+

select ProductNumber,ProductName,RetailPrice,QuantityOnHand from Products;
+---------------+---------------------------------------+-------------+----------------+
| ProductNumber | ProductName                           | RetailPrice | QuantityOnHand |
+---------------+---------------------------------------+-------------+----------------+
|             1 | Trek 9000 Mountain Bike               |     1200.00 |              6 |
|             2 | Eagle FS-3 Mountain Bike              |     1800.00 |              8 |
|             3 | Dog Ear Cyclecomputer                 |       75.00 |             20 |
|             4 | Victoria Pro All Weather Tires        |       54.95 |             20 |
|             5 | Dog Ear Helmet Mount Mirrors          |        7.45 |             12 |
|             6 | Viscount Mountain Bike                |      635.00 |              5 |

```

```
describe Product_Vendors;
+----------------+---------------+------+-----+---------+-------+
| Field          | Type          | Null | Key | Default | Extra |
+----------------+---------------+------+-----+---------+-------+
| ProductNumber  | int(11)       | NO   | PRI | 0       |       |
| VendorID       | int(11)       | NO   | PRI | 0       |       |
| WholesalePrice | decimal(15,2) | YES  |     | 0.00    |       |
| DaysToDeliver  | smallint(6)   | YES  |     | 0       |       |
+----------------+---------------+------+-----+---------+-------+

select DISTINCT vendorid from Product_Vendors;
+----------+
| vendorid |
+----------+
|        1 |
|        2 |
|        3 |
|        4 |
|        5 |
|        6 |
|        7 |
|        8 |
|        9 |
|       10 |
+----------+
10 rows in set (0.00 sec)


select count(*) from Product_Vendors;
+----------+
| count(*) |
+----------+
|       90 |
+----------+
1 row in set (0.00 sec)
```

* Combine two or more columns to create/calculate/derive new field/column
```
describe Order_Details;
+-----------------+---------------+------+-----+---------+-------+
| Field           | Type          | Null | Key | Default | Extra |
+-----------------+---------------+------+-----+---------+-------+
| OrderNumber     | int(11)       | NO   | PRI | 0       |       |
| ProductNumber   | int(11)       | NO   | PRI | 0       |       |
| QuotedPrice     | decimal(15,2) | YES  |     | 0.00    |       |
| QuantityOrdered | smallint(6)   | YES  |     | 0       |       |
+-----------------+---------------+------+-----+---------+-------+

select OrderNumber,ProductNumber,QuantityOrdered,QuotedPrice
from Order_Details where OrderNumber=500;
+-------------+---------------+-----------------+-------------+
| OrderNumber | ProductNumber | QuantityOrdered | QuotedPrice |
+-------------+---------------+-----------------+-------------+
|         500 |             1 |               1 |     1200.00 |
|         500 |            11 |               1 |     1650.00 |
|         500 |            21 |               3 |       55.00 |
|         500 |            31 |               1 |       22.00 |
+-------------+---------------+-----------------+-------------+

select OrderNumber,ProductNumber,QuantityOrdered,QuotedPrice,
QuantityOrdered*QuotedPrice as TotalPrice
from Order_Details
where OrderNumber=500;
+-------------+---------------+-----------------+-------------+------------+
| OrderNumber | ProductNumber | QuantityOrdered | QuotedPrice | TotalPrice |
+-------------+---------------+-----------------+-------------+------------+
|         500 |             1 |               1 |     1200.00 |    1200.00 |
|         500 |            11 |               1 |     1650.00 |    1650.00 |
|         500 |            21 |               3 |       55.00 |     165.00 |
|         500 |            31 |               1 |       22.00 |      22.00 |
+-------------+---------------+-----------------+-------------+------------+
```

* In the above example ```QuantityOrdered*QuotedPrice``` is a _**value expression**_  

### Sorting Data
* Sort by using ```ORDER BY``` clause with ```ASC``` or ```DESC``` keyword
* By default sorting is case insensitive
* Use ```BINARY``` keyword for ASCII sorting behavior where uppercase comes before lowercase
  * i.e ```ORDER BY BINARY```

```
select ProductNumber,ProductName
    -> from Products
    -> order by ProductName;
+---------------+---------------------------------------+
| ProductNumber | ProductName                           |
+---------------+---------------------------------------+
|            37 | AeroFlo ATB Wheels                    |
|            30 | Clear Shade 85-T Glasses              |
|            36 | Cosmic Elite Road Warrior Wheels      |
|            38 | Cycle-Doc Pro Repair Stand

...

|            19 | Viscount Tru-Beat Heart Transmitter   |
|            33 | Wonder Wool Cycle Socks               |
|            27 | X-Pro All Weather Tires               |
+---------------+---------------------------------------+
40 rows in set (0.00 sec)
```

### Filtering Data
* ```SELECT``` query rows are filtered using the ```WHERE``` clause
* The SQL Standard defines 18 operator classes (called predicates)
* The basic ones are
  * Comparison, ```BETWEEN```, ```IN```, ```LIKE```,```NOT``` and ```IS NULL```
  * Also can combine operators with ```AND (&&), OR (||) , NOT (!) and XOR```

#### Comparison
* Use one of the six comparison operators to compare one _**value expression**_ to  
another value expression
* Can use BINARY keyword in string comparisons

```
=  equal to
<> not equal to
<  less than
>  greater than
<= less than or equal to
>=  greater than or equal to
```

#### ```BETWEEN``` (Range)
* The BETWEEN predicate lets you test whether the value of a given value  
expression falls within a specified range of values
* You specify the range using two value expressions separated by the ```AND``` keyword

#### ```IN``` (Membership)
* You can test whether the value of a given value expression matches an item
in a given list of values using the ```IN``` predicate

#### ```LIKE``` (Pattern Match)
* The ```LIKE``` predicate allows you to test whether a character string value
expression matches a specified character string pattern

#### ```IS NULL```
* Use the IS NULL predicate to determine whether a value expression evaluates  
to Null

```
// Examples

select ProductName,RetailPrice
from Products
where RetailPrice > 100.00
order by RetailPrice
limit 5;
+----------------------------------+-------------+
| ProductName                      | RetailPrice |
+----------------------------------+-------------+
| Glide-O-Matic Cycling Helmet     |      125.00 |
| King Cobra Helmet                |      139.00 |
| Eagle SA-120 Clipless Pedals     |      139.95 |
| Cosmic Elite Road Warrior Wheels |      165.00 |
| Cycle-Doc Pro Repair Stand       |      166.00 |
+----------------------------------+-------------+

select ProductName,RetailPrice
from Products
where RetailPrice between 50 and 100;
+---------------------------------+-------------+
| ProductName                     | RetailPrice |
+---------------------------------+-------------+
| Dog Ear Cyclecomputer           |       75.00 |
| Victoria Pro All Weather Tires  |       54.95 |
| Kryptonite Advanced 2000 U-Lock |       50.00 |
| Shinoman Dura-Ace Headset       |       67.50 |
| Dog Ear Aero-Flow Floor Pump    |       55.00 |
| Pro-Sport 'Dillo Shades         |       82.00 |
| Ultra-Pro Rain Jacket           |       85.00 |
| StaDry Cycling Pants            |       69.00 |
+---------------------------------+-------------+
8 rows in set (0.00 sec)

// Above query is the same as 
select ProductName,RetailPrice
from Products
where RetailPrice >= 50 and RetailPrice <= 100;

select ProductNumber,ProductName,RetailPrice,QuantityOnHand
from Products
where ProductName = 'Eagle FS-3 Mountain Bike';
+---------------+--------------------------+-------------+----------------+
| ProductNumber | ProductName              | RetailPrice | QuantityOnHand |
+---------------+--------------------------+-------------+----------------+
|             2 | Eagle FS-3 Mountain Bike |     1800.00 |              8 |
+---------------+--------------------------+-------------+----------------+
1 row in set (0.00 sec)
```

```
describe Employees;
+------------------+-------------+------+-----+---------+-------+
| Field            | Type        | Null | Key | Default | Extra |
+------------------+-------------+------+-----+---------+-------+
| EmployeeID       | int(11)     | NO   | PRI | NULL    |       |
| EmpFirstName     | varchar(25) | YES  |     | NULL    |       |
| EmpLastName      | varchar(25) | YES  |     | NULL    |       |
| EmpStreetAddress | varchar(50) | YES  |     | NULL    |       |
| EmpCity          | varchar(30) | YES  |     | NULL    |       |
| EmpState         | varchar(2)  | YES  |     | NULL    |       |
| EmpZipCode       | varchar(10) | YES  | MUL | NULL    |       |
| EmpAreaCode      | smallint(6) | YES  | MUL | 0       |       |
| EmpPhoneNumber   | varchar(8)  | YES  |     | NULL    |       |
| EmpBirthDate     | date        | YES  |     | NULL    |       |
+------------------+-------------+------+-----+---------+-------+
10 rows in set (0.00 sec)


select EmployeeID,EmpFirstName,EmpLastName,EmpBirthDate
from Employees
limit 5;
+------------+--------------+-------------+--------------+
| EmployeeID | EmpFirstName | EmpLastName | EmpBirthDate |
+------------+--------------+-------------+--------------+
|        701 | Ann          | Patterson   | 1958-03-18   |
|        702 | Mary         | Thompson    | 1990-06-21   |
|        703 | Matt         | Berg        | 1964-11-02   |
|        704 | Carol        | Viescas     | 1987-12-23   |
|        705 | Kirk         | DeGrasse    | 1985-10-05   |
+------------+--------------+-------------+--------------+
5 rows in set (0.00 sec)

select EmployeeID,EmpFirstName,EmpLastName,EmpBirthDate  from Employees
where EmpBirthDate is NULL;
Empty set (0.00 sec)
```

```
select VendName,VendCity
from Vendors
where VendCity in ('Ballard','Bellevue','Redmond');
+------------------------+----------+
| VendName               | VendCity |
+------------------------+----------+
| Shinoman, Incorporated | Bellevue |
| Nikoma of America      | Ballard  |
| Kona, Incorporated     | Redmond  |
+------------------------+----------+
3 rows in set (0.00 sec)


select VendName,VendWebPage from Vendors where VendWebPage is not NULL;
+------------------------+---------------------------------+
| VendName               | VendWebPage                     |
+------------------------+---------------------------------+
| Shinoman, Incorporated | #http://www.shinoman.com/#      |
| Viscount               | #http://www.viscountbikes.com/# |
| Nikoma of America      | #http://www.nikomabikes.com/#   |
| ProFormance            | #http://www.ProFormBikes.com/#  |
| Kona, Incorporated     | #http://www.konabikes.com/#     |
| Armadillo Brand        | #http://www.DilloBikes.com/#    |
+------------------------+---------------------------------+
6 rows in set (0.00 sec)
```

```
SELECT EngagementNumber, ContractPrice, StartDate, EndDate
FROM Engagements
WHERE StartDate <= CAST('2012-10-31' As DATE)
AND EndDate >= CAST('2012-10-01' As DATE);
+------------------+---------------+------------+------------+
| EngagementNumber | ContractPrice | StartDate  | EndDate    |
+------------------+---------------+------------+------------+
|               16 |       1550.00 | 2012-10-02 | 2012-10-06 |
|               17 |        530.00 | 2012-09-29 | 2012-10-02 |
|               19 |        365.00 | 2012-09-29 | 2012-10-05 |

....

|               44 |       1925.00 | 2012-10-22 | 2012-10-26 |
|               45 |        530.00 | 2012-10-21 | 2012-10-28 |
|               46 |       1400.00 | 2012-10-28 | 2012-11-05 |
+------------------+---------------+------------+------------+
23 rows in set (0.01 sec)
```

### Wildcard Filtering
* Use ```LIKE``` and ```NOT LIKE``` in ```WHERE``` clause
* Use ```%``` to match strings
* Use underscore ```_``` to match a single character

```
select ProductNumber,ProductName
from Products
where ProductName like 'Eagle%';
+---------------+------------------------------+
| ProductNumber | ProductName                  |
+---------------+------------------------------+
|             2 | Eagle FS-3 Mountain Bike     |
|            14 | Eagle SA-120 Clipless Pedals |
+---------------+------------------------------+
2 rows in set (0.00 sec)


select ProductNumber,ProductName
from Products
where ProductName like '%Bike%';
+---------------+---------------------------------------+
| ProductNumber | ProductName                           |
+---------------+---------------------------------------+
|             1 | Trek 9000 Mountain Bike               |
|             2 | Eagle FS-3 Mountain Bike              |
|             6 | Viscount Mountain Bike                |
|             7 | Viscount C-500 Wireless Bike Computer |
|            11 | GT RTS-2 Mountain Bike                |
+---------------+---------------------------------------+
5 rows in set (0.01 sec)


select ProductNumber,ProductName
from Products
where ProductName not like '%Bike%' and ProductName not like '%Helmet%';
+---------------+-------------------------------------+
| ProductNumber | ProductName                         |
+---------------+-------------------------------------+
|             3 | Dog Ear Cyclecomputer               |
|             4 | Victoria Pro All Weather Tires      |
|             8 | Kryptonite Advanced 2000 U-Lock     |

....
|            38 | Cycle-Doc Pro Repair Stand          |
|            39 | Road Warrior Hitch Pack             |
|            40 | Ultimate Export 2G Car Rack         |
+---------------+-------------------------------------+
31 rows in set (0.01 sec)
```

### Regex Filtering
* Use ```REGEXP``` keyword in ```WHERE``` clause

```
Meta-characters
---------------
\\f	Form feed
\\n	Line feed
\\r	Carriage return
\\t	Tab
\\v	Vertical tab

Character Classes
-----------------
[:alnum:]	Any letter or digit, (same as [a-zA-Z0-9])
[:alpha:]	Any letter (same as [a-zA-Z])
[:blank:]	Space or tab (same as [\\t ])
[:cntrl:]	ASCII control characters (ASCII 0 through 31 and 127)
[:digit:]	Any digit (same as [0-9])
[:graph:]	Same as [:print:] but excludes space
[:lower:]	Any lowercase letter (same as [a-z])
[:print:]	Any printable character
[:punct:]	Any character that is neither in [:alnum:] nor [:cntrl:]
[:space:]	Any whitespace character including the space (same as [\\f\\n\\r\\t\\v ])
[:upper:]	Any uppercase letter (same as [A-Z])
[:xdigit:]	Any hexadecimal digit (same as [a-fA-F0-9])

Repetition Metacharacters
---------------------------
*	0 or more matches
+	1 or more matches (equivalent to {1,})
?	0 or 1 match (equivalent to {0,1})
{n}	Specific number of matches
{n,}	No less than a specified number of matches
{n,m}	Range of matches (m not to exceed 255)

```

```
// Examples

SELECT prod_name
FROM products
WHERE prod_name REGEXP '1000'
ORDER BY prod_name;

SELECT prod_name
FROM products
WHERE prod_name REGEXP '[1-5] Ton'
ORDER BY prod_name;

SELECT prod_name
FROM products
WHERE prod_name REGEXP '[[:digit:]]{4}'
ORDER BY prod_name;

SELECT prod_name
FROM products
WHERE prod_name REGEXP '\\([0-9] sticks?\\)'
ORDER BY prod_name;

SELECT prod_name
FROM products
WHERE prod_name REGEXP '^[0-9\\.]'
ORDER BY prod_name;
```

### Aliases
* Aliases give you a shorthand way of expressing a column, expression,    
table, or function name
* Use ```AS``` keyword to denote an alias

#### Column Aliases
* Rename CustFirstName and CustLastName

```
SELECT CustFirstName AS "First Name", CustLastName AS "Last Name" 
FROM customers limit 3;
+------------+-----------+
| First Name | Last Name |
+------------+-----------+
| Suzanne    | Viescas   |
| William    | Thompson  |
| Gary       | Hallmark  |
+------------+-----------+
```

* ```AS``` keyword is optional - the above query could also be written as
```
SELECT CustFirstName "First Name", CustLastName "Last Name" 
FROM customers limit 3;
```
* Rename RetailPrice*QuantityOnHand calculation as TotalValue 

```
SELECT ProductNumber,ProductName,RetailPrice*QuantityOnHand AS TotalValue 
FROM Products WHERE ProductNumber=25;
+---------------+-------------------+------------+
| ProductNumber | ProductName       | TotalValue |
+---------------+-------------------+------------+
|            25 | King Cobra Helmet |    4170.00 |
+---------------+-------------------+------------+
```
* Column aliases _can't_ be used in ```WHERE```, ```USING``` or ```ON``` clauses but _can_ be
used in ```ORDER BY```, ```HAVING``` and ```GROUP BY``` clauses

### Table Aliases
* Use an alias as a shorthand for a table name
* As with column name alias the ```AS``` keyword is optional
```
SELECT e.EmployeeID AS id, e.EmpCity as City, e.EmpState AS State 
FROM Employees AS e ORDER BY e.EmpState LIMIT 3;
+-----+-------------+-------+
| id  | City        | State |
+-----+-------------+-------+
| 705 | San Antonio | TX    |
| 708 | Bellevue    | WA    |
| 703 | Tacoma      | WA    |
+-----+-------------+-------+
```
* Check if any employees have the same last name
* Table alias is required here in order to distinguish between two instances  
of the same table
* (Uses ```INNER JOIN```)
```
SELECT e1.EmployeeID,e1.EmpFirstName,e1.EmpLastName 
FROM Employees e1, Employees e2 
WHERE (e1.EmpLastName = e2.EmpLastName) AND (e1.EmployeeID != e2.EmployeeID);
+-----+--------------+-------------+
| id  | EmpFirstName | EmpLastName |
+-----+--------------+-------------+
| 707 | Kathryn      | Patterson   |
| 706 | David        | Viescas     |
| 704 | Carol        | Viescas     |
| 701 | Ann          | Patterson   |
+-----+--------------+-------------+
```

## Query Functions
* Query functions are keywords used to manipulate values within columns  
for output purposes.
* A function is a command normally used in conjunction with a column name  
or expression that processes the incoming data to produce a result

### Aggregate Functions
* Aggregate functions operate on a set of rows to calculate and return a  
single value
* Use aggregate functions to summarize data
```
COUNT() Returns the number of rows in a column
SUM()	  Returns the sum of a column’s values
AVG()	  Returns a column’s average value
MAX()	  Returns a column’s highest value
MIN()	  Returns a column’s lowest value
```
#### ```COUNT()```, ```SUM()``` and ```AVG()```

* Show the total number of employees that live in Washington state
```
SELECT COUNT(*) as TotalWashingtonEmployees  # count(*) counts null values too
FROM Employees
WHERE EmpState = 'WA'
+--------------------------+
| TotalWashingtonEmployees |
+--------------------------+
|                        7 |
+--------------------------+
1 row in set (0.00 sec)
```

* Use ```DISTINCT``` clause to remove rows that have identical values in the column(s)  
selected for output in the query

* Show customers who have placed at least one order
  * Using ```DISTINCT``` causes the customer name to appear only once though customer may  
    have placed multiple orders
```
SELECT DISTINCT c.CustomerID,CustFirstName,CustLastName 
FROM customers c 
JOIN orders on c.CustomerID = orders.CustomerID;        
+------------+---------------+--------------+
| CustomerID | CustFirstName | CustLastName |
+------------+---------------+--------------+
|       1001 | Suzanne       | Viescas      |
|       1002 | William       | Thompson     |
|       1003 | Gary          | Hallmark     |
|       1004 | Robert        | Brown        |
|       1005 | Dean          | McCrae       |

```
* Show count of unique states customers live in

```
SELECT COUNT(DISTINCT CustState) AS NumberOfKnownStates FROM Customers;
+---------------------+
| NumberOfKnownStates |
+---------------------+
|                  4  |
+---------------------+
```

* How much is our current inventory worth?
```
SELECT SUM(RetailPrice * QuantityOnHand) AS TotalInventoryValue
FROM Products;
+---------------------+
| TotalInventoryValue |
+---------------------+
|            85685.00 |
+---------------------+
1 row in set (0.00 sec)
```

* What is the average item total for order 64 ?
```
SELECT AVG(QuotedPrice * QuantityOrdered) AS AverageItemTotal
FROM Order_Details
WHERE OrderNumber = 64;
+------------------+
| AverageItemTotal |
+------------------+
|      1056.687500 |
+------------------+
1 row in set (0.00 sec)
```

#### ```MAX()```
* Use ```MAX()``` aggregate function to find largest value
* ```MAX()``` function can process any type of data, and the value it returns depends  
on the data it processes

1. Character strings
The value that MAX returns is based on the collating sequence/character set used

2. Numbers
MAX() returns the largest number.

3. DATETIME
MAX() evaluates dates and times in chronological order and returns the most
recent (or latest) date or time.

# What was the largest line item total for order 100 ?

SELECT MAX(QuotedPrice * QuantityOrdered) AS LargestItemTotal
FROM Order_Details
WHERE OrderNumber = 100;
+------------------+
| LargestItemTotal |
+------------------+
|          3300.00 |
+------------------+
1 row in set (0.00 sec


- Use MIN() aggregate function to find smallest value
- Like MAX(), MIN() can process any type of data, and the value it returns depends
on the data it processes.


# What was the smallest line item total for order 100 ?

SELECT MIN(QuotedPrice * QuantityOrdered) AS LargestItemTotal
FROM Order_Details
WHERE OrderNumber = 100;
+------------------+
| LargestItemTotal |
+------------------+
|            39.00 |
+------------------+
1 row in set (0.00 sec)


- When selecting other columns along with aggregate function,
to get useful output group the results (using GROUP BY) or filter
the result (using WHERE clause).

# How many different products were ordered on order number 100,
and what was the total cost of that order ?
(filter with WHERE clause)

SELECT OrderNumber,COUNT(DISTINCT ProductNumber) AS TotalProductsPurchased,
SUM(QuotedPrice * QuantityOrdered) AS OrderAmount
FROM Order_Details
WHERE OrderNumber = 100;
+-------------+------------------------+-------------+
| OrderNumber | TotalProductsPurchased | OrderAmount |
+-------------+------------------------+-------------+
|         100 |                      5 |     3844.68 |
+-------------+------------------------+-------------+
1 row in set (0.00 sec)


# Get total value of all orders, tabulate by OrderNumber
(group results)

SELECT OrderNumber,COUNT(DISTINCT ProductNumber) AS TotalProductsPurchased,
SUM(QuotedPrice * QuantityOrdered) AS OrderAmount
FROM Order_Details
GROUP BY OrderNumber
LIMIT 3
+-------------+------------------------+-------------+
| OrderNumber | TotalProductsPurchased | OrderAmount |
+-------------+------------------------+-------------+
|           1 |                      7 |    12751.85 |
|           2 |                      2 |      816.00 |
|           3 |                      8 |    11912.45 |
+-------------+------------------------+-------------+
3 rows in set (0.00 sec)

Text Functions
 Text-Manipulation
-----------------
Left()      Returns characters from left of string
Length()    Returns the length of a string
Locate()    Finds a substring within a string
Lower()     Converts string to lowercase
LTrim()     Trims white space from left of string
Right()     Returns characters from right of string
RTrim()     Trims white space from right of string
Soundex()   Returns a string’s SOUNDEX value
SubString() Returns characters from within a string
Upper()     Converts string to uppercase
Concat()    Concatenate strings

SELECT vend_name, UPPER(vend_name) AS vend_name_upcase
FROM vendors
ORDER BY vend_name;

SELECT cust_name, cust_contact
FROM customers
WHERE SOUNDEX(cust_contact) = SOUNDEX('Y Lie');

SELECT CONCAT(RTRIM(vend_name), ' (', RTRIM(vend_country), ')')
AS Vendor
FROM vendors
ORDER BY vend_name

SELECT CONCAT(last_name,', ', first_name) Name,
       CONCAT(SUBSTR(emp_id,1,3),'-',
       SUBSTR(emp_id,4,2),'-',
       SUBSTR(emp_id,6,4)) AS Id
FROM employee_tbl;


Numeric Functions
Numeric Manipulation
----------------------
Function	Description
Abs()   Returns a number’s absolute value
Cos()   Returns the trigonometric cosine of a specified angle
Exp()   Returns the exponential value of a specific number
Mod()   Returns the remainder of a division operation
Pi()    Returns the value of pi
Rand()  Returns a random number
Sin()   Returns the trigonometric sine of a specified angle
Sqrt()  Returns the square root of a specified number
Tan()   Returns the trigonometric tangent of a specified angle

Type Conversion
Type Conversion Functions
--------------------------
Cast(expression as type)
Convert(expression, type)

- type can be:
BINARY[(N)], CHAR[(N)], DATE, DATETIME, DECIMAL[(M[,D])]
SIGNED [INTEGER], TIME, UNSIGNED [INTEGER]

SELECT emp_id, CAST(emp_id as unsigned)
FROM employee_tbl;

Date Functions
Date Types
-----------

DATE        YYYY-MM-DD (2001-01-01)
TIME        hh:mm:ss (06:00:00)
DATETIME    YYYY-MM-DD hh:mm:ss (2001-01-01 01:00:00)
TIMESTAMP   YYYY-MM-DD hh:mm:ss (2001-01-01 01:00:00)
YEAR(sz)    YYYY or YY

Date and Time Manipulation
--------------------------
AddDate()     Add to a date (days, weeks, and so on)
AddTime()     Add to a time (hours, minutes, and so on)
CurDate()     Returns the current date
CurTime()     Returns the current time
Date()        Returns the date portion of a date time
DateDiff()    Calculates the difference between two dates
Date_Add()    Highly flexible date arithmetic function
Date_Format() Returns a formatted date or time string
Day()         Returns the day portion of a date
DayOfWeek()   Returns the day of week for a date
Hour()        Returns the hour portion of a time
Minute()      Returns the minute portion of a time
Month()       Returns the month portion of a date
Now()         Returns the current date and time
Second()      Returns the second portion of a time
Time()        Returns the time portion of a date time
Year()        Returns the year portion of a date

SELECT cust_id, order_num
FROM orders
WHERE order_date = '2005-09-01';   # May not always work b/c time is not
                                   # specified
SELECT cust_id, order_num
FROM orders
WHERE DATE(order_date) = '2005-09-01';

SELECT cust_id, order_num
FROM orders
WHERE YEAR(order_date) = 2005 AND MONTH(order_date) = 9;

SELECT emp_id, date_hire, DATE_ADD(date_hire, INTERVAL 1 DAY)
FROM employee_pay_tbl;

SELECT e.emp_id, last_name, first_name,
date_format(date_hire,'%m/%d/%Y') as hire_date, position,
salary,pay_rate
FROM employee_tbl AS e, employee_pay_tbl AS p
WHERE e.emp_id = p.emp_id
ORDER BY last_name;

## Grouping Data
* The ```GROUP BY``` clause groups rows of data into a single row 
* The rows are grouped by specified column(s)
* ```GROUP BY``` is almost always used with an aggregate function - 
```COUNT(), SUM(), AVG(), MAX(), MIN()```
* _**The aggregate functions operate on the grouped row of data**_
  * For example the ```COUNT()``` function shows how many rows are in a group
* For ```GROUP BY``` output to be useful columns and expressions in the  
```SELECT``` statement should be included in the ```GROUP BY``` clause with the  
exception of aggregate columns

* List vendors and the number of products they sell
```
SELECT v.VendorID,VendName, COUNT(pv.VendorID) AS Products
FROM Vendors AS v 
JOIN Product_Vendors AS pv on (v.VendorID = pv.VendorID)
GROUP BY v.VendorID,v.VendName;
+----------+------------------------+----------+
| VendorID | VendName               | Products |
+----------+------------------------+----------+
|        1 | Shinoman, Incorporated |        3 |
|        2 | Viscount               |        6 |
|        3 | Nikoma of America      |        5 |
|        4 | ProFormance            |        3 |
|        5 | Kona, Incorporated     |        1 |
|        6 | Big Sky Mountain Bikes |       22 |
|        7 | Dog Ear                |        9 |
|        8 | Sun Sports Suppliers   |        5 |
|        9 | Lone Star Bike Supply  |       30 |
|       10 | Armadillo Brand        |        6 |
+----------+------------------------+----------+
10 rows in set (0.00 sec)
```
* Show all orders and the grand total of each order
```
SELECT o.OrderNumber,o.OrderDate,SUM(od.QuotedPrice*od.QuantityOrdered) as OrderTotal
FROM Orders as o 
JOIN Order_Details as od on (o.OrderNumber = od.OrderNumber)
GROUP BY o.OrderNumber,o.OrderDate;
+-------------+------------+------------+
| OrderNumber | OrderDate  | OrderTotal |
+-------------+------------+------------+
|           1 | 2012-09-01 |   12751.85 |
|           2 | 2012-09-01 |     816.00 |
|           3 | 2012-09-01 |   11912.45 |

....

|         942 | 2013-02-28 |    3878.50 |
|         943 | 2013-02-28 |    2059.50 |
|         944 | 2013-02-28 |    7768.90 |
+-------------+------------+------------+
933 rows in set (0.02 sec)
```

* Show each customer full name and order date and the total cost  
of items ordered on each date
```
SELECT concat(c.CustFirstName, ' ', c.CustLastName) AS CustFullName,
o.OrderDate, SUM(od.QuotedPrice*od.QuantityOrdered) AS TotalCost
FROM (Customers as c INNER JOIN Orders as o ON (c.CustomerID = o.CustomerID))
INNER JOIN Order_Details as od ON (o.OrderNumber = od.OrderNumber)
GROUP BY c.CustFirstName, c.CustLastName, o.OrderDate;

+-----------------+------------+-----------+
| CustFullName    | OrderDate  | TotalCost |
+-----------------+------------+-----------+
| Alaina Hallmark | 2012-09-02 |   4699.98 |
| Alaina Hallmark | 2012-09-14 |   4433.95 |
| Alaina Hallmark | 2012-09-18 |    353.25 |
| Alaina Hallmark | 2012-09-21 |   3951.90 |

...

| Zachary Ehrlich  | 2013-02-05 |   5759.60 |
| Zachary Ehrlich  | 2013-02-08 |    401.58 |
| Zachary Ehrlich  | 2013-02-24 |  10665.90 |
| Zachary Ehrlich  | 2013-02-28 |   7395.75 |
+------------------+------------+-----------+
847 rows in set (0.04 sec)
```

* Show customer(s), order number and order date of orders >= 20K;
```
SELECT concat(c.CustFirstName, ' ', c.CustLastName) AS CustFullName,
o.OrderNumber,o.OrderDate, sum(od.QuotedPrice*od.QuantityOrdered) AS TotalCost
FROM (Customers as c 
INNER JOIN Orders as o ON (c.CustomerID = o.CustomerID))
INNER JOIN Order_Details as od ON (o.OrderNumber = od.OrderNumber)
GROUP BY c.CustFirstName, c.CustLastName, o.OrderNumber, o.OrderDate
HAVING TotalCost > 20000
ORDER BY c.CustLastName;
+----------------+-------------+------------+-----------+
| CustFullName   | OrderNumber | OrderDate  | TotalCost |
+----------------+-------------+------------+-----------+
| Robert Brown   |          39 | 2012-09-07 |  20221.75 |
| Manuela Seidel |         165 | 2012-10-02 |  21674.63 |
+----------------+-------------+------------+-----------+
2 rows in set (0.04 sec)
```

* Display for each product the product name and the total sales
```
SELECT p.ProductName,sum(od.QuotedPrice*od.QuantityOrdered) as TotalSales
FROM Products as p 
JOIN Order_Details as od on (p.ProductNumber = od.ProductNumber)
GROUP BY p.ProductName;
+---------------------------------------+------------+
| ProductName                           | TotalSales |
+---------------------------------------+------------+
| AeroFlo ATB Wheels                    |   75458.25 |
| Clear Shade 85-T Glasses              |   14581.35 |
| Cosmic Elite Road Warrior Wheels      |   63803.85 |

....

| Viscount Tru-Beat Heart Transmitter   |   17720.41 |
| Wonder Wool Cycle Socks               |    6326.24 |
| X-Pro All Weather Tires               |    6911.04 |
+---------------------------------------+------------+
38 rows in set (0.04 sec)
```

### Filtering Grouped Data
* The ```HAVING``` clause is used in conjunction with the ```GROUP BY``` clause  
and is used to filter ```GROUP BY``` output
* ```HAVING``` is to ```GROUP BY``` as ```WHERE``` is to ```SELECT```

* Syntax
```
SELECT col1, col2
FROM table1, table2
WHERE CONDITIONS
GROUP BY col1, col2
HAVING CONDITIONS
ORDER BY col1, col2
```

* List all customers that have 40 or more orders
```
SELECT c.CustomerID,c.CustFirstName,c.CustLastName,count(o.CustomerID) as
TotalOrders 
FROM Customers as c 
JOIN Orders as o on(c.CustomerID = o.CustomerID)
GROUP BY c.CustomerID
HAVING TotalOrders >= 40;
+------------+---------------+--------------+-------------+
| CustomerID | CustFirstName | CustLastName | TotalOrders |
+------------+---------------+--------------+-------------+
|       1001 | Suzanne       | Viescas      |          44 |
|       1002 | William       | Thompson     |          40 |
|       1005 | Dean          | McCrae       |          40 |
|       1014 | Sam           | Abolrous     |          41 |
|       1017 | Manuela       | Seidel       |          44 |
|       1021 | Estella       | Pundt        |          42 |
|       1024 | Mark          | Rosales      |          41 |
|       1025 | Maria         | Patterson    |          41 |
+------------+---------------+--------------+-------------+
8 rows in set (0.00 sec)
```

* Show states on the west coast of U.S. where the total of the orders is greater  
than $800k
```
SELECT c.CustState, SUM(od.QuantityOrdered * od.QuotedPrice) AS SumOfOrders
FROM Customers as c
INNER JOIN Orders as o
ON c.CustomerID = o.CustomerID)
INNER JOIN Order_Details as od
ON o.OrderNumber = od.OrderNumber
WHERE c.CustState IN ('WA', 'OR', 'CA')
GROUP BY c.CustState
HAVING SUM(od.QuantityOrdered * od.QuotedPrice) > 1000000;
-----------+-------------+
| CustState | SumOfOrders |
+-----------+-------------+
| CA        |   900168.30 |
| WA        |  1724744.87 |
+-----------+-------------+
2 rows in set (0.01 sec)
```

### Group Rollup
* The ```ROLLUP``` clause is used to get an aggregate total
* Adding a ```WITH ROLLUP``` to GROUP BY _**will add a row**_ at the end of the query  
result set
  * A NULL value will be displayed for each non-aggregate column
  * A grand total will be displayed for the aggregate column

* Show number of products from each vendor - _without_ ```ROLLUP```
```
SELECT VendorID, COUNT(*) AS Products FROM Product_Vendors GROUP BY VendorID;
+----------+----------+
| VendorID | Products |
+----------+----------+
|        1 |        3 |
|        2 |        6 |
|        3 |        5 |
|        4 |        3 |
|        5 |        1 |
|        6 |       22 |
|        7 |        9 |
|        8 |        5 |
|        9 |       30 |
|       10 |        6 |
+----------+----------+
10 rows in set (0.00 sec)
```

* Show number of products from each vendor - _with_ ```ROLLUP```
```
SELECT VendorID, COUNT(*) AS Products FROM Product_Vendors GROUP BY VendorID WITH ROLLUP;
+----------+----------+
| VendorID | Products |
+----------+----------+
|        1 |        3 |
|        2 |        6 |
|        3 |        5 |
|        4 |        3 |
|        5 |        1 |
|        6 |       22 |
|        7 |        9 |
|        8 |        5 |
|        9 |       30 |
|       10 |        6 |
|     NULL |       90 |  <==== Total product count
+----------+----------+
11 rows in set (0.00 sec)
```

* Show average pay rate and salary for each city - with ```ROLLUP```
```
SELECT city, zip, AVG(pay_rate), ROUND(AVG(salary),2)
FROM employee_tbl e 
INNER JOIN employee_pay_tbl p
WHERE e.emp_id = p.emp_id
GROUP BY city, zip WITH ROLLUP;
```

## Multiple Table Queries
* To understand how to extract data from multiple tables, _**it's useful to**_  
_**understand set operations**_
* The three most common _**set operations**_ are
  * **Intersection**
  * Used to find the common elements in two or more different sets
    * “List all students _**and**_ the classes for which they are currently enrolled.”
    * “Show recipes that contain both lamb _**and**_ rice.”
    * “Show me the customers who ordered both bicycles _**and**_ helmets.”
  * **Difference**
  * Used to find items that are in one set but not another
    * “Show recipes that contain lamb but _**not**_ contain rice.”
    * “Show customers who ordered a bicycle but _**not**_ a helmet.”
  * **Union**
  * Used to combine two or more similar sets
    * “Show me all the recipes that contain either lamb _**or**_ rice.”
    * “Show customers who ordered either a bicycle _**or**_ a helmet.”
    * “List the names and addresses for both staff and students.”

* To implement the above set operations in SQL, ```SELECT``` is used 
with ```INNER JOIN```, ```OUTER JOIN``` or ```UNION``` clause

* For set _**Intersection**_ use ```INNER JOIN``` clause
* For set _**Difference**_ use ```OUTER JOIN``` clause
* For set _**Union**_ use ```UNION``` clause

### Query Joins
* A _**Join**_ combines two or more tables to retrieve data from multiple tables
* Tables are joined by matching rows that have the same column values
* The column values are normally PRIMARY and FOREIGN key values

- A join that combines each row of each table with each row in every other
table to produce all possible combinations is known as the “cartesian product.”

- Given these two tables

Table t1:     Table t2:
+----+----+   +----+----+
| i1 | c1 |   | i2 | c2 |
+----+----+   +----+----+
|  1 | a  |   |  2 | c  |
|  2 | b  |   |  3 | b  |
|  3 | c  |   |  4 | a  |
+----+----+   +----+----+

- The following SELECT will produce 9 rows of results.
- Each row of t1 is joined with each row of t2 and since there is no filter
condition (i.e. where clause) all rows (3 x 3) are displayed
(cartesian product)

SELECT * FROM t1 JOIN t2;

+----+----+----+----+
| i1 | c1 | i2 | c2 |
+----+----+----+----+
|  1 | a  |  2 | c  |
|  2 | b  |  2 | c  |
|  3 | c  |  2 | c  |
|  1 | a  |  3 | b  |
|  2 | b  |  3 | b  |
|  3 | c  |  3 | b  |
|  1 | a  |  4 | a  |
|  2 | b  |  4 | a  |
|  3 | c  |  4 | a  |
+----+----+----+----+

Join Types
- There are essentially three JOIN types

1. Inner Join - used to find the common items in two or more tables
(SET INTERSECTION)

// Example problems solved using INNER JOIN
"Show customers and employees who live in the same city.” (JOIN on the city name.)

“List customers and the entertainers they booked.” (JOIN on the engagement number.)

“Find agents and entertainers who live in the same ZIP Code.” (JOIN on the ZIP Code.)

“Show students and their teachers who have the same first name.” (JOIN on the first name.)

“Find bowlers who are on the same team.” (JOIN on the team ID.)

“Display all the ingredients for recipes that contain carrots.” (JOIN on the ingredient ID.)

2. Outer Join - used to find items that are in one table but not
another.
(SET DIFFERENCE)

An inner join shows only rows where a match can be found in both tables.
An outer join shows matches, too, but can also show rows in one table that
have no match in the other table.

Columns in rows where there is no match are shown as NULL.

Two kinds of outer joins are LEFT and RIGHT joins.

LEFT JOIN identifies rows in the left table that are not matched by the right
table.

i.e.  “Which values are missing?”

RIGHT JOIN is the same except that the roles of the tables are reversed.

Table t1:     Table t2:
+----+----+   +----+----+
| i1 | c1 |   | i2 | c2 |
+----+----+   +----+----+
|  1 | a  |   |  2 | c  |
|  2 | b  |   |  3 | b  |
|  3 | c  |   |  4 | a  |
+----+----+   +----+----+

SELECT t1.*, t2.* FROM t1 LEFT JOIN t2 ON t1.i1 = t2.i2;

+----+----+------+------+
| i1 | c1 | i2   | c2   |
+----+----+------+------+
|  1 | a  | NULL | NULL |
|  2 | b  |    2 | c    |
|  3 | c  |    3 | b    |
+----+----+------+------+

A RIGHT JOIN is like a LEFT JOIN with the roles of the tables reversed.
These two statements are equivalent:

SELECT t1.*, t2.* FROM t1 LEFT JOIN t2 ON t1.i1 = t2.i2;
SELECT t1.*, t2.* FROM t2 RIGHT JOIN t1 ON t1.i1 = t2.i2;

- To find UN-MATCHED rows in t2 based on key values i1 and i2

SELECT t1.*, t2.* FROM t1 LEFT JOIN t2 ON t1.i1 = t2.i2
WHERE t2.i2 IS NULL;

+----+----+------+------+
| i1 | c1 | i2   | c2   |
+----+----+------+------+
|  1 | a  | NULL | NULL |
+----+----+------+------+

- Or simply

SELECT t1.* FROM t1 LEFT JOIN t2 ON t1.i1 = t2.i2
WHERE t2.i2 IS NULL;

+----+----+
| i1 | c1 |
+----+----+
|  1 | a  |
+----+----+

// Example problems solved using OUTER JOIN
“Show me customers who do not live in the same city as any employees.”
(OUTER JOIN on the city name.)

“List customers and the entertainers they did not book.”
(OUTER JOIN on the engagement number.)

“Find agents who are not in the same ZIP Code as any entertainer.”
(OUTER JOIN on the ZIP Code.)

“Show students who do not have the same first name as any teachers.”
(OUTER JOIN on the first name.)

“Find bowlers who have an average of 150 or higher who have never bowled a game below 125.”
(OUTER JOIN on the bowler ID from two different tables.)

“Display all the ingredients for recipes that do not have carrots.”
(OUTER JOIN on the recipe ID.)


3. Union - use this to combine two or more similar sets (tables):


4. Self joins
Inner Join
- Inner Join syntax

SELECT table1.col1, table2.col2...
FROM table1 JOIN table2
USING (col1, [col2],..);

SELECT table1.col1, table2.col2...
FROM table1 JOIN table2
ON (table1.colx = table2.colx);

SELECT table1.col1, table2.col2...
FROM table1, table2
WHERE table1.colx = table2.colx;

SELECT table1.col1, table2.col2...
FROM table1, table2 [, table3 ]
WHERE (table1.colx = table2.colx)
[ AND (table1.coly = table3.coly )]

SELECT table1.col1, table2.col2, [,table3 ]
FROM table1 JOIN table2 JOIN [, table3 ]
WHERE (table1.colx = table2.colx)
[ AND (table1.coly = table3.coly) ]

- Given these two tables

Table t1:     Table t2:
+----+----+   +----+----+
| i1 | c1 |   | i2 | c2 |
+----+----+   +----+----+
|  1 | a  |   |  2 | c  |
|  2 | b  |   |  3 | b  |
|  3 | c  |   |  4 | a  |
+----+----+   +----+----+

SELECT t1.*, t2.* FROM t1 INNER JOIN t2 WHERE t1.i1 = t2.i2;
SELECT t1.*, t2.* FROM t1 CROSS JOIN t2 WHERE t1.i1 = t2.i2;
SELECT t1.*, t2.* FROM t1 JOIN t2 WHERE t1.i1 = t2.i2;
SELECT t1.*, t2.* FROM t1, t2 WHERE t1.i1 = t2.i2;

+----+----+----+----+
| i1 | c1 | i2 | c2 |
+----+----+----+----+
|  2 | b  |  2 | c  |
|  3 | c  |  3 | b  |
+----+----+----+----+

// Examples

# Show Ingredient List for Irish Stew

select r.RecipeID,r.RecipeTitle,i.IngredientName
from Recipes as r join Recipe_Ingredients as ri join Ingredients as i
where (r.RecipeID = ri.RecipeID)
and (ri.IngredientID = i.IngredientID)
and (RecipeTitle = 'Irish Stew');
+----------+-------------+----------------+
| RecipeID | RecipeTitle | IngredientName |
+----------+-------------+----------------+
|        1 | Irish Stew  | Beef           |
|        1 | Irish Stew  | Onion          |
|        1 | Irish Stew  | Potato         |
|        1 | Irish Stew  | Carrot         |
|        1 | Irish Stew  | Water          |
|        1 | Irish Stew  | Guinness Beer  |
+----------+-------------+----------------+
6 rows in set (0.00 sec)

# Show Main course or Dessert recipes

select r.RecipeTitle,rc.RecipeClassDescription as Category
from Recipes as r join Recipe_Classes as rc
where (r.RecipeClassID = rc.RecipeClassID)
and rc.RecipeClassDescription in ('Main Course','Dessert');
+-------------------------------------------------------+-------------+
| RecipeTitle                                           | Category    |
+-------------------------------------------------------+-------------+
| Irish Stew                                            | Main course |
| Fettuccini Alfredo                                    | Main course |
| Pollo Picoso                                          | Main course |
| Roast Beef                                            | Main course |
| Huachinango Veracruzana (Red Snapper, Veracruz style) | Main course |
| Tourtière (French-Canadian Pork Pie)                  | Main course |
| Salmon Filets in Parchment Paper                      | Main course |
| Trifle                                                | Dessert     |
| Coupe Colonel                                         | Dessert     |
+-------------------------------------------------------+-------------+


# Show orders for a particular customer (CustomerID 1001)

select c.CustomerID, c.CustFirstName, c.CustLastName, o.OrderNumber,
o.OrderDate, od.ProductNumber, p.ProductName
from Customers c, Orders o, Order_Details as od, Products p
where c.CustomerID = o.CustomerID
and
o.OrderNumber = od.OrderNumber
and
od.ProductNumber = p.ProductNumber
and
c.CustomerID = 1001
order by o.OrderDate desc;

+------------+---------------+--------------+-------------+------------+
| CustomerID | CustFirstName | CustLastName | OrderNumber | OrderDate  | ...
+------------+---------------+--------------+-------------+------------+
|       1001 | Suzanne       | Viescas      |         931 | 2013-02-27 |
|       1001 | Suzanne       | Viescas      |         931 | 2013-02-27 |
|       1001 | Suzanne       | Viescas      |         898 | 2013-02-21 |


# Show order information for a particular order (OrderNumber 931)

select o.OrderNumber, o.OrderDate, c.CustomerID, c.CustFirstName,
c.CustLastName, od.ProductNumber, p.ProductName
from Customers c, Orders o, Order_Details as od, Products p
where o.OrderNumber = od.OrderNumber
and
o.CustomerID = c.CustomerID
and
od.ProductNumber = p.ProductNumber
and
o.OrderNumber = 931;

+-------------+------------+------------+---------------+--------------+ ...
| OrderNumber | OrderDate  | CustomerID | CustFirstName | CustLastName | ...
+-------------+------------+------------+---------------+--------------+ ...
|         931 | 2013-02-27 |       1001 | Suzanne       | Viescas      | ...
|         931 | 2013-02-27 |       1001 | Suzanne       | Viescas      | ...
+-------------+------------+------------+---------------+--------------+ ...


# Show orders for a particular date

select distinct o.OrderNumber, o.OrderDate, c.CustomerID,
c.CustFirstName, c.CustLastName, od.ProductNumber, p.ProductName
from Customers c, Orders o, Order_Details as od, Products p
where o.OrderNumber = od.OrderNumber
and o.CustomerID = c.CustomerID
and od.ProductNumber = p.ProductNumber
and year(o.OrderDate) = 2012
and month(o.OrderDate) = 9
order by day(o.OrderDate), c.CustomerID;
+-------------+------------+------------+---------------+--------------+---------------+
| OrderNumber | OrderDate  | CustomerID | CustFirstName | CustLastName | ProductNumber |
+-------------+------------+------------+---------------+--------------+---------------+
|           7 | 2012-09-01 |       1001 | Suzanne       | Viescas      |            27 |
|           2 | 2012-09-01 |       1001 | Suzanne       | Viescas      |            27 |
|           2 | 2012-09-01 |       1001 | Suzanne       | Viescas      |            40 |
|           7 | 2012-09-01 |       1001 | Suzanne       | Viescas      |            14 |
|           3 | 2012-09-01 |       1002 | William       | Thompson     |            21 |
|           3 | 2012-09-01 |       1002 | William       | Thompson     |             6 |
|           3 | 2012-09-01 |       1002 | William       | Thompson     |            26 |
|           3 | 2012-09-01 |       1002 | William       | Thompson     |            11 |
|           3 | 2012-09-01 |       1002 | William       | Thompson     |            31 |
|           3 | 2012-09-01 |       1002 | William       | Thompson     |            16 |
|           3 | 2012-09-01 |       1002 | William       | Thompson     |            36 |
|           3 | 2012-09-01 |       1002 | William       | Thompson     |             1 |


# Display all orders, the products in each order, and the amount owed
for each product, in order number sequence.

select o.OrderNumber,o.OrderDate,p.ProductName,od.QuantityOrdered as Qty,
QuotedPrice as Price,(od.QuotedPrice * od.QuantityOrdered) as Total
from Orders o, Order_Details od, Products p
where o.OrderNumber = od.OrderNumber
and
od.ProductNumber = p.ProductNumber
order by o.OrderNumber limit 10;

+-------------+------------+-----------------------------------+------+---------+---------+
| OrderNumber | OrderDate  | ProductName                       | Qty  | Price   | Total   |
+-------------+------------+-----------------------------------+------+---------+---------+
|           1 | 2012-09-01 | Trek 9000 Mountain Bike           |    2 | 1200.00 | 2400.00 |
|           1 | 2012-09-01 | Viscount Mountain Bike            |    3 |  635.00 | 1905.00 |
|           1 | 2012-09-01 | GT RTS-2 Mountain Bike            |    4 | 1650.00 | 6600.00 |
|           1 | 2012-09-01 | ProFormance ATB All-Terrain Pedal |    1 |   28.00 |   28.00 |
|           1 | 2012-09-01 | Dog Ear Aero-Flow Floor Pump      |    3 |   55.00 |  165.00 |
|           1 | 2012-09-01 | Glide-O-Matic Cycling Helmet      |    5 |  121.25 |  606.25 |
|           1 | 2012-09-01 | Ultimate Export 2G Car Rack       |    6 |  174.60 | 1047.60 |
|           2 | 2012-09-01 | X-Pro All Weather Tires           |    4 |   24.00 |   96.00 |
|           2 | 2012-09-01 | Ultimate Export 2G Car Rack       |    4 |  180.00 |  720.00 |
|           3 | 2012-09-01 | Trek 9000 Mountain Bike           |    5 | 1164.00 | 5820.00 |
+-------------+------------+-----------------------------------+------+---------+---------+
10 rows in set (0.00 sec)


# Show monthly order totals

select Year(OrderDate) as Year, Month(OrderDate) as Month, count(*) as Orders
from Orders
group by Year, Month
order by Year desc, Month asc;

  +------+-------+--------+
| Year | Month | Orders |
+------+-------+--------+
| 2013 |     1 |    185 |
| 2013 |     2 |    161 |
| 2012 |     9 |    163 |
| 2012 |    10 |    147 |
| 2012 |    11 |    145 |
| 2012 |    12 |    143 |
+------+-------+--------+
6 rows in set (0.00 sec)


# List employees and the customers for whom they booked an order

select e.EmployeeID, e.EmpLastName, o.OrderNumber, o.CustomerID, c.CustLastName
from Employees as e, Orders as o, Customers as c
where e.EmployeeID = o.EmployeeID
and o.CustomerID = c.CustomerID
order by e.EmpLastName,c.CustomerID;

+------------+-------------+-------------+------------+--------------+
| EmployeeID | EmpLastName | OrderNumber | CustomerID | CustLastName |
+------------+-------------+-------------+------------+--------------+
|        703 | Berg        |         154 |       1001 | Viescas      |
|        703 | Berg        |           2 |       1001 | Viescas      |
|        703 | Berg        |         107 |       1001 | Viescas      |

...

|        706 | Viescas     |         632 |       1001 | Viescas      |
|        706 | Viescas     |         444 |       1002 | Thompson     |
|        704 | Viescas     |         924 |       1002 | Thompson     |
|        706 | Viescas     |         942 |       1002 | Thompson     |
+------------+-------------+-------------+------------+--------------+

# Show vendors and the products they supply us

select v.VendorID,v.VendName,pv.ProductNumber
from Vendors as v JOIN Product_Vendors as pv
on v.VendorID = pv.VendorID
order by v.VendName;

+----------+------------------------+---------------+
| VendorID | VendName               | ProductNumber |
+----------+------------------------+---------------+
|       10 | Armadillo Brand        |            22 |
|       10 | Armadillo Brand        |            25 |
|       10 | Armadillo Brand        |            30 |

...

|        2 | Viscount               |            18 |
|        2 | Viscount               |            19 |
|        2 | Viscount               |            37 |
+----------+------------------------+---------------+
90 rows in set (0.00 sec)


# Show products and quantity ordered

select ProductNumber,ProductName,count(ProductNumber) as Ordered
from Products join Order_Details using (ProductNumber)
group by ProductNumber;

+---------------+---------------------------------------+---------+
| ProductNumber | ProductName                           | Ordered |
+---------------+---------------------------------------+---------+
|             1 | Trek 9000 Mountain Bike               |     527 |
|             2 | Eagle FS-3 Mountain Bike              |      19 |
|             3 | Dog Ear Cyclecomputer                 |      12 |

...

|            38 | Cycle-Doc Pro Repair Stand            |     114 |
|            39 | Road Warrior Hitch Pack               |     109 |
|            40 | Ultimate Export 2G Car Rack           |     102 |
+---------------+---------------------------------------+---------+
38 rows in set (0.00 sec)


Outer Join
- Outer Join syntax

SELECT table1.col1, table2.col2...
FROM table1 LEFT OUTER JOIN table2
ON table1.colx = table2.colx
[WHERE table1.coly is NULL]

# List customers with no bookings

select c.CustomerID,c.CustFirstName,c.CustLastName,en.EngagementNumber
from Customers as c left join Engagements as en on (c.CustomerID = en.CustomerID)
where en.EngagementNumber is null;
+------------+---------------+--------------+------------------+
| CustomerID | CustFirstName | CustLastName | EngagementNumber |
+------------+---------------+--------------+------------------+
|      10008 | Darren        | Gehring      |             NULL |
|      10011 | Joyce         | Bonnicksen   |             NULL |
+------------+---------------+--------------+------------------+
2 rows in set (0.00 sec)

# Display agents who haven’t booked an entertainer.

select a.AgentID,a.AgtFirstName,a.AgtLastName,
en.EngagementNumber,en.EntertainerID
from Agents as a left outer join Engagements as en on (a.AgentID = en.AgentID)
where en.EngagementNumber is NULL;

+---------+--------------+-------------+------------------+---------------+
| AgentID | AgtFirstName | AgtLastName | EngagementNumber | EntertainerID |
+---------+--------------+-------------+------------------+---------------+
|       9 | Daffy        | Dumbwit     |             NULL |          NULL |
+---------+--------------+-------------+------------------+---------------+
1 row in set (0.00 sec)
Union
- A UNION lets you select the rows from two or more similar result sets and
combine them into a single result set

- A UNION interleaves the rows from one result set with the rows from another
result set. You define each result set by writing a SELECT statement that can
include not only a complex JOIN in the FROM clause but also WHERE, HAVING,
and GROUP BY clauses. You then link them with the UNION keyword.

- Each SELECT statements in the UNION must produce the same number of output
columns and each corresponding column must be a "comparable" or same data type

- A UNION combines table rows whereas a JOIN combines table columns

# Generate mailing list of customers and vendors

SELECT concat(c.CustLastName, ' ', c.CustFirstName) AS MailingName,
c.CustStreetAddress as Address, c.CustCity as City, c.CustState as State,
c.CustZipCode as ZipCode
FROM Customers as c
UNION
SELECT v.VendName,v.VendStreetAddress,v.VendCity,v.VendState,v.VendZipCode
FROM Vendors as v
order by MailingName;

+------------------------+-----------------------------+--------------+-------+---------+
| MailingName            | Address                     | City         | State | ZipCode |
+------------------------+-----------------------------+--------------+-------+---------+
| Abolrous Sam           | 611 Alpine Drive            | Palm Springs | CA    | 92263   |
| Armadillo Brand        | 12330 Side Road Lane        | Dallas       | TX    | 75137   |
| Big Sky Mountain Bikes | Glacier Bay South           | Anchorage    | AK    | 99209   |

# Generate list of vendors with products < 20.00 combined with vendors 1,6,10

select VendorID,ProductNumber,WholesalePrice,'Price < 20' as Filter
from Product_Vendors where WholesalePrice <= 20.00
union
select VendorID,ProductNumber,WholesalePrice,'VendorID' as Filter
from Product_Vendors
where VendorID in (1,6,10)  order by VendorID;

+----------+---------------+----------------+------------+
| VendorID | ProductNumber | WholesalePrice | Filter     |
+----------+---------------+----------------+------------+
|        1 |            12 |          14.51 | VendorID   |
|        1 |            12 |          14.51 | Price < 20 |
|        1 |            17 |          27.79 | VendorID   |

....

|       10 |            34 |          19.32 | Price < 20 |
|       10 |            31 |          16.90 | Price < 20 |
|       10 |            22 |          63.55 | VendorID   |
+----------+---------------+----------------+------------+
57 rows in set (0.01 sec)

# Multiple where clause version of above

select VendorID,ProductNumber,WholesalePrice
from Product_Vendors
where WholesalePrice <= 20.00 or VendorID in (1,6,10)
order by VendorID;
+----------+---------------+----------------+
| VendorID | ProductNumber | WholesalePrice |
+----------+---------------+----------------+
|        1 |            17 |          27.79 |
|        1 |            13 |          41.68 |
|        1 |            12 |          14.51 |

.....

# Show count of Customers, Employees, Products and Vendors

SELECT 'Customers' TYPE, COUNT(*) as Count FROM Customers
UNION
SELECT 'Employees' TYPE, COUNT(*) as Count FROM Employees
UNION
SELECT 'Products' TYPE, COUNT(*) as Count FROM Products
UNION
SELECT 'Vendors' Type,COUNT(*) as Count from Vendors;
ORDER BY 2
+-----------+-------+
| TYPE      | Count |
+-----------+-------+
| Employees |     8 |
| Vendors   |    10 |
| Customers |    31 |
| Products  |    40 |
+-----------+-------+
4 rows in set (0.00 sec)

# Display a combined list of customers and entertainers

select concat(c.CustFirstName,' ',c.CustLastName) as Name,'Customer' as Type
from Customers as c
union
select EntStageName, 'Entertainer' as Type
from Entertainers
order by Name;
+--------------------------+-------------+
| Name                     | Type        |
+--------------------------+-------------+
| Carol Peacock Trio       | Entertainer |
| Carol Viescas            | Customer    |
| Caroline Coie Cuartet    | Entertainer |

....

Self Join
- Self joins are useful when all the data you want to retrieve resides
in one table, but you must somehow compare records in the table to other
records in the table.

# Find employees with same last name

select e1.EmployeeID,e1.EmpFirstName,e1.EmpLastName
from Employees as e1 join Employees as e2
on (e1.EmpLastName = e2.EmpLastName)
and (e1.EmpFirstName <> e2.EmpFirstName)
order by e1.EmpLastName;
+------------+--------------+-------------+
| EmployeeID | EmpFirstName | EmpLastName |
+------------+--------------+-------------+
|        701 | Ann          | Patterson   |
|        707 | Kathryn      | Patterson   |
|        704 | Carol        | Viescas     |
|        706 | David        | Viescas     |
+------------+--------------+-------------+
4 rows in set (0.00 sec)


# Find all products made by vendor(s) who make(s) Trek 9000 Mountain Bike

select pv1.VendorID,pv1.ProductNumber,p.ProductName
from Product_Vendors as pv1
join Product_Vendors as pv2
on (pv1.VendorID = pv2.VendorID)
join Products as p on (p.ProductNumber = pv1.ProductNumber)
where (pv2.ProductNumber = 1);
+----------+---------------+-----------------------------------+
| VendorID | ProductNumber | ProductName                       |
+----------+---------------+-----------------------------------+
|        4 |             1 | Trek 9000 Mountain Bike           |
|        4 |            15 | ProFormance Toe-Klips 2G          |
|        4 |            16 | ProFormance ATB All-Terrain Pedal |
|        9 |             1 | Trek 9000 Mountain Bike           |
|        9 |             2 | Eagle FS-3 Mountain Bike          |

....

|        9 |            37 | AeroFlo ATB Wheels                |
|        9 |            38 | Cycle-Doc Pro Repair Stand        |
|        9 |            40 | Ultimate Export 2G Car Rack       |
+----------+---------------+-----------------------------------+
33 rows in set (0.01 sec)
Non-Equi Join

SELECT employee_tbl.emp_id, employee_pay_tbl.date_hire
FROM employee_tbl, employee_pay_tbl
where employee_tbl.emp_id != employee_pay_tbl.emp_id;

## Subqueries
- Types of subqueries

1. Row subquery - an embedded SELECT expression that returns more than one
column and no more than one row
(Most database systems don't support Row subqueries)

2. Table subquery — an embedded SELECT expression that returns one or more
columns and zero to many rows. Usually embedded in WHERE clause

3. Scalar subquery — an embedded SELECT expression that returns only one column
and no more than one row. Usually embedded in SELECT clause
Subquery Column Expressions
# Show total number of orders placed by each customer
(scalar subquery)

 SELECT Customers.CustFirstName,Customers.CustLastName,
    (SELECT COUNT(*)
     FROM Orders
     WHERE Orders.CustomerID = Customers.CustomerID) AS CountOfOrders
     FROM Customers;
+---------------+--------------+---------------+
| CustFirstName | CustLastName | CountOfOrders |
+---------------+--------------+---------------+
| Suzanne       | Viescas      |            44 |
| William       | Thompson     |            40 |
| Gary          | Hallmark     |            35 |

....

| Kirk          | DeGrasse     |            35 |
| Luke          | Patterson    |            33 |
| Jeffrey       | Tirekicker   |             0 |
+---------------+--------------+---------------+
28 rows in set (0.00 sec)


# Show last order date for each customer
(scalar subquery)

SELECT CustFirstName,CustLastName,
  (SELECT MAX(OrderDate)
    FROM Orders
    WHERE Customers.CustomerID = Orders.CustomerID) AS LastOrderDate
FROM Customers
order by CustLastName;
+---------------+--------------+---------------+
| CustFirstName | CustLastName | LastOrderDate |
+---------------+--------------+---------------+
| Sam           | Abolrous     | 2013-02-28    |
| Joyce         | Bonnicksen   | 2013-02-28    |
| Robert        | Brown        | 2013-02-26    |

....

- Show products and the latest date each product was ordered
(scalar sub-query)

SELECT Products.ProductNumber, Products.ProductName,
  (SELECT max(Orders.OrderDate)
    FROM Orders INNER JOIN Order_Details ON (Orders.OrderNumber = Order_Details.OrderNumber)
    WHERE (Order_Details.ProductNumber = Products.ProductNumber))
AS LastOrder FROM Products;
+---------------+---------------------------------------+------------+
| ProductNumber | ProductName                           | LastOrder  |
+---------------+---------------------------------------+------------+
|             1 | Trek 9000 Mountain Bike               | 2013-02-28 |
|             2 | Eagle FS-3 Mountain Bike              | 2013-02-22 |
|             3 | Dog Ear Cyclecomputer                 | 2013-01-31 |
|             4 | Victoria Pro All Weather Tires        | NULL       |

....


# List vendors and a count of the products they sell

SELECT VendName,
   (SELECT COUNT(*)
   FROM Product_Vendors
   WHERE Product_Vendors.VendorID =
      Vendors.VendorID)
AS VendProductCount
FROM Vendors
ORDER BY VendName
+------------------------+------------------+
| VendName               | VendProductCount |
+------------------------+------------------+
| Armadillo Brand        |                6 |
| Big Sky Mountain Bikes |               22 |
| Dog Ear                |                9 |

....
Subquery as Filters
- A subquery used in where clause (as a filter) in some cases can replace a
join operation by indirectly linking data between the tables based on one or
more conditions

- To formulate a SELECT with subqueries, write separate queries
first and then combine with subquery(ies) in single SELECT statement

# Find customers of who ordered Eagle FS-3 Mountain Bike (ProductNumber 2)

select OrderNumber from Order_Details where ProductNumber = 2;
+-------------+
| OrderNumber |
+-------------+
|           6 |
|         105 |
|         111 |

.......

|         854 |
|         862 |
|         902 |
+-------------+
19 rows in set (0.00 sec)

select CustomerID
from Orders
where OrderNumber in (6,105,111,854,862,902)
+------------+
| CustomerID |
+------------+
|       1014 |
|       1005 |
|       1021 |
|       1004 |
|       1010 |
|       1006 |
+------------+
6 rows in set (0.00 sec)

- Combine above two select queries into a single query
(table sub-query)

select distinct CustomerID
from Orders
where OrderNumber IN (SELECT OrderNumber
                    FROM Order_Details
                    WHERE ProductNumber = 2);
+------------+
| CustomerID |
+------------+
|       1004 |
|       1005 |
|       1006 |
 ....

|       1024 |
|       1026 |
|       1027 |
+------------+
15 rows in set (0.01 sec)

# Find customer names of who ordered Eagle FS-3 Mountain Bike (ProductNumber 2)
(table subquery)

select CustomerID,concat(CustFirstName,' ',CustLastName) as CustomerName
from Customers
where CustomerID in (select CustomerID
                      from Orders
                      where OrderNumber in (select OrderNumber
                                            from Order_Details
                                            where ProductNumber = 2));
+------------+------------------+
| CustomerID | CustomerName     |
+------------+------------------+
|       1004 | Robert Brown     |
|       1005 | Dean McCrae      |
|       1006 | John Viescas     |

.....

|       1024 | Mark Rosales     |
|       1026 | Kirk DeGrasse    |
|       1027 | Luke Patterson   |
+------------+------------------+
15 rows in set (0.00 sec)


# Same as above but use INNER JOIN
(much more flexible)

select c.CustomerID,concat(c.CustFirstName,' ',c.CustLastName) as CustomerName,
p.ProductName,o.OrderDate
from Customers as c join Orders as o on (c.CustomerID = o.CustomerID)
join Order_Details as od on (o.OrderNumber = od.OrderNumber)
join Products as p on (p.ProductNumber = od.ProductNumber)
where p.ProductName = 'Eagle FS-3 Mountain Bike'
order by c.CustLastName;
+------------+------------------+--------------------------+------------+
| CustomerID | CustomerName     | ProductName              | OrderDate  |
+------------+------------------+--------------------------+------------+
|       1014 | Sam Abolrous     | Eagle FS-3 Mountain Bike | 2012-09-01 |
|       1014 | Sam Abolrous     | Eagle FS-3 Mountain Bike | 2012-10-22 |
|       1004 | Robert Brown     | Eagle FS-3 Mountain Bike | 2012-11-13 |

....

|       1017 | Manuela Seidel   | Eagle FS-3 Mountain Bike | 2012-09-28 |
|       1018 | David Smith      | Eagle FS-3 Mountain Bike | 2012-11-10 |
|       1006 | John Viescas     | Eagle FS-3 Mountain Bike | 2013-02-22 |
+------------+------------------+--------------------------+------------+
19 rows in set (0.02 sec)

# List customers and all the details from their last order

SELECT concat(Customers.CustFirstName,' ',Customers.CustLastName) as Name,
Orders.OrderNumber,Orders.OrderDate, Products.ProductName,Order_Details.QuantityOrdered
FROM ((Customers JOIN Orders ON Customers.CustomerID = Orders.CustomerID)
JOIN Order_Details ON Orders.OrderNumber = Order_Details.OrderNumber)
JOIN Products ON Products.ProductNumber = Order_Details.ProductNumber
WHERE Orders.OrderDate = (SELECT MAX(OrderDate)
                          FROM Orders AS O2 WHERE O2.CustomerID = Customers.CustomerID)
order by Customers.CustLastName;
+------------------+-------------+------------+---------------------------------------+-----------------+
| Name             | OrderNumber | OrderDate  | ProductName                           | QuantityOrdered |
+------------------+-------------+------------+---------------------------------------+-----------------+
| Sam Abolrous     |         937 | 2013-02-28 | Trek 9000 Mountain Bike               |               6 |
| Sam Abolrous     |         937 | 2013-02-28 | Viscount C-500 Wireless Bike Computer |               3 |

.....
Subquery Predicates
- "Quantified predicates" ANY, ALL, SOME can be used as filter condition

# Show me recipes that have beef or garlic
(use ANY predicate)

SELECT Recipes.RecipeTitle
FROM Recipes
WHERE Recipes.RecipeID IN
   (SELECT Recipe_Ingredients.RecipeID
   FROM Recipe_Ingredients
   WHERE Recipe_Ingredients.IngredientID = ANY
     (SELECT Ingredients.IngredientID
     FROM Ingredients
     WHERE Ingredients.IngredientName
     IN ('Beef', 'Garlic')))

+--------------------+
| RecipeTitle        |
+--------------------+
| Irish Stew         |
| Garlic Green Beans |
| Pollo Picoso       |
| Roast Beef         |
| Asparagus          |
+--------------------+
5 rows in set (0.00 sec)

- Join version

select distinct r.RecipeTitle
from Recipes as r join Recipe_Ingredients as ri on (r.RecipeID = ri.RecipeID)
join Ingredients as i on (i.IngredientID = ri.IngredientID)
where i.IngredientName in ('Beef','Garlic');
+----------+--------------------+
| RecipeID | RecipeTitle        |
+----------+--------------------+
|        1 | Irish Stew         |
|        4 | Garlic Green Beans |
|        6 | Pollo Picoso       |
|        9 | Roast Beef         |
|        9 | Roast Beef         |
|       12 | Asparagus          |
+----------+--------------------+
6 rows in set (0.00 sec)


- Find all accessories that are priced greater than any clothing item
(use ALL predicate)

SELECT Products.ProductName,
   Products.RetailPrice, Categories.CategoryDescription
FROM Products
INNER JOIN Categories
ON Products.CategoryID
   = Categories.CategoryID
WHERE Categories.CategoryDescription =
   'Accessories'
AND Products.RetailPrice > ALL
   (SELECT Products.RetailPrice
   FROM Products
   INNER JOIN Categories
   ON Products.CategoryID =
      Categories.CategoryID
   WHERE Categories.CategoryDescription =
      'Clothing');
+----------------------------------+-------------+---------------------+
| ProductName                      | RetailPrice | CategoryDescription |
+----------------------------------+-------------+---------------------+
| Viscount CardioSport Sport Watch |      179.00 | Accessories         |
| King Cobra Helmet                |      139.00 | Accessories         |
| Glide-O-Matic Cycling Helmet     |      125.00 | Accessories         |
| Cycle-Doc Pro Repair Stand       |      166.00 | Accessories         |
+----------------------------------+-------------+---------------------+
4 rows in set (0.00 sec)


- Find all customers who ordered a bicycle
(use EXISTS predicate)

SELECT Customers.CustomerID,
   Customers.CustFirstName,
   Customers.CustLastName
FROM Customers
WHERE EXISTS
   (SELECT *
   FROM (Orders
   INNER JOIN Order_Details
   ON Orders.OrderNumber =
      Order_Details.OrderNumber)
   INNER JOIN Products
   ON Products.ProductNumber =
      Order_Details.ProductNumber
   WHERE Products.CategoryID = 2
   AND Orders.CustomerID =
      Customers.CustomerID)
ORDER BY Customers.CustLastName;

+------------+---------------+--------------+
| CustomerID | CustFirstName | CustLastName |
+------------+---------------+--------------+
|       1014 | Sam           | Abolrous     |
|       1020 | Joyce         | Bonnicksen   |
|       1004 | Robert        | Brown        |

.....
Subquery INSERT

INSERT INTO TABLE_NAME [ (COLUMN1 [, COLUMN2 ]) ]
    SELECT [ *|COLUMN1 [, COLUMN2 ]
    FROM TABLE1 [, TABLE2 ]
    [ WHERE VALUE OPERATOR ]


- Insert into table all employees who make more thant
employee 220984332

create temporary table rich_employees(
  emp_id varchar(10) not null,
  last_name varchar(20) not null,
  first_name varchar(20) not null,
  pay_rate decimal(6,2)
);

INSERT INTO rich_employees
SELECT e.emp_id, e.last_name, e.first_name, ep.pay_rate
FROM employee_tbl e, employee_pay_tbl ep
WHERE e.emp_id = ep.emp_id
  AND ep.pay_rate > (SELECT PAY_RATE
                     FROM EMPLOYEE_PAY_TBL
                     WHERE EMP_ID = '220984332');

Subquery UPDATE
UPDATE TABLE
SET COLUMN_NAME [, COLUMN_NAME) ] =
    (SELECT ]COLUMN_NAME [, COLUMN_NAME) ]
    FROM TABLE
    [ WHERE ])

- Give pay raise to all employees in Indianapolis

UPDATE EMPLOYEE_PAY_TBL
SET PAY_RATE = PAY_RATE * 1.1
WHERE EMP_ID IN (SELECT EMP_ID
                 FROM EMPLOYEE_TBL
                 WHERE CITY = 'INDIANAPOLIS');
Subquery DELETE
DELETE FROM TABLE_NAME
[ WHERE OPERATOR [ VALUE ]
                (SELECT COLUMN_NAME
                FROM TABLE_NAME)
                [ WHERE) ]

- Remove Brandon Glass from employee pay table

DELETE FROM EMPLOYEE_PAY_TBL
WHERE EMP_ID = (SELECT EMP_ID
                FROM EMPLOYEE_TBL
                WHERE LAST_NAME = 'GLASS'
                  AND FIRST_NAME = 'BRANDON');

Correlated Subquery
- A correlated subquery is a subquery that is dependent upon information
in the main query. This means that tables in a subquery can be related to
tables in the main query.

- Find all customers who have ordered more than 10 items
(summing from all orders)

SELECT C.CUST_NAME
FROM CUSTOMER_TBL C
WHERE 10 < (SELECT SUM(O.QTY)
            FROM ORDERS_TBL O
            WHERE O.CUST_ID = C.CUST_ID);

Query Examples
# Show year and month order totals for each customer

select o.CustomerID,year(o.OrderDate) as Year, month(o.OrderDate) as Month,
SUM(od.QuotedPrice * od.QuantityOrdered) as MonthTotal
from Orders as o join Order_Details as od
ON o.OrderNumber = od.OrderNumber
group by o.CustomerID,Year desc,Month;
+------------+------+-------+------------+
| CustomerID | Year | Month | MonthTotal |
+------------+------+-------+------------+
|       1001 | 2013 |     1 |    5219.76 |
|       1001 | 2013 |     2 |    6591.40 |
|       1001 | 2012 |     9 |    8824.09 |
|       1001 | 2012 |    10 |     492.96 |
|       1001 | 2012 |    11 |    8867.40 |
|       1001 | 2012 |    12 |    4812.35 |

....

|       1027 | 2012 |     9 |   38793.35 |
|       1027 | 2012 |    10 |    6998.13 |
|       1027 | 2012 |    11 |    9450.50 |
|       1027 | 2012 |    12 |   22799.47 |
+------------+------+-------+------------+
160 rows in set (0.01 sec)

## Indexes
* Indexes are the primary means to speed up access (queries) to data in tables
* An index is a pointer to data in a table
  * Similar to an index in the back of a book

* When a database does not use an index, it is performing what is typically  
called a _**full table scan**_
* An index is implicitly created for the PRIMARY KEY in a table

### Index Types
* MySQL can create several types of indexes
  * Regular (non-unique) ```INDEX```
    * This provides indexing benefits but permits duplicates
  * ```UNIQUE INDEX```
    * This prohibits duplicate values for a single-column index
  * ```FULLTEXT INDEX```
    * Used for performing full-text searches
    * This index type is supported only for _**MyISAM **_tables and  
      as of MySQL 5.6.4, _**InnoDB**_ tables
  * ```SPATIAL INDEX```
    * These can be used only with _**MyISAM**_ tables containing spatial values
  * ```HASH INDEX``` 
    * This is the default index type for MEMORY tables

#### Add Index
* To add an index, use ```CREATE INDEX``` or ```ALTER TABLE``` or ```CREATE TABLE``` command

* Create Index
```
CREATE INDEX index_name ON tbl_name (index_columns);
CREATE UNIQUE INDEX index_name ON tbl_name (index_columns);
CREATE FULLTEXT INDEX index_name ON tbl_name (index_columns);
CREATE SPATIAL INDEX index_name ON tbl_name (index_columns);
```

* Alter Table - index_name is optional
```
ALTER TABLE tbl_name ADD INDEX [index_name] (index_columns);
ALTER TABLE tbl_name ADD UNIQUE [index_name] (index_columns);
ALTER TABLE tbl_name ADD PRIMARY KEY (index_columns);
ALTER TABLE tbl_name ADD FULLTEXT [index_name] (index_columns);
ALTER TABLE tbl_name ADD SPATIAL [index_name] (index_columns);
```

* Create Table - index_name is optional
```
// Add at end of column definitions
CREATE TABLE tbl_name
(
  ... column definitions ...
  INDEX index_name (index_columns),
  UNIQUE index_name (index_columns),
  PRIMARY KEY (index_columns),
  FULLTEXT index_name (index_columns),
  SPATIAL index_name (index_columns),
  ...
);
```

* Use PRIMARY KEY or UNIQUE keyword in column definition
```
CREATE TABLE tbl_name
(
  CustomerID int(11) not null PRIMARY KEY,
  CustEmail varchar(40) null UNIQUE
  ...
);
```

#### Drop Index
```
DROP INDEX index_name ON tbl_name;
DROP INDEX `PRIMARY` ON tbl_name;
ALTER TABLE tbl_name DROP INDEX index_name;
ALTER TABLE tbl_name DROP PRIMARY KEY;
```

### Index Tips
* _**Column cardinality**_ is the uniqueness of the column's data
* High cardinality means very unique - e.g. id numbers
* Low cardinality means not very unique - e.g. first and last names
* Index these columns
  * Column(s) that appear frequently in WHERE clauses
  * Column(s) used for table joins
  * Column(s) that appear frequently in ORDER BY or GROUP BY clauses
  * Columns with high number of unique values - high cardinality
  * Foreign key columns

* Don't index these columns
  * Columns in which most values are NULL
  * Columns that have a lot of non-unique values - low cardinality

