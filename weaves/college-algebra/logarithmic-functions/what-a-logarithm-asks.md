---
id: "557a2f44-34a8-5604-8912-264db56ca5ed"
slug: what-a-logarithm-asks
title: What a logarithm asks
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/logarithmic-functions/what-a-logarithm-asks
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# What a logarithm asks

## In plain words

Some questions run an exponent backward. 2 to what power is 8? The answer, 3, is the **logarithm** of 8 to base 2, written log_{2} 8 = 3. A logarithm is an exponent: log_{b} x is the power you raise b to in order to get x. It works like a chain message in which each person sends it to two new people: starting from one sender, round 1 reaches 2 people, round 2 reaches 4 and round 3 reaches 8, so the round that reaches 8 people is round log_{2} 8 = 3. The base b is a positive number other than 1, and x must be positive, because a positive base raised to any power gives a positive result.

## Picture

```quarry-visual
kind: fntable
params:
  in: "y"
  out: "2^y"
  x:
  - -2
  - -1
  - 0
  - 1
  - 2
  - 3
  "y":
  - "1/4"
  - "1/2"
  - 1
  - 2
  - 4
  - 8
caption: 'Powers of 2 read backward: log_{2} of each output is the input above it.'
```

![A table of the inputs y and the outputs 2^y: −2 gives 1/4, −1 gives 1/2, 0 gives 1, 1 gives 2, 2 gives 4 and 3 gives 8.](./assets/diagrams/what-a-logarithm-asks-picture-1.svg)

## Why it works

The exponential function b^{x} with b > 0 and b ≠ 1 gives each positive output for exactly one input, so the question 'b to what power is x?' has one answer for each positive x. That answer is log_{b} x. A base of 1 is ruled out because 1 to every power is 1, so the question would have no answer for x = 5 and every answer for x = 1. A negative x has no answer, because b^{y} is positive for every y.

## The rule

For b > 0, b ≠ 1 and x > 0: log_{b} x = y means exactly b^{y} = x.

## How to do it

1. Name the base, the exponent and the result.
2. To write logarithmic form, put the exponent alone: log_{base} (result) = exponent.
3. To write exponential form, raise the base to the logarithm's value: base^{value} = the input.
4. Check that the base is positive and not 1, and that the input of the logarithm is positive.

## Worked example

```quarry-example
title: Both forms of one fact
q: 'Write 5² = 25 in logarithmic form, and write log_{4} 64 = 3 in exponential form. In plain words: turn a power into a logarithm, then a logarithm into a power.'
steps:
- do: In 5² = 25 the base is 5, the exponent is 2 and the result is 25.
  because: Naming the three parts first keeps them in the right places.
- do: log_{5} 25 = 2.
  because: 'The logarithm gives the exponent: 5 to the power 2 is 25.'
- do: In log_{4} 64 = 3 the base is 4, the value 3 is an exponent, and 64 is the result.
  because: A logarithm's value is always the exponent.
- do: "4³ = 64."
  because: Raise the base to the logarithm's value to get the input.
a: |-
  log_{5} 25 = 2
  4³ = 64
check: "5 · 5 = 25 and 4 · 4 · 4 = 64, so both facts are true."
id: college-algebra/logarithmic-functions/what-a-logarithm-asks/example
```

## The trap

Swapping the parts. log_{2} 8 = 3 is 2³ = 8, not 3² = 8 or 8³ = 2. The base of the logarithm is the base of the power, and the logarithm's value is the exponent.

## Other ways to see it

```quarry-ways
- label: As two forms of one fact
  text: "2³ = 8 and log_{2} 8 = 3 say the same thing. The first is the **exponential form**, which gives the result of a power; the second is the **logarithmic form**, which gives the exponent. The base stays the base in both."
  visual:
    kind: note
    params:
      lines:
      - 'exponential form: 2³ = 8'
      - 'logarithmic form: log_{2} 8 = 3'
      - the base is 2 in both
    caption: One fact, two forms
- label: With small numbers
  text: 'Powers of 10: 10¹ = 10, 10² = 100, 10³ = 1,000. So log_{10} 10 = 1, log_{10} 100 = 2, log_{10} 1,000 = 3. For these powers of 10 the logarithm is the number of zeros, because each zero is one more factor of 10.'
  visual:
    kind: fntable
    params:
      in: x
      out: log₁₀ x
      x:
      - 1
      - 10
      - 100
      - 1000
      - 10000
      "y":
      - 0
      - 1
      - 2
      - 3
      - 4
    caption: For these powers of 10, log_{10} x is the exponent on 10, here the number of zeros.
- label: As a question
  text: 'Read log_{3} 81 as a question: 3 to what power is 81? Try powers: 3¹ = 3, 3² = 9, 3³ = 27, 3⁴ = 81. The answer is 4, so log_{3} 81 = 4.'
```

