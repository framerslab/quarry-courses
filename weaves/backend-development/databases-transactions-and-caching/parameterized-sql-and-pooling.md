---
id: "73b8ffbc-1f1e-56cc-b744-0c7695760501"
slug: parameterized-sql-and-pooling
title: Parameterized SQL and pooling
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: backend-development/databases-transactions-and-caching/parameterized-sql-and-pooling
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: owasp-sqli
    publisher: OWASP Foundation
    title: OWASP SQL Injection Prevention Cheat Sheet
    url: https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
    accessed: "2026-12-09"
  - id: postgres-docs
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: Client Connection Defaults'
    url: https://www.postgresql.org/docs/current/runtime-config-client.html#GUC-STATEMENT-TIMEOUT
    accessed: "2026-12-24"
    license: PostgreSQL License
    section: statement_timeout
  - id: postgres-connections
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: How Connections Are Established'
    url: https://www.postgresql.org/docs/current/connect-estab.html
    accessed: "2026-12-24"
    license: PostgreSQL License
  - id: postgres-protocol
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: Message Flow'
    url: https://www.postgresql.org/docs/current/protocol-flow.html#PROTOCOL-FLOW-EXT-QUERY
    accessed: "2026-12-24"
    license: PostgreSQL License
    section: Extended Query
  - id: postgres-logging
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: Error Reporting and Logging'
    url: https://www.postgresql.org/docs/current/runtime-config-logging.html#GUC-LOG-MIN-DURATION-STATEMENT
    accessed: "2026-12-24"
    license: PostgreSQL License
    section: log_min_duration_statement
  - id: postgres-wiki-connections
    publisher: PostgreSQL wiki
    title: 'PostgreSQL wiki: Number Of Database Connections'
    url: https://wiki.postgresql.org/wiki/Number_Of_Database_Connections
    accessed: "2026-12-24"
    license: PostgreSQL License
  - id: node-postgres-pooling
    publisher: node-postgres
    title: 'node-postgres documentation: Pooling'
    url: https://node-postgres.com/features/pooling
    accessed: "2026-12-24"
    license: All rights reserved
  - id: node-postgres-pool
    publisher: node-postgres
    title: 'node-postgres documentation: pg.Pool'
    url: https://node-postgres.com/apis/pool
    accessed: "2026-12-24"
    license: All rights reserved
  - id: node-postgres-transactions
    publisher: node-postgres
    title: 'node-postgres documentation: Transactions'
    url: https://node-postgres.com/features/transactions
    accessed: "2026-12-24"
    license: All rights reserved
  - id: node-postgres-pool-sizing
    publisher: node-postgres
    title: 'node-postgres documentation: Pool Sizing'
    url: https://node-postgres.com/guides/pool-sizing
    accessed: "2026-12-24"
    license: All rights reserved
  - id: node-postgres-faq
    publisher: node-postgres
    title: 'node-postgres wiki: FAQ'
    url: https://github.com/brianc/node-postgres/wiki/FAQ
    accessed: "2026-12-24"
    license: All rights reserved
    section: How do I build a WHERE foo IN (...) query to find rows matching an array of values?
  - id: owasp-multi-tenant
    publisher: OWASP Foundation
    title: OWASP Multi Tenant Security Cheat Sheet
    url: https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: rails-n-plus-one
    publisher: Ruby on Rails
    title: 'Ruby on Rails Guides: Active Record Query Interface'
    url: https://guides.rubyonrails.org/active_record_querying.html#n-1-queries-problem
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: N + 1 Queries Problem
  - id: ms-ef-related-data
    publisher: Microsoft
    title: 'Using Web API 2 with Entity Framework 6: Handling Entity Relations'
    url: https://learn.microsoft.com/en-us/aspnet/web-api/overview/data/using-web-api-with-entity-framework/part-4
    accessed: "2026-12-24"
    license: All rights reserved
    section: Lazy Loading
  - id: gitlab-query-recorder
    publisher: GitLab
    title: 'GitLab Docs: QueryRecorder'
    url: https://docs.gitlab.com/development/database/query_recorder/
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
---

# Parameterized SQL and pooling

## In plain words

Opening a fresh TCP and TLS connection to PostgreSQL on every HTTP request runs a full network handshake and allocates a new database backend process per request. [src:postgres-connections] [src:node-postgres-pooling] Backends instead maintain a bounded **connection pool** (for example 10 to 25 connections per instance) that lends an idle socket to a handler for a query (or across the statements of a short transaction until `COMMIT` or `ROLLBACK`) and returns it immediately in a `finally` block. [src:node-postgres-pool] [src:node-postgres-pool-sizing] [src:node-postgres-transactions]

