---
id: "72ca7131-0503-51c1-ba48-02bbb82a708b"
slug: window-functions-partition-and-ranking
title: Window functions and ranking
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: sql/views-ctes-and-window-functions/window-functions-partition-and-ranking
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pg-window
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 3.5 Window Functions'
    url: https://www.postgresql.org/docs/current/tutorial-window.html
    accessed: "2026-12-09"
    license: PostgreSQL License
  - id: sqlite-window
    publisher: SQLite Consortium
    title: 'SQLite Query Language: Window Functions'
    url: https://www.sqlite.org/windowfunctions.html
    accessed: "2026-12-09"
    license: Public Domain
---

# Window functions and ranking

## In plain words

A window function computes a value across a related set of rows defined by an `OVER (...)` clause while preserving every original input row instead of collapsing groups. `PARTITION BY` splits rows into independent windows, `ORDER BY` sequences rows inside each window, and `ROW_NUMBER`, `RANK`, and `DENSE_RANK` assign positions across ties. [src:pg-window] [src:sqlite-window]

## Picture

```quarry-visual
caption: On tied scores 95, 90, 90, 80 (Ana, Ben, Cara, Dev), RANK assigns 1, 2, 2, 4 (skipping 3) and DENSE_RANK assigns 1, 2, 2, 3; ordered by descending score alone, ROW_NUMBER can assign Ben 2 and Cara 3 or Ben 3 and Cara 2 (this chart shows Ben 2, Cara 3 using player name as a tie-breaker). [src:pg-window]
alt: 'A grouped bar chart comparing side-by-side ROW_NUM, RANK, and DENSE bars for four players: Ana, Ben, Cara, and Dev.'
drawing:
  kind: vega_lite
  params:
    spec:
      title: 'Tied scores: 95, 90, 90, 80'
      data:
        values:
        - player: Ana
          pos: 1
          fn: ROW_NUM
        - player: Ana
          pos: 1
          fn: RANK
        - player: Ana
          pos: 1
          fn: DENSE
        - player: Ben
          pos: 2
          fn: ROW_NUM
        - player: Ben
          pos: 2
          fn: RANK
        - player: Ben
          pos: 2
          fn: DENSE
        - player: Cara
          pos: 3
          fn: ROW_NUM
        - player: Cara
          pos: 2
          fn: RANK
        - player: Cara
          pos: 2
          fn: DENSE
        - player: Dev
          pos: 4
          fn: ROW_NUM
        - player: Dev
          pos: 4
          fn: RANK
        - player: Dev
          pos: 3
          fn: DENSE
      mark: bar
      encoding:
        x:
          field: player
          type: nominal
          title: Player
        xOffset:
          field: fn
        "y":
          field: pos
          type: quantitative
          title: Rank value
        color:
          field: fn
          type: nominal
  alt: Grouped bar chart comparing ROW_NUM, RANK, and DENSE values across Ana, Ben, Cara, and Dev.
```

![Grouped bar chart comparing ROW_NUM, RANK, and DENSE values across Ana, Ben, Cara, and Dev.](./assets/diagrams/window-functions-partition-and-ranking-picture-1.svg)

## Why it works

`GROUP BY` collapses all rows in a department into one summary row, which discards individual player names and scores. Window functions keep every detail row intact while letting each row see its rank or aggregate within its own `PARTITION BY` group. [src:pg-window]

The three ranking functions handle ties differently: `ROW_NUMBER()` assigns unique consecutive integers (1, 2, 3, 4), `RANK()` gives tied rows the same number and leaves a gap after the tie (1, 2, 2, 4), and `DENSE_RANK()` gives tied rows the same number with no gap (1, 2, 2, 3). [src:sqlite-window]

## The rule

Define the window scope with `OVER (PARTITION BY group_col ORDER BY sort_col)`. Because window functions are evaluated after `WHERE`, `GROUP BY`, and `HAVING`, wrap a window query in a CTE or subquery before filtering on its computed rank (for example, `WHERE rn <= 2`). [src:pg-window] [src:sqlite-window]

## How to do it

1. Pick the ranking function based on tie rules: `ROW_NUMBER()` for up to N rows per group, `RANK()` for competition-style gaps, or `DENSE_RANK()` for top-N distinct scores. [src:pg-window] [src:sqlite-window]
2. Specify `PARTITION BY` inside `OVER (...)` when numbering must restart at 1 for each group. [src:pg-window]
3. Add a unique tie-breaker inside `ORDER BY` for `ROW_NUMBER()` so tied rows receive repeatable numbers. [src:pg-window] [src:sqlite-window]
4. Place the window query inside a `WITH` CTE and apply `WHERE rn <= N` in the outer `SELECT`.

## Worked example

