---
id: "839452a9-50be-5b12-9998-d76db6070ff4"
slug: transactions-and-acid-guarantees
title: Transactions, ACID, and isolation
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: sql/transactions-indexing-and-query-safety/transactions-and-acid-guarantees
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pg-transactions
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 3.4 Transactions'
    url: https://www.postgresql.org/docs/current/tutorial-transactions.html
    accessed: "2026-12-09"
    license: PostgreSQL License
  - id: pg-isolation
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 13.2 Transaction Isolation'
    url: https://www.postgresql.org/docs/current/transaction-iso.html
    accessed: "2026-12-09"
    license: PostgreSQL License
  - id: sqlite-txn
    publisher: SQLite Consortium
    title: 'SQLite Query Language: Transaction'
    url: https://www.sqlite.org/lang_transaction.html
    accessed: "2026-12-09"
    license: Public Domain
---

# Transactions, ACID, and isolation

## In plain words

A transaction groups one or more SQL statements into an all-or-nothing unit of work bounded by `BEGIN`, `COMMIT`, and `ROLLBACK`. The SQL transaction model defines four ACID properties: Atomicity (all statements commit or roll back together), Consistency (constraints hold across transitions), Isolation (concurrent transactions are separated according to the chosen isolation level), and Durability (committed changes persist after completion). [src:pg-transactions] [src:sqlite-txn]

## Picture

```quarry-visual
caption: Every transaction starts Active and ends permanently applied (Committed) or fully undone (Aborted). [src:pg-transactions]
alt: A state diagram starting at Active, transitioning via COMMIT to Committed and end, or via ROLLBACK to Aborted and end.
drawing:
  kind: mermaid
  params:
    source: |-
      stateDiagram-v2
        [*] --> Active
        Active --> Committed : COMMIT
        Active --> Aborted : ROLLBACK
        Committed --> [*]
        Aborted --> [*]
    title: Transaction state lifecycle
  alt: 'State diagram: start -> Active -> Committed (COMMIT) -> end, or Active -> Aborted (ROLLBACK) -> end.'
```

![State diagram: start -> Active -> Committed (COMMIT) -> end, or Active -> Aborted (ROLLBACK) -> end.](./assets/diagrams/transactions-and-acid-guarantees-picture-1.svg)

## Why it works

Transferring 50 from Ana to Ben requires two `UPDATE` statements: debiting Ana and crediting Ben. Without a transaction, an error or crash between the two statements leaves only the first update applied. Under ACID transaction semantics, Atomicity treats the grouped statements as one unit that either commits whole or rolls back whole, Consistency checks declared schema constraints before commit, Isolation controls which intermediate writes concurrent sessions can observe, and Durability records committed changes to persistent storage. [src:pg-transactions]

The SQL standard defines four isolation levels (`READ UNCOMMITTED`, `READ COMMITTED`, `REPEATABLE READ`, and `SERIALIZABLE`) classified by which concurrency anomalies they permit: dirty reads (reading uncommitted writes), non-repeatable reads (re-reading a row whose value changed after another commit), and phantom reads (re-running a range query and seeing newly committed rows). [src:pg-isolation]

## The rule

Wrap multi-statement state changes in `BEGIN` and `COMMIT`, undo failed or canceled work with `ROLLBACK` (or partial `SAVEPOINT` / `ROLLBACK TO`), and set the transaction isolation level according to which concurrency anomalies (dirty reads, non-repeatable reads, or phantom reads) the workload must disallow. [src:pg-transactions] [src:pg-isolation]

## How to do it

1. Open an explicit transaction with `BEGIN TRANSACTION` (or `BEGIN`) before related writes that must succeed or fail together.
2. Keep external network calls and user prompts outside `BEGIN ... COMMIT` blocks so transaction locks are held only while the database statements run. [src:pg-isolation] [src:sqlite-txn]
3. Use `SAVEPOINT name` and `ROLLBACK TO SAVEPOINT name` when one recoverable step inside a larger transaction must unwind without discarding earlier work.
4. Finish with `COMMIT` once every check passes (including after unwinding and recovering from a step with `ROLLBACK TO SAVEPOINT`), or `ROLLBACK` the entire transaction on an unrecovered application or constraint error. [src:pg-transactions]

## Worked example

