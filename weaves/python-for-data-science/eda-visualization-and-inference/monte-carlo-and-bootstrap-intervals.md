---
id: "40cd87f3-0a73-5639-a691-8eced6086bd0"
slug: monte-carlo-and-bootstrap-intervals
title: Monte Carlo and bootstrap intervals
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: python-for-data-science/eda-visualization-and-inference/monte-carlo-and-bootstrap-intervals
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: adhikari-cit
    publisher: UC Berkeley Data 8 / InferentialThinking.com
    title: 'Computational and Inferential Thinking: The Bootstrap'
    url: https://inferentialthinking.com/chapters/13/2/bootstrap/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: numpy-rng
    publisher: NumPy Developers
    title: 'NumPy Reference: Random Sampling (numpy.random.default_rng)'
    url: https://numpy.org/doc/stable/reference/random/index.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: timbers-ds
    publisher: Tiffany Timbers, Trevor Campbell, Melissa Lee, Joel Ostblom and Lindsey Heagy
    title: 'Data Science: A First Introduction with Python: 10. Statistical inference'
    url: https://python.datasciencebook.ca/inference.html
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: mit-60002
    publisher: Massachusetts Institute of Technology
    title: 'MIT OCW 6.0002, Lecture 6: Monte Carlo Simulation'
    url: https://ocw.mit.edu/courses/6-0002-introduction-to-computational-thinking-and-data-science-fall-2016/5af20311b02eaab959fcdb7ffb5694d3_MIT6_0002F16_lec6.pdf
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: data8-confidence
    publisher: UC Berkeley Data 8 / InferentialThinking.com
    title: 'Computational and Inferential Thinking: Confidence Intervals'
    url: https://inferentialthinking.com/chapters/13/3/confidence-intervals/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: data8-simulation
    publisher: UC Berkeley Data 8 / InferentialThinking.com
    title: 'Computational and Inferential Thinking: Simulation'
    url: https://inferentialthinking.com/chapters/09/3/simulation/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: numpy-generator
    publisher: NumPy Developers
    title: 'NumPy Reference: Random Generator'
    url: https://numpy.org/doc/stable/reference/random/generator.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: numpy-nep19
    publisher: NumPy Developers
    title: 'NEP 19: Random number generator policy'
    url: https://numpy.org/neps/nep-0019-rng-policy.html
    accessed: "2026-12-24"
    license: Public domain
  - id: numpy-compat
    publisher: NumPy Developers
    title: 'NumPy Reference: Random sampling, Compatibility policy'
    url: https://numpy.org/doc/stable/reference/random/compatibility.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: numpy-choice
    publisher: NumPy Developers
    title: 'NumPy Reference: numpy.random.Generator.choice'
    url: https://numpy.org/doc/stable/reference/random/generated/numpy.random.Generator.choice.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: numpy-median
    publisher: NumPy Developers
    title: 'NumPy Reference: numpy.median'
    url: https://numpy.org/doc/stable/reference/generated/numpy.median.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: data100-bootstrap
    publisher: University of California, Berkeley
    title: 'Data 100: Principles and Techniques of Data Science, course notes: Parameter Inference and Bootstrapping'
    url: https://ds100.org/course-notes/inference-causality/
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: data100-sampling
    publisher: University of California, Berkeley
    title: 'Data 100: Principles and Techniques of Data Science, course notes: Sampling'
    url: https://ds100.org/course-notes/sampling/
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: hesterberg-bootstrap
    publisher: Tim Hesterberg
    title: 'What Teachers Should Know about the Bootstrap: Resampling in the Undergraduate Statistics Curriculum'
    url: https://arxiv.org/pdf/1411.5279
    accessed: "2026-12-24"
    license: arXiv perpetual non-exclusive license
  - id: bradley-surveys
    publisher: Valerie C. Bradley, Shiro Kuriwaki, Michael Isakov, Dino Sejdinovic, Xiao-Li Meng and Seth Flaxman (Nature)
    title: Unrepresentative big surveys significantly overestimated US vaccine uptake
    url: https://pmc.ncbi.nlm.nih.gov/articles/PMC8653636/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: horowitz-bootstrap
    publisher: Joel L. Horowitz
    title: Bootstrap Methods in Econometrics
    url: https://arxiv.org/pdf/1809.04016
    accessed: "2026-12-24"
    license: arXiv perpetual non-exclusive license
