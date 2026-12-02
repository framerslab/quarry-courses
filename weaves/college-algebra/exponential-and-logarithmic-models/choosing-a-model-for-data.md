---
id: "17778e42-4399-5acf-aa75-63366cbe965c"
slug: choosing-a-model-for-data
title: Choosing a model for data
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-and-logarithmic-models/choosing-a-model-for-data
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Choosing a model for data

## In plain words

Before fitting a formula to data, read its shape. Equal steps in x that add the same amount to y point to a **linear** model. Equal steps in x that multiply a positive y by the same factor other than 1 point to an **exponential** model. A y that rises quickly and then more and more slowly, adding the same amount each time x is multiplied by the same factor, points to a **logarithmic** model. A y that rises slowly, then quickly, then levels off at a ceiling points to a **logistic** model. It is like telling birds apart by their song before you look for their names: the pattern comes first.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - 'equal x-steps, constant differences: linear'
  - 'equal x-steps, positive y, a constant ratio other than 1: exponential'
  - 'positive x multiplied by a fixed factor other than 1, equal nonzero additions: logarithmic'
  - 'an S-shape toward a ceiling: try a logistic model'
caption: Read the data's signature.
```

## Why it works

Each model has a signature. a + mx adds m for each unit step in x. a · b^{x} multiplies by b for each unit step. a + c log x adds c log k whenever x is multiplied by k. A logistic model's growth is fastest at half its ceiling, or at the start if it starts at or above half, and fades toward 0 near the ceiling. Testing differences, ratios and the behavior near the top checks those signatures.

## The rule

Equal x-steps with constant differences: linear. Equal x-steps with positive y and a constant ratio other than 1: exponential. Positive x multiplied by a fixed factor other than 1, with equal nonzero additions in y: logarithmic. Slow, then fast, then leveling off at a ceiling: an S-shape, for which a logistic model is a candidate; a logistic formula that matches the data fits those observations.

## How to do it

1. For the linear and exponential tests, use x-values in equal steps.
2. Compute differences of consecutive y-values; constant differences fit a linear model.
3. If every y is positive, compute ratios of consecutive y-values; a constant ratio other than 1 fits an exponential model.
4. For the logarithmic test, use positive x-values that multiply by a fixed factor other than 1 and look for equal nonzero additions in y; otherwise look for an S-shape that bends toward a ceiling (logistic).

## Worked example

```quarry-example
title: Ratios point to a formula
q: 'For x = 0, 1, 2, 3 the data are y = 5, 7.5, 11.25, 16.875. Choose a model and write it. In plain words: test differences, then ratios.'
steps:
- do: 'Differences: 2.5, 3.75, 5.625, not constant.'
  because: So the model is not linear.
- do: 'Ratios: [[7.5|5]] = 1.5, [[11.25|7.5]] = 1.5, [[16.875|11.25]] = 1.5, constant.'
  because: Equal x-steps, positive y and a constant ratio other than 1 fit an exponential model.
- do: y = 5 · 1.5^{x}.
  because: The value at x = 0 is a = 5 and the ratio is b = 1.5.
a: 'exponential: y = 5 · 1.5^{x}'
check: "5 · 1.5^{x} at x = 0, 1, 2, 3 gives 5, 7.5, 11.25, 16.875, the data."
id: college-algebra/exponential-and-logarithmic-models/choosing-a-model-for-data/example
```

## The trap

Calling every curve that bends exponential. Data of the form y = a · b^{x} have a constant ratio at equal x-steps (a shifted model such as 20 + 70e^{−kt} has constant ratios in y − 20 instead); logarithmic and logistic data bend too, and linear, exponential and logarithmic data can fall as well as rise (a negative slope, exponential decay, a negative coefficient on log x); only the logistic growth model of this unit always rises.

## Other ways to see it

```quarry-ways
- label: With differences and ratios
  text: 'For x = 0, 1, 2, 3: y = 4, 7, 10, 13 has differences 3, 3, 3: linear. y = 4, 6, 9, 13.5 has ratios 1.5, 1.5, 1.5: exponential.'
  visual:
    kind: fntable
    params:
      in: x
      out: "y"
      x:
      - 0
      - 1
      - 2
      - 3
      "y":
      - 4
      - 6
      - 9
      - 13.5
    caption: 'Constant ratios: each y is 1.5 times the one before.'
- label: With doubling x
  text: 'For x = 1, 2, 4, 8: y = 2, 5, 8, 11 adds 3 each time x doubles. That is y = 2 + 3 log_{2} x, a logarithmic model.'
- label: With a ceiling
  text: 'y ≈ 10, 23.2, 45.1, 69.1, 85.8, 94.3 for x = 0 to 5 grows slowly, then fast, then slows. Neither differences nor ratios are steady, and the values bend toward a ceiling: they are values of [[100|1 + 9e^{−x}]], a logistic model with ceiling 100.'
```

## Common mistakes

```quarry-counter
- wrong: y = 2, 5, 8, 11 at x = 1, 2, 4, 8 is linear because it goes up by 3.
  why: 'The x-steps are not equal: x doubles each time.'
  right: 'Equal additions when x doubles: logarithmic.'
