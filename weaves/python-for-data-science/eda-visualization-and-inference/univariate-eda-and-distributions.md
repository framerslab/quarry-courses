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
    title: 'Matplotlib User Guide: Matplotlib Application Interfaces (APIs)'
    url: https://matplotlib.org/stable/users/explain/figure/api_interfaces.html
    accessed: "2026-12-24"
    license: PSF-based
  - id: seaborn-dist
    publisher: Michael Waskom / seaborn Developers
    title: 'seaborn User Guide: Visualizing distributions of data'
    url: https://seaborn.pydata.org/tutorial/distributions.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: adhikari-cit
    publisher: UC Berkeley Data 8 / InferentialThinking.com
    title: 'Computational and Inferential Thinking: Properties of the Mean'
    url: https://inferentialthinking.com/chapters/14/1/properties-of-the-mean/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: ucb-data100
    publisher: University of California, Berkeley
    title: 'Data 100: Principles and Techniques of Data Science, course notes: Visualization I'
    url: https://ds100.org/course-notes/visualization-1/
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: pandas-describe
    publisher: pandas Development Team
    title: 'pandas API reference: pandas.DataFrame.describe'
    url: https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.describe.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: plos-bar-graphs
    publisher: PLOS Biology
    title: 'Beyond Bar and Line Graphs: Time for a New Data Presentation Paradigm'
    url: https://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.1002128
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: same-stats
    publisher: Justin Matejka and George Fitzmaurice, Autodesk Research
    title: 'Same Stats, Different Graphs: Generating Datasets with Varied Appearance and Identical Statistics through Simulated Annealing'
    url: https://damassets.autodesk.net/content/dam/autodesk/www/autodesk-reasearch/Publications/pdf/same-stats-different-graphs.pdf
    accessed: "2026-12-24"
    license: All rights reserved
  - id: nist-scale
    publisher: NIST/SEMATECH
    title: 'e-Handbook of Statistical Methods: 1.3.5.6. Measures of Scale'
    url: https://www.itl.nist.gov/div898/handbook/eda/section3/eda356.htm
    accessed: "2026-12-24"
    license: Public information (NIST)
  - id: seaborn-categorical
    publisher: Michael Waskom / seaborn Developers
    title: 'seaborn User Guide: Visualizing categorical data'
    url: https://seaborn.pydata.org/tutorial/categorical.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: seaborn-violinplot
    publisher: Michael Waskom / seaborn Developers
    title: 'seaborn API reference: seaborn.violinplot'
    url: https://seaborn.pydata.org/generated/seaborn.violinplot.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: seaborn-kdeplot
    publisher: Michael Waskom / seaborn Developers
    title: 'seaborn API reference: seaborn.kdeplot'
    url: https://seaborn.pydata.org/generated/seaborn.kdeplot.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: sklearn-density
    publisher: scikit-learn developers
    title: 'scikit-learn User Guide: 2.8. Density Estimation'
    url: https://scikit-learn.org/stable/modules/density.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: wilke-violins
    publisher: Claus O. Wilke
    title: 'Fundamentals of Data Visualization: 9 Visualizing many distributions at once'
    url: https://clauswilke.com/dataviz/boxplots-violins.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: r4ds-eda
    publisher: Hadley Wickham, Mine Çetinkaya-Rundel and Garrett Grolemund
    title: 'R for Data Science (2e): 10 Exploratory data analysis'
    url: https://r4ds.hadley.nz/EDA.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 3.0
  - id: inria-housing
    publisher: scikit-learn developers (Inria)
    title: 'Scikit-learn course: The California housing dataset'
    url: https://inria.github.io/scikit-learn-mooc/python_scripts/datasets_california_housing.html
    accessed: "2026-12-24"
    license: CC BY
  - id: learningds-context
    publisher: Sam Lau, Joey Gonzalez and Deb Nolan
    title: 'Learning Data Science: 11.5. Adding Context'
    url: https://learningds.org/ch/11/viz_context.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: google-sre
    publisher: Google
    title: 'Site Reliability Engineering: Service Level Objectives'
    url: https://sre.google/sre-book/service-level-objectives/
    accessed: "2026-12-23"
    license: CC BY-NC-ND 4.0
  - id: mpl-backends
    publisher: Matplotlib Development Team
    title: 'Matplotlib User Guide: Backends'
    url: https://matplotlib.org/stable/users/explain/figure/backends.html
    accessed: "2026-12-24"
    license: PSF-based
---

# Univariate EDA and distributions

## In plain words

