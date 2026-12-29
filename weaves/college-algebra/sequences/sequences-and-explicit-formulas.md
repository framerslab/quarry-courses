---
id: ebca47f1-ad7f-58a4-b649-6d704987d834
slug: sequences-and-explicit-formulas
title: Sequences and explicit formulas
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/sequences/sequences-and-explicit-formulas
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Sequences and explicit formulas

## In plain words

A **sequence** is a list of numbers in a fixed order: 3, 5, 7, 9, … Each number is a **term**, and its place in the list is its position: the 1st term is 3, the 2nd is 5. We write a_{n} for the term at position n, so here a_{1} = 3 and a_{4} = 9. In this unit every sequence starts at position n = 1. The n in n!, in the factorial lesson, is the number being multiplied down, not a position, and 0! is defined too. An **explicit formula** gives a_{n} straight from n: a_{n} = 2n + 1 produces 3, 5, 7, 9 at n = 1, 2, 3, 4. It is like the house numbers on one side of a street: once you know the pattern, you can say the number on the 40th house without walking past the first 39.

## Picture

```quarry-visual
kind: fntable
params:
  in: "n"
  out: a_{n}
  x:
  - 1
  - 2
  - 3
  - 4
  - 5
  "y":
  - 0
  - 3
  - 8
  - 15
  - 24
caption: a_{n} = n² − 1 at the first five positions.
```

![A table of the inputs n and the outputs a_(n): 1 gives 0, 2 gives 3, 3 gives 8, 4 gives 15 and 5 gives 24.](./assets/diagrams/sequences-and-explicit-formulas-picture-1.svg)

## Why it works

The positions of a list are the counting numbers 1, 2, 3, …, and each position holds exactly one term. That is what a function is: one output for each input. So a sequence is a function with the positive integers (or the first k of them) as its domain, and a_{n} is another way to write f(n). An explicit formula is that function's rule, which is why any term can be computed from its position alone.

## The rule

A sequence is a function whose domain is the positive integers 1, 2, 3, … (an infinite sequence) or the first k of them (a finite sequence with k terms). a_{n} is the term at position n. An explicit formula gives a_{n} from n alone.

## How to do it

1. Read the formula and the positions asked for. Positions start at n = 1.
2. To list terms, put the positions into the formula one at a time, beginning with n = 1.
3. To find one term, put its position in for n.
4. To ask whether a number is a term, set the formula equal to that number and solve for n. The number is a term only if n comes out as one of the sequence's positions.

## Worked example

```quarry-example
title: Terms from a formula
q: 'A sequence has the explicit formula a_{n} = n² − 1. Write its first five terms and find a_{10}. In plain words: put 1, 2, 3, 4, 5 and then 10 in for n.'
steps:
- do: a_{1} = 1² − 1 = 0, a_{2} = 2² − 1 = 3, a_{3} = 3² − 1 = 8.
  because: Each position is squared first and then 1 is subtracted, because a power is computed before a subtraction.
- do: a_{4} = 4² − 1 = 15 and a_{5} = 5² − 1 = 24.
  because: The same rule at positions 4 and 5 completes the first five terms.
- do: a_{10} = 10² − 1 = 99.
  because: An explicit formula needs only the position, so a_{10} is found without the terms a_{6} to a_{9}.
a: "0, 3, 8, 15, 24; a_{10} = 99"
check: 'n² − 1 = (n − 1)(n + 1): at n = 1, 2, 3, 4, 5 this gives 0 · 2 = 0, 1 · 3 = 3, 2 · 4 = 8, 3 · 5 = 15 and 4 · 6 = 24, and at n = 10 it gives 9 · 11 = 99.'
id: college-algebra/sequences/sequences-and-explicit-formulas/example
```

## The trap

Reading a_{n} as a times n. The small n is a label for the position and is not a factor. For a_{n} = 2n + 1, a_{3} means the 3rd term, 2 · 3 + 1 = 7; it does not mean 3 times a.

## Other ways to see it

```quarry-ways
- label: As a table
  text: 'A sequence is a function whose inputs are its positions: 1, 2, 3, … for an infinite sequence, or 1 to k for a finite sequence with k terms. Put each position into the formula and read the term. For a_{n} = 2n + 1: a_{1} = 3, a_{2} = 5, a_{3} = 7, a_{4} = 9, a_{5} = 11.'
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
      - 5
      "y":
      - 3
      - 5
      - 7
      - 9
      - 11
    caption: 'a_{n} = 2n + 1: the position n goes in and the term a_{n} comes out.'
- label: Finite or infinite
  text: 'A **finite** sequence stops: 2, 4, 6, 8 has four terms. An **infinite** sequence has a term at every position 1, 2, 3, …, and three dots show that it goes on: 2, 4, 6, 8, …'
- label: Signs that alternate
  text: 'The factor (−1)ⁿ is −1 when n is odd and 1 when n is even, so multiplying a positive expression by it flips the sign from term to term. a_{n} = (−1)ⁿ · n gives −1, 2, −3, 4, −5. Using (−1)^{n+1} instead starts with a plus sign: 1, −2, 3, −4, 5.'
- label: A formula from a list
  text: 'Given 1, 4, 9, 16, 25, …, look for what each term has to do with its position: 1², 2², 3², 4², 5². The formula a_{n} = n² fits the five terms shown. The first few terms of a sequence that goes on do not fix the rest, because many formulas agree on the terms shown and differ afterwards, so the task is to find one formula that fits the terms shown.'
```

## Common mistakes

