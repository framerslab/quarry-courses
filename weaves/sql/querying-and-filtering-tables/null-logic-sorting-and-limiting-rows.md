---
id: "6ff9da11-1cf8-5305-ae69-729355b29f76"
slug: null-logic-sorting-and-limiting-rows
title: NULL logic, ORDER BY, and LIMIT
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: sql/querying-and-filtering-tables/null-logic-sorting-and-limiting-rows
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pg-comparison
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 9.2 Comparison Functions and Operators'
    url: https://www.postgresql.org/docs/current/functions-comparison.html
    accessed: "2026-12-09"
    license: PostgreSQL License
  - id: pg-order
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 7.5 Sorting Rows (ORDER BY)'
    url: https://www.postgresql.org/docs/current/queries-order.html
    accessed: "2026-12-09"
    license: PostgreSQL License
  - id: pg-limit
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 7.6 LIMIT and OFFSET'
    url: https://www.postgresql.org/docs/current/queries-limit.html
    accessed: "2026-12-09"
    license: PostgreSQL License
---

# NULL logic, ORDER BY, and LIMIT

## In plain words

`NULL` represents a missing or unknown value in a table cell, never zero and never an empty string. Because any equality test with `NULL` evaluates to `UNKNOWN`, SQL requires `IS NULL` or `IS NOT NULL` to filter missing cells, while `ORDER BY` and `LIMIT` sort matching rows and cap the returned count. [src:pg-comparison] [src:pg-order]

## Picture

```quarry-visual
caption: WHERE keeps only rows that evaluate to TRUE; both FALSE and UNKNOWN (from NULL) are dropped. [src:pg-comparison]
alt: 'A top-down flowchart from WHERE predicate branching into three outcomes: TRUE leads to Keep row, while FALSE and UNKNOWN NULL both lead to Drop row.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        P[WHERE check] --> T[TRUE]
        P --> F[FALSE]
        P --> U[UNKNOWN NULL]
        T --> K((Keep row))
        F --> D[Drop row]
        U --> D
    title: Three-valued WHERE logic
  alt: Flowchart showing WHERE check producing TRUE, FALSE, or UNKNOWN NULL, with only TRUE leading to Keep row.
```

![Flowchart showing WHERE check producing TRUE, FALSE, or UNKNOWN NULL, with only TRUE leading to Keep row.](./assets/diagrams/null-logic-sorting-and-limiting-rows-picture-1.svg)

## Why it works

Two-valued Boolean logic assigns every predicate TRUE or FALSE, as in a standard AND truth table. Relational databases add a third truth value, `UNKNOWN`, because comparing an unknown value to anything cannot prove equality or inequality. `NULL = NULL` and `NULL != NULL` both evaluate to `UNKNOWN`. [src:pg-comparison]

Relational tables are unordered sets by definition. Without an explicit `ORDER BY` clause, a database may return rows in any order, so `LIMIT` and `OFFSET` only produce repeatable results when paired with a deterministic `ORDER BY` whose keys together uniquely order the result (such as ending on a unique column like `id` or a unique combination of columns). [src:pg-limit]

## The rule

Test missing values with `IS NULL` or `IS NOT NULL` rather than `=` or `!=`, and when `LIMIT` must select rows deterministically, pair it with an `ORDER BY` clause whose keys together uniquely order the result (such as ending on a primary key or a unique combination of columns). [src:pg-comparison] [src:pg-limit]

## How to do it

1. Use `col IS NULL` to find missing cells and `col IS NOT NULL` to require present values.
2. Remember three-valued truth rules: `TRUE AND UNKNOWN` is `UNKNOWN`, `FALSE AND UNKNOWN` is `FALSE`, and `TRUE OR UNKNOWN` is `TRUE`. [src:pg-comparison]
3. Add `ORDER BY col1 DESC, col2 ASC` to control row order; append a primary key or tie-breaker columns that together uniquely order rows when ties are possible.
4. Add `LIMIT n` (and optional `OFFSET k`) at the end of the query to return one page of sorted rows.

## Worked example

