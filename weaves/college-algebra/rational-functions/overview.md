---
id: b7bee8e4-97fb-5983-bfcf-fde13e23669e
slug: overview
title: Rational functions
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/rational-functions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - the-reciprocal-function-and-arrow-notation
  - the-domain-of-a-rational-function
  - vertical-asymptotes-and-holes
  - horizontal-and-slant-asymptotes
  - intercepts-of-a-rational-function
  - graphing-a-rational-function-from-its-features
  - writing-a-rational-function-from-its-graph
---

# Rational functions

## The story

A rational function is a fraction with one polynomial on top and another on the bottom. You start with the simplest one, 1 ÷ x, and learn the arrow notation that describes a graph racing up beside a line or flattening out far away. Then you read each feature straight from the formula: the inputs the bottom forbids, the vertical asymptote or hole each forbidden input creates, the horizontal or slant line the graph settles toward when it has one, and the intercepts. Last, you put the features together into a sketch, and then run the process backward to write a formula from a graph.

## In picture-book words

```quarry-eli5
text: |-
  Picture a road drawn on a map. A **rational function** is a fraction with one polynomial on top and another on the bottom, such as [[x − 1|x − 2]]. A polynomial is an expression built from powers of x, such as x − 1 or x² + 3. The graph of the fraction is the road. Before you draw the road you mark its landmarks, and every landmark can be read straight from the fraction.

  Some inputs turn the bottom into 0. Nothing can be divided by 0, so the road cannot exist there. Sometimes that spot is a wall: the road shoots up or down beside it and never touches it. That is a **vertical asymptote**. Sometimes it is one missing paving stone, and the road carries on at the same height on the other side. That is a **hole**. Far to the left and far to the right, the road often settles beside a straight line, flat (a **horizontal asymptote**) or tilted (a **slant asymptote**), and otherwise it follows a curve. The spots where the road meets the two main streets, the x-axis and the y-axis, are the intercepts.

  The unit starts with the simplest road, 1 ÷ x, and with arrow notation, a shorthand for sentences such as "the road climbs without end beside the wall." Then you learn to find each landmark from the formula: the forbidden inputs, the walls and holes, the line the road settles toward, and the crossings. Last, you put the landmarks together into a sketch, and then you run the process backward: you look at a road and write its fraction.
visual:
  kind: graph
  params:
    fn: recip
    a: 1
    b: 1
    h: 2
    k: 1
    xr:
    - -4
    - 8
    yr:
    - -5
    - 7
    marks:
    - asymptotes
    points:
    - - 1
      - 0
      - x-intercept
    - - 0
      - 0.5
      - y-intercept
  caption: The road for [[x − 1|x − 2]] never touches the vertical line x = 2, levels off beside the height y = 1 far to the left and far to the right, and crosses the axes at the two marked points.
```

## The plan

