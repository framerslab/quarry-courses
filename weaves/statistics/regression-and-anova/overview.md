---
id: "52ab987e-300d-537e-ac98-2fb0d8c34d48"
slug: overview
title: Regression and ANOVA
version: "1.0.0"
contentType: reference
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
  lessons:
  - correlation-and-least-squares-regression
  - residuals-r-squared-and-regression-inference
  - comparing-multiple-means-with-anova
---

# Regression and ANOVA

## The story

Many statistical questions ask how two numerical variables move together or how three or more group averages compare at once. This unit begins with scatter plots, Pearson correlation r, and least-squares regression lines, showing how slope and intercept turn summary statistics into predictions. Next you evaluate fit and test regression models using residuals, R², residual plots, influential points, linearizing log transformations, and slope t-inference. The unit ends with one-way ANOVA and the F-distribution, comparing many group means in a single test without inflating false-alarm error.

## In picture-book words

```quarry-eli5
text: |-
  Plot study hours on the horizontal axis and quiz scores on the vertical axis, and the cloud of dots tilts upward from left to right. Drawing one straight line through the heart of that cloud lets you turn an average trend into concrete predictions. Whenever the observed x-values vary, choosing the line that minimizes squared vertical misses gives every analyst the same unique best-fit line.

  A line alone never tells the whole story. Plotting the leftover errors (residuals) can reveal curved patterns or single extreme points that can pull the slope off course. In simple least-squares regression, squaring Pearson's correlation r gives R², the fraction of score variation your line accounts for.

  When your predictor is categorical with three or more groups (such as three soil blends or four study methods), group labels are not numbers on a scale so a straight line does not fit them, and running many separate t-tests piles up false alarms. One-way ANOVA compares how far the group averages sit apart against the everyday variation inside each group.
visual:
  kind: graph
  params:
    fn: line
    m: 0.8
    c: 1.8
    xr:
    - 0
    - 8
    yr:
    - 0
    - 10
    points:
    - - 1
      - 2
      - (1, 2)
    - - 3
      - 6
      - (3, 6)
    - - 5
      - 4
      - (5, 4)
    - - 7
      - 8
      - (7, 8)
  caption: Least-squares line ŷ = 1.8 + 0.8x runs through the center of the four-point scatter cloud.
```

## The plan

```quarry-plan
know:
- Least-squares slope b_{1} = r · [[s_{y}|s_{x}]] (when s_{x} > 0 and s_{y} > 0; if s_{x} > 0 and y is constant, b_{1} = 0 even though r is undefined), intercept b_{0} = ȳ − b_{1}x̄, passing through (x̄, ȳ).
- Residual e = y − ŷ (observed minus predicted); for simple ordinary least squares with an intercept when s_{x} > 0 and s_{y} > 0 (so r is defined and SST > 0), R² = r² = 1 − [[SSE|SST]].
- 'Testing a null slope H_{0}: β_{1} = β^{*} uses t = [[b_{1} − β^{*}|SE_{b1}]] with df = n − 2 (when SE_{b1} > 0), which simplifies to t = [[b_{1}|SE_{b1}]] for the standard H_{0}: β_{1} = 0 test.'
- 'One-way ANOVA: SST = SSB + SSW; for k ≥ 2 and N > k, MSB = [[SSB|k − 1]] and MSW = [[SSW|N − k]]; when MSW > 0, F = [[MSB|MSW]].'
rebuild:
- Why b_{0} = ȳ − b_{1}x̄. Rebuild it by plugging the guaranteed point (x̄, ȳ) into ŷ = b_{0} + b_{1}x and solving for b_{0}.
- Why multiple pairwise t-tests inflate Type I error under the complete null. For m independent level-α tests under a true complete null, P(at least one false alarm) = 1 − (1 − α)^{m}. Pairwise t-tests sharing groups are dependent, yet running many separate level-α comparisons across three or more groups still pushes the overall false-alarm rate above α.
- 'Why large F values count against equal group means. Rebuild it: under independent normal errors with equal variance σ² and equal group means, MSB and MSW both estimate σ² so F = [[MSB|MSW]] follows an F_{k − 1, N − k} distribution; real differences among group means inflate MSB while MSW still reflects within-group spread, pushing F into the upper right tail.'
sheet:
- 'Correlation r: −1 ≤ r ≤ 1, unitless, symmetric in x and y, measures LINEAR association only.'
- 'LINE conditions for regression inference (on model errors conditional on x): Linear, Independent errors, Normal errors, Equal error variance.'
- 'Log transforms: log(y) vs x linearizes exponential relationships (requiring y > 0); log(y) vs log(x) linearizes power laws (requiring both x > 0 and y > 0).'
- 'ANOVA degrees of freedom: df_{B} = k − 1 (numerator), df_{W} = N − k (denominator), df_{T} = N − 1.'
devices:
- Residual = Actual minus Predicted (A before P).
- Check LINE before trusting a regression t-test.
- 'F is Signal over Noise: Between divided by Within.'
```

