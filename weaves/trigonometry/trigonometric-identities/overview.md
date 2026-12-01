---
id: "0290be63-999a-52cc-b82e-38862f78a77e"
slug: overview
title: Trigonometric identities
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/trigonometric-identities
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - what-an-identity-is-and-how-it-differs-from-an-equation
  - the-reciprocal-and-quotient-identities
  - the-pythagorean-identities-from-the-unit-circle
  - even-and-odd-what-a-negative-angle-does
  - simplifying-an-expression-step-by-step
  - proving-an-identity-by-working-on-one-side
  - the-usual-mistakes-in-a-proof
---

# Trigonometric identities

## The story

This unit begins by pinning down what an identity is: an equation that holds at every angle where both of its sides make sense, so it is a tool you use rather than a puzzle you solve. It then gathers the basic identities from the unit circle and gives each one its reason: every reciprocal identity and quotient identity, the three forms of the Pythagorean identity, and the facts that cosine is an even function and sine is an odd function. With those in hand, you simplify expressions one named step at a time, and you prove that two expressions are the same by changing one side into the other, sometimes by multiplying by a conjugate. The unit ends with the mistakes that make a proof fall apart and the reason each one fails.

## In picture-book words

```quarry-eli5
text: |-
  Picture a jar of loose change and the trades you know by heart: five nickels for a quarter, four quarters for a dollar bill. A fair trade changes how the money looks, never what it is worth, and it holds every time. A trig **identity** is a fair trade like that: two ways of writing an amount that agree at every angle where both make sense. An **equation** is a question instead: at which angles do two amounts match? One angle where both sides make sense and differ, a **counterexample**, shows a claim is not an identity, while agreeing at one angle, or at many, proves nothing.

  First you fill a card with trig trades. Using a reciprocal identity or a quotient identity, you can write tan, cot, sec and csc in sine and cosine, the way every coin can be counted in dollars. The Pythagorean identity sin²t + cos²t = 1 is a stack that is always worth exactly 1. Turn by the same amount the other way, to the negative angle −t, and cosine keeps its value, which makes it an **even function**, while sine changes sign, which makes it an **odd function**. To simplify, you tidy the jar: change everything into sine and cosine, combine, and trade every sin²t + cos²t for 1.

  Proving an identity is like showing that a handful of change is worth one dollar: you trade on that handful alone, one fair trade at a time, until it is a single dollar bill, and you never touch the other side. Sometimes you break a bill into coins first, because the next trade needs them. Beware moves that only look like trades. Rounding to the nearest dollar makes 90 cents and 110 cents look the same, and squaring makes −1 and 1 look the same, since both become 1. After such a **one-way step**, a match proves nothing about what came before it. Starting from the claim and working on both sides at once, as if solving an equation, and dividing by something that can be 0 are the other two traps.
visual:
  kind: note
  params:
    lines:
    - "4 quarters = 1 dollar"
    - csc t = [[1|sin t]]
    - sec t = [[1|cos t]]
    - cot t = [[1|tan t]]
    - tan t = [[sin t|cos t]]
    - sin²t + cos²t = 1
    - cos(−t) = cos t, sin(−t) = −sin t
  caption: 'The top line is a coin trade, and each line under it is a trig trade of the same kind: two forms worth the same at every angle where both sides make sense.'
```

## The plan

