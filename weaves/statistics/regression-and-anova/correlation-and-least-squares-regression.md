---
id: b3bf4d74-da0b-5896-a0f9-4a3ae73e4522
slug: correlation-and-least-squares-regression
title: Correlation and least-squares regression
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: statistics/regression-and-anova/correlation-and-least-squares-regression
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Correlation and least-squares regression

## In plain words

Picture adjusting a straight ruler across a cloud of dots until the total squared vertical gaps between the dots and the ruler are as small as possible. When two quantitative variables are paired on each individual, a **scatter plot** shows those dots so you can inspect their direction, form, and strength. **Pearson correlation** r (from −1 to +1) summarizes the linear association: its sign gives the direction (positive for an upward trend, negative for a downward trend, 0 for no linear trend), while |r| measures how tightly the points follow a straight line. The **least-squares regression line** ŷ = b_{0} + b_{1}x is that best-fitting ruler, predicting y from x by minimizing squared vertical errors and always pivoting through the center of mass (x̄, ȳ).

## Picture

```quarry-visual
kind: explorer
name: lines
params:
  m: 1.5
  b: 2
caption: Slide the slope m (representing b_{1}) and the intercept b (representing b_{0}) to see how changing each parameter tilts or shifts a regression line.
```

![graph](./assets/diagrams/correlation-and-least-squares-regression-picture-1.svg)

## Why it works

Correlation r sums the products of standardized z-scores and divides by n − 1: r = [[1|n − 1]] Σ z_{xi} z_{yi}. Because z-scores strip away measurement units, r stays unchanged if you convert inches to centimeters; and because multiplication is commutative (z_{xi} z_{yi} = z_{yi} z_{xi}), swapping x and y merely reverses the two factors in each product and leaves r unchanged. Turning correlation into a prediction line scales r back into the ratio of units via b_{1} = r · [[s_{y}|s_{x}]]: every 1-standard-deviation shift in x predicts an r-standard-deviation shift in y, pulling predictions toward the mean ȳ whenever |r| < 1 (regression to the mean). Least squares also forces the fitted line to pass through (x̄, ȳ): for any slope b_{1}, if the residuals had a nonzero mean ē, shifting the intercept up by ē would lower the residual sum of squares SSE = Σ (y_{i} − ŷ_{i})² by nē², so the minimizing line must have mean residual 0, mean fitted value ȳ, and b_{0} = ȳ − b_{1}x̄.

## The rule

**Correlation** (defined when both s_{x} > 0 and s_{y} > 0): r = [[1|n − 1]] Σ ([[x_{i} − x̄|s_{x}]])([[y_{i} − ȳ|s_{y}]]), with −1 ≤ r ≤ 1. **Least-squares regression line** (uniquely determined when s_{x} > 0): ŷ = b_{0} + b_{1}x, where b_{1} = [[Σ(x_{i} − x̄)(y_{i} − ȳ)|Σ(x_{i} − x̄)²]] and b_{0} = ȳ − b_{1}x̄. When s_{y} > 0 as well, b_{1} = r · [[s_{y}|s_{x}]]; when s_{y} = 0 (all y-values identical), r is undefined while the centered-sums formula still gives b_{1} = 0 and the fitted line is ŷ = ȳ. Predictions are best supported inside the observed x-range; **extrapolation** outside that range requires outside domain or model justification because the linear trend is unverified there.

## How to do it

1. Plot the scatter plot first and describe four features: direction (positive, negative, or no clear direction), form (linear, curved, or no discernible form), strength (weak, moderate, or strong), and unusual points.
2. Verify the pattern is reasonably linear before relying on Pearson r (a curved U-shape can give r = 0 despite a perfect relationship).
3. Compute the slope b_{1} = [[Σ(x_{i} − x̄)(y_{i} − ȳ)|Σ(x_{i} − x̄)²]], or use b_{1} = r · [[s_{y}|s_{x}]] when given summary statistics.
4. Anchor the line at (x̄, ȳ) to solve for the intercept: b_{0} = ȳ − b_{1}x̄.
5. Plug an in-range x into ŷ = b_{0} + b_{1}x for predictions, and interpret slope and intercept in context with units.

## Worked example

