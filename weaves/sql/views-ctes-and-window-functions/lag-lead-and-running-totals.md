---
id: "67e60b7a-35d3-5993-8bc9-47ce5da4a146"
slug: lag-lead-and-running-totals
title: LAG, LEAD, and running totals
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: sql/views-ctes-and-window-functions/lag-lead-and-running-totals
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pg-window-func
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 9.22 Window Functions'
    url: https://www.postgresql.org/docs/current/functions-window.html
    accessed: "2026-12-09"
    license: PostgreSQL License
  - id: sqlite-window
    publisher: SQLite Consortium
    title: 'SQLite Query Language: Window Functions'
    url: https://www.sqlite.org/windowfunctions.html
    accessed: "2026-12-09"
    license: Public Domain
---

# LAG, LEAD, and running totals

## In plain words

Value window functions `LAG` and `LEAD` read a column from an earlier or later row in the same partition without a self-join. Combining aggregate functions with `OVER (ORDER BY ... ROWS BETWEEN ...)` computes running totals and sliding moving averages across an explicit frame of rows. [src:pg-window-func] [src:sqlite-window]

## Picture

```quarry-visual
caption: Daily sales (20, 35, 25, 40, 30 across days 1 to 5) alongside their running total (20, 55, 80, 120, 150). [src:sqlite-window]
alt: A two-series line chart comparing daily sales values with a rising running total across five days.
drawing:
  kind: vega_lite
  params:
    spec:
      title: Daily vs running total
      data:
        values:
        - day: 1
          val: 20
          metric: Daily
        - day: 2
          val: 35
          metric: Daily
        - day: 3
          val: 25
          metric: Daily
        - day: 4
          val: 40
          metric: Daily
        - day: 5
          val: 30
          metric: Daily
        - day: 1
          val: 20
          metric: Running
        - day: 2
          val: 55
          metric: Running
        - day: 3
          val: 80
          metric: Running
        - day: 4
          val: 120
          metric: Running
        - day: 5
          val: 150
          metric: Running
      mark: line
      encoding:
        x:
          field: day
          type: quantitative
          title: Day
        "y":
          field: val
          type: quantitative
          title: Sales
        color:
          field: metric
          type: nominal
  alt: Line chart comparing Daily sales and Running total across five days.
```

![Line chart comparing Daily sales and Running total across five days.](./assets/diagrams/lag-lead-and-running-totals-picture-1.svg)

## Why it works

Comparing consecutive periods with a self-join requires calendar arithmetic or row-number joins that break when dates have gaps. `LAG(amount, 1)` reads the immediately preceding row and `LEAD(amount, 1)` reads the immediately following row in the ordered partition regardless of calendar gaps; both return `NULL` (or an optional third-argument default) when the offset falls outside the partition (before the first row for `LAG` or after the last row for `LEAD`). [src:pg-window-func]

When `OVER` contains `ORDER BY` without an explicit frame clause, SQL defaults to `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. Under `RANGE`, rows that share the same `ORDER BY` key are treated as peers and summed together at once, whereas `ROWS` steps strictly one physical row at a time. [src:sqlite-window]

## The rule

Use `LAG(col, offset, default)` and `LEAD(col, offset, default)` for adjacent-row lookups, and write an explicit `ROWS BETWEEN` frame (such as `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` or `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW`) whenever you want row-by-row running totals or N-row moving averages. [src:pg-window-func] [src:sqlite-window]

## How to do it

1. Partition by the entity key (`PARTITION BY store_id`) so `LAG`, `LEAD`, and running totals never bleed across separate entities.
2. Order by the time or sequence column (`ORDER BY day, id`) inside `OVER (...)`.
3. Subtract `LAG(val, 1) OVER (...)` from `val` to compute row-to-row change between consecutive ordered rows (which equals period-over-period change when every period is present with no gaps). [src:pg-window-func]
4. Write `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` for row-by-row cumulative sums, or `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW` for a 3-row trailing moving average. [src:sqlite-window]

## Worked example

```quarry-example
- id: sql/views-ctes-and-window-functions/lag-lead-and-running-totals/lag-lead-delta
  title: Compute previous, change, and next day sales with LAG and LEAD
  code: |-
    CREATE TABLE daily_sales (
      day INTEGER PRIMARY KEY,
      amount INTEGER NOT NULL
    );
    INSERT INTO daily_sales VALUES
      (1, 20), (2, 35), (3, 25), (4, 40), (5, 30);

    SELECT
      day,
      amount,
      LAG(amount, 1) OVER (ORDER BY day) AS prev_amt,
      amount - LAG(amount, 1) OVER (ORDER BY day) AS delta,
      LEAD(amount, 1) OVER (ORDER BY day) AS next_amt
    FROM daily_sales
    ORDER BY day;
  stdin: ""
  output: "day | amount | prev_amt | delta | next_amt\n----+--------+----------+-------+---------\n1   | 20     | NULL     | NULL  | 35      \n2   | 35     | 20       | 15    | 25      \n3   | 25     | 35       | -10   | 40      \n4   | 40     | 25       | 15    | 30      \n5   | 30     | 40       | -10   | NULL    \n"
  text: Day 1 has no earlier row (`prev_amt` and `delta` are `NULL`), Day 5 has no later row (`next_amt` is `NULL`), and Days 2 through 5 show exact day-over-day differences. [src:pg-window-func]
