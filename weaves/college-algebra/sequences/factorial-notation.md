---
id: b08bf43d-e466-5ae5-b6cb-7144e4eff020
slug: factorial-notation
title: Factorial notation
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/sequences/factorial-notation
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Factorial notation

## In plain words

Many sequence formulas use products of counting numbers, and there is a short way to write them. For a positive integer n, **n factorial**, written n!, is the product of the integers from n down to 1: 5! = 5 · 4 · 3 · 2 · 1 = 120. By definition, 0! = 1. Factorials grow very fast: 10! is already 3,628,800. It is like lining up books on a shelf: 3 different books can be put in 3 · 2 · 1 = 6 orders, because there are 3 choices for the first place, 2 for the next and 1 for the last.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - n! = n · (n − 1) · ⋯ · 2 · 1
  - "0! = 1"
  - n! = n · (n − 1)! for n ≥ 1
caption: Factorials
```

## Why it works

The rule n! = n · (n − 1)! says that a factorial is the previous factorial times n. For that rule to hold at n = 1 it must read 1! = 1 · 0!, and 1! is 1, so 0! has to be 1. That is why 0! is defined as 1, and it keeps formulas that use factorials working at their first position.

## The rule

For a positive integer n, n! = n · (n − 1) · ⋯ · 2 · 1, and 0! = 1. For every integer n ≥ 1, n! = n · (n − 1)!. Here n! is defined only for the integers n ≥ 0.

## How to do it

1. To find n! for a small n, multiply the integers from n down to 1; 0! is 1.
2. To simplify a quotient of factorials, write the larger factorial as a product that ends in the smaller factorial.
3. Cancel the common factorial, then multiply the factors that are left, whether they sit in the numerator or in the denominator: [[3!|5!]] = [[3!|5 · 4 · 3!]] = [[1|20]].
4. In a sequence formula that is a quotient, such as a_{n} = [[n!|2ⁿ]], find the numerator and the denominator separately for each n, then simplify the fraction.

## Worked example

```quarry-example
title: A quotient of factorials
q: 'Simplify [[10!|7! · 3!]]. In plain words: write 10! so that it ends in 7!, cancel, and divide what is left by 3!.'
steps:
- do: "10! = 10 · 9 · 8 · 7!."
  because: The product from 10 down to 1 passes through 7 · 6 · ⋯ · 1, which is 7!.
- do: '[[10!|7! · 3!]] = [[10 · 9 · 8|3!]].'
  because: "7! divided by 7! is 1, so that factor cancels from the numerator and the denominator."
- do: '[[10 · 9 · 8|3 · 2 · 1]] = [[720|6]] = 120.'
  because: "3! = 6, and 720 divided by 6 is 120."
a: "120"
check: With full values, 10! = 3,628,800 and 7! · 3! = 5,040 · 6 = 30,240, and 3,628,800 ÷ 30,240 = 120.
id: college-algebra/sequences/factorial-notation/example
```

## The trap

Splitting a factorial across a sum or a product. (2 + 3)! is 5! = 120, while 2! + 3! = 8; and (2 · 3)! is 6! = 720, while 2! · 3! = 12. A factorial applies to the whole number inside the parentheses, worked out first.

## Other ways to see it

```quarry-ways
- label: As a table
  text: "0! = 1 is the starting value, and for n ≥ 1 each factorial is the one before multiplied by n: 1! = 1, 2! = 2, 3! = 6, 4! = 24, 5! = 120, 6! = 720."
  visual:
    kind: fntable
    params:
      in: "n"
      out: n!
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
      - 1
      - 2
      - 6
      - 24
      - 120
      - 720
    caption: 'Starting from 0! = 1, for n ≥ 1 each factorial is the one before times n: 6! = 6 · 120 = 720.'
- label: As a recursive formula
  text: 'n! = n · (n − 1)! for n ≥ 1, with the starting value 0! = 1. So 4! = 4 · 3! = 4 · 6 = 24. Starting from 0! = 1, the rule builds the factorials one at a time: 1! = 1 · 0! = 1, 2! = 2 · 1! = 2, 3! = 3 · 2! = 6, and so on.'
- label: Canceling in a quotient
  text: 'A larger factorial contains a smaller one: 8! = 8 · 7 · 6!. So [[8!|6!]] = 8 · 7 = 56, with no need to multiply out 40,320 and 720.'
- label: Inside a sequence
  text: a_{n} = [[2ⁿ|n!]] has the terms [[2|1]], [[4|2]], [[8|6]], [[16|24]], which simplify to 2, 2, [[4|3]], [[2|3]]. From the 3rd term on, each term is the one before times [[2|n]], a factor less than 1, so the terms shrink.
```

## Common mistakes

```quarry-counter
- wrong: '[[6!|3!]] = 2! = 2, because 6 ÷ 3 = 2.'
  why: Factorials do not divide the way their numbers do. 6! = 6 · 5 · 4 · 3!, so dividing by 3! leaves three factors.
  right: '[[6!|3!]] = 6 · 5 · 4 = 120.'
