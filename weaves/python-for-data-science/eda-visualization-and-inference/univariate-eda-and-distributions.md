---
id: "55dfe0ea-be81-5204-9730-9c870086e74f"
slug: univariate-eda-and-distributions
title: Univariate EDA and distributions
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: python-for-data-science/eda-visualization-and-inference/univariate-eda-and-distributions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: mpl-usage
    publisher: Matplotlib Development Team
    title: 'Matplotlib User Guide: Quick start guide (Explicit Axes Interface)'
    url: https://matplotlib.org/stable/users/explain/quick_start.html
    accessed: "2026-12-09"
    license: PSF-based
  - id: seaborn-dist
    publisher: Michael Waskom / seaborn Developers
    title: 'seaborn User Guide: Visualizing distributions of data'
    url: https://seaborn.pydata.org/tutorial/distributions.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: adhikari-cit
    publisher: UC Berkeley Data 8 / InferentialThinking.com
    title: 'Computational and Inferential Thinking: Visualization and Distributions'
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

# Univariate EDA and distributions

## In plain words

**Univariate exploratory data analysis (EDA)** examines one column at a time using both summary numbers and distribution plots to inspect center, spread, skew, multimodality, and outliers. Unlike Matplotlib's stateful `pyplot` interface (`plt.plot(...)`), which draws onto an implicit current axes, the object-oriented `fig, ax = plt.subplots()` interface passes an explicit `Axes` object so plotting calls, labels, titles, and Seaborn layers target a specific subplot in a multi-panel figure. Pairing `fig, ax = plt.subplots()` with Seaborn's `histplot`, `kdeplot`, `boxplot`, and `violinplot` displays distributional shape that a single mean and standard deviation compress. [src:mpl-usage] [src:seaborn-dist]

Summary tables (`df.describe()`) report count, mean, standard deviation, and quartiles, yet radically different distributions (symmetric, bimodal, or heavy-tailed) can share the same mean and standard deviation. For **right-skewed** data such as salaries or API latencies, extreme high values pull the **mean** upward above the **median**, so pairing the median with the **interquartile range (IQR = Q3 - Q1)** provides a rank-based summary alongside the mean. [src:adhikari-cit] [src:ucb-data100]

Choose plot types for what they display: **histograms** (`sns.histplot(data, bins=...)`) display exact binned frequencies, **KDE curves** smooth density across bin edges (and can bleed past hard boundaries like `0`), **box plots** mark median, quartiles, and outlier points compactly across groups, and **violin plots** show smoothed density shapes alongside a configurable interior summary such as quartiles or a miniature box plot (though binning or smoothing can still mask narrow peaks). [src:seaborn-dist]

## Picture

```quarry-visual
caption: Illustrative right-skewed latency histogram where 74 of 100 requests fall below 150 ms and 9 fall in the 250 ms-and-up bin. [src:seaborn-dist]
alt: 'Illustrative histogram bar chart titled Example: API latency distribution with synthetic bin counts: 0-50 ms has 18, 50-100 ms has 34, 100-150 ms has 22, 150-200 ms has 11, 200-250 ms has 6, and 250+ ms has 9. [src:seaborn-dist]'
text: Visualizing binned frequencies displays the concentration of low latencies and the upper tail that a single summary average compresses. [src:seaborn-dist]
drawing:
  kind: vega_lite
  params:
    spec:
      title: 'Example: API latency distribution'
      data:
        values:
        - bin: "0-50"
          "n": 18
        - bin: "50-100"
          "n": 34
        - bin: "100-150"
          "n": 22
        - bin: "150-200"
          "n": 11
        - bin: "200-250"
          "n": 6
        - bin: "250+"
          "n": 9
      mark: bar
      encoding:
        x:
          field: bin
          type: nominal
          sort: null
          title: Latency (ms)
        "y":
          field: "n"
          type: quantitative
          title: Requests
  alt: 'Illustrative vertical bar histogram titled Example: API latency distribution with synthetic counts: 0-50 has 18, 50-100 has 34, 100-150 has 22, 150-200 has 11, 200-250 has 6, 250+ has 9. [src:seaborn-dist]'
```

