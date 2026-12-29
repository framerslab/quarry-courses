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
    title: 'PostgreSQL Documentation: Connections, Prepared Statements, and Statement Timeouts'
    url: https://www.postgresql.org/docs/current/runtime-config-connection.html
    accessed: "2026-12-09"
  - id: fowler-poeaa
    publisher: Addison-Wesley / Pearson
    title: 'Martin Fowler: Patterns of Enterprise Application Architecture'
    url: https://www.pearson.com/en-us/subject-catalog/p/patterns-of-enterprise-application-architecture/P200000009080/9780321127426
    accessed: "2026-12-09"
  - id: harvard-cs50w
    publisher: Harvard University
    title: 'Harvard CS50W: SQL, Models, and Migrations'
    url: https://cs50.harvard.edu/web/
    accessed: "2026-12-09"
---

# Parameterized SQL and pooling

## In plain words

Opening a fresh TCP and TLS connection to PostgreSQL or MySQL on every HTTP request runs a full network handshake and allocates a new database backend process per request. Backends instead maintain a bounded **connection pool** (for example 10 to 25 connections per instance) that lends an idle socket to a handler for a query (or across the statements of a short transaction until `COMMIT` or `ROLLBACK`) and returns it immediately in a `finally` block. [src:fowler-poeaa] [src:postgres-docs]

Bound query parameters transmit SQL command structure and user input in separate protocol fields so parameter values cannot alter query syntax. Every tenant-scoped query passes through the same parameterized data-access layer enforcing ownership predicates and bounded statement timeouts, while dynamic identifiers (such as `ORDER BY` column names) are mapped strictly from an explicit allowlist rather than interpolated from user text. [src:owasp-sqli] [src:postgres-docs]

To fix an **N+1 query problem**, replace per-row child lookups with a single `JOIN` or batched `WHERE parent_id = ANY($1)` query. Fetching 50 orders in one query and then running 50 separate `SELECT * FROM items WHERE order_id = $1` queries multiplies network round trips and holds pool slots longer under concurrent load. [src:harvard-cs50w] [src:fowler-poeaa]

## Picture

```quarry-visual
caption: Workers borrow a pooled connection (shown with an example 2-second acquire timeout) for bound SQL and release it promptly back to the pool. [src:postgres-docs]
alt: Sequence diagram showing Worker requesting a connection from ConnPool with an example 2-second acquire timeout, receiving idle conn 3, running a parameterized SELECT on Postgres, and releasing conn 3 back to ConnPool. [src:postgres-docs]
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
  alt: Mermaid sequence diagram with Worker, ConnPool, and Postgres participants illustrating connection checkout, bound SQL, and release. [src:postgres-docs]
```

![Mermaid sequence diagram with Worker, ConnPool, and Postgres participants illustrating connection checkout, bound SQL, and release.](./assets/diagrams/parameterized-sql-and-pooling-picture-1.svg)

## Why it works

Each PostgreSQL backend process allocates dedicated memory and competes for CPU scheduling and shared locks; bounding per-replica pool sizes (or multiplexing client sessions through PgBouncer) caps the number of concurrent backend processes the database maintains. [src:postgres-docs]

## The rule

Use parameterized SQL (`$1`, `?`) for all data values, cap connection pool size with explicit acquire and statement timeouts, always release checked-out connections in `finally`, and replace N+1 loops with batched `IN`/`ANY` or `JOIN` queries. [src:owasp-sqli] [src:postgres-docs]

## How to do it

