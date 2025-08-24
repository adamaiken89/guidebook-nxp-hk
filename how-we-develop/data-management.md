# Data management <!-- omit in toc -->

Table of contents

- [Handle production data](#handle-production-data)
- [Data backup](#data-backup)
  - [Patch data: a few records](#patch-data-a-few-records)
  - [Patch data: whole table or a few tables](#patch-data-whole-table-or-a-few-tables)
  - [Patch data: several tables](#patch-data-several-tables)

## Handle production data

- All data patches must be prepared as query scripts
- All query scripts must be reviewed before execution
- Back up the original records in some form
- Scripts must show that the change is effective (e.g. `RETURNING *`, or follow-up `SELECT` statements)
- At least one engineer must observe
- Always use a transaction
- Run `COMMIT` only when observers agree

```sql
BEGIN;

SELECT * FROM "users" WHERE id IN ('user1', 'user2', 'user3');

UPDATE "users" SET name = name || '-SMART' WHERE id IN ('user1', 'user2', 'user3') RETURNING *;

SELECT * FROM "users" WHERE id IN ('user1', 'user2', 'user3');

COMMIT;
ROLLBACK;
```

## Data backup

### Patch data: a few records

- Export the affected rows to a CSV file

### Patch data: whole table or a few tables

- Back up the original data in place where possible

  ```sql
  CREATE TABLE users_20240227 AS
  SELECT * FROM users;
  ```

### Patch data: several tables

- Dump the whole database
