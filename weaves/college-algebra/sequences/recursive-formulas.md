---
id: "04aa498a-4550-5016-b46d-c99a355bed90"
slug: recursive-formulas
title: Recursive formulas
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/sequences/recursive-formulas
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Recursive formulas

## In plain words

Some sequences are easier to describe by how each term comes from the one before. A **recursive formula** gives a starting term and a rule for the next term: a_{1} = 3 and a_{n} = 2a_{n−1} + 1 for n ≥ 2. Here a_{n−1} is the term before a_{n}, the preceding term. Starting from 3, the rule gives 2 · 3 + 1 = 7, then 2 · 7 + 1 = 15, then 2 · 15 + 1 = 31. It is like a bank balance: this month's balance comes from last month's balance and what happened in between, and you need the opening balance to get started.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - a_{1} = 3
  - a_{n} = 2a_{n−1} + 1 for n ≥ 2
  - "3, 7, 15, 31, …"
caption: 'A recursive formula: the start, then the rule.'
```

## Why it works

The rule alone says how to get from one term to the next and says nothing about where to begin, so different starting terms usually give different sequences. The starting term or terms pick one of them. For a rule that uses one preceding term, once a_{1} is known the rule fixes a_{2}, then a_{3}, and so on. A rule that uses the k preceding terms needs the first k terms, and then fixes the term after them, and the one after that. Either way every term is reached after finitely many steps, so, as long as the rule can be worked out at every step, the two parts together decide the whole sequence.

## The rule

A recursive formula has two parts: the starting term or terms, and a rule that gives a_{n} from earlier terms, stated with the positions n it holds for. Both parts are needed. A rule that uses the k preceding terms and holds for n ≥ k + 1 needs the k starting terms a_{1} to a_{k}.

## How to do it

1. Write down the starting term or terms.
2. Read the rule and the values of n it holds for; a_{n−1} is the preceding term, one position before a_{n}, and a_{n−2} is the term two positions before.
3. Find the next term by putting the terms you already have into the rule.
4. Repeat, one term at a time, until you reach the position asked for.

## Worked example

```quarry-example
title: Water in a tank
q: 'On day 1 a tank holds 400 liters. Each day after that, half of the water in the tank is used and then 300 liters are added. Write a recursive formula for a_{n}, the liters in the tank on day n, and find the amount on day 4. In plain words: half of yesterday''s amount, plus 300, starting from 400.'
steps:
- do: a_{1} = 400 and a_{n} = 0.5a_{n−1} + 300 for n ≥ 2.
  because: Using half the water leaves half of the day before's amount, 0.5a_{n−1}, and the 300 liters are added to it; day 1 is the starting term.
- do: a_{2} = 0.5 · 400 + 300 = 500.
  because: Day 2 comes from day 1's amount of 400.
- do: a_{3} = 0.5 · 500 + 300 = 550 and a_{4} = 0.5 · 550 + 300 = 575.
  because: Each day uses the amount found for the day before.
a: a_{1} = 400, a_{n} = 0.5a_{n−1} + 300 for n ≥ 2; 575 liters on day 4
check: 'The distance below 600 liters halves each day: 600 − 400 = 200, 600 − 500 = 100, 600 − 550 = 50, 600 − 575 = 25. That fits the rule, since 600 − (0.5a + 300) = 0.5(600 − a).'
id: college-algebra/sequences/recursive-formulas/example
```

## The trap

Giving the rule without the starting term. The rule a_{n} = a_{n−1} + 5 alone fits 2, 7, 12, … and also 10, 15, 20, …; a recursive formula names one sequence only when the starting term is stated as well.

## Other ways to see it

```quarry-ways
- label: Step by step
  text: 'With a_{1} = 3 and a_{n} = 2a_{n−1} + 1 for n ≥ 2: a_{2} = 2a_{1} + 1 = 7, a_{3} = 2a_{2} + 1 = 15, a_{4} = 2a_{3} + 1 = 31. Each new term uses the preceding term.'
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
      - 7
      - 15
      - 31
      - 63
    caption: 'a_{1} = 3 and a_{n} = 2a_{n−1} + 1: each term is twice the one before, plus 1.'
- label: Two starting terms
  text: 'A rule may reach back two terms. The Fibonacci sequence has a_{1} = 1, a_{2} = 1 and a_{n} = a_{n−1} + a_{n−2} for n ≥ 3: each term is the sum of the two before it, giving 1, 1, 2, 3, 5, 8, 13. Because the rule uses two earlier terms, it needs two starting terms.'
- label: Reading a rule from a list
  text: To write a recursive rule for a list of terms, compare each term with the one before it. If every difference is the same number, the rule adds that number; if every quotient is the same number, the rule multiplies by it. For 5, 10, 20, 40 each quotient is 2 ([[10|5]] = [[20|10]] = [[40|20]] = 2), so a_{1} = 5 and a_{n} = 2a_{n−1} for n ≥ 2 fits the list.
- label: Recursive and explicit side by side
  text: a_{1} = 5 and a_{n} = a_{n−1} + 3 for n ≥ 2 gives 5, 8, 11, 14. The explicit formula a_{n} = 3n + 2 gives the same terms. The recursive form shows how the sequence grows; the explicit form reaches a_{50} = 152 in one step, where the recursive form would need the 49 terms before it.
