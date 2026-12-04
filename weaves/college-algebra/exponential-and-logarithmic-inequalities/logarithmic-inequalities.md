---
id: "232f9239-236b-5b2e-a2c7-e54bb2bbb243"
slug: logarithmic-inequalities
title: Logarithmic inequalities
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-and-logarithmic-inequalities/logarithmic-inequalities
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Logarithmic inequalities

## In plain words

A **logarithmic inequality** has the variable inside a logarithm, as in log_{2} x < 3. Two things have to hold. First, a logarithm is defined only for a positive input, so x > 0. Second, log_{2} is an increasing function and 3 = log_{2} 8, so log_{2} x < log_{2} 8 exactly when x < 8. Together: 0 < x < 8. It is like a fairground ride with a height limit and a minimum age: a rider has to meet both conditions, and meeting one is not enough.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - log_{2} x < 3
  - 'domain: x > 0'
  - 'comparison: x < 8'
  - 'solution: 0 < x < 8'
caption: Two conditions, both needed.
```

## Why it works

The function log_{b} x is the inverse of b^{x}. For b above 1, b^{x} is increasing, and the inverse of an increasing function is increasing too, so two positive inputs stand in the same order as their logarithms. For b between 0 and 1 both functions are decreasing and the order reverses. The inputs have to be positive because b^{x} takes only positive values, so only positive numbers have logarithms.

## The rule

For b > 1 and positive u and v: log_{b} u < log_{b} v exactly when u < v. So log_{b} u < c exactly when 0 < u < b^{c}, and log_{b} u > c exactly when u > b^{c}. For 0 < b < 1 the comparisons between u and v, and between u and b^{c}, reverse. In every case each input of a logarithm must be positive.

## How to do it

1. Write the domain conditions: every input of a logarithm must be positive.
2. Arrange the inequality as one logarithm compared with a number, or as two logarithms with the same base compared with each other.
3. Replace it by the comparison of the inputs, or of the input with the power b^{c}: keep the direction when b > 1 and reverse it when 0 < b < 1.
4. Solve, and keep only the values that also meet the domain conditions.

## Worked example

```quarry-example
title: A common logarithm
q: 'Solve log (2x + 1) ≤ 1, where log is the logarithm with base 10. In plain words: the input must be positive, and it must be at most 10¹.'
steps:
- do: "2x + 1 > 0, so x > −[[1|2]]."
  because: The input of a logarithm must be positive; subtracting 1 and dividing by the positive number 2 keeps the direction.
- do: "2x + 1 ≤ 10."
  because: The base 10 is above 1, so log (2x + 1) ≤ 1 = log 10 exactly when the input is at most 10.
- do: "2x ≤ 9, so x ≤ [[9|2]]."
  because: Subtracting 1 from both sides and dividing both sides by the positive number 2 keeps the direction.
- do: −[[1|2]] < x ≤ [[9|2]].
  because: A solution has to meet the domain condition and the comparison together.
a: −[[1|2]] < x ≤ [[9|2]]
check: 'At x = [[9|2]] the input is 10 and log 10 = 1, so the sides are equal. As x rises from −[[1|2]], the input 2x + 1 rises from 0 and log (2x + 1) increases, so it is at most 1 exactly up to x = [[9|2]]: x = 0 gives log 1 = 0, and x = 10 gives log 21 ≈ 1.32, which is too large. At x = −[[1|2]] the input is 0, where the logarithm is not defined.'
id: college-algebra/exponential-and-logarithmic-inequalities/logarithmic-inequalities/example
```

## The trap

Dropping the domain condition. log_{2} x < 3 is not solved by x < 8 alone: 0 and the negative numbers are below 8, and log_{2} has no value at any of them. The solution is 0 < x < 8.

## Other ways to see it

```quarry-ways
- label: Rewrite as a power
  text: For a base b above 1, log_{b} u < c says the same as 0 < u < b^{c}, and log_{b} u > c says the same as u > b^{c}. So log_{2} x < 3 becomes 0 < x < 2³ = 8.
  visual:
    kind: number_line
    params:
      lo: 0
      hi: 8
      lo_closed: false
      hi_closed: false
      notation: true
    caption: "0 < x < 8: between 0 and 8, with neither end included."
- label: At least a number
  text: ln (x − 1) ≥ 0 says x − 1 ≥ e⁰ = 1, so x ≥ 2. The input x − 1 is then at least 1, so it is positive and the domain condition is met without further work.
- label: A logarithm on each side
  text: 'In log_{3} (x + 2) > log_{3} (2x − 1) both inputs must be positive: x + 2 > 0 and 2x − 1 > 0, which together mean x > [[1|2]]. The base 3 is above 1, so the inputs stand in the same order as their logarithms: x + 2 > 2x − 1, which gives x < 3. Both conditions together: [[1|2]] < x < 3.'
- label: A base between 0 and 1
  text: With a base between 0 and 1 the logarithm is a decreasing function, so the comparison of the inputs reverses and the domain condition stays. log_{1/2} x > 3 says 0 < x < ([[1|2]])³ = [[1|8]].
```

## Common mistakes

```quarry-counter
- wrong: ln (x − 1) ≥ 0 gives x − 1 ≥ 0, so x ≥ 1.
  why: ln u ≥ 0 means u ≥ 1, because ln 1 = 0; ln is negative for inputs between 0 and 1.
  right: x − 1 ≥ 1, so x ≥ 2.
