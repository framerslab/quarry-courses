---
id: "2c722a8f-35d1-58a6-9838-768d754e1007"
slug: overview
title: Complex numbers
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/complex-numbers
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - the-number-i-and-the-square-root-of-a-negative-number
  - a-complex-number-as-a-point-in-a-plane
  - adding-and-subtracting-complex-numbers
  - multiplying-complex-numbers
  - the-conjugate-and-dividing-complex-numbers
  - powers-of-i-repeat-every-four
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
---

# Complex numbers

## The story

**The big picture**
Complex numbers extend real-number arithmetic using i² = −1. You will learn to read, plot and calculate with numbers written as a + bi. Each lesson adds a skill you use in the next.

**The number i and the square root of a negative number**: Rewrite negative square roots with i and simplify the remaining root.

**A complex number as a point in a plane**: Identify the real and imaginary parts and plot their point.

**Adding and subtracting complex numbers**: Combine matching parts and handle subtraction signs.

**Multiplying complex numbers**: Distribute, replace i² with −1 and collect matching terms.

**The conjugate and dividing complex numbers**: Use a conjugate to make the denominator real.

**Powers of i repeat every four**: Use the remainder after division by four to simplify powers.

**What you can solve**
Simplify negative square roots; plot complex numbers; add, subtract, multiply and divide them; evaluate polynomials and fractions at complex inputs; check proposed solutions; simplify powers and expressions with brackets.

Some equations, such as x² + 1 = 0, have no answer among the real numbers, because no real number multiplied by itself gives a negative. This unit adds one new number, i, whose square is −1, and shows that the familiar laws of arithmetic (order, grouping and distributing) keep working. You first rewrite the square root of a negative number using i, then meet a complex number a + bi and place it as a point in a plane. Next come the operations: adding and subtracting part by part, multiplying by distributing and replacing i² with −1, and dividing with the help of the complex conjugate. The unit ends with the powers of i, which repeat in a loop of four.

## In picture-book words

```quarry-eli5
text: |-
  Picture a town with one long road running east and west. Every number you have used so far is a house on that road: 3 is three blocks east of the town center, and −3 is three blocks west. Multiply any of those numbers by itself and you get zero or a positive number, so no house on the road answers x² = −1. The fix is to let the town grow off the road. One block due north of the center sits a new number, the **imaginary unit** i, built so that i × i = −1. With it, √{−16} has an answer: 4i.

  Now every spot in town has an address with two numbers. The address 3 + 2i means 3 blocks east and 2 blocks north. That address is a **complex number**. The east or west number is the **real part**, the north or south number is the **imaginary part**, and the whole map is the **complex plane**. Adding two addresses is walking one set of directions and then the other: east blocks add to east blocks, north blocks add to north blocks. Subtracting walks the second set backward.

  Multiplying needs one new habit. Each part of the first number multiplies each part of the second, and wherever i × i shows up you write −1 in its place. Dividing uses the mirror address across the road, the **complex conjugate**: 3 − 2i for 3 + 2i, the same blocks east, but south in place of north. A number times its mirror address is a plain real number, here 3² + 2² = 13, and that clears the i out of the bottom of a fraction. Last, the powers of i walk around the center like left turns at a corner: i, −1, −i, 1, and after four turns you are back at the start.
visual:
  kind: graph
  params:
    fn: line
    m: 0
    c: 0
    xr:
    - -2
    - 5
    yr:
    - -3
    - 3
    points:
    - - 0
      - 1
      - i
    - - -1
      - 0
      - −1
    - - 0
      - -1
      - −i
    - - 1
      - 0
      - "1"
    - - 3
      - 2
      - "3 + 2i"
    - - 3
      - -2
      - "3 − 2i"
  caption: The flat line is the old number road, 3 + 2i sits 3 blocks east and 2 blocks north with its mirror twin 3 − 2i straight below it, and the four dots around the center are the powers of i.
```

## The plan

