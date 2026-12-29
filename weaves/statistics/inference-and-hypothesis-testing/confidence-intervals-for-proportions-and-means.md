---
id: "84abb271-d320-5c07-88d2-5d22903dc678"
slug: confidence-intervals-for-proportions-and-means
title: 'Confidence intervals: z and t models'
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: statistics/inference-and-hypothesis-testing/confidence-intervals-for-proportions-and-means
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Confidence intervals: z and t models

## In plain words

Picture tossing a ring around a random sample estimate to catch a fixed, unknown population target on the ground. Each new random sample supplies a new center, and when the standard error is estimated from the data (as in t-intervals and proportion z-intervals), the ring's width can change from sample to sample too, while the population value itself stays fixed. A **confidence interval** is that ring, giving a range of plausible values for the unknown target; the symmetric **z-intervals** and **t-intervals** taught in this lesson start at your sample estimate and extend left and right by one **margin of error** (other confidence intervals outside this lesson can be asymmetric). In a 95% confidence interval procedure, the ring width is chosen so the intended long-run capture rate across repeated random samples is 95% (exact under idealized conditions, and approximate for some procedures); the specific formulas for proportions and means, along with when each formula applies, are laid out in the rule below.

## Picture

```quarry-visual
kind: number_line
params:
  lo: 247.87
  hi: 256.13
  lo_closed: true
  hi_closed: true
  marks:
  - - 247.87
    - "247.87"
  - - 252
    - x̄ = 252
  - - 256.13
    - "256.13"
caption: "95% t-interval [247.87, 256.13] for mean coffee bag weight, centered at x̄ = 252 g with ME = 4.13 g."
```

![A number line with the interval \[247.87, 256.13\] marked, and a tick at 247.87, 252 and 256.13.](./assets/diagrams/confidence-intervals-for-proportions-and-means-picture-1.svg)

## Why it works

Because we usually do not know the true population proportion p or standard deviation σ, we substitute sample estimates p̂ or s to compute the standard error. For proportions, p̂(1 − p̂) determines the estimated variance directly so z^{*} gives an approximate interval once counts reach at least 10 successes and 10 failures. For independent observations from a normal population, knowing σ gives an exact z-interval using [[σ|√{n}]], whereas substituting random s in place of fixed σ makes the standardized sample mean follow Student's t-distribution exactly with df = n − 1, creating heavier tails and requiring a larger (and much larger at very small sample sizes, such as t^{*}_{1} ≈ 12.706 versus z^{*} ≈ 1.960 for 95% confidence at n = 2) multiplier t^{*} > z^{*} especially when n is small.

## The rule

**One-proportion z-interval** (nominal C% confidence, approximate coverage): p̂ ± z^{*} √{[[p̂(1 − p̂)|n]]}, requiring a random sample with independent observations (or n ≤ 10% of the population as a rule of thumb when sampling without replacement) and large success-failure counts (np̂ ≥ 10 and n(1 − p̂) ≥ 10); when a sample takes a large fraction of a finite population, a finite-population correction adjusts the standard error but does not by itself justify a normal approximation (for example, sampling 99 of 100 people when exactly 50 have the trait yields only two possible sample proportions, 49/99 and 50/99, even though both observed counts exceed 10). **One-mean z-interval (known σ)**: x̄ ± z^{*} · [[σ|√{n}]], used only when the population standard deviation σ is known; it has exact C% coverage for independent observations from a normal population, and approximate C% coverage when observations are independent (or sampled without replacement under the 10% condition) and either the population is roughly normal or the sample is large enough for a population with finite, positive variance for the normal approximation to hold closely. **One-mean t-interval (unknown σ)**: requiring n ≥ 2 (so s and df = n − 1 ≥ 1 are defined) and s > 0 for a well-defined t statistic, x̄ ± t^{*}_{df} · [[s|√{n}]] with df = n − 1, which has exact C% coverage for n ≥ 2 independent observations from a normal population with positive variance σ² > 0; for approximate C% coverage, observations must be independent (or sampled without replacement under the 10% condition, which supports treating draws as approximately independent) and either the population is roughly normal or the sample is large enough for a population with finite, positive variance (even if skewed) for coverage to approach the nominal level (severe skew or outliers can make the approximation poor at smaller sample sizes). **Sample size for proportion ME**: n ≥ ([[z^{*}|ME]])² p^{*}(1 − p^{*}) (round up to the least integer that meets the bound). This bounds the planning margin of error evaluated at p^{*}; if p^{*} is a prior estimate, the realized z-interval half-width (margin of error) after sampling can still exceed ME if p̂(1 − p̂) > p^{*}(1 − p^{*}), whereas choosing p^{*} = 0.5 guarantees a worst-case bound of at most ME on the half-width (and at most 2 · ME on the full interval width) because p̂(1 − p̂) ≤ 0.25.

