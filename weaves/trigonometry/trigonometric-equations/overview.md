---
id: fa1a333f-317a-5500-97ca-71e60daa947d
slug: overview
title: Trigonometric equations
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/trigonometric-equations
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - what-it-means-to-solve-a-trigonometric-equation
  - solving-sin-t-c-cos-t-c-and-tan-t-c-on-one-turn
  - writing-every-solution-with-the-period
  - equations-with-a-multiple-of-the-angle
  - equations-that-factor-like-a-quadratic
  - rewriting-with-an-identity-first
  - equations-a-calculator-finishes
  - checking-for-extra-solutions-after-squaring
---

# Trigonometric equations

## The story

An identity, such as sin² t + cos² t = 1, is true for every angle; a trigonometric equation such as sin t = [[1|2]] is true only for some angles, and solving it means finding every one of them. Because sine and cosine repeat every full turn, a basic equation like that one usually has two answers on one turn, and each solution on one turn comes back once every full turn, forward and backward, so there are infinitely many in all; the general solution writes them in one line. The unit builds one method from the unit circle: find the reference angle, keep the quadrants where the function has the right sign, then add the period any whole number of times. It then stretches that method to equations with a multiple of the angle, equations that factor like a quadratic, equations that need an identity first, values that only a calculator can finish, and equations where squaring both sides lets in an extraneous solution that a check must throw out.

## In picture-book words

```quarry-eli5
text: |-
  Picture a Ferris wheel with spokes 1 unit long. Your seat starts level with the hub, the wheel's center, on the right, and the wheel turns counterclockwise through an angle t. Your height above the hub is then sin t, and your distance to its right is cos t. Below the hub or to its left, the number is negative. A fact true at every angle is an **identity**, like sin² t + cos² t = 1 (sin² t is sin t times itself), which says your seat always stays 1 unit from the hub. A **trigonometric equation** such as sin t = [[1|2]] is true only at some angles. It asks: when is my seat [[1|2]] above the hub?

  On each ride, one full turn of 2π, you pass that height twice: once climbing on the right, once sinking on the left. Three moves find both. The size of [[1|2]], its sign ignored, points to a small angle in the first quarter of the wheel, the **reference angle** [[π|6]], since sin [[π|6]] = [[1|2]]. The sign, plus, picks two quarters, called quadrants: the upper two, I and II. Placing [[π|6]] in each gives t = [[π|6]] and t = π − [[π|6]] = [[5π|6]], which stops [[π|6]] short of a half turn. Every ride repeats both moments, so the **general solution** adds any number of full turns, forward or backward: t = [[π|6]] + 2kπ or t = [[5π|6]] + 2kπ, for any integer k (a whole number such as −1, 0 or 2). Tangent repeats sooner, every half turn, π.

  Harder equations are the same ride with a twist. In sin 2t = [[1|2]] the wheel spins twice as fast, so you find every value of 2t over two turns, then divide each by 2. In 2 sin² t − 7 sin t − 4 = 0 you find the height first and the angles second, crossing out any height above 1 or below −1, where no seat rides. When sin t and cos t are mixed, an identity first rewrites the equation in one of them. A calculator, like the ride's operator, names one moment only; the wheel shows you the other. Squaring both sides forgets signs, since 3² and (−3)² are both 9, so each answer is only a **candidate**: one that fails the original equation is an **extraneous solution**, and you throw it out.
visual:
  kind: unit_circle
  params:
    deg: 30
    label: seat
  caption: 'Notice the vertical leg, y = sin θ: at 30°, which is [[π|6]], your seat sits [[1|2]] above the hub, and it reaches that height once more, sinking on the left, at 150°, which is [[5π|6]].'
```

## The plan

