---
id: e0a352ad-bd8d-5e22-bfeb-9cfd1c23f6d0
slug: solving-a-formula-for-one-variable
title: Solving a formula for one variable
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/linear-and-rational-equations/solving-a-formula-for-one-variable
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Solving a formula for one variable

## In plain words

A formula ties several quantities together: d = rt says distance is rate times time. To **solve a formula for a variable** means to rewrite it with that variable alone on one side. Treat every other letter as if it were a known number and use the same steps as before. Dividing both sides of d = rt by r gives t = [[d|r]], which holds when r ≠ 0. It is like running a unit converter backwards: F = 1.8C + 32 turns a Celsius temperature into Fahrenheit, and the same formula solved for C turns Fahrenheit into Celsius.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - F − 32 = 1.8C
  - C = [[F − 32|1.8]]
caption: Solving F = 1.8C + 32 for C
```

## Why it works

The letters in a formula stand for numbers, so everything that keeps an equation equivalent still applies: add or subtract the same expression on both sides, provided it has a value for every allowed value of the letters, and multiply or divide both sides by the same nonzero expression. Dividing by a letter is allowed only when it is not 0, which is why the condition is written next to the answer.

## The rule

Every formula in this unit can be rewritten as M · v = N, where v is the chosen variable and the expressions M and N do not hold v. Reach that form with the equation-solving steps, every other letter treated as a known number. When M ≠ 0, v = [[N|M]], and the condition M ≠ 0 is stated with the answer. When M = 0 the formula does not fix v: every value of v that the setting allows works if N is 0 as well, and none works otherwise.

## How to do it

1. Name the variable to solve for; treat every other letter as a known number.
2. Clear fractions and remove parentheses if that brings the chosen variable into the open.
3. Collect every term that holds the chosen variable on one side; if there are two or more, factor the variable out.
4. Divide both sides by whatever multiplies the chosen variable, and state that it must be nonzero. If it is 0, the chosen variable is not fixed: every allowed value works when the other side is 0 as well, and none works otherwise.
5. Check by putting the new expression for the chosen variable back into the original formula and simplifying: the two sides should become the same for every allowed value. A set of numbers makes a quick spot check as well.

## Worked example

```quarry-example
title: Fahrenheit to Celsius
q: 'The formula F = 1.8C + 32 gives the Fahrenheit temperature F for a Celsius temperature C. Solve it for C, and find the Celsius temperature when it is 86 °F. In plain words: undo the + 32, then undo the · 1.8.'
steps:
- do: F − 32 = 1.8C.
  because: Subtracting 32 from both sides undoes the last operation done to C.
- do: C = [[F − 32|1.8]].
  because: Dividing both sides by 1.8, which is not 0, leaves C alone.
- do: 'At F = 86: C = [[86 − 32|1.8]] = [[54|1.8]] = 30.'
  because: Putting 86 in for F; 54 ÷ 1.8 = 30.
a: C = [[F − 32|1.8]]; 86 °F is 30 °C
check: Putting C = [[F − 32|1.8]] into the original formula gives 1.8 · [[F − 32|1.8]] + 32 = (F − 32) + 32 = F for every F. At C = 30 the original formula gives F = 1.8 · 30 + 32 = 54 + 32 = 86.
id: college-algebra/linear-and-rational-equations/solving-a-formula-for-one-variable/example
```

## The trap

Leaving the chosen variable on both sides. From A = P + Prt, writing P = A − Prt has not solved for P, because P still appears on the right. Factor P out of every term that holds it, then divide.

## Other ways to see it

```quarry-ways
- label: The same moves
  text: 'Solve P = 2l + 2w for w the way you would solve 16 = 10 + 2w. Subtract 2l from both sides: P − 2l = 2w. Divide both sides by 2: w = [[P − 2l|2]].'
- label: With a fraction
  text: 'To solve A = [[1|2]]bh for h when b ≠ 0, multiply both sides by 2 to clear the fraction: 2A = bh. Then divide both sides by b: h = [[2A|b]].'
- label: The variable appears twice
  text: 'In A = P + Prt, with 1 + rt ≠ 0, the letter P is in two terms. Factor it out: A = P(1 + rt). Then divide both sides by 1 + rt: P = [[A|1 + rt]].'
  visual:
    kind: note
    params:
      lines:
      - A = P + Prt
      - A = P(1 + rt)
      - P = [[A|1 + rt]]
    caption: Factor, then divide (1 + rt ≠ 0).
```

## Common mistakes

```quarry-counter
- wrong: From P = 2l + 2w, w = [[P|2]] − 2l.
  why: Dividing both sides by 2 divides every term, the 2l as well.
  right: w = [[P|2]] − l, the same as [[P − 2l|2]].
- wrong: From F = 1.8C + 32, C = [[F|1.8]] − 32.
  why: Dividing by 1.8 first has to divide the 32 as well; the usual route subtracts 32 before dividing.
  right: C = [[F − 32|1.8]].
