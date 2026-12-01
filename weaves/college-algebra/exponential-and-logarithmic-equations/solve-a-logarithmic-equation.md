---
id: "4caa1c07-569d-5c03-9c9f-963e3cd9e85d"
slug: solve-a-logarithmic-equation
title: Solve a logarithmic equation
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-and-logarithmic-equations/solve-a-logarithmic-equation
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Solve a logarithmic equation

## In plain words

To solve an equation with a logarithm such as log_{3}(x − 4) = 4, rewrite it in exponential form: x − 4 = 3⁴ = 81, so x = 85. Then check that the input of every logarithm is positive at the answer, because a logarithm of 0 or of a negative number has no value. It is like checking that a key fits the lock before calling the door open.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - log_{3}(x − 4) = 4
  - x − 4 = 81
  - x = 85; input 81 > 0
caption: Rewrite, solve, check
```

## Why it works

For b > 0, b ≠ 1 and u > 0, log_{b} u = c means exactly u = b^{c}, by the definition of a logarithm. Rewriting removes the logarithm, and the resulting equation's solutions are the original's solutions only where the logarithm's input is positive, so each answer is checked against that condition.

## The rule

For b > 0 and b ≠ 1: log_{b} u = c exactly when u = b^{c}, where u must be positive. Solve u = b^{c}, then keep only answers that make every logarithm's input positive.

## How to do it

1. Isolate the logarithm on one side.
2. Rewrite log_{b} u = c as u = b^{c}.
3. Solve for x.
4. Check that every logarithm's input is positive at the answer, and that the original equation holds.

## Worked example

```quarry-example
title: A shifted input
q: 'Solve log_{3}(x − 4) = 4. In plain words: 3 to the power 4 is x − 4.'
steps:
- do: x − 4 = 3⁴.
  because: log_{3} u = 4 means u = 3⁴.
- do: x − 4 = 81, so x = 85.
  because: "3⁴ = 81; add 4."
a: x = 85
check: The input is 85 − 4 = 81 > 0, and log_{3} 81 = 4, because 3⁴ = 81.
id: college-algebra/exponential-and-logarithmic-equations/solve-a-logarithmic-equation/example
```

## The trap

Forgetting the check. log(x − 6) = log(2x − 4) gives x − 6 = 2x − 4, because equal common logarithms have equal inputs, so x = −2; but at x = −2 both inputs are −8, neither logarithm has a value, and the equation has no solution.

## Other ways to see it

```quarry-ways
- label: With small numbers
  text: ln x = 2.5 means x = e^{2.5} ≈ 12.1825. log(2x − 1) = 2 means 2x − 1 = 10² = 100, so x = 50.5; the input 2 · 50.5 − 1 = 100 is positive.
  visual:
    kind: note
    params:
      lines:
      - log_{b} u = c means u = b^{c}
      - 'log(2x − 1) = 2: 2x − 1 = 100'
      - x = 50.5
    caption: Logarithmic form to exponential form
- label: A check that matters
  text: An answer can come out of the algebra and still fail the original equation, because the equation's logarithm needs a positive input. Always put the answer back and look at each logarithm's input.
```

## Common mistakes

```quarry-counter
- wrong: log_{3}(x − 4) = 4, so x − 4 = 4 · 3 = 12.
  why: 'The logarithm''s value is an exponent: 3 is raised to the 4th power, not multiplied by 4.'
  right: x − 4 = 3⁴ = 81, so x = 85.
- wrong: ln x = 2.5, so x = 2.5e.
  why: ln x = 2.5 means e^{2.5} = x, a power.
  right: x = e^{2.5} ≈ 12.1825.
```

## Tips

- Isolate the logarithm, then rewrite as a power.
- Every logarithm's input must be positive.
- Check in the original equation.

## Reminders

```quarry-remind
- skill: The definition of a logarithm
  text: For b > 0, b ≠ 1 and x > 0, log_{b} x = y means b^{y} = x.
- skill: Common logarithm
  text: 'log with no base shown is base 10: log 100 = 2.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: the definition'
  q: Solve log_{3} x = 4.
  steps:
  - do: x = 3⁴.
    because: Rewrite in exponential form.
  - do: x = 81.
    because: "3⁴ = 81."
  a: x = 81
  check: "81 > 0 and log_{3} 81 = 4, because 3⁴ = 81."
  id: college-algebra/exponential-and-logarithmic-equations/solve-a-logarithmic-equation/ladder/rung-1-the-definition
- title: 'Rung 2: natural logarithm'
  q: Solve ln x = 2.5 to four decimal places.
  steps:
  - do: x = e^{2.5}.
    because: ln x = 2.5 means e^{2.5} = x.
  - do: x ≈ 12.1825.
    because: Use the e^{x} key.
  a: x ≈ 12.1825
  check: "12.1825 > 0, and ln 12.1824940 ≈ 2.5000."
  id: college-algebra/exponential-and-logarithmic-equations/solve-a-logarithmic-equation/ladder/rung-2-natural-logarithm
- title: 'Rung 3: a linear input'
  q: Solve log(2x − 1) = 2.
  steps:
  - do: "2x − 1 = 10² = 100."
    because: 'Common logarithm: base 10.'
  - do: "2x = 101, so x = 50.5."
    because: Add 1 and divide by 2.
  a: x = 50.5
  check: "2 · 50.5 − 1 = 100 > 0, and log 100 = 2."
  id: college-algebra/exponential-and-logarithmic-equations/solve-a-logarithmic-equation/ladder/rung-3-a-linear-input
- title: 'Rung 4: isolate the logarithm first'
  q: Solve 3 log_{5} x + 1 = 7.
  steps:
  - do: "3 log_{5} x = 6, so log_{5} x = 2."
    because: Subtract 1, then divide by 3.
  - do: x = 5² = 25.
    because: Rewrite in exponential form.
  a: x = 25
  check: "25 > 0, and 3 log_{5} 25 + 1 = 3 · 2 + 1 = 7."
  id: college-algebra/exponential-and-logarithmic-equations/solve-a-logarithmic-equation/ladder/rung-4-isolate-the-logarithm-first
```

## Flash cards

```quarry-flash
- q: Solve log_{4} x = 3.
  a: x = 4³ = 64.
  id: college-algebra/exponential-and-logarithmic-equations/solve-a-logarithmic-equation/flash/solve-log-4-x-3
- q: What must be true of the input of every logarithm in a solution?
  a: It must be positive.
  id: college-algebra/exponential-and-logarithmic-equations/solve-a-logarithmic-equation/flash/what-must-be-true-of-the
```
