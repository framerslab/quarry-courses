---
id: "29adfb82-af39-5817-b3b2-4e66592b71e5"
slug: multiplying-complex-numbers
title: Multiplying complex numbers
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/complex-numbers/multiplying-complex-numbers
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Multiplying complex numbers

## In plain words

**The big picture**
Multiply complex numbers by multiplying every term in one by every term in the other. Replace i² with −1, then combine matching parts as before. This also lets you evaluate polynomials at complex inputs. Next, multiplication will help you divide.

Picture a room whose floor is covered by four rugs. One wall is split into two lengths and the next wall is split into two lengths, so the floor is cut into four rectangles. To get the whole floor, you find each rug and add them up. Multiplying two complex numbers works the same way. Each number has two pieces, a real part and an i term. Every piece of the first number must multiply every piece of the second, which gives four small products. Three of them look ordinary. The fourth has i times i in it, and you already know i² is −1, so that product turns into a plain real number. Last, you add real with real and i with i.

## Picture

```quarry-visual
kind: area
params:
  rows:
  - "3"
  - "2i"
  cols:
  - "1"
  - "4i"
  cells:
  - - "3"
    - "12i"
  - - "2i"
    - "8i² = −8"
caption: 'The product (3 + 2i)(1 + 4i) as four cells: add them to get 3 + 12i + 2i − 8 = −5 + 14i.'
```

![The product (3 + 2i)(1 + 4i) as four cells: add them to get 3 + 12i + 2i − 8 = −5 + 14i.](./assets/diagrams/multiplying-complex-numbers-picture-1.svg)

## Why it works

The imaginary unit i was let into the number system on one promise: the familiar laws of arithmetic (order, grouping and distributing) keep working. The distributive law is one of those rules, so (a + bi)(c + di) must open up into four products: ac + adi + bci + bdi². The one new fact is i² = −1, so bdi² is bd · (−1) = −bd, a real number. That leaves two real numbers and two i terms, which you collect the way you did when adding. If you left i² in place, the answer would not be in a + bi form.

## The rule

(a + bi)(c + di) = ac + adi + bci + bdi² = (ac − bd) + (ad + bc)i, because i² = −1. In words: multiply every term of the first number by every term of the second, replace i² with −1, then collect the real numbers and collect the i terms.

## How to do it

1. For (3 + 2i)(1 + 4i), use the distributive rule: (3 + 2i)(1 + 4i) = 3 · 1 + 3 · 4i + 2i · 1 + 2i · 4i. Each term in the first factor multiplies each term in the second, so all four products are included.
2. Multiply the coefficients and the i factors: 3 · 1 + 3 · 4i + 2i · 1 + 2i · 4i = 3 + 12i + 2i + 8i². In the last product, i · i becomes i² by the definition of a square.
3. Use i² = −1: 8i² = −8. This turns the last product into a real term, so the full expression is 3 + 12i + 2i − 8.
4. Combine like terms: 3 + 12i + 2i − 8 = (3 − 8) + (12 + 2)i = −5 + 14i. Real terms combine with real terms and i terms with i terms, giving standard form.
5. Check with the rule’s coefficient formula. Set a = 3, b = 2, c = 1 and d = 4. The real part is ac − bd = 3 · 1 − 2 · 4 = −5. The imaginary part is ad + bc = 3 · 4 + 2 · 1 = 14. These give −5 + 14i again; check all four signed products if they disagree.

## Table

```quarry-table
head:
- Which product
- Terms multiplied
- Result
rows:
- - First
  - "3 · 1"
  - "3"
- - Outer
  - "3 · 4i"
  - "12i"
- - Inner
  - "2i · 1"
  - "2i"
- - Last
  - "2i · 4i"
  - "8i² = −8"
- - Total
  - "3 + 12i + 2i − 8"
  - −5 + 14i
```

## Worked example

```quarry-example
title: Two complex numbers, four products
q: 'Multiply (3 + 2i)(1 + 4i). In plain words: two complex numbers are being multiplied, and you must find the one complex number a + bi that the product equals.'
steps:
- do: 'Name the four products you need: First 3 · 1, Outer 3 · 4i, Inner 2i · 1, Last 2i · 4i.'
  because: Each number has two terms, and the distributive law says every term of the first must multiply every term of the second. Two terms times two terms is four products. The picture shows them as four cells.
- do: 'First: 3 · 1 = 3.'
  because: Two real numbers multiply the ordinary way. This is the top left cell.
- do: 'Outer: 3 · 4i = 12i.'
  because: Multiply the numbers, 3 · 4 = 12, and carry the i along, the same as 3 · 4x = 12x. This is the top right cell.
- do: 'Inner: 2i · 1 = 2i.'
  because: Multiplying by 1 changes nothing. This is the bottom left cell.
- do: 'Last: 2i · 4i = 8i².'
  because: Multiply the numbers, 2 · 4 = 8, and multiply the letters, i · i = i². This is the bottom right cell.
- do: 'Write the four products in a row: 3 + 12i + 2i + 8i².'
  because: The whole product is the sum of the four cells.
- do: 'Replace i² with −1: 8i² = 8 · (−1) = −8. The row becomes 3 + 12i + 2i − 8.'
  because: The imaginary unit i is defined by i² = −1, so 8i² is the real number −8.
- do: 'Collect the real numbers: 3 − 8 = −5.'
  because: Real numbers combine with real numbers, as in adding complex numbers.
- do: 'Collect the i terms: 12i + 2i = 14i.'
  because: 'These are like terms: 12 of something plus 2 of the same thing is 14 of it.'
- do: 'Write the answer in a + bi form: −5 + 14i.'
  because: The real part goes first and the i term second. The real part is −5 and the imaginary part is 14.
a: (3 + 2i)(1 + 4i) = −5 + 14i
check: 'Second way, with the formula in the rule: a = 3, b = 2, c = 1, d = 4. Real part: ac − bd = 3 · 1 − 2 · 4 = 3 − 8 = −5. Imaginary part: ad + bc = 3 · 4 + 2 · 1 = 12 + 2 = 14. That gives −5 + 14i again. A number check on the four products, before i² was replaced: treat i as a letter for a moment and put 1 in its place: 3 + 12i + 2i + 8i² gives 3 + 12 + 2 + 8 = 25, and (3 + 2)(1 + 4) = 5 · 5 = 25. The two agree. Agreement does not prove every product right, but a dropped or wrong product usually makes them differ.'
visual:
  kind: area
  params:
    rows:
    - "3"
    - "2i"
    cols:
    - "1"
    - "4i"
    cells:
    - - "3"
      - "12i"
    - - "2i"
      - "8i² = −8"
  caption: 'Four cells, four products: only the bottom right cell holds i², and it becomes the real number −8.'
id: college-algebra/complex-numbers/multiplying-complex-numbers/example
```