```quarry-plan
know:
- A **rational function** is a fraction with a polynomial on top and a polynomial on the bottom. Its **domain** is every real number except the inputs that make the bottom 0. Find those inputs on the original formula, before any canceling.
- Factor the top and the bottom, then cancel. A factor (x − a) that cancels with no copy of it left in the bottom leaves a **hole** at x = a. A factor (x − a) that stays in the bottom makes a **vertical asymptote**, the line x = a.
- 'For a top that is not the constant 0, compare the degree of the top with the degree of the bottom. Top degree < bottom degree: **horizontal asymptote** y = 0. Degrees equal: horizontal asymptote y = [[leading coefficient of the top|leading coefficient of the bottom]]. Top degree bigger by exactly 1: a **slant asymptote** and no horizontal asymptote. Top degree bigger by 2 or more: neither.'
- Intercepts. For the y-intercept, put 0 in for x. An x-intercept sits at each input where the top is 0 and the bottom is not 0.
- How to read arrow notation. The arrow → says "approaches". A raised + says from the right. A raised − says from the left. So x → 0^{+} reads "x approaches 0 from the right."
- 'The picture of the reciprocal function f(x) = [[1|x]]: two branches, a wall at x = 0, and the flat line y = 0 that both branches settle toward. Neither the input nor the output can ever be 0.'
rebuild:
- 'The four arrow sentences for [[1|x]]. Do not memorize them. Rebuild them from the trip of 1 mile: a tiny speed means a huge time, and a huge speed means a tiny time. For negative inputs the outputs are negative, so the left branch runs down beside the wall.'
- Why the degree comparison works. It is a tug of war between the highest powers of x. For large enough x the highest power on each side outgrows the rest, so comparing those powers tells which side wins, or that they tie. Putting x = 1000 into the top and the bottom in your head shows it for a typical example, but one input proves nothing.
- 'The height of a hole. Nothing to memorize: plug the hole''s x into the simplified formula, the one left after canceling.'
- The slant asymptote. Divide the top by the bottom and drop the remainder. It is one division, done fresh each time, so there is no formula to carry around.
- Why a zero of the top that also makes the bottom 0 is not an x-intercept. That input is not in the domain, so the graph has no point there at all.
- 'The sketching order. Ask where the graph could change from above the x-axis to below it: only at an x-intercept, a vertical asymptote or a hole. Split the x-axis at those places and send one test point into each interval.'
- 'Writing a formula from a graph. Rebuild it from the landmarks: each x-intercept puts a factor on top, each vertical asymptote puts a factor on the bottom, a hole puts the same factor on both, and one more point gives the number in front.'
sheet:
- 'Domain: solve bottom = 0 on the original formula and leave out every solution.'
- 'Hole or wall: factor and cancel. Canceled factor with no copy of it left in the bottom: a hole at that x, with its height from the simplified formula. Factor still in the bottom: vertical asymptote x = a.'
- 'Degree table, for a top that is not the constant 0. Top degree < bottom degree: y = 0. Degrees equal: y = [[leading coefficient of the top|leading coefficient of the bottom]]. Top bigger by 1: slant asymptote y = the quotient of top ÷ bottom with the remainder dropped. Top bigger by 2 or more: neither.'
- 'Intercepts: y-intercept (0, f(0)) when the bottom is not 0 at x = 0. x-intercepts (a, 0) where top = 0 and bottom ≠ 0.'
- 'Sketch checklist: dashed asymptotes, plotted intercepts, an open circle at each hole, one test point per interval, then smooth branches that never cross a vertical asymptote.'
- 'Formula from a graph, a first candidate: f(x) = a · [[(x − p)(x − q)(x − c)|(x − r)(x − s)(x − c)]], with crossings at p and q, vertical asymptotes at r and s, and a hole at c. One more point off the x-axis gives a. If the graph goes the same way on both sides of a vertical asymptote, square that bottom factor; where it touches the x-axis and turns back, square that top factor. Check the candidate against the whole graph.'
- 'Arrow notation for [[1|x]]: as x → 0^{+}, f(x) → ∞. As x → 0^{−}, f(x) → −∞. As x → ∞, f(x) → 0. As x → −∞, f(x) → 0.'
devices:
- 'Domain: "Broken buttons live on the bottom." Only the bottom of the fraction can forbid an input, and you look for the broken buttons before you cancel anything.'
- 'Hole or vertical asymptote: "Gone from the bottom: a hole. Stays: a wall." A factor (x − a) that cancels away from the bottom completely removes one paving stone. A factor (x − a) with any copy left in the bottom builds the wall.'
- 'Degree comparison: the tug of war. "Bottom wins: zero. Tie: divide the leaders. Top wins by one: slant."'
- 'Intercepts: "Each intercept zeros the other letter." For the y-intercept, x is 0. For an x-intercept, the output is 0, and a fraction is 0 only when its top is 0.'
- 'Arrow notation: the raised sign tells which side you come from. + means from the bigger numbers, on the right. − means from the smaller numbers, on the left.'
- 'The reciprocal function: the trip of 1 mile. "Crawl and it takes forever. Fly and it takes almost no time." Small input, huge output. Huge input, small output.'
```

## Refreshers

