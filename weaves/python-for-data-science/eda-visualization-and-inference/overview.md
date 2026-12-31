---
id: "7fdb79eb-17da-5b75-a071-70c6ee013f85"
slug: overview
title: EDA, visualization, and resampling
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: python-for-data-science/eda-visualization-and-inference
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - univariate-eda-and-distributions
  - bivariate-plots-scales-and-overplotting
  - monte-carlo-and-bootstrap-intervals
  - permutation-ab-testing
---

# EDA, visualization, and resampling

## The story

Explore single-variable and two-variable distributions with Matplotlib and Seaborn, diagnose skew, overplotting, and multiplicative scales, and run repeatable Monte Carlo simulations, bootstrap confidence intervals, and A/B permutation tests.

## Vocabulary

```quarry-vocab
- id: python-for-data-science/eda-visualization-and-inference/term/eda
  term: exploratory data analysis
  plain: The systematic inspection of a dataset's distributions, outliers, missingness, and relationships using numeric summaries and plots before fitting models.
- id: python-for-data-science/eda-visualization-and-inference/term/iqr
  term: interquartile range (IQR)
  plain: The spread of the middle 50 percent of observations, equal to the 75th percentile minus the 25th percentile (Q3 - Q1), resistant to extreme outliers.
- id: python-for-data-science/eda-visualization-and-inference/term/overplotting
  term: overplotting
  plain: Visual crowding in a scatter plot where many markers stack on top of one another and obscure local point density; common adjustments include lowering marker opacity, adding jitter, or switching to 2D binning.
- id: python-for-data-science/eda-visualization-and-inference/term/bootstrap
  term: bootstrap resampling
  plain: Drawing many resamples of size n with replacement from the observed sample to approximate the sampling distribution and confidence interval of a statistic.
- id: python-for-data-science/eda-visualization-and-inference/term/permutation-test
  term: permutation test
  plain: A nonparametric hypothesis test that repeatedly shuffles group labels without replacement to measure how extreme an observed A/B difference is when the treatment has no effect.
```