## How to do it

1. Identify the parameter and whether σ is known: proportion p or mean μ with known σ uses z^{*}, while mean μ with unknown σ (the usual case) uses t^{*} with df = n − 1.
2. Check conditions: random sample with independent draws (or the 10% rule of thumb when sampling without replacement), and either np̂ ≥ 10 and n(1 − p̂) ≥ 10 (for p) or, for μ, a roughly normal population (especially at small n, checking the sample for severe skew or outliers) or, for a population with finite, positive variance, a sample large enough for approximate z or t coverage (severe skew or outliers can require a much larger sample).
3. Read the critical value from a t-table (such as the reference table below) or statistical software: match the confidence level C% column (which leaves [[1 − C/100|2]] in each tail, so C = 95 leaves 0.025, or 2.5%, per tail) with the row for df = n − 1 (or the ∞ row for z^{*}: 1.645 for 90%, 1.960 for 95%, 2.576 for 99%). For example, for the n = 25 coffee bags at 95% confidence, go to row df = 25 − 1 = 24 and the 95% CI column to read t^{*}_{24} = 2.064.
4. Compute SE and Margin of Error ME = (critical value) × SE, then form estimate ± ME.
5. Interpret properly: 'We are C% confident that the interval [L, U] captures the true population [parameter in context].'

## Table

```quarry-table
head:
- Degrees of freedom (df)
- "90% CI / 1-sided α = 0.05"
- "95% CI / 2-sided α = 0.05"
- "99% CI / 2-sided α = 0.01"
rows:
- - "5"
  - "2.015"
  - "2.571"
  - "4.032"
- - "8"
  - "1.860"
  - "2.306"
  - "3.355"
- - "10"
  - "1.812"
  - "2.228"
  - "3.169"
- - "15"
  - "1.753"
  - "2.131"
  - "2.947"
- - "24"
  - "1.711"
  - "2.064"
  - "2.797"
- - "63"
  - "1.669"
  - "1.998"
  - "2.656"
- - ∞ (z*)
  - "1.645"
  - "1.960"
  - "2.576"
```

## Worked example

```quarry-example
id: statistics/inference-and-hypothesis-testing/confidence-intervals-for-proportions-and-means/example
title: "95% confidence interval for transit ridership"
q: In a random survey of n = 400 commuters from a city of 500,000 commuters (well over 10 × 400), 240 use public transit at least once a week. Build and interpret a 95% confidence interval for the true proportion p of all city commuters who use public transit at least once a week.
steps:
- do: 'Compute the point estimate: p̂ = [[240|400]] = 0.60, and verify conditions: random sample with 400 ≤ 10% of 500,000 commuters (supporting the unadjusted SE), and 240 ≥ 10 successes and 160 ≥ 10 failures.'
  because: Random sampling under the 10% condition supports the unadjusted SE formula, and both observed counts exceed 10, supporting the large-sample z-interval.
- do: 'Compute standard error: SE = √{[[0.60(0.40)|400]]} = √{[[0.24|400]]} = √{0.0006} ≈ 0.0245.'
  because: Substitute p̂ = 0.60 and 1 − p̂ = 0.40 into the standard error formula.
- do: 'Multiply by z^{*} = 1.96 for 95% confidence: ME = 1.96 × 0.02449 ≈ 0.048.'
  because: "95% of standard normal values lie within ±1.96."
- do: 'Form the interval: 0.60 ± 0.048 = [0.552, 0.648], or 55.2% to 64.8%.'
  because: Subtract and add the margin of error around p̂ = 0.60.
a: '[0.552, 0.648]: we are 95% confident that between 55.2% and 64.8% of all city commuters use public transit weekly.'
check: 'Verify the margin of error from the survey data: 1.96√{[[0.60 × 0.40|400]]} = 1.96√{0.0006} ≈ 0.0480; then check midpoint [[0.552 + 0.648|2]] = 0.600 and half-width [[0.648 − 0.552|2]] = 0.048.'
```