1. Pass every runtime filter and write value through driver placeholders (`$1`, `$2`), and allowlist any dynamic sort column names via a fixed lookup map. [src:owasp-sqli]
2. Compute total max connections across replicas (`instances * pool_max`) so the combined total stays below the database's `max_connections` budget with headroom for admin tasks. [src:postgres-docs]
3. Set application-chosen bounds for pool acquire timeout (for example 2 s) and per-query `statement_timeout` (for example 5 s) so stalled queries fail fast instead of tying up worker slots. [src:postgres-docs]
4. Collect parent IDs into one array and fetch all children in a single batched query, then group children in memory with a `Map`. [src:fowler-poeaa]
5. Log slow queries and query-count-per-request in automated tests to detect N+1 regressions before merge. [src:fowler-poeaa]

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
  text: For 4 orders (and worse for 500), the N+1 pattern issues `1 + N` round trips, whereas fetching all child items with one `WHERE order_id = ANY($1)` query and grouping in a `Map` holds query count constant at 2. [src:fowler-poeaa]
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
  - 'Example: 20 app pods x 25 pool size (500) > 400 available DB slots [src:postgres-docs]'
  - Lower per-pod pool max and add PgBouncer.
  text: With 400 total database slots and 40 reserved for admin tasks (360 remaining), 20 pods can hold at most 18 connections each (`20 x 18 = 360`), or fewer if autoscaling can add more pods without PgBouncer. [src:postgres-docs]
- cells:
  - Pool acquire timeouts
  - Missing `client.release()` on throw
  - Release connections strictly inside `finally`.
  text: If each failing request leaks one checked-out connection, a 10-slot pool runs out of available slots after 10 errors. [src:fowler-poeaa]
- cells:
  - Latency scales with `limit`
  - N+1 ORM lazy-loading inside loop
  - Eager-load with `JOIN` or batched `ANY($1)`.
  text: Batching holds list-endpoint query count to `O(1)` queries independent of page size. [src:fowler-poeaa] [src:harvard-cs50w]
- cells:
  - SQL injection on `?sort=`
  - String-interpolated `ORDER BY ${sort}`
  - Map `sort` through a static allowlist object.
  text: Parameters only bind values, never column names or SQL keywords. [src:owasp-sqli]
```

## The trap

Raising a service's connection pool from 20 to hundreds of connections per pod does not speed up a saturated database: each extra PostgreSQL backend consumes memory and increases CPU context switching and lock contention while risking `max_connections` exhaustion on autoscale. Equally dangerous is relying on ORM lazy loading inside a JSON serializer loop, which hides dozens of N+1 queries behind innocent property accesses. [src:fowler-poeaa] [src:postgres-docs]

## Quick checks

```quarry-quick
- id: backend-development/databases-transactions-and-caching/parameterized-sql-and-pooling/qc-dynamic-order-by
  q: Can SQL placeholder parameters (`$1`) bind a dynamic column name in `ORDER BY $1`?
  a: No. Parameters bind literal data values only; dynamic column names must be validated against a strict server-side allowlist.
  why: Passing `$1` to `ORDER BY` sorts by a constant string rather than the column, and string interpolation without an allowlist enables SQL injection.
  cite: owasp-sqli
- id: backend-development/databases-transactions-and-caching/parameterized-sql-and-pooling/qc-pool-sizing
  q: A PostgreSQL instance has `max_connections = 300`, of which 30 slots are reserved for admin and migration jobs, and your API autoscales up to 15 pods without PgBouncer. What is the maximum `pool_max` per pod that stays within budget, and why is raising it to 40 per pod harmful even before hitting `max_connections`?
  a: With `300 - 30 = 270` application slots across 15 pods, `pool_max` can be at most `18` per pod (`270 / 15 = 18`). Setting `pool_max = 40` both oversubscribes the server (`15 x 40 = 600 > 270`) and degrades throughput under load through extra backend RAM, CPU context switching, and lock contention.
  why: Sizing `instances * pool_max` against remaining slots prevents `too many clients already` failures at peak autoscale while keeping concurrent database workers low enough to avoid contention.
  cite: postgres-docs
- id: backend-development/databases-transactions-and-caching/parameterized-sql-and-pooling/qc-n-plus-one
  q: An endpoint loads 40 orders and then runs `SELECT * FROM items WHERE order_id = $1` inside a loop for each order. How many SQL queries execute, and how do you eliminate the loop?
  a: "41 queries (1 for the 40 orders plus 40 per-order lookups). Replace the loop with a single `JOIN` or a second batched query using `WHERE order_id = ANY($1)`, then group the child rows by `order_id` in memory with a `Map`."
  why: A `JOIN` completes the fetch in 1 SQL query and a batched `ANY($1)` lookup holds it at 2 queries instead of scaling linearly with the number of parent rows.
  cite: harvard-cs50w
```
