---
id: "253f994c-f24e-5816-83a1-04d047366290"
slug: the-pythagorean-identities-from-the-unit-circle
title: The Pythagorean identities from the unit circle
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/trigonometric-identities/the-pythagorean-identities-from-the-unit-circle
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# The Pythagorean identities from the unit circle

## In plain words

Picture a dog on a leash 1 meter long, tied to a post. With the leash tight, the dog stays on a circle. You can describe its spot with two walks from the post: so far east, then so far north (a walk west or south counts as negative). The two walks and the leash form a right triangle, so (east)² + (north)² = 1². On the unit circle the east walk is cos t and the north walk is sin t, so sin²t + cos²t = 1 for every angle t. This is the first **Pythagorean identity**. Divide it by cos²t, or by sin²t, and two more appear: one for tangent and secant, one for cotangent and cosecant.

## Picture

```quarry-visual
kind: unit_circle
params:
  deg: 30
  coords: true
  label: P
caption: The legs x = cos θ and y = sin θ and the radius 1 form a right triangle, so cos²θ + sin²θ = 1, where θ is the angle this lesson calls t.
```

![The unit circle with the point P at 30° and its legs labelled x = cos θ and y = sin θ.](./assets/diagrams/the-pythagorean-identities-from-the-unit-circle-picture-1.svg)

## Why it works

Every point on the unit circle is 1 unit from the center, so by the Pythagorean theorem every point (x, y) on it obeys x² + y² = 1. The point at angle t is (cos t, sin t). Put cos t for x and sin t for y: cos²t + sin²t = 1. Nothing about t was special, so this holds for every angle, which makes it an identity. Dividing both sides of a true equation by the same nonzero amount keeps it true, so dividing by cos²t or by sin²t gives the other two forms, each true wherever the amount you divided by is not 0.

## The rule

sin²t + cos²t = 1 for every angle t.
1 + tan²t = sec²t for every angle t with cos t ≠ 0.
1 + cot²t = csc²t for every angle t with sin t ≠ 0.

## How to do it

1. Write the parent identity: sin²t + cos²t = 1.
2. Choose what to divide by: cos²t to reach tangent and secant, sin²t to reach cotangent and cosecant.
3. Set cos t (or sin t) equal to 0 to find the angles to throw out: cos t = 0 at 90° and 270°, sin t = 0 at 0° and 180°, and at every angle ending at those same points.
4. Divide every term on both sides by the chosen amount, the 1 included.
5. Split the left side into one fraction per term.
6. Rename each fraction: a term over itself is 1, and each of the others is a quotient identity or a reciprocal identity, squared.
7. Test the result at one angle where it should hold, such as 30° or 60°.

## Table

```quarry-table
head:
- Identity
- How you get it
- Holds wherever
- Rearranged
- Quick check
rows:
- - sin²t + cos²t = 1
  - x² + y² = 1 at the point (cos t, sin t)
  - every angle t
  - sin²t = 1 − cos²t; cos²t = 1 − sin²t
  - 'at 0°: 0² + 1² = 1'
- - "1 + tan²t = sec²t"
  - divide the first row by cos²t
  - cos t ≠ 0 (not 90°, 270°, ...)
  - tan²t = sec²t − 1
  - 'at 0°: 1 + 0² = 1²'
- - "1 + cot²t = csc²t"
  - divide the first row by sin²t
  - sin t ≠ 0 (not 0°, 180°, ...)
  - cot²t = csc²t − 1
  - 'at 90°: 1 + 0² = 1²'
```

## Worked example

```quarry-example
title: 'Divide by cos²t: the tangent and secant identity'
q: Start from sin²t + cos²t = 1. Divide by cos²t to get an identity that uses tangent and secant, and say for which angles it holds.
steps:
- do: 'Say what it asks: turn the sine and cosine identity into one written with tangent, secant and numbers only, and list the angles the new identity must leave out.'
  because: Tangent and secant both have cos t on the bottom, which is why dividing by cos²t is the move that reaches them.
- do: 'Write the starting identity: sin²t + cos²t = 1.'
  because: It holds for every angle, from the point (cos t, sin t) on the unit circle.
- do: 'Find the angles to leave out by setting cos t = 0. On the unit circle x = 0 only at the top point (0, 1) and the bottom point (0, −1), that is at t = 90° and t = 270°, and at every angle that ends at those points (90° plus any multiple of 180°). Plug one in: cos 90° = 0, so cos²90° = 0.'
  because: We are about to divide by cos²t, and dividing by 0 has no answer. This step finds the angles where the division is impossible, so we can throw them out first.
- do: 'For every other angle, divide both sides by cos²t: [[sin²t + cos²t|cos²t]] = [[1|cos²t]].'
  because: Dividing both sides of a true equation by the same nonzero amount keeps it true. The 1 on the right gets divided too.
- do: 'Split the left side: [[sin²t|cos²t]] + [[cos²t|cos²t]] = [[1|cos²t]].'
  because: 'A fraction whose top is a sum splits into one fraction per term over the same bottom: adding fractions with a common denominator, run backwards.'
- do: 'Rename the first fraction: [[sin²t|cos²t]] = ([[sin t|cos t]])² = tan²t.'
  because: Squaring a fraction squares its top and its bottom, and tan t = [[sin t|cos t]] is the quotient identity.
- do: 'Rename the second fraction: [[cos²t|cos²t]] = 1.'
  because: Any amount other than 0 divided by itself is 1, and step 3 made sure cos²t is not 0.
- do: 'Rename the right side: [[1|cos²t]] = ([[1|cos t]])² = sec²t.'
  because: "1² = 1, so [[1|cos²t]] is the square of [[1|cos t]], and sec t = [[1|cos t]] is the reciprocal identity."
- do: 'Put the pieces together: tan²t + 1 = sec²t, usually written 1 + tan²t = sec²t.'
  because: Adding in either order gives the same sum.
a: "1 + tan²t = sec²t\nIt holds for every angle t with cos t ≠ 0: every angle except 90°, 270° and the other angles that end at the top or bottom of the circle (90° plus any multiple of 180°, or [[π|2]] plus any multiple of π in radians)."
check: 'Test two angles where it should hold. At t = 60°: tan 60° = √{3}, so 1 + tan²60° = 1 + 3 = 4; cos 60° = [[1|2]], so sec 60° = 1 ÷ [[1|2]] = 2 and sec²60° = 4. At t = 135°: tan 135° = [[√{2}|2]] ÷ (−[[√{2}|2]]) = −1, so the left side is 1 + 1 = 2; cos²135° = (−[[√{2}|2]])² = [[1|2]], so sec²135° = 1 ÷ [[1|2]] = 2. Both sides agree each time. Test angles can never prove an identity, but a slip in the steps would almost always show up here; the proof is the chain of steps above.'
visuals:
- kind: note
  params:
    lines:
    - sin²t + cos²t = 1
    - ÷ cos²t, every term, the 1 too
    - '[[sin²t|cos²t]] + [[cos²t|cos²t]] = [[1|cos²t]]'
    - tan²t + 1 = sec²t
    - 'not where cos t = 0: 90°, 270°, ...'
  caption: 'Each line comes from the one above it: divide every term, split, rename.'
- kind: unit_circle
  params:
    deg: 90
    coords: true
  caption: At 90° the point is (0, 1), so cos 90° = 0 and dividing by cos²t is impossible there.
id: trigonometry/trigonometric-identities/the-pythagorean-identities-from-the-unit-circle/example
```