With PostgreSQL's bound parameters, the SQL command and the user input travel in separate protocol fields, so a value cannot change the query's syntax. [src:postgres-protocol] [src:owasp-sqli] Send every tenant-scoped query through one data-access layer that adds the ownership predicate and a statement timeout [src:owasp-multi-tenant] [src:postgres-docs], and take dynamic identifiers (such as `ORDER BY` column names) from an explicit allowlist, never from user text. [src:owasp-sqli]

To fix an **N+1 query problem**, replace per-row child lookups with a batched `WHERE parent_id = ANY($1)` query or a single `LEFT JOIN`, which also keeps the parents that have no children. [src:rails-n-plus-one] [src:node-postgres-faq] Fetching 50 orders in one query and then running 50 separate `SELECT * FROM items WHERE order_id = $1` queries multiplies network round trips. [src:rails-n-plus-one] [src:ms-ef-related-data]

## Picture

```quarry-visual
caption: Workers borrow a pooled connection (shown with an example 2-second acquire timeout) for bound SQL and release it promptly back to the pool. [src:node-postgres-pool]
alt: Sequence diagram showing Worker requesting a connection from ConnPool with an example 2-second acquire timeout, receiving idle conn 3, running a parameterized SELECT on Postgres, and releasing conn 3 back to ConnPool.
drawing:
  kind: mermaid
  params:
    source: |-
      sequenceDiagram
        participant W as Worker
        participant P as ConnPool
        participant DB as Postgres
        W->>P: acquire (2s timeout)
        P-->>W: idle conn 3
        W->>DB: SELECT $1, $2
        DB-->>W: rows
        W->>P: release conn 3
        P-->>W: ready for next
    title: Bounded DB connection pool
  alt: Mermaid sequence diagram with Worker, ConnPool, and Postgres participants illustrating connection checkout, bound SQL, and release.
```

![Mermaid sequence diagram with Worker, ConnPool, and Postgres participants illustrating connection checkout, bound SQL, and release.](./assets/diagrams/parameterized-sql-and-pooling-picture-1.svg)

## Why it works

Each PostgreSQL backend process allocates dedicated memory and competes for CPU scheduling and shared locks [src:postgres-wiki-connections]; a pool limit on every replica, or a PgBouncer that all replicas share, keeps the number of these processes down. [src:postgres-connections] [src:node-postgres-pool-sizing]

## The rule

Use parameterized SQL (`$1`, or `?` in some other drivers) for all data values [src:owasp-sqli], cap connection pool size with explicit acquire and statement timeouts [src:node-postgres-pool] [src:postgres-docs], always release checked-out connections in `finally` [src:node-postgres-transactions], and replace N+1 loops with batched `IN`/`ANY` or `LEFT JOIN` queries. [src:rails-n-plus-one] [src:node-postgres-faq]

## How to do it

1. Pass every runtime filter and write value through driver placeholders (`$1`, `$2`), and allowlist any dynamic sort column names via a fixed lookup map. [src:owasp-sqli]
2. Compute total max connections across replicas (`instances * pool_max`) so the combined total stays below the database's `max_connections` budget with headroom for admin tasks. [src:node-postgres-pool-sizing] [src:postgres-wiki-connections]
3. Set application-chosen bounds for pool acquire timeout (for example 2 s) and per-query `statement_timeout` (for example 5 s) so stalled queries fail fast instead of tying up worker slots. [src:node-postgres-pool] [src:postgres-docs]
4. Collect parent IDs into one array and fetch all children in a single batched query [src:node-postgres-faq] [src:rails-n-plus-one], then group children in memory with a `Map`.
5. Log slow queries [src:postgres-logging], and check the number of queries per request in automated tests, so that an N+1 regression can be caught before merge. [src:gitlab-query-recorder]

## Worked example

```quarry-example
- id: backend-development/databases-transactions-and-caching/parameterized-sql-and-pooling/batch-vs-n-plus-one
  title: Compare N+1 per-row queries against one batched lookup
  code: |
    const orders = [{ id: 1 }, { id: 2 }, { id: 3 }, { id: 4 }];
    const allItems = [
      { orderId: 1, sku: "pen" }, { orderId: 2, sku: "mug" },
      { orderId: 2, sku: "lid" }, { orderId: 4, sku: "bag" }
    ];

    let nPlusOneQueries = 1; // 1 query for orders
    for (const o of orders) {
      nPlusOneQueries += 1; // 1 separate query per order
      allItems.filter((it) => it.orderId === o.id);
    }

    let batchedQueries = 2; // 1 for orders + 1 WHERE order_id = ANY($1)
    const byOrder = new Map(orders.map((o) => [o.id, []]));
    for (const it of allItems) {
      if (byOrder.has(it.orderId)) byOrder.get(it.orderId).push(it.sku);
    }

    console.log(`N+1 query count: ${nPlusOneQueries}`);
    console.log(`Batched query count: ${batchedQueries}`);
    console.log("Order 2 items:", byOrder.get(2).join(","));
  stdin: ""
  output: |
    N+1 query count: 5
    Batched query count: 2
    Order 2 items: mug,lid
  text: For 4 orders (and worse for 500), the N+1 pattern issues `1 + N` round trips, whereas fetching all child items with one `WHERE order_id = ANY($1)` query and grouping in a `Map` holds query count constant at 2.
```

