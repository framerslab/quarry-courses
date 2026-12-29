---
id: ab15a5b4-c91e-5dd1-b13c-8204a9936243
slug: mean-median-iqr-and-standard-deviation
title: Mean, median, IQR and standard deviation
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: statistics/exploring-data-and-study-design/mean-median-iqr-and-standard-deviation
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Mean, median, IQR and standard deviation

## In plain words

Measures of center tell you where a data set sits, while measures of spread tell you how tightly observations cluster around that center. The **mean** balances every value by its distance and pairs with the **standard deviation**, while the **median** marks the halfway rank and pairs with the **interquartile range** (IQR). Picture five equal weights placed at the observed values along a wooden seesaw: sliding the rightmost weight much farther to the right pulls the balance point (the mean) to the right, while the middle weight in sorted order (the median) stays put.

## Picture

```quarry-visual
kind: balance
params:
  left: −6, −2 (sum −8)
  right: "+8 (sum +8)"
caption: 'For the courier times {18, 22, 24, 24, 32} with mean 24, signed deviations balance at zero: (−6) + (−2) + 0 + 0 + 8 = 0.'
```

![For the courier times {18, 22, 24, 24, 32} with mean 24, signed deviations balance at zero: (−6) + (−2) + 0 + 0 + 8 = 0.](./assets/diagrams/mean-median-iqr-and-standard-deviation-picture-1.svg)

## Why it works

Signed deviations from the mean always add to zero, so a plain average of deviations gives 0 for every data set. Squaring each deviation makes every term nonnegative and penalizes large departures, giving variance; taking the square root returns to the original units as standard deviation. When values are drawn independently from the same population (so one draw does not influence the next) with mean μ and population variance σ², dividing by n − 1 keeps the long-run average of s² equal to σ² (unbiased). To see why with n = 2 draws, suppose a population produces 0 or 2 with equal chance, so μ = 1 and each outcome lies 1 unit from μ, giving σ² = [[1² + 1²|2]] = 1. Two independent draws yield four equally likely pairs: (0, 0), (0, 2), (2, 0), and (2, 2). Around μ = 1, every pair gives Σ(x_{i} − μ)² = 2 = 2σ². Around the sample mean x̄, once the first deviation is set the second must be its opposite so the deviations sum to 0, and the four sums Σ(x_{i} − x̄)² are 0, 2, 2, and 0, averaging [[0 + 2 + 2 + 0|4]] = 1 = (2 − 1)σ². Dividing by n = 2 gives [[1|2]] = [[2 − 1|2]] σ², whereas dividing by n − 1 = 1 recovers σ² = 1. For any sample size n ≥ 2, centering on x̄ rather than μ shrinks the average sum of squared deviations from nσ² to (n − 1)σ², so dividing by n − 1 corrects that downward bias.

## The rule

Sample mean: x̄ = [[Σ_{i = 1}^{n} x_{i}|n]]. For n ≥ 2, sample variance is s² = [[Σ_{i = 1}^{n} (x_{i} − x̄)²|n − 1]] and sample standard deviation is s = √{s²} (for n = 1, the denominator n − 1 is 0 so s² and s are undefined). Pair mean with s for roughly symmetric distributions without outliers; pair median with IQR for skewed distributions or data with outliers.

## How to do it

1. Check both distribution shape and outliers first to pick the right pair: mean and s for roughly symmetric data without strong outliers, or median and IQR for skewed data or data with outliers.
2. Compute the sample mean x̄ by summing all n observations and dividing by n.
3. Subtract x̄ from each observation to list the deviations x_{i} − x̄, and verify that they sum to 0.
4. Square every deviation, sum the squared deviations, and divide by n − 1 to obtain the sample variance s².
5. Take the nonnegative square root of s² to report the sample standard deviation s in the original measurement units (s = 0 when all observations match).

## Worked example

