---
id: "239380c0-259e-518f-be3d-824743574775"
slug: polynomial-vocabulary
title: Polynomial vocabulary
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/power-functions-and-polynomial-functions/polynomial-vocabulary
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: openstax
    authors:
    - Jay Abramson
    publisher: OpenStax
    title: Precalculus 2e
    section: "3.3 Power Functions and Polynomial Functions"
    year: "2021"
    url: https://openstax.org/books/precalculus-2e/pages/3-3-power-functions-and-polynomial-functions
    accessed: "2026-11-16"
    license: CC BY-NC-SA 4.0
    claim: A polynomial function's terms, degree, leading term and leading coefficient.
---

# Polynomial vocabulary

## In plain words

**The big picture.** Learn to identify a polynomial and name its parts. Build on power functions by adding terms with whole-number exponents. The highest power determines the degree and leading term, which the next lesson uses to predict the graph’s ends.

A polynomial is a sum of pieces, and each piece is a number times x raised to a whole-number power. Picture a team lined up for a photo. Each player is one piece, called a term. The number on a player's shirt is the coefficient: the number that multiplies the power of x. The player's height is the exponent on x. The tallest player is the leading term. That player's height is the degree of the whole polynomial, and that player's shirt number is the leading coefficient. The tallest player is still the tallest when standing in the middle of the row. So you find the leading term by height, not by position in the line.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - f(x) = −2x^{4} + x³ − 7x + 5
  - 'terms: −2x^{4}, x³, −7x, 5'
  - 'coefficients: −2, 1, −7, 5'
  - 'degree: 4 (the highest power)'
  - 'leading term: −2x^{4}'
  - 'leading coefficient: −2'
  - 'constant term: 5'
caption: The degree, the leading term and the leading coefficient are all read from one term, the one with the highest power.
```

## Why it works

A polynomial is built by adding the power functions kx^{p} from earlier in this unit, so the vocabulary names the two numbers each piece carries: the coefficient k and the power p. The sign travels with the coefficient because subtracting is adding a negative: 3x² − 5x means 3x² + (−5x), so the second term is −5x. Writing the highest power first is a convention called standard form. Adding in any order gives the same total, so nothing breaks in the arithmetic if you ignore it. What breaks is communication: the first term and the leading term stop matching, and people read off the wrong one.

## The rule

A **polynomial** is a sum of terms a·x^{n}: each **coefficient** a is a real number and each power n is a whole number (0, 1, 2, 3, ...). Standard form lists the powers from highest to lowest: f(x) = a_{n}x^{n} + ... + a_{2}x² + a_{1}x + a_{0}, with a_{n} ≠ 0; every polynomial except 0 itself can be written this way. The **degree** is n, the highest power. The **leading term** is a_{n}x^{n}. The **leading coefficient** is a_{n}. [src:openstax] The constant term is a_{0}. The zero polynomial, 0, has no degree and no leading term.

## How to do it

1. For g(x) = 4x² − 9 + 3x^{5} − x, apply the polynomial definition. The powers of x are 2, 0, 5 and 1, all whole numbers, and each coefficient is real, so g is a polynomial. No brackets need multiplying out, and no two terms share a power of x, so nothing needs combining.
2. Use the term and coefficient definitions. Keep each minus sign with its term: 4x², −9, 3x^{5}, −x have coefficients 4, −9, 3, −1. The term −x means −1 times x, and the constant −9 has power 0.
3. Use the degree rule to choose the highest power with a nonzero coefficient: 5. Its term 3x^{5} is the leading term, and 3 is the leading coefficient. Position in the written formula does not determine the degree.
4. Use standard form to reorder the terms from highest power to lowest: g(x) = 3x^{5} + 4x² − x − 9. Addition allows this rearrangement when each term keeps its sign.
5. Check the rearrangement term by term: the same four signed terms occur once each. Then substitute x = 2 into both orders: 4(2)² − 9 + 3(2)^{5} − 2 = 16 − 9 + 96 − 2 = 101 and 3(2)^{5} + 4(2)² − 2 − 9 = 96 + 16 − 2 − 9 = 101. Matching outputs support the check; keeping every signed term is what makes the two forms equal.

## Table

```quarry-table
head:
- Term of f(x) = −2x^{4} + x³ − 7x + 5
- Coefficient
- Power of x
- What to notice
rows:
- - −2x^{4}
  - −2
  - "4"
  - Highest power, so this is the leading term. The degree is 4 and the leading coefficient is −2.
- - x³
  - "1"
  - "3"
  - No number is written, so the coefficient is 1.
- - −7x
  - −7
  - "1"
  - The minus sign belongs to the coefficient, and x alone means x^{1}.
- - "5"
  - "5"
  - "0"
  - No x at all, so the power is 0. This is the constant term.
```

## Worked example

```quarry-example
title: Naming every part of a polynomial written out of order
q: 'For g(x) = 4x² − 9 + 3x^{5} − x, list the terms and their coefficients, then give the degree, the leading term and the leading coefficient, and write g in standard form. In plain words: break the formula into the pieces being added, find the piece with the highest power of x, and put the pieces in order from highest power to lowest.'
steps:
- do: 'Rewrite every subtraction as adding a negative: g(x) = 4x² + (−9) + 3x^{5} + (−x).'
  because: Subtracting is the same as adding a negative, so each minus sign belongs to the term that follows it.
- do: 'Read off the terms: 4x², −9, 3x^{5} and −x. There are four terms.'
  because: A term is one of the pieces being added.
- do: 'Read off the coefficients: 4, −9, 3 and −1.'
  because: The coefficient is the number multiplying the power of x. −x means −1·x, and the constant −9 is its own coefficient.
- do: 'Write the power of x in each term: 2, 0, 5 and 1.'
  because: x alone is x^{1}. The constant −9 is −9·x^{0}, since x^{0} = 1.
- do: 'Pick the largest power: 5. The degree is 5.'
  because: The degree of a polynomial is the highest power of x that appears.
- do: The term carrying the power 5 is 3x^{5}. That is the leading term, and its coefficient 3 is the leading coefficient.
  because: The leading term is chosen by its power, not by where it is written. Here it is the third term on the page.
- do: 'Write the terms from highest power to lowest: g(x) = 3x^{5} + 4x² − x − 9.'
  because: 'Standard form lists the powers in falling order: 5, 2, 1, 0.'
a: |-
  Terms: 4x², −9, 3x^{5}, −x
  Coefficients: 4, −9, 3, −1
  Degree: 5
  Leading term: 3x^{5}
  Leading coefficient: 3
  Standard form: g(x) = 3x^{5} + 4x² − x − 9
