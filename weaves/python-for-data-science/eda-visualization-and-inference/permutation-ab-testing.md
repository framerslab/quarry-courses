---
id: "6ee38173-e41a-559f-832f-3dd330dd3f4c"
slug: permutation-ab-testing
title: Permutation tests for A/B splits
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: python-for-data-science/eda-visualization-and-inference/permutation-ab-testing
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
    title: 'Computational and Inferential Thinking: A/B Testing'
    url: https://inferentialthinking.com/chapters/12/1/ab-testing/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: scipy-perm
    publisher: SciPy Developers
    title: 'SciPy Reference: scipy.stats.permutation_test'
    url: https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.permutation_test.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
  - id: data8-causality
    publisher: UC Berkeley Data 8 / InferentialThinking.com
    title: 'Computational and Inferential Thinking: Causality'
    url: https://inferentialthinking.com/chapters/12/2/causality/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: hesterberg-bootstrap
    publisher: Tim Hesterberg
    title: 'What Teachers Should Know about the Bootstrap: Resampling in the Undergraduate Statistics Curriculum'
    url: https://arxiv.org/pdf/1411.5279
    accessed: "2026-12-24"
    license: arXiv perpetual non-exclusive license
  - id: numpy-generator
    publisher: NumPy Developers
    title: 'NumPy Reference: Random Generator'
    url: https://numpy.org/doc/stable/reference/random/generator.html
    accessed: "2026-12-24"
    license: BSD-3-Clause
  - id: lakens-pvalues
    publisher: Daniël Lakens
    title: 'Improving Your Statistical Inferences: 1 Using p-values to test a hypothesis'
    url: https://lakens.github.io/statistical_inferences/01-pvalue.html
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: lakens-errors
    publisher: Daniël Lakens
    title: 'Improving Your Statistical Inferences: 2 Error control'
    url: https://lakens.github.io/statistical_inferences/02-errorcontrol.html
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: lakens-prereg
    publisher: Daniël Lakens
    title: 'Improving Your Statistical Inferences: 13 Preregistration and Transparency'
    url: https://lakens.github.io/statistical_inferences/13-prereg.html
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: lakens-intervals
    publisher: Daniël Lakens
    title: 'Improving Your Statistical Inferences: 7 Confidence Intervals'
    url: https://lakens.github.io/statistical_inferences/07-CI.html
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: kohavi-rules
    publisher: Ron Kohavi, Alex Deng, Roger Longbotham and Ya Xu
    title: Seven Rules of Thumb for Web Site Experimenters
    url: https://exp-platform.com/Documents/2014%20experimentersRulesOfThumb.pdf
    accessed: "2026-12-24"
    license: All rights reserved
---

# Permutation tests for A/B splits

## In plain words

A **permutation test** evaluates whether an observed difference between two groups A and B, with units assigned to them completely at random, could plausibly arise by chance alone under the null hypothesis of no group effect. [src:data8-causality] By pooling all outcomes, repeatedly shuffling the A/B labels **without replacement**, and recomputing the test statistic, you build an empirical null distribution and p-value without assuming bell-shaped data. [src:adhikari-cit] [src:hesterberg-bootstrap]

In a randomized A/B experiment, the null hypothesis states that the treatment does nothing different from the control, which makes the labels exchangeable: it would not matter which outcomes were labeled treatment and which control. [src:data8-causality] Therefore, shuffling the `n_A` and `n_B` labels across the pooled vector of `n_A + n_B` outcomes generates null realizations with `rng.permutation` (unlike bootstrap, which resamples *with* replacement). [src:data8-causality] [src:numpy-generator] [src:hesterberg-bootstrap] If units were assigned within pairs or blocks, shuffle only within each pair or block. [src:scipy-perm]

