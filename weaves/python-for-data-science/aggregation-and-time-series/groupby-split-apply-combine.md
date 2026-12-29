---
id: "313f5201-b3ff-5822-a687-ea6b175613bf"
slug: groupby-split-apply-combine
title: GroupBy split-apply-combine
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: python-for-data-science/aggregation-and-time-series/groupby-split-apply-combine
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pandas-groupby
    publisher: NumFOCUS / pandas Development Team
    title: 'pandas User Guide: Group by - split-apply-combine'
    url: https://pandas.pydata.org/docs/user_guide/groupby.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: ucb-data100
    publisher: University of California, Berkeley
    title: 'UC Berkeley Data 100: Principles and Techniques of Data Science'
    url: https://ds100.org/
    accessed: "2026-12-09"
    license: CC BY-NC-SA 4.0
---

# GroupBy split-apply-combine

## In plain words

The pandas `groupby` operation follows the **split-apply-combine** pattern: split rows into buckets sharing a key, apply a summary or vectorized calculation to each bucket, and combine the results back into a `DataFrame` or `Series`. Choosing between `.agg` (one summary row per group) and `.transform` (same row count as input) determines whether the output is a collapsed summary table or a row-aligned column. [src:pandas-groupby]

Counting repeated labels with a plain Python dictionary handles a single tally, whereas `df.groupby("region", dropna=False)` splits rows by group so a chained `.agg(...)` call computes sums, means, medians, unique counts (`nunique`), and row counts in one pass through compiled Cython routines. Using **named aggregation** (`agg(orders=("amount", "size"), rev=("amount", "sum"), avg=("amount", "mean"))`) assigns flat single-level column names rather than multi-level headers. [src:pandas-groupby]

When you want each row compared against its own group, such as computing each store's share of regional revenue (`df["amount"] / df.groupby("region")["amount"].transform("sum")`), use `.transform(...)` rather than aggregating and merging back. Because `.transform` returns a `Series` aligned to the original index, it fits inside `.assign(...)` without an extra join. [src:pandas-groupby] [src:ucb-data100]

## Picture

```quarry-visual
caption: agg collapses each group to one row; transform keeps every original row. [src:pandas-groupby]
alt: Left-to-right flowchart from Input rows to Split by key, branching into agg ending at Summary table and transform ending at Aligned column.
text: 'Both agg and transform split by group keys, but they differ in output shape: collapsed summary table versus aligned row-level column. [src:pandas-groupby]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        In[Input rows] --> Sp[Split by key]
        Sp --> Agg[agg: 1 row/grp]
        Sp --> Tr[transform: N rows]
        Agg --> Out1[Summary table]
        Tr --> Out2[Aligned column]
    title: 'Split-apply-combine: agg vs transform'
  alt: Flowchart from Input rows to Split by key, splitting to agg ending at Summary table and transform ending at Aligned column.
```

![Flowchart from Input rows to Split by key, splitting to agg ending at Summary table and transform ending at Aligned column.](./assets/diagrams/groupby-split-apply-combine-picture-1.svg)

## Why it works

Cohort summaries, funnel conversion rates, and per-group normalizations use split-apply-combine so each group's metrics are computed independently before rejoining. [src:pandas-groupby]

## The rule

Use named aggregation in `.groupby(...).agg(name=(col, func))` for summary tables, use `.transform(...)` to broadcast group stats back to every row, and pass `dropna=False` whenever missing group keys must stay visible. [src:pandas-groupby]

## How to do it

1. Group rows with `df.groupby("region", dropna=False, observed=True)` so missing group keys are visible and categorical groups show only observed levels. [src:pandas-groupby]
2. Use named aggregation `agg(n_rows=("amount", "size"), non_null=("amount", "count"), total=("amount", "sum"))` to produce single-level column names. [src:pandas-groupby]
3. Broadcast group totals or means back onto individual rows using `.transform("sum")` or `.transform("mean")` inside `.assign()`. [src:pandas-groupby]
4. Filter entire groups by an aggregate condition using `.groupby("region").filter(lambda g: len(g) >= 5)`. [src:pandas-groupby]
5. Call `.reset_index()` (or pass `as_index=False`) when downstream plotting or merges expect the group keys as regular columns. [src:pandas-groupby]

## Worked example

