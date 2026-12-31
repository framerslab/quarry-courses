---
id: "61db8880-eb9f-5fc4-9c99-bdf4162a776c"
slug: transactions-isolation-migrations
title: Transactions, locks, migrations
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: backend-development/databases-transactions-and-caching/transactions-isolation-migrations
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: postgres-transactions
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: Transactions'
    url: https://www.postgresql.org/docs/current/tutorial-transactions.html
    accessed: "2026-12-23"
    license: PostgreSQL License
  - id: postgres-mvcc
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: Explicit Locking'
    url: https://www.postgresql.org/docs/current/explicit-locking.html
    accessed: "2026-12-24"
    license: PostgreSQL License
  - id: postgres-isolation
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: Transaction Isolation'
    url: https://www.postgresql.org/docs/current/transaction-iso.html
    accessed: "2026-12-23"
    license: PostgreSQL License
  - id: postgres-retry
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: Serialization Failure Handling'
    url: https://www.postgresql.org/docs/current/mvcc-serialization-failure-handling.html
    accessed: "2026-12-24"
    license: PostgreSQL License
  - id: postgres-alter-table
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: ALTER TABLE'
    url: https://www.postgresql.org/docs/current/sql-altertable.html
    accessed: "2026-12-24"
    license: PostgreSQL License
  - id: postgres-create-index
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: CREATE INDEX'
    url: https://www.postgresql.org/docs/current/sql-createindex.html#SQL-CREATEINDEX-CONCURRENTLY
    accessed: "2026-12-24"
    license: PostgreSQL License
    section: Building Indexes Concurrently
  - id: isolation-critique
    publisher: ACM SIGMOD
    title: 'Hal Berenson et al.: A Critique of ANSI SQL Isolation Levels'
    url: https://arxiv.org/pdf/cs/0701157
    accessed: "2026-12-24"
    license: All rights reserved
    section: "4.1 Cursor Stability"
  - id: ssi-postgres
    publisher: VLDB Endowment
    title: 'Dan R. K. Ports and Kevin Grittner: Serializable Snapshot Isolation in PostgreSQL'
    url: https://arxiv.org/pdf/1208.4179
    accessed: "2026-12-24"
    license: All rights reserved
    section: "2.1.1 Example 1: Simple Write Skew"
  - id: aurora-dsql-concurrency
    publisher: Amazon Web Services
    title: 'Amazon Aurora DSQL User Guide: Concurrency control in Aurora DSQL'
    url: https://docs.aws.amazon.com/aurora-dsql/latest/userguide/working-with-concurrency-control.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: ef-concurrency
    publisher: Microsoft
    title: 'Entity Framework Core documentation: Handling Concurrency Conflicts'
    url: https://learn.microsoft.com/en-us/ef/core/saving/concurrency
    accessed: "2026-12-24"
    license: All rights reserved
  - id: rfc-9110
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 9110: HTTP Semantics'
    url: https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.10
    accessed: "2026-12-23"
    license: IETF Trust Legal Provisions
    section: "409 Conflict"
  - id: node-postgres-pool
    publisher: node-postgres
    title: 'node-postgres documentation: pg.Pool'
    url: https://node-postgres.com/apis/pool
    accessed: "2026-12-24"
    license: All rights reserved
  - id: gitlab-transactions
    publisher: GitLab
    title: 'GitLab Docs: Transaction guidelines'
    url: https://docs.gitlab.com/development/database/transaction_guidelines/
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: gitlab-migration-style
    publisher: GitLab
    title: 'GitLab Docs: Migration Style Guide'
    url: https://docs.gitlab.com/development/migration_style_guide/#retry-mechanism-when-acquiring-database-locks
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: Retry mechanism when acquiring database locks
  - id: gitlab-avoiding-downtime
    publisher: GitLab
    title: 'GitLab Docs: Avoiding downtime in migrations'
    url: https://docs.gitlab.com/development/database/avoiding_downtime_in_migrations/
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: prisma-expand-contract
    publisher: Prisma
    title: 'Prisma''s Data Guide: Using the expand and contract pattern'
    url: https://www.prisma.io/dataguide/types/relational/expand-and-contract-pattern
    accessed: "2026-12-24"
    license: All rights reserved