check: 'Put x = 2 into both orders. As written: 4·4 − 9 + 3·32 − 2 = 16 − 9 + 96 − 2 = 101. Standard form: 96 + 16 − 2 − 9 = 101. The outputs match, so reordering changed nothing, and in standard form the first term is 3x^{5}, the leading term found above.'
visual:
  kind: note
  params:
    lines:
    - g(x) = 4x² − 9 + 3x^{5} − x
    - 'powers as written: 2, 0, 5, 1'
    - 'highest power: 5'
    - 'standard form: 3x^{5} + 4x² − x − 9'
  caption: The highest power, 5, sits third on the page and moves to the front in standard form.
id: college-algebra/power-functions-and-polynomial-functions/polynomial-vocabulary/example
```

## The trap

The most common mistake is to take the first term on the page as the leading term, or to take the biggest number as the leading coefficient. In 5 + 2x − 3x^{4} the leading term is −3x^{4}, not 5, and the leading coefficient is −3, sign included. Always find the highest power first. The order on the page and the size of the numbers decide nothing.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: Draw a row of slots, one for each power of x from the top power down to 0, and drop each coefficient into its slot. For f(x) = −2x^{4} + x³ − 7x + 5 the slots hold −2, 1, 0, −7 and 5. The 0 marks the missing x² term. The first slot shows the degree on top (4) and the leading coefficient underneath (−2).
  visual:
    kind: fntable
    params:
      in: power of x
      out: coefficient
      x:
      - 4
      - 3
      - 2
      - 1
      - 0
      "y":
      - -2
      - 1
      - 0
      - -7
      - 5
      eval:
      - 4
    caption: 'The highlighted column is the leading term: power 4 on top, leading coefficient −2 underneath.'
- label: With numbers you already know
  text: 'The number 4,073 is a polynomial in disguise: 4·10³ + 0·10² + 7·10 + 3. Replace 10 with x and you get 4x³ + 0x² + 7x + 3. The digits are the coefficients. The first digit, 4, is the leading coefficient. The top exponent on ten, the 3 in 10³, is the degree. The 0 digit holds the place of the missing x² term. Writing thousands before hundreds before tens is standard form, and you have used it all your life.'
  visual:
    kind: note
    params:
      lines:
      - "4073 = 4·10³ + 0·10² + 7·10 + 3"
      - "4x³ + 0x² + 7x + 3 at x = 10"
      - digits 4, 0, 7, 3 = coefficients
      - first digit 4 = leading coefficient
      - top exponent 3 = degree
    caption: A whole number written in place value is a polynomial with 10 standing where x would be.
- label: As a rule of thumb
  text: Combine like terms first, so that no power appears twice. Then, for any polynomial other than 0, ask three questions, in this order. What is the highest power whose coefficient is not 0? That is the degree. Which term carries it? That is the leading term. What number multiplies it? That is the leading coefficient. The order on the page and the size of the numbers never enter.
- label: Why the bracket shortcut must be true
  text: 'When brackets are multiplied, every term of one multiplies every term of the other, and the exponents add. The largest exponent can come from one product only: the highest power in each bracket times the highest power in the others. In (2x + 3)(x − 4) the four products are 2x², −8x, 3x and −12. Only 2x·x reaches power 2, so nothing can cancel it, and 2x² is the leading term.'
  visual:
    kind: area
    params:
      rows:
      - "2x"
      - "+3"
      cols:
      - x
      - −4
      cells:
      - - "2x²"
        - −8x
      - - "3x"
        - −12
    caption: Only the top-left cell, leading term times leading term, reaches the power 2.
```

## Ways to say and write it

```quarry-forms
words: 'Say: f of x equals negative two x to the fourth, plus x cubed, minus seven x, plus five. It is a polynomial of degree four with leading coefficient negative two.'
sentence: The polynomial f has four terms. Its degree is 4, its leading term is −2x^{4}, its leading coefficient is −2 and its constant term is 5.
math:
- f(x) = −2x^{4} + x³ − 7x + 5
- f(x) = a_{n}x^{n} + ... + a_{1}x + a_{0}, with a_{n} ≠ 0
- degree of f = 4
- 'leading term: −2x^{4}'
- 'leading coefficient: a_{4} = −2'
analogy: 'A team lined up tallest first: each player is a term, the shirt number is the coefficient, and the tallest player''s height is the degree.'
visual:
  kind: note
  params:
    lines:
    - a_{n}x^{n} + ... + a_{1}x + a_{0}
    - 'degree: n'
    - 'leading term: a_{n}x^{n}'
    - 'leading coefficient: a_{n}'
    - 'constant term: a_{0}'
  caption: In standard form the first term gives the degree, the leading term and the leading coefficient all at once.
```

## Strategy

```quarry-strategy
title: Naming the parts of any polynomial
steps:
- 'Make sure it is a polynomial: only whole-number powers of x, after any simplifying that keeps it defined for every real x.'
- 'Get it into expanded form: multiply out any brackets, then combine like terms.'
- Circle each term together with its sign.
- Under each term write its coefficient and its power. Fill in the invisible 1, the power 1 on a bare x and the power 0 on a constant.
- Find the largest power with a coefficient other than 0. Name the degree, the leading term and the leading coefficient from that one term. The zero polynomial has none of the three.
- Write the terms from the highest power to the lowest. That is standard form, and the leading term now stands first.
- Check by putting x = 2 into the starting formula and into your standard form. The outputs must match.
flow:
- ask: After simplifying without changing where it is defined, does x still appear in the bottom of a fraction, under a root, or as an exponent?
  "yes": 'It is not a polynomial. Stop: it has no degree and no leading term.'
  "no": Go on.
- ask: Are brackets multiplied together, or does a number or a power of x multiply a bracket?
  "yes": Multiply out to get a sum of terms. If only the degree and leading term are wanted, multiply the leading term of every factor.
  "no": Go on.
- ask: Do two or more terms have the same power of x?
  "yes": Combine them into one term by adding their coefficients. Drop any term whose coefficient becomes 0.
  "no": Go on.
- ask: Is the highest power written first?
  "yes": The first term is the leading term. Read the degree and the leading coefficient from it.
  "no": Find the highest power wherever it sits, read the degree, leading term and leading coefficient from that term, then rewrite in standard form. If every term cancels, the polynomial is 0 and has no degree.
```

## Going further

