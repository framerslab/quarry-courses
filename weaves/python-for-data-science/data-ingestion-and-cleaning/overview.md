---
id: "9d9af0e4-1fd3-586e-8105-5c6aeb912575"
slug: overview
title: Data ingestion, cleaning, and reshaping
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: python-for-data-science/data-ingestion-and-cleaning
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - loading-csv-json-parquet-and-sql
  - missing-values-dtypes-and-deduplication
  - vectorized-strings-and-regex-cleaning
  - tidy-data-joins-and-reshaping
---

# Data ingestion, cleaning, and reshaping

## The story

Ingest datasets from CSV, JSON, Parquet, web APIs, and SQL databases into typed DataFrames, diagnose missing values and duplicate keys, clean messy strings with vectorized regular expressions, and reshape multi-table records into tidy long and wide forms.

## Vocabulary

```quarry-vocab
- id: python-for-data-science/data-ingestion-and-cleaning/term/parquet
  term: Parquet
  plain: A compressed columnar binary file format that preserves exact column data types and lets readers scan only the columns a query needs.
- id: python-for-data-science/data-ingestion-and-cleaning/term/nullable-dtype
  term: nullable dtype
  plain: A pandas extension data type such as Int64, string, or boolean that supports native pd.NA missing values without silently converting integers to floats.
- id: python-for-data-science/data-ingestion-and-cleaning/term/categorical
  term: categorical dtype
  plain: A compact dictionary-encoded column type storing repeated text labels as small integer codes referencing a fixed category list.
- id: python-for-data-science/data-ingestion-and-cleaning/term/tidy-data
  term: tidy data
  plain: A tabular layout where every variable occupies one column, every observation occupies one row, and each cell holds a single value.
- id: python-for-data-science/data-ingestion-and-cleaning/term/join-cardinality
  term: join cardinality
  plain: The multiplicity of matching keys between left and right tables (one_to_one, many_to_one, one_to_many, or many_to_many) checked during a merge.
```
