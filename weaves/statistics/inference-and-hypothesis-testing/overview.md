---
id: "140af7a9-9948-52f5-987f-5341954883c9"
slug: overview
title: Inference and hypothesis testing
version: "1.0.0"
contentType: reference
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
  lessons:
  - sampling-distributions-and-central-limit-theorem
  - confidence-intervals-for-proportions-and-means
  - hypothesis-testing-p-values-and-errors
  - two-sample-and-paired-t-tests
  - chi-square-tests-for-categorical-data
---

# Inference and hypothesis testing

## The story

Statistical inference uses data from one or more random samples or randomized experiments to draw conclusions beyond the raw numbers: random sampling supports generalizing to an unseen population, while random assignment supports causal comparisons for the units studied (generalizing experimental results to a wider population requires a suitable sampling design or additional assumptions). This unit starts with sampling distributions and the Central Limit Theorem, explaining why averages of independent, identically distributed draws with finite, positive variance become approximately bell-shaped and tightly clustered as sample size grows. Next you turn a point estimate and standard error into z and t confidence intervals, then weigh evidence against a null claim using hypothesis tests, p-values, Type I and Type II errors, and statistical power. The unit concludes by comparing two groups with two-proportion, two-sample t, and matched-pairs t tests, and analyzing categorical counts with chi-square tests.

## In picture-book words

```quarry-eli5
text: |-
  Suppose a city wants to know the average daily electricity use (in kilowatt-hours) of 100,000 households. Measuring every home is impractical, so analysts pick 64 homes at random and average their daily meter readings. Across repeated random samples of 64 homes, the sample average varies from sample to sample, centering on the true citywide average with a typical spread that depends on both how much electricity use varies across households and the sample size.

  Instead of guessing a single number and hoping it hits the target, inference builds a net around the sample average; for the one-sample confidence intervals taught here, holding the confidence level and estimated spread fixed, that net narrows predictably as sample size grows. That net is a confidence interval: you trade pinpoint precision for a chosen confidence level, which sets the procedure's target long-run capture rate (exact under idealized model assumptions, while for the approximate intervals taught here actual coverage can differ).

  When someone claims a new policy changed the average, inference acts like a skeptical courtroom. You start from a baseline null model (the null hypothesis), calculate how often that null model would produce a test statistic at least as extreme as the observed one in the direction of the alternative (the p-value), and reject the old claim only when that p-value falls at or below your chosen cutoff.
visual:
  kind: stage_tiles
  params:
    stages:
    - - Draw sample
      - n = 64
    - - Sample mean
      - x̄ = 72
    - - Std error
      - s ÷ √n = 1.5
    - - Build 95% CI
      - "72 ± 3.00"
  caption: Statistical inference moves from a random sample (n = 64, df = 63) to standard error s ÷ √n = 1.5 and a 95% t-interval 72 ± 1.998(1.5) ≈ 72 ± 3.00.
```

## The plan

