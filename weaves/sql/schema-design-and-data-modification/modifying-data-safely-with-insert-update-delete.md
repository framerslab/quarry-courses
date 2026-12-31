---
id: "59f7eb6f-8800-5d98-bf26-bc7288e2e0c4"
slug: modifying-data-safely-with-insert-update-delete
title: Targeted INSERT, UPDATE, and DELETE
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: sql/schema-design-and-data-modification/modifying-data-safely-with-insert-update-delete
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pg-dml
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 2.9 Deletions'
    url: https://www.postgresql.org/docs/current/tutorial-delete.html
    accessed: "2026-12-25"
    license: PostgreSQL License
  - id: sqlite-returning
    publisher: SQLite Consortium
    title: 'SQLite Query Language: RETURNING'
    url: https://www.sqlite.org/lang_returning.html
    accessed: "2026-12-09"
    license: Public Domain
  - id: sqlite-upsert
    publisher: SQLite Consortium
    title: 'SQLite Query Language: UPSERT (ON CONFLICT)'
    url: https://www.sqlite.org/lang_upsert.html
    accessed: "2026-12-09"
    license: Public Domain
  - id: mysql-glossary
    publisher: Oracle (MySQL)
    title: 'MySQL 8.4 Reference Manual: MySQL Glossary'
    url: https://dev.mysql.com/doc/refman/8.4/en/glossary.html#glos_dml
    accessed: "2026-12-25"
    license: All rights reserved
    section: DML
  - id: aalto-updating-deleting
    publisher: Aalto University
    title: 'Aalto OpenCS, Databases: Updating and Deleting Data'
    url: https://opencs.aalto.fi/en/courses/databases/part-2/8-updating-and-deleting-data
    accessed: "2026-12-25"
    license: All rights reserved
  - id: pg-transactions
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 3.4 Transactions'
    url: https://www.postgresql.org/docs/current/tutorial-transactions.html
    accessed: "2026-12-23"
    license: PostgreSQL License
  - id: pg-insert
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: INSERT'
    url: https://www.postgresql.org/docs/current/sql-insert.html
    accessed: "2026-12-24"
    license: PostgreSQL License
  - id: pg-inserting-data
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 6.1 Inserting Data'
    url: https://www.postgresql.org/docs/current/dml-insert.html
    accessed: "2026-12-25"
    license: PostgreSQL License
---

# Targeted INSERT, UPDATE, and DELETE

## In plain words

Data Manipulation Language (`INSERT`, `UPDATE`, and `DELETE`) adds, edits, and removes rows inside existing tables. [src:mysql-glossary] [src:aalto-updating-deleting] Because an `UPDATE` or `DELETE` without a `WHERE` clause modifies or removes every row in the table, a targeted write workflow previews the exact `WHERE` predicate with `SELECT` first and inspects modified rows with `RETURNING`. [src:aalto-updating-deleting] [src:sqlite-returning]

## Picture

```quarry-visual
caption: Preview target rows with SELECT using the same WHERE clause before running UPDATE or DELETE. [src:aalto-updating-deleting]
alt: 'A left-to-right flowchart: 1. Write WHERE, 2. Run SELECT, decision Rows right?, Yes branch to 3. Run UPDATE, then RETURNING check.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        W[1. Write WHERE] --> S[2. Run SELECT]
        S --> V{Rows right?}
        V -->|Yes| U[3. Run UPDATE]
        U --> R((RETURNING check))
    title: Targeted mutation workflow
  alt: 'Flowchart: 1. Write WHERE -> 2. Run SELECT -> Rows right? -> Yes -> 3. Run UPDATE -> RETURNING check.'
```

![Flowchart: 1. Write WHERE -> 2. Run SELECT -> Rows right? -> Yes -> 3. Run UPDATE -> RETURNING check.](./assets/diagrams/modifying-data-safely-with-insert-update-delete-picture-1.svg)

