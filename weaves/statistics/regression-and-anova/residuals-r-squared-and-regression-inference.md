---
id: "32fbeed2-baaa-5fb0-8845-0720d139142b"
slug: residuals-r-squared-and-regression-inference
title: Residuals, R² and regression inference
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: statistics/regression-and-anova/residuals-r-squared-and-regression-inference
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Residuals, R² and regression inference

## In plain words

Think of scoring a weather forecast by checking how far each day's actual temperature landed above or below the prediction. If those daily misses drift steadily warmer in summer and colder in winter, or swing wildly wider on stormy weeks than calm ones, the straight-line formula is leaving a real pattern behind. Checking the leftover misses also helps you judge how much of the day-to-day temperature variation the formula actually captures, and weighing the estimated trend against how uncertain that trend estimate is tells you whether the slope could be explained by random noise alone. In regression, each point's prediction error is its **residual** e = y − ŷ, graphing those errors in a **residual plot** looks for leftover curvature or changing spread, **R²** reports the share of y-variation explained by the line, and under the linear-model assumptions a **slope t-test** (df = n − 2) tests whether a hypothesized population slope β_{1} (commonly β_{1} = 0) is plausible.

## Picture

```quarry-visual
kind: graph
params:
  fn: line
  m: 0
  c: 0
  xr:
  - 0
  - 8
  yr:
  - -2.5
  - 2.5
  points:
  - - 1
    - -0.6
    - −0.6
  - - 3
    - 1.8
    - "+1.8"
  - - 5
    - -1.8
    - −1.8
  - - 7
    - 0.6
    - "+0.6"
caption: Residual plot of the four computed residuals e = y − ŷ (−0.6, +1.8, −1.8, +0.6) against x for the four-point example, summing to 0 around the horizontal reference line (with only four points, this plot illustrates how residuals are graphed rather than establishing adequacy of a linear fit).
```

![The graph of y = 0 for x from 0 to 8.](./assets/diagrams/residuals-r-squared-and-regression-inference-picture-1.svg)

## Why it works

Human eyes struggle to spot subtle curvature along a steep diagonal line, so subtracting ŷ flattens the trend to a horizontal zero line where a residual plot can reveal patterns such as a U-shaped curve, fan-shaped widening spread, or a large vertical outlier. When positive observations follow an exponential curve or a power law, applying a logarithm to y (for exponential trends) or to both x and y (for power laws) transforms the relationship into a straight line before fitting. For slope inference under the LINE conditions on the **model errors**, the sample slope b_{1} varies normally around the true slope β_{1}. As with a one-sample t-test where estimating unknown σ with s replaces the normal curve with a heavier-tailed t-distribution, estimating the unknown error spread σ from the residuals via s_{e} to form SE_{b1} adds uncertainty to the denominator and makes t = [[b_{1} − β_{1}|SE_{b1}]] follow a t_{n − 2} distribution (leaving n − 2 degrees of freedom after fitting both the intercept b_{0} and slope b_{1}).

## The rule

**Residual**: e_{i} = y_{i} − ŷ_{i} (for ordinary least squares with an intercept, Σ e_{i} = 0). **Sums of squares and coefficient of determination** (for OLS with an intercept and SST > 0): total variation SST = Σ (y_{i} − ȳ)² splits into explained regression variation SSR = Σ (ŷ_{i} − ȳ)² plus residual error SSE = Σ (y_{i} − ŷ_{i})², so SST = SSR + SSE and R² = [[SSR|SST]] = 1 − [[SSE|SST]] (which equals r² in simple linear regression with an intercept when Pearson r is defined). **Slope inference** (H_{0}: β_{1} = 0, df = n − 2): t = [[b_{1} − 0|SE_{b1}]] and confidence interval b_{1} ± t^{*}_{n − 2} · SE_{b1}, exact under **LINE** applied to the **model errors** conditional on x (Linear mean, Independent errors, Normal errors, Equal error variance) together with n > 2, variation in x (s_{x} > 0), positive model-error variance (σ² > 0), and SE_{b1} > 0 for the observed t-statistic to be defined.

## How to do it

