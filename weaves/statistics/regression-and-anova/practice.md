---
id: fae37f72-af38-557b-ab19-8696ebbd555c
slug: practice
title: 'Regression and ANOVA: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: statistics/regression-and-anova
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Regression and ANOVA: practice

## Worked examples

```quarry-examples
- id: statistics/regression-and-anova/example/delivery-van-negative-regression
  title: Negative regression line and R² for delivery-van resale value
  q: 'For a sample of commercial delivery vans (linear scatter plot, observed age x from 1 to 11 years, resale value y in thousands of dollars): x̄ = 6, s_{x} = 2.5, ȳ = 28, s_{y} = 8, and r = −0.85. Find the regression line, R², and predicted value at 8 years.'
  steps:
  - do: Compute slope b_{1} = (−0.85) · [[8|2.5]] = −2.72 (predicted resale value is $2,720 lower for each additional year of age) and intercept b_{0} = 28 − (−2.72)(6) = 28 + 16.32 = 44.32 ($44,320).
    because: Scaling r by [[s_{y}|s_{x}]] converts the correlation into thousands of dollars per year, and subtracting a negative product in b_{0} = ȳ − b_{1}x̄ adds 16.32 to 28.
  - do: Compute R² = (−0.85)² = 0.7225 (72.25% of resale-value variation is explained by linear regression on age).
    because: In simple linear regression with an intercept, R² equals r².
  - do: 'Predict at x = 8: ŷ = 44.32 − 2.72(8) = 44.32 − 21.76 = 22.56 ($22,560).'
    because: Age x = 8 lies comfortably inside the observed range of 1 to 11 years.
  a: ŷ = 44.32 − 2.72x; R² = 72.25%; predicted value at 8 years is $22,560.
  check: At x̄ = 6, 44.32 − 2.72(6) = 28 = ȳ; at x = 8, z_{x} = [[8 − 6|2.5]] = +0.8 gives ŷ = 28 + (−0.85)(0.8)(8) = 22.56 ($22,560), matching 44.32 − 2.72(8) = 22.56; and 1 − R² = 1 − r² = (1 − 0.85)(1 + 0.85) = 0.15 × 1.85 = 0.2775, so R² = 1 − 0.2775 = 0.7225.
- id: statistics/regression-and-anova/example/slope-t-test-and-ci
  title: Testing and estimating a regression slope from n = 18 pairs
  q: 'A linear regression on n = 18 paired observations (satisfying LINE) produces slope b_{1} = 2.40 with SE_{b1} = 0.80. Test H_{0}: β_{1} = 0 vs H_{a}: β_{1} ≠ 0 at α = 0.05 and build a 95% CI for β_{1} (t^{*}_{16} = 2.120).'
  steps:
  - do: Compute df = 18 − 2 = 16 and t = [[2.40|0.80]] = +3.00; since |3.00| > 2.120 (two-sided p ≈ 0.0085 < 0.05), reject H_{0}.
    because: Simple linear regression uses df = n − 2 = 16 (losing 2 degrees of freedom for estimating intercept and slope); dividing b_{1} − 0 = 2.40 by SE_{b1} = 0.80 gives t = +3.00, and because |3.00| exceeds the two-sided α = 0.05 cutoff 2.120, we reject H_{0}.
  - do: 'Compute 95% CI: 2.40 ± 2.120(0.80) = 2.40 ± 1.696 = (0.704, 4.096).'
    because: Multiply t^{*}_{16} by SE_{b1} and add/subtract around b_{1} = 2.40.
  a: 't = +3.00 (df = 16, p ≈ 0.0085 < 0.05): reject H_{0}; 95% CI is (0.704, 4.096).'
  check: 'Check t, the p-value, and the interval endpoints: 3.00 × 0.80 = 2.40 recovers b_{1}; under the t_{16} distribution, the upper-tail probability beyond 3.00 is P(T_{16} ≥ 3.00) ≈ 0.004240, so doubling it for the two-sided test gives p = 2 · P(T_{16} ≥ 3.00) ≈ 0.00848 (rounding to 0.0085 < 0.05); the interval (0.704, 4.096) has midpoint [[0.704 + 4.096|2]] = 2.40 and half-width [[4.096 − 0.704|2]] = 1.696 = 2.120 × 0.80; and 0 sits below 0.704, matching the two-sided rejection at α = 0.05.'
- id: statistics/regression-and-anova/example/anova-teaching-formats
  title: One-way ANOVA across three teaching formats
  q: Thirty students are randomly split into k = 3 teaching formats (10 each), assuming one-way ANOVA conditions (independent normal errors with equal group variances) hold. Analysis yields SSB = 54 and SSW = 243. Compute F and test at α = 0.05 (critical F_{2, 27} = 3.35).
  steps:
  - do: 'Find degrees of freedom: df_{B} = 3 − 1 = 2 and df_{W} = 30 − 3 = 27.'
    because: k = 3 groups and N = 30 total students.
  - do: 'Compute mean squares and F: MSB = [[54|2]] = 27, MSW = [[243|27]] = 9, and F = [[27|9]] = 3.00.'
    because: Divide each sum of squares by its degrees of freedom, then divide MSB by MSW.
  - do: 'Compare F = 3.00 < 3.35 (software gives right-tail p ≈ 0.067 > 0.05 for F_{2, 27}): fail to reject H_{0}.'
    because: Observed F does not reach the 0.05 rejection cutoff, so evidence is not strong enough to claim mean scores differ across formats.
  a: 'F = 3.00 (df_{1} = 2, df_{2} = 27), p ≈ 0.067 > 0.05: fail to reject H_{0}.'
  check: "2 × 27 = 54 and 27 × 9 = 243 confirm both sums of squares, and 27 ÷ 9 = 3.00 confirms F = 3.00. Comparing F = 3.00 against the α = 0.05 critical value 3.35 already shows 3.00 < 3.35, and evaluating the right-tail F_{2, 27} distribution in statistical software or a calculator gives P(F_{2, 27} ≥ 3.00) ≈ 0.0666 > 0.05 (rounding to 0.067), confirming failure to reject H_{0}."
```

