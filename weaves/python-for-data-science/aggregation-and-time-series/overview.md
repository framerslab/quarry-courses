---
id: "67275011-b1c8-56fe-8a4b-5e4f0ad4ec70"
slug: overview
title: Aggregation, pivots, and time series
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: python-for-data-science/aggregation-and-time-series
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - groupby-split-apply-combine
  - pivot-tables-and-crosstabs
  - time-series-resampling-and-windows
---

# Aggregation, pivots, and time series

## The story

Summarize grouped records with pandas split-apply-combine pipelines, build two-way pivot tables and cross-tabulations, and parse timezone-aware timestamps to resample frequencies, compute rolling averages, and align lagged series.

## Vocabulary

```quarry-vocab
- id: python-for-data-science/aggregation-and-time-series/term/split-apply-combine
  term: split-apply-combine
  plain: The three-stage grouping pattern that partitions rows by key values, computes a summary or transformation per group, and merges results into one output.
- id: python-for-data-science/aggregation-and-time-series/term/named-aggregation
  term: named aggregation
  plain: The pandas .agg(out_col=(in_col, func)) syntax that produces single-level output column names directly from groupby.
- id: python-for-data-science/aggregation-and-time-series/term/transform
  term: groupby transform
  plain: A grouped operation that broadcasts each group's statistic back onto every original row, preserving the input DataFrame's exact index and length.
- id: python-for-data-science/aggregation-and-time-series/term/resampling
  term: resampling
  plain: Converting a time-indexed series from one calendar frequency to another, such as downsampling daily readings to weekly totals or monthly means.
- id: python-for-data-science/aggregation-and-time-series/term/rolling-window
  term: rolling window
  plain: A sliding fixed-length window over ordered timestamps that computes moving statistics such as a 7-day average without looking into the future.
```