- id: sql/views-ctes-and-window-functions/lag-lead-and-running-totals/rows-vs-range-running-total
  title: Contrast ROWS and RANGE running totals when dates tie
  code: |-
    CREATE TABLE ledger (
      id INTEGER PRIMARY KEY,
      day TEXT NOT NULL,
      amount INTEGER NOT NULL
    );
    INSERT INTO ledger VALUES
      (1, '2026-11-01', 20),
      (2, '2026-11-02', 35),
      (3, '2026-11-02', 25),
      (4, '2026-11-03', 40);

    SELECT
      id,
      day,
      amount,
      SUM(amount) OVER (
        ORDER BY day, id
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
      ) AS rows_total,
      SUM(amount) OVER (
        ORDER BY day
        RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
      ) AS range_total
    FROM ledger
    ORDER BY id;
  stdin: ""
  output: "id | day        | amount | rows_total | range_total\n---+------------+--------+------------+------------\n1  | 2026-11-01 | 20     | 20         | 20         \n2  | 2026-11-02 | 35     | 55         | 80         \n3  | 2026-11-02 | 25     | 80         | 80         \n4  | 2026-11-03 | 40     | 120        | 120        \n"
  text: Because rows 2 and 3 share `'2026-11-02'`, `RANGE` groups both peers into one frame (giving 80 on row 2 already), whereas `ROWS` with a deterministic `day, id` order accumulates 20, 55, 80, 120 step by step. [src:sqlite-window]
```

## Trace

```quarry-trace
caption: Frame contents for row 2 (2026-11-02, amount 35) under ROWS vs RANGE [src:sqlite-window]
columns:
- Frame specification
- Rows included for id = 2
- SUM(amount)
rows:
- cells:
  - ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
  - id 1 (20), id 2 (35)
  - "55"
  text: Stops at the current physical row.
- cells:
  - RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
  - id 1 (20), id 2 (35), id 3 (25)
  - "80"
  text: Includes peer id 3 because it has the same ORDER BY day value.
```

## The trap

Omitting the frame clause in `SUM(amount) OVER (ORDER BY day)` uses `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` by default, which causes sudden jumps on duplicate dates and ends the frame at the last peer of the current row, making `LAST_VALUE(x) OVER (ORDER BY day)` return the last peer of the current row instead of the partition's final row unless you specify `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`. Always declare the frame explicitly when ties or trailing bounds matter. [src:sqlite-window]

## Quick checks

```quarry-quick
- id: sql/views-ctes-and-window-functions/lag-lead-and-running-totals/qc-lag-default
  q: On the first row of a partition, what does `LAG(amount, 1, 0) OVER (ORDER BY day)` return?
  a: '`0`.'
  why: The third argument to LAG supplies the default value returned when the offset falls before the first row of the partition.
  cite: pg-window-func
- id: sql/views-ctes-and-window-functions/lag-lead-and-running-totals/qc-3-row-window
  q: Which frame clause includes the current row and the two physical rows immediately before it?
  a: '`ROWS BETWEEN 2 PRECEDING AND CURRENT ROW`.'
  why: "2 PRECEDING looks back two physical rows and CURRENT ROW ends the frame at the active row, giving a 3-row trailing window."
  cite: sqlite-window
```
