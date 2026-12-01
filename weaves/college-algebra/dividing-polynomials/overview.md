---
id: "19a8f96d-2e58-50c2-9b63-141326cdc20d"
slug: overview
title: Dividing polynomials
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/dividing-polynomials
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - polynomial-long-division
  - dividend-divisor-times-quotient-plus-remainder
  - synthetic-division-by-x-c
  - dividing-by-a-divisor-of-degree-two
  - what-a-zero-remainder-means
  sources:
  - id: openstax
    authors:
    - Jay Abramson
    publisher: OpenStax
    title: Precalculus 2e
    section: "3.5 Dividing Polynomials"
    year: "2021"
    url: https://openstax.org/books/precalculus-2e/pages/3-5-dividing-polynomials
    accessed: "2026-11-16"
    license: CC BY-NC-SA 4.0
---

# Dividing polynomials

## The story

**The big picture.** Divide polynomials to find a quotient and a remainder. Multiply the divisor by the quotient and add the remainder to check your work. These lessons prepare you to divide by linear or quadratic expressions, write division results in two forms, and use division or a graph to find factors.

**Polynomial long division:** cancel the highest power, then repeat until the remainder has lower degree than the divisor.

**Dividend = divisor × quotient + remainder:** rebuild the dividend and write the result as a fraction.

**Synthetic division by x − c:** divide using coefficients, including fractional box values and the adjustment for ax + b.

**Dividing by a divisor of degree two:** use long division and allow an x term in the remainder.

**What a zero remainder means:** confirm a factor, finish factoring, and read a factor from a graph. This leads into finding zeros of polynomial functions.

## In picture-book words

```quarry-eli5
text: |-
  You bake 47 cookies and pack them in boxes of 5. You fill 9 boxes, and 2 cookies stay on the tray. Those four numbers have names. The batch you split up, 47, is the **dividend**. The box size, 5, is the **divisor**. The count of full boxes, 9, is the **quotient**. The 2 cookies on the tray, too few to fill one more box, are the **remainder**. This unit does the same packing job when the batch and the box size are polynomials.

  You pack with four moves, repeated until the leftover is smaller than one box: divide, multiply, subtract, bring down. That method is **polynomial long division**. You check by unpacking: 9 boxes of 5 make 45 cookies, and the 2 loose ones bring you back to 47. In the same way, divisor × quotient + remainder must give back the dividend. When the box is the plainest kind, x − c, a shortcut called **synthetic division** writes only the coefficients, the numbers in front of the powers of x. When the box has an x² in it, the shortcut does not fit, and you go back to long division.

  Sometimes the tray ends up empty. Pack 45 cookies in boxes of 5 and you fill 9 boxes with nothing left over. Then 45 is exactly 5 × 9, and 5 is called a **factor** of 45: one of the pieces multiplied to make it. Polynomials behave the same way. A remainder of 0 means the divisor is a factor of the dividend, and the dividend is the divisor times the quotient. That is how division finishes a factoring problem.
visual:
  kind: balance
  params:
    left: "47"
    right: "5 × 9 + 2"
  caption: 'The 47 cookies on the left balance the 9 boxes of 5 plus the 2 loose cookies on the right: divisor × quotient + remainder gives back the dividend.'
```

## The plan

