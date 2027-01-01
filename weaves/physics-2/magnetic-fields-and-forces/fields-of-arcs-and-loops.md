---
id: a0a81e18-d994-52da-b5ca-f7a33f74ebf9
slug: fields-of-arcs-and-loops
title: 'The Biot-Savart law: arcs and loops'
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/magnetic-fields-and-forces/fields-of-arcs-and-loops
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# The Biot-Savart law: arcs and loops

## In plain words

When a current runs around a round loop of wire, there is a magnetic field in the middle. Every short piece of the wire adds a little to it. A piece twice as far away in the same direction adds a quarter as much. Its little field does not point away from it, as the electric field of a positive charge does. It runs around the wire. The rule for one short piece is called the **Biot-Savart law**. To get the whole field you add up all pieces, which is often hard. The center of a loop is the kindest place to try it. Every piece is equally far away and makes a field in the same direction, straight through the loop. So the little fields add like plain numbers.

## Picture

```quarry-visual
kind: circle
params:
  deg: 120
  show:
  - radius
  - arc
  labels:
    r: R
    s: Rφ
    theta: φ
caption: A wire bent into an arc of radius R. With the angle φ in radians, the arc is Rφ long, and every piece of it is at the distance R from the center.
```

![A circle with a central angle of 120°, its radius R and its arc Rφ.](./assets/diagrams/fields-of-arcs-and-loops-picture-1.svg)

## Why it works

The rule below gives a short piece ds of the wire, at the distance r, the field [[μ_{0}|4π]] · [[I ds sin θ|r²]]. On an arc around the point, r is always R, and the line to the center is at right angles to the wire, so sin θ = 1. Only the steps ds differ, and together they make up the length of the arc, Rφ. The sum is [[μ_{0}|4π]] · [[IRφ|R²]] = [[μ_{0}Iφ|4πR]]. For a full circle φ = 2π, and [[μ_{0}I|2R]] is left. A straight piece whose line passes through the point adds nothing, because there θ is 0° or 180° and sin θ = 0.

## The rule

Let a steady current I run through a wire in empty space, or in air, which makes almost no difference. A short piece ds makes, at the distance r, the field dB = [[μ_{0}|4π]] · [[I ds sin θ|r²]]. Here θ is the angle between the current and the line from the piece to the point. The direction is that of ds × r, with the arrow r from the piece to the point. The constant μ_{0} ≈ 4π × 10^{−7} T·m/A is the **permeability of free space**. At the center of an arc, B = [[μ_{0}Iφ|4πR]] with φ in radians. At the center of N full turns wound close together, B = [[μ_{0}NI|2R]]. On the axis, at the distance x from the center, B = [[μ_{0}NIR²|2(R² + x²)^{3/2}]].

## How to do it

1. Cut the wire into straight pieces and arcs around your point.
2. Cross out every straight piece whose line passes through the point. It adds nothing there.
3. For each arc, take [[μ_{0}I|2R]] times its share of a full circle.
4. Find the direction of each field with the right hand: fingers with the current, thumb along the field.
5. Add the fields that point toward you, and subtract those that point away.

## Worked example

```quarry-example
id: physics-2/magnetic-fields-and-forces/fields-of-arcs-and-loops/example
title: A flat coil on the bench
q: A flat round coil has 15 turns of radius 6.0 cm and carries 2.0 A. Seen from above, the current runs counterclockwise. Find the field at the center of the coil.
steps:
- do: 'One turn: B = [[μ_{0}I|2R]] = [[(4π × 10^{−7})(2.0)|2(0.060)]] ≈ 2.09 × 10^{−5} T.'
  because: Every piece of the turn is 6.0 cm from the center and adds in the same direction.
- do: "15 turns: B = 15 × 2.09 × 10^{−5} ≈ 3.1 × 10^{−4} T."
  because: The turns lie almost at the same place, so their fields at the center are equal and add.
- do: The field points straight up.
  because: Fingers curl counterclockwise as seen from above, and the thumb points up.
a: about 3.1 × 10^{−4} T, or 0.31 mT, straight up
check: 'By pieces: the turns hold 15 × 2π × 0.060 ≈ 5.655 m of wire, all of it 0.060 m away, and 10^{−7} × [[2.0 × 5.655|0.060²]] ≈ 3.14 × 10^{−4} T. At the south edge the current runs east and the center lies to the north, and the cross product of east and north points up. The Earth''s field is 25 to 65 μT, so the coil is about 5 to 13 times as strong at its center.'
```

## The trap

