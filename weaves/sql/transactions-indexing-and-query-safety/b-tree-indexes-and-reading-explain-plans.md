---
id: "7f9512bd-b6f4-5d67-bcf2-312e669fdbe8"
slug: b-tree-indexes-and-reading-explain-plans
title: B-tree indexes and EXPLAIN plans
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: sql/transactions-indexing-and-query-safety/b-tree-indexes-and-reading-explain-plans
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pg-indexes
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: Chapter 11 Indexes'
    url: https://www.postgresql.org/docs/current/indexes.html
    accessed: "2026-12-09"
    license: PostgreSQL License
  - id: pg-explain
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 14.1 Using EXPLAIN'
    url: https://www.postgresql.org/docs/current/using-explain.html
    accessed: "2026-12-09"
    license: PostgreSQL License
  - id: sqlite-queryplanner
    publisher: SQLite Consortium
    title: 'SQLite Documentation: Query Planning and EXPLAIN QUERY PLAN'
    url: https://www.sqlite.org/queryplanner.html
    accessed: "2026-12-09"
    license: Public Domain
---

# B-tree indexes and EXPLAIN plans

## In plain words

A B-tree index stores sorted copies of one or more columns with pointers back to table rows, allowing the query planner to locate matching keys through tree traversal rather than scanning every table row. Reading `EXPLAIN QUERY PLAN` (or `EXPLAIN` in PostgreSQL) shows whether a query uses an index (`SEARCH`) or scans every row (`SCAN`), and whether predicates are sargable. [src:pg-indexes] [src:sqlite-queryplanner]

## Picture

```quarry-visual
caption: 'Illustrative comparison as table pages grow (100 to 800): full-scan reads scale linearly with table pages, while B-tree point-lookup reads typically grow logarithmically depending on tree structure and lookup details (shown here as 2 to 4 reads). [src:sqlite-queryplanner]'
alt: A two-series line chart comparing full-scan page reads rising linearly with table size against illustrative B-tree point-lookup reads growing slowly.
drawing:
  kind: vega_lite
  params:
    spec:
      title: Full scan vs B-tree index
      data:
        values:
        - pages: 100
          reads: 100
          plan: Full scan
        - pages: 200
          reads: 200
          plan: Full scan
        - pages: 400
          reads: 400
          plan: Full scan
        - pages: 800
          reads: 800
          plan: Full scan
        - pages: 100
          reads: 2
          plan: B-tree
        - pages: 200
          reads: 3
          plan: B-tree
        - pages: 400
          reads: 3
          plan: B-tree
        - pages: 800
          reads: 4
          plan: B-tree
      mark: line
      encoding:
        x:
          field: pages
          type: quantitative
          title: Table pages
        "y":
          field: reads
          type: quantitative
          title: Pages read
        color:
          field: plan
          type: nominal
  alt: Line chart comparing linear full-scan reads against slowly growing illustrative B-tree lookup reads as table pages increase.
```

![Line chart comparing linear full-scan reads against slowly growing illustrative B-tree lookup reads as table pages increase.](./assets/diagrams/b-tree-indexes-and-reading-explain-plans-picture-1.svg)

## Why it works

Without an index, finding one row scans every page of the table, so doubling the table pages doubles the scan reads. A B-tree keeps keys sorted in balanced tree nodes, like a multi-way binary search, so point lookups typically grow logarithmically with table size depending on tree structure and lookup details. [src:sqlite-queryplanner]

Composite index column order determines which filters can use the index directly. An index on `(kind, created_on)` sorts first by `kind` and then by `created_on` inside each `kind`: it supports direct leftmost-prefix lookups for equality on `kind` followed by a range on `created_on`, whereas filtering on `created_on` alone skips the leading column and typically scans unless the engine applies an index skip scan. Every `INSERT`, `UPDATE`, and `DELETE` on indexed columns also updates the index structure, adding write work and storage overhead for each additional index. [src:pg-indexes] [src:pg-explain]

## The rule

Order composite B-tree index columns with equality columns first and range or sort columns next (the leftmost-prefix rule), keep indexed columns bare in `WHERE` (sargable), inspect the chosen query plan with `EXPLAIN QUERY PLAN` or `EXPLAIN`, and use execution statistics such as `EXPLAIN ANALYZE` where supported to verify runtime index usage. [src:pg-indexes] [src:pg-explain] [src:sqlite-queryplanner]

## How to do it

1. Run `EXPLAIN QUERY PLAN` (SQLite) or `EXPLAIN (ANALYZE, BUFFERS)` (PostgreSQL) on slow queries before guessing.
2. Create a B-tree index with `CREATE INDEX idx_name ON tbl (eq_col, range_col)` putting equality predicates before range predicates.
3. Include queried columns in the index when appropriate so the engine can answer from a covering index without fetching base table rows. [src:sqlite-queryplanner] [src:pg-indexes]
4. For columns storing ISO-8601 date strings (`YYYY-MM-DD`), rewrite function filters such as `SUBSTR(hired_on, 1, 4) = '2026'` as bare-column ranges (`hired_on >= '2026-01-01' AND hired_on < '2027-01-01'`). [src:pg-indexes]

## Worked example

