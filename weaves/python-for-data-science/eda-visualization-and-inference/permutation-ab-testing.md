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
    title: 'Computational and Inferential Thinking: Comparing Two Samples (A/B Testing)'
    url: https://inferentialthinking.com/
    accessed: "2026-12-09"
    license: CC BY-NC 4.0
  - id: scipy-perm
    publisher: SciPy Developers
    title: 'SciPy Reference: scipy.stats.permutation_test'
    url: https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.permutation_test.html
    accessed: "2026-12-09"
    license: BSD-3-Clause
---

# Permutation tests for A/B splits

## In plain words

A **permutation test** evaluates whether an observed difference between two randomized groups A and B could plausibly arise by chance alone under the null hypothesis of no group effect. By pooling all outcomes, repeatedly shuffling the A/B labels **without replacement**, and recomputing the test statistic, you build an empirical null distribution and p-value without assuming bell-shaped data. [src:adhikari-cit] [src:scipy-perm]

In a randomized A/B experiment, the null hypothesis states that treatment and control labels are completely exchangeable: each participant's outcome would have been identical under either assignment. Therefore, shuffling the `n_A` and `n_B` labels across the pooled vector of `n_A + n_B` outcomes generates null realizations with `rng.permutation` (unlike bootstrap, which resamples *with* replacement). [src:adhikari-cit]

For a two-sided Monte Carlo permutation test of `B` random shuffles, the empirical **p-value** compares absolute magnitudes: `(np.sum(np.abs(null_diffs) >= abs(obs_diff)) + 1) / (B + 1)`, where adding `+ 1` in numerator and denominator includes the observed assignment so finite random draws never report `0` (when exhaustively enumerating all `N` possible assignments including the observed one, compute `extreme_count / N`). Report both the effect size (with a bootstrap confidence interval) and the p-value rather than treating `p < 0.05` as a binary truth stamp. [src:scipy-perm] [src:adhikari-cit]

## Picture

```quarry-visual
caption: 'Illustrative null distribution (1,315 shuffles): observed lift 3.5 lies in the tail (15 draws with |diff| >= 3.5, giving Monte Carlo p = 16/1,316 = 0.0122). [src:adhikari-cit]'
alt: 'Illustrative roughly symmetric bar histogram titled Example: null permutation differences centered near 0 from -4 to 4 over 1,315 synthetic shuffles, with a solid vertical rule at observed difference 3.5 in the right tail. [src:adhikari-cit]'
text: The two-sided Monte Carlo p-value is low (16/1,316 ≈ 0.0122) because chance assignment alone rarely produces a shuffled A/B label difference with |diff| >= 3.5. [src:adhikari-cit]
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
  alt: Illustrative roughly symmetric histogram centered near 0 over Mean(B) - Mean(A) from -4 to 4 (1,315 synthetic shuffles), with a solid vertical rule at observed lift 3.5 in the right tail. [src:adhikari-cit]
```

![Illustrative roughly symmetric histogram centered near 0 over Mean(B) - Mean(A) from -4 to 4 (1,315 synthetic shuffles), with a solid vertical rule at observed lift 3.5 in the right tail.](./assets/diagrams/permutation-ab-testing-picture-1.svg)

## Why it works

Skewed revenue and session-length metrics often violate the normality assumptions of parametric tests on modest samples, whereas permutation tests rely on exchangeability under randomized assignment. [src:adhikari-cit] Statistical significance (`p`) measures tail rarity under the null hypothesis, whereas effect size measures practical magnitude; on a million-row sample, a 0.05% change can produce a small p-value even when the effect size is negligible. [src:scipy-perm]

## The rule

Pre-specify the metric and two-sided alternative before inspecting data, shuffle group labels **without replacement** across the pooled outcomes, compute `(extreme_count + 1) / (B + 1)` for Monte Carlo permutations (or `extreme_count / N` when exhaustively enumerating all `N` assignments including the observed one), and report effect size alongside uncertainty. [src:adhikari-cit] [src:scipy-perm]

## How to do it