## The trap

The most common mistake is in the Last product. 2i · 4i is 8i², and 8i² is −8: a real number with the opposite sign. It is not 8, not 8i and not −8i. Say it each time you reach an i²: the sign flips and the i² disappears. Then check that your final answer has no i² left in it.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Draw a rectangle. Write the two terms of the first number down the side and the two terms of the second across the top. Each of the four cells holds one product. For (2 + i)(3 + i) the cells are 6, 2i, 3i and i². The rectangle is a bookkeeping picture, not a real floor, but it does its job: no product can be forgotten, because an empty cell is plain to see. The corner cell i² becomes −1, so the total is 6 + 2i + 3i − 1 = 5 + 5i.'
  visual:
    kind: area
    params:
      rows:
      - "2"
      - i
      cols:
      - "3"
      - i
      cells:
      - - "6"
        - "2i"
      - - "3i"
        - i² = −1
    caption: 'Fill every cell, then turn the i² corner into −1: the total is 5 + 5i.'
- label: As a story
  text: 'Two couples meet at a party. Each person in the first couple shakes hands with each person in the second couple. That is four handshakes, never two. In (3 + 2i)(1 + 4i) the first couple is 3 and 2i, and the second couple is 1 and 4i. Three handshakes are ordinary. When the two i terms meet, 2i and 4i, something special happens: i · i becomes −1, so that handshake gives −8, a real number.'
- label: With ordinary numbers first
  text: 'You have done this before without i. To find 12 × 13, split each number: (10 + 2)(10 + 3). The four products are 100, 30, 20 and 6, and they add to 156, which is 12 × 13. A complex number is also a sum of two pieces, so it multiplies the same way. The only difference is one extra move at the end: wherever i² shows up, write −1 in its place.'
- label: As a rule of thumb
  text: 'Treat i like the letter x, multiply the way you multiply two binomials, then trade every i² for −1. With x: (3 + 2x)(1 + 4x) = 3 + 14x + 8x². With i: 3 + 14i + 8i², and 8i² is −8, so the answer is −5 + 14i.'
- label: Why it must be true
  text: There is no free choice here. The imaginary unit i joined the number system on the condition that the familiar laws of arithmetic (order, grouping and distributing) still hold, and the distributive law is one of those rules. So the four products are forced. The definition i² = −1 then forces the last product to be a real number. Any other way of multiplying would break a rule you already rely on.
```

## Ways to say and write it

```quarry-forms
words: 'Say: three plus two i, times one plus four i. At the last product say: i squared is negative one.'
sentence: To multiply two complex numbers, multiply every term of the first by every term of the second, replace i² with −1, and collect the real numbers and the i terms.
math:
- (a + bi)(c + di) = ac + adi + bci + bdi²
- (a + bi)(c + di) = (ac − bd) + (ad + bc)i
- (3 + 2i)(1 + 4i) = 3 + 12i + 2i + 8i² = −5 + 14i
analogy: 'Two couples meet and each person shakes hands with each person in the other couple: four handshakes, and the handshake between the two i terms gives a real number.'
visual:
  kind: area
  params:
    rows:
    - a
    - bi
    cols:
    - c
    - di
    cells:
    - - ac
      - adi
    - - bci
      - bdi² = −bd
  caption: 'The general product as four cells: the two cells with one i make the i term, and the other two make the real part.'
```

## Strategy

```quarry-strategy
title: Multiplying two complex numbers
steps:
- Rewrite any square root of a negative number with i, so every number is in a + bi form.
- Put parentheses around each number and keep each minus sign with its term.
- 'Multiply every term of the first number by every term of the second: First, Outer, Inner, Last.'
- Replace each i² with −1, which flips the sign of the number in front of it.
- Add the real numbers. Add the i terms.
- Write the answer as a + bi and check it with the formula (ac − bd) + (ad + bc)i.
flow:
- ask: Is there a square root of a negative number?
  "yes": 'Rewrite it with i before multiplying: √{−9} = 3i.'
  "no": Go on.