## The trap

Keeping only the positive square root. A Pythagorean identity gives the size of the missing value, not its sign. With sin t = [[3|5]] and t in quadrant II, cos²t = 1 − [[9|25]] = [[16|25]], so cos t is [[4|5]] or −[[4|5]]; in quadrant II the point sits left of the y-axis, so cos t = −[[4|5]]. After every square root, write both signs and let the quadrant choose.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: Draw the unit circle and the point P at angle t. Drop a line from P straight to the x-axis. That makes a right triangle. The flat leg is as long as the size of cos t, the upright leg is as long as the size of sin t, and the slanted side is the radius, 1. The Pythagorean theorem on that triangle gives cos²t + sin²t = 1. In quadrants II, III and IV a leg points the negative way, but squaring removes the minus sign, so the result is the same.
  visual:
    kind: unit_circle
    params:
      deg: 210
      coords: true
    caption: At 210° both legs point the negative way, yet their squares, [[3|4]] and [[1|4]], still add to 1.
- label: As a story
  text: 'A dog is tied to a post with a leash 1 meter long and runs around with the leash tight. At each moment you say where it is with two numbers: meters east of the post (negative if it is west) and meters north (negative if it is south). Both numbers keep changing, but the leash does not. So (east)² + (north)² = 1² at every moment. Call the leash''s angle t: then east is cos t and north is sin t.'
- label: With small numbers
  text: 'At 0°: cos 0° = 1 and sin 0° = 0, and 1² + 0² = 1. At 30°: ([[√{3}|2]])² + ([[1|2]])² = [[3|4]] + [[1|4]] = 1. At 45°: ([[√{2}|2]])² + ([[√{2}|2]])² = [[1|2]] + [[1|2]] = 1. At 120°: (−[[1|2]])² + ([[√{3}|2]])² = [[1|4]] + [[3|4]] = 1. The two squares always share out exactly 1: when one grows, the other shrinks by the same amount.'
- label: Why it must be true
  text: 'Every point (x, y) on the unit circle obeys x² + y² = 1, because it sits 1 unit from the center. The point at angle t is (cos t, sin t): that is what cosine and sine mean on the unit circle. Put cos t in for x and sin t in for y, and the circle''s equation becomes cos²t + sin²t = 1. The other two forms follow by dividing every term by cos²t or by sin²t, which is allowed wherever that amount is not 0.'
- label: As a rule of thumb
  text: 'Memorize one, rebuild two. The parent is sin²t + cos²t = 1. Divide every term by cos²t for the tangent and secant identity, and by sin²t for the cotangent and cosecant identity. Co goes with co. The square that stands alone, sec²t or csc²t, is the big one: it equals 1 plus a square, so it is never below 1.'
  visual:
    kind: note
    params:
      lines:
      - sin²t + cos²t = 1
      - '÷ cos²t: 1 + tan²t = sec²t'
      - '÷ sin²t: 1 + cot²t = csc²t'
      - co goes with co
    caption: One identity to know cold and two you rebuild by dividing.
```

## Ways to say and write it

```quarry-forms
words: 'Say it: sine squared t plus cosine squared t equals one.'
sentence: For every angle t, the square of sin t plus the square of cos t is exactly 1.
math:
- sin²t + cos²t = 1
- (sin t)² + (cos t)² = 1
- x² + y² = 1 at the point (cos t, sin t)
- sin²t = 1 − cos²t
- cos²t = 1 − sin²t
- "1 + tan²t = sec²t, where cos t ≠ 0"
- "1 + cot²t = csc²t, where sin t ≠ 0"
analogy: 'A dog on a leash 1 meter long: however it runs, (meters east)² + (meters north)² = 1², because the leash never changes length.'
visual:
  kind: triangle
  params:
    hi:
    - opp
    - adj
    labels:
      opp: sin t
      adj: cos t
      hyp: "1"
  caption: 'Drawn for an angle in quadrant I, where sin t and cos t are positive lengths: the legs cos t and sin t, squared and added, equal the slanted side 1, squared. The identity holds at every angle, because squaring removes any minus sign.'