## Refreshers

```quarry-refresh
id: statistics/regression-and-anova/refresh/slope-and-intercept-of-a-line
title: Slope and y-intercept of a line
plain: Think of a parcel shipping formula that starts with a fixed $2 baseline and adds $1.50 for every extra kilogram of weight. In general, a straight line y = b_{0} + b_{1}x crosses the y-axis at (0, b_{0}) and changes by slope b_{1} for every 1-unit increase in x (when x = 0 lies outside the observed range, b_{0} is the mathematical intercept of the extended line rather than an observed data point). Statistics writes b_{0} first and b_{1}x second so additional predictors can extend the equation smoothly to the right.
why: Interpreting a regression line in context requires reading b_{1} as a rate of change in y-units per 1 x-unit and checking whether x = 0 makes real-world sense before interpreting b_{0}.
steps:
- 'The problem: a predicted cost line is ŷ = 2 + 1.5x, where x is kilograms shipped and ŷ is cost in dollars. Find the predicted cost at x = 4 kg and interpret 1.5 and 2.'
- 'Evaluate at x = 4: ŷ = 2 + 1.5(4) = 2 + 6 = $8.'
- 'Interpret the slope 1.5: each additional 1 kg increases predicted shipping cost by $1.50.'
- 'Interpret the intercept 2: at x = 0 kg, the model predicts a baseline cost of $2.00 (which represents a base handling charge only if the linear equation actually applies at 0 kg).'
- 'Check: substituting x = 0 gives ŷ = 2 + 1.5(0) = $2 (confirming the intercept), and going from x = 4 ($8) to x = 6 ($11) gives [[11 − 8|6 − 4]] = [[3|2]] = 1.5 (confirming the slope).'
tryit:
- id: statistics/regression-and-anova/refresh/slope-and-intercept-of-a-line/try/eval-neg
  q: For ŷ = 31.5 − 0.27x, find ŷ when x = 10 and state what −0.27 means.
  a: ŷ = 31.5 − 2.7 = 28.8; predicted y drops by 0.27 units for every 1-unit increase in x.
- id: statistics/regression-and-anova/refresh/slope-and-intercept-of-a-line/try/solve-b0
  q: A line with slope 4 passes through (4, 78). Find its y-intercept b_{0}.
  a: "62, because 78 = b_{0} + 4(4) gives b_{0} = 78 − 16 = 62."
counter:
- wrong: In ŷ = 62 + 4x, the slope is 62 and the y-intercept is 4.
  why: Statistics writes the constant b_{0} first; the slope is always the number multiplying x.
  right: The slope is b_{1} = 4 (attached to x) and the y-intercept is b_{0} = 62.
tips:
- 'Always attach units to both numbers: slope is in (y-units per x-unit), intercept is in (y-units).'
visual:
  kind: graph
  params:
    fn: line
    m: 1.5
    c: 2
    xr:
    - 0
    - 6
    yr:
    - 0
    - 12
    marks:
    - intercepts
    - slope
  caption: Line ŷ = 2 + 1.5x starts at (0, 2) and rises 1.5 units for each 1-unit step right.
```

