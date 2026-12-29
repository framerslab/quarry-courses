---
id: ccf7fe6e-3e6a-538c-a459-57fb24771a5f
slug: the-exponential-function-f-x-a-b-x
title: The exponential function f(x) = a · b^{x}
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-functions/the-exponential-function-f-x-a-b-x
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# The exponential function f(x) = a · b^{x}

## In plain words

Think of a jar of bacteria that starts with 3 thousand cells and doubles every hour. After x hours it holds 3 · 2^{x} thousand cells. Two numbers tell the whole story. **a** is the amount you start with, at x = 0. **b** is what every one step multiplies by, the **growth factor**. That is all an **exponential function** is: f(x) = a · b^{x}, where the input x sits in the exponent. The base b must be a positive number other than 1, and a is not 0. When a is positive, b greater than 1 makes the amount grow and b between 0 and 1 makes it shrink.

## Picture

```quarry-visual
kind: graph
params:
  fn: exp
  base: 2
  a: 3
  xr:
  - -3
  - 4
  yr:
  - -1
  - 26
  points:
  - - 0
    - 3
    - (0, 3)
  - - 1
    - 6
    - (1, 6)
  - - 2
    - 12
    - (2, 12)
  - - 3
    - 24
    - (3, 24)
caption: f(x) = 3 · 2^{x} starts at 3 on the y-axis and doubles at every step of 1.
```

![The graph of y = 3·2^x for x from −3 to 4.](./assets/diagrams/the-exponential-function-f-x-a-b-x-picture-1.svg)

## Why it works

For a whole number x, multiplying by b once per step for x steps is multiplying by b^{x}, and the starting amount a is multiplied by that. For other inputs, b^{x} comes from the same rules of exponents, b^{−n} = [[1|b^{n}]] and b^{[[1|n]]} = the nth root of b, so the formula continues the same pattern before and between the whole steps; for an input that is not a fraction, such as √{2}, b^{x} is the value the powers at nearby fractions close in on. At x = 0 no step has happened, and b⁰ = 1, so f(0) = a: the a in front is the starting amount. Requiring b > 0 and b ≠ 1 keeps the outputs real for every input and keeps the function from being a constant.

## The rule

An exponential function is f(x) = a · b^{x} with a ≠ 0, b > 0 and b ≠ 1. f(0) = a, the initial value; b is the growth factor. For a > 0, b > 1 is growth and 0 < b < 1 is decay.

## How to do it

1. Read a: the number in front, which is the output at x = 0.
2. Read b: the base that x is the exponent of.
3. To evaluate, work out the power b^{x} first.
4. Then multiply by a. Do not multiply a and b first.

## Worked example

```quarry-example
title: Evaluate a growth function
q: 'f(x) = 3 · 2^{x}. Find f(4) and f(−1). In plain words: what does the function give when x is 4, and when x is −1?'
steps:
- do: Find 2⁴ = 2 · 2 · 2 · 2 = 16.
  because: Powers come before multiplication in the order of operations.
- do: 'Multiply: f(4) = 3 · 16 = 48.'
  because: The power is multiplied by the starting amount a = 3.
- do: Find 2^{−1} = [[1|2]].
  because: 'A negative exponent means the reciprocal: b^{−n} = [[1|b^{n}]].'
- do: 'Multiply: f(−1) = 3 · [[1|2]] = [[3|2]].'
  because: Again the power is found first, then multiplied by 3.
a: |-
  f(4) = 48
  f(−1) = [[3|2]]
check: 'Go one step back from f(0) = 3: one step forward doubles, so one step back halves, and 3 ÷ 2 = [[3|2]]. Four steps forward from 3: 6, 12, 24, 48.'
visual:
  kind: fntable
  params:
    in: x
    out: f(x)
    x:
    - -1
    - 0
    - 1
    - 2
    - 3
    - 4
    "y":
    - '[[3|2]]'
    - 3
    - 6
    - 12
    - 24
    - 48
    eval:
    - -1
    - 4
  caption: Under x = −1 sits [[3|2]] and under x = 4 sits 48.
id: college-algebra/exponential-functions/the-exponential-function-f-x-a-b-x/example
```

## The trap

Multiplying a by b before taking the power. 3 · 2⁴ is 3 · 16 = 48, not 6⁴ = 1296. The exponent belongs to the base b alone.

## Other ways to see it

```quarry-ways
- label: As a machine
  text: 'Feed in a whole number x. The machine multiplies by b, x times over, then multiplies by the starting amount a. Feed in 0 and it multiplies by b no times at all, so out comes a. A negative integer −n, where n is a positive whole number, divides by b, n times: b^{−n} = [[1|b^{n}]]. The power b^{x} gives an output for every real x, fractions included.'
  visual:
    kind: machine
    params:
      input: x hours
      rule: multiply 3 by 2^{x}
      output: "3 · 2^{x}"
    caption: The input x counts hours; for a whole number x, 3 · 2^{x} is 3 doubled x times.
- label: With small numbers
  text: f(x) = 3 · 2^{x}. f(0) = 3 · 1 = 3, f(1) = 3 · 2 = 6, f(2) = 3 · 4 = 12, f(3) = 3 · 8 = 24. Every step of 1 in x doubles the output.
  visual:
    kind: fntable
    params:
      in: x
      out: f(x)
      x:
      - 0
      - 1
      - 2
      - 3
      - 4
      "y":
      - 3
      - 6
      - 12
      - 24
      - 48
      eval:
      - 0
    caption: Each output is twice the one before it; the output at x = 0 is the starting amount 3.
- label: Why b must be positive and not 1
  text: 'If b = 1, then b^{x} = 1 for every x and f(x) = a never changes: a constant, not growth. If b were 0, then 0^{x} would be 0 for every positive x and would have no value at x = 0 or at a negative x. If b were negative, (−4)^{[[1|2]]} = √{−4} is not a real number, so the function would have no real output at most inputs. A positive b other than 1 gives a real output at every real input.'
```

