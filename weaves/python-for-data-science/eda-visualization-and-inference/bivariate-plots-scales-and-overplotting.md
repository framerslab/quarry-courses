---
id: "65535ccd-c352-5dbe-816b-d806c9dbdb83"
slug: bivariate-plots-scales-and-overplotting
title: Bivariate plots, log scales, jitter
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: python-for-data-science/eda-visualization-and-inference/bivariate-plots-scales-and-overplotting
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: seaborn-rel
    publisher: Michael Waskom / seaborn Developers
    title: 'seaborn User Guide: Visualizing statistical relationships'
    url: https://seaborn.pydata.org/tutorial/relational.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: mpl-scales
    publisher: Matplotlib Development Team
    title: 'Matplotlib Reference: Scales (linear, log, symlog)'
    url: https://matplotlib.org/stable/gallery/scales/scales.html
    accessed: "2026-12-09"
    license: PSF-based
  - id: adhikari-cit
    publisher: UC Berkeley Data 8 / InferentialThinking.com
    title: 'Computational and Inferential Thinking: Correlation and Scatter Plots'
    url: https://inferentialthinking.com/
    accessed: "2026-12-09"
    license: CC BY-NC 4.0
  - id: ucb-data100
    publisher: University of California, Berkeley
    title: 'UC Berkeley Data 100: Principles and Techniques of Data Science'
    url: https://ds100.org/
    accessed: "2026-12-09"
    license: CC BY-NC-SA 4.0
---

# Bivariate plots, log scales, jitter

## In plain words

**Bivariate EDA** visualizes relationships between two variables to inspect linear trends, curvature, clusters, heteroscedasticity, and outliers that summary correlation alone misses. Using scatter plots, **logarithmic scales**, **alpha transparency**, **jitter**, **hexbin/2D density plots**, and **small-multiple facets** displays density, scale spans, and subgroup differences across orders of magnitude or large row counts. [src:seaborn-rel] [src:ucb-data100]

Pearson's correlation `r` measures only **linear** association: as Anscombe's quartet demonstrates, a curved parabola, a tight line with one extreme outlier, and a linear cloud can all produce `r = 0.82`. Always inspect a scatter plot (`sns.scatterplot` or `sns.regplot`) and examine residuals before summarizing a relationship with a single slope or correlation coefficient. [src:ucb-data100] [src:adhikari-cit]

When data spans multiple orders of magnitude, such as city populations or file sizes, switching an axis to a **log scale** (`ax.set_xscale("log")`, `ax.set_yscale("log")`, or plotting `np.log10(...)`) turns multiplicative ratios into equal visual distances: log-scaling one axis (semi-log) straightens an exponential curve (`y = a * b^x`), whereas straightening a power-law curve such as the cubic example (`y = a * x^3`) requires log-scaling both axes (a log-log plot). When thousands of points stack into a solid blob (**overplotting**), lower marker opacity (`alpha=0.2`), add small random **jitter** to discrete integers, switch to `ax.hexbin` / `sns.histplot(x=..., y=...)` 2D histograms, or split subgroups across **small multiples** (`sns.relplot(..., col="group")`). [src:seaborn-rel] [src:mpl-scales]

## Picture

```quarry-visual
caption: Illustrative scatter plot layered with its ordinary least-squares straight line from (1, 53.75) to (8, 93.75). [src:seaborn-rel]
alt: 'Illustrative scatter plot with overlaid ordinary least-squares straight line titled Example: study hours vs exam score across hours 1 to 8, showing 8 synthetic points near a line from (1, 53.75) to (8, 93.75). [src:seaborn-rel]'
text: Plotting individual points beside an ordinary least-squares straight line places the raw observations directly against a linear fit across x. [src:seaborn-rel]
drawing:
  kind: vega_lite
  params:
    spec:
      title: 'Example: study hours vs exam score'
      data:
        values:
        - hrs: 1
          score: 52
        - hrs: 2
          score: 61
        - hrs: 3
          score: 64
        - hrs: 4
          score: 73
        - hrs: 5
          score: 76
        - hrs: 6
          score: 84
        - hrs: 7
          score: 87
        - hrs: 8
          score: 93
      layer:
      - mark: point
        encoding:
          x:
            field: hrs
            type: quantitative
            title: Study hours
          "y":
            field: score
            type: quantitative
            title: Exam score
      - mark: line
        data:
          values:
          - hrs: 1
            score: 53.75
          - hrs: 8
            score: 93.75
        encoding:
          x:
            field: hrs
            type: quantitative
          "y":
            field: score
            type: quantitative
  alt: 'Illustrative layered scatter and line chart titled Example: study hours vs exam score: 8 synthetic points climb from (1, 52) to (8, 93) plotted alongside their ordinary least-squares straight line from (1, 53.75) to (8, 93.75). [src:seaborn-rel]'
```

