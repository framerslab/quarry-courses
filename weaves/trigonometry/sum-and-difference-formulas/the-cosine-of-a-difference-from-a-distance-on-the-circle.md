---
id: "58ce5d3b-b739-5db0-99b6-815f0390b7d2"
slug: the-cosine-of-a-difference-from-a-distance-on-the-circle
title: The cosine of a difference, from a distance on the circle
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-difference-from-a-distance-on-the-circle
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# The cosine of a difference, from a distance on the circle

## In plain words

Picture two seats on a Ferris wheel with a rope pulled tight from one to the other. A straight line joining two points of a circle is called a **chord**. When the wheel turns, both seats move together, so the rope keeps its length: it depends only on the gap between the seats, not on where the wheel stopped. If one seat sits at angle a and the other at angle b, the gap is a − b. You can measure that chord twice: once where the seats are, and once after turning the wheel until one seat reaches the 3 o'clock spot. The two lengths must agree, and writing that down gives the **difference formula**: cos(a − b) = cos a cos b + sin a sin b.

## Picture

```quarry-visual
kind: angle
params:
  deg: 60
  start: 30
  label: a − b
caption: The gap from the point at angle b to the point at angle a is a − b, and the chord between the two points depends on that gap alone.
```

![An angle of 60°, turned counterclockwise from a side at 30°.](./assets/diagrams/the-cosine-of-a-difference-from-a-distance-on-the-circle-picture-1.svg)

## Why it works

Take the chord between the points at angles a and b, (cos a, sin a) and (cos b, sin b). The distance formula, after expanding and using cos²t + sin²t = 1 twice, gives its squared length as 2 − 2(cos a cos b + sin a sin b). Turn the circle back by b: the point at b lands on (1, 0), the point at a lands at angle a − b, and the squared length reads 2 − 2 cos(a − b). Turning cannot stretch a chord, so the results are equal, which forces cos(a − b) = cos a cos b + sin a sin b.

## The rule

For every pair of angles a and b, in degrees or in radians: cos(a − b) = cos a cos b + sin a sin b.

## How to do it

1. Read what is asked: cos(a − b) is the cosine of one angle, the gap a − b. It is not two cosines with a minus between them.
2. Name the angles: a is the angle before the minus sign and b is the angle after it.
3. Write the four values cos a, sin a, cos b and sin b from the unit circle or the special triangles, each with the sign its quadrant gives it.
4. Multiply the two cosines: cos a · cos b.
5. Multiply the two sines: sin a · sin b.
6. Add the two products. The sign between them is plus, even though the angle has a minus.
7. Check: when the gap a − b is an angle whose cosine you know, the result must equal that cosine.

## Table

```quarry-table
head:
- a
- b
- a − b
- cos a cos b
- sin a sin b
- their sum
- cos(a − b)
rows:
- - "60°"
  - "60°"
  - "0°"
  - '[[1|4]]'
  - '[[3|4]]'
  - "1"
  - "1"
- - "90°"
  - "30°"
  - "60°"
  - "0"
  - '[[1|2]]'
  - '[[1|2]]'
  - '[[1|2]]'
- - "135°"
  - "45°"
  - "90°"
  - −[[1|2]]
  - '[[1|2]]'
  - "0"
  - "0"
- - "210°"
  - "120°"
  - "90°"
  - '[[√{3}|4]]'
  - −[[√{3}|4]]
  - "0"
  - "0"
- - "300°"
  - "60°"
  - "240°"
  - '[[1|4]]'
  - −[[3|4]]
  - −[[1|2]]
  - −[[1|2]]
- - "30°"
  - "90°"
  - −60°
  - "0"
  - '[[1|2]]'
  - '[[1|2]]'
  - '[[1|2]]'
```

## Worked example

