---
id: "57ed759f-6e72-5f8f-8fad-910fe4bb4f4c"
slug: the-conjugate-and-dividing-complex-numbers
title: The conjugate and dividing complex numbers
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/complex-numbers/the-conjugate-and-dividing-complex-numbers
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
  sources:
  - id: openstax
    authors:
    - Jay Abramson
    publisher: OpenStax
    title: Precalculus 2e
    section: "3.1 Complex Numbers"
    year: "2021"
    url: https://openstax.org/books/precalculus-2e/pages/3-1-complex-numbers
    accessed: "2026-11-16"
    license: CC BY-NC-SA 4.0
    claim: The complex conjugate of a + bi is a − bi, and division multiplies the numerator and the denominator by the conjugate of the denominator.
---

# The conjugate and dividing complex numbers

## In plain words

**The big picture**
Divide complex numbers by making the denominator real. Multiply top and bottom by its conjugate, which reverses the imaginary part’s sign. This uses the multiplication you learned before. Next, you will simplify powers that appear in longer calculations.

Stand at the edge of a still lake. A tree on the bank shows up again in the water: the same spot along the shore, but pointing down instead of up. The complex conjugate of a complex number is that reflection. Keep the real part, flip the sign of the imaginary part. The conjugate of 3 + 2i is 3 − 2i. This mirror twin has one special talent: multiply a number by its conjugate and every i disappears, leaving a plain real number. That is how you divide. A fraction with an i in the bottom is hard to read, so you multiply the top and the bottom by the conjugate of the bottom. The bottom turns into an ordinary number.

## Picture

```quarry-visual
kind: graph
params:
  fn: line
  m: 0
  c: 0
  xr:
  - -1
  - 5
  yr:
  - -3
  - 3
  points:
  - - 3
    - 2
    - "3 + 2i"
  - - 3
    - -2
    - "3 − 2i"
caption: 'The flat line is the real axis, the surface of the lake: 3 + 2i sits 2 above it and its conjugate 3 − 2i sits 2 below it, at the same place across.'
```

![The graph of y = 0 for x from −1 to 5.](./assets/diagrams/the-conjugate-and-dividing-complex-numbers-picture-1.svg)

## Why it works

Multiply 3 + 2i by 3 − 2i: 9 − 6i + 6i − 4i². The two middle pieces are opposites, so they cancel. Because i² = −1, the last piece −4i² is +4. What is left is 9 + 4 = 13, with no i. In general, (a + bi)(a − bi) = a² + b². Multiplying the top and the bottom of a fraction by the same nonzero number is multiplying by 1, so the value does not change, only its look. It is the same move as rationalizing a denominator, because i is a square root.

## The rule

The complex conjugate of a + bi is a − bi. [src:openstax] A number times its conjugate is real: (a + bi)(a − bi) = a² + b². To divide (the bottom must not be 0), multiply top and bottom by the conjugate of the bottom: [[a + bi|c + di]] = [[(a + bi)(c − di)|c² + d²]].

## How to do it

1. For [[10 + 11i|3 + 2i]], check that the denominator 3 + 2i is nonzero. Its real and imaginary parts are not both zero, so division is defined. The conjugate rule keeps 3 and reverses the sign of 2i, giving 3 − 2i.
2. Multiply by [[3 − 2i|3 − 2i]]: [[10 + 11i|3 + 2i]] = [[(10 + 11i)(3 − 2i)|(3 + 2i)(3 − 2i)]]. A nonzero number divided by itself is 1, so this changes the form without changing the value.
3. Use the conjugate-product rule on the denominator: (3 + 2i)(3 − 2i) = 3² + 2² = 13. The imaginary terms cancel, and replacing i² with −1 makes the squared terms add.
4. Distribute in the numerator: (10 + 11i)(3 − 2i) = 30 − 20i + 33i − 22i² = 52 + 13i. Here i² = −1 turns −22i² into +22; then combine matching terms.
5. Divide each term by the real denominator: [[52 + 13i|13]] = [[52|13]] + [[13|13]]i = 4 + i. Dividing a sum by the same nonzero number divides each term, so this is a + bi form.
6. Check by multiplying back: (4 + i)(3 + 2i) = 12 + 8i + 3i + 2i² = 10 + 11i. Distributing and using i² = −1 recovers the original numerator, which verifies the quotient.

## Table

```quarry-table
head:
- Number
- Its conjugate
- Number × conjugate
rows:
- - "3 + 2i"
  - "3 − 2i"
  - "9 + 4 = 13"
- - "1 − 4i"
  - "1 + 4i"
  - "1 + 16 = 17"
- - −2 + i
  - −2 − i
  - "4 + 1 = 5"
- - "5i"
  - −5i
  - "0 + 25 = 25"
- - "7"
  - "7"
  - "49 + 0 = 49"
```

## Worked example

```quarry-example
title: Dividing by 3 + 2i
q: 'Divide: [[10 + 11i|3 + 2i]]. In plain words: find the complex number that, multiplied by 3 + 2i, gives 10 + 11i. Write it in the form a + bi.'
steps:
- do: 'Look at the bottom: 3 + 2i. It has an i, so the conjugate is needed.'
  because: With a real number on the bottom, the real part and the i part can be read off one at a time.
- do: 'Write the conjugate of the bottom: 3 − 2i.'
  because: The real part 3 stays. The sign in front of 2i flips from plus to minus.
- do: 'Multiply top and bottom by 3 − 2i: [[10 + 11i|3 + 2i]] × [[3 − 2i|3 − 2i]] = [[(10 + 11i)(3 − 2i)|(3 + 2i)(3 − 2i)]].'
  because: '[[3 − 2i|3 − 2i]] is a number over itself, which is 1. Multiplying by 1 changes the look of the fraction, not its value.'
- do: 'Bottom: (3 + 2i)(3 − 2i) = 9 − 6i + 6i − 4i² = 9 + 4 = 13.'
  because: −6i and +6i cancel. Since i² = −1, the piece −4i² is −4 × (−1) = +4.
- do: 'Top: (10 + 11i)(3 − 2i) = 30 − 20i + 33i − 22i².'
  because: 'Each piece of the first number times each piece of the second: 10 × 3, 10 × (−2i), 11i × 3, 11i × (−2i).'
- do: 'Replace i² with −1 and collect: −22i² = +22, so the top is 30 + 22 − 20i + 33i = 52 + 13i.'
  because: 'Real pieces go together: 30 + 22 = 52. The i pieces go together: −20i + 33i = 13i.'
- do: 'Split the fraction: [[52 + 13i|13]] = [[52|13]] + [[13|13]]i = 4 + i.'
  because: Dividing a sum by a number divides each piece. 52 ÷ 13 = 4 and 13 ÷ 13 = 1.
a: "4 + i"
check: 'Multiply the answer by the original bottom: (3 + 2i)(4 + i) = 12 + 3i + 8i + 2i² = 12 + 11i − 2 = 10 + 11i. That is the original top, so 4 + i is right.'
visual:
  kind: area
  params:
    rows:
    - "10"
    - "11i"
    cols:
    - "3"
    - −2i
    cells:
    - - "30"
      - −20i
    - - "33i"
      - −22i² = 22
  caption: 'The four cells of the top: the plain cells give 30 + 22 = 52 and the i cells give −20i + 33i = 13i.'
id: college-algebra/complex-numbers/the-conjugate-and-dividing-complex-numbers/example
```