---

# Monte Carlo and bootstrap intervals

## In plain words

**Monte Carlo simulation** approximates probabilities and uncertainty by running thousands of repeatable random trials with a seeded NumPy generator (`np.random.default_rng(seed)`). [src:mit-60002] [src:data8-simulation] [src:numpy-rng] **Bootstrap resampling** draws samples of size `n` **with replacement** from your observed data to estimate the sampling distribution and percentile confidence interval of many statistics, such as means, ratios, and medians, when the sample is not small; very low or very high percentiles and very small samples are where it does poorly. [src:data100-bootstrap] [src:hesterberg-bootstrap] [src:data8-confidence]

Using a local seeded generator (`rng = np.random.default_rng(42)`) creates an isolated `Generator` instance backed by the PCG64 bit generator so unrelated functions cannot interfere through shared global state. [src:numpy-rng] [src:numpy-nep19] In a Monte Carlo experiment, you specify a probability model, generate `B` synthetic datasets (`rng.binomial`, `rng.normal`, or `rng.choice`), and compute the fraction of trials matching the event of interest. [src:data8-simulation] [src:mit-60002] [src:numpy-generator]

When you have one representative random sample of size `n` from a larger population, the **percentile bootstrap** treats that empirical sample as a miniature population: draw `B` resamples (for example, `B = 5,000`) of size `n` with `replace=True`, compute the statistic (such as the median) on each resample, and take the `2.5`th and `97.5`th percentiles (`np.percentile(boots, [2.5, 97.5])`) for a 95% confidence interval. [src:adhikari-cit] [src:data8-confidence] [src:timbers-ds] Bootstrapping quantifies **sampling variability** only; it cannot repair a biased sample. [src:hesterberg-bootstrap] [src:data100-bootstrap]

## Picture

```quarry-visual
caption: 'Illustrative bootstrap distribution (1,528 resample medians): the 2.5th and 97.5th percentiles are 44 and 56, marked by vertical rules.'
alt: 'Illustrative histogram bar chart titled Example: bootstrap medians (95% CI) with 1,528 synthetic resample counts from 42 to 58 and vertical rules at 44 and 56.'
text: The middle 95 percent of bootstrap resample statistics bracket plausible values of the population parameter when the original sample is representative. [src:timbers-ds] [src:data100-bootstrap]
drawing:
  kind: vega_lite
  params:
    spec:
      title: 'Example: bootstrap medians (95% CI)'
      data:
        values:
        - med: 42
          "n": 18
        - med: 44
          "n": 65
        - med: 46
          "n": 170
        - med: 48
          "n": 310
        - med: 50
          "n": 420
        - med: 52
          "n": 305
        - med: 54
          "n": 165
        - med: 56
          "n": 60
        - med: 58
          "n": 15
      layer:
      - mark: bar
        encoding:
          x:
            field: med
            type: quantitative
            title: Resample median
          "y":
            field: "n"
            type: quantitative
            title: Resamples
      - mark: rule
        data:
          values:
          - med: 44
          - med: 56
        encoding:
          x:
            field: med
            type: quantitative
  alt: 'Illustrative bar histogram titled Example: bootstrap medians (95% CI) peaking at med 50 with 420 of 1,528 synthetic resamples, bounded by vertical rules at 44 and 56.'
```

![Illustrative bar histogram titled Example: bootstrap medians (95% CI) peaking at med 50 with 420 of 1,528 synthetic resamples, bounded by vertical rules at 44 and 56.](./assets/diagrams/monte-carlo-and-bootstrap-intervals-picture-1.svg)