```quarry-plan
know:
- i² = −1. The imaginary unit i is defined by this fact (its opposite, −i, squares to −1 too), and every other fact in the unit leans on it.
- 'For a positive number a, √{−a} = i√{a}. Example: √{−16} = 4i. Write the i first, before you multiply any roots together.'
- Standard form is a + bi. The real part is a. The imaginary part is b, the number in front of i, without the i.
- 'Add and subtract part by part: real with real, i with i. Example: (3 + 2i) + (5 + 4i) = 8 + 6i.'
- The complex conjugate of a + bi is a − bi. Only the sign of the imaginary part flips.
- 'The powers of i loop in four: i, −1, −i, 1, then the list starts over.'
rebuild:
- 'The product formula (ac − bd) + (ad + bc)i. Do not memorize it. Multiply every part by every part, replace i² with −1, then collect. Example: (3 + 2i)(5 + 4i) = 15 + 12i + 10i + 8i² = 15 + 22i − 8 = 7 + 22i.'
- 'A number times its conjugate is a² + b². Do not memorize it. Multiply it out and watch the two i terms cancel: (3 + 2i)(3 − 2i) = 9 − 6i + 6i − 4i² = 9 + 4 = 13.'
- 'Dividing. Do not memorize the long formula. Remember the move: multiply the top and the bottom by the conjugate of the bottom, so the bottom becomes a real number.'
- 'A large power of i. Divide the exponent by 4 and keep only the remainder. Example: 47 ÷ 4 is 11 with remainder 3, so i^{47} = i³ = −i.'
- 'Why √{a} · √{b} = √{ab} fails when both numbers are negative. Rebuild it with one case: √{−4} · √{−9} = 2i · 3i = 6i² = −6, while √{36} = 6. The two answers disagree, so write each root with i first.'
- 'Plotting a + bi as the point (a, b): a along the horizontal real axis, b along the vertical imaginary axis. It is the same move as plotting any point, so there is nothing new to memorize.'
- 'Two complex numbers are equal only when their real parts match and their imaginary parts match. This follows from the map: two addresses are the same spot only when both numbers agree.'
sheet:
- i² = −1 and i = √{−1}
- √{−a} = i√{a} for a > 0. If two roots both hold negatives, write each with i before multiplying.
- 'a + bi is the point (a, b) in the complex plane: real part a across, imaginary part b up or down.'
- (a + bi) + (c + di) = (a + c) + (b + d)i
- (a + bi) − (c + di) = (a − c) + (b − d)i
- (a + bi)(c + di) = (ac − bd) + (ad + bc)i
- (a + bi)(a − bi) = a² + b²
- '[[a + bi|c + di]] = [[(a + bi)(c − di)|c² + d²]], bottom not 0'
- 'i^{n}, for a whole number n: divide n by 4. Remainder 1 gives i, remainder 2 gives −1, remainder 3 gives −i, remainder 0 gives 1.'
devices:
- 'i² = −1: i lives one block north of the road, because no house on the road can square to a negative.'
- '√{−a} = i√{a}: the minus sign walks out of the root and comes back as an i. Say **i first, then multiply**.'
- 'Standard form a + bi: read it as an address. The plain number is blocks east, and the number wearing the i tag is blocks north. The tag is not part of the imaginary part.'
- 'Adding and subtracting: **east with east, north with north**. The two kinds of blocks never mix.'
- 'Complex conjugate: a mirror in the lake. The spot along the shore stays, and up becomes down. One sign changes, the one on i.'
- 'Powers of i: start at 1, pointing east, and make one quarter turn left for each power: north, west, south, east, which reads i, −1, −i, 1. The two in the middle of the list carry the minus signs, and the fourth turn lands back on 1.'
```

## Refreshers