## Traps

```quarry-traps
- Concluding r = 0 means no relationship when the scatter plot actually follows a strong curved pattern.
- Swapping s_{x} and s_{y} in the slope formula b_{1} = r · [[s_{y}|s_{x}]], or interpreting correlation as slope.
- Extrapolating a regression line far beyond the observed x-values where the linear relationship has never been verified.
- Subtracting residuals backward as ŷ − y instead of observed minus predicted (y − ŷ).
- 'Checking R² without inspecting a residual plot and extreme x-values: a high R² can hide curvature or nonconstant spread in the residual plot, and an influential high-leverage point can sit at an extreme x-value with a small residual, so inspect extreme x-values and refit with and without any suspect point.'
- Claiming a significant one-way ANOVA F-test proves all group means differ rather than giving evidence that at least two population means differ.
```

## Quick checks

```quarry-quick
- id: statistics/regression-and-anova/quick/r-sign-slope
  q: In simple ordinary least-squares linear regression with an intercept, if the fitted line has slope b_{1} = −3.2 and R² = 0.64, what is Pearson correlation r?
  a: r = −0.80, because in simple ordinary least-squares regression with an intercept, R² = r² (so |r| = √{0.64} = 0.80) and r shares the sign of the slope b_{1}.
- id: statistics/regression-and-anova/quick/residual-compute
  q: A regression line predicts ŷ = 42 when actual observed y = 39. What is the residual e?
  a: e = −3, because e = y − ŷ = 39 − 42 = −3.
- id: statistics/regression-and-anova/quick/regression-df
  q: What are the degrees of freedom for the slope t-test in a simple linear regression with an intercept and n = 25 paired observations?
  a: df = 23, because simple linear regression with an intercept uses df = n − 2.
- id: statistics/regression-and-anova/quick/anova-df
  q: A one-way ANOVA compares k = 4 groups across N = 36 total observations. What are df_{B} and df_{W}?
  a: df_{B} = 3 (k − 1) and df_{W} = 32 (N − k).
- id: statistics/regression-and-anova/quick/f-from-ms
  q: If MSB = 36 and MSW = 12 in one-way ANOVA, what is F?
  a: F = 3.0, because F = [[MSB|MSW]] = [[36|12]] = 3.0.
- id: statistics/regression-and-anova/quick/post-hoc-need
  q: After rejecting H_{0} in a 4-group one-way ANOVA, what extra step tests which pairwise mean differences are statistically significant?
  a: Run a post-hoc multiple-comparison procedure such as classical Tukey HSD (when group sizes are equal) or the Tukey-Kramer extension (when group sizes are unequal), which controls the family-wise Type I error rate while testing all pairwise mean differences (it may identify zero, one, or several statistically significant pairs).
```