```quarry-example
title: 'One chord, two ways: the points at 90° and 30°'
q: 'On the unit circle, P is the point at 90° and Q is the point at 30°. Find the length of the chord PQ where it sits, and again after turning the circle back (clockwise) by 30°. Then test the difference formula with a = 90° and b = 30°. In plain words: measure one straight line in two pictures, check that the two lengths agree, and check that cos 90° cos 30° + sin 90° sin 30° equals cos(90° − 30°).'
steps:
- do: 'Write the points where they sit: P = (cos 90°, sin 90°) = (0, 1) and Q = (cos 30°, sin 30°) = ([[√{3}|2]], [[1|2]]).'
  because: On the unit circle the point at angle t is (cos t, sin t). 90° points straight up, and the 30° values come from the 30-60-90 triangle.
- do: 'First way: PQ² = (0 − [[√{3}|2]])² + (1 − [[1|2]])².'
  because: The distance formula subtracts the x's and the y's, squares each difference and adds. Working with PQ² leaves the square root for the very end.
- do: 'Work out each square: (−[[√{3}|2]])² = [[3|4]], and 1 − [[1|2]] = [[1|2]], so ([[1|2]])² = [[1|4]].'
  because: To square a fraction, square its top and its bottom; √{3} · √{3} = 3, and a negative number times itself is positive.
- do: 'Add: PQ² = [[3|4]] + [[1|4]] = [[4|4]] = 1.'
  because: The bottoms match, so add the tops.
- do: 'Turn the circle back by 30°: Q moves to 30° − 30° = 0°, the point (1, 0), and P moves to 90° − 30° = 60°, the point ([[1|2]], [[√{3}|2]]).'
  because: Turning back by 30° takes 30° off every angle. Both points move together, so the chord between them keeps its length.
- do: 'Second way: PQ² = ([[1|2]] − 1)² + ([[√{3}|2]] − 0)² = (−[[1|2]])² + [[3|4]] = [[1|4]] + [[3|4]] = 1.'
  because: The same distance formula on the turned points; [[1|2]] − 1 = −[[1|2]], whose square is [[1|4]].
- do: Both ways give PQ² = 1, so PQ = √{1} = 1.
  because: A length is never negative, so PQ is the positive square root of PQ².
- do: 'Formula side: cos 90° cos 30° + sin 90° sin 30° = 0 · [[√{3}|2]] + 1 · [[1|2]] = [[1|2]].'
  because: From P = (0, 1), cos 90° = 0 and sin 90° = 1; anything times 0 is 0.
- do: 'Gap side: cos(90° − 30°) = cos 60° = [[1|2]]. The two sides match.'
  because: After the turn, P sat at 60°, and its x coordinate is cos 60° = [[1|2]].
a: |-
  PQ = 1 both ways.
  cos 90° cos 30° + sin 90° sin 30° = [[1|2]] = cos(90° − 30°).
check: Look at the triangle made by the center O and the points P and Q. Its sides OP and OQ are radii, both 1 long, with the 60° gap between them. A triangle with two equal sides is a mirror image of itself across its middle, so its other two angles are equal; together they make 180° − 60° = 120°, so each is 120° ÷ 2 = 60°. A triangle whose three angles are all 60° has three equal sides (it is the triangle that the 30-60-90 triangle is half of), so PQ = OP = 1, as both measurements found.
visuals:
- kind: angle
  params:
    deg: 60
    start: 30
    label: "90° − 30° = 60°"
  caption: 'Where the points sit: Q at 30°, P at 90°, a 60° gap between them.'
- kind: angle
  params:
    deg: 60
    start: 0
    label: "60°"
  caption: 'After turning back by 30°: Q at 3 o''clock and P at 60°, the same 60° gap.'
- kind: special_triangles
  params: {}
  caption: The 30-60-90 triangle, shrunk to hypotenuse 1, gives cos 30° = [[√{3}|2]], sin 30° = [[1|2]], cos 60° = [[1|2]] and sin 60° = [[√{3}|2]].
id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-difference-from-a-distance-on-the-circle/example
```

## The trap

Copying the minus sign. The angle inside is a − b, so a minus between the two products feels natural, but the formula has a plus: cos(a − b) = cos a cos b + sin a sin b. Catch it with a = b: the gap is 0° and cos 0° = 1, and only the plus gives cos²a + sin²a = 1.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Draw the unit circle with P at angle a, Q at angle b, and the straight chord PQ between them. Draw it a second time after turning the whole circle back by b: Q now sits at 3 o''clock, the point (1, 0), and P sits at angle a − b. The two drawings show one chord, moved but not stretched. Measure it in each drawing with the distance formula and set the two answers equal.'
  visual:
    kind: note
    params:
      lines:
      - 'Before the turn: P = (cos a, sin a), Q = (cos b, sin b)'
      - 'After turning back by b: P = (cos(a − b), sin(a − b)), Q = (1, 0)'
      - One chord, so the two values of PQ² are equal
    caption: The ends of one chord, written before and after the turn.
- label: As a story
  text: Two friends ride a Ferris wheel in seats joined by a tight rope. You can measure the rope right now, wherever the seats happen to be. Or you can wait until the wheel carries one friend to the 3 o'clock spot and measure it then. The rope has not changed, so both measurements give the same number. The first measurement comes out in terms of cos a, cos b, sin a and sin b; the second in terms of cos(a − b). Saying the two are equal is the formula.
- label: With small numbers
  text: 'Take a = 180° and b = 90°. Where they sit, P = (−1, 0) and Q = (0, 1), so PQ² = (−1 − 0)² + (0 − 1)² = 1 + 1 = 2. Turned back by 90°, P moves to 90°, the point (0, 1), and Q moves to (1, 0), so PQ² = (0 − 1)² + (1 − 0)² = 2 again. The formula agrees: cos 180° cos 90° + sin 180° sin 90° = (−1)(0) + (0)(1) = 0, and cos(180° − 90°) = cos 90° = 0.'
  visual:
    kind: note
    params:
      lines:
      - 'where they sit: P = (−1, 0), Q = (0, 1), PQ² = 1 + 1 = 2'
      - 'turned back by 90°: P = (0, 1), Q = (1, 0), PQ² = 1 + 1 = 2'
      - 'formula: (−1)(0) + (0)(1) = 0 = cos 90°'
    caption: One chord measured in two positions gives one squared length, and the formula gives the cosine of the 90° gap.
