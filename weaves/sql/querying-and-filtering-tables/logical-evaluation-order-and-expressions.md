---
id: c243145e-930b-577e-a281-6d68a7c470dc
slug: logical-evaluation-order-and-expressions
title: Query evaluation order and expressions
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: sql/querying-and-filtering-tables/logical-evaluation-order-and-expressions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pg-select
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: SELECT Reference'
    url: https://www.postgresql.org/docs/current/sql-select.html
    accessed: "2026-12-09"
    license: PostgreSQL License
  - id: sqlite-select
    publisher: SQLite Consortium
    title: 'SQLite Query Language: SELECT'
    url: https://www.sqlite.org/lang_select.html
    accessed: "2026-12-09"
    license: Public Domain
  - id: sqlite-expr
    publisher: SQLite Consortium
    title: 'SQLite Query Language: Expressions'
    url: https://www.sqlite.org/lang_expr.html
    accessed: "2026-12-09"
    license: Public Domain
---

# Query evaluation order and expressions

## In plain words

SQL evaluates a query in a fixed logical order that differs from the order you type its clauses. The engine resolves `FROM` tables first, filters rows with `WHERE`, computes `SELECT` expressions and column aliases, removes duplicates with `DISTINCT`, sorts rows in `ORDER BY`, and applies `LIMIT` last. [src:pg-select] [src:sqlite-select]

## Picture

```quarry-visual
caption: SQL evaluates FROM and WHERE before SELECT creates column aliases, and ORDER BY and LIMIT after SELECT. [src:pg-select]
alt: 'A left-to-right pipeline of five numbered stages: 1. FROM, 2. WHERE, 3. SELECT AS, 4. ORDER BY, and 5. LIMIT.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        A[1. FROM] --> B[2. WHERE]
        B --> C[3. SELECT AS]
        C --> D[4. ORDER BY]
        D --> E[5. LIMIT]
    title: Logical evaluation order
  alt: 'Pipeline showing logical query stages in order: 1. FROM, 2. WHERE, 3. SELECT AS, 4. ORDER BY, 5. LIMIT.'
```

![Pipeline showing logical query stages in order: 1. FROM, 2. WHERE, 3. SELECT AS, 4. ORDER BY, 5. LIMIT.](./assets/diagrams/logical-evaluation-order-and-expressions-picture-1.svg)

## Why it works

Typing `SELECT` first makes SQL read like an English sentence, yet the engine cannot compute `unit_price * qty AS line_total` until it knows which table holds `unit_price` and `qty` (`FROM`) and which rows survive filtering (`WHERE`). [src:pg-select]

Because `WHERE` runs before `SELECT`, standard SQL (including PostgreSQL) rejects a `SELECT` column alias inside `WHERE`, whereas `ORDER BY` runs after `SELECT` and can sort by that alias. Knowing this order explains both alias scope and why `LIMIT` trims rows only after sorting completes. [src:pg-select] [src:sqlite-select]

## The rule

Follow logical clause order: `FROM` -> `WHERE` -> `GROUP BY` -> `HAVING` -> `SELECT` -> `DISTINCT` -> `ORDER BY` -> `LIMIT`. Repeat the underlying expression in `WHERE` (or wrap it in a subquery or CTE) instead of referencing a `SELECT` alias. [src:pg-select]

## How to do it

1. Read any SQL query in logical clause order: start at `FROM`, then `WHERE`, `GROUP BY`, `HAVING`, `SELECT`, `DISTINCT`, `ORDER BY`, and finally `LIMIT` (skipping clauses the query does not use). [src:pg-select]
2. Give computed expressions clear names with `AS`, such as `unit_price * qty AS line_total`.
3. Repeat the expression in `WHERE` (`WHERE unit_price * qty >= 32`) because `WHERE` runs before `SELECT` defines aliases. [src:pg-select]
4. Use a decimal literal such as `5.0 / 2` when you need decimal division instead of truncated integer division. [src:sqlite-expr]

## Worked example

