---
id: "226ef940-2655-5950-9e90-5ed8e5cc4e57"
slug: solving-a-whole-right-triangle
title: Solving a whole right triangle
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/solving-right-triangles/solving-a-whole-right-triangle
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Solving a whole right triangle

## In plain words

To **solve** a right triangle is to find all three sides and all three angles. The right angle is 90°, and the two acute angles add to 90°, since the three angles of any triangle add to 180°. So two sides, or one side and one acute angle, are enough to find the rest. It is like finishing a jigsaw puzzle once the corner pieces are placed: each new piece fixes the next.

## Picture

```quarry-visual
kind: triangle
params:
  hi:
  - opp
  - adj
  - hyp
  labels:
    opp: "9.39"
    adj: "17.66"
    hyp: "20"
caption: A = 28° and c = 20 give a ≈ 9.39 and b ≈ 17.66.
```

![A right triangle with the angle θ, its opposite side 9.39, its adjacent side 17.66 and its hypotenuse 20, with the opposite side, adjacent side and hypotenuse highlighted.](./assets/diagrams/solving-a-whole-right-triangle-picture-1.svg)

## Why it works

The angles of a triangle add to 180°, and the right angle takes 90° of it, so the acute angles add to 90°: one gives the other. Two sides give the third by the Pythagorean theorem and an angle by an inverse ratio. A side and an angle give the other sides by the ratios. Two angles alone fix only the shape, not the size, so at least one side must be known.

## The rule

In a right triangle with acute angles A and B and hypotenuse c: A + B = 90°, a² + b² = c², and sin A = [[a|c]], cos A = [[b|c]], tan A = [[a|b]], where a is opposite A and b is opposite B. Two sides, or one side and one acute angle, find the other parts.

## How to do it

1. List the six parts and mark what you know: two sides, or a side and an acute angle.
2. If you know an acute angle, the other is 90° minus it.
3. If you know two sides, find the third with a² + b² = c².
4. Find each missing side with a ratio, or each missing angle with an inverse ratio.
5. Check with parts you did not use to find them: the Pythagorean theorem, the angle sum, and a ratio against a named angle to confirm which leg is opposite it.

## Worked example

```quarry-example
title: A side and an angle
q: 'In right triangle ABC with the right angle at C, A = 28° and the hypotenuse c = 20. Find B, a and b, sides to the nearest hundredth. In plain words: one angle and one side; find the other three parts.'
steps:
- do: B = 90° − 28° = 62°.
  because: The acute angles add to 90°.
- do: a = 20 · sin 28° ≈ 9.39.
  because: a is opposite A, so sin A = [[a|c]].
- do: b = 20 · cos 28° ≈ 17.66.
  because: b is adjacent to A, so cos A = [[b|c]].
a: B = 62°, a ≈ 9.39, b ≈ 17.66
check: "9.3894313² + 17.6589519² ≈ 88.161 + 311.839 = 400.000 = 20², 28° + 62° = 90°, and tan^{−1}([[9.3894313|17.6589519]]) ≈ 28.0°, so a is the leg opposite A."
id: trigonometry/solving-right-triangles/solving-a-whole-right-triangle/example
```

## The trap

Using a rounded angle to find a side. Finding A ≈ 32.0° and then using 32.0° in a ratio adds rounding error; use the unrounded value, or use the given sides directly.

## Other ways to see it

```quarry-ways
- label: From two sides
  text: 'Legs 7 and 24: the hypotenuse is √{7² + 24²} = √{625} = 25; the angle opposite 7 is tan^{−1}([[7|24]]) ≈ 16.3°; the other acute angle is 90° − tan^{−1}([[7|24]]) ≈ 73.7°.'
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
- label: From a side and an angle
  text: 'Hypotenuse 20 and an acute angle of 28°: the side opposite is 20 sin 28° ≈ 9.39, the side adjacent is 20 cos 28° ≈ 17.66, and the other acute angle is 90° − 28° = 62°.'
- label: As a list to fill
  text: 'Write the six parts in a list: three angles (one of them 90°) and three sides. Fill what you know, then fill the rest one at a time, each from a fact you already have.'
  visual:
    kind: note
    params:
      lines:
      - 'angles: 90°, A, B with A + B = 90°'
      - 'sides: a, b and the hypotenuse c'
      - a² + b² = c²
    caption: Six parts
```

## Common mistakes

```quarry-counter
- wrong: The acute angles of a right triangle are 35° and 65°.
  why: "35° + 65° = 100°, not 90°: with the right angle that is 190°."
  right: With 35°, the other acute angle is 55°.
- wrong: 'Legs 5 and 8: hypotenuse 5 + 8 = 13.'
  why: Side lengths do not add; the squares do.
  right: c = √{5² + 8²} = √{89} ≈ 9.43.
```

## Tips

