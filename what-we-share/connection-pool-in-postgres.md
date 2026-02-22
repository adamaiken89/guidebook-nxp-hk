# Connection pool on PostgreSQL <!-- omit in toc -->

Table of contents

- [What we will cover](#what-we-will-cover)
- [Why connection pool](#why-connection-pool)
  - [Key benefits of connection pooling](#key-benefits-of-connection-pooling)
  - [Why we need both](#why-we-need-both)
- [node-postgres](#node-postgres)
  - [Why use `pool` mode](#why-use-pool-mode)
  - [Example usage](#example-usage)
- [PgBouncer](#pgbouncer)
  - [Why use `transaction` mode](#why-use-transaction-mode)
    - [Further reading](#further-reading)

## What we will cover

- Connection pooling
- node-postgres
- PgBouncer

## Why connection pool

- Connections in PostgreSQL are **process-based** – each connection spawns a new process on the server
- Establishing a connection is **resource-intensive** and **time-consuming** due to process creation and authentication
- A connection pool keeps a pool of persistent connections between the pool and PostgreSQL
- The handshake between the application and the connection pool is much **lighter** than creating a new connection directly with PostgreSQL

### Key benefits of connection pooling

- **Reduced latency**: Reusing existing connections minimizes the time spent establishing new ones
- **Efficient resource utilization**: Limits the number of active connections to avoid overwhelming the database server
- **Scalability**: Handles a large number of client requests efficiently

### Why we need both

- They can make PostgreSQL work faster
- They can work together to make PostgreSQL even faster

## [node-postgres](https://node-postgres.com)

- `node-postgres` is a client library for interacting with PostgreSQL in Node.js
- It facilitates reuse per application
- It abstracts `connection` as `client`
- It provides two modes for managing connections:
  - [Client](https://node-postgres.com/apis/client): Creates a single connection for direct use
  - [Pool](https://node-postgres.com/apis/pool): Manages a pool of reusable connections

### Why use `pool` mode?

- In 99% of use cases, `pool` is the preferred choice because:
  - It automatically manages connection reuse.
  - It reduces the overhead of creating and closing connections for every query.
  - It supports concurrent queries efficiently.

### Example usage

```javascript

// Pool mode

const { Pool } = require('pg');

const pool = new Pool({
  user: 'your_user',
  host: 'localhost',
  database: 'your_database',
  password: 'your_password',
  port: 5432,
});

(async () => {
  // 1. Re-use one of the idle connections
  // 2. No need to return the connection to the pool
  await pool.query('SELECT NOW() AS now');


  // 3. Transaction might not be working!
  await pool.query('BEGIN;');
  await pool.query('SELECT NOW() AS now'); // Might not be the same connection!
  await pool.query('SELECT NOW() AS now'); // Might not be the same connection!
  await pool.query('COMMIT;'); // Might not be the same connection!


  // 4. Each connection is abstracted as `client` object
  // 5. Pick one of the idle connections, continue to use it
  // 6. Transaction will work here
  const client = await pool.connect();
  try {
    const res = await client.query('SELECT NOW() AS now');
    console.log(res.rows[0]);
  } finally {
    // 7. Need to return the connection to the pool, otherwise the connection will leak
    client.release();
  }
})();

pool.end(); // 8. Close all connections when done
```

- For more details, see this [Stack Overflow discussion](https://stackoverflow.com/questions/48751505/how-can-i-choose-between-client-or-pool-for-node-postgres)

## [PgBouncer](https://www.pgbouncer.org)

- PgBouncer is a lightweight connection pool for PostgreSQL
- It is a standalone program
- It can facilitate reuse per application, a group of applications, or all connections to the database, depending on the architecture
- It acts as an intermediary between the application and the database, managing connections efficiently
- It listens on port **6534** by default
- It provides three modes for managing connections:
  - [Session](https://www.pgbouncer.org/features.html): Each client connection is tied to a single PostgreSQL session
  - [Transaction](https://www.pgbouncer.org/features.html): A connection is assigned for the duration of a transaction
  - [Statement](https://www.pgbouncer.org/features.html): A connection is assigned for a single SQL statement

- Azure offers a [built-in PgBouncer integration](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/concepts-pgbouncer) for its Flexible Server deployment

### Why use `transaction` mode

- In 80% of scenarios, `transaction` mode provides the best balance between performance and resource utilization
- You can still use transactions while getting good connection reuse

#### Further reading

- [PgBouncer is useful](https://jpcamara.com/2023/04/12/pgbouncer-is-useful.html)
- [PostgreSQL connection modes](https://novemberde.github.io/post/2024/10/21/postgres-connection-mode-session-mode)