```quarry-counter
- wrong: For a_{n} = (−1)ⁿ · n, the 3rd term is 3.
  why: At n = 3 the factor (−1)³ is −1, because three factors of −1 multiply to −1.
  right: a_{3} = (−1)³ · 3 = −3.
- wrong: The sequence a_{n} = 3n + 7 rises forever, so 50 has to show up in it.
  why: The terms rise in steps of 3 and pass from 49 to 52, and 3n + 7 = 50 has no whole-number solution.
  right: "50 is not a term; a_{14} = 49 and a_{15} = 52."
```

## Tips

- a_{n} is the term at position n.
- Positions start at n = 1.
- To test whether a number is a term, solve for n and see whether it is a position.

## Reminders

```quarry-remind
- skill: Function notation
  text: 'f(3) means put 3 in for x: for f(x) = 2x + 1, f(3) = 2 · 3 + 1 = 7.'
- skill: Powers of −1
  text: '(−1)ⁿ is 1 when n is even and −1 when n is odd: (−1)² = 1 and (−1)³ = −1.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: list the terms'
  q: List the terms a_{1} to a_{4} of the sequence a_{n} = 23 − 6n.
  steps:
  - do: a_{1} = 23 − 6 · 1 = 17 and a_{2} = 23 − 6 · 2 = 11.
    because: The position replaces n, and the product 6n is found before it is subtracted from 23.
  - do: a_{3} = 23 − 6 · 3 = 5 and a_{4} = 23 − 6 · 4 = −1.
    because: The same rule at positions 3 and 4 gives the last two terms asked for.
  a: "17, 11, 5, −1"
  check: The first term is 23 − 6 · 1 = 17, and each term is 6 less than the one before (11 − 17 = 5 − 11 = −1 − 5 = −6), as it must be when n goes up by 1 in 23 − 6n.
  id: college-algebra/sequences/sequences-and-explicit-formulas/ladder/rung-1-list-the-terms
- title: 'Rung 2: alternating signs'
  q: Write the first five terms of a_{n} = (−1)ⁿ · n².
  steps:
  - do: (−1)ⁿ is −1, 1, −1, 1, −1 for n = 1, 2, 3, 4, 5.
    because: An odd number of factors of −1 multiplies to −1, and an even number multiplies to 1.
  - do: n² is 1, 4, 9, 16, 25 for n = 1, 2, 3, 4, 5.
    because: Each position is squared.
  - do: The terms are −1, 4, −9, 16, −25.
    because: Each term is the sign from the first step times the square from the second.
  a: −1, 4, −9, 16, −25
  check: Without their signs the terms are 1, 4, 9, 16, 25, the squares of the positions 1 to 5. The odd positions 1, 3, 5 hold the negative terms −1, −9, −25, and the even positions 2, 4 hold the positive terms 4, 16.
  id: college-algebra/sequences/sequences-and-explicit-formulas/ladder/rung-2-alternating-signs
- title: 'Rung 3: a formula that fits'
  q: Write an explicit formula that fits the terms [[1|2]], [[2|3]], [[3|4]], [[4|5]], and use it to find a_{9}.
  steps:
  - do: 'The numerators are 1, 2, 3, 4: the position n.'
    because: The numerator of each term equals the place it holds in the list.
  - do: 'The denominators are 2, 3, 4, 5: one more than the position, n + 1.'
    because: Each denominator is 1 greater than the numerator above it.
  - do: a_{n} = [[n|n + 1]], so a_{9} = [[9|10]].
    because: Putting the two patterns together gives a formula in n alone, and n = 9 gives the 9th term.
  a: a_{n} = [[n|n + 1]] fits; a_{9} = [[9|10]]
  check: At n = 1, 2, 3, 4 the formula gives [[1|2]], [[2|3]], [[3|4]], [[4|5]], the terms shown, and at n = 9 it gives [[9|9 + 1]] = [[9|10]].
  id: college-algebra/sequences/sequences-and-explicit-formulas/ladder/rung-3-a-formula-that-fits
- title: 'Rung 4: is it a term?'
  q: The infinite sequence a_{n} = 3n + 7 starts 10, 13, 16. Is 82 a term? Is 50 a term?
  steps:
  - do: "3n + 7 = 82 gives 3n = 75, so n = 25."
    because: Subtracting 7 from both sides and then dividing both sides by 3 keeps the two sides equal. 25 is a positive integer, so it is a position, and 82 is the term there.
  - do: "3n + 7 = 50 gives 3n = 43, so n = [[43|3]]."
    because: The same two steps keep the sides equal. [[43|3]] is not a whole number, so no position holds 50.
  a: "82 is the 25th term; 50 is not a term"
  check: a_{25} = 3 · 25 + 7 = 82. Around 50, a_{14} = 49 and a_{15} = 52, and the terms rise by 3, so 50 is skipped.
  id: college-algebra/sequences/sequences-and-explicit-formulas/ladder/rung-4-is-it-a-term
```

## Flash cards

```quarry-flash
- q: What does a_{7} mean?
  a: 'The term at position 7 of the sequence: the 7th term.'
  id: college-algebra/sequences/sequences-and-explicit-formulas/flash/what-does-a-7-mean
- q: What is a_{7} when a_{n} = 9n + 4?
  a: "9 · 7 + 4 = 67."
  id: college-algebra/sequences/sequences-and-explicit-formulas/flash/what-is-a-7-when-a-n
- q: What values does the factor (−1)ⁿ take?
  a: −1 at odd positions and 1 at even positions. Multiplying positive numbers by it, as in (−1)ⁿ · n, makes the signs of the terms alternate.
  id: college-algebra/sequences/sequences-and-explicit-formulas/flash/what-values-does-the-factor-1-n
```
