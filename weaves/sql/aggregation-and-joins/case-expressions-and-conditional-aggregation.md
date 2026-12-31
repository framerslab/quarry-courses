---
id: f7804a9e-dce8-5459-aa4d-a1fb951aa1b5
slug: case-expressions-and-conditional-aggregation
title: CASE and conditional aggregation
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: sql/aggregation-and-joins/case-expressions-and-conditional-aggregation
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pg-case
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 9.19.1 CASE'
    url: https://www.postgresql.org/docs/current/functions-conditional.html#FUNCTIONS-CASE
    accessed: "2026-12-23"
    license: PostgreSQL License
  - id: sqlite-expr
    publisher: SQLite Consortium
    title: 'SQLite Query Language: Expressions (CASE)'
    url: https://www.sqlite.org/lang_expr.html#case
    accessed: "2026-12-09"
    license: Public Domain
  - id: sqlite-agg
    publisher: SQLite Consortium
    title: 'SQLite Query Language: Built-in Aggregate Functions'
    url: https://www.sqlite.org/lang_aggfunc.html
    accessed: "2026-12-09"
    license: Public Domain
  - id: oracle-case
    publisher: Oracle
    title: 'Oracle AI Database Data Warehousing Guide: SQL for Analysis and Reporting'
    url: https://docs.oracle.com/en/database/oracle/oracle-database/26/dwhsg/sql-analysis-reporting-data-warehouses.html#GUID-C3160877-BF50-41B2-8E8D-6643108EE866
    accessed: "2026-12-24"
    license: All rights reserved
    section: CASE Expressions
  - id: aws-pivot
    publisher: Amazon Web Services
    title: 'SQL Server to Aurora PostgreSQL Migration Playbook: Pivot and unpivot for T-SQL'
    url: https://docs.aws.amazon.com/dms/latest/sql-server-to-aurora-postgresql-migration-playbook/chap-sql-server-aurora-pg.tsql.pivot.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-redshift-queries
    publisher: Amazon Web Services
    title: 'Amazon Redshift Database Developer Guide: Amazon Redshift best practices for designing queries'
    url: https://docs.aws.amazon.com/redshift/latest/dg/c_designing-queries-best-practices.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: pg-agg
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 2.7 Aggregate Functions'
    url: https://www.postgresql.org/docs/current/tutorial-agg.html
    accessed: "2026-12-23"
    license: PostgreSQL License
  - id: pg-comparison
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 9.2 Comparison Functions and Operators'
    url: https://www.postgresql.org/docs/current/functions-comparison.html
    accessed: "2026-12-23"
    license: PostgreSQL License
---

# CASE and conditional aggregation

## In plain words

A `CASE` expression evaluates `WHEN` conditions in order from top to bottom and returns the `THEN` value of the first matching branch, falling back to `ELSE` (or `NULL` when `ELSE` is omitted). [src:pg-case] [src:sqlite-expr] Placing `CASE` inside `SUM` or `COUNT` turns one grouped pass into multiple filtered summary columns. [src:oracle-case] [src:aws-pivot] [src:aws-redshift-queries]

## Picture

```quarry-visual
caption: One grouped query with CASE inside SUM produces separate Paid and Open counts per region. This chart adds a third region to the example's two (East 3 and 1, West 2 and 2, North 1 and 3).
alt: 'A grouped bar chart comparing side-by-side Paid and Open order counts across three regions: East, West, and North.'
drawing:
  kind: vega_lite
  params:
    spec:
      title: Conditional counts by region
      data:
        values:
        - region: East
          orders: 3
          status: Paid
        - region: East
          orders: 1
          status: Open
        - region: West
          orders: 2
          status: Paid
        - region: West
          orders: 2
          status: Open
        - region: North
          orders: 1
          status: Paid
        - region: North
          orders: 3
          status: Open
      mark: bar
      encoding:
        x:
          field: region
          type: nominal
          sort: null
          title: Region
        xOffset:
          field: status
        "y":
          field: orders
          type: quantitative
          title: Orders
        color:
          field: status
          type: nominal
  alt: Grouped bar chart of Paid and Open order counts for East, West, and North.
```

![Grouped bar chart of Paid and Open order counts for East, West, and North.](./assets/diagrams/case-expressions-and-conditional-aggregation-picture-1.svg)

## Why it works

A single `WHERE` clause cannot simultaneously keep paid orders for one output column and open orders for a neighboring column. [src:pg-agg] Wrapping `CASE WHEN status = 'paid' THEN 1 ELSE 0 END` inside `SUM(...)` scores every row in one scan and pivots sub-counts side by side. [src:oracle-case] [src:aws-redshift-queries]

Short-circuit top-to-bottom evaluation also means branch order matters: for score bands, testing `score >= 90` before `score >= 80` evaluates 92 to `'A'` instead of stopping early at `'B'`. [src:sqlite-expr]

## The rule

Order searched `CASE WHEN` branches from most specific (for `>=` tests, the highest threshold) to broadest, always end with `END`, include an explicit `ELSE` when `NULL` is unwanted, and use `SUM(CASE WHEN cond THEN 1 ELSE 0 END)` or `COUNT(CASE WHEN cond THEN 1 END)` for conditional counts. [src:pg-case] [src:oracle-case] [src:aws-pivot]

## How to do it

