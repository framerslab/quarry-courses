---
id: cbd4b6ec-6117-5823-a24e-ee4230be784c
slug: comparing-multiple-means-with-anova
title: Comparing multiple means with ANOVA
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: statistics/regression-and-anova/comparing-multiple-means-with-anova
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Comparing multiple means with ANOVA

## In plain words

Imagine comparing test scores across three classrooms. If the three class averages sit far apart while students inside each classroom cluster tightly around their own class average, that gap stands out clearly; if scores inside each classroom spread out widely, the same gap between averages could easily be random noise. **One-way ANOVA** (Analysis of Variance) turns that comparison into a single hypothesis test of whether two or more population means (most commonly three or more) are all equal, avoiding the piled-up false alarms of repeated t-tests under independent observations within and across groups. It measures that signal-to-noise comparison with the **F-statistic**, dividing the **between-group mean square** MSB (measuring how much the group averages spread apart, weighted by group size) by the **within-group mean square** MSW (measuring typical variation inside the groups, defined precisely in the rule below), so larger values of F provide stronger evidence that the group means differ.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Soil Blend Yields (kg, N = 15)
    data:
      values: []
    encoding:
      x:
        field: x
        type: quantitative
        title: Soil blend (1=A, 2=B, 3=C)
        scale:
          domain:
          - 0
          - 4
      "y":
        field: yield
        type: quantitative
        title: Yield (kg)
        scale:
          domain:
          - 3
          - 17
    layer:
    - mark:
        type: rule
        strokeDash:
        - 4
        - 3
      data:
        values:
        - x: 0
          x2: 4
          yield: 10
      encoding:
        x2:
          field: x2
    - mark: point
      data:
        values:
        - x: 1
          yield: 6
          blend: Blend A
        - x: 0.85
          yield: 8
          blend: Blend A
        - x: 1
          yield: 8
          blend: Blend A
        - x: 1.15
          yield: 8
          blend: Blend A
        - x: 1
          yield: 10
          blend: Blend A
        - x: 2
          yield: 8
          blend: Blend B
        - x: 1.85
          yield: 10
          blend: Blend B
        - x: 2
          yield: 10
          blend: Blend B
        - x: 2.15
          yield: 10
          blend: Blend B
        - x: 2
          yield: 12
          blend: Blend B
        - x: 3
          yield: 10
          blend: Blend C
        - x: 2.85
          yield: 12
          blend: Blend C
        - x: 3
          yield: 12
          blend: Blend C
        - x: 3.15
          yield: 12
          blend: Blend C
        - x: 3
          yield: 14
          blend: Blend C
      encoding:
        color:
          field: blend
          type: nominal
    - mark: text
      data:
        values:
        - x: 1
          yield: 3.9
          label: ȳA = 8
        - x: 2
          yield: 5.9
          label: ȳB = 10
        - x: 3
          yield: 7.9
          label: ȳC = 12
      encoding:
        text:
          field: label
          type: nominal
