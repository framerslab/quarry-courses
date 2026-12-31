---
id: bd77cad1-ca8f-56ba-b7c0-9457a426781e
slug: self-joins-anti-joins-and-set-operations
title: Self-joins, anti-joins, and sets
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: sql/aggregation-and-joins/self-joins-anti-joins-and-set-operations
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
  - id: pg-subquery
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 9.25 Subquery Expressions (EXISTS, IN)'
    url: https://www.postgresql.org/docs/current/functions-subquery.html
    accessed: "2026-12-23"
    license: PostgreSQL License
  - id: pg-union
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 7.4 Combining Queries (UNION, INTERSECT, EXCEPT)'
    url: https://www.postgresql.org/docs/current/queries-union.html
    accessed: "2026-12-09"
    license: PostgreSQL License
  - id: oracle-select
    publisher: Oracle
    title: 'Oracle AI Database SQL Language Reference: SELECT'
    url: https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/SELECT.html#GUID-CFA006CA-6FF1-4972-821E-6996142A51C6__I2066652
    accessed: "2026-12-24"
    license: All rights reserved
    section: 'Using Self Joins: Example'
  - id: oracle-in
    publisher: Oracle
    title: 'Oracle AI Database SQL Language Reference: IN Condition'
    url: https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/IN-Condition.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: mysql-join
    publisher: Oracle (MySQL)
    title: 'MySQL 8.4 Reference Manual: 15.2.13.2 JOIN Clause'
    url: https://dev.mysql.com/doc/refman/8.4/en/join.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: pg-constraints
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 5.5 Constraints'
    url: https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-FK
    accessed: "2026-12-23"
    license: PostgreSQL License
    section: "5.5.5. Foreign Keys"
---

# Self-joins, anti-joins, and sets

## In plain words

A self-join pairs a table with itself under two distinct aliases to connect hierarchical or peer rows such as employees and managers. [src:pg-joins] [src:oracle-select] Anti-joins return rows that have no match in another table using `NOT EXISTS` or `LEFT JOIN ... IS NULL`, while set operations (`UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT`) combine the rows of two query results into one. [src:oracle-select] [src:mysql-join] [src:pg-union]

## Picture

```quarry-visual
caption: 'Set operations combine two SELECT results: UNION ALL keeps all, INTERSECT overlaps, EXCEPT subtracts. [src:pg-union]'
alt: 'A left-to-right flowchart connecting Query A and Query B into three set operation outcomes: UNION ALL, INTERSECT, and EXCEPT.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        A[(Query A)] --> U[UNION ALL]
        B[(Query B)] --> U
        A --> I[INTERSECT]
        B --> I
        A --> E[EXCEPT]
        B --> E
    title: SQL set operations
  alt: Flowchart connecting Query A and Query B into UNION ALL, INTERSECT, and EXCEPT.
```

![Flowchart connecting Query A and Query B into UNION ALL, INTERSECT, and EXCEPT.](./assets/diagrams/self-joins-anti-joins-and-set-operations-picture-1.svg)

## Why it works

Tables can reference themselves: for example, an employee row stores a `manager_id` that points to another row in the same `staff` table, or is `NULL` for the person at the top. [src:oracle-select] [src:pg-constraints] Aliasing the table twice (`staff AS e` and `staff AS m`) lets SQL treat the two copies as separate roles in one join. [src:pg-joins]

For anti-joins, `NOT EXISTS` tests only whether a matching row exists and is unaffected by `NULL` values in the subquery, whereas `NOT IN` expands to a chain of `!=` tests where a single `NULL` leaves no row `TRUE`: a row equal to a listed value gives `FALSE`, any other gives `UNKNOWN`, and `WHERE` drops both. [src:pg-subquery] [src:oracle-in] For vertical stacking, `UNION` removes duplicate rows across the combined result, while `UNION ALL` appends all rows from both queries without deduplicating. [src:pg-union]

## The rule

Always give both copies of a self-joined table distinct aliases [src:pg-joins], prefer `NOT EXISTS` (or `LEFT JOIN ... WHERE right.key IS NULL`) over `NOT IN` for nullable anti-joins [src:pg-subquery] [src:mysql-join], and ensure both sides of `UNION`, `UNION ALL`, `INTERSECT`, or `EXCEPT` select the same number of compatible columns. [src:pg-union]

## How to do it

1. For a self-join, write `FROM tbl AS a LEFT JOIN tbl AS b ON a.parent_id = b.id` so top-level rows with `NULL` parents are preserved. [src:pg-joins]
2. For an anti-join, write `WHERE NOT EXISTS (SELECT 1 FROM child AS c WHERE c.parent_id = p.id)` so `NULL` keys in `child` never poison the filter. [src:pg-subquery]
3. Use `EXISTS` as a semi-join when you only need to check whether at least one matching child row exists without multiplying parent rows. [src:pg-subquery]
4. Choose `UNION ALL` to keep every row from both queries, `UNION` to deduplicate, `INTERSECT` for shared rows, and `EXCEPT` for rows in the first query absent from the second.

## Worked example

