---
id: "9f92a772-ec68-5c41-bc16-3c6de7053d9b"
slug: vectorized-strings-and-regex-cleaning
title: Vectorized strings and regex cleaning
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: python-for-data-science/data-ingestion-and-cleaning/vectorized-strings-and-regex-cleaning
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pandas-text
    publisher: NumFOCUS / pandas Development Team
    title: 'pandas User Guide: Working with text data'
    url: https://pandas.pydata.org/docs/user_guide/text.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: py-re
    publisher: Python Software Foundation
    title: 'Python 3 Standard Library: re - Regular expression operations'
    url: https://docs.python.org/3/library/re.html
    accessed: "2026-12-09"
    license: PSF-2.0
---

# Vectorized strings and regex cleaning

## In plain words

The pandas `.str` accessor applies **vectorized string and regular expression (regex)** operations across an entire text column while propagating missing values as missing instead of raising an `AttributeError` on `NaN` or `pd.NA`. Chaining `.str.strip()`, `.str.upper()` or `.str.lower()`, `.str.replace()`, and `.str.extract()` standardizes inconsistent free-text labels, currency fields, and codes across every row. [src:pandas-text] [src:py-re]

Unlike calling Python string methods inside a loop or `.apply()`, `.str` methods propagate `NaN` and `pd.NA` entries and preserve nullable `string` dtypes. Normalize messy categories by trimming whitespace (`.str.strip()`), unifying case (`.str.casefold()`, `.str.lower()`, or `.str.upper()`), and collapsing internal runs of spaces with `.str.replace(r"\s+", " ", regex=True)`. [src:pandas-text]

When structured fields live inside messy strings, such as `"SKU-042 ($19.95)"`, **capturing groups** in `.str.extract(r"SKU-(\d+)")` pull out exact substrings into new columns, returning missing values (`NaN` or `<NA>`) both for missing inputs and for nonmissing strings that do not match the pattern. Write regex patterns as Python raw strings (`r"..."`), pass `regex=False` whenever matching literal punctuation like `.` or `$` in `.str.contains()` or `.str.replace()`, and pass `na=False` to `.str.contains()` so missing entries become `False` (avoiding a `ValueError` during indexing on `object`-dtype text columns and making non-match behavior explicit on nullable `string` columns). [src:pandas-text] [src:py-re]

## Picture

```quarry-visual
caption: Chain .str.strip, .str.upper, .str.extract, and astype to normalize raw codes. [src:pandas-text]
alt: Four connected stage tiles showing Raw text '  sku-042  ' transformed by str.strip/upper into 'SKU-042', then str.extract into '042', then astype Int64 into 42. [src:pandas-text]
text: Each vectorized stage transforms the full column in sequence while leaving missing values as missing. [src:pandas-text]
drawing:
  kind: stage_tiles
  params:
    stages:
    - - Raw text
      - '  sku-042  '
    - - str.strip/upper
      - SKU-042
    - - str.extract
      - "042"
    - - astype Int64
      - "42"
  alt: 'Four sequential tiles: Raw text is ''  sku-042  '', str.strip/upper produces ''SKU-042'', str.extract produces ''042'', and astype Int64 produces ''42''. [src:pandas-text]'
```

![Four sequential tiles: Raw text is ' sku-042 ', str.strip/upper produces 'SKU-042', str.extract produces '042', and astype Int64 produces '42'.](./assets/diagrams/vectorized-strings-and-regex-cleaning-picture-1.svg)

## Why it works

Leading spaces (`"NYC "` vs `"NYC"`) and mixed casing (`"Pro"` vs `"pro"`) silently split one real category into multiple groups during `groupby` and fail equality joins during `merge`. [src:pandas-text] Passing explicit `regex=False` for literal matches avoids regex metacharacter interpretations where `.` matches any character except a newline by default or `$` matches at the end of the string (or before a final newline). [src:py-re]

## The rule

Use `.str` methods on `string` columns, write regex patterns with raw strings `r"..."`, pass `regex=False` for literal characters like `$` or `.`, pass `na=False` in `.str.contains()` masks, and use named capturing groups in `.str.extract()`. [src:pandas-text] [src:py-re]

## How to do it

1. Cast messy text columns to `astype("string")` so missing entries stay `pd.NA` instead of mixed Python floats and strings. [src:pandas-text]
2. Normalize whitespace and case before grouping or joining: `s.str.strip().str.lower().str.replace(r"\s+", " ", regex=True)` (or `.str.upper()` when matching uppercase codes). [src:pandas-text]
3. When extracting uppercase codes, normalize with `.str.upper()` first, then pull structured tokens into columns using named capture groups before stripping delimiter symbols: `s.str.extract(r"(?P<code>[A-Z]+)-(?P<num>\d+)")`. [src:py-re]
4. Strip literal punctuation from extracted numeric strings with `regex=False` (for example, `s.str.replace(",", "", regex=False)` or `s.str.replace("$", "", regex=False)`). [src:pandas-text]
5. When filtering rows with `.str.contains(pat, na=False)`, inspect unmatched rows (`~mask`) to catch unexpected formats. [src:pandas-text]

## Worked example

