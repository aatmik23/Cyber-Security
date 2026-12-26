# SQL Operators

## Overview

Operators build the conditions in a `WHERE` clause. A condition evaluates to a boolean value, `TRUE` or `FALSE`, and only rows where it is `TRUE` are returned.

## Key Concepts

- **`LIKE`** matches a pattern. `%` matches any number of characters.
- **`AND`** requires both conditions to be true.
- **`OR`** requires at least one condition to be true.
- **`NOT`** reverses a condition.
- **`BETWEEN`** checks that a value falls inside a range.
- **Comparison operators** compare values: `=` equal, `!=` not equal, `<` less than, `>` greater than, `<=` less than or equal, and `>=` greater than or equal.

## Practical Steps / Commands

`LIKE` — descriptions containing "guide":

```sql
SELECT *
FROM books
WHERE description LIKE "%guide%";
```

`AND` — both conditions must match:

```sql
SELECT *
FROM books
WHERE category = "Offensive Security" AND name = "Bug Bounty Bootcamp";
```

`OR` — either condition may match:

```sql
SELECT *
FROM books
WHERE name LIKE "%Android%" OR name LIKE "%iOS%";
```

`NOT` — exclude descriptions containing "guide":

```sql
SELECT *
FROM books
WHERE NOT description LIKE "%guide%";
```

`BETWEEN` — IDs from 2 to 4:

```sql
SELECT *
FROM books
WHERE id BETWEEN 2 AND 4;
```

`=` — exact name match:

```sql
SELECT *
FROM books
WHERE name = "Designing Secure Software";
```

Combining conditions on the `hacking_tools` table. This query returned one row: Flipper Zero, a "Multi-tool" costing 169:

```sql
mysql> select * from hacking_tools where category = "Multi-tool" AND description like "%pentest%" and description like "%geek%";
```

![](../../assets/Pasted%20image%2020260818233524.png)
*Figure: An AND query with two LIKE conditions returning the Flipper Zero row.*

Using `>=` to find categories of tools costing 300 or more. Two rows were returned, both "RFID cloning":

```sql
mysql> select category from hacking_tools where amount >= 300;
```

![](../../assets/Pasted%20image%2020260818233637.png)
*Figure: A >= comparison returning two rows, both in the RFID cloning category.*

## Key Takeaways

- `LIKE` with `%` is pattern matching, not exact matching.
- `AND` narrows results. `OR` widens them. `NOT` excludes them.
- Comparison operators work on numbers, dates and text.
