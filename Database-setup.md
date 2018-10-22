To deploy the application you need a sql database. You have to create two tables, one for the login-system of the application, and one for the posts. 
You also need to add a document to the root folder called "`databaseConnectionVars.php`", in which you store some constants used to connect to the database and its tables. 

### **Guide to database setup:**

** 1. Create a new or use an existing sql-database.**

**2. Create a table for the users. Name it "users" The table should contain: **
-  A row named "name" of the type VARCHAR
- A row named "password" of the type VARCHAR
- An row named "id" of the type INT that is auto-incremental

Here is a example sql-query for creating the user table;
```sql
CREATE TABLE `users` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `name` varchar(250) COLLATE utf8_swedish_ci NOT NULL,
 `password` varchar(200) COLLATE utf8_swedish_ci NOT NULL,
 PRIMARY KEY (`id`),
 UNIQUE KEY `name` (`name`),
 KEY `id` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=1011111122 DEFAULT CHARSET=utf8 COLLATE=utf8_swedish_ci
```


**3 . Create a table for the posts. Name it "posts" The table should contain:**
- A row named `"id"` of the type INT that is auto_incremental
- A row named "user_id" of the type INT
- A row named "author" of the type VARCHAR
- A row named "title" of the type VARCHAR
- A row named "message" of the type VARCHAR
- A row name "date" of the type TIMESTAMP that saves the time of the add

Here is an example of a sql-query to create the posts table: 
```sql
CREATE TABLE `posts` (
 `id` int(11) NOT NULL AUTO_INCREMENT,
 `user_id` int(11) NOT NULL,
 `author` varchar(250) COLLATE utf8_unicode_ci NOT NULL,
 `title` varchar(300) COLLATE utf8_unicode_ci NOT NULL,
 `message` varchar(10000) COLLATE utf8_unicode_ci NOT NULL,
 `date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
 PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci
```
**4 . In the root folder of the application, create a file named "databaseConnectionVars.php"**

**5 . Add the following to the newly created file:**

```php
<?php

const SERVER = "Addres to your database server" ;
const USER = "Username to your database server" ;
const PASSWORD ="Password to your database server" ;
const DATABASE = "Name of the database you created for this project";
```
Of course you change the strings to the desired information.