```quarry-plan
know:
- For independent draws (such as sampling with replacement), the standard error of x̄ is [[σ|√{n}]] (estimated by [[s|√{n}]] using sample SD s with denominator n − 1) and the standard error of p̂ is √{[[p(1 − p)|n]]}. For simple random sampling without replacement from a finite population of size N (with population variance σ² using denominator N), multiply the true standard errors [[σ|√{n}]] and √{[[p(1 − p)|n]]} by √{[[N − n|N − 1]]}, whereas when estimating the standard error of x̄ with s (denominator n − 1), the estimated standard error is [[s|√{n}]]√{[[N − n|N]]}.
- 'Symmetric z and t confidence intervals taught here: point estimate ± (critical value) × (standard error).'
- 'Standardized z and t test statistics: [[observed statistic − null value|standard error]]; reject H_{0} when p-value ≤ α.'
- 'Pearson''s categorical chi-square statistic: χ² = Σ [[(O − E)²|E]], right-tailed.'
rebuild:
- Why quadrupling n halves a standard error (or z margin of error) proportional to [[1|√{n}]] when its other factors are held fixed. Rebuild it from √{4n} = 2√{n} in the denominator (for t intervals, t^{*} also decreases as df grows, which can shrink the margin of error substantially more than half at small sample sizes, such as moving from n = 2 to n = 8).
- 'Type I vs Type II error. Rebuild the 2×2 truth table: for a valid level-α test, Type I rejects a true H_{0} (probability ≤ α at every null value); Type II fails to reject a false H_{0} (probability β at a specified alternative).'
- Expected count in a two-way chi-square test. Rebuild it as [[row total × column total|grand total]].
sheet:
- One-mean t-interval and t-test use df = n − 1; paired t-test runs a one-sample t-test on differences d_{i} in one consistent named order matching H_{a} (such as After minus Before, d_{i} = x_{2i} − x_{1i}).
- 'Two-sample t standard error: √{[[s_{1}²|n_{1}]] + [[s_{2}²|n_{2}]]}.'
- 'Two-proportion z-test pools p̂_{c} = [[x_{1} + x_{2}|n_{1} + n_{2}]] under H_{0}: p_{1} = p_{2}.'
- 'Chi-square df: k − 1 for goodness-of-fit when null category probabilities are fully specified; (r − 1)(c − 1) for independence and homogeneity.'
devices:
- If p is low (p ≤ α), H_{0} must go; if p is high, do not reject H_{0}.
- Type I = false alarm; Type II = missed signal; Power = 1 − β.
- Quadruple n to halve the standard error (under the [[1|√{n}]] model, with other factors fixed).
```

## Refreshers

```quarry-refresh
id: statistics/inference-and-hypothesis-testing/refresh/square-roots-in-denominators
title: Square roots in denominators and √{n} scaling
plain: When a standard error for a sample mean or sample proportion is proportional to 1/√{n} with the other factors fixed (as under independent sampling with constant spread), the square root grows much slower than n itself, so cutting that standard error in half requires four times as many observations, not twice as many. Under finite-population sampling without replacement, the finite-population correction also changes with n.
why: Under independent sampling with fixed spread, standard z and t inference formulas for sample means and proportions scale the standard error in proportion to [[1|√{n}]] (even though the realized estimation error in a particular larger sample can exceed that of a smaller sample). Knowing how perfect squares simplify √{n} supports fast mental checks of standard errors and sample sizes.
steps:
- 'The problem: a population has σ = 20. Compare [[σ|√{n}]] when n = 25 and when n = 100.'
- 'For n = 25: √{25} = 5, so [[20|5]] = 4.'
- 'For n = 100: √{100} = 10, so [[20|10]] = 2.'
- Notice multiplying n by 4 (from 25 to 100) multiplied √{n} by 2 and cut the quotient in half (from 4 to 2).
- 'Check: 4² × 25 = 400 = 20² and 2² × 100 = 400 = 20², confirming both standard errors and the halving factor [[2|4]] = [[1|√{4}]] = [[1|2]].'
tryit:
- id: statistics/inference-and-hypothesis-testing/refresh/square-roots-in-denominators/try/se-36
  q: Compute [[18|√{36}]].
  a: "3, because √{36} = 6 and 18 ÷ 6 = 3."
- id: statistics/inference-and-hypothesis-testing/refresh/square-roots-in-denominators/try/scale-factor
  q: For a margin of error proportional to [[1|√{n}]], by what factor must the sample size n be multiplied to shrink the margin of error to one third its current size?
  a: "9, because √{9} = 3 in the denominator divides the error by 3."
counter:
- wrong: Doubling sample size from n = 50 to n = 100 always cuts the standard error in half.
  why: When the standard error is proportional to 1/√{n} with spread held fixed (such as independent draws), doubling n divides SE by √{2} ≈ 1.41 rather than 2 (under finite-population sampling without replacement, the finite-population correction also changes with n).
  right: Under independent sampling with fixed spread (SE proportional to 1/√{n}), quadrupling n from 50 to 200 divides SE by √{4} = 2.
tips:
- 'Memorize common square roots: √{16} = 4, √{25} = 5, √{36} = 6, √{64} = 8, √{100} = 10, √{400} = 20.'
visual:
  kind: fntable
  params:
    in: "n"
    out: "1 ÷ √n"
    x:
    - 1
    - 4
    - 16
    - 64
    - 256
    "y":
    - 1
    - 0.5
    - 0.25
    - 0.125
    - 0.0625
    eval:
    - 16
  caption: Each fourfold jump in sample size n (1 → 4 → 16 → 64 → 256) cuts the scaling factor 1 ÷ √n exactly in half.
```