## Why it works

Classical normal-theory formulas rely on parametric assumptions that may not fit medians, skewed ratios, or custom metrics, whereas percentile bootstrap resampling approximates a statistic's sampling distribution directly from the observed sample. [src:hesterberg-bootstrap] [src:data100-bootstrap] Seeding `default_rng` draws a repeatable sequence of resamples when run with the same inputs on the same NumPy build, environment, and machine. [src:numpy-compat]

## The rule

Seed a local `rng = np.random.default_rng(seed)` so the run can be repeated. [src:numpy-rng] Resample with replacement (`replace=True`), and give each resample the size `n` of the original sample. [src:adhikari-cit] If the original sample represents the target population, `np.percentile(stats, [2.5, 97.5])` gives a 95% bootstrap interval. [src:data8-confidence] [src:data100-bootstrap]

## How to do it

1. Check first that the observed sample is a representative, independent draw from the target population and avoid standard bootstrap for boundary statistics like `min` or `max`. [src:data100-bootstrap] [src:data8-confidence]
2. Create an explicit generator with `rng = np.random.default_rng(42)` instead of mutating legacy global `np.random.seed`. [src:numpy-rng] [src:numpy-nep19]
3. Vectorize `B` bootstrap resamples (for example, `B = 5,000`) in one call: `draws = rng.choice(sample, size=(5000, len(sample)), replace=True)`. [src:numpy-choice]
4. Compute the statistic along `axis=1` (`boots = np.median(draws, axis=1)`) instead of a Python loop. [src:numpy-median]
5. Read the 95% percentile confidence interval from the 2.5th and 97.5th percentiles with `lo, hi = np.percentile(boots, [2.5, 97.5])`. [src:data8-confidence]

## Worked example

```quarry-example
- id: python-for-data-science/eda-visualization-and-inference/monte-carlo-and-bootstrap-intervals/vectorized-bootstrap-median
  title: Compute a repeatable 95% bootstrap confidence interval for a sample median
  code: |-
    import numpy as np

    sample = np.array([42, 46, 48, 50, 51, 53, 55, 58, 62, 74])
    B = 5000
    draws = np.random.default_rng(42).choice(sample, size=(B, len(sample)), replace=True)
    boot_medians = np.median(draws, axis=1)
    lo, hi = np.percentile(boot_medians, [2.5, 97.5])
    repeat_draws = np.random.default_rng(42).choice(sample, size=(B, len(sample)), replace=True)
    print(f"obs_median={np.median(sample):.1f} shape={draws.shape}")
    print(f"repeatable={bool(np.array_equal(draws, repeat_draws))} ordered={bool(sample.min() <= lo <= hi <= sample.max())}")
  stdin: ""
  output: |
    obs_median=52.0 shape=(5000, 10)
    repeatable=True ordered=True
  text: Generating a `(5000, 10)` resample matrix in one `rng.choice` call with `replace=True` and reducing with `np.median(draws, axis=1)` computes 5,000 bootstrap medians from the sample (observed median `52.0`), and calling `default_rng(42)` again produces identical draws so `[lo, hi]` repeats identically. [src:numpy-choice] [src:numpy-rng] Ten values keep the example short; with so small a sample, a 95% percentile interval can cover the population value less often than 95% of the time. [src:hesterberg-bootstrap]
```

## Trace

