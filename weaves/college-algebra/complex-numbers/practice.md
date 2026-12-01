---
id: aaf697e7-f750-51e0-8b72-cf12e87751a7
slug: practice
title: 'Complex numbers: practice'
version: "1.0.0"
contentType: exercise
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
---

# Complex numbers: practice

## Worked examples

```quarry-examples
- title: Roots of negative numbers, then add and multiply
  q: Simplify √{−9} + √{−25}. Then simplify √{−9} × √{−25}.
  steps:
  - do: 'Say what is asked: rewrite each root using i, then add the two results, then multiply the two results.'
    because: A root of a negative number has to be turned into a multiple of i before any other arithmetic is done with it.
  - do: √{−9} = √{9} × √{−1} = 3i.
    because: −9 is 9 × (−1). Only one of the two factors is negative, so the root may be split, and √{−1} is the imaginary unit i.
  - do: √{−25} = √{25} × √{−1} = 5i.
    because: 'The same split: −25 is 25 × (−1), and √{25} = 5.'
  - do: 'Add: 3i + 5i = 8i.'
    because: 'Both are multiples of i, so they are like terms: 3 of something plus 5 of the same thing is 8 of it.'
  - do: 'Multiply: 3i × 5i = 15i².'
    because: Multiply the plain numbers, 3 × 5 = 15, and multiply the letters, i × i = i².
  - do: 'Replace i² with −1: 15i² = 15 × (−1) = −15.'
    because: i² = −1 is the definition of the imaginary unit.
  a: |-
    √{−9} + √{−25} = 8i
    √{−9} × √{−25} = −15
  check: 'Square the two rewrites: (3i)² = 9i² = −9 and (5i)² = 25i² = −25, so 3i and 5i are the right roots. For the sum, factor out i: (3 + 5)i = 8i. For the product, regroup: (3 × 5) × (i × i) = 15 × (−1) = −15. The shortcut √{(−9) × (−25)} = √{225} = 15 gives the wrong sign, which is why the rewrite with i comes first.'
  id: college-algebra/complex-numbers/example/roots-of-negative-numbers-then-add-and-multiply
- title: Subtract, then multiply, then read off the parts
  q: Work out (5 + 2i) − (3 − 4i). Then multiply the result by 1 + i. Write the final answer as a + bi and name its real part and its imaginary part.
  steps:
  - do: 'Say what is asked: a subtraction first, then one multiplication of that answer by 1 + i.'
    because: Doing the two jobs in order keeps each one small.
  - do: 'Remove the parentheses: 5 + 2i − 3 + 4i.'
    because: 'The minus sign in front reaches both terms of 3 − 4i: minus 3, and minus (−4i), which is plus 4i.'
  - do: 'Combine: 5 − 3 = 2 and 2i + 4i = 6i. The result is 2 + 6i.'
    because: Real parts combine with real parts and imaginary parts with imaginary parts, the same as collecting like terms.
  - do: 'Multiply (2 + 6i)(1 + i) by taking four products: 2 × 1 = 2, 2 × i = 2i, 6i × 1 = 6i, 6i × i = 6i².'
    because: Each term of the first binomial multiplies each term of the second.
  - do: 'Replace 6i² with −6: 2 + 2i + 6i − 6.'
    because: i² = −1, so 6i² = 6 × (−1) = −6.
  - do: 'Combine: 2 − 6 = −4 and 2i + 6i = 8i. The answer is −4 + 8i.'
    because: The two plain numbers go together and the two multiples of i go together.
  - do: 'Read off the parts: the real part is −4 and the imaginary part is 8.'
    because: The real part is the term with no i. The imaginary part is the number multiplying i, written without the i.
  a: |-
    −4 + 8i
    Real part: −4
    Imaginary part: 8
  check: 'Second way: multiply each number by 1 + i first, then subtract. (5 + 2i)(1 + i) = 5 + 5i + 2i + 2i² = 3 + 7i. (3 − 4i)(1 + i) = 3 + 3i − 4i − 4i² = 7 − i. Then (3 + 7i) − (7 − i) = 3 − 7 + 7i + i = −4 + 8i. Same answer.'
  visual:
    kind: point_r
    params:
      x: -4
      "y": 8
    caption: The answer −4 + 8i sits 4 to the left and 8 up in the complex plane.
  id: college-algebra/complex-numbers/example/subtract-then-multiply-then-read-off-the-parts
- title: A root of a negative number in the bottom of a fraction
  q: Simplify [[10|1 + √{−4}]] and write the answer as a + bi.
  steps:
  - do: 'Say what is asked: the bottom holds a root of a negative number. Rewrite that root with i, then clear i out of the bottom.'
    because: An answer in the form a + bi has no i in a denominator.
  - do: √{−4} = √{4} × √{−1} = 2i, so the fraction is [[10|1 + 2i]].
    because: −4 is 4 × (−1), and √{−1} is the imaginary unit i.
  - do: 'Write the complex conjugate of the bottom: for 1 + 2i it is 1 − 2i.'
    because: The complex conjugate keeps the real part and flips the sign of the imaginary part.
  - do: 'Multiply top and bottom by 1 − 2i: [[10(1 − 2i)|(1 + 2i)(1 − 2i)]].'
    because: '[[1 − 2i|1 − 2i]] equals 1, so the value of the fraction does not change. This is the same move as rationalizing a denominator.'
  - do: 'Bottom: (1 + 2i)(1 − 2i) = 1 − 2i + 2i − 4i² = 1 + 4 = 5.'
    because: The two middle terms cancel, and −4i² = −4 × (−1) = 4. A number times its complex conjugate is always real.
  - do: 'Top: 10(1 − 2i) = 10 − 20i.'
    because: The 10 multiplies each term inside the parentheses.
  - do: 'Divide each part by 5: [[10|5]] − [[20|5]]i = 2 − 4i.'
    because: The bottom, 5, divides the real part and the imaginary part separately.
  a: "2 − 4i"
  check: 'Multiply the answer by the bottom of the fraction. The top should come back: (2 − 4i)(1 + 2i) = 2 + 4i − 4i − 8i² = 2 + 8 = 10. It does.'
  id: college-algebra/complex-numbers/example/a-root-of-a-negative-number-in-the-bottom-of-a-fraction
- title: Dividing when the answer has fractions
  q: Divide [[3 + 2i|1 + 4i]]. Write the answer as a + bi, then name the real part and the imaginary part.
  steps:
  - do: 'Say what is asked: rewrite the fraction so that no i is left in the bottom, then split it into a real part and an imaginary part.'
    because: Dividing by a complex number is done by turning the bottom into a real number.
  - do: 'Write the complex conjugate of the bottom: for 1 + 4i it is 1 − 4i.'
    because: Only the sign of the imaginary part flips.
  - do: 'Multiply top and bottom by 1 − 4i: [[(3 + 2i)(1 − 4i)|(1 + 4i)(1 − 4i)]].'
    because: Top and bottom get the same factor, so the fraction is multiplied by 1 and keeps its value.
  - do: 'Bottom: (1 + 4i)(1 − 4i) = 1 − 4i + 4i − 16i² = 1 + 16 = 17.'
    because: The middle terms cancel, and −16i² = −16 × (−1) = 16.
  - do: 'Top, four products: 3 × 1 = 3, 3 × (−4i) = −12i, 2i × 1 = 2i, 2i × (−4i) = −8i².'
    because: Each term of 3 + 2i multiplies each term of 1 − 4i.
  - do: 'Replace −8i² with 8 and combine: 3 + 8 = 11 and −12i + 2i = −10i. The top is 11 − 10i.'
    because: −8i² = −8 × (−1) = 8, and like terms are collected.
  - do: 'Split the fraction: [[11 − 10i|17]] = [[11|17]] − [[10|17]]i.'
    because: The 17 divides the real part and the imaginary part separately. Neither fraction reduces, since 17 shares no factor with 11 or 10.
  - do: 'Read off the parts: the real part is [[11|17]] and the imaginary part is −[[10|17]].'
    because: The imaginary part is the number multiplying i, with its sign and without the i.
  a: |-
    [[11|17]] − [[10|17]]i
    Real part: [[11|17]]
    Imaginary part: −[[10|17]]
  check: 'Multiply the answer by the bottom, 1 + 4i. Work with the top first: (11 − 10i)(1 + 4i) = 11 + 44i − 10i − 40i² = 11 + 34i + 40 = 51 + 34i. Now divide by 17: 51 ÷ 17 = 3 and 34 ÷ 17 = 2, which gives 3 + 2i, the original top.'
  id: college-algebra/complex-numbers/example/dividing-when-the-answer-has-fractions
- title: Powers of i, then a point in the plane
  q: Simplify i^{23} + i^{10}. Then say where the result sits in the complex plane.
  steps:
  - do: 'Say what is asked: reduce each power of i to one of i, −1, −i or 1, add the two results, then read the answer as a point.'
    because: The powers of i repeat in a loop of four, so every power is one of those four values.
  - do: 'Divide 23 by 4: 23 ÷ 4 = 5 with remainder 3, since 4 × 5 = 20 and 23 − 20 = 3. So i^{23} = i³.'
    because: i^{20} = (i^{4})^{5} = 1, so the five full loops contribute nothing and only the 3 left over matters.
  - do: i³ = i² × i = −1 × i = −i.
    because: i² = −1, and one more factor of i is still to be multiplied in.
  - do: 'Divide 10 by 4: 10 ÷ 4 = 2 with remainder 2, since 4 × 2 = 8 and 10 − 8 = 2. So i^{10} = i² = −1.'
    because: Again only the remainder matters.
  - do: 'Add: −i + (−1) = −1 − i.'
    because: A complex number is written with the real part first. The two terms are not like terms, so they stay separate.
  - do: 'Read the point: the real part is −1 and the imaginary part is −1, so the number sits 1 unit left and 1 unit down from the center.'
    because: In the complex plane the real part counts left or right and the imaginary part counts up or down.
  a: |-
    i^{23} + i^{10} = −1 − i
    In the complex plane: 1 unit left and 1 unit down, the point (−1, −1)
  check: Second way, using only i² = −1. i^{10} = (i²)^{5} = (−1)^{5} = −1, because an odd number of −1s multiplied together gives −1. i^{23} = i^{22} × i = (i²)^{11} × i = (−1)^{11} × i = −i. The sum is again −1 − i.
  visual:
    kind: point_r
    params:
      x: -1
      "y": -1
    caption: The number −1 − i sits 1 to the left and 1 down from the center of the complex plane.
  id: college-algebra/complex-numbers/example/powers-of-i-then-a-point-in-the-plane
- title: Testing a complex number in an equation
  q: Show that x = 2 + 3i makes x² − 4x + 13 equal to 0.
  steps:
  - do: 'Say what is asked: put 2 + 3i in place of every x, do the arithmetic, and confirm that the total is 0.'
    because: A number solves an equation when putting it in makes the two sides equal.
  - do: 'Square: x² = (2 + 3i)(2 + 3i) = 4 + 6i + 6i + 9i².'
    because: Squaring means multiplying the number by itself, which gives four products.
  - do: 'Replace 9i² with −9 and combine: 4 − 9 + 12i = −5 + 12i.'
    because: i² = −1, and 6i + 6i = 12i.
  - do: 'Work out −4x: −4(2 + 3i) = −8 − 12i.'
    because: The −4 multiplies each term inside the parentheses.
  - do: 'Add the three pieces: (−5 + 12i) + (−8 − 12i) + 13.'
    because: The expression is x² plus −4x plus 13.
  - do: 'Real parts: −5 − 8 + 13 = 0. Imaginary parts: 12 − 12 = 0. The total is 0.'
    because: Real parts and imaginary parts are collected separately.
  a: With x = 2 + 3i, x² − 4x + 13 = 0.
  check: 'Second way: (x − 2)(x − 2) = x² − 4x + 4, so x² − 4x + 13 is the same as (x − 2)(x − 2) + 9. With x = 2 + 3i, x − 2 = 3i, and (3i)(3i) = 9i² = −9. Then −9 + 9 = 0. This form also shows why no real x works: a real number times itself is never negative, so (x − 2)(x − 2) + 9 is at least 9.'
  id: college-algebra/complex-numbers/example/testing-a-complex-number-in-an-equation
```