```quarry-example
- id: sql/querying-and-filtering-tables/logical-evaluation-order-and-expressions/computed-alias-order
  title: Filter by expression in WHERE and sort by alias in ORDER BY
  code: |-
    CREATE TABLE line_items (
      sku TEXT PRIMARY KEY,
      unit_price INTEGER NOT NULL,
      qty INTEGER NOT NULL
    );
    INSERT INTO line_items VALUES
      ('MUG-1', 12, 3),
      ('PEN-4', 4, 5),
      ('BAG-2', 25, 2),
      ('PAD-9', 8, 4);

    SELECT sku, unit_price * qty AS line_total
    FROM line_items
    WHERE unit_price * qty >= 32
    ORDER BY line_total DESC, sku ASC;
  stdin: ""
  output: "sku   | line_total\n------+-----------\nBAG-2 | 50        \nMUG-1 | 36        \nPAD-9 | 32        \n"
  text: '`WHERE` filters `PEN-4` (20) out before `SELECT` names `line_total`, and `ORDER BY` then sorts the three remaining rows using the `line_total` alias. [src:pg-select]'
- id: sql/querying-and-filtering-tables/logical-evaluation-order-and-expressions/integer-vs-decimal-division
  title: Compare integer division, decimal division, and operator precedence
  code: |-
    SELECT
      5 / 2 AS int_div,
      5.0 / 2 AS dec_div,
      10 + 4 * 3 AS prec_default,
      (10 + 4) * 3 AS prec_grouped;
  stdin: ""
  output: "int_div | dec_div | prec_default | prec_grouped\n--------+---------+--------------+-------------\n2       | 2.5     | 22           | 42          \n"
  text: Dividing two integers (`5 / 2`) truncates toward zero to `2` in SQLite and PostgreSQL, while `5.0 / 2` preserves `2.5`. Multiplication runs before addition unless parentheses group the sum. [src:sqlite-expr]
```

## Trace

```quarry-trace
caption: Stage-by-stage trace of the line_items query [src:pg-select]
columns:
- Stage
- Clause
- Rows after stage
rows:
- cells:
  - "1"
  - FROM line_items
  - "4 rows"
  text: Loads MUG-1, PEN-4, BAG-2, PAD-9.
- cells:
  - "2"
  - WHERE unit_price * qty >= 32
  - "3 rows"
  text: Drops PEN-4 (4 * 5 = 20); keeps BAG-2 (50), MUG-1 (36), PAD-9 (32). [src:pg-select]
- cells:
  - "3"
  - SELECT sku, unit_price * qty AS line_total
  - "3 rows, 2 cols"
  text: Projects sku and creates the alias line_total.
- cells:
  - "4"
  - ORDER BY line_total DESC, sku ASC
  - "3 rows sorted"
  text: Orders BAG-2 (50), MUG-1 (36), PAD-9 (32) using the alias from stage 3. [src:pg-select]
```

## The trap

Writing `WHERE line_total >= 32` fails in PostgreSQL and ANSI SQL with an undefined column error because `WHERE` executes before `SELECT` creates `line_total`. Repeating the expression in `WHERE` or computing it first in a CTE uses only names already in scope when `WHERE` runs. [src:pg-select]

## Quick checks

```quarry-quick
- id: sql/querying-and-filtering-tables/logical-evaluation-order-and-expressions/qc-alias-where
  q: Why does `SELECT price * 2 AS doubled FROM items WHERE doubled > 20` fail in standard SQL?
  a: '`WHERE` is logically evaluated before `SELECT`, so the alias `doubled` does not exist yet when `WHERE` runs.'
  why: Column aliases defined in SELECT are visible to ORDER BY, which runs after SELECT, not to WHERE, which runs before SELECT.
  cite: pg-select
- id: sql/querying-and-filtering-tables/logical-evaluation-order-and-expressions/qc-int-div
  q: In SQLite and PostgreSQL, what do `7 / 2` and `7.0 / 2` return?
  a: '`7 / 2` returns `3`, and `7.0 / 2` returns `3.5`.'
  why: Integer division discards the fractional part; promoting one operand to a decimal/real keeps the fraction.
  cite: sqlite-expr
```