```quarry-example
- id: sql/aggregation-and-joins/self-joins-anti-joins-and-set-operations/self-join-managers
  title: Pair each employee with their manager using a self-join
  code: |-
    CREATE TABLE staff (
      id INTEGER PRIMARY KEY,
      name TEXT NOT NULL,
      manager_id INTEGER
    );
    INSERT INTO staff VALUES
      (1, 'Nora', NULL),
      (2, 'Omar', 1),
      (3, 'Pia', 1),
      (4, 'Quinn', 2);

    SELECT
      e.name AS employee,
      COALESCE(m.name, 'Top') AS manager
    FROM staff AS e
    LEFT JOIN staff AS m
      ON e.manager_id = m.id
    ORDER BY e.id;
  stdin: ""
  output: "employee | manager\n---------+--------\nNora     | Top    \nOmar     | Nora   \nPia      | Nora   \nQuinn    | Omar   \n"
  text: '`LEFT JOIN` ensures Nora (`manager_id IS NULL`) remains in the output with `''Top''` supplied by `COALESCE`.'
- id: sql/aggregation-and-joins/self-joins-anti-joins-and-set-operations/anti-join-not-exists
  title: Find unmatched members with NOT EXISTS when NULLs are present
  code: |-
    CREATE TABLE members (
      id INTEGER PRIMARY KEY,
      name TEXT NOT NULL
    );
    CREATE TABLE checkins (
      id INTEGER PRIMARY KEY,
      member_id INTEGER
    );
    INSERT INTO members VALUES (1, 'Ana'), (2, 'Ben'), (3, 'Cara');
    INSERT INTO checkins VALUES (10, 1), (11, NULL);

    SELECT m.id, m.name
    FROM members AS m
    WHERE NOT EXISTS (
      SELECT 1
      FROM checkins AS c
      WHERE c.member_id = m.id
    )
    ORDER BY m.id;
  stdin: ""
  output: "id | name\n---+-----\n2  | Ben \n3  | Cara\n"
  text: Even though `checkins` holds a row whose `member_id` is `NULL`, `NOT EXISTS` returns Ben and Cara. Replacing it with `WHERE m.id NOT IN (SELECT member_id FROM checkins)` would return zero rows. [src:pg-subquery]
- id: sql/aggregation-and-joins/self-joins-anti-joins-and-set-operations/set-operations
  title: Compare INTERSECT and EXCEPT on two club rosters
  code: |-
    CREATE TABLE spring_club (name TEXT NOT NULL);
    CREATE TABLE fall_club (name TEXT NOT NULL);
    INSERT INTO spring_club VALUES ('Ana'), ('Ben'), ('Cara');
    INSERT INTO fall_club VALUES ('Ben'), ('Cara'), ('Dev');

    SELECT 'except' AS op, name
    FROM (SELECT name FROM spring_club EXCEPT SELECT name FROM fall_club)
    UNION ALL
    SELECT 'intersect' AS op, name
    FROM (SELECT name FROM spring_club INTERSECT SELECT name FROM fall_club)
    ORDER BY op, name;
  stdin: ""
  output: "op        | name\n----------+-----\nexcept    | Ana \nintersect | Ben \nintersect | Cara\n"
  text: '`EXCEPT` finds members who attended only in spring (`Ana`), `INTERSECT` finds members present in both seasons (`Ben`, `Cara`), and `UNION ALL` stacks both results vertically without deduplicating. [src:pg-union]'
```

## Trace

```quarry-trace
caption: Why NOT EXISTS succeeds while NOT IN fails when checkins contains (1, NULL) [src:pg-subquery]
columns:
- Member
- NOT EXISTS result
- id NOT IN (1, NULL) expansion
- NOT IN result
rows:
- cells:
  - "1: Ana"
  - FALSE (match found)
  - "1 != 1 AND 1 != NULL"
  - "FALSE"
  text: Ana checked in, so both exclude her.
- cells:
  - "2: Ben"
  - TRUE (no match)
  - "2 != 1 AND 2 != NULL -> TRUE AND UNKNOWN"
  - UNKNOWN (dropped)
  text: The single NULL in checkins turns NOT IN into UNKNOWN and silently hides Ben.
- cells:
  - "3: Cara"
  - TRUE (no match)
  - "3 != 1 AND 3 != NULL -> TRUE AND UNKNOWN"
  - UNKNOWN (dropped)
  text: No check-in row carries her id, which is all that NOT EXISTS asks.
```

## The trap

A `NOT IN` query can pass every test on data with no `NULL` and then return zero rows, with no error, on the day the first `NULL` arrives in the subquery. [src:oracle-in] Write `NOT EXISTS` from the start. [src:pg-subquery]

## Quick checks

```quarry-quick
- id: sql/aggregation-and-joins/self-joins-anti-joins-and-set-operations/qc-not-in-null
  q: What does `SELECT 5 WHERE 5 NOT IN (1, 2, NULL)` return?
  a: Zero rows.
  why: '`5 NOT IN (1, 2, NULL)` evaluates to `5 != 1 AND 5 != 2 AND 5 != NULL`, which is `TRUE AND TRUE AND UNKNOWN = UNKNOWN`.'
  cite: pg-subquery
- id: sql/aggregation-and-joins/self-joins-anti-joins-and-set-operations/qc-union-all
  q: How do `UNION` and `UNION ALL` differ when both queries return the same row?
  a: '`UNION` removes duplicate rows across the combined result, while `UNION ALL` keeps every duplicate row.'
  why: UNION performs deduplication (often via sorting or hashing), whereas UNION ALL appends rows directly.
  cite: pg-union
```