```quarry-example
- id: sql/querying-and-filtering-tables/null-logic-sorting-and-limiting-rows/is-null-filter
  title: Find missing delivery dates with IS NULL
  code: |-
    CREATE TABLE shipments (
      id INTEGER PRIMARY KEY,
      city TEXT NOT NULL,
      delivered_on TEXT
    );
    INSERT INTO shipments VALUES
      (101, 'Boise', '2026-11-04'),
      (102, 'Omaha', NULL),
      (103, 'Tulsa', '2026-11-02'),
      (104, 'Reno', NULL);

    SELECT id, city
    FROM shipments
    WHERE delivered_on IS NULL
    ORDER BY id ASC;
  stdin: ""
  output: "id  | city \n----+------\n102 | Omaha\n104 | Reno \n"
  text: Writing `WHERE delivered_on = NULL` would evaluate to `UNKNOWN` for every row and return zero rows. `IS NULL` evaluates to `TRUE` for rows 102 and 104. [src:pg-comparison]
- id: sql/querying-and-filtering-tables/null-logic-sorting-and-limiting-rows/order-by-limit-offset
  title: Sort ties deterministically with ORDER BY, LIMIT, and OFFSET
  code: |-
    CREATE TABLE shipments (
      id INTEGER PRIMARY KEY,
      city TEXT NOT NULL,
      boxes INTEGER NOT NULL
    );
    INSERT INTO shipments VALUES
      (101, 'Boise', 4),
      (102, 'Omaha', 9),
      (103, 'Tulsa', 9),
      (104, 'Reno', 6);

    SELECT id, city, boxes
    FROM shipments
    ORDER BY boxes DESC, id ASC
    LIMIT 2 OFFSET 1;
  stdin: ""
  output: "id  | city  | boxes\n----+-------+------\n103 | Tulsa | 9    \n104 | Reno  | 6    \n"
  text: Rows 102 and 103 tie at 9 boxes, so `id ASC` places 102 before 103 every run. `OFFSET 1` skips row 102 and `LIMIT 2` returns rows 103 and 104. [src:pg-order] [src:pg-limit]
```

## Trace

```quarry-trace
caption: Three-valued logic table for delivered_on = '2026-11-04' and delivered_on != '2026-11-04' [src:pg-comparison]
columns:
- delivered_on
- = '2026-11-04'
- '!= ''2026-11-04'''
- IS NULL
rows:
- cells:
  - '''2026-11-04'''
  - "TRUE"
  - "FALSE"
  - "FALSE"
  text: Known matching date yields TRUE for equality.
- cells:
  - '''2026-11-02'''
  - "FALSE"
  - "TRUE"
  - "FALSE"
  text: Known different date yields TRUE for inequality.
- cells:
  - "NULL"
  - UNKNOWN
  - UNKNOWN
  - "TRUE"
  text: Both `=` and `!=` yield UNKNOWN, so WHERE drops the row when either comparison is the entire filter, and keeps the row only when the full filter evaluates to TRUE (such as with IS NULL). [src:pg-comparison]
```

## The trap

Writing `WHERE status != 'canceled'` drops rows where `status` is `NULL`, because `NULL != 'canceled'` is `UNKNOWN`, not `TRUE`. To keep missing statuses alongside non-canceled rows, write `WHERE status != 'canceled' OR status IS NULL` (or `WHERE status IS NOT 'canceled'` in SQLite / `IS DISTINCT FROM` in PostgreSQL). [src:pg-comparison]

## Quick checks

```quarry-quick
- id: sql/querying-and-filtering-tables/null-logic-sorting-and-limiting-rows/qc-null-neq
  q: A table has three rows with `note` values `'ok'`, `'late'`, and `NULL`. How many rows match `WHERE note != 'ok'`?
  a: One row (`'late'`).
  why: '`NULL != ''ok''` evaluates to UNKNOWN, and WHERE keeps only rows whose predicate evaluates to TRUE.'
  cite: pg-comparison
- id: sql/querying-and-filtering-tables/null-logic-sorting-and-limiting-rows/qc-limit-order
  q: Why should a query with `LIMIT 10 OFFSET 10` include a unique column at the end of `ORDER BY`?
  a: Without a unique tie-breaker, tied rows can shift between pages from one execution to the next.
  why: SQL tables have no guaranteed physical row order, so ORDER BY must define a total order for deterministic pagination.
  cite: pg-limit
```