## Traps

```quarry-traps
- 'Multiplying two roots of negative numbers under one root sign. √{−4} × √{−9} is not √{36} = 6. Rewrite each with i first: 2i × 3i = 6i² = −6. The rule √{a} × √{b} = √{a × b} fails when both a and b are negative.'
- 'Leaving i² in an answer, or treating it as 1 or as i. i² is the number −1, so 6i² becomes −6: a real number with its sign flipped.'
- Adding a real part to an imaginary part. 3 + 4i is already finished. It is not 7i, for the same reason that 3 + 4x is not 7x.
- Subtracting only the first term. (5 + 2i) − (3 − 4i) is 5 + 2i − 3 + 4i = 2 + 6i, not 2 − 2i. The minus sign reaches both terms inside the parentheses.
- Putting i in the imaginary part. The imaginary part of 2 + 5i is the real number 5, not 5i, and the imaginary part of 6 − i is −1.
- 'Dividing with the wrong partner. Multiplying by the bottom itself does not clear i in general: here (1 + 2i)(1 + 2i) = −3 + 4i. Multiply top and bottom by the complex conjugate, which flips only the sign of the imaginary part: for −3 + 2i it is −3 − 2i, not 3 − 2i.'
- 'Writing (a + bi)(a − bi) = a² − b². Because i² = −1, the minus turns into a plus: (1 + 2i)(1 − 2i) = 1 + 4 = 5, not −3.'
- 'Using the quotient in place of the remainder for a power of i. For i^{23}, 23 ÷ 4 = 5 with remainder 3, so use the 3: i^{23} = i³ = −i. A remainder of 0 means the power equals 1, as in i^{20} = 1.'
```

