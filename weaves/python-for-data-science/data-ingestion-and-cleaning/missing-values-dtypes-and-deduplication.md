---
id: "2ec5765c-4224-5d00-ac56-2d27e0695e2d"
slug: missing-values-dtypes-and-deduplication
title: Missing values, dtypes, and dedup
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: python-for-data-science/data-ingestion-and-cleaning/missing-values-dtypes-and-deduplication
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pandas-missing
    publisher: NumFOCUS / pandas Development Team
    title: 'pandas User Guide: Working with missing data'
    url: https://pandas.pydata.org/docs/user_guide/missing_data.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: pandas-cat
    publisher: NumFOCUS / pandas Development Team
    title: 'pandas User Guide: Categorical data'
    url: https://pandas.pydata.org/docs/user_guide/categorical.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
---

# Missing values, dtypes, and dedup

## In plain words

Real datasets contain **missing values** (`NaN`, `NaT`, `pd.NA`), disguised sentinels like `-999`, `"N/A"`, `"TBD"`, or `"unknown"`, duplicate records, and mis-typed columns. Systematic **data cleaning** replaces sentinel placeholder values with true missing values (`pd.NA` or `np.nan`) first and then measures per-column missingness so the first count includes sentinel-encoded missing values; next it converts numeric columns deliberately with `pd.to_numeric` and nullable `Int64`, removes duplicates on explicit business keys, converts repeated low-cardinality labels to `category`, and chooses dropping or imputation based on why values are missing. [src:pandas-missing]

Always test for nulls with `.isna()` and `.notna()`, never `== np.nan` (because `np.nan == np.nan` evaluates to `False`). After replacing sentinel placeholders with true missing values, inspect `df.isna().mean()` across columns and check whether missingness is random or systematic, such as high-earners declining to report income. Blindly calling `df.dropna()` across all columns discards valid data whenever one optional field is sparse. [src:pandas-missing]

Explicit numeric conversions make type errors visible: `pd.to_numeric(s, errors="coerce")` turns stray text into `NaN` so non-numeric entries can be audited instead of raising a parse error, and nullable `Int64` stores 64-bit integers alongside `pd.NA` without upcasting to float. Next, to deduplicate an event log by recency, sort by event timestamp (and a tie-breaker key when timestamps can match) before calling `df.drop_duplicates(subset=["order_id"], keep="last")` so the last row in that order is retained; then convert repeated low-cardinality label columns with `.astype("category")` to dictionary-encode them as integer codes. [src:pandas-cat]

## Picture

```quarry-visual
caption: Profile missing counts per column (illustrative example) before choosing dropna or imputation. [src:pandas-missing]
alt: 'Illustrative example bar chart titled Example: missing values by column showing synthetic null counts: income 28, age 14, zip 6, and plan 2. [src:pandas-missing]'
text: Auditing column-level null counts on a sample table shows whether missingness is concentrated in one optional column like income. [src:pandas-missing]
drawing:
  kind: vega_lite
  params:
    spec:
      title: 'Example: missing values by column'
      data:
        values:
        - col: income
          missing: 28
        - col: age
          missing: 14
        - col: zip
          missing: 6
        - col: plan
          missing: 2
      mark: bar
      encoding:
        x:
          field: col
          type: nominal
          sort: null
          title: Column
        "y":
          field: missing
          type: quantitative
          title: Null count
  alt: 'Illustrative vertical bar chart titled Example: missing values by column with synthetic counts: income 28, age 14, zip 6, plan 2. [src:pandas-missing]'
```

![Illustrative vertical bar chart titled Example: missing values by column with synthetic counts: income 28, age 14, zip 6, plan 2.](./assets/diagrams/missing-values-dtypes-and-deduplication-picture-1.svg)

## Why it works

Every numeric summary and model depends on accurate missingness handling and deliberate column conversion: replacing missing incomes with `0` pulls the mean down sharply, whereas dropping every row missing an optional field can bias the sample toward respondents who answered every question. [src:pandas-missing]

## The rule

Convert sentinel values to `pd.NA` / `NaN`, detect nulls with `.isna()`, coerce dirty numeric columns with `pd.to_numeric(..., errors="coerce")` and audit new nulls, use `Int64` and `category` dtypes where appropriate, and deduplicate on explicit `subset` keys after sorting. [src:pandas-missing] [src:pandas-cat]

## How to do it

1. Replace domain sentinels (`-999`, `"N/A"`, `"unknown"`, `""`) with `pd.NA` or `np.nan` immediately after loading. [src:pandas-missing]
2. Audit nulls per column with `df.isna().sum()` and `df.isna().mean()`, and add an explicit indicator column (`income_missing = df["income"].isna()`) when missingness carries signal. [src:pandas-missing]
3. Convert string numbers with `pd.to_numeric(df["age"], errors="coerce").astype("Int64")` and inspect any newly coerced rows. [src:pandas-missing]
4. Sort by event timestamp (and a tie-breaker column if timestamps can match) before removing duplicate keys with `df.drop_duplicates(subset=["id"], keep="last")`. [src:pandas-missing]
5. Convert repeated low-cardinality label columns (`status`, `region`) to `.astype("category")` to store dictionary-encoded integer codes to store repeated labels as compact categorical codes. [src:pandas-cat]

## Worked example