```quarry-plan
know:
- 'What an identity is: its two sides are equal at every angle where both are defined. An equation is a question instead: at which angles are the two sides equal? Usually only some angles work. One angle where both sides are defined and differ, a counterexample, proves a claim is not an identity; agreement at any number of angles never proves that it is.'
- 'The reciprocal identities: csc t = [[1|sin t]], sec t = [[1|cos t]], cot t = [[1|tan t]].'
- The quotient identity tan t = [[sin t|cos t]].
- The Pythagorean identity sin²t + cos²t = 1, true at every angle t.
- 'What a negative angle does: cos(−t) = cos t, so cosine is an even function; sin(−t) = −sin t, so sine is an odd function.'
- 'The usual first move, and the move to make when stuck: rewrite tan, cot, sec and csc in sine and cosine.'
- 'How a proof goes: start with the more complicated side, change only that side, one named step at a time, and stop when it reads exactly as the other side.'
- 'The three usual mistakes in a proof: starting from the claim and working on both sides as if solving an equation, squaring both sides, and dividing by an expression that can be 0.'
rebuild:
- 'cot t = [[cos t|sin t]] and the flipped forms sin t = [[1|csc t]], cos t = [[1|sec t]], tan t = [[1|cot t]]: no need to memorize them. A reciprocal pair works both ways, so turn the fraction you already know upside down.'
- 'Where tan, sec, csc and cot are undefined: write each in sine and cosine and look at the bottom. The functions tan t and sec t have cos t on the bottom, so they have no value where cos t = 0, at t = [[π|2]] + kπ (90° + k · 180°). The functions csc t and cot t have sin t on the bottom, so they have no value where sin t = 0, at t = kπ (k · 180°). Here k is any integer.'
- "1 + tan²t = sec²t: no need to memorize it. Where cos t ≠ 0, divide every term of sin²t + cos²t = 1 by cos²t: [[sin²t|cos²t]] + [[cos²t|cos²t]] = [[1|cos²t]], which reads tan²t + 1 = sec²t."
- "1 + cot²t = csc²t: no need to memorize it either. Where sin t ≠ 0, divide every term of sin²t + cos²t = 1 by sin²t: [[sin²t|sin²t]] + [[cos²t|sin²t]] = [[1|sin²t]], which reads 1 + cot²t = csc²t."
- 'Rearranged forms such as cos²t = 1 − sin²t or tan²t = sec²t − 1: subtract one term from both sides of a Pythagorean identity. That is allowed because the identity is already known to be true. The claim you are proving is not known yet, so this unit''s proofs do not treat it this way.'
- 'tan(−t) = −tan t: write it in sine and cosine, [[sin(−t)|cos(−t)]] = [[−sin t|cos t]] = −tan t. The same move gives sec(−t) = sec t, csc(−t) = −csc t and cot(−t) = −cot t.'
- 'Multiplying by a conjugate: the conjugate of 1 − sin t is 1 + sin t, the same two terms with the sign between them switched. Multiply the top and the bottom by it, where 1 + sin t ≠ 0. The bottom becomes (1 − sin t)(1 + sin t) = 1 + sin t − sin t − sin²t = 1 − sin²t, which the Pythagorean identity trades for cos²t.'
- 'Why changing one side is safe and working on both sides needs care: each step on one side swaps an expression for one with the same value, so the first line equals the last wherever every line has a value. Working on both sides starts from the claim, so it proves the claim only if every step can be run backwards, and a single one-way step can carry a false claim to a true line.'
- 'Why squaring both sides fails: −1 = 1 is false, yet squaring both sides gives 1 = 1, which is true. A move that can turn a false line into a true one is a one-way step, and a true line reached after it proves nothing about the line before it.'
- 'Why dividing by an expression that can be 0 fails: at an angle where it is 0, the division has no answer, so the chain of equal lines breaks there.'
sheet:
- 'Reciprocal identities: csc t = [[1|sin t]], sec t = [[1|cos t]], cot t = [[1|tan t]].'
- 'Quotient identities: tan t = [[sin t|cos t]], cot t = [[cos t|sin t]].'
- 'Undefined: tan t and sec t where cos t = 0, at t = [[π|2]] + kπ (90° + k · 180°); csc t and cot t where sin t = 0, at t = kπ (k · 180°); k is any integer.'
- 'Pythagorean identities: sin²t + cos²t = 1; 1 + tan²t = sec²t; 1 + cot²t = csc²t.'
- 'The same, rearranged: sin²t = 1 − cos²t; cos²t = 1 − sin²t; tan²t = sec²t − 1; cot²t = csc²t − 1; sec²t − tan²t = 1; csc²t − cot²t = 1.'
- 'Negative angles: cos(−t) = cos t and sec(−t) = sec t (even); sin(−t) = −sin t, tan(−t) = −tan t, csc(−t) = −csc t, cot(−t) = −cot t (odd).'
- 'Simplify: rewrite in sine and cosine; put fractions over one bottom; trade sin²t + cos²t for 1; factor; cancel only a factor that multiplies the whole top and the whole bottom.'
- 'Conjugates: (1 − sin t)(1 + sin t) = 1 − sin²t = cos²t; (1 − cos t)(1 + cos t) = 1 − cos²t = sin²t.'
- 'Prove: start with the more complicated side; change only that side; name the identity at each step; stop when it reads exactly as the other side. Do not start from the claim and work both sides, square both sides, or divide by an expression that can be 0.'
- 'Check or disprove: try one angle where both sides are defined. Different values prove it is not an identity; equal values prove nothing.'
devices:
- 'Identity or equation: two working clocks set to the same time agree at every moment, like an identity; a stopped clock agrees with them only twice a day, like an equation. One glance where they disagree settles the question; one glance where they agree settles nothing.'
- 'Reciprocal identities: in every pair, exactly one name starts with co. Sine pairs with cosecant, cosine with secant, tangent with cotangent. That rules out the tempting wrong pair, cosine with cosecant.'
- 'Quotient identity: tangent measures steepness, how far up over how far across. On the unit circle, up is sin t and across is cos t, so tan t = [[sin t|cos t]], with the height on top.'
- 'Pythagorean identity: the dog on a 1-meter leash. Its walk east, cos t, and its walk north, sin t, are the two short sides of a right triangle whose long side is the leash, so cos²t + sin²t = 1² = 1.'
- 'Negative angles: a tree and its reflection in a still lake share their place along the shore, but up turns into down. Cosine is the place along the shore, so it stays the same; sine is the height, so it changes sign.'
- 'Sine and cosine first: a jar of coins from four countries cannot be counted until every coin is changed into dollars. Sine and cosine are the dollars.'
- 'One side only: to show that three quarters and five nickels make a dollar, you trade on the handful, five nickels for a quarter, then four quarters for a bill. You never reach over and change the dollar on the other side.'
- 'The safe habit, as a chant: one side only, no squaring, no dividing by what can be 0. Behind it stands the friend who praises every outfit: a step that can turn a false line into a true one makes the true line you reach worth nothing as proof.'
```

