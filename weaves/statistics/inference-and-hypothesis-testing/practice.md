---
id: "30708146-5988-551a-a8ff-59b9210dcf97"
slug: practice
title: 'Inference and hypothesis testing: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: statistics/inference-and-hypothesis-testing
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Inference and hypothesis testing: practice

## Worked examples

```quarry-examples
- id: statistics/inference-and-hypothesis-testing/example/ninety-percent-proportion-ci
  title: "90% confidence interval for app renewal rate"
  q: Out of n = 100 randomly sampled trial subscribers from a pool of 5,000 trial subscribers, 36 renewed (p̂ = 0.36). Compute a 90% confidence interval for the true renewal rate using z^{*} = 1.645.
  steps:
  - do: 'Verify conditions: random sample with 100 ≤ 0.10(5,000) = 500 (10% condition met), and counts 36 ≥ 10 renewals and 64 ≥ 10 non-renewals; compute SE = √{[[0.36(0.64)|100]]} = [[0.48|10]] = 0.048.'
    because: Sampling at most 10% of the 5,000-subscriber pool keeps dependence from sampling without replacement small enough to use the unadjusted standard error, and observing at least 10 renewals and 10 non-renewals checks that both outcomes are sufficiently common in the sample counts so a normal approximation is reasonable; then √{0.36} = 0.6 and √{0.64} = 0.8 give 0.6 × 0.8 = 0.48.
  - do: Compute ME = 1.645 × 0.048 = 0.07896 ≈ 0.079, giving 0.36 ± 0.079 = [0.281, 0.439].
    because: Multiply z^{*} by SE and form p̂ ± ME.
  a: '[0.281, 0.439], or 28.1% to 43.9%.'
  check: 'Verify the margin of error from the sample: 1.645√{[[0.36 × 0.64|100]]} = 1.645 × 0.048 = 0.07896 (rounds to 0.079); then check the rounded endpoints via midpoint [[0.281 + 0.439|2]] = 0.360 and half-width [[0.439 − 0.281|2]] = 0.079.'
- id: statistics/inference-and-hypothesis-testing/example/two-sided-proportion-test
  title: Two-sided z-test for coin fairness
  q: 'In n = 400 independent flips of a novelty coin, 224 land heads (p̂ = 0.56). Test H_{0}: p = 0.50 vs H_{a}: p ≠ 0.50 at α = 0.05.'
  steps:
  - do: Check np_{0} = 200 ≥ 10 and n(1 − p_{0}) = 200 ≥ 10; compute SE_{0} = √{[[0.50(0.50)|400]]} = [[0.50|20]] = 0.025.
    because: At p_{0} = 0.50 the null binomial distribution of the head count is already exactly symmetric for every n, and having large expected counts (200 heads and 200 tails, well above 10) keeps the distribution far from the 0 and 400 endpoints and supports approximating the discrete distribution of p̂ with a continuous normal curve; SE_{0} uses null p_{0} = 0.50 because the test evaluates probabilities assuming H_{0} is true.
  - do: Compute z = [[0.56 − 0.50|0.025]] = [[0.06|0.025]] = +2.40; since |2.40| > 1.96 (and a standard normal table or calculator gives two-sided p = 2 · P(Z ≥ 2.40) ≈ 0.0164 < 0.05), reject H_{0}.
    because: Two-sided H_{a} doubles the upper-tail probability beyond |z| = 2.40 and rejects at α = 0.05 whenever |z| ≥ Φ⁻¹(0.975) ≈ 1.95996 (rounded to 1.96 in standard tables).
  a: 'z = +2.40, p ≈ 0.0164 < 0.05: reject H_{0}; convincing evidence that the coin is not fair.'
  check: "2.40 × 0.025 = 0.06 = 0.56 − 0.50 confirms z = +2.40; |2.40| > 1.96 confirms rejection at α = 0.05, and doubling the standard normal upper-tail area P(Z ≥ 2.40) ≈ 0.008198 gives two-sided p = 2 · P(Z ≥ 2.40) ≈ 0.016395, which rounds to 0.0164."
- id: statistics/inference-and-hypothesis-testing/example/chi-square-homogeneity-libraries
  title: Chi-square test of homogeneity across two campus libraries
  q: 'Independent simple random samples of 120 visitors each are drawn without replacement from North Library (population 30,000 visitors; counts: Quiet 72, Group 30, Media 18) and South Library (population 25,000 visitors; counts: Quiet 48, Group 50, Media 22). Test whether study-space distributions are homogeneous at α = 0.05 (critical χ²_{2} = 5.991).'
  steps:
  - do: 'Check conditions and compute expected counts: the two random samples are independent, and 120 ≤ 10% of 30,000 (3,000) and 120 ≤ 10% of 25,000 (2,500) support approximate within-sample independence. Column totals are Quiet 120, Group 80, Media 40 (grand total 240), so expected counts per library are Quiet [[120 × 120|240]] = 60, Group [[120 × 80|240]] = 40, and Media [[120 × 40|240]] = 20 (all ≥ 5).'
    because: Between-sample independence, the 10% guideline, raw counts, and all expected counts ≥ 5 support the chi-square approximation; equal sample sizes split every column total evenly.
  - do: 'Sum [[(O − E)²|E]]: North gives [[12²|60]] + [[(−10)²|40]] + [[(−2)²|20]] = 2.4 + 2.5 + 0.2 = 5.1; South gives [[(−12)²|60]] + [[10²|40]] + [[2²|20]] = 5.1; total χ² = 10.2 with df = (2 − 1)(3 − 1) = 2.'
    because: Each library's deviations are equal in magnitude and opposite in sign, doubling the 5.1 contribution.
  - do: 'Compare 10.2 > 5.991 from the χ² table (and 10.2 > 9.210 at α = 0.01; software χ²_{2} upper-tail area p ≈ 0.0061 < 0.05): reject H_{0}.'
    because: At df = 2, 5.991 marks the upper 5% cutoff and 9.210 marks the upper 1% cutoff, placing χ² = 10.2 well inside the rejection region.
  a: 'χ² = 10.2 (df = 2), χ² > 5.991 (p ≈ 0.0061 < 0.05): reject H_{0}; study-space preferences differ between the two libraries.'
  check: Recomputing directly gives 2 × ([[144|60]] + [[100|40]] + [[4|20]]) = 2 × (2.4 + 2.5 + 0.2) = 10.2 exactly. In the χ² reference table at df = 2, 10.2 exceeds both the α = 0.05 cutoff (5.991) and the α = 0.01 cutoff (9.210), confirming p < 0.01 < 0.05 (software χ²_{2} tail area ≈ 0.0061) and rejection of H_{0}.
```

