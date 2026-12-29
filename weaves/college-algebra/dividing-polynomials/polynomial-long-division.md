---
id: fb161de8-2b2b-531c-a2cf-6979b651f5ec
slug: polynomial-long-division
title: Polynomial long division
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/dividing-polynomials/polynomial-long-division
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Polynomial long division

## In plain words

**The big picture.** Use long division to find a polynomial quotient and remainder. Each round multiplies the divisor and subtracts to cancel the highest power. Repeat until the remainder has lower degree than the divisor. Next, use the quotient and remainder to check your division.

Polynomial long division shares a polynomial one power at a time, largest first. Think of sorting a pile of coins by value before sharing it. The **dividend** is what you divide. The **divisor** is what you divide by. The **quotient** records the shares. The **remainder** is what cannot make another polynomial share.

## Picture

```quarry-visual
kind: area
params:
  rows:
  - x
  - "2"
  cols:
  - x
  - "3"
  cells:
  - - x²
    - "3x"
  - - "2x"
    - "6"
caption: Dividing the area x² + 5x + 6 by the side x + 2 gives the other side x + 3.
```

![Dividing the area x² + 5x + 6 by the side x + 2 gives the other side x + 3.](./assets/diagrams/polynomial-long-division-picture-1.svg)

## Why it works

Each round cancels the leading term. Divide the leading terms to choose a quotient term. Multiply it by the whole divisor, then subtract. The highest power disappears. Bring down the next term and repeat. When all terms are down, stop at zero or a degree below the divisor. Continuing would put x in a denominator instead of giving a polynomial quotient.

## The rule

Divide, multiply, subtract, bring down. Write powers in descending order with zero placeholders. Stop only when every term is down and the remainder is zero or has lower degree than the divisor.

## How to do it

1. Use the descending-powers rule to line up 2x² − 5x − 1 and x − 3. Every power is present, so no zero placeholder is needed; matching powers keeps subtraction in the right columns.
2. Use the divide step: 2x² ÷ x = 2x. Write 2x in the quotient because multiplying x by 2x will cancel the dividend’s highest power.
3. Use the multiply step on the whole divisor: 2x(x − 3) = 2x² − 6x. The distributive rule includes both terms because the quotient counts copies of the whole divisor.
4. Use the subtract step: (2x² − 5x) − (2x² − 6x) = x. Change both signs in the row being subtracted; −5x + 6x = x. Bring down −1 to use the next dividend term, giving x − 1.
5. Repeat divide, multiply, subtract: x ÷ x = 1, so add 1 to the quotient. Multiply 1(x − 3) = x − 3. Subtract (x − 1) − (x − 3) = 2 because −1 + 3 = 2.
6. Use the stopping rule: every term is down and the remainder 2 has degree 0, below the divisor’s degree 1. Stop with quotient 2x + 1 and remainder 2.
7. Check with dividend = divisor × quotient + remainder: (x − 3)(2x + 1) + 2 = 2x² + x − 6x − 3 + 2 = 2x² − 5x − 1. Rebuilding every term confirms the division.

## Table

```quarry-table
head:
- Move
- 'Numbers: 156 ÷ 12'
- 'Polynomials: (x² + 5x + 6) ÷ (x + 2)'
rows:
- - Divide
  - "12 goes into 15 one time. Write 1 on top."
  - x² ÷ x = x. Write x on top.
- - Multiply
  - "1 × 12 = 12"
  - x(x + 2) = x² + 2x
- - Subtract
  - "15 − 12 = 3"
  - (x² + 5x) − (x² + 2x) = 3x
- - Bring down
  - 'Bring down the 6: you have 36.'
  - 'Bring down + 6: you have 3x + 6.'
- - Divide
  - "12 goes into 36 three times. Write 3 on top."
  - "3x ÷ x = 3. Write + 3 on top."
- - Multiply and subtract
  - "3 × 12 = 36, and 36 − 36 = 0"
  - "3(x + 2) = 3x + 6, and (3x + 6) − (3x + 6) = 0"
- - Read the answer
  - Quotient 13, remainder 0
  - Quotient x + 3, remainder 0
```

