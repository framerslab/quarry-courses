---
id: "7fdba656-6242-5767-9cdb-db854cc0c640"
slug: overview
title: Reproducible workflows, NumPy, and pandas
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: python-for-data-science/reproducible-arrays-and-tables
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - data-lifecycle-and-reproducibility
  - numpy-ndarrays-dtypes-and-views
  - vectorization-broadcasting-and-linalg
  - pandas-series-dataframes-and-indexing
---

# Reproducible workflows, NumPy, and pandas

## The story

Structure Python data projects with isolated environments and modular scripts, store numeric datasets in fixed-width NumPy arrays, write element-wise and linear-algebra operations with ufuncs and broadcasting, and select tabular records with pandas Series and DataFrames.

## Vocabulary

```quarry-vocab
- id: python-for-data-science/reproducible-arrays-and-tables/term/reproducibility
  term: reproducibility
  plain: The property that another person can rerun your code on the same raw input in a pinned environment and obtain identical tables, figures, and metrics.
- id: python-for-data-science/reproducible-arrays-and-tables/term/ndarray
  term: ndarray
  plain: NumPy's homogeneous N-dimensional array that stores elements of a single fixed-width dtype in a contiguous block of memory.
- id: python-for-data-science/reproducible-arrays-and-tables/term/broadcasting
  term: broadcasting
  plain: NumPy's rule set for matching arrays of different shapes during element-wise arithmetic by aligning trailing axes of equal length or length 1.
- id: python-for-data-science/reproducible-arrays-and-tables/term/vectorization
  term: vectorization
  plain: Expressing array or column operations as bulk calls executed in compiled C loops rather than explicit Python for loops over individual elements.
- id: python-for-data-science/reproducible-arrays-and-tables/term/dataframe
  term: DataFrame
  plain: A two-dimensional labeled pandas table whose columns are aligned Series objects that can hold different data types.
- id: python-for-data-science/reproducible-arrays-and-tables/term/view-vs-copy
  term: view vs copy
  plain: A view shares the underlying memory buffer of the original array so writes mutate both, whereas a copy allocates independent memory.
```
