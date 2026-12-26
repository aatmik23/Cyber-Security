# SQL Databases and Tables

## Overview

This note covers creating and removing databases and tables in MySQL, viewing a table structure, and adding a column.

## Key Concepts

- A database is created with `CREATE DATABASE` and removed with `DROP DATABASE`.
- `SHOW DATABASES` lists databases. `USE` selects the database to work in.
- A table is created with `CREATE TABLE`, with a data type for each column.
- `DESCRIBE` shows the structure of a table.
- `ALTER TABLE ... ADD` adds a new column. `DROP TABLE` removes a table.

## Practical Steps / Commands

Log in to MySQL as root. The screenshot shows the password prompt after the login command:

```shell-session
mysql -u root -p
```

![](../../assets/Pasted%20image%2020260818211200.png)
*Figure: Running `mysql -u root -p` in the terminal and being asked for the password.*

Create a database:

```sql
mysql> CREATE DATABASE database_name;
```

List databases and select one:

```sql
mysql> SHOW DATABASES;
```

```sql
mysql> USE thm_bookmarket_db;
```

Remove a database with `DROP`:

```sql
mysql> DROP DATABASE database_name;
```

Create a table — general form:

```sql
mysql> CREATE TABLE example_table_name (
    example_column1 data_type,
    example_column2 data_type,
    example_column3 data_type
);
```

Create a table — worked example:

```sql
mysql> CREATE TABLE book_inventory (
    book_id INT AUTO_INCREMENT PRIMARY KEY,
    book_name VARCHAR(255) NOT NULL,
    publication_date DATE
);
```

Describe the table structure:

```sql
mysql> DESCRIBE book_inventory;
```

Add a column:

```sql
mysql> ALTER TABLE book_inventory
ADD page_count INT;
```

Remove a table:

```sql
mysql> DROP TABLE table_name;
```

## Key Takeaways

- `CREATE`, `USE`, `DESCRIBE`, `ALTER` and `DROP` manage databases and tables.
- `AUTO_INCREMENT PRIMARY KEY` gives each row a unique, automatic ID.
- `DROP` deletes the object, so check the name before running it.