```

## Strategy

```quarry-strategy
title: Finding one trigonometric value from another
steps:
- Say what you know, what you want, and which quadrant t is in.
- 'Pick the Pythagorean identity that holds both functions: sine with cosine, tangent with secant, cotangent with cosecant.'
- 'Put the known value in and square it: top, bottom and sign.'
- Get the unknown square alone by adding or subtracting the same amount on both sides.
- Take the square root and write both answers, the positive one and the negative one.
- Let the quadrant choose the sign, then put the values back into the identity to check.
flow:
- ask: Are the two functions sine and cosine?
  "yes": Use sin²t + cos²t = 1.
  "no": Go on.
- ask: Are they tangent and secant?
  "yes": Use 1 + tan²t = sec²t.
  "no": Go on.
- ask: Are they cotangent and cosecant?
  "yes": Use 1 + cot²t = csc²t.
  "no": 'They are not a Pythagorean pair. Go through sine and cosine: turn what you know into sin t or cos t (for example cos t = [[1|sec t]]), find the other with sin²t + cos²t = 1, then build the one you want with a reciprocal identity or a quotient identity.'
- ask: Does the problem give the quadrant, or the sign of the value you want?
  "yes": Keep the sign it allows. Sine and cosecant share a sign, cosine and secant share a sign, tangent and cotangent share a sign.
  "no": Use any other fact the problem gives to settle the sign. If nothing settles it, give both answers, the positive one and the negative one.
```

## Going further

```quarry-parts
- title: 'sin²t + cos²t = 1: the parent'
  plain: This is the identity the other two grow from. The point on the unit circle at angle t has an east-west reading, cos t, and a north-south reading, sin t. Those readings are the legs of a right triangle whose slanted side, the hypotenuse, is the radius, 1. The Pythagorean theorem says leg² + leg² = hypotenuse², so cos²t + sin²t = 1. A west or south reading is negative, but a square is never negative, so the rule works in all four quadrants.
  facts:
  - 'Formula: sin²t + cos²t = 1'
  - 'Where it comes from: the point (cos t, sin t) on the circle x² + y² = 1'
  - 'Holds for: every angle t, because sine and cosine exist at every angle'
  - 'Rearranged: sin²t = 1 − cos²t and cos²t = 1 − sin²t'
  - 'Size limit: neither square is ever more than 1, because the other square is never negative'
  - 'Quick check at 0°: sin 0° = 0 and cos 0° = 1, so 0² + 1² = 1'
  visual:
    kind: unit_circle
    params:
      deg: 120
      coords: true
    caption: At 120° the cos t leg points left, so cos 120° = −[[1|2]], but its square [[1|4]] plus sin²120° = [[3|4]] still makes 1.
  example:
    title: Check the parent identity at 120°
    q: Check that sin²t + cos²t = 1 at t = 120°, using exact values.
    steps:
    - do: 'Say what it asks: find sin 120° and cos 120°, square each one, add, and see whether the total is 1.'
      because: Checking an identity at one angle means working out the left side and comparing it with the right side.
    - do: 'Find the values: 120° is in quadrant II with reference angle 180° − 120° = 60°, so sin 120° = [[√{3}|2]] and cos 120° = −[[1|2]].'
      because: The reference angle gives the size of each value; in quadrant II the point is above the x-axis (sine positive) and left of the y-axis (cosine negative).
    - do: 'Square each value: sin²120° = ([[√{3}|2]])² = [[3|4]] and cos²120° = (−[[1|2]])² = [[1|4]].'
      because: 'Square the top and the bottom: (√{3})² = 3 and 2² = 4. A negative times a negative is positive.'
    - do: 'Add: [[3|4]] + [[1|4]] = [[4|4]] = 1.'
      because: 'The bottoms match, so add the tops: 3 + 1 = 4, and four fourths make one whole.'
    a: sin²120° + cos²120° = [[3|4]] + [[1|4]] = 1
    check: 'With rounded decimals: sin 120° ≈ 0.866 and 0.866² ≈ 0.750; cos 120° = −0.5 and (−0.5)² = 0.25; 0.750 + 0.25 = 1.000.'
    id: trigonometry/trigonometric-identities/the-pythagorean-identities-from-the-unit-circle/parts/sin2t-cos2t-1-the-parent/example
  counter:
  - wrong: sin²30° + cos²60° = 1, since sine squared plus cosine squared is always 1.
    why: The identity needs the same angle in both terms. sin 30° = [[1|2]] and cos 60° = [[1|2]], so the sum is [[1|4]] + [[1|4]] = [[1|2]], not 1.
    right: 'Use one angle in both places: sin²30° + cos²30° = [[1|4]] + [[3|4]] = 1.'
  tips:
  - 'The rearranged forms say the same fact: sin²t = 1 − cos²t and cos²t = 1 − sin²t.'
  - 'A quick reality check: sin t = [[4|3]] is impossible, since ([[4|3]])² = [[16|9]] is already more than 1 and the other square cannot be negative.'