## Worked example

```quarry-example
title: A full division with a minus sign in the divisor
q: Divide (2x² − 5x − 1) ÷ (x − 3). Give the quotient and the remainder.
steps:
- do: Identify dividend 2x² − 5x − 1 and divisor x − 3.
  because: The dividend goes under the bar, the divisor to the left, and the quotient on top.
- do: Set up x − 3 ) 2x² − 5x − 1. All powers are present and in order.
  because: Each power needs its own column, so that like terms sit under like terms when you subtract.
- do: 'Divide: 2x² ÷ x = 2x. Write 2x on the top line, above the x term.'
  because: Multiplying x by 2x produces the leading term to cancel.
- do: 'Multiply: 2x(x − 3) = 2x² − 6x. Write it under 2x² − 5x.'
  because: Each quotient term multiplies the whole divisor.
- do: 'Subtract: (2x² − 5x) − (2x² − 6x). Change both signs of the product and add: 2x² − 5x − 2x² + 6x = x.'
  because: Subtracting a whole expression flips every sign in it. The 2x² terms cancel, as planned, and −5x + 6x = x.
- do: Bring down the −1. You now have x − 1.
  because: The constant term joins the leftover from this round.
- do: The leftover x − 1 and divisor x − 3 both have degree 1. Divide again.
  because: You stop only when the degree of what is left is lower than the degree of the divisor.
- do: 'Divide: x ÷ x = 1. Write + 1 on the top line. The top line now reads 2x + 1.'
  because: "1 times x gives x, the leading term you want to cancel now."
- do: 'Multiply: 1(x − 3) = x − 3. Write it under x − 1.'
  because: Again the new piece multiplies the whole divisor.
- do: 'Subtract: (x − 1) − (x − 3) = x − 1 − x + 3 = 2.'
  because: The x terms cancel. Subtracting −3 is the same as adding 3, and −1 + 3 = 2.
- do: 'Compare degrees: 2 is a plain number, so its degree is 0, which is lower than 1. Nothing is left to bring down. Stop.'
  because: x does not go into a plain number without putting x in the bottom of a fraction.
- do: 'Read the answer: the top line 2x + 1 is the quotient, and the 2 at the bottom is the remainder.'
  because: The top collects the quotient terms; the bottom holds the leftover.
a: |-
  Quotient: 2x + 1
  Remainder: 2
check: 'Multiply back: (x − 3)(2x + 1) + 2 = 2x² − 5x − 1. The remainder 2 has degree 0, below the divisor''s degree 1. Spot check at x = 10: the dividend is 200 − 50 − 1 = 149, the divisor is 7, the quotient is 21, and 7 × 21 + 2 = 149.'
visual:
  kind: note
  params:
    lines:
    - x − 3 ) 2x² − 5x − 1
    - 'Round 1: 2x² ÷ x = 2x'
    - "2x(x − 3) = 2x² − 6x"
    - (2x² − 5x) − (2x² − 6x) = x
    - 'Round 2: x ÷ x = 1'
    - "1(x − 3) = x − 3"
    - (x − 1) − (x − 3) = 2
    - Quotient 2x + 1, remainder 2
  caption: 'Notice that each round has the same three lines: divide, multiply, subtract.'
id: college-algebra/dividing-polynomials/polynomial-long-division/example
asks: Find the quotient and remainder when dividing by x − 3.
plan: Align powers, then divide, multiply, subtract and bring down. Finish by multiplying back.
```

## The trap

