---
id: "59a2979e-96a1-5910-bb4f-0e04fabd83f3"
slug: overview
title: Logarithmic functions
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/logarithmic-functions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - what-a-logarithm-asks
  - values-you-can-find-without-a-calculator
  - common-and-natural-logarithms
  - the-logarithmic-function-its-domain-and-its-graph
---

# Logarithmic functions

## The story

A logarithm runs an exponent backward: it answers the question 'this base to what power gives that number?' This unit starts with that question and the two ways of writing one fact, then finds logarithms without a calculator, meets the two bases with their own keys, base 10 and base e, and ends with the logarithmic function's domain and graph, the exponential graph flipped across the line y = x.

## In picture-book words

```quarry-eli5
text: |-
  A doubling chain: 1 grain of rice on the first square of a board, 2 on the second, 4 on the third, 8 on the fourth. Asking how many grains sit on square 10 is a question about a power. Asking how many doublings it takes to reach 1,024 grains is the backward question, and that backward question is a **logarithm**: it asks for the exponent. log_{2} 1,024 = 10, because 2^{10} = 1,024, so 1,024 grains sit 10 doublings in, on square 11.

  A logarithm needs a positive number to work on, because doubling from 1 never reaches 0 or a negative number. That is why every logarithm in this unit has a positive input.
visual:
  kind: fntable
  params:
    in: doublings
    out: grains
    x:
    - 0
    - 1
    - 2
    - 3
    - 10
    "y":
    - 1
    - 2
    - 4
    - 8
    - 1024
  caption: 'Doublings and grains: log_{2} of the grains is the number of doublings.'
```

## The plan

```quarry-plan
know:
- 'For b > 0, b ≠ 1 and x > 0, log_{b} x = y means b^{y} = x: a logarithm is an exponent.'
- log_{b} 1 = 0 and log_{b} b = 1.
- log x means log_{10} x and ln x means log_{e} x.
- The domain of log_{b} x is x > 0, its range is all real numbers, and its graph has the vertical asymptote x = 0 and passes (1, 0).
rebuild:
- 'The two forms. Do not memorize which goes where. Rebuild them from the question a logarithm asks: base to what power gives the input? The answer is the logarithm.'
- 'The graph. Rebuild it from y = b^{x} by swapping each point (a, c) to (c, a): the asymptote y = 0 becomes x = 0, and (0, 1) becomes (1, 0).'
sheet:
- log_{b} x = y ⇔ b^{y} = x (b > 0, b ≠ 1, x > 0).
- log_{b} 1 = 0; log_{b} b = 1; log_{b} (b^{x}) = x; b^{log_{b} x} = x for x > 0.
- log = base 10; ln = base e.
- 'Domain of log_{b} (g(x)): g(x) > 0. For a linear inside with a nonzero slope, such as x − h or a − x, the vertical asymptote is where the inside is 0.'
devices:
- A logarithm is an exponent.
- Base stays base.
- 'For a linear inside with a nonzero slope: inside positive gives the domain, inside zero the asymptote, inside one a logarithm of 0.'
```

## Refreshers

```quarry-refresh
title: Powers of a base
plain: 'A power b^{n} with a positive whole number n multiplies n factors of b, the way n levels of nested boxes, each box holding b boxes of the next level, end with b^{n} boxes at the last level: 3⁴ = 3 · 3 · 3 · 3 = 81. On a nonzero base, b⁰ = 1 and b^{−n} = [[1|b^{n}]]. On a positive base, b^{[[1|2]]} = √{b}. Knowing the first few powers of 2, 3, 5 and 10 makes many logarithms quick to find.'
why: Each step up in the exponent multiplies by b once more, and each step down divides by b. From b¹ = b, one step down gives b⁰ = 1, and another gives b^{−1} = [[1|b]].
steps:
- 'The problem: write 32, [[1|9]] and 1 as powers.'
- "32 = 2⁵, because 2 · 2 · 2 · 2 · 2 = 32."
- '[[1|9]] = [[1|3²]] = 3^{−2}, because a negative exponent means one over the positive power.'
- "1 = 7⁰, or any allowed base to the power 0."
- 'Check: 2⁵ = 32, 3^{−2} · 9 = 1, and 7⁰ = 1.'
tryit:
- q: Write 125 as a power of 5.
  a: "5³, because 5 · 5 · 5 = 125."
  id: college-algebra/logarithmic-functions/refresh/powers-of-a-base/try/write-125-as-a-power-of
- q: Write [[1|8]] as a power of 2.
  a: "2^{−3}, because 2³ = 8."
  id: college-algebra/logarithmic-functions/refresh/powers-of-a-base/try/write-1-8-as-a-power-of
- q: Write 0.01 as a power of 10.
  a: "10^{−2}, because 0.01 = [[1|100]] = [[1|10²]]."
  id: college-algebra/logarithmic-functions/refresh/powers-of-a-base/try/write-0-01-as-a-power-of
counter:
- wrong: '[[1|8]] = 2^{3}.'
  why: "2³ = 8, the reciprocal of [[1|8]]."
  right: '[[1|8]] = 2^{−3}.'
tips:
- b⁰ = 1 for b ≠ 0.
- b^{−n} = [[1|b^{n}]] for b ≠ 0.
visual:
  kind: fntable
  params:
    in: "n"
    out: "3^n"
    x:
    - -2
    - -1
    - 0
    - 1
    - 2
    - 3
    - 4
    "y":
    - "1/9"
    - "1/3"
    - 1
    - 3
    - 9
    - 27
    - 81
  caption: 'Powers of 3: each step multiplies by 3.'
id: college-algebra/logarithmic-functions/refresh/powers-of-a-base
```

