---
id: "5ef171cc-3832-56fb-8bd2-6618687367b1"
slug: overview
title: Solving right triangles
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/solving-right-triangles
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - a-side-from-an-angle-and-a-side
  - an-angle-from-two-sides
  - solving-a-whole-right-triangle
  - angles-of-elevation-and-depression
---

# Solving right triangles

## The story

This unit puts sine, cosine and tangent and their inverses to work on right triangles. It finds a side from an angle and a side, an angle from two sides with the inverse keys, every part of a triangle from two sides or from a side and an acute angle, and heights and distances from angles of elevation and depression.

## In picture-book words

```quarry-eli5
text: |-
  You want the height of a flagpole and you cannot climb it. Walk 20 steps away, look up at its top and measure the angle your line of sight makes with the level line at your eyes. That level line, the part of the pole above your eye level and your line of sight make a right triangle, and the angle and the 20 steps decide its shape and size. **Solving the triangle** gives the height above your eyes; add your eye height and you have the pole, without a ladder.

  Most problems in this unit work that way: a right triangle with two sides, or a side and an acute angle, known, which is enough to solve it, and the ratios sine, cosine and tangent to find the rest.
visual:
  kind: triangle
  params:
    hi:
    - opp
    - adj
    labels:
      opp: height above the eyes
      adj: "20 steps at eye level"
      hyp: line of sight
  caption: The level distance at eye level is adjacent to the angle, the pole above eye level is opposite it, and the line of sight is the hypotenuse.
```

## The plan

```quarry-plan
know:
- 'In a right triangle with acute angle θ: sin θ = [[opposite|hypotenuse]], cos θ = [[adjacent|hypotenuse]], tan θ = [[opposite|adjacent]].'
- An inverse key (sin^{−1}, cos^{−1}, tan^{−1}) turns a ratio of two sides into the acute angle.
- The acute angles of a right triangle add to 90°, and a² + b² = c².
- Angles of elevation and depression are measured from the horizontal, and the depression from above equals the elevation from below.
rebuild:
- Which ratio to use. Do not memorize a table of cases. Rebuild it by naming the two sides in play, the known one and the wanted one, from the angle.
- Why depression equals elevation. Rebuild it from two parallel level lines cut by the line of sight.
sheet:
- 'SOH CAH TOA: sin = [[opp|hyp]], cos = [[adj|hyp]], tan = [[opp|adj]].'
- 'Unknown side on top: multiply; on the bottom: divide.'
- 'Angle from sides: sin^{−1}, cos^{−1} or tan^{−1} of the ratio, degree mode.'
- A + B = 90°; a² + b² = c².
devices:
- SOH CAH TOA.
- Name the two sides in play.
- Up or down from the horizontal.
```

## Refreshers

```quarry-refresh
title: The three ratios of an acute angle
plain: 'In a right triangle, label the sides from an acute angle θ: the **hypotenuse** is across from the right angle, the **opposite** side is across from θ, and the **adjacent** side is the leg next to θ. Then sin θ = [[opposite|hypotenuse]], cos θ = [[adjacent|hypotenuse]] and tan θ = [[opposite|adjacent]], like three ways of comparing the same triangle''s sides.'
why: Right triangles with the same acute angle are similar, so these ratios depend on θ alone, not on the triangle's size.
steps:
- 'The problem: a right triangle has sides 3, 4 and 5, with 3 opposite θ. Find sin θ, cos θ and tan θ.'
- The hypotenuse is 5, the longest side, across from the right angle; the adjacent side is 4.
- sin θ = [[3|5]] = 0.6, cos θ = [[4|5]] = 0.8, tan θ = [[3|4]] = 0.75.
- 'Check: 5 · 0.6 = 3, the side opposite θ; 5 · 0.8 = 4, the adjacent side; and 4 · 0.75 = 3.'
tryit:
- q: Sides 5, 12 and 13, with 5 opposite θ. What is cos θ?
  a: '[[12|13]], adjacent over hypotenuse.'
  id: trigonometry/solving-right-triangles/refresh/the-three-ratios-of-an-acute-angle/try/sides-5-12-and-13-with
- q: Sides 8, 15 and 17, with 8 opposite θ. What is tan θ?
  a: '[[8|15]], opposite over adjacent.'
  id: trigonometry/solving-right-triangles/refresh/the-three-ratios-of-an-acute-angle/try/sides-8-15-and-17-with
counter:
- wrong: In a 3, 4, 5 triangle with 3 opposite θ, sin θ = [[3|4]].
  why: '[[3|4]] is opposite over adjacent, the tangent.'
  right: sin θ = [[3|5]].
tips:
- 'Hypotenuse: across from the right angle.'
- Opposite and adjacent depend on θ.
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
  caption: 'Sides 3, 4 and 5: the 3 is opposite θ and the 5 is the hypotenuse.'
id: trigonometry/solving-right-triangles/refresh/the-three-ratios-of-an-acute-angle
```

