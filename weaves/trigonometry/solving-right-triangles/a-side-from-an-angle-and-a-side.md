---
id: "8f28e6b1-245e-5838-b5c1-160c1d15971e"
slug: a-side-from-an-angle-and-a-side
title: A side from an angle and a side
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/solving-right-triangles/a-side-from-an-angle-and-a-side
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# A side from an angle and a side

## In plain words

In a right triangle, an acute angle θ fixes the shape, and the three ratios sin θ = [[opposite|hypotenuse]], cos θ = [[adjacent|hypotenuse]] and tan θ = [[opposite|adjacent]] link the sides. If you know θ and one side, pick the ratio that holds the side you know and the side you want, and solve it for the side you want. It is like using a map's scale: knowing the scale and one distance gives you the other.

## Picture

```quarry-visual
kind: triangle
params:
  hi:
  - opp
  - adj
  labels:
    opp: "5.74"
    adj: "8.19"
    hyp: "10"
caption: 'θ = 35°: the hypotenuse 10, the opposite side about 5.74 and the adjacent side about 8.19.'
```

![A right triangle with the angle θ, its opposite side 5.74, its adjacent side 8.19 and its hypotenuse 10, with the opposite side and adjacent side highlighted.](./assets/diagrams/a-side-from-an-angle-and-a-side-picture-1.svg)

## Why it works

Similar triangles keep their side ratios, and every right triangle with acute angle θ is similar to every other. So [[opposite|hypotenuse]] has the same value, sin θ, in all of them, and the same holds for cosine and tangent. One known side and one of these ratios give an equation with one unknown side.

## The rule

In a right triangle with acute angle θ: opposite = hypotenuse · sin θ, adjacent = hypotenuse · cos θ, opposite = adjacent · tan θ, and when the unknown is in the denominator, hypotenuse = [[opposite|sin θ]] or [[adjacent|cos θ]], and adjacent = [[opposite|tan θ]].

## How to do it

1. Mark the right angle and the acute angle θ you know.
2. Label the sides from θ: opposite, adjacent, hypotenuse.
3. Pick the ratio that holds the known side and the unknown side.
4. Write the equation, solve for the unknown, and use a calculator in degree mode.
5. Check by putting the sides back into the ratio you used, and, when the hypotenuse is known or found, that it is the longest side.

## Worked example

```quarry-example
title: The rise of a ramp
q: 'A ramp 10 m long makes an angle of 35° with the ground. How high does it rise, and how far does it reach along the ground, to the nearest hundredth of a meter? In plain words: the ramp is the hypotenuse; find the opposite and adjacent sides.'
steps:
- do: The ramp is the hypotenuse, 10 m; the rise is opposite 35°; the reach is adjacent to 35°.
  because: Labeling the sides from the angle shows which ratio to use.
- do: rise = 10 · sin 35° ≈ 10 · 0.573576 ≈ 5.74 m.
  because: sin 35° = [[rise|10]], so multiply both sides by 10.
- do: reach = 10 · cos 35° ≈ 10 · 0.819152 ≈ 8.19 m.
  because: cos 35° = [[reach|10]], so multiply both sides by 10.
a: |-
  Rise ≈ 5.74 m
  Reach ≈ 8.19 m
check: "5.7357644² + 8.1915204² ≈ 32.899 + 67.101 = 100.000 = 10², and tan^{−1}([[5.7357644|8.1915204]]) ≈ 35.0°, the given angle, so the rise and the reach are in the right places."
id: trigonometry/solving-right-triangles/a-side-from-an-angle-and-a-side/example
```

## The trap

Labeling the sides before choosing θ. Opposite and adjacent depend on which acute angle you use: the side opposite one acute angle is adjacent to the other. Label from the angle the problem gives.

## Other ways to see it

```quarry-ways
- label: With a picture
  text: A 10 m ramp (the hypotenuse) rises at 35°. The rise is the side opposite 35°, so sin 35° = [[rise|10]], and rise = 10 · sin 35° ≈ 5.74 m.
  visual:
    kind: triangle
    params:
      hi:
      - opp
      - hyp
      labels:
        opp: '?'
        hyp: "10"
    caption: The hypotenuse is 10 and the side opposite θ = 35° is the unknown rise.
- label: As a choice of ratio
  text: 'Name the two sides in play: the one you know and the one you want. Opposite and hypotenuse: sine. Adjacent and hypotenuse: cosine. Opposite and adjacent: tangent.'
  visual:
    kind: note
    params:
      lines:
      - 'opposite and hypotenuse: sin θ'
      - 'adjacent and hypotenuse: cos θ'
      - 'opposite and adjacent: tan θ'
    caption: Which ratio holds the two sides
- label: Why it must be true
  text: 'Two right triangles with the same acute angle θ are similar: their angles match, so their sides are in proportion. So each ratio of two of its sides depends on θ alone; three of those ratios are sin θ, cos θ and tan θ. Knowing it and one side leaves one unknown in one equation.'
```