![Illustrative vertical bar histogram titled Example: API latency distribution with synthetic counts: 0-50 has 18, 50-100 has 34, 100-150 has 22, 150-200 has 11, 200-250 has 6, 250+ has 9.](./assets/diagrams/univariate-eda-and-distributions-picture-1.svg)

## Why it works

Two datasets can share identical `mean` and `std` while having completely different shapes: one unimodal bell, another split into two distinct customer segments. [src:ucb-data100] Plotting distributions before modeling displays raw value ranges, spikes, and out-of-range entries (such as negative ages or capped ceiling values) directly on the axes. [src:seaborn-dist]

## The rule

Use `fig, ax = plt.subplots()` for explicit Matplotlib figures, inspect both mean/std and median/IQR for numeric variables, compare multiple histogram bin widths, and pair box plots with histograms or violin plots to inspect distribution shape across values (noting that binning or smoothing can still mask narrow peaks). [src:mpl-usage] [src:seaborn-dist]

## How to do it

1. Compute numeric summaries first with `s.describe()` and compare `s.mean()` against `s.median()` to check for skew. [src:adhikari-cit]
2. Create figures via the explicit object-oriented interface (`fig, ax = plt.subplots()`) and pass `ax=ax` into Seaborn plotting functions. [src:mpl-usage]
3. Inspect shape with `sns.histplot(data=df, x="latency_ms", bins=30, kde=True, ax=ax)` (example bin count) and compare several bin widths and starting edges to check how sensitive apparent peaks are to binning. [src:seaborn-dist]
4. Compare distributions across categories using `sns.boxplot` or `sns.violinplot`, adding axis units and clear titles (`ax.set(title=..., xlabel=..., ylabel=...)`). [src:seaborn-dist]

## Worked example

```quarry-example
- id: python-for-data-science/eda-visualization-and-inference/univariate-eda-and-distributions/skew-summary-and-plot
  title: Contrast mean/std vs median/IQR, bin widths, and paired plots on right-skewed latency data
  code: |-
    import matplotlib
    matplotlib.use("Agg")
    import matplotlib.pyplot as plt
    import numpy as np
    import pandas as pd
    import seaborn as sns

    latencies = pd.Series([42, 55, 61, 68, 72, 79, 85, 92, 410, 620])
    mean_val = round(float(latencies.mean()), 1)
    std_val = round(float(latencies.std()), 1)
    median_val = round(float(latencies.median()), 1)
    q1, q3 = latencies.quantile([0.25, 0.75])
    iqr = round(float(q3 - q1), 1)
    counts_4 = np.histogram(latencies, bins=4)[0].tolist()
    counts_10 = np.histogram(latencies, bins=10)[0].tolist()
    fig, axes = plt.subplots(1, 3, figsize=(11, 3.5))
    sns.histplot(x=latencies, bins=4, ax=axes[0])
    axes[0].set(title="Latency (4 bins)", xlabel="Latency (ms)", ylabel="Count")
    sns.histplot(x=latencies, bins=10, ax=axes[1])
    axes[1].set(title="Latency (10 bins)", xlabel="Latency (ms)", ylabel="Count")
    sns.boxplot(x=latencies, ax=axes[2])
    axes[2].set(title="Latency box plot", xlabel="Latency (ms)")
    plt.close(fig)
    print(f"mean={mean_val} std={std_val} median={median_val} iqr={iqr}")
    print(f"bins4={counts_4} bins10={counts_10} panels={len(axes)}")
  stdin: ""
  output: |
    mean=158.4 std=194.9 median=75.5 iqr=27.5
    bins4=[8, 0, 1, 1] bins10=[8, 0, 0, 0, 0, 0, 1, 0, 0, 1] panels=3
  text: Two high-latency requests (`410` and `620` ms) inflate both the mean (`158.4` ms) and sample standard deviation (`194.9` ms, `ddof=1`), whereas the median (`75.5` ms) and IQR (`27.5` ms, from Q1=`62.75` to Q3=`90.25`) stay anchored on the middle half of observations; comparing `bins=4` (`[8, 0, 1, 1]`) against `bins=10` (`[8, 0, 0, 0, 0, 0, 1, 0, 0, 1]`) shows how changing bin width alters empty intervals, and `fig, axes = plt.subplots(1, 3, ...)` (using Matplotlib's non-interactive `Agg` backend before closing the figure) draws both histograms and `sns.boxplot` onto three explicit `Axes` objects. [src:adhikari-cit] [src:mpl-usage] [src:seaborn-dist]
```