```quarry-refresh
title: The inverse keys
plain: For −1 ≤ x ≤ 1, sin^{−1} x is the angle from −90° to 90° whose sine is x and cos^{−1} x is the angle from 0° to 180° whose cosine is x; for any x, tan^{−1} x is the angle strictly between −90° and 90° whose tangent is x. For 0 < x < 1, sin^{−1} and cos^{−1} give acute angles, and for x > 0 so does tan^{−1}. On a calculator they are usually the second function of the sin, cos and tan keys, like the reverse gear of the same car.
why: Each inverse key undoes its function on a range where that function takes each value once, so it returns one angle for each allowed ratio.
steps:
- 'The problem: find the acute angle θ with tan θ = 1 and the acute angle with sin θ = 0.5.'
- tan^{−1}(1) = 45°, because tan 45° = 1.
- sin^{−1}(0.5) = 30°, because sin 30° = 0.5.
- 'Check: both answers lie between 0° and 90°, and tan 45° = 1 and sin 30° = 0.5.'
tryit:
- q: Find cos^{−1}(0.5) in degrees.
  a: "60°, because cos 60° = 0.5."
  id: trigonometry/solving-right-triangles/refresh/the-inverse-keys/try/find-cos-1-0-5-in-degrees
- q: Find sin^{−1}(1) in degrees.
  a: "90°, because sin 90° = 1."
  id: trigonometry/solving-right-triangles/refresh/the-inverse-keys/try/find-sin-1-1-in-degrees
counter:
- wrong: sin^{−1}(0.5) = [[1|sin 0.5]].
  why: The −1 names the inverse function; it is not a power.
  right: sin^{−1}(0.5) = 30°.
tips:
- 'Inverse key: ratio in, angle out.'
- Degree mode for degrees.
visual:
  kind: note
  params:
    lines:
    - tan^{−1}(1) = 45°
    - sin^{−1}(0.5) = 30°
    - cos^{−1}(0.5) = 60°
  caption: Ratio in, angle out
id: trigonometry/solving-right-triangles/refresh/the-inverse-keys
```

## Vocabulary

```quarry-vocab
- term: solving a triangle
  plain: Finding all three sides and all three angles of a triangle from the parts that are known.
  like: Filling in the missing squares of a puzzle from the ones already given.
  example: Legs 7 and 24 give the hypotenuse 25 and acute angles of about 16.3° and 73.7°.
  visual:
    kind: triangle
    params:
      hi:
      - hyp
      labels:
        opp: "7"
        adj: "24"
        hyp: "25"
    caption: Legs 7 and 24 and hypotenuse 25.
  id: trigonometry/solving-right-triangles/term/solving-a-triangle
- term: angle of elevation
  plain: The angle from the horizontal up to a line of sight toward something above.
  like: How far you tip your head back to see the top of a tower.
  example: From 30 m away, the top of a tree is at an angle of elevation of 38°.
  visual:
    kind: angle
    params:
      deg: 38
      label: "38°"
      axes: false
      hi: term
    caption: An angle of elevation of 38°, measured up from the horizontal.
  id: trigonometry/solving-right-triangles/term/angle-of-elevation
- term: angle of depression
  plain: The angle from the horizontal down to a line of sight toward something below.
  like: How far you tip your head down to see a boat from a cliff.
  example: From an 80 m cliff, a boat is at an angle of depression of 21°.
  visual:
    kind: angle
    params:
      deg: -21
      label: "21°"
      axes: false
      hi: term
    caption: An angle of depression of 21°, measured down from the horizontal.
  id: trigonometry/solving-right-triangles/term/angle-of-depression
- term: line of sight
  plain: The straight line from an observer's eye to the thing observed.
  like: A taut string from your eye to the target.
  example: When your eye lies on the line of a taut kite string, your line of sight to the kite runs along the string.
  visual:
    kind: note
    params:
      lines:
      - eye to the object
      - with a horizontal leg and a vertical leg it makes a right triangle
    caption: When the object is both above or below and off to the side, the line of sight is the hypotenuse.
  id: trigonometry/solving-right-triangles/term/line-of-sight
- term: inverse sine
  plain: sin^{−1} x, for −1 ≤ x ≤ 1, the angle from −90° to 90° whose sine is x.
  like: Working out how many batches a baker made from the flour that was used.
  example: sin^{−1}(0.5) = 30°.
  visual:
    kind: note
    params:
      lines:
      - because sin 30° = 0.5
    caption: sin^{−1}(0.5) = 30°
  id: trigonometry/solving-right-triangles/term/inverse-sine
```