1. Write `CASE WHEN condition THEN result ... ELSE fallback END`, adding an `AS` alias on the `CASE` expression itself when used as a standalone output column, or on the outer `SUM(...)` or `COUNT(...)` when used for conditional aggregation.
2. Give every branch a compatible data type (for example, all text or all numbers), because PostgreSQL rejects a mix it cannot convert. [src:pg-case]
3. Place `CASE` inside `SUM(...)` with `ELSE 0` to count matching rows or sum conditional amounts per group.
4. Alternatively use `COUNT(CASE WHEN cond THEN 1 END)` with no `ELSE`, relying on `COUNT` to ignore the `NULL` returned for non-matching rows. [src:pg-case] [src:sqlite-agg]

## Worked example

```quarry-example
- id: sql/aggregation-and-joins/case-expressions-and-conditional-aggregation/case-score-bands
  title: Classify rows into ordered tiers with searched CASE
  code: |-
    CREATE TABLE exams (
      student TEXT PRIMARY KEY,
      score INTEGER NOT NULL
    );
    INSERT INTO exams VALUES
      ('Ana', 92),
      ('Ben', 78),
      ('Cara', 64),
      ('Dev', 85);

    SELECT
      student,
      score,
      CASE
        WHEN score >= 90 THEN 'A'
        WHEN score >= 80 THEN 'B'
        WHEN score >= 70 THEN 'C'
        ELSE 'Review'
      END AS band
    FROM exams
    ORDER BY score DESC;
  stdin: ""
  output: "student | score | band  \n--------+-------+-------\nAna     | 92    | A     \nDev     | 85    | B     \nBen     | 78    | C     \nCara    | 64    | Review\n"
  text: 'Each row stops at the first matching `WHEN` branch: 92 matches `>= 90` and returns `''A''`, while 64 misses all three thresholds and falls into `ELSE ''Review''`. [src:pg-case]'
- id: sql/aggregation-and-joins/case-expressions-and-conditional-aggregation/conditional-aggregation-pivot
  title: Pivot status counts and paid totals in one grouped scan
  code: |-
    CREATE TABLE orders (
      id INTEGER PRIMARY KEY,
      region TEXT NOT NULL,
      status TEXT NOT NULL,
      amount INTEGER NOT NULL
    );
    INSERT INTO orders VALUES
      (1, 'East', 'paid', 40),
      (2, 'East', 'paid', 60),
      (3, 'East', 'paid', 20),
      (4, 'East', 'open', 50),
      (5, 'West', 'paid', 75),
      (6, 'West', 'paid', 25),
      (7, 'West', 'open', 30),
      (8, 'West', 'open', 45);

    SELECT
      region,
      SUM(CASE WHEN status = 'paid' THEN 1 ELSE 0 END) AS paid_orders,
      SUM(CASE WHEN status = 'open' THEN 1 ELSE 0 END) AS open_orders,
      SUM(CASE WHEN status = 'paid' THEN amount ELSE 0 END) AS paid_total
    FROM orders
    GROUP BY region
    ORDER BY region;
  stdin: ""
  output: "region | paid_orders | open_orders | paid_total\n-------+-------------+-------------+-----------\nEast   | 3           | 1           | 120       \nWest   | 2           | 2           | 100       \n"
  text: Each `SUM(CASE ...)` adds a value for the rows matching its condition and 0 for the others, so every region stays in the result of one table scan. East totals 3 paid orders (40 + 60 + 20 = 120) and 1 open order.
```

## Trace

```quarry-trace
caption: Tracing conditional SUM values for the four East region rows
columns:
- Order id
- status, amount
- paid_orders term
- paid_total term
rows:
- cells:
  - "1"
  - paid, 40
  - "1"
  - "40"
  text: Matches status = 'paid'.
- cells:
  - "2"
  - paid, 60
  - "1"
  - "60"
  text: Matches status = 'paid'; running paid_total is 100.
- cells:
  - "3"
  - paid, 20
  - "1"
  - "20"
  text: Matches status = 'paid'; running paid_total is 120.
- cells:
  - "4"
  - open, 50
  - "0"
  - "0"
  text: Fails status = 'paid', contributes 0 to paid columns and 1 to open_orders.
```

## The trap

Writing `COUNT(CASE WHEN status = 'paid' THEN 1 ELSE 0 END)` counts EVERY row, because `0` is non-NULL and `COUNT` counts any non-NULL value. [src:sqlite-agg] Either use `SUM(CASE WHEN ... THEN 1 ELSE 0 END)` or omit `ELSE 0` inside `COUNT(CASE WHEN ... THEN 1 END)` so unmatched rows yield `NULL`. [src:oracle-case] [src:pg-case] Also avoid simple `CASE col WHEN NULL` because `col = NULL` is always `UNKNOWN`; use searched `CASE WHEN col IS NULL`. [src:sqlite-expr] [src:pg-comparison]

## Quick checks

```quarry-quick
- id: sql/aggregation-and-joins/case-expressions-and-conditional-aggregation/qc-count-zero-trap
  q: If a table has 3 paid rows and 2 open rows, what does `COUNT(CASE WHEN status = 'paid' THEN 1 ELSE 0 END)` return?
  a: '`5` (every row), instead of `3`.'
  why: COUNT ignores only NULL, not 0. Because ELSE 0 produces a non-NULL zero for open rows, COUNT counts them too.
  cite: sqlite-agg
- id: sql/aggregation-and-joins/case-expressions-and-conditional-aggregation/qc-branch-order
  q: In `CASE WHEN x >= 70 THEN 'C' WHEN x >= 90 THEN 'A' ELSE 'F' END`, what does `x = 95` return?
  a: '`''C''`.'
  why: CASE returns the first matching branch top to bottom, and 95 satisfies x >= 70 before x >= 90 is tested.
  cite: pg-case
```
