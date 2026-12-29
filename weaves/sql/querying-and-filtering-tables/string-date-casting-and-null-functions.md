---
id: "0c6e8560-8bf6-5cb2-b19b-4d097bc9c197"
slug: string-date-casting-and-null-functions
title: Strings, dates, CAST, and COALESCE
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: sql/querying-and-filtering-tables/string-date-casting-and-null-functions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: sqlite-corefunc
    publisher: SQLite Consortium
    title: 'SQLite Query Language: Built-In Scalar SQL Functions'
    url: https://www.sqlite.org/lang_corefunc.html
    accessed: "2026-12-09"
    license: Public Domain
  - id: sqlite-datefunc
    publisher: SQLite Consortium
    title: 'SQLite Query Language: Date And Time Functions'
    url: https://www.sqlite.org/lang_datefunc.html
    accessed: "2026-12-09"
    license: Public Domain
  - id: pg-conditional
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 9.18 Conditional Expressions (COALESCE, NULLIF)'
    url: https://www.postgresql.org/docs/current/functions-conditional.html
    accessed: "2026-12-09"
    license: PostgreSQL License
---

# Strings, dates, CAST, and COALESCE

## In plain words

Scalar SQL functions transform a single row's column values into trimmed or lowercased text, formatted dates, converted numeric types, or explicit fallback values. Functions such as `TRIM`, `LOWER`, `SUBSTR`, `DATE`, and `CAST` normalize input values, while `COALESCE` replaces `NULL` with a fallback and `NULLIF(a, b)` returns `NULL` when its two arguments are equal or returns its first argument `a` unchanged when they differ. [src:sqlite-corefunc] [src:pg-conditional]

## Picture

```quarry-visual
caption: Scalar functions clean text, convert types with CAST, and guard NULLs or zero divisors per row. [src:sqlite-corefunc]
alt: A left-to-right flowchart showing a Raw cell passing through three cleaning paths, TRIM and LOWER, CAST type, and COALESCE and NULLIF, each producing a Clean value.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        Raw[Raw cell] --> Clean[TRIM / LOWER]
        Raw --> Cast[CAST type]
        Raw --> Nulls[COALESCE / NULLIF]
        Clean --> Out((Clean value))
        Cast --> Out
        Nulls --> Out
    title: Scalar cleaning functions
  alt: Flowchart from Raw cell through TRIM/LOWER, CAST type, and COALESCE/NULLIF into Clean value.
```

![Flowchart from Raw cell through TRIM/LOWER, CAST type, and COALESCE/NULLIF into Clean value.](./assets/diagrams/string-date-casting-and-null-functions-picture-1.svg)

## Why it works

Imported data often arrives with stray spaces, mixed letter case, dates stored as strings, and missing cells. Like a script that converts CSV digit strings to integers before arithmetic, SQL uses `CAST(expr AS INTEGER)` or `CAST(expr AS REAL)` to perform numeric comparisons and math instead of text comparisons that sort `'10'` before `'2'`. [src:sqlite-corefunc]

`COALESCE(a, b, ...)` evaluates its arguments left to right and returns the first non-`NULL` value. `NULLIF(a, b)` returns `NULL` if `a` equals `b` and returns `a` unchanged otherwise; wrapping a zero denominator in `NULLIF(divisor, 0)` turns `0` into `NULL`, and dividing by `NULL` evaluates to `NULL` rather than raising a division-by-zero error. [src:pg-conditional]

## The rule

Normalize strings with `TRIM` and `LOWER`, format dates in ISO-8601 (`YYYY-MM-DD`) so text sorting matches chronological order, convert types explicitly with `CAST(x AS type)`, replace missing values with `COALESCE(x, fallback)`, and guard denominators with `NULLIF(denom, 0)`. [src:sqlite-corefunc] [src:pg-conditional]

## How to do it

1. Strip whitespace and unify case with `LOWER(TRIM(col))` before comparing or grouping user-entered text.
2. Extract fixed parts of strings or ISO dates with `SUBSTR(s, start, len)` (1-indexed; `SUBSTRING` in standard SQL) or date helpers such as `STRFTIME('%Y-%m', dt)`. [src:sqlite-datefunc]
3. Convert text numbers deliberately with `CAST(col AS INTEGER)` or `CAST(col AS REAL)` before arithmetic.
4. Wrap nullable values in `COALESCE(col, 0)` for defaults and wrap denominators in `NULLIF(denom, 0)` before dividing.

## Worked example