1. Pre-specify the metric, sample size, and two-sided alternative hypothesis before inspecting the data, and confirm group assignment was randomized. [src:adhikari-cit]
2. Compute the observed test statistic (`obs = b.mean() - a.mean()`), concatenate both groups into `pooled = np.concatenate([a, b])`, and record `n_a = len(a)`. [src:adhikari-cit]
3. Create one seeded generator before the loop (`rng = np.random.default_rng(seed)`), then repeat `B` times (for example, `B = 5,000`): shuffle `pooled` without replacement (`perm = rng.permutation(pooled)`) and compute `perm[n_a:].mean() - perm[:n_a].mean()`. [src:adhikari-cit]
4. Compute the two-sided Monte Carlo p-value `(np.sum(np.abs(null_diffs) >= abs(obs)) + 1) / (B + 1)`; when `N` is small, you can compute an exact p-value via `scipy.stats.permutation_test`, noting that for an asymmetric null distribution SciPy's default `alternative="two-sided"` doubles the smaller one-sided tail probability (which can differ from counting `|T_perm| >= |T_obs|`), so pass a `statistic` returning `abs(b.mean() - a.mean())` with `alternative="greater"` to match the absolute-magnitude rule. [src:scipy-perm]
5. Report observed lift, bootstrap confidence interval, sample sizes, and p-value together; avoid stopping an A/B test early the first day `p < 0.05` appears because optional stopping inflates false positives. [src:adhikari-cit]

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
  text: The observed lift (`18.0 - 14.0 = 4.00`) is tied in absolute magnitude by 4 of the `C(12, 6) = 924` possible assignments (no assignment strictly exceeds `4.00`), giving an exact two-sided p-value of `4 / 924 = 0.0043`; the Monte Carlo loop demonstrates the `(extreme + 1) / (B + 1)` formula used when `N` is too large to enumerate, and the percentile bootstrap resamples each group with replacement to report a 95% confidence interval (`2.50` to `5.50`) alongside the lift and p-value. [src:adhikari-cit] [src:scipy-perm]
```

## Trace

```quarry-trace
caption: Compare bootstrap resampling against permutation testing [src:adhikari-cit]
columns:
- Property
- Bootstrap
- Permutation test
rows:
- cells:
  - Primary goal
  - Estimate confidence interval
  - Test null hypothesis (`p`-value)
  text: Bootstrap measures estimation precision; permutation tests compatibility with no effect. [src:adhikari-cit]
- cells:
  - Sampling mode
  - With replacement (`replace=True`)
  - Without replacement (shuffle labels)
  text: Shuffling preserves exact sample sizes and exact pooled outcome values. [src:adhikari-cit]
- cells:
  - Center of simulated distribution
  - Near observed sample statistic (can differ for some statistics)
  - Zero in expectation (for signed difference in group means under unrestricted shuffling)
  text: The bootstrap center can differ from the observed statistic, while unrestricted label shuffling centers a signed difference in group means at zero in expectation under no effect. [src:adhikari-cit]
- cells:
  - P-value formula
  - Not primary output
  - '`(extreme + 1) / (B + 1)` (Monte Carlo) or `extreme / N` (exact)'
  text: For Monte Carlo permutation draws, adding 1 in numerator and denominator includes the observed assignment and avoids `p = 0.0`; exhaustive enumeration divides by all `N` assignments. [src:scipy-perm]
```

## The trap

Two common A/B testing mistakes create false discoveries: first, peeking at the p-value every hour and stopping as soon as `p < 0.05` inflates the false-positive rate above 5% (optional stopping / p-hacking); second, confusing a p-value with `P(null hypothesis is true)`. A p-value is `P(data at least this extreme | null is true)`. Fix sample size in advance and evaluate practical lift alongside `p`. [src:adhikari-cit]

## Quick checks

```quarry-quick
- id: python-for-data-science/eda-visualization-and-inference/permutation-ab-testing/qc-replace-false
  q: Why does a two-group A/B permutation test shuffle labels WITHOUT replacement rather than resampling with replacement?
  a: Shuffling without replacement preserves every observed outcome exactly once and simulates re-assigning the exact same `n_A` and `n_B` units to groups under the null hypothesis of no group difference.
  why: Exchangeability under the null means only the group labels could have turned out differently for those exact units.
  cite: adhikari-cit
- id: python-for-data-science/eda-visualization-and-inference/permutation-ab-testing/qc-pvalue-meaning
  q: A two-sided A/B permutation test returns `p = 0.012`. Does this mean there is a 1.2% probability that treatment B has zero effect?
  a: No; it means that if treatment B had zero effect (the null), random group assignment alone would produce a difference with absolute magnitude at least as large as observed in about 1.2% of experiments.
  why: A p-value conditions on the null hypothesis (`P(extreme data | H0)`), not the reverse probability (`P(H0 | data)`).
  cite: adhikari-cit
- id: python-for-data-science/eda-visualization-and-inference/permutation-ab-testing/qc-plus-one
  q: Out of `B = 1,000` random Monte Carlo permutations in a two-sided test, zero shuffles have absolute magnitude at least as large as the observed lift (including ties). Why report `p = 1 / 1001` (about `0.001`) instead of `p = 0`?
  a: Because the observed assignment itself counts as one valid permutation under the null, so `(0 + 1) / (1000 + 1) = 1 / 1001` (about `0.001`) and a Monte Carlo p-value from `B` shuffles is never smaller than `1 / (B + 1)`.
  why: Using `(extreme + 1) / (B + 1)` for Monte Carlo permutation draws accounts for the observed assignment and avoids reporting zero probability from finite simulation.
  cite: scipy-perm
```
