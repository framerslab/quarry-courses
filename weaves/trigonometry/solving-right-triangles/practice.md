---
id: dad618a5-957a-5a21-bb36-4e7fabbcf444
slug: practice
title: 'Solving right triangles: practice'
version: "1.0.0"
contentType: exercise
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
---

# Solving right triangles: practice

## Worked examples

```quarry-examples
- title: The height of a building from its shadow
  q: 'A building casts a shadow 45 m long when the sun is 32° above the horizon. How tall is the building, to the nearest tenth of a meter? In plain words: the shadow is the horizontal leg, the building the vertical leg, and 32° the angle at the shadow''s tip.'
  steps:
  - do: height = 45 · tan 32°.
    because: The height is opposite 32° and the shadow is adjacent.
  - do: "45 · tan 32° ≈ 45 · 0.624869 ≈ 28.1 m."
    because: tan 32° ≈ 0.624869 in degree mode.
  a: About 28.1 m
  check: tan^{−1}([[28.1191|45]]) ≈ 32.0°, the sun's angle.
  id: trigonometry/solving-right-triangles/example/the-height-of-a-building-from-its-shadow
- title: A ladder against a wall
  q: A 6 m ladder leans against a wall with its foot 1.5 m from the wall. What angle does it make with the ground, and how high up the wall does it reach? Angle to the nearest tenth of a degree, height to the nearest hundredth of a meter.
  steps:
  - do: cos θ = [[1.5|6]] = 0.25, so θ = cos^{−1}(0.25) ≈ 75.5°.
    because: The 1.5 m is adjacent to the angle at the ground and the ladder is the hypotenuse.
  - do: height = √{6² − 1.5²} = √{33.75} ≈ 5.81 m.
    because: The Pythagorean theorem gives the third side.
  a: θ ≈ 75.5°; height ≈ 5.81 m
  check: "6 · sin 75.5225° ≈ 5.8095, which rounds to 5.81, the same height, and 6 · cos 75.5225° ≈ 1.5000, the foot's distance from the wall."
  id: trigonometry/solving-right-triangles/example/a-ladder-against-a-wall
```

## Traps

```quarry-traps
- 'Labeling opposite and adjacent from the wrong angle: they depend on the angle the problem names.'
- Leaving the calculator in radian mode for angles in degrees.
- Pressing sin instead of sin^{−1} when the angle is the unknown.
- Measuring an angle of depression from the vertical instead of the horizontal.
- Forgetting an offset such as the observer's eye height.
```

## Quick checks

```quarry-quick
- q: θ = 30° and the hypotenuse is 10. How long is the side opposite θ?
  a: "5, because 10 · sin 30° = 10 · 0.5 = 5."
  id: trigonometry/solving-right-triangles/quick/30-and-the-hypotenuse
- q: The legs are 6 and 6. What are the acute angles?
  a: "45° and 45°, because tan θ = 1."
  id: trigonometry/solving-right-triangles/quick/the-legs-are-6-and-6
- q: One acute angle of a right triangle is 22°. What is the other?
  a: "68°, because the acute angles add to 90°."
  id: trigonometry/solving-right-triangles/quick/one-acute-angle-of-a-right
- q: Which ratio links the side opposite θ and the side adjacent to θ?
  a: tan θ = [[opposite|adjacent]].
  id: trigonometry/solving-right-triangles/quick/which-ratio-links-the-side-opposite
- q: The angle of depression from a tower to a car is 25°. What is the angle of elevation from the car to the tower?
  a: "25°."
  id: trigonometry/solving-right-triangles/quick/the-angle-of-depression-from-a
- q: The side adjacent to θ is 3 and the hypotenuse is 6. What is θ?
  a: "60°, because cos θ = [[3|6]] = 0.5."
  id: trigonometry/solving-right-triangles/quick/the-side-adjacent-to-is
```
