---
id: e067c3ab-11d6-58bd-a50e-77f40c992e03
slug: tables-select-and-where-filtering
title: SELECT, FROM, and WHERE filtering
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: sql/querying-and-filtering-tables/tables-select-and-where-filtering
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pg-querying
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 2.5 Querying a Table'
    url: https://www.postgresql.org/docs/current/tutorial-select.html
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

# SELECT, FROM, and WHERE filtering

## In plain words

A relational table stores records as rows and attributes as named columns, like a structured ledger where every row follows the same column layout. The `SELECT` statement reads data from a table named in `FROM`, chooses which columns to return, and applies `WHERE` predicates to keep only rows that match your filter conditions. [src:pg-querying]

You can refine `WHERE` with `AND`, `OR`, `NOT`, inclusive `BETWEEN` bounds, list matching with `IN`, and pattern matching with `LIKE`. Adding `DISTINCT` after `SELECT` removes duplicate output rows. [src:sqlite-select]

## Picture

```quarry-visual
caption: FROM chooses the table, WHERE filters rows, and SELECT projects the output columns. [src:pg-querying]
alt: A left-to-right flow showing the books table entering a WHERE filter decision diamond. Rows that pass the Keep branch move to SELECT columns and emerge as the final result rows.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        T[(books table)] --> F{WHERE filter}
        F -->|Keep| S[SELECT cols]
        S --> R((Result rows))
    title: Basic SELECT pipeline
  alt: Flowchart from books table to WHERE filter, then Keep branch to SELECT columns, then Result rows.
```

![Flowchart from books table to WHERE filter, then Keep branch to SELECT columns, then Result rows.](./assets/diagrams/tables-select-and-where-filtering-picture-1.svg)

## Why it works

Every row in a relational table holds the same columns, much like CSV rows in a file that share one header. In SQL, a query states which rows and columns to return, and the database engine chooses how to scan the table. [src:pg-querying]

Listing explicit column names instead of `SELECT *` returns only the named columns even when other columns are added to the table later. In `WHERE`, `AND` has higher precedence than `OR`, so parentheses around mixed `AND` and `OR` clauses explicitly group which conditions combine first. [src:sqlite-expr]

## The rule

Write `SELECT` with explicit column names, name the source table in `FROM`, and filter rows in `WHERE` using comparison operators, `IN`, `BETWEEN`, or `LIKE` (`%` matches any sequence of characters and `_` matches one character). [src:pg-querying] [src:sqlite-select]

## How to do it

1. Name the table in `FROM` so every column name resolves against that table.
2. Write the row condition in `WHERE`, wrapping mixed `AND` and `OR` conditions in parentheses.
3. Use `IN (...)` to match a finite set, `BETWEEN low AND high` for inclusive bounds, and `LIKE` for wildcard text matching. [src:sqlite-expr]
4. List only the columns you need in `SELECT`, adding `DISTINCT` right after `SELECT` when duplicate output rows must collapse into one. [src:sqlite-select]

## Worked example

```quarry-example
- id: sql/querying-and-filtering-tables/tables-select-and-where-filtering/filter-books-range
  title: Filter rows with IN and BETWEEN
  code: |-
    CREATE TABLE books (
      id INTEGER PRIMARY KEY,
      title TEXT NOT NULL,
      genre TEXT NOT NULL,
      price INTEGER NOT NULL
    );
    INSERT INTO books VALUES
      (1, 'River Maps', 'atlas', 18),
      (2, 'Harbor Knots', 'craft', 14),
      (3, 'Stone Trails', 'atlas', 24),
      (4, 'Cedar Loom', 'craft', 32),
      (5, 'Night Sky', 'science', 21);

    SELECT title, price
    FROM books
    WHERE genre IN ('atlas', 'science')
      AND price BETWEEN 18 AND 25;
  stdin: ""
  output: "title        | price\n-------------+------\nRiver Maps   | 18   \nStone Trails | 24   \nNight Sky    | 21   \n"
  text: Both `WHERE` predicates must hold for a row to pass. `BETWEEN 18 AND 25` includes both endpoints, so `River Maps` at 18 passes while both `craft` rows are dropped. [src:sqlite-expr]
- id: sql/querying-and-filtering-tables/tables-select-and-where-filtering/like-and-distinct
  title: Match text patterns with LIKE and deduplicate with DISTINCT
  code: |-
    CREATE TABLE books (
      id INTEGER PRIMARY KEY,
      title TEXT NOT NULL,
      genre TEXT NOT NULL
    );
    INSERT INTO books VALUES
      (1, 'River Maps', 'atlas'),
      (2, 'River Craft', 'craft'),
      (3, 'Stone Trails', 'atlas'),
      (4, 'Rain Atlas', 'atlas');

    SELECT DISTINCT genre
    FROM books
    WHERE title LIKE 'R%';
  stdin: ""
  output: |
    genre
    -----
    atlas
    craft
  text: Three titles begin with `R` (`River Maps`, `River Craft`, `Rain Atlas`). `DISTINCT` collapses the two `atlas` rows into a single row in the result. [src:sqlite-select]
```

## Trace

```quarry-trace
caption: Row-by-row WHERE check for genre IN ('atlas', 'science') AND price BETWEEN 18 AND 25 [src:pg-querying]
columns:
- Row
- genre IN ...
- price BETWEEN 18 AND 25
- Kept
rows:
- cells:
  - "1: River Maps (atlas, 18)"
  - "TRUE"
  - "TRUE"
  - "Yes"
  text: Both conditions pass; 18 is included by BETWEEN. [src:sqlite-expr]
- cells:
  - "2: Harbor Knots (craft, 14)"
  - "FALSE"
  - "FALSE"
  - "No"
  text: Neither genre nor price matches.
- cells:
  - "3: Stone Trails (atlas, 24)"
  - "TRUE"
  - "TRUE"
  - "Yes"
  text: Both conditions pass.
- cells:
  - "4: Cedar Loom (craft, 32)"
  - "FALSE"
  - "FALSE"
  - "No"
  text: Genre is craft and price exceeds 25. [src:sqlite-expr]
- cells:
  - "5: Night Sky (science, 21)"
  - "TRUE"
  - "TRUE"
  - "Yes"
  text: Both conditions pass.
```

## The trap

Mixing `AND` and `OR` without parentheses changes the meaning of a filter. `WHERE genre = 'atlas' OR genre = 'science' AND price < 20` is read as `genre = 'atlas' OR (genre = 'science' AND price < 20)`, which keeps expensive atlases. Always wrap the `OR` branch in parentheses: `WHERE (genre = 'atlas' OR genre = 'science') AND price < 20`. [src:sqlite-expr]

## Quick checks

```quarry-quick
- id: sql/querying-and-filtering-tables/tables-select-and-where-filtering/qc-between-endpoints
  q: Does `WHERE price BETWEEN 18 AND 25` include a row whose `price` is 18?
  a: Yes. `BETWEEN` is inclusive of both endpoints, equivalent to `price >= 18 AND price <= 25`.
  why: SQL defines BETWEEN as inclusive of both its low and high boundary values.
  cite: sqlite-expr
- id: sql/querying-and-filtering-tables/tables-select-and-where-filtering/qc-like-wildcards
  q: In `WHERE code LIKE 'A_9%'`, which of `AB90`, `A90`, and `A49` match?
  a: '`AB90` and `A49` match; `A90` does not.'
  why: The underscore `_` requires exactly one character between `A` and `9`, while `%` matches zero or more trailing characters.
  cite: sqlite-expr
```