```quarry-parts
- title: Polynomial
  plain: 'A polynomial is a sum of power functions. Every piece is a number times x to a whole-number power. The powers work like the floors of a building with no basement and no half floors: 0, 1, 2, 3 and up. The numbers in front, the coefficients, can be any real numbers, including negatives, fractions and roots of numbers.'
  facts:
  - 'Allowed powers of x: 0, 1, 2, 3, ... (whole numbers only).'
  - 'Allowed coefficients: any real number, such as −4, [[2|3]] or √{5}.'
  - 'Not a polynomial: x in the bottom of a fraction, as in [[3|x]]; x under a root that does not simplify away, as in √{x}; x as an exponent, as in 2^{x}.'
  - A single power function with a whole-number power, such as 3x^{4}, is a polynomial with one term.
  visual:
    kind: note
    params:
      lines:
      - 'polynomial: 5x³ − [[1|2]]x + √{2}'
      - 'polynomial: 7'
      - 'not a polynomial: 4x² + [[3|x]]'
      - 'not a polynomial: 2^{x} + 1'
    caption: Fractions and roots are allowed in the coefficients, but x itself must carry a whole-number power.
  example:
    title: Polynomial or not
    q: 'Which of these are polynomials? (a) 5x³ − [[1|2]]x + √{2}  (b) 4x² + [[3|x]]  (c) 2^{x} + 1  (d) 7. In plain words: for each one, decide whether every piece is a number times a whole-number power of x.'
    steps:
    - do: '(a) List the powers of x: 3, 1 and 0. It is a polynomial.'
      because: x alone is x^{1}, and √{2} has no x, so it is √{2}·x^{0}. All three powers are whole numbers. The fraction and the root sit in the coefficients, which is allowed.
    - do: '(b) Look at [[3|x]]: x is in the bottom of a fraction. It is not a polynomial.'
      because: Dividing by x is not multiplying by a whole-number power of x.
    - do: '(c) Look at 2^{x}: x is the exponent. It is not a polynomial.'
      because: In a polynomial x is the base and a fixed whole number sits on top. Here the roles are swapped.
    - do: (d) Write 7 as 7·x^{0}. It is a polynomial with one term.
      because: x^{0} = 1, so a plain number is a number times the power 0 of x.
    a: |-
      (a) polynomial
      (b) not a polynomial
      (c) not a polynomial
      (d) polynomial
    check: 'Second way: try to rewrite each one as numbers times whole-number powers. (a) is 5·x³ + (−[[1|2]])·x^{1} + √{2}·x^{0} and (d) is 7·x^{0}, so both fit the pattern. For (b) and (c) no such rewriting exists: one divides by x and the other has x as the exponent.'
    id: college-algebra/power-functions-and-polynomial-functions/polynomial-vocabulary/parts/polynomial/example
  counter:
  - wrong: '[[1|2]]x² + 3 is not a polynomial because it contains a fraction.'
    why: The fraction is the coefficient. Only the power of x has to be a whole number, and here the powers are 2 and 0.
    right: '[[1|2]]x² + 3 is a polynomial. Compare [[1|x²]] + 3, which is not, because there x is in the bottom.'
- title: Term
  plain: A term is one of the pieces being added. Cut the polynomial at each plus or minus sign, the way you tear a strip of tickets at the perforations. The sign at the tear stays with the ticket to its right, so a minus sign is part of the term that follows it.
  facts:
  - Terms are separated by + and − signs.
  - 'A minus sign belongs to the term after it: in x² − 4x the terms are x² and −4x.'
  - The term with no x is called the constant term.
  - Count the terms only after like terms have been combined.
  visual:
    kind: note
    params:
      lines:
      - p(x) = 6x³ − 4x + 11 − x²
      - 'as a sum: 6x³ + (−4x) + 11 + (−x²)'
      - 'terms: 6x³, −4x, 11, −x²'
      - 'constant term: 11'
    caption: Writing each subtraction as adding a negative shows which sign belongs to which term.
  example:
    title: Listing the terms
    q: 'List the terms of p(x) = 6x³ − 4x + 11 − x². In plain words: tear the formula into the pieces that are being added.'
    steps:
    - do: 'Rewrite as a sum: 6x³ + (−4x) + 11 + (−x²).'
      because: Subtracting is adding a negative, so every piece is now joined by a plus sign.
    - do: 'Read the pieces: 6x³, −4x, 11 and −x².'
      because: Each piece of the sum is one term, with its sign.
    a: 'Four terms: 6x³, −4x, 11 and −x².'
    check: 'Put x = 1 into the formula: 6 − 4 + 11 − 1 = 12. Add the four terms at x = 1: 6 + (−4) + 11 + (−1) = 12. The terms add back to the polynomial.'
    id: college-algebra/power-functions-and-polynomial-functions/polynomial-vocabulary/parts/term/example
- title: Coefficient
  plain: 'The coefficient is the number multiplying the power of x in a term. In 5x³ it is 5. It counts copies, like the 6 in a six-pack: 5x³ is five copies of x³. When no number is written, one copy is meant, so the coefficient is 1. When a power of x is missing from the polynomial, there are zero copies of it.'
  facts:
  - 'Nothing written in front: the coefficient is 1.'
  - 'Only a minus sign in front: the coefficient is −1.'
  - A power that does not appear has coefficient 0.
  - The constant term is its own coefficient.
  visual:
    kind: note
    params:
      lines:
      - q(x) = x^{4} − 3x³ + [[2|5]]x − 8
      - 'x^{4}: coefficient 1'
      - 'x³: coefficient −3'
      - 'x²: coefficient 0 (missing)'
      - 'x: coefficient [[2|5]]'
      - 'constant: −8'
    caption: The hidden 1 in front of x^{4} and the 0 for the missing x² are the two coefficients that are not printed.
  example:
    title: Reading every coefficient, including the hidden ones
    q: 'For q(x) = x^{4} − 3x³ + [[2|5]]x − 8, name the coefficient of each power of x from x^{4} down to the constant. In plain words: for each power, say what number multiplies it.'
    steps:
    - do: 'x^{4}: the coefficient is 1.'
      because: No number is written, and x^{4} means 1·x^{4}.
    - do: 'x³: the coefficient is −3.'
      because: The minus sign belongs to the term that follows it.
    - do: 'x²: the coefficient is 0.'
      because: No x² term appears. Zero copies of x² add nothing, since 0·x² = 0.
    - do: 'x: the coefficient is [[2|5]].'
      because: A fraction in front of x is a number multiplying x^{1}.
    - do: 'Constant term: −8.'
      because: The constant term is −8·x^{0}, so it is its own coefficient.
    a: |-
      x^{4}: 1
      x³: −3
      x²: 0
      x: [[2|5]]
      Constant term: −8
    check: 'Rebuild from the coefficients: 1·x^{4} + (−3)·x³ + 0·x² + [[2|5]]·x + (−8) = x^{4} − 3x³ + [[2|5]]x − 8, the original. With x = 5 both give 625 − 375 + 2 − 8 = 244.'
    id: college-algebra/power-functions-and-polynomial-functions/polynomial-vocabulary/parts/coefficient/example
- title: Degree
  plain: 'The degree is the highest power of x in the polynomial, once it is expanded and like terms are combined. It is one number for the whole polynomial. Think of the height of a building: it is the top floor, no matter how many floors sit below it or which of them are empty.'
  facts:
  - Degree = the largest exponent on x whose coefficient is not 0.
  - 'Degree 0: a nonzero constant such as 7. Degree 1: a line such as 3x − 2. Degree 2: a quadratic such as x² + 1. Degree 3: a cubic such as 2x³ − x.'
  - 'The degree counts the power, not the number of terms: x^{5} + 1 has two terms and degree 5.'
  - 'Powers are never added across terms: x³ + x² has degree 3, not 5.'
  visual:
    kind: note
    params:
      lines:
      - "7: degree 0"
      - "3x − 2: degree 1"
      - 'x² + 1: degree 2'
      - "2x³ − x: degree 3"
      - 'x^{5} + 1: degree 5'
    caption: The degree is the largest exponent in sight, whatever the number of terms.
  example:
    title: A degree that hides until like terms are combined
    q: 'Find the degree of r(x) = 2x³ + 5x² − 2x³ + x − 1. In plain words: find the highest power of x that is still there after the formula is tidied up.'
    steps:
    - do: 'Spot the like terms: 2x³ and −2x³ have the same power of x.'
      because: Terms with the same power of x can be combined into one term.
    - do: 'Combine them: 2x³ − 2x³ = 0x³ = 0.'
      because: 'Add the coefficients: 2 + (−2) = 0. Zero copies of x³ is nothing.'
    - do: 'Write what is left: r(x) = 5x² + x − 1.'
      because: The x³ terms cancelled, so they drop out.
    - do: The highest power left is 2, so the degree is 2.
      because: The degree is the highest power with a coefficient that is not 0.
    a: Degree 2.
    check: 'Put x = 2 into both forms. Original: 16 + 20 − 16 + 2 − 1 = 21. Tidied: 20 + 2 − 1 = 21. They agree, and the tidied form has no power above 2.'
    id: college-algebra/power-functions-and-polynomial-functions/polynomial-vocabulary/parts/degree/example
  counter:
  - wrong: r(x) = 2x³ + 5x² − 2x³ + x − 1 has degree 3 because x³ appears in it.
    why: The two x³ terms cancel. A power with coefficient 0 is not there.
    right: 'Combine like terms first: r(x) = 5x² + x − 1, degree 2.'
- title: Leading term
  plain: 'The leading term is the term with the highest power of x. It is the whole piece: sign, coefficient and power together. In a parade the leader walks in front, and standard form puts this term in front. When the polynomial is written out of order, the leader is somewhere in the row and you find it by its power.'
  facts:
  - Leading term = the term whose power equals the degree.
  - 'It includes its sign: in 4 − x² the leading term is −x².'
  - In standard form it is the first term.
  - For a single power function kx^{p} with k ≠ 0 and a whole-number power p, the leading term is the whole function.
  visual:
    kind: note
    params:
      lines:
      - s(x) = 12 + 5x − [[1|2]]x³ + 4x²
      - 'powers as written: 0, 1, 3, 2'
      - 'leading term: −[[1|2]]x³'
      - 'standard form: −[[1|2]]x³ + 4x² + 5x + 12'
    caption: The leading term is third on the page and first in standard form.
  example:
    title: Finding a leading term that is not written first
    q: 'Find the leading term of s(x) = 12 + 5x − [[1|2]]x³ + 4x². In plain words: find the piece with the highest power of x and report the whole piece.'
    steps:
    - do: 'Write the power of x in each term: 0, 1, 3 and 2.'
      because: "12 is 12·x^{0} and 5x is 5·x^{1}."
    - do: The largest power is 3, carried by −[[1|2]]x³.
      because: The leading term is chosen by its power, and the minus sign in front belongs to it.
    - do: 'Write standard form: s(x) = −[[1|2]]x³ + 4x² + 5x + 12.'
      because: Powers fall 3, 2, 1, 0, and the leading term now stands first.
    a: 'Leading term: −[[1|2]]x³.'
    check: 'Put x = 2 into both orders. As written: 12 + 10 − 4 + 16 = 34, since [[1|2]]·8 = 4. Standard form: −4 + 16 + 10 + 12 = 34. Same polynomial, and its first term in standard form is −[[1|2]]x³.'
    id: college-algebra/power-functions-and-polynomial-functions/polynomial-vocabulary/parts/leading-term/example
- title: Leading coefficient
  plain: 'The leading coefficient is the coefficient of the leading term: the number multiplying the highest power of x. It is one number, with its sign. If the leading term is the tallest player in the team photo, the leading coefficient is the number on that player''s shirt.'
  facts:
  - Leading coefficient = the coefficient of the highest power of x.
  - It can be negative, a fraction or 1. It is never 0, because then that term would vanish and a lower power would lead.
  - 'It need not be the biggest coefficient: in 2x^{5} + 9x² it is 2.'
  - For a power function kx^{p} with k ≠ 0 and a whole-number power p, it is k, the number whose sign you used earlier in this unit to see where the arms point.
  visual:
    kind: note
    params:
      lines:
      - t(x) = 3x² − x^{5} + 8
      - 'leading term: −x^{5} = −1·x^{5}'
      - 'leading coefficient: −1'
    caption: A lone minus sign in front of the highest power means the leading coefficient is −1.
  example:
    title: A leading coefficient that is not printed
    q: 'Find the leading coefficient of t(x) = 3x² − x^{5} + 8. In plain words: find the piece with the highest power of x, then say what number multiplies that power.'
    steps:
    - do: 'Write the powers: 2, 5 and 0. The largest is 5.'
      because: The leading term is the one with the highest power.
    - do: The leading term is −x^{5}.
      because: The minus sign in front of x^{5} belongs to that term.
    - do: Write −x^{5} as −1·x^{5}. The leading coefficient is −1.
      because: A lone minus sign means the coefficient is −1.
    a: 'Leading coefficient: −1.'
    check: 'Standard form is −x^{5} + 3x² + 8, and the number multiplying its first term is −1. Test with x = 2: −x^{5} = −32, and −1·2^{5} = −1·32 = −32, the same.'
    id: college-algebra/power-functions-and-polynomial-functions/polynomial-vocabulary/parts/leading-coefficient/example
- title: Factored form and expanded form
  plain: 'The same polynomial can be written two ways. Expanded form is a sum of terms, like a receipt with every item listed. Factored form is a product of brackets, like a sealed carton marked 3 packs of 4. The brackets being multiplied are called factors. Terms and coefficients are read from the expanded form, so a factored polynomial is multiplied out to list them: every term in one bracket multiplies every term in the other. The degree can also be found without that, by adding the degrees of the factors.'
  facts:
  - 'Expanded form: a sum, for example x² + 3x − 4.'
  - 'Factored form: a product, for example (x + 4)(x − 1).'
  - 'Both name the same function: they give the same output for every input.'
  - 'Shortcut for the degree and leading term only: multiply the leading terms of all the factors.'
  visual:
    kind: area
    params:
      rows:
      - x
      - "+4"
      cols:
      - x
      - −1
      cells:
      - - x²
        - −x
      - - "4x"
        - −4
    caption: The four cells are the four products, and they add up to the expanded form x² + 3x − 4.
  example:
    title: From brackets to a sum of terms
    q: 'Expand k(x) = (x + 4)(x − 1), then give its degree, leading term and leading coefficient. In plain words: multiply the brackets out into a sum, then name the piece with the highest power.'
    steps:
    - do: 'Multiply each term of the first bracket by each term of the second: x·x = x², x·(−1) = −x, 4·x = 4x, 4·(−1) = −4.'
      because: Every term in one bracket multiplies every term in the other. These are the four cells of the picture.
    - do: 'Add the four products: x² − x + 4x − 4.'
      because: The product of the brackets is the sum of the four cells.
    - do: 'Combine like terms: −x + 4x = 3x, so k(x) = x² + 3x − 4.'
      because: 'Both terms have x to the power 1, so their coefficients add: −1 + 4 = 3.'
    - do: 'Read the highest power: 2. Degree 2, leading term x², leading coefficient 1.'
      because: x² with no number in front means 1·x².
    a: |-
      Expanded form: k(x) = x² + 3x − 4
      Degree: 2
      Leading term: x²
      Leading coefficient: 1
    check: 'Put x = 2 into both forms. Factored: (2 + 4)(2 − 1) = 6·1 = 6. Expanded: 4 + 6 − 4 = 6. They match. The shortcut agrees too: leading term times leading term is x·x = x².'
    id: college-algebra/power-functions-and-polynomial-functions/polynomial-vocabulary/parts/factored-form-and-expanded-form/example
- title: Sorting function types
  plain: Think of two labels on a storage box. A formula can earn both labels. The power label asks for one fixed multiple of one fixed power. The polynomial label asks for whole-number powers of x. Read the formula after simplifying, the way you unpack a box before naming its contents.
  facts:
  - 'Why: (x³)² repeats x³ twice, so it contains six copies of x. Simplifying can reveal one power that was hidden.'
  - 'Power function: kx^{p}, with k ≠ 0 and p fixed. Negative and fractional p are allowed where the expression is real and defined.'
  - 'Polynomial: a sum of real coefficients times x^{n}, with n = 0, 1, 2, ...; it is defined for every real x.'
  - 'Method: simplify; check for one power; check every exponent and the domain; report both labels when both tests pass.'
  - A root of a number can be a coefficient. A root of x changes its exponent. Cancelling a denominator does not fill a missing input.
  visual:
    kind: note
    params:
      lines:
      - one fixed power → power function
      - only whole-number powers → polynomial
      - "16x⁶ → both"
      - "7x^{−5} → power only"
    caption: The two tests can both pass.
  example:
    id: college-algebra/power-functions-and-polynomial-functions/polynomial-vocabulary/extension/sort-example
    title: One formula can belong to both groups
    q: 'Sort A: (−4x³)²; B: [[7|x⁵]]; C: x² + 8; D: 6^{x−2}. Use Both, Power only, Polynomial only or Neither for each.'
    asks: 'Sort A: (−4x³)²; B: [[7|x⁵]]; C: x² + 8; D: 6^{x−2}. Use Both, Power only, Polynomial only or Neither for each.'
    plan: Simplify first. Test the one-power rule and the polynomial rule separately.
    hints:
    - Simplify first. Test the one-power rule and the polynomial rule separately.
    steps:
    - do: 'A: (−4x³)² = (−4)²(x³)² = 16x⁶. Both.'
      because: Squaring multiplies two copies. There are six x factors, and 16 is a fixed coefficient.
    - do: 'B: [[7|x⁵]] = 7x^{−5}. Power only; x ≠ 0.'
      because: A negative exponent means take the reciprocal. The exponent is fixed, but it is not a whole number.
    - do: 'C: x² + 8 is Polynomial only.'
      because: Its powers are 2 and 0. Two nonzero terms remain, so it is not one fixed multiple of a single power.
    - do: 'D: 6^{x−2} is Neither.'
      because: The variable is in the exponent. That makes an exponential function; a power function has a fixed exponent.
    a: |-
      A: Both
      B: Power only
      C: Polynomial only
      D: Neither
    check: At x = 2, A gives (−32)² = 1024 and 16 · 2⁶ = 1024. B gives 7/32 in either form. The fixed-power and whole-power tests agree with all four labels.
    visual:
      kind: note
      params:
        lines:
        - one fixed power → power function
        - only whole-number powers → polynomial
        - "16x⁶ → both"
        - "7x^{−5} → power only"
      caption: The two tests can both pass.
  counter:
  - wrong: Any expression with a fraction or a root is neither kind.
    why: A fraction can be a constant coefficient, and a root of x is a fractional power.
    right: Check what is raised to a power and where the variable occurs.
  tips:
  - For an exam, practice this method with the answer folded. Check each step against the reason beside it.
```

