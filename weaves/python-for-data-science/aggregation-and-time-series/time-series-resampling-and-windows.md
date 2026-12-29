---
id: "9656ad13-31f9-5e10-a116-e57b8a563ce3"
slug: time-series-resampling-and-windows
title: Time series, resampling, and rolling
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: python-for-data-science/aggregation-and-time-series/time-series-resampling-and-windows
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pandas-ts
    publisher: NumFOCUS / pandas Development Team
    title: 'pandas User Guide: Time series / date functionality'
    url: https://pandas.pydata.org/docs/user_guide/timeseries.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: pandas-window
    publisher: NumFOCUS / pandas Development Team
    title: 'pandas User Guide: Windowing operations'
    url: https://pandas.pydata.org/docs/user_guide/window.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
---

# Time series, resampling, and rolling

## In plain words

**Time-series analysis** in pandas parses timestamps into native `datetime64` types, handles time zones explicitly (`tz_localize` and `tz_convert`), and indexes observations on a sorted `DatetimeIndex`. Once indexed by time, partial-string slicing, calendar **resampling** (`resample`), **rolling/expanding windows**, and **lag shifts** (`shift`, `diff`, `pct_change`) express calendar grouping, moving windows, and lagged alignment directly on the index. [src:pandas-ts] [src:pandas-window]

Parse strings with `pd.to_datetime(s, format=..., utc=True)` so mixed ISO offsets convert to UTC `datetime64` rather than `object` arrays; attach a zone to naive local timestamps with `.dt.tz_localize("America/New_York")` and convert already timezone-aware timestamps with `.dt.tz_convert("UTC")`. Setting an ascending sorted timestamp column as the index supports calendar string slices like `ts.loc["2026-11"]` and vectorized date parts via `.dt.day_name()` or `.dt.month`. [src:pandas-ts]