- ask: Is it a square, such as (2 − 3i)²?
  "yes": Write it as the number times itself, (2 − 3i)(2 − 3i), then go on.
  "no": Go on.
- ask: Is one of the two numbers a single term, such as 3 or 2i?
  "yes": 'Multiply that term by each term of the other number: two products when the other has two terms, one when it is a single term too.'
  "no": 'Use FOIL on the two numbers: four products.'
- ask: Is there an i² in any product?
  "yes": 'Replace i² with −1: the number in front changes sign and the i² disappears.'
  "no": Go on.
- ask: Is there more than one real number or more than one i term?
  "yes": Add the real numbers together and add the i terms together.
  "no": Write the answer as a + bi.
```

## Going further

```quarry-parts
- title: Putting a complex number into a polynomial
  plain: 'A formula such as f(x) = x² − 3x + 7 is a machine: put a number in for x and work out what comes out. The machine works the same way when the number going in is complex. Every x is replaced by the whole complex number, inside brackets. Then each piece is finished with the moves of this lesson: a square is the number times itself by four products, a number in front multiplies both parts, and i² becomes −1. Last, collect the real parts together and the i parts together, the way you sort coins from notes before counting.'
  facts:
  - 'Replace every x with the whole complex number in brackets: f(1 + 2i) = (1 + 2i)² − 3(1 + 2i) + 7.'
  - 'Do the powers first: (1 + 2i)² = (1 + 2i)(1 + 2i), four products, then i² = −1.'
  - 'A number in front multiplies both parts: −3(1 + 2i) = −3 − 6i.'
  - Collect real parts with real parts and i parts with i parts. The answer is one complex number a + bi.
  - 'The square of a lone i term is real: (3i)² = 9i² = −9.'
  - 'Trap: (1 + 2i)² is not 1 + 4i². The middle products 2i and 2i belong to it.'
  visual:
    kind: note
    params:
      lines:
      - f(x) = x² − 3x + 7
      - x becomes (1 + 2i)
      - f(1 + 2i) = (1 + 2i)² − 3(1 + 2i) + 7
      - f(1 + 2i) = 1 − 2i
    caption: 'The same rule as for real inputs: every x becomes the whole complex number in brackets, and a complex number comes out.'
  example:
    id: college-algebra/complex-numbers/multiplying-complex-numbers/parts/putting-a-complex-number-into-a-polynomial/example
    title: A complex input to a quadratic
    q: 'Let f(x) = x² − 3x + 7. Find f(1 + 2i). In plain words: put 1 + 2i in place of every x, then write the result as one complex number a + bi.'
    hints:
    - Write f(1 + 2i) = (1 + 2i)² − 3(1 + 2i) + 7, with brackets around every copy of 1 + 2i.
    - Work out (1 + 2i)² by four products and replace i² with −1 before adding the pieces.
    steps:
    - do: 'Put 1 + 2i in place of every x: f(1 + 2i) = (1 + 2i)² − 3(1 + 2i) + 7.'
      because: The brackets keep the whole number together, so the square and the −3 reach both of its parts.
    - do: 'Square: (1 + 2i)² = (1 + 2i)(1 + 2i) = 1 + 2i + 2i + 4i².'
      because: 'Each part of the first bracket times each part of the second: 1 · 1, 1 · 2i, 2i · 1 and 2i · 2i.'
    - do: 'Replace i² with −1: 1 + 4i + 4(−1) = −3 + 4i.'
      because: "4i² = 4 · (−1) = −4, and 1 − 4 = −3."
    - do: 'Multiply: −3(1 + 2i) = −3 − 6i.'
      because: 'The −3 multiplies both parts: −3 · 1 = −3 and −3 · 2i = −6i.'
    - do: 'Add the three pieces: (−3 + 4i) + (−3 − 6i) + 7.'
      because: f(1 + 2i) is the square, plus −3 times the number, plus 7.
    - do: 'Real parts: −3 − 3 + 7 = 1. Imaginary parts: 4i − 6i = −2i. So f(1 + 2i) = 1 − 2i.'
      because: Real numbers combine with real numbers, and i terms with i terms.
    a: f(1 + 2i) = 1 − 2i
    check: 'A second way: x² − 3x + 7 = x(x − 3) + 7. Here x − 3 = −2 + 2i, and (1 + 2i)(−2 + 2i) = −2 + 2i − 4i + 4i² = −6 − 2i. Adding 7 gives 1 − 2i, the same answer.'
    visual:
      kind: note
      params:
        lines:
        - (1 + 2i)² = −3 + 4i
        - −3(1 + 2i) = −3 − 6i
        - + 7
        - 'real parts: −3 − 3 + 7 = 1'
        - 'i parts: 4i − 6i = −2i'
        - f(1 + 2i) = 1 − 2i
      caption: Each piece finished on its own line, then the real parts and the i parts added in two columns.
  counter:
  - wrong: (1 + 2i)² = 1² + (2i)² = 1 − 4 = −3
    why: Squaring a sum is not squaring each part. The middle products 1 · 2i and 2i · 1 add 4i, and leaving them out loses the whole imaginary part.
    right: (1 + 2i)² = 1 + 4i + 4i² = −3 + 4i.
  - wrong: −3(1 + 2i) = −3 + 2i
    why: The −3 must multiply both parts of the bracket, not only the first.
    right: −3(1 + 2i) = −3 − 6i.