```quarry-refresh
id: statistics/inference-and-hypothesis-testing/refresh/center-plus-or-minus-margin
title: Center plus or minus margin as an interval
plain: Writing c ± m stands for the closed interval [c − m, c + m], centered at c with half-width m and total width 2m. Going backward from a closed interval [L, U], the center is [[L + U|2]] and the margin is [[U − L|2]].
why: Symmetric z- and t-based confidence intervals can be reported either as estimate ± margin of error or as endpoints [lower, upper]. Moving between both forms shows whether a claimed value sits inside the interval.
steps:
- 'The problem: write 50 ± 4 as a closed interval, and recover center and margin from [0.52, 0.64].'
- 'For 50 ± 4: lower endpoint = 50 − 4 = 46, upper endpoint = 50 + 4 = 54, giving [46, 54] of total width 8.'
- 'For [0.52, 0.64]: center = [[0.52 + 0.64|2]] = [[1.16|2]] = 0.58.'
- Margin = [[0.64 − 0.52|2]] = [[0.12|2]] = 0.06, giving 0.58 ± 0.06.
- 'Check: [46, 54] has midpoint [[46 + 54|2]] = 50 and half-width [[54 − 46|2]] = 4; for 0.58 ± 0.06, 0.58 − 0.06 = 0.52 and 0.58 + 0.06 = 0.64.'
tryit:
- id: statistics/inference-and-hypothesis-testing/refresh/center-plus-or-minus-margin/try/expand
  q: Write 74 ± 3.5 as a closed interval [lower, upper].
  a: '[70.5, 77.5], because 74 − 3.5 = 70.5 and 74 + 3.5 = 77.5.'
- id: statistics/inference-and-hypothesis-testing/refresh/center-plus-or-minus-margin/try/recover
  q: Find the point estimate and margin of error for the interval [18, 26].
  a: Point estimate 22 and margin of error 4, because [[18 + 26|2]] = 22 and [[26 − 18|2]] = 4.
counter:
- wrong: The margin of error of [18, 26] is 26 − 18 = 8.
  why: "26 − 18 = 8 is the FULL width of the interval, which equals twice the margin of error."
  right: 'Divide the full width by 2: margin of error = [[26 − 18|2]] = 4.'
tips:
- Think of the center as the midpoint of the interval and the margin of error as the distance from the midpoint to either wall.
visual:
  kind: number_line
  params:
    lo: 46
    hi: 54
    lo_closed: true
    hi_closed: true
    marks:
    - - 46
      - "46"
    - - 50
      - Center 50
    - - 54
      - "54"
  caption: "50 ± 4 spans from 46 to 54, with half-width 4 on each side and total width 8."
```

## Vocabulary

