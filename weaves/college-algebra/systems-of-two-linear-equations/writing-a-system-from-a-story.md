---
id: "99722d7a-2d49-53a7-984e-a1ea1508f716"
slug: writing-a-system-from-a-story
title: Writing a system from a story
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/systems-of-two-linear-equations/writing-a-system-from-a-story
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Writing a system from a story

## In plain words

Many problems hand you two facts about two unknown amounts: how many tickets were sold in all and how much money they brought in, or how many liters were mixed and how much salt they hold. Name the two unknowns, write one equation for each fact, and solve the system. It is like two clues in a puzzle: either clue alone fits many answers, and when the two clues are independent and agree, only one answer fits both.

## Picture

```quarry-visual
kind: graph
params:
  fn: line
  m: 15
  c: 1200
  compare:
    fn: line
    m: 35
    c: 0
  xr:
  - 0
  - 100
  yr:
  - 0
  - 3600
  points:
  - - 60
    - 2100
    - (60, 2,100)
caption: 'Break-even: cost C = 1,200 + 15x (solid) meets revenue R = 35x (dashed) at (60, 2,100).'
```

![The graph of y = 15x + 1200 for x from 0 to 100, solid, beside y = 35x, dashed.](./assets/diagrams/writing-a-system-from-a-story-picture-1.svg)

## Why it works

Each fact is a statement that the unknown amounts must make true, so each becomes an equation. With both equations written as ax + by = c in the same order of unknowns, when neither pair of coefficients (a, b) is a multiple of the other (so the lines are not parallel), two facts about two unknowns give a system with exactly one solution, and that pair is the only one consistent with both facts. It still has to make sense in the story: a count of tickets or coins must be a whole number that is not negative, so a fractional count means the facts cannot all be true.

## The rule

To solve a story problem with two unknowns: name the unknowns with their units, write one equation for each fact, solve the system, and check the answer against the story's words.

## How to do it

1. Name the two unknowns and their units.
2. Write an equation for each fact given.
3. Solve the system by substitution or elimination.
4. Answer in the story's words, with units, and check both facts.

## Worked example

```quarry-example
title: Tickets
q: 'A theater sold 150 tickets for $1,400. Adult tickets cost $12 and child tickets $7. How many of each were sold? In plain words: one equation for the number of tickets and one for the money.'
steps:
- do: 'Let a be the adult tickets and c the child tickets: a + c = 150.'
  because: The tickets add to 150.
- do: "12a + 7c = 1,400."
  because: a adult tickets at $12 bring in 12a dollars and c child tickets at $7 bring in 7c dollars, and together they bring in $1,400.
- do: c = 150 − a.
  because: Solve the count equation for c by subtracting a from both sides.
- do: "12a + 7(150 − a) = 1,400, so 12a + 1,050 − 7a = 1,400 and 5a + 1,050 = 1,400."
  because: Substitute for c, distribute the 7 and combine 12a − 7a.
- do: "5a = 350, so a = 70."
  because: Subtract 1,050 from both sides, then divide by 5.
- do: c = 150 − 70 = 80.
  because: Back into c = 150 − a.
a: "70 adult tickets and 80 child tickets"
check: "70 + 80 = 150 tickets, and 12 · 70 + 7 · 80 = 840 + 560 = 1,400 dollars."
id: college-algebra/systems-of-two-linear-equations/writing-a-system-from-a-story/example
```

## The trap

Mixing units. In the coin problem, 0.10d + 0.25q = 7 counts dollars; writing 10d + 25q = 7 mixes cents with dollars. Write both sides in the same unit: 10d + 25q = 700 cents works too.

## Other ways to see it

```quarry-ways
- label: With small numbers
  text: 'Two numbers add to 30 and differ by 8. Let them be x and y with x > y: x + y = 30 and x − y = 8. Adding gives 2x = 38, so x = 19 and y = 11.'
  visual:
    kind: note
    params:
      lines:
      - x + y = 30
      - x − y = 8
      - x = 19, y = 11
    caption: Two facts, two equations
- label: As a table
  text: 'For tickets, a table keeps the facts straight: one row for adults, one for children, a column for how many and a column for the money. The how-many column gives one equation and the money column the other.'
  visual:
    kind: note
    params:
      lines:
      - 'adult: a tickets at $12, money 12a'
      - 'child: c tickets at $7, money 7c'
      - 'count: a + c; money: 12a + 7c'
    caption: One row for each kind of ticket
```

## Common mistakes