- title: "1 + tan²t = sec²t: divide by cos²t"
  plain: Take the parent triangle and enlarge it, like zooming a photo, until the cos t side is exactly 1 long. To do that you divide every side by cos t. The sin t side becomes [[sin t|cos t]], which is tan t, and the slanted side becomes [[1|cos t]], which is sec t. A zoomed right triangle is still a right triangle, so 1² + tan²t = sec²t. No zoom can turn a side of length 0 into a side of length 1, so this identity fails where cos t = 0.
  facts:
  - 'Formula: 1 + tan²t = sec²t'
  - 'Made by: dividing every term of sin²t + cos²t = 1 by cos²t'
  - 'Holds for: every angle with cos t ≠ 0, so not at 90° ([[π|2]]), 270° ([[3π|2]]) or any angle ending at the top or bottom of the circle'
  - 'Rearranged: tan²t = sec²t − 1 and sec²t − tan²t = 1'
  - 'Size: sec²t is 1 plus a square, so it is never less than 1'
  - 'Quick check at 0°: tan 0° = 0 and sec 0° = 1, so 1 + 0² = 1²'
  visual:
    kind: triangle
    params:
      hi:
      - opp
      - hyp
      labels:
        opp: tan t
        adj: "1"
        hyp: sec t
    caption: The parent triangle with every side divided by cos t has legs 1 and tan t and slanted side sec t (drawn for quadrant I; the algebra covers every angle with cos t ≠ 0).
  example:
    title: Tangent to secant
    q: tan t = [[3|4]] and t is in quadrant I. Find sec t.
    steps:
    - do: 'Say what it asks: you know the tangent; find the secant of the same angle. Tangent and secant sit together in 1 + tan²t = sec²t.'
      because: Pick the identity that holds the value you have and the one you want.
    - do: 'Put in the known value: 1 + ([[3|4]])² = sec²t, so 1 + [[9|16]] = sec²t.'
      because: 'tan²t means (tan t)²; square the top and the bottom: 3² = 9 and 4² = 16.'
    - do: 'Add: [[16|16]] + [[9|16]] = [[25|16]], so sec²t = [[25|16]].'
      because: Write 1 as [[16|16]] to share the bottom; 16 + 9 = 25.
    - do: 'Take the square root: sec t = [[5|4]] or sec t = −[[5|4]]. Plug back: both square to [[25|16]].'
      because: "5² = 25 and 4² = 16, and a negative squared is positive."
    - do: 'Choose the sign: sec t = [[1|cos t]] has the same sign as cos t, and cos t is positive in quadrant I. So sec t = [[5|4]].'
      because: The quadrant, not the identity, decides the sign.
    a: sec t = [[5|4]]
    check: Go back to sine and cosine. Flip sec t to get cos t = 1 ÷ [[5|4]] = [[4|5]], and sin t = tan t × cos t = [[3|4]] × [[4|5]] = [[3|5]]. Then sin²t + cos²t = [[9|25]] + [[16|25]] = [[25|25]] = 1, as the parent identity requires.
    id: trigonometry/trigonometric-identities/the-pythagorean-identities-from-the-unit-circle/parts/1-tan2t-sec2t-divide-by-cos2t/example
  counter:
  - wrong: Using 1 + tan²t = sec²t at t = 90°.
    why: cos 90° = 0, so tan 90° = [[sin 90°|cos 90°]] and sec 90° = [[1|cos 90°]] both ask you to divide by 0. Neither side has a value there, so the identity makes no claim at 90°.
    right: Use it only where cos t ≠ 0, for example at 0°, 45° or 120°.
  tips:
  - 'Memory device, co goes with co: tangent and secant have no co, so they share an identity.'
  - 'Check at 0°: tan 0° = 0 and sec 0° = 1, so the identity reads 1 + 0 = 1.'
- title: "1 + cot²t = csc²t: divide by sin²t"
  plain: 'Same trick, other leg. Enlarge the parent triangle until the sin t side is exactly 1 long: divide every side by sin t. The cos t side becomes [[cos t|sin t]], which is cot t, and the slanted side becomes [[1|sin t]], which is csc t. The Pythagorean theorem on the zoomed triangle gives cot²t + 1² = csc²t, usually written 1 + cot²t = csc²t. This one fails where sin t = 0, at 0°, 180° and every angle ending on the x-axis.'
  facts:
  - 'Formula: 1 + cot²t = csc²t'
  - 'Made by: dividing every term of sin²t + cos²t = 1 by sin²t'
  - 'Holds for: every angle with sin t ≠ 0, so not at 0°, 180° (π) or any angle ending on the x-axis'
  - 'Rearranged: cot²t = csc²t − 1 and csc²t − cot²t = 1'
  - 'Size: csc²t is 1 plus a square, so it is never less than 1'
  - 'Quick check at 90°: cot 90° = 0 and csc 90° = 1, so 1 + 0² = 1²'
  visual:
    kind: triangle
    params:
      hi:
      - adj
      - hyp
      labels:
        opp: "1"
        adj: cot t
        hyp: csc t
    caption: The parent triangle with every side divided by sin t has legs cot t and 1 and slanted side csc t (drawn for quadrant I; the algebra covers every angle with sin t ≠ 0).
  example:
    title: 'Divide by sin²t: the cotangent and cosecant identity'
    q: Divide sin²t + cos²t = 1 by sin²t to get an identity that uses cotangent and cosecant, and say for which angles it holds.
    steps:
    - do: 'Say what it asks: rewrite the parent identity with cotangent, cosecant and numbers only, and list the angles to leave out.'
      because: Cotangent and cosecant both have sin t on the bottom, so dividing by sin²t is the move that reaches them.
    - do: 'Find the angles to leave out by setting sin t = 0. On the unit circle y = 0 only at (1, 0) and (−1, 0), that is at t = 0° and t = 180°, and at every angle ending there (any multiple of 180°). Plug one in: sin 180° = 0, so sin²180° = 0.'
      because: This finds the angles where dividing by sin²t would mean dividing by 0, so we throw them out before dividing.
    - do: 'For every other angle, divide both sides by sin²t: [[sin²t + cos²t|sin²t]] = [[1|sin²t]].'
      because: Dividing both sides of a true equation by the same nonzero amount keeps it true; the 1 on the right is divided too.
    - do: 'Split the left side: [[sin²t|sin²t]] + [[cos²t|sin²t]] = [[1|sin²t]].'
      because: A fraction whose top is a sum splits into one fraction per term over the same bottom.
    - do: 'Rename each piece: [[sin²t|sin²t]] = 1, [[cos²t|sin²t]] = ([[cos t|sin t]])² = cot²t, and [[1|sin²t]] = ([[1|sin t]])² = csc²t.'
      because: A nonzero amount over itself is 1; cot t = [[cos t|sin t]] is the quotient identity; csc t = [[1|sin t]] is the reciprocal identity; squaring a fraction squares its top and its bottom.
    - do: 'Put the pieces together: 1 + cot²t = csc²t.'
      because: Each piece was renamed and nothing else changed.
    a: "1 + cot²t = csc²t\nIt holds for every angle t with sin t ≠ 0: every angle except 0°, 180° and the other angles that end on the x-axis (any multiple of 180°, or any multiple of π in radians)."
    check: 'Test t = 30°: cos 30° = [[√{3}|2]] and sin 30° = [[1|2]], so cot 30° = [[√{3}|2]] ÷ [[1|2]] = [[√{3}|2]] × 2 = √{3}, and 1 + cot²30° = 1 + 3 = 4. Also csc 30° = 1 ÷ [[1|2]] = 2, so csc²30° = 4. The two sides agree.'
    id: trigonometry/trigonometric-identities/the-pythagorean-identities-from-the-unit-circle/parts/1-cot2t-csc2t-divide-by-sin2t/example
  counter:
  - wrong: Using 1 + cot²t = csc²t at t = 180°.
    why: sin 180° = 0, so cot 180° = [[cos 180°|sin 180°]] and csc 180° = [[1|sin 180°]] both ask you to divide by 0. Neither side has a value there.
    right: Use it only where sin t ≠ 0, for example at 30°, 90° or 150°.
  tips:
  - 'Memory device, co goes with co: cotangent and cosecant both start with co, so they share an identity.'
  - 'Check at 90°: cot 90° = [[0|1]] = 0 and csc 90° = [[1|1]] = 1, so the identity reads 1 + 0 = 1.'
