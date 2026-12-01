---
id: c4e77d26-b745-5d33-9ea3-fdc5a77929c3
slug: overview
title: Exponential and logarithmic equations
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-and-logarithmic-equations
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - rewrite-both-sides-with-one-base
  - take-a-logarithm-of-both-sides
  - solve-a-logarithmic-equation
  - doubling-time-and-growth-equations
---

# Exponential and logarithmic equations

## The story

An exponential or logarithmic equation asks for an unknown that sits in an exponent or inside a logarithm. This unit solves them three ways: by writing both sides with one base, by taking a logarithm of both sides, and by rewriting a logarithm as a power and checking the answer. It ends with the question growth problems ask most: how long until an amount doubles or reaches a target.

## In picture-book words

```quarry-eli5
text: |-
  A jar of yeast doubles every hour. Take as the model that it grows at a steady proportional rate, so after t hours, whole or not, it is 2^{t} times its size. When will it be 40 times its size? After 5 hours it is 32 times, after 6 hours 64 times, so the answer lies between 5 and 6 hours. The unknown is the number of doublings, and it sits in the exponent: 2^{t} = 40. A **logarithm** reads that exponent off the number: t = [[ln 40|ln 2]] ≈ 5.32 hours.

  Every equation in this unit hides its unknown in an exponent or inside a logarithm, and each method brings it out where ordinary algebra can reach it.
visual:
  kind: fntable
  params:
    in: hours
    out: size
    x:
    - 0
    - 1
    - 2
    - 3
    - 4
    - 5
    - 6
    "y":
    - 1
    - 2
    - 4
    - 8
    - 16
    - 32
    - 64
  caption: 'Doublings of a jar of yeast: 40 times its size comes between 5 and 6 hours.'
```

## The plan

```quarry-plan
know:
- For b > 0 and b ≠ 1, b^{u} = b^{v} exactly when u = v.
- For b > 0, log(b^{x}) = x · log b and ln(b^{x}) = x · ln b.
- For b > 0, b ≠ 1 and c > 0, b^{x} = c when x = [[ln c|ln b]]; for c ≤ 0 there is no real solution.
- For b > 0 and b ≠ 1, log_{b} u = c means u = b^{c}, and every logarithm's input must be positive at an answer.
- Continuous doubling time is [[ln 2|r]] for a rate r > 0.
rebuild:
- 'The rule log(b^{x}) = x · log b. Rebuild it from b = 10^{log b}: b^{x} = 10^{x · log b}.'
- 'The doubling time. Rebuild it from a · e^{rt} = 2a: divide by a, take ln.'
sheet:
- 'Same base: compare exponents.'
- 'Different bases: isolate the power, take ln, divide.'
- 'Logarithm: isolate it, rewrite as a power, check inputs positive.'
- 'Doubling: t = [[ln 2|r]] (continuous); credited once a year, the first whole year at or past [[ln 2|ln(1 + r)]].'
devices:
- The logarithm reads the exponent.
- Isolate before you take a logarithm.
- Check every logarithm's input.
```

## Refreshers

```quarry-refresh
title: Logarithms as exponents
plain: 'For b > 0, b ≠ 1 and x > 0, log_{b} x is the exponent that turns b into x, like reading a recipe backward from the amount to the number of batches: log_{2} 8 = 3 because 2³ = 8. The common logarithm log x has base 10 and the natural logarithm ln x has base e ≈ 2.718.'
why: b^{y} takes each positive value once for an allowed base, so each positive x has one exponent y with b^{y} = x.
steps:
- 'The problem: find log_{5} 125 and ln e⁴.'
- log_{5} 125 = 3, because 5³ = 125.
- ln e⁴ = 4, because ln undoes a power of e.
- 'Check: raising 5 to the answer 3 gives 125, and raising e to the answer 4 gives back e⁴, the input.'
tryit:
- q: Find log_{3} 9.
  a: "2, because 3² = 9."
  id: college-algebra/exponential-and-logarithmic-equations/refresh/logarithms-as-exponents/try/find-log-3-9
- q: Find log 1,000.
  a: "3, because 10³ = 1,000."
  id: college-algebra/exponential-and-logarithmic-equations/refresh/logarithms-as-exponents/try/find-log-1-000
counter:
- wrong: log_{2} 8 = 4.
  why: "2⁴ = 16."
  right: log_{2} 8 = 3.
tips:
- A logarithm is an exponent.
- log is base 10; ln is base e.
visual:
  kind: note
  params:
    lines:
    - log_{2} 8 = 3
    - ln e⁴ = 4
  caption: log_{b} x = y means b^{y} = x
id: college-algebra/exponential-and-logarithmic-equations/refresh/logarithms-as-exponents
```

