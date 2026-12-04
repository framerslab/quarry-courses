---
id: ac2c13e3-def5-5d28-bed3-86c86ac795a3
slug: practice
title: 'Exponential and logarithmic inequalities: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-and-logarithmic-inequalities
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Exponential and logarithmic inequalities: practice

## Worked examples

```quarry-examples
- title: One inequality, two methods
  q: 'Solve 9^{x} < 27 by matching bases, and again by taking logarithms. In plain words: both routes have to give the same answer.'
  steps:
  - do: "3^{2x} < 3³."
    because: "9 = 3² and 27 = 3³, so both sides are powers of 3."
  - do: "2x < 3, so x < [[3|2]]."
    because: The base 3 is above 1, so the direction is kept; dividing both sides by the positive number 2 keeps it too.
  - do: 'By logarithms: x · ln 9 < ln 27, so x < [[ln 27|ln 9]].'
    because: Both sides are positive, so taking ln keeps the order, and ln 9 is positive, so dividing by it keeps the direction.
  - do: '[[ln 27|ln 9]] = [[3 · ln 3|2 · ln 3]] = [[3|2]].'
    because: ln 27 = ln (3³) = 3 · ln 3 and ln 9 = ln (3²) = 2 · ln 3, and the common factor ln 3 cancels.
  a: x < [[3|2]]
  check: 'At x = [[3|2]], 9^{3/2} = (√{9})³ = 3³ = 27, so the sides are equal there. 9^{x} increases as x increases, so it is below 27 exactly for x < [[3|2]]: x = 1 gives 9 and x = 2 gives 81.'
  id: college-algebra/exponential-and-logarithmic-inequalities/example/one-inequality-two-methods
- title: A logarithm with a domain to watch
  q: 'Solve ln (5 − x) > ln (x + 1). In plain words: both inputs must be positive, and then the larger input has the larger logarithm.'
  steps:
  - do: "5 − x > 0 and x + 1 > 0, so −1 < x < 5."
    because: 'Both inputs must be positive: the first needs x < 5 and the second needs x > −1.'
  - do: "5 − x > x + 1."
    because: The base e is above 1, so positive inputs stand in the same order as their logarithms.
  - do: "4 > 2x, so x < 2."
    because: Adding x to both sides and subtracting 1 from both sides gives 4 > 2x; dividing both sides by the positive number 2 keeps the direction.
  - do: −1 < x < 2.
    because: A solution has to meet the domain conditions and the comparison together, and x < 2 already implies x < 5.
  a: −1 < x < 2
  check: 'At x = 2 both inputs are 3, so the logarithms are equal there. For −1 < x < 2 the difference (5 − x) − (x + 1) = 4 − 2x is positive, so the left input is the larger and so is its logarithm: x = 0 gives ln 5 ≈ 1.61 against ln 1 = 0. At x = 3 the inputs are 2 and 4, and the left logarithm is the smaller. At x = −1 the right input is 0, where the logarithm is not defined.'
  id: college-algebra/exponential-and-logarithmic-inequalities/example/a-logarithm-with-a-domain-to-watch
```

## Traps

```quarry-traps
- Keeping the direction when the base is between 0 and 1.
- Dividing by ln of a number between 0 and 1, which is negative, without reversing the direction.
- 'Taking a logarithm when the other side is 0 or negative. Isolate the power first: 2^{x} − 5 > −3 becomes 2^{x} > 2, which has a positive side. Once the power stands alone against 0 or a negative number, it is positive, so the sign alone decides.'
- Dropping the domain condition of a logarithm.
- Stopping at the boundary value when the setting asks for a whole number or for t ≥ 0.
```

## Quick checks

```quarry-quick
- q: Solve 2^{x} < 16.
  a: "2^{x} < 2⁴, so x < 4."
  id: college-algebra/exponential-and-logarithmic-inequalities/quick/solve-2-x-16
- q: Solve ([[1|3]])^{x} ≥ [[1|9]].
  a: ([[1|3]])^{x} ≥ ([[1|3]])², and the base is between 0 and 1, so x ≤ 2.
  id: college-algebra/exponential-and-logarithmic-inequalities/quick/solve-1-3-x-1-9
- q: Solve e^{x} > 7.
  a: x > ln 7 ≈ 1.946.
  id: college-algebra/exponential-and-logarithmic-inequalities/quick/solve-e-x-7
- q: Solve 4^{x} > −2.
  a: 'Every real number: 4^{x} is always positive.'
  id: college-algebra/exponential-and-logarithmic-inequalities/quick/solve-4-x-2
- q: Solve log_{5} x ≤ 2.
  a: "0 < x ≤ 25."
  id: college-algebra/exponential-and-logarithmic-inequalities/quick/solve-log-5-x-2
- q: Solve ln x ≥ 1.
  a: x ≥ e ≈ 2.718.
  id: college-algebra/exponential-and-logarithmic-inequalities/quick/solve-ln-x-1
- q: What is the domain condition of log (x − 4)?
  a: x − 4 > 0, so x > 4.
  id: college-algebra/exponential-and-logarithmic-inequalities/quick/what-is-the-domain-condition-of
- q: A quantity grows each year and passes a level at t ≈ 4.7. If only whole years count, when is it first above the level?
  a: After 5 years.
  id: college-algebra/exponential-and-logarithmic-inequalities/quick/a-quantity-grows-each-year-and
```