## The trap

Writing the bottom as a² − b². The product (3 + 2i)(3 − 2i) is 9 + 4 = 13, not 9 − 4 = 5. The last piece is −4i², and i² = −1 turns it into +4. To avoid the mistake, write the i² piece out every time, and remember that the bottom is a sum of two squares, so it can never be negative and can never contain i.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: Plot the number in the complex plane, then fold the page along the real axis, the flat line through the middle. The point lands on its complex conjugate. A point above the line goes the same distance below it. A point below goes above. A point that sits on the line, which is a real number such as 4, does not move at all, so a real number is its own conjugate.
  visual:
    kind: graph
    params:
      fn: line
      m: 0
      c: 0
      xr:
      - -4
      - 6
      yr:
      - -4
      - 4
      points:
      - - -2
        - 3
        - −2 + 3i
      - - -2
        - -3
        - −2 − 3i
      - - 4
        - 0
        - "4 is its own conjugate"
    caption: Folding along the flat real axis sends −2 + 3i to −2 − 3i, while 4, which sits on the axis, stays where it is.
- label: With small numbers
  text: 'Start with an easy case, 1 + i. Its conjugate is 1 − i. Multiply them: (1 + i)(1 − i) = 1 − i + i − i² = 1 + 1 = 2. No i is left. Now divide 2 by 1 + i: [[2|1 + i]] × [[1 − i|1 − i]] = [[2(1 − i)|2]] = 1 − i. That fits, because (1 + i)(1 − i) = 2 says the same thing the other way around.'
- label: Why it must be true
  text: 'Do the multiplication with letters. (a + bi)(a − bi) has four pieces: a², then −abi, then +abi, then −b²i². The two middle pieces are the same size with opposite signs, so they add to zero. The last piece has i², which is −1, so −b²i² becomes +b². All that remains is a² + b². Both squares are real, so the result is real, whatever a and b are.'
  visual:
    kind: area
    params:
      rows:
      - "3"
      - "2i"
      cols:
      - "3"
      - −2i
      cells:
      - - "9"
        - −6i
      - - "6i"
        - −4i² = 4
    caption: The two i cells, −6i and 6i, cancel each other, and the two remaining cells give 9 + 4 = 13.
- label: As a story
  text: 'A recipe card tells you to divide by 3 + 2i, but your kitchen scale only divides by ordinary numbers. So you rewrite the card before you use it: multiply the top and the bottom by the conjugate 3 − 2i. The bottom becomes (3 + 2i)(3 − 2i) = 13, an ordinary number the scale can handle, and the top becomes 3 − 2i, so 1 ÷ (3 + 2i) = (3 − 2i) ÷ 13. Multiplying the top and the bottom by the same nonzero number changes how the card reads, not the amount it asks for.'
- label: The same move as rationalizing
  text: 'You have cleared a root from the bottom of a fraction before: [[1|√{2}]] × [[√{2}|√{2}]] = [[√{2}|2]]. The fraction [[√{2}|√{2}]] is 1, so nothing changed but the look. The imaginary unit i is a square root too, the square root of −1. So an i in the bottom is a root in the bottom, and the cure is the same: multiply top and bottom by the same well chosen number. Here the well chosen number is the conjugate.'
```

## Ways to say and write it

```quarry-forms
words: 'Say: the conjugate of three plus two i is three minus two i. For division, say: multiply top and bottom by the conjugate of the bottom.'
sentence: The complex conjugate of a complex number has the same real part and the opposite imaginary part, and a number times its conjugate is always a real number.
math:
- the conjugate of a + bi is a − bi
- 'if z = 3 + 2i, then z̄ = 3 − 2i (a bar over the letter, read: z bar)'
- (a + bi)(a − bi) = a² + b²
- '[[a + bi|c + di]] = [[(a + bi)(c − di)|c² + d²]]'
analogy: 'A tree and its reflection in a still lake: the same spot along the shore, one pointing up, the other pointing down.'
visual:
  kind: graph
  params:
    fn: line
    m: 0
    c: 0
    xr:
    - -1
    - 6
    yr:
    - -4
    - 4
    points:
    - - 4
      - 3
      - "4 + 3i"
    - - 4
      - -3
      - "4 − 3i"
  caption: In the complex plane, 4 + 3i and its conjugate 4 − 3i sit at the same place across, one 3 above the flat real axis and one 3 below it.
```

## Strategy

```quarry-strategy
title: Dividing one complex number by another
steps:
- Write the problem as a fraction.
- Look at the bottom. If it has no i, divide each piece of the top by it and stop.
- 'Otherwise write the conjugate of the bottom: same real part, opposite sign on the i part.'
- Multiply top and bottom by that conjugate, with parentheses.
- 'Bottom: square the real part, square the number beside i, add the two squares.'
- 'Top: multiply out, replace i² with −1, collect real pieces and i pieces.'
- Divide each piece of the top by the bottom number and reduce the fractions.
- 'Check: answer × original bottom = original top.'
flow:
- ask: Does the bottom have an i in it?
  "yes": Go on. You need the conjugate of the bottom.
  "no": Divide the real piece and the i piece of the top by the bottom number. Done.
- ask: Is the sign in front of the i part of the bottom a plus?
  "yes": The conjugate has a minus there. Multiply top and bottom by it.
  "no": The conjugate has a plus there. Multiply top and bottom by it.
- ask: After multiplying, does the bottom still contain an i?
  "yes": 'A sign slipped or the wrong conjugate was used. Redo the bottom: it must come out to a² + b².'
  "no": Split the fraction into a real piece and an i piece, and reduce each one.