- title: Showing a complex number solves an equation with a higher power
  plain: 'To show that a number solves an equation, put it in and see that both sides agree. With a high power such as x^{4}, do not try to multiply x by itself four times in one line. Build the power in small steps, like climbing a ladder one rung at a time: find x² first, then square that to get x^{4}, or multiply x² by x once more to get x³. Each step is a multiplication you already know, and i² = −1 keeps turning i parts into real numbers. A complex number can solve x^{4} + 4 = 0 even though no real number does, because a real number to the fourth power is never negative.'
  facts:
  - 'To show a number solves an equation: put it in, work out the left side, and see that it equals the right side.'
  - 'Build powers in steps: x² first, then x^{4} = (x²)², or x³ = x² · x.'
  - 'The square of a lone i term is real: (2i)² = 4i² = −4.'
  - x^{4} + 4 = 0 means x^{4} = −4. No real number works, since a real number to the fourth power is never negative.
  - Write one multiplication on each line, so every line can be checked on its own.
  - 'Trap: (1 + i)^{4} is not 1^{4} + i^{4} = 2. The power of a sum needs the full products.'
  visual:
    kind: note
    params:
      lines:
      - x = 1 + i
      - x² = (1 + i)² = 1 + 2i + i² = 2i
      - x^{4} = (x²)² = (2i)² = 4i² = −4
      - x^{4} + 4 = −4 + 4 = 0
    caption: Two squarings reach the fourth power, and i² = −1 turns the i part into a real number.
  example:
    id: college-algebra/complex-numbers/multiplying-complex-numbers/parts/showing-a-complex-number-solves-an-equation-with-a-higher-power/example
    title: The fourth power of 1 + i
    q: 'Show that x = 1 + i is a solution of x^{4} + 4 = 0. In plain words: put 1 + i in place of x and show that the left side comes out to 0.'
    hints:
    - 'Find x² first: (1 + i)² by four products, with i² = −1.'
    - x^{4} is x² times x², so square the answer to the first hint.
    steps:
    - do: 'Square first: x² = (1 + i)² = (1 + i)(1 + i) = 1 + i + i + i².'
      because: Each part of the first bracket times each part of the second.
    - do: 'Replace i² with −1: 1 + 2i − 1 = 2i. So x² = 2i.'
      because: The real parts 1 and −1 cancel, and i + i = 2i.
    - do: 'Square again: x^{4} = (x²)² = (2i)² = 4i² = −4.'
      because: x^{4} = x² · x², and (2i)² = 2 · 2 · i · i = 4 · (−1).
    - do: 'Add 4: x^{4} + 4 = −4 + 4 = 0.'
      because: The left side of the equation is x^{4} + 4.
    - do: The left side is 0 and the right side is 0, so x = 1 + i is a solution.
      because: A number solves an equation when putting it in makes the two sides equal.
    a: |-
      (1 + i)² = 2i and (1 + i)^{4} = (2i)² = −4, so (1 + i)^{4} + 4 = 0.
      x = 1 + i is a solution.
    check: 'The long way gives the same: (1 + i)³ = 2i(1 + i) = 2i + 2i² = −2 + 2i, and (1 + i)^{4} = (−2 + 2i)(1 + i) = −2 − 2i + 2i + 2i² = −4.'
  counter:
  - wrong: (1 + i)^{4} = 1^{4} + i^{4} = 1 + 1 = 2, so x^{4} + 4 = 6.
    why: A power of a sum is not the sum of the powers. The products between the parts are lost, and so is the answer.
    right: (1 + i)^{4} = ((1 + i)²)² = (2i)² = −4, so x^{4} + 4 = 0.
  - wrong: (2i)² = 2i²
    why: 'The square reaches the 2 as well as the i: (2i)² = 2i · 2i = 4i².'
    right: (2i)² = 4i² = −4.
```

## Common mistakes

```quarry-counter
- wrong: (3 + 2i)(1 + 4i) = 3 + 8i, multiplying real with real and i with i, the way adding works.
  why: Adding keeps the parts apart, but multiplying does not. The distributive law needs all four products, and this skips the Outer and Inner ones. It also treats 2i · 4i as 8i, when it is 8i² = −8.
  right: "3 + 12i + 2i + 8i² = 3 + 14i − 8 = −5 + 14i."
- wrong: Stopping at 3 + 14i + 8i² and calling that the answer.
  why: i² is not a new kind of term. It is the real number −1, so 8i² is −8 and must be combined with the 3. An answer with i² in it is not in a + bi form.
  right: "3 + 14i − 8 = −5 + 14i."
- wrong: Turning 8i² into 8, or into −8i.
  why: Writing 8 forgets the sign change that i² = −1 brings. Writing −8i keeps an i that is no longer there, because i² is used up when it becomes −1.
  right: "8i² = 8 · (−1) = −8, a real number with no i."
- wrong: (2 − 3i)² = 4 + 9i² = 4 − 9 = −5, squaring each term separately.
  why: Squaring means multiplying the whole number by itself, which is four products. This skips the two middle products, −6i and −6i.
  right: (2 − 3i)(2 − 3i) = 4 − 6i − 6i + 9i² = −5 − 12i.
- wrong: √{−9} · √{−4} = √{36} = 6, multiplying under the root first.
  why: 'This is a case where a familiar rule does not apply: √{a} · √{b} = √{ab} fails when both numbers are negative.'
  right: 'Rewrite with i first: 3i · 2i = 6i² = −6.'