**Univariate exploratory data analysis (EDA)** examines one column at a time using both summary numbers and distribution plots to inspect center, spread, skew, multimodality, and outliers. [src:seaborn-dist] [src:pandas-describe] Unlike Matplotlib's stateful `pyplot` interface (`plt.plot(...)`), which draws onto an implicit current axes, the object-oriented `fig, ax = plt.subplots()` interface passes an explicit `Axes` object so plotting calls, labels, titles, and Seaborn layers target a specific subplot in a multi-panel figure. [src:mpl-usage] [src:seaborn-kdeplot] Pairing `fig, ax = plt.subplots()` with Seaborn's `histplot`, `kdeplot`, `boxplot`, and `violinplot` displays distributional shape that a single mean and standard deviation compress. [src:seaborn-dist] [src:seaborn-categorical] [src:plos-bar-graphs]

For numeric columns, summary tables (`df.describe()`) report count, mean, standard deviation, and quartiles, yet datasets that look nothing alike can share the same mean and standard deviation to two decimal places. [src:pandas-describe] [src:same-stats] A symmetric sample, a two-peaked one, and one driven by an outlier can also sit behind nearly the same bar and error bar. [src:plos-bar-graphs] In **right-skewed** data such as salaries or API latencies, a long tail of high values usually pulls the **mean** above the **median**, so pairing the median with the **interquartile range (IQR = Q3 - Q1)** provides a rank-based summary alongside the mean. [src:adhikari-cit] [src:ucb-data100] [src:google-sre]

Choose plot types for what they display: **histograms** (`sns.histplot(data, bins=...)`) display exact binned frequencies, **KDE curves** smooth density across bin edges (and can bleed past hard boundaries like `0`), **box plots** mark median, quartiles, and outlier points compactly across groups, and **violin plots** show smoothed density shapes alongside a configurable interior summary such as quartiles or a miniature box plot (though binning or smoothing can still mask narrow peaks). [src:seaborn-dist] [src:seaborn-categorical] [src:seaborn-violinplot]

## Picture

```quarry-visual
caption: Illustrative right-skewed latency histogram where 74 of 100 requests fall below 150 ms and 9 fall in the 250 ms-and-up bin.
alt: 'Illustrative histogram bar chart titled Example: API latency distribution with synthetic bin counts: 0-50 ms has 18, 50-100 ms has 34, 100-150 ms has 22, 150-200 ms has 11, 200-250 ms has 6, and 250+ ms has 9.'
text: Visualizing binned frequencies displays the concentration of low latencies and the upper tail that a single summary average compresses.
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
  alt: 'Illustrative vertical bar histogram titled Example: API latency distribution with synthetic counts: 0-50 has 18, 50-100 has 34, 100-150 has 22, 150-200 has 11, 200-250 has 6, 250+ has 9.'
```

![Illustrative vertical bar histogram titled Example: API latency distribution with synthetic counts: 0-50 has 18, 50-100 has 34, 100-150 has 22, 150-200 has 11, 200-250 has 6, 250+ has 9.](./assets/diagrams/univariate-eda-and-distributions-picture-1.svg)

## Why it works

Plotting distributions before modeling helps you notice the most common values, gaps, and values piled up at a ceiling. A plot can hide a single odd entry inside a bin, so also check the exact minimum and maximum for values that cannot be right, such as a measured width of `0`. [src:seaborn-dist] [src:r4ds-eda] [src:inria-housing]

## The rule

Use `fig, ax = plt.subplots()` for explicit Matplotlib figures. [src:mpl-usage] Inspect mean and standard deviation together with median and IQR for numeric variables. [src:ucb-data100] Compare several histogram bin widths, and pair a box plot with a histogram or violin plot to see the shape. [src:seaborn-dist]

## How to do it

