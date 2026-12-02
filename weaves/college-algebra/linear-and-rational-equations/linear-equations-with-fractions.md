---
id: e57296c3-aa6b-5783-8468-121ce625e0dc
slug: linear-equations-with-fractions
title: Linear equations with fractions
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/linear-and-rational-equations/linear-equations-with-fractions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Linear equations with fractions

## In plain words

An equation such as [[x|2]] + [[x|3]] = 10 is easier once its fractions are gone. Multiply both sides by a positive whole number that every denominator divides into, and each fraction turns into a whole-number multiple. The smallest such positive number is the **least common denominator**, the LCD. Here the LCD of 2 and 3 is 6: multiplying every term by 6 gives 3x + 2x = 60, so 5x = 60 and x = 12. It is like pricing in cents when prices come in halves and quarters of a dollar: after one multiplication, every amount is a whole number.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - '[[x|2]] + [[x|3]] = 10'
  - 'multiply every term by 6: 3x + 2x = 60'
  - x = 12
caption: Clear the fractions with the LCD.
```

## Why it works

Multiplying both sides of an equation by the same nonzero number gives an equivalent equation. The LCD is a multiple of every denominator, so in each term the denominator divides into it exactly and no fraction is left. A common denominator that is not the least one works as well and leaves larger numbers.

## The rule

When the denominators of an equation are positive whole numbers, multiplying every term on both sides by their least common denominator, which is their least common multiple, gives an equivalent equation with no fractions.

## How to do it

1. Find the LCD of all the denominators.
2. Multiply every term on both sides by the LCD, putting parentheses around any numerator that has more than one term.
3. Simplify each term; the denominators divide out.
4. Solve the linear equation that is left, and check in the original equation.

## Worked example

```quarry-example
title: Clearing two fractions
q: 'Solve [[x + 1|2]] − [[x − 3|4]] = 2. In plain words: multiply every term by 4, keeping each numerator grouped.'
steps:
- do: "2(x + 1) − (x − 3) = 8."
  because: The LCD of 2 and 4 is 4. Multiplying by 4 turns the first fraction into 2(x + 1), the second into (x − 3), and the right side into 8.
- do: "2x + 2 − x + 3 = 8."
  because: 'Distributing the 2 and then the minus sign: −(x − 3) = −x + 3.'
- do: x + 5 = 8, so x = 3.
  because: "2x − x = x and 2 + 3 = 5; subtracting 5 from both sides leaves x alone."
a: x = 3
check: '[[3 + 1|2]] − [[3 − 3|4]] = [[4|2]] − [[0|4]] = 2 − 0 = 2.'
id: college-algebra/linear-and-rational-equations/linear-equations-with-fractions/example
```

## The trap

Multiplying only the fractions by the LCD. Every term on both sides has to be multiplied. For [[x|2]] + 1 = [[x|3]], multiplying by 6 gives 3x + 6 = 2x, so x = −6; writing 3x + 1 = 2x leaves the 1 unmultiplied and gives x = −1, which fails the check: −[[1|2]] + 1 = [[1|2]], while −[[1|3]] is not [[1|2]].

## Other ways to see it

```quarry-ways
- label: Finding the LCD
  text: The LCD is the smallest positive number that every denominator divides into exactly. For 4 and 6 it is 12, since 12 = 4 · 3 = 6 · 2 and no smaller positive number is a multiple of both.
- label: Every term
  text: 'Multiply each term on both sides, the ones without fractions too. For [[x|2]] + 1 = [[x|3]], multiplying by 6 gives 3x + 6 = 2x: the 1 becomes 6.'
- label: A numerator with two terms
  text: 'A fraction bar groups its numerator. In [[x + 1|2]] − [[x − 3|4]] = 2, multiplying by 4 gives 2(x + 1) − (x − 3) = 8: the minus sign applies to the whole of x − 3, so the left side is 2x + 2 − x + 3.'
  visual:
    kind: note
    params:
      lines:
      - '[[x + 1|2]] − [[x − 3|4]] = 2'
      - "2(x + 1) − (x − 3) = 8"
      - "2x + 2 − x + 3 = 8"
    caption: The fraction bar groups the numerator.
- label: Two fractions set equal
  text: When one fraction equals one fraction, as in [[x − 2|5]] = [[x + 1|3]], multiplying both sides by 15 gives 3(x − 2) = 5(x + 1). Each numerator ends up multiplied by the other side's denominator, which is called cross-multiplying.
```

## Common mistakes

```quarry-counter
- wrong: '[[x + 1|2]] − [[x − 3|4]] = 2 becomes 2(x + 1) − x − 3 = 8.'
  why: The minus sign in front of the second fraction applies to its whole numerator, x − 3.
  right: "2(x + 1) − (x − 3) = 8, which is 2x + 2 − x + 3 = 8."