- label: Why it must be true
  text: Work out the squared chord with letters and it always comes out as 2 minus 2 times something. Measured where the points sit, the something is cos a cos b + sin a sin b. Measured after the turn, the something is cos(a − b). One chord cannot have two lengths, so 2 − 2 × (the first something) equals 2 − 2 × (the second something), and that can only happen when the two somethings are equal.
  visual:
    kind: note
    params:
      lines:
      - 'where it sits: PQ² = 2 − 2(cos a cos b + sin a sin b)'
      - 'after the turn: PQ² = 2 − 2 cos(a − b)'
      - 'one chord, one length: cos(a − b) = cos a cos b + sin a sin b'
    caption: Both measurements have the shape 2 − 2 × (something), so the two somethings must match.
- label: As a rule of thumb
  text: 'Multiply matching coordinates and add. With P = (cos a, sin a) and Q = (cos b, sin b), x times x plus y times y is cos(a − b). It measures how well the two points line up: 1 when they are the same point, 0 when they are a quarter turn apart, −1 when they sit opposite each other. Try (1, 0) and (0, 1): 1 · 0 + 0 · 1 = 0 = cos 90°.'
  visual:
    kind: unit_circle
    params:
      deg: 45
      label: (cos a, sin a)
    caption: Each point on the unit circle carries its cosine as x and its sine as y, so the formula multiplies x by x and y by y.
```

## Ways to say and write it

```quarry-forms
words: the cosine of a minus b equals cosine a times cosine b, plus sine a times sine b
sentence: The cosine of the gap between two angles equals the product of their cosines plus the product of their sines.
math:
- cos(a − b) = cos a cos b + sin a sin b
- cos(a − b) = cos(a) · cos(b) + sin(a) · sin(b)
- cos(α − β) = cos α cos β + sin α sin β
- cos(a − b) = x_{1}x_{2} + y_{1}y_{2}, for the point (x_{1}, y_{1}) at angle a and the point (x_{2}, y_{2}) at angle b on the unit circle
- 'chord picture: PQ² = 2 − 2 cos(a − b), for the chord PQ between those two points'
analogy: 'Like the rope between two Ferris wheel seats: its length depends only on the gap between the seats, so you may measure it wherever the wheel happens to stop.'
visual:
  kind: circle
  params:
    deg: 60
    show:
    - sector
    labels:
      r: "1"
      theta: a − b
  caption: 'A slice with two radii of length 1 and the gap a − b between them: the chord, the straight cut across the slice''s curved edge, depends on nothing else.'
```

## Strategy

```quarry-strategy
title: 'Deriving the difference formula: one chord, measured two ways'
steps:
- Draw the unit circle with P at angle a and Q at angle b, and write them as P = (cos a, sin a) and Q = (cos b, sin b).
- 'First measurement: put P and Q into the squared distance formula, PQ² = (cos a − cos b)² + (sin a − sin b)².'
- 'Expand both squares, pair cos²a with sin²a and cos²b with sin²b, replace each pair by 1, and take out −2: PQ² = 2 − 2(cos a cos b + sin a sin b).'
- Turn the circle back by b, so every angle loses b. Q lands on (1, 0) and P lands on (cos(a − b), sin(a − b)); the chord moves with them and keeps its length.
- 'Second measurement: PQ² = (cos(a − b) − 1)² + sin²(a − b) = 2 − 2 cos(a − b), after expanding and using cos²(a − b) + sin²(a − b) = 1.'
- 'Equate the two expressions for the squared distance, take 2 away from each side, and divide each side by −2: cos(a − b) = cos a cos b + sin a sin b.'
flow:
- ask: Is each point written as (cos of its angle, sin of its angle)?
  "yes": Go on to the distance formula.
  "no": 'Rewrite it first: on the unit circle the point at angle t is (cos t, sin t), and the point at 0° is (1, 0).'
- ask: Did each squared bracket expand into three terms, including a middle term?
  "yes": Go on to pairing.
  "no": Expand again with (x − y)² = x² − 2xy + y²; only two terms means the middle one was lost.
- ask: Is every cos² paired with the sin² of the same angle?
  "yes": Replace each pair by 1.
  "no": 'Pair them again: cos²a + sin²b is not 1 in general.'
- ask: Do both measurements have the shape 2 − 2 × (something)?
  "yes": Set them equal, subtract 2 from both sides, divide both sides by −2.
  "no": An expansion went wrong; redo that measurement before setting anything equal.