## Common mistakes

```quarry-counter
- wrong: log_{2} 8 = 3 means 3² = 8.
  why: That makes 3 the base. 3² is 9.
  right: log_{2} 8 = 3 means 2³ = 8.
- wrong: log_{10} (−100) = −2.
  why: "10^{−2} = 0.01, a positive number. No power of 10 is negative."
  right: log_{10} (−100) has no real value.
```

## Tips

- A logarithm is an exponent.
- Base stays base: log_{b} x = y is b^{y} = x.
- The input of a logarithm is positive; the value can be any real number.

## Reminders

```quarry-remind
- skill: Negative exponents
  text: 'On a nonzero base, b^{−n} = [[1|b^{n}]]: 10^{−2} = [[1|100]] = 0.01.'
- skill: Powers of 10
  text: "10ⁿ for a positive whole number n is 1 followed by n zeros: 10³ = 1,000."
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: power to logarithm'
  q: Write 2⁵ = 32 in logarithmic form.
  steps:
  - do: The base is 2, the exponent is 5, the result is 32.
    because: Naming the base, the exponent and the result shows where each goes in logarithmic form.
  - do: log_{2} 32 = 5.
    because: The logarithm to base 2 of the result is the exponent.
  a: log_{2} 32 = 5
  check: "2 · 2 · 2 · 2 · 2 = 32, so 2 to the power 5 is 32."
  id: college-algebra/logarithmic-functions/what-a-logarithm-asks/ladder/rung-1-power-to-logarithm
- title: 'Rung 2: logarithm to power'
  q: Write log_{10} 0.001 = −3 in exponential form.
  steps:
  - do: The base is 10, the value −3 is the exponent, and 0.001 is the result.
    because: A logarithm's value is the exponent.
  - do: "10^{−3} = 0.001."
    because: Raise the base to the value.
  a: "10^{−3} = 0.001"
  check: "10^{−3} = [[1|10³]] = [[1|1,000]] = 0.001."
  id: college-algebra/logarithmic-functions/what-a-logarithm-asks/ladder/rung-2-logarithm-to-power
- title: 'Rung 3: a value by trying powers'
  q: Find log_{6} 216.
  steps:
  - do: 'Ask: 6 to what power is 216?'
    because: A logarithm is the exponent that gives its input.
  - do: "6¹ = 6, 6² = 36, 6³ = 216."
    because: Multiply by 6 until 216 appears.
  - do: log_{6} 216 = 3.
    because: The power that gives 216 is 3.
  a: "3"
  check: "6 · 6 · 6 = 216."
  id: college-algebra/logarithmic-functions/what-a-logarithm-asks/ladder/rung-3-a-value-by-trying-powers
- title: 'Rung 4: a fraction as the input'
  q: Find log_{2} [[1|16]].
  steps:
  - do: 'Ask: 2 to what power is [[1|16]]?'
    because: The question a logarithm asks.
  - do: "2⁴ = 16, so 2^{−4} = [[1|2⁴]] = [[1|16]]."
    because: A negative exponent means one over the positive power.
  - do: log_{2} [[1|16]] = −4.
    because: The power that gives [[1|16]] is −4.
  a: −4
  check: "2^{−4} = [[1|16]]: 16 · [[1|16]] = 1 and 2⁴ · 2^{−4} = 2⁰ = 1."
  id: college-algebra/logarithmic-functions/what-a-logarithm-asks/ladder/rung-4-a-fraction-as-the-input
```

## Flash cards

```quarry-flash
- q: What does log_{b} x = y mean as a power?
  a: b^{y} = x, with b > 0, b ≠ 1 and x > 0.
  id: college-algebra/logarithmic-functions/what-a-logarithm-asks/flash/what-does-log-b-x-y
- q: Write 3⁴ = 81 in logarithmic form.
  a: log_{3} 81 = 4.
  id: college-algebra/logarithmic-functions/what-a-logarithm-asks/flash/write-34-81-in-logarithmic
- q: Why does log_{10} 0 have no value?
  a: 'No power of 10 equals 0: 10^{y} is positive for every y.'
  id: college-algebra/logarithmic-functions/what-a-logarithm-asks/flash/why-does-log-10-0-have-no
```