```quarry-refresh
id: statistics/regression-and-anova/refresh/squared-deviations-and-variance
title: Squared deviations and sample variance
plain: Like checking how consistent a barista's daily pour weights are around their average cup, before fitting a line or comparing groups you first measure how spread out a single list of values y is around its sample mean ȳ. Subtracting ȳ from each value gives signed deviations that always sum to zero, so squaring each deviation and summing gives the total squared spread Σ (y_{i} − ȳ)², and dividing by n − 1 gives the sample variance s².
why: Correlation, regression slope, and ANOVA all build directly on squared deviations from the mean and sample standard deviation s — if you can read Σ (y_{i} − ȳ)² and s² cleanly, every sum-of-squares formula in this unit uses the same building block.
steps:
- 'The problem: five daily coffee orders are 4, 6, 8, 10, and 12 cups. Find the sample mean ȳ, the sum of squared deviations Σ (y_{i} − ȳ)², and the sample variance s².'
- 'Find the mean: ȳ = [[4 + 6 + 8 + 10 + 12|5]] = [[40|5]] = 8 cups.'
- 'Subtract ȳ = 8 from each value to get deviations −4, −2, 0, +2, +4 (check: −4 − 2 + 0 + 2 + 4 = 0).'
- 'Square each deviation and sum: (−4)² + (−2)² + 0² + 2² + 4² = 16 + 4 + 0 + 4 + 16 = 40.'
- Divide by n − 1 = 4 to get sample variance s² = [[40|4]] = 10 cups² (and standard deviation s = √10 ≈ 3.16 cups).
tryit:
- id: statistics/regression-and-anova/refresh/squared-deviations-and-variance/try/sum-sq-dev
  q: For the three test scores 70, 76, and 82 (mean ȳ = 76), find the sum of squared deviations Σ (y_{i} − ȳ)² and the sample variance s².
  a: Σ (y_{i} − ȳ)² = 72 and s² = 36, because deviations are −6, 0, +6, their squares sum to 36 + 0 + 36 = 72, and dividing by n − 1 = 2 gives [[72|2]] = 36.
- id: statistics/regression-and-anova/refresh/squared-deviations-and-variance/try/z-score
  q: A distribution has mean x̄ = 50 and standard deviation s_{x} = 8. What is the standardized z-score of x = 62?
  a: z = +1.5, because z = [[62 − 50|8]] = [[12|8]] = +1.5 standard deviations above the mean.
counter:
- wrong: Summing the raw deviations Σ (y_{i} − ȳ) measures how spread out a dataset is.
  why: Positive and negative deviations around the mean always cancel identically to zero, no matter how wide the spread.
  right: Square each deviation first so Σ (y_{i} − ȳ)² stays nonnegative and grows whenever points move farther from ȳ.
tips:
- Check that the raw deviations (y_{i} − ȳ) sum to 0 apart from rounding — a larger nonzero gap flags an arithmetic slip in ȳ or in one of the deviations.
visual:
  kind: stage_tiles
  params:
    stages:
    - - Mean ȳ
      - "40 ÷ 5 = 8"
    - - Deviations
      - −4, −2, 0, 2, 4
    - - Squared sum
      - "16+4+0+4+16=40"
    - - Variance s²
      - "40 ÷ 4 = 10"
  caption: 'From data values to sample variance: center at ȳ, square each deviation, sum, and divide by n − 1.'
```

## Vocabulary