```

## Common mistakes

```quarry-counter
- wrong: cos(a − b) = cos a − cos b
  why: 'Cosine does not split across a minus sign, any more than it splits across a plus. Take a = b = 50°: the left side is cos 0° = 1, but the right side is cos 50° − cos 50° = 0.'
  right: cos(a − b) = cos a cos b + sin a sin b. With a = b = 50° it gives cos²50° + sin²50° = 1, which matches cos 0° = 1.
- wrong: cos(a − b) = cos a cos b − sin a sin b, with the minus sign copied into the middle
  why: 'Take a = b = 90°: this version gives 0 · 0 − 1 · 1 = −1, but cos(90° − 90°) = cos 0° = 1. The version with a minus in the middle belongs to a different angle, taken up in the next lesson.'
  right: 'A plus in the middle: cos 90° cos 90° + sin 90° sin 90° = 0 · 0 + 1 · 1 = 1 = cos 0°.'
- wrong: (cos a − cos b)² = cos²a − cos²b, dropping the middle term
  why: Squaring a difference gives three terms, not two. With numbers, (5 − 2)² = 9, but 5² − 2² = 21. The dropped term, −2 cos a cos b, is the very piece that grows into the formula.
  right: (cos a − cos b)² = cos²a − 2 cos a cos b + cos²b.
- wrong: Replacing cos²a + sin²b by 1
  why: 'The identity cos²t + sin²t = 1 needs the same angle in both places. With a = 0° and b = 90°: cos²0° + sin²90° = 1 + 1 = 2, not 1.'
  right: Pair cos²a with sin²a, and cos²b with sin²b. Each pair is 1, so the two pairs make 2.
- wrong: Taking the chord to be the curved arc between the two points
  why: The arc bends along the circle, while the chord cuts straight across, and the distance formula measures straight lines. For a 60° gap on the unit circle the arc is [[π|3]] ≈ 1.047 long (rounded), but the chord is 1.
  right: The chord is the straight segment PQ, and its length comes from the distance formula.
```

## Tips

- Memory device: **minus inside, plus outside**. In the formula, like pairs with like: cos a with cos b, sin a with sin b.
- Sign check: put a = b. The gap is 0° and cos 0° = 1. The plus version gives cos²a + sin²a = 1; a minus version fails, for example cos²90° − sin²90° = 0 − 1 = −1.
- Zero check: put b = 0°. The formula gives cos a · 1 + sin a · 0 = cos a, as it must, since a − 0° = a.
- Order does not matter: swapping a and b leaves cos a cos b + sin a sin b unchanged, so cos(30° − 90°) = cos(90° − 30°) = [[1|2]]. The chord does not care which end you name first.
- Radians work the same way: cos([[π|2]] − [[π|6]]) = 0 · [[√{3}|2]] + 1 · [[1|2]] = [[1|2]], and [[π|2]] − [[π|6]] = [[π|3]], whose cosine is [[1|2]].
- Compare PQ², not PQ. Equal lengths have equal squares, and the squared form never needs a square root.
- Know the formula cold: the next lessons build on it. The derivation you do not need to memorize; rebuild it from the picture of one chord in two places.

## Reminders

```quarry-remind
- skill: A point on the unit circle
  text: 'The point at angle t is (cos t, sin t): x is the cosine, y is the sine. At 0° it is (1, 0); at 90° it is (0, 1).'
- skill: The distance formula
  text: 'd = √{(x_{2} − x_{1})² + (y_{2} − y_{1})²}, so d² = (x_{2} − x_{1})² + (y_{2} − y_{1})². From (1, 0) to (0, 1): d² = (0 − 1)² + (1 − 0)² = 2, so d = √{2}.'
- skill: Squaring a difference
  text: '(x − y)² = x² − 2xy + y², three terms. Test: (5 − 2)² = 9, and 25 − 20 + 4 = 9.'
- skill: Squaring a sum
  text: '(x + y)² = x² + 2xy + y². Test: (1 + 2)² = 9, and 1 + 4 + 4 = 9.'
- skill: What cos²t means
  text: 'cos²t means (cos t)²: find the cosine, then square it. cos²60° = ([[1|2]])² = [[1|4]].'
- skill: The Pythagorean identity
  text: 'cos²t + sin²t = 1 for every angle t, with the same t in both places. At 30°: [[3|4]] + [[1|4]] = 1.'
- skill: Multiplying fractions with roots
  text: 'Multiply top by top and bottom by bottom, using √{3} · √{3} = 3: [[√{3}|2]] · [[√{3}|2]] = [[3|4]], and [[1|2]] · [[√{3}|2]] = [[√{3}|4]].'
- skill: Signs when multiplying
  text: 'Negative times negative is positive, negative times positive is negative: (−[[1|2]])(−[[√{3}|2]]) = [[√{3}|4]], and (−√{2})² = 2.'
- skill: Special angles
  text: cos 30° = [[√{3}|2]], sin 30° = [[1|2]]; cos 45° = sin 45° = [[√{2}|2]]; cos 60° = [[1|2]], sin 60° = [[√{3}|2]].