```quarry-example
- id: python-for-data-science/aggregation-and-time-series/groupby-split-apply-combine/agg-and-transform
  title: Summarize by region with named agg and compute within-group shares with transform
  code: |-
    import pandas as pd

    sales = pd.DataFrame({
        "region": ["North", "North", "West", "West"],
        "store": ["N1", "N2", "W1", "W2"],
        "rev": [30, 70, 20, 80],
    })
    summary = sales.groupby("region", as_index=False).agg(
        stores=("store", "size"),
        total_rev=("rev", "sum"),
        mean_rev=("rev", "mean"),
    )
    sales = sales.assign(
        reg_share=lambda d: d["rev"] / d.groupby("region")["rev"].transform("sum")
    )
    print(summary.to_dict("records"))
    print(sales[["store", "reg_share"]].to_dict("records"))
  stdin: ""
  output: |
    [{'region': 'North', 'stores': 2, 'total_rev': 100, 'mean_rev': 50.0}, {'region': 'West', 'stores': 2, 'total_rev': 100, 'mean_rev': 50.0}]
    [{'store': 'N1', 'reg_share': 0.3}, {'store': 'N2', 'reg_share': 0.7}, {'store': 'W1', 'reg_share': 0.2}, {'store': 'W2', 'reg_share': 0.8}]
  text: Named aggregation collapses 4 store rows into 2 regional rows with flat headers, while `.transform("sum")` returns `[100, 100, 100, 100]` aligned to `sales.index` so each store divides by its own region's total. [src:pandas-groupby]
```

## Trace

```quarry-trace
caption: Compare groupby methods and aggregation behavior on a 4-row table [src:pandas-groupby]
columns:
- Call
- Output length
- Key detail
rows:
- cells:
  - '`.groupby("k").agg(...)`'
  - "1 row per group included in the result"
  - Collapses groups into summary metrics
  text: Returns 1 row per group included in the result (default `dropna=True` excludes missing keys); use named tuples `out=(col, func)` for single-level columns. [src:pandas-groupby]
- cells:
  - '`.groupby("k")["x"].transform("mean")`'
  - Same as input (`N` rows)
  - Repeats each group's mean onto its member rows
  text: Aligns each group's summary to the original index so row-level z-scores or within-group shares can be computed directly. [src:pandas-groupby]
- cells:
  - '`.agg(n=("x", "count"))`'
  - "1 row per included group"
  - Excludes `NaN` values in column `x`
  text: Returns 1 row per included group counting non-null values in `x`, whereas `"size"` counts every row in the group including `NaN`. [src:pandas-groupby]
- cells:
  - '`.groupby("k", dropna=True)`'
  - Omits `NaN` key group
  - Default drops rows whose group key is missing
  text: Pass `dropna=False` to inspect how many records have null keys. [src:pandas-groupby]
```

## The trap

Two silent groupby traps distort reports constantly: first, `groupby` defaults to `dropna=True`, silently dropping every row whose grouping key is `NaN`; second, `"count"` skips null cells whereas `"size"` counts all rows in the group. Check missing keys with `dropna=False` and pick `size` vs `count` deliberately whenever calculating rates. [src:pandas-groupby]

## Quick checks

```quarry-quick
- id: python-for-data-science/aggregation-and-time-series/groupby-split-apply-combine/qc-agg-vs-transform
  q: You want to add a column `pct_of_dept` giving each employee's salary divided by their department's total salary without changing the number of rows. Should you use `.agg("sum")` or `.transform("sum")`?
  a: Use `.transform("sum")` (`df["salary"] / df.groupby("dept")["salary"].transform("sum")`).
  why: '`.transform` broadcasts each group''s sum back onto every original row with matching index alignment, whereas `.agg` collapses the table to one row per department.'
  cite: pandas-groupby
- id: python-for-data-science/aggregation-and-time-series/groupby-split-apply-combine/qc-dropna-default
  q: Your DataFrame has 100 orders, 8 of which have a missing `region` (`NaN`). What is the sum of group sizes returned by `df.groupby("region").size()` by default?
  a: '`92` (the 8 rows with missing `region` are dropped unless you pass `dropna=False`).'
  why: pandas `groupby` defaults to `dropna=True`, omitting groups whose key is `NaN`/`pd.NA`.
  cite: pandas-groupby
- id: python-for-data-science/aggregation-and-time-series/groupby-split-apply-combine/qc-count-vs-size
  q: Inside `groupby("region").agg(...)`, how does `"size"` differ from `"count"` on a column `discount` that contains nulls?
  a: '`"size"` counts every row in the group regardless of nulls, while `"count"` counts only non-null entries in `discount`.'
  why: Confusing row counts (`size`) with non-null observations (`count`) produces wrong denominators when computing averages or fill rates.
  cite: pandas-groupby
```