```quarry-plan
know:
- 'The point at angle t on the unit circle is (cos t, sin t): cos t is your sideways position x, sin t is your height y, and tan t = [[sin t|cos t]] wherever cos t ≠ 0.'
- Sine and cosine never go above 1 or below −1, so sin t = c and cos t = c have no solution when c > 1 or c < −1. Tangent can equal any number.
- 'Signs by quadrant, for sine, cosine and tangent: all three are positive in quadrant I, only sine in II, only tangent in III, only cosine in IV.'
- 'The two moves on one turn, for a c that is not an axis value: the size of c, its sign ignored, gives the reference angle α; the sign of c gives the two quadrants where the function has that sign.'
- 'The periods: sine and cosine repeat every full turn, 2π; tangent repeats every half turn, π. So the general solution of sin t = c or cos t = c adds 2kπ to each answer on one turn, and the general solution of tan t = c adds kπ to the answer in [0, π), where k is any integer.'
- The identity sin² t + cos² t = 1 holds at every angle. Here sin² t means (sin t)², the sine squared, not the sine of t².
- Squaring both sides can add extraneous solutions, so put every candidate back into the original equation. Dividing both sides by cos t can lose solutions, so check [[π|2]] and [[3π|2]] in the original before you divide.
- A calculator's inverse key (arcsin, arccos or arctan), used in radian mode, gives one angle only; the second angle on the turn comes from the unit circle.
rebuild:
- 'What solving means: a solution is an angle that makes the trigonometric equation true. An identity such as sin² t + cos² t = 1 is true at every angle; sin t = [[1|2]] is true only at some, and solving means finding every one of them.'
- 'Why one turn usually gives two answers: draw a level line at height c across the wheel. For −1 < c < 1 it crosses the rim twice, once where you climb on the right and once where you sink on the left; at c = 1 or c = −1 it touches only the top or the bottom. For cos t = c draw a vertical line instead, and for tan t = c a straight line through the hub with slope c, which meets the rim at two opposite points.'
- 'Where the reference angle α lands, rebuilt from a quick sketch of the wheel rather than memorized: α in I; π − α in II, stopping α short of the half turn; π + α in III, going α past the half turn; 2π − α in IV, stopping α short of the full turn.'
- 'Answers on the axes: put the seat at the right (0), the top ([[π|2]]), the left (π) and the bottom ([[3π|2]]), and read off the height sin t and the sideways distance cos t at each. Tangent is 0 wherever the height is 0.'
- 'The general solution of sin t = c, cos t = c or tan t = c: list every answer on one turn and add 2kπ to each for sine and cosine. For tangent, take the one answer in [0, π) and add kπ. Rebuild it from the wheel coming back after every ride. With a multiple such as 2t inside, the turns are added to the inside angle and divided along with it: 2t = a + 2kπ gives t = [[a|2]] + kπ.'
- 'A multiple of the angle: in sin 2t = c, the inside angle u = 2t makes two turns while t makes one, so find every u with 0 <= u < 4π, then divide each by 2. For nt, use n turns, 0 <= u < 2nπ, and divide by n. Rebuild it with a wheel spinning n times as fast.'
- 'A quadratic in sin t: cover sin t with u, factor, cross out any u above 1 or below −1, then solve sin t = u for each u left. In 2 sin² t − 7 sin t − 4 = 0, (2u + 1)(u − 4) = 0 gives u = −[[1|2]] or u = 4; the 4 is crossed out, and sin t = −[[1|2]] gives t = [[7π|6]] or t = [[11π|6]]. Cosine works the same way; for tangent, keep every u.'
- 'Identity first: when cos² t meets a lonely sin t, swap cos² t for 1 − sin² t (replace the squared function, keep the lonely one). When a·sin t = b·cos t with a ≠ 0, check [[π|2]] and [[3π|2]] in the original, then divide by cos t and by a to reach tan t = [[b|a]].'
- 'The calculator''s second answer, rebuilt from mirror points on the wheel rather than memorized: mirror points left and right share a height, so for sine it is π − α; mirror points above and below share a sideways distance, so for cosine it is 2π − α; opposite points share a slope, so for tangent it is α + π. Add 2π to a negative answer, and round only at the end, to four decimal places, writing ≈.'
- 'Why squaring lets in extra answers: a² = b² holds when a = b and also when a = −b, since 3² and (−3)² are both 9. Squaring sin t + cos t = 1 gives four candidates on one turn, 0, [[π|2]], π and [[3π|2]]; only 0 and [[π|2]] make the original true.'
sheet:
- 'Reference angles for sine: [[1|2]] gives [[π|6]], [[√{2}|2]] gives [[π|4]], [[√{3}|2]] gives [[π|3]].'
- 'Reference angles for cosine: [[1|2]] gives [[π|3]], [[√{2}|2]] gives [[π|4]], [[√{3}|2]] gives [[π|6]].'
- 'Reference angles for tangent: [[√{3}|3]] gives [[π|6]], 1 gives [[π|4]], √{3} gives [[π|3]].'
- 'Placing the reference angle α on one turn: α in I, π − α in II, π + α in III, 2π − α in IV.'
- 'Answers on the axes, on one turn: sin t = 0 at 0 and π; sin t = 1 at [[π|2]]; sin t = −1 at [[3π|2]]; cos t = 0 at [[π|2]] and [[3π|2]]; cos t = 1 at 0; cos t = −1 at π; tan t = 0 at 0 and π.'
- 'General solution of sin t = c, cos t = c or tan t = c, k any integer: t = a + 2kπ for each answer a on one turn for sine or cosine; t = a + kπ for tangent, with a the answer in [0, π). With nt inside, write nt = a + 2kπ (a + kπ for tangent) first, then divide every term by n.'
- 'Multiple angle, for sin(nt) = c, cos(nt) = c or tan(nt) = c: find every u = nt with 0 <= u < 2nπ, then divide each by n.'
- 'Calculator, in radian mode: α = arcsin c, arccos c or arctan c. Second answer: π − α for sine, 2π − α for cosine, α + π for tangent. Add 2π to a negative answer. Round at the end, to four decimal places, and write ≈.'
- 'Identity swaps, from sin² t + cos² t = 1: cos² t = 1 − sin² t and sin² t = 1 − cos² t. From tan t = [[sin t|cos t]]: a·sin t = b·cos t, with a ≠ 0, becomes tan t = [[b|a]] once [[π|2]] and [[3π|2]] are checked.'
- 'Checks: for sine and cosine, cross out any value above 1 or below −1. After squaring, put every candidate back into the original equation.'
devices:
- 'Which is x and which is y: alphabetical order. In (cos t, sin t), c comes before s the way x comes before y, so cos t is x and sin t is y.'
- 'Between −1 and 1: no seat rides above the top of the wheel. The spoke is 1 unit long, so your height and your sideways distance never pass 1 in either direction.'
- 'Signs by quadrant: All Students Take Calculus. Counterclockwise from quadrant I: All three positive in I, Sine in II, Tangent in III, Cosine in IV.'
- 'The two moves: size picks the angle, sign picks the quadrants.'
- 'Tangent''s half turn: one stick through the hub. Tangent is [[sin t|cos t]], rise over run, the slope of your spoke, and a straight stick through the hub has one slope at both ends, half a turn apart. Sine and cosine need the whole ride, 2π.'
- 'sin² t + cos² t = 1: Pythagoras on the wheel. The sideways leg cos t and the height sin t form a right triangle whose long side is the spoke, 1, so cos² t + sin² t = 1². The little 2 squares what the sine gives back, not the angle.'
- 'Gained and lost solutions: squaring adds, dividing drops. Check after you square; look before you divide.'
- 'The calculator: the ride operator names one moment; the wheel shows you the other.'
```