- skill: Signs by quadrant
  text: 'Quadrant II: cosine negative, sine positive. Quadrant III: both negative. Quadrant IV: cosine positive, sine negative. So cos 210° = −[[√{3}|2]], since 210° is 30° past 180° and lies in quadrant III.'
- skill: Subtracting a negative
  text: 'Taking away a negative adds: −[[√{3}|2]] − (−[[1|2]]) = −[[√{3}|2]] + [[1|2]] = [[1 − √{3}|2]].'
- skill: Taking out a common factor
  text: '−2X − 2Y = −2(X + Y). Test with X = 3 and Y = 4: −6 − 8 = −14, and −2 · 7 = −14.'
- skill: Keeping an equation balanced
  text: 'Subtract the same number from both sides, or divide both sides by the same number that is not 0, and they stay equal: 2 − 2c = 2 − 2d becomes −2c = −2d, then c = d.'
- skill: Subtracting fractions of π
  text: 'Give them a common bottom first: [[π|2]] − [[π|6]] = [[3π|6]] − [[π|6]] = [[2π|6]] = [[π|3]].'
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: the same point twice'
  q: 'Use the difference formula with a = 60° and b = 60°, and compare the result with cos(60° − 60°). In plain words: when both angles are the same, does the formula give the cosine of a 0° gap?'
  steps:
  - do: 'Find the gap and its cosine: 60° − 60° = 0°, and cos 0° = 1.'
    because: The point at 0° on the unit circle is (1, 0), and the cosine is its x coordinate.
  - do: 'Write the values: cos 60° = [[1|2]] and sin 60° = [[√{3}|2]].'
    because: The 30-60-90 triangle, shrunk to hypotenuse 1, has [[1|2]] next to the 60° angle and [[√{3}|2]] across from it.
  - do: 'Fill in the formula: cos 60° · cos 60° + sin 60° · sin 60° = [[1|2]] · [[1|2]] + [[√{3}|2]] · [[√{3}|2]] = [[1|4]] + [[3|4]].'
    because: Multiply top by top and bottom by bottom; √{3} · √{3} = 3.
  - do: 'Add: [[1|4]] + [[3|4]] = [[4|4]] = 1.'
    because: The bottoms match, so add the tops.
  a: Both sides equal 1.
  check: With a = b, the formula's right side is cos²60° + sin²60°, and cos²t + sin²t = 1 holds for every angle t, so it had to come out 1.
  visual:
    kind: unit_circle
    params:
      deg: 60
      label: a = b = 60°
    caption: Both angles name the same point, so the chord from it to itself has length 0.
  id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-difference-from-a-distance-on-the-circle/ladder/rung-1-the-same-point-twice
- title: 'rung 2: a level chord, 135° and 45°'
  q: 'P is the point at 135° and Q is the point at 45° on the unit circle. Find PQ² where the points sit and again after turning the circle back by 45°, then compare cos 135° cos 45° + sin 135° sin 45° with cos(135° − 45°). In plain words: measure one chord in two places, then test the formula on these two angles.'
  steps:
  - do: 'Write the points: P = (−[[√{2}|2]], [[√{2}|2]]) and Q = ([[√{2}|2]], [[√{2}|2]]).'
    because: "135° is 45° short of 180°, in quadrant II, where cosine is negative and sine is positive; at 45° both values are [[√{2}|2]]."
  - do: 'First way: PQ² = (−[[√{2}|2]] − [[√{2}|2]])² + ([[√{2}|2]] − [[√{2}|2]])² = (−√{2})² + 0² = 2.'
    because: Two halves of √{2} make one √{2}, here with a minus; equal heights subtract to 0; and (−√{2})² = 2.
  - do: 'Turn the circle back by 45°: Q moves to 0°, the point (1, 0), and P moves to 135° − 45° = 90°, the point (0, 1).'
    because: Turning back by 45° takes 45° off both angles, and the chord moves with them unchanged.
  - do: 'Second way: PQ² = (0 − 1)² + (1 − 0)² = 1 + 1 = 2.'
    because: The distance formula on the turned points.
  - do: 'Formula side: (−[[√{2}|2]]) · [[√{2}|2]] + [[√{2}|2]] · [[√{2}|2]] = −[[2|4]] + [[2|4]] = 0.'
    because: √{2} · √{2} = 2; a negative times a positive is negative, so the two products cancel.
  - do: 'Gap side: cos(135° − 45°) = cos 90° = 0. The two sides match.'
    because: The point at 90° is (0, 1), whose x coordinate is 0.
  a: |-
    PQ² = 2 both ways, so PQ = √{2}.
    The formula gives 0 = cos 90°.
  check: 'Both points sit at the same height, [[√{2}|2]], so the chord is level and its length is the distance between the x''s: [[√{2}|2]] − (−[[√{2}|2]]) = √{2}, and (√{2})² = 2.'
  visual:
    kind: angle
    params:
      deg: 90
      start: 45
      label: "135° − 45° = 90°"
    caption: The gap from 45° to 135° is a quarter turn.
  id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-difference-from-a-distance-on-the-circle/ladder/rung-2-a-level-chord-135-and-45
