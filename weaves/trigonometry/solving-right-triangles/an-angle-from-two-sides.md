---
id: "7779723c-092c-545e-a270-07881448675f"
slug: an-angle-from-two-sides
title: An angle from two sides
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/solving-right-triangles/an-angle-from-two-sides
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# An angle from two sides

## In plain words

When you know two sides of a right triangle and want an acute angle, run a ratio backward. If the side opposite θ is 5 and the hypotenuse is 13, then sin θ = [[5|13]], and the angle whose sine is [[5|13]] is θ = sin^{−1}([[5|13]]) ≈ 22.6°. The inverse keys sin^{−1}, cos^{−1} and tan^{−1} on a calculator do this. It is like working a recipe backward: you know how much flour was used and ask how many batches were made.

## Picture

```quarry-visual
kind: triangle
params:
  hi:
  - opp
  - hyp
  labels:
    opp: "5"
    adj: "12"
    hyp: "13"
caption: 'Hypotenuse 13 and opposite side 5: sin θ = [[5|13]], so θ ≈ 22.6°.'
```

![A right triangle with the angle θ, its opposite side 5, its adjacent side 12 and its hypotenuse 13, with the opposite side and hypotenuse highlighted.](./assets/diagrams/an-angle-from-two-sides-picture-1.svg)

## Why it works

Each of sine, cosine and tangent takes each acute angle to one value, and different acute angles give different values, so the ratio of two sides names exactly one acute angle. The inverse keys find that angle: for a ratio between 0 and 1, sin^{−1} and cos^{−1} return an angle between 0° and 90°, and tan^{−1} does so for any positive ratio.

## The rule

In a right triangle with acute angle θ: θ = sin^{−1}([[opposite|hypotenuse]]) = cos^{−1}([[adjacent|hypotenuse]]) = tan^{−1}([[opposite|adjacent]]).

## How to do it

1. Label the two known sides from the angle you want.
2. Pick the ratio that uses exactly those two sides.
3. Divide to get the ratio, then press the matching inverse key in degree mode.
4. Check that the angle is between 0° and 90°, then put it back into the ratio you used and compare with the ratio of the given sides, allowing for rounding.

## Worked example

```quarry-example
title: An angle from the opposite side and the hypotenuse
q: 'A right triangle has hypotenuse 13 and the side opposite θ is 5. Find θ to the nearest tenth of a degree. In plain words: sin θ = [[5|13]]; run it backward.'
steps:
- do: sin θ = [[5|13]] ≈ 0.384615.
  because: Opposite over hypotenuse is the sine.
- do: θ = sin^{−1}([[5|13]]) ≈ 22.6°.
  because: The inverse sine key gives the acute angle with that sine.
- do: The other leg is √{13² − 5²} = √{144} = 12.
  because: The Pythagorean theorem gives the third side for the check.
a: θ ≈ 22.6°
check: tan^{−1}([[5|12]]) ≈ 22.6° as well, the same angle found from the other two sides.
id: trigonometry/solving-right-triangles/an-angle-from-two-sides/example
```

## The trap

Pressing sin when you mean sin^{−1}. sin 0.55° ≈ 0.0096 is the sine of an angle of 0.55°; sin^{−1}(0.55) is the angle whose sine is 0.55, about 33.4°.

## Other ways to see it

```quarry-ways
- label: With a picture
  text: 'Legs 7 (opposite θ) and 9 (adjacent): tan θ = [[7|9]], so θ = tan^{−1}([[7|9]]) ≈ 37.9°.'
  visual:
    kind: triangle
    params:
      hi:
      - opp
      - adj
      labels:
        opp: "7"
        adj: "9"
        hyp: '?'
    caption: The opposite side is 7 and the adjacent side is 9, so tan θ = [[7|9]].
- label: As a check on the range
  text: 'For an acute angle every ratio is positive, sine and cosine are less than 1, and the inverse keys give an angle between 0° and 90°. A sine above 1 means an error in the sides, the ratio or the arithmetic: a leg can never be longer than the hypotenuse.'
```

## Common mistakes