Wrong: change only the first sign when subtracting a row. Right: change every sign, then add.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: Picture a rectangle whose area is x² + 5x + 6 and whose height is x + 2. Division asks for the width. Fill the rectangle one cell at a time. The x² cell needs width x, because x · x = x². That width also forces a 2x cell underneath it. The dividend has 5x in all, so 3x is still missing, and the top row needs a 3x cell, which means a second width of 3. That forces a 6 underneath, and 6 is exactly what the dividend has. The width is x + 3 with nothing left over.
  visual:
    kind: area
    params:
      rows:
      - x
      - "2"
      cols:
      - x
      - "3"
      cells:
      - - x²
        - "3x"
      - - "2x"
        - "6"
    caption: Notice that the height x + 2 is the divisor, the width x + 3 is the quotient, and the four cells add up to the dividend.
- label: As a story
  text: You are dealing a stack of bills to a group. You deal the largest bills first, because they settle the most at once. After each deal you count what you handed out and subtract it from the stack. Then you move to the next size of bill. You stop when what is left in your hand is too small to go around. In a polynomial, the largest bills are the highest power of x, the amount dealt each round is one term of the quotient, and what stays in your hand is the remainder.
- label: With small numbers
  text: 'Put x = 10 and a polynomial becomes an ordinary number. Then x² + 5x + 6 is 100 + 50 + 6 = 156, and x + 2 is 12. Long division gives 156 ÷ 12 = 13, and 13 is x + 3 with x = 10. The moves match one for one: 12 into 15 goes 1 time, the way x goes into x² x times. Polynomial long division is the division you already do, with x holding the place that 10 holds.'
- label: As a rule of thumb
  text: 'Only the leading terms decide what goes on top. Everything else follows from four words: divide, multiply, subtract, bring down. A common memory line is Dad, Mom, Sister, Brother: the first letters are D, M, S, B. If the leading term does not cancel after a subtraction, something went wrong in that round.'
- label: Why it must end
  text: 'Every round with a nonzero term on top cancels the leading term, so the degree of what is left drops by at least 1. Start with degree 3 and a divisor of degree 1: after at most three rounds what is left is a plain number, possibly 0, with no x in it. That is below the divisor''s degree 1, so the rounds stop there. A degree that drops every round cannot keep dropping forever. It always ends with a quotient and a remainder.'
```

## Ways to say and write it

```quarry-forms
words: 'Say: x squared plus five x plus six, divided by x plus two. You can also say: how many times does x plus two go into x squared plus five x plus six.'
sentence: Dividing the dividend x² + 5x + 6 by the divisor x + 2 gives the quotient x + 3 and the remainder 0.
math:
- (x² + 5x + 6) ÷ (x + 2)
- '[[x² + 5x + 6|x + 2]]'
- x + 2 ) x² + 5x + 6
analogy: 'Dealing a stack of bills to a group: largest bills first, then the next size, until what is left is too small to go around.'
visual:
  kind: machine
  params:
    input: x² + 5x + 6
    rule: divide by x + 2
    output: quotient x + 3, remainder 0
  caption: 'Notice that one division gives two results: a quotient and a remainder.'
```

## Strategy

```quarry-strategy
title: 'What it asks: find a quotient and a remainder'
steps:
- 'Prepare the columns: descending powers, with zeros for gaps.'
- Divide the first terms to choose the next quotient term.
- Multiply that term by the whole divisor and subtract the whole product.
- Bring down one term. If the leading power is too small, keep a zero quotient place and bring down the next.
- Stop when every term is down and the remainder is zero or has lower degree than the divisor.
- Multiply back and add the remainder to check every coefficient.
```

## Common mistakes

```quarry-counter
- wrong: In the subtract move, writing (2x² − 5x) − (2x² − 6x) = −11x.
  why: Only the first sign of the product was changed. The minus sign in front applies to the whole product, so −6x becomes + 6x.
  right: 'Change every sign, then add: 2x² − 5x − 2x² + 6x = x.'
- wrong: 'Matching first with first and last with last: for (x² + 2x − 9) ÷ (x − 1), saying x² ÷ x = x and −9 ÷ −1 = 9, so the answer is x + 9.'
  why: 'Division does not go term by term through the divisor. Multiplying back shows it: (x − 1)(x + 9) = x² + 8x − 9, which is not the dividend.'
  right: Run the four moves. The quotient is x + 3 and the remainder is −6, and (x − 1)(x + 3) − 6 = x² + 2x − 9.