- title: 'rung 3: negatives and roots, 210° and 120°'
  q: 'P is the point at 210° and Q is the point at 120° on the unit circle. Find PQ² where the points sit and after turning the circle back by 120°, then test the difference formula with a = 210° and b = 120°. In plain words: the same two measurements, with coordinates that are negative and contain roots.'
  steps:
  - do: 'Write the points: P = (−[[√{3}|2]], −[[1|2]]) and Q = (−[[1|2]], [[√{3}|2]]).'
    because: "210° is 30° past 180°, in quadrant III, where cosine and sine are both negative; 120° is 60° short of 180°, in quadrant II, where cosine is negative and sine positive."
  - do: 'Find the differences. x: −[[√{3}|2]] − (−[[1|2]]) = [[1 − √{3}|2]]. y: −[[1|2]] − [[√{3}|2]] = −[[1 + √{3}|2]].'
    because: Taking away a negative adds; both fractions have bottom 2, so the tops combine.
  - do: 'Square them: ([[1 − √{3}|2]])² = [[1 − 2√{3} + 3|4]] = [[4 − 2√{3}|4]], and (−[[1 + √{3}|2]])² = [[1 + 2√{3} + 3|4]] = [[4 + 2√{3}|4]].'
    because: (x − y)² = x² − 2xy + y² and (x + y)² = x² + 2xy + y², with x = 1 and y = √{3}; the bottom 2 squares to 4, and a negative squared is positive.
  - do: 'Add: PQ² = [[4 − 2√{3} + 4 + 2√{3}|4]] = [[8|4]] = 2.'
    because: The −2√{3} and the +2√{3} cancel.
  - do: 'Turn the circle back by 120°: Q moves to 0°, the point (1, 0), and P moves to 210° − 120° = 90°, the point (0, 1). Then PQ² = (0 − 1)² + (1 − 0)² = 2.'
    because: Both points turn together, so the chord is the same; the turned points have whole-number coordinates.
  - do: 'Formula side: (−[[√{3}|2]]) · (−[[1|2]]) + (−[[1|2]]) · [[√{3}|2]] = [[√{3}|4]] − [[√{3}|4]] = 0.'
    because: A negative times a negative is positive; a negative times a positive is negative.
  - do: 'Gap side: cos(210° − 120°) = cos 90° = 0. The two sides match.'
    because: The point at 90° is (0, 1).
  a: |-
    PQ² = 2 both ways, so PQ = √{2}.
    The formula gives 0 = cos 90°.
  check: 'In decimals, with √{3} ≈ 1.732, the differences are about −0.366 and −1.366, whose squares are about 0.134 and 1.866, adding to about 2.000 (rounded). Rung 2 also had a 90° gap and also gave PQ² = 2: equal gaps, equal chords, which is the idea this lesson rests on.'
  visual:
    kind: angle
    params:
      deg: 90
      start: 120
      label: "210° − 120° = 90°"
    caption: Another quarter turn of gap, this time reaching from quadrant II into quadrant III.
  id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-difference-from-a-distance-on-the-circle/ladder/rung-3-negatives-and-roots-210-and-120
- title: 'rung 4: a gap past half a turn, 300° and 60°'
  q: 'P is the point at 300° and Q is the point at 60° on the unit circle. Find PQ² both ways and test the difference formula with a = 300° and b = 60°. In plain words: the gap 300° − 60° = 240° is more than half a turn; does the method still work, and does the formula give a negative cosine correctly?'
  steps:
  - do: 'Write the points: P = ([[1|2]], −[[√{3}|2]]) and Q = ([[1|2]], [[√{3}|2]]).'
    because: "300° is 60° short of 360°, in quadrant IV, where cosine is positive and sine negative; 60° gives ([[1|2]], [[√{3}|2]])."
  - do: 'First way: PQ² = ([[1|2]] − [[1|2]])² + (−[[√{3}|2]] − [[√{3}|2]])² = 0² + (−√{3})² = 3.'
    because: The x's are equal; two halves of √{3}, with a minus, make −√{3}; and (−√{3})² = 3.
  - do: 'Turn the circle back by 60°: Q moves to 0°, the point (1, 0), and P moves to 300° − 60° = 240°, the point (−[[1|2]], −[[√{3}|2]]).'
    because: "240° is 60° past 180°, in quadrant III, where both coordinates are negative."
  - do: 'Second way: PQ² = (−[[1|2]] − 1)² + (−[[√{3}|2]] − 0)² = (−[[3|2]])² + [[3|4]] = [[9|4]] + [[3|4]] = [[12|4]] = 3.'
    because: −[[1|2]] − 1 = −[[3|2]], whose square is [[9|4]]; a negative squared is positive.
  - do: 'Formula side: [[1|2]] · [[1|2]] + (−[[√{3}|2]]) · [[√{3}|2]] = [[1|4]] − [[3|4]] = −[[2|4]] = −[[1|2]].'
    because: √{3} · √{3} = 3, a negative times a positive is negative, and [[2|4]] reduces to [[1|2]].
  - do: 'Gap side: cos(300° − 60°) = cos 240° = −[[1|2]]. The two sides match.'
    because: The turned point P = (−[[1|2]], −[[√{3}|2]]) sits at 240°, and its x coordinate is −[[1|2]].
  a: |-
    PQ² = 3 both ways, so PQ = √{3}.
    The formula gives −[[1|2]] = cos 240°.
  check: 'P and Q share the x coordinate [[1|2]], so the chord stands upright and its length is the distance between the heights: [[√{3}|2]] − (−[[√{3}|2]]) = √{3}, whose square is 3.'
  visual:
    kind: angle
    params:
      deg: 240
      start: 60
      label: "300° − 60° = 240°"
    caption: The gap runs more than half a turn, and the chord between the two ends is still one straight line with one length.
  id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-difference-from-a-distance-on-the-circle/ladder/rung-4-a-gap-past-half-a-turn-300-and-60