```quarry-refresh
title: Factoring and canceling common factors
plain: Factoring means rewriting a sum as a multiplication, the way 12 can be rewritten as 3 × 4. Canceling means removing a piece that multiplies both the top and the bottom of a fraction, the way [[6|8]] becomes [[3|4]] when you remove the shared 2. In this unit you factor the top and the bottom of a fraction that contains x, cancel what they share, and write down the input that the canceled piece would have made zero. That input stays forbidden even after the piece is gone.
steps:
- 'The problem: simplify [[x² + x − 6|x² − 4]]. In plain words: rewrite the top and the bottom as multiplications, then remove any piece they share.'
- 'Factor the top, x² + x − 6. Look for two numbers that multiply to −6 (the last number) and add to 1 (the number in front of x). Try 3 and −2: 3 × (−2) = −6 and 3 + (−2) = 1. So x² + x − 6 = (x + 3)(x − 2). This works because multiplying (x + 3)(x − 2) back out gives x² − 2x + 3x − 6 = x² + x − 6.'
- 'Factor the bottom, x² − 4. It is a square minus a square: x² − 2². That pattern always factors as (x − 2)(x + 2), because multiplying out gives x² + 2x − 2x − 4 and the two middle terms wipe each other out.'
- 'Before canceling, find every input that makes the original bottom zero. (x − 2)(x + 2) = 0 when x = 2 or x = −2. Plug them back: 2² − 4 = 0 and (−2)² − 4 = 0. These two inputs are forbidden for good, because the original fraction would divide by zero there.'
- Rewrite the fraction as [[(x + 3)(x − 2)|(x − 2)(x + 2)]]. The piece (x − 2) multiplies the whole top and the whole bottom, and [[x − 2|x − 2]] equals 1 for every allowed x. Cancel it.
- 'Result: [[x + 3|x + 2]], with x ≠ 2. Write the note x ≠ 2 because the simplified fraction no longer shows that 2 is forbidden. The other forbidden input, −2, is still visible in the new bottom.'
- 'Check with a number. Put x = 3 into the original: [[9 + 3 − 6|9 − 4]] = [[6|5]]. Put x = 3 into the result: [[3 + 3|3 + 2]] = [[6|5]]. They match.'
why: Canceling is dividing the top and the bottom by the same thing, which leaves the value of a fraction unchanged as long as that thing is not zero. A factor multiplies everything on its level, so dividing by it removes it cleanly. A term that is only added does not multiply everything, so it cannot be divided out. The canceled input stays excluded because the original formula asks you to divide by zero there, and no later rewriting changes what the original formula asks.
tryit:
- q: Simplify [[x² − 9|x² + 5x + 6]] and name the input the canceled factor excludes.
  a: |-
    Top: (x − 3)(x + 3).
    Bottom: (x + 2)(x + 3), since 2 × 3 = 6 and 2 + 3 = 5.
    Cancel (x + 3): [[x − 3|x + 2]], with x ≠ −3.
    The input −2 is also forbidden, and it still shows in the bottom.
  id: college-algebra/rational-functions/refresh/factoring-and-canceling-common-factors/try/simplify-x2-9-x2-5x
- q: Simplify [[x² − 5x + 4|x² − 16]] and name the input the canceled factor excludes.
  a: |-
    Top: (x − 1)(x − 4), since (−1) × (−4) = 4 and (−1) + (−4) = −5.
    Bottom: (x − 4)(x + 4).
    Cancel (x − 4): [[x − 1|x + 4]], with x ≠ 4.
  id: college-algebra/rational-functions/refresh/factoring-and-canceling-common-factors/try/simplify-x2-5x-4-x2
- q: Can anything be canceled in [[x + 2|x² − 9]]?
  a: No. The bottom factors as (x − 3)(x + 3), and the top, x + 2, is not one of those factors. The fraction is already in lowest terms.
  id: college-algebra/rational-functions/refresh/factoring-and-canceling-common-factors/try/can-anything-be-canceled-in-x
visual:
  kind: area
  params:
    rows:
    - x
    - "+3"
    cols:
    - x
    - −2
    cells:
    - - x²
      - −2x
    - - "+3x"
      - −6
  caption: The four parts add up to x² + x − 6, so the two side lengths, x + 3 and x − 2, are its factors.
counter:
- wrong: Crossing out the x's in [[x + 3|x + 2]] to get [[3|2]].
  why: 'The x on top is added to 3. It does not multiply the whole top. Test x = 1: [[1 + 3|1 + 2]] = [[4|3]], which is not [[3|2]].'
  right: 'Cancel only a factor: a piece that multiplies the entire top and the entire bottom, such as (x − 2) in [[(x + 3)(x − 2)|(x − 2)(x + 2)]].'
tips:
- Check any factoring by multiplying it back out. If you do not get the expression you started with, the factoring is wrong.
- After canceling, plug one allowed number into both versions. If the two outputs differ, something went wrong.
remind:
- skill: Signs when multiplying
  text: 'A positive times a negative is negative: 3 × (−2) = −6. Two negatives multiply to a positive: (−1) × (−4) = 4.'
id: college-algebra/rational-functions/refresh/factoring-and-canceling-common-factors
```