- wrong: "0! = 0, because there is nothing to multiply."
  why: The rule n! = n · (n − 1)! at n = 1 reads 1 = 1 · 0!, which forces 0! = 1.
  right: "0! = 1."
```

## Tips

- n! multiplies from n down to 1.
- 0! = 1.
- Write the larger factorial so it ends in the smaller one, then cancel.

## Reminders

```quarry-remind
- skill: Canceling a common factor
  text: '[[8 · 7 · 6|6]] = 8 · 7: a factor of the whole numerator cancels with the same factor of the denominator.'
- skill: Lowest terms
  text: '[[6|8]] = [[3|4]]: divide the top and bottom by their greatest common factor, 2.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a factorial'
  q: Find 6!.
  steps:
  - do: "6! = 6 · 5 · 4 · 3 · 2 · 1."
    because: A factorial multiplies the integers from the number down to 1.
  - do: "6 · 5 = 30, 30 · 4 = 120, 120 · 3 = 360, 360 · 2 = 720."
    because: Multiplying from the left, one factor at a time, and the final factor 1 changes nothing.
  a: "720"
  check: "6! = 6 · 5!, and 5! = 120, so 6! = 6 · 120 = 720."
  id: college-algebra/sequences/factorial-notation/ladder/rung-1-a-factorial
- title: 'Rung 2: cancel'
  q: Simplify [[9!|7!]].
  steps:
  - do: "9! = 9 · 8 · 7!."
    because: The product from 9 down to 1 ends in 7 · 6 · ⋯ · 1 = 7!.
  - do: '[[9!|7!]] = 9 · 8 = 72.'
    because: The common factor 7! cancels, leaving the two factors above it.
  a: "72"
  check: With full values, 9! = 362,880 and 7! = 5,040, and 362,880 ÷ 5,040 = 72.
  id: college-algebra/sequences/factorial-notation/ladder/rung-2-cancel
- title: 'Rung 3: terms with a factorial'
  q: Write the first four terms of a_{n} = [[n!|2ⁿ]] in lowest terms.
  steps:
  - do: n! is 1, 2, 6, 24 and 2ⁿ is 2, 4, 8, 16 for n = 1, 2, 3, 4.
    because: The numerator and the denominator are found separately at each position.
  - do: The terms are [[1|2]], [[2|4]], [[6|8]], [[24|16]].
    because: Each term is that position's factorial over that position's power of 2.
  - do: 'In lowest terms: [[1|2]], [[1|2]], [[3|4]], [[3|2]].'
    because: 'Dividing the top and bottom by their greatest common factor: 2 for [[2|4]] and [[6|8]], and 8 for [[24|16]].'
  a: '[[1|2]], [[1|2]], [[3|4]], [[3|2]]'
  check: Each answer is in lowest terms, because 1 and 2, 3 and 4, and 3 and 2 share no factor greater than 1. As decimals the unsimplified terms are 0.5, 0.5, 0.75 and 1.5, and so are [[1|2]], [[1|2]], [[3|4]] and [[3|2]].
  id: college-algebra/sequences/factorial-notation/ladder/rung-3-terms-with-a-factorial
- title: 'Rung 4: with a letter'
  q: Simplify [[(n + 1)!|(n − 1)!]] for an integer n ≥ 1.
  steps:
  - do: (n + 1)! = (n + 1) · n · (n − 1)!.
    because: 'The rule k! = k · (k − 1)! is used twice: (n + 1)! = (n + 1) · n!, and n! = n · (n − 1)!. Both uses hold for every integer n ≥ 1; at n = 1 the line reads 2! = 2 · 1 · 0!.'
  - do: '[[(n + 1)!|(n − 1)!]] = (n + 1) · n = n² + n.'
    because: The common factor (n − 1)! cancels, and the two factors left are multiplied out.
  a: (n + 1)n = n² + n
  check: 'Multiplying back: (n² + n) · (n − 1)! = (n + 1) · n · (n − 1)! = (n + 1) · n! = (n + 1)!, using k! = k · (k − 1)! twice, so the quotient is n² + n for every integer n ≥ 1. For example, at n = 4, [[5!|3!]] = [[120|6]] = 20 = 4² + 4.'
  id: college-algebra/sequences/factorial-notation/ladder/rung-4-with-a-letter
```

## Flash cards

```quarry-flash
- q: What is 5!?
  a: "5 · 4 · 3 · 2 · 1 = 120."
  id: college-algebra/sequences/factorial-notation/flash/what-is-5
- q: What is 0!?
  a: "1, by definition."
  id: college-algebra/sequences/factorial-notation/flash/what-is-0
- q: Simplify [[7!|6!]].
  a: "7, because 7! = 7 · 6!."
  id: college-algebra/sequences/factorial-notation/flash/simplify-7-6
```
