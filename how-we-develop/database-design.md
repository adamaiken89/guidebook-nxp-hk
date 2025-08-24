# Database design <!-- omit in toc -->

Table of contents

- [General advice](#general-advice)
- [Performance](#performance)
- [Schema change and table lock](#schema-change-and-table-lock)
- [Reference](#reference)

## General advice

- `createdAt` should be present in each table
- A primary key should be present in each table
- `updatedAt` / `createdBy` can be useful sometimes
- Avoid unnecessary `null` values; set a default value if possible
  - Boolean columns can be non-nullable with a default value of `true` or `false`
  - Free text columns can often use a default empty string
- For performance, store the key or ID of the module
  - Eliminate joins to the very upper level tables
- High precision data types (like numeric) often return as`string`. Make sure the values in the programming language cast to the correct types (big decimal / number)

## Performance

- Create an index separately to foreign key columns
- For performance tips, see [PostgreSQL documentation](https://www.postgresql.org/docs/16/performance-tips.html)
- B-Tree Index can help both sorting & range search
- To index text for prefix search, use pattern operator

  ```sql
  CREATE INDEX ON customer.customers (name text_pattern_ops);
  ```

## Schema change and table lock

- For more information, see [SQL and locks](https://www.thatguyfromdelhi.com/2020/12/what-postgres-sql-causes-table-rewrite.html)

## Reference

- [SQL Anti-patterns, Volume 1](https://pragprog.com/titles/bksap1/sql-antipatterns-volume-1)
- [Modern SQL](https://modern-sql.com)
- [Don't Do This – PostgreSQL Wiki](https://wiki.postgresql.org/wiki/Don't_Do_This)
- [PostgreSQL Mistakes and How to Avoid Them](https://www.manning.com/books/postgresql-mistakes-and-how-to-avoid-them)