1. Compute residuals e_{i} = y_{i} − ŷ_{i} and plot e against x as a diagnostic: look for roughly patternless scatter around 0 with fairly steady vertical spread and no clear curve (a residual plot cannot prove randomness or constant error variance, but visible structure casts doubt on the linear model).
2. Check for outliers (large |e|) and high-leverage points (extreme x): refit without a suspect point to see whether it is influential.
3. If the scatter and residual plot bend clearly, consider a nonlinear model or try a log transformation: fit log(y) against x for an exponential relationship y = a · b^{x} with a > 0 and b > 0 (exponential growth for b > 1, exponential decay for 0 < b < 1, and constant for b = 1; in all three cases taking logarithms gives log(y) = log(a) + x · log(b), requiring all y > 0), or fit log(y) against log(x) for a power law y = a · x^{p} (taking logarithms gives log(y) = log(a) + p · log(x) for a > 0 and x > 0, which is linear in log(x) and requires all x > 0 and y > 0), and recheck the LINE diagnostics on the transformed fit.
4. Interpret R² on the scale of the response you actually fit: for a linear fit of y on x, say 'R² × 100% of the variation in [y] is explained by the linear regression on [x]'; for a log-response fit of log(y), R² is the fraction of variation explained in log(y), not in the original y.
5. Complete the remaining LINE checks for slope inference: verify independence of errors (I) from the study design (random sampling or random assignment, with no unmodeled time-series or cluster dependence), and inspect a histogram or box plot of the residuals to check approximate normality (N: especially important when n is small; a roughly symmetric, unimodal shape without strong skew or extreme outliers supports normality).
6. Compute df = n − 2 and obtain the slope standard error SE_{b1} from the slope row of regression output (usually labeled 'SE Coef' or 'Std. Error'), or calculate SE_{b1} = [[s_{e}|√{∑(x_{i} − x̄)²}]] with residual standard error s_{e} = √{[[∑ e_{i}²|n − 2]]}.
7. For a hypothesis test of H_{0}: β_{1} = β^{*} (using β^{*} = 0 for H_{0}: β_{1} = 0), evaluate t = [[b_{1} − β^{*}|SE_{b1}]] and obtain the p-value from the t_{n − 2} distribution in the tail(s) matching H_{a} (upper tail for β_{1} > β^{*}, lower tail for β_{1} < β^{*}, or two times the tail area beyond |t| for β_{1} ≠ β^{*}).
8. For a confidence interval at level C, find t^{*}_{n − 2} so that the central area C of the t_{n − 2} distribution lies between −t^{*}_{n − 2} and +t^{*}_{n − 2} (each tail has area [[1 − C|2]]), and form b_{1} ± t^{*}_{n − 2} · SE_{b1}.

## Worked example

```quarry-example
id: statistics/regression-and-anova/residuals-r-squared-and-regression-inference/example
title: Residuals, R², and slope inference on quiz scores
q: 'In the study-hours regression (ŷ = 62 + 4x, r = 0.80) across n = 22 independent students, with sample standard deviations s_{x} = 2 hours and s_{y} = 10 points, computer output reports b_{1} = 4.0 and SE_{b1} = 0.671; the residual plot shows roughly patternless scatter around zero with no systematic curve and approximately steady spread, and a histogram of residuals is roughly bell-shaped, supporting the LINE model-error assumptions. (a) Find the residual for a student who studied 5 hours and scored 85. (b) Interpret R². (c) Test H_{0}: β_{1} = 0 vs H_{a}: β_{1} ≠ 0 at α = 0.05 and compute a 95% CI for β_{1} (t^{*}_{20} = 2.086).'
steps:
- do: 'Predict at x = 5: ŷ = 62 + 4(5) = 82, so residual e = y − ŷ = 85 − 82 = +3 points.'
  because: Substituting x = 5 into the fitted line ŷ = 62 + 4x gives the predicted score of 82 for this student, and subtracting that prediction from the observed score 85 gives the signed vertical gap e = y − ŷ = +3 points (showing the student scored 3 points higher than predicted).
- do: 'Compute R² = (0.80)² = 0.64: 64% of the variation in quiz scores is explained by the linear regression on study hours.'
  because: In simple ordinary least-squares regression with an intercept, R² equals r²; the remaining 36% = [[SSE|SST]] is the fraction of variation left in the residuals around the fitted line (the regression itself cannot identify what causes that residual variation).
- do: Compute df = 22 − 2 = 20 and t = [[4.0 − 0|0.671]] ≈ +5.96; since |5.96| > 2.086 (two-sided p < 0.001 < 0.05), reject H_{0}.
  because: The sample slope sits almost 6 standard errors from zero, giving strong evidence that the true slope β_{1} is nonzero.
- do: 'Compute the 95% confidence interval: 4.0 ± 2.086(0.671) ≈ 4.0 ± 1.40 = (2.60, 5.40) points per hour.'
  because: Apply the slope confidence-interval rule b_{1} ± t^{*}_{n − 2} · SE_{b1} using t^{*}_{20} = 2.086 for df = 20.
a: |-
  (a) e = +3 points.
  (b) R² = 64% of quiz-score variation is explained by linear regression on study hours.
  (c) t ≈ +5.96 (df = 20, p < 0.001): reject H_{0}; 95% CI for β_{1} is (2.60, 5.40) points per hour.
check: 'Check all three parts: (a) ŷ(5) + e = 82 + 3 = 85 recovers the observed score; (b) rebuild R² from the output: Σ(x − x̄)² = 21 · 2² = 84, s_{e} = 0.671 · √{84} ≈ 6.15, SSE = 20 · s_{e}² ≈ 756 and SST = 21 · 10² = 2100, so R² = 1 − 756 ÷ 2100 ≈ 0.640, matching 0.80² = 0.64; (c) 4.0 ÷ 0.671 ≈ 5.961 (and 5.961 × 0.671 ≈ 4.00), for the t_{20} distribution |t| ≈ 5.961 exceeds the two-sided 0.001 critical value t^{*}_{20} ≈ 3.850 and gives two-sided p = 2 · P(T_{20} ≥ 5.961) ≈ 7.9 × 10^{-6} < 0.001 (confirming p < 0.001 and rejection at α = 0.05), the 95% CI half-width is 2.086 × 0.671 ≈ 1.40 giving 4.0 ± 1.40 = (2.60, 5.40), and 0 lies well outside (2.60, 5.40), matching the two-sided rejection of H_{0}: β_{1} = 0.'
```