## Traps

```quarry-traps
- Using individual standard deviation σ instead of standard error [[σ|√{n}]] when working with sample means x̄.
- Claiming a 95% confidence interval contains 95% of individual observations or gives a 95% probability for a fixed parameter.
- Interpreting the p-value as P(H_{0} is true | data) instead of the probability of obtaining a test statistic at least as extreme as observed under the test's null reference distribution (in the direction specified by the alternative).
- Concluding 'H_{0} is proven true' when failing to reject H_{0} instead of noting insufficient evidence against H_{0}.
- Using an independent two-sample t-test on matched-pairs data, which ignores the paired design and can violate between-sample independence when measurements within a pair are correlated; for independent pairs with positive within-pair covariance, the paired mean difference has a smaller true variance than independent samples of the same sizes and marginal variances, though a power gain is not guaranteed compared with pooled two-sample degrees of freedom (2n − 2) or Welch degrees of freedom (which exceed n − 1 whenever both sample variances are positive) because pairing uses n − 1 degrees of freedom (whereas the conservative by-hand two-sample bound min(n − 1, n − 1) = n − 1 uses the same degrees of freedom as the paired test).
- Plugging percentages into the chi-square formula instead of raw counts, or using n − 1 instead of category degrees of freedom.
```

## Quick checks

```quarry-quick
- id: statistics/inference-and-hypothesis-testing/quick/se-scaling
  q: If a population has σ = 30 and you take n = 25 independent random draws, what is the standard error of x̄?
  a: "6, because independent draws give SE(x̄) = [[30|√{25}]] = [[30|5]] = 6 (and the same value serves as an approximation for a simple random sample without replacement from a population of at least 250 items)."
- id: statistics/inference-and-hypothesis-testing/quick/ci-width
  q: Holding the same procedure and standard error fixed, does increasing confidence from 90% to 99% make a z- or t-confidence interval wider or narrower?
  a: 'Wider: when the same procedure and standard error are held fixed, raising confidence from 90% to 99% uses a larger critical value, which increases the margin of error and widens the interval.'
- id: statistics/inference-and-hypothesis-testing/quick/p-decision
  q: A test produces p-value = 0.031 at significance level α = 0.05. What is the decision?
  a: Reject H_{0}, because 0.031 ≤ 0.05.
- id: statistics/inference-and-hypothesis-testing/quick/type-i-prob
  q: If H_{0} is true and you run a valid level-0.01 test (α = 0.01), what upper bound applies to the probability of committing a Type I error?
  a: At most 0.01 (1%) at every null parameter value for a valid level-0.01 test, meaning the test's size (the supremum of its rejection probabilities over all null parameter values) is at most 0.01. A conservative or discrete test can have size strictly below 0.01 (staying below 0.01 at every null parameter value). By contrast, a test with exact size 0.01 has a supremum equal to 0.01 (so the Type I error probability equals 0.01 for a simple null, while for a composite null the probability at a specific interior null value can be strictly below 0.01).
- id: statistics/inference-and-hypothesis-testing/quick/paired-df
  q: Twelve volunteers are measured before and after a sleep workshop. What are the degrees of freedom for a paired t-test?
  a: df = 11, because n = 12 pairs gives n − 1 = 11.
- id: statistics/inference-and-hypothesis-testing/quick/chi-square-df
  q: What are the degrees of freedom for a chi-square test of independence on a 3-row by 4-column table?
  a: df = 6, because (3 − 1)(4 − 1) = 2 × 3 = 6.
```
