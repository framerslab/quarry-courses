---
id: dcb6d72d-c29c-5044-8583-a9176902e0b7
slug: inner-and-left-joins-without-row-duplication
title: INNER and OUTER joins without fan-out
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: sql/aggregation-and-joins/inner-and-left-joins-without-row-duplication
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pg-joins
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 2.6 Joins Between Tables'
    url: https://www.postgresql.org/docs/current/tutorial-join.html
    accessed: "2026-12-09"
    license: PostgreSQL License
  - id: pg-from
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 7.2.1.1 Joined Tables'
    url: https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-JOIN
    accessed: "2026-12-09"
    license: PostgreSQL License
  - id: sqlite-select
    publisher: SQLite Consortium
    title: 'SQLite Query Language: SELECT (WHERE clause filtering)'
    url: https://www.sqlite.org/lang_select.html#whereclause
    accessed: "2026-12-23"
    license: Public Domain
  - id: looker-symmetric-aggregates
    publisher: Google Cloud
    title: 'Looker Documentation: Understanding symmetric aggregates'
    url: https://docs.cloud.google.com/looker/docs/best-practices/understanding-symmetric-aggregates
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: tableau-cardinality
    publisher: Salesforce (Tableau)
    title: 'Tableau Desktop and Web Authoring Help: Cardinality and Referential Integrity'
    url: https://help.tableau.com/current/pro/desktop/en-us/cardinality_and_ri.htm
    accessed: "2026-12-24"
    license: All rights reserved
  - id: microsoft-normalization
    publisher: Microsoft
    title: 'Microsoft Learn: Description of the database normalization basics'
    url: https://learn.microsoft.com/en-us/previous-versions/troubleshoot/microsoft-365/microsoft-365-apps/access/database-normalization-description
    accessed: "2026-12-24"
    license: All rights reserved
  - id: mysql-outer-join
    publisher: Oracle (MySQL)
    title: 'MySQL 8.4 Reference Manual: 10.2.1.10 Outer Join Simplification'
    url: https://dev.mysql.com/doc/refman/8.4/en/outer-join-simplification.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: pg-with
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 7.8 WITH Queries (Common Table Expressions)'
    url: https://www.postgresql.org/docs/current/queries-with.html
    accessed: "2026-12-23"
    license: PostgreSQL License
---

# INNER and OUTER joins without fan-out

## In plain words

A SQL `JOIN` pairs rows from two tables, usually those that satisfy an `ON` condition. `INNER JOIN` returns only matched pairs, while `LEFT OUTER JOIN` preserves every row from the left table and fills unmatched right columns with `NULL`. [src:pg-joins] [src:pg-from] In a one-to-many join, each parent row repeats once per matching child row, which multiplies parent column values if they are summed directly after the join. [src:pg-from] [src:looker-symmetric-aggregates]

## Picture

```quarry-visual
caption: Each CUSTOMER row can fan out to zero or more ORDER rows, and each ORDER to one or more LINE_ITEM rows.
alt: An entity-relationship diagram linking CUSTOMER one-to-zero-or-many to ORDER (places), and ORDER one-to-one-or-many to LINE_ITEM (holds), with id, name, budget, cust_id, total, ord_id, and qty attributes.
drawing:
  kind: mermaid
  params:
    source: |-
      erDiagram
        CUSTOMER ||--o{ ORDER : places
        ORDER ||--|{ LINE_ITEM : holds
        CUSTOMER {
          int id
          text name
          int budget
        }
        ORDER {
          int id
          int cust_id
          int total
        }
        LINE_ITEM {
          int id
          int ord_id
          int qty
        }
    title: One-to-many join cardinality
  alt: 'ER diagram: CUSTOMER (id, name, budget) places zero or many ORDER (id, cust_id, total), which holds one or many LINE_ITEM (id, ord_id, qty).'
```

![ER diagram: CUSTOMER (id, name, budget) places zero or many ORDER (id, cust_id, total), which holds one or many LINE_ITEM (id, ord_id, qty).](./assets/diagrams/inner-and-left-joins-without-row-duplication-picture-1.svg)

## Why it works

Normalizing data splits entities across separate tables so a customer's name and budget are stored once instead of repeated on every order. [src:microsoft-normalization] Joins reconnect them on demand: `INNER JOIN` keeps matches, `LEFT JOIN` keeps every left row, `RIGHT JOIN` keeps every right row, `FULL OUTER JOIN` keeps both sides, and `CROSS JOIN` produces every pair. [src:pg-from]

When one parent row (`teams`) matches two child rows (`expenses`), the joined result contains two copies of the parent row. Running `SUM(teams.budget)` on that joined result doubles the team's budget. [src:looker-symmetric-aggregates] Pre-aggregating child rows to one row per `team_id` leaves at most one match per team, so each parent row appears once in the sum. [src:pg-from] [src:tableau-cardinality]

## The rule

Use explicit `JOIN ... ON` syntax [src:pg-joins], put right-side filters in `ON` when unmatched left rows should be preserved (using `WHERE` only when you intentionally want to filter the joined result) [src:pg-from], and pre-aggregate a one-to-many child table to one row per join key before joining when fan-out would distort a parent aggregate such as `SUM`, `COUNT`, or `AVG`. [src:looker-symmetric-aggregates] [src:tableau-cardinality]

## How to do it