```quarry-refresh
title: Arrow notation near a point
plain: 'An arrow in math means ''moves toward''. Think of walking toward a wall: you get closer with every step, and you can say which side you are coming from. Writing x → 2 means x moves closer and closer to 2 without landing on it. A small raised plus, x → 2^{+}, means you come from the right, through numbers a little bigger than 2 such as 2.1 and 2.01. A small raised minus, x → 2^{−}, means you come from the left, through numbers such as 1.9 and 1.99. Writing f(x) → ∞ means the outputs keep growing past every number. The symbol ∞ is not a number. It is short for ''without end''.'
steps:
- 'The question: the picture shows f(x) = [[1|x − 2]]. What do the outputs do as x moves toward 2 from the right, and from the left? In plain words: slide along the curve toward the dashed line x = 2 and watch the height.'
- 'Start to the right of the dashed line, at the dot (2.5, 2). Slide left, toward the line. The next dot is (2.25, 4): the curve is higher. It keeps climbing the closer you get, because the bottom, x − 2, is a smaller and smaller positive number, and 1 divided by a tiny positive number is huge.'
- Confirm with numbers. f(2.1) = 1 ÷ 0.1 = 10. f(2.01) = 1 ÷ 0.01 = 100. f(2.001) = 1 ÷ 0.001 = 1000. The outputs grow without end.
- 'Write it: as x → 2^{+}, f(x) → ∞. Say it out loud: ''as x approaches 2 from the right, f of x goes to infinity''.'
- 'Now start to the left of the line, at the dot (1.5, −2), and slide right, toward the line. The next dot is (1.75, −4): the curve is lower. Here x − 2 is a tiny negative number, so the outputs are huge and negative: f(1.9) = 1 ÷ (−0.1) = −10 and f(1.99) = 1 ÷ (−0.01) = −100.'
- 'Write it: as x → 2^{−}, f(x) → −∞. Say it: ''as x approaches 2 from the left, f of x goes to negative infinity''.'
- 'Notice what you never did: plug in 2 itself. f(2) would be 1 ÷ 0, which has no answer. Arrow notation describes the trip toward 2, not the arrival.'
why: 'A formula cannot be evaluated where its bottom is zero, yet the graph near that input has a clear shape, and you need words for it. An equals sign cannot do the job, because there is no output at the input itself. Arrow notation fills the gap: it reports the trend of the outputs as the input closes in. The plus and minus marks are needed because the two sides can behave differently, as they do here, where one side climbs and the other dives.'
tryit:
- q: 'For g(x) = [[1|x − 5]], compute g(5.1) and g(5.01). Then finish the sentence: as x → 5^{+}, g(x) → ?'
  a: |-
    g(5.1) = 1 ÷ 0.1 = 10.
    g(5.01) = 1 ÷ 0.01 = 100.
    The outputs grow without end: as x → 5^{+}, g(x) → ∞.
  id: college-algebra/rational-functions/refresh/arrow-notation-near-a-point/try/for-g-x-1-x-5
- q: 'For the same g(x) = [[1|x − 5]], compute g(4.9) and g(4.99). Then finish the sentence: as x → 5^{−}, g(x) → ?'
  a: |-
    g(4.9) = 1 ÷ (−0.1) = −10.
    g(4.99) = 1 ÷ (−0.01) = −100.
    The outputs drop without end: as x → 5^{−}, g(x) → −∞.
  id: college-algebra/rational-functions/refresh/arrow-notation-near-a-point/try/for-the-same-g-x-1-x
- q: 'Write in arrow notation: ''as x approaches −3 from the left, f(x) goes to negative infinity''.'
  a: |-
    As x → −3^{−}, f(x) → −∞.
    The small raised minus after −3 means 'from the left'. It is a direction, not a second negative sign on the number.
  id: college-algebra/rational-functions/refresh/arrow-notation-near-a-point/try/write-in-arrow-notation-as-x
visual:
  kind: graph
  params:
    fn: recip
    h: 2
    xr:
    - -2
    - 6
    yr:
    - -6
    - 6
    marks:
    - asymptotes
    points:
    - - 2.5
      - 2
      - (2.5, 2)
    - - 2.25
      - 4
      - (2.25, 4)
    - - 1.5
      - -2
      - (1.5, −2)
    - - 1.75
      - -4
      - (1.75, −4)
  caption: Sliding toward the dashed line x = 2 from the right, the dots climb; sliding toward it from the left, they drop.
counter:
- wrong: Reading x → 2^{−} as 'x approaches negative 2'.
  why: The small raised minus is a direction, not a sign on the number. Negative 2 would be written x → −2, with the minus in front and at full size.
  right: x → 2^{−} means x approaches positive 2 from the left side, through 1.9, 1.99, 1.999.
tips:
- Plus means from the right, where the bigger numbers live. Minus means from the left, where the smaller numbers live.
- When you are unsure which way the outputs go, plug in a number very close to the wall, such as 2.01, and look at the sign and the size of the output.
remind:
- skill: Dividing by a small number
  text: 'Dividing a positive number by a number between 0 and 1 makes the result bigger: 1 ÷ 0.1 = 10, because ten pieces of size 0.1 fit into 1.'
id: college-algebra/rational-functions/refresh/arrow-notation-near-a-point
```