```quarry-example
- id: sql/transactions-indexing-and-query-safety/b-tree-indexes-and-reading-explain-plans/explain-query-plan-index
  title: Inspect a covering composite B-tree index with EXPLAIN QUERY PLAN
  code: |-
    CREATE TABLE events (
      id INTEGER PRIMARY KEY,
      kind TEXT NOT NULL,
      created_on TEXT NOT NULL,
      payload TEXT NOT NULL
    );
    INSERT INTO events VALUES
      (1, 'login', '2026-11-01', 'a'),
      (2, 'order', '2026-11-02', 'b'),
      (3, 'order', '2026-11-05', 'c');

    CREATE INDEX idx_events_kind_date ON events (kind, created_on);

    EXPLAIN QUERY PLAN
    SELECT id, created_on
    FROM events
    WHERE kind = 'order' AND created_on >= '2026-11-02';
  stdin: ""
  output: "id | parent | notused | detail                                                                           \n---+--------+---------+----------------------------------------------------------------------------------\n2  | 0      | 0       | SEARCH events USING COVERING INDEX idx_events_kind_date (kind=? AND created_on>?)\n"
  text: The plan reports `SEARCH events USING COVERING INDEX idx_events_kind_date (kind=? AND created_on>?)` instead of `SCAN events` (the numeric plan-node `id` column is version-dependent). Because `id` (the rowid) and `created_on` both live inside the index, SQLite answers the query without touching the base table pages. [src:sqlite-queryplanner]
- id: sql/transactions-indexing-and-query-safety/b-tree-indexes-and-reading-explain-plans/sargable-date-range
  title: Write a sargable date range instead of wrapping an indexed column in a function
  code: |-
    CREATE TABLE hires (
      id INTEGER PRIMARY KEY,
      dept TEXT NOT NULL,
      hired_on TEXT NOT NULL
    );
    INSERT INTO hires VALUES
      (1, 'eng', '2025-12-20'),
      (2, 'eng', '2026-03-10'),
      (3, 'ops', '2026-04-15');
    CREATE INDEX idx_hires_date ON hires (hired_on);

    SELECT id, dept, hired_on
    FROM hires
    WHERE hired_on >= '2026-01-01' AND hired_on < '2027-01-01'
    ORDER BY hired_on;
  stdin: ""
  output: "id | dept | hired_on  \n---+------+-----------\n2  | eng  | 2026-03-10\n3  | ops  | 2026-04-15\n"
  text: Leaving `hired_on` unwrapped lets the B-tree jump directly to `'2026-01-01'` and stop at `'2027-01-01'`. Replacing the filter with `SUBSTR(hired_on, 1, 4) = '2026'` forces a full scan over every row. [src:pg-indexes]
```

## Trace

```quarry-trace
caption: Which WHERE predicates can search a composite B-tree index on (kind, created_on) [src:sqlite-queryplanner]
columns:
- WHERE predicate
- Uses (kind, created_on)?
- Reason
rows:
- cells:
  - kind = 'order' AND created_on >= '2026-11-02'
  - Yes (both columns)
  - Equality on leading column narrows to one key slice, then range scans created_on.
  text: Leftmost-prefix equality plus range match.
- cells:
  - kind = 'order'
  - Yes (leading column)
  - Matches the leftmost column of the composite index.
  text: Single leading-column lookup works directly.
- cells:
  - created_on >= '2026-11-02'
  - May use an index skip scan; otherwise typically requires a scan.
  - Skips leading column kind, so dates are not contiguous across the whole index.
  text: Does not match the leftmost prefix; SQLite can use skip-scan optimization when kind has few distinct values, otherwise the planner scans. [src:sqlite-queryplanner]
- cells:
  - LOWER(kind) = 'order'
  - No (unless expression index)
  - Function hides bare column values from a plain B-tree index.
  text: Non-sargable predicate.
```

## The trap

Wrapping an indexed column in a function (`WHERE LOWER(email) = 'ana@example.org'` or `WHERE SUBSTR(hired_on, 1, 4) = '2026'`) or leading a `LIKE` pattern with a wildcard (`LIKE '%maps'`) cannot use a plain B-tree index on the bare column and causes the planner to scan instead of performing a range search. Keep predicates sargable or define an explicit expression index when case-insensitive search is needed. [src:pg-indexes] [src:sqlite-queryplanner]

## Quick checks

```quarry-quick
- id: sql/transactions-indexing-and-query-safety/b-tree-indexes-and-reading-explain-plans/qc-composite-order
  q: 'A table has one composite index on `(dept, hired_on)`. Which query matches the leftmost prefix of that index: `WHERE dept = ''eng''` or `WHERE hired_on = ''2026-03-10''`?'
  a: '`WHERE dept = ''eng''`.'
  why: A B-tree index on (dept, hired_on) is ordered first by dept; filtering only on hired_on skips the leading column.
  cite: sqlite-queryplanner
- id: sql/transactions-indexing-and-query-safety/b-tree-indexes-and-reading-explain-plans/qc-sargable-rewrite
  q: When `created_on` stores ISO-8601 date strings (`YYYY-MM-DD`), how do you rewrite `WHERE SUBSTR(created_on, 1, 4) = '2026'` into a sargable predicate on an index over `created_on`?
  a: '`WHERE created_on >= ''2026-01-01'' AND created_on < ''2027-01-01''`.'
  why: For ISO-8601 YYYY-MM-DD strings, that half-open range matches every date in 2026 while keeping created_on bare for a B-tree range search.
  cite: pg-indexes
```