## Refreshers

```quarry-refresh
title: Reading the special angles off the unit circle
plain: 'The unit circle is a circle of radius 1 centered at the origin. Turn a ray counterclockwise from the positive x-axis by an angle t, and it meets the circle at one point. That point''s x coordinate is cos t and its y coordinate is sin t. Picture a Ferris wheel of radius 1: cosine says how far your seat is right or left of the center, and sine says how high or low it is. Five angles on the first quarter turn have exact values worth knowing: 0, [[π|6]], [[π|4]], [[π|3]] and [[π|2]]. Every other special angle is one of these mirrored into another quarter of the circle, so it has the same numbers, and only the signs change.'
steps:
- 'Say what is asked: find cos [[4π|3]], sin [[4π|3]] and tan [[4π|3]], that is, the x coordinate, the y coordinate and their ratio for the point at angle [[4π|3]].'
- 'Locate the angle: [[4π|3]] = [[4|3]] × 180° = 240°, which is past 180° but short of 270°. So the ray points into quadrant III, the lower left quarter of the picture, because it has turned more than a half turn but less than three quarters of a turn.'
- 'Find the reference angle, the gap between the ray and the nearest part of the x-axis. In quadrant III that part is the negative x-axis, at π, so subtract: [[4π|3]] − π = [[4π|3]] − [[3π|3]] = [[π|3]]. For the same reason the gap is t itself in quadrant I, π − t in quadrant II and 2π − t in quadrant IV.'
- 'Read the quadrant I point for [[π|3]]: ([[1|2]], [[√{3}|2]]). The right triangle between the point at [[4π|3]] and the x-axis is a mirror image of the one at [[π|3]], so its legs have the same lengths.'
- 'Attach the signs of quadrant III: left of the center makes x negative, and below the center makes y negative. So cos [[4π|3]] = −[[1|2]] and sin [[4π|3]] = −[[√{3}|2]].'
- 'Divide for tangent, because tan t = [[sin t|cos t]]: tan [[4π|3]] = (−[[√{3}|2]]) ÷ (−[[1|2]]) = (−[[√{3}|2]]) × (−[[2|1]]) = √{3}. The two negatives make a positive, which is why tangent is positive in quadrant III.'
- 'Check that the point really is on the circle, where x² + y² = 1: (−[[1|2]])² + (−[[√{3}|2]])² = [[1|4]] + [[3|4]] = 1.'
why: 'Why do the mirrored angles reuse the same numbers? Mirroring the quadrant I point across the y-axis, the x-axis or both keeps its distance from each axis, so the sizes of x and y stay the same and only their directions flip. Left of the y-axis, x is negative; below the x-axis, y is negative. So five pairs of values, plus a sign read from the quadrant, cover all sixteen special angles. Tangent''s sign follows from dividing: matching signs give a positive, opposite signs a negative.'
tryit:
- q: Find cos [[5π|6]] and sin [[5π|6]].
  a: |-
    cos [[5π|6]] = −[[√{3}|2]]
    sin [[5π|6]] = [[1|2]]
    Quadrant II (left and up), reference angle π − [[5π|6]] = [[π|6]].
  id: trigonometry/trigonometric-equations/refresh/reading-the-special-angles-off-the-unit-circle/try/find-cos-5-6-and-sin-5-6
- q: Find cos [[7π|4]], sin [[7π|4]] and tan [[7π|4]].
  a: |-
    cos [[7π|4]] = [[√{2}|2]]
    sin [[7π|4]] = −[[√{2}|2]]
    tan [[7π|4]] = −1
    Quadrant IV (right and down), reference angle 2π − [[7π|4]] = [[π|4]].
  id: trigonometry/trigonometric-equations/refresh/reading-the-special-angles-off-the-unit-circle/try/find-cos-7-4-sin-7-4-and
visual:
  kind: explorer
  name: unit-circle
  params:
    deg: 240
  caption: 'Start at 240°, which is [[4π|3]], then pick 60°, which is [[π|3]]: the same two numbers appear, and at 240° both are negative.'
counter:
- wrong: cos [[4π|3]] = [[1|2]], copied straight from cos [[π|3]].
  why: The reference angle gives only the size of the coordinate, not its sign. The point at [[4π|3]] is left of the center, so its x coordinate is negative.
  right: 'cos [[4π|3]] = −[[1|2]]: the size comes from [[π|3]], the sign from quadrant III.'
- wrong: The reference angle of [[4π|3]] is π − [[4π|3]] = −[[π|3]].
  why: π − t is the rule for quadrant II only. A reference angle is a gap, so it is never negative.
  right: 'In quadrant III use t − π: [[4π|3]] − π = [[π|3]].'
tips:
- 'Memory device for the sines of 0, [[π|6]], [[π|4]], [[π|3]] and [[π|2]]: write [[√{0}|2]], [[√{1}|2]], [[√{2}|2]], [[√{3}|2]], [[√{4}|2]]. That is 0, [[1|2]], [[√{2}|2]], [[√{3}|2]], 1. The cosines are the same list read backwards.'
- 'Memory device for signs: **All Students Take Calculus**, read from quadrant I counterclockwise. All three are positive in quadrant I, only Sine in II, only Tangent in III, only Cosine in IV.'
- 'The quarter turns land on the axes: 0 at (1, 0), [[π|2]] at (0, 1), π at (−1, 0) and [[3π|2]] at (0, −1).'
- 'To check any pair, square both and add: the total must be 1, because every point on the unit circle is 1 away from the center.'
remind:
- skill: Turning radians into degrees
  text: 'π radians is 180°, so replace π by 180°: [[π|3]] becomes [[180°|3]] = 60°.'
- skill: Dividing by a fraction
  text: 'Multiply by its flip: [[1|2]] ÷ [[1|4]] = [[1|2]] × [[4|1]] = 2.'
- skill: Signs in a product
  text: 'Two negatives multiply to a positive: (−2) × (−3) = 6.'
id: trigonometry/trigonometric-equations/refresh/reading-the-special-angles-off-the-unit-circle
```