```quarry-example
id: statistics/exploring-data-and-study-design/mean-median-iqr-and-standard-deviation/example
title: Sample mean, variance, and standard deviation of five courier delivery times
q: 'Compute the sample mean x̄, sample variance s², and sample standard deviation s for five courier delivery durations (in minutes): {18, 22, 24, 24, 32}.'
steps:
- do: 'Total the five durations and divide by n = 5: x̄ = [[18 + 22 + 24 + 24 + 32|5]] = [[120|5]] = 24 min.'
  because: The sample mean divides the sum of observations by the sample size.
- do: 'Find the deviations x_{i} − 24: −6, −2, 0, 0, +8.'
  because: Each entry records how far an observation sits below or above 24.
- do: 'Square each deviation and sum: (−6)² + (−2)² + 0² + 0² + 8² = 36 + 4 + 0 + 0 + 64 = 104.'
  because: Squaring prevents positive and negative deviations from canceling out.
- do: 'Divide by n − 1 = 4 for sample variance: s² = [[104|4]] = 26 min².'
  because: As shown in the why section above, measuring squared deviations around the sample mean x̄ rather than the population mean μ shrinks their average sum, so dividing by n − 1 = 4 instead of n = 5 corrects that downward bias for independent draws.
- do: 'Take the square root: s = √{26} ≈ 5.10 min (to two decimal places).'
  because: Taking the square root returns the spread to minutes.
a: x̄ = 24 min, s² = 26 min², s = √{26} ≈ 5.10 min.
check: The deviations (−6) + (−2) + 0 + 0 + 8 = 0 balance at x̄ = 24, (5 − 1) × 26 = 104 recovers the squared-deviation sum, and 5.095² = 25.959025 < 26 < 26.061025 = 5.105² confirms √{26} rounds to 5.10.
```

## The trap

Dividing by n instead of n − 1 when computing sample variance s², or forgetting to take the square root at the end and reporting squared units as the standard deviation.

## Other ways to see it

```quarry-ways
- label: As steps away from the mean
  text: 'Standard deviation acts like a typical stride length away from the mean rather than the distance to every outer point. For {3, 9, 10, 11, 17}, the mean is x̄ = 10 and the deviations are −7, −1, 0, +1, +7, giving s² = [[49 + 1 + 0 + 1 + 49|4]] = 25 and s = 5: the inner cluster {9, 10, 11} sits well inside x̄ ± s = [5, 15], while 3 and 17 sit 7 units from the mean (2 units outside [5, 15]).'
  visual:
    kind: number_line
    params:
      lo: 5
      hi: 15
      lo_closed: true
      hi_closed: true
      marks:
      - - 3
        - "3"
      - - 5
        - x̄ − s = 5
      - - 10
        - x̄ = 10
      - - 15
        - x̄ + s = 15
      - - 17
        - "17"
    caption: For {3, 9, 10, 11, 17} (x̄ = 10, s = 5), the one-SD interval [5, 15] sits between the tight inner points {9, 10, 11} and the outer points 3 and 17.
- label: Why n − 1 instead of n
  text: Once you know the first n − 1 deviations from the sample mean x̄, the last deviation is completely determined because all n deviations must sum to 0. That single linear constraint leaves n − 1 degrees of freedom.
- label: Resistant versus non-resistant
  text: A measure is resistant if extreme values have limited pull on it in typical samples. The median depends on the middle rank, and the IQR depends on the quartile ranks (with at least 6 observations under the median-of-halves rule, moving the single largest value farther outward (increasing it) leaves Q_{3} and the IQR unchanged, though in tiny samples like {1, 2, 3, 4} the maximum enters Q_{3}). The mean, variance, and standard deviation are non-resistant because moving one observation arbitrarily far outward can change each by an arbitrarily large amount.
```

## Common mistakes

```quarry-counter
- wrong: A standard deviation can be negative when all observations are negative numbers.
  why: Every deviation from the mean is squared before summing, so the variance s² is never negative and its principal square root s cannot be negative (reaching 0 only when all observations are identical).
  right: Sample standard deviation is always nonnegative (s ≥ 0), even for negative temperatures like {−8, −6, −4} (which have x̄ = −6 and s = 2).
- wrong: The mean is always the best summary of a typical value.
  why: In strongly skewed distributions like salaries or house prices, a handful of extreme values pull the mean well above most observations.
  right: Use the median and IQR when a distribution is skewed or contains strong outliers.
```

