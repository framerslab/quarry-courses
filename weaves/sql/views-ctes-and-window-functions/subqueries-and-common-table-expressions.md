---
id: "465a7ad1-25a9-54ea-a9e0-361fa36525e1"
slug: subqueries-and-common-table-expressions
title: Subqueries and CTEs with WITH
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: sql/views-ctes-and-window-functions/subqueries-and-common-table-expressions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pg-with
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 7.8 WITH Queries (Common Table Expressions)'
    url: https://www.postgresql.org/docs/current/queries-with.html
    accessed: "2026-12-09"
    license: PostgreSQL License
  - id: sqlite-with
    publisher: SQLite Consortium
    title: 'SQLite Query Language: The WITH Clause'
    url: https://www.sqlite.org/lang_with.html
    accessed: "2026-12-09"
    license: Public Domain
  - id: pg-subquery
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 9.23 Subquery Expressions'
    url: https://www.postgresql.org/docs/current/functions-subquery.html
    accessed: "2026-12-09"
    license: PostgreSQL License
---

# Subqueries and CTEs with WITH

## In plain words

A subquery nests one `SELECT` inside another to compute a scalar value, an inline table, or a per-row correlated filter. A Common Table Expression (CTE) introduced by `WITH` lifts nested subqueries into named, sequential steps at the top of a query, and `WITH RECURSIVE` repeats a step to traverse trees and graphs. [src:pg-with] [src:sqlite-with]

## Picture

```quarry-visual
caption: 'Chained CTEs read top to bottom: each named step builds on earlier CTEs before the final SELECT. [src:pg-with]'
alt: A top-down flowchart from sales table into CTE 1 dept_totals, branching to CTE 2 overall_avg, with both feeding into the Final SELECT.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        R[(sales table)] --> C1[CTE 1: dept_totals]
        C1 --> C2[CTE 2: overall_avg]
        C1 --> F((Final SELECT))
        C2 --> F
    title: Chained WITH CTE pipeline
  alt: Flowchart from sales table to CTE 1 dept_totals, then CTE 2 overall_avg, both entering Final SELECT.
```

![Flowchart from sales table to CTE 1 dept_totals, then CTE 2 overall_avg, both entering Final SELECT.](./assets/diagrams/subqueries-and-common-table-expressions-picture-1.svg)

## Why it works

Inline subqueries nest one `SELECT` inside another and repeat the subquery definition when the same derived table is referenced more than once. A `WITH` clause defines named temporary result sets in sequence before the main `SELECT`, scoped to that single statement rather than stored as a schema view. [src:pg-with]

A correlated subquery references a column from the outer query (such as `WHERE c.member_id = m.id`), evaluating logically per outer row. For hierarchical traversal of unknown depth (such as managers reporting to managers), `WITH RECURSIVE` starts from an anchor `SELECT`, joins the working result to the table repeatedly with `UNION ALL`, and stops when a step returns zero new rows. [src:sqlite-with]

## The rule

Use `WITH name AS (SELECT ...)` to name intermediate result sets, write scalar subqueries that return exactly one column and at most one row (evaluating to `NULL` when zero rows match), and build each recursive CTE inside `WITH RECURSIVE` from an anchor query combined with a recursive step via `UNION ALL` (or `UNION` when revisiting a node produces an identical complete row) plus explicit cycle prevention or a depth cap for graphs that can loop. [src:pg-with] [src:sqlite-with] [src:pg-subquery]

## How to do it

1. Start the statement with `WITH step_one AS (SELECT ...), step_two AS (SELECT ... FROM step_one)` separated by commas (write `WITH` only once).
2. Keep each CTE focused on one transformation, such as grouping raw rows before computing an overall average.
3. For `WITH RECURSIVE`, write the root rows in the anchor `SELECT`, add `UNION ALL`, and join the CTE name to the table in the second `SELECT`.
4. For graphs that can contain loops, add explicit cycle prevention (tracking visited nodes or capping recursion depth with a `WHERE depth < max_depth` predicate) because `UNION` removes only identical complete rows and will not stop a cycle if a changing column such as `depth` makes each revisit distinct. [src:pg-with] [src:sqlite-with]

## Worked example