- wrong: log_{3} (x + 2) > log_{3} (2x − 1) gives x < 3.
  why: For x ≤ [[1|2]] the input 2x − 1 is 0 or negative, so the right side has no value there.
  right: '[[1|2]] < x < 3.'
```

## Tips

- Positive inputs first.
- Base above 1: inputs in the same order as their logarithms.
- Keep only what meets both conditions.

## Reminders

```quarry-remind
- skill: A logarithm as an exponent
  text: log_{2} 8 = 3 because 2³ = 8.
- skill: The domain of a logarithm
  text: log_{b} u has a value only when u > 0.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: less than a number'
  q: Solve log_{2} x < 3.
  steps:
  - do: x > 0.
    because: The input of a logarithm must be positive.
  - do: x < 2³ = 8.
    because: "3 = log_{2} 8, and the base 2 is above 1, so log_{2} x < log_{2} 8 exactly when x < 8."
  - do: "0 < x < 8."
    because: Both conditions have to hold together.
  a: "0 < x < 8"
  check: 'At x = 8, log_{2} 8 = 3, so the sides are equal there. log_{2} x increases as x increases through the positive numbers, so it is below 3 exactly for 0 < x < 8: x = 4 gives 2 and x = 16 gives 4.'
  id: college-algebra/exponential-and-logarithmic-inequalities/logarithmic-inequalities/ladder/rung-1-less-than-a-number
- title: 'Rung 2: at least a number'
  q: Solve ln (x − 1) ≥ 0.
  steps:
  - do: x − 1 ≥ e⁰ = 1.
    because: "0 = ln 1, and the base e is above 1, so ln (x − 1) ≥ ln 1 exactly when the input is at least 1."
  - do: x ≥ 2.
    because: Adding 1 to both sides leaves x alone. The input is then at least 1, so it is positive, as the domain requires.
  a: x ≥ 2
  check: 'At x = 2 the input is 1 and ln 1 = 0, so the sides are equal there. ln (x − 1) increases as x increases, so it is at least 0 exactly for x ≥ 2: x = 3 gives ln 2 ≈ 0.69 and x = 1.5 gives ln 0.5 ≈ −0.69.'
  id: college-algebra/exponential-and-logarithmic-inequalities/logarithmic-inequalities/ladder/rung-2-at-least-a-number
- title: 'Rung 3: a logarithm on each side'
  q: Solve log_{3} (x + 2) > log_{3} (2x − 1).
  steps:
  - do: x + 2 > 0 and 2x − 1 > 0, so x > [[1|2]].
    because: 'Both inputs must be positive: the first needs x > −2 and the second needs x > [[1|2]], and x > [[1|2]] covers both.'
  - do: x + 2 > 2x − 1.
    because: The base 3 is above 1, so positive inputs stand in the same order as their logarithms.
  - do: "3 > x."
    because: Subtracting x from both sides and adding 1 to both sides collects the numbers on the left.
  - do: '[[1|2]] < x < 3.'
    because: A solution has to meet the domain condition and the comparison together.
  a: '[[1|2]] < x < 3'
  check: 'For x ≤ [[1|2]] the input 2x − 1 is 0 or negative, so the right logarithm is undefined and those values are not solutions. At x = 3 both inputs are 5, so the two logarithms are equal there. For [[1|2]] < x < 3 the difference (x + 2) − (2x − 1) = 3 − x is positive, so the left input is the larger and so is its logarithm: x = 1 gives log_{3} 3 = 1 against log_{3} 1 = 0. At x = 4 the inputs are 6 and 7, and the left logarithm is the smaller.'
  id: college-algebra/exponential-and-logarithmic-inequalities/logarithmic-inequalities/ladder/rung-3-a-logarithm-on-each-side
- title: 'Rung 4: a base between 0 and 1'
  q: Solve log_{1/2} x > 3.
  steps:
  - do: x > 0.
    because: The input of a logarithm must be positive.
  - do: x < ([[1|2]])³ = [[1|8]].
    because: "3 = log_{1/2} ([[1|8]]), and the base [[1|2]] is between 0 and 1, so the logarithm is decreasing and the comparison of the inputs reverses."
  - do: "0 < x < [[1|8]]."
    because: Both conditions have to hold together.
  a: "0 < x < [[1|8]]"
  check: 'At x = [[1|8]] the logarithm is 3, since ([[1|2]])³ = [[1|8]]. log_{1/2} x decreases as x increases, so it is above 3 exactly for 0 < x < [[1|8]]: x = [[1|16]] gives 4, and x = [[1|4]] gives 2.'
  id: college-algebra/exponential-and-logarithmic-inequalities/logarithmic-inequalities/ladder/rung-4-a-base-between-0-and-1
```

## Flash cards

```quarry-flash
- q: Solve log x > 2, with base 10.
  a: x > 10² = 100.
  id: college-algebra/exponential-and-logarithmic-inequalities/logarithmic-inequalities/flash/solve-log-x-2-with
- q: Solve ln x < 0.
  a: "0 < x < 1."
  id: college-algebra/exponential-and-logarithmic-inequalities/logarithmic-inequalities/flash/solve-ln-x-0
- q: What must be true of the input of every logarithm?
  a: It must be positive.
  id: college-algebra/exponential-and-logarithmic-inequalities/logarithmic-inequalities/flash/what-must-be-true-of-the
```