## The trap

Trusting a high R² (such as 0.90) without inspecting the residual plot. A clearly curved relationship can produce a high R² for a straight line while giving systematically biased predictions at both ends and the middle.

## Other ways to see it

```quarry-ways
- label: R² as explained versus leftover variation
  text: For an ordinary least-squares fit with an intercept and positive total y-variation (SST > 0), total variation splits into explained fraction R² and leftover residual fraction 1 − R². A higher R² means a smaller residual fraction of total variation (though when comparing different datasets with different total y-variation, a higher R² can still coexist with larger absolute residual scatter).
  visual:
    kind: fraction_bars
    params:
      fractions:
      - - 16
        - 25
      - - 9
        - 25
    caption: R² = 64% (16/25) of quiz-score variance is explained by the line; 36% (9/25) stays in residuals.
- label: High leverage versus outlier versus influential
  text: A vertical outlier has a large residual |e| relative to the fitted line (though an unusual high-leverage observation can have a small residual because it pulls the fitted line toward itself). A high-leverage point sits far away horizontally from x̄. An influential point changes the slope or intercept noticeably when removed, typically combining high horizontal leverage with departure from the rest of the pattern.
- label: Why regression inference uses df = n − 2
  text: In a one-mean t-test you fit one mean parameter (μ, estimated by x̄) and also estimate the unknown variance σ², so fitting μ leaves n − 1 residual degrees of freedom. In simple linear regression you fit two mean-model coefficients (β_{0} and β_{1}, estimated by b_{0} and b_{1}), leaving n − 2 residual degrees of freedom to estimate the error variance σ².
```

## Common mistakes

```quarry-counter
- wrong: A residual plot showing a clean smooth U-shape proves the linear model fits very well because there is little random scatter.
  why: A U-shape in residuals indicates curvature and casts doubt on a straight-line mean rather than proving a good linear fit; to tell where the line overpredicts (e < 0) or underpredicts (e > 0), read the signs of the residuals relative to zero rather than relying on the curve's shape alone.
  right: A roughly patternless cloud around e = 0 is consistent with a linear model; a clear U-shape is evidence of possible nonlinearity, suggesting you should check whether a nonlinear model or transformation fits better (though apparent curvature can also occur by chance, especially in a small sample).
- wrong: R² = 0.64 means 64% of students fall directly on the regression line.
  why: R² measures the fraction of squared vertical VARIATION (variance) explained, not the fraction of individual points hitting the line.
  right: "64% of the variation in quiz scores is accounted for by the linear relationship with study hours."
```

## Tips

- Always memorize residual order with alphabetical order: e = Actual (y) − Predicted (ŷ).
- Scan the residual plot from left to right and compare the vertical spread at low x against high x: a funnel or fan shape that widens across x signals unequal error variance (breaking the E condition of LINE), which makes the ordinary slope standard error SE_{b1} and t-inference unreliable even when the mean trend is straight.

## Reminders