```

## Going further

```quarry-parts
- title: Dividing by a plain number
  plain: 'Dividing a complex number by an ordinary number is the easy case: no conjugate is needed. Sharing 8 apples and 6 pears between 2 people gives each person 4 apples and 3 pears. In the same way, divide the real part and the imaginary part each by the number. This is the last step of the quadratic formula, where an answer often looks like [[4 ± √{−8}|2]]. Turn the root into an i term first, then divide each part.'
  facts:
  - 'Rule: [[a + bi|c]] = [[a|c]] + [[b|c]]i when c is a real number other than 0.'
  - 'A root of a negative on top: write it with i first, as in √{−20} = 2i√{5}, then divide.'
  - 'Reduce each fraction on its own: [[9 − 6i|6]] = [[3|2]] − i.'
  - 'A negative number on the bottom changes the sign of both parts: [[−4 + 2i|−2]] = 2 − i.'
  - 'Trap: dividing only the first part. [[8 + 2i√{5}|4]] is not 2 + 2i√{5}.'
  visual:
    kind: note
    params:
      lines:
      - '[[8 + √{−20}|4]]'
      - = [[8 + 2i√{5}|4]]
      - = [[8|4]] + [[2√{5}|4]]i
      - = 2 + [[√{5}|2]]i
    caption: Both parts of the top are divided by the 4 on the bottom.
  example:
    id: college-algebra/complex-numbers/the-conjugate-and-dividing-complex-numbers/parts/dividing-by-a-plain-number/example
    title: A root of a negative over a plain number
    q: 'Simplify [[8 + √{−20}|4]] and write it in the form a + bi. In plain words: turn the root into an i term, then share the whole top by 4.'
    hints:
    - √{−20} = i√{20}, and 20 = 4 · 5.
    - Divide the 8 by 4 and divide the i term by 4.
    steps:
    - do: 'Write the root with i: √{−20} = i√{20}.'
      because: √{−a} = i√{a} for a positive number a.
    - do: 'Simplify √{20}: 20 = 4 · 5, so √{20} = 2√{5} and √{−20} = 2i√{5}.'
      because: "4 is the largest perfect square that divides 20, and √{4} = 2."
    - do: 'The fraction is now [[8 + 2i√{5}|4]]. Divide each part by 4: [[8|4]] + [[2√{5}|4]]i.'
      because: A fraction with a sum on top splits into one fraction for each part, each over the same bottom.
    - do: 'Reduce: [[8|4]] = 2 and [[2√{5}|4]] = [[√{5}|2]]. So the answer is 2 + [[√{5}|2]]i.'
      because: "2 divides both the 2 in front of √{5} and the 4, leaving [[1|2]]."
    a: "2 + [[√{5}|2]]i"
    check: 'Multiply back: 4(2 + [[√{5}|2]]i) = 8 + 2√{5}i = 8 + 2i√{5}, and 2i√{5} is √{−20}. The same number is also written 2 + [[i√{5}|2]]; with decimals it is about 2 + 1.118i.'
  counter:
  - wrong: '[[8 + 2i√{5}|4]] = 2 + 2i√{5}'
    why: The 4 divides the whole top, so it divides the i term too, not only the 8.
    right: '[[8 + 2i√{5}|4]] = 2 + [[√{5}|2]]i.'
  - wrong: √{−20} = −2√{5}
    why: A negative under a root does not come out as a minus sign; it comes out as i. (−2√{5})² = 20, not −20.
    right: √{−20} = 2i√{5}, because (2i√{5})² = 4 · 5 · i² = −20.
- title: Putting a complex number into a fraction
  plain: Some formulas are fractions, such as f(x) = [[x − 1|x + 3]]. Putting a complex number into one of them takes two moves you already know. First put the number into the top and into the bottom, and finish each into the form a + bi. Then the result is one complex number divided by another, so multiply the top and the bottom by the conjugate of the bottom, as in the main example of this lesson.
  facts:
  - 'Step 1: replace x on the top and on the bottom with the number, in brackets.'
  - 'Step 2: finish the top and the bottom, each as one complex number a + bi.'
  - 'Step 3: multiply the top and the bottom by the conjugate of the bottom. A bottom c + di becomes c² + d², a real number.'
  - 'Step 4: divide each part of the top by that real number, and reduce.'
  - 'A number that makes the bottom 0 cannot go in: dividing by 0 has no answer.'
  visual:
    kind: note
    params:
      lines:
      - f(2i) = [[2i − 1|2i + 3]] = [[−1 + 2i|3 + 2i]]
      - times [[3 − 2i|3 − 2i]]
      - 'top: (−1 + 2i)(3 − 2i) = 1 + 8i'
      - 'bottom: 3² + 2² = 13'
      - f(2i) = [[1|13]] + [[8|13]]i
    caption: Substitute, tidy the top and the bottom, then clear i out of the bottom with the conjugate.
  example:
    id: college-algebra/complex-numbers/the-conjugate-and-dividing-complex-numbers/parts/putting-a-complex-number-into-a-fraction/example
    title: A complex input to a fraction
    q: 'Let f(x) = [[x − 1|x + 3]]. Find f(2i) and write it in the form a + bi. In plain words: put 2i in place of x on the top and on the bottom, then divide.'
    hints:
    - f(2i) = [[2i − 1|2i + 3]]. Write the top as −1 + 2i and the bottom as 3 + 2i.
    - The conjugate of 3 + 2i is 3 − 2i. Multiply the top and the bottom by it.
    steps:
    - do: 'Put 2i in place of x: f(2i) = [[2i − 1|2i + 3]] = [[−1 + 2i|3 + 2i]].'
      because: Writing each as real part first, then i part, makes the next step easier to read.
    - do: The bottom is 3 + 2i, so multiply the top and the bottom by its conjugate, 3 − 2i.
      because: '[[3 − 2i|3 − 2i]] = 1, so the value does not change, and the bottom becomes a real number.'
    - do: 'Top: (−1 + 2i)(3 − 2i) = −3 + 2i + 6i − 4i² = −3 + 8i + 4 = 1 + 8i.'
      because: Four products, then −4i² = −4 · (−1) = 4.
    - do: 'Bottom: (3 + 2i)(3 − 2i) = 3² + 2² = 9 + 4 = 13.'
      because: A number times its conjugate is a² + b².
    - do: 'Divide each part by 13: f(2i) = [[1|13]] + [[8|13]]i.'
      because: "13 does not divide 1 or 8, so the fractions are already reduced."
    a: f(2i) = [[1|13]] + [[8|13]]i
    check: 'Multiply back by the bottom: (1 + 8i)(3 + 2i) = 3 + 2i + 24i + 16i² = −13 + 26i, and [[−13 + 26i|13]] = −1 + 2i, the top we started with.'
  counter:
  - wrong: f(2i) = [[2i − 1|2i + 3]] = [[−1|3]], because the 2i on the top and on the bottom cancel.
    why: Only a factor that multiplies the whole top and the whole bottom can cancel. Here 2i is added, not multiplied, so it cannot be crossed out.
    right: 'Multiply by the conjugate of the bottom: f(2i) = [[1|13]] + [[8|13]]i.'
  - wrong: Multiply the top and the bottom by −1 − 2i, the conjugate of the top.
    why: The goal is a real bottom. Only the conjugate of the bottom does that; the top's conjugate leaves i on the bottom.
    right: Multiply by 3 − 2i, the conjugate of the bottom, 3 + 2i.