```

## Tips

- Memory device: FOIL. First, Outer, Inner, Last names the four products in order, so none is skipped.
- Say it at every i²: the sign flips and the i² disappears. 8i² becomes −8, and −15i² becomes +15.
- Count before you simplify. Two terms times two terms gives four products: one with no i, two with i, and one with i².
- Do not memorize (ac − bd) + (ad + bc)i. It can be rebuilt in ten seconds by FOIL. Use it as a second route to check an answer.
- A check on the four products: treat i as a letter and put 1 in its place on both sides, before replacing i². For (3 + 2i)(1 + 4i), 5 · 5 = 25 and 3 + 12 + 2 + 8 = 25. If the two numbers differ, a product is wrong or missing.
- Order does not matter: (3 + 2i)(1 + 4i) and (1 + 4i)(3 + 2i) give the same answer. Multiplying in the other order is another check.
- A finished answer has no i² in it and at most one i term. If you still see i², you are not done.

## Reminders

```quarry-remind
- skill: The definition of i
  text: 'The imaginary unit i is the number whose square is −1: i² = −1. So 5i² = 5 · (−1) = −5.'
- skill: Multiplying two binomials
  text: 'Every term times every term: (x + 2)(x + 3) = x² + 3x + 2x + 6 = x² + 5x + 6.'
- skill: Multiplying terms that carry a letter
  text: 'Multiply the numbers together and the letters together: 2x · 4x = 8x², and in the same way 2i · 4i = 8i².'
- skill: Sign rules for multiplying
  text: 'Same signs give a positive, different signs give a negative: (−3)(−5) = 15 and (−3)(5) = −15.'
- skill: Subtracting a negative
  text: 'Subtracting a negative number is adding: 8 − (−15) = 8 + 15 = 23.'
- skill: Adding complex numbers
  text: 'Real with real, i with i: 3 + 12i + 2i − 8 = (3 − 8) + (12 + 2)i = −5 + 14i.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a real number times a complex number'
  q: 'Multiply 3(2 + 5i). In plain words: find the complex number a + bi equal to 3 copies of 2 + 5i.'
  steps:
  - do: 'Multiply 3 by the first term: 3 · 2 = 6.'
    because: The distributive law sends the 3 to every term inside the parentheses.
  - do: 'Multiply 3 by the second term: 3 · 5i = 15i.'
    because: Multiply the numbers, 3 · 5 = 15, and carry the i along.
  - do: 'Write the answer: 6 + 15i.'
    because: There is one real number and one i term, so nothing is left to collect. No i² appeared, because only one of the terms multiplied had an i.
  a: "3(2 + 5i) = 6 + 15i"
  check: 'Second way, by adding: 3 copies of 2 + 5i is (2 + 5i) + (2 + 5i) + (2 + 5i). Real parts: 2 + 2 + 2 = 6. Imaginary parts: 5 + 5 + 5 = 15. That is 6 + 15i again.'
  id: college-algebra/complex-numbers/multiplying-complex-numbers/ladder/rung-1-a-real-number-times-a-complex-number
- title: 'Rung 2: an i term times a complex number'
  q: 'Multiply 2i(3 + 4i). In plain words: find the complex number a + bi equal to this product.'
  steps:
  - do: 'Multiply 2i by the first term: 2i · 3 = 6i.'
    because: 'The distributive law sends 2i to every term inside. Numbers multiply: 2 · 3 = 6, and the i comes along.'
  - do: 'Multiply 2i by the second term: 2i · 4i = 8i².'
    because: Numbers multiply, 2 · 4 = 8, and letters multiply, i · i = i².
  - do: 'Replace i² with −1: 8i² = 8 · (−1) = −8. The sum is 6i − 8.'
    because: i² = −1 by the definition of the imaginary unit.
  - do: 'Write the real part first: −8 + 6i.'
    because: The a + bi form puts the real number first. Changing the order of a sum does not change its value.
  a: "2i(3 + 4i) = −8 + 6i"
  check: 'Second way, in a different order: 2i(3 + 4i) = i · 2(3 + 4i) = i(6 + 8i) = 6i + 8i² = 6i − 8 = −8 + 6i. Same answer.'
  id: college-algebra/complex-numbers/multiplying-complex-numbers/ladder/rung-2-an-i-term-times-a-complex-number
- title: 'Rung 3: two terms times two terms, all plus signs'
  q: 'Multiply (1 + i)(2 + 3i). In plain words: find the complex number a + bi equal to this product.'
  steps:
  - do: 'First: 1 · 2 = 2.'
    because: FOIL starts with the first term of each number.
  - do: 'Outer: 1 · 3i = 3i.'
    because: The two outside terms. Multiplying by 1 changes nothing.
  - do: 'Inner: i · 2 = 2i.'
    because: The two inside terms. Write the number in front of the i.
  - do: 'Last: i · 3i = 3i².'
    because: i means 1i, so the numbers give 1 · 3 = 3 and the letters give i · i = i².
  - do: 'Replace i² with −1: 3i² = −3. The row is 2 + 3i + 2i − 3.'
    because: i² = −1, so the sign of the 3 flips and the i² disappears.
  - do: 'Collect: real numbers 2 − 3 = −1, i terms 3i + 2i = 5i. Answer: −1 + 5i.'
    because: Real with real, i with i, as in adding complex numbers.
  a: (1 + i)(2 + 3i) = −1 + 5i
  check: 'Second way, with the formula in the rule: a = 1, b = 1, c = 2, d = 3. Real part: ac − bd = 2 − 3 = −1. Imaginary part: ad + bc = 3 + 2 = 5. That gives −1 + 5i again.'
  visual:
    kind: area
    params:
      rows:
      - "1"
      - i
      cols:
      - "2"
      - "3i"
      cells:
      - - "2"
        - "3i"
      - - "2i"
        - "3i² = −3"
    caption: The corner cell 3i² becomes −3, so the real numbers are 2 and −3.
  id: college-algebra/complex-numbers/multiplying-complex-numbers/ladder/rung-3-two-terms-times-two-terms-all-plus-signs