```quarry-example
- id: sql/views-ctes-and-window-functions/window-functions-partition-and-ranking/compare-ranking-functions
  title: Compare ROW_NUMBER, RANK, and DENSE_RANK on tied scores
  code: |-
    CREATE TABLE scores (
      player TEXT PRIMARY KEY,
      pts INTEGER NOT NULL
    );
    INSERT INTO scores VALUES
      ('Ana', 95),
      ('Ben', 90),
      ('Cara', 90),
      ('Dev', 80);

    SELECT
      player,
      pts,
      ROW_NUMBER() OVER (ORDER BY pts DESC, player ASC) AS rn,
      RANK() OVER (ORDER BY pts DESC) AS rnk,
      DENSE_RANK() OVER (ORDER BY pts DESC) AS drnk
    FROM scores
    ORDER BY pts DESC, player ASC;
  stdin: ""
  output: "player | pts | rn | rnk | drnk\n-------+-----+----+-----+-----\nAna    | 95  | 1  | 1   | 1   \nBen    | 90  | 2  | 2   | 2   \nCara   | 90  | 3  | 2   | 2   \nDev    | 80  | 4  | 4   | 3   \n"
  text: 'Ben and Cara tie at 90: `ROW_NUMBER` assigns 2 and 3, `RANK` gives both 2 and jumps Dev to 4, and `DENSE_RANK` gives both 2 and assigns Dev 3. [src:sqlite-window]'
- id: sql/views-ctes-and-window-functions/window-functions-partition-and-ranking/top-n-per-group-cte
  title: Select the top two scorers per department using PARTITION BY and a CTE
  code: |-
    CREATE TABLE results (
      dept TEXT NOT NULL,
      player TEXT NOT NULL,
      pts INTEGER NOT NULL
    );
    INSERT INTO results VALUES
      ('Lab', 'Ana', 95),
      ('Lab', 'Ben', 88),
      ('Lab', 'Cara', 76),
      ('Art', 'Dev', 91),
      ('Art', 'Eli', 84),
      ('Art', 'Fay', 70);

    WITH ranked AS (
      SELECT
        dept,
        player,
        pts,
        ROW_NUMBER() OVER (
          PARTITION BY dept
          ORDER BY pts DESC, player ASC
        ) AS rn
      FROM results
    )
    SELECT dept, player, pts, rn
    FROM ranked
    WHERE rn <= 2
    ORDER BY dept, rn;
  stdin: ""
  output: "dept | player | pts | rn\n-----+--------+-----+---\nArt  | Dev    | 91  | 1 \nArt  | Eli    | 84  | 2 \nLab  | Ana    | 95  | 1 \nLab  | Ben    | 88  | 2 \n"
  text: '`PARTITION BY dept` restarts `rn` at 1 for both `Art` and `Lab`, and the outer `WHERE rn <= 2` filters the CTE result. [src:pg-window]'
```

## Trace

```quarry-trace
caption: How PARTITION BY dept resets ROW_NUMBER for each group [src:pg-window]
columns:
- Partition
- Ordered row
- rn
- Kept by rn <= 2
rows:
- cells:
  - Art
  - Dev (91)
  - "1"
  - "Yes"
  text: First row in the Art partition.
- cells:
  - Art
  - Eli (84)
  - "2"
  - "Yes"
  text: Second row in Art.
- cells:
  - Art
  - Fay (70)
  - "3"
  - "No"
  text: Dropped by outer WHERE rn <= 2.
- cells:
  - Lab
  - Ana (95)
  - "1"
  - "Yes"
  text: Counter restarts at 1 for the Lab partition.
```

## The trap

Writing `WHERE ROW_NUMBER() OVER (...) <= 2` directly in the same query fails because window functions are evaluated after `WHERE`. Always compute the window function in a CTE or subquery first, then filter on the alias in the outer `WHERE`. [src:pg-window]

## Quick checks

```quarry-quick
- id: sql/views-ctes-and-window-functions/window-functions-partition-and-ranking/qc-dense-vs-rank
  q: For scores ordered descending as `100, 100, 90`, what values do `RANK()` and `DENSE_RANK()` assign to `90`?
  a: '`RANK()` assigns `3`, while `DENSE_RANK()` assigns `2`.'
  why: RANK skips 2 because two rows tied at rank 1; DENSE_RANK never leaves gaps between distinct ranks.
  cite: sqlite-window
- id: sql/views-ctes-and-window-functions/window-functions-partition-and-ranking/qc-window-in-where
  q: Why must top-N-per-group queries wrap `ROW_NUMBER() OVER (...)` in a CTE or subquery before filtering `WHERE rn <= 3`?
  a: SQL evaluates `WHERE` before window functions run, so window functions are disallowed inside `WHERE`.
  why: Window functions execute logically during the SELECT phase, after FROM, WHERE, GROUP BY, and HAVING.
  cite: pg-window
```
