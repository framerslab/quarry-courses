---
id: "0461e007-aa87-5fc5-ba5e-ea58bf382162"
slug: aggregates-group-by-and-having
title: Aggregates, GROUP BY, and HAVING
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: sql/aggregation-and-joins/aggregates-group-by-and-having
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pg-agg
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 2.7 Aggregate Functions'
    url: https://www.postgresql.org/docs/current/tutorial-agg.html
    accessed: "2026-12-09"
    license: PostgreSQL License
  - id: pg-grouping
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 7.2.3 The GROUP BY and HAVING Clauses'
    url: https://www.postgresql.org/docs/current/queries-table-expressions.html#QUERIES-GROUP
    accessed: "2026-12-09"
    license: PostgreSQL License
  - id: sqlite-agg
    publisher: SQLite Consortium
    title: 'SQLite Query Language: Built-in Aggregate Functions'
    url: https://www.sqlite.org/lang_aggfunc.html
    accessed: "2026-12-09"
    license: Public Domain
  - id: oracle-ora-00934
    publisher: Oracle
    title: 'Oracle Database Error Messages: ORA-00934, group function is not allowed here'
    url: https://docs.oracle.com/en/error-help/db/ora-00934/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: pg-aggregate-functions
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 9.22 Aggregate Functions'
    url: https://www.postgresql.org/docs/current/functions-aggregate.html
    accessed: "2026-12-24"
    license: PostgreSQL License
  - id: sqlite-select
    publisher: SQLite Consortium
    title: 'SQLite Query Language: SELECT (Generation of the set of result rows)'
    url: https://www.sqlite.org/lang_select.html#resultset
    accessed: "2026-12-23"
    license: Public Domain
  - id: sqlite-query-planning
    publisher: SQLite Consortium
    title: 'SQLite Documentation: Query Planning'
    url: https://www.sqlite.org/queryplanner.html
    accessed: "2026-12-23"
    license: Public Domain
---

# Aggregates, GROUP BY, and HAVING

## In plain words

Aggregate functions combine many table rows into one summary value per group: `COUNT` counts rows or present values, `SUM` totals numbers, `AVG` computes the mean, and `MIN` and `MAX` find extremes. [src:pg-agg] [src:sqlite-agg] `GROUP BY` partitions rows into buckets by shared keys, while `HAVING` filters completed groups after aggregation finishes. [src:pg-grouping] [src:pg-agg]

## Picture

```quarry-visual
caption: Paid sales totals by category (Books 145, Music 120, Games 80, Tools 65) with a dashed cutoff at 100 showing which groups pass HAVING. [src:pg-grouping]
alt: A bar chart comparing paid sales across four categories (Books, Games, Music, and Tools) with a horizontal dashed threshold line showing Books and Music above the cutoff.
drawing:
  kind: vega_lite
  params:
    spec:
      title: HAVING SUM(amount) >= 100 cutoff
      data:
        values:
        - dept: Books
          total: 145
        - dept: Games
          total: 80
        - dept: Music
          total: 120
        - dept: Tools
          total: 65
      layer:
      - mark: bar
        encoding:
          x:
            field: dept
            type: nominal
            title: Category
          "y":
            field: total
            type: quantitative
            title: Sales
      - mark:
          type: rule
          strokeDash:
          - 6
          - 4
        data:
          values:
          - total: 100
        encoding:
          "y":
            field: total
            type: quantitative
  alt: Bar chart of sales by category with a horizontal dashed cutoff rule.
```

![Bar chart of sales by category with a horizontal dashed cutoff rule.](./assets/diagrams/aggregates-group-by-and-having-picture-1.svg)

## Why it works

Counting repeated labels in a dictionary loops through records one by one; `GROUP BY` expresses the same grouping declaratively in SQL. [src:pg-grouping] [src:sqlite-query-planning] Separating `WHERE` from `HAVING` matters because `WHERE` discards unwanted detail rows (such as voided orders) before sums are computed, whereas `HAVING` tests the resulting group total after grouping completes. [src:pg-agg]

`COUNT(col)`, `SUM`, `AVG`, `MIN` and `MAX` ignore `NULL` inputs, while `COUNT(*)` counts every row. [src:pg-aggregate-functions] That distinction keeps missing scores from dragging down `AVG(score)`, but it also means `COUNT(*)` and `COUNT(score)` return different numbers whenever a `score` is `NULL`. PostgreSQL's `array_agg` is an exception: it collects `NULL` values too. [src:sqlite-agg] [src:pg-aggregate-functions]

## The rule

Use `WHERE` to filter individual rows before grouping, list every non-aggregated `SELECT` column in `GROUP BY`, and use `HAVING` to filter grouped rows after aggregation (typically on group aggregates, though `HAVING` can also reference grouping columns). [src:pg-agg] [src:pg-grouping] Remember that `COUNT(*)` counts every row in the group while `COUNT(col)`, `SUM(col)`, and `AVG(col)` ignore `NULL`. [src:sqlite-agg]

## How to do it