1. Compute numeric summaries first with `s.describe()` and compare `s.mean()` against `s.median()` for a first sign of skew. [src:pandas-describe] [src:adhikari-cit]
2. Create figures via the explicit object-oriented interface (`fig, ax = plt.subplots()`) and pass `ax=ax` into Seaborn plotting functions. [src:mpl-usage] [src:seaborn-kdeplot]
3. Inspect shape with `sns.histplot(data=df, x="latency_ms", bins=30, kde=True, ax=ax)` (example bin count) and compare several bin widths and starting edges to check how sensitive apparent peaks are to binning. [src:seaborn-dist] [src:sklearn-density]
4. Compare distributions across categories using `sns.boxplot` or `sns.violinplot`, adding axis units and clear titles (`ax.set(title=..., xlabel=..., ylabel=...)`). [src:seaborn-categorical] [src:learningds-context]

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
    fig.savefig("latency_plots.png")  # open this file to compare the plots
    plt.close(fig)
    print(f"mean={mean_val} std={std_val} median={median_val} iqr={iqr}")
    print(f"bins4={counts_4} bins10={counts_10} panels={len(axes)}")
  stdin: ""
  output: |
    mean=158.4 std=194.9 median=75.5 iqr=27.5
    bins4=[8, 0, 1, 1] bins10=[8, 0, 0, 0, 0, 0, 1, 0, 0, 1] panels=3
  text: Two high-latency requests (`410` and `620` ms) inflate both the mean (`158.4` ms) and sample standard deviation (`194.9` ms, `ddof=1`), whereas the median (`75.5` ms) and IQR (`27.5` ms, from Q1=`62.75` to Q3=`90.25`) stay anchored on the middle half of observations; comparing `bins=4` (`[8, 0, 1, 1]`) against `bins=10` (`[8, 0, 0, 0, 0, 0, 1, 0, 0, 1]`) shows how changing bin width alters empty intervals, and `fig, axes = plt.subplots(1, 3, ...)` (with Matplotlib's non-interactive `Agg` backend, which draws to files) puts both histograms and `sns.boxplot` onto three explicit `Axes` objects and saves them as `latency_plots.png`. [src:adhikari-cit] [src:nist-scale] [src:mpl-backends]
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
  text: Compare several bin widths and starting points to see how sensitive apparent peaks are to binning (an apparent peak can come from random variability alone). [src:seaborn-dist] [src:sklearn-density]
- cells:
  - KDE (`kdeplot`)
  - Smooth density curve for comparing groups
  - Smoothing can extend density past hard boundaries such as 0
  text: Kernel density estimation can place non-zero density beyond hard bounds; pass `clip=(0, None)` when values cannot be negative. [src:seaborn-dist] [src:seaborn-kdeplot]
- cells:
  - Box plot (`boxplot`)
  - Compact median, IQR, and outlier markers
  - Box, whiskers, and outlier markers summarize the distribution and can hide multiple peaks
  text: Two distinct peaks can share the same five-number summary as a single-peaked spread; overlay a strip plot or inspect a histogram or violin plot alongside the box plot. [src:same-stats] [src:seaborn-categorical] [src:ucb-data100]
- cells:
  - Violin plot (`violinplot`)
  - Mirrored density with configurable interior summary (quartiles, miniature box plot, or points)
  - Can over-smooth small samples
  text: Depending on its settings, a violin plot interior can display quartiles, a miniature box plot, or other summaries alongside the mirrored density; show individual points (`stripplot` or `swarmplot`) when the sample size is small so smoothing does not obscure sparse data. [src:seaborn-violinplot] [src:wilke-violins] [src:seaborn-categorical]
```

## The trap

Relying on a box plot alone can hide a bimodal distribution completely: two very different distributions can share the exact same median, quartiles, and whiskers. [src:same-stats] [src:ucb-data100] For example, a uniform distribution on `[20, 80]` and a symmetric bimodal distribution with 5% at `20`, 45% at `35`, 45% at `65`, and 5% at `80` both have `Q1 = 35`, `median = 50` (for the bimodal one, the midpoint of its two middle values, `35` and `65`), `Q3 = 65`, and whiskers at `20` and `80`, even though the bimodal distribution has no observations between `35` and `65`. Inspect a histogram or violin plot alongside summary quartiles, and set `clip` on KDE plots so smoothed density tails do not extend into impossible negative counts or prices. [src:ucb-data100] [src:seaborn-dist] [src:seaborn-kdeplot]

## Quick checks

```quarry-quick
- id: python-for-data-science/eda-visualization-and-inference/univariate-eda-and-distributions/qc-mean-vs-median-skew
  q: In a dataset of household incomes, the mean is $94,000 while the median is $62,000. What is a plausible distribution shape that explains this gap?
  a: A right-skewed (positively skewed) distribution with a high-income tail can pull the mean well above the median while leaving the median at the 50th percentile.
  why: Every income counts equally in the sum, so a few very high values add a lot to the mean, whereas the median depends only on rank order.
  cite: adhikari-cit
- id: python-for-data-science/eda-visualization-and-inference/univariate-eda-and-distributions/qc-boxplot-blindspot
  q: Which distributional features can a histogram or violin plot reveal that a standard box plot does not show?
  a: Multimodality (multiple distinct peaks) and internal gaps between clusters (though binning or smoothing can still obscure narrow peaks).
  why: A box plot draws only the quartiles, the whiskers, and any outlier points, so the shape inside the box and the whiskers is lost.
  cite: ucb-data100
- id: python-for-data-science/eda-visualization-and-inference/univariate-eda-and-distributions/qc-oo-matplotlib
  q: In a figure with several panels, why use `fig, ax = plt.subplots()` and `Axes` methods instead of stateful `plt.plot(...)` calls?
  a: Calling methods on an explicit `Axes` object directs plots, titles, labels, and Seaborn layers to that specific subplot without relying on `pyplot`'s implicit current axes.
  why: The stateful `pyplot` API mutates an implicit current figure/axes, which can attach elements to the wrong subplot when building multi-panel figures or reusable plotting functions.
  cite: mpl-usage
```