caption: Soil blend yields (N = 15, five plots per blend) with group means 8, 10, and 12 kg labeled below each column against the dashed grand mean at 10 kg.
```

![Soil Blend Yields (kg, N = 15). Yield (kg) by Soil blend (1=A, 2=B, 3=C). A dashed line from 10 at 0 to 10 at 4. Blend A: 6 at 1, 8 at 0.85, 8 at 1, 8 at 1.15 and 10 at 1. Blend B: 8 at 2, 10 at 1.85, 10 at 2, 10 at 2.15 and 12 at 2. Blend C: 10 at 3, 12 at 2.85, 12 at 3, 12 at 3.15 and 14 at 3. Marked: ȳA = 8, ȳB = 10 and ȳC = 12.](./assets/diagrams/comparing-multiple-means-with-anova-picture-1.svg)

## Why it works

For k ≥ 3 groups, running separate unadjusted level-α t-tests on every pair inflates the overall false-alarm rate above α when multiple pairwise nulls are true (such as under the complete null H_{0}: μ_{1} = μ_{2} = ⋯ = μ_{k}). With k = 5 groups there are C(5, 2) = 10 pairs, and for 10 independent tests each at α = 0.05 under H_{0}, the chance of at least one false alarm reaches 1 − 0.95^{10} ≈ 40.1% (actual pairwise tests share groups so they are dependent, yet still inflate family-wise error). One-way ANOVA holds the overall error rate at α by testing all k group means in a single level-α F-test, built by partitioning total spread SST into between-group sum of squares SSB (df_{B} = k − 1) and within-group sum of squares SSW (df_{W} = N − k). Under H_{0} with independent normal errors and a common positive variance σ², both MSB and MSW estimate σ², so F = [[MSB|MSW]] follows an F_{k − 1, N − k} distribution; when group means genuinely diverge, MSB grows relative to MSW and pushes F into the right tail.

## The rule

For k ≥ 2 groups and total N > k observations: H_{0}: μ_{1} = μ_{2} = ⋯ = μ_{k} vs H_{a}: at least two population means differ. **SST = SSB + SSW**, where **SSB** = Σ n_{j}(ȳ_{j} − ȳ)² and **SSW** = Σ Σ (y_{ij} − ȳ_{j})², with **MSB** = [[SSB|k − 1]], **MSW** = [[SSW|N − k]], and **F** = [[MSB|MSW]] (finite F-ratio requiring MSW > 0; right-tailed omnibus (one overall test of all k means at once) test with df_{1} = k − 1 and df_{2} = N − k). Exact F-distribution conditions: independent normal errors within and across groups with a common positive variance σ² (in practice, independent observations, approximate normality within each group, and roughly equal group variances).

## How to do it

1. State H_{0}: all k population means are equal, and H_{a}: at least two population means differ (never 'all means differ').
2. Assess ANOVA assumptions: independent errors within and across groups (supported by random sampling or assignment), approximate normality within each group (no severe skew or outliers), and comparable population variances (as a rough rule of thumb when each group has at least two observations, check that the largest sample SD is at most about twice the smallest).
3. Compute each group mean ȳ_{j} and the grand mean ȳ = [[Σ n_{j}ȳ_{j}|N]] (the overall average of all N observations, which equals the plain average of the group means whenever group sizes are equal), then compute SSB = Σ n_{j}(ȳ_{j} − ȳ)² and SSW = Σ Σ (y_{ij} − ȳ_{j})².
4. Divide by degrees of freedom: MSB = [[SSB|k − 1]] and MSW = [[SSW|N − k]], then form F = [[MSB|MSW]].
5. Find the right-tail p-value P(F_{k − 1, N − k} ≥ observed F) using statistical software or a calculator's F-distribution function, or compare observed F against a critical value from an F table for df_{1} = k − 1 and df_{2} = N − k; reject H_{0} if p ≤ α (equivalently observed F ≥ F_{crit}).
6. When you reject H_{0}, use statistical software to run a post-hoc multiple-comparison test (Tukey HSD for equal group sizes or Tukey-Kramer for unequal group sizes) to see which specific pairs of group means differ while keeping the overall Type I error rate at or below α.

## Table

```quarry-table
head:
- Source
- df
- Sum of Squares
- Mean Square
- F
rows:
- - Between groups
  - k − 1 = 2
  - SSB = 40
  - MSB = 20
  - F = 10.0
- - Within groups
  - N − k = 12
  - SSW = 24
  - MSW = 2
  - ""
- - Total
  - N − 1 = 14
  - SST = 64
  - ""
  - ""
```

## Worked example

```quarry-example
id: statistics/regression-and-anova/comparing-multiple-means-with-anova/example
title: One-way ANOVA across three soil blends
q: 'Fifteen equal garden plots are randomly assigned (5 each) to three soil blends (k = 3, N = 15). Yield lists (kg) are Blend A: [6, 8, 8, 8, 10], Blend B: [8, 10, 10, 10, 12], Blend C: [10, 12, 12, 12, 14]. Test H_{0}: μ_{A} = μ_{B} = μ_{C} at α = 0.05 (critical F_{2, 12} = 3.89).'
steps:
- do: 'Assess ANOVA assumptions: plots were randomly assigned to blends, though independent plot errors both within and across blends remain an assumption (shared soil, watering, or spatial effects could correlate neighboring plots); all three blends have sample standard deviation s = √{2} ≈ 1.41 (passing the twofold spread screening heuristic, though equal population variances remain an assumption with only n = 5 plots per blend), and the data are symmetric with no outliers so we proceed assuming approximate normality within each group.'
  because: One-way ANOVA requires independent observations, roughly equal group variances, and approximate normality within each group (especially important at small group sizes like n = 5).
- do: 'Compute group means and grand mean: ȳ_{A} = 8, ȳ_{B} = 10, ȳ_{C} = 12, so grand mean ȳ = 10.'
  because: Equal group sizes of 5 place the grand mean at the average of the three group means.
- do: 'Compute between-group sum of squares: SSB = 5(8 − 10)² + 5(10 − 10)² + 5(12 − 10)² = 20 + 0 + 20 = 40, with df_{B} = 3 − 1 = 2, so MSB = [[40|2]] = 20.'
  because: Weight each group mean's squared departure from the grand mean by its sample size n_{j} = 5.