```quarry-vocab
- id: statistics/regression-and-anova/term/scatter-plot
  term: scatter plot
  pronunciation: SKAT-er plot
  plain: A coordinate graph plotting paired quantitative observations (x_{i}, y_{i}) as points to inspect direction, form, strength, and outliers.
  like: Mapping every student's study hours and quiz score as a single dot on graph paper.
  example: Dots rising tightly along a line from (1, 2.2) to (5, 6.1) show a strong positive linear trend.
  visual:
    kind: graph
    params:
      fn: line
      m: 1
      c: 1
      xr:
      - 0
      - 6
      yr:
      - 0
      - 8
      points:
      - - 1
        - 2.2
        - ""
      - - 2
        - 2.8
        - ""
      - - 3
        - 4.3
        - ""
      - - 4
        - 4.9
        - ""
      - - 5
        - 6.1
        - ""
    caption: Five paired points clustering tightly around an upward linear path on a scatter plot.
- id: statistics/regression-and-anova/term/correlation-coefficient
  term: correlation coefficient
  pronunciation: kor-uh-LAY-shun koh-uh-FISH-unt
  plain: Pearson's r, a unitless number between −1 and +1 measuring the direction and strength of a linear relationship between two quantitative variables; it is defined only when both variables have positive sample standard deviations (if either variable is constant, r is undefined).
  like: A tightness dial running from −1 (exact downhill line) through 0 (no linear trend) to +1 (exact uphill line).
  example: Study hours and quiz scores have r = +0.80, indicating a strong positive linear trend.
  visual:
    kind: number_line
    params:
      lo: -1
      hi: 1
      lo_closed: true
      hi_closed: true
      marks:
      - - -1
        - −1
      - - -0.8
        - Strong −
      - - 0
        - "0 (no linear)"
      - - 0.8
        - Strong +
      - - 1
        - "+1"
    caption: Pearson correlation r is bounded between −1 and +1, with 0 indicating no linear trend.
- id: statistics/regression-and-anova/term/least-squares-regression-line
  term: least-squares regression line
  pronunciation: leest skwairz rih-GRESH-un lyne
  plain: When x is not constant (s_{x} > 0), the unique line ŷ = b_{0} + b_{1}x that minimizes the sum of squared vertical residuals Σ (y_{i} − ŷ_{i})².
  like: A stiff rod tied to each dot by a vertical spring, settling where the total squared stretch is least.
  example: ŷ = 62 + 4x minimizes squared score prediction errors across study hours.
  visual:
    kind: graph
    params:
      fn: line
      m: 0.5
      c: 2
      xr:
      - 0
      - 6
      yr:
      - 0
      - 6
      marks:
      - slope
      - intercepts
    caption: Example line ŷ = 2 + 0.5x showing intercept 2 and slope 0.5; in regression, a fitted line maps each input x to its predicted height ŷ.
- id: statistics/regression-and-anova/term/residual
  term: residual
  pronunciation: rih-ZIJ-oo-ul
  plain: The vertical prediction error e_{i} = y_{i} − ŷ_{i} (observed value minus predicted value) for one data point.
  like: The vertical gap between where a dart actually landed and where the line predicted it would land.
  example: On the line ŷ = 1 + x, an observation at (2, 4.5) has predicted ŷ = 3 and residual e = 4.5 − 3 = +1.5, while (4, 4) has predicted ŷ = 5 and residual e = 4 − 5 = −1.
  visual:
    kind: graph
    params:
      fn: line
      m: 1
      c: 1
      xr:
      - 0
      - 5
      yr:
      - 0
      - 7
      points:
      - - 2
        - 4.5
        - e = +1.5
      - - 4
        - 4
        - e = −1
    caption: Positive residuals sit above the regression line; negative residuals sit below it.
- id: statistics/regression-and-anova/term/coefficient-of-determination
  term: coefficient of determination
  pronunciation: koh-uh-FISH-unt uv dih-ter-mih-NAY-shun
  plain: For an ordinary least-squares regression model with an intercept and positive total variation in y (SST > 0), the fraction R² = 1 − [[SSE|SST]] (from 0 to 1) of total variation in y explained by the model on x. If y is constant, SST = 0 and R² is undefined; without an intercept, the centered formula 1 − [[SSE|SST]] can be negative.
  like: The percentage of a room's noise quieted once you account for one main speaker.
  example: 'With residual sum of squares SSE = 10 out of total variation SST = 50, R² = 1 − [[10|50]] = 1 − [[1|5]] = [[4|5]] = 0.80: 80% of the variation in y is explained by the linear regression on x, leaving 20% ([[1|5]]) in residuals.'
  visual:
    kind: fraction_bars
    params:
      fractions:
      - - 4
        - 5
      - - 1
        - 5
    caption: R² = 80% (4/5) explained variation paired with 1 − R² = 20% (1/5) leftover residual variation.
- id: statistics/regression-and-anova/term/influential-point
  term: influential point
  pronunciation: in-floo-EN-shul poynt
  plain: An observation whose removal markedly changes the regression slope, intercept, or correlation, typically because it sits far out in x.
  like: A lone heavy stone sitting on the far tip of a seesaw lever, tilting the whole board.
  example: A single high-leverage point at (7, 2) flattens an upward line, pulling its slope from +1 to about −0.084.
  visual:
    kind: graph
    params:
      fn: line
      m: 1
      c: 1
      xr:
      - 0
      - 8
      yr:
      - 0
      - 10
      compare:
        fn: line
        m: -0.084
        c: 3.02
      points:
      - - 1
        - 2
        - ""
      - - 2
        - 3
        - ""
      - - 3
        - 4
        - ""
      - - 7
        - 2
        - Influential
    caption: Without (7, 2) the line rises steeply (solid, y = x + 1); adding the high-leverage point (7, 2) pulls the least-squares fit down to a near-flat slope (dashed, ŷ ≈ 3.02 − 0.084x).
- id: statistics/regression-and-anova/term/f-statistic
  term: F-statistic
  pronunciation: EF stuh-TIS-tik
  plain: In one-way ANOVA (with k ≥ 2 groups, N > k observations, and MSW > 0), the ratio F = [[MSB|MSW]], comparing the between-group mean square MSB (sample-size-weighted sum of squared group-mean deviations divided by k − 1) to the pooled within-group mean square MSW (if MSW = 0, the ordinary F-ratio is undefined).
  like: 'Signal divided by background static: values near 1 look typical of null noise, while large values provide stronger evidence against equal means depending on the right-tail probability for (df_{1}, df_{2}) (a large F can still occur by chance).'
  example: With MSB = 20 and MSW = 2, F = [[20|2]] = 10.0.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Between MS
        - MSB = 20
      - - Within MS
        - MSW = 2
      - - Ratio F
        - "20 ÷ 2 = 10.0"
    caption: ANOVA's F-statistic divides between-group mean square MSB by within-group mean square MSW.
```