Putting degrees into [[μ_{0}Iφ|4πR]]. The arc is Rφ long only when φ is in radians. With 90 in place of [[π|2]] the answer comes out 57 times too large. If you think in degrees, take the field of the full circle and multiply by the angle over 360°.

## Other ways to see it

```quarry-ways
- label: As a ring of lamps
  text: Stand in the middle of a ring of equal lamps. Each is equally far from you, so each gives you the same light. Half of the ring gives half of the light, and a quarter gives a quarter. The field at the center of an arc is shared out in the same way.
  visual:
    kind: fntable
    params:
      in: arc
      out: field
      x:
      - "90°"
      - "180°"
      - "270°"
      - "360°"
      "y":
      - "1/4"
      - "1/2"
      - "3/4"
      - "1"
    caption: The field at the center of an arc, as a part of the whole circle's field at the same radius and current.
- label: With the right hand
  text: Curl the fingers of your right hand around the loop in the direction of the current. Your thumb shows the field inside the loop. Seen from the front, a current that runs counterclockwise makes a field that comes toward you. A clockwise one makes a field that goes away from you.
```

## Common mistakes

```quarry-counter
- wrong: The field at the center of a loop points along the radii, like the spokes of a wheel.
  why: The little field of each piece is at right angles to the piece and to the line from it to the center. Both of these lie in the plane of the loop.
  right: The field goes straight through the loop, along its axis.
- wrong: Each piece's field falls with the square of the distance, so the field of every wire does.
  why: The square holds for one short piece. In a sum, the number of pieces that matter and their directions change with the distance too.
  right: Add first, then look. Far from a loop on its axis the field falls with the cube of the distance.
```

## Tips

- For hand work, use [[μ_{0}|4π]] ≈ 1.0 × 10^{−7} T·m/A. Until 2019 it was exactly that. Today it is a measured number, and it agrees to nine digits.
- A smaller loop is stronger at its center: half the radius gives twice the field for the same current.

## Reminders

```quarry-remind
- skill: Arc length in radians
  text: An arc of radius R and angle φ is Rφ long. A full circle is 2π radians and 2πR long.
- skill: Torque on a current loop
  text: The same thumb that shows the field inside a loop shows its magnetic moment μ.
```

## Practice ladder