## Common mistakes

```quarry-counter
- wrong: 'For f(x) = 7 + 2x − 3x^{4}: the leading term is 7 because it is written first.'
  why: Leading means highest power, not first on the page. The powers here are 0, 1 and 4, and this formula is not in standard form.
  right: 'The leading term is −3x^{4}, the degree is 4 and the leading coefficient is −3. Standard form: −3x^{4} + 2x + 7.'
- wrong: 'For f(x) = 2x^{5} + 9x²: the leading coefficient is 9 because 9 is the biggest number.'
  why: The leading coefficient belongs to the highest power, whatever its size. The size of a coefficient plays no part in choosing the leading term.
  right: The highest power is 5, so the leading term is 2x^{5} and the leading coefficient is 2.
- wrong: 'For f(x) = 3x³ − x² + 4: the coefficient of x² is 1, since no number is written.'
  why: No number written means one copy, but the minus sign in front belongs to this term. −x² means −1·x².
  right: The coefficient of x² is −1.
- wrong: The degree of x³ + x² is 5, because 3 + 2 = 5.
  why: 'Exponents add only when powers are multiplied: x³·x² = x^{5}. Here the two terms are added, and adding terms never raises a power.'
  right: 'The degree is 3, the larger of the two powers. Test with x = 2: x³ + x² = 8 + 4 = 12, while x^{5} = 32.'
- wrong: f(x) = (x + 2)(x − 5) has degree 1, because the highest power showing is x.
  why: The degree is read from the expanded form. Multiplying the brackets multiplies x by x, which makes x².
  right: (x + 2)(x − 5) = x² − 5x + 2x − 10 = x² − 3x − 10, so the degree is 2.
- wrong: g(x) = 3x² + [[2|x]] is a polynomial of degree 2.
  why: The piece [[2|x]] divides by x. That is not a number times a whole-number power of x, so the formula is not a polynomial and this vocabulary does not apply to it.
  right: 'Not a polynomial. Compare 3x² + [[2|5]]x, which is one: there the fraction is the coefficient and x is not in the bottom.'
```