```quarry-refresh
title: Simplifying square roots
plain: 'For a number that is not negative, its square root is the number that is not negative and, multiplied by itself, gives it back: √{25} = 5 because 5 × 5 = 25. (−5 times itself is 25 as well, but the root sign means the one that is not negative.) Some roots, such as √{50}, do not come out whole. You can still tidy them. Think of unpacking a suitcase of socks: every complete pair can leave the suitcase, and the odd sock stays inside. A perfect square hidden inside the root is a complete pair. Pull it out, take its root, and leave the leftover under the root sign.'
steps:
- 'The problem: simplify √{50}. In plain words: rewrite it so the number left under the root sign is as small as possible.'
- 'List the perfect squares up to 50, the results of a whole number times itself: 1, 4, 9, 16, 25, 36, 49. Leaving out 0, these are the only whole numbers up to 50 whose roots come out whole.'
- Find the largest one that divides 50 with nothing left over. 49 and 36 do not. 25 does, because 50 ÷ 25 = 2.
- 'Rewrite the inside as a product: √{50} = √{25 × 2}. Nothing has changed yet, because 25 × 2 is 50.'
- 'Split the root over the multiplication: √{25 × 2} = √{25} × √{2}. This is allowed because neither 25 nor 2 is negative.'
- 'Take the root that comes out whole: √{25} = 5. The answer is 5√{2}, which means 5 × √{2}.'
- 'Check by squaring: (5√{2}) × (5√{2}) = 5 × 5 × √{2} × √{2} = 25 × 2 = 50. A second check with a calculator: √{2} ≈ 1.414, so 5√{2} ≈ 7.07, and 7.07 × 7.07 ≈ 49.98, which is 50 up to rounding.'
why: 'The split √{a × b} = √{a} × √{b} works whenever a and b are zero or positive. Reason: multiply √{a} × √{b} by itself and regroup. You get √{a} × √{a} × √{b} × √{b}, which is a × b. So √{a} × √{b} is a number that is not negative and whose square is a × b, and that is what √{a × b} means. The split breaks when both numbers are negative, which matters later in this unit.'
tryit:
- q: Simplify √{72}.
  a: "6√{2}. The largest perfect square that divides 72 is 36, and 72 = 36 × 2, so √{72} = √{36} × √{2} = 6√{2}. Check: 6 × 6 × 2 = 72."
  id: college-algebra/complex-numbers/refresh/simplifying-square-roots/try/simplify-72
- q: Simplify √{48}.
  a: "4√{3}. 48 = 16 × 3, so √{48} = √{16} × √{3} = 4√{3}. Check: 4 × 4 × 3 = 48."
  id: college-algebra/complex-numbers/refresh/simplifying-square-roots/try/simplify-48
- q: Simplify √{45}.
  a: "3√{5}. 45 = 9 × 5, so √{45} = √{9} × √{5} = 3√{5}. Check: 3 × 3 × 5 = 45."
  id: college-algebra/complex-numbers/refresh/simplifying-square-roots/try/simplify-45
counter:
- wrong: √{50} = √{25} + √{25} = 5 + 5 = 10
  why: A root does not split over addition. 10 × 10 = 100, not 50.
  right: 'Split only over multiplication: √{50} = √{25} × √{2} = 5√{2}.'
- wrong: √{72} = √{9 × 8} = 3√{8}, and stop there.
  why: "8 still hides the perfect square 4, so the root is not fully simplified."
  right: "3√{8} = 3 × √{4} × √{2} = 3 × 2 × √{2} = 6√{2}. Using the largest perfect square, 36, gets there in one move."
tips:
- 'To check a simplified root, square it: the outside number times itself, times the inside number, must give back the original. For 5√{2}: 5 × 5 × 2 = 50.'
- If you cannot spot the largest perfect square, pull out any perfect square larger than 1 that you see, and repeat until none is left inside.
visual:
  kind: note
  params:
    lines:
    - √{50} = √{25 × 2}
    - = √{25} × √{2}
    - = 5√{2}
    - 'check: 5 × 5 × 2 = 50'
  caption: The perfect square 25 leaves the root as 5, and the leftover 2 stays inside.
id: college-algebra/complex-numbers/refresh/simplifying-square-roots
```

