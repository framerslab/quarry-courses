---
id: e6ef4669-809e-5eae-a703-20910040a283
slug: pivot-tables-and-crosstabs
title: Pivot tables and cross-tabulations
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: python-for-data-science/aggregation-and-time-series/pivot-tables-and-crosstabs
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pandas-reshape
    publisher: NumFOCUS / pandas Development Team
    title: 'pandas User Guide: Reshaping and pivot tables'
    url: https://pandas.pydata.org/docs/user_guide/reshaping.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: adhikari-cit
    publisher: UC Berkeley Data 8 / InferentialThinking.com
    title: 'Computational and Inferential Thinking: Cross-Classification and Grouping'
    url: https://inferentialthinking.com/
    accessed: "2026-12-09"
    license: CC BY-NC 4.0
---

# Pivot tables and cross-tabulations

## In plain words

A **pivot table** (`pd.pivot_table`) summarizes a numeric column across two categorical axes (rows and columns) in one call, while a **cross-tabulation** (`pd.crosstab`) builds frequency and proportion tables between two or more categorical variables. Both tools condense tidy long tables into two-way contingency grids with optional row and column totals (`margins=True`). [src:pandas-reshape] [src:adhikari-cit]

Under the hood, `pd.pivot_table(df, values="rev", index="region", columns="plan", aggfunc="sum", fill_value=0, margins=True)` runs a multi-key `groupby` and unstacks the `columns` level into headers. Because `aggfunc` defaults to `"mean"`, pass `aggfunc` explicitly (`"sum"`, `"median"`, `"count"`, or a list of functions) to specify whether cells hold totals, averages, or counts. [src:pandas-reshape]

For categorical comparisons such as signup channel versus conversion outcome, `pd.crosstab(df["channel"], df["converted"], normalize="index")` divides each cell by its row total so each channel row sums to `1`. Choosing `normalize="index"` (row proportions) versus `normalize="columns"` (column proportions) sets the denominator when sample sizes differ across groups. [src:pandas-reshape]

## Picture

```quarry-visual
caption: Illustrative grouped bar chart comparing Basic and Pro revenue across regions. [src:pandas-reshape]
alt: 'Illustrative grouped bar chart titled Example: revenue by region and plan showing synthetic values: North Basic 12 and Pro 24, West Basic 18 and Pro 31. [src:pandas-reshape]'
text: Pivoting region onto the rows and plan onto the columns produces a two-way matrix for side-by-side comparison. [src:pandas-reshape]
drawing:
  kind: vega_lite
  params:
    spec:
      title: 'Example: revenue by region and plan'
      data:
        values:
        - region: North
          plan: Basic
          rev: 12
        - region: North
          plan: Pro
          rev: 24
        - region: West
          plan: Basic
          rev: 18
        - region: West
          plan: Pro
          rev: 31
      mark: bar
      encoding:
        x:
          field: region
          type: nominal
          title: Region
        "y":
          field: rev
          type: quantitative
          title: Revenue ($k)
        color:
          field: plan
          type: nominal
        xOffset:
          field: plan
          type: nominal
  alt: 'Illustrative grouped vertical bar chart titled Example: revenue by region and plan with synthetic values: North has Basic 12 and Pro 24; West has Basic 18 and Pro 31. [src:pandas-reshape]'
```

![Illustrative grouped vertical bar chart titled Example: revenue by region and plan with synthetic values: North has Basic 12 and Pro 24; West has Basic 18 and Pro 31.](./assets/diagrams/pivot-tables-and-crosstabs-picture-1.svg)

## Why it works

Raw counts alone can mislead whenever one group is five times larger than another: in an illustrative comparison, 40 conversions out of 200 visitors is a 20% rate, whereas 60 conversions out of 1,000 visitors is a 6% rate. [src:adhikari-cit] Normalizing cross-tabulations along `normalize="index"` or `normalize="columns"` expresses each cell as a conditional proportion of its row or column total, while `margins=True` adds summary totals to two-way frequency and pivot tables. [src:pandas-reshape]

## The rule

State `aggfunc` explicitly in `pd.pivot_table`, use `fill_value=0` only when missing cells truly mean zero counts or sums (never for means), and choose `normalize="index"` or `"columns"` in `pd.crosstab` to match the conditioning variable. [src:pandas-reshape]

## How to do it

1. Build two-way numeric summaries with `pd.pivot_table(df, values=..., index=..., columns=..., aggfunc="sum", margins=True)`. [src:pandas-reshape]
2. Keep `fill_value=None` (leaving `NaN`) when aggregating means or medians so unobserved cells are not mistaken for literal zeros. [src:pandas-reshape]
3. Build categorical frequency grids with `pd.crosstab(df["row_cat"], df["col_cat"], margins=True)`. [src:pandas-reshape]
4. Compute conditional proportions across each row (`P(col | row)`) with `normalize="index"`, or across each column (`P(row | col)`) with `normalize="columns"`. [src:pandas-reshape]