- wrong: Dividing x³ − 7x + 10 by x + 3 without a 0x² term, so that −7x is written under the 3x² of the first product and the two are subtracted.
  why: "3x² and −7x are not like terms. Subtracting them as if they were gives a wrong line, and every later round inherits the error."
  right: Write the dividend as x³ + 0x² − 7x + 10 first. Then 0x² − 3x² = −3x², and the columns stay lined up.
- wrong: Stopping at x − 1 in (2x² − 5x − 1) ÷ (x − 3) because 3 is bigger than 1, so x − 3 seems not to fit into x − 1.
  why: The stop test compares degrees, not the sizes of the numbers. x − 1 has degree 1, the same as the divisor, so one more round is possible.
  right: 'Go on: x ÷ x = 1, 1(x − 3) = x − 3, and (x − 1) − (x − 3) = 2. Now the degree is 0 and you stop with remainder 2.'
- wrong: Stopping at x + 3 in (2x² + 5x + 3) ÷ (2x + 4) because x ÷ 2x is not a whole number.
  why: The stop test looks only at the degree. A quotient may have fractions as its numbers, as long as x never lands in the bottom of a fraction.
  right: x ÷ 2x = [[1|2]]. Then [[1|2]](2x + 4) = x + 2, and (x + 3) − (x + 2) = 1. The quotient is x + [[1|2]] and the remainder is 1.
```

## Tips

- Trick: rewrite subtraction as addition of the opposite row. This changes every sign in one move.
- After each subtraction, the leading term must disappear. If it remains, recheck that round.
- Keep each power in its own column, including zero coefficients.
- For a dividend of at least the divisor's degree, subtract the degrees to predict the quotient's degree.
- A value of x can catch a slip. Multiplying back checks the whole polynomial.

## Reminders

```quarry-remind
- skill: The four names
  text: In 1,734 ÷ 12 = 144 remainder 6, the dividend is 1,734, the divisor is 12, the quotient is 144 and the remainder is 6.
- skill: Leading term and degree
  text: The leading term is the term with the highest power of x, and that power is the degree. In 2x² − 5x − 1 the leading term is 2x² and the degree is 2. A plain number such as 7 has degree 0.
- skill: Dividing one term by another
  text: 'Divide the numbers and subtract the exponents: 6x³ ÷ 2x = 3x², because 6 ÷ 2 = 3 and 3 − 1 = 2. Also x ÷ x = 1.'
- skill: Subtracting a polynomial
  text: 'Change the sign of every term, then add: (3x − 9) − (3x − 3) = 3x − 9 − 3x + 3 = −6.'
- skill: Subtracting a negative
  text: 'Subtracting a negative number is adding its positive: 5 − (−2) = 5 + 2 = 7.'
- skill: Like terms
  text: 'Only terms with the same power of x combine: −5x + 6x = x, but 3x² and −7x stay separate.'
- skill: Zeros for missing powers
  text: 'Write a 0 term for each missing power: x³ − 7x + 10 becomes x³ + 0x² − 7x + 10.'