- do: 'Compute within-group sum of squares: each group has squared deviations (−2)² + 0 + 0 + 0 + 2² = 8, so SSW = 8 + 8 + 8 = 24, df_{W} = 15 − 3 = 12, and MSW = [[24|12]] = 2.'
  because: Within-group spread measures noise around each group's own average (here all three groups have identical s = √{2}).
- do: Compute F = [[MSB|MSW]] = [[20|2]] = 10.0; since 10.0 > 3.89 (software gives right-tail p ≈ 0.0028 < 0.05 for F_{2, 12}), reject H_{0}.
  because: Between-group mean square is 10 times larger than within-group noise, giving convincing evidence that at least one soil blend has a different mean yield.
a: 'F = 10.0 (df_{1} = 2, df_{2} = 12), p ≈ 0.0028 < 0.05: reject H_{0}; convincing evidence that not all three soil blends have the same mean yield.'
check: 'Check SST = SSB + SSW: summing all 15 squared distances from grand mean 10 gives 16 + 4 + 4 + 4 + 0 + 4 + 0 + 0 + 0 + 4 + 0 + 4 + 4 + 4 + 16 = 64 = 40 + 24. Then verify the F-ratio, right-tail p-value, and decision: F = [[40/2|24/12]] = [[20|2]] = 10.0 > 3.89, and a calculator or software F-distribution function gives the right-tail probability P(F_{2, 12} ≥ 10.0) ≈ 0.0028 < 0.05, confirming both the reported p-value and rejection of H_{0}.'
```

## The trap

Writing H_{a}: 'all group means are different from each other' or claiming a significant F-test tells you which specific pair differs. Rejecting H_{0} provides statistical evidence that at least two population means differ; follow-up post-hoc tests (like Tukey HSD) are statistical procedures to decide which pairs show significant differences.

## Other ways to see it

```quarry-ways
- label: How within-group noise shifts the F-ratio
  text: 'ANOVA weighs between-group separation against within-group noise: keeping the exact same blend means (8, 10, 12, giving SSB = 40 and MSB = 20) while doubling every within-group deviation quadruples SSW from 24 to 96 (MSW = 8) and drops the ratio from F = 10 down to F = 2.5, below the α = 0.05 cutoff 3.89.'
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Between SS
        - SSB = 40, df=2
      - - Doubled noise
        - SSW = 96, df=12
      - - Mean squares
        - "20 vs 8"
      - - F-ratio
        - F = 20 ÷ 8 = 2.5
    caption: With the same group means (MSB = 20) but doubled within-group spread (SSW = 96, MSW = 8), F falls to 2.5 and no longer clears 3.89.
- label: Why ANOVA is a generalization of the two-sample t-test
  text: For k = 2 groups, one-way ANOVA has df_{B} = 1 and df_{W} = n_{1} + n_{2} − 2, and its F-statistic always equals the square of the pooled two-sample t-statistic (F = t²). Squaring folds both tails of t into the single upper tail of F, yielding the exact same two-sided p-value (equal population variances are what make both tests valid, not what makes them agree).
- label: One-way ANOVA as regression on group indicators
  text: One-way ANOVA is a special case of linear regression where the quantitative predictor x is replaced by 0/1 group-indicator variables. For the three soil blends (means 8, 10, and 12), coding x_{B} = 1 for Blend B (0 otherwise) and x_{C} = 1 for Blend C (0 otherwise) gives the least-squares fit ŷ = 8 + 2x_{B} + 4x_{C}, which predicts each plot's own group mean (8, 10, or 12). Under that fit, SSR equals SSB = 40, SSE equals SSW = 24, and the proportion of total yield variation explained by blend membership is R² = [[SSB|SST]] = [[40|64]] = [[5|8]] = 0.625 (62.5%).
```

## Common mistakes

```quarry-counter
- wrong: Had the blend ANOVA given F = 0.9 (p = 0.43), that would prove the three blends have equal mean yields.
  why: A large p-value means the data did not give strong evidence of a difference; small groups or wide within-group spread can hide real differences between population means.
  right: Conclude there is not enough evidence that the blend means differ, without claiming the means are equal.