```quarry-plan
know:
- 'The four names: the dividend is what you split up, the divisor is what you split by, the quotient is the answer written on top, and the remainder is what is left at the end.'
- 'The four moves of polynomial long division, in order: divide the leading term of what you have by the leading term of the divisor, multiply that result by the whole divisor, subtract, bring down the next term. Then repeat.'
- 'The setup before any division: write the dividend and the divisor in descending powers, with a 0 term for each missing power. For example, x³ − 7x + 10 is written x³ + 0x² − 7x + 10.'
- 'When to stop: when every term has been brought down and what is left is 0 or has a degree (its highest power of x) lower than the degree of the divisor. What is left is then the remainder.'
- 'The check for every division: dividend = divisor × quotient + remainder.'
- The synthetic table works for a divisor of the form x − c. The number in the box is c, so x − 3 puts 3 in the box and x + 2 puts −2 in the box. A divisor of degree two goes back to long division.
- 'The synthetic loop: bring down the first coefficient, then multiply by c and add, column after column. The last bottom number is the remainder. The numbers before it are the coefficients of the quotient.'
- A remainder of 0 means the divisor is a factor of the dividend, and dividend = divisor × quotient. A remainder that is not 0 means the divisor is not a factor.
- A fraction works in the synthetic box. For ax + b, scale the table quotient by 1/a. A graph point (c, 0) gives a factor x − c.
rebuild:
- The fraction form, [[P(x)|D(x)]] = Q(x) + [[R(x)|D(x)]]. Do not memorize it. Start from dividend = divisor × quotient + remainder and divide both sides by the divisor. That takes ten seconds, and it holds wherever D(x) ≠ 0.
- 'The degree of the quotient. Do not memorize it. The first divide move shows it: dividing by x − c makes the degree one less than the degree of the dividend, and dividing by a divisor of degree two makes it two less, as long as the dividend''s degree is at least the divisor''s. A dividend of lower degree gives a quotient of 0 and is its own remainder.'
- 'The shape of the remainder. Do not memorize it. It comes from the stop rule: the remainder must be 0 or have a lower degree than the divisor. So dividing by x − c leaves a plain number, and dividing by a divisor of degree two leaves something of the form mx + n, where m or n may be 0.'
- Why the 0 for a missing power matters. Each position in the row stands for one power of x, the way each digit in 1,734 stands for one place. Leave out the 0 and every number after it lands in the wrong position.
- Why multiplying back, with the size test, is a full check. Packing loses no cookies, so the boxes and the tray together must hold the whole batch. If divisor × quotient + remainder does not give back the dividend, there is a slip somewhere in the division. If it does, also check that the remainder is 0 or has a lower degree than the divisor.
- How a remainder of 0 finishes a factoring problem. It turns the dividend into divisor × quotient, two multiplied pieces. Then look at the quotient, because often it can be split again.
sheet:
- 'Long division loop: divide, multiply, subtract, bring down. Stop when every term has been brought down and what is left is 0 or has a lower degree than the divisor.'
- 'The division algorithm: P(x) = D(x) · Q(x) + R(x), where R(x) is 0 or has a lower degree than D(x).'
- 'Fraction form: [[P(x)|D(x)]] = Q(x) + [[R(x)|D(x)]], wherever D(x) ≠ 0.'
- 'The unscaled synthetic table, for a divisor x − c: c in the box, the coefficients in a row in descending powers, 0 for every missing power. Bring down the first coefficient, then multiply by c and add. The last bottom number is the remainder. The numbers before it are the coefficients of the quotient, whose degree is one less than the degree of the dividend (for a dividend of degree 1 or more).'
- 'The number in the box: x − 3 gives c = 3. x + 2 gives c = −2.'
- 'A model to copy: (x³ − 7x + 10) ÷ (x − 2), with c = 2 and coefficients 1, 0, −7, 10. Bring down 1. Then 1 × 2 = 2, and 0 + 2 = 2. Then 2 × 2 = 4, and −7 + 4 = −3. Then −3 × 2 = −6, and 10 + (−6) = 4. Quotient: x² + 2x − 3. Remainder: 4.'
- 'Divisor of degree two: use long division; the x − c table does not apply. The remainder has the form mx + n. For a dividend of degree 2 or more, the degree of the quotient is the degree of the dividend minus 2.'
- 'Remainder 0: the divisor is a factor, and P(x) = D(x) · Q(x); for a divisor x − c that is P(x) = (x − c) · Q(x). Remainder not 0: the divisor is not a factor.'
- For ax + b, use c = −b/a in the synthetic box. Divide the table quotient by a and keep the remainder. A graph point (c, 0) gives the factor x − c.
devices:
- 'The four names: think of the cookies. The batch is the dividend, the box size is the divisor, the count of full boxes is the quotient, and the cookies left on the tray are the remainder.'
- 'The four moves: Dad, Mom, Sister, Brother. Divide, Multiply, Subtract, Bring down.'
- 'The 0 for a missing power: it is the 0 in 105. It holds the tens place so the 1 and the 5 stay where they belong.'
- 'When to stop: the leftover must be smaller than one box.'
- 'The check: unpack the boxes. Box size times full boxes, plus the loose ones, gives back the whole batch.'
- 'The number in the box: it is the opposite of the number you see after x. x + 2 puts −2 in the box, and x − 3 puts 3 in the box.'
- 'The synthetic loop: down once, then times and plus. Bring down the first number, then multiply and add until the row ends.'
- 'Remainder 0: empty tray, exact fit. Nothing left over means the divisor is a factor.'
```