- skill: Multiplying by a binomial
  text: 'Each term times each term, then collect like terms: (x − 3)(2x + 1) = 2x² + x − 6x − 3 = 2x² − 5x − 3.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: all plus signs, comes out even'
  q: Divide (x² + 7x + 12) ÷ (x + 3).
  steps:
  - do: 'Say what is asked: the dividend is x² + 7x + 12 and the divisor is x + 3. Find the quotient and the remainder. The dividend is in descending powers with no power missing.'
    because: Columns for x², x and the plain number keep like terms together.
  - do: 'Divide: x² ÷ x = x. Write x on top.'
    because: x times x gives x², the leading term you want to cancel.
  - do: 'Multiply: x(x + 3) = x² + 3x.'
    because: The new piece multiplies the whole divisor, not only its first term.
  - do: 'Subtract: (x² + 7x) − (x² + 3x) = 4x. Bring down + 12 to get 4x + 12.'
    because: The x² terms cancel and 7x − 3x = 4x. The 12 has not been used yet.
  - do: 'Compare degrees: 4x + 12 has degree 1, the same as the divisor, so go again. Divide: 4x ÷ x = 4. Write + 4 on top.'
    because: The degree is not lower yet, and 4 times x gives 4x.
  - do: 'Multiply: 4(x + 3) = 4x + 12. Subtract: (4x + 12) − (4x + 12) = 0.'
    because: The product matches what you have exactly, so nothing is left.
  - do: Stop. The top line is x + 4 and what is left is 0.
    because: Nothing is left and nothing remains to bring down. A remainder of 0 means the division comes out even, the way 36 ÷ 12 does.
  a: |-
    Quotient: x + 4
    Remainder: 0
  check: 'Multiply back: (x + 3)(x + 4) = x² + 4x + 3x + 12 = x² + 7x + 12, the dividend. With x = 10 it reads 182 ÷ 13 = 14, and 13 × 14 = 182.'
  visual:
    kind: area
    params:
      rows:
      - x
      - "3"
      cols:
      - x
      - "4"
      cells:
      - - x²
        - "4x"
      - - "3x"
        - "12"
    caption: Notice that the divisor x + 3 is the height, the quotient x + 4 is the width, and the cells add up to x² + 7x + 12.
  id: college-algebra/dividing-polynomials/polynomial-long-division/ladder/rung-1-all-plus-signs-comes-out-even
  asks: Find the quotient and remainder.
  plan: Align the powers and run the four moves. A zero remainder means an exact division.
- title: 'Rung 2: a minus sign in the divisor and a negative remainder'
  q: Divide (x² + 2x − 9) ÷ (x − 1).
  steps:
  - do: 'Say what is asked: split the dividend x² + 2x − 9 by the divisor x − 1, and report the quotient and the remainder. The powers are in order and none is missing.'
    because: The setup is x − 1 ) x² + 2x − 9.
  - do: 'Divide: x² ÷ x = x. Write x on top.'
    because: x times x gives the leading term x².
  - do: 'Multiply: x(x − 1) = x² − x.'
    because: Both terms of the divisor get multiplied, so the −1 becomes −x.
  - do: 'Subtract: (x² + 2x) − (x² − x) = x² + 2x − x² + x = 3x. Bring down −9 to get 3x − 9.'
    because: Changing every sign turns −x into + x, so 2x + x = 3x.
  - do: 'Compare degrees: 3x − 9 has degree 1, not lower than the divisor. Divide: 3x ÷ x = 3. Write + 3 on top.'
    because: "3 times x gives 3x."
  - do: 'Multiply: 3(x − 1) = 3x − 3. Subtract: (3x − 9) − (3x − 3) = −9 + 3 = −6.'
    because: The 3x terms cancel, and subtracting −3 is adding 3.
  - do: Stop. −6 is a plain number, degree 0, lower than degree 1.
    because: A remainder may be negative. What matters is its degree, not its sign.
  a: |-
    Quotient: x + 3
    Remainder: −6
  check: 'Multiply back: (x − 1)(x + 3) = x² + 3x − x − 3 = x² + 2x − 3. Add the remainder −6: x² + 2x − 9, the dividend. With x = 2: the dividend is 4 + 4 − 9 = −1, the divisor is 1, the quotient is 5, and 1 × 5 + (−6) = −1.'
  id: college-algebra/dividing-polynomials/polynomial-long-division/ladder/rung-2-a-minus-sign-in-the-divisor-and-a-negative-remainder
  asks: Find the quotient and remainder.
  plan: Subtract each whole product, keeping its signs. A remainder can be negative.