- title: 'Rung 4: a minus sign inside'
  q: 'Multiply (4 − 3i)(2 + 5i). In plain words: find the complex number a + bi equal to this product.'
  steps:
  - do: Read the first number as 4 + (−3i), so its terms are 4 and −3i.
    because: The minus sign belongs to the 3i and must travel with it into every product.
  - do: 'First: 4 · 2 = 8.'
    because: Two real numbers.
  - do: 'Outer: 4 · 5i = 20i.'
    because: "4 · 5 = 20, and the i comes along."
  - do: 'Inner: −3i · 2 = −6i.'
    because: 'A negative times a positive is negative: −3 · 2 = −6.'
  - do: 'Last: −3i · 5i = −15i².'
    because: 'Numbers: −3 · 5 = −15. Letters: i · i = i².'
  - do: 'Replace i² with −1: −15i² = −15 · (−1) = 15. The row is 8 + 20i − 6i + 15.'
    because: A negative times a negative is positive, so this cell becomes +15.
  - do: 'Collect: real numbers 8 + 15 = 23, i terms 20i − 6i = 14i. Answer: 23 + 14i.'
    because: Real with real, i with i.
  a: (4 − 3i)(2 + 5i) = 23 + 14i
  check: 'Second way, with the formula in the rule: a = 4, b = −3, c = 2, d = 5. Real part: ac − bd = 8 − (−3)(5) = 8 − (−15) = 8 + 15 = 23. Imaginary part: ad + bc = 20 + (−6) = 14. That gives 23 + 14i again.'
  visual:
    kind: area
    params:
      rows:
      - "4"
      - −3i
      cols:
      - "2"
      - "5i"
      cells:
      - - "8"
        - "20i"
      - - −6i
        - −15i² = +15
    caption: The minus sign stays with 3i in both of its cells, and −15i² turns into +15.
  id: college-algebra/complex-numbers/multiplying-complex-numbers/ladder/rung-4-a-minus-sign-inside
- title: 'Rung 5: squaring a complex number'
  q: 'Find (2 − 3i)². In plain words: multiply 2 − 3i by itself and write the result as a + bi.'
  steps:
  - do: 'Write the square as a product: (2 − 3i)(2 − 3i).'
    because: Squaring means multiplying a number by itself. It does not mean squaring each term separately.
  - do: 'First: 2 · 2 = 4.'
    because: Two real numbers.
  - do: 'Outer: 2 · (−3i) = −6i.'
    because: A positive times a negative is negative.
  - do: 'Inner: −3i · 2 = −6i.'
    because: The same two terms in the other order, so the same product.
  - do: 'Last: (−3i)(−3i) = 9i².'
    because: 'Numbers: −3 · (−3) = 9, a negative times a negative. Letters: i · i = i².'
  - do: 'Replace i² with −1: 9i² = −9. The row is 4 − 6i − 6i − 9.'
    because: i² = −1, so the sign of the 9 flips.
  - do: 'Collect: real numbers 4 − 9 = −5, i terms −6i − 6i = −12i. Answer: −5 − 12i.'
    because: Real with real, i with i.
  a: (2 − 3i)² = −5 − 12i
  check: 'Second way, with the squaring pattern. FOIL on (p + q)(p + q) gives p² + pq + pq + q², which is p² + 2pq + q². Here p = 2 and q = −3i: p² = 4, 2pq = 2 · 2 · (−3i) = −12i, q² = (−3i)² = 9i² = −9. The sum is 4 − 12i − 9 = −5 − 12i again.'
  id: college-algebra/complex-numbers/multiplying-complex-numbers/ladder/rung-5-squaring-a-complex-number