```

## Common mistakes

```quarry-counter
- wrong: With a_{1} = 3 and a_{n} = 2a_{n−1} − 1, a_{3} = 2 · 3 − 1 = 5.
  why: That computes a_{2}. The term a_{3} is built from a_{2}, not from a_{1}.
  right: a_{2} = 5, so a_{3} = 2 · 5 − 1 = 9.
- wrong: For a_{n} = a_{n−1} + a_{n−2}, the starting term a_{1} = 2 is enough to find a_{2}.
  why: At n = 2 the rule would need a_{0}, a term before the first one. A rule that reaches back two terms needs two starting terms.
  right: State a_{1} and a_{2}; the rule then holds for n ≥ 3.
```

## Tips

- Start, then rule: both parts are needed.
- a_{n−1} is the preceding term.
- Find the terms in order; each one feeds the next.

## Reminders

```quarry-remind
- skill: Reading a subscript
  text: 'a_{n−1} is the term one position before a_{n}: when n = 4, a_{n−1} is a_{3}.'
- skill: Order of operations
  text: 'In 2 · 7 + 1, multiply first: 14 + 1 = 15.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: add each time'
  q: a_{1} = 2 and a_{n} = a_{n−1} + 5 for n ≥ 2. Write the first four terms.
  steps:
  - do: a_{2} = a_{1} + 5 = 2 + 5 = 7.
    because: At n = 2 the rule reads a_{2} = a_{1} + 5, and a_{1} is the given 2.
  - do: a_{3} = 7 + 5 = 12 and a_{4} = 12 + 5 = 17.
    because: Each term is 5 more than the preceding term.
  a: "2, 7, 12, 17"
  check: "5n − 3 is 2 at n = 1 and goes up by 5 each time n goes up by 1, so it follows the same start and the same rule; at n = 1, 2, 3, 4 it gives 2, 7, 12, 17."
  id: college-algebra/sequences/recursive-formulas/ladder/rung-1-add-each-time
- title: 'Rung 2: multiply, then subtract'
  q: a_{1} = 3 and a_{n} = 2a_{n−1} − 1 for n ≥ 2. Find a_{5}.
  steps:
  - do: a_{2} = 2 · 3 − 1 = 5 and a_{3} = 2 · 5 − 1 = 9.
    because: Each term doubles the one before and then subtracts 1.
  - do: a_{4} = 2 · 9 − 1 = 17 and a_{5} = 2 · 17 − 1 = 33.
    because: a_{5} needs a_{4}, so the terms are found in order.
  a: a_{5} = 33
  check: 'Subtracting 1 from each term gives 2, 4, 8, 16, 32, which doubles each time, as the rule requires: a_{n} − 1 = 2a_{n−1} − 2 = 2(a_{n−1} − 1).'
  id: college-algebra/sequences/recursive-formulas/ladder/rung-2-multiply-then-subtract
- title: 'Rung 3: two terms back'
  q: a_{1} = 2, a_{2} = 1 and a_{n} = a_{n−1} + a_{n−2} for n ≥ 3. Find a_{6}.
  steps:
  - do: a_{3} = a_{2} + a_{1} = 1 + 2 = 3.
    because: At n = 3 the two terms before are a_{2} and a_{1}.
  - do: a_{4} = 3 + 1 = 4 and a_{5} = 4 + 3 = 7.
    because: Each term is the sum of the two preceding terms.
  - do: a_{6} = a_{5} + a_{4} = 7 + 4 = 11.
    because: At n = 6 the two terms before are a_{5} = 7 and a_{4} = 4.
  a: a_{6} = 11
  check: 'The terms are 2, 1, 3, 4, 7, 11, and each one from the 3rd on is the sum of the two before it: 3 = 1 + 2, 4 = 3 + 1, 7 = 4 + 3, 11 = 7 + 4.'
  id: college-algebra/sequences/recursive-formulas/ladder/rung-3-two-terms-back
- title: 'Rung 4: write the formula'
  q: Write a recursive formula that fits 4, 12, 36, 108.
  steps:
  - do: '[[12|4]] = 3, [[36|12]] = 3 and [[108|36]] = 3.'
    because: Dividing each term by the one before shows that every term shown is 3 times the term before it.
  - do: a_{1} = 4 and a_{n} = 3a_{n−1} for n ≥ 2.
    because: The first term shown is the starting term, and the rule holds from the 2nd term on, where a term before exists.
  a: a_{1} = 4, a_{n} = 3a_{n−1} for n ≥ 2
  check: From a_{1} = 4 the rule gives 3 · 4 = 12, 3 · 12 = 36 and 3 · 36 = 108, the terms shown.
  id: college-algebra/sequences/recursive-formulas/ladder/rung-4-write-the-formula
```

## Flash cards

```quarry-flash
- q: What two parts does a recursive formula have?
  a: The starting term or terms, and a rule giving each later term from earlier ones.
  id: college-algebra/sequences/recursive-formulas/flash/what-two-parts-does-a-recursive
- q: a_{1} = 10 and a_{n} = a_{n−1} − 4 for n ≥ 2. What is a_{3}?
  a: a_{2} = 6, so a_{3} = 2.
  id: college-algebra/sequences/recursive-formulas/flash/a-1-10-and-a-n
- q: Why does the Fibonacci rule need two starting terms?
  a: Its rule adds the two preceding terms, so it first applies at n = 3; the 1st and 2nd terms have to be given.
  id: college-algebra/sequences/recursive-formulas/flash/why-does-the-fibonacci-rule-need
```