```quarry-refresh
title: Multiplying two binomials
plain: 'A binomial is an expression with two terms, such as x + 3. To multiply two of them, every term in the first must multiply every term in the second. Picture two people meeting two other people: each of the first pair shakes hands with each of the second pair, which makes four handshakes. So two binomials always give four small products before you tidy up. A rectangle shows the same thing: cut each side into two pieces and the rectangle falls into four smaller rectangles, one for each product.'
steps:
- 'The problem: multiply (x + 3)(x + 5). In plain words: write it without parentheses.'
- 'First term times first term: x × x = x². This is the top left piece of the rectangle in the picture.'
- 'First term times second term: x × 5 = 5x. This is the top right piece.'
- 'Second term times first term: 3 × x = 3x. This is the bottom left piece.'
- 'Second term times second term: 3 × 5 = 15. This is the bottom right piece.'
- 'Add the four pieces: x² + 5x + 3x + 15. Every handshake has now happened once.'
- 'Combine like terms: 5x and 3x are both a count of x, so 5x + 3x = 8x. The result is x² + 8x + 15.'
- 'Check with a number. Put x = 2 into the start: (2 + 3)(2 + 5) = 5 × 7 = 35. Put x = 2 into the result: 4 + 16 + 15 = 35. The two agree.'
why: 'This is the distributive law used twice. The distributive law says a(c + d) = ac + ad: a number outside parentheses multiplies each term inside. Treat (c + d) as one lump first: (a + b)(c + d) = a(c + d) + b(c + d). Then distribute each piece: ac + ad + bc + bd. Four products, none skipped. The rectangle gives the same count: a rectangle with sides a + b and c + d has the same area as its four pieces together.'
tryit:
- q: Multiply (x + 2)(x + 7).
  a: 'x² + 9x + 14. The four products are x², 7x, 2x and 14, and 7x + 2x = 9x. Check with x = 2: 4 × 9 = 36 and 4 + 18 + 14 = 36.'
  id: college-algebra/complex-numbers/refresh/multiplying-two-binomials/try/multiply-x-2-x-7
- q: Multiply (2x − 1)(x + 4).
  a: "2x² + 7x − 4. The four products are 2x², 8x, −x and −4, and 8x − x = 7x. Check with x = 2: 3 × 6 = 18 and 8 + 14 − 4 = 18."
  id: college-algebra/complex-numbers/refresh/multiplying-two-binomials/try/multiply-2x-1-x-4
- q: Multiply (x − 3)(x + 3).
  a: 'x² − 9. The four products are x², 3x, −3x and −9. The two middle terms cancel. Check with x = 5: 2 × 8 = 16 and 25 − 9 = 16.'
  id: college-algebra/complex-numbers/refresh/multiplying-two-binomials/try/multiply-x-3-x-3
counter:
- wrong: (x + 3)(x + 5) = x² + 15
  why: 'Only two of the four products were taken: the 5x and the 3x are missing. With x = 2 the start is 35, but x² + 15 is 19.'
  right: x² + 5x + 3x + 15 = x² + 8x + 15.
tips:
- 'Count before you combine: two binomials must give four products. If you see fewer, one is missing.'
- A number check catches most slips. Avoid x = 0 for the check, because it hides any error in a term that contains x.
remind:
- skill: Signs when multiplying
  text: 'A negative times a positive is negative, and a negative times a negative is positive: −1 × 4 = −4 and −3 × (−2) = 6.'
visual:
  kind: area
  params:
    rows:
    - x
    - "3"
    cols:
    - x
    - "5"
    cells:
    - - x²
      - "5x"
    - - "3x"
      - "15"
  caption: 'The four pieces of the rectangle are the four products: x², 5x, 3x and 15.'
id: college-algebra/complex-numbers/refresh/multiplying-two-binomials
```

```quarry-refresh
title: Rationalizing a denominator
plain: 'The denominator is the bottom of a fraction. A fraction such as [[6|√{3}]] is a correct number, but a root in the bottom makes it hard to compare or combine with other fractions. Rationalizing rewrites the fraction so the bottom has no root in it. In this unit the new bottom is a whole number. The value stays the same. Think of swapping a dollar bill for four quarters: what is in your hand looks different, but it is worth the same. Here the swap is done by multiplying the top and the bottom by the same nonzero number.'
steps:
- 'The problem: rationalize [[6|√{3}]]. In plain words: rewrite it with no root in the bottom, without changing its value.'
- 'Spot the root in the bottom: √{3}. That is the factor to multiply by, because a root times itself loses its root sign.'
- 'Multiply the top and the bottom by √{3}: [[6|√{3}]] × [[√{3}|√{3}]]. The second fraction equals 1, so the value does not change.'
- 'Top: 6 × √{3} = 6√{3}.'
- 'Bottom: √{3} × √{3} = 3, because √{3} is by definition the number whose square is 3.'
- The fraction is now [[6√{3}|3]]. Divide the 6 by the 3, because 6√{3} ÷ 3 means (6 ÷ 3) × √{3}. The result is 2√{3}.
- 'Check with a calculator: √{3} ≈ 1.732. The start is 6 ÷ 1.732 ≈ 3.464. The result is 2 × 1.732 = 3.464. Same value.'
why: 'Any number except 0 divided by itself is 1, so [[√{3}|√{3}]] is the number 1 written in an unusual way. Multiplying by 1 never changes a value, which is why the top and the bottom must both get the same factor. The factor √{3} is chosen because √{3} × √{3} = 3 clears the root. Later in this unit the same move clears i from the bottom of a fraction: multiply top and bottom by one well-chosen number.'
tryit:
- q: Rationalize [[10|√{5}]].
  a: "2√{5}. Multiply top and bottom by √{5} to get [[10√{5}|5]], and 10 ÷ 5 = 2. Check with √{5} ≈ 2.236: 10 ÷ 2.236 ≈ 4.472 and 2 × 2.236 = 4.472."
  id: college-algebra/complex-numbers/refresh/rationalizing-a-denominator/try/rationalize-10-5
- q: Rationalize [[3|√{2}]].
  a: '[[3√{2}|2]]. Multiply top and bottom by √{2}: the top is 3√{2} and the bottom is 2. The 2 does not divide the 3, so this is the final form. Check with √{2} ≈ 1.4142: 3 ÷ 1.4142 ≈ 2.1213 and 3 × 1.4142 ÷ 2 = 2.1213.'
  id: college-algebra/complex-numbers/refresh/rationalizing-a-denominator/try/rationalize-3-2
counter:
- wrong: 'Multiply only the bottom by √{3}: [[6|√{3}]] becomes [[6|3]] = 2.'
  why: Changing only the bottom changes the value. The original is about 3.464, not 2.
  right: 'Multiply top and bottom by √{3}: [[6√{3}|3]] = 2√{3} ≈ 3.464.'
tips:
- When the bottom is a single root, the factor to multiply by is that same root.
- After rationalizing, look for a whole number on top that the new bottom divides, as 6 ÷ 3 did here.
visual:
  kind: fraction_bars
  params:
    fractions:
    - - 1
      - 2
    - - 2
      - 4
  caption: 'One half and two fourths cover the same length: multiplying top and bottom by the same nonzero number changes the look of a fraction, not its value.'
id: college-algebra/complex-numbers/refresh/rationalizing-a-denominator
```