## Tips

- Memory device: top power, its term, its number. The top power is the degree, the term that carries it is the leading term, and the number on that term is the leading coefficient.
- Before reading anything, circle each term together with the sign in front of it. The circles stop a minus sign from getting lost.
- Fill in the invisible numbers: x means 1x^{1}, −x means −1x^{1}, and a plain 5 means 5x^{0}.
- Check any reordering or expansion by putting the same small number into the starting formula and into your result. The two outputs must match. x = 2 is a good choice because it tells the powers apart: 2² = 4 but 2³ = 8.
- Putting x = 1 into a polynomial adds up its coefficients, because 1 to any power is 1. For 2x³ + 5x² + x + 7 that gives 2 + 5 + 1 + 7 = 15.
- For a product of brackets, when only the degree and leading term are wanted, multiply the leading term of each factor: (2x + 3)(x − 4) leads with 2x·x = 2x². Watch for a bracket written backwards, such as (5 − x), whose leading term is −x.
- The small numbers below the letter a are name tags, not powers: a_{2} is the coefficient that goes with x².
- Coefficient starts with co, meaning together: it is the number that travels together with the power of x.

## Reminders

```quarry-remind
- skill: Subtracting is adding a negative
  text: "8 − 3 is the same as 8 + (−3). In the same way x² − 4x is x² + (−4x), so the term is −4x."
- skill: The invisible 1
  text: x means 1·x and −x means −1·x, the way one apple is still 1 apple when no number is said.
- skill: Power 1 and power 0
  text: 'x alone is x^{1}. Any nonzero number to the power 0 is 1: going down the list 2³ = 8, 2² = 4, 2^{1} = 2, each step halves, so 2^{0} = 1. That is why 7 = 7·x^{0}.'
- skill: Multiplying powers of x
  text: 'Add the exponents: x²·x³ = x^{5}, because (x·x)·(x·x·x) is five x''s multiplied together. Numbers multiply numbers and x''s multiply x''s: 2x·3x = 6x².'
- skill: Distributing
  text: 'The number outside multiplies every term inside: 3(x + 4) = 3x + 12. Test with x = 1: 3·5 = 15 and 3 + 12 = 15.'
- skill: Multiplying two brackets
  text: 'Every term in the first bracket multiplies every term in the second: (x + 2)(x + 3) = x² + 3x + 2x + 6 = x² + 5x + 6.'
- skill: Combining like terms
  text: 'Terms with the same power of x add by adding their coefficients: 3x + 2x = 5x, like 3 apples plus 2 apples. Different powers stay apart: 3x² + 2x cannot be combined.'
- skill: Signs when multiplying
  text: 'Same signs give a positive, different signs give a negative: (−2)(−5) = 10 and (3)(−4) = −12.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: already in standard form'
  q: 'Name the terms, the coefficients, the degree, the leading term and the leading coefficient of f(x) = 2x³ + 5x² + x + 7. In plain words: break the formula into its pieces and name them.'
  steps:
  - do: 'Split at the plus signs: 2x³, 5x², x and 7.'
    because: Terms are the pieces being added.
  - do: 'Read the coefficients: 2, 5, 1 and 7.'
    because: x with no number in front means 1·x, and the constant term is its own coefficient.
  - do: 'Read the powers: 3, 2, 1 and 0.'
    because: x alone is x^{1}, and 7 is 7·x^{0}.
  - do: 'The highest power is 3: the degree is 3, the leading term is 2x³ and the leading coefficient is 2.'
    because: All three are read from the term with the highest power.
  a: |-
    Terms: 2x³, 5x², x, 7
    Coefficients: 2, 5, 1, 7
    Degree: 3
    Leading term: 2x³
    Leading coefficient: 2
  check: 'The powers 3, 2, 1, 0 already fall from left to right, so this is standard form and its first term, 2x³, must be the leading term. Also, putting x = 1 into the formula adds the coefficients: 2 + 5 + 1 + 7 = 15, which matches 2·1 + 5·1 + 1 + 7 = 15.'
  id: college-algebra/power-functions-and-polynomial-functions/polynomial-vocabulary/ladder/rung-1-already-in-standard-form
- title: 'Rung 2: minus signs and coefficients that are not printed'
  q: 'Name the terms, the coefficients, the degree, the leading term and the leading coefficient of g(x) = −x^{4} + 6x² − x − 3. Also give the coefficient of x³. In plain words: name the pieces, taking care with the signs and the hidden numbers.'
  steps:
  - do: 'Rewrite as a sum: −x^{4} + 6x² + (−x) + (−3).'
    because: Each minus sign belongs to the term that follows it.
  - do: 'Terms: −x^{4}, 6x², −x and −3.'
    because: These are the pieces of the sum.
  - do: 'Coefficients: −1, 6, −1 and −3.'
    because: 'A lone minus sign means −1: −x^{4} = −1·x^{4} and −x = −1·x.'
  - do: The coefficient of x³ is 0.
    because: No x³ term appears, so there are zero copies of x³.
  - do: 'Powers: 4, 2, 1, 0. The highest is 4: degree 4, leading term −x^{4}, leading coefficient −1.'
    because: The leading term keeps its sign, and its coefficient is the hidden −1.
  a: |-
    Terms: −x^{4}, 6x², −x, −3
    Coefficients: −1, 6, −1, −3
    Coefficient of x³: 0
    Degree: 4
    Leading term: −x^{4}
    Leading coefficient: −1
  check: 'Rebuild from the coefficients at x = 2: (−1)·16 + 0·8 + 6·4 + (−1)·2 + (−3) = −16 + 0 + 24 − 2 − 3 = 3. The formula gives −16 + 24 − 2 − 3 = 3. They match.'
  id: college-algebra/power-functions-and-polynomial-functions/polynomial-vocabulary/ladder/rung-2-minus-signs-and-coefficients-that-are-not-printed
- title: 'Rung 3: out of order, with a fraction'
  q: 'Write h(x) = 8 − [[3|4]]x² + 5x^{6} − 2x³ in standard form and give its degree, leading term and leading coefficient. In plain words: sort the pieces from highest power to lowest and name the first one.'
  steps:
  - do: 'Write the power in each term as written: 0, 2, 6 and 3.'
    because: "8 is 8·x^{0}. The order on the page is not the order of the powers."
  - do: The highest power is 6, carried by 5x^{6}. Degree 6, leading term 5x^{6}, leading coefficient 5.
    because: The leading term is chosen by its power, wherever it sits.
  - do: 'Sort the terms by falling power, each with its sign: 5x^{6} − 2x³ − [[3|4]]x² + 8.'
    because: 'Standard form runs from the highest power to the lowest: 6, 3, 2, 0.'
  a: |-
    Standard form: h(x) = 5x^{6} − 2x³ − [[3|4]]x² + 8
    Degree: 6
    Leading term: 5x^{6}
    Leading coefficient: 5
  check: 'Put x = 2 into both orders, using [[3|4]]·4 = 3, 5·64 = 320 and 2·8 = 16. As written: 8 − 3 + 320 − 16 = 309. Standard form: 320 − 16 − 3 + 8 = 309. They match.'
  id: college-algebra/power-functions-and-polynomial-functions/polynomial-vocabulary/ladder/rung-3-out-of-order-with-a-fraction
- title: 'Rung 4: distribute a number, then combine like terms'
  q: 'Find the degree, the leading term and the leading coefficient of p(x) = 3(2x² − x) + 5x − 6x². In plain words: tidy the formula into a sum with one term for each power, then name the highest power left.'
  steps:
  - do: 'Distribute the 3: 3·2x² = 6x² and 3·(−x) = −3x, so p(x) = 6x² − 3x + 5x − 6x².'
    because: The number outside a bracket multiplies every term inside it.
  - do: 'Combine the x² terms: 6x² − 6x² = 0.'
    because: 'Same power, so add the coefficients: 6 + (−6) = 0. The x² terms cancel.'
  - do: 'Combine the x terms: −3x + 5x = 2x.'
    because: 'Same power, so add the coefficients: −3 + 5 = 2.'
  - do: What is left is p(x) = 2x. Degree 1, leading term 2x, leading coefficient 2.
    because: x alone is x^{1}, and it is the only power left.
  a: |-
    p(x) = 2x
    Degree: 1
    Leading term: 2x
    Leading coefficient: 2
  check: 'Put x = 2 into the original: 3(8 − 2) + 10 − 24 = 18 + 10 − 24 = 4. The tidied form gives 2·2 = 4. With x = 3: 3(18 − 3) + 15 − 54 = 45 + 15 − 54 = 6, and 2·3 = 6. They match both times.'
  id: college-algebra/power-functions-and-polynomial-functions/polynomial-vocabulary/ladder/rung-4-distribute-a-number-then-combine-like-terms
- title: 'Rung 5: two brackets'
  q: 'Expand q(x) = (2x + 3)(x − 4) and name its terms, coefficients, degree, leading term and leading coefficient. In plain words: multiply the brackets out into a sum, then name the pieces.'
  steps:
  - do: 'Multiply each term of the first bracket by each term of the second: 2x·x = 2x², 2x·(−4) = −8x, 3·x = 3x, 3·(−4) = −12.'
    because: Every term in one bracket multiplies every term in the other. These are the four cells of the picture.
  - do: 'Add the products: 2x² − 8x + 3x − 12.'
    because: The product of the brackets is the sum of the four cells.
  - do: 'Combine like terms: −8x + 3x = −5x, so q(x) = 2x² − 5x − 12.'
    because: Both have x to the power 1, and −8 + 3 = −5.
  - do: 'Terms: 2x², −5x, −12. Coefficients: 2, −5, −12.'
    because: Each minus sign belongs to the term that follows it.
  - do: 'Highest power 2: degree 2, leading term 2x², leading coefficient 2.'
    because: All three are read from the term with the highest power.
  a: |-
    Expanded form: q(x) = 2x² − 5x − 12
    Terms: 2x², −5x, −12
    Coefficients: 2, −5, −12
    Degree: 2
    Leading term: 2x²
    Leading coefficient: 2
  check: 'Put x = 2 into both forms. Factored: (4 + 3)(2 − 4) = 7·(−2) = −14. Expanded: 8 − 10 − 12 = −14. They match. The shortcut agrees: leading term times leading term is 2x·x = 2x².'
  visual:
    kind: area
    params:
      rows:
      - "2x"
      - "+3"
      cols:
      - x
      - −4
      cells:
      - - "2x²"
        - −8x
      - - "3x"
        - −12
    caption: The two middle cells, −8x and 3x, are like terms and combine into −5x.
  id: college-algebra/power-functions-and-polynomial-functions/polynomial-vocabulary/ladder/rung-5-two-brackets
- title: 'Rung 6: a number and x in front of two brackets'
  q: 'Expand r(x) = −3x(x − 2)(x + 5) and name its terms, degree, leading term and leading coefficient. In plain words: multiply everything out into a sum, then name the pieces.'
  steps:
  - do: 'Multiply the two brackets first: x·x = x², x·5 = 5x, −2·x = −2x, −2·5 = −10, so (x − 2)(x + 5) = x² + 5x − 2x − 10.'
    because: Every term in one bracket multiplies every term in the other.
  - do: 'Combine like terms: 5x − 2x = 3x. The product is x² + 3x − 10.'
    because: Both have x to the power 1, and 5 − 2 = 3.
  - do: 'Multiply every term by −3x: −3x·x² = −3x³, −3x·3x = −9x², −3x·(−10) = 30x.'
    because: The factor outside multiplies each term inside. Exponents add when powers of x are multiplied, and a negative times a negative is positive.
  - do: 'r(x) = −3x³ − 9x² + 30x. Terms: −3x³, −9x², 30x. There is no constant term.'
    because: Every term kept at least one x, so the coefficient of x^{0} is 0.
  - do: 'Highest power 3: degree 3, leading term −3x³, leading coefficient −3.'
    because: All three are read from the term with the highest power, sign included.
  a: |-
    Expanded form: r(x) = −3x³ − 9x² + 30x
    Terms: −3x³, −9x², 30x
    Degree: 3
    Leading term: −3x³
    Leading coefficient: −3
  check: 'Put x = 1 into both forms. Factored: −3·1·(1 − 2)·(1 + 5) = −3·(−1)·6 = 18. Expanded: −3 − 9 + 30 = 18. With x = 3: factored −9·1·8 = −72, expanded −81 − 81 + 90 = −72. The shortcut agrees: −3x·x·x = −3x³.'
  visual:
    kind: area
    params:
      rows:
      - x
      - −2
      cols:
      - x
      - "+5"
      cells:
      - - x²
        - "5x"
      - - −2x
        - −10
    caption: The two brackets give x² + 3x − 10 before the −3x in front multiplies every term.
  id: college-algebra/power-functions-and-polynomial-functions/polynomial-vocabulary/ladder/rung-6-a-number-and-x-in-front-of-two-brackets
- title: 'Rung 7: degree and leading term of a long product, without expanding'
  q: 'Without multiplying everything out, find the degree, the leading term and the leading coefficient of u(x) = −4x²(x − 1)(3x + 2)(5 − x). In plain words: find only the piece with the highest power that the full expansion would have.'
  steps:
  - do: 'List the four factors: −4x², (x − 1), (3x + 2) and (5 − x).'
    because: The highest power of the product can only come from multiplying the highest power of every factor.
  - do: 'Pick the leading term of each factor: −4x², x, 3x and −x.'
    because: In (5 − x) the highest power is on −x, not on the 5 written first. This is the gotcha.
  - do: 'Multiply the coefficients: (−4)·(1)·(3)·(−1) = 12.'
    because: Numbers multiply numbers. Two negatives make a positive.
  - do: 'Multiply the powers of x: x²·x·x·x = x^{5}.'
    because: 'Exponents add when powers are multiplied: 2 + 1 + 1 + 1 = 5.'
  - do: The leading term is 12x^{5}, so the degree is 5 and the leading coefficient is 12.
    because: Every other product in the expansion uses at least one lower power, so it cannot reach x^{5} or cancel this term.
  a: |-
    Degree: 5
    Leading term: 12x^{5}
    Leading coefficient: 12
  check: 'Second way, the long way: (x − 1)(3x + 2) = 3x² − x − 2. Times (5 − x): −3x³ + 16x² − 3x − 10. Times −4x²: 12x^{5} − 64x^{4} + 12x³ + 40x². The first term is 12x^{5}. With x = 2 the factored form gives −16·1·8·3 = −384 and the expanded form gives 384 − 1024 + 96 + 160 = −384.'
  id: college-algebra/power-functions-and-polynomial-functions/polynomial-vocabulary/ladder/rung-7-degree-and-leading-term-of-a-long-product-without-expanding
- id: college-algebra/power-functions-and-polynomial-functions/polynomial-vocabulary/extension/sort-practice-one
  title: 'Rung 8: sort after simplifying'
  q: 'Sort A: (−2x⁴)³; B: [[9|x⁴]]; C: √{13}x² − 7; D: 8^{x+3}. Use Both, Power only, Polynomial only or Neither for each.'
  asks: 'Sort A: (−2x⁴)³; B: [[9|x⁴]]; C: √{13}x² − 7; D: 8^{x+3}. Use Both, Power only, Polynomial only or Neither for each.'
  plan: Simplify first. Test the one-power rule and the polynomial rule separately.
  hints:
  - Simplify first. Test the one-power rule and the polynomial rule separately.
  steps:
  - do: 'A = −8x^{12}: Both.'
    because: 'Cube the coefficient: (−2)³ = −8. Cubing x⁴ multiplies its exponent by 3: 4 · 3 = 12.'
  - do: 'B = 9x^{−4}: Power only, with x ≠ 0.'
    because: One fixed negative power is allowed for a power function, but not for a polynomial.
  - do: 'C: Polynomial only.'
    because: √{13} is a fixed real coefficient. The powers of x are 2 and 0.
  - do: 'D: Neither.'
    because: The exponent changes with x.
  a: |-
    A: Both
    B: Power only
    C: Polynomial only
    D: Neither
  check: A at x = 1 gives (−2)³ = −8. B at x = 2 gives 9/16 from division and from the negative power. In C the root is on a number, not on x.
- id: college-algebra/power-functions-and-polynomial-functions/polynomial-vocabulary/extension/sort-practice-two
  title: 'Rung 9: roots, constants and a fraction'
  q: 'Sort A: 5√{x}; B: 11; C: (x − 6)(x + 2); D: [[x² + 8|x² + 3]]. Use Both, Power only, Polynomial only or Neither for each.'
  asks: 'Sort A: 5√{x}; B: 11; C: (x − 6)(x + 2); D: [[x² + 8|x² + 3]]. Use Both, Power only, Polynomial only or Neither for each.'
  plan: Simplify first. Test the one-power rule and the polynomial rule separately.
  hints:
  - Simplify first. Test the one-power rule and the polynomial rule separately.
  steps:
  - do: 'A = 5x^{1/2}: Power only, with x ≥ 0.'
    because: The exponent 1/2 means square root. It is fixed, but not a whole number.
  - do: 'B: Both.'
    because: A nonzero constant is a power function with exponent 0 and a polynomial of degree 0.
  - do: 'C = x² − 4x − 12: Polynomial only.'
    because: Multiplying out leaves three terms with whole-number powers.
  - do: 'D: Neither. Rewrite it as 1 + [[5|x² + 3]].'
    because: This extra fraction never vanishes. Its values approach 1 at both ends, while a nonconstant polynomial cannot do that. A single power approaching 1 at infinity would have exponent 0 and be constant.
  a: |-
    A: Power only
    B: Both
    C: Polynomial only
    D: Neither
  check: A at x = 9 is 15. C at x = 0 is −12 in both forms. D at x = 0 is 8/3, and at x = 1 is 9/4, so it is not the constant 1 it approaches.
```