## Refreshers

```quarry-refresh
title: Adding and subtracting fractions with a common denominator
plain: 'A fraction counts slices. The bottom number, the **denominator**, says how big each slice is: in [[2|3]] of a pizza, each slice is one third of the pizza. The top number, the **numerator**, says how many slices you have. You can add slices only when they are the same size, the way you can add dimes to dimes but must turn dimes and quarters into cents before adding them. So to add [[2|3]] and [[1|4]], you first recut both into slices of one shared size, here twelfths. A bottom that both old bottoms divide into evenly is a **common denominator**. Then you add the slice counts. In this unit the bottoms are often sin t and cos t, and the same moves work.'
steps:
- 'Problem: [[2|3]] + [[1|4]]. Find a common denominator by multiplying the two bottoms: 3 · 4 = 12. Both 3 and 4 divide 12 evenly, so twelfths can stand in for thirds and for quarters.'
- 'Rewrite [[2|3]] in twelfths. The bottom 3 becomes 12 when it is multiplied by 4, so multiply the top by 4 as well: [[2|3]] = [[2 · 4|3 · 4]] = [[8|12]]. This is allowed because [[4|4]] = 1, and multiplying by 1 changes how a fraction looks, not what it is worth.'
- 'Rewrite [[1|4]] in twelfths. The bottom 4 needs a factor of 3 to become 12, so the top gets a factor of 3 too: [[1|4]] = [[1 · 3|4 · 3]] = [[3|12]].'
- 'Add the tops and keep the bottom: [[8|12]] + [[3|12]] = [[8 + 3|12]] = [[11|12]]. The bottom stays 12 because the slices are still twelfths; adding counts how many slices there are and does not change their size.'
- 'Check with decimals: [[2|3]] ≈ 0.667 and [[1|4]] = 0.25 add to about 0.917, and [[11|12]] ≈ 0.917 too (both rounded).'
- 'Now the same moves with trigonometry: [[cos t|sin t]] + [[sin t|cos t]]. Treat sin t and cos t as two different numbers, the way 3 and 4 were. Their product, sin t cos t, is a common denominator.'
- 'Rewrite each fraction. The first bottom is missing cos t, so multiply its top and its bottom by cos t: [[cos t · cos t|sin t · cos t]] = [[cos²t|sin t cos t]]. The second bottom is missing sin t: [[sin t · sin t|cos t · sin t]] = [[sin²t|sin t cos t]].'
- 'Add the tops over the shared bottom: [[cos²t + sin²t|sin t cos t]]. This one fraction equals the sum at every angle where sin t and cos t are not 0. A later lesson shows that its top always equals 1.'
- 'Check at 45°, where sin 45° = cos 45° = [[√{2}|2]]. Each original fraction is a number divided by itself, so each is 1 and the sum is 2. In the new fraction the top is [[2|4]] + [[2|4]] = 1, because ([[√{2}|2]])² = [[2|4]] (√{2} · √{2} = 2), and the bottom is [[√{2}|2]] · [[√{2}|2]] = [[2|4]], which is [[1|2]] by the same top-and-bottom rule run backwards: [[1 · 2|2 · 2]]. Then 1 ÷ [[1|2]] = 2, since two halves make a whole. Both ways give 2.'
why: 'The bottom of a fraction tells the size of each piece (a bottom of 4 means fourths, four equal pieces to a whole), and only pieces of the same size can be counted together, the way 3 dimes and 2 quarters are not 5 of anything until both become cents: 30 + 50 = 80 cents. Rewriting a fraction multiplies it by a form of 1, such as [[4|4]] or [[cos t|cos t]] (when cos t is not 0), so its value never changes. The product of the two bottoms always works as a common denominator, because each bottom divides it evenly.'
tryit:
- q: 'Subtract: [[3|4]] − [[2|5]].'
  a: '[[7|20]]. Multiply the bottoms for a common denominator, 4·5 = 20: [[3|4]] = [[15|20]] and [[2|5]] = [[8|20]], so [[15|20]] − [[8|20]] = [[7|20]]. Check: 0.75 − 0.4 = 0.35, and [[7|20]] = 0.35.'
  id: trigonometry/trigonometric-identities/refresh/adding-and-subtracting-fractions-with-a-common-denominator/try/subtract-3-4-2-5
- q: Write [[1|cos t]] − cos t as one fraction.
  a: '[[1 − cos²t|cos t]]. Write cos t as [[cos t|1]]. The common denominator is cos t, so [[cos t|1]] = [[cos t·cos t|1·cos t]] = [[cos²t|cos t]], and [[1|cos t]] − [[cos²t|cos t]] = [[1 − cos²t|cos t]].'
  id: trigonometry/trigonometric-identities/refresh/adding-and-subtracting-fractions-with-a-common-denominator/try/write-1-cos-t-cos-t
- q: 'Add: [[1|sin t]] + [[1|cos t]].'
  a: '[[cos t + sin t|sin t cos t]]. The common denominator is sin t cos t; the first fraction becomes [[cos t|sin t cos t]] and the second becomes [[sin t|sin t cos t]].'
  id: trigonometry/trigonometric-identities/refresh/adding-and-subtracting-fractions-with-a-common-denominator/try/add-1-sin-t-1-cos-t
visual:
  kind: fraction_bars
  params:
    fractions:
    - - 2
      - 3
    - - 8
      - 12
    - - 1
      - 4
    - - 3
      - 12
  caption: '[[2|3]] and [[8|12]] cover the same length, and so do [[1|4]] and [[3|12]]: recutting into twelfths changes the slices, not the amount.'
counter:
- wrong: '[[2|3]] + [[1|4]] = [[3|7]], adding the tops and adding the bottoms.'
  why: '[[3|7]] ≈ 0.43 is smaller than [[2|3]] ≈ 0.67, yet adding a positive amount must make the total bigger. The bottoms name slice sizes, and sizes do not add.'
  right: 'Recut into twelfths first: [[8|12]] + [[3|12]] = [[11|12]].'
- wrong: '[[1|sin t]] + [[1|cos t]] = [[2|sin t + cos t]].'
  why: It is the same tops-and-bottoms mistake. At 45° each of [[1|sin t]] and [[1|cos t]] is about 1.41, so the sum is about 2.83, while sin t + cos t ≈ 1.41 makes [[2|sin t + cos t]] ≈ 1.41.
  right: '[[cos t + sin t|sin t cos t]], which at 45° is about 1.41 ÷ 0.5 ≈ 2.83, matching the sum.'
tips:
- 'When the two bottoms share nothing, their product is always a common denominator: 3 · 4 = 12, and sin t · cos t = sin t cos t.'
- Whatever you multiply a bottom by, multiply its top by the same thing, so the fraction keeps its value.
- Check a number answer with decimals, and a trigonometric one at a friendly angle such as 45°.
remind:
- skill: Squares of sine and cosine
  text: sin²t means (sin t)², the value of sin t times itself. If sin t = 0.6, then sin²t = 0.36.
- skill: A whole thing as a fraction
  text: 'Anything with no bottom has bottom 1: 5 = [[5|1]] and cos t = [[cos t|1]]. So 2 − [[1|3]] = [[6|3]] − [[1|3]] = [[5|3]].'
- skill: Dividing by a fraction
  text: 'Dividing by a fraction multiplies by its flip: 1 ÷ [[1|2]] = 1 · 2 = 2, because two halves fit in one whole.'
id: trigonometry/trigonometric-identities/refresh/adding-and-subtracting-fractions-with-a-common-denominator
```

