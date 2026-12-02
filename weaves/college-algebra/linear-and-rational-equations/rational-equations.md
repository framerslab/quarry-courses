---
id: "75f9be1f-b5aa-52a3-a1d7-52c5ed324da4"
slug: rational-equations
title: Rational equations
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/linear-and-rational-equations/rational-equations
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Rational equations

## In plain words

A **rational equation** is built from fractions of polynomials and has the variable in at least one denominator, as in [[12|x]] = 3. Division by 0 has no meaning, so any value of the variable that makes a denominator 0 is ruled out before the solving starts: it is an **excluded value**. Then clear the denominators with the LCD as before and solve. If an answer turns out to be an excluded value, it is thrown away; it is called an **extraneous solution**. It is like splitting a bill among x people: [[120|x]] dollars each makes sense for 4 people or for 5, and makes no sense for 0 people.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - "1. write the excluded values"
  - "2. multiply every term by the LCD"
  - "3. solve"
  - "4. drop any excluded candidate and check the others"
caption: Solving a rational equation
```

## Why it works

The original equation has a meaning only where none of its denominators is 0: a zero denominator leaves its side undefined, and with it the equation. For every such x the LCD is a nonzero number, so multiplying both sides by it gives an equation with the same solutions among those x. The cleared equation has no denominators, so it can also be tested at the excluded values, where the original equation says nothing. A solution of the cleared equation found there, as x = 3 is for [[x|x − 3]] = [[3|x − 3]] + 2, is not a solution of the original. That is why the candidates are compared with the excluded values.

## The rule

In a rational equation, the values that make any denominator 0 are excluded. For every other value, multiplying both sides by the least common denominator gives an equation with the same solutions. So the solutions are the solutions of the cleared equation that are not excluded values.

## How to do it

1. Set each denominator equal to 0 to find the excluded values, and write them down.
2. Find the LCD: the least common multiple of the number parts, times each different variable factor that appears in a denominator (the denominators in this unit have no repeated variable factors). Multiply every term on both sides by it.
3. Solve the equation that is left.
4. Throw away any candidate that is an excluded value, and check the others in the original equation.

## Worked example

```quarry-example
title: Two hoses, one pool
q: 'One hose fills a pool in 6 hours and a second hose fills it in 3 hours, each at a steady rate. Running together, how long do they take to fill the pool? In plain words: in one hour the first fills [[1|6]] of the pool and the second [[1|3]], and together they fill 1 over the time t.'
steps:
- do: '[[1|6]] + [[1|3]] = [[1|t]], with t ≠ 0.'
  because: Each hose's share of the pool in one hour adds to the share the two fill together in one hour, which is [[1|t]] when the whole job takes t hours; t = 0 would put 0 in a denominator.
- do: t + 2t = 6.
  because: The LCD of 6, 3 and t is 6t, and multiplying every term by 6t gives 6t · [[1|6]] = t, 6t · [[1|3]] = 2t and 6t · [[1|t]] = 6.
- do: "3t = 6, so t = 2."
  because: t and 2t are like terms; dividing both sides by 3 leaves t alone, and 2 is not the excluded value 0.
a: "2 hours"
check: '[[1|6]] + [[1|3]] = [[1|6]] + [[2|6]] = [[3|6]] = [[1|2]], which is [[1|t]] at t = 2. In 2 hours the first hose fills [[2|6]] of the pool and the second [[2|3]], and [[1|3]] + [[2|3]] = 1 whole pool.'
id: college-algebra/linear-and-rational-equations/rational-equations/example
```

## The trap

Skipping the comparison with the excluded values. Clearing denominators can produce a number that makes a denominator of the original equation 0. Such a number is not a solution, however carefully the algebra after the clearing was done.

## Other ways to see it

```quarry-ways
- label: Excluded values first
  text: Set each denominator equal to 0 and solve. In [[5|x + 2]] = [[3|x]] the denominators are x + 2 and x, so x = −2 and x = 0 are excluded. Write them down before doing anything else.
- label: Clear with the LCD
  text: For the denominators in this unit, the LCD is the least common multiple of the number parts times each different variable factor. For [[2|x]] + [[1|3]] = [[5|2x]], with denominators x, 3 and 2x, it is 6x. Multiplying every term by 6x gives 12 + 2x = 15, with no fractions left.
- label: Cross-multiplying
  text: When one fraction equals one fraction, [[a|b]] = [[c|d]] with b and d not 0, multiplying both sides by bd gives ad = bc. So [[5|x + 2]] = [[3|x]] becomes 5x = 3(x + 2).
- label: An answer that does not count
  text: In [[x|x − 3]] = [[3|x − 3]] + 2, the value x = 3 is excluded. Multiplying every term by x − 3 gives x = 3 + 2(x − 3), which simplifies to x = 3. The only candidate is the excluded value, so the equation has no solution.
  visual:
    kind: note
    params:
      lines:
      - '[[x|x − 3]] = [[3|x − 3]] + 2, x ≠ 3'
      - x = 3 + 2(x − 3)
      - 'x = 3: excluded, so no solution'
    caption: The candidate is the excluded value.
