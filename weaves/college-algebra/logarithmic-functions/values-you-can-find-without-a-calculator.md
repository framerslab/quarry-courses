---
id: "3316c674-a4ce-5770-9b74-8e8398963a16"
slug: values-you-can-find-without-a-calculator
title: Values you can find without a calculator
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/logarithmic-functions/values-you-can-find-without-a-calculator
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Values you can find without a calculator

## In plain words

Two values hold for every base. log_{b} 1 = 0, because b⁰ = 1. log_{b} b = 1, because b¹ = b. And a logarithm undoes its own base's power: log_{b} (b^{x}) = x, because the exponent that turns b into b^{x} is x. Going the other way, b^{log_{b} x} = x for x > 0: raise b to the power that makes x, and you get x. These two facts say the logarithm and the exponential function with the same base undo each other, the way tying a knot and untying it do.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - log_{2} (2^{5}) = 5
  - "2^{log_{2} 32} = 32"
  - log_{2} 1 = 0 and log_{2} 2 = 1
caption: The logarithm and the power with one base undo each other.
```

## Why it works

Each fact is the definition read once. log_{b} 1 asks which power of b is 1, and only b⁰ = 1 for a base other than 1. log_{b} (b^{x}) asks which power of b is b^{x}, and the answer is x. b^{log_{b} x} raises b to the very power that gives x. Because b^{y} grows as y grows when b > 1, a number between two powers of b has its logarithm between their exponents.

## The rule

For b > 0 and b ≠ 1: log_{b} 1 = 0, log_{b} b = 1, log_{b} (b^{x}) = x for every real x, and b^{log_{b} x} = x for every x > 0.

## How to do it

1. Write the input as a power of the base where you can: 81 = 3⁴, [[1|25]] = 5^{−2}, √{2} = 2^{[[1|2]]}.
2. Read the exponent: log_{b} (b^{x}) = x.
3. When the input is not an integer power of the base (as 81 = 3⁴ and [[1|8]] = 2^{−3} are), find the two consecutive integer powers it lies between: for b > 1, if b^{n} < x < b^{n + 1}, then n < log_{b} x < n + 1 (n is negative for an input between 0 and 1); for 0 < b < 1 the powers shrink as n grows, so b^{n + 1} < x < b^{n} gives n < log_{b} x < n + 1.

## Worked example

```quarry-example
title: A root as a power
q: 'Find log_{9} 3 and log_{5} √{5}. In plain words: write each input as a power of its base.'
steps:
- do: "3 = √{9} = 9^{[[1|2]]}."
  because: A square root is the power [[1|2]] on a positive base.
- do: log_{9} 3 = log_{9} 9^{[[1|2]]} = [[1|2]].
  because: A logarithm undoes its own base's power.
- do: √{5} = 5^{[[1|2]]}, so log_{5} √{5} = [[1|2]].
  because: The same fact with base 5.
a: |-
  log_{9} 3 = [[1|2]]
  log_{5} √{5} = [[1|2]]
check: "9^{[[1|2]]} = √{9} = 3 and 5^{[[1|2]]} = √{5}, so both values give back their inputs."
id: college-algebra/logarithmic-functions/values-you-can-find-without-a-calculator/example
```

## The trap

Reading log_{b} 1 as 1. The logarithm of 1 is 0 in every base, because b⁰ = 1. It is log_{b} b that equals 1.

## Other ways to see it

```quarry-ways
- label: With small numbers
  text: 'log_{7} 1 = 0, log_{7} 7 = 1, log_{7} 7⁵ = 5, and 7^{log_{7} 20} = 20. None of these needs a calculator: each is a statement about which exponent goes with which power.'
  visual:
    kind: note
    params:
      lines:
      - log_{b} 1 = 0
      - log_{b} b = 1
      - log_{b} (b^{x}) = x
      - b^{log_{b} x} = x for x > 0
    caption: For b > 0, b ≠ 1
- label: Between powers
  text: 'log_{2} 10 is not a whole number, but you can trap it: 2³ = 8 and 2⁴ = 16, and 10 lies between 8 and 16. So log_{2} 10 lies between 3 and 4. A calculator gives about 3.32.'
  visual:
    kind: fntable
    params:
      in: "y"
      out: "2^y"
      x:
      - 2
      - 3
      - 4
      - 5
      "y":
      - 4
      - 8
      - 16
      - 32
    caption: "10 lies between 2³ = 8 and 2⁴ = 16, so log_{2} 10 lies between 3 and 4."