```quarry-refresh
title: Factoring a difference of squares and a common factor
plain: 'Factoring is multiplication run backwards: it rewrites a sum or a difference as a product. Picture 7 friends who each buy a $9 lunch and a $3 drink. You can total the lunches and the drinks separately, 7 · 9 + 7 · 3, or notice that each person spent $12 and write 7 · 12. Writing 7 · 9 + 7 · 3 as 7(9 + 3) is **pulling out a common factor**. A second pattern turns up all through this unit: one square minus another square, such as 9² − 4² or 1 − cos²t. It always splits as (first − second)(first + second), and it is called a **difference of squares**. Products matter because only something multiplied can cancel from the top and bottom of a fraction.'
steps:
- 'Common factor with numbers: 7 · 9 + 7 · 3. Both pieces contain the factor 7, so write the 7 once in front and keep what is left of each piece inside parentheses: 7(9 + 3). Check: 7 · 12 = 84, and 63 + 21 = 84.'
- 'The same move with trigonometry: sin t cos t + sin t. Both pieces contain sin t. Taking sin t out of sin t cos t leaves cos t; taking sin t out of sin t leaves 1, not nothing, because sin t = sin t · 1. Result: sin t(cos t + 1).'
- 'Check by multiplying back: sin t · cos t + sin t · 1 = sin t cos t + sin t, which is where you started. Multiplying back is the check for every factoring.'
- 'Difference of squares with numbers: 9² − 4². The first square is 9², the second is 4², and a minus sign sits between them, so it splits as (9 − 4)(9 + 4) = 5 · 13 = 65. Check: 81 − 16 = 65.'
- 'Why the split works: multiply (a − b)(a + b) piece by piece: a · a + a · b − b · a − b · b = a² + ab − ab − b². The two middle pieces cancel, leaving a² − b².'
- 'The same pattern with trigonometry: 1 − cos²t. The number 1 is a square, since 1 = 1², and cos²t is the square of cos t. So a = 1 and b = cos t, and 1 − cos²t = (1 − cos t)(1 + cos t).'
- 'Check by multiplying back: 1 · 1 + 1 · cos t − cos t · 1 − cos t · cos t = 1 + cos t − cos t − cos²t = 1 − cos²t.'
- 'Two trigonometric squares work the same way: sin²t − cos²t = (sin t − cos t)(sin t + cos t), with a = sin t and b = cos t.'
why: 'Pulling out a common factor is the distributive rule read from right to left: 7(9 + 3) means seven 9s plus seven 3s. The difference of squares works because multiplying (a − b)(a + b) produces two cross pieces, +ab and −ab, that cancel each other, so only a² − b² is left; the multiplication grid shows those two middle cells canceling. Both patterns matter for identities because a fraction can cancel only a factor that multiplies its whole top and its whole bottom.'
tryit:
- q: Use the difference of squares to find 15² − 5² without squaring 15.
  a: "200. 15² − 5² = (15 − 5)(15 + 5) = 10·20 = 200. Check: 225 − 25 = 200."
  id: trigonometry/trigonometric-identities/refresh/factoring-a-difference-of-squares-and-a-common-factor/try/use-the-difference-of-squares-to
- q: 'Pull out a common factor: cos²t − sin t cos t.'
  a: cos t(cos t − sin t). Both pieces contain cos t, since cos²t = cos t·cos t. Multiplying back gives cos t·cos t − cos t·sin t = cos²t − sin t cos t.
  id: trigonometry/trigonometric-identities/refresh/factoring-a-difference-of-squares-and-a-common-factor/try/pull-out-a-common-factor-cos2t
- q: Factor 1 − sin²t.
  a: '(1 − sin t)(1 + sin t). It is 1² minus (sin t)², so a = 1 and b = sin t. Multiplying back: 1 + sin t − sin t − sin²t = 1 − sin²t.'
  id: trigonometry/trigonometric-identities/refresh/factoring-a-difference-of-squares-and-a-common-factor/try/factor-1-sin2t
visual:
  kind: area
  params:
    rows:
    - "1"
    - −cos t
    cols:
    - "1"
    - cos t
    cells:
    - - "1"
      - cos t
    - - −cos t
      - −cos²t
  caption: 'A multiplication grid for (1 − cos t)(1 + cos t): each cell is its row label times its column label. The two middle cells, cos t and −cos t, cancel, so the product leaves only 1 − cos²t.'
counter:
- wrong: "1 − cos²t = (1 − cos t)²."
  why: '(1 − cos t)² means (1 − cos t)(1 − cos t), and its middle pieces −cos t and −cos t add instead of canceling. With numbers: 10² − 7² = 51, but (10 − 7)² = 9.'
  right: "1 − cos²t = (1 − cos t)(1 + cos t): the two brackets have opposite signs."
- wrong: sin²t + cos²t = (sin t + cos t)(sin t − cos t).
  why: 'The pattern needs a minus sign between the squares; (sin t + cos t)(sin t − cos t) multiplies back to sin²t − cos²t. With numbers: 3² + 4² = 25, but (3 + 4)(3 − 4) = −7.'
  right: A sum of two squares does not split this way. Leave sin²t + cos²t as it is; a later lesson replaces it with 1.
- wrong: sin t cos t + sin t = sin t · cos t, losing the lone sin t.
  why: Multiplying back gives only sin t cos t; the + sin t has vanished. Taking sin t out of sin t leaves 1.
  right: sin t cos t + sin t = sin t(cos t + 1).
- wrong: '[[sin t + sin t cos t|sin t]] = 1 + sin t cos t, crossing out one sin t.'
  why: Only a factor of the whole top can cancel. At 60°, where sin t ≈ 0.866 and cos t = 0.5, the fraction is about 1.299 ÷ 0.866 = 1.5, but 1 + sin t cos t ≈ 1.433 (rounded).
  right: 'Factor first: [[sin t(1 + cos t)|sin t]] = 1 + cos t, which at 60° is 1.5.'
tips:
- Check every factoring by multiplying back; you must get exactly what you started with.
- Look for a minus sign between two squares. The number 1 counts as a square, since 1 = 1².
- 'Factoring sets up canceling: [[sin t(1 + cos t)|1 + cos t]] = sin t wherever 1 + cos t ≠ 0, because [[1 + cos t|1 + cos t]] = 1.'
remind:
- skill: Distributing
  text: 'a(b + c) = ab + ac: 7(9 + 3) = 63 + 21 = 84.'
- skill: Signs when multiplying
  text: 'A negative times a positive is negative: −cos t · cos t = −cos²t, the same way −3 · 3 = −9.'
id: trigonometry/trigonometric-identities/refresh/factoring-a-difference-of-squares-and-a-common-factor
```

