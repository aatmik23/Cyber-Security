# SQL CRUD Operations

## Overview

CRUD means Create, Read, Update and Delete. In SQL these are `INSERT`, `SELECT`, `UPDATE` and `DELETE`. The examples use a `books` table.

## Key Concepts

- **Create** adds a new row with `INSERT INTO`.
- **Read** fetches rows with `SELECT`. Selecting named columns returns only those columns.
- **Update** changes existing values with `UPDATE ... SET`. A `WHERE` clause limits which rows change.
- **Delete** removes rows with `DELETE FROM`. A `WHERE` clause limits which rows are removed.

## Practical Steps / Commands

Create — insert one book:

```sql
mysql> INSERT INTO books (id, name, published_date, description)
    VALUES (1, "Android Security Internals", "2014-10-14", "An In-Depth Guide to Android's Security Architecture");

Query OK, 1 row affected (0.01 sec)
```

Read — select all columns, then only two columns:

```sql
mysql> SELECT * FROM books;
```

```sql
mysql> SELECT name, description FROM books;
```

Update — change the description of book 1:

```sql
mysql> UPDATE books
    SET description = "An In-Depth Guide to Android's Security Architecture."
    WHERE id = 1;
```

Delete — remove book 1:

```sql
mysql> DELETE FROM books WHERE id = 1;
```

## Key Takeaways

- `INSERT`, `SELECT`, `UPDATE` and `DELETE` cover the four basic data operations.
- Always use `WHERE` with `UPDATE` and `DELETE` unless every row should change.