- wrong: If three groups have different sample sizes (say 5, 8, and 7), one-way ANOVA cannot be used.
  why: One-way ANOVA works cleanly with unequal group sizes (using each group's n_{j} in SSB and df_{W} = N − k), though balanced sizes make it most robust to mild variance differences.
  right: Sum each group's n_{j}(ȳ_{j} − ȳ)² with total N = 5 + 8 + 7 = 20 and df_{W} = 20 − 3 = 17.
```

## Tips

- Check every ANOVA table's arithmetic in seconds: df_{B} + df_{W} = df_{T} = N − 1, and SSB + SSW = SST.
- Always check the two-number F degrees of freedom in order — numerator df_{B} = k − 1 first, denominator df_{W} = N − k second — and verify that sample standard deviations are roughly comparable across groups before trusting the F-test.

## Reminders

```quarry-remind
- skill: Two-sample t-tests
  text: A two-sample t-test compares two group means; one-way ANOVA extends that comparison to k ≥ 3 groups while holding overall Type I error at α.
- skill: Variance decomposition
  text: As with SST = SSR + SSE in regression, ANOVA splits total spread into between-group signal SSB and within-group noise SSW.
```

## Practice ladder

```quarry-ladder
- id: statistics/regression-and-anova/comparing-multiple-means-with-anova/ladder/rung-1-fwer-inflation
  title: 'Rung 1: why pairwise t-tests inflate Type I error across four groups'
  q: A researcher wants to compare k = 4 treatments. How many pairwise two-sample t-tests would be needed, and if each test ran independently under a true complete H_{0} with exact false-rejection probability α = 0.05, what would be the probability of at least one false rejection?
  steps:
  - do: 'Count the pairs: C(4, 2) = [[4 × 3|2]] = 6 pairwise tests.'
    because: Each unordered pair of the 4 treatments requires one two-sample t-test.
  - do: Under the independence assumption, P(at least one false rejection) = 1 − (1 − 0.05)^{6} = 1 − 0.95^{6} ≈ 1 − 0.7351 = 0.2649 (about 26.5%).
    because: All 6 independent tests must avoid a Type I error (probability 0.95^{6}) for zero false rejections to occur.
  a: "6 pairwise tests; under independence, P(at least one false rejection) = 1 − 0.95^{6} ≈ 0.265 (26.5%, over five times 5%)."
  check: "0.95^{2} = 0.9025, so 0.95^{6} = 0.9025^{3} ≈ 0.735092, and 1 − 0.735092 = 0.264908 ≈ 0.265, which also stays below the simple sum bound 6 × 0.05 = 0.30."
- id: statistics/regression-and-anova/comparing-multiple-means-with-anova/ladder/rung-2-complete-anova-table
  title: 'Rung 2: completing a partial ANOVA table and testing at α = 0.05'
  q: An experiment compares k = 4 fertilizers across N = 28 plots (assuming one-way ANOVA conditions of independent normal errors with equal group variances hold). Given SSB = 144 and SST = 336, find df_{B}, df_{W}, SSW, MSB, MSW, and F, and test at α = 0.05 (critical F_{3, 24} = 3.01).
  steps:
  - do: 'Find degrees of freedom and SSW: df_{B} = 4 − 1 = 3, df_{W} = 28 − 4 = 24, df_{T} = 27; SSW = 336 − 144 = 192.'
    because: df_{B} + df_{W} = 3 + 24 = 27 = N − 1, and SSB + SSW = SST.
  - do: 'Compute mean squares and F: MSB = [[144|3]] = 48, MSW = [[192|24]] = 8, and F = [[48|8]] = 6.0.'
    because: Divide each sum of squares by its own degrees of freedom, then divide MSB by MSW.
  - do: 'Compare F = 6.0 > 3.01 (software gives right-tail p ≈ 0.0034 < 0.05 for F_{3, 24}): reject H_{0}.'
    because: Observed F far exceeds the α = 0.05 critical threshold.
  a: 'df_{B} = 3, df_{W} = 24, SSW = 192, MSB = 48, MSW = 8, F = 6.0 > 3.01: reject H_{0}.'
  check: From k = 4 groups and N = 28 total observations, df_{B} = k − 1 = 3 and df_{W} = N − k = 24; then 3 × 48 = 144, 24 × 8 = 192, and 144 + 192 = 336 = SST, and independently forming F = [[144|192]] × [[24|3]] = [[3|4]] × 8 = 6.0 confirms F = 6.0 > 3.01 and rejection at α = 0.05.
```

## Flash cards

```quarry-flash
- id: statistics/regression-and-anova/comparing-multiple-means-with-anova/flash/anova-f-ratio
  q: How is the one-way ANOVA F-statistic computed from MSB and MSW?
  a: For k ≥ 2 and N > k, MSB = [[SSB|k − 1]] and MSW = [[SSW|N − k]]; when MSW > 0, F = [[MSB|MSW]].
- id: statistics/regression-and-anova/comparing-multiple-means-with-anova/flash/anova-ha
  q: What is the correct alternative hypothesis H_{a} in one-way ANOVA?
  a: At least two population means differ (NOT 'all means are different').
```
