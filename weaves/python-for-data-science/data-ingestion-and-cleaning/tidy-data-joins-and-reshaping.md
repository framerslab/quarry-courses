---
id: f331e270-89e7-547c-afb2-e42e14d4c940
slug: tidy-data-joins-and-reshaping
title: Tidy data, joins, melt, and pivot
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: python-for-data-science/data-ingestion-and-cleaning/tidy-data-joins-and-reshaping
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pandas-merge
    publisher: NumFOCUS / pandas Development Team
    title: 'pandas User Guide: Merge, join, concatenate and compare'
    url: https://pandas.pydata.org/docs/user_guide/merging.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: pandas-reshape
    publisher: NumFOCUS / pandas Development Team
    title: 'pandas User Guide: Reshaping and pivot tables'
    url: https://pandas.pydata.org/docs/user_guide/reshaping.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
---

# Tidy data, joins, melt, and pivot

## In plain words

**Tidy data** organizes every variable in its own column, every observation in its own row, and every cell as one atomic value. In pandas, `pd.merge` combines related tables on shared keys with explicit cardinality checks (`validate`), `pd.concat` stacks aligned tables, and `melt`, `pivot`, `stack`, and `unstack` convert between wide reporting grids and long tidy tables. [src:pandas-merge] [src:pandas-reshape]

When joining an orders table to a customers lookup table with `pd.merge(orders, customers, on="cust_id", how="left", validate="many_to_one")`, `how` chooses which unmatched keys survive (`inner`, `left`, `right`, `outer`) while `validate` checks right-side key uniqueness and raises `MergeError` if duplicate keys exist in `customers` (regardless of whether those duplicates match an order). Adding `indicator=True` tags each row as `left_only`, `right_only`, or `both` so unmatched keys can be audited. [src:pandas-merge]

Spreadsheets often store years or metrics across column headers (`sales_2025`, `sales_2026`). `df.melt(id_vars=["store"], var_name="year", value_name="sales")` unpivots those wide headers into a long tidy table ready for grouping and plotting, whereas `df.pivot(index=..., columns=..., values=...)` reshapes unique long records back into a wide matrix, and `stack`/`unstack` move levels between a `MultiIndex` and columns. [src:pandas-reshape]

## Picture

```quarry-visual
caption: Validate key cardinality before merging lookup and fact tables. [src:pandas-merge]
alt: Entity-relationship diagram showing CUSTOMERS with int cust_id and str region in a one-to-many places relationship to ORDERS with int order_id, int cust_id, and int amount.
text: With `orders` on the left and `customers` on the right (`pd.merge(orders, customers, ...)`), many order rows match one customer row, so the join must satisfy `many_to_one` cardinality. [src:pandas-merge]
drawing:
  kind: mermaid
  params:
    source: |-
      erDiagram
        CUSTOMERS ||--o{ ORDERS : places
        CUSTOMERS {
          int cust_id
          str region
        }
        ORDERS {
          int order_id
          int cust_id
          int amount
        }
    title: One-to-many join cardinality
  alt: ER diagram with CUSTOMERS (int cust_id, str region) linked one-to-many by places to ORDERS (int order_id, int cust_id, int amount).
```

![ER diagram with CUSTOMERS (int cust_id, str region) linked one-to-many by places to ORDERS (int order_id, int cust_id, int amount).](./assets/diagrams/tidy-data-joins-and-reshaping-picture-1.svg)

## Why it works

Unchecked many-to-many merges silently multiply rows and inflate totals like total revenue by two or ten times without throwing an error. [src:pandas-merge] Reshaping wide spreadsheets into tidy long tables with `melt` lets one groupby or plotting call handle any number of categories instead of hard-coding column names. [src:pandas-reshape]

## The rule

Pass an explicit `how` to `pd.merge` and use `validate` (`one_to_one`, `many_to_one`, or `one_to_many`) whenever at least one side must have unique keys (for an intentional many-to-many join, check expected row multiplication separately), audit unmatched rows with `indicator=True`, and use `melt` to move values out of column headers into tidy long form and `pivot` to widen unique keys. [src:pandas-merge] [src:pandas-reshape]

## How to do it

1. Check key uniqueness on the expected unique side (`customers["cust_id"].is_unique`) before merging, and pass `validate="many_to_one"` when the left table has repeated keys (use `"one_to_one"` only when keys are unique on both sides). [src:pandas-merge]
2. Pass `indicator=True` during exploratory merges and inspect `merged["_merge"].value_counts()` to catch orphaned keys. [src:pandas-merge]
3. Use `pd.concat([jan_df, feb_df], ignore_index=True)` when stacking identically structured tables vertically. [src:pandas-merge]
4. Unpivot wide columns into tidy rows with `df.melt(id_vars=[...], var_name=..., value_name=...)`. [src:pandas-reshape]
5. Reshape unique long rows back to wide columns with `df.pivot(...)`, and use `stack()` / `unstack()` to move levels between a row `MultiIndex` and columns (or `reset_index()` to turn row index levels back into regular columns). [src:pandas-reshape]

## Worked example