## Quick checks

```quarry-quick
- q: Write √{−49} using i.
  a: "7i. √{49} = 7 and √{−1} = i. Check: (7i)² = 49i² = −49."
  id: college-algebra/complex-numbers/quick/write-49-using-i
- q: 'True or false: √{−4} × √{−16} = √{64} = 8.'
  a: 'False. Rewrite with i first: 2i × 4i = 8i² = −8. The rule for multiplying roots fails when both numbers under the roots are negative.'
  id: college-algebra/complex-numbers/quick/true-or-false-4-16
- q: Name the real part and the imaginary part of −2 + 5i, and say where it sits in the complex plane.
  a: |-
    Real part: −2
    Imaginary part: 5 (the number multiplying i, without the i)
    Position: 2 units left and 5 units up, the point (−2, 5)
  id: college-algebra/complex-numbers/quick/name-the-real-part-and-the
- q: Add (4 − 7i) + (−1 + 2i).
  a: "3 − 5i. Real parts: 4 − 1 = 3. Imaginary parts: −7 + 2 = −5, so the i term is −5i."
  id: college-algebra/complex-numbers/quick/add-4-7i-1
- q: Multiply (2 + i)(3 − 2i).
  a: "8 − i. The four products are 6, −4i, 3i and −2i². Since −2i² = 2, the total is 6 + 2 − 4i + 3i = 8 − i."
  id: college-algebra/complex-numbers/quick/multiply-2-i-3-2i
- q: Write the complex conjugate of 5 − 6i, then multiply the two numbers.
  a: |-
    Complex conjugate: 5 + 6i (only the sign of the imaginary part flips)
    Product: (5 − 6i)(5 + 6i) = 25 + 36 = 61, a real number
  id: college-algebra/complex-numbers/quick/write-the-complex-conjugate-of-5
- q: Divide [[5|2 + i]] and write the answer as a + bi.
  a: "2 − i. Multiply top and bottom by the complex conjugate 2 − i: the top is 10 − 5i and the bottom is 4 + 1 = 5, so the result is 2 − i. Check: (2 − i)(2 + i) = 4 + 1 = 5."
  id: college-algebra/complex-numbers/quick/divide-5-2-i-and-write
- q: Simplify i^{14}.
  a: −1. 14 ÷ 4 = 3 with remainder 2, so i^{14} = i² = −1.
  id: college-algebra/complex-numbers/quick/simplify-i-14
```
