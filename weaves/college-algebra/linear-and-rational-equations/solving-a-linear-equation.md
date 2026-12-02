---
id: "38c1d0c0-d9a2-5bfe-8d2a-caa26ff8d9f5"
slug: solving-a-linear-equation
title: Solving a linear equation
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/linear-and-rational-equations/solving-a-linear-equation
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Solving a linear equation

## In plain words

An **equation** says that two expressions are equal, and a **solution** is a value of the variable that makes the statement true. To solve 3x + 5 = 20, do the same thing to both sides until x stands alone: subtract 5 from both sides to get 3x = 15, then divide both sides by 3 to get x = 5. It is like a balance scale with equal weights in its two pans: take the same weight off both pans, or halve what is in both pans, and the scale stays level.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - "3x + 5 = 20"
  - 'subtract 5 from both sides: 3x = 15'
  - 'divide both sides by 3: x = 5'
caption: Solve by keeping the two sides equal.
```

## Why it works

Adding the same number to both sides of a true equation keeps it true, and the step can be undone by subtracting that number again, so the new equation has exactly the same solutions as the old one. Multiplying or dividing both sides by the same nonzero number works the same way. Zero is ruled out because multiplying by 0 cannot be undone: it turns a linear equation such as 3x + 5 = 20 into 0 = 0, which every real number satisfies.

## The rule

Adding or subtracting the same number on both sides, or the same expression that is defined for every real number (such as 3x), or multiplying or dividing both sides by the same nonzero number, gives an equivalent equation: one with exactly the same solutions. A linear equation ax + b = 0 with a ≠ 0 has exactly one solution, x = −[[b|a]].

## How to do it

1. Remove parentheses by distributing, and combine like terms on each side.
2. Add or subtract on both sides to collect the variable terms on one side and the number terms on the other.
3. If the coefficient of the variable is not 0, divide both sides by it. If the variable cancels, the statement left is true for every number (an identity) or false for every number (no solution).
4. Check by putting the value into the original equation and working out each side.

## Worked example

```quarry-example
title: The plumber's bill
q: 'A plumber charges a $45 call-out fee plus $60 for each hour of work, with part of an hour charged in proportion. A bill comes to $225. How many hours did the job take? In plain words: the fee plus 60 times the hours equals 225.'
steps:
- do: "45 + 60h = 225, where h is the number of hours."
  because: The bill is the fixed fee plus $60 for each of the h hours.
- do: "60h = 180."
  because: Subtracting 45 from both sides removes the fee and leaves the charge for the hours alone.
- do: h = 3.
  because: Dividing both sides by 60 turns the charge for the hours into the number of hours.
a: "3 hours"
check: "45 + 60 · 3 = 45 + 180 = 225, the bill."
id: college-algebra/linear-and-rational-equations/solving-a-linear-equation/example
```

## The trap

Doing an operation to only part of a side. Dividing both sides of 2x + 6 = 10 by 2 has to divide every term: x + 3 = 5, so x = 2. Writing x + 6 = 5 divides the 2x and the 10 and skips the 6, and its answer x = −1 fails the check, since 2 · (−1) + 6 = 4.

## Other ways to see it

```quarry-ways
- label: Undo in reverse order
  text: 'In 3x + 5 = 20, x was multiplied by 3 and then 5 was added. Undo the last operation first: subtract 5 from both sides, then divide both sides by 3.'
  visual:
    kind: note
    params:
      lines:
      - "3x + 5 = 20"
      - "3x = 15"
      - x = 5
    caption: Undo the + 5, then undo the · 3.
- label: The variable on both sides
  text: 'In 5x + 2 = 3x − 6, collect the x-terms on one side. Subtract 3x from both sides: 2x + 2 = −6. Subtract 2 from both sides: 2x = −8. Divide both sides by 2: x = −4.'
- label: Parentheses first
  text: 'In 2(x − 3) + 4 = 10, distribute the 2 before anything else: 2x − 6 + 4 = 10, which is 2x − 2 = 10. Add 2 to both sides: 2x = 12. Divide both sides by 2: x = 6.'
- label: As a graph
  text: The solution of 2x − 6 = 0 is the x-value where the line y = 2x − 6 has height 0, the point where it crosses the x-axis. That happens at x = 3.
  visual:
    kind: graph
    params:
      fn: line
      m: 2
      c: -6
      xr:
      - -1
      - 6
      yr:
      - -8
      - 6
      marks:
      - intercepts
    caption: The line y = 2x − 6 crosses the x-axis at x = 3, the solution of 2x − 6 = 0.