![Illustrative layered scatter and line chart titled Example: study hours vs exam score: 8 synthetic points climb from (1, 52) to (8, 93) plotted alongside their ordinary least-squares straight line from (1, 53.75) to (8, 93.75).](./assets/diagrams/bivariate-plots-scales-and-overplotting-picture-1.svg)

## Why it works

Reporting Pearson `r` without plotting can miss strong nonlinear curves (`r` near `0` on a symmetric U-shape) or mistake one extreme leverage point for a strong linear trend. [src:adhikari-cit] Adjusting scatter plots with transparency, 2D hexbinning, or facets encodes local point counts through opacity, bin shading, or separate category panels instead of solid opaque overlap. [src:seaborn-rel]

## The rule

Always plot two-variable data before interpreting Pearson `r`, use log scales for positive quantities spanning orders of magnitude, and address overplotting with `alpha`, jitter (for discrete values), 2D hexbin/heatmaps, or faceted small multiples. [src:seaborn-rel] [src:mpl-scales]

## How to do it

1. Start with `sns.scatterplot(data=df, x=..., y=..., hue=..., alpha=0.4)` and check both linear Pearson `df.corr(method="pearson")` and rank-based Spearman `df.corr(method="spearman")`. [src:seaborn-rel]
2. Apply `ax.set_xscale("log")` or `ax.set_yscale("log")` when strictly positive data spans multiple orders of magnitude (keeping zeros excluded or handled explicitly). [src:mpl-scales]
3. Add small horizontal jitter (`sns.stripplot(..., jitter=True)`) when plotting discrete integers so identical points separate visually. [src:seaborn-rel]
4. Switch to 2D density binning such as `ax.hexbin(x, y, gridsize=30)` or `sns.histplot(data=df, x=..., y=..., bins=30)` (example bin settings) when large row counts overplot. [src:seaborn-rel]
5. Split crowded multi-category plots into aligned small multiples using `sns.relplot(..., col="region", col_wrap=3)` with shared axes. [src:seaborn-rel]

## Worked example

```quarry-example
- id: python-for-data-science/eda-visualization-and-inference/bivariate-plots-scales-and-overplotting/pearson-vs-spearman-curve
  title: Compare linear Pearson r against monotonic Spearman rank correlation
  code: |-
    import numpy as np
    import pandas as pd

    x = np.array([1, 2, 3, 4, 5, 6], dtype=np.float64)
    y_curve = x ** 3
    df = pd.DataFrame({"x": x, "y": y_curve, "log_x": np.log10(x), "log_y": np.log10(y_curve)})
    # Pair with a scatter plot in notebooks: sns.scatterplot(data=df, x="x", y="y")
    pearson_raw = round(float(df["x"].corr(df["y"], method="pearson")), 3)
    spearman_raw = round(float(df["x"].corr(df["y"], method="spearman")), 3)
    pearson_log = round(float(df["log_x"].corr(df["log_y"], method="pearson")), 3)
    print(f"pearson_raw={pearson_raw} spearman_raw={spearman_raw} pearson_loglog={pearson_log}")
  stdin: ""
  output: |
    pearson_raw=0.938 spearman_raw=1.0 pearson_loglog=1.0
  text: For exact cubic growth `y = x^3` over `x = 1..6`, raw Pearson correlation is `0.938` because the relationship curves upward, whereas rank-based Spearman correlation reaches `1.0` because `y` is strictly increasing in `x` and log-log Pearson correlation reaches `1.0` because `log10(y) = 3 * log10(x)` is linear (pair these numbers with a scatter plot as shown in the comment). [src:mpl-scales] [src:ucb-data100]
```

