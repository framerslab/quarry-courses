---
id: "2fbb62f5-9c34-5c5f-b80e-0d006023f6a9"
slug: creating-and-querying-views
title: Creating and querying SQL views
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: sql/views-ctes-and-window-functions/creating-and-querying-views
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pg-views
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 3.2 Views'
    url: https://www.postgresql.org/docs/current/tutorial-views.html
    accessed: "2026-12-09"
    license: PostgreSQL License
  - id: pg-create-view
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: CREATE VIEW'
    url: https://www.postgresql.org/docs/current/sql-createview.html
    accessed: "2026-12-09"
    license: PostgreSQL License
  - id: sqlite-view
    publisher: SQLite Consortium
    title: 'SQLite Query Language: CREATE VIEW'
    url: https://www.sqlite.org/lang_createview.html
    accessed: "2026-12-09"
    license: Public Domain
---

# Creating and querying SQL views

## In plain words

A SQL view is a named, stored `SELECT` query that behaves like a virtual table when you query it. Creating a view stores its query definition rather than copying row data, so every `SELECT` against the view re-runs against the live base tables and always sees newly inserted or updated rows. [src:pg-views] [src:sqlite-view]

## Picture

```quarry-visual
caption: A view stores a reusable query over base tables and evaluates live rows whenever queried. [src:pg-views]
alt: A left-to-right flowchart showing base tables orders and customers feeding into VIEW paid_orders, which runs a Live query to produce SELECT output.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        O[(orders)] --> V[VIEW paid_orders]
        C[(customers)] --> V
        V -->|Live query| R((SELECT output))
    title: Virtual view over base tables
  alt: Flowchart from orders and customers tables to VIEW paid_orders, then Live query to SELECT output.
```

![Flowchart from orders and customers tables to VIEW paid_orders, then Live query to SELECT output.](./assets/diagrams/creating-and-querying-views-picture-1.svg)

## Why it works

A view stores a multi-table join, filter, or column projection under one name so callers can reference that name instead of repeating the full `SELECT` statement. By listing only selected columns in the view definition, the view omits other base-table columns such as `email` from its output schema. [src:pg-views]

Because a standard view stores no snapshot of rows, every query against it runs its underlying `SELECT` against current base tables. In PostgreSQL, views built from joins, `GROUP BY`, or `DISTINCT` are not directly updatable; in SQLite, all views are read-only by default, so `INSERT`, `UPDATE`, and `DELETE` fail unless custom `INSTEAD OF` triggers are defined on the view. [src:pg-create-view] [src:sqlite-view]

## The rule

Define a view with `CREATE VIEW name AS SELECT ...` using explicit column names, query it like any table, and remove it with `DROP VIEW IF EXISTS name`. A standard view always reads current base-table data and stores no separate copy of rows. [src:pg-create-view] [src:sqlite-view]

## How to do it

1. Write and verify the underlying `SELECT` query with explicit column names and unambiguous aliases.
2. Wrap it in `CREATE VIEW view_name AS ...` so downstream queries can read from `view_name` directly.
3. Query the view with `SELECT`, `WHERE`, and `ORDER BY` in the same way as a base table.
4. When changing a view's definition, drop and recreate it (or use `CREATE OR REPLACE VIEW` in PostgreSQL) while preserving existing column names, types, and order that callers depend on. [src:pg-create-view]

## Worked example

```quarry-example
- id: sql/views-ctes-and-window-functions/creating-and-querying-views/live-view-updates
  title: Verify that a view reflects rows inserted after CREATE VIEW
  code: |-
    CREATE TABLE customers (
      id INTEGER PRIMARY KEY,
      name TEXT NOT NULL
    );
    CREATE TABLE orders (
      id INTEGER PRIMARY KEY,
      customer_id INTEGER NOT NULL,
      status TEXT NOT NULL,
      amount INTEGER NOT NULL
    );
    INSERT INTO customers VALUES (1, 'Ana'), (2, 'Ben');
    INSERT INTO orders VALUES (10, 1, 'paid', 60), (11, 2, 'draft', 45);

    CREATE VIEW paid_orders AS
    SELECT o.id AS order_id, c.name, o.amount
    FROM orders AS o
    INNER JOIN customers AS c ON c.id = o.customer_id
    WHERE o.status = 'paid';

    INSERT INTO orders VALUES (12, 2, 'paid', 90);

    SELECT order_id, name, amount
    FROM paid_orders
    ORDER BY order_id;
  stdin: ""
  output: "order_id | name | amount\n---------+------+-------\n10       | Ana  | 60    \n12       | Ben  | 90    \n"
  text: Order 12 is inserted after `CREATE VIEW`, yet querying `paid_orders` immediately returns both order 10 and order 12 because the view re-executes against the live tables. [src:pg-views]
- id: sql/views-ctes-and-window-functions/creating-and-querying-views/view-hiding-columns
  title: Project a subset of columns through a view
  code: |-
    CREATE TABLE accounts (
      id INTEGER PRIMARY KEY,
      username TEXT NOT NULL,
      email TEXT NOT NULL,
      plan TEXT NOT NULL
    );
    INSERT INTO accounts VALUES
      (1, 'nora', 'nora@example.org', 'pro'),
      (2, 'omar', 'omar@example.org', 'free');

    CREATE VIEW public_profiles AS
    SELECT id, username, plan
    FROM accounts;

    SELECT id, username, plan
    FROM public_profiles
    ORDER BY id;
  stdin: ""
  output: "id | username | plan\n---+----------+-----\n1  | nora     | pro \n2  | omar     | free\n"
  text: '`public_profiles` selects only `id`, `username`, and `plan`, omitting the `email` column from the view''s output columns. [src:pg-create-view]'
```

## Trace

```quarry-trace
caption: Lifecycle of paid_orders as base rows change [src:pg-views]
columns:
- Statement
- Stored in database
- Rows returned by paid_orders
rows:
- cells:
  - CREATE VIEW paid_orders AS ...
  - Query definition only
  - "1 row (order 10)"
  text: No duplicate copy of rows is created on disk.
- cells:
  - INSERT INTO orders VALUES (12, 2, 'paid', 90)
  - New row in orders table
  - "2 rows (orders 10, 12)"
  text: The base table changes; the view definition stays unchanged.
- cells:
  - SELECT ... FROM paid_orders
  - View definition and base-table rows remain unchanged.
  - Orders 10 (Ana) and 12 (Ben)
  text: The engine expands the view query against current rows.
```

## The trap

Defining a view with `SELECT *` locks the column list to the columns present when `CREATE VIEW` ran (or silently breaks callers when base columns change), and stacking views three or four layers deep hides expensive joins and duplicate scans. Always name columns explicitly and keep view hierarchies shallow. [src:pg-create-view]

## Quick checks

```quarry-quick
- id: sql/views-ctes-and-window-functions/creating-and-querying-views/qc-live-data
  q: If a row is deleted from the base table after `CREATE VIEW`, does querying the view show that deleted row?
  a: No. A standard SQL view executes its stored `SELECT` against current base-table rows on every query.
  why: Standard views are virtual tables that store query text, not cached snapshots of rows.
  cite: pg-views
- id: sql/views-ctes-and-window-functions/creating-and-querying-views/qc-read-only
  q: In SQLite, can you run `INSERT` or `UPDATE` directly against a view created with `CREATE VIEW`?
  a: No. SQLite views are read-only unless custom `INSTEAD OF` triggers are attached.
  why: SQLite does not allow direct DML modifications on a view by default.
  cite: sqlite-view
```