## Worked example

```quarry-example
- id: python-for-data-science/aggregation-and-time-series/pivot-tables-and-crosstabs/pivot-and-crosstab
  title: Build a revenue pivot table and row-normalized conversion crosstab
  code: |-
    import pandas as pd

    events = pd.DataFrame({
        "channel": ["Email", "Email", "Email", "Email", "Search", "Search"],
        "converted": ["Yes", "No", "No", "No", "Yes", "No"],
        "rev": [40, 0, 0, 0, 60, 0],
    })
    pt = pd.pivot_table(events, values="rev", index="channel", columns="converted", aggfunc="sum", fill_value=0)
    ct = pd.crosstab(events["channel"], events["converted"], normalize="index")
    print("rev_yes:", pt["Yes"].to_dict())
    print("conv_rate:", ct["Yes"].round(2).to_dict())
  stdin: ""
  output: |
    rev_yes: {'Email': 40, 'Search': 60}
    conv_rate: {'Email': 0.25, 'Search': 0.5}
  text: The pivot table totals revenue by `(channel, converted)` with `fill_value=0` representing zero summed revenue for unobserved combinations, while `pd.crosstab(..., normalize="index")` divides each row by its channel count (`1/4 = 0.25` for Email, `1/2 = 0.50` for Search). [src:pandas-reshape]
```

## Trace

```quarry-trace
caption: Trace the three normalize modes of pd.crosstab on the 6-event example above [src:pandas-reshape]
columns:
- Option
- Denominator
- Email -> Yes (`1` event)
rows:
- cells:
  - '`normalize=False`'
  - None (raw count)
  - '`1`'
  text: Shows exact cell frequency. [src:pandas-reshape]
- cells:
  - '`normalize="index"`'
  - Row total (4 Email rows)
  - '`0.25` (`P(Yes | Email)`)'
  text: Each row sums to `1.0`; answers conversion rate per channel. [src:pandas-reshape]
- cells:
  - '`normalize="columns"`'
  - Column total (2 Yes rows)
  - '`0.50` (`P(Email | Yes)`)'
  text: Each column sums to `1.0`; answers share of converters from Email. [src:pandas-reshape]
- cells:
  - '`normalize="all"`'
  - Grand total (6 rows)
  - '`0.167` (`P(Email and Yes)`)'
  text: All cells across the entire grid sum to `1.0`. [src:pandas-reshape]
```

## The trap

Passing `fill_value=0` to `pd.pivot_table(..., aggfunc="mean")` replaces unobserved combinations (cells with zero samples) with a synthetic average of `0`, such as turning an unmeasured room temperature into `0` degrees. Reserve `fill_value=0` for additive counts and sums, and keep `NaN` for means, medians, and rates. Also check `normalize="index"` versus `normalize="columns"` so `P(converted | channel)` is not confused with `P(channel | converted)`. [src:pandas-reshape]

## Quick checks

```quarry-quick
- id: python-for-data-science/aggregation-and-time-series/pivot-tables-and-crosstabs/qc-default-aggfunc
  q: If you omit `aggfunc` in `pd.pivot_table(df, values="sales", index="region", columns="plan")`, what aggregation does pandas compute?
  a: The arithmetic mean (`"mean"`), not the sum.
  why: '`pd.pivot_table` defaults to `aggfunc="mean"`, so sums require passing `aggfunc="sum"` explicitly.'
  cite: pandas-reshape
- id: python-for-data-science/aggregation-and-time-series/pivot-tables-and-crosstabs/qc-fill-value-mean
  q: Why does `fill_value=0` fit `aggfunc="sum"` on order counts, whereas leaving `NaN` fits `aggfunc="mean"` on customer ratings?
  a: An unobserved combination has an additive sum of 0 orders, whereas no ratings in a cell means missing data (`NaN`), not a 0-star average.
  why: Replacing missing averages with 0 distorts charts and downstream summaries by inventing extreme low values.
  cite: pandas-reshape
- id: python-for-data-science/aggregation-and-time-series/pivot-tables-and-crosstabs/qc-crosstab-normalize
  q: Given `pd.crosstab(df["plan"], df["churned"], normalize=...)`, which `normalize` setting gives the churn rate within each plan?
  a: '`normalize="index"` (divides each row by that plan''s total count).'
  why: With `plan` on the index (rows) and `churned` on the columns, row normalization gives `P(churned | plan)`.
  cite: pandas-reshape
```