- title: Several steps before one division
  plain: 'Some problems stack the moves of this unit: a product or a square on top, a square on the bottom, or two fractions added together. Work like a cook following a recipe, who finishes each part of the dish before serving. Tidy the top into one complex number, tidy the bottom into one complex number, and only then divide with the conjugate. When two fractions are added, divide each one first, then add the two answers part by part.'
  facts:
  - Finish the top and the bottom first, each as one number a + bi.
  - 'A square on the bottom is worked out before the conjugate is chosen: (1 − i)² = −2i.'
  - 'The conjugate of a lone i term bi is −bi: the conjugate of −2i is 2i.'
  - 'Two fractions added: divide each one on its own, then add real parts and i parts.'
  - 'Check at the end: the answer times the bottom gives back the top.'
  - 'Finish the product before choosing how to divide: multiply out (7 + 4i)(5 − 6i) first.'
  visual:
    kind: note
    params:
      lines:
      - '[[(7 + 4i)(5 − 6i)|4 − 7i]]'
      - 'top: (7 + 4i)(5 − 6i) = 59 − 22i'
      - '[[59 − 22i|4 − 7i]] times [[4 + 7i|4 + 7i]]'
      - = [[390 + 325i|65]]
      - = 6 + 5i
    caption: Make the top one number first, then divide with the conjugate of the bottom.
  example:
    id: college-algebra/complex-numbers/the-conjugate-and-dividing-complex-numbers/parts/several-steps-before-one-division/example
    title: A product on top, then a division
    q: 'Simplify [[(7 + 4i)(5 − 6i)|4 − 7i]] and write it in the form a + bi. In plain words: multiply out the top, then divide by the bottom.'
    hints:
    - Multiply the two brackets on top using four products.
    - Then multiply the top and the bottom by 4 + 7i, the conjugate of the bottom.
    steps:
    - do: 'Multiply the top: (7 + 4i)(5 − 6i) = 35 − 42i + 20i − 24i².'
      because: Each part of the first bracket multiplies each part of the second.
    - do: 'Replace i² with −1: 35 − 22i + 24 = 59 − 22i.'
      because: −24i² = 24, and −42i + 20i = −22i.
    - do: Divide [[59 − 22i|4 − 7i]] by multiplying the top and bottom by 4 + 7i.
      because: "4 + 7i is the conjugate of the bottom, 4 − 7i."
    - do: 'Top: (59 − 22i)(4 + 7i) = 236 + 413i − 88i − 154i² = 390 + 325i.'
      because: The real parts are 236 + 154 = 390. The i parts are 413i − 88i = 325i.
    - do: 'Bottom: (4 − 7i)(4 + 7i) = 4² + 7² = 65.'
      because: Multiplying by the conjugate cancels the i terms.
    - do: 'Divide each part by 65: [[390|65]] + [[325|65]]i = 6 + 5i.'
      because: Both fractions reduce by 65.
    a: "6 + 5i"
    check: 'Multiply back: (6 + 5i)(4 − 7i) = 24 − 42i + 20i − 35i² = 59 − 22i, the top after it is multiplied out.'
  counter:
  - wrong: In [[(7 + 4i)(5 − 6i)|4 − 7i]], cross out the i terms on the top and bottom.
    why: Only a factor that multiplies the whole top and the whole bottom can cancel. These i terms are added, not multiplied.
    right: Expand the top to 59 − 22i, then use the conjugate of 4 − 7i. The quotient is 6 + 5i.
  - wrong: '[[1 + i|i]] + [[2|1 − i]] = [[3 + i|1]] = 3 + i'
    why: Fractions with different bottoms do not add top to top and bottom to bottom, for complex numbers or for ordinary ones.
    right: 'Divide each fraction first: [[1 + i|i]] = 1 − i and [[2|1 − i]] = 1 + i, so the sum is 2.'
```

## Common mistakes

```quarry-counter
- wrong: The conjugate of 3 + 2i is −3 − 2i, flipping both signs.
  why: 'Flipping both signs gives the negative of the number, not its conjugate. Test it: (3 + 2i)(−3 − 2i) = −9 − 6i − 6i − 4i² = −5 − 12i. The i is still there, so this partner does not clear the bottom.'
  right: 'Flip only the sign in front of the i part: the conjugate is 3 − 2i, and (3 + 2i)(3 − 2i) = 13.'
- wrong: (3 + 2i)(3 − 2i) = 9 − 4 = 5.
  why: The last piece is −4i², not −4. Since i² = −1, it becomes +4.
  right: (3 + 2i)(3 − 2i) = 9 + 4 = 13. The bottom is always a sum of two squares.
- wrong: 'Multiplying only the bottom by the conjugate: [[10 + 11i|3 + 2i]] becomes [[10 + 11i|13]].'
  why: Changing the bottom alone changes the value of the fraction, the same way [[1|2]] is not [[1|6]].
  right: 'Multiply the top by 3 − 2i as well: [[(10 + 11i)(3 − 2i)|13]] = [[52 + 13i|13]] = 4 + i.'
- wrong: 'Dividing piece by piece: [[10 + 11i|3 + 2i]] = [[10|3]] + [[11|2]]i.'
  why: 'Division does not split across a sum on the bottom. Multiply back to test: the real part of (3 + 2i)([[10|3]] + [[11|2]]i) is 10 + 11i² = 10 − 11 = −1, not 10.'
  right: Use the conjugate of the bottom first. The answer is 4 + i.