```

## Common mistakes

```quarry-counter
- wrong: sin t + cos t = 1
  why: The identity adds the squares, not the values. At 45°, sin 45° + cos 45° = [[√{2}|2]] + [[√{2}|2]] = √{2} ≈ 1.41 (rounded), which is not 1.
  right: 'sin²t + cos²t = 1. At 45°: [[1|2]] + [[1|2]] = 1.'
- wrong: sin²t means sin(t²), the sine of the angle squared.
  why: The small 2 sits on the function's name, so it squares the function's output. sin²30° = (sin 30°)² = ([[1|2]])² = [[1|4]]; squaring the angle would instead ask for sin 900°, a different question.
  right: 'sin²t = (sin t)²: find sin t first, then square it.'
- wrong: Dividing sin²t + cos²t = 1 by cos²t and writing tan²t + 1 = 1.
  why: Only the left side was divided. The 1 on the right must be divided too, and 1 ÷ cos²t = sec²t. The wrong version would force tan²t = 0 at every angle, yet tan 45° = 1.
  right: tan²t + 1 = sec²t, usually written 1 + tan²t = sec²t.
- wrong: "1 + sec²t = tan²t"
  why: 'The 1 sits beside the wrong square. Test at 0°: tan 0° = 0 and sec 0° = 1, so the left side is 1 + 1 = 2 and the right side is 0. One failing angle is enough to show a claimed identity is false.'
  right: "1 + tan²t = sec²t. At 0°: 1 + 0 = 1 = (sec 0°)²."
- wrong: sin²t = 1 − cos²t, so sin t = 1 − cos t.
  why: 'A square root does not split across a minus sign. At 60°: sin 60° = [[√{3}|2]] ≈ 0.866 (rounded), but 1 − cos 60° = 1 − [[1|2]] = [[1|2]].'
  right: 'sin t = √{1 − cos²t} or sin t = −√{1 − cos²t}: subtract first, take the root last, and let the quadrant choose the sign.'
```

## Tips

- Know sin²t + cos²t = 1 cold: it is the only one of the three to memorize. The other two rebuild in about ten seconds by dividing every term by cos²t or by sin²t, so understand them and rebuild them when needed.
- Memory device, co goes with co: cotangent pairs with cosecant, and tangent (no co) pairs with secant (no co).
- The square that stands alone is the big one: sec²t = 1 + tan²t and csc²t = 1 + cot²t, so neither is ever less than 1.
- Forgot where the 1 goes? Test an angle where something is 0: at 0°, tan 0° = 0 and sec 0° = 1, and 1 + 0 = 1 fits only 1 + tan²t = sec²t.
- Undoing a square gives two candidates whenever the square is not 0: y² = [[16|25]] allows y = [[4|5]] and y = −[[4|5]]. Write both, then let the quadrant, or whatever else the problem says about the sign, choose.
- To check a value you found, put both values back into the identity you used, with exact fractions: for sine and cosine the two squares must add to exactly 1, for tangent and secant 1 + tan²t must equal sec²t, and for cotangent and cosecant 1 + cot²t must equal csc²t.

## Reminders

```quarry-remind
- skill: What an identity is
  text: An identity is true at every angle where both sides are defined; one test angle can show a claim false but never prove it true. sin t = [[1|2]] holds at 30° but fails at 0°, so it is an equation, not an identity.
- skill: The point on the unit circle
  text: 'The point at angle t is (cos t, sin t), and every point on the unit circle obeys x² + y² = 1: at 90° the point is (0, 1), and 0² + 1² = 1.'
- skill: Reciprocal and quotient identities
  text: 'From the previous lesson: tan t = [[sin t|cos t]], cot t = [[cos t|sin t]], sec t = [[1|cos t]], csc t = [[1|sin t]].'
- skill: What sin²t means
  text: 'sin²t is (sin t)², the value of sine, squared: if sin t = [[2|3]], then sin²t = [[4|9]].'
- skill: Squaring a fraction or a negative
  text: 'Square the top and the bottom, and the minus sign disappears: (−[[3|4]])² = [[9|16]].'
- skill: Subtracting a fraction from 1
  text: 'Write 1 over the same bottom first: 1 − [[9|25]] = [[25|25]] − [[9|25]] = [[16|25]].'
- skill: Square roots come in pairs
  text: x² = [[16|25]] has two answers, [[4|5]] and −[[4|5]], because both square to [[16|25]]. The sign √ by itself means only the one that is 0 or more.