## The trap

Saying 'there is a 95% probability that μ lies inside [247.87, 256.13]' or '95% of individual coffee bags weigh between 247.87 g and 256.13 g'. The true parameter μ is fixed (either inside or outside this one interval), and the interval estimates the population MEAN, never individual items.

## Other ways to see it

```quarry-ways
- label: As a four-step assembly line
  text: 'The usual z- and t-based confidence intervals snap together from the same four tiles: point estimate, standard error, critical multiplier, and final endpoints.'
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Estimate
        - x̄ = 252 g
      - - Std error
        - SE = 2.0 g
      - - Critical t*
        - t* = 2.064
      - - "95% CI"
        - "252 ± 4.13 g"
    caption: Four-step recipe turning sample statistics into a 95% t confidence interval.
- label: The precision-versus-confidence trade-off
  text: Raising the nominal confidence level from 90% to 99% widens the interval (bigger critical value) at the cost of less precision. Holding the spread estimate (s or √{p̂(1 − p̂)}) fixed, raising sample size n shrinks SE (and t^{*} for means), giving a narrower interval at the same nominal confidence level (for discrete one-proportion z-intervals, actual coverage can still oscillate slightly with n).
- label: Why t replaces z for sample means
  text: 'When σ is unknown, replacing it with the sample standard deviation s puts a random quantity in the denominator: in samples where s happens to underestimate σ, the ratio [[x̄ − μ|s/√{n}]] stretches farther into the tails than [[x̄ − μ|σ/√{n}]] would. As a mathematical result of independent normal sampling with σ > 0 (where the standardized mean Z = [[x̄ − μ|σ/√{n}]] and sample variance s² are statistically independent), the ratio [[Z|s/σ]] = [[x̄ − μ|s/√{n}]] follows an exact **t-distribution** with df = n − 1, which has heavier tails than the standard normal z-curve and therefore needs a larger critical value t^{*}_{df} > z^{*} (especially at small n; as df grows, t_{df} approaches N(0, 1)).'
```

## Common mistakes

```quarry-counter
- wrong: When σ is unknown and n = 16, use z^{*} = 1.96 for a 95% confidence interval for the mean.
  why: Estimating σ with the sample standard deviation s adds extra uncertainty, giving heavier tails than the standard normal distribution.
  right: Use t^{*}_{15} = 2.131 from the t-distribution with df = n − 1 = 15.
- wrong: If the sample-size formula gives n = 600.25, round to the nearest whole number n = 600.
  why: When planning for a margin-of-error ceiling of ME = 0.04, rounding down to n = 600 leaves the margin of error slightly above 0.04.
  right: 'Round sample-size requirements UP to the least integer greater than or equal to the bound (the ceiling): here ⌈600.25⌉ = 601.'
```

## Tips

- When planning a survey, cutting a target proportion margin of error in half multiplies the unrounded sample-size bound by 4: at 95% confidence with conservative p^{*} = 0.50, tightening ME from 0.04 to 0.02 raises the required sample size from 601 to 2,401.
- Check that your final symmetric interval [L, U] is centered at your point estimate (midpoint [[L + U|2]]) and that you used z^{*} for a proportion (or a mean with known σ) and t^{*}_{n − 1} for a mean with unknown σ.

## Reminders

```quarry-remind
- skill: Sampling distributions and SE
  text: For standard z- and t-based confidence intervals, the margin of error is a critical multiplier times the standard error from the previous lesson.
```

## Practice ladder