## Vocabulary

```quarry-vocab
- term: imaginary unit
  plain: The number i, defined by i² = −1. No real number squares to a negative, so i is a new number added to the ones you already know.
  like: A new key added to a piano so a missing note can be played.
  example: √{−16} = 4i, because (4i)² = 16 × i² = 16 × (−1) = −16.
  visual:
    kind: squares
    params: {}
    caption: The graph of y = x² never dips below the x-axis, so no real number squares to −1. The imaginary unit fills that gap.
  id: college-algebra/complex-numbers/term/imaginary-unit
- term: complex number
  plain: A number written a + bi, where a and b are real numbers and i is the imaginary unit. Every real number is one too, with b = 0.
  like: 'A map address with two parts: how far across, then how far up.'
  example: "3 + 4i, −2 − i, 5 (which is 5 + 0i) and 7i (which is 0 + 7i)."
  visual:
    kind: note
    params:
      lines:
      - a + bi
      - "3 + 4i: a = 3, b = 4"
      - "5 = 5 + 0i"
      - "7i = 0 + 7i"
    caption: Every complex number has two slots, a and b, even when one of them is 0.
  id: college-algebra/complex-numbers/term/complex-number
- term: real part
  plain: The number a in a + bi, the piece with no i attached. It tells how far left or right the number sits in the complex plane.
  like: The east-west half of a map address.
  example: In 4 + 3i the real part is 4. In −2i the real part is 0.
  visual:
    kind: point_r
    params:
      x: 4
      "y": 3
    caption: 'For the point of 4 + 3i, look at the horizontal leg: its length, 4, is the real part.'
  id: college-algebra/complex-numbers/term/real-part
- term: imaginary part
  plain: The real number b that multiplies i in a + bi. It tells how far up or down the number sits. It is b alone, without the i.
  like: The north-south half of a map address.
  example: In 2 + 5i the imaginary part is 5. In 6 − i the imaginary part is −1.
  visual:
    kind: point_r
    params:
      x: 2
      "y": 5
    caption: 'For the point of 2 + 5i, look at the vertical leg: its length, 5, is the imaginary part, written without i.'
  id: college-algebra/complex-numbers/term/imaginary-part
- term: complex plane
  plain: A flat grid for picturing complex numbers. The horizontal axis counts the real part and the vertical axis counts the imaginary part, so a + bi is the point (a, b).
  like: 'A city map: blocks across for the real part, blocks up for the imaginary part.'
  example: −3 + 2i is the point 3 left and 2 up from the center.
  visual:
    kind: point_r
    params:
      x: -3
      "y": 2
    caption: The complex number −3 + 2i sits 3 to the left and 2 up. Read only the two legs, not the slanted length or the angle.
  id: college-algebra/complex-numbers/term/complex-plane
- term: complex conjugate
  plain: 'The partner of a + bi with the sign of the imaginary part flipped: a − bi. A number times its complex conjugate is always real: a² + b².'
  like: 'A reflection in a lake: same distance across, flipped top to bottom.'
  example: The complex conjugate of 3 + 4i is 3 − 4i, and (3 + 4i)(3 − 4i) = 9 + 16 = 25.
  visual:
    kind: point_r
    params:
      x: 3
      "y": -4
    caption: "3 − 4i sits 4 below the horizontal axis, where 3 + 4i sits 4 above it: the complex conjugate is the mirror image across that axis."
  id: college-algebra/complex-numbers/term/complex-conjugate
```