---

# Transactions, locks, migrations

## In plain words

ACID transactions ensure multi-step balance transfers or inventory reservations commit atomically or roll back completely on error, while **isolation levels** govern which concurrent anomalies can occur. [src:postgres-transactions] [src:postgres-isolation] Under PostgreSQL's default `READ COMMITTED`, two simultaneous requests can both read `balance = 100`, compute `100 - 60 = 40` in application code, and write `40` back, so one withdrawal disappears (**lost update**) [src:postgres-isolation] [src:isolation-critique] unless protected by atomic updates (`UPDATE accounts SET balance = balance - $1 WHERE id = $2 AND balance >= $1`), pessimistic row locks (`SELECT ... FOR UPDATE`), or **optimistic concurrency control** (`WHERE id = $1 AND version = $2`). [src:postgres-isolation] [src:postgres-mvcc] [src:ef-concurrency] After a conditional update, check how many rows it changed: zero means no row met the condition, so roll back and refuse the request.

Because open transactions pin a connection from the pool until `COMMIT` or `ROLLBACK`, never perform external HTTP calls while holding an open database transaction. [src:gitlab-transactions] [src:node-postgres-pool] Keep transactions short, acquire locks on multiple rows in the same sorted ID order everywhere, so that these locks do not form a cycle [src:postgres-mvcc], and run the whole transaction again after a serialization failure (`SQLSTATE 40001`) or a deadlock (`SQLSTATE 40P01`). [src:postgres-retry] [src:aurora-dsql-concurrency]

Adding `NOT NULL` constraints or dropping columns directly in one DDL statement locks tables and can break live queries, so production backends evolve schemas with **expand-and-contract migrations** [src:postgres-alter-table] [src:gitlab-avoiding-downtime] [src:prisma-expand-contract]: first expand with a nullable column or concurrent index (`CREATE INDEX CONCURRENTLY`) [src:prisma-expand-contract] [src:postgres-create-index], next deploy code that dual-writes old and new columns, and only once every running instance dual-writes, backfill historical rows in small batches [src:prisma-expand-contract] [src:gitlab-migration-style] (one `UPDATE` that sets the new column from the old column of the same row, so it cannot write back a value it read earlier), switch reads to the new column, and only contract (drop the legacy column) in a final deploy once no running server references it. [src:prisma-expand-contract]

## Picture

```quarry-visual
caption: 'Four illustrated stages of an expand-and-contract migration: expand, dual-write from every running instance, backfill and switch reads to the new column, then contract (drop the legacy column once older versions are retired and legacy writes stop so no running version references it). [src:prisma-expand-contract]'
alt: 'Four sequential stage tiles for an expand-and-contract migration: 1. Expand col (Add nullable col), 2. Dual write (Write old + new), 3. Backfill (Copy & cutover), and 4. Contract (No refs, drop).'
drawing:
  kind: stage_tiles
  params:
    stages:
    - - "1. Expand col"
      - Add nullable col
    - - "2. Dual write"
      - Write old + new
    - - "3. Backfill"
      - Copy & cutover
    - - "4. Contract"
      - No refs, drop
  alt: Four connected stage tiles outlining an expand-and-contract migration from nullable column addition to dropping the legacy column once no references remain.
```

![Four connected stage tiles outlining an expand-and-contract migration from nullable column addition to dropping the legacy column once no references remain.](./assets/diagrams/transactions-isolation-migrations-picture-1.svg)

## Why it works

Lost updates can silently corrupt financial balances [src:isolation-critique], and blocking DDL locks (`ACCESS EXCLUSIVE` on a large table, for example 50 million rows) can shut every live query out of that table during a routine deploy. [src:postgres-mvcc] [src:gitlab-migration-style]

## The rule

Prevent lost updates with atomic conditional updates, `SELECT ... FOR UPDATE`, or version-checked optimistic locks [src:postgres-isolation] [src:postgres-mvcc] [src:ef-concurrency]; keep transactions short and avoid unrelated external network I/O while they are open [src:gitlab-transactions]; and apply schema changes through backward-compatible expand-and-contract steps with lock timeouts. [src:prisma-expand-contract] [src:gitlab-migration-style]