## Common mistakes

```quarry-counter
- wrong: "3 · 2⁴ = 6⁴ = 1296."
  why: The power applies only to the 2. The order of operations takes 2⁴ = 16 first.
  right: "3 · 16 = 48."
- wrong: f(x) = x² is exponential because it has an exponent.
  why: In x² the input is the base and the exponent is fixed. In an exponential function the input is the exponent.
  right: x² is a power function; 2^{x} is exponential.
```

## Tips

- a is where you start, b is what each step multiplies by.
- Power first, then multiply by a.
- b⁰ = 1, so f(0) = a every time.

## Reminders

```quarry-remind
- skill: Zero exponent
  text: 'b⁰ = 1 for any b ≠ 0: 5⁰ = 1.'
- skill: Negative exponent
  text: 'b^{−n} = [[1|b^{n}]]: 2^{−3} = [[1|8]].'
- skill: Order of operations
  text: 'Powers before multiplication: 3 · 2² = 3 · 4 = 12.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: the starting amount'
  q: g(x) = 7 · 5^{x}. Find g(0).
  steps:
  - do: "5⁰ = 1."
    because: Any positive base to the power 0 is 1.
  - do: g(0) = 7 · 1 = 7.
    because: The output at x = 0 is the number in front.
  a: g(0) = 7
  check: "7 is the a in a · b^{x}, the initial value."
  id: college-algebra/exponential-functions/the-exponential-function-f-x-a-b-x/ladder/rung-1-the-starting-amount
- title: 'Rung 2: decay'
  q: h(x) = 200 · (0.5)^{x}. Find h(3).
  steps:
  - do: (0.5)³ = 0.5 · 0.5 · 0.5 = 0.125.
    because: The order of operations works out the power before multiplying by 200.
  - do: h(3) = 200 · 0.125 = 25.
    because: Then multiply by the starting amount.
  a: h(3) = 25
  check: 'Halve 200 three times: 100, 50, 25.'
  id: college-algebra/exponential-functions/the-exponential-function-f-x-a-b-x/ladder/rung-2-decay
- title: 'Rung 3: is it exponential?'
  q: 'Sort three rules: g(x) = 6 · 0.5^{x}, h(x) = 2x⁴ and k(x) = 3 · (−2)^{x}. Which one is an exponential function?'
  steps:
  - do: g(x) = 6 · 0.5^{x} has a = 6 ≠ 0 and b = 0.5, positive and not 1.
    because: The input is in the exponent of an allowed base, so g is exponential (it decays).
  - do: h(x) = 2x⁴ has the input in the base, raised to the fixed power 4.
    because: That is a power function, not an exponential one.
  - do: k(x) = 3 · (−2)^{x} has the negative base −2.
    because: 'An exponential function needs a positive base: k([[1|2]]) = 3 · √{−2} has no real value.'
  a: g(x)
  check: 'g(0) = 6, g(1) = 3 and g(2) = 1.5: each step multiplies by 0.5. h(1) = 2, h(2) = 32 and h(3) = 162 have ratios 16 and about 5.06, which differ. k([[1|2]]) = 3 · (−2)^{[[1|2]]} = 3√{−2} has no real value.'
  id: college-algebra/exponential-functions/the-exponential-function-f-x-a-b-x/ladder/rung-3-is-it-exponential
- title: 'Rung 4: growth or decay'
  q: For k(x) = 12 · ([[2|3]])^{x}, is it growth or decay? Find k(2).
  steps:
  - do: b = [[2|3]], which is between 0 and 1.
    because: 'A positive amount multiplied by a number between 0 and 1 gets smaller at each step: decay.'
  - do: ([[2|3]])² = [[4|9]].
    because: Square the top and the bottom.
  - do: k(2) = 12 · [[4|9]] = [[48|9]] = [[16|3]].
    because: Multiply, then reduce by 3.
  a: |-
    Decay
    k(2) = [[16|3]]
  check: "12 · [[2|3]] = 8, then 8 · [[2|3]] = [[16|3]]."
  id: college-algebra/exponential-functions/the-exponential-function-f-x-a-b-x/ladder/rung-4-growth-or-decay
```

## Flash cards

```quarry-flash
- q: In f(x) = a · b^{x}, what is f(0)?
  a: a, because b⁰ = 1.
  id: college-algebra/exponential-functions/the-exponential-function-f-x-a-b-x/flash/in-f-x-a-b-x
- q: Why can the base of an exponential function not be 1?
  a: "1^{x} = 1 for every x, so a · 1^{x} is the constant a: nothing grows or shrinks."
  id: college-algebra/exponential-functions/the-exponential-function-f-x-a-b-x/flash/why-can-the-base-of-an
```
