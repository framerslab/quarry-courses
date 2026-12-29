---
id: c9aee5c5-2c35-5824-993a-f40967ccf4d5
slug: pandas-series-dataframes-and-indexing
title: Series, DataFrames, loc, and iloc
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: python-for-data-science/reproducible-arrays-and-tables/pandas-series-dataframes-and-indexing
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pandas-ds
    publisher: NumFOCUS / pandas Development Team
    title: 'pandas User Guide: Intro to data structures'
    url: https://pandas.pydata.org/docs/user_guide/dsintro.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: pandas-indexing
    publisher: NumFOCUS / pandas Development Team
    title: 'pandas User Guide: Indexing and selecting data'
    url: https://pandas.pydata.org/docs/user_guide/indexing.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: pandas-cow
    publisher: NumFOCUS / pandas Development Team
    title: 'pandas User Guide: Copy-on-Write (CoW)'
    url: https://pandas.pydata.org/docs/user_guide/copy_on_write.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
---

# Series, DataFrames, loc, and iloc

## In plain words

A **pandas `Series`** is a one-dimensional typed array paired with an explicit **index** of row labels, and a **`DataFrame`** is a two-dimensional table of aligned columns that can hold mixed types such as numbers, strings, and dates. Explicit indexing with `.loc` (by label) and `.iloc` (by integer position) specifies whether selection uses index labels or positional offsets. [src:pandas-ds] [src:pandas-indexing]

Because every `Series` carries an index, arithmetic between two `Series` aligns automatically by **index label** rather than blind row position, inserting `NaN` for unmatched labels. `.loc[row_labels, col_names]` selects by explicit labels and treats slices like `'a':'c'` as **inclusive** of both endpoints, whereas `.iloc[row_pos, col_pos]` selects by 0-based integer positions and treats slices like `0:2` as **exclusive** of the stop position, matching Python lists. [src:pandas-indexing]

Create derived columns with vectorized expressions inside `.assign(...)` or single-step `.loc[mask, "col"] = value`. Prefer vectorized column math, `np.where`, or `np.select` over `iterrows()` and row-wise `.apply(fn, axis=1)`: `iterrows()` constructs a new Python `Series` object for each row and executes in Python per row rather than operating directly on the underlying column arrays. [src:pandas-cow]

## Picture

```quarry-visual
caption: Compare label-based loc, position-based iloc, and boolean mask selection. [src:pandas-indexing]
alt: Three-column comparison table titled Indexer, Selects by, Slice stop with rows for loc (Row/col label, Inclusive), iloc (0-based int, Exclusive), and df[mask] (Bool Series, Not applicable), with loc and iloc highlighted. [src:pandas-indexing]
text: Label slices in loc include the stop label, positional slices in iloc exclude the stop index, and boolean masks select rows where the mask is True. [src:pandas-indexing]
drawing:
  kind: value_rows
  params:
    headings:
    - Indexer
    - Selects by
    - Slice stop
    rows:
    - - loc
      - Row/col label
      - Inclusive
    - - iloc
      - "0-based int"
      - Exclusive
    - - df[mask]
      - Bool Series
      - Not applicable
    focus:
    - 1
    - 2
  alt: 'Table with columns Indexer, Selects by, and Slice stop: loc selects by Row/col label with Inclusive stop; iloc selects by 0-based int with Exclusive stop; df[mask] selects by Bool Series with Slice stop Not applicable. [src:pandas-indexing]'
```

![Table with columns Indexer, Selects by, and Slice stop: loc selects by Row/col label with Inclusive stop; iloc selects by 0-based int with Exclusive stop; df\[mask\] selects by Bool Series with Slice stop Not applicable.](./assets/diagrams/pandas-series-dataframes-and-indexing-picture-1.svg)

## Why it works

After filtering or sorting an integer-indexed table, row label `0` may no longer sit at position `0`; `.loc` and `.iloc` separate label lookup from positional lookup, while vectorized column expressions run on the underlying array buffers rather than Python row loops. [src:pandas-indexing]

## The rule

Use `.loc[rows, cols]` for label selection (inclusive slices), `.iloc[rows, cols]` for 0-based integer position (exclusive slices), `.loc[mask, col] = val` or `.assign()` for updates, and vectorized column operations instead of `iterrows()` or `apply(axis=1)`. [src:pandas-indexing] [src:pandas-cow]

## How to do it

1. Inspect every newly built DataFrame with `df.info()`, `df.shape`, and `df.head()` to confirm column dtypes and index type. [src:pandas-ds]
2. Add derived columns with `df = df.assign(total=lambda d: d["qty"] * d["price"])` so the new DataFrame returned by `.assign` is saved back to `df`. [src:pandas-ds]
3. Filter rows with boolean conditions (`mask = (df["qty"] >= 2) & (df["total"] >= 30)`) and pass `mask` into `df.loc[mask, ["qty", "total"]]`. [src:pandas-indexing]
4. Update filtered cells in one indexing operation (`df.loc[mask, "discount"] = 5`) instead of chained brackets (`df[mask]["discount"] = 5`). [src:pandas-cow]
5. Use `np.where` or `np.select` for conditional columns rather than writing a Python `for` loop with `iterrows()`. [src:pandas-ds]