```quarry-trace
caption: Trace what happens if bootstrap parameters are set incorrectly
columns:
- Mistake
- Resulting behavior
- Why it fails
rows:
- cells:
  - '`replace=False` per size-`n` replicate (or in vectorized `size=(B, n)`)'
  - Separate size-`n` draws give identical medians (`ci` width = 0); vectorized `size=(B, n)` raises `ValueError` for `B > 1` [src:numpy-choice]
  - Drawing `n` items without replacement per replicate only shuffles the same `n` values
  text: With `size=(B, n)`, NumPy makes one draw of `B * n` items, more than a sample of `n` can supply without replacement. [src:numpy-choice] A bootstrap needs replacement so that some observations come up several times in a resample and others not at all. [src:adhikari-cit]
- cells:
  - Wrong resample size (`m != n`)
  - Typically widens (`m < n`) or narrows (`m > n`) an unadjusted percentile interval
  - For regular statistics whose standard error scales as `1 / sqrt(n)`, changing `m` shifts the spread
  text: The interval should describe a sample of the size you have, so set `size=(B, len(sample))`. [src:hesterberg-bootstrap] [src:adhikari-cit]
- cells:
  - Bootstrap on a biased survey
  - Interval can be tight while still missing the target population parameter
  - Increasing resamples reduces Monte Carlo error without correcting selection bias
  text: 'More data gathered the same way does not help either: a very large survey can be precise and wrong. [src:hesterberg-bootstrap] [src:bradley-surveys] [src:data100-bootstrap]'
- cells:
  - Bootstrap on sample `max`
  - For a uniform population, the bootstrap does not estimate the distribution of the sample maximum consistently [src:horowitz-bootstrap]
  - The interval's upper endpoint is at most the observed sample maximum
  text: Every resample draws only values that were observed, so no resample maximum can be higher. [src:adhikari-cit] [src:horowitz-bootstrap] [src:data8-confidence]
```

## The trap

Increasing the number of bootstrap resamples from `B = 1,000` to `B = 100,000` does not make your sample size larger or shrink the true uncertainty; it only makes the Monte Carlo approximation of the same interval smoother. [src:hesterberg-bootstrap] Equally critical: bootstrapping a convenience sample (such as voluntary online poll responses) can yield a narrow interval when `n` is large while missing the population target due to selection bias. [src:data100-sampling] [src:bradley-surveys] [src:data100-bootstrap]

## Quick checks

```quarry-quick
- id: python-for-data-science/eda-visualization-and-inference/monte-carlo-and-bootstrap-intervals/qc-with-replacement
  q: What happens if each of `B` bootstrap replicates draws `n` values separately without replacement (`replace=False`) from a sample of length `n`, versus switching from `replace=True` to `replace=False` in the vectorized `rng.choice(sample, size=(B, n), replace=True)` call for `B > 1`?
  a: Drawing each size-`n` replicate separately without replacement gives every replicate the exact same `n` observations in a possibly different order, so every resample median or mean is identical and the confidence interval collapses to zero width; switching from `replace=True` to `replace=False` inside the vectorized `size=(B, n)` call raises a `ValueError` for `B > 1` because NumPy attempts one draw without replacement across all `B * n` entries.
  why: A real bootstrap resample can hold one value three times and another not at all, and that is what moves its median from resample to resample.
  cite: adhikari-cit
- id: python-for-data-science/eda-visualization-and-inference/monte-carlo-and-bootstrap-intervals/qc-more-resamples-bias
  q: A voluntary website survey of 200 users shows a biased satisfaction score. Does running `B = 50,000` bootstrap resamples fix the bias?
  a: No; increasing `B` stabilizes the Monte Carlo estimate of sampling noise, but cannot remove sampling or selection bias present in the original data.
  why: Bootstrap assumes the observed sample approximates the population distribution; biased sampling in produces biased intervals out.
  cite: data100-bootstrap
- id: python-for-data-science/eda-visualization-and-inference/monte-carlo-and-bootstrap-intervals/qc-default-rng
  q: Why does NumPy recommend `rng = np.random.default_rng(42)` over `np.random.seed(42)`?
  a: '`default_rng` creates an isolated `Generator` instance using a modern PCG64 bit generator so separate functions or libraries cannot interfere through shared global random state.'
  why: With `np.random.seed`, a library call that draws from the global stream between two of your own draws moves the stream on, so your later results can change.
  cite: numpy-rng
```
