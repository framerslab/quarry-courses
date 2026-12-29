---
id: d322e358-8167-5593-8852-41c376515dab
slug: uniform-normal-distributions-and-z-scores
title: Uniform, normal models and z-scores
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: statistics/probability-and-random-variables/uniform-normal-distributions-and-z-scores
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Uniform, normal models and z-scores

## In plain words

The **continuous random variables** taught here take values across an interval and have a probability density curve (PDF), so probability equals **area** under the PDF rather than positive probability at a single point. A rider whose arrival time is uniformly distributed across a 12-minute shuttle cycle has a waiting time modeled by a flat **uniform distribution** over [0, 12], while a symmetric bell-shaped **normal distribution** (centered at μ with spread σ) may fit a battery lifetime distribution, with more observations making the underlying shape easier to see. Converting any value into a **z-score** counts how many standard deviations it sits from the mean: the **Empirical Rule** gives quick approximations (about 68%, 95%, and 99.7%) at 1, 2, and 3 standard deviations, and the standard normal table in this lesson gives cumulative probabilities for listed z-scores from −2 to +2 (while full tables or software handle other cutoffs and percentiles).

## Picture

```quarry-visual
kind: number_line
params:
  lo: -2
  hi: 2
  lo_closed: true
  hi_closed: true
  marks:
  - - -3
    - −3σ
  - - -2
    - −2σ
  - - -1
    - −1σ
  - - 0
    - μ
  - - 1
    - "+1σ"
  - - 2
    - "+2σ"
  - - 3
    - "+3σ"
caption: 'Empirical Rule ruler for a normal distribution: about 68% (approximately 68.27%) of the area falls within ±1σ, about 95% (approximately 95.45%) within ±2σ (shaded), and about 99.7% (approximately 99.73%) within ±3σ.'
```

![A number line with the interval \[−2, 2\] marked, and a tick at −3, −2, −1, 0, 1, 2 and 3.](./assets/diagrams/uniform-normal-distributions-and-z-scores-picture-1.svg)

## Why it works

For the density models taught here (such as uniform and normal distributions), probability is measured by the area under the density curve (whose total area is 1) over an interval [c, d] or a union of intervals (such as [0, 1] ∪ [2, 3]); a single exact point x = c has zero width and therefore zero area under the density curve, giving P(X = c) = 0, and any region where the density is zero has probability 0. Because every normal curve has the exact same bell shape once centered by subtracting μ and scaled by dividing by σ, converting to z = [[x − μ|σ]] collapses every normal distribution onto one universal standard normal curve N(0, 1).

## The rule

**Uniform[a, b]** (for a < b): height = [[1|b − a]] on [a, b] (0 outside), and for a ≤ c ≤ d ≤ b, P(c ≤ X ≤ d) = [[d − c|b − a]]. **Normal N(μ, σ)** (for σ > 0): **z-score** z = [[x − μ|σ]] and inverse x = μ + zσ. **Empirical Rule**: about 68% within μ ± 1σ, 95% within μ ± 2σ, and 99.7% within μ ± 3σ. Standard normal tables vary by layout (some list left-tail areas P(Z ≤ z), others list upper-tail areas P(Z ≥ z) or central areas between 0 and z); when a table lists left-tail areas P(Z ≤ z), the right-tail area is 1 − P(Z ≤ z).

## How to do it