- wrong: 'Using the conjugate of the top: multiplying [[10 + 11i|3 + 2i]] by [[10 − 11i|10 − 11i]].'
  why: 'The value does not change, but the step does not help: the top becomes real, 100 + 121 = 221, while the bottom becomes (3 + 2i)(10 − 11i) = 52 − 13i, which still has an i. The goal is a real bottom.'
  right: 'Use the conjugate of the bottom: 3 − 2i.'
- wrong: Reaching for the conjugate when the bottom is already real, as in [[8 + 6i|2]].
  why: It still gives the right answer, but the method exists to remove an i from the bottom. Here there is none, so the extra work gains nothing.
  right: 'Divide each piece by 2: [[8|2]] + [[6|2]]i = 4 + 3i.'
```

## Tips

- Memory cue: the conjugate changes one sign only, the one in front of the i part. The real part never changes, even when it is negative.
- Bottom shortcut: square, square, add. For 3 + 2i the bottom becomes 3² + 2² = 13. It is never negative and never contains i. If yours does, redo it.
- Check every division by multiplying: answer × original bottom must equal the original top.
- Keep the bottom as one number until the very end, then divide each piece of the top by it.
- Put parentheses around the top and around the conjugate before multiplying. Most sign errors come from a missing parenthesis.
- A real number is its own conjugate, and the conjugate of the conjugate is the number you started with, the same as reflecting twice in the lake.

## Reminders

```quarry-remind
- skill: The imaginary unit
  text: i² = −1, so 2i × 2i = 4i² = −4, and −4i² = +4.
- skill: Multiplying two binomials
  text: 'Each piece of the first times each piece of the second: (3 + 2i)(4 + i) = 12 + 3i + 8i + 2i².'
- skill: Multiplying by 1
  text: 'A nonzero number over itself is 1, and multiplying by 1 keeps the value: [[1|2]] × [[3|3]] = [[3|6]], which is still one half.'
- skill: Dividing a sum by a number
  text: 'Divide each piece: [[8 + 6|2]] = [[8|2]] + [[6|2]] = 4 + 3 = 7.'
- skill: Reducing a fraction
  text: 'Divide top and bottom by the same nonzero number: [[6|20]] = [[3|10]], dividing both by 2.'
- skill: Negative times negative
  text: 'Two negatives multiply to a positive: −4 × (−1) = 4.'
- skill: Collecting like pieces
  text: 'Real pieces go with real pieces and i pieces with i pieces: 30 + 22 − 20i + 33i = 52 + 13i.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: write the conjugate'
  q: 'Write the complex conjugate of each number: 5 + 2i, −3 − 7i, 6i, and 4. In plain words: keep the real part and flip the sign of the imaginary part.'
  steps:
  - do: "5 + 2i becomes 5 − 2i."
    because: The real part 5 stays. The sign in front of 2i flips from plus to minus.
  - do: −3 − 7i becomes −3 + 7i.
    because: The real part −3 stays exactly as it is, minus sign included. Only the sign in front of 7i flips.
  - do: "6i is 0 + 6i, so it becomes 0 − 6i = −6i."
    because: A number with no real part has real part 0. The i part still flips.
  - do: "4 is 4 + 0i, so it becomes 4 − 0i = 4."
    because: A real number has imaginary part 0, and flipping the sign of 0 changes nothing. A real number is its own conjugate.
  a: "5 − 2i\n−3 + 7i\n−6i\n4"
  check: 'Add each number to its conjugate. The i pieces must cancel: (5 + 2i) + (5 − 2i) = 10. (−3 − 7i) + (−3 + 7i) = −6. 6i + (−6i) = 0. 4 + 4 = 8. No i is left in any sum.'
  id: college-algebra/complex-numbers/the-conjugate-and-dividing-complex-numbers/ladder/rung-1-write-the-conjugate
- title: 'Rung 2: a number times its conjugate'
  q: 'Multiply (2 + 5i)(2 − 5i). In plain words: multiply a number by its mirror twin and see what is left.'
  steps:
  - do: 'Multiply each piece by each piece: 2 × 2 = 4, 2 × (−5i) = −10i, 5i × 2 = 10i, 5i × (−5i) = −25i².'
    because: Multiplying two binomials takes four small products.
  - do: 'Add them: 4 − 10i + 10i − 25i² = 4 − 25i².'
    because: −10i and +10i are opposites, so they cancel.
  - do: 'Replace i² with −1: −25i² = −25 × (−1) = 25.'
    because: i² = −1 is the definition of the imaginary unit, and a negative times a negative is positive.
  - do: 'Finish: 4 + 25 = 29.'
    because: Only real pieces remain.
  a: "29"
  check: 'Use the pattern a² + b² with a = 2 and b = 5: 2² + 5² = 4 + 25 = 29. Same number.'
  visual:
    kind: area
    params:
      rows:
      - "2"
      - "5i"
      cols:
      - "2"
      - −5i
      cells:
      - - "4"
        - −10i
      - - "10i"
        - −25i² = 25
    caption: The i cells −10i and 10i cancel, and the other two cells add to 4 + 25 = 29.
  id: college-algebra/complex-numbers/the-conjugate-and-dividing-complex-numbers/ladder/rung-2-a-number-times-its-conjugate
- title: 'Rung 3: a real number on top'
  q: 'Divide: [[10|1 + 3i]]. In plain words: find the number that, multiplied by 1 + 3i, gives 10.'
  steps:
  - do: The conjugate of the bottom 1 + 3i is 1 − 3i.
    because: Keep the real part 1, flip the sign in front of 3i.
  - do: 'Multiply top and bottom by 1 − 3i: [[10(1 − 3i)|(1 + 3i)(1 − 3i)]].'
    because: Multiplying top and bottom by the same number is multiplying by 1.
  - do: 'Bottom: 1² + 3² = 1 + 9 = 10.'
    because: A number times its conjugate is the real part squared plus the number beside i squared.
  - do: 'Top: 10(1 − 3i) = 10 − 30i.'
    because: The 10 multiplies both pieces inside the parentheses.
  - do: 'Split: [[10 − 30i|10]] = [[10|10]] − [[30|10]]i = 1 − 3i.'
    because: Each piece of the top is divided by 10.
  a: "1 − 3i"
  check: 'Multiply back: (1 + 3i)(1 − 3i) = 1 − 3i + 3i − 9i² = 1 + 9 = 10, the original top.'
  id: college-algebra/complex-numbers/the-conjugate-and-dividing-complex-numbers/ladder/rung-3-a-real-number-on-top
