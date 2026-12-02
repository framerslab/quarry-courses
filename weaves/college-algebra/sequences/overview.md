---
id: "785e8f0c-6c58-5db0-9894-6620ba170740"
slug: overview
title: Sequences
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/sequences
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - sequences-and-explicit-formulas
  - recursive-formulas
  - factorial-notation
  - arithmetic-sequences
  - geometric-sequences
---

# Sequences

## The story

A sequence is a list of numbers in order. This unit covers the two kinds of formula for one: an explicit formula, which gives any term from its position alone, and a recursive formula, which builds each term from the terms before it. It also covers the factorial notation that many formulas use, and the two families met most often: arithmetic sequences, which add the same number at every step, and geometric sequences, which multiply by the same number at every step.

## In picture-book words

```quarry-eli5
text: |-
  Think of a staircase where each step is 3 cm higher than the one before. If the first step is 5 cm off the floor, the steps are at 5, 8, 11, 14 cm. That list is a **sequence**, and because each step adds the same amount to the one before, it is an **arithmetic** one.

  Now fold a sheet of paper in half again and again. The layers go 2, 4, 8, 16: every fold multiplies by 2. That is a **geometric** sequence. This unit is about writing rules for lists like these. One kind of rule, an explicit formula, says what the 50th number is without writing the first 49.
visual:
  kind: fntable
  params:
    in: step
    out: height (cm)
    x:
    - 1
    - 2
    - 3
    - 4
    - 5
    "y":
    - 5
    - 8
    - 11
    - 14
    - 17
  caption: 'Staircase steps: each is 3 cm higher than the one before.'
```

## The plan

```quarry-plan
know:
- a_{n} is the term at position n; in this unit positions start at n = 1.
- An explicit formula gives a_{n} from n alone; a recursive formula gives the starting term or terms and a rule for a_{n} from earlier terms.
- n! = n · (n − 1) · ⋯ · 2 · 1 for a positive integer n, and 0! = 1.
- 'Arithmetic: a_{n} = a_{1} + (n − 1)d, where d is the common difference.'
- 'Geometric: a_{n} = a_{1} · r^{n−1}, where a_{1} ≠ 0 and r ≠ 0 is the common ratio.'
rebuild:
- Arithmetic. From the 1st term to the nth there are n − 1 steps, each adding d.
- Geometric. From the 1st term to the nth there are n − 1 steps, each multiplying by r.
sheet:
- a_{n} = a_{1} + (n − 1)d; d = a_{n} − a_{n−1} for n ≥ 2.
- a_{n} = a_{1} · r^{n−1}; r = [[a_{n}|a_{n−1}]] for n ≥ 2.
- n! = n · (n − 1)! for n ≥ 1; 0! = 1.
- 'Recursive: the start, then the rule and the n it holds for.'
- Terms are one more than steps.
devices:
- Subtract to test for arithmetic; with no zero terms, divide to test for geometric.
- n − 1 steps reach the nth term.
- Start, then rule.
```

## Refreshers

```quarry-refresh
title: Evaluating a formula at whole numbers
plain: 'A formula with a letter in it turns into a number when you put in a number the formula is defined for; a formula such as [[1|n]] has no value at n = 0. For 2n + 1 at n = 4, write 2 · 4 + 1 and work it out: 9. Anything inside parentheses is worked out first, then powers, then multiplication and division from left to right, then addition and subtraction from left to right. It is like following a recipe with the amounts filled in: the steps stay the same and only the numbers change.'
why: The letter stands for a number that has not been chosen yet. Choosing one the formula is defined for leaves only arithmetic, and the order of operations makes sure everyone gets the same result from the same formula.
steps:
- 'The problem: find 3n² − 2 at n = 4.'
- 'Put 4 in for n: 3 · 4² − 2.'
- 'The power first: 4² = 16.'
- 'Then multiply: 3 · 16 = 48.'
- 'Then subtract: 48 − 2 = 46.'
- 'Check by a second route: 3n² − 2 at n = 4 is 16 + 16 + 16 − 2 = 46.'
tryit:
- q: Find 5n − 3 at n = 6.
  a: "5 · 6 − 3 = 27."
  id: college-algebra/sequences/refresh/evaluating-a-formula-at-whole-numbers/try/find-5n-3-at-n
- q: Find n² + n at n = 5.
  a: "25 + 5 = 30."
  id: college-algebra/sequences/refresh/evaluating-a-formula-at-whole-numbers/try/find-n2-n-at-n
counter:
- wrong: "3n² at n = 4 is (3 · 4)² = 144."
  why: The exponent applies to n alone; the power is found before multiplying by 3.
  right: "3 · 4² = 3 · 16 = 48."
tips:
- Put the number in for the letter.
- Parentheses, then powers, then multiply and divide, then add and subtract.
visual:
  kind: fntable
  params:
    in: "n"
    out: "3n² − 2"
    x:
    - 1
    - 2
    - 3
    - 4
    "y":
    - 1
    - 10
    - 25
    - 46
  caption: "3n² − 2 at the first four positive integers."
id: college-algebra/sequences/refresh/evaluating-a-formula-at-whole-numbers
```