1. Sketch the interval and identify the model: a constant density on [a, b] specifies a Uniform[a, b] model; use a Normal(μ, σ) model when the problem specifies normality or when there is evidence that a normal curve fits the data (a symmetric bell shape alone does not guarantee normality).
2. For a Uniform[a, b] interval [c, d] inside [a, b] (so a ≤ c ≤ d ≤ b), compute width divided by total span: [[d − c|b − a]].
3. For a Normal probability, standardize each boundary with z = [[x − μ|σ]] and mark whether you need left area, right area (1 − left area), or between area.
4. Use the Empirical Rule (about 68%, 95%, and 99.7%) for bands extending 1, 2, or 3 standard deviations from the mean (at z = 0, normal symmetry gives P(Z ≤ 0) = P(Z ≥ 0) = 0.50 exactly), or read the left-tail area P(Z ≤ z) from a standard normal table (such as the reference table below) or statistical calculator: subtract from 1 for a right-tail area, and subtract the lower boundary's left-tail area from the upper boundary's left-tail area for a between-area P(z_{1} ≤ Z ≤ z_{2}) = P(Z ≤ z_{2}) − P(Z ≤ z_{1}).
5. For an inverse-normal problem (given a left-tail percentile, find x), locate the target left-tail area inside the standard normal table to read its matching z-score (when a target area lies within the table's listed range but has no exact match, pick the nearest entry for an approximate z-score; when the target lies outside the table's range or higher precision is needed, use a fuller table or an inverse-normal calculator, since an abbreviated table stopping at z = 2 would badly underestimate the 99.99th percentile z ≈ 3.719), then compute x = μ + zσ.

## Table

```quarry-table
head:
- z-score
- Left-tail area P(Z ≤ z)
- Right-tail area P(Z ≥ z)
rows:
- - −2.00
  - "0.0228"
  - "0.9772"
- - −1.96
  - "0.0250"
  - "0.9750"
- - −1.645
  - "0.0500"
  - "0.9500"
- - −1.00
  - "0.1587"
  - "0.8413"
- - "0.00"
  - "0.5000"
  - "0.5000"
- - "+1.00"
  - "0.8413"
  - "0.1587"
- - "+1.28"
  - "0.8997"
  - "0.1003"
- - "+1.645"
  - "0.9500"
  - "0.0500"
- - "+1.96"
  - "0.9750"
  - "0.0250"
- - "+2.00"
  - "0.9772"
  - "0.0228"
```

## Worked example

```quarry-example
id: statistics/probability-and-random-variables/uniform-normal-distributions-and-z-scores/example
title: Comparing two battery models with z-scores and the Empirical Rule
q: 'Model A battery life follows N(μ = 500, σ = 40) minutes, and Model B follows N(μ = 620, σ = 50) minutes. (a) What percent of Model A batteries last longer than 580 minutes? (b) Which stands out further above its model''s average: a Model A unit lasting 580 minutes or a Model B unit lasting 695 minutes?'
steps:
- do: 'Compute Model A''s z-score for x = 580: z_{A} = [[580 − 500|40]] = [[80|40]] = +2.0.'
  because: Subtracting the mean of 500 gives a distance of 80 minutes above the mean, and dividing by 40 minutes per standard deviation converts that distance into standard deviations.
- do: 'Apply the Empirical Rule estimate: about 95% lies within ±2σ (420 to 580), leaving about 5% split equally across both tails, or about 2.5% above 580 minutes (a four-decimal standard normal table gives 0.0228, or about 2.28%; more precisely, about 2.275%).'
  because: Normal symmetry splits the Empirical Rule's approximate outside 5% evenly into about 2.5% in each tail, which is a quick estimate of the normal upper tail above z = +2.0 (approximately 2.275%, rounded to 0.0228 or 2.28% in a four-decimal table).
- do: 'Compute Model B''s z-score for x = 695: z_{B} = [[695 − 620|50]] = [[75|50]] = +1.5.'
  because: Standardizing puts both batteries onto the same standard-deviation scale.
- do: 'Compare z-scores: +2.0 > +1.5, so the 580-minute Model A battery stands out further above its peers than the 695-minute Model B battery.'
  because: Because both battery models follow normal distributions, standardizing puts both on the same N(0, 1) curve, where a larger z-score always corresponds to a higher percentile rank (across distributions of different shapes, a larger z-score need not mean a higher percentile).
a: |-
  (a) About 2.5% by the Empirical Rule estimate, or about 2.28% (0.0228) from a standard normal table.
  (b) The Model A battery (z = +2.0) stands out further above average than the Model B battery (z = +1.5).
check: 'For (a): checking the Empirical Rule''s 2.5% estimate against the standard normal table at z = +2.00 gives P(Z ≥ 2.00) ≈ 0.0228 (about 2.28%), confirming 2.5% as a close rule-of-thumb approximation. For (b): reverse both z-scores: 500 + 2.0(40) = 580 and 620 + 1.5(50) = 620 + 75 = 695.'
```

