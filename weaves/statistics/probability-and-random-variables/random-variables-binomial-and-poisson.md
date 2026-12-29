---
id: ca2897d7-b027-5ab0-b2bc-fb1481056724
slug: random-variables-binomial-and-poisson
title: Random variables, binomial and Poisson
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: statistics/probability-and-random-variables/random-variables-binomial-and-poisson
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Random variables, binomial and Poisson

## In plain words

A **discrete random variable** X assigns a number from a list of separate possible values to each random outcome. Its **expected value** E[X] is its long-run average, and its **variance** measures how widely outcomes spread around that average. Picture a charity payout wheel that pays $0 half the time, $4 three-tenths of the time, and $10 one-fifth of the time: across many independent spins of the same wheel, the average payout settles near $3.20, while the variance (and its square root, the standard deviation) captures how widely individual spins ($0, $4, or $10) swing around $3.20. Three common counting models build on this idea: the **binomial** counts successes in a fixed number of trials (such as 5 free throws), the **geometric** counts trials until the first success (shooting until the first make), and the **Poisson** counts events over a fixed interval of time or space (such as hourly emergency calls at a call center, where the expected count λ equals the per-unit rate times the interval length). The exact assumptions each model needs appear in the rule and steps below.

## Picture

```quarry-visual
kind: pascal
params:
  rows: 5
  mark: 5
caption: Row 5 of Pascal's triangle (1, 5, 10, 10, 5, 1) gives the weights C(5, k) for 5 binomial trials.
```