```

## Tips

- Treat the other letters as numbers.
- If the variable appears twice, factor it out.
- State what must be nonzero.

## Reminders

```quarry-remind
- skill: Factoring out a common factor
  text: 'ab + ac = a(b + c): P + Prt = P(1 + rt).'
- skill: Dividing a sum
  text: '[[P − 2l|2]] = [[P|2]] − l: every term of the numerator is divided.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: one division'
  q: Solve d = rt for t, given that r ≠ 0.
  steps:
  - do: rt = d.
    because: 'Writing the formula with the side that holds t on the left changes nothing: an equation says the same read either way.'
  - do: t = [[d|r]].
    because: t is multiplied by r, and dividing both sides by r undoes that; the division is allowed because r ≠ 0.
  a: t = [[d|r]]
  check: Putting t = [[d|r]] into rt gives r · [[d|r]] = d, the left side of the formula. For example, r = 60 and t = 2.5 give d = 150, and [[150|60]] = 2.5 gives t back.
  id: college-algebra/linear-and-rational-equations/solving-a-formula-for-one-variable/ladder/rung-1-one-division
- title: 'Rung 2: two steps'
  q: Solve P = 2l + 2w for w.
  steps:
  - do: P − 2l = 2w.
    because: Subtracting 2l from both sides leaves the term with w alone.
  - do: w = [[P − 2l|2]].
    because: Dividing both sides by 2 leaves w alone; the whole of P − 2l is divided.
  a: w = [[P − 2l|2]]
  check: Putting w = [[P − 2l|2]] into 2l + 2w gives 2l + (P − 2l) = P, the left side of the formula. For example, l = 5 and w = 3 give P = 10 + 6 = 16, and [[16 − 10|2]] = 3 gives w back.
  id: college-algebra/linear-and-rational-equations/solving-a-formula-for-one-variable/ladder/rung-2-two-steps
- title: 'Rung 3: a fraction and a sum'
  q: The area of a trapezoid is A = [[1|2]]h(b + c), where b and c are the lengths of its parallel sides and h is its height, all positive. Solve for h.
  steps:
  - do: "2A = h(b + c)."
    because: Multiplying both sides by 2 clears the fraction [[1|2]].
  - do: h = [[2A|b + c]].
    because: h is multiplied by the sum b + c, and dividing both sides by that sum leaves h alone; the lengths b and c are positive, so the sum is not 0.
  a: h = [[2A|b + c]]
  check: Putting h = [[2A|b + c]] into [[1|2]]h(b + c) gives [[1|2]] · 2A = A, the left side of the formula. For example, b = 3, c = 5 and h = 4 give A = [[1|2]] · 4 · 8 = 16, and [[2 · 16|3 + 5]] = [[32|8]] = 4 gives h back.
  id: college-algebra/linear-and-rational-equations/solving-a-formula-for-one-variable/ladder/rung-3-a-fraction-and-a-sum
- title: 'Rung 4: the variable appears twice'
  q: Solve A = P + Prt for P, given that 1 + rt ≠ 0.
  steps:
  - do: A = P(1 + rt).
    because: Both terms on the right hold the factor P, and P · 1 + P · rt = P(1 + rt).
  - do: P = [[A|1 + rt]].
    because: P is multiplied by 1 + rt, and dividing both sides by it leaves P alone; the division is allowed because 1 + rt ≠ 0.
  a: P = [[A|1 + rt]]
  check: Putting P = [[A|1 + rt]] into P + Prt = P(1 + rt) gives [[A|1 + rt]] · (1 + rt) = A, the left side of the formula. For example, P = 1,000, r = 0.05 and t = 2 give A = 1,000 + 100 = 1,100, and [[1,100|1 + 0.1]] = [[1,100|1.1]] = 1,000 gives P back.
  id: college-algebra/linear-and-rational-equations/solving-a-formula-for-one-variable/ladder/rung-4-the-variable-appears-twice
```

## Flash cards

```quarry-flash
- q: Solve A = lw for w, given that l ≠ 0.
  a: w = [[A|l]].
  id: college-algebra/linear-and-rational-equations/solving-a-formula-for-one-variable/flash/solve-a-lw-for-w
- q: Solve y = mx + b for x, given that m ≠ 0.
  a: x = [[y − b|m]].
  id: college-algebra/linear-and-rational-equations/solving-a-formula-for-one-variable/flash/solve-y-mx-b
- q: What does it mean to solve a formula for a variable?
  a: 'To rewrite it so that the variable is given in terms of the other quantities: alone on one side and not on the other, together with any condition the rewriting needs, such as a divisor that is not 0.'
  id: college-algebra/linear-and-rational-equations/solving-a-formula-for-one-variable/flash/what-does-it-mean-to-solve
```
