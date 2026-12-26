# SQL Functions

## Overview

SQL functions transform or summarise data inside a query. This note covers string functions and aggregate functions, using `books` and `hacking_tools` tables.

## Key Concepts

- **`CONCAT()`** joins values into one string.
- **`GROUP_CONCAT()`** joins values from many rows in a group into one string.
- **`SUBSTRING()`** returns part of a value, starting at a given position for a given length.
- **`LENGTH()`** returns the length of a value.
- **Aggregate functions** summarise many rows: `COUNT()` counts, `SUM()` adds, `MAX()` and `MIN()` return the largest and smallest values.

## Practical Steps / Commands

`CONCAT()` — build a sentence from two columns:

```sql
mysql> SELECT CONCAT(name, " is a type of ", category, " book.") AS book_info FROM books;
```

`GROUP_CONCAT()` — list book names per category:

```sql
mysql> SELECT category, GROUP_CONCAT(name SEPARATOR ", ") AS books
    FROM books
    GROUP BY category;
+--------------------+-------------------------------------------------------------+
| category           | books                                                       |
+--------------------+-------------------------------------------------------------+
| Defensive Security | Android Security Internals, Designing Secure Software       |
| Offensive Security | Bug Bounty Bootcamp, Car Hacker's Handbook, Ethical Hacking |
+--------------------+-------------------------------------------------------------+
```

`SUBSTRING()` — take the year from the publication date:

```sql
mysql> SELECT SUBSTRING(published_date, 1, 4) AS published_year FROM books;
+----------------+
| published_year |
+----------------+
| 2014           |
| 2021           |
| 2016           |
| 2021           |
| 2021           |
+----------------+
```

`LENGTH()` — length of each book name:

```sql
mysql> SELECT LENGTH(name) AS name_length FROM books;
```

The same idea on the `hacking_tools` table, ordered by name length. The longest name shown is "USB Rubber Ducky" at 16 characters, and 8 rows were returned:

```sql
mysql> select name, length(name) as namelength from hacking_tools order by namelength;
```

![](../../assets/Pasted%20image%2020260818234957.png)
*Figure: LENGTH() applied to tool names in hacking_tools, ordered from shortest to longest.*

Aggregate functions — `COUNT()`:

```sql
mysql> SELECT COUNT(*) AS total_books FROM books;
+-------------+
| total_books |
+-------------+
|           5 |
+-------------+
```

`SUM()` — total price of the books:

```sql
mysql> SELECT SUM(price) AS total_price FROM books;
+-------------+
| total_price |
+-------------+
|      249.95 |
+-------------+
```

`SUM()` on the `hacking_tools` table returned a total amount of 1444:

```sql
mysql> select sum(amount) as sum from hacking_tools;
```

![](../../assets/Pasted%20image%2020260818235104.png)
*Figure: SUM(amount) on hacking_tools returning 1444 in one row.*

`MAX()` and `MIN()` — latest and earliest publication dates:

```sql
mysql> SELECT MAX(published_date) AS latest_book FROM books;
+-------------+
| latest_book |
+-------------+
| 2021-12-21  |
+-------------+
```

```sql
mysql> SELECT MIN(published_date) AS earliest_book FROM books;
```

`GROUP_CONCAT()` on `hacking_tools`, excluding names containing "0". It returned "Flipper Zero,iCopy-XS":

```sql
mysql> select group_concat(name separator ",") as toolsname from hacking_tools where name not like '%0%';
```

![](../../assets/Pasted%20image%2020260818235921.png)
*Figure: GROUP_CONCAT() joining tool names into one comma-separated value.*

## Key Takeaways

- String functions shape output values. Aggregate functions summarise rows.
- `AS` gives the result column a clear name.
- `GROUP_CONCAT()` needs `GROUP BY` when values should be grouped by category.