```quarry-vocab
- id: statistics/inference-and-hypothesis-testing/term/sampling-distribution
  term: sampling distribution
  pronunciation: SAM-pling dis-trih-BYOO-shun
  plain: The probability distribution of a sample statistic (such as x̄ or p̂) across all possible random samples of size n from the same population.
  like: Recording the average battery life of thousands of separate 16-unit test batches to see how batch averages vary.
  example: For 16 independent draws from a population with μ = 80 and σ = 24, the sampling distribution of x̄ has mean 80 and standard error SE = [[24|√{16}]] = 6 (and is exactly normal if the population is normal).
  visual:
    kind: fntable
    params:
      in: Sample n
      out: SE of x̄
      x:
      - 1
      - 4
      - 9
      - 16
      - 36
      "y":
      - 24
      - 12
      - 8
      - 6
      - 4
      eval:
      - 16
    caption: For σ = 24, as sample size n grows from 1 to 36, the standard error of x̄ shrinks from 24 down to 4 (reaching 6 at n = 16).
- id: statistics/inference-and-hypothesis-testing/term/standard-error
  term: standard error
  pronunciation: STAN-derd AIR-er
  plain: The standard deviation (or estimated standard deviation) of a sample statistic's sampling distribution.
  like: The typical wiggle size of a sample estimate from one random sample to the next.
  example: For n = 25 independent draws with sample SD s = 10, the estimated standard error of the mean is SE(x̄) = [[10|√{25}]] = 2 (for simple random sampling without replacement from a finite population of size N, multiply by √{[[N − 25|N]]}).
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Sample SD
        - s = 10
      - - Sample size
        - n = 25
      - - Divide by √n
        - "10 ÷ 5 = 2.0"
    caption: For independent draws, the estimated standard error of the sample mean divides sample SD s by √n; simple random sampling without replacement from a population of size N multiplies by √((N − n) ÷ N).
- id: statistics/inference-and-hypothesis-testing/term/central-limit-theorem
  term: Central Limit Theorem
  pronunciation: SEN-trul LIM-it THEER-um
  plain: The theorem that for independent, identically distributed draws from a population with mean μ and positive variance σ², the distribution of the standardized sample mean [[x̄ − μ|σ/√{n}]] gets closer to the standard normal bell curve as n grows.
  like: Averaging dozens of flat die rolls smooths the flat shape into an approximately normal bell curve.
  example: For moderately skewed package weights with finite variance (μ = 50 kg, σ = 12 kg), the sampling distribution of the sample mean x̄ for an independent sample of size n = 36 has exact mean μ_{x̄} = 50 kg and standard error SE = [[σ|√{36}]] = [[12|6]] = 2 kg regardless of skew (any individual 36-item sample mean can differ from 50 kg); when n is large enough for the population's skew, x̄ is approximately normal with that mean and SE.
  visual:
    kind: number_line
    params:
      lo: 46
      hi: 54
      lo_closed: true
      hi_closed: true
      marks:
      - - 46
        - μ − 2SE
      - - 48
        - μ − 1SE
      - - 50
        - μ = 50
      - - 52
        - μ + 1SE
      - - 54
        - μ + 2SE
    caption: When the normal approximation holds for n = 36 (mean μ = 50, SE = 2), about 95% of sample means land within μ ± 2SE = [46, 54].
- id: statistics/inference-and-hypothesis-testing/term/confidence-interval
  term: confidence interval
  pronunciation: KON-fih-dens IN-ter-vul
  plain: A range of plausible values for an unknown population parameter at a chosen confidence level; for the symmetric z and t intervals in this unit, it is built as point estimate ± margin of error.
  like: Tossing a ring (whose width can vary from sample to sample when the standard error is estimated from the data) around each random estimate with a target 95% long-run capture rate of the fixed peg.
  example: "95% CI for transit share: 0.60 ± 0.048 = [0.552, 0.648]."
  visual:
    kind: number_line
    params:
      lo: 0.552
      hi: 0.648
      lo_closed: true
      hi_closed: true
      marks:
      - - 0.552
        - "0.552"
      - - 0.6
        - p̂ = 0.60
      - - 0.648
        - "0.648"
    caption: Confidence interval [0.552, 0.648] centered at p̂ = 0.60 with margin of error 0.048.
- id: statistics/inference-and-hypothesis-testing/term/t-distribution
  term: t-distribution
  pronunciation: TEE dis-trih-BYOO-shun
  plain: A symmetric bell-shaped family indexed by degrees of freedom df with heavier tails than the normal curve to account for estimating σ with s.
  like: A normal curve with a slightly lower peak and thicker tails that slim down toward z as sample size grows.
  example: At 95% confidence, t^{*} drops from 2.262 (df = 9) to 2.064 (df = 24) toward z^{*} = 1.960.
  visual:
    kind: fntable
    params:
      in: df
      out: "95% t*"
      x:
      - 5
      - 10
      - 24
      - 100
      - ∞ (z)
      "y":
      - 2.571
      - 2.228
      - 2.064
      - 1.984
      - 1.96
      eval:
      - 24
    caption: As degrees of freedom rise, the 95% t critical value shrinks steadily toward z* = 1.96.
- id: statistics/inference-and-hypothesis-testing/term/p-value
  term: p-value
  pronunciation: PEE VAL-yoo
  plain: The probability, computed under the null hypothesis (at the null boundary value in one-sided tests), of obtaining a test statistic at least as extreme as the observed result in the direction of the alternative hypothesis.
  like: 'A surprise meter: tiny values mean a test statistic at least as extreme as the observed one, in the direction specified by the alternative hypothesis, would rarely occur by chance alone under H_{0}.'
  example: For z = +2.00 in an upper-tailed test, the p-value is P(Z ≥ 2.00) ≈ 0.0228.
  visual:
    kind: number_line
    params:
      pieces:
      - - 2
        - null
        - true
        - false
      notation: false
      marks:
      - - 0
        - Null center (z = 0)
      - - 2
        - z = 2.00
    caption: Upper-tailed p-value is the probability of the highlighted set of z-values at or beyond the observed test statistic z = 2.00.
- id: statistics/inference-and-hypothesis-testing/term/type-i-and-type-ii-error
  term: Type I and Type II error
  pronunciation: type wun and type too AIR-er
  plain: A Type I error rejects a true null hypothesis (probability at most α for a level-α test); a Type II error fails to reject a false null hypothesis (probability β at a specified alternative).
  like: Convicting an innocent person (Type I) versus acquitting a guilty person (Type II).
  example: In a valid level-0.05 test (where the test's null assumptions hold exactly), setting α = 0.05 caps the false-alarm rate at 5% when H_{0} is true. By contrast, an approximate test such as an unadjusted proportion z-test uses 0.05 only as a nominal cutoff and need not keep the actual Type I error rate close to 5% (for instance, under independent Bernoulli trials with n = 100 and p_{0} = 0.10, the unadjusted upper-tailed z-test rejects at 15 or more defects, giving an actual Type I error rate of about 7.26%).
  visual:
    kind: area
    params:
      rows:
      - Batch OK
      - Batch faulty
      cols:
      - Reject batch
      - Accept batch
      cells:
      - - 'Type I: false alarm'
        - Correct accept
      - - Correct catch (Power)
        - 'Type II: missed fault'
    caption: In quality inspection, rejecting a good batch is a Type I error (false alarm) while accepting a faulty batch is a Type II error (missed fault).
- id: statistics/inference-and-hypothesis-testing/term/chi-square-statistic
  term: chi-square statistic
  pronunciation: KYE-skwair stuh-TIS-tik
  plain: A nonnegative score χ² = Σ [[(O − E)²|E]] measuring total squared discrepancy between observed category counts O and expected counts E.
  like: Adding up standardized surprises across every cell of a frequency table.
  example: Observed {45, 21, 30, 24} versus expected 30 each gives χ² = 11.4.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Observed
        - O = 21
      - - Expected
        - E = 30
      - - Squared diff
        - (−9)² = 81
      - - Cell term
        - "81 ÷ 30 = 2.7"
    caption: For the second category (O = 21, E = 30), the cell contributes (−9)² ÷ 30 = 2.7 to the overall chi-square statistic.
```