```quarry-refresh
title: Whole-number exponents
plain: 'An exponent counts how many times a number is used as a factor: 2⁵ = 2 · 2 · 2 · 2 · 2 = 32. A nonzero number to the power 0 is 1, because no factors have been multiplied in yet: 3 · 2⁰ = 3 · 1 = 3, the starting value unchanged. A fraction raised to a power has both its parts raised: ([[1|2]])³ = [[1|8]]. A negative number raised to an even power is positive and to an odd power is negative: (−3)² = 9 and (−3)³ = −27. It is like counting folds of a sheet of paper: each fold is one more factor of 2 in the number of layers.'
why: 'Multiplying two negative numbers gives a positive one, so factors of a negative number pair off: an even count leaves no factor unpaired and the result is positive, while an odd count leaves one negative factor over.'
steps:
- 'The problem: find 5 · (−2)⁴.'
- 'The power first: (−2)⁴ = (−2) · (−2) · (−2) · (−2).'
- 'Pair the factors: (−2) · (−2) = 4, and 4 · 4 = 16.'
- 'Then multiply: 5 · 16 = 80.'
- 'Check: the exponent 4 is even, so (−2)⁴ equals 2⁴ = 16, and 5 · 16 = 80.'
tryit:
- q: Find 3⁴.
  a: "3 · 3 · 3 · 3 = 81."
  id: college-algebra/sequences/refresh/whole-number-exponents/try/find-34
- q: Find ([[1|3]])².
  a: '[[1|9]].'
  id: college-algebra/sequences/refresh/whole-number-exponents/try/find-1-3-2
counter:
- wrong: "2⁵ = 2 · 5 = 10."
  why: The exponent counts factors of 2; it is not a factor itself.
  right: "2⁵ = 32."
tips:
- The exponent counts the factors.
- A negative base to an even exponent is positive; to an odd exponent it is negative.
visual:
  kind: fntable
  params:
    in: "n"
    out: "2ⁿ"
    x:
    - 1
    - 2
    - 3
    - 4
    - 5
    "y":
    - 2
    - 4
    - 8
    - 16
    - 32
  caption: Powers of 2.
id: college-algebra/sequences/refresh/whole-number-exponents
```

## Vocabulary

```quarry-vocab
- term: sequence
  plain: 'A list of numbers in a fixed order; a function whose inputs are its positions: 1, 2, 3, … without end for an infinite sequence, or 1 to k for a finite sequence with k terms.'
  like: House numbers along one side of a street.
  example: "3, 5, 7, 9, … is the sequence a_{n} = 2n + 1."
  visual:
    kind: fntable
    params:
      in: "n"
      out: a_{n}
      x:
      - 1
      - 2
      - 3
      - 4
      "y":
      - 3
      - 5
      - 7
      - 9
    caption: Position in, term out.
  id: college-algebra/sequences/term/sequence
- term: term
  plain: One of the numbers in a sequence; a_{n} is the term at position n.
  like: One house on the street, found by its place in the row.
  example: In 3, 5, 7, 9, …, the 3rd term is a_{3} = 7.
  visual:
    kind: note
    params:
      lines:
      - 'n: the position'
      - 'a_{n}: the term at that position'
    caption: a_{n}
  id: college-algebra/sequences/term/term
- term: explicit formula
  plain: A formula that gives the term a_{n} from its position n alone.
  like: A street where the house number is always twice the house's place in the row, plus one.
  example: a_{n} = 2n + 1 gives a_{40} = 81 in one step.
  visual:
    kind: note
    params:
      lines:
      - a_{n} = 2n + 1
      - a_{40} = 2 · 40 + 1 = 81
    caption: Explicit
  id: college-algebra/sequences/term/explicit-formula
- term: recursive formula
  plain: A starting term or terms, with a rule that gives each later term from the terms before it.
  like: This month's bank balance, worked out from last month's.
  example: a_{1} = 3 and a_{n} = 2a_{n−1} + 1 for n ≥ 2 gives 3, 7, 15, 31, …
  visual:
    kind: note
    params:
      lines:
      - a_{1} = 3
      - a_{n} = 2a_{n−1} + 1 for n ≥ 2
    caption: Recursive
  id: college-algebra/sequences/term/recursive-formula
- term: factorial
  plain: n! is the product of the integers from n down to 1, for a positive integer n; 0! is 1.
  like: The number of orders in which n different books can stand on a shelf.
  example: "5! = 5 · 4 · 3 · 2 · 1 = 120."
  visual:
    kind: fntable
    params:
      in: "n"
      out: n!
      x:
      - 1
      - 2
      - 3
      - 4
      - 5
      "y":
      - 1
      - 2
      - 6
      - 24
      - 120
    caption: Factorials grow fast.
  id: college-algebra/sequences/term/factorial
- term: common difference
  plain: 'The number d added at every step of an arithmetic sequence: d = a_{n} − a_{n−1} at every position n ≥ 2.'
  like: The rise from one step of a staircase to the next.
  example: "5, 8, 11, 14, … has d = 3."
  visual:
    kind: note
    params:
      lines:
      - a_{n} = a_{1} + (n − 1)d
    caption: Arithmetic
  id: college-algebra/sequences/term/common-difference
- term: common ratio
  plain: 'The nonzero number r that multiplies each term of a geometric sequence to give the next: r = [[a_{n}|a_{n−1}]] at every position n ≥ 2.'
  like: The doubling of layers each time a sheet of paper is folded.
  example: "3, 6, 12, 24, … has r = 2."
  visual:
    kind: note
    params:
      lines:
      - a_{n} = a_{1} · r^{n−1}
    caption: Geometric
  id: college-algebra/sequences/term/common-ratio
```
