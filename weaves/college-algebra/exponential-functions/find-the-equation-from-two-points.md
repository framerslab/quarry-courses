---
id: "0864c0ba-a10f-5a5b-8797-2ffc30d0c11f"
slug: find-the-equation-from-two-points
title: Find the equation from two points
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-functions/find-the-equation-from-two-points
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Find the equation from two points

## In plain words

Suppose you know a plant was 5 cm tall when you started watching and 45 cm tall two weeks later, and you know it grows exponentially. That is enough to rebuild its whole function. It works like a photocopier set to enlarge by the same factor each time: compare the first copy with the third and you know what two enlargements did, so you know one. The first point, at time 0, hands you the starting amount a directly. The second point tells you what two steps of growth multiplied by, and from that you find the factor for one step. When neither point is at x = 0, divide one output by the other: the a cancels, and what is left is b raised to the number of steps between them.

## Picture

```quarry-visual
kind: graph
params:
  fn: exp
  base: 2
  a: 3
  xr:
  - -1
  - 6
  yr:
  - -5
  - 100
  points:
  - - 2
    - 12
    - (2, 12)
  - - 5
    - 96
    - (5, 96)
caption: f(x) = 3 · 2^{x} passes through both given points, (2, 12) and (5, 96).
```

![The graph of y = 3·2^x for x from −1 to 6.](./assets/diagrams/find-the-equation-from-two-points-picture-1.svg)

## Why it works

For f(x) = a · b^{x} and inputs x_{1} < x_{2}, the later output divided by the earlier one is [[a · b^{x_{2}}|a · b^{x_{1}}]] = b^{x_{2} − x_{1}}, because a cancels and dividing powers of the same base subtracts the exponents. So that ratio is b to the power of the distance between the inputs, and a root finds b. Then either point gives a.

## The rule

Two points whose inputs satisfy x_{1} < x_{2}, and whose outputs are not zero, share one sign and differ, lie on exactly one exponential function y = a · b^{x}. Its factor is the positive b with b^{x_{2} − x_{1}} equal to the later output over the earlier one, [[y_{2}|y_{1}]]; its starting amount is a = [[y_{1}|b^{x_{1}}]].

## How to do it

1. If one point has x = 0, its output is a.
2. Divide the later output by the earlier one.
3. Set that ratio equal to b raised to the difference d of the inputs: b^{d} = the ratio.
4. For a whole-number d, take the matching root (a square root for 2, a cube root for 3) and keep the positive value; for any other d, b = (the ratio)^{[[1|d]]} on a calculator's power key.
5. Put b and one point into y = a · b^{x} and solve for a.
6. Check that the other point fits.

## Worked example

```quarry-example
title: Two points, neither at zero
q: 'An exponential function passes through (2, 12) and (5, 96). Find f(x) = a · b^{x}. In plain words: find the starting amount and the factor from the two points.'
steps:
- do: 'Divide the outputs: [[96|12]] = 8.'
  because: The a cancels in the ratio, leaving b^{5 − 2}.
- do: b³ = 8.
  because: The inputs are 3 apart, so the ratio is b to the power 3.
- do: b = ∛8 = 2.
  because: The cube root undoes the cube; 2 · 2 · 2 = 8.
- do: "12 = a · 2², so 12 = 4a and a = 3."
  because: Put the point (2, 12) and b = 2 into y = a · b^{x} and divide by 4.
a: f(x) = 3 · 2^{x}
check: 'f(5) = 3 · 32 = 96 and f(2) = 3 · 4 = 12: both points fit.'
id: college-algebra/exponential-functions/find-the-equation-from-two-points/example
```

## The trap

Dividing the ratio by the number of steps instead of taking a root. If b³ = 8, then b = 2, not [[8|3]]. When the unknown is the number multiplied in again and again, a root finds it; dividing by the number of steps does not.

## Common mistakes