```quarry-counter
- wrong: 'Opposite 5, hypotenuse 13: θ = sin([[5|13]]) ≈ 0.0067.'
  why: That takes the sine of 0.3846°. The question asks for the angle.
  right: θ = sin^{−1}([[5|13]]) ≈ 22.6°.
- wrong: 'Hypotenuse 9, a leg 12: θ = sin^{−1}([[12|9]]).'
  why: '[[12|9]] is above 1, and no angle has a sine above 1: the leg 12 cannot be longer than the hypotenuse 9.'
  right: Recheck which side is the hypotenuse.
```

## Tips

- A ratio and a known side give a side; an inverse key on a ratio of two sides gives an angle.
- An acute angle lies between 0° and 90°.
- A sine or cosine above 1 means an error: a misread side, a ratio set up wrongly or a slip in the arithmetic.

## Reminders

```quarry-remind
- skill: Inverse trigonometric functions
  text: sin^{−1} x is the angle from −90° to 90° whose sine is x; for 0 < x < 1 it is an acute angle.
- skill: The Pythagorean theorem
  text: In a right triangle with legs a and b and hypotenuse c, a² + b² = c².
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: tangent'
  q: The legs are 7 (opposite θ) and 9 (adjacent to θ). Find θ to the nearest tenth of a degree.
  steps:
  - do: tan θ = [[7|9]] ≈ 0.777778.
    because: Opposite over adjacent.
  - do: θ = tan^{−1}([[7|9]]) ≈ 37.9°.
    because: The inverse tangent key.
  a: θ ≈ 37.9°
  check: tan 37.875° ≈ 0.7778, and [[7|9]] ≈ 0.7778 too.
  id: trigonometry/solving-right-triangles/an-angle-from-two-sides/ladder/rung-1-tangent
- title: 'Rung 2: cosine'
  q: The side adjacent to θ is 4 and the hypotenuse is 9. Find θ to the nearest tenth of a degree.
  steps:
  - do: cos θ = [[4|9]] ≈ 0.444444.
    because: Adjacent over hypotenuse.
  - do: θ = cos^{−1}([[4|9]]) ≈ 63.6°.
    because: The inverse cosine key.
  a: θ ≈ 63.6°
  check: cos 63.612° ≈ 0.4444, and [[4|9]] ≈ 0.4444 too.
  id: trigonometry/solving-right-triangles/an-angle-from-two-sides/ladder/rung-2-cosine
- title: 'Rung 3: equal legs'
  q: Both legs are 3. Find θ.
  steps:
  - do: tan θ = [[3|3]] = 1.
    because: Opposite over adjacent.
  - do: θ = tan^{−1}(1) = 45°.
    because: tan 45° = 1, a special angle.
  a: θ = 45°
  check: Equal legs make an isosceles right triangle, whose acute angles are both 45°.
  id: trigonometry/solving-right-triangles/an-angle-from-two-sides/ladder/rung-3-equal-legs
- title: 'Rung 4: sine'
  q: The side opposite θ is 11 and the hypotenuse is 20. Find θ to the nearest tenth of a degree.
  steps:
  - do: sin θ = [[11|20]] = 0.55.
    because: Opposite over hypotenuse.
  - do: θ = sin^{−1}(0.55) ≈ 33.4°.
    because: The inverse sine key.
  a: θ ≈ 33.4°
  check: sin 33.367° ≈ 0.5500, and 20 · sin 33.367° ≈ 11.00, the opposite side.
  id: trigonometry/solving-right-triangles/an-angle-from-two-sides/ladder/rung-4-sine
```

## Flash cards

```quarry-flash
- q: Opposite 8, adjacent 8. What is θ?
  a: "45°, because tan θ = 1."
  id: trigonometry/solving-right-triangles/an-angle-from-two-sides/flash/opposite-8-adjacent-8-what-is
- q: Which key finds an angle from the adjacent side and the hypotenuse?
  a: cos^{−1}, applied to [[adjacent|hypotenuse]].
  id: trigonometry/solving-right-triangles/an-angle-from-two-sides/flash/which-key-finds-an-angle-from
```