- title: 'Rung 4: only an i term on the bottom'
  q: 'Divide: [[6 + 4i|2i]]. In plain words: find the number that, multiplied by 2i, gives 6 + 4i.'
  steps:
  - do: Write the bottom as 0 + 2i. Its conjugate is 0 − 2i = −2i.
    because: The real part is 0 and stays 0. The sign of the i part flips.
  - do: 'Multiply top and bottom by −2i: [[(6 + 4i)(−2i)|(2i)(−2i)]].'
    because: The same number on top and bottom keeps the value the same.
  - do: 'Bottom: (2i)(−2i) = −4i² = 4.'
    because: i² = −1, so −4 × (−1) = +4. The i is gone from the bottom.
  - do: 'Top: (6 + 4i)(−2i) = −12i − 8i² = −12i + 8 = 8 − 12i.'
    because: "6 × (−2i) = −12i and 4i × (−2i) = −8i², which is +8."
  - do: 'Split: [[8 − 12i|4]] = [[8|4]] − [[12|4]]i = 2 − 3i.'
    because: Each piece of the top is divided by 4.
  a: "2 − 3i"
  check: 'Multiply back: 2i(2 − 3i) = 4i − 6i² = 4i + 6 = 6 + 4i, the original top.'
  id: college-algebra/complex-numbers/the-conjugate-and-dividing-complex-numbers/ladder/rung-4-only-an-i-term-on-the-bottom
- title: 'Rung 5: a minus sign on the bottom'
  q: 'Divide: [[7 − 4i|2 − 3i]]. In plain words: find the number that, multiplied by 2 − 3i, gives 7 − 4i.'
  steps:
  - do: The conjugate of the bottom 2 − 3i is 2 + 3i.
    because: The sign in front of 3i is a minus, so it flips to a plus. The real part 2 stays.
  - do: 'Multiply top and bottom by 2 + 3i: [[(7 − 4i)(2 + 3i)|(2 − 3i)(2 + 3i)]].'
    because: '[[2 + 3i|2 + 3i]] is 1, so the value does not change.'
  - do: 'Bottom: (2 − 3i)(2 + 3i) = 4 + 6i − 6i − 9i² = 4 + 9 = 13.'
    because: The i pieces cancel and −9i² = +9. The bottom is still a sum of squares, 2² + 3², even though the bottom had a minus.
  - do: 'Top: (7 − 4i)(2 + 3i) = 14 + 21i − 8i − 12i².'
    because: 'Four products: 7 × 2, 7 × 3i, −4i × 2, −4i × 3i.'
  - do: 'Replace i² with −1 and collect: 14 + 12 + 21i − 8i = 26 + 13i.'
    because: '−12i² = +12. Real pieces: 14 + 12 = 26. The i pieces: 21i − 8i = 13i.'
  - do: 'Split: [[26 + 13i|13]] = [[26|13]] + [[13|13]]i = 2 + i.'
    because: Each piece of the top is divided by 13.
  a: "2 + i"
  check: 'Multiply back: (2 − 3i)(2 + i) = 4 + 2i − 6i − 3i² = 4 − 4i + 3 = 7 − 4i, the original top.'
  id: college-algebra/complex-numbers/the-conjugate-and-dividing-complex-numbers/ladder/rung-5-a-minus-sign-on-the-bottom
- title: 'Rung 6: the answer has fractions'
  q: 'Divide: [[1 + i|1 + 2i]]. In plain words: find the number that, multiplied by 1 + 2i, gives 1 + i. Write it in the form a + bi.'
  steps:
  - do: The conjugate of the bottom 1 + 2i is 1 − 2i.
    because: Keep the real part 1, flip the sign in front of 2i.
  - do: 'Multiply top and bottom by 1 − 2i: [[(1 + i)(1 − 2i)|(1 + 2i)(1 − 2i)]].'
    because: Multiplying top and bottom by the same number is multiplying by 1.
  - do: 'Bottom: 1² + 2² = 1 + 4 = 5.'
    because: A number times its conjugate is a² + b².
  - do: 'Top: (1 + i)(1 − 2i) = 1 − 2i + i − 2i² = 1 − i + 2 = 3 − i.'
    because: −2i + i = −i, and −2i² = +2, so the real pieces are 1 + 2 = 3.
  - do: 'Split: [[3 − i|5]] = [[3|5]] − [[1|5]]i.'
    because: Each piece of the top is divided by 5. Neither fraction reduces, so they stay as fractions. That is a normal answer.
  a: '[[3|5]] − [[1|5]]i'
  check: 'The answer is [[3 − i|5]]. Multiply its top by the original bottom: (3 − i)(1 + 2i) = 3 + 6i − i − 2i² = 3 + 5i + 2 = 5 + 5i. Divide by the 5: [[5 + 5i|5]] = 1 + i, the original top.'
  id: college-algebra/complex-numbers/the-conjugate-and-dividing-complex-numbers/ladder/rung-6-the-answer-has-fractions
- title: 'Rung 7: fractions that must be reduced'
  q: 'Divide: [[1 + 5i|2 + 4i]]. In plain words: find the number that, multiplied by 2 + 4i, gives 1 + 5i. Write it in the form a + bi with reduced fractions.'
  steps:
  - do: The conjugate of the bottom 2 + 4i is 2 − 4i.
    because: Keep the real part 2, flip the sign in front of 4i.
  - do: 'Multiply top and bottom by 2 − 4i: [[(1 + 5i)(2 − 4i)|(2 + 4i)(2 − 4i)]].'
    because: The same number on top and bottom keeps the value the same.
  - do: 'Bottom: 2² + 4² = 4 + 16 = 20.'
    because: A number times its conjugate is a² + b².
  - do: 'Top: (1 + 5i)(2 − 4i) = 2 − 4i + 10i − 20i².'
    because: 'Four products: 1 × 2, 1 × (−4i), 5i × 2, 5i × (−4i).'
  - do: 'Replace i² with −1 and collect: 2 + 20 − 4i + 10i = 22 + 6i.'
    because: '−20i² = +20. Real pieces: 2 + 20 = 22. The i pieces: −4i + 10i = 6i.'
  - do: 'Split: [[22 + 6i|20]] = [[22|20]] + [[6|20]]i.'
    because: Each piece of the top is divided by 20.
  - do: 'Reduce each fraction: [[22|20]] = [[11|10]] and [[6|20]] = [[3|10]].'
    because: Top and bottom of each fraction can both be divided by 2.
  a: '[[11|10]] + [[3|10]]i'
  check: 'The answer is [[11 + 3i|10]]. Multiply its top by the original bottom: (11 + 3i)(2 + 4i) = 22 + 44i + 6i + 12i² = 22 + 50i − 12 = 10 + 50i. Divide by the 10: [[10 + 50i|10]] = 1 + 5i, the original top.'
  id: college-algebra/complex-numbers/the-conjugate-and-dividing-complex-numbers/ladder/rung-7-fractions-that-must-be-reduced