```quarry-refresh
title: Solving a quadratic by factoring
plain: 'A quadratic equation has its unknown squared, as in 2x² + x − 1 = 0. Factoring rewrites the left side as two factors multiplied together, the way 12 can be written as 3 × 4. Then one fact finishes the job: if a product is 0, one of its factors must be 0. Think of a receipt, where the total is the number of items times the price. If the total is $0, either you bought nothing or the item was free. So each factor gets its own small equation. This works only when one side is 0, so the first move is always to bring every term to one side.'
steps:
- 'Say what is asked: find every x that makes 2x² + x equal to 1.'
- 'Bring every term to one side: subtract 1 from both sides to get 2x² + x − 1 = 0. This puts a 0 on the right, which the zero-product rule needs.'
- 'Name the numbers in the pattern ax² + bx + c = 0: here a = 2, b = 1 and c = −1. Multiply a · c = 2 · (−1) = −2, because the middle term will be split using this product.'
- 'Find two numbers that multiply to −2 and add to b = 1: 2 and −1 work, since 2 · (−1) = −2 and 2 + (−1) = 1.'
- 'Split the middle term with them: 2x² + 2x − x − 1 = 0. Nothing has changed, because 2x − x = x.'
- 'Group in pairs and pull out what each pair shares: 2x(x + 1) − 1(x + 1) = 0. Both groups now contain (x + 1), so pull that out as well: (2x − 1)(x + 1) = 0.'
- 'Check the factoring by multiplying back, as the picture does: (2x − 1)(x + 1) = 2x² + 2x − x − 1 = 2x² + x − 1. It matches, so no sign was lost.'
- 'Use the zero-product rule: the product is 0, so 2x − 1 = 0 or x + 1 = 0. Each small equation finds the x that makes one factor 0, and that makes the whole product 0.'
- 'Solve each one: 2x − 1 = 0 gives 2x = 1, so x = [[1|2]]; x + 1 = 0 gives x = −1.'
- 'Plug both into the original 2x² + x = 1. For x = [[1|2]]: 2 · ([[1|2]])² + [[1|2]] = 2 · [[1|4]] + [[1|2]] = [[1|2]] + [[1|2]] = 1. For x = −1: 2 · (−1)² + (−1) = 2 − 1 = 1. Both work.'
why: 'Why must one side be 0? Zero is the only number with this property: if a × b = 0, then a = 0 or b = 0, because two numbers that are both not 0 always multiply to something that is not 0. Other totals give no such clue. If a × b = 6, the 6 could come from 2 × 3, from 1 × 6, from (−2) × (−3) or from many other pairs, so knowing the total tells you neither factor. With 0 on one side, the equation splits cleanly into two small ones.'
tryit:
- q: Solve x² − 5x + 6 = 0.
  a: |-
    x = 2
    x = 3
    Factored: (x − 2)(x − 3) = 0, because (−2) · (−3) = 6 and (−2) + (−3) = −5.
  id: trigonometry/trigonometric-equations/refresh/solving-a-quadratic-by-factoring/try/solve-x2-5x-6
- q: Solve 2x² = 3x − 1.
  a: |-
    x = [[1|2]]
    x = 1
    Bring every term to the left: 2x² − 3x + 1 = 0, which factors as (2x − 1)(x − 1) = 0.
  id: trigonometry/trigonometric-equations/refresh/solving-a-quadratic-by-factoring/try/solve-2x2-3x-1
visual:
  kind: area
  params:
    rows:
    - "2x"
    - −1
    cols:
    - x
    - "1"
    cells:
    - - "2x²"
      - "2x"
    - - −x
      - −1
  caption: The grid multiplies each term of 2x − 1 by each term of x + 1, signs included. The four products add up to 2x² + 2x − x − 1 = 2x² + x − 1, so 2x − 1 and x + 1 are its factors.
counter:
- wrong: Solving (x − 1)(x − 2) = 6 by setting x − 1 = 6 and x − 2 = 6, which gives x = 7 and x = 8.
  why: A product of 6 does not force either factor to be 6. At x = 7 the left side is 6 × 5 = 30, not 6.
  right: 'Multiply out and bring the 6 over: x² − 3x + 2 − 6 = 0, so x² − 3x − 4 = 0, which factors as (x − 4)(x + 1) = 0. The answers are x = 4 and x = −1; check: 3 × 2 = 6 and (−2) × (−3) = 6.'
- wrong: Solving x² = 3x by dividing both sides by x, which leaves only x = 3.
  why: 'Dividing by x is not allowed when x = 0, and x = 0 is a solution: 0² = 3 · 0. The division threw it away.'
  right: 'Bring 3x over: x² − 3x = 0. Both terms share x, so pull it out: x(x − 3) = 0. Then x = 0 or x = 3, and both check: 0² = 3 · 0 and 3² = 3 · 3.'
tips:
- 'Zero first: until one side of the equation is 0, do not split anything.'
- Multiply the factors back out before solving; one wrong sign changes both answers.
- Plug every answer into the original equation, not the factored one, so a slip in the factoring cannot hide.
remind:
- skill: Undoing a step
  text: 'Do the opposite to both sides: 2x − 1 = 0 becomes 2x = 1 (add 1), then x = [[1|2]] (divide by 2).'
- skill: Signs in a product
  text: 'A positive times a negative is negative: 2 · (−1) = −2.'
id: trigonometry/trigonometric-equations/refresh/solving-a-quadratic-by-factoring
```