## Why it works

Unlike a `SELECT` query, `UPDATE` and `DELETE` immediately alter stored records. [src:aalto-updating-deleting] [src:pg-transactions] Running `SELECT` with the same `WHERE` clause first displays the matching rows and primary keys before the write executes, and appending `RETURNING` returns the columns of each row the statement itself inserted, updated, or deleted. Rows removed by a cascade are not listed. [src:aalto-updating-deleting] [src:sqlite-returning]

Listing explicit target columns in `INSERT INTO tbl (col1, col2) VALUES (...)` maps each supplied value to its named column rather than relying on the table's positional column order, so omitted columns take their `DEFAULT` value (or `NULL`). To either insert a new key or update a conflicting key in one statement, `INSERT ... ON CONFLICT (key) DO UPDATE` combines both branches atomically. [src:pg-insert]

## The rule

List explicit column names in `INSERT` [src:pg-inserting-data], preview the exact `WHERE` predicate with `SELECT` before running `UPDATE` or `DELETE` [src:aalto-updating-deleting], use `RETURNING` to inspect modified rows [src:sqlite-returning], and use `INSERT ... ON CONFLICT DO UPDATE` for upserts (choosing an assignment such as `col = excluded.col` when replaying the same incoming value must leave that column unchanged, since an additive update like `qty = tbl.qty + excluded.qty` changes the stored quantity on each replay whenever adding the increment produces a different stored value). [src:sqlite-upsert]

## How to do it

1. Write `INSERT INTO tbl (col1, col2) VALUES (...), (...)` with explicit column names rather than relying on positional column order.
2. Before any `UPDATE` or `DELETE`, run a `SELECT` with the exact same `WHERE` clause and confirm the returned row count matches your expectation.
3. Append `RETURNING id, ...` to `INSERT`, `UPDATE`, or `DELETE` so the database reports the rows that statement changed directly.
4. Use `INSERT INTO tbl (...) VALUES (...) ON CONFLICT (key) DO UPDATE SET col = excluded.col` (or accumulate with `tbl.qty + excluded.qty`) when merging new and existing records.

## Worked example

```quarry-example
- id: sql/schema-design-and-data-modification/modifying-data-safely-with-insert-update-delete/safe-update-returning
  title: Preview a row with SELECT, update it, and inspect the result with RETURNING
  code: |-
    CREATE TABLE tasks (
      id INTEGER PRIMARY KEY,
      title TEXT NOT NULL,
      status TEXT NOT NULL
    );
    INSERT INTO tasks (id, title, status) VALUES
      (1, 'Backup DB', 'open'),
      (2, 'Clean logs', 'done'),
      (3, 'Rotate keys', 'open');

    SELECT id, title, status
    FROM tasks
    WHERE id = 1;

    UPDATE tasks
    SET status = 'done'
    WHERE id = 1
    RETURNING id, title, status;
  stdin: ""
  output: "id | title     | status\n---+-----------+-------\n1  | Backup DB | open  \n\nid | title     | status\n---+-----------+-------\n1  | Backup DB | done  \n"
  text: The `SELECT` preview confirms that `WHERE id = 1` matches only row 1 (`'open'`) before modifying the table. `UPDATE ... RETURNING` then returns the updated row (`status = 'done'`) directly from the write statement. [src:aalto-updating-deleting] [src:sqlite-returning]
- id: sql/schema-design-and-data-modification/modifying-data-safely-with-insert-update-delete/upsert-and-safe-delete
  title: Merge stock with ON CONFLICT DO UPDATE and preview before deleting zero-stock rows
  code: |-
    CREATE TABLE inventory (
      sku TEXT NOT NULL PRIMARY KEY,
      qty INTEGER NOT NULL CHECK (qty >= 0)
    );
    INSERT INTO inventory (sku, qty) VALUES
      ('MUG-1', 10),
      ('OLD-9', 0);

    INSERT INTO inventory (sku, qty) VALUES
      ('MUG-1', 5),
      ('BAG-2', 8)
    ON CONFLICT (sku) DO UPDATE
    SET qty = inventory.qty + excluded.qty
    RETURNING sku, qty;

    SELECT sku, qty
    FROM inventory
    WHERE qty = 0;

    DELETE FROM inventory
    WHERE qty = 0
    RETURNING sku, qty;

    SELECT sku, qty
    FROM inventory
    ORDER BY sku;
  stdin: ""
  output: "sku   | qty\n------+----\nMUG-1 | 15 \nBAG-2 | 8  \n\nsku   | qty\n------+----\nOLD-9 | 0  \n\nsku   | qty\n------+----\nOLD-9 | 0  \n\nsku   | qty\n------+----\nBAG-2 | 8  \nMUG-1 | 15 \n"
  text: '`excluded.qty` refers to the incoming row''s value: `MUG-1` conflicts on `sku` and adds 5 to 10 (giving 15; replaying this statement on `MUG-1` adds 5 again to produce 20, whereas `SET qty = excluded.qty` leaves `qty` unchanged when replayed with the same value), `BAG-2` inserts at 8, and `RETURNING` outputs both affected rows (the order of rows returned by `RETURNING` is unspecified). [src:sqlite-upsert] [src:sqlite-returning] Next, `SELECT ... WHERE qty = 0` previews `OLD-9` before `DELETE ... RETURNING` removes and reports it, and the final `SELECT` lists the remaining stock in sorted order. [src:aalto-updating-deleting] [src:sqlite-returning]'
```