```quarry-refresh
title: Polynomial division
plain: 'Polynomial division is long division with letters. With numbers, 17 ÷ 5 is 3 with 2 left over, because 5 fits into 17 three whole times and 2 remains. With polynomials you ask the same question: how many times does the bottom fit into the top, and what is left over? The answer to ''how many times'' is called the quotient, and the leftover is called the remainder. You work one term at a time, always matching the leading term, which is the term with the highest power of x. In this unit the quotient is the part you keep: it gives the tilted line a graph follows far out, called a slant asymptote.'
steps:
- 'The problem: divide x² + 3x + 5 by x + 1. In plain words: find what to multiply x + 1 by to get as close to x² + 3x + 5 as possible, and what is left over.'
- 'Match the leading terms. Ask: x times what gives x²? The answer is x, because x · x = x². Write x as the first piece of the quotient.'
- 'Multiply that piece by the whole divisor: x · (x + 1) = x² + x. Subtract it from the top: (x² + 3x + 5) − (x² + x) = 2x + 5. The x² is gone, which was the goal of this round.'
- 'Repeat with what is left, 2x + 5. Ask: x times what gives 2x? The answer is 2. Write + 2 in the quotient, which is now x + 2.'
- 'Multiply and subtract again: 2 · (x + 1) = 2x + 2, and (2x + 5) − (2x + 2) = 3.'
- Stop. What is left, 3, has no x, so x + 1 cannot fit into it any more. The quotient is x + 2 and the remainder is 3.
- 'Write the result: [[x² + 3x + 5|x + 1]] = x + 2 + [[3|x + 1]]. The remainder sits over the divisor, the same way 17 ÷ 5 = 3 + [[2|5]].'
- 'Check by multiplying back: (x + 1)(x + 2) + 3 = x² + 2x + x + 2 + 3 = x² + 3x + 5. That is the top you started with. A number check agrees: at x = 2 the original is [[4 + 6 + 5|3]] = 5, and the result is 2 + 2 + [[3|3]] = 5.'
why: Division undoes multiplication. Saying 17 ÷ 5 is 3 remainder 2 is the same as saying 17 = 5 × 3 + 2. Saying the quotient is x + 2 and the remainder is 3 is the same as saying x² + 3x + 5 = (x + 1)(x + 2) + 3. Each round removes the highest power that is left, so the leftover drops in degree until the divisor no longer fits. Far out on a graph the leftover fraction [[3|x + 1]] is close to zero, which is why only the quotient matters for a slant asymptote.
tryit:
- q: Divide (x² + 5x + 9) ÷ (x + 2). Give the quotient and the remainder.
  a: |-
    x² ÷ x = x. Then x(x + 2) = x² + 2x, and subtracting leaves 3x + 9.
    3x ÷ x = 3. Then 3(x + 2) = 3x + 6, and subtracting leaves 3.
    Quotient: x + 3. Remainder: 3.
    Check: (x + 2)(x + 3) + 3 = x² + 5x + 6 + 3 = x² + 5x + 9.
  id: college-algebra/rational-functions/refresh/polynomial-division/try/divide-x2-5x-9
- q: Divide (2x² − 3x + 4) ÷ (x − 1). Give the quotient and the remainder.
  a: "2x² ÷ x = 2x. Then 2x(x − 1) = 2x² − 2x, and subtracting leaves −3x − (−2x) = −x, so −x + 4.\n−x ÷ x = −1. Then −1(x − 1) = −x + 1, and subtracting leaves 4 − 1 = 3.\nQuotient: 2x − 1. Remainder: 3.\nCheck: (x − 1)(2x − 1) + 3 = 2x² − 3x + 1 + 3 = 2x² − 3x + 4."
  id: college-algebra/rational-functions/refresh/polynomial-division/try/divide-2x2-3x-4
- q: 'Divide (x² − 4) ÷ (x + 3). Hint: the top has no x term, so write it as x² + 0x − 4 first.'
  a: |-
    x² ÷ x = x. Then x(x + 3) = x² + 3x, and subtracting leaves −3x − 4.
    −3x ÷ x = −3. Then −3(x + 3) = −3x − 9, and subtracting leaves −4 − (−9) = 5.
    Quotient: x − 3. Remainder: 5.
    Check: (x + 3)(x − 3) + 5 = x² − 9 + 5 = x² − 4.
  id: college-algebra/rational-functions/refresh/polynomial-division/try/divide-x2-4-x
visual:
  kind: area
  params:
    rows:
    - x
    - "+1"
    cols:
    - x
    - "+2"
    cells:
    - - x²
      - "+2x"
    - - +x
      - "+2"
  caption: A rectangle with sides x + 1 and x + 2 holds x² + 3x + 2; the top, x² + 3x + 5, has 3 more than that, which is the remainder.
counter:
- wrong: 'Subtracting only the first term: writing (2x + 5) − (2x + 2) as 2x + 5 − 2x + 2 = 7.'
  why: The minus sign applies to every term of the piece being subtracted, not only the first one.
  right: (2x + 5) − (2x + 2) = 2x + 5 − 2x − 2 = 3. Keep the piece in parentheses and change every sign inside.
tips:
- 'Every division can be checked: divisor × quotient + remainder must give back the top.'
- If a power of x is missing from the top, write it in with a 0 in front, such as x² + 0x − 4, so the columns stay lined up.
remind:
- skill: Subtracting a negative
  text: 'Subtracting a negative is adding: −4 − (−9) = −4 + 9 = 5.'
id: college-algebra/rational-functions/refresh/polynomial-division
```