```quarry-counter
- wrong: b³ = 8, so b = [[8|3]].
  why: Dividing by 3 undoes multiplying by 3, but b³ means b · b · b. ([[8|3]])³ is about 19, not 8.
  right: b = ∛8 = 2.
- wrong: b² = 9, so b = −3 or 3.
  why: Both square to 9, but a growth factor must be positive.
  right: b = 3.
```

## Tips

- A point at x = 0 gives a for free.
- Later output ÷ earlier output = b^{(steps between)}.
- Always check both points at the end.

## Reminders

```quarry-remind
- skill: Dividing powers of the same base
  text: '[[b⁵|b²]] = b^{5 − 2} = b³: subtract the exponents.'
- skill: Roots undo powers
  text: If b³ = 8 then b = ∛8 = 2, because 2³ = 8.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: one point at zero'
  q: An exponential function passes through (0, 5) and (2, 45). Find it.
  steps:
  - do: a = 5.
    because: The output at x = 0 is the starting amount.
  - do: "5 · b² = 45, so b² = 9."
    because: Put in the second point and divide by 5.
  - do: b = 3.
    because: b is positive, so the root −3 is not used.
  a: f(x) = 5 · 3^{x}
  check: 'f(0) = 5 · 1 = 5 and f(2) = 5 · 9 = 45: both points fit.'
  id: college-algebra/exponential-functions/find-the-equation-from-two-points/ladder/rung-1-one-point-at-zero
- title: 'Rung 2: decay from two points'
  q: Find the exponential function through (1, 80) and (3, 20).
  steps:
  - do: '[[20|80]] = [[1|4]] = b².'
    because: The inputs are 2 apart.
  - do: b = [[1|2]].
    because: The positive square root of [[1|4]].
  - do: "80 = a · [[1|2]], so a = 160."
    because: Put in (1, 80) and multiply by 2.
  a: f(x) = 160 · ([[1|2]])^{x}
  check: 'f(1) = 160 · [[1|2]] = 80 and f(3) = 160 · [[1|8]] = 20: both points fit.'
  id: college-algebra/exponential-functions/find-the-equation-from-two-points/ladder/rung-2-decay-from-two-points
- title: 'Rung 3: from a story'
  q: A culture has 300 bacteria at noon and 2,400 at 3 p.m. Assuming exponential growth, how many does it have at 2 p.m.?
  steps:
  - do: 'Let t be hours after noon: the points are (0, 300) and (3, 2,400).'
    because: Measuring time from noon puts one point at t = 0.
  - do: "300 · b³ = 2,400, so b³ = 8 and b = 2."
    because: Divide by 300 and take the cube root.
  - do: N(2) = 300 · 2² = 1,200.
    because: "2 p.m. is t = 2."
  a: "1,200 bacteria"
  check: From 1,200 one more hour doubles it to 2,400, the 3 p.m. count.
  id: college-algebra/exponential-functions/find-the-equation-from-two-points/ladder/rung-3-from-a-story
- title: 'Rung 4: a fourth root'
  q: Find the exponential function through (0, 2) and (4, 162).
  steps:
  - do: a = 2.
    because: The point at x = 0.
  - do: "2 · b⁴ = 162, so b⁴ = 81."
    because: Divide by 2.
  - do: b = 3, because 3⁴ = 81.
    because: The positive fourth root; −3 is not a growth factor.
  a: f(x) = 2 · 3^{x}
  check: 'f(0) = 2 · 1 = 2 and f(4) = 2 · 81 = 162: both points fit.'
  id: college-algebra/exponential-functions/find-the-equation-from-two-points/ladder/rung-4-a-fourth-root
```

## Flash cards

```quarry-flash
- q: An exponential function passes through (0, 7). What is a?
  a: "7: the output at x = 0 is the starting amount."
  id: college-algebra/exponential-functions/find-the-equation-from-two-points/flash/an-exponential-function-passes-through-0
- q: Two points are 3 apart in x, and the later output divided by the earlier one is 27. What is b?
  a: "3, because b³ = 27 and 3³ = 27."
  id: college-algebra/exponential-functions/find-the-equation-from-two-points/flash/two-points-are-3-apart-in
```