## Flash cards

```quarry-flash
- id: college-algebra/power-functions-and-polynomial-functions/polynomial-vocabulary/flash/in-7x-2x3-4
  q: In 7x − 2x³ + 4, which term is the leading term, and what is the degree?
  a: |-
    The leading term is −2x³, because 3 is the highest power.
    The degree is 3.
    Like the tallest player in a team photo, the leading term is found by height, not by where it stands in the line.
- id: college-algebra/power-functions-and-polynomial-functions/polynomial-vocabulary/flash/what-is-the-coefficient-of-each
  q: What is the coefficient of each term in x⁴ − x + 6?
  a: |-
    x⁴ has coefficient 1, because nothing written in front means 1.
    −x has coefficient −1, because a lone minus sign means −1.
    6 is the constant term, with coefficient 6: it is 6 · x^{0}, a plain number with power 0.
- id: college-algebra/power-functions-and-polynomial-functions/polynomial-vocabulary/flash/why-is-the-second-term-of
  q: Why is the second term of 3x² − 5x read as −5x and not 5x?
  a: |-
    Subtracting is adding a negative, so 3x² − 5x means 3x² + (−5x).
    The sign travels with the term that follows it.
    The coefficient is −5, sign included.
- id: college-algebra/power-functions-and-polynomial-functions/polynomial-vocabulary/flash/is-4x2-3-x-a-polynomial
  q: Is 4x² + [[3|x]] a polynomial?
  a: |-
    No. Every power of x in a polynomial must be a whole number (0, 1, 2, 3, ...).
    That rules out an x left in the bottom of a fraction, under a root, or in an exponent after simplifying.
    Here x sits in the bottom of a fraction, and nothing cancels it.
```

## What to keep

- Exam skills: sort power functions, polynomials, both and neither; simplify powers before deciding.
- Find degree and leading coefficient in a sum or a product, including repeated factors and factors written in reverse order.