- title: 'Rung 3: a cubic, so three rounds'
  q: Divide (x³ − 4x² + x + 10) ÷ (x − 3).
  steps:
  - do: 'Say what is asked: the dividend is x³ − 4x² + x + 10, the divisor is x − 3. Find the quotient and the remainder. The powers run x³, x², x, number, with none missing.'
    because: A dividend of degree 3 and a divisor of degree 1 means a quotient that starts with x², so expect three rounds.
  - do: 'Round 1. Divide: x³ ÷ x = x². Multiply: x²(x − 3) = x³ − 3x². Subtract: (x³ − 4x²) − (x³ − 3x²) = −4x² + 3x² = −x².'
    because: x³ cancels. Subtracting −3x² means adding 3x².
  - do: Bring down + x. You have −x² + x. Its degree is 2, so go on.
    because: Degree 2 is higher than the degree of the divisor.
  - do: 'Round 2. Divide: −x² ÷ x = −x. Write − x on top. Multiply: −x(x − 3) = −x² + 3x. Subtract: (−x² + x) − (−x² + 3x) = x − 3x = −2x.'
    because: A negative times −3 gives + 3x. Then −x² cancels and x − 3x = −2x.
  - do: Bring down + 10. You have −2x + 10. Its degree is 1, so go on.
    because: Degree 1 is equal to the degree of the divisor, not lower.
  - do: 'Round 3. Divide: −2x ÷ x = −2. Write − 2 on top. Multiply: −2(x − 3) = −2x + 6. Subtract: (−2x + 10) − (−2x + 6) = 10 − 6 = 4.'
    because: −2x cancels and the plain numbers give 4.
  - do: Stop. 4 has degree 0. The top line reads x² − x − 2.
    because: The degree of what is left is lower than the degree of the divisor, and nothing remains to bring down.
  a: |-
    Quotient: x² − x − 2
    Remainder: 4
  check: 'Multiply back: (x − 3)(x² − x − 2) = x³ − x² − 2x − 3x² + 3x + 6 = x³ − 4x² + x + 6. Add the remainder 4: x³ − 4x² + x + 10, the dividend. With x = 1: the dividend is 1 − 4 + 1 + 10 = 8, the divisor is −2, the quotient is 1 − 1 − 2 = −2, and (−2)(−2) + 4 = 8.'
  id: college-algebra/dividing-polynomials/polynomial-long-division/ladder/rung-3-a-cubic-so-three-rounds
  asks: Find the quotient and remainder.
  plan: Run long division one column at a time, then multiply back.
- title: 'Rung 4: the divisor starts with 2x'
  q: Divide (6x³ + x² − 5x + 5) ÷ (2x + 1).
  steps:
  - do: 'Say what is asked: the dividend is 6x³ + x² − 5x + 5, the divisor is 2x + 1. Find the quotient and the remainder. The powers are in order, none missing.'
    because: The leading term of the divisor is now 2x, so every divide move divides by 2x, number and letter both.
  - do: 'Round 1. Divide: 6x³ ÷ 2x = 3x². Multiply: 3x²(2x + 1) = 6x³ + 3x². Subtract: (6x³ + x²) − (6x³ + 3x²) = x² − 3x² = −2x².'
    because: "6 ÷ 2 = 3 and x³ ÷ x = x². Then 6x³ cancels."
  - do: Bring down −5x. You have −2x² − 5x.
    because: Degree 2 is higher than degree 1, so another round is needed.
  - do: 'Round 2. Divide: −2x² ÷ 2x = −x. Multiply: −x(2x + 1) = −2x² − x. Subtract: (−2x² − 5x) − (−2x² − x) = −5x + x = −4x.'
    because: Subtracting −x means adding x, and −5x + x = −4x.
  - do: Bring down + 5. You have −4x + 5.
    because: Degree 1 is equal to the degree of the divisor, so one more round.
  - do: 'Round 3. Divide: −4x ÷ 2x = −2. Multiply: −2(2x + 1) = −4x − 2. Subtract: (−4x + 5) − (−4x − 2) = 5 + 2 = 7.'
    because: Subtracting −2 means adding 2.
  - do: Stop. 7 has degree 0. The top line reads 3x² − x − 2.
    because: The degree of what is left is lower than the degree of the divisor.
  a: |-
    Quotient: 3x² − x − 2
    Remainder: 7
  check: 'Multiply back: (2x + 1)(3x² − x − 2) = 6x³ − 2x² − 4x + 3x² − x − 2 = 6x³ + x² − 5x − 2. Add the remainder 7: 6x³ + x² − 5x + 5, the dividend. With x = 2: the dividend is 48 + 4 − 10 + 5 = 47, the divisor is 5, the quotient is 12 − 2 − 2 = 8, and 5 × 8 + 7 = 47.'
  id: college-algebra/dividing-polynomials/polynomial-long-division/ladder/rung-4-the-divisor-starts-with-2x
  asks: Find the quotient and remainder.
  plan: Divide the leading coefficients as well as the powers. Multiply by the whole divisor.
