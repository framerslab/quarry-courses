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
  - id: kleppmann-ddia
    publisher: O'Reilly Media
    title: 'Martin Kleppmann: Designing Data-Intensive Applications (Transactions & Isolation)'
    url: https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/
    accessed: "2026-12-09"
  - id: postgres-mvcc
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: Concurrency Control and Explicit Locking'
    url: https://www.postgresql.org/docs/current/mvcc.html
    accessed: "2026-12-09"
  - id: fowler-poeaa
    publisher: Addison-Wesley / Pearson
    title: 'Martin Fowler: Patterns of Enterprise Application Architecture'
    url: https://www.pearson.com/en-us/subject-catalog/p/patterns-of-enterprise-application-architecture/P200000009080/9780321127426
    accessed: "2026-12-09"
  - id: harvard-cs50w
    publisher: Harvard University
    title: 'Harvard CS50W: Schema Migrations'
    url: https://cs50.harvard.edu/web/
    accessed: "2026-12-09"
---

# Transactions, locks, migrations

## In plain words

ACID transactions ensure multi-step balance transfers or inventory reservations commit atomically or roll back completely on error, while **isolation levels** govern which concurrent anomalies can occur. Under PostgreSQL's default `READ COMMITTED`, two simultaneous requests reading `balance = 100` and each subtracting `60` can both overwrite the row (**lost update**), leaving an invalid balance unless protected by atomic updates (`UPDATE accounts SET balance = balance - $1 WHERE id = $2 AND balance >= $1`), pessimistic row locks (`SELECT ... FOR UPDATE`), or **optimistic concurrency control** (`WHERE id = $1 AND version = $2`). [src:kleppmann-ddia] [src:postgres-mvcc]

Because open transactions pin a connection from the pool until `COMMIT` or `ROLLBACK`, never perform external HTTP calls while holding an open database transaction. Keep transactions short, acquire locks on multiple rows in a deterministic sorted ID order to prevent deadlocks, and retry serialization failures (`SQLSTATE 40001`) and deadlocks (`SQLSTATE 40P01`) idempotently. [src:kleppmann-ddia] [src:postgres-mvcc]

Adding `NOT NULL` constraints or dropping columns directly in one DDL statement locks tables and breaks live queries, so production backends evolve schemas with **expand-and-contract migrations**: first expand with a nullable column or concurrent index (`CREATE INDEX CONCURRENTLY`), next deploy code that dual-writes old and new columns, then backfill historical rows in small batches, switch reads to the new column, and only contract (drop the legacy column) in a final deploy once no running server references it. [src:fowler-poeaa] [src:harvard-cs50w]

## Picture

```quarry-visual
caption: 'Four illustrated stages of an expand-and-contract migration: expand, dual-write, backfill and switch reads to the new column, then contract (drop the legacy column once older versions are retired and legacy writes stop so no running version references it). [src:fowler-poeaa] [src:harvard-cs50w]'
alt: 'Four sequential stage tiles for an expand-and-contract migration: 1. Expand col (Add nullable col), 2. Dual write (Write old + new), 3. Backfill (Copy & cutover), and 4. Contract (No refs, drop). [src:fowler-poeaa] [src:harvard-cs50w]'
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
  alt: Four connected stage tiles outlining an expand-and-contract migration from nullable column addition to dropping the legacy column once no references remain. [src:fowler-poeaa] [src:harvard-cs50w]
```

![Four connected stage tiles outlining an expand-and-contract migration from nullable column addition to dropping the legacy column once no references remain.](./assets/diagrams/transactions-isolation-migrations-picture-1.svg)

## Why it works

Lost updates silently corrupt financial balances under concurrency, and blocking DDL locks (`ACCESS EXCLUSIVE` on a large table, for example 50 million rows) can take an entire production API offline for minutes during a routine deploy. [src:kleppmann-ddia] [src:postgres-mvcc]

## The rule

Prevent lost updates with atomic conditional updates, `SELECT ... FOR UPDATE`, or version-checked optimistic locks; keep transactions short and avoid unrelated external network I/O while they are open; and apply schema changes through backward-compatible expand-and-contract steps with lock timeouts. [src:kleppmann-ddia] [src:postgres-mvcc]

## How to do it