- id: college-algebra/complex-numbers/the-conjugate-and-dividing-complex-numbers/ladder/rung-8-dividing-by-a-plain-number
  title: 'Rung 8: dividing by a plain number'
  q: 'Divide: [[26 − 39i|13]]. In plain words: share both parts of 26 − 39i by 13.'
  hints:
  - The bottom is a nonzero real number, so divide each part by it.
  - "26 = 13 · 2 and 39 = 13 · 3."
  steps:
  - do: 'Split the fraction: [[26 − 39i|13]] = [[26|13]] − [[39|13]]i.'
    because: The 13 divides the whole top, both of its parts.
  - do: 'Divide: [[26|13]] = 2 and [[39|13]] = 3. The answer is 2 − 3i.'
    because: Each fraction has a factor of 13 on the top and bottom.
  a: "2 − 3i"
  check: 'Multiply back: 13(2 − 3i) = 26 − 39i. A second way is to factor the top as 13(2 − 3i), then cancel its common factor of 13 with the bottom.'
- id: college-algebra/complex-numbers/the-conjugate-and-dividing-complex-numbers/ladder/rung-9-a-plain-number-that-leaves-a-fraction
  title: 'Rung 9: a plain number that leaves a fraction'
  q: 'Divide: [[10 − 4i|4]]. In plain words: share both parts of 10 − 4i by 4, and reduce each fraction.'
  hints:
  - Divide 10 by 4 and divide −4 by 4, each on its own.
  - '[[10|4]] reduces by 2.'
  steps:
  - do: 'Split the fraction: [[10 − 4i|4]] = [[10|4]] − [[4|4]]i.'
    because: The 4 divides each part of the top.
  - do: 'Reduce: [[10|4]] = [[5|2]] and [[4|4]] = 1, so the answer is [[5|2]] − i.'
    because: "2 divides both 10 and 4; any number over itself is 1."
  a: '[[5|2]] − i'
  check: 'Multiply back: 4([[5|2]] − i) = 10 − 4i. As a decimal the real part is 2.5.'
- id: college-algebra/complex-numbers/the-conjugate-and-dividing-complex-numbers/ladder/rung-10-a-quadratic-formula-answer
  title: 'Rung 10: a quadratic-formula answer'
  q: 'Simplify [[−6 + √{−18}|6]] and write it in the form a + bi. In plain words: turn the root into an i term, then divide both parts by 6.'
  hints:
  - √{−18} = i√{18}, and 18 = 9 · 2.
  - After the root is 3i√{2}, divide −6 by 6 and 3i√{2} by 6.
  steps:
  - do: 'Write the root with i: √{−18} = i√{18} = 3i√{2}.'
    because: "9 is the largest perfect square in 18, and √{9} = 3."
  - do: The fraction is [[−6 + 3i√{2}|6]] = [[−6|6]] + [[3√{2}|6]]i.
    because: The 6 divides each part of the top.
  - do: 'Reduce: [[−6|6]] = −1 and [[3√{2}|6]] = [[√{2}|2]]. So the answer is −1 + [[√{2}|2]]i.'
    because: "3 divides both the 3 and the 6, leaving [[1|2]]."
  a: −1 + [[√{2}|2]]i
  check: 'Multiply back: 6(−1 + [[√{2}|2]]i) = −6 + 3i√{2}, and (3i√{2})² = 9 · 2 · i² = −18, so 3i√{2} is √{−18}. With decimals the answer is about −1 + 0.707i.'
- id: college-algebra/complex-numbers/the-conjugate-and-dividing-complex-numbers/ladder/rung-11-a-lone-i-term-into-a-fraction
  title: 'Rung 11: a lone i term into a fraction'
  q: 'Let f(x) = [[x + 4|1 − x]]. Find f(3i) and write it in the form a + bi. In plain words: put 3i in place of x on the top and on the bottom, then divide.'
  hints:
  - The top is 4 + 3i and the bottom is 1 − 3i. The conjugate of the bottom is 1 + 3i.
  - (1 − 3i)(1 + 3i) = 1² + 3² = 10.
  steps:
  - do: 'Put 3i in place of x: f(3i) = [[3i + 4|1 − 3i]] = [[4 + 3i|1 − 3i]].'
    because: Every x becomes 3i.
  - do: Multiply the top and the bottom by 1 + 3i, the conjugate of 1 − 3i.
    because: This makes the bottom a real number.
  - do: 'Top: (4 + 3i)(1 + 3i) = 4 + 12i + 3i + 9i² = 4 + 15i − 9 = −5 + 15i.'
    because: Four products, then 9i² = −9.
  - do: 'Bottom: (1 − 3i)(1 + 3i) = 1 + 9 = 10.'
    because: A number times its conjugate is a² + b².
  - do: 'Divide each part by 10 and reduce: [[−5|10]] + [[15|10]]i = −[[1|2]] + [[3|2]]i.'
    because: "5 divides 5, 15 and 10."
  a: f(3i) = −[[1|2]] + [[3|2]]i
  check: 'Multiply back by the bottom: (−[[1|2]] + [[3|2]]i)(1 − 3i) = −[[1|2]] + [[3|2]]i + [[3|2]]i − [[9|2]]i² = −[[1|2]] + [[9|2]] + 3i = 4 + 3i, the top.'