## Trace

```quarry-trace
caption: Diagnose common database integration failures and their pool or query remedies
columns:
- Symptom
- Root cause
- Fix
rows:
- cells:
  - '`too many clients already`'
  - 'Example: 20 app pods x 25 pool size (500) > 360 app slots (400 total, 40 reserved)'
  - Lower per-pod pool max or add PgBouncer.
  text: With 360 slots left for the app, 20 pods can hold at most 18 connections each (`20 x 18 = 360`), or fewer if autoscaling can add more pods without PgBouncer.
- cells:
  - Pool acquire timeouts
  - Missing `client.release()` on throw
  - Release connections strictly inside `finally`.
  text: If each failing request leaks one checked-out connection, a 10-slot pool runs out of available slots after 10 errors. [src:node-postgres-pooling] [src:node-postgres-pool]
- cells:
  - Latency scales with `limit`
  - N+1 ORM lazy-loading inside loop
  - Eager-load with `LEFT JOIN` or batched `ANY($1)`.
  text: Loading all children of a page with one `ANY($1)` query keeps the query count constant, whatever the page size. [src:rails-n-plus-one] [src:node-postgres-faq]
- cells:
  - SQL injection on `?sort=`
  - String-interpolated `ORDER BY ${sort}`
  - Map `sort` through a static allowlist object.
  text: Parameters only bind values, never column names or SQL keywords. [src:owasp-sqli]
```

## The trap

Raising a service's connection pool from 20 to hundreds of connections per pod does not speed up a saturated database: each extra PostgreSQL backend consumes memory and increases CPU context switching and lock contention while risking `max_connections` exhaustion on autoscale. [src:postgres-wiki-connections] [src:node-postgres-pool-sizing] Equally dangerous is relying on ORM lazy loading inside a JSON serializer loop, which hides one extra query per parent record behind innocent property accesses. [src:ms-ef-related-data]

## Quick checks

```quarry-quick
- id: backend-development/databases-transactions-and-caching/parameterized-sql-and-pooling/qc-dynamic-order-by
  q: Can SQL placeholder parameters (`$1`) bind a dynamic column name in `ORDER BY $1`?
  a: No. Parameters bind literal data values only; dynamic column names must be validated against a strict server-side allowlist.
  why: Passing `$1` to `ORDER BY` sorts by a constant string rather than the column, and string interpolation without an allowlist enables SQL injection.
  cite: owasp-sqli
- id: backend-development/databases-transactions-and-caching/parameterized-sql-and-pooling/qc-pool-sizing
  q: A PostgreSQL instance has `max_connections = 300`, of which 30 slots are reserved for admin and migration jobs, and your API autoscales up to 15 pods without PgBouncer. What is the maximum `pool_max` per pod that stays within budget, and why can raising it to 40 per pod slow a busy database even before it reaches `max_connections`?
  a: With `300 - 30 = 270` application slots across 15 pods, `pool_max` can be at most `18` per pod (`270 / 15 = 18`). Setting `pool_max = 40` oversubscribes the server (`15 x 40 = 600 > 270`). Once the database is busy, the extra active backends also lower throughput through memory use, CPU context switching, and lock contention.
  why: Sizing `instances * pool_max` against the remaining slots prevents `too many clients already` failures at peak autoscale. Contention can start below that limit, so 18 is an upper bound and a smaller pool can be faster.
  cite: postgres-wiki-connections
- id: backend-development/databases-transactions-and-caching/parameterized-sql-and-pooling/qc-n-plus-one
  q: An endpoint loads 40 orders and then runs `SELECT * FROM items WHERE order_id = $1` inside a loop for each order. How many SQL queries execute, and how do you eliminate the loop?
  a: "41 queries (1 for the 40 orders plus 40 per-order lookups). Replace the loop with a single `LEFT JOIN` (so orders without items stay in the list) or a second batched query using `WHERE order_id = ANY($1)`, then group the child rows by `order_id` in memory with a `Map`."
  why: A `LEFT JOIN` completes the fetch in 1 SQL query and a batched `ANY($1)` lookup holds it at 2 queries instead of scaling linearly with the number of parent rows.
  cite: rails-n-plus-one
```