## Worked example

```quarry-example
- id: python-for-data-science/reproducible-arrays-and-tables/pandas-series-dataframes-and-indexing/loc-iloc-and-assign
  title: Filter with boolean masks, compare loc vs iloc, and assign vectorized columns
  code: |-
    import numpy as np
    import pandas as pd

    df = pd.DataFrame(
        {"qty": [2, 5, 1], "price": [15, 10, 40]},
        index=["a", "b", "c"],
    )
    df = df.assign(
        total=lambda d: d["qty"] * d["price"],
        tier=lambda d: np.where(d["qty"] >= 3, "bulk", "single"),
    )
    print("loc a:b rows:", len(df.loc["a":"b"]))
    print("iloc 0:2 rows:", len(df.iloc[0:2]))
    print(df.loc[df["total"] >= 40, ["total", "tier"]].to_dict("index"))
  stdin: ""
  output: |
    loc a:b rows: 2
    iloc 0:2 rows: 2
    {'b': {'total': 50, 'tier': 'bulk'}, 'c': {'total': 40, 'tier': 'single'}}
  text: '`df.loc["a":"b"]` includes `''b''` (2 rows), while `df.iloc[0:2]` stops before position 2 (also 2 rows: positions 0 and 1). Both `total` and `tier` compute across full column arrays without any Python row loop. [src:pandas-indexing]'
```

## Trace

```quarry-trace
caption: Trace how chained assignment fails compared to single-step loc assignment [src:pandas-cow]
columns:
- Statement
- Evaluation steps
- Effect on `df`
rows:
- cells:
  - '`df[df["qty"] > 2]["tier"] = "bulk"`'
  - "1. temp copy -> 2. mutates temp"
  - Fails / warns (Copy-on-Write drops edit)
  text: Chained indexing writes into a temporary object instead of updating `df`. [src:pandas-cow]
- cells:
  - '`df.loc[df["qty"] > 2, "tier"] = "bulk"`'
  - Single `.loc` setter on `df`
  - Updates matching rows in `df` (when `tier` accepts `"bulk"`)
  text: One indexing call passes both the row mask and column name directly to `df`, updating matching rows in place if the `tier` column dtype accepts `"bulk"`. [src:pandas-indexing]
- cells:
  - '`sub = df.loc[mask].copy()`'
  - DataFrame copy
  - Column writes to `sub` do not alter `df`
  text: Calling `.copy()` makes ordinary column writes to `sub` independent of `df`; immutable backing buffers and nested Python objects in object-dtype cells can still be shared. [src:pandas-cow]
```

## The trap

Chained assignment (`df[df["price"] > 20]["flag"] = True`) triggers `SettingWithCopyWarning` in pandas 2.x and silently fails to modify `df` under pandas Copy-on-Write (`ChainedAssignmentError` / no-op in pandas 3.0). Always combine row and column selection inside a single `.loc[row_mask, "col"] = value` call, and avoid `df.iterrows()` for numeric updates. [src:pandas-cow]

## Quick checks

```quarry-quick
- id: python-for-data-science/reproducible-arrays-and-tables/pandas-series-dataframes-and-indexing/qc-loc-vs-iloc-int
  q: A DataFrame `df` has integer index labels `[10, 20, 30]`. How many rows do `df.loc[10:20]` and `df.iloc[0:1]` return?
  a: '`df.loc[10:20]` returns 2 rows (labels 10 and 20, inclusive), while `df.iloc[0:1]` returns 1 row (position 0 only, exclusive stop).'
  why: '`.loc` slices include both label endpoints, whereas `.iloc` follows Python''s half-open `[start, stop)` positional convention.'
  cite: pandas-indexing
- id: python-for-data-science/reproducible-arrays-and-tables/pandas-series-dataframes-and-indexing/qc-chained-assignment
  q: Rewrite the chained assignment `df[df["score"] < 0]["score"] = 0` as a single `.loc` update on `df`.
  a: '`df.loc[df["score"] < 0, "score"] = 0`.'
  why: Combining the row mask and target column inside one `.loc[rows, col]` operation writes directly to `df` instead of a temporary slice.
  cite: pandas-cow
- id: python-for-data-science/reproducible-arrays-and-tables/pandas-series-dataframes-and-indexing/qc-avoid-iterrows
  q: Why should you prefer `np.where(df["x"] > 0, "pos", "nonpos")` over looping with `df.iterrows()`?
  a: '`np.where` operates in compiled C over the full array at once, whereas `iterrows()` builds a new Python Series object for every row.'
  why: Row-wise iteration with `iterrows()` constructs a Python `Series` per row and runs Python interpreter steps per record instead of dispatching once to compiled array operations.
  cite: pandas-ds
```