```

## Common mistakes

```quarry-counter
- wrong: From 3x + 5 = 20, 3x = 25.
  why: 'The 5 was added to the right side when it should have been subtracted from both sides: undoing + 5 means subtracting 5.'
  right: "3x = 15, so x = 5."
- wrong: From −2x = 8, x = 4.
  why: Both sides are divided by −2, and 8 ÷ (−2) is −4.
  right: 'x = −4; check: −2 · (−4) = 8.'
```

## Tips

- Do the same thing to both sides.
- Undo the last operation first.
- Check in the original equation.

## Reminders

```quarry-remind
- skill: The distributive property
  text: 'a(b + c) = ab + ac: 3(2x − 1) = 6x − 3.'
- skill: Like terms
  text: 'Terms with the same variable part combine: 6x − 4x = 2x.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: two steps'
  q: Solve 4x − 7 = 21.
  steps:
  - do: "4x = 28."
    because: Adding 7 to both sides undoes the subtraction of 7.
  - do: x = 7.
    because: Dividing both sides by 4 undoes the multiplication by 4.
  a: x = 7
  check: "4 · 7 − 7 = 28 − 7 = 21."
  id: college-algebra/linear-and-rational-equations/solving-a-linear-equation/ladder/rung-1-two-steps
- title: 'Rung 2: the variable on both sides'
  q: Solve 9x − 13 = 4x + 22.
  steps:
  - do: "5x − 13 = 22."
    because: Subtracting 4x from both sides leaves x-terms on the left only.
  - do: "5x = 35."
    because: Adding 13 to both sides leaves the x-term alone on the left.
  - do: x = 7.
    because: Dividing both sides by 5 leaves x alone.
  a: x = 7
  check: 'Left side: 9 · 7 − 13 = 50. Right side: 4 · 7 + 22 = 50. The sides agree.'
  id: college-algebra/linear-and-rational-equations/solving-a-linear-equation/ladder/rung-2-the-variable-on-both-sides
- title: 'Rung 3: parentheses'
  q: Solve 3(2x − 1) − 4x = 9.
  steps:
  - do: "6x − 3 − 4x = 9."
    because: 'The 3 multiplies both terms inside the parentheses: 3 · 2x = 6x and 3 · (−1) = −3.'
  - do: "2x − 3 = 9."
    because: "6x and −4x are like terms, and 6x − 4x = 2x."
  - do: "2x = 12, so x = 6."
    because: Adding 3 to both sides and then dividing both sides by 2 leaves x alone.
  a: x = 6
  check: "3(2 · 6 − 1) − 4 · 6 = 3 · 11 − 24 = 33 − 24 = 9."
  id: college-algebra/linear-and-rational-equations/solving-a-linear-equation/ladder/rung-3-parentheses
- title: 'Rung 4: decimals'
  q: Solve 0.2x + 1.5 = 0.5x − 0.6.
  steps:
  - do: "1.5 = 0.3x − 0.6."
    because: Subtracting 0.2x from both sides collects the x-terms on the right, where the coefficient stays positive.
  - do: "2.1 = 0.3x."
    because: Adding 0.6 to both sides leaves the x-term alone.
  - do: x = 7.
    because: Dividing both sides by 0.3 gives 2.1 ÷ 0.3 = 7.
  a: x = 7
  check: 'Left side: 0.2 · 7 + 1.5 = 1.4 + 1.5 = 2.9. Right side: 0.5 · 7 − 0.6 = 3.5 − 0.6 = 2.9. The sides agree.'
  id: college-algebra/linear-and-rational-equations/solving-a-linear-equation/ladder/rung-4-decimals
```

## Flash cards

```quarry-flash
- q: What is a solution of an equation?
  a: A value of the variable that makes the equation a true statement.
  id: college-algebra/linear-and-rational-equations/solving-a-linear-equation/flash/what-is-a-solution-of-an
- q: Solve 2x + 9 = 1.
  a: "2x = −8, so x = −4."
  id: college-algebra/linear-and-rational-equations/solving-a-linear-equation/flash/solve-2x-9-1
- q: Why can both sides of a linear equation not be multiplied by 0 when solving?
  a: It turns the equation into 0 = 0, which every real number satisfies. Unless the original equation was an identity, that is a different solution set, and the step cannot be undone.
  id: college-algebra/linear-and-rational-equations/solving-a-linear-equation/flash/why-can-both-sides-of-a
```