```quarry-refresh
title: Inverse trig values as principal values
plain: 'An inverse key works backwards: you give it a value, and it gives back an angle with that sine, cosine or tangent. But many angles share one value: on one turn, [[π|6]] and [[5π|6]] both have sine [[1|2]], and every full turn adds more. A key can show only one number, so each inverse picks its answer from a fixed window; that answer is called the principal value. Think of a map app asked for a coffee chain with many shops: it shows the shop in its home area, not all of them. arcsin answers from −[[π|2]] to [[π|2]], the right half of the circle; arctan uses the same window without its two ends; arccos answers from 0 to π, the top half. On a calculator the keys read sin^{−1}, cos^{−1} and tan^{−1}. The other angles are yours to find, with the quadrant rule.'
steps:
- 'Say what is asked: arcsin(−[[1|2]]) means the one angle in the window from −[[π|2]] to [[π|2]] whose sine, the height of its point, is −[[1|2]]. The second part asks for every angle on one turn, from 0 up to 2π, with that same height.'
- 'Drop the sign and find the reference angle: the quadrant I angle with sine [[1|2]] is [[π|6]], from the point ([[√{3}|2]], [[1|2]]).'
- 'Put the sign back inside the window: a negative height means below the x-axis, and the part of the window below the axis runs from −[[π|2]] to 0. So arcsin(−[[1|2]]) = −[[π|6]], a small clockwise turn.'
- 'Notice that −[[π|6]] is not between 0 and 2π; in the picture it is the crossing left of 0. Adding a full turn names the same spot: −[[π|6]] + 2π = −[[π|6]] + [[12π|6]] = [[11π|6]], in quadrant IV.'
- 'Find the other quadrant with the same sign: sine is negative in quadrants III and IV, both below the x-axis. The quadrant III angle with reference angle [[π|6]] is π + [[π|6]] = [[6π|6]] + [[π|6]] = [[7π|6]].'
- 'Plug both back in: [[7π|6]] sits in quadrant III and [[11π|6]] in quadrant IV, both below the x-axis with reference angle [[π|6]], so each has sine −[[1|2]]. So arcsin(−[[1|2]]) = −[[π|6]], and on one turn t = [[7π|6]] and t = [[11π|6]].'
why: 'Why these windows? Each one is chosen so that every possible value appears exactly once. As the angle runs from −[[π|2]] to [[π|2]], the point''s height, its sine, climbs from −1 to 1 without ever repeating, so each sine from −1 to 1 gets exactly one angle. Across the top half, from 0 to π, the point''s x coordinate, its cosine, slides from 1 to −1 without repeating. The windows are a convention: another window could work, but agreeing on one means every calculator gives the same answer.'
tryit:
- q: Find arccos(−[[√{2}|2]]), then the other angle in [0, 2π) with that cosine.
  a: |-
    arccos(−[[√{2}|2]]) = [[3π|4]]
    The other angle: [[5π|4]]
    Cosine is negative in quadrants II and III, the reference angle is [[π|4]], and the arccos window, 0 to π, holds only the quadrant II one.
  id: trigonometry/trigonometric-equations/refresh/inverse-trig-values-as-principal-values/try/find-arccos-2-2-then-the-other-angle
- q: Find arctan(−1), then both angles in [0, 2π) with tangent −1.
  a: |-
    arctan(−1) = −[[π|4]]
    On one turn: [[3π|4]] and [[7π|4]]
    Tangent is negative in quadrants II and IV, the reference angle is [[π|4]], and −[[π|4]] + 2π = [[7π|4]].
  id: trigonometry/trigonometric-equations/refresh/inverse-trig-values-as-principal-values/try/find-arctan-1-then-both-angles-in
visual:
  kind: graph
  params:
    fn: sin
    A: 1
    w: 1
    phi: 0
    B: 0
    xr:
    - -1.5707963267948966
    - 6.283185307179586
    yr:
    - -1.5
    - 1.5
    hlines:
    - -0.5
    points:
    - - -0.5235987755982988
      - -0.5
      - −[[π|6]]
    - - 3.665191429188092
      - -0.5
      - '[[7π|6]]'
    - - 5.759586531581287
      - -0.5
      - '[[11π|6]]'
  caption: The line y = −[[1|2]] meets the sine wave at −[[π|6]], the key's answer inside its window, and at [[7π|6]] and [[11π|6]], the two answers on one turn.
counter:
- wrong: Reading sin^{−1} x as 1 ÷ sin x.
  why: In sin^{−1} the −1 means undo sine, not one over sine. One over sine has its own name, csc.
  right: sin^{−1}([[1|2]]) = [[π|6]], an angle, while 1 ÷ sin [[π|6]] = 1 ÷ [[1|2]] = 2, which is a different number.
- wrong: The key says arcsin(−[[1|2]]) = −[[π|6]], so the only answer on [0, 2π) is −[[π|6]].
  why: −[[π|6]] is not in [0, 2π), and the key never shows the second angle below the x-axis.
  right: Rename −[[π|6]] as [[11π|6]] by adding 2π, then add the quadrant III angle [[7π|6]].
tips:
- 'Memory cue: arcsin and arctan face right, toward the right half of the circle, pointing up or down; arccos faces up, toward the top half, from 1 on the right to −1 on the left.'
- 'Quadrant rule from a reference angle α: quadrant I gives α, quadrant II gives π − α, quadrant III gives π + α, quadrant IV gives 2π − α.'
- arctan never answers −[[π|2]] or [[π|2]], because there cosine is 0 and tangent would mean dividing by 0.
- 'Check: an arcsin or arctan answer must lie between −[[π|2]] and [[π|2]], an arccos answer between 0 and π. If yours does not, you used the wrong window or the calculator is in degree mode.'
remind:
- skill: Adding a full turn
  text: 'Adding 2π brings a ray back to the same place: [[π|3]] and [[π|3]] + 2π = [[7π|3]] point the same way.'
- skill: Adding fractions of π
  text: 'Give both the same bottom first: π + [[π|6]] = [[6π|6]] + [[π|6]] = [[7π|6]].'
- skill: Tangent of [[π|4]]
  text: At [[π|4]] sine and cosine are both [[√{2}|2]], so tan [[π|4]] = [[√{2}|2]] ÷ [[√{2}|2]] = 1.
id: trigonometry/trigonometric-equations/refresh/inverse-trig-values-as-principal-values
```