## Trace

```quarry-trace
caption: Choose the right bivariate fix for each visual problem [src:seaborn-rel] [src:mpl-scales]
columns:
- Visual problem
- Symptom on raw scatter
- Recommended fix
rows:
- cells:
  - Heavy overplotting (50k rows)
  - Solid dark blob hides density peak
  - Low `alpha`, `ax.hexbin`, or 2D `histplot`
  text: "2D binning maps point density directly to color intensity. [src:seaborn-rel]"
- cells:
  - Discrete integer coordinates
  - Dozens of points stack on exact grid ticks
  - Small random `jitter` + transparency
  text: Keep jitter small so discrete categories separate without distorting quantitative values. [src:seaborn-rel]
- cells:
  - Multi-decade range (`1` to `10^6`)
  - Most points bunch near the axis origin
  - Log scale (`ax.set_xscale("log")`)
  text: Only valid for strictly positive values (`x > 0`). [src:mpl-scales]
- cells:
  - "6+ overlapping color groups"
  - Tangled rainbow spaghetti
  - Faceted small multiples (`col="group"`)
  text: Shared axis limits across facets keep visual comparison on a common scale. [src:seaborn-rel]
```

## The trap

On Matplotlib's default log scale (`nonpositive='clip'`), zeros and negative values are clipped to a tiny positive input value before taking the logarithm (as a tiny positive input like `0.001` maps to a negative log coordinate `log10(0.001) = -3`), producing a far-below-range negative log coordinate outside the visible axis range rather than plotting at true zero; zero markers fall outside the visible plot and line segments connected to them can extend toward the plot edge. Check `(s <= 0).sum()` before calling `set_xscale("log")` (use `symlog` or document filtered zeros explicitly). Also distinguish correlation from causation: two variables can move together due to a shared confounder. [src:mpl-scales] [src:adhikari-cit]

## Quick checks

```quarry-quick
- id: python-for-data-science/eda-visualization-and-inference/bivariate-plots-scales-and-overplotting/qc-log-zeros
  q: A revenue column contains 500 positive rows and 40 rows with value `0`. What happens when you plot it on a default Matplotlib log axis (`ax.set_yscale("log")`)?
  a: Because `log(0)` is undefined, Matplotlib's default log scale clips the 40 zeros to a far-below-range transformed coordinate so zero markers fall outside the visible plot (and connected line segments can extend to the plot boundary).
  why: The rows remain in the data array, so audit `(s <= 0).sum()` first and disclose zero counts or use `symlog` / `log1p` transforms when zeros matter.
  cite: mpl-scales
- id: python-for-data-science/eda-visualization-and-inference/bivariate-plots-scales-and-overplotting/qc-pearson-nonlinear
  q: Suppose `x` spans symmetric points from `-8` to `+8` and `y = |x|`, yielding Pearson's `r = 0`. Why would concluding that `x` and `y` are unrelated be wrong?
  a: Pearson's `r` captures straight-line association only; the V-shaped curve `y = |x|` is completely deterministic yet symmetric around zero, so the negative and positive slopes cancel out to `r = 0`.
  why: Plotting the raw pairs on a scatter chart reveals strong nonlinear structure that linear correlation hides.
  cite: adhikari-cit
- id: python-for-data-science/eda-visualization-and-inference/bivariate-plots-scales-and-overplotting/qc-overplot-50k
  q: You plot 50,000 `(latitude, longitude)` delivery stops as opaque dots and see one solid blob. Name two plotting adjustments for overplotting taught in this lesson.
  a: Lower point opacity (`alpha=0.05` with small markers) and switch to 2D density binning (`ax.hexbin` or 2D `sns.histplot`).
  why: Transparency (`alpha`) accumulates opacity where markers overlap, and 2D binning aggregates overlapping points into shaded cells instead of painting all dense areas identically opaque.
  cite: seaborn-rel
```