- title: 'rung 5: the first way, with letters'
  q: 'For any angles a and b, let P = (cos a, sin a) and Q = (cos b, sin b). Show that PQ² = 2 − 2(cos a cos b + sin a sin b). In plain words: do the first measurement once with letters, so it covers every pair of angles at the same time.'
  steps:
  - do: PQ² = (cos a − cos b)² + (sin a − sin b)².
    because: The squared distance formula, with x's cos a and cos b and y's sin a and sin b.
  - do: 'First square: (cos a − cos b)² = cos²a − 2 cos a cos b + cos²b.'
    because: (x − y)² = x² − 2xy + y², with x = cos a and y = cos b.
  - do: 'Second square: (sin a − sin b)² = sin²a − 2 sin a sin b + sin²b.'
    because: The same pattern, with x = sin a and y = sin b.
  - do: 'Regroup: PQ² = (cos²a + sin²a) + (cos²b + sin²b) − 2 cos a cos b − 2 sin a sin b.'
    because: Terms joined by adding may be put in any order; this sets each angle's own cos² and sin² side by side.
  - do: 'Replace each pair by 1: PQ² = 1 + 1 − 2 cos a cos b − 2 sin a sin b = 2 − 2 cos a cos b − 2 sin a sin b.'
    because: cos²t + sin²t = 1 for every angle t, used once with t = a and once with t = b.
  - do: 'Take out −2: PQ² = 2 − 2(cos a cos b + sin a sin b).'
    because: −2X − 2Y = −2(X + Y), with X = cos a cos b and Y = sin a sin b; multiplying the bracket back out returns the two terms.
  a: PQ² = 2 − 2(cos a cos b + sin a sin b)
  check: 'Put in a = 90° and b = 30°: 2 − 2(0 · [[√{3}|2]] + 1 · [[1|2]]) = 2 − 2 · [[1|2]] = 1, the same PQ² = 1 that the worked example found with numbers.'
  visual:
    kind: unit_circle
    params:
      deg: 120
      label: (cos a, sin a)
    caption: 'Each end of the chord is written with its own angle: this end is (cos a, sin a), and the other end is (cos b, sin b).'
  id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-difference-from-a-distance-on-the-circle/ladder/rung-5-the-first-way-with-letters
- title: 'rung 6: the second way, with letters'
  q: 'Show that the chord from the point (cos t, sin t) to the point (1, 0) has squared length 2 − 2 cos t. In plain words: when one end of the chord sits at 3 o''clock, its squared length depends on one cosine only.'
  steps:
  - do: PQ² = (cos t − 1)² + (sin t − 0)².
    because: The squared distance formula, with (1, 0) as the second point.
  - do: 'First square: (cos t − 1)² = cos²t − 2 cos t + 1.'
    because: '(x − y)² = x² − 2xy + y², with x = cos t and y = 1: 2 · cos t · 1 = 2 cos t and 1² = 1.'
  - do: 'Second square: (sin t − 0)² = sin²t.'
    because: Taking away 0 changes nothing.
  - do: 'Add and regroup: PQ² = (cos²t + sin²t) − 2 cos t + 1 = 1 − 2 cos t + 1 = 2 − 2 cos t.'
    because: cos²t + sin²t = 1, and 1 + 1 = 2.
  a: PQ² = 2 − 2 cos t
  check: 'Take t = 180°: the point is (−1, 0), and the chord runs straight through the center from one side of the circle to the other, so its length is 2 and PQ² = 4. The formula gives 2 − 2 cos 180° = 2 − 2(−1) = 4.'
  visual:
    kind: unit_circle
    params:
      deg: 70
      label: (cos t, sin t)
    caption: One end of the chord is (cos t, sin t); the other end is (1, 0), where the circle crosses the positive x-axis.
  id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-difference-from-a-distance-on-the-circle/ladder/rung-6-the-second-way-with-letters