- wrong: From [[x|3]] = 5, x = [[5|3]].
  why: x was divided by 3, and dividing again does not undo a division; multiplying does.
  right: x = 5 · 3 = 15.
```

## Tips

- Multiply every term by the LCD.
- Keep each numerator in parentheses.
- Check in the original equation.

## Reminders

```quarry-remind
- skill: Least common multiple
  text: 'The smallest positive number that two numbers both divide into: for 4 and 6 it is 12.'
- skill: Subtracting a group
  text: '−(x − 3) = −x + 3: the minus sign changes the sign of every term inside.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: one fraction'
  q: Solve [[x|7]] − 2 = 4.
  steps:
  - do: '[[x|7]] = 6.'
    because: Adding 2 to both sides leaves the fraction alone on the left.
  - do: x = 42.
    because: 'x was divided by 7, and multiplying both sides by 7 undoes that: 6 · 7 = 42.'
  a: x = 42
  check: '[[42|7]] − 2 = 6 − 2 = 4.'
  id: college-algebra/linear-and-rational-equations/linear-equations-with-fractions/ladder/rung-1-one-fraction
- title: 'Rung 2: two fractions'
  q: Solve [[x|4]] + [[x|6]] = 15.
  steps:
  - do: "3x + 2x = 180."
    because: The LCD of 4 and 6 is 12, and multiplying every term by 12 gives 12 · [[x|4]] = 3x, 12 · [[x|6]] = 2x and 12 · 15 = 180.
  - do: "5x = 180, so x = 36."
    because: "3x and 2x are like terms; dividing both sides by 5 leaves x alone."
  a: x = 36
  check: '[[36|4]] + [[36|6]] = 9 + 6 = 15.'
  id: college-algebra/linear-and-rational-equations/linear-equations-with-fractions/ladder/rung-2-two-fractions
- title: 'Rung 3: fractions on both sides'
  q: Solve [[3x|4]] − [[1|3]] = [[x|12]] + 5.
  steps:
  - do: "9x − 4 = x + 60."
    because: The LCD of 4, 3 and 12 is 12. Multiplying every term by 12 gives 12 · [[3x|4]] = 9x, 12 · [[1|3]] = 4, 12 · [[x|12]] = x and 12 · 5 = 60.
  - do: "8x = 64."
    because: Subtracting x from both sides and adding 4 to both sides collects the x-terms on the left and the numbers on the right.
  - do: x = 8.
    because: Dividing both sides by 8 leaves x alone.
  a: x = 8
  check: 'Left side: [[24|4]] − [[1|3]] = 6 − [[1|3]] = [[17|3]]. Right side: [[8|12]] + 5 = [[2|3]] + [[15|3]] = [[17|3]]. The sides agree.'
  id: college-algebra/linear-and-rational-equations/linear-equations-with-fractions/ladder/rung-3-fractions-on-both-sides
- title: 'Rung 4: cross-multiply'
  q: Solve [[x − 2|5]] = [[x + 1|3]].
  steps:
  - do: "3(x − 2) = 5(x + 1)."
    because: Multiplying both sides by 15, the LCD of 5 and 3, leaves each numerator multiplied by the other side's denominator.
  - do: "3x − 6 = 5x + 5."
    because: Each number outside multiplies both terms in its parentheses.
  - do: −2x = 11, so x = −[[11|2]].
    because: Subtracting 5x from both sides and adding 6 to both sides gives −2x = 11; dividing both sides by −2 gives a negative answer.
  a: x = −[[11|2]]
  check: 'At x = −5.5: [[−5.5 − 2|5]] = [[−7.5|5]] = −1.5 and [[−5.5 + 1|3]] = [[−4.5|3]] = −1.5. The sides agree.'
  id: college-algebra/linear-and-rational-equations/linear-equations-with-fractions/ladder/rung-4-cross-multiply
```

## Flash cards

```quarry-flash
- q: What is the LCD of the denominators 2, 3 and 4?
  a: "12."
  id: college-algebra/linear-and-rational-equations/linear-equations-with-fractions/flash/what-is-the-lcd-of-the
- q: Multiply every term of [[x|9]] + 4 = 7 by 9.
  a: x + 36 = 63.
  id: college-algebra/linear-and-rational-equations/linear-equations-with-fractions/flash/multiply-every-term-of-x-9
- q: Solve [[x|5]] = 4.
  a: x = 20.
  id: college-algebra/linear-and-rational-equations/linear-equations-with-fractions/flash/solve-x-5-4
```