```quarry-example
- id: python-for-data-science/data-ingestion-and-cleaning/tidy-data-joins-and-reshaping/merge-and-melt
  title: Validate a many-to-one merge, audit matches, and melt wide columns
  code: |-
    import pandas as pd

    customers = pd.DataFrame({"cust_id": [1, 2], "region": ["North", "West"]})
    orders = pd.DataFrame({"order_id": [10, 11, 12], "cust_id": [1, 1, 2], "q1": [40, 25, 60], "q2": [50, 30, 70]})

    joined = pd.merge(
        orders,
        customers,
        on="cust_id",
        how="left",
        validate="many_to_one",
        indicator=True,
    )
    matched_rows = int((joined["_merge"] == "both").sum())
    unmatched_rows = int((joined["_merge"] != "both").sum())
    print("matched_rows:", matched_rows, "unmatched_rows:", unmatched_rows)
    tidy = joined.melt(
        id_vars=["order_id", "region"],
        value_vars=["q1", "q2"],
        var_name="quarter",
        value_name="sales",
    )
    print("tidy_rows:", len(tidy))
    print(tidy.head(2).to_dict("records"))
  stdin: ""
  output: |
    matched_rows: 3 unmatched_rows: 0
    tidy_rows: 6
    [{'order_id': 10, 'region': 'North', 'quarter': 'q1', 'sales': 40}, {'order_id': 11, 'region': 'North', 'quarter': 'q1', 'sales': 25}]
  text: '`validate="many_to_one"` checks that `customers` has unique `cust_id` values, checking `_merge` before reshaping confirms all 3 orders matched (`matched_rows: 3`, `unmatched_rows: 0`), and `.melt` then moves `q1` and `q2` from column headers into a `quarter` variable column (3 rows x 2 quarters = 6 tidy observations). [src:pandas-merge] [src:pandas-reshape]'
```

## Trace

```quarry-trace
caption: Trace example row-count changes across join types and reshaping operations [src:pandas-merge] [src:pandas-reshape]
columns:
- Operation
- Input shape
- Output behavior
rows:
- cells:
  - '`merge(..., how="left", validate="m:1")`'
  - "3 orders x 2 unique customers"
  - "3 rows. Unmatched orders get a missing region value, whose representation depends on the column dtype."
  text: Raises `MergeError` immediately if `customers` contains a duplicate key; unmatched orders receive a missing region value (such as `NaN` for `object` columns or `<NA>` for nullable `string` columns). [src:pandas-merge]
- cells:
  - '`merge(..., how="inner")`'
  - "3 orders x 2 unique customers (1 order unmatched)"
  - "2 rows (drops the unmatched order)"
  text: With unique customer keys and 1 unmatched order, an inner join outputs 2 rows (duplicate customer keys would produce multiple rows per matched order). [src:pandas-merge]
- cells:
  - '`melt(id_vars=["id", "group"], value_vars=["q1", "q2"])`'
  - "3 wide rows (2 id columns, 2 value columns)"
  - "6 long tidy rows (`3 * 2`)"
  text: Melting two value columns (`q1`, `q2`) across 3 input rows produces 6 long rows and moves column headers into a `variable` column. [src:pandas-reshape]
- cells:
  - '`pivot(index="id", columns="q", values="v")`'
  - "6 unique long rows (3 distinct `id` x 2 `q`)"
  - "3 wide rows (fails if duplicate `(id, q)` exists)"
  text: Reshapes 3 distinct `id` values into 3 wide rows; use `pivot_table` with an aggregation function when `(id, q)` pairs repeat. [src:pandas-reshape]
```

## The trap

Merging two tables that both accidentally contain duplicate keys triggers a silent Cartesian explosion: if `cust_id=1` appears twice in `customers` and three times in `orders`, `pd.merge` outputs `2 * 3 = 6` rows and doubles total sales without warning. Passing `validate="many_to_one"` turns that silent inflation into an immediate `MergeError`. Also remember `pd.concat` keeps duplicate original row indexes unless you pass `ignore_index=True`. [src:pandas-merge]

## Quick checks

```quarry-quick
- id: python-for-data-science/data-ingestion-and-cleaning/tidy-data-joins-and-reshaping/qc-merge-validate
  q: You merge `orders` (left) with a `products` lookup table (right) on `sku`. What happens if `products` accidentally has two rows for the same `sku`, and how do you catch it?
  a: Without `validate`, every order for that SKU is duplicated silently; passing `validate="many_to_one"` raises a `MergeError` immediately.
  why: '`validate="many_to_one"` asserts that merge keys are unique in the right table before building the join result.'
  cite: pandas-merge
- id: python-for-data-science/data-ingestion-and-cleaning/tidy-data-joins-and-reshaping/qc-melt-vs-pivot
  q: A table has columns `store`, `jan_sales`, `feb_sales`, `mar_sales`. Which pandas method converts it into tidy long format with columns `store`, `month`, and `sales`?
  a: '`df.melt(id_vars=["store"], var_name="month", value_name="sales")`.'
  why: '`melt` unpivots wide value columns into key-value pairs so each row represents one store-month observation.'
  cite: pandas-reshape
- id: python-for-data-science/data-ingestion-and-cleaning/tidy-data-joins-and-reshaping/qc-pivot-duplicate
  q: 'Why does `df.pivot(index="store", columns="month", values="sales")` raise `ValueError: Index contains duplicate entries, cannot reshape`?'
  a: Because two or more rows share the same `(store, month)` pair, so `pivot` does not know which value to put in the cell (use `pivot_table` with `aggfunc` instead).
  why: '`pivot` performs strict reshaping with no aggregation; `pivot_table` aggregates duplicate index-column combinations.'
  cite: pandas-reshape
```