- title: 'Rung 6: square roots of negative numbers inside'
  q: 'Multiply (2 + √{−9})(1 − √{−4}). In plain words: rewrite each number in a + bi form, then find the complex number equal to the product.'
  steps:
  - do: 'Rewrite the roots with i: √{−9} = 3i and √{−4} = 2i. The product becomes (2 + 3i)(1 − 2i).'
    because: The square root of a negative number must be written with i before any multiplying. The rule √{a} · √{b} = √{ab} fails when both numbers are negative.
  - do: 'First: 2 · 1 = 2.'
    because: Two real numbers.
  - do: 'Outer: 2 · (−2i) = −4i.'
    because: The minus sign belongs to the 2i. A positive times a negative is negative.
  - do: 'Inner: 3i · 1 = 3i.'
    because: Multiplying by 1 changes nothing.
  - do: 'Last: 3i · (−2i) = −6i².'
    because: 'Numbers: 3 · (−2) = −6. Letters: i · i = i².'
  - do: 'Replace i² with −1: −6i² = −6 · (−1) = 6. The row is 2 − 4i + 3i + 6.'
    because: A negative times a negative is positive.
  - do: 'Collect: real numbers 2 + 6 = 8, i terms −4i + 3i = −1i, written −i. Answer: 8 − i.'
    because: Real with real, i with i. A lone i means 1i, so −1i is written −i.
  a: (2 + √{−9})(1 − √{−4}) = 8 − i
  check: 'Second way, with the formula in the rule on (2 + 3i)(1 − 2i): a = 2, b = 3, c = 1, d = −2. Real part: ac − bd = 2 − (3)(−2) = 2 + 6 = 8. Imaginary part: ad + bc = (2)(−2) + (3)(1) = −4 + 3 = −1. That gives 8 − i again.'
  id: college-algebra/complex-numbers/multiplying-complex-numbers/ladder/rung-6-square-roots-of-negative-numbers-inside
- id: college-algebra/complex-numbers/multiplying-complex-numbers/ladder/rung-7-a-lone-i-term-into-a-polynomial
  title: 'Rung 7: a lone i term into a polynomial'
  q: 'Let f(x) = x² + 2x − 5. Find f(3i). In plain words: put 3i in place of every x and write the result as a + bi.'
  hints:
  - (3i)² = 3 · 3 · i · i = 9i², and i² = −1.
  - Add the real numbers −9 and −5, and keep the 6i on its own.
  steps:
  - do: 'Put 3i in place of x: f(3i) = (3i)² + 2(3i) − 5.'
    because: Every x becomes 3i.
  - do: 'Square: (3i)² = 9i² = −9.'
    because: The square reaches the 3 and the i, and i² = −1.
  - do: 'Multiply: 2(3i) = 6i.'
    because: "2 times 3 is 6, and the i rides along."
  - do: 'Collect: −9 + 6i − 5 = −14 + 6i.'
    because: The real numbers −9 and −5 make −14; 6i is the only i term.
  a: f(3i) = −14 + 6i
  check: 'A second way: x² + 2x − 5 = (x + 1)² − 6. Here 3i + 1 = 1 + 3i and (1 + 3i)² = 1 + 6i + 9i² = −8 + 6i, so f(3i) = −8 + 6i − 6 = −14 + 6i.'
- id: college-algebra/complex-numbers/multiplying-complex-numbers/ladder/rung-8-an-input-whose-i-parts-cancel
  title: 'Rung 8: an input whose i parts cancel'
  q: 'Let g(x) = x² − 10x + 6. Find g(5 − 3i). In plain words: put 5 − 3i in place of every x and write the result in the simplest form.'
  hints:
  - Expand (5 − 3i)² into four products, then use i² = −1.
  - −10(5 − 3i) = −50 + 30i. Combine the real parts and the i parts separately.
  steps:
  - do: 'Put 5 − 3i in place of x: g(5 − 3i) = (5 − 3i)² − 10(5 − 3i) + 6.'
    because: Brackets keep the whole input together.
  - do: 'Square: (5 − 3i)² = 25 − 15i − 15i + 9i² = 16 − 30i.'
    because: The middle products make −30i, and 9i² = −9.
  - do: 'Multiply: −10(5 − 3i) = −50 + 30i.'
    because: −10 multiplies both parts. The product of −10 and −3i is positive.
  - do: 'Add: (16 − 30i) + (−50 + 30i) + 6 = −28.'
    because: The real parts make 16 − 50 + 6 = −28. The i parts cancel.
  a: g(5 − 3i) = −28
  check: 'A second way: x² − 10x + 6 = (x − 5)² − 19. At x = 5 − 3i, this is (−3i)² − 19 = −9 − 19 = −28.'
- id: college-algebra/complex-numbers/multiplying-complex-numbers/ladder/rung-9-a-number-in-front-of-the-square
  title: 'Rung 9: a number in front of the square'
  q: 'Let h(x) = 2x² + x − 3. Find h(1 − i). In plain words: put 1 − i in place of every x and write the result as a + bi.'
  hints:
  - Find (1 − i)² first, then multiply it by 2.
  - (1 − i)² = 1 − 2i + i² = −2i.
  steps:
  - do: 'Put 1 − i in place of x: h(1 − i) = 2(1 − i)² + (1 − i) − 3.'
    because: Every x becomes 1 − i.
  - do: 'Square: (1 − i)² = 1 − i − i + i² = 1 − 2i − 1 = −2i.'
    because: Four products, then i² = −1.
  - do: 'Multiply by 2: 2(−2i) = −4i.'
    because: The 2 in front multiplies the square.
  - do: 'Add: −4i + (1 − i) − 3. Real parts: 1 − 3 = −2. Imaginary parts: −4i − i = −5i.'
    because: Real with real, i with i.
  - do: So h(1 − i) = −2 − 5i.
    because: Real part first, then the i part.
  a: h(1 − i) = −2 − 5i
  check: 'A second way: 2x² + x − 3 = (2x + 3)(x − 1). Here 2(1 − i) + 3 = 5 − 2i and (1 − i) − 1 = −i, so h(1 − i) = (5 − 2i)(−i) = −5i + 2i² = −2 − 5i.'