## Refreshers

```quarry-refresh
title: Long division of whole numbers
plain: Long division is sharing done in stages. Picture 1,734 marbles that you pack into boxes of 12. You do not count out one box at a time. You take out the biggest round number of boxes you can, see what is left, and repeat with the leftovers. Four names go with every division. The **dividend** is the amount you start with (1,734). The **divisor** is what you divide by (12). The **quotient** is how many full groups you get. The **remainder** is what is left over when no more full groups fit.
steps:
- 'Say what the question asks. 1,734 ÷ 12 means: how many full groups of 12 fit into 1,734, and how much is left over? Here 1,734 is the dividend and 12 is the divisor.'
- Start at the left of the dividend. 12 does not fit into 1, so look at the first two digits, 17. 12 fits into 17 one time, because 12 × 1 = 12 and 12 × 2 = 24 is too big. Write 1 above the 7.
- 'Multiply and subtract: 1 × 12 = 12, and 17 − 12 = 5. This removes the 12s you have already counted.'
- Bring down the next digit, 3, beside the 5 to make 53. 12 fits into 53 four times, because 12 × 4 = 48 and 12 × 5 = 60 is too big. Write 4 above the 3.
- 'Multiply and subtract: 4 × 12 = 48, and 53 − 48 = 5.'
- Bring down the last digit, 4, to make 54. 12 fits into 54 four times, because 12 × 4 = 48 and 12 × 5 = 60 is too big. Write 4 above the 4.
- 'Multiply and subtract: 4 × 12 = 48, and 54 − 48 = 6. There are no digits left to bring down and 6 is smaller than 12, so stop.'
- 'Read the answer. The quotient is 144 and the remainder is 6. Check it a second way: 12 × 144 = 1,728 and 1,728 + 6 = 1,734, the dividend.'
why: Each digit of the quotient stands for a round number of groups. The first 1 means 100 groups of 12, which is 1,200, and 1,734 − 1,200 leaves 534. The 4 means 40 groups, which is 480, and 534 − 480 leaves 54. The last 4 means 4 groups, which is 48, and 54 − 48 leaves 6. In all, 100 + 40 + 4 = 144 groups. You stop when the leftover is smaller than the divisor, because then not even one more group fits.
tryit:
- q: In 59 ÷ 7 = 8 remainder 3, name the dividend, divisor, quotient and remainder.
  a: |-
    Dividend: 59
    Divisor: 7
    Quotient: 8
    Remainder: 3
    Check: 7 × 8 + 3 = 56 + 3 = 59.
  id: college-algebra/dividing-polynomials/refresh/long-division-of-whole-numbers/try/in-59-7-8
- q: Divide 947 by 8. Give the quotient and the remainder.
  a: |-
    Quotient: 118
    Remainder: 3
    Work: 8 into 9 goes 1, leaving 1. Bring down 4 to make 14: 8 goes 1 time, leaving 6. Bring down 7 to make 67: 8 goes 8 times (64), leaving 3.
    Check: 8 × 118 + 3 = 944 + 3 = 947.
  id: college-algebra/dividing-polynomials/refresh/long-division-of-whole-numbers/try/divide-947-by-8-give-the
- q: Divide 2,065 by 15. Give the quotient and the remainder.
  a: |-
    Quotient: 137
    Remainder: 10
    Work: 15 into 20 goes 1, leaving 5. Bring down 6 to make 56: 15 goes 3 times (45), leaving 11. Bring down 5 to make 115: 15 goes 7 times (105), leaving 10.
    Check: 15 × 137 + 10 = 2,055 + 10 = 2,065.
  id: college-algebra/dividing-polynomials/refresh/long-division-of-whole-numbers/try/divide-2-065-by-15-give-the
counter:
- wrong: Stopping at 1,734 ÷ 12 = 143 remainder 18.
  why: The remainder 18 is bigger than the divisor 12, so one more group of 12 still fits.
  right: 'Take out one more 12: the quotient is 144 and the remainder is 18 − 12 = 6. A remainder is always smaller than the divisor.'
tips:
- 'The loop is always the same four moves: divide, multiply, subtract, bring down.'
- 'Check any division by multiplying back: divisor × quotient + remainder must give the dividend.'
remind:
- skill: Subtracting with borrowing
  text: 'When the top digit is too small, borrow 10 from the next place: 53 − 48 is 13 − 8 = 5 in the ones place and 4 − 4 = 0 in the tens place, so the result is 5.'
visual:
  kind: note
  params:
    lines:
    - "1,734 ÷ 12"
    - 'dividend: 1,734 (what you split up)'
    - 'divisor: 12 (what you divide by)'
    - 'quotient: 144 (full groups)'
    - 'remainder: 6 (left over)'
    - "1,734 = 12 × 144 + 6"
  caption: Notice that the last line rebuilds the dividend from the other three numbers.
id: college-algebra/dividing-polynomials/refresh/long-division-of-whole-numbers
```

