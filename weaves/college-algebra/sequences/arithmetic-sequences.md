---
id: "6c338230-5964-5985-ba19-78604187a059"
slug: arithmetic-sequences
title: Arithmetic sequences
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/sequences/arithmetic-sequences
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Arithmetic sequences

## In plain words

In an **arithmetic sequence** each term is the one before plus the same number. That number is the **common difference**, d. In 5, 8, 11, 14, … every term is 3 more than the term before, so d = 3. The common difference can be negative, as in 20, 16, 12, 8, … with d = −4, and then the terms fall. It is like a staircase where each step rises the same amount above the one before: knowing the height of the first step and the rise from one step to the next tells you how high any step is.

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
  - 5
  - 8
  - 11
  - 14
  - 17
caption: 'Add 3 each time: an arithmetic sequence with a_{1} = 5 and d = 3.'
```

![A table of the inputs n and the outputs a_(n): 1 gives 5, 2 gives 8, 3 gives 11, 4 gives 14 and 5 gives 17.](./assets/diagrams/arithmetic-sequences-picture-1.svg)

## Why it works

Getting from the 1st term to the nth term takes n − 1 steps, and each step adds d. So the nth term is the first term plus d added n − 1 times: a_{n} = a_{1} + (n − 1)d. The count is n − 1 and not n because the first term is already there before any step is taken.

## The rule

A sequence is arithmetic when a_{n} − a_{n−1} = d, the same number, at every position n ≥ 2 of the sequence. Then a_{n} = a_{1} + (n − 1)d for every position n.

## How to do it

1. With at least two terms shown, subtract consecutive terms to find d, and check that every difference shown is the same; a single term alone fits every d.
2. Write a_{n} = a_{1} + (n − 1)d with the first term and d.
3. To find a term, put its position in for n.
4. To find where a term sits when d ≠ 0, set the formula equal to the term and solve for n; the term is in the sequence only if n is one of its positions.
5. To count the terms of a finite sequence with d ≠ 0, find the position of its last term in that way: when positions start at 1, that position is the number of terms. When d = 0 every term is the same, so a term's value does not single out a position.

## Worked example

```quarry-example
title: Seats in a theater
q: 'A theater has 25 rows. Its first row has 18 seats, and each row has 4 more seats than the row in front of it. How many seats are in row 12? Which row has 90 seats? In plain words: an arithmetic sequence with first term 18 and common difference 4.'
steps:
- do: a_{n} = 18 + 4(n − 1).
  because: Row 1 has 18 seats, and reaching row n takes n − 1 steps back, each adding 4 seats.
- do: a_{12} = 18 + 4 · 11 = 62.
  because: Row 12 is 11 steps after row 1.
- do: "18 + 4(n − 1) = 90 gives 4(n − 1) = 72, so n − 1 = 18 and n = 19."
  because: Subtract 18, divide by 4, and add 1; 19 is a whole number from 1 to 25, so it is one of the rows.
a: "62 seats in row 12; row 19 has 90 seats"
check: 'Simplified, a_{n} = 4n + 14: at n = 12, 48 + 14 = 62, and at n = 19, 76 + 14 = 90.'
id: college-algebra/sequences/arithmetic-sequences/example
```

## The trap

Adding d a full n times. From the 1st term to the nth there are n − 1 steps, so a_{n} = a_{1} + (n − 1)d. The expression a_{1} + nd goes one step too far: it is the value of the pattern at position n + 1. For the arithmetic sequence 5, 8, 11, …, 5 + 4 · 3 = 17 is a_{5}, while a_{4} = 5 + 3 · 3 = 14.

## Other ways to see it

```quarry-ways
- label: Test by subtracting
  text: 'Subtract each term from the one after it. For 5, 8, 11, 14: 8 − 5 = 3, 11 − 8 = 3, 14 − 11 = 3. The differences are all the same, so the terms shown are arithmetic with d = 3. For 1, 4, 9, 16 the differences are 3, 5, 7, so that list is not arithmetic.'
- label: Recursive form
  text: 'a_{n} = a_{n−1} + d at every position n ≥ 2, with a_{1} given. For 5, 8, 11, 14, …: a_{1} = 5 and a_{n} = a_{n−1} + 3.'
- label: Explicit form
  text: 'a_{n} = a_{1} + (n − 1)d. For a_{1} = 5 and d = 3: a_{n} = 5 + 3(n − 1) = 3n + 2, so a_{50} = 5 + 49 · 3 = 152.'
- label: On a graph
  text: Plot the points (n, a_{n}). They lie on a straight line whose slope is d, because each step of 1 in n changes the term by d. Only the dots belong to the sequence, since n takes whole-number values only.
  visual:
    kind: graph
    params:
      fn: line
      m: 3
      c: 2
      xr:
      - 0
      - 6.5
      yr:
      - 0
      - 22
      points:
      - - 1
        - 5
        - "5"
      - - 2
        - 8
        - "8"
      - - 3
        - 11
        - "11"
      - - 4
        - 14
        - "14"
      - - 5
        - 17
        - "17"
      - - 6
        - 20
        - "20"
    caption: The terms 5, 8, 11, 14, 17, 20 sit at n = 1, 2, 3, 4, 5, 6 on the line y = 3x + 2. Only the dots belong to the sequence.