```quarry-refresh
title: The coordinates of a point on the unit circle
plain: 'The **unit circle** is the circle of radius 1 centered at the origin, the point (0, 0) where the axes cross. Picture a Ferris wheel of radius 1 and a rider who starts at the far right, at (1, 0). The wheel turns counterclockwise, the opposite way to a clock''s hands, through an angle t. Wherever the rider stops, two numbers describe the seat: x, how far right of the center it is, and y, how far above the center it is, each negative when the seat is on the left or below. Those two numbers have names: x is cos t and y is sin t. So the point at angle t is (cos t, sin t), and because the seat is always exactly 1 from the center, x² + y² = 1.'
steps:
- Take t = 30°. The point on the unit circle at 30° is ([[√{3}|2]], [[1|2]]). Its x is cos 30° and its y is sin 30°, so cos 30° = [[√{3}|2]] and sin 30° = [[1|2]].
- 'Drop a line from the point straight down to the x-axis. It makes a right triangle: the bottom leg is x = [[√{3}|2]], the upright leg is y = [[1|2]], and the slanted side is the radius, 1.'
- 'The Pythagorean theorem says leg² + leg² = hypotenuse², so x² + y² should be 1² = 1. Square each coordinate: ([[√{3}|2]])² = [[3|4]], because √{3} · √{3} = 3 and 2 · 2 = 4; and ([[1|2]])² = [[1|4]].'
- 'Add: [[3|4]] + [[1|4]] = [[4|4]] = 1. The point passes this check, as every point on the unit circle must.'
- 'In another quadrant: at 135° the point is (−[[√{2}|2]], [[√{2}|2]]). The x is negative because the point is left of the center. Squaring removes the sign: (−[[√{2}|2]])² = [[2|4]] = [[1|2]], so x² + y² = [[1|2]] + [[1|2]] = 1 again.'
- 'Finding a missing coordinate: a point on the unit circle has x = [[3|5]] and lies above the x-axis. Put x into x² + y² = 1 to get [[9|25]] + y² = 1. Take [[9|25]] from both sides to get y² by itself: y² = [[25|25]] − [[9|25]] = [[16|25]].'
- 'Two numbers square to [[16|25]]: [[4|5]] and −[[4|5]]. The point is above the x-axis, so y is positive and y = [[4|5]]. For this angle, cos t = [[3|5]] and sin t = [[4|5]].'
- 'Plug back in to check: ([[3|5]])² + ([[4|5]])² = [[9|25]] + [[16|25]] = [[25|25]] = 1.'
why: 'The distance from the center to any point on the unit circle is the radius, 1. Drop a line from the point to the x-axis: the sideways leg, the up-or-down leg and the radius form a right triangle, so the Pythagorean theorem gives x² + y² = 1² = 1. When the point is left of the center or below it, x or y is negative, but a negative number squares to the same value as its positive partner, so the equation holds in all four quadrants. Since x is cos t and y is sin t, this one equation becomes the first Pythagorean identity.'
tryit:
- q: The point on the unit circle at 60° is ([[1|2]], [[√{3}|2]]). Give cos 60° and sin 60°, then check that x² + y² = 1.
  a: |-
    cos 60° = [[1|2]]
    sin 60° = [[√{3}|2]]
    [[1|4]] + [[3|4]] = 1, so the point is on the circle
  id: trigonometry/trigonometric-identities/refresh/the-coordinates-of-a-point-on-the-unit-circle/try/the-point-on-the-unit-circle
- q: Is the point (0.5, 0.5) on the unit circle?
  a: No. 0.5² + 0.5² = 0.25 + 0.25 = 0.5, not 1, so the point is closer to the center than the circle is.
  id: trigonometry/trigonometric-identities/refresh/the-coordinates-of-a-point-on-the-unit-circle/try/is-the-point-0-5-0-5-on
- q: A point on the unit circle has x = −[[5|13]] and lies above the x-axis. Find y.
  a: y = [[12|13]]. Squaring removes the minus sign, so y² = 1 − [[25|169]] = [[144|169]]. The numbers that square to [[144|169]] are [[12|13]] and −[[12|13]], and above the axis means y is positive.
  id: trigonometry/trigonometric-identities/refresh/the-coordinates-of-a-point-on-the-unit-circle/try/a-point-on-the-unit-circle
visual:
  kind: unit_circle
  params:
    deg: 30
    label: P
  caption: 'At 30° the point P sits [[√{3}|2]] right of the center and [[1|2]] above it: those legs are the cosine and the sine, and the radius 1 is the slanted side.'
counter:
- wrong: The point at angle t is (sin t, cos t).
  why: At 90° the point is straight up, (0, 1). Since cos 90° = 0 and sin 90° = 1, (cos 90°, sin 90°) = (0, 1) is right, while (sin 90°, cos 90°) = (1, 0) is the starting point on the far right.
  right: '(x, y) = (cos t, sin t): across first, then up.'
- wrong: Left of the center x is negative, so the equation becomes −x² + y² = 1.
  why: 'Squaring a negative number gives a positive one: (−[[√{2}|2]])² = [[1|2]]. The point is 1 from the center on either side.'
  right: x² + y² = 1 in every quadrant.
- wrong: From y² = [[16|25]], concluding that y = [[4|5]] every time.
  why: −[[4|5]] squares to [[16|25]] as well, so the square alone cannot tell above the x-axis from below it.
  right: y = [[4|5]] or y = −[[4|5]]; where the point sits, above or below the x-axis, picks one.
tips:
- 'Alphabet order helps: c comes before s, as x comes before y, so (x, y) = (cos t, sin t).'
- 'To test a point, square both coordinates and add: the result must be exactly 1.'
- 'At 0°, 90°, 180° and 270° there is no triangle, but the equation still holds: at 90° the point (0, 1) gives 0 + 1 = 1.'
remind:
- skill: The Pythagorean theorem
  text: 'In a right triangle, leg² + leg² = hypotenuse²: 3² + 4² = 9 + 16 = 25 = 5².'
- skill: Squaring a fraction
  text: 'Square the top and the bottom: ([[2|3]])² = [[4|9]], and (−[[2|3]])² = [[4|9]] as well.'
- skill: Getting a letter by itself
  text: 'Taking the same amount from both sides keeps an equation balanced: [[9|25]] + y² = 1 becomes y² = 1 − [[9|25]].'
id: trigonometry/trigonometric-identities/refresh/the-coordinates-of-a-point-on-the-unit-circle
```