```quarry-refresh
title: Writing a polynomial in descending powers with zeros for missing terms
plain: A polynomial is a sum of terms such as 5x³ or −4. The number in front of a power of x is its **coefficient**, and the highest power is the **degree**. Descending powers means you write the highest power first and step down one power at a time to the plain number. If a power is missing, you write it with a coefficient of 0 to hold its place. Whole numbers do the same thing. In 1,004 the two zeros hold the hundreds place and the tens place. Without them you would read 14, a different number.
steps:
- Say what the question asks. Write x³ − 4 with every power showing, from the highest down to the plain number.
- Find the highest power. It is x³, so the degree is 3.
- 'List every slot from that power down: x³, then x², then x, then the plain number. A polynomial of degree 3 has 4 slots.'
- Fill each slot from the polynomial. The x³ slot holds 1 (x³ means 1x³). There is no x² term, so that slot holds 0. There is no x term, so that slot holds 0. The plain number is −4.
- 'Write it out: x³ + 0x² + 0x − 4. Adding 0x² and 0x changes nothing, because zero times anything is zero, so this is the same polynomial as x³ − 4.'
- 'When only the coefficients are needed, list them in order: 1, 0, 0, −4.'
why: Division is done in columns, and each column belongs to one power of x. During the work, terms with x² and x appear even when the dividend had none. With no slot for them they get combined with the wrong term. In synthetic division you write only numbers, so position is the only thing that says which power a number belongs to. The list 1, −4 would be read as x − 4. The list 1, 0, 0, −4 is read correctly as x³ − 4.
tryit:
- q: Write 5 − 2x^{4} + x in descending powers, with zeros for the missing terms. Then list the coefficients.
  a: |-
    −2x^{4} + 0x³ + 0x² + x + 5
    Coefficients: −2, 0, 0, 1, 5
    Reason: the degree is 4, so there are 5 slots. The x³ and x² slots are empty.
  id: college-algebra/dividing-polynomials/refresh/writing-a-polynomial-in-descending-powers-with-zeros-for-missing-terms/try/write-5-2x-4-x
- q: List the coefficients of 3x^{5} − x² + 7, ready for a division.
  a: "3x^{5} + 0x^{4} + 0x³ − x² + 0x + 7\nCoefficients: 3, 0, 0, −1, 0, 7\nReason: the degree is 5, so there are 6 slots. The x^{4}, x³ and x slots are empty."
  id: college-algebra/dividing-polynomials/refresh/writing-a-polynomial-in-descending-powers-with-zeros-for-missing-terms/try/list-the-coefficients-of-3x-5
counter:
- wrong: Listing the coefficients of x³ − 4 as 1, −4.
  why: Two numbers describe a polynomial of degree 1. The list 1, −4 means x − 4.
  right: 'Count slots: degree 3 needs 4 numbers. The list is 1, 0, 0, −4.'
tips:
- 'Count check: a polynomial of degree n has n + 1 coefficient slots.'
- 'Reorder first if the terms are scrambled, and carry the sign in front of each term with it: 5 − 2x^{4} + x becomes −2x^{4} + x + 5 before you add the zeros.'
- 'A term with no number showing has coefficient 1 or −1: x² means 1x² and −x² means −1x².'
remind:
- skill: Adding zero
  text: 'Adding 0 changes nothing, and 0 times anything is 0: x³ + 0x² is the same as x³.'
visual:
  kind: note
  params:
    lines:
    - x³ − 4
    - 'slots: x³, x², x, number'
    - x³ + 0x² + 0x − 4
    - 'coefficients: 1, 0, 0, −4'
    - like the zeros in 1,004
  caption: Notice the two zeros holding the x² slot and the x slot, the way zeros hold places in 1,004.
id: college-algebra/dividing-polynomials/refresh/writing-a-polynomial-in-descending-powers-with-zeros-for-missing-terms
```