## Vocabulary

```quarry-vocab
- term: trigonometric equation
  plain: An equation with sine, cosine or tangent of an unknown angle, such as 2 cos t = 1. Most are true at some angles and false at the others; solving one means finding every angle that makes it true. One that is true at every angle is called an identity, and one such as sin t = 2 is true at none.
  like: 'Asking when a Ferris wheel seat is 10 feet up: only certain moments work, and they repeat each turn.'
  example: "2 cos t = 1 is true at t = [[π|3]], since 2 · [[1|2]] = 1, but false at t = 0, since 2 · 1 = 2. The identity sin² t + cos² t = 1, by contrast, is true at every t."
  visual:
    kind: graph
    params:
      fn: cos
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - 0
      - 6.283185307179586
      yr:
      - -1.5
      - 1.5
      hlines:
      - 0.5
      points:
      - - 1.0471975511965976
        - 0.5
        - '[[π|3]]'
      - - 5.235987755982989
        - 0.5
        - '[[5π|3]]'
    caption: "2 cos t = 1 means cos t = [[1|2]], which is true only where the wave meets the line y = [[1|2]]; at every other t the two sides differ."
  id: trigonometry/trigonometric-equations/term/trigonometric-equation
- term: solution on one turn
  plain: A solution inside one trip around the circle, the interval [0, 2π). The start, 0, is included; the end, 2π, is left out because it is the same spot as 0.
  like: Listing the stops on one lap of a bus loop without counting the first stop twice.
  example: 'On [0, 2π), sin t = [[√{2}|2]] has exactly two solutions: t = [[π|4]] and t = [[3π|4]].'
  visual:
    kind: number_line
    params:
      lo: 0
      hi: 6.2832
      lo_closed: true
      hi_closed: false
      lo_label: "0"
      hi_label: "2π"
      marks:
      - - 0.7854
        - '[[π|4]]'
      - - 2.3562
        - '[[3π|4]]'
    caption: One turn runs from 0, a filled dot because it is included, to 2π, an open dot because it is left out; the two solutions of sin t = [[√{2}|2]] sit inside.
  id: trigonometry/trigonometric-equations/term/solution-on-one-turn
- term: general solution
  plain: 'One formula naming every solution: the solutions on one turn plus any whole number of periods, as in t = a + 2kπ, where k is any integer, negative, zero or positive.'
  like: 'A train leaving at 7:10 and every 20 minutes before and after: one rule names every departure.'
  example: 'For sin t = [[√{3}|2]]: t = [[π|3]] + 2kπ or t = [[2π|3]] + 2kπ. Taking k = 1 gives [[7π|3]]; taking k = −1 gives −[[5π|3]].'
  visual:
    kind: coterminal
    params:
      a: 60
      b: 420
    caption: "60°, which is [[π|3]], and 420°, which is [[7π|3]], end on the same side, so adding a full turn to a solution of sin t = [[√{3}|2]] gives another solution."
  id: trigonometry/trigonometric-equations/term/general-solution
- term: period
  plain: How far you go along before a function's pattern starts over. Sine and cosine repeat every 2π, one full turn; tangent repeats every π, half a turn.
  like: A Ferris wheel brings your seat back to the same spot after every full turn.
  example: sin([[π|6]] + 2π) = sin [[π|6]] = [[1|2]], and tan([[π|4]] + π) = tan [[π|4]] = 1.
  visual:
    kind: graph
    params:
      fn: sin
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - 0
      - 12.566370614359172
      yr:
      - -1.5
      - 1.5
      marks:
      - period
    caption: 'The wave from 0 to 2π is copied exactly from 2π to 4π: the period of sine is 2π.'
  id: trigonometry/trigonometric-equations/term/period
- term: reference angle
  plain: The angle between an angle's ending ray, its terminal side, and the nearest part of the x-axis, from 0 to [[π|2]]. Angles sharing one have the same sine and cosine except for sign.
  like: On a clock, hands pointing at 2, 4, 8 and 10 all tilt 30° from the 3-to-9 line.
  example: '[[5π|6]], [[7π|6]] and [[11π|6]] all have reference angle [[π|6]], so their sines are [[1|2]], −[[1|2]] and −[[1|2]].'
  visual:
    kind: angle
    params:
      deg: 30
      start: 150
      label: '[[π|6]]'
    caption: 'The terminal side of [[5π|6]], at 150°, stops [[π|6]], or 30°, short of the negative x-axis: that gap is its reference angle.'
  id: trigonometry/trigonometric-equations/term/reference-angle
- term: extraneous solution
  plain: A value that a solving step produced but that fails the original equation. Squaring both sides can create one, so every candidate goes back into the equation you started with.
  like: 'A key cut from a blurry photo: it matches the photo but may not open the real lock.'
  example: Squaring sin t − cos t = 1 lets in t = 0, but sin 0 − cos 0 = 0 − 1 = −1, not 1.
  visual:
    kind: graph
    params:
      fn: sin
      A: 1.4142135623730951
      w: 1
      phi: 0.7853981633974483
      B: 0
      xr:
      - 0
      - 6.283185307179586
      yr:
      - -2
      - 2
      hlines:
      - 1
      - -1
      points:
      - - 0
        - -1
        - "0"
      - - 1.5707963267948966
        - 1
        - '[[π|2]]'
      - - 3.141592653589793
        - 1
        - π
      - - 4.71238898038469
        - -1
        - '[[3π|2]]'
    caption: The curve is y = sin t − cos t. Squaring lets in 0 and [[3π|2]], where the curve is at −1; only [[π|2]] and π, where it is at 1, solve sin t − cos t = 1.
  id: trigonometry/trigonometric-equations/term/extraneous-solution
```