## Tips

- Always sum your deviations (x_{i} − x̄) before squaring: if the sum is not 0 (up to rounding), recheck x̄.
- Adding a constant c to every observation shifts the mean and median by c, but leaves s and IQR completely unchanged.

## Reminders

```quarry-remind
- skill: Sigma notation for sums
  text: Σ_{i = 1}^{n} x_{i} means add every term x_{1} + x_{2} + ⋯ + x_{n} from index 1 through n.
- skill: IQR and skewness
  text: Inspect the raw data or a histogram from the previous lesson before deciding whether a distribution is symmetric or skewed and choosing between mean/s and median/IQR. A box plot can suggest asymmetry, but different distributions can share the same box plot, so it cannot reliably distinguish symmetry from skewness on its own.
```

## Practice ladder

```quarry-ladder
- id: statistics/exploring-data-and-study-design/mean-median-iqr-and-standard-deviation/ladder/rung-1-outlier-effect
  title: 'Rung 1: comparing resistance when one value jumps'
  q: Five apprentice salaries (in thousands of dollars) are {42, 44, 45, 47, 52}. Find the mean and median, then recompute both if 52 changes to 152.
  steps:
  - do: 'Original set: sum = 42 + 44 + 45 + 47 + 52 = 230, so x̄ = [[230|5]] = 46; middle value is median = 45.'
    because: Dividing the sum of the five salaries by n = 5 gives the mean, and sorting the five values puts the third observation at the median.
  - do: 'Changed set {42, 44, 45, 47, 152}: sum increases by 100 to 330, so x̄ = [[330|5]] = 66, while the third value stays median = 45.'
    because: Raising one value by 100 raises the mean by [[100|5]] = 20, without altering the middle rank.
  a: 'Original: mean 46, median 45. After change: mean 66, median 45 (unchanged).'
  check: 'Recover both sums from the means: 5 × 46 = 230 and 5 × 66 = 330 (a jump of +100, or +20 per observation), and verify that 45 sits in the third of five positions in both sorted lists.'
- id: statistics/exploring-data-and-study-design/mean-median-iqr-and-standard-deviation/ladder/rung-2-exact-sd
  title: 'Rung 2: sample standard deviation with an exact whole answer'
  q: Five orchard crates hold apple weights (in kg) {11, 11, 15, 19, 19}. Compute x̄, s², and s.
  steps:
  - do: 'Compute the mean: x̄ = [[11 + 11 + 15 + 19 + 19|5]] = [[75|5]] = 15 kg.'
    because: Sum all five weights and divide by 5.
  - do: 'List deviations from 15: −4, −4, 0, +4, +4; square and sum: 16 + 16 + 0 + 16 + 16 = 64.'
    because: Four crates sit 4 kg from the mean and one sits at the mean.
  - do: 'Divide by n − 1 = 4: s² = [[64|4]] = 16 kg², so s = √{16} = 4 kg.'
    because: Sample variance divides by 5 − 1 = 4, and its square root gives s in kilograms.
  a: x̄ = 15 kg, s² = 16 kg², s = 4 kg.
  check: Deviations (−4) + (−4) + 0 + 4 + 4 = 0 confirm x̄ = 15, (5 − 1) × 16 = 64 recovers the squared-deviation sum, and 4² = 16 confirms s = 4.
```

## Flash cards

```quarry-flash
- id: statistics/exploring-data-and-study-design/mean-median-iqr-and-standard-deviation/flash/n-minus-1
  q: What bias does dividing sample variance by n − 1 instead of n correct?
  a: Squared deviations measured around the sample mean x̄ tend to be smaller than squared deviations around the true population mean μ; dividing by n − 1 corrects that downward bias.
- id: statistics/exploring-data-and-study-design/mean-median-iqr-and-standard-deviation/flash/resistant-pair
  q: Which pair of summary statistics should you report for a strongly skewed distribution?
  a: Median for center and interquartile range (IQR) for spread, because both depend on positions in the sorted data and are less sensitive to extreme values, making them useful summaries for strongly skewed data.
```