## Common mistakes

```quarry-counter
- wrong: 'θ = 25°, opposite 6: hypotenuse = 6 · sin 25° ≈ 2.54.'
  why: That makes the hypotenuse shorter than a leg, which no right triangle allows.
  right: hypotenuse = [[6|sin 25°]] ≈ 14.20.
- wrong: With the calculator in radian mode, sin 35 ≈ −0.428.
  why: "35 radians is not 35°. The angle in this problem is in degrees."
  right: In degree mode, sin 35° ≈ 0.5736.
```

## Tips

- Label from the angle you know.
- Unknown on top: multiply. Unknown on the bottom: divide.
- Degree mode for angles in degrees.

## Reminders

```quarry-remind
- skill: The three ratios
  text: sin θ = [[opposite|hypotenuse]], cos θ = [[adjacent|hypotenuse]], tan θ = [[opposite|adjacent]].
- skill: Solving for a denominator
  text: 'From 0.5 = [[6|x]]: multiply by x to get 0.5x = 6, then divide by 0.5 to get x = 12.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: tangent for two legs'
  q: In a right triangle, θ = 40° and the side adjacent to θ is 8. Find the side opposite θ to the nearest hundredth.
  steps:
  - do: 'Opposite and adjacent: tan θ.'
    because: The known side is adjacent and the wanted side is opposite.
  - do: opposite = 8 · tan 40° ≈ 8 · 0.839100 ≈ 6.71.
    because: tan 40° = [[opposite|8]], so multiply by 8.
  a: ≈ 6.71
  check: '[[6.7127970|8]] ≈ 0.839100, and tan 40° ≈ 0.839100 to six decimals.'
  id: trigonometry/solving-right-triangles/a-side-from-an-angle-and-a-side/ladder/rung-1-tangent-for-two-legs
- title: 'Rung 2: the unknown in the denominator'
  q: θ = 25° and the side opposite θ is 6. Find the hypotenuse to the nearest hundredth.
  steps:
  - do: 'Opposite and hypotenuse: sin θ.'
    because: The known side is opposite and the wanted side is the hypotenuse.
  - do: sin 25° = [[6|hypotenuse]], so hypotenuse = [[6|sin 25°]].
    because: Multiply both sides by the hypotenuse, then divide by sin 25°.
  - do: hypotenuse ≈ [[6|0.422618]] ≈ 14.20.
    because: sin 25° ≈ 0.422618.
  a: ≈ 14.20
  check: "14.197209 · sin 25° ≈ 6.0000, the opposite side."
  id: trigonometry/solving-right-triangles/a-side-from-an-angle-and-a-side/ladder/rung-2-the-unknown-in-the-denominator
- title: 'Rung 3: cosine'
  q: θ = 62° and the hypotenuse is 15. Find the side adjacent to θ to the nearest hundredth.
  steps:
  - do: 'Adjacent and hypotenuse: cos θ.'
    because: Those are the two sides in play.
  - do: adjacent = 15 · cos 62° ≈ 15 · 0.469472 ≈ 7.04.
    because: cos 62° = [[adjacent|15]].
  a: ≈ 7.04
  check: '[[7.0420734|15]] ≈ 0.469472, and cos 62° ≈ 0.469472 to six decimals.'
  id: trigonometry/solving-right-triangles/a-side-from-an-angle-and-a-side/ladder/rung-3-cosine
- title: 'Rung 4: hypotenuse from the adjacent side'
  q: θ = 50° and the side adjacent to θ is 12. Find the hypotenuse to the nearest hundredth.
  steps:
  - do: 'Adjacent and hypotenuse: cos θ.'
    because: The known side is adjacent and the wanted side is the hypotenuse.
  - do: hypotenuse = [[12|cos 50°]] ≈ [[12|0.642788]] ≈ 18.67.
    because: cos 50° = [[12|hypotenuse]], solved for the hypotenuse.
  a: ≈ 18.67
  check: "18.668686 · cos 50° ≈ 12.0000, the adjacent side, and 18.67 is longer than 12."
  id: trigonometry/solving-right-triangles/a-side-from-an-angle-and-a-side/ladder/rung-4-hypotenuse-from-the-adjacent-side
```

## Flash cards

```quarry-flash
- q: You know the hypotenuse and an acute angle, and want the side opposite it. Which ratio?
  a: 'Sine: opposite = hypotenuse · sin θ.'
  id: trigonometry/solving-right-triangles/a-side-from-an-angle-and-a-side/flash/you-know-the-hypotenuse-and-an
- q: You know the side adjacent to θ and want the side opposite. Which ratio?
  a: 'Tangent: opposite = adjacent · tan θ.'
  id: trigonometry/solving-right-triangles/a-side-from-an-angle-and-a-side/flash/you-know-the-side-adjacent-to
```