- title: 'Rung 5: a missing power in the dividend'
  q: Divide (x³ − 7x + 10) ÷ (x + 3).
  steps:
  - do: 'Say what is asked: the dividend is x³ − 7x + 10, the divisor is x + 3. Find the quotient and the remainder. The dividend has no x² term, so rewrite it as x³ + 0x² − 7x + 10.'
    because: The 0x² holds the x² column open. Without it, −7x would sit under an x² term and unlike terms would be subtracted.
  - do: 'Round 1. Divide: x³ ÷ x = x². Multiply: x²(x + 3) = x³ + 3x². Subtract: (x³ + 0x²) − (x³ + 3x²) = −3x².'
    because: 'This is where the placeholder earns its keep: 0x² − 3x² = −3x².'
  - do: Bring down −7x. You have −3x² − 7x.
    because: Degree 2, so go on.
  - do: 'Round 2. Divide: −3x² ÷ x = −3x. Multiply: −3x(x + 3) = −3x² − 9x. Subtract: (−3x² − 7x) − (−3x² − 9x) = −7x + 9x = 2x.'
    because: Subtracting −9x means adding 9x.
  - do: Bring down + 10. You have 2x + 10.
    because: Degree 1, equal to the degree of the divisor, so one more round.
  - do: 'Round 3. Divide: 2x ÷ x = 2. Multiply: 2(x + 3) = 2x + 6. Subtract: (2x + 10) − (2x + 6) = 4.'
    because: "2x cancels and 10 − 6 = 4."
  - do: Stop. 4 has degree 0. The top line reads x² − 3x + 2.
    because: The degree of what is left is lower than the degree of the divisor.
  a: |-
    Quotient: x² − 3x + 2
    Remainder: 4
  check: 'Multiply back: (x + 3)(x² − 3x + 2) = x³ − 3x² + 2x + 3x² − 9x + 6 = x³ − 7x + 6. Add the remainder 4: x³ − 7x + 10, the dividend. With x = 3: the dividend is 27 − 21 + 10 = 16, the divisor is 6, the quotient is 9 − 9 + 2 = 2, and 6 × 2 + 4 = 16.'
  id: college-algebra/dividing-polynomials/polynomial-long-division/ladder/rung-5-a-missing-power-in-the-dividend
  asks: Find the quotient and remainder.
  plan: Insert the missing zero coefficient, then keep each power in its column.