## The trap

Reading the left-tail area P(Z ≤ z) directly from a standard normal table when the question asks for 'greater than' (right tail, which equals 1 − P(Z ≤ z)), or applying the Empirical Rule (68%, 95%, and 99.7%) to strongly skewed data where the normal curve does not fit.

## Other ways to see it

```quarry-ways
- label: Uniform PDF as a flat area
  text: On Uniform[0, 10], the density sits flat at height [[1|10]] = 0.1 inside [0, 10] and 0 outside, so total area equals 10 × 0.1 = 1. For any interval, its probability is the width of its overlap with [0, 10] times 0.1 (for example, P(9 ≤ X ≤ 11) = (10 − 9) × 0.1 = 0.1 because only [9, 10] lies inside the support).
  visual:
    kind: graph
    params:
      fn: line
      m: 0
      c: 0.1
      xr:
      - 0
      - 10
      yr:
      - 0
      - 0.2
      points:
      - - 2
        - 0.1
        - c = 2
      - - 7
        - 0.1
        - d = 7
    caption: 'Flat Uniform[0, 10] density at height 0.1: the slice from 2 to 7 covers area 5 × 0.1 = 0.5.'
- label: Why P(X = 580) = 0 continuously
  text: For any continuous distribution, the cumulative distribution function P(X ≤ x) is continuous at 580, so it has no jump there. That means P(X = 580) = 0, which makes P(X > 580) and P(X ≥ 580) identical. When the distribution also has a probability density curve (such as a uniform or normal model), you can picture this geometrically as a vertical line segment at x = 580 having width 0 and therefore area 0.
- label: Reading z-scores forward and backward
  text: 'Forward (value to area): a battery with z = +1.96 has left-tail area P(Z ≤ 1.96) ≈ 0.9750 in the standard normal table, so the right-tail probability of lasting longer is 1 − 0.9750 = 0.0250 (2.5%). Backward (percentile to value): for the 90th percentile (left-tail area about 0.90), match 0.8997 in the table to z = +1.28, then stretch and shift with x = μ + zσ.'
```

## Common mistakes

```quarry-counter
- wrong: Because 95% lies within ±2σ, 5% of a normal distribution lies above +2σ.
  why: The Empirical Rule's approximate outside 5% is split across BOTH tails (about 2.5% below −2σ and about 2.5% above +2σ).
  right: By the Empirical Rule, about 2.5% lies in the upper tail above μ + 2σ (the standard normal table gives 0.0228, or about 2.28%).
- wrong: A probability density curve can never rise above y = 1.
  why: Total AREA under the PDF must equal 1, not the height; Uniform[0, 0.5] has constant height [[1|0.5]] = 2 so width 0.5 × height 2 = 1.
  right: A PDF height can exceed 1 as long as it stays nonnegative and its total area equals 1.
```

## Tips

- Sketch the bell curve and shade left, right, or middle BEFORE computing so you catch a complement error immediately.
- Remember the sign of z: negative z always means below the mean, and positive z always means above the mean; in a symmetric normal model (where the mean equals the median), negative z also means below the 50th percentile.

## Reminders

```quarry-remind
- skill: Mean and standard deviation
  text: In Exploring data and study design, mean and standard deviation summarize symmetric distributions; μ and σ completely determine any normal curve.
```

## Practice ladder