```

## Common mistakes

```quarry-counter
- wrong: '[[x|x − 3]] = [[3|x − 3]] + 2 has the solution x = 3.'
  why: At x = 3 the denominators are 0, so neither side of the original equation has a value there.
  right: The equation has no solution.
- wrong: Cross-multiplying [[5|x + 2]] = [[3|x]] gives 5(x + 2) = 3x.
  why: Cross-multiplying pairs each numerator with the other side's denominator, not with its own.
  right: "5x = 3(x + 2), so x = 3."
```

## Tips

- Write the excluded values first.
- Multiply every term by the LCD.
- A candidate that is excluded is not a solution.

## Reminders

```quarry-remind
- skill: Division by zero
  text: '[[5|0]] has no value: no number times 0 gives 5.'
- skill: Clearing fractions
  text: 'Multiply every term on both sides by the LCD: [[x|2]] + 1 = 4 becomes x + 2 = 8.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: one denominator'
  q: Solve [[12|x]] = 3.
  steps:
  - do: x ≠ 0.
    because: The denominator x would be 0 at x = 0, so 0 is excluded.
  - do: "12 = 3x."
    because: Multiplying both sides by x clears the denominator.
  - do: x = 4.
    because: Dividing both sides by 3 leaves x alone, and 4 is not the excluded value.
  a: x = 4
  check: '[[12|4]] = 3.'
  id: college-algebra/linear-and-rational-equations/rational-equations/ladder/rung-1-one-denominator
- title: 'Rung 2: cross-multiply'
  q: Solve [[5|x + 2]] = [[3|x]].
  steps:
  - do: x ≠ −2 and x ≠ 0.
    because: x + 2 is 0 at x = −2, and x is 0 at x = 0.
  - do: "5x = 3(x + 2)."
    because: Multiplying both sides by x(x + 2), the LCD, leaves each numerator multiplied by the other side's denominator.
  - do: "5x = 3x + 6, so 2x = 6 and x = 3."
    because: Distributing the 3, subtracting 3x from both sides and dividing both sides by 2; 3 is not an excluded value.
  a: x = 3
  check: '[[5|3 + 2]] = [[5|5]] = 1 and [[3|3]] = 1. The sides agree.'
  id: college-algebra/linear-and-rational-equations/rational-equations/ladder/rung-2-cross-multiply
- title: 'Rung 3: an LCD with a number and a letter'
  q: Solve [[2|x]] + [[1|3]] = [[5|2x]].
  steps:
  - do: x ≠ 0.
    because: Both x and 2x are 0 at x = 0, and 3 is never 0.
  - do: "12 + 2x = 15."
    because: The LCD of x, 3 and 2x is 6x. Multiplying every term by 6x gives 6x · [[2|x]] = 12, 6x · [[1|3]] = 2x and 6x · [[5|2x]] = 15.
  - do: "2x = 3, so x = [[3|2]]."
    because: Subtracting 12 from both sides and dividing both sides by 2; [[3|2]] is not the excluded value.
  a: x = [[3|2]]
  check: 'At x = 1.5: [[2|1.5]] + [[1|3]] = [[4|3]] + [[1|3]] = [[5|3]], and [[5|2 · 1.5]] = [[5|3]]. The sides agree.'
  id: college-algebra/linear-and-rational-equations/rational-equations/ladder/rung-3-an-lcd-with-a-number-and-a-letter
- title: 'Rung 4: no solution'
  q: Solve [[x|x − 3]] = [[3|x − 3]] + 2.
  steps:
  - do: x ≠ 3.
    because: The denominator x − 3 is 0 at x = 3.
  - do: x = 3 + 2(x − 3).
    because: Multiplying every term by x − 3 clears both fractions and turns the 2 into 2(x − 3).
  - do: x = 2x − 3, so x = 3.
    because: "3 + 2x − 6 = 2x − 3; subtracting 2x from both sides gives −x = −3, and dividing both sides by −1 gives x = 3."
  - do: There is no solution.
    because: The only candidate, 3, is the excluded value, where the original equation has no meaning.
  a: no solution
  check: At x = 3 both fractions would have the denominator 0. For any other x, subtracting [[3|x − 3]] from both sides gives [[x − 3|x − 3]] = 2, which says 1 = 2, a false statement.
  id: college-algebra/linear-and-rational-equations/rational-equations/ladder/rung-4-no-solution
```

## Flash cards

```quarry-flash
- q: What are the excluded values of [[4|x − 1]] = [[2|x + 5]]?
  a: x = 1 and x = −5, where a denominator is 0.
  id: college-algebra/linear-and-rational-equations/rational-equations/flash/what-are-the-excluded-values-of
- q: What is an extraneous solution?
  a: When denominators are cleared, a solution of the cleared equation that is an excluded value of the original equation; it is not a solution of the original.
  id: college-algebra/linear-and-rational-equations/rational-equations/flash/what-is-an-extraneous-solution
- q: Solve [[10|x]] = 2.
  a: x ≠ 0; 10 = 2x, so x = 5.
  id: college-algebra/linear-and-rational-equations/rational-equations/flash/solve-10-x-2
```