- id: college-algebra/complex-numbers/the-conjugate-and-dividing-complex-numbers/ladder/rung-12-a-complex-input-on-the-top-and-the-bottom
  title: 'Rung 12: a complex input on the top and the bottom'
  q: 'Let g(x) = [[2x|x + 1]]. Find g(1 + i) and write it in the form a + bi. In plain words: put 1 + i in place of x on the top and on the bottom, then divide.'
  hints:
  - The top is 2(1 + i) = 2 + 2i and the bottom is (1 + i) + 1 = 2 + i.
  - The conjugate of 2 + i is 2 − i, and (2 + i)(2 − i) = 5.
  steps:
  - do: 'Put 1 + i in place of x: top 2(1 + i) = 2 + 2i, bottom (1 + i) + 1 = 2 + i.'
    because: Every x becomes 1 + i.
  - do: Multiply the top and the bottom by 2 − i, the conjugate of 2 + i.
    because: This makes the bottom a real number.
  - do: 'Top: (2 + 2i)(2 − i) = 4 − 2i + 4i − 2i² = 4 + 2i + 2 = 6 + 2i.'
    because: Four products, then −2i² = 2.
  - do: 'Bottom: (2 + i)(2 − i) = 4 + 1 = 5.'
    because: a² + b² with a = 2 and b = 1.
  - do: 'Divide each part by 5: g(1 + i) = [[6|5]] + [[2|5]]i.'
    because: "5 does not divide 6 or 2, so the fractions stay."
  a: g(1 + i) = [[6|5]] + [[2|5]]i
  check: 'Multiply back by the bottom: ([[6|5]] + [[2|5]]i)(2 + i) = [[12|5]] + [[6|5]]i + [[4|5]]i + [[2|5]]i² = [[10|5]] + [[10|5]]i = 2 + 2i, the top.'
- id: college-algebra/complex-numbers/the-conjugate-and-dividing-complex-numbers/ladder/rung-13-a-square-on-the-top-and-on-the-bottom
  title: 'Rung 13: a square on the top and on the bottom'
  q: 'Simplify [[(2 + i)²|(1 − i)²]] and write it in the form a + bi. In plain words: square the top, square the bottom, then divide.'
  hints:
  - (2 + i)² = 3 + 4i and (1 − i)² = −2i.
  - The bottom −2i has conjugate 2i, and (−2i)(2i) = −4i² = 4.
  steps:
  - do: 'Square the top: (2 + i)² = 4 + 2i + 2i + i² = 3 + 4i.'
    because: Four products, then i² = −1.
  - do: 'Square the bottom: (1 − i)² = 1 − i − i + i² = −2i.'
    because: The real parts 1 and −1 cancel.
  - do: Multiply the top and the bottom of [[3 + 4i|−2i]] by 2i, the conjugate of −2i.
    because: This makes the bottom real.
  - do: 'Top: (3 + 4i)(2i) = 6i + 8i² = −8 + 6i. Bottom: (−2i)(2i) = −4i² = 4.'
    because: i² = −1 in each.
  - do: 'Divide each part by 4: [[−8|4]] + [[6|4]]i = −2 + [[3|2]]i.'
    because: '[[6|4]] reduces by 2 to [[3|2]].'
  a: −2 + [[3|2]]i
  check: 'Multiply back by the bottom: (−2 + [[3|2]]i)(−2i) = 4i − 3i² = 3 + 4i, which is (2 + i)².'
- id: college-algebra/complex-numbers/the-conjugate-and-dividing-complex-numbers/ladder/rung-14-two-fractions-added
  title: 'Rung 14: two fractions added'
  q: 'Simplify [[2 − 3i|i]] + [[5 + i|1 + i]] and write it in the form a + bi. In plain words: divide each fraction on its own, then add the two answers.'
  hints:
  - The conjugate of i is −i, and i · (−i) = −i² = 1.
  - Finish each fraction as a + bi, then add the real parts and the i parts.
  steps:
  - do: 'First fraction: multiply the top and the bottom by −i. Top: (2 − 3i)(−i) = −2i + 3i² = −3 − 2i. Bottom: i · (−i) = −i² = 1. So [[2 − 3i|i]] = −3 − 2i.'
    because: −i is the conjugate of i, and 3i² = −3.
  - do: 'Second fraction: multiply the top and the bottom by 1 − i. Top: (5 + i)(1 − i) = 5 − 5i + i − i² = 6 − 4i. Bottom: 1² + 1² = 2. So [[5 + i|1 + i]] = 3 − 2i.'
    because: −i² = 1, and [[6 − 4i|2]] = 3 − 2i.
  - do: 'Add: (−3 − 2i) + (3 − 2i). Real parts: −3 + 3 = 0. Imaginary parts: −2i − 2i = −4i.'
    because: Real with real, i with i.
  - do: So the sum is −4i, which is 0 − 4i in the form a + bi.
    because: The real part is 0.
  a: −4i
  check: 'Multiply each piece back: (−3 − 2i) · i = −3i − 2i² = 2 − 3i, and (3 − 2i)(1 + i) = 3 + 3i − 2i − 2i² = 5 + i. Both tops come back.'
```

## Flash cards

```quarry-flash
- id: college-algebra/complex-numbers/the-conjugate-and-dividing-complex-numbers/flash/what-is-the-complex-conjugate-of
  q: What is the complex conjugate of 5 − 4i?
  a: "5 + 4i. Keep the real part and flip the sign of the imaginary part, like a tree and its reflection in a still lake."
- id: college-algebra/complex-numbers/the-conjugate-and-dividing-complex-numbers/flash/what-do-you-get-when-you
  q: What do you get when you multiply 2 + 5i by its complex conjugate?
  a: "29. The product is 2² + 5² = 4 + 25 = 29, a plain real number with no i."
- id: college-algebra/complex-numbers/the-conjugate-and-dividing-complex-numbers/flash/a-number-times-its-conjugate-has
  q: (a + bi)(a − bi), a number times its conjugate, equals a² + b². Why is the sign a plus and not a minus?
  a: The last piece of the product is −b²i². Because i² = −1, it turns into +b². The result is a sum of two squares, so it can never be negative.
- id: college-algebra/complex-numbers/the-conjugate-and-dividing-complex-numbers/flash/divide-5-1-2i
  q: 'Divide: [[5|1 + 2i]]'
  a: "1 − 2i. Multiply top and bottom by 1 − 2i, the conjugate of the bottom. The bottom becomes 1² + 2² = 5. The top becomes 5 − 10i. Split: [[5|5]] − [[10|5]]i = 1 − 2i.\nCheck: (1 − 2i)(1 + 2i) = 1 + 4 = 5, the original top."
```

## What to keep

- What a test asks from this lesson: divide by a complex number, by a lone i term and by a plain number, simplify a quadratic-formula answer, put a complex number into a fraction, and divide after a product or a square.
- Multiply the top and the bottom by the conjugate of the bottom; the bottom becomes a² + b².
- Finish the top and the bottom as single numbers before dividing, and divide by a plain number part by part.