```

## Common mistakes

```quarry-counter
- wrong: "2, 4, 8, 16 is arithmetic with d = 2, because 4 − 2 = 2."
  why: 'One difference is not enough: the differences are 2, 4 and 8, which are not the same.'
  right: The list is not arithmetic. Each term is 2 times the one before, which the next lesson calls geometric.
- wrong: The arithmetic sequence 6, 10, 14, …, 86 has (86 − 6) ÷ 4 = 20 terms.
  why: That counts the steps between terms. A list has one more term than it has steps.
  right: "20 steps, so 21 terms."
```

## Tips

- Subtract to test: the same difference every time.
- a_{n} = a_{1} + (n − 1)d.
- Terms are one more than steps.

## Reminders

```quarry-remind
- skill: Slope of a line
  text: 'A line that rises 3 for every 1 across has slope 3: y = 3x + 2 goes 5, 8, 11 at x = 1, 2, 3.'
- skill: Solving a linear equation
  text: "6 + 4(n − 1) = 86: subtract 6, divide by 4, add 1, so n = 21."
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: the common difference'
  q: The sequence 7, 12, 17, 22, … is arithmetic. Find d and the next two terms.
  steps:
  - do: d = 12 − 7 = 5.
    because: The common difference is any term minus the term before it; 17 − 12 and 22 − 17 are 5 as well.
  - do: "22 + 5 = 27 and 27 + 5 = 32."
    because: Each next term adds d to the term before.
  a: d = 5; the next terms are 27 and 32
  check: "12 − 7 = 17 − 12 = 22 − 17 = 5 confirms d. With a_{n} = 7 + 5(n − 1): a_{5} = 7 + 20 = 27 and a_{6} = 7 + 25 = 32."
  id: college-algebra/sequences/arithmetic-sequences/ladder/rung-1-the-common-difference
- title: 'Rung 2: a far term'
  q: An arithmetic sequence has a_{1} = 9 and d = −4. Find a_{15}.
  steps:
  - do: a_{15} = a_{1} + 14d.
    because: From the 1st term to the 15th there are 15 − 1 = 14 steps.
  - do: a_{15} = 9 + 14 · (−4) = 9 − 56 = −47.
    because: Each of the 14 steps subtracts 4, a total of 56.
  a: a_{15} = −47
  check: The terms run 9, 5, 1, −3, −7, falling by 4, and a_{n} = 13 − 4n gives 13 − 60 = −47 at n = 15.
  id: college-algebra/sequences/arithmetic-sequences/ladder/rung-2-a-far-term
- title: 'Rung 3: from two terms'
  q: An arithmetic sequence has a_{4} = 19 and a_{9} = 44. Find d and a_{1}.
  steps:
  - do: a_{9} − a_{4} = 5d, so 5d = 44 − 19 = 25 and d = 5.
    because: From position 4 to position 9 there are 9 − 4 = 5 steps, each adding d.
  - do: a_{1} = a_{4} − 3d = 19 − 15 = 4.
    because: Going back from position 4 to position 1 undoes 3 steps.
  a: d = 5 and a_{1} = 4
  check: 'With a_{n} = 4 + 5(n − 1): a_{4} = 4 + 15 = 19 and a_{9} = 4 + 40 = 44.'
  id: college-algebra/sequences/arithmetic-sequences/ladder/rung-3-from-two-terms
- title: 'Rung 4: how many terms'
  q: How many terms are in the finite arithmetic sequence 6, 10, 14, …, 86?
  steps:
  - do: a_{1} = 6 and d = 10 − 6 = 4, so a_{n} = 6 + 4(n − 1).
    because: The first term and the common difference give the explicit formula.
  - do: "6 + 4(n − 1) = 86 gives 4(n − 1) = 80, so n − 1 = 20 and n = 21."
    because: The last term 86 sits at the position n that solves this equation; subtract 6, divide by 4, add 1.
  a: "21 terms"
  check: There are (86 − 6) ÷ 4 = 20 steps of 4 from 6 to 86, and a list with 20 steps between its ends has 21 terms.
  id: college-algebra/sequences/arithmetic-sequences/ladder/rung-4-how-many-terms
```

## Flash cards

```quarry-flash
- q: What is the common difference of 30, 23, 16, 9, …?
  a: '−7: each term is 7 less than the one before.'
  id: college-algebra/sequences/arithmetic-sequences/flash/what-is-the-common-difference-of
- q: Write the explicit formula for an arithmetic sequence.
  a: a_{n} = a_{1} + (n − 1)d.
  id: college-algebra/sequences/arithmetic-sequences/flash/write-the-explicit-formula-for-an
- q: a_{1} = 2 and d = 6. What is a_{11}?
  a: "2 + 10 · 6 = 62."
  id: college-algebra/sequences/arithmetic-sequences/flash/a-1-2-and-d
```
