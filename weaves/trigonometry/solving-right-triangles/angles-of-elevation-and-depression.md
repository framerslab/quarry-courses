---
id: "70de82f0-0045-5ca2-99f1-ee9fa94fabd1"
slug: angles-of-elevation-and-depression
title: Angles of elevation and depression
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/solving-right-triangles/angles-of-elevation-and-depression
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Angles of elevation and depression

## In plain words

Look up at the top of a tree: the angle between the level ground and your line of sight is the **angle of elevation**. Look down from a cliff at a boat: the angle between the level line and your line of sight is the **angle of depression**. Both are measured from the horizontal, like tipping your head up or down from looking straight ahead. When the object is off to the side, each one sits in a right triangle whose legs are a horizontal distance and a vertical height.

## Picture

```quarry-visual
kind: angle
params:
  deg: 38
  label: "38°"
  axes: false
  hi: term
caption: An angle of elevation of 38° from the level ground to the line of sight.
```

![An angle of 38°, turned counterclockwise from the positive x axis.](./assets/diagrams/angles-of-elevation-and-depression-picture-1.svg)

## Why it works

The horizontal line through the upper point and the horizontal line through the lower point are parallel, and the line of sight crosses both, so the angle of depression at the upper point equals the angle of elevation at the lower point (alternate interior angles). The vertical height and the horizontal distance meet at a right angle, so the ratios of the earlier lessons apply.

## The rule

An angle of elevation or depression is measured from the horizontal. The angle of depression from a high point to a low point equals the angle of elevation from the low point to the high point. When the object is off to the side (a horizontal distance greater than 0), the height and the horizontal distance are the legs of a right triangle with that angle.

## How to do it

1. Draw the horizontal line, the vertical height and the line of sight.
2. Mark the angle from the horizontal; for a depression, move it to the low point as the equal angle of elevation.
3. Label the sides from that angle: the height is opposite, the ground distance adjacent, the line of sight the hypotenuse.
4. Pick the ratio and solve, then use the drawing to decide whether an offset such as eye height is added or subtracted.

## Worked example

```quarry-example
title: The height of a tree
q: 'You stand 30 m from the base of a tree on level ground. The angle of elevation to its top is 38°, and your eyes are 1.6 m above the ground. How tall is the tree, to the nearest tenth of a meter? In plain words: find the height above your eyes, then add your eye height.'
steps:
- do: height above the eyes = 30 · tan 38°.
  because: The 30 m is adjacent to 38° and the height above the eyes is opposite.
- do: "30 · tan 38° ≈ 30 · 0.781286 ≈ 23.44 m."
  because: tan 38° ≈ 0.781286 in degree mode.
- do: tree ≈ 23.44 + 1.6 ≈ 25.0 m.
  because: The triangle starts at eye level, so add the 1.6 m.
a: About 25.0 m
check: tan^{−1}([[23.4386|30]]) ≈ 38.0°, the angle given, and 23.44 + 1.6 = 25.04 rounds to 25.0.
id: trigonometry/solving-right-triangles/angles-of-elevation-and-depression/example
```

## The trap

Measuring an angle of depression from the vertical. It is measured down from the horizontal; a 21° depression makes a 69° angle with a vertical line, and using 69° as the angle at the boat gives the wrong distance.

## Other ways to see it

```quarry-ways
- label: With a picture
  text: You stand 30 m from a tree and look up at 38° to its top. The height above your eyes is opposite 38° and the 30 m is adjacent, so height = 30 · tan 38° ≈ 23.44 m.
  visual:
    kind: angle
    params:
      deg: 38
      label: "38°"
      axes: false
      hi: term
    caption: The angle of elevation, 38°, is measured up from the level line.
- label: Depression as elevation
  text: From the top of an 80 m cliff you look down at 21° to a boat. The level line at the top and the ground are parallel, so the angle of elevation from the boat up to you is also 21°. That puts the 21° at the boat, with the 80 m opposite it.
  visual:
    kind: note
    params:
      lines:
      - angle of depression from the top = angle of elevation from below
      - both 21°
      - the height is opposite that angle
    caption: Parallel level lines
```

## Common mistakes