```quarry-refresh
title: Multiplying a polynomial by a binomial
plain: A binomial is a polynomial with two terms, such as x − 3. To multiply it by another polynomial, every term of the first must multiply every term of the second. Picture two hosts greeting three guests. Each host shakes hands with each guest, so there are 2 × 3 = 6 handshakes. In the same way, a two-term bracket times a three-term bracket gives six small products. After that you tidy up by collecting **like terms**, which are terms with the same power of x. You will use this every time you check a division.
steps:
- Say what the question asks. Multiply out (x − 3)(2x² + x − 5) and tidy the result into one polynomial.
- 'Multiply x by each term of the second bracket: x · 2x² = 2x³, x · x = x², and x · (−5) = −5x. When you multiply powers of x you add the exponents, so x · x² = x³.'
- 'Multiply −3 by each term of the second bracket: −3 · 2x² = −6x², −3 · x = −3x, and −3 · (−5) = 15. A negative times a negative is positive.'
- 'Write all six products in one line: 2x³ + x² − 5x − 6x² − 3x + 15. Two terms times three terms gives six products, so none is missing.'
- 'Collect like terms. The x² terms: x² − 6x² = −5x². The x terms: −5x − 3x = −8x. The other terms have no partner.'
- 'Write the result in descending powers: 2x³ − 5x² − 8x + 15.'
- Check with a number. Put x = 1 into both forms. The brackets give (1 − 3)(2 + 1 − 5) = (−2)(−2) = 4. The result gives 2 − 5 − 8 + 15 = 4. They agree.
why: 'This is the distributive property used twice. Having (x − 3) copies of the second bracket is the same as having x copies of it and taking away 3 copies of it. Each of those is found by multiplying every term inside. Like terms can be combined because they count the same thing: one x² and negative six x² make negative five x², the same way 1 apple minus 6 apples is −5 apples. Terms with different powers count different things and stay separate.'
tryit:
- q: Multiply (x + 4)(x² − 2x + 3).
  a: |-
    x³ + 2x² − 5x + 12
    Work: x times the bracket is x³ − 2x² + 3x. 4 times the bracket is 4x² − 8x + 12. Collect: −2x² + 4x² = 2x² and 3x − 8x = −5x.
    Check with x = 1: (5)(2) = 10 and 1 + 2 − 5 + 12 = 10.
  id: college-algebra/dividing-polynomials/refresh/multiplying-a-polynomial-by-a-binomial/try/multiply-x-4-x2-2x
- q: Multiply (2x − 1)(3x² + x − 4).
  a: "6x³ − x² − 9x + 4\nWork: 2x times the bracket is 6x³ + 2x² − 8x. −1 times the bracket is −3x² − x + 4. Collect: 2x² − 3x² = −x² and −8x − x = −9x.\nCheck with x = 1: (1)(0) = 0 and 6 − 1 − 9 + 4 = 0."
  id: college-algebra/dividing-polynomials/refresh/multiplying-a-polynomial-by-a-binomial/try/multiply-2x-1-3x2-x
counter:
- wrong: (x − 3)(2x² + x − 5) = 2x³ + 15, multiplying only first by first and last by last.
  why: That makes two products out of six. The four middle products are dropped.
  right: 'Every term meets every term: 2x³ + x² − 5x − 6x² − 3x + 15 = 2x³ − 5x² − 8x + 15.'
tips:
- 'Count the small products before collecting: the number of terms in one bracket times the number in the other.'
- Keep the sign with its term. The second term of x − 3 is −3, not 3.
- Test any product with x = 1 on both sides. It takes seconds and catches many sign slips, though a match at one number is not proof.
remind:
- skill: Sign rules for multiplying
  text: 'Same signs give a positive, different signs give a negative: (−3)(−5) = 15 and (−3)(2) = −6.'
- skill: Multiplying powers of x
  text: 'Add the exponents: x · x² = x³, because x is x¹ and 1 + 2 = 3.'
visual:
  kind: note
  params:
    lines:
    - (x − 3)(2x² + x − 5)
    - x · (2x² + x − 5) = 2x³ + x² − 5x
    - −3 · (2x² + x − 5) = −6x² − 3x + 15
    - add the two rows
    - "2x³ − 5x² − 8x + 15"
  caption: Notice one row of products for each term of the binomial, then the two rows added.
id: college-algebra/dividing-polynomials/refresh/multiplying-a-polynomial-by-a-binomial
```