- skill: Square root of a fraction
  text: 'Take the root of the top and of the bottom: the square root of [[16|25]] is [[4|5]], and the square root of [[5|9]] is [[√{5}|3]].'
- skill: Dividing both sides of an equation
  text: 'Divide every term on both sides by the same amount, as long as it is not 0: 4x + 8 = 12 becomes x + 2 = 3.'
- skill: Splitting a fraction whose top is a sum
  text: '[[a + b|c]] = [[a|c]] + [[b|c]]: [[6 + 9|3]] = [[6|3]] + [[9|3]] = 2 + 3 = 5, the same as [[15|3]] = 5.'
- skill: Dividing by a fraction
  text: 'Multiply by its flip: 1 ÷ [[5|4]] = [[4|5]], and [[3|5]] ÷ [[4|5]] = [[3|5]] × [[5|4]] = [[3|4]].'
- skill: Undoing a division
  text: 'Multiply both sides by the bottom: tan t = [[sin t|cos t]] gives sin t = tan t × cos t, the way 3 = [[6|2]] gives 6 = 3 × 2.'
- skill: Signs by quadrant
  text: 'All Students Take Calculus: quadrant I all positive, II sine, III tangent, IV cosine (each with its reciprocal). At 120°, in quadrant II, sin is positive and cos is negative.'
- skill: Reference angle
  text: 'The angle back to the x-axis gives each value''s size: for 120° it is 180° − 120° = 60°, so sin 120° has the same size as sin 60°, [[√{3}|2]].'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: check the parent at 45°'
  q: Check that sin²t + cos²t = 1 at t = 45°.
  steps:
  - do: 'Say what it asks: find sin 45° and cos 45°, square each one, add, and see whether the total is 1.'
    because: Checking at one angle means working out the left side and comparing it with 1.
  - do: 'Read the values: sin 45° = [[√{2}|2]] and cos 45° = [[√{2}|2]].'
    because: At 45° the point sits exactly halfway between the two axes, so its two readings are equal; these are the special values for 45°.
  - do: 'Square each one: ([[√{2}|2]])² = [[2|4]] = [[1|2]].'
    because: 'Square the top and the bottom: (√{2})² = 2 and 2² = 4; then [[2|4]] reduces to [[1|2]].'
  - do: 'Add: [[1|2]] + [[1|2]] = 1.'
    because: Two halves make one whole.
  a: sin²45° + cos²45° = [[1|2]] + [[1|2]] = 1
  check: 'With rounded decimals: [[√{2}|2]] ≈ 0.7071, and 0.7071² ≈ 0.5000; 0.5000 + 0.5000 = 1.0000.'
  visual:
    kind: explorer
    name: unit-circle
    params:
      deg: 45
    caption: 'Pick 45°, then other angles: square the cos and sin you read and add them, and the total is 1 every time.'
  id: trigonometry/trigonometric-identities/the-pythagorean-identities-from-the-unit-circle/ladder/rung-1-check-the-parent-at-45
- title: 'Rung 2: sine from cosine in quadrant I'
  q: cos t = [[20|29]] and t is in quadrant I. Find sin t.
  steps:
  - do: 'Say what it asks: you know the cosine; find the sine of the same angle. Sine and cosine sit together in sin²t + cos²t = 1.'
    because: Choose the identity that holds both the value you have and the one you want.
  - do: 'Put in the known value: sin²t + ([[20|29]])² = 1, so sin²t + [[400|841]] = 1.'
    because: 'cos²t means (cos t)²; square the top and the bottom: 20² = 400 and 29² = 841.'
  - do: 'Get sin²t alone: sin²t = 1 − [[400|841]] = [[841|841]] − [[400|841]] = [[441|841]].'
    because: Subtracting [[400|841]] from both sides keeps the equation true, and writing 1 as [[841|841]] gives a common bottom. This finds the size of the square, so a root can come next.
  - do: 'Take the square root: sin t = [[21|29]] or sin t = −[[21|29]]. Plug back: ([[21|29]])² = [[441|841]] and (−[[21|29]])² = [[441|841]].'
    because: Two numbers square to [[441|841]], one positive and one negative; the root of 441 is 21, since 21 · 21 = 441, and the root of 841 is 29.
  - do: 'Choose the sign: in quadrant I every value is positive, so sin t = [[21|29]].'
    because: The quadrant, not the identity, decides the sign.
  a: sin t = [[21|29]]
  check: 'Put both values back: ([[21|29]])² + ([[20|29]])² = [[441|841]] + [[400|841]] = [[841|841]] = 1. A second way: a right triangle with legs 20 and 21 has slanted side 29, since 400 + 441 = 841 = 29²; divide every side by 29 and the legs are [[20|29]] and [[21|29]] with slanted side 1.'
  visual:
    kind: point_r
    params:
      x: 20
      "y": 21
    caption: The point (20, 21) is 29 from the center; divide both readings by 29 and it lands on the unit circle at ([[20|29]], [[21|29]]).
  id: trigonometry/trigonometric-identities/the-pythagorean-identities-from-the-unit-circle/ladder/rung-2-sine-from-cosine-in-quadrant-i