1. Identify the join key and cardinality (1:1, 1:N, or M:N) before writing the `JOIN`. [src:tableau-cardinality]
2. Choose `INNER JOIN` when unmatched rows should be dropped, or `LEFT JOIN` when every left-side record must appear even with no right-side match.
3. Place conditions that restrict which right-side rows match a `LEFT JOIN` in the `ON` clause so unmatched left rows stay in the output. [src:pg-from]
4. When aggregating metrics from two different grains (such as team budgets and individual expenses) and fan-out would distort parent aggregates like `SUM` or `COUNT` [src:looker-symmetric-aggregates], aggregate the many-side in a subquery or CTE first so each key appears at most once. [src:pg-from] [src:pg-with] [src:tableau-cardinality]

## Worked example

```quarry-example
- id: sql/aggregation-and-joins/inner-and-left-joins-without-row-duplication/left-join-on-vs-where
  title: Preserve unmatched customers by placing right-table filters in ON
  code: |-
    -- Use a new database: the previous lesson made another orders table.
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
    INSERT INTO customers VALUES (1, 'Ana'), (2, 'Ben'), (3, 'Cara');
    INSERT INTO orders VALUES
      (10, 1, 'paid', 50),
      (11, 1, 'open', 30),
      (12, 2, 'open', 40);

    SELECT c.name, o.amount
    FROM customers AS c
    LEFT JOIN orders AS o
      ON o.customer_id = c.id AND o.status = 'paid'
    ORDER BY c.id;
  stdin: ""
  output: "name | amount\n-----+-------\nAna  | 50    \nBen  | NULL  \nCara | NULL  \n"
  text: Putting `o.status = 'paid'` in `ON` restricts which orders match before `LEFT JOIN` pads unmatched customers with `NULL`, so Ben and Cara stay visible. Moving `o.status = 'paid'` to `WHERE` would discard Ben, whose only order is open, and Cara, whose `o.status` is `NULL`, and turn the query into an `INNER JOIN`. [src:pg-from]
- id: sql/aggregation-and-joins/inner-and-left-joins-without-row-duplication/prevent-fan-out
  title: Pre-aggregate the many-side to avoid inflating parent sums
  code: |-
    CREATE TABLE teams (
      id INTEGER PRIMARY KEY,
      name TEXT NOT NULL,
      budget INTEGER NOT NULL
    );
    CREATE TABLE expenses (
      id INTEGER PRIMARY KEY,
      team_id INTEGER NOT NULL,
      cost INTEGER NOT NULL
    );
    INSERT INTO teams VALUES (1, 'Lab', 500), (2, 'Field', 300);
    INSERT INTO expenses VALUES (1, 1, 120), (2, 1, 80), (3, 2, 90);

    SELECT
      t.name,
      t.budget,
      COALESCE(e.spent, 0) AS spent
    FROM teams AS t
    LEFT JOIN (
      SELECT team_id, SUM(cost) AS spent
      FROM expenses
      GROUP BY team_id
    ) AS e
      ON e.team_id = t.id
    ORDER BY t.id;
  stdin: ""
  output: "name  | budget | spent\n------+--------+------\nLab   | 500    | 200  \nField | 300    | 90   \n"
  text: Aggregating `expenses` by `team_id` first creates one row per team, so `Lab` appears once with its budget of 500. A raw join would list it twice, and a sum of its budget would come to 1000.
```

## Trace

```quarry-trace
caption: Comparing raw one-to-many join rows vs pre-aggregated join rows for teams and expenses
columns:
- Join shape
- Rows for Lab
- SUM(budget)
- SUM(cost)
rows:
- cells:
  - Raw teams LEFT JOIN expenses
  - "2 rows (500/120 and 500/80)"
  - "1000 (inflated)"
  - "200"
  text: Fan-out duplicates Lab's 500 budget once per expense row.
- cells:
  - teams LEFT JOIN grouped expenses
  - "1 row (500 / 200)"
  - "500 (exact)"
  - "200"
  text: The subquery holds one row per team_id, so no budget is counted twice.
```

## The trap

Filtering a column from the right side of a `LEFT JOIN` inside `WHERE` with a test that rejects `NULL` (such as `WHERE o.status = 'paid'`) silently converts the `LEFT JOIN` into an `INNER JOIN`, because `NULL = 'paid'` evaluates to `UNKNOWN` and drops every unmatched left row. [src:mysql-outer-join] [src:sqlite-select] Keep right-table match filters inside `ON` whenever unmatched left rows must remain in the result. [src:pg-from]

## Quick checks

```quarry-quick
- id: sql/aggregation-and-joins/inner-and-left-joins-without-row-duplication/qc-left-where-trap
  q: In `customers LEFT JOIN orders ON orders.customer_id = customers.id WHERE orders.amount > 20`, do customers with no orders appear?
  a: No. Their `orders.amount` is `NULL`, so `WHERE orders.amount > 20` eliminates them.
  why: WHERE runs after LEFT JOIN, and NULL > 20 evaluates to UNKNOWN. Moving the test into ON would keep these customers.
  cite: pg-from
- id: sql/aggregation-and-joins/inner-and-left-joins-without-row-duplication/qc-fan-out
  q: A customer with `credit = 200` has 3 rows in `orders`. What does `SUM(c.credit)` produce for that customer when grouping by `c.id` after a raw `customers JOIN orders`?
  a: '`600` (three times the true credit).'
  why: Each of the 3 matching order rows carries a copy of that customer's row, so SUM adds 200 three times.
  cite: looker-symmetric-aggregates
```