```quarry-example
id: statistics/regression-and-anova/correlation-and-least-squares-regression/example
title: Finding the regression line of quiz scores on study hours
q: In a hypothetical study observing students' self-selected study times, study time x (hours) has x̄ = 4, s_{x} = 2; quiz score y (points) has ȳ = 78, s_{y} = 10; and correlation r = 0.80 (linear scatter plot, study times from 1 to 7 hours). Find the least-squares regression line, interpret b_{1}, and predict the score for 5 hours of study.
steps:
- do: 'Compute the slope: b_{1} = r · [[s_{y}|s_{x}]] = 0.80 × [[10|2]] = 0.80 × 5 = 4.0 points per hour.'
  because: Multiplying r by s_{y} ÷ s_{x} converts standardized correlation into y-units per x-unit.
- do: 'Compute the y-intercept: b_{0} = ȳ − b_{1}x̄ = 78 − 4.0(4) = 78 − 16 = 62 points.'
  because: Every ordinary least-squares line with an intercept passes through the mean point (x̄, ȳ) = (4, 78) (a fit constrained through the origin need not).
- do: 'Write the equation ŷ = 62 + 4x and interpret b_{1}: each additional hour of study is associated with an average predicted increase of 4.0 quiz points.'
  because: In ŷ = 62 + 4x, increasing x by 1 hour adds 4(1) = 4 points to the predicted score ŷ; avoid causal wording ('causes') because study hours were observed rather than randomly assigned.
- do: 'Predict at x = 5 (inside the observed range 1 to 7): ŷ = 62 + 4(5) = 82 points.'
  because: Interpolation within [1, 7] stays where the linear pattern was actually checked.
a: ŷ = 62 + 4x; each extra study hour predicts +4.0 points on average; predicted score at 5 hours is 82 points.
check: 'Check the fitted line at two points: at the mean point x̄ = 4, 62 + 4(4) = 78 = ȳ; and at x = 5, z_{x} = [[5 − 4|2]] = +0.5 gives predicted y = 78 + 0.80(0.5)(10) = 82, matching 62 + 4(5) = 82 (verifying both (4, 78) and (5, 82) uniquely confirms slope 4 and intercept 62).'
```

## The trap

Swapping s_{x} and s_{y} in b_{1} = r · [[s_{y}|s_{x}]], or extrapolating the line far outside the observed x-range (for example predicting a quiz score of 62 + 4(20) = 142 points for 20 study hours).

## Other ways to see it

```quarry-ways
- label: As a scatter cloud with best-fit line
  text: Plotting the four observations (1, 2), (3, 6), (5, 4), and (7, 8) beside ŷ = 1.8 + 0.8x shows the line balancing vertical misses above and below; the fifth dot on the line marks the mean point (x̄, ȳ) = (4, 5), not an extra observation.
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
        - ""
      - - 3
        - 6
        - ""
      - - 4
        - 5
        - (x̄, ȳ)
      - - 5
        - 4
        - ""
      - - 7
        - 8
        - ""
    caption: Regression line ŷ = 1.8 + 0.8x with the four observations and an extra labeled dot marking the mean point (4, 5) on the line.
- label: Correlation is symmetric; regression is NOT
  text: Swapping x and y leaves r unchanged, yet whenever |r| < 1 it produces a DIFFERENT regression line because predicting x from y minimizes horizontal squared errors instead of vertical squared errors (the two lines coincide only when |r| = 1, where every point already sits on one line).
- label: Why r = 0 does not mean 'no relationship'
  text: Correlation measures LINEAR association alone. Points on a symmetric parabola y = x² over x in {−2, −1, 0, 1, 2} follow a deterministic rule yet have r = 0 because the left downhill side cancels the right uphill side.
```

## Common mistakes

```quarry-counter
- wrong: A correlation of r = 0.80 means the regression line has slope 0.80.
  why: r is unitless, while slope b_{1} = r · [[s_{y}|s_{x}]] depends on the scales of x and y.
  right: For nonzero r, b_{1} equals r only when s_{x} = s_{y} (when r = 0, both equal 0 for any spreads); with s_{y} = 10 and s_{x} = 2, r = 0.80 gives b_{1} = 4.0.
- wrong: Because r = 0.85 between city fire trucks dispatched and fire damage, sending fewer trucks reduces fire damage.
  why: 'Correlation does not prove causation: fire size is a confounding variable driving both trucks dispatched and damage.'
  right: Strong correlation reveals association and aids prediction, while causal claims require experimental design or causal analysis.
```

## Tips

- Check the slope's units right after computing b_{1} = r · [[s_{y}|s_{x}]]: multiplying dimensionless r by (y-units) ÷ (x-units) must give y-units per x-unit (such as quiz points per study hour); swapping s_{x} and s_{y} flips the units upside down.
- Quick sanity check for ordinary least-squares regression with an intercept: plug x̄ into your equation and verify you get ȳ back (this catches intercept errors, though a line with the wrong slope can also pass through (x̄, ȳ), so verify the slope separately).

## Reminders

```quarry-remind
- skill: Slope as output change over input change
  text: 'From linear functions, slope equals rise over run: in regression, b_{1} = r · [[s_{y}|s_{x}]] keeps y-units on top and x-units on the bottom.'
- skill: z-scores
  text: A z-score z = [[x − x̄|s]] counts how many standard deviations an observation sits from the mean, removing measurement units.
```

## Practice ladder