```quarry-remind
- skill: Logarithms and exponential models
  text: For a > 0 and b > 0 (with b ≠ 1 for exponential growth or decay), taking log_{10}(y) turns y = a · b^{x} into a straight line log_{10}(y) = log_{10}(a) + x · log_{10}(b).
- skill: Hypothesis testing and t-intervals
  text: Slope inference uses the same t-test and confidence-interval framework from the earlier Inference and hypothesis testing unit, swapping df = n − 1 for df = n − 2.
```

## Practice ladder

```quarry-ladder
- id: statistics/regression-and-anova/residuals-r-squared-and-regression-inference/ladder/rung-1-sse-r2-check
  title: 'Rung 1: verifying residuals sum to zero and R² = 1 − SSE/SST'
  q: Using our four-point model ŷ = 1.8 + 0.8x on (1, 2), (3, 6), (5, 4), (7, 8) (where SST = 20 and r = 0.80), compute all four residuals, verify Σ e_{i} = 0, compute SSE, and confirm 1 − [[SSE|SST]] = r².
  steps:
  - do: 'Compute predicted values ŷ = 1.8 + 0.8x: at x = 1, 3, 5, 7 we get ŷ = 2.6, 4.2, 5.8, 7.4.'
    because: Each step of +2 in x raises ŷ by +1.6.
  - do: 'Subtract ŷ from y for residuals: e = (2 − 2.6, 6 − 4.2, 4 − 5.8, 8 − 7.4) = (−0.6, +1.8, −1.8, +0.6); their sum is −0.6 + 1.8 − 1.8 + 0.6 = 0.'
    because: Ordinary least-squares residuals with an intercept always sum to zero.
  - do: 'Square and sum: SSE = 0.36 + 3.24 + 3.24 + 0.36 = 7.20; then 1 − [[7.20|20]] = 1 − 0.36 = 0.64 = (0.80)².'
    because: SSE ÷ SST is the unexplained 36% share, leaving 64% explained.
  a: 'Residuals: −0.6, +1.8, −1.8, +0.6 (sum 0); SSE = 7.20; R² = 1 − [[7.20|20]] = 0.64 = r².'
  check: 'Verify each signed residual via ŷ_{i} + e_{i} = y_{i}: 2.6 + (−0.6) = 2, 4.2 + 1.8 = 6, 5.8 + (−1.8) = 4, and 7.4 + 0.6 = 8, recovering all four observed y-values (and confirming every sign as well as Σ e_{i} = 0). Then compute SSR directly from ŷ and ȳ = 5: Σ (ŷ_{i} − ȳ)² = (−2.4)² + (−0.8)² + (0.8)² + (2.4)² = 5.76 + 0.64 + 0.64 + 5.76 = 12.80, and SSR + SSE = 12.80 + 7.20 = 20 = SST (with [[12.80|20]] = 0.64).'
- id: statistics/regression-and-anova/residuals-r-squared-and-regression-inference/ladder/rung-2-log-transformation
  title: 'Rung 2: predicting from a log-transformed exponential regression'
  q: A curved bacterial growth scatter plot becomes linear after taking log_{10}(y), giving log_{10}(ŷ) = 2.0 + 0.3x (where x is hours). Predict the bacterial count ŷ at x = 4 hours.
  steps:
  - do: 'Substitute x = 4 into the linear log equation: log_{10}(ŷ) = 2.0 + 0.3(4) = 2.0 + 1.2 = 3.2.'
    because: The linear model predicts log_{10}(y), not raw y.
  - do: 'Undo the base-10 logarithm by exponentiating: ŷ = 10^{3.2} ≈ 1,585 cells.'
    because: If log_{10}(ŷ) = 3.2, then ŷ = 10^{3.2}.
  a: Back-transformed predicted count at 4 hours is 10^{3.2} ≈ 1,585 cells.
  check: Using the unrounded hourly growth factor 10^{0.3} ≈ 1.9952623 gives 100 × (10^{0.3})^{4} ≈ 1,584.893, which rounds to 1,585 cells (and since 10^{0.3} ≈ 2.0, the quick doubling check 100 → 200 → 400 → 800 → 1,600 confirms the magnitude).
```

## Flash cards

```quarry-flash
- id: statistics/regression-and-anova/residuals-r-squared-and-regression-inference/flash/residual-sign
  q: If a data point lies below the regression line, is its residual positive or negative?
  a: Negative, because e = y − ŷ and observed y is smaller than predicted ŷ.
- id: statistics/regression-and-anova/residuals-r-squared-and-regression-inference/flash/slope-df
  q: What are the degrees of freedom for a simple linear regression slope t-test on n paired points?
  a: df = n − 2.
```