- wrong: y ≈ 10, 23.2, 45.1, 69.1, 85.8, 94.3 at x = 0 to 5 is exponential because it grows fast.
  why: Its ratios fall from about 2.32 toward 1 and it bends toward a ceiling.
  right: 'Logistic: [[100|1 + 9e^{−x}]].'
```

## Tips

- Equal x-steps, constant differences: a linear fit.
- Equal x-steps, a constant positive ratio other than 1: an exponential fit.
- Doubling a positive x adds the same nonzero amount: try a logarithmic model.

## Reminders

```quarry-remind
- skill: Ratios of consecutive values
  text: 'Divide each y-value by the one before it: 9 ÷ 6 = 1.5.'
- skill: Logarithms of powers of 2
  text: log_{2} 1 = 0, log_{2} 2 = 1, log_{2} 4 = 2, log_{2} 8 = 3.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: linear'
  q: x = 0, 1, 2, 3 and y = 3, 7, 11, 15. Which model fits?
  steps:
  - do: 'Differences: 4, 4, 4.'
    because: Subtract consecutive y-values.
  - do: 'Constant differences mean linear: y = 3 + 4x.'
    because: Start 3, slope 4.
  a: linear, y = 3 + 4x
  check: "3 + 4x at x = 0, 1, 2, 3 gives 3, 7, 11, 15, the data."
  id: college-algebra/exponential-and-logarithmic-models/choosing-a-model-for-data/ladder/rung-1-linear
- title: 'Rung 2: logarithmic'
  q: x = 1, 2, 4, 8 and y = 2, 5, 8, 11. Which model fits?
  steps:
  - do: Each time x doubles, y goes up by 3.
    because: Consecutive x-values have the ratio 2 (1, 2, 4, 8), and consecutive y-values have the difference 3 (2, 5, 8, 11).
  - do: y = 2 + 3 log_{2} x.
    because: At x = 1, log_{2} 1 = 0, so the constant is 2; each doubling adds 3.
  a: logarithmic, y = 2 + 3 log_{2} x
  check: At x = 1, 2, 4, 8, log_{2} x is 0, 1, 2, 3, so y is 2, 5, 8, 11, the data.
  id: college-algebra/exponential-and-logarithmic-models/choosing-a-model-for-data/ladder/rung-2-logarithmic
- title: 'Rung 3: logistic'
  q: x = 0 to 5 and y ≈ 10, 23.2, 45.1, 69.1, 85.8, 94.3. Which kind of model fits?
  steps:
  - do: 'Differences: 13.2, 21.9, 24.0, 16.7, 8.5: they rise and then fall.'
    because: At equal steps of x a linear model has equal differences. These are unequal, so a line does not fit.
  - do: 'Ratios: about 2.32, 1.94, 1.53, 1.24, 1.10: falling toward 1.'
    because: At equal steps of x an unshifted exponential model a · b^{x} has equal ratios. These are unequal, so it does not fit.
  - do: Slow, then fast, then slowing toward a ceiling.
    because: An S-shape makes a logistic model a candidate; the check shows a logistic formula fits the table.
  a: logistic
  check: '[[100|1 + 9e^{−x}]] at x = 0, 1, 2, 3, 4, 5 gives 10.0, 23.2, 45.1, 69.1, 85.8, 94.3 to one decimal, the data; for example, at x = 3, 9e^{−3} ≈ 0.44808 and [[100|1.44808]] ≈ 69.1.'
  id: college-algebra/exponential-and-logarithmic-models/choosing-a-model-for-data/ladder/rung-3-logistic
- title: 'Rung 4: exponential decay'
  q: x = 0, 1, 2, 3 and y = 64, 48, 36, 27. Choose a model and write it.
  steps:
  - do: 'Ratios: [[48|64]] = 0.75, [[36|48]] = 0.75, [[27|36]] = 0.75.'
    because: Constant ratios.
  - do: y = 64 · 0.75^{x}, a decay because 0.75 < 1.
    because: a = 64 and b = 0.75.
  a: y = 64 · 0.75^{x}
  check: "64 · 0.75^{x} at x = 0, 1, 2, 3 gives 64, 48, 36, 27, the data."
  id: college-algebra/exponential-and-logarithmic-models/choosing-a-model-for-data/ladder/rung-4-exponential-decay
```

## Flash cards

```quarry-flash
- q: y = 2, 6, 18, 54 at x = 0, 1, 2, 3. Which model?
  a: 'Exponential: the ratio is 3, so y = 2 · 3^{x}.'
  id: college-algebra/exponential-and-logarithmic-models/choosing-a-model-for-data/flash/y-2-6-18-54
- q: y = 1, 3, 5, 7 at x = 1, 10, 100, 1,000. Which model?
  a: 'Logarithmic: y = 1 + 2 log x.'
  id: college-algebra/exponential-and-logarithmic-models/choosing-a-model-for-data/flash/y-1-3-5-7
- q: What shape suggests a logistic model?
  a: 'An S-shape: slow growth, then fast, then a leveling off at a ceiling. A logistic formula that matches the data fits those observations; other S-shaped models exist.'
  id: college-algebra/exponential-and-logarithmic-models/choosing-a-model-for-data/flash/what-shape-suggests-a-logistic-model
```