```quarry-example
- id: python-for-data-science/data-ingestion-and-cleaning/missing-values-dtypes-and-deduplication/clean-nulls-and-dups
  title: Replace sentinels, audit nulls, coerce nullable Int64, then sort and deduplicate
  code: |-
    import pandas as pd

    raw = pd.DataFrame({
        "user_id": [1, 1, 2, 3],
        "updated_at": ["2026-11-02", "2026-11-01", "2026-11-01", "2026-11-01"],
        "age": ["30", "29", "unknown", "41"],
        "plan": ["pro", "free", "free", "pro"],
    })
    staged = raw.assign(age=raw["age"].replace({"unknown": pd.NA}))
    sentinel_null_ages = int(staged["age"].isna().sum())
    parsed_age = pd.to_numeric(staged["age"], errors="coerce").astype("Int64")
    coerced_ages = staged.loc[staged["age"].notna() & parsed_age.isna(), "age"].tolist()
    clean = (
        staged.assign(age=parsed_age)
        .sort_values(["user_id", "updated_at"])
        .drop_duplicates(subset=["user_id"], keep="last")
        .assign(plan=lambda d: d["plan"].astype("category"))
    )
    print("null_ages_after_sentinel:", sentinel_null_ages)
    print("coerced_ages:", coerced_ages)
    print("final_null_ages:", int(clean["age"].isna().sum()))
    print("dtypes:", {k: str(v) for k, v in clean.dtypes.items() if k != "updated_at"})
    print("ages:", clean["age"].tolist())
  stdin: ""
  output: |
    null_ages_after_sentinel: 1
    coerced_ages: []
    final_null_ages: 1
    dtypes: {'user_id': 'int64', 'age': 'Int64', 'plan': 'category'}
    ages: [30, <NA>, 41]
  text: 'Replacing the `''unknown''` sentinel with `pd.NA` first puts the null audit (`staged["age"].isna().sum() == 1`) on the cleaned baseline, coercing `age` with `pd.to_numeric(..., errors="coerce").astype("Int64")` confirms no unexpected non-numeric strings remain (`coerced_ages: []`), sorting by `["user_id", "updated_at"]` before `drop_duplicates(subset=["user_id"], keep="last")` retains user 1''s `2026-11-02` row (age `30`), and nullable `Int64` preserves exact integer ages (`30`, `41`) beside `<NA>` without upcasting to float64. [src:pandas-missing] [src:pandas-cat]'
```

## Trace

```quarry-trace
caption: Trace how pandas missing-value checks and nullable dtypes behave [src:pandas-missing]
columns:
- Expression
- Result
- Why
rows:
- cells:
  - '`np.nan == np.nan`'
  - '`False`'
  - IEEE 754 defines NaN as unequal to every value including itself
  text: Use `.isna()` to detect missing values; scalar `np.nan == np.nan` evaluates to `False`, and comparing a Series to `np.nan` yields `False` on float columns or `<NA>` at missing positions with nullable dtypes. [src:pandas-missing]
- cells:
  - '`df["x"].isna()`'
  - Boolean Series
  - Returns `True` for `NaN`, `None`, `NaT`, and `pd.NA`
  text: One unified predicate works across float, datetime, string, and nullable dtypes. [src:pandas-missing]
- cells:
  - '`pd.Series([1, np.nan]).dtype`'
  - '`float64`'
  - NumPy integer arrays cannot represent `NaN`, so pandas upcasts to float
  text: 'Converting 64-bit integer IDs above `2^53` to float64 can lose precision because float64 has a 53-bit significand: `2^53 + 1` rounds to `2^53`, while `2^53 + 2` is exactly representable. [src:pandas-missing]'
- cells:
  - '`pd.Series([1, pd.NA], dtype="Int64")`'
  - Series with values `[1, <NA>]` and dtype `Int64`
  - Nullable integer array stores a separate Boolean mask
  text: Keeps exact 64-bit integers together with `<NA>` by storing a separate Boolean mask alongside the integer array. [src:pandas-missing]
```

## The trap

Filling missing values with `0` or the column mean across an entire table (`df.fillna(0)`) distorts averages, shrinks variance, and conflates missing responses with literal zero measurements. Also never ignore `pd.NA` in boolean conditions (`if pd.NA:` raises `TypeError: boolean value of NA is ambiguous`); call `.fillna(False)` explicitly after boolean comparisons on nullable columns. [src:pandas-missing]

## Quick checks

```quarry-quick
- id: python-for-data-science/data-ingestion-and-cleaning/missing-values-dtypes-and-deduplication/qc-nan-equality
  q: Why does `df[df["age"] == np.nan]` return zero rows even when `age` has 14 missing entries?
  a: Because `np.nan == np.nan` is always `False`; use `df[df["age"].isna()]` instead.
  why: Floating-point NaN fails all equality comparisons by IEEE 754 standard; `.isna()` checks for missingness directly.
  cite: pandas-missing
- id: python-for-data-science/data-ingestion-and-cleaning/missing-values-dtypes-and-deduplication/qc-int64-vs-float64
  q: What is the difference between pandas dtypes `int64` (lowercase) and `Int64` (capitalized)?
  a: Lowercase `int64` is a NumPy integer dtype that cannot store missing values (missing entries upcast it to `float64`), whereas capitalized `Int64` is pandas's nullable integer dtype supporting `pd.NA`.
  why: Nullable `Int64` tracks missing entries via an internal mask without converting integers into floating-point numbers.
  cite: pandas-missing
- id: python-for-data-science/data-ingestion-and-cleaning/missing-values-dtypes-and-deduplication/qc-dedup-sort
  q: Before running `df.drop_duplicates(subset=["customer_id"], keep="last")` on an event log, what step should come first?
  a: Sort the DataFrame by event timestamp and a tie-breaker key (`sort_values(["updated_at", "event_id"])`) so `keep="last"` selects the latest row in that defined order.
  why: Without sorting first, `keep="last"` depends on arbitrary file row order rather than timestamp order, and a tie-breaker defines the result when timestamps match.
  cite: pandas-missing
```