1. Prefer atomic single-statement updates (`SET stock = stock - $1 WHERE id = $2 AND stock >= $1`) whenever a business invariant fits one row. [src:kleppmann-ddia]
2. Use optimistic locking (`version = version + 1 WHERE id = $1 AND version = $2`) for interactive edit forms, returning `409 Conflict` when zero rows update. [src:kleppmann-ddia]
3. Lock multiple rows in ascending primary-key order inside `SELECT ... FOR UPDATE` to break circular wait cycles between concurrent transfers, and retry `40P01` or `40001` errors idempotently. [src:postgres-mvcc]
4. Run `ALTER TABLE` migrations with a short `lock_timeout` (for example `SET lock_timeout = '2s'`) so blocked DDL aborts quickly and limits how long later conflicting live queries can queue behind it, and use `CONCURRENTLY` only for commands that support it such as `CREATE INDEX CONCURRENTLY`. [src:postgres-mvcc]
5. Split column renames or type changes into expand, dual-write, batch backfill, read cutover, retirement of older app versions, stopping writes to the legacy column so no running version references it, and the final contract deploy that drops it. [src:fowler-poeaa] [src:harvard-cs50w]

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
  text: Alice advances `version` from `3` to `4`. When Bob submits his edit based on stale version `3`, the `WHERE version = 3` guard matches zero rows and returns `409 Conflict` instead of silently erasing Alice's work. [src:kleppmann-ddia]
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
  text: Read-modify-write loops under `READ COMMITTED` need an explicit guard. [src:kleppmann-ddia]
- cells:
  - Write skew
  - Two txns check a multi-row invariant and update different rows
  - '`SERIALIZABLE` isolation or materializing a shared lock row.'
  text: Snapshot isolation alone does not detect disjoint-row write skew. [src:kleppmann-ddia]
- cells:
  - Deadlock (`40P01`)
  - Txn A locks row 1 then 2; Txn B locks row 2 then 1
  - Lock rows in deterministic sorted ID order.
  text: PostgreSQL detects the lock cycle, aborts one waiting transaction with `SQLSTATE 40P01` so the other can proceed, and the application retries the aborted transaction idempotently. [src:postgres-mvcc]
- cells:
  - Migration lock queue
  - '`ALTER TABLE` waits on slow query, queuing conflicting requests'
  - Set short `lock_timeout` for `ALTER TABLE`; use `CONCURRENTLY` where supported (e.g., `CREATE INDEX`).
  text: While `ALTER TABLE` waits for its `ACCESS EXCLUSIVE` lock, PostgreSQL queues later conflicting lock requests on the affected table behind it, including ordinary `SELECT` reads, stalling live endpoints until the DDL completes or aborts. [src:postgres-mvcc]
```

## The trap

Calling a payment gateway API (for example, taking 2 to 10 seconds) inside an open `BEGIN ... COMMIT` transaction holds row locks and pins a pool connection throughout the network round trip. Under a mild slowdown, the entire connection pool saturates and stalls unrelated routes. Record a `pending` row in a fast transaction, call the external API outside the transaction, then record the final state in a second fast transaction. [src:kleppmann-ddia]

## Quick checks

```quarry-quick
- id: backend-development/databases-transactions-and-caching/transactions-isolation-migrations/qc-http-in-txn
  q: Two on-call doctors simultaneously run `SELECT count(*) FROM shifts WHERE on_call = true` under snapshot isolation, both see `count = 2`, and each updates their own distinct row to `on_call = false`, leaving zero doctors on call despite a rule requiring at least one. What concurrency anomaly occurred, why did row locks not stop it, and how can PostgreSQL prevent it?
  a: 'This anomaly is write skew: under snapshot isolation, both transactions read the same snapshot and updated disjoint rows, so neither hit a single-row lock conflict. Prevent it with `SERIALIZABLE` isolation (retrying `SQLSTATE 40001` idempotently) or by locking a shared guard row with `SELECT ... FOR UPDATE`.'
  why: Row-level write locks guard only conflicting updates to the same row; invariants spanning multiple disjoint rows require `SERIALIZABLE` isolation or explicit locking on a shared guard row.
  cite: kleppmann-ddia
- id: backend-development/databases-transactions-and-caching/transactions-isolation-migrations/qc-deadlock-order
  q: A backend has a single-row inventory endpoint that decrements `stock` by 1 and an interactive document editor where users save title edits. Which concurrency control fits each endpoint, and how should the application handle a PostgreSQL `SQLSTATE 40P01` or `40001` abort?
  a: Use an atomic conditional `UPDATE` (`SET stock = stock - $1 WHERE id = $2 AND stock >= $1`) for the single-row inventory decrement, and use optimistic concurrency control (`WHERE id = $1 AND version = $2`, returning `409 Conflict` when zero rows update) for the interactive document editor. If a transaction aborts with deadlock (`40P01`) or serialization failure (`40001`), retry the transaction idempotently.
  why: Single-row invariants avoid multi-statement lock overhead via one conditional `UPDATE`, interactive forms avoid holding row locks across user think time via version checks, and retrying `40P01` or `40001` recovers cleanly from residual lock or isolation conflicts.
  cite: postgres-mvcc
- id: backend-development/databases-transactions-and-caching/transactions-isolation-migrations/qc-expand-contract
  q: Why does renaming a database column directly with `ALTER TABLE RENAME COLUMN` break rolling deploys?
  a: Existing server instances still run queries referencing the old column name and immediately fail with column-not-found errors.
  why: Expand-and-contract keeps both old and new columns alive until every server instance has switched reads and older versions are retired.
  cite: fowler-poeaa
```