- title: 'rung 7: the two ways together'
  q: 'Use rungs 5 and 6 to show that cos(a − b) = cos a cos b + sin a sin b for every pair of angles a and b. In plain words: measure one chord in two places with letters, set the two answers equal, and solve for cos(a − b).'
  steps:
  - do: Put P at angle a and Q at angle b. By rung 5, PQ² = 2 − 2(cos a cos b + sin a sin b).
    because: This is the first measurement, made where the points sit.
  - do: 'Turn the circle back by b: Q moves to angle b − b = 0, the point (1, 0), and P moves to angle a − b, the point (cos(a − b), sin(a − b)).'
    because: Turning back by b takes b off every angle, and the point at any angle t is (cos t, sin t).
  - do: By rung 6 with t = a − b, the turned chord has PQ² = 2 − 2 cos(a − b).
    because: A turn moves the chord without stretching it, like the rope between two Ferris wheel seats, so this is the same chord measured again.
  - do: 'Set the two equal: 2 − 2 cos(a − b) = 2 − 2(cos a cos b + sin a sin b).'
    because: They are two measurements of one length.
  - do: 'Subtract 2 from both sides: −2 cos(a − b) = −2(cos a cos b + sin a sin b).'
    because: This removes the 2 that both sides share; taking the same amount from both sides keeps them equal.
  - do: 'Divide both sides by −2: cos(a − b) = cos a cos b + sin a sin b.'
    because: This frees cos(a − b); dividing both sides by the same number that is not 0 keeps them equal.
  a: cos(a − b) = cos a cos b + sin a sin b, for every pair of angles a and b.
  check: 'Test it on a case where a is smaller than b, so the gap is negative: a = 30° and b = 90°. The formula gives [[√{3}|2]] · 0 + [[1|2]] · 1 = [[1|2]]. The gap is 30° − 90° = −60°, the point reached by turning 60° clockwise from 3 o''clock, which is ([[1|2]], −[[√{3}|2]]), so cos(−60°) = [[1|2]]. The two match.'
  visual:
    kind: note
    params:
      lines:
      - 'where it sits: PQ² = 2 − 2(cos a cos b + sin a sin b)'
      - 'after the turn: PQ² = 2 − 2 cos(a − b)'
      - 'subtract 2: −2 cos(a − b) = −2(cos a cos b + sin a sin b)'
      - 'divide by −2: cos(a − b) = cos a cos b + sin a sin b'
    caption: Two measurements of one chord, set equal and then reduced to the formula.
  id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-difference-from-a-distance-on-the-circle/ladder/rung-7-the-two-ways-together
```

## Flash cards

```quarry-flash
- id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-difference-from-a-distance-on-the-circle/flash/complete-the-difference-formula-cos-a
  q: 'Complete the difference formula: cos(a − b) = ?'
  a: |-
    cos a cos b + sin a sin b
    Cosines pair with cosines, sines pair with sines. Minus in the angle, **plus** in the answer.
- id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-difference-from-a-distance-on-the-circle/flash/the-angle-in-cos-a-b
  q: The angle in cos(a − b) has a minus, but the difference formula has a plus. How does choosing a = b confirm the plus?
  a: |-
    With a = b the gap is 0°, and cos 0° = 1.
    The plus gives cos a cos a + sin a sin a = cos²a + sin²a = 1, a match.
    A minus would give cos²a − sin²a, which is 0 − 1 = −1 at a = 90°, so it cannot be right.
- id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-difference-from-a-distance-on-the-circle/flash/why-must-2-2-cos-a
  q: Why must 2 − 2 cos(a − b) equal 2 − 2(cos a cos b + sin a sin b)?
  a: |-
    Both are the squared length of the same chord, the one joining the points at angles a and b.
    The right side measures it where the points sit. The left side measures it after the circle turns back by b, moving the point at b to (1, 0) at 3 o'clock and the point at a to angle a − b.
    Turning cannot stretch a chord, any more than a turning Ferris wheel stretches a rope between two seats, so the two must agree. Setting them equal gives the difference formula.
- id: trigonometry/sum-and-difference-formulas/the-cosine-of-a-difference-from-a-distance-on-the-circle/flash/find-cos-90-30-with-the
  q: Find cos(90° − 30°) with the difference formula, and say why cos 90° − cos 30° is the wrong move.
  a: |-
    cos 90° cos 30° + sin 90° sin 30° = 0 · [[√{3}|2]] + 1 · [[1|2]] = [[1|2]]
    Check: the gap is 60°, and cos 60° = [[1|2]].
    cos 90° − cos 30° = 0 − [[√{3}|2]] = −[[√{3}|2]], a different number: cos(a − b) is the cosine of one angle, the gap, not two cosines with a minus between them.
```