- title: 'Rung 3: the sign comes from the quadrant'
  q: sin t = [[5|13]] and t is in quadrant II. Find cos t.
  steps:
  - do: 'Say what it asks: you know the sine; find the cosine of the same angle, with the sign quadrant II allows.'
    because: Sine and cosine sit together in sin²t + cos²t = 1.
  - do: 'Put in the known value: ([[5|13]])² + cos²t = 1, so [[25|169]] + cos²t = 1.'
    because: 'Square the top and the bottom: 5² = 25 and 13² = 169.'
  - do: 'Get cos²t alone: cos²t = [[169|169]] − [[25|169]] = [[144|169]].'
    because: Subtract [[25|169]] from both sides, writing 1 as [[169|169]] to share the bottom; 169 − 25 = 144.
  - do: 'Take the square root: cos t = [[12|13]] or cos t = −[[12|13]]. Plug back: both square to [[144|169]].'
    because: "12² = 144 and 13² = 169, and a negative squared is positive."
  - do: 'Choose the sign: in quadrant II the point is left of the y-axis, so its x reading, cos t, is negative. cos t = −[[12|13]].'
    because: 'All Students Take Calculus: in quadrant II only sine (with its reciprocal) is positive.'
  a: cos t = −[[12|13]]
  check: 'Put both values back: [[25|169]] + (−[[12|13]])² = [[25|169]] + [[144|169]] = [[169|169]] = 1. Sign check: sine positive with cosine negative is the quadrant II pattern.'
  visual:
    kind: point_r
    params:
      x: -12
      "y": 5
    caption: In quadrant II the point sits left of the y-axis, so its x reading, cos t, is negative.
  id: trigonometry/trigonometric-identities/the-pythagorean-identities-from-the-unit-circle/ladder/rung-3-the-sign-comes-from-the-quadrant
- title: 'Rung 4: a root that does not come out whole'
  q: cos t = −[[2|3]] and t is in quadrant III. Find sin t.
  steps:
  - do: 'Say what it asks: you know the cosine; find the sine of the same angle, with the sign quadrant III allows.'
    because: Sine and cosine sit together in sin²t + cos²t = 1.
  - do: 'Put in the known value: sin²t + (−[[2|3]])² = 1, so sin²t + [[4|9]] = 1.'
    because: 'Square the whole value, sign included: (−2)² = 4 and 3² = 9, and the minus sign is gone.'
  - do: 'Get sin²t alone: sin²t = [[9|9]] − [[4|9]] = [[5|9]].'
    because: Subtract [[4|9]] from both sides, writing 1 as [[9|9]] to share the bottom.
  - do: 'Take the square root: sin t = [[√{5}|3]] or sin t = −[[√{5}|3]]. Plug back: ([[√{5}|3]])² = [[5|9]].'
    because: The root of a fraction is the root of the top over the root of the bottom, and the root of 9 is 3. No whole number squares to 5, so √{5} stays as it is.
  - do: 'Choose the sign: in quadrant III the point is below the x-axis, so its y reading, sin t, is negative. sin t = −[[√{5}|3]].'
    because: In quadrant III only tangent (with its reciprocal) is positive.
  a: sin t = −[[√{5}|3]]
  check: 'Put both values back: (−[[√{5}|3]])² + (−[[2|3]])² = [[5|9]] + [[4|9]] = [[9|9]] = 1. With rounded decimals: sin t ≈ −0.745 and cos t ≈ −0.667, and 0.745² + 0.667² ≈ 0.555 + 0.445 = 1.000.'
  visual:
    kind: quadrants
    params: {}
    caption: In quadrant III sine and cosine are both negative; only tangent and its reciprocal, cotangent, are positive.
  id: trigonometry/trigonometric-identities/the-pythagorean-identities-from-the-unit-circle/ladder/rung-4-a-root-that-does-not-come-out-whole
- title: 'Rung 5: tangent to secant in quadrant IV'
  q: tan t = −[[8|15]] and t is in quadrant IV. Find sec t.
  steps:
  - do: 'Say what it asks: you know the tangent; find the secant of the same angle. Tangent and secant sit together in 1 + tan²t = sec²t.'
    because: 'Co goes with co: the pair without co shares an identity.'
  - do: 'Put in the known value: 1 + (−[[8|15]])² = sec²t, so 1 + [[64|225]] = sec²t.'
    because: 'Square the top, the bottom and the sign: 8² = 64 and 15² = 225, and the minus sign is gone.'
  - do: 'Add: [[225|225]] + [[64|225]] = [[289|225]], so sec²t = [[289|225]].'
    because: Write 1 as [[225|225]] to share the bottom; 225 + 64 = 289.
  - do: 'Take the square root: sec t = [[17|15]] or sec t = −[[17|15]]. Plug back: 17² = 289 and 15² = 225, so both square to [[289|225]].'
    because: A positive number has a positive and a negative square root.
  - do: 'Choose the sign: sec t = [[1|cos t]] has the same sign as cos t, and cosine is positive in quadrant IV. So sec t = [[17|15]].'
    because: In quadrant IV the point is right of the y-axis, so cos t > 0.
  a: sec t = [[17|15]]
  check: 'Go back to sine and cosine: cos t = 1 ÷ [[17|15]] = [[15|17]], and sin t = tan t × cos t = −[[8|15]] × [[15|17]] = −[[8|17]], negative as quadrant IV requires. Then sin²t + cos²t = [[64|289]] + [[225|289]] = [[289|289]] = 1.'
  visual:
    kind: point_r
    params:
      x: 15
      "y": -8
    caption: 'In quadrant IV the point is right of the y-axis and below the x-axis: cosine and secant positive, sine and tangent negative.'
  id: trigonometry/trigonometric-identities/the-pythagorean-identities-from-the-unit-circle/ladder/rung-5-tangent-to-secant-in-quadrant-iv