- Acute angles add to 90°.
- a² + b² = c² links the sides.
- Check with a part you did not use.

## Reminders

```quarry-remind
- skill: Angle sum of a triangle
  text: The three angles of a triangle add to 180°.
- skill: Square roots
  text: '√{89} ≈ 9.434: 9.434² ≈ 89.0.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: two legs'
  q: The legs are 5 and 8. Find the hypotenuse to the nearest hundredth and both acute angles to the nearest tenth of a degree.
  steps:
  - do: c = √{5² + 8²} = √{89} ≈ 9.43.
    because: The Pythagorean theorem.
  - do: The angle opposite 5 is tan^{−1}([[5|8]]) ≈ 32.0°.
    because: Opposite over adjacent.
  - do: The other angle is 90° − tan^{−1}([[5|8]]) ≈ 58.0°.
    because: The acute angles add to 90°.
  a: c ≈ 9.43; angles ≈ 32.0° and 58.0°
  check: "5² + 8² = 89 and 9.434² ≈ 89.0; tan^{−1}([[8|5]]) ≈ 57.995°, which rounds to 58.0°, and 32.005° + 57.995° = 90°."
  id: trigonometry/solving-right-triangles/solving-a-whole-right-triangle/ladder/rung-1-two-legs
- title: 'Rung 2: an angle and the opposite leg'
  q: Right angle at C, B = 54° and b = 9 (opposite B). Find A, a and c, sides to the nearest hundredth.
  steps:
  - do: A = 90° − 54° = 36°.
    because: The acute angles add to 90°.
  - do: a = [[9|tan 54°]] ≈ [[9|1.376382]] ≈ 6.54.
    because: tan B = [[b|a]], so a = [[b|tan B]].
  - do: c = [[9|sin 54°]] ≈ [[9|0.809017]] ≈ 11.12.
    because: sin B = [[b|c]], so c = [[b|sin B]].
  a: A = 36°, a ≈ 6.54, c ≈ 11.12
  check: "6.5388828² + 9² ≈ 42.757 + 81 = 123.757 ≈ 11.1246118², 36° + 54° = 90°, and tan^{−1}([[9|6.5388828]]) ≈ 54.0° = B."
  id: trigonometry/solving-right-triangles/solving-a-whole-right-triangle/ladder/rung-2-an-angle-and-the-opposite-leg
- title: 'Rung 3: a leg and the hypotenuse'
  q: A leg is 24 and the hypotenuse is 25. Find the other leg and both acute angles to the nearest tenth of a degree.
  steps:
  - do: The other leg is √{25² − 24²} = √{49} = 7.
    because: The Pythagorean theorem, solved for a leg.
  - do: The angle opposite 7 is sin^{−1}([[7|25]]) ≈ 16.3°.
    because: Opposite over hypotenuse.
  - do: The other angle is 90° − sin^{−1}([[7|25]]) ≈ 73.7°.
    because: The acute angles add to 90°.
  a: Leg 7; angles ≈ 16.3° and 73.7°
  check: "7² + 24² = 49 + 576 = 625 = 25², cos^{−1}([[7|25]]) ≈ 73.740°, which rounds to 73.7°, and 16.260° + 73.740° = 90°."
  id: trigonometry/solving-right-triangles/solving-a-whole-right-triangle/ladder/rung-3-a-leg-and-the-hypotenuse
- title: 'Rung 4: why two angles are not enough'
  q: A right triangle has acute angles 30° and 60° and no side is given. Can it be solved?
  steps:
  - do: 'The angles fix the shape: every such triangle has sides in the ratio 1 : √{3} : 2.'
    because: With hypotenuse 2, sin 30° = [[1|2]] gives the short leg 1, and the Pythagorean theorem gives the other leg √{2² − 1²} = √{3}; similar triangles keep that ratio.
  - do: 'No side fixes the size: sides 1, √{3}, 2 and sides 5, 5√{3}, 10 both fit.'
    because: Similar triangles can be any size.
  - do: So the triangle cannot be solved for its sides.
    because: Solving needs at least one side.
  a: 'No: at least one side is needed'
  check: Both triangles have angles 30°, 60° and 90°, and their sides differ, so the angles alone do not decide the sides.
  id: trigonometry/solving-right-triangles/solving-a-whole-right-triangle/ladder/rung-4-why-two-angles-are-not-enough
```

## Flash cards

```quarry-flash
- q: One acute angle of a right triangle is 41°. What is the other?
  a: "49°, because the acute angles add to 90°."
  id: trigonometry/solving-right-triangles/solving-a-whole-right-triangle/flash/one-acute-angle-of-a-right
- q: Can a right triangle be solved from its two acute angles alone?
  a: 'No: the angles fix the shape but not the size, so at least one side is needed.'
  id: trigonometry/solving-right-triangles/solving-a-whole-right-triangle/flash/can-a-right-triangle-be-solved
```