1. Filter out excluded raw rows (such as canceled or void records) in `WHERE` first.
2. List the bucket columns in `GROUP BY` so each distinct key combination produces one output row. [src:pg-grouping]
3. Compute summaries in `SELECT` with `COUNT(*)`, `COUNT(col)`, `COUNT(DISTINCT col)`, `SUM(col)`, `AVG(col)`, `MIN(col)`, or `MAX(col)`.
4. Add `HAVING` after `GROUP BY` to keep only groups whose aggregated metric satisfies your threshold.

## Worked example

```quarry-example
- id: sql/aggregation-and-joins/aggregates-group-by-and-having/count-null-behavior
  title: Compare COUNT(*), COUNT(col), and AVG with NULL values
  code: |-
    CREATE TABLE ratings (
      id INTEGER PRIMARY KEY,
      score INTEGER
    );
    INSERT INTO ratings VALUES
      (1, 10),
      (2, 20),
      (3, NULL),
      (4, 30);

    SELECT
      COUNT(*) AS all_rows,
      COUNT(score) AS scored_rows,
      SUM(score) AS total,
      AVG(score) AS mean_score
    FROM ratings;
  stdin: ""
  output: "all_rows | scored_rows | total | mean_score\n---------+-------------+-------+-----------\n4        | 3           | 60    | 20.0      \n"
  text: '`COUNT(*)` counts all 4 rows, while `COUNT(score)` counts only the 3 non-NULL scores. `AVG(score)` divides 60 by 3 (giving 20), not by 4. [src:sqlite-agg]'
- id: sql/aggregation-and-joins/aggregates-group-by-and-having/where-group-by-having
  title: Filter rows in WHERE, group by category, and filter totals in HAVING
  code: |-
    CREATE TABLE sales (
      id INTEGER PRIMARY KEY,
      category TEXT NOT NULL,
      status TEXT NOT NULL,
      amount INTEGER NOT NULL
    );
    INSERT INTO sales VALUES
      (1, 'Books', 'paid', 60),
      (2, 'Books', 'paid', 85),
      (3, 'Books', 'void', 50),
      (4, 'Games', 'paid', 80),
      (5, 'Music', 'paid', 70),
      (6, 'Music', 'paid', 50),
      (7, 'Tools', 'paid', 65);

    SELECT
      category,
      COUNT(*) AS orders,
      SUM(amount) AS total
    FROM sales
    WHERE status = 'paid'
    GROUP BY category
    HAVING SUM(amount) >= 100
    ORDER BY total DESC;
  stdin: ""
  output: "category | orders | total\n---------+--------+------\nBooks    | 2      | 145  \nMusic    | 2      | 120  \n"
  text: '`WHERE status = ''paid''` removes row 3 before grouping, leaving Books at 145, Music at 120, Games at 80, and Tools at 65. `HAVING SUM(amount) >= 100` then keeps only Books and Music. [src:pg-grouping]'
```

## Trace

```quarry-trace
caption: How WHERE, GROUP BY, and HAVING narrow the sales table [src:pg-grouping]
columns:
- Stage
- Clause
- Groups or rows kept
rows:
- cells:
  - "1"
  - WHERE status = 'paid'
  - "6 rows (row 3 dropped)"
  text: Voided Books order of 50 is removed before totals are summed.
- cells:
  - "2"
  - GROUP BY category
  - 'Books: 145, Games: 80, Music: 120, Tools: 65'
  text: Each category is one row from here on, so a single sale can no longer be picked out.
- cells:
  - "3"
  - HAVING SUM(amount) >= 100
  - 'Books: 145, Music: 120'
  text: Games (80) and Tools (65) fail the group threshold and are dropped.
```

## The trap

Writing an aggregate inside `WHERE`, such as `WHERE SUM(amount) >= 100`, raises an error because `WHERE` runs before rows are grouped. Put row filters in `WHERE` and aggregate filters in `HAVING`. [src:pg-agg] [src:oracle-ora-00934] Also avoid selecting an ungrouped column outside an aggregate function. PostgreSQL rejects it unless you group by the primary key of its table. SQLite fills it from an arbitrary row of the group, or from the row with the extreme value when the query has one `MIN` or `MAX`. [src:pg-grouping] [src:sqlite-select]

## Quick checks

```quarry-quick
- id: sql/aggregation-and-joins/aggregates-group-by-and-having/qc-avg-null
  q: A column holds the five values `4`, `NULL`, `8`, `NULL`, and `12`. What does `AVG(col)` return?
  a: '`8` (not `4.8`).'
  why: AVG ignores NULLs, summing 4 + 8 + 12 = 24 and dividing by the 3 non-NULL values.
  cite: sqlite-agg
- id: sql/aggregation-and-joins/aggregates-group-by-and-having/qc-where-vs-having
  q: When should a condition go in `WHERE` instead of `HAVING`?
  a: Whenever the condition tests individual row columns before aggregation rather than a group summary.
  why: Rows that WHERE drops never reach a group, so they add nothing to its sum, and by the time HAVING runs a single row can no longer be tested.
  cite: pg-grouping
```