```quarry-refresh
title: Inverse functions
plain: 'An inverse function undoes a function: if f sends a to c, then f^{−1} sends c back to a, like a key that opens the lock another key closed. It exists only when f is one-to-one, meaning different inputs give different outputs: if two inputs shared an output, sending that output back would have two answers, and the reverse rule would not be a function. Composing the two gives back the input: f^{−1}(f(x)) = x for every x in the domain of f, and f(f^{−1}(x)) = x for every x in the range of f. The graph of f^{−1} is the graph of f flipped across the line y = x, and the domain and range trade places.'
why: Undoing has to work from either end, so both compositions return the input. Flipping across y = x swaps each point's coordinates, which is what trading inputs and outputs means.
steps:
- 'The problem: f(x) = x + 4. Find f^{−1}(x) and check it.'
- 'f adds 4, so f^{−1} subtracts 4: f^{−1}(x) = x − 4.'
- For example, f(3) = 7 and f^{−1}(7) = 3.
- 'Check: f^{−1}(f(x)) = (x + 4) − 4 = x and f(f^{−1}(x)) = (x − 4) + 4 = x for every x.'
tryit:
- q: f(x) = 2x. What is f^{−1}(x)?
  a: '[[x|2]], because undoing multiply by 2 is divide by 2.'
  id: college-algebra/logarithmic-functions/refresh/inverse-functions/try/f-x-2x-what-is-f-1-x
- q: f is one-to-one, and the point (2, 9) is on its graph. Which point is on the graph of f^{−1}?
  a: '(9, 2): the coordinates swap.'
  id: college-algebra/logarithmic-functions/refresh/inverse-functions/try/f-is-one-to-one-and-the-point
counter:
- wrong: f^{−1}(x) means [[1|f(x)]].
  why: The −1 names the inverse function; it is not a power.
  right: f^{−1} undoes f.
tips:
- 'Inverse: swap inputs and outputs.'
- 'Graph: flip across y = x.'
visual:
  kind: note
  params:
    lines:
    - f(2) = 9 means f^{−1}(9) = 2
    - (2, 9) on f, (9, 2) on f^{−1}
    - domain and range trade places
  caption: A one-to-one f and its inverse f^{−1} undo each other.
id: college-algebra/logarithmic-functions/refresh/inverse-functions
```

## Vocabulary

```quarry-vocab
- term: logarithm
  plain: 'The exponent you raise a base to in order to get a number: log_{b} x = y means b^{y} = x.'
  like: Counting how many doublings it took to reach a pile of rice.
  example: log_{2} 8 = 3, because 2³ = 8.
  visual:
    kind: note
    params:
      lines:
      - "2 · 2 · 2 = 8"
      - three factors of 2
    caption: log_{2} 8 = 3
  id: college-algebra/logarithmic-functions/term/logarithm
- term: logarithmic form
  plain: A fact about a power written with a logarithm, log_{b} x = y, so the exponent stands alone.
  like: The same sentence turned around so the answer comes first.
  example: "5² = 25 in logarithmic form is log_{5} 25 = 2."
  visual:
    kind: note
    params:
      lines:
      - "5² = 25"
      - log_{5} 25 = 2
    caption: One fact in two forms.
  id: college-algebra/logarithmic-functions/term/logarithmic-form
- term: common logarithm
  plain: The logarithm with base 10, written log x with no base shown.
  like: The ruler marked in the units everyone already uses.
  example: log 1,000 = 3.
  visual:
    kind: fntable
    params:
      in: x
      out: log x
      x:
      - 1
      - 10
      - 100
      - 1000
      "y":
      - 0
      - 1
      - 2
      - 3
    caption: 'log x is the exponent on 10: 0, 1, 2 and 3 for 1, 10, 100 and 1,000.'
  id: college-algebra/logarithmic-functions/term/common-logarithm
- term: natural logarithm
  plain: The logarithm with base e ≈ 2.718, written ln x.
  like: The tool that fits continuous growth the way a socket fits its bolt.
  example: ln e³ = 3, and ln 7 ≈ 1.9459.
  visual:
    kind: graph
    params:
      fn: log
      xr:
      - -1
      - 8
      yr:
      - -3
      - 3
      points:
      - - 1
        - 0
        - (1, 0)
      - - 2.718281828
        - 1
        - (e, 1)
    caption: y = ln x passes (1, 0) and (e, 1).
  id: college-algebra/logarithmic-functions/term/natural-logarithm
- term: logarithmic function
  plain: A function f(x) = log_{b} x with b > 0 and b ≠ 1, defined for x > 0; it is the inverse of b^{x}.
  like: The exponential function's mirror image across the line y = x.
  example: f(x) = log_{3} x gives f(9) = 2.
  visual:
    kind: graph
    params:
      fn: log
      base: 3
      xr:
      - -1
      - 10
      yr:
      - -3
      - 3
      points:
      - - 1
        - 0
        - (1, 0)
      - - 3
        - 1
        - (3, 1)
      - - 9
        - 2
        - (9, 2)
    caption: y = log_{3} x passes (1, 0), (3, 1) and (9, 2).
  id: college-algebra/logarithmic-functions/term/logarithmic-function
- term: vertical asymptote
  plain: A vertical line x = c near which the graph's outputs grow without bound, up or down, as x moves toward c from at least one side; for y = log_{b} x with b > 1 it is the y-axis, x = 0, where the outputs fall without bound as x moves toward 0.
  like: A wall that one stretch of path runs beside, closer and closer, without reaching it.
  example: y = log (x − 2) has the vertical asymptote x = 2.
  visual:
    kind: graph
    params:
      fn: log
      base: 2
      xr:
      - -1
      - 6
      yr:
      - -4
      - 3
    caption: y = log_{2} x runs down beside the y-axis, its vertical asymptote.
  id: college-algebra/logarithmic-functions/term/vertical-asymptote
```