```quarry-counter
- wrong: 'Cliff 80 m, depression 21°: distance = 80 · tan 21° ≈ 30.7 m.'
  why: At the boat the 80 m is opposite 21°, so it belongs in the numerator of tan 21°, not as a factor.
  right: distance = [[80|tan 21°]] ≈ 208 m.
- wrong: The tree is 30 · tan 38° ≈ 23.4 m tall.
  why: That is the height above the observer's eyes; the 1.6 m eye height is left out.
  right: About 25.0 m.
```

## Tips

- Elevation and depression start at the horizontal.
- Depression above equals elevation below.
- When the solved side is the rise above eye level and the object stands on the observer's ground, add the eye height.

## Reminders

```quarry-remind
- skill: Alternate interior angles
  text: A line crossing two parallel lines makes equal alternate interior angles.
- skill: Tangent
  text: 'tan θ = [[opposite|adjacent]]: height over horizontal distance.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a kite'
  q: A kite string 60 m long, taut and straight, makes an angle of elevation of 50° with the ground. How high is the kite above the hand holding the string, to the nearest tenth of a meter?
  steps:
  - do: The string is the hypotenuse; the height is opposite 50°.
    because: Label from the angle.
  - do: height = 60 · sin 50° ≈ 60 · 0.766044 ≈ 46.0 m.
    because: sin 50° = [[height|60]].
  a: About 46.0 m
  check: '[[45.962667|60]] ≈ 0.766044, and sin 50° ≈ 0.766044 to six decimals.'
  id: trigonometry/solving-right-triangles/angles-of-elevation-and-depression/ladder/rung-1-a-kite
- title: 'Rung 2: a boat from a cliff'
  q: From the top of a cliff that rises straight up 80 m above the water, the angle of depression to a boat is 21°. How far is the boat from the foot of the cliff, to the nearest meter?
  steps:
  - do: The angle of elevation from the boat to the top is 21°.
    because: Depression from above equals elevation from below.
  - do: The 80 m is opposite 21° and the distance is adjacent.
    because: Label from the angle at the boat.
  - do: distance = [[80|tan 21°]] ≈ [[80|0.383864]] ≈ 208 m.
    because: tan 21° = [[80|distance]], solved for the distance.
  a: About 208 m
  check: "208.40713 · tan 21° ≈ 80.000, the height of the cliff."
  id: trigonometry/solving-right-triangles/angles-of-elevation-and-depression/ladder/rung-2-a-boat-from-a-cliff
- title: 'Rung 3: the angle of a ramp'
  q: A ramp rises 1.2 m over a level run of 14 m. What angle does it make with the ground, to the nearest tenth of a degree?
  steps:
  - do: tan θ = [[1.2|14]] ≈ 0.085714.
    because: The rise is opposite θ and the run is adjacent.
  - do: θ = tan^{−1}([[1.2|14]]) ≈ 4.9°.
    because: The inverse tangent key.
  a: About 4.9°
  check: "14 · tan 4.899° ≈ 1.200, the rise."
  id: trigonometry/solving-right-triangles/angles-of-elevation-and-depression/ladder/rung-3-the-angle-of-a-ramp
- title: 'Rung 4: a plane''s ground distance'
  q: A plane flies 2,000 m above the level of a landmark. The angle of depression from the plane to a landmark is 12°. How far, along the ground, is the plane from being directly over the landmark, to the nearest 10 m?
  steps:
  - do: The angle of elevation from the landmark to the plane is 12°.
    because: The two level lines are parallel.
  - do: ground distance = [[2,000|tan 12°]] ≈ [[2,000|0.212557]] ≈ 9,409 m.
    because: The 2,000 m is opposite 12° and the ground distance is adjacent.
  - do: 'Rounded to the nearest 10 m: 9,410 m.'
    because: "9,409.26 lies nearer 9,410 than 9,400."
  a: About 9,410 m
  check: "9,409.2602 · tan 12° ≈ 2,000.0, the altitude."
  id: trigonometry/solving-right-triangles/angles-of-elevation-and-depression/ladder/rung-4-a-plane-s-ground-distance
```

## Flash cards

```quarry-flash
- q: From what line is an angle of elevation measured?
  a: From the horizontal, up to the line of sight.
  id: trigonometry/solving-right-triangles/angles-of-elevation-and-depression/flash/from-what-line-is-an-angle
- q: The angle of depression from a lighthouse to a ship is 15°. What is the angle of elevation from the ship to the lighthouse?
  a: "15°, because the two level lines are parallel."
  id: trigonometry/solving-right-triangles/angles-of-elevation-and-depression/flash/the-angle-of-depression-from-a
```