```quarry-ladder
- id: statistics/regression-and-anova/correlation-and-least-squares-regression/ladder/rung-1-raw-four-points
  title: 'Rung 1: computing r and the regression line from four points'
  q: Compute x̄, ȳ, Pearson r, and the least-squares line for the four paired points (1, 2), (3, 6), (5, 4), and (7, 8).
  steps:
  - do: 'Find means: x̄ = [[1 + 3 + 5 + 7|4]] = 4; ȳ = [[2 + 6 + 4 + 8|4]] = 5.'
    because: Centering around (4, 5) prepares the deviations (x_{i} − x̄) and (y_{i} − ȳ).
  - do: 'Compute squared deviations: x − 4 = (−3, −1, +1, +3) gives sum of squares S_{xx} = Σ (x_{i} − x̄)² = 9 + 1 + 1 + 9 = 20; y − 5 = (−3, +1, −1, +3) gives S_{yy} = Σ (y_{i} − ȳ)² = 9 + 1 + 1 + 9 = 20.'
    because: Summing squared deviations around each mean gives the numerators of s_{x} = √{[[S_{xx}|n − 1]]} and s_{y} = √{[[S_{yy}|n − 1]]}.
  - do: Compute the sum of cross-products S_{xy} = Σ (x_{i} − x̄)(y_{i} − ȳ) = (−3)(−3) + (−1)(1) + (1)(−1) + (3)(3) = 9 − 1 − 1 + 9 = 16, giving r = [[S_{xy}|√{S_{xx} · S_{yy}}]] = [[16|√{20 · 20}]] = [[16|20]] = 0.80.
    because: Substituting s_{x} = √{[[S_{xx}|n − 1]]} and s_{y} = √{[[S_{yy}|n − 1]]} into the rule r = [[1|n − 1]] Σ z_{xi} z_{yi} cancels the n − 1 factor, leaving r = [[S_{xy}|√{S_{xx} · S_{yy}}]].
  - do: Find b_{1} = [[S_{xy}|S_{xx}]] = [[16|20]] = 0.80 and b_{0} = 5 − 0.80(4) = 1.80, giving ŷ = 1.8 + 0.8x.
    because: By algebra b_{1} = r · [[s_{y}|s_{x}]] = [[S_{xy}|S_{xx}]], and the line passes through (4, 5). Here b_{1} happens to equal r = 0.80 only because S_{xx} = S_{yy} = 20 makes s_{x} = s_{y}; in general b_{1} ≠ r.
  a: x̄ = 4, ȳ = 5, r = 0.80, and ŷ = 1.8 + 0.8x.
  check: 'Check r by the z-score rule: s_{x} = s_{y} = √{[[20|3]]}, so s_{x} · s_{y} = [[20|3]], Σ z_{xi} z_{yi} = 16 ÷ [[20|3]] = 2.4, and r = [[2.4|3]] = 0.80. Check the fitted line at two points: at x̄ = 4, 1.8 + 0.8(4) = 5 = ȳ, and at x = 7, 1.8 + 0.8(7) = 7.4 matches ȳ + r(7 − x̄) · [[s_{y}|s_{x}]] = 5 + 0.80(3)(1) = 7.4, confirming both slope 0.8 and intercept 1.8.'
- id: statistics/regression-and-anova/correlation-and-least-squares-regression/ladder/rung-2-extrapolation-warning
  title: 'Rung 2: interpreting intercept and avoiding extrapolation'
  q: In a sample of children aged 2 to 12 years, height ŷ (cm) = 74 + 6.2x (age x in years). Predict height at age 8, interpret the intercept b_{0} = 74, and explain why predicting height at age 30 is invalid.
  steps:
  - do: 'At age x = 8 (inside [2, 12]): ŷ = 74 + 6.2(8) = 74 + 49.6 = 123.6 cm.'
    because: Age 8 lies well inside the observed age range [2, 12] where childhood growth is roughly linear.
  - do: 'Interpret b_{0} = 74: at x = 0 years (birth), the line predicts 74 cm, far above typical newborn length (about 50 cm).'
    because: Age 0 lies outside [2, 12], so the intercept itself is an extrapolation and serves only as a mathematical anchor for the line on [2, 12].
  - do: 'At age x = 30: the formula outputs 74 + 6.2(30) = 260 cm (over 8.5 feet tall), which fails because human growth stops in late adolescence.'
    because: Extrapolating past x = 12 assumes the straight-line trend continues where no data supports it.
  a: Predicted height at age 8 is 123.6 cm; b_{0} = 74 cm extrapolates outside [2, 12] (unrealistic for a newborn); age 30 is invalid extrapolation (260 cm) because growth levels off after adolescence.
  check: 'Anchor at the observed endpoints: ŷ(2) = 74 + 12.4 = 86.4 cm and ŷ(12) = 74 + 74.4 = 148.4 cm. Stepping 6 years forward from age 2 gives 86.4 + 6(6.2) = 123.6 cm (confirming age 8), and stepping 18 years past age 12 gives 148.4 + 18(6.2) = 260 cm (confirming how far the line overshoots outside [2, 12]).'
```

## Flash cards

```quarry-flash
- id: statistics/regression-and-anova/correlation-and-least-squares-regression/flash/slope-formula
  q: How is least-squares slope b_{1} computed from r, s_{x}, and s_{y}?
  a: When both s_{x} > 0 and s_{y} > 0, b_{1} = r · [[s_{y}|s_{x}]], and the intercept is b_{0} = ȳ − b_{1}x̄.
- id: statistics/regression-and-anova/correlation-and-least-squares-regression/flash/guaranteed-point
  q: Which single point is every least-squares regression line with an intercept guaranteed to pass through?
  a: The mean point (x̄, ȳ) (for every least-squares regression line with an intercept).
```