```quarry-counter
- wrong: 'Tickets: a + c = 1,400 and 12a + 7c = 150.'
  why: 'The count and the money are swapped: 150 is the number of tickets and $1,400 the money.'
  right: a + c = 150 and 12a + 7c = 1,400.
- wrong: 'Mixture: 10x + 30y = 25.'
  why: 'The salt equation must count salt: 10% of x liters is 0.10x liters, and the total salt is 0.25 · 20 = 5 liters.'
  right: "0.10x + 0.30y = 5."
```

## Tips

- Name each unknown with its unit.
- One fact, one equation.
- Check the answer against the story's words.

## Reminders

```quarry-remind
- skill: Percent of an amount
  text: "25% of 20 liters is 0.25 · 20 = 5 liters."
- skill: Substitution
  text: Solve one equation for one unknown and put the expression into the other.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: sum and difference'
  q: Two numbers add to 30 and the larger is 8 more than the smaller. Find them.
  steps:
  - do: x + y = 30 and x − y = 8, with x the larger.
    because: The numbers add to 30, and the larger minus the smaller is 8.
  - do: 'Adding: 2x = 38, so x = 19 and y = 11.'
    because: Adding cancels y and gives 2x = 38; then x = 19 in x + y = 30 gives y = 11.
  a: "19 and 11"
  check: "19 + 11 = 30 and 19 − 11 = 8."
  id: college-algebra/systems-of-two-linear-equations/writing-a-system-from-a-story/ladder/rung-1-sum-and-difference
- title: 'Rung 2: a mixture'
  q: How many liters of a 10% salt solution and of a 30% salt solution make 20 liters of a 25% solution? The percents are by volume, and the volumes add when mixed.
  steps:
  - do: x + y = 20, with x liters of 10% and y liters of 30%.
    because: The liters add to 20.
  - do: "0.10x + 0.30y = 0.25 · 20 = 5."
    because: The salt adds to 5 liters.
  - do: x = 20 − y, so 2 − 0.1y + 0.3y = 5, 0.2y = 3 and y = 15; x = 5.
    because: Substitute and solve.
  a: "5 L of the 10% solution and 15 L of the 30% solution"
  check: "5 + 15 = 20 L, and 0.5 + 4.5 = 5 L of salt, 25% of 20 L."
  id: college-algebra/systems-of-two-linear-equations/writing-a-system-from-a-story/ladder/rung-2-a-mixture
- title: 'Rung 3: break-even'
  q: A stall's cost is C = 1,200 + 15x dollars for x items, and its revenue is R = 35x dollars. How many items must it sell to break even, and what are cost and revenue there?
  steps:
  - do: 'Break even means C = R: 1,200 + 15x = 35x.'
    because: At break-even the revenue covers the cost exactly, so the two expressions are equal.
  - do: "1,200 = 20x, so x = 60."
    because: Subtract 15x and divide by 20.
  - do: R = 35 · 60 = 2,100.
    because: Revenue at 60 items.
  a: "60 items, with cost and revenue both $2,100"
  check: C = 1,200 + 15 · 60 = 1,200 + 900 = 2,100 = R.
  id: college-algebra/systems-of-two-linear-equations/writing-a-system-from-a-story/ladder/rung-3-break-even
- title: 'Rung 4: coins'
  q: A jar holds 40 coins, all dimes and quarters, worth $7.00. How many of each?
  steps:
  - do: 'Let d be the number of dimes and q the number of quarters: d + q = 40 and 0.10d + 0.25q = 7.00.'
    because: The coins add to 40, and a dime is worth $0.10 and a quarter $0.25, so their values add to $7.00.
  - do: d = 40 − q, so 4 − 0.10q + 0.25q = 7, 0.15q = 3 and q = 20.
    because: Substitute and solve.
  - do: d = 40 − 20 = 20.
    because: Back into d = 40 − q.
  a: "20 dimes and 20 quarters"
  check: "20 + 20 = 40 coins, and 2.00 + 5.00 = 7.00 dollars."
  id: college-algebra/systems-of-two-linear-equations/writing-a-system-from-a-story/ladder/rung-4-coins
```

## Flash cards

```quarry-flash
- q: "40 coins, dimes d and quarters q: what is the count equation?"
  a: d + q = 40.
  id: college-algebra/systems-of-two-linear-equations/writing-a-system-from-a-story/flash/40-coins-dimes-d-and-quarters
- q: What does break-even mean for cost C and revenue R?
  a: 'C = R: the revenue covers the cost exactly.'
  id: college-algebra/systems-of-two-linear-equations/writing-a-system-from-a-story/flash/what-does-break-even-mean-for-cost
```