```quarry-example
- id: sql/transactions-indexing-and-query-safety/transactions-and-acid-guarantees/atomic-transfer-rollback
  title: Commit one balance transfer and roll back an aborted second transfer
  code: |-
    CREATE TABLE accounts (
      name TEXT PRIMARY KEY,
      balance INTEGER NOT NULL CHECK (balance >= 0)
    );
    INSERT INTO accounts VALUES ('Ana', 200), ('Ben', 100);

    BEGIN TRANSACTION;
    UPDATE accounts SET balance = balance - 50 WHERE name = 'Ana';
    UPDATE accounts SET balance = balance + 50 WHERE name = 'Ben';
    COMMIT;

    BEGIN TRANSACTION;
    UPDATE accounts SET balance = balance - 90 WHERE name = 'Ana';
    ROLLBACK;

    SELECT name, balance
    FROM accounts
    ORDER BY name;
  stdin: ""
  output: "name | balance\n-----+--------\nAna  | 150    \nBen  | 150    \n"
  text: The first transaction commits both updates atomically (Ana 150, Ben 150, total 300). The second transaction rolls back Ana's deduction, leaving her balance at 150. [src:sqlite-txn]
- id: sql/transactions-indexing-and-query-safety/transactions-and-acid-guarantees/savepoint-partial-rollback
  title: Undo one step inside a transaction with SAVEPOINT
  code: |-
    CREATE TABLE ledger (
      id INTEGER PRIMARY KEY,
      note TEXT NOT NULL
    );

    BEGIN TRANSACTION;
    INSERT INTO ledger VALUES (1, 'Deposit posted');
    SAVEPOINT before_bonus;
    INSERT INTO ledger VALUES (2, 'Mistaken bonus');
    ROLLBACK TO SAVEPOINT before_bonus;
    RELEASE SAVEPOINT before_bonus;
    INSERT INTO ledger VALUES (3, 'Fee adjusted');
    COMMIT;

    SELECT id, note
    FROM ledger
    ORDER BY id;
  stdin: ""
  output: "id | note          \n---+---------------\n1  | Deposit posted\n3  | Fee adjusted  \n"
  text: '`ROLLBACK TO SAVEPOINT before_bonus` discards row 2 while keeping row 1 inside the open transaction, and `COMMIT` persists rows 1 and 3 together. [src:pg-transactions]'
```

## Trace

```quarry-trace
caption: Standard SQL isolation levels and which read anomalies each allows according to the SQL standard and PostgreSQL documentation [src:pg-isolation]
columns:
- Isolation level
- Dirty read
- Non-repeatable read
- Phantom read
rows:
- cells:
  - READ UNCOMMITTED
  - Allowed (not in PG)
  - Allowed
  - Allowed
  text: Weakest SQL standard level; PostgreSQL treats it as READ COMMITTED. [src:pg-isolation]
- cells:
  - READ COMMITTED
  - Not allowed
  - Allowed
  - Allowed
  text: 'PostgreSQL default: takes a fresh snapshot of committed data for each statement and also lets the transaction see its own earlier writes. [src:pg-isolation]'
- cells:
  - REPEATABLE READ
  - Not allowed
  - Not allowed
  - Allowed (not in PG)
  text: In PostgreSQL, reuses the snapshot taken at the first non-transaction-control statement for subsequent reads (the SQL standard specifies only which anomalies are allowed and leaves the implementation open). [src:pg-isolation]
- cells:
  - SERIALIZABLE
  - Not allowed
  - Not allowed
  - Not allowed
  text: 'Strictest standard level: emulates serial execution, so committed outcomes match running transactions one after another. [src:pg-isolation]'
```

## The trap

Reading a balance in application code, computing `new_balance = balance - 50`, and issuing `UPDATE accounts SET balance = new_balance` under default `READ COMMITTED` allows a lost update when two concurrent withdrawals read the same starting balance. Perform relative updates atomically (`SET balance = balance - 50 WHERE balance >= 50`), lock the row (`SELECT ... FOR UPDATE`), or raise the isolation level. [src:pg-isolation]

## Quick checks

```quarry-quick
- id: sql/transactions-indexing-and-query-safety/transactions-and-acid-guarantees/qc-acid-atomicity
  q: Which ACID property specifies that a transaction either commits all of its updates or, on a full rollback without savepoints, undoes earlier updates as one unit?
  a: Atomicity.
  why: 'Atomicity treats all statements in a transaction as one indivisible unit: all commit or all roll back.'
  cite: pg-transactions
- id: sql/transactions-indexing-and-query-safety/transactions-and-acid-guarantees/qc-dirty-read
  q: What is a dirty read in concurrent database transactions?
  a: Reading data written by another transaction that has not committed and may later roll back.
  why: READ COMMITTED and higher isolation levels disallow dirty reads, meaning queries never see uncommitted writes from another transaction (a transaction can still see its own earlier writes).
  cite: pg-isolation
```