## Trace

```quarry-trace
caption: Row-by-row effect of the upsert and conditional delete on inventory
columns:
- Statement
- Row affected
- Table state after
rows:
- cells:
  - Initial INSERT
  - MUG-1 (10), OLD-9 (0)
  - 'MUG-1: 10, OLD-9: 0'
  text: Seeds two starting SKUs.
- cells:
  - ON CONFLICT upsert + RETURNING
  - MUG-1 collides; BAG-2 is new
  - 'MUG-1: 15, OLD-9: 0, BAG-2: 8'
  text: Updates MUG-1 to 10 + 5 = 15, inserts BAG-2, and returns both rows.
- cells:
  - SELECT preview + DELETE WHERE qty = 0 RETURNING
  - OLD-9 matches qty = 0
  - 'BAG-2: 8, MUG-1: 15'
  text: Previews OLD-9, deletes it, and returns the deleted row.
```

## The trap

Running `UPDATE accounts SET active = 0;` or `DELETE FROM accounts;` with no `WHERE` clause is valid SQL and silently updates or deletes EVERY row in the table. [src:aalto-updating-deleting] [src:pg-dml] Always write and test the `WHERE` clause in a `SELECT` first, and wrap risky batch edits inside a transaction so you can `ROLLBACK` if the affected row count surprises you. [src:aalto-updating-deleting] [src:pg-transactions]

## Quick checks

```quarry-quick
- id: sql/schema-design-and-data-modification/modifying-data-safely-with-insert-update-delete/qc-missing-where
  q: What happens if you execute `DELETE FROM invoices;` without a `WHERE` clause?
  a: Every row in the `invoices` table is deleted (the empty table structure remains).
  why: Without a WHERE predicate, DELETE matches every row in the target table.
  cite: pg-dml
- id: sql/schema-design-and-data-modification/modifying-data-safely-with-insert-update-delete/qc-excluded-alias
  q: In `ON CONFLICT (sku) DO UPDATE SET qty = inventory.qty + excluded.qty`, what does `excluded.qty` refer to?
  a: The `qty` value from the incoming `INSERT` row that triggered the conflict.
  why: SQLite and PostgreSQL expose the proposed row that could not be inserted under the special qualifier `excluded`.
  cite: sqlite-upsert
```