- id: college-algebra/complex-numbers/multiplying-complex-numbers/ladder/rung-10-a-cube-that-lands-on-a-real-number
  title: 'Rung 10: a cube that lands on a real number'
  q: 'Show that x = 1 + i√{3} is a solution of x³ + 8 = 0. In plain words: put 1 + i√{3} in place of x and show the left side comes out to 0.'
  hints:
  - (i√{3})² = i² · (√{3})² = −1 · 3 = −3.
  - Find x² first, then multiply it by x once more to get x³.
  steps:
  - do: 'Square: x² = (1 + i√{3})² = 1 + i√{3} + i√{3} + (i√{3})².'
    because: Four products of the two brackets.
  - do: (i√{3})² = i² · 3 = −3, so x² = 1 + 2i√{3} − 3 = −2 + 2i√{3}.
    because: i² = −1 and √{3} · √{3} = 3.
  - do: 'Multiply by x once more: x³ = (−2 + 2i√{3})(1 + i√{3}) = −2 − 2i√{3} + 2i√{3} + 2i² · 3.'
    because: x³ = x² · x, four products. The last one is 2i√{3} · i√{3} = 2 · 3 · i².
  - do: 'Finish: the i parts cancel and 2i² · 3 = −6, so x³ = −2 − 6 = −8.'
    because: i² = −1.
  - do: 'Add 8: x³ + 8 = −8 + 8 = 0. So x = 1 + i√{3} is a solution.'
    because: Both sides of the equation are 0.
  a: |-
    (1 + i√{3})² = −2 + 2i√{3} and (1 + i√{3})³ = −8, so x³ + 8 = 0.
    x = 1 + i√{3} is a solution.
  check: 'Check the square another way: (a + bi)² has real part a² − b² and imaginary part 2ab. With a = 1 and b = √{3}: 1 − 3 = −2 and 2√{3}, so x² = −2 + 2i√{3}.'
- id: college-algebra/complex-numbers/multiplying-complex-numbers/ladder/rung-11-roots-in-both-parts-and-a-fourth-power
  title: 'Rung 11: roots in both parts and a fourth power'
  q: 'Show that x = [[√{2}|2]] + [[√{2}|2]]i is a solution of x^{4} + 1 = 0. In plain words: put this number in place of x and show the left side comes out to 0.'
  hints:
  - Call c = [[√{2}|2]]. Then c² = [[2|4]] = [[1|2]], and x = c + ci.
  - Square once to get x², then square again to get x^{4}.
  steps:
  - do: 'Square: x² = ([[√{2}|2]])² + 2 · [[√{2}|2]] · [[√{2}|2]] i + ([[√{2}|2]])² i².'
    because: Four products of the two brackets; the two middle products are equal, so they make 2 times one of them.
  - do: ([[√{2}|2]])² = [[2|4]] = [[1|2]], so x² = [[1|2]] + 2 · [[1|2]] i + [[1|2]] · (−1) = [[1|2]] + i − [[1|2]] = i.
    because: √{2} · √{2} = 2 and 2 · 2 = 4 on the bottom; i² = −1.
  - do: 'Square again: x^{4} = (x²)² = i² = −1.'
    because: x^{4} = x² · x², and x² = i.
  - do: 'Add 1: x^{4} + 1 = −1 + 1 = 0. So the number is a solution.'
    because: Both sides of the equation are 0.
  a: |-
    x² = i and x^{4} = i² = −1, so x^{4} + 1 = 0.
    x = [[√{2}|2]] + [[√{2}|2]]i is a solution.
  check: With decimals, [[√{2}|2]] ≈ 0.7071 and 0.7071² ≈ 0.5, so x² ≈ 0.5 + 2(0.5)i − 0.5 = 1.0i, which matches x² = i.
```

## Flash cards

```quarry-flash
- id: college-algebra/complex-numbers/multiplying-complex-numbers/flash/when-you-multiply-a-bi-c
  q: When you multiply (a + bi)(c + di), how many small products do you make before you collect anything, and why that many?
  a: 'Four. Each number has two pieces, and every piece of the first must multiply every piece of the second. It is like a floor cut into four rugs: find each rug, then add them up.'
- id: college-algebra/complex-numbers/multiplying-complex-numbers/flash/what-does-3i-5i-become
  q: What does 3i · 5i become once you finish it?
  a: −15. Multiply the numbers to get 15i², then replace i² with −1. The sign flips and the i² disappears, leaving a real number.
- id: college-algebra/complex-numbers/multiplying-complex-numbers/flash/multiply-2-3i-1-4i
  q: Multiply (2 + 3i)(1 + 4i) and write the answer as a + bi.
  a: |-
    Four products: 2 + 8i + 3i + 12i².
    Replace i² with −1: 12i² becomes −12.
    Collect: 2 − 12 = −10 and 8i + 3i = 11i.
    Answer: −10 + 11i.
- id: college-algebra/complex-numbers/multiplying-complex-numbers/flash/how-can-you-tell-that-a
  q: How can you tell that a product of two complex numbers is fully finished?
  a: No i² is left in it, the real numbers are combined into one number, the i terms are combined into one i term, and it reads a + bi with the real part first.
```

## What to keep

- What a test asks from this lesson: multiply complex numbers, square one, put one into a polynomial such as f(x) = x² − 3x + 7, and show that one solves an equation such as x^{4} + 4 = 0.
- Every product: four small products, then i² = −1, then collect real parts and i parts.
- For a high power, build it in steps: x², then x^{4} = (x²)², or x³ = x² · x.