```

## Common mistakes

```quarry-counter
- wrong: log_{4} 1 = 1.
  why: "4¹ = 4, not 1."
  right: log_{4} 1 = 0, because 4⁰ = 1.
- wrong: log_{2} 2^{x} = 2x.
  why: The logarithm returns the exponent, not the base times the exponent.
  right: log_{2} 2^{x} = x.
```

## Tips

- log_{b} 1 = 0 and log_{b} b = 1.
- Same base: the logarithm and the power undo each other.
- No calculator: write the input as a power of the base.

## Reminders

```quarry-remind
- skill: Roots as powers
  text: On a positive base, √{b} = b^{[[1|2]]} and ∛{b} = b^{[[1|3]]}.
- skill: Zero exponent
  text: b⁰ = 1 for any base other than 0.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: the two values every base has'
  q: Find log_{8} 1 and log_{8} 8.
  steps:
  - do: log_{8} 1 = 0.
    because: "8⁰ = 1."
  - do: log_{8} 8 = 1.
    because: "8¹ = 8."
  a: "0 and 1"
  check: "8⁰ = 1 and 8¹ = 8."
  id: college-algebra/logarithmic-functions/values-you-can-find-without-a-calculator/ladder/rung-1-the-two-values-every-base-has
- title: 'Rung 2: undo a power'
  q: Find log_{4} 4^{2.5} and 6^{log_{6} 11}.
  steps:
  - do: log_{4} 4^{2.5} = 2.5.
    because: A logarithm undoes its own base's power.
  - do: "6^{log_{6} 11} = 11."
    because: Raising 6 to the power that makes 11 gives 11.
  a: "2.5 and 11"
  check: "4^{2.5} = (√{4})^{5} = 2⁵ = 32, and log_{4} 32 = 2.5 because 4^{2.5} = 32; log_{6} 11 is the exponent that turns 6 into 11, so 6 to that power is 11."
  id: college-algebra/logarithmic-functions/values-you-can-find-without-a-calculator/ladder/rung-2-undo-a-power
- title: 'Rung 3: a negative value'
  q: Find log_{5} [[1|125]].
  steps:
  - do: "125 = 5³, so [[1|125]] = 5^{−3}."
    because: One over a power is the negative power.
  - do: log_{5} [[1|125]] = −3.
    because: The exponent of the power of 5.
  a: −3
  check: "5^{−3} = [[1|5³]] = [[1|125]]."
  id: college-algebra/logarithmic-functions/values-you-can-find-without-a-calculator/ladder/rung-3-a-negative-value
- title: 'Rung 4: trap a value between whole numbers'
  q: Between which two whole numbers does log_{3} 50 lie?
  steps:
  - do: "3³ = 27 and 3⁴ = 81."
    because: List powers of 3 around 50.
  - do: "27 < 50 < 81."
    because: "50 lies between the third and fourth powers."
  - do: So 3 < log_{3} 50 < 4.
    because: For a base greater than 1, a larger input has a larger logarithm.
  a: Between 3 and 4
  check: "3³ = 27 is less than 50 and 3⁴ = 81 is more, so log_{3} 50 lies between 3 and 4."
  id: college-algebra/logarithmic-functions/values-you-can-find-without-a-calculator/ladder/rung-4-trap-a-value-between-whole-numbers
```

## Flash cards

```quarry-flash
- q: What is log_{b} 1 for any allowed base b?
  a: "0, because b⁰ = 1."
  id: college-algebra/logarithmic-functions/values-you-can-find-without-a-calculator/flash/what-is-log-b-1-for-any
- q: Simplify log_{3} 3^{7}.
  a: "7, because the logarithm undoes its own base's power."
  id: college-algebra/logarithmic-functions/values-you-can-find-without-a-calculator/flash/simplify-log-3-3-7
- q: Simplify 10^{log_{10} 42}.
  a: "42."
  id: college-algebra/logarithmic-functions/values-you-can-find-without-a-calculator/flash/simplify-10-log-10-42
```