- title: 'Rung 6: degree 4, a missing power, and a zero that shows up in the quotient'
  q: Divide (4x^{4} − 9x² + 6x − 3) ÷ (2x − 3).
  steps:
  - do: 'Say what is asked: the dividend is 4x^{4} − 9x² + 6x − 3, the divisor is 2x − 3. Find the quotient and the remainder. The x³ term is missing, so rewrite the dividend as 4x^{4} + 0x³ − 9x² + 6x − 3.'
    because: Every power from x^{4} down to the plain number needs its own column.
  - do: 'Round 1. Divide: 4x^{4} ÷ 2x = 2x³. Multiply: 2x³(2x − 3) = 4x^{4} − 6x³. Subtract: (4x^{4} + 0x³) − (4x^{4} − 6x³) = 6x³.'
    because: Subtracting −6x³ means adding 6x³ to the 0x³ placeholder.
  - do: Bring down −9x². You have 6x³ − 9x².
    because: Degree 3, so go on.
  - do: 'Round 2. Divide: 6x³ ÷ 2x = 3x². Multiply: 3x²(2x − 3) = 6x³ − 9x². Subtract: (6x³ − 9x²) − (6x³ − 9x²) = 0, which you can write as 0x².'
    because: The product matched both terms, so both cancel. That is allowed. It does not mean the division is over.
  - do: Bring down + 6x. You have 0x² + 6x, which is 6x.
    because: The plain number −3 is still unused, so the division continues.
  - do: 'Round 3. The x² column of what you have holds 0, so the x column of the quotient gets 0: write + 0x on top. There is nothing to subtract, and you still have 6x. Bring down −3 to get 6x − 3.'
    because: Writing 0x fills the x column of the quotient, so the next number lands in the number column. If every power on top is labelled, you may skip it and go straight to 6x ÷ 2x.
  - do: 'Round 4. Divide: 6x ÷ 2x = 3. Write + 3 on top. Multiply: 3(2x − 3) = 6x − 9. Subtract: (6x − 3) − (6x − 9) = −3 + 9 = 6.'
    because: Subtracting −9 means adding 9.
  - do: Stop. 6 has degree 0. The top line reads 2x³ + 3x² + 0x + 3, which is 2x³ + 3x² + 3.
    because: Every term has been used, and the degree of what is left is lower than the degree of the divisor. A 0x term adds nothing, so it can be dropped from the final answer.
  a: |-
    Quotient: 2x³ + 3x² + 3
    Remainder: 6
  check: 'Multiply back: (2x − 3)(2x³ + 3x² + 3) = 4x^{4} + 6x³ + 6x − 6x³ − 9x² − 9 = 4x^{4} − 9x² + 6x − 9. Add the remainder 6: 4x^{4} − 9x² + 6x − 3, the dividend. With x = 2: the dividend is 64 − 36 + 12 − 3 = 37, the divisor is 1, the quotient is 16 + 12 + 3 = 31, and 1 × 31 + 6 = 37.'
  id: college-algebra/dividing-polynomials/polynomial-long-division/ladder/rung-6-degree-4-a-missing-power-and-a-zero-that-shows-up-in-the-quotient
  asks: Find the quotient and remainder.
  plan: Insert zero placeholders and preserve any zero quotient coefficient. Check by multiplying back.
```

## Flash cards

```quarry-flash
- id: college-algebra/dividing-polynomials/polynomial-long-division/flash/polynomial-long-division-is-like-sharing
  q: Polynomial long division is like sharing money one pile at a time, biggest pile first. What four moves do you repeat each round?
  a: |-
    **Divide**, **multiply**, **subtract**, **bring down**.
    Divide the leading term of what you have by the leading term of the divisor, multiply that result by the whole divisor, subtract, then bring down the next term.
- id: college-algebra/dividing-polynomials/polynomial-long-division/flash/how-do-you-know-when-to
  q: How do you know when to stop dividing?
  a: 'Stop when every term has been brought down and what is left is 0 or has a degree lower than the degree of the divisor. That leftover is the remainder: the pile too small to share.'
- id: college-algebra/dividing-polynomials/polynomial-long-division/flash/the-dividend-is-x3-8
  q: The dividend is x³ − 8. It has no x² term and no x term. How do you write it before you divide?
  a: |-
    x³ + 0x² + 0x − 8.
    Every missing power gets a 0 term, so like terms line up under like terms.
- id: college-algebra/dividing-polynomials/polynomial-long-division/flash/in-the-subtract-move-what-is
  q: In the subtract move, what is (3x² + 4x) − (3x² − 2x)?
  a: "6x.\nThe minus sign belongs to every term of the product, so change both signs and add: 3x² − 3x² = 0 and 4x + 2x = 6x. The leading terms must cancel."
```