```quarry-ladder
- id: physics-2/magnetic-fields-and-forces/fields-of-arcs-and-loops/ladder/rung-1-a-quarter-of-a-circle
  title: 'Rung 1: a quarter of a circle'
  q: A current of 8.0 A comes in along a straight wire that points at P. Then it follows a quarter of a circle of radius 5.0 cm around P, and it leaves along a straight wire that points away from P. How strong is its field at P?
  steps:
  - do: The two straight wires add nothing.
    because: Their lines pass through P, so sin θ = 0.
  - do: The arc gives B = [[1|4]] · [[μ_{0}I|2R]] = [[1|4]] · [[(4π × 10^{−7})(8.0)|0.10]] ≈ 2.5 × 10^{−5} T.
    because: A quarter of the circle gives a quarter of its field.
  a: about 25 μT
  check: 'With φ = [[π|2]]: B = [[μ_{0}Iφ|4πR]] = 10^{−7} × [[8.0 × 1.571|0.050]] ≈ 2.5 × 10^{−5} T.'
- id: physics-2/magnetic-fields-and-forces/fields-of-arcs-and-loops/ladder/rung-2-one-ring-inside-another
  title: 'Rung 2: one ring inside another'
  q: A ring of radius 3.0 cm carries 1.2 A clockwise. A ring of radius 5.0 cm lies around it in the same plane, with the same center. Which current in the outer ring makes the field at the center zero?
  steps:
  - do: The outer current must run counterclockwise.
    because: Its field has to point the other way.
  - do: '[[μ_{0}I|2(5.0 cm)]] = [[μ_{0}(1.2 A)|2(3.0 cm)]] gives I = 1.2 × [[5.0|3.0]] = 2.0 A.'
    because: The two fields must be equally strong, and μ_{0} and the 2 cancel.
  a: "2.0 A counterclockwise"
  check: 'Current over radius: 1.2 ÷ 3.0 = 0.40 and 2.0 ÷ 5.0 = 0.40 A for each centimeter, so the fields are equally strong. By the right hand the clockwise one points away from you and the counterclockwise one toward you, so they cancel.'
- id: physics-2/magnetic-fields-and-forces/fields-of-arcs-and-loops/ladder/rung-3-to-cancel-the-field-of-the-earth
  title: 'Rung 3: to cancel the field of the Earth'
  q: In a laboratory the Earth's field is 45 μT. A coil of 50 turns with a radius of 20 cm is set up so that its field at the center points straight against it. Which current brings the field at the center to zero?
  steps:
  - do: 'Solve B = [[μ_{0}NI|2R]] for the current: I = [[2RB|μ_{0}N]].'
    because: The coil has to make 45 μT of its own.
  - do: I = [[2(0.20)(45 × 10^{−6})|(4π × 10^{−7})(50)]] = [[1.8 × 10^{−5}|6.283 × 10^{−5}]] ≈ 0.29 A.
    because: Lengths in meters and the field in teslas.
  a: about 0.29 A
  check: 'Forward: (4π × 10^{−7})(50)(0.2865) ÷ 0.40 ≈ 4.5 × 10^{−5} T.'
- id: physics-2/magnetic-fields-and-forces/fields-of-arcs-and-loops/ladder/rung-4-above-the-coil
  title: 'Rung 4: above the coil'
  q: How strong is the field of the coil in the worked example on its axis, 8.0 cm above the center? The coil has 15 turns of radius 6.0 cm and carries 2.0 A, counterclockwise as seen from above.
  steps:
  - do: √{R² + x²} = √{6.0² + 8.0²} = 10 cm.
    because: This is the distance from every piece of the wire to the point.
  - do: The field is the field at the center times [[R³|(R² + x²)^{3/2}]] = [[6.0³|10³]] = 0.216.
    because: Divide the formula for the axis by the one for the center, [[μ_{0}NI|2R]].
  - do: B ≈ 3.14 × 10^{−4} × 0.216 ≈ 6.8 × 10^{−5} T.
    because: The center value comes from the worked example.
  a: about 68 μT, straight up
  check: 'By pieces: the wire is 15 × 2π × 0.060 ≈ 5.655 m long, and all of it is 0.10 m away. The sizes of the little fields add up to 10^{−7} × [[2.0 × 5.655|0.010]] ≈ 1.13 × 10^{−4} T. As arrows, their sideways parts cancel. Only the parts along the axis are left, [[6.0|10]] of that sum: 6.8 × 10^{−5} T. Fingers counterclockwise as seen from above, and the thumb points up.'
- id: physics-2/magnetic-fields-and-forces/fields-of-arcs-and-loops/ladder/rung-5-far-from-the-coil
  title: 'Rung 5: far from the coil'
  q: You stand on the axis of a coil, at a distance x that is many times its radius R. Write the field there with the magnetic moment μ of the coil in place of its turns, current and radius. Then try your formula 60 cm from the coil of the worked example, which has 15 turns of radius 6.0 cm and carries 2.0 A.
  steps:
  - do: Without R² at the bottom, (R² + x²)^{3/2} becomes x³, and B ≈ [[μ_{0}NIR²|2x³]].
    because: Far away R² is tiny beside x², and leaving out a tiny part of a sum changes it very little.
  - do: NIR² = [[NIA|π]] = [[μ|π]], so B ≈ [[μ_{0}|2π]] · [[μ|x³]].
    because: The moment is μ = NIA, and the area of the coil is A = πR².
  - do: μ = (15)(2.0)π(0.060)² ≈ 0.339 A·m², so B ≈ (2.0 × 10^{−7}) × [[0.339|0.216]] ≈ 3.1 × 10^{−7} T.
    because: '[[μ_{0}|2π]] = 2.0 × 10^{−7} T·m/A, and 0.60³ = 0.216.'
  a: B ≈ [[μ_{0}|2π]] · [[μ|x³]], which gives about 0.31 μT at 60 cm
  check: The full formula gives 3.142 × 10^{−4} × [[0.060³|(0.060² + 0.60²)^{3/2}]] ≈ 3.10 × 10^{−7} T, and the short one 3.14 × 10^{−7} T. They differ by about 1.5%.
```

## Flash cards

```quarry-flash
- id: physics-2/magnetic-fields-and-forces/fields-of-arcs-and-loops/flash/what-does-a-straight-wire-that
  q: What does a straight wire that points at P add to the field at P?
  a: Nothing, because the current runs along the line to P and sin θ = 0.
- id: physics-2/magnetic-fields-and-forces/fields-of-arcs-and-loops/flash/a-loop-is-rebuilt-with-twice
  q: A loop is rebuilt with twice the radius and carries the same current. How does the field at its center change?
  a: It is halved, because B = [[μ_{0}I|2R]].
- id: physics-2/magnetic-fields-and-forces/fields-of-arcs-and-loops/flash/you-see-a-current-run-clockwise
  q: You see a current run clockwise around a loop. Does the field inside the loop point toward you or away from you?
  a: 'Away from you, by the right hand: fingers clockwise, thumb away.'
```