![Pascal's triangle, rows 0 to 5; each entry is the sum of the two above it. Row 5: 1, 5, 10, 10, 5, 1, marked.](./assets/diagrams/random-variables-binomial-and-poisson-picture-1.svg)

## Why it works

Every discrete probability mass function (PMF) must assign nonnegative weights that sum to 1, and its mean E[X] is the exact population counterpart of the sample mean taught in Exploring data and study design. Recognizing structural assumptions (fixed n vs wait-for-first vs interval rate λ) gives exact closed-form probabilities, means, and standard deviations without enumerating thousands of outcomes. When X and Y have finite means and finite variances, shifting every value by a constant b changes the mean by b without changing distances from the mean (so Var(X + b) = Var(X)), scaling by a multiplies deviations by a and squared deviations by a² (so Var(aX) = a²Var(X)), and for two independent variables X and Y with finite means and finite variances, expanding the squared centered deviation ((X − μ_{X}) ± (Y − μ_{Y}))² gives (X − μ_{X})² + (Y − μ_{Y})² ± 2(X − μ_{X})(Y − μ_{Y}); under independence, the average of the product (X − μ_{X})(Y − μ_{Y}) equals E[X − μ_{X}] · E[Y − μ_{Y}] = 0 · 0 = 0, so the cross term drops out and Var(X ± Y) = Var(X) + Var(Y).

## The rule

A discrete random variable X takes finitely many or countably infinitely many values: μ_{X} = E[X] = Σ x · P(X = x) when the sum converges absolutely (so E[X] is finite), and σ_{X}² = Var(X) = Σ (x − μ_{X})² · P(X = x) when E[X] is finite (giving a finite variance whenever E[X²] is finite). **Binomial(n, p)** (0 ≤ p ≤ 1): P(X = k) = C(n, k) p^{k}(1 − p)^{n − k} for k = 0, 1, …, n (0 otherwise, using the empty-product convention 0⁰ = 1 so P(X = 0) = 1 when p = 0 and P(X = n) = 1 when p = 1), μ = np, σ = √{np(1 − p)}. **Geometric(p)** (0 < p ≤ 1): P(X = k) = (1 − p)^{k − 1}p for k = 1, 2, 3, … (0 otherwise, with 0⁰ = 1 so P(X = 1) = 1 when p = 1), μ = [[1|p]]. **Poisson(λ)** (λ > 0, modeling counts over a fixed interval with a constant rate, independent counts in disjoint windows, and P(two or more events in a window of length h)/h → 0 as h → 0): P(X = k) = [[λ^{k} e^{−λ}|k!]] for k = 0, 1, 2, … (0 otherwise), μ = λ, σ = √{λ}. **Linear rules** (assuming finite means, and finite variances for the variance rules): E[aX + b] = aE[X] + b and Var(aX + b) = a²Var(X). For **independent** X and Y with finite moments: E[X ± Y] = E[X] ± E[Y] and Var(X ± Y) = Var(X) + Var(Y).

## How to do it

1. Match the setting to its model: use E[X] and Var(X) directly for a small custom table. Use a Binomial model when counting successes in a fixed number n of independent binary trials with a constant success probability p, and use a Geometric model when counting independent binary trials with constant p (0 < p ≤ 1, since at p = 0 there is no finite trial of first success) until the first success. Use a Poisson model when counting events in a fixed interval of length t at a constant average rate r per unit (expected count λ = rt) with independent counts in disjoint subintervals and negligible simultaneous arrivals: for example, at an emergency call center, shrinking a window to a tiny fraction of a second h makes the chance of two or more calls arriving together shrink much faster than h itself (so P(two or more calls in length h)/h approaches 0 as h approaches 0).
2. Verify the Binomial conditions (BINS): Binary outcomes, Independent trials, fixed Number n, Same success probability p.
3. Substitute n, p, k (or λ, k) into the matching PMF formula and evaluate factorials and powers carefully.
4. For 'at least' or 'at most' wording, sum the matching k values or flip to 1 minus the shorter complement.
5. Verify that every probability lies in [0, 1] and that linear shifts/independent combinations follow Var(aX + b) = a²Var(X) and Var(X ± Y) = Var(X) + Var(Y).

## Worked example

```quarry-example
id: statistics/probability-and-random-variables/random-variables-binomial-and-poisson/example
title: Binomial probability, mean, and standard deviation for free throws
q: A player makes 80% of free throws independently. In n = 5 attempts, let X be the number of makes. Find P(X = 4), μ_{X}, and σ_{X}.
steps:
- do: 'Verify Binomial(n = 5, p = 0.8): each shot is make/miss, shots are independent, n = 5 is fixed, and p = 0.8 stays constant.'
  because: All four BINS conditions hold, so X follows a binomial model.
- do: Evaluate P(X = 4) = C(5, 4) (0.8)^{4} (0.2)^{1} = 5 × 0.4096 × 0.2 = 0.4096.
  because: C(5, 4) = 5 counts which single shot misses, and each 4-make sequence has probability 0.8^{4} · 0.2.
- do: 'Compute mean and standard deviation: μ_{X} = 5(0.8) = 4.0 makes; σ_{X} = √{5(0.8)(0.2)} = √{0.8} ≈ 0.89 makes.'
  because: Binomial mean is np and binomial variance is np(1 − p).
a: P(X = 4) = 0.4096 (40.96%), μ_{X} = 4 makes, σ_{X} ≈ 0.89 makes.
check: 'Check the power directly: 0.8² = 0.64 and 0.64² = 0.4096, and since 5 × 0.2 = 1, the product 5 × 0.4096 × 0.2 = 0.4096 follows immediately; the mean equals the sum of five individual shot means, 0.8 + 0.8 + 0.8 + 0.8 + 0.8 = 4; and 0.885² = 0.783225 < 0.8 < 0.801025 = 0.895², confirming √{0.8} rounds to 0.89.'
```

## The trap

Using the binomial model when trials are not fixed in advance (for example, stopping at the first success in independent binary trials with constant positive p calls for a geometric model, and other stopping rules require different models) or when sampling without replacement from a small mixed population makes draws dependent because earlier outcomes change the conditional success probability on the next draw (even though the unconditional probability stays the same). Also, when subtracting two independent random variables X − Y, remember that variances ADD: Var(X − Y) = Var(X) + Var(Y), never subtract.

## Other ways to see it

```quarry-ways
- label: As a discrete PMF table
  text: Any finite discrete random variable can be displayed as a two-row table of outcomes and probabilities that sum to 1. Multiplying each column and adding gives E[X].
  visual:
    kind: fntable
    params:
      in: Payout x
      out: P(X = x)
      x:
      - $0
      - $4
      - $10
      "y":
      - 0.5
      - 0.3
      - 0.2
      eval:
      - $10
    caption: Three discrete payouts with probabilities summing to 0.5 + 0.3 + 0.2 = 1.0.
- label: Picking among Binomial, Geometric, and Poisson
  text: 'Choosing the right model depends on both what is fixed and whether the underlying assumptions hold: counting successes in a fixed number n of independent Bernoulli trials with a common success probability p (0 ≤ p ≤ 1) gives a Binomial distribution; counting independent Bernoulli trials with common positive success probability p (0 < p ≤ 1, since at p = 0 the first success never occurs) until the first success gives a Geometric distribution; counting events in a fixed interval of time, area, or pages of length t under a Poisson process (constant per-unit rate r > 0, giving expected interval count λ = rt, for example r = 3 events per hour over t = 2 hours gives λ = 6; independent increments on disjoint subintervals; and the probability of two or more occurrences in a short subinterval of length h becomes negligible relative to h, meaning its ratio to h tends to 0 as h → 0) gives a Poisson distribution.'
- label: Why independent variances add even when subtracting
  text: 'Suppose Box A''s weight X and a separately filled Box B''s weight Y are independent random variables. The difference X − Y can swing wide when X lands high and Y lands low (or vice versa), so uncertainty comes from BOTH independent boxes and variances add: Var(X − Y) = Var(X) + Var(Y) and σ_{X − Y} = √{σ_{X}² + σ_{Y}²}.'
```

## Common mistakes

```quarry-counter
- wrong: If X and Y are independent with σ_{X} = 3 and σ_{Y} = 4, then σ_{X + Y} = 3 + 4 = 7.
  why: Standard deviations do not add directly; variances add first, then you take the square root.
  right: Var(X + Y) = 3² + 4² = 9 + 16 = 25, so σ_{X + Y} = √{25} = 5.
- wrong: The expected value E[X] must be one of the possible outcomes of X.
  why: E[X] is a long-run average across many trials, not a single-trial prediction.
  right: A wheel paying $0 with probability 0.5, $4 with probability 0.3, and $10 with probability 0.2 has E[X] = 0(0.5) + 4(0.3) + 10(0.2) = $3.20 even though no single spin pays $3.20.
```

## Tips

- In a Poisson problem, always check that λ matches the exact interval length asked for (if rate is 3 per hour, a 2-hour window uses λ = 6).
- For binomials, double-check that the two exponents k and n − k add up to n.

## Reminders

```quarry-remind
- skill: Combinations C(n, k)
  text: C(n, k) = [[n!|k!(n − k)!]] counts unordered placements of k successes across n trials.
- skill: The natural base e
  text: The Poisson formula uses e ≈ 2.71828, the same continuous-growth constant from exponential functions.
```

## Practice ladder

```quarry-ladder
- id: statistics/probability-and-random-variables/random-variables-binomial-and-poisson/ladder/rung-1-expected-value-variance
  title: 'Rung 1: expected value and standard deviation of a discrete payout'
  q: A charity wheel pays $0 with probability 0.5, $4 with probability 0.3, and $10 with probability 0.2. Find E[X], Var(X), and σ_{X}.
  steps:
  - do: Compute E[X] = 0(0.5) + 4(0.3) + 10(0.2) = 0 + 1.2 + 2.0 = $3.20.
    because: Multiply every value by its probability and add.
  - do: Compute Var(X) = 0.5(0 − 3.2)² + 0.3(4 − 3.2)² + 0.2(10 − 3.2)² = 0.5(10.24) + 0.3(0.64) + 0.2(46.24) = 5.12 + 0.192 + 9.248 = 14.56.
    because: Weight each squared deviation from μ = 3.2 by its probability.
  - do: 'Take the square root: σ_{X} = √{14.56} ≈ $3.82.'
    because: Standard deviation returns variance to dollar units.
  a: E[X] = $3.20, Var(X) = 14.56 dollars², σ_{X} ≈ $3.82.
  check: 'First check the mean with 100 spins matching the stated proportions: 50 spins of $0, 30 payouts of $4 ($120), and 20 payouts of $10 ($200) total $320, confirming a mean of $320 ÷ 100 = $3.20 per spin. Expanding the squared-deviation definition gives Var(X) = Σ (x − μ)² P(X = x) = Σ (x² − 2μx + μ²) P(X = x) = E[X²] − 2μE[X] + μ² = E[X²] − μ². Checking with this form: (0·0.5 + 16·0.3 + 100·0.2) − 3.2² = 24.8 − 10.24 = 14.56, and 3.815² = 14.554225 < 14.56 < 14.630625 = 3.825² confirms √{14.56} rounds to 3.82.'
- id: statistics/probability-and-random-variables/random-variables-binomial-and-poisson/ladder/rung-2-geometric-and-poisson
  title: 'Rung 2: geometric wait time and Poisson interval count'
  q: (a) A salesperson closes 25% of cold calls independently; find the probability that the first sale occurs on call 3, and the expected calls to the first sale. (b) A help desk receives an average of 3 urgent tickets per hour; assuming the hourly count follows a Poisson distribution with λ = 3, find the probability of exactly 2 urgent tickets in one hour.
  steps:
  - do: 'For Geometric(p = 0.25): P(X = 3) = (0.75)²(0.25) = 0.5625 × 0.25 ≈ 0.141; expected trials μ = [[1|0.25]] = 4 calls.'
    because: First success on trial 3 requires 2 failures followed by 1 success, and a Geometric(p) wait time has expected value μ = [[1|p]].
  - do: 'For Poisson(λ = 3): P(Y = 2) = [[3² e^{−3}|2!]] = [[9|2]] e^{−3} = 4.5 e^{−3} ≈ 4.5 × 0.0498 ≈ 0.224.'
    because: The one-hour window gives an interval mean of λ = 3 from the hourly rate of 3 urgent tickets per hour, and asking for exactly two tickets sets k = 2 in [[λ^{k} e^{−λ}|k!]], with e^{−3} ≈ 0.0498.
  a: |-
    (a) P(X = 3) ≈ 0.141, E[X] = 4 calls.
    (b) P(Y = 2) ≈ 0.224.
  check: 'For (a): 0.75² × 0.25 = [[9|16]] × [[1|4]] = [[9|64]] = 0.140625 ≈ 0.141. For the mean, the first call always counts as 1 call; with probability 0.75 it fails and, because future calls are independent with the same 0.25 success probability, the remaining expected wait restarts at μ, giving μ = 1 + 0.75μ, so 0.25μ = 1 and μ = 4. For (b): e³ ≈ 20.0855 gives e^{−3} ≈ 0.049787, and 4.5 × 0.049787 ≈ 0.2240.'
```

## Flash cards

```quarry-flash
- id: statistics/probability-and-random-variables/random-variables-binomial-and-poisson/flash/binomial-mean-sd
  q: What are the mean and standard deviation of a Binomial(n, p) random variable?
  a: Mean μ = np and standard deviation σ = √{np(1 − p)}.
- id: statistics/probability-and-random-variables/random-variables-binomial-and-poisson/flash/poisson-variance
  q: For a Poisson(λ) distribution, how do the mean and variance compare?
  a: 'They are equal: μ = λ and σ² = λ, so σ = √{λ}.'
```
