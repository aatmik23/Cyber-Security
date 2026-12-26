# SQL Clauses

## Overview

Clauses control how a `SELECT` query returns data. This note covers `DISTINCT`, `GROUP BY`, `ORDER BY` and `HAVING`, using a `books` table as the example.

## Key Concepts

- **`DISTINCT`** removes duplicate values from the result.
- **`GROUP BY`** groups rows that share a value, so an aggregate such as `COUNT(*)` can be calculated per group.
- **`ORDER BY`** sorts the result. `ASC` means ascending order.
- **`HAVING`** filters groups after `GROUP BY` has been applied.

## Practical Steps / Commands

Avoid duplication with `DISTINCT`:

```sql
SELECT DISTINCT name FROM books;
```

Count rows per name with `GROUP BY`:

```sql
SELECT name, COUNT(*)
FROM books
GROUP BY name;
```

Sort by publication date with `ORDER BY`:

```sql
SELECT *
FROM books
ORDER BY published_date ASC;
```

Filter grouped results with `HAVING`:

```sql
SELECT name, COUNT(*)
FROM books
GROUP BY name
HAVING name LIKE '%Hack%';
```

## Key Takeaways

- `DISTINCT` removes duplicates. `ORDER BY` sorts.
- `GROUP BY` works with aggregate functions such as `COUNT(*)`.
- `HAVING` filters after grouping, unlike `WHERE`, which filters rows first.