## Vocabulary

```quarry-vocab
- term: identity
  plain: An equation whose two sides are equal at every angle where both sides make sense. You do not solve an identity for t; you use it to trade one expression for an equal one.
  like: 'A dollar bill and four quarters: they look different but are worth the same, every time.'
  example: 'sin²t + cos²t = 1 is an identity: it holds at every t. sin t = [[1|2]] is not: it is true at 30° but false at 0°, where sin 0° = 0.'
  visual:
    kind: note
    params:
      lines:
      - sin²t + cos²t = 1
      - 't = 0°: 0 + 1 = 1'
      - 't = 30°: [[1|4]] + [[3|4]] = 1'
      - 't = 135°: [[1|2]] + [[1|2]] = 1'
      - true at every angle t
    caption: Each line tries one angle and gets 1; trying angles illustrates an identity, while the unit circle is what shows it holds at every angle.
  id: trigonometry/trigonometric-identities/term/identity
- term: reciprocal identity
  plain: 'An identity writing one function as 1 divided by another: csc t = [[1|sin t]], sec t = [[1|cos t]], cot t = [[1|tan t]]. Each pair multiplies to 1.'
  like: 'Like miles per hour and hours per mile: the same trip, with the fraction turned over.'
  example: sin 30° = [[1|2]], so csc 30° = 2, the flip of [[1|2]]; and [[1|2]] · 2 = 1.
  visual:
    kind: triangle
    params:
      hi:
      - opp
      - hyp
      labels:
        opp: "3"
        adj: "4"
        hyp: "5"
    caption: sin θ = [[3|5]] reads opposite over hypotenuse; csc θ = [[5|3]] reads the same two sides the other way up.
  id: trigonometry/trigonometric-identities/term/reciprocal-identity
- term: quotient identity
  plain: 'An identity writing tangent and cotangent as one function divided by another: tan t = [[sin t|cos t]] and cot t = [[cos t|sin t]]. A quotient is the answer to a division.'
  like: 'Like a ramp''s steepness: how far it rises divided by how far it runs.'
  example: 'With x = 4, y = 3 and r = 5: sin θ = [[3|5]], cos θ = [[4|5]], and [[3|5]] ÷ [[4|5]] = [[3|4]], which is y over x, the value of tan θ.'
  visual:
    kind: point_r
    params:
      x: 4
      "y": 3
    caption: With x = 4, y = 3 and r = 5, sin θ = [[3|5]] and cos θ = [[4|5]]; dividing them cancels the 5s and leaves [[3|4]], which is y over x, the tangent.
  id: trigonometry/trigonometric-identities/term/quotient-identity
- term: Pythagorean identity
  plain: 'One of three identities built from x² + y² = 1 on the unit circle: sin²t + cos²t = 1, and the two forms you get by dividing it by cos²t or by sin²t.'
  like: 'A ladder of length 1: however you lean it, across squared plus up squared stays 1.'
  example: 'At 60°: sin²60° + cos²60° = [[3|4]] + [[1|4]] = 1, and 1 + tan²60° = 1 + 3 = 4 = sec²60°.'
  visual:
    kind: triangle
    params:
      hi:
      - opp
      - adj
      - hyp
      labels:
        opp: sin t
        adj: cos t
        hyp: "1"
    caption: 'The legs cos t and sin t with the radius 1 as the long side: the Pythagorean theorem gives cos²t + sin²t = 1.'
  id: trigonometry/trigonometric-identities/term/pythagorean-identity
- term: even function
  plain: 'A function that gives the same output at t and at −t, so its graph is a mirror image across the vertical axis. Cosine is even: cos(−t) = cos t.'
  like: 'Like a butterfly: the left wing is an exact mirror image of the right wing.'
  example: 'cos 60° = [[1|2]] and cos(−60°) = [[1|2]]: turning 60° downward instead of upward leaves the point the same distance to the right.'
  visual:
    kind: graph
    params:
      fn: cos
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - -6.3
      - 6.3
      yr:
      - -1.5
      - 1.5
      points:
      - - 1.0471975511965976
        - 0.5
        - t
      - - -1.0471975511965976
        - 0.5
        - −t
      hlines:
      - 0.5
    caption: 'The cosine graph is its own mirror image across the vertical axis: at the points marked t and −t it has the same height, [[1|2]].'
  id: trigonometry/trigonometric-identities/term/even-function
- term: odd function
  plain: 'A function whose output at −t is the negative of its output at t, so a half turn about the origin leaves its graph unchanged. Sine is odd: sin(−t) = −sin t.'
  like: 'Like a seesaw: when one seat rises 2 feet, the other seat drops 2 feet.'
  example: 'sin 30° = [[1|2]] and sin(−30°) = −[[1|2]]: the same size with the opposite sign.'
  visual:
    kind: graph
    params:
      fn: sin
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - -6.3
      - 6.3
      yr:
      - -1.5
      - 1.5
      points:
      - - 0.5235987755982988
        - 0.5
        - t
      - - -0.5235987755982988
        - -0.5
        - −t
      hlines:
      - 0.5
      - -0.5
    caption: 'At the point marked t the sine graph is [[1|2]] above the axis, and at −t it is [[1|2]] below: the same size with the opposite sign.'
  id: trigonometry/trigonometric-identities/term/odd-function
- term: conjugate
  plain: 'The same two pieces with the sign between them switched: the conjugate of 1 + sin t is 1 − sin t. Multiplying the pair gives a difference of squares, 1 − sin²t.'
  like: 'Two elevator rides from the same floor: up 3 floors and down 3 floors.'
  example: (10 + 3)(10 − 3) = 13 · 7 = 91 = 10² − 3², and in the same way (1 + sin t)(1 − sin t) = 1 − sin²t.
  visual:
    kind: area
    params:
      rows:
      - "1"
      - −sin t
      cols:
      - "1"
      - sin t
      cells:
      - - "1"
        - sin t
      - - −sin t
        - −sin²t
    caption: 'Multiplying 1 + sin t by its conjugate 1 − sin t: the middle cells sin t and −sin t cancel, leaving 1 − sin²t.'
  id: trigonometry/trigonometric-identities/term/conjugate
```