```quarry-ladder
- id: statistics/probability-and-random-variables/uniform-normal-distributions-and-z-scores/ladder/rung-1-uniform-wait
  title: 'Rung 1: uniform probability as rectangle area'
  q: A shuttle runs every 12 minutes, and a rider arrives uniformly at random within the interval between shuttles, independently of the schedule, so the rider's wait time X follows Uniform[0, 12]. Find the density height, P(3 ≤ X ≤ 9), and P(X > 9).
  steps:
  - do: 'Density height: [[1|12 − 0]] = [[1|12]].'
    because: Base 12 times height [[1|12]] gives total area 1.
  - do: P(3 ≤ X ≤ 9) = [[9 − 3|12]] = [[6|12]] = 0.50; P(X > 9) = [[12 − 9|12]] = [[3|12]] = 0.25.
    because: Each interval's probability equals its width divided by total length 12.
  a: Height = [[1|12]]; P(3 ≤ X ≤ 9) = 0.50; P(X > 9) = 0.25.
  check: 'Verify the density height by checking total rectangle area: 12 × [[1|12]] = 1. Then multiply each requested interval''s width by the height: [3, 9] has width 6, giving 6 × [[1|12]] = 0.50, and (9, 12] has width 3, giving 3 × [[1|12]] = 0.25 (individual endpoints have probability 0 under a continuous distribution, and the remaining slice [0, 3) has area 3 × [[1|12]] = 0.25, so 0.25 + 0.50 + 0.25 = 1.00).'
- id: statistics/probability-and-random-variables/uniform-normal-distributions-and-z-scores/ladder/rung-2-inverse-normal
  title: 'Rung 2: solving backward from a normal percentile to a score'
  q: Placement test scores follow N(μ = 100, σ = 15). Find the cutoff score for (a) the top 16% using the Empirical Rule, and (b) the 90th percentile (reading z = +1.28 from the standard normal table).
  steps:
  - do: 'For the top 16%: by the Empirical Rule, about 68% lies within ±1σ, leaving about 32% outside and about 16% in the upper tail above z = +1.0, giving the approximate cutoff x = 100 + 1.0(15) = 115 (the actual normal upper tail above 115 is about 15.87%).'
    because: Symmetry splits the Empirical Rule's approximate outer 32% into about 16% below −1σ and about 16% above +1σ.
  - do: 'For the 90th percentile (left-tail area 0.8997 ≈ 0.90 gives z = +1.28): x = 100 + 1.28(15) = 100 + 19.2 = 119.2.'
    because: Multiply the target z-score by σ and add μ.
  a: |-
    (a) Approximate score 115 by the Empirical Rule (the exact normal cutoff for the top 16% is about 114.92).
    (b) Approximate score 119.2 using the table value z = +1.28 (the exact normal 90th percentile is about 119.22).
  check: 'For (a): [[115 − 100|15]] = +1.0, and reading the standard normal table at z = +1.00 confirms P(Z ≥ 1.00) ≈ 0.1587 (close to 16%). For (b): [[119.2 − 100|15]] = [[19.2|15]] = +1.28, and reading the table at z = +1.28 confirms P(Z ≤ 1.28) ≈ 0.8997 (close to 0.90).'
```

## Flash cards

```quarry-flash
- id: statistics/probability-and-random-variables/uniform-normal-distributions-and-z-scores/flash/empirical-rule
  q: What shares of a normal distribution lie within 1, 2, and 3 standard deviations of μ?
  a: About 68% within ±1σ, 95% within ±2σ, and 99.7% within ±3σ.
- id: statistics/probability-and-random-variables/uniform-normal-distributions-and-z-scores/flash/continuous-point
  q: For any continuous random variable X, what is P(X = c) for one exact number c?
  a: "0. A random variable's cumulative distribution function F(x) = P(X ≤ x) jumps upward at c by the exact probability P(X = c). Because F(x) is continuous at c for a continuous random variable, it has no jump at c (even if it has corners, as a uniform distribution does at its endpoints), so P(X = c) = 0. For models with a probability density curve (such as uniform and normal distributions), a single point also has zero width and therefore zero area under the curve."
```