**Resampling** groups timestamps into fixed calendar buckets, such as `ts.resample("W").sum()` for weekly totals or `ts.resample("ME").mean()` for month-end averages, using pandas's updated frequency aliases (`ME`, `QE`, `YE`, `h`, `min`). **Rolling windows** (`ts.rolling(7, min_periods=1).mean()`) apply a reduction like `.mean()` over each trailing window of up to 7 rows ending at the current row, `expanding().mean()` tracks cumulative averages from the start, and `ts.shift(1)` aligns the preceding row's value (yesterday's value on consecutive daily rows) beside the current row without looking at later timestamps. [src:pandas-ts] [src:pandas-window]

## Picture

```quarry-visual
caption: 'Illustrative 7-day example: a 3-day rolling mean averages each day with the two preceding days. [src:pandas-window]'
alt: 'Illustrative two-series line chart titled Example: daily readings vs 3-day mean across synthetic days 1 to 7: Daily varies between 14 and 34 while 3d mean moves from 18 on day 3 to 29.33 on day 7. [src:pandas-window]'
text: Trailing rolling windows compute each point from the current observation and earlier observations only. [src:pandas-window]
drawing:
  kind: vega_lite
  params:
    spec:
      title: 'Example: daily readings vs 3-day mean'
      data:
        values:
        - day: 1
          val: 14
          series: Daily
        - day: 2
          val: 22
          series: Daily
        - day: 3
          val: 18
          series: Daily
        - day: 4
          val: 30
          series: Daily
        - day: 5
          val: 26
          series: Daily
        - day: 6
          val: 34
          series: Daily
        - day: 7
          val: 28
          series: Daily
        - day: 3
          val: 18
          series: "3d mean"
        - day: 4
          val: 23.33
          series: "3d mean"
        - day: 5
          val: 24.67
          series: "3d mean"
        - day: 6
          val: 30
          series: "3d mean"
        - day: 7
          val: 29.33
          series: "3d mean"
      mark: line
      encoding:
        x:
          field: day
          type: quantitative
          title: Day
        "y":
          field: val
          type: quantitative
          title: Orders
        color:
          field: series
          type: nominal
  alt: 'Illustrative two-line chart titled Example: daily readings vs 3-day mean over synthetic Days 1 to 7: Daily is 14, 22, 18, 30, 26, 34, 28; 3d mean is 18, 23.33, 24.67, 30, 29.33 from Day 3 to Day 7. [src:pandas-window]'
```

![Illustrative two-line chart titled Example: daily readings vs 3-day mean over synthetic Days 1 to 7: Daily is 14, 22, 18, 30, 26, 34, 28; 3d mean is 18, 23.33, 24.67, 30, 29.33 from Day 3 to Day 7.](./assets/diagrams/time-series-resampling-and-windows-picture-1.svg)

## Why it works

Time-indexed series frequently contain missing days, daylight-saving transitions, and high day-to-day noise. [src:pandas-ts] Time-based windows (`rolling("7D")`) span a fixed calendar duration rather than a fixed row count across timestamp gaps, and sorting timestamps in ascending order places earlier rows before later ones so trailing windows and `shift(1)` read only earlier timestamps. [src:pandas-window]

## The rule

Parse timestamps to `datetime64` (preferring UTC internally), sort the `DatetimeIndex` in ascending order before slicing or applying trailing `rolling` windows or `shift(1)` (descending order causes them to read later timestamps), and use `tz_localize` on naive stamps and `tz_convert` on aware stamps. [src:pandas-ts] [src:pandas-window]

## How to do it

1. Parse offset-bearing dates with `pd.to_datetime(df["ts"], utc=True)` (or parse naive local timestamps without `utc=True` and attach their local zone via `tz_localize(...)`), then set `ts` as the index and sort ascending with `df.sort_index()`. [src:pandas-ts]
2. Convert timezone-aware timestamps between zones with `tz_convert("America/New_York")` or `tz_convert("UTC")`. [src:pandas-ts]
3. Downsample to regular calendar periods with `ts.resample("W").sum()` or `ts.resample("ME").mean()`. [src:pandas-ts]
4. Compute trailing rolling averages with `ts.rolling(3).mean()` (3 rows) or `ts.rolling("7D").mean()` (7 calendar days) and cumulative averages with `ts.expanding().mean()`. [src:pandas-window]
5. Compute lag features and step changes with `ts.shift(1)` (prior row), `ts.diff()`, and `ts.pct_change()`. [src:pandas-ts]

## Worked example

```quarry-example
- id: python-for-data-science/aggregation-and-time-series/time-series-resampling-and-windows/resample-rolling-shift
  title: Compute 3-day rolling average, 1-day lag, and weekly total on a DatetimeIndex [src:pandas-window]
  code: |-
    import pandas as pd

    idx = pd.date_range("2026-11-02", periods=7, freq="D", tz="UTC")
    df = pd.DataFrame({"orders": [14, 22, 18, 30, 26, 34, 28]}, index=idx)
    df["roll3"] = df["orders"].rolling(3).mean().round(2)
    df["prev_day"] = df["orders"].shift(1)
    df["daily_diff"] = df["orders"].diff()
    weekly_total = int(df["orders"].resample("W").sum().iloc[0])
    print("day4_roll3:", df.iloc[3]["roll3"], "day4_diff:", int(df.iloc[3]["daily_diff"]))
    print("weekly_total:", weekly_total)
  stdin: ""
  output: |
    day4_roll3: 23.33 day4_diff: 12
    weekly_total: 172
  text: On day 4 (`2026-11-05`), `rolling(3).mean()` averages days 2, 3, and 4 (`(22 + 18 + 30) / 3 = 70/3`, rounded to `23.33`), `diff()` subtracts day 3 (`30 - 18 = 12`), and `resample("W").sum()` totals all 7 UTC days (`172`). [src:pandas-ts] [src:pandas-window]
```

## Trace

```quarry-trace
caption: Trace Day 1 through Day 4 of the worked example above for rolling(3).mean() and shift(1) [src:pandas-window]
columns:
- Day
- '`orders`'
- '`rolling(3).mean()`'
- '`shift(1)`'
rows:
- cells:
  - Day 1
  - '`14`'
  - '`NaN`'
  - '`NaN`'
  text: Fewer than 3 observations exist for `rolling(3).mean()`, and no prior row exists for `shift(1)`. [src:pandas-window]
- cells:
  - Day 2
  - '`22`'
  - '`NaN`'
  - '`14`'
  text: '`shift(1)` brings Day 1''s value (`14`) down to Day 2''s row, while `rolling(3).mean()` stays `NaN` with only 2 observations. [src:pandas-window]'
- cells:
  - Day 3
  - '`18`'
  - '`18.00`'
  - '`22`'
  text: First full 3-day trailing window averages `(14 + 22 + 18) / 3 = 18`. [src:pandas-window]
- cells:
  - Day 4
  - '`30`'
  - '`23.33`'
  - '`18`'
  text: Window slides forward one step to `(22 + 18 + 30) / 3 = 70/3` (`23.33` to two decimal places). [src:pandas-window]
```

## The trap

Two common time-series bugs corrupt forecasts silently: first, passing `center=True` to `rolling(7, center=True)` or using negative `shift(-1)` pulls future observations into today's feature (temporal look-ahead leakage); second, calling `rolling(7)` on an irregular series with missing weekends averages 7 rows spanning 9+ calendar days instead of 7 days. Use `rolling("7D")` on an ascending sorted `DatetimeIndex` for calendar-length windows and keep `center=False` for predictive features. [src:pandas-window] [src:pandas-ts]

## Quick checks

```quarry-quick
- id: python-for-data-science/aggregation-and-time-series/time-series-resampling-and-windows/qc-localize-vs-convert
  q: When should you call `.tz_localize("UTC")` versus `.tz_convert("America/New_York")` on a pandas `DatetimeIndex`?
  a: Use `tz_localize` on a timezone-naive index to assign its timezone without shifting clock values; use `tz_convert` on an already timezone-aware index to express the same instants in another timezone.
  why: Calling `tz_convert` on naive timestamps raises `TypeError`, and calling `tz_localize` on aware timestamps also raises `TypeError`.
  cite: pandas-ts
- id: python-for-data-science/aggregation-and-time-series/time-series-resampling-and-windows/qc-rolling-int-vs-offset
  q: A stock price table includes weekdays only (skipping Saturdays and Sundays). How does `s.rolling(7).mean()` differ from `s.rolling("7D").mean()`?
  a: '`rolling(7)` averages 7 trading rows (about 9 calendar days), whereas `rolling("7D")` averages only the observations that fall inside the trailing 7 calendar days (typically 5 trading rows).'
  why: An integer window counts rows regardless of timestamp gaps, while a time-offset string windows by actual elapsed time on the `DatetimeIndex`.
  cite: pandas-window
- id: python-for-data-science/aggregation-and-time-series/time-series-resampling-and-windows/qc-shift-direction
  q: On a consecutive daily sales table sorted oldest to newest (one row per calendar day), should you call `df["sales"].shift(1)` or `df["sales"].shift(-1)` to place yesterday's sales on today's row?
  a: '`df["sales"].shift(1)` (a positive shift moves the preceding row''s value downward onto the current row).'
  why: A negative shift `shift(-1)` pulls the next row's sales upward onto the current row, leaking future target information.
  cite: pandas-ts
```