For a two-sided Monte Carlo permutation test of `B` random shuffles, the empirical **p-value** compares absolute magnitudes: `(np.sum(np.abs(null_diffs) >= abs(obs_diff) - tol) + 1) / (B + 1)`. Here `tol` is a tiny number, such as `1e-9 * abs(obs_diff)`, that keeps ties which rounding would hide, and adding `+ 1` in numerator and denominator includes the observed assignment so finite random draws never report `0` (when exhaustively enumerating all `N` possible assignments including the observed one, compute `extreme_count / N`). [src:data8-causality] [src:scipy-perm] [src:hesterberg-bootstrap] Report both the effect size (with a bootstrap confidence interval) and the p-value rather than treating `p < 0.05` as a binary truth stamp. [src:lakens-intervals] [src:lakens-pvalues] [src:hesterberg-bootstrap]

## Picture

```quarry-visual
caption: 'Illustrative null distribution (1,315 shuffles): observed lift 3.5 lies in the tail (15 draws with |diff| >= 3.5, giving Monte Carlo p = 16/1,316 ≈ 0.0122).'
alt: 'Illustrative roughly symmetric bar histogram titled Example: null permutation differences centered near 0 from -4 to 4 over 1,315 synthetic shuffles, with a solid vertical rule at observed difference 3.5 in the right tail.'
text: The two-sided Monte Carlo p-value is low (16/1,316 ≈ 0.0122) because chance assignment alone rarely produces a shuffled A/B label difference with |diff| >= 3.5.
drawing:
  kind: vega_lite
  params:
    spec:
      title: 'Example: null permutation differences'
      data:
        values:
        - diff: -4
          "n": 8
        - diff: -3
          "n": 42
        - diff: -2
          "n": 145
        - diff: -1
          "n": 290
        - diff: 0
          "n": 360
        - diff: 1
          "n": 285
        - diff: 2
          "n": 140
        - diff: 3
          "n": 38
        - diff: 4
          "n": 7
      layer:
      - mark: bar
        encoding:
          x:
            field: diff
            type: quantitative
            title: Mean(B) - Mean(A)
          "y":
            field: "n"
            type: quantitative
            title: Shuffles
      - mark: rule
        data:
          values:
          - diff: 3.5
        encoding:
          x:
            field: diff
            type: quantitative
  alt: Illustrative roughly symmetric histogram centered near 0 over Mean(B) - Mean(A) from -4 to 4 (1,315 synthetic shuffles), with a solid vertical rule at observed lift 3.5 in the right tail.
```

![Illustrative roughly symmetric histogram centered near 0 over Mean(B) - Mean(A) from -4 to 4 (1,315 synthetic shuffles), with a solid vertical rule at observed lift 3.5 in the right tail.](./assets/diagrams/permutation-ab-testing-picture-1.svg)

## Why it works

Skewed metrics such as revenue per user often violate the normality assumptions of parametric tests on modest samples, whereas permutation tests rely on exchangeability under randomized assignment. [src:kohavi-rules] [src:hesterberg-bootstrap] [src:data8-causality] Statistical significance (`p`) measures tail rarity under the null hypothesis, whereas effect size measures practical magnitude; with 10,000 observations in each group and a standard deviation of 1, a mean difference of 0.03 gives a two-sided `p` of about 0.03 in a normal-theory test, though it may be too small to matter. [src:lakens-pvalues]

## The rule

Fix the metric and a two-sided alternative before looking at the data. [src:lakens-prereg] Shuffle the group labels without replacement, in the way the units were assigned. [src:adhikari-cit] [src:scipy-perm] The p-value is `(extreme_count + 1) / (B + 1)` for `B` random shuffles, or `extreme_count / N` over all `N` assignments. [src:scipy-perm] Report the effect size and its uncertainty with it. [src:lakens-intervals]

## How to do it