## Vocabulary

```quarry-vocab
- term: dividend
  plain: 'The thing being divided: the amount you start with. In long division it sits under the bar.'
  like: The whole pizza before anyone cuts it.
  example: In (x² + 5x + 6) ÷ (x + 2), the dividend is x² + 5x + 6.
  visual:
    kind: note
    params:
      lines:
      - (x² + 5x + 6) ÷ (x + 2)
      - 'dividend: x² + 5x + 6'
      - the amount you start with
    caption: Notice that the dividend is the first expression, the one being split up.
  id: college-algebra/dividing-polynomials/term/dividend
- term: divisor
  plain: The thing you divide by. It says how many groups to make, or how big each group is. It can never be zero.
  like: The number of plates you share the pizza onto.
  example: In (x² + 5x + 6) ÷ (x + 2), the divisor is x + 2.
  visual:
    kind: divzero
    params:
      "n": 12
    caption: Notice that sharing among 3, 2 or 1 groups works, and sharing among 0 groups has no answer, so a divisor is never zero.
  id: college-algebra/dividing-polynomials/term/divisor
- term: quotient
  plain: 'The main answer to a division: how many times the divisor fits into the dividend.'
  like: How many slices land on each plate.
  example: (x² + 5x + 6) ÷ (x + 2) has quotient x + 3, because (x + 2)(x + 3) = x² + 5x + 6.
  visual:
    kind: machine
    params:
      input: x² + 5x + 6
      rule: divide by x + 2
      output: x + 3
    caption: Notice the dividend going in, the divisor in the box, and the quotient coming out.
  id: college-algebra/dividing-polynomials/term/quotient
- term: remainder
  plain: What is left over after the divisor has been taken out as many times as it fits. For polynomials, it is 0 or its degree is lower than the degree of the divisor.
  like: The slices left in the box when another full round will not fit.
  example: "17 ÷ 5 is 3 with remainder 2, because 5 × 3 = 15 and 17 − 15 = 2."
  visual:
    kind: walk
    params:
      lo: 0
      hi: 18
      start: 0
      moves:
      - 5
      - 5
      - 5
      - 2
    caption: 'Notice three full jumps of 5 reaching 15, then a short jump of 2 to land on 17: that short jump is the remainder.'
  id: college-algebra/dividing-polynomials/term/remainder
- term: synthetic division
  plain: A shortcut for dividing a polynomial by x − c. You write only the coefficients, then multiply by c and add, one column at a time.
  like: 'Shorthand notes: the same work as long division with the letters left out.'
  example: (2x² − 3x − 4) ÷ (x − 3) uses c = 3. The sums come out 2, 3, 5, so the quotient is 2x + 3 and the remainder is 5.
  visual:
    kind: note
    params:
      lines:
      - (2x² − 3x − 4) ÷ (x − 3), so c = 3
      - 'coefficients: 2, −3, −4'
      - 'products: 6, 9'
      - 'sums: 2, 3, 5'
      - quotient 2x + 3, remainder 5
    caption: Notice that each product is c times the sum before it, and the last sum is the remainder.
  id: college-algebra/dividing-polynomials/term/synthetic-division
- term: division algorithm
  plain: The fact that every division can be written as dividend = divisor × quotient + remainder, where the remainder is 0 or has lower degree than the divisor.
  like: 'A receipt: full boxes times items per box, plus loose items, equals everything you had.'
  example: 'x² + 5x + 7 = (x + 2)(x + 3) + 1. With whole numbers: 17 = 5 × 3 + 2.'
  visual:
    kind: balance
    params:
      left: x² + 5x + 7
      right: (x + 2)(x + 3) + 1
    caption: Notice that the dividend on one pan balances divisor times quotient plus remainder on the other.
  id: college-algebra/dividing-polynomials/term/division-algorithm
```