```quarry-example
- id: sql/querying-and-filtering-tables/string-date-casting-and-null-functions/clean-strings-and-dates
  title: Normalize emails and extract ISO year-months
  code: |-
    CREATE TABLE signups (
      id INTEGER PRIMARY KEY,
      raw_email TEXT NOT NULL,
      joined_on TEXT NOT NULL
    );
    INSERT INTO signups VALUES
      (1, '  Ana@Example.org ', '2026-09-14'),
      (2, 'BEN@EXAMPLE.ORG', '2026-10-03');

    SELECT
      id,
      LOWER(TRIM(raw_email)) AS email,
      SUBSTR(joined_on, 1, 7) AS join_month
    FROM signups
    ORDER BY id;
  stdin: ""
  output: "id | email           | join_month\n---+-----------------+-----------\n1  | ana@example.org | 2026-09   \n2  | ben@example.org | 2026-10   \n"
  text: '`TRIM` removes surrounding spaces, `LOWER` folds uppercase letters, and `SUBSTR(joined_on, 1, 7)` extracts the first 7 characters (`YYYY-MM`) using SQL''s 1-based string positions. [src:sqlite-corefunc]'
- id: sql/querying-and-filtering-tables/string-date-casting-and-null-functions/cast-coalesce-nullif
  title: Convert types with CAST and guard NULL and zero with COALESCE and NULLIF
  code: |-
    CREATE TABLE batches (
      batch_id TEXT PRIMARY KEY,
      units_text TEXT NOT NULL,
      defects INTEGER,
      inspected INTEGER NOT NULL
    );
    INSERT INTO batches VALUES
      ('B1', '40', 3, 40),
      ('B2', '25', NULL, 25),
      ('B3', '10', 0, 0);

    SELECT
      batch_id,
      CAST(units_text AS INTEGER) + 5 AS planned_units,
      COALESCE(defects, 0) AS defect_count,
      ROUND(100.0 * COALESCE(defects, 0) / NULLIF(inspected, 0), 1) AS defect_pct
    FROM batches
    ORDER BY batch_id;
  stdin: ""
  output: "batch_id | planned_units | defect_count | defect_pct\n---------+---------------+--------------+-----------\nB1       | 45            | 3            | 7.5       \nB2       | 30            | 0            | 0.0       \nB3       | 15            | 0            | NULL      \n"
  text: '`CAST` turns `''40''` into `40` before adding 5. `COALESCE` turns B2''s `NULL` defects into `0`. For B1 and B2, `NULLIF(inspected, 0)` returns `40` and `25` unchanged because they differ from `0`; for B3, `NULLIF(0, 0)` returns `NULL`, so dividing by it yields `NULL`. [src:pg-conditional] [src:sqlite-corefunc]'
```

## Trace

```quarry-trace
caption: Evaluating 100.0 * COALESCE(defects, 0) / NULLIF(inspected, 0) on each batch row [src:pg-conditional]
columns:
- batch_id
- COALESCE(defects, 0)
- NULLIF(inspected, 0)
- defect_pct
rows:
- cells:
  - B1
  - "3"
  - "40"
  - "7.5"
  text: "100.0 * 3 / 40 = 7.5. [src:pg-conditional] [src:sqlite-corefunc]"
- cells:
  - B2
  - "0"
  - "25"
  - "0.0"
  text: NULL defects becomes 0; ROUND(100.0 * 0 / 25, 1) = 0.0. [src:pg-conditional] [src:sqlite-corefunc]
- cells:
  - B3
  - "0"
  - "NULL"
  - "NULL"
  text: NULLIF(0, 0) returns NULL, so the division evaluates to NULL. [src:pg-conditional]
```

## The trap

SQL string positions in `SUBSTR` and `SUBSTRING` start at 1, not 0. Passing `0` as the start index shifts or shortens the slice unexpectedly across engines. Always count the first character as position 1. [src:sqlite-corefunc]

## Quick checks

```quarry-quick
- id: sql/querying-and-filtering-tables/string-date-casting-and-null-functions/qc-coalesce
  q: What does `COALESCE(NULL, NULL, 'guest', 'admin')` return?
  a: '`''guest''`.'
  why: COALESCE evaluates its arguments left to right and returns the first non-NULL value, skipping later arguments.
  cite: pg-conditional
- id: sql/querying-and-filtering-tables/string-date-casting-and-null-functions/qc-nullif
  q: What does `NULLIF(0, 0)` return, and what does `NULLIF(12, 0)` return?
  a: '`NULLIF(0, 0)` returns `NULL`, and `NULLIF(12, 0)` returns `12`.'
  why: NULLIF(a, b) returns NULL when a equals b, and otherwise returns a unchanged.
  cite: pg-conditional
```