```quarry-example
- id: sql/views-ctes-and-window-functions/subqueries-and-common-table-expressions/chained-cte-pipeline
  title: Chain two CTEs to find departments above the department average
  code: |-
    CREATE TABLE sales (
      dept TEXT NOT NULL,
      amount INTEGER NOT NULL
    );
    INSERT INTO sales VALUES
      ('Books', 60), ('Books', 80),
      ('Games', 50), ('Games', 40),
      ('Music', 90), ('Music', 40);

    WITH dept_totals AS (
      SELECT dept, SUM(amount) AS total
      FROM sales
      GROUP BY dept
    ),
    overall AS (
      SELECT AVG(total) AS avg_total
      FROM dept_totals
    )
    SELECT d.dept, d.total
    FROM dept_totals AS d
    CROSS JOIN overall AS o
    WHERE d.total > o.avg_total
    ORDER BY d.total DESC;
  stdin: ""
  output: "dept  | total\n------+------\nBooks | 140  \nMusic | 130  \n"
  text: '`dept_totals` sums each department (Books 140, Games 90, Music 130). `overall` averages those three totals to 120, and the final `SELECT` keeps Books and Music. [src:pg-with]'
- id: sql/views-ctes-and-window-functions/subqueries-and-common-table-expressions/recursive-cte-org-chart
  title: Walk an organization hierarchy with WITH RECURSIVE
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

    WITH RECURSIVE chain AS (
      SELECT id, name, 0 AS depth
      FROM staff
      WHERE manager_id IS NULL
      UNION ALL
      SELECT s.id, s.name, c.depth + 1
      FROM staff AS s
      INNER JOIN chain AS c ON s.manager_id = c.id
    )
    SELECT depth, name
    FROM chain
    ORDER BY depth, name;
  stdin: ""
  output: "depth | name \n------+------\n0     | Nora \n1     | Omar \n1     | Pia  \n2     | Quinn\n"
  text: The anchor selects Nora at depth 0. Iteration 1 finds Omar and Pia at depth 1, iteration 2 finds Quinn at depth 2, and iteration 3 finds no matches and terminates. [src:sqlite-with]
```

## Trace

```quarry-trace
caption: Iterative expansion of the WITH RECURSIVE chain CTE [src:sqlite-with]
columns:
- Pass
- Input rows
- New rows produced
rows:
- cells:
  - Anchor
  - staff where manager_id IS NULL
  - (1, Nora, depth 0)
  text: Seeds the working table with the top-level manager.
- cells:
  - Recursive 1
  - (1, Nora, 0)
  - (2, Omar, 1), (3, Pia, 1)
  text: Finds staff whose manager_id equals 1.
- cells:
  - Recursive 2
  - (2, Omar, 1), (3, Pia, 1)
  - (4, Quinn, 2)
  text: Finds staff whose manager_id equals 2 or 3.
- cells:
  - Recursive 3
  - (4, Quinn, 2)
  - "0 rows (stops)"
  text: No employee reports to Quinn, so recursion terminates.
```

## The trap

A scalar subquery in `SELECT` or `WHERE x = (SELECT ...)` raises a runtime error if it returns more than one row, and a `WITH RECURSIVE` query over cyclic data loops forever unless you bound the depth or deduplicate visited nodes. Always verify cardinality on scalar subqueries and add a depth limit on recursive traversals. [src:pg-with] [src:pg-subquery]

## Quick checks

```quarry-quick
- id: sql/views-ctes-and-window-functions/subqueries-and-common-table-expressions/qc-cte-scope
  q: After a `WITH temp AS (...) SELECT ...` statement finishes, can the next SQL statement query `temp`?
  a: No. A CTE exists only for the single SQL statement that defines it.
  why: Unlike CREATE VIEW, a WITH clause is scoped strictly to one statement and is discarded once that statement ends.
  cite: pg-with
- id: sql/views-ctes-and-window-functions/subqueries-and-common-table-expressions/qc-recursive-stop
  q: When does a `WITH RECURSIVE` CTE stop iterating?
  a: When a recursive step produces zero new rows.
  why: Each iteration feeds only the rows added in the previous iteration into the recursive member; an empty result terminates the loop.
  cite: sqlite-with
```