## Trace

```quarry-trace
caption: Match each univariate plot type to its strength and blind spot [src:seaborn-dist]
columns:
- Plot type
- What it reveals
- Key blind spot
rows:
- cells:
  - Histogram (`histplot`)
  - Exact counts per bin, gaps, spikes
  - Shape shifts with overly wide or narrow bins
  text: Compare several bin widths and starting points to see how sensitive apparent peaks are to binning (a peak persisting across two bin counts can still reflect sampling variability). [src:seaborn-dist]
- cells:
  - KDE (`kdeplot`)
  - Smooth density curve for comparing groups
  - Smoothing can extend density past hard boundaries such as 0
  text: Kernel density estimation can place non-zero density beyond hard bounds; pass `clip=(0, None)` when values cannot be negative. [src:seaborn-dist]
- cells:
  - Box plot (`boxplot`)
  - Compact median, IQR, and outlier markers
  - Box, whiskers, and outlier markers summarize the distribution and can hide multiple peaks
  text: Two distinct peaks can share the same five-number summary as a single-peaked spread; overlay a strip plot or inspect a histogram or violin plot alongside the box plot. [src:seaborn-dist]
- cells:
  - Violin plot (`violinplot`)
  - Mirrored density with configurable interior summary (quartiles, miniature box plot, or points)
  - Can over-smooth small samples
  text: Depending on its settings, a violin plot interior can display quartiles, a miniature box plot, or other summaries alongside the mirrored density; show individual points (`stripplot` or `swarmplot`) when the sample size is small so smoothing does not obscure sparse data. [src:seaborn-dist]
```

## The trap

Relying on a box plot alone can hide a bimodal distribution completely: two very different distributions can share the exact same median, quartiles, and whiskers. For example, a uniform distribution on `[20, 80]` and a symmetric bimodal distribution with 5% at `20`, 45% at `35`, 45% at `65`, and 5% at `80` both have `Q1 = 35`, `median = 50`, `Q3 = 65`, and whiskers at `20` and `80`, even though the bimodal distribution has no observations between `35` and `65`. Inspect a histogram or violin plot alongside summary quartiles, and set `clip` on KDE plots so smoothed density tails do not extend into impossible negative counts or prices. [src:seaborn-dist]

## Quick checks

```quarry-quick
- id: python-for-data-science/eda-visualization-and-inference/univariate-eda-and-distributions/qc-mean-vs-median-skew
  q: In a dataset of household incomes, the mean is $94,000 while the median is $62,000. What is a plausible distribution shape that explains this gap?
  a: A right-skewed (positively skewed) distribution with a high-income tail can pull the mean well above the median while leaving the median at the 50th percentile.
  why: The arithmetic mean weights every observation by magnitude, whereas the median depends only on rank order.
  cite: adhikari-cit
- id: python-for-data-science/eda-visualization-and-inference/univariate-eda-and-distributions/qc-boxplot-blindspot
  q: Which distributional features can a histogram or violin plot reveal that a standard box plot does not show?
  a: Multimodality (multiple distinct peaks) and internal gaps between clusters (though binning or smoothing can still obscure narrow peaks).
  why: A box plot reduces a distribution to five order statistics (min/whisker, Q1, median, Q3, max/whisker), discarding interior density shape.
  cite: seaborn-dist
- id: python-for-data-science/eda-visualization-and-inference/univariate-eda-and-distributions/qc-oo-matplotlib
  q: Why do Matplotlib's official docs recommend `fig, ax = plt.subplots()` over stateful `plt.plot(...)` calls in multi-panel notebooks?
  a: Calling methods on an explicit `Axes` object directs plots, titles, labels, and Seaborn layers to that specific subplot without relying on `pyplot`'s implicit current axes.
  why: The stateful `pyplot` API mutates an implicit current figure/axes, which can attach elements to the wrong subplot when building multi-panel figures or reusable plotting functions.
  cite: mpl-usage
```