```quarry-example
- id: python-for-data-science/data-ingestion-and-cleaning/vectorized-strings-and-regex-cleaning/parse-sku-and-price
  title: Normalize SKUs and extract numeric prices with .str and regex
  code: |-
    import pandas as pd

    raw = pd.Series(["  SKU-042: $1,250 ", "sku-007: $95", "NOTE: pending", None], dtype="string")
    cleaned = raw.str.strip().str.upper()
    parts = cleaned.str.extract(r"SKU-(?P<sku_num>\d+):\s*\$(?P<dollars>[0-9,]+)")
    parts["sku_num"] = parts["sku_num"].astype("Int64")
    parts["dollars"] = parts["dollars"].str.replace(",", "", regex=False).astype("Int64")
    print("sku_num:", parts["sku_num"].tolist())
    print("dollars:", parts["dollars"].tolist())
  stdin: ""
  output: |
    sku_num: [42, 7, <NA>, <NA>]
    dollars: [1250, 95, <NA>, <NA>]
  text: 'Chaining `.str.strip().str.upper()` standardizes spacing and case, `.str.extract` splits two named fields in one regex pass, `regex=False` removes commas literally, row 2 (`''NOTE: pending''`) fails to match the pattern and yields `<NA>` in both columns, and row 3 propagates the missing input `<NA>` without raising `AttributeError`. [src:pandas-text] [src:py-re]'
```

## Trace

```quarry-trace
caption: Trace common regex metacharacters and pandas .str options [src:pandas-text] [src:py-re]
columns:
- Call
- Input `"$12.50"`
- Note
rows:
- cells:
  - '`s.str.replace("$", "", regex=True)`'
  - '`"$12.50"` (unchanged)'
  - Python regex `$` matches at the end of the string or before a final newline (and before internal newlines in multiline mode), not literal `$`
  text: With `regex=True`, an unescaped `$` is an end anchor; pass `regex=False` or escape the pattern as `r"\$"` to match a literal dollar sign (omitting `regex` uses `regex=False` by default in current pandas). [src:pandas-text] [src:py-re]
- cells:
  - '`s.str.replace("$", "", regex=False)`'
  - '`"12.50"`'
  - Literal replacement removes exact `$` characters without regex parsing
  text: Use `regex=False` whenever matching exact characters. [src:pandas-text]
- cells:
  - '`s.str.contains("12.50", regex=True)`'
  - '`True` (also matches `12X50`)'
  - Unescaped `.` matches any single character except a newline by default (with `re.DOTALL`, it also matches a newline)
  text: By default an unescaped `.` matches any single character except a newline (with `re.DOTALL`, it also matches a newline); escape dots as `\.` in regex or pass `regex=False` for exact substrings. [src:py-re]
- cells:
  - '`s.str.contains("12", na=False)`'
  - '`True` (`False` on missing entries)'
  - Produces strictly `True`/`False` entries for `df.loc[mask]`
  text: On `object`-dtype text columns, omitting `na=False` can leave missing entries such as `None`, `NaN`, or `pd.NA` in the mask, causing `df.loc[mask]` to raise `ValueError`; on nullable `string` columns, `<NA>` entries are treated as `False` during indexing, and `na=False` makes that mapping explicit for both dtypes. [src:pandas-text]
```

## The trap

Calling `df[df["note"].str.contains("urgent")]` on an `object`-dtype text column containing `NaN` raises `ValueError: Cannot mask with non-boolean array containing NA / NaN values` (nullable `string` columns return a nullable `boolean` mask whose `<NA>` entries pandas treats as `False`, so passing `na=False` gives explicit, uniform behavior across both dtypes). Remember also that `.str.contains()` defaults to `regex=True`, so searching for a literal `.` or `+` without `regex=False` matches unintended text. [src:pandas-text]

## Quick checks

```quarry-quick
- id: python-for-data-science/data-ingestion-and-cleaning/vectorized-strings-and-regex-cleaning/qc-contains-na
  q: Why can `df[df["city"].str.contains("San")]` raise `ValueError` when `city` is an `object`-dtype column with missing values, and how do you make the filter explicit?
  a: An `object`-dtype column with missing values (`None`, `NaN`, or `pd.NA`) produces an `object` mask containing missing entries, which raises `ValueError` during indexing; pass `na=False` (`df[df["city"].str.contains("San", na=False)]`) to treat missing cities as nonmatches explicitly.
  why: Indexing with an `object`-dtype mask containing missing entries (`None`, `NaN`, or `pd.NA`) raises `ValueError`, whereas nullable `string` columns return a nullable `boolean` mask where `<NA>` is treated as `False`; passing `na=False` yields plain `True`/`False` values across both dtypes.
  cite: pandas-text
- id: python-for-data-science/data-ingestion-and-cleaning/vectorized-strings-and-regex-cleaning/qc-regex-false
  q: Why does `prices.str.replace("$", "", regex=True)` fail to strip dollar signs from `"$25"`?
  a: In regex syntax, `$` is an anchor matching the end of the string rather than a literal dollar sign; pass `regex=False` (or escape `r"\$"`).
  why: Using `regex=False` treats every character literally and avoids regex metacharacter surprises on `$`, `.`, `+`, and `(`.
  cite: py-re
- id: python-for-data-science/data-ingestion-and-cleaning/vectorized-strings-and-regex-cleaning/qc-extract-groups
  q: What does `s.str.extract(r"(?P<dept>[A-Z]+)-(?P<id>\d+)")` return?
  a: A two-column DataFrame with columns named `dept` and `id` containing the matched capture groups for each row (and `NaN`/`<NA>` where the pattern does not match).
  why: Named capturing groups inside `.str.extract` automatically label the output columns in one vectorized pass.
  cite: pandas-text
```