```quarry-ladder
- id: statistics/inference-and-hypothesis-testing/confidence-intervals-for-proportions-and-means/ladder/rung-1-one-mean-t-ci
  title: 'Rung 1: 95% t-interval for mean coffee bag weight'
  q: From a production lot of 1,000 coffee bags, a roaster randomly selects and weighs n = 25 bags without replacement (no outliers, roughly symmetric), finding x̄ = 252 g and s = 10 g. Using t^{*}_{24} = 2.064, build a 95% confidence interval for μ.
  steps:
  - do: 'Check conditions: random sample with 25 ≤ 10% of 1,000 bags supporting approximate independence; exact t inference assumes independent normal observations, and at n = 25 the adequacy of the t approximation for nonnormal data depends on the distribution (here the roughly symmetric sample with no outliers shows no obvious departure from normality, supporting the approximation without proving normality). Then compute df = 25 − 1 = 24 and standard error SE = [[10|√{25}]] = [[10|5]] = 2.0 g.'
    because: Unknown σ calls for the t-distribution with df = n − 1 (exact under independent normal observations and reasonable here given the symmetric, outlier-free sample at n = 25), and dividing sample SD s = 10 g by √{25} = 5 converts individual bag spread into the estimated standard error of the sample mean x̄.
  - do: Compute ME = 2.064 × 2.0 = 4.128 g, giving 252 ± 4.13 = [247.87, 256.13] g.
    because: Multiply t^{*} by SE and add/subtract around x̄ = 252.
  a: '[247.87, 256.13] g: 95% confident the true mean bag weight lies in this range.'
  check: 'Check the arithmetic: 2.064 × 2.0 = 4.128, and 252 ± 4.128 = [247.872, 256.128], which rounds to [247.87, 256.13] (midpoint [[247.87 + 256.13|2]] = 252.00).'
- id: statistics/inference-and-hypothesis-testing/confidence-intervals-for-proportions-and-means/ladder/rung-2-sample-size-planning
  title: 'Rung 2: choosing sample size for a target margin of error'
  q: Assuming independent draws (or sampling without replacement from a population large enough to use the unadjusted formula), how many voters must you randomly sample to achieve a nominal margin-of-error target of ME = 0.04 at 95% confidence (z^{*} = 1.96) when no prior estimate of p is available?
  steps:
  - do: Use conservative p^{*} = 0.50 (which maximizes p^{*}(1 − p^{*}) = 0.25) in n ≥ ([[1.96|0.04]])² (0.25).
    because: p(1 − p) peaks at p = 0.5, which bounds the nominal planning margin ME = z^{*}√{[[p^{*}(1 − p^{*})|n]]} ≤ 0.04 (actual one-proportion z-interval coverage can still drop below 95% if true p is very close to 0 or 1 where success-failure counts fail).
  - do: Compute [[1.96|0.04]] = 49, then 49² × 0.25 = 2,401 × 0.25 = 600.25, and round UP to n = 601.
    because: Only an integer at or above 600.25 yields a margin of error at or below 0.04.
  a: At least n = 601 voters.
  check: At n = 601, 1.96 × √{[[0.25|601]]} ≈ 0.03998 ≤ 0.04, whereas at n = 600 it is 0.04001 > 0.04.
```

## Flash cards

```quarry-flash
- id: statistics/inference-and-hypothesis-testing/confidence-intervals-for-proportions-and-means/flash/t-vs-z
  q: When should you use a t-interval instead of a z-interval for a population mean?
  a: Use a one-sample t-interval (x̄ ± t^{*}_{n − 1} · [[s|√{n}]]) when σ is unknown and estimated by s, and use a one-sample z-interval (x̄ ± z^{*} · [[σ|√{n}]]) only when σ is known; both require independent or approximately independent random observations (such as meeting the 10% condition when sampling without replacement) and either a roughly normal population or, for a population with finite positive variance, a sample large enough for the approximation to reach approximately nominal coverage (severe skew or outliers require a larger sample size rather than making the approximation impossible).
- id: statistics/inference-and-hypothesis-testing/confidence-intervals-for-proportions-and-means/flash/95-meaning
  q: What does '95% confidence' refer to?
  a: 'The nominal long-run capture rate of the procedure: when the model conditions hold, about 95% of random samples yield an interval that captures the true population parameter (exact for the usual one-sample t-interval on independent draws from a normal population, and approximate when sampling without replacement from a finite population or using the large-sample proportion z-interval).'
```