```quarry-refresh
title: Powers of a power
plain: 'For a positive base b, (b^{m})^{n} = b^{mn}: raising a power to a power multiplies the exponents (for whole numbers, n copies of b^{m} multiplied together), like stacking boxes of boxes: 3 boxes of 4 boxes is 12 boxes. So 9^{x} = (3²)^{x} = 3^{2x} and 8^{x − 1} = (2³)^{x − 1} = 2^{3x − 3}.'
why: For a positive whole number n, (b^{m})^{n} multiplies n copies of b^{m}, which for a whole number m puts m · n factors of b together; on a positive base the rule extends to fractional exponents through roots, b^{[[1|n]]} being the nth root of b, and from there to every real exponent.
steps:
- 'The problem: write 4^{x + 1} as a power of 2.'
- "4 = 2², so 4^{x + 1} = (2²)^{x + 1}."
- 'Multiply the exponents: 2^{2(x + 1)} = 2^{2x + 2}.'
- 'Check for every x: 2^{2x + 2} = 2² · (2²)^{x} = 4 · 4^{x} = 4^{x + 1}.'
tryit:
- q: Write 27^{x} as a power of 3.
  a: "3^{3x}, because 27 = 3³."
  id: college-algebra/exponential-and-logarithmic-equations/refresh/powers-of-a-power/try/write-27-x-as-a-power-of
- q: Write 16 as a power of 4 and as a power of 2.
  a: "4² and 2⁴."
  id: college-algebra/exponential-and-logarithmic-equations/refresh/powers-of-a-power/try/write-16-as-a-power-of
counter:
- wrong: (2³)^{x} = 2^{3 + x}.
  why: A power of a power multiplies exponents; it does not add them.
  right: "2^{3x}."
tips:
- 'Power of a power: multiply exponents.'
- Write both sides with one convenient base, such as 2 for 4 and 8.
visual:
  kind: note
  params:
    lines:
    - (3²)^{x} = 3^{2x}
    - (2³)^{x − 1} = 2^{3x − 3}
  caption: (b^{m})^{n} = b^{mn}
id: college-algebra/exponential-and-logarithmic-equations/refresh/powers-of-a-power
```

## Vocabulary

```quarry-vocab
- term: exponential equation
  plain: An equation with the unknown in an exponent.
  like: Asking how many doublings make a given size.
  example: "2^{x} = 40."
  visual:
    kind: fntable
    params:
      in: x
      out: "2^x"
      x:
      - 4
      - 5
      - 6
      "y":
      - 16
      - 32
      - 64
    caption: "2^{x} = 40 lies between x = 5 and x = 6."
  id: college-algebra/exponential-and-logarithmic-equations/term/exponential-equation
- term: logarithmic equation
  plain: An equation with the unknown inside a logarithm.
  like: A lock you open by writing the logarithm as a power.
  example: log_{3}(x − 4) = 4.
  visual:
    kind: note
    params:
      lines:
      - x − 4 = 3⁴
    caption: log_{3}(x − 4) = 4
  id: college-algebra/exponential-and-logarithmic-equations/term/logarithmic-equation
- term: extraneous solution
  plain: A value that the rewritten equation gives but the original equation does not accept, for example one that makes a logarithm's input 0 or negative.
  like: A key that turns in a copy of the lock but not in the real one.
  example: Any answer that makes x − 5 ≤ 0 is thrown out of log(x − 5) = c.
  visual:
    kind: note
    params:
      lines:
      - 'every logarithm''s input > 0 and the original equation true: keep'
      - 'otherwise: discard'
    caption: Check each candidate
  id: college-algebra/exponential-and-logarithmic-equations/term/extraneous-solution
- term: doubling time
  plain: How long an exponentially growing amount takes to become twice as large.
  like: The time between one fold of paper and the next, in a fold that doubles.
  example: At a continuous rate of 5% a year, [[ln 2|0.05]] ≈ 13.86 years.
  visual:
    kind: graph
    params:
      fn: exp
      b: 0.05
      xr:
      - 0
      - 25
      yr:
      - 0
      - 4
      points:
      - - 13.8629
        - 2
        - (13.86, 2)
    caption: y = e^{0.05x} reaches 2 at x ≈ 13.86, with x in years.
  id: college-algebra/exponential-and-logarithmic-equations/term/doubling-time
- term: one-to-one
  plain: Taking each output only once, so equal outputs come from equal inputs.
  like: A coat check where every ticket matches one coat.
  example: "2^{x} is one-to-one, so 2^{u} = 2^{v} gives u = v."
  visual:
    kind: graph
    params:
      fn: exp
      base: 2
      xr:
      - -3
      - 4
      yr:
      - -1
      - 12
    caption: y = 2^{x} rises everywhere, so each height comes once.
  id: college-algebra/exponential-and-logarithmic-equations/term/one-to-one
```