## Vocabulary

```quarry-vocab
- term: rational function
  plain: 'A function written as a fraction: one polynomial on top, another polynomial on the bottom. It is defined everywhere except where the bottom equals zero.'
  like: A machine that divides one calculation by another, and jams whenever the second one comes out zero.
  example: f(x) = [[x + 1|x − 2]]. Put in 5 and get [[6|3]] = 2. Put in 2 and the bottom is 0, so there is no output.
  visual:
    kind: machine
    params:
      input: x = 5
      rule: (x + 1) ÷ (x − 2)
      output: "2"
    caption: The input 5 goes in, the rule divides 6 by 3, and 2 comes out; the input 2 would make the rule divide by 0.
  id: college-algebra/rational-functions/term/rational-function
- term: vertical asymptote
  plain: A vertical line x = a that the graph shoots up or down beside and never touches. It sits at an input where the bottom is zero after canceling. Say it AS-im-toht.
  like: A wall the graph climbs beside but can never pass through.
  example: 'f(x) = [[1|x − 2]] has the vertical asymptote x = 2: f(2.01) = 100 and f(1.99) = −100.'
  visual:
    kind: graph
    params:
      fn: recip
      h: 2
      xr:
      - -2
      - 6
      yr:
      - -6
      - 6
      marks:
      - asymptotes
    caption: The curve runs up one side of the dashed vertical line x = 2 and down the other, and never touches it.
  id: college-algebra/rational-functions/term/vertical-asymptote
- term: horizontal asymptote
  plain: A horizontal line y = b that the graph settles toward as x goes far right or far left. It describes the far ends only. The graph may cross it in the middle.
  like: 'Cruising altitude: the longer the flight, the closer the plane holds to it.'
  example: 'f(x) = [[2x + 1|x]] has the horizontal asymptote y = 2: f(100) = 2.01 and f(1000) = 2.001.'
  visual:
    kind: graph
    params:
      fn: recip
      k: 2
      xr:
      - -6
      - 6
      yr:
      - -3
      - 7
      marks:
      - asymptotes
    caption: Far to the right and far to the left, the curve flattens onto the dashed horizontal line y = 2.
  id: college-algebra/rational-functions/term/horizontal-asymptote
- term: slant asymptote
  plain: A tilted line y = mx + b that the graph follows far out. It appears when the top's degree is exactly one more than the bottom's. Dividing gives its equation.
  like: A ramp that the graph leans against at both far ends.
  example: 'f(x) = [[x² + 1|x]] = x + [[1|x]] has the slant asymptote y = x: f(10) = 10.1, a hair above the line''s 10.'
  visual:
    kind: graph
    params:
      fn: line
      m: 1
      c: 0
      xr:
      - -6
      - 6
      yr:
      - -6
      - 6
      points:
      - - 0.5
        - 2.5
        - (0.5, 2.5)
      - - 1
        - 2
        - (1, 2)
      - - 2
        - 2.5
        - (2, 2.5)
      - - 5
        - 5.2
        - (5, 5.2)
      - - -0.5
        - -2.5
        - (−0.5, −2.5)
      - - -1
        - -2
        - (−1, −2)
      - - -2
        - -2.5
        - (−2, −2.5)
      - - -5
        - -5.2
        - (−5, −5.2)
    caption: 'The line is y = x and the dots are points of f(x) = (x² + 1) ÷ x: far from 0 the dots sit almost on the line.'
  id: college-algebra/rational-functions/term/slant-asymptote
- term: removable discontinuity
  plain: 'A single missing point in a graph, also called a hole. It appears when a factor (x − a) cancels from top and bottom with no copy of it left in the bottom: the curve looks unbroken, but that one input has no output.'
  like: 'One missing plank in a bridge: the path continues on both sides of the gap.'
  example: f(x) = [[x² − 4|x − 2]] = [[(x − 2)(x + 2)|x − 2]] acts like x + 2, with a hole at (2, 4).
  visual:
    kind: number_line
    params:
      pieces:
      - - null
        - 2
        - false
        - false
      - - 2
        - null
        - false
        - false
      marks:
      - - 2
        - hole
    caption: 'Every input is allowed except 2: the open dot is the one input that has no output.'
  id: college-algebra/rational-functions/term/removable-discontinuity
- term: arrow notation
  plain: Shorthand for a trend. x → 2 means x moves toward 2. A raised plus or minus means from the right or the left. f(x) → ∞ means outputs grow without end.
  like: A road sign that says which town you are heading toward, not where you are standing.
  example: 'As x → 2^{+}, f(x) → ∞. Out loud: as x approaches 2 from the right, f of x goes to infinity.'
  visual:
    kind: note
    params:
      lines:
      - 'x → 2^{+}: x nears 2 from the right'
      - 'x → 2^{−}: x nears 2 from the left'
      - 'x → ∞: x grows without end'
      - 'f(x) → ∞: outputs grow without end'
      - 'f(x) → 3: outputs close in on 3'
    caption: Each line pairs a piece of arrow notation with the words to say for it.
  id: college-algebra/rational-functions/term/arrow-notation
```