- title: 'Rung 6: cosecant to cotangent with the rearranged form'
  q: csc t = 2 and t is in quadrant II. Find cot t.
  steps:
  - do: 'Say what it asks: you know the cosecant; find the cotangent of the same angle. Cotangent and cosecant sit together in 1 + cot²t = csc²t.'
    because: Co goes with co.
  - do: 'Put in the known value: 1 + cot²t = 2² = 4.'
    because: csc²t means (csc t)², and 2² = 4.
  - do: 'Get cot²t alone: cot²t = 4 − 1 = 3.'
    because: Subtracting 1 from both sides keeps the equation true; this is the rearranged form cot²t = csc²t − 1.
  - do: 'Take the square root: cot t = √{3} or cot t = −√{3}. Plug back: (√{3})² = 3 and (−√{3})² = 3.'
    because: No whole number squares to 3, so √{3} stays as it is.
  - do: 'Choose the sign: cot t = [[cos t|sin t]], and in quadrant II cos t is negative while sin t is positive, so the fraction is negative. cot t = −√{3}.'
    because: A negative divided by a positive is negative.
  a: cot t = −√{3}
  check: 'Find the angle itself: csc t = 2 means sin t = [[1|2]], and in quadrant II that angle is 150°. There cos 150° = −[[√{3}|2]], so cot 150° = −[[√{3}|2]] ÷ [[1|2]] = −[[√{3}|2]] × 2 = −√{3}. Same answer.'
  visual:
    kind: unit_circle
    params:
      deg: 150
      coords: true
    caption: At 150° the point has sin = [[1|2]], so csc = 2, and a negative cos, which makes cot negative.
  id: trigonometry/trigonometric-identities/the-pythagorean-identities-from-the-unit-circle/ladder/rung-6-cosecant-to-cotangent-with-the-rearranged-form
- title: 'Rung 7: one value, then three more'
  q: sin t = −[[7|25]] and t is in quadrant III. Find cos t, tan t and sec t, then test them in 1 + tan²t = sec²t.
  steps:
  - do: 'Say what it asks: start from the sine, find the cosine with the parent identity, build tangent and secant from sine and cosine, and finally test the tangent and secant identity.'
    because: Each new value is built from values already found, so the order matters.
  - do: 'Find cos²t: (−[[7|25]])² + cos²t = 1, so cos²t = [[625|625]] − [[49|625]] = [[576|625]].'
    because: "7² = 49 and 25² = 625; subtract [[49|625]] from both sides, writing 1 as [[625|625]]."
  - do: 'Take the root and pick the sign: cos t = [[24|25]] or cos t = −[[24|25]]; in quadrant III cosine is negative, so cos t = −[[24|25]]. Plug back: (−[[24|25]])² = [[576|625]].'
    because: "24² = 576 and 25² = 625; in quadrant III the point is left of the y-axis."
  - do: Find tan t = [[sin t|cos t]] = −[[7|25]] ÷ (−[[24|25]]) = [[7|25]] × [[25|24]] = [[7|24]].
    because: This is the quotient identity. Dividing by a fraction means multiplying by its flip, and a negative divided by a negative is positive.
  - do: Find sec t = [[1|cos t]] = 1 ÷ (−[[24|25]]) = −[[25|24]].
    because: This is the reciprocal identity; 1 divided by a fraction is that fraction flipped.
  - do: 'Test 1 + tan²t = sec²t. Left side: 1 + ([[7|24]])² = [[576|576]] + [[49|576]] = [[625|576]]. Right side: (−[[25|24]])² = [[625|576]].'
    because: "7² = 49, 24² = 576 and 25² = 625, so the two sides match."
  a: |-
    cos t = −[[24|25]]
    tan t = [[7|24]]
    sec t = −[[25|24]]
  check: 'Signs: in quadrant III tangent is positive while sine, cosine and secant are negative, which is what we found. Sizes: a right triangle with legs 7 and 24 has slanted side 25, since 49 + 576 = 625 = 25².'
  visual:
    kind: point_r
    params:
      x: -24
      "y": -7
    caption: The point (−24, −7) is 25 from the center with both readings negative, so the angle is in quadrant III.
  id: trigonometry/trigonometric-identities/the-pythagorean-identities-from-the-unit-circle/ladder/rung-7-one-value-then-three-more
```

## Flash cards

```quarry-flash
- id: trigonometry/trigonometric-identities/the-pythagorean-identities-from-the-unit-circle/flash/why-does-the-pythagorean-identity-sin2t
  q: Why does the Pythagorean identity sin²t + cos²t = 1 hold for every angle t?
  a: |-
    The point for angle t on the unit circle is (cos t, sin t), and it always sits 1 unit from the center, like a dog at the end of a tight leash 1 meter long. The walk east, cos t, and the walk north, sin t, are the two short sides of a right triangle with the leash as the long side, so cos²t + sin²t = 1² = 1.
    Squaring makes a walk west or south positive, so the equation holds in every quadrant.
- id: trigonometry/trigonometric-identities/the-pythagorean-identities-from-the-unit-circle/flash/starting-from-sin2t-cos2t
  q: Starting from sin²t + cos²t = 1, how do you reach the other two Pythagorean identities, and which angles does each one leave out?
  a: |-
    Divide every term, the 1 included, by cos²t to get 1 + tan²t = sec²t. This leaves out every angle where cos t = 0, such as 90° and 270°.
    Divide every term, the 1 included, by sin²t to get 1 + cot²t = csc²t. This leaves out every angle where sin t = 0, such as 0° and 180°.
    Those angles are thrown out because you cannot divide by 0.
- id: trigonometry/trigonometric-identities/the-pythagorean-identities-from-the-unit-circle/flash/if-cos-t-5-13-and
  q: If cos t = [[5|13]] and t is in quadrant IV, what is sin t?
  a: |-
    sin t = −[[12|13]].
    From sin²t + cos²t = 1, sin²t = 1 − [[25|169]] = [[144|169]], so sin t is [[12|13]] or −[[12|13]].
    In quadrant IV the point sits below the x-axis, a walk south, so sin t is negative.
- id: trigonometry/trigonometric-identities/the-pythagorean-identities-from-the-unit-circle/flash/what-does-each-side-of-1
  q: What does each side of 1 + cot²t = csc²t equal at t = 30°?
  a: |-
    Each side equals 4.
    sin 30° = [[1|2]] and cos 30° = [[√{3}|2]], so cot 30° = [[√{3}|2]] ÷ [[1|2]] = √{3} and csc 30° = 1 ÷ [[1|2]] = 2.
    Left side: 1 + (√{3})² = 1 + 3 = 4. Right side: 2² = 4.
```