1. Pre-specify the metric, sample size, and two-sided alternative hypothesis before inspecting the data, and confirm that units were assigned to the groups completely at random; the steps below shuffle across the whole pool. [src:lakens-prereg] [src:data8-causality]
2. Compute the observed test statistic (`obs = b.mean() - a.mean()`), concatenate both groups into `pooled = np.concatenate([a, b])`, and record `n_a = len(a)`. [src:adhikari-cit] [src:scipy-perm]
3. Create one seeded generator before the loop (`rng = np.random.default_rng(seed)`), then repeat `B` times (for example, `B = 5,000`): shuffle `pooled` without replacement (`perm = rng.permutation(pooled)`) and store `perm[n_a:].mean() - perm[:n_a].mean()` in `null_diffs`. [src:numpy-generator] [src:adhikari-cit]
4. Compute the two-sided Monte Carlo p-value `(np.sum(np.abs(null_diffs) >= abs(obs) - tol) + 1) / (B + 1)` with a tiny `tol` for ties; when `N` is small, you can compute an exact p-value via `scipy.stats.permutation_test` with `n_resamples=np.inf`, noting that for an asymmetric null distribution SciPy's default `alternative="two-sided"` doubles the smaller one-sided tail probability (which can differ from counting `|T_perm| >= |T_obs|`), so pass a `statistic` returning `abs(b.mean() - a.mean())` with `alternative="greater"` to match the absolute-magnitude rule. [src:scipy-perm] [src:hesterberg-bootstrap] [src:data8-causality]
5. Report observed lift, bootstrap confidence interval, sample sizes, and p-value together; avoid stopping an A/B test early the first day `p < 0.05` appears because optional stopping can inflate false positives. [src:lakens-intervals] [src:lakens-errors]

## Worked example

```quarry-example
- id: python-for-data-science/eda-visualization-and-inference/permutation-ab-testing/ab-permutation-pvalue
  title: Run a two-sided permutation test with a bootstrap confidence interval
  code: |-
    import itertools
    import numpy as np

    group_a = np.array([12, 15, 14, 13, 16, 14])
    group_b = np.array([17, 19, 16, 18, 20, 18])
    obs_diff = float(group_b.mean() - group_a.mean())
    pooled = np.concatenate([group_a, group_b])
    n_a, total_sum = len(group_a), float(pooled.sum())

    # Exact enumeration across all C(12, 6) = 924 assignments:
    all_diffs = [
        (total_sum - sum(c)) / (len(pooled) - n_a) - sum(c) / n_a
        for c in itertools.combinations(pooled, n_a)
    ]
    extreme_exact = sum(abs(d) >= abs(obs_diff) - 1e-12 for d in all_diffs)
    p_exact = extreme_exact / len(all_diffs)

    # Monte Carlo approximation and bootstrap 95% CI with B = 5,000 draws:
    B = 5000
    rng = np.random.default_rng(7)
    null_diffs = np.array([
        p[n_a:].mean() - p[:n_a].mean()
        for p in (rng.permutation(pooled) for _ in range(B))
    ])
    p_mc = (int(np.sum(np.abs(null_diffs) >= abs(obs_diff) - 1e-12)) + 1) / (B + 1)
    boot_a = rng.choice(group_a, size=(B, len(group_a)), replace=True).mean(axis=1)
    boot_b = rng.choice(group_b, size=(B, len(group_b)), replace=True).mean(axis=1)
    ci_lo, ci_hi = np.percentile(boot_b - boot_a, [2.5, 97.5])
    print(f"obs_diff={obs_diff:.2f} exact={extreme_exact}/{len(all_diffs)} p_exact={p_exact:.4f}")
    print(f"mc_floor_ok={p_mc >= 1 / (B + 1)} boot_ci95=({ci_lo:.2f}, {ci_hi:.2f})")
  stdin: ""
  output: |
    obs_diff=4.00 exact=4/924 p_exact=0.0043
    mc_floor_ok=True boot_ci95=(2.50, 5.50)
  text: The observed lift (`18.0 - 14.0 = 4.00`) is reached in absolute magnitude by 4 of the `C(12, 6) = 924` possible assignments, the observed one among them (none exceeds `4.00`), giving an exact two-sided p-value of `4 / 924 = 0.0043` (the `1e-12` in the code keeps ties that rounding would hide); the Monte Carlo loop demonstrates the `(extreme + 1) / (B + 1)` formula used when `N` is too large to enumerate, and the percentile bootstrap resamples each group with replacement to report a 95% confidence interval (`2.50` to `5.50`) alongside the lift and p-value; with six values per group, that interval tends to be too narrow, so read it as a rough guide. [src:scipy-perm] [src:hesterberg-bootstrap]
```