## How to do it

1. Prefer an atomic single-statement update (`SET stock = stock - $1 WHERE id = $2 AND stock >= $1`) when a business rule fits one row. Confirm the reservation only if it changed one row; zero rows means the item does not exist or has too little stock. [src:postgres-isolation]
2. Use optimistic locking (`version = version + 1 WHERE id = $1 AND version = $2`) for interactive edit forms, returning `409 Conflict` when zero rows update. [src:ef-concurrency] [src:rfc-9110]
3. Lock multiple rows in ascending primary-key order inside `SELECT ... FOR UPDATE` to break circular wait cycles between concurrent transfers [src:postgres-mvcc], and retry `40P01` or `40001` errors idempotently. [src:postgres-retry] [src:aurora-dsql-concurrency]
4. Run `ALTER TABLE` migrations with a short `lock_timeout` (for example `SET lock_timeout = '2s'`) so a blocked statement gives up instead of holding up the live queries that queue behind it. [src:gitlab-migration-style] Once it has the lock, those queries wait until its transaction ends, so keep that transaction short. [src:postgres-mvcc] Use `CONCURRENTLY` only for commands that support it such as `CREATE INDEX CONCURRENTLY`, which lets writes continue while it builds the index but cannot run inside a transaction block. [src:postgres-create-index]
5. Split column renames or type changes into expand (add a nullable column, then set the old column's default on it when that is a constant), dual-write in every running instance, batch backfill inside the database, the old column's indexes and constraints made again on the new one, `NOT NULL` included (dropping a column drops them [src:postgres-alter-table]), read cutover, retirement of older app versions, stopping writes to the legacy column (first drop its unique constraint, and its `NOT NULL` if it has no default) so no running version references it, and the final contract deploy that drops it. [src:prisma-expand-contract] [src:gitlab-avoiding-downtime] From PostgreSQL 18 on, add the `NOT NULL` constraint as `NOT VALID`, commit, and run `VALIDATE CONSTRAINT` in a second transaction, so that writes go on while PostgreSQL scans the table. [src:postgres-alter-table]

## Worked example

```quarry-example
- id: backend-development/databases-transactions-and-caching/transactions-isolation-migrations/optimistic-lock-conflict
  title: Prevent a lost update with optimistic version checking
  code: |
    const row = { id: 1, title: "v1 draft", version: 3 };

    function updateTitle(expectedVersion, newTitle) {
      // Equivalent to: UPDATE docs SET title=$1, version=version+1 WHERE id=1 AND version=$2
      if (row.version !== expectedVersion) {
        return { status: 409, reason: "stale-version", currentVersion: row.version };
      }
      row.title = newTitle;
      row.version += 1;
      return { status: 200, version: row.version, title: row.title };
    }

    // Both Alice and Bob read version 3 concurrently.
    console.log("Alice saves:", JSON.stringify(updateTitle(3, "Alice edit")));
    console.log("Bob saves:", JSON.stringify(updateTitle(3, "Bob edit")));
  stdin: ""
  output: |
    Alice saves: {"status":200,"version":4,"title":"Alice edit"}
    Bob saves: {"status":409,"reason":"stale-version","currentVersion":4}
  text: Alice advances `version` from `3` to `4`. When Bob submits his edit based on stale version `3`, the `WHERE version = 3` guard matches zero rows and returns `409 Conflict` instead of silently erasing Alice's work.
```

## Trace

```quarry-trace
caption: Match concurrency anomalies to the locking or isolation mechanism that addresses them
columns:
- Anomaly
- How it happens
- Protection
rows:
- cells:
  - Lost update
  - Two readers modify same row; last write clobbers first
  - Atomic `UPDATE`, `FOR UPDATE`, or `version` check.
  text: Read-modify-write loops under `READ COMMITTED` need an explicit guard. [src:isolation-critique]
- cells:
  - Write skew
  - Two txns check a multi-row invariant and update different rows
  - '`SERIALIZABLE` isolation, or updating one shared guard row before the check.'
  text: Snapshot isolation alone does not detect disjoint-row write skew. [src:ssi-postgres] The guard row must be updated, because locking it with `FOR UPDATE` and leaving it unchanged does not make a waiting snapshot transaction fail. [src:postgres-isolation]
- cells:
  - Deadlock (`40P01`)
  - Txn A locks row 1 then 2; Txn B locks row 2 then 1
  - Lock rows in deterministic sorted ID order.
  text: PostgreSQL detects the lock cycle, aborts one waiting transaction with `SQLSTATE 40P01` so the other can proceed, and the application retries the aborted transaction idempotently. [src:postgres-mvcc] [src:postgres-retry] [src:aurora-dsql-concurrency]
- cells:
  - Migration lock queue
  - '`ALTER TABLE` waits on slow query, queuing conflicting requests'
  - Set short `lock_timeout` for `ALTER TABLE`; use `CONCURRENTLY` where supported (e.g., `CREATE INDEX`).
  text: While `ALTER TABLE` waits for its `ACCESS EXCLUSIVE` lock, PostgreSQL queues later conflicting lock requests on the affected table behind it, including ordinary `SELECT` reads, stalling live endpoints until the migration's transaction commits or rolls back. [src:gitlab-migration-style] [src:postgres-mvcc]
```

## The trap

Calling a payment gateway API (for example, taking 2 to 10 seconds) inside an open `BEGIN ... COMMIT` transaction pins a pool connection, and keeps every row lock that the transaction already took, throughout the network round trip. [src:gitlab-transactions] [src:node-postgres-pool] Once slow calls hold every connection in the pool, unrelated routes wait for a free one. [src:node-postgres-pool] Record a `pending` row in a fast transaction, call the external API outside the transaction, then record the final state in a second fast transaction.

## Quick checks

```quarry-quick
- id: backend-development/databases-transactions-and-caching/transactions-isolation-migrations/qc-http-in-txn
  q: Two on-call doctors simultaneously run `SELECT count(*) FROM shifts WHERE on_call = true` under snapshot isolation, both see `count = 2`, and each updates their own distinct row to `on_call = false`, leaving zero doctors on call despite a rule requiring at least one. What concurrency anomaly occurred, why did row locks not stop it, and how can PostgreSQL prevent it?
  a: 'This anomaly is write skew: under snapshot isolation, both transactions read the same snapshot and updated disjoint rows, so neither hit a single-row lock conflict. Prevent it with `SERIALIZABLE` isolation (retrying `SQLSTATE 40001` idempotently) or by making both transactions `UPDATE` one shared guard row before they count, so the second one fails with `40001` and retries.'
  why: Row-level write locks guard only conflicting updates to the same row; a rule that spans several rows needs a check that covers them all.
  cite: ssi-postgres
- id: backend-development/databases-transactions-and-caching/transactions-isolation-migrations/qc-deadlock-order
  q: A backend has a single-row inventory endpoint that decrements `stock` by 1 and an interactive document editor where users save title edits. Which concurrency control fits each endpoint, and how should the application handle a PostgreSQL `SQLSTATE 40P01` or `40001` abort?
  a: Use an atomic conditional `UPDATE` (`SET stock = stock - $1 WHERE id = $2 AND stock >= $1`) for the single-row inventory decrement, and refuse the order when it changes zero rows. Use optimistic concurrency control (`WHERE id = $1 AND version = $2`, returning `409 Conflict` when zero rows update) for the interactive document editor. If a transaction aborts with deadlock (`40P01`) or serialization failure (`40001`), retry the transaction idempotently.
  why: Single-row invariants avoid multi-statement lock overhead via one conditional `UPDATE`, interactive forms avoid holding row locks across user think time via version checks, and retrying `40P01` or `40001` recovers cleanly from residual lock or isolation conflicts.
  cite: postgres-retry
- id: backend-development/databases-transactions-and-caching/transactions-isolation-migrations/qc-expand-contract
  q: Why does renaming a database column directly with `ALTER TABLE RENAME COLUMN` break rolling deploys?
  a: Existing server instances still run queries referencing the old column name and immediately fail with column-not-found errors.
  why: Expand-and-contract keeps both old and new columns alive until every server instance has switched reads and older versions are retired.
  cite: gitlab-avoiding-downtime
```