## Trace

```quarry-trace
caption: Compare bootstrap resampling against permutation testing
columns:
- Property
- Bootstrap
- Permutation test
rows:
- cells:
  - Primary goal
  - Estimate confidence interval
  - Test null hypothesis (`p`-value)
  text: Bootstrap measures estimation precision; permutation tests compatibility with no effect. [src:hesterberg-bootstrap]
- cells:
  - Sampling mode
  - With replacement (`replace=True`)
  - Without replacement (shuffle labels)
  text: Shuffling preserves exact sample sizes and exact pooled outcome values. [src:adhikari-cit]
- cells:
  - Center of simulated distribution
  - Near observed sample statistic (can differ for some statistics)
  - Zero in expectation (for signed difference in group means under unrestricted shuffling)
  text: Under unrestricted shuffling, every outcome is equally likely to land in any position, so both shuffled groups have the pooled mean on average. [src:adhikari-cit] [src:hesterberg-bootstrap]
- cells:
  - P-value formula
  - Not primary output
  - '`(extreme + 1) / (B + 1)` (Monte Carlo) or `extreme / N` (exact)'
  text: The observed assignment is one of the possible ones, so the Monte Carlo formula counts it both as an extreme case and in the total. [src:scipy-perm] [src:hesterberg-bootstrap]
```

## The trap

Two common A/B testing mistakes create false discoveries: first, peeking at the p-value every hour and stopping as soon as `p < 0.05` can push the false-positive rate well above 5% (optional stopping / p-hacking); second, confusing a p-value with `P(null hypothesis is true)`. A p-value is `P(data at least this extreme | null is true)`. [src:lakens-errors] [src:lakens-pvalues] Fix sample size in advance and evaluate practical lift alongside `p`. [src:lakens-prereg] [src:lakens-pvalues]

## Quick checks

```quarry-quick
- id: python-for-data-science/eda-visualization-and-inference/permutation-ab-testing/qc-replace-false
  q: In an experiment that assigned units to A and B completely at random, why does a permutation test shuffle labels WITHOUT replacement rather than resampling with replacement?
  a: Shuffling without replacement preserves every observed outcome exactly once and simulates re-assigning the exact same `n_A` and `n_B` units to groups under the null hypothesis of no group difference.
  why: Exchangeability under the null means only the group labels could have turned out differently for those exact units.
  cite: adhikari-cit
- id: python-for-data-science/eda-visualization-and-inference/permutation-ab-testing/qc-pvalue-meaning
  q: A two-sided A/B permutation test returns `p = 0.012`. Does this mean there is a 1.2% probability that treatment B has zero effect?
  a: No; it means that if treatment B had zero effect (the null), random group assignment alone would produce a difference with absolute magnitude at least as large as observed in about 1.2% of experiments.
  why: A p-value conditions on the null hypothesis (`P(extreme data | H0)`), not the reverse probability (`P(H0 | data)`).
  cite: lakens-pvalues
- id: python-for-data-science/eda-visualization-and-inference/permutation-ab-testing/qc-plus-one
  q: Out of `B = 1,000` random Monte Carlo permutations in a two-sided test, zero shuffles have absolute magnitude at least as large as the observed lift (including ties). Why report `p = 1 / 1001` (about `0.001`) instead of `p = 0`?
  a: Because the observed assignment itself counts as one valid permutation under the null, so `(0 + 1) / (1000 + 1) = 1 / 1001` (about `0.001`) and a Monte Carlo p-value from `B` shuffles is never smaller than `1 / (B + 1)`.
  why: A reported 0 would say that the result is impossible under the null, which 1,000 shuffles cannot show.
  cite: scipy-perm
```
