---
id: "9345c289-2099-5579-85a7-41a6e4dcc8d6"
slug: thick-wires-cables-and-toroids
title: Thick wires, cables and toroids
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/magnetic-fields-and-forces/thick-wires-cables-and-toroids
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Thick wires, cables and toroids

## In plain words

Press a round cutter into a raisin cake. The wider the cutter, the more raisins it catches, until it is as wide as the cake. The field of a long round wire follows such a count: draw a circle around its axis, and the current through the circle sets the field there. Inside a thick wire the field grows from zero at the center to its largest value at the surface. Outside it falls off as it does around a thin wire. A **coaxial cable** sends the current out through a core and back through a sheath around it. A circle around the whole cable counts plus and minus, and the field outside is zero. A **toroid**, a coil bent into a ring, keeps its field inside the ring.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: A solid wire of radius 3 mm with 45 A
    data:
      values:
      - r: 0
        B: 0
      - r: 1
        B: 1
      - r: 2
        B: 2
      - r: 3
        B: 3
      - r: 3.5
        B: 2.571
      - r: 4
        B: 2.25
      - r: 4.5
        B: 2
      - r: 5
        B: 1.8
      - r: 6
        B: 1.5
      - r: 7
        B: 1.286
      - r: 8
        B: 1.125
      - r: 9
        B: 1
      - r: 10
        B: 0.9
      - r: 11
        B: 0.818
      - r: 12
        B: 0.75
    mark: line
    encoding:
      x:
        field: r
        type: quantitative
        title: Distance from the center (mm)
      "y":
        field: B
        type: quantitative
        title: Field (mT)
caption: The field climbs in a straight line up to 3.0 mT at the surface, 3 mm from the center. Outside it falls as one over the distance.
```

![A solid wire of radius 3 mm with 45 A. Field (mT) by Distance from the center (mm). From 0 at 0 up to 3 at 3 and down to 0.75 at 12.](./assets/diagrams/thick-wires-cables-and-toroids-picture-1.svg)

## Why it works

By symmetry the field runs in circles around the axis, equally strong all along each. Inside a solid wire of radius R, a circle of radius r < R holds the current I · [[πr²|πR²]] = [[Ir²|R²]]. Ampere's law says B · 2πr = μ_{0} · [[Ir²|R²]], and one r cancels: B = [[μ_{0}Ir|2πR²]]. In a toroid, draw a circle around the hole, inside the ring. Each of the N turns passes through it once, so B · 2πr = μ_{0}NI. A circle in the hole catches no wire. A circle outside the ring catches every turn twice, once going up and once coming down, and the sum is zero.

## The rule

For a long, straight, solid wire of radius R with a steady current spread evenly over it, B = [[μ_{0}Ir|2πR²]] inside. Outside, B = [[μ_{0}I|2πr]].
Between the core and the sheath of a round coaxial cable, B = [[μ_{0}I|2πr]] with the current of the core alone. Outside it B = 0, if the two currents are equal and opposite and each is spread evenly around the axis.
Take a toroid of N turns in all, wound closely and evenly, without a core. Inside the ring B = [[μ_{0}NI|2πr]], where r is the distance from the axis, the line through the middle of the hole and square to the ring. This field runs in circles along the ring. In the hole and outside the ring B is close to 0.

## How to do it

1. Draw a circle through your point, centered on the axis of the wire or the ring. This works where B runs along that circle and is equally strong all along it, as with a long round wire or cable whose current is even around the axis, or inside a closely wound toroid.
2. Count the current through it. In a solid wire that is the share [[r²|R²]]. In a cable, out is plus and back is minus. In a toroid it is NI.
3. Work out the size of the field: B = 2 × 10^{−7} × [[I_{enc}|r]], with the size of I_{enc} in amperes and r in meters.
4. In a wire or a cable, check at each surface: the formulas for the two sides must give the same value there. At the winding of a toroid they do not, because the field jumps across a thin layer of wire.

## Worked example

```quarry-example
id: physics-2/magnetic-fields-and-forces/thick-wires-cables-and-toroids/example
title: Inside and outside a thick wire
q: A solid wire has a radius of 3.0 mm and carries a steady 45 A, spread evenly. Find the field 1.0 mm from its center, at its surface, and 9.0 mm from its center.
steps:
- do: 'At 1.0 mm: I_{enc} = 45 × [[1.0²|3.0²]] = 5.0 A.'
  because: The small circle has a ninth of the area, so it holds a ninth of the current.
- do: B = 2 × 10^{−7} × [[5.0|0.0010]] = 1.0 × 10^{−3} T.
  because: Only the current inside the circle counts.
- do: 'At the surface: B = 2 × 10^{−7} × [[45|0.0030]] = 3.0 × 10^{−3} T.'
  because: Now the circle holds all 45 A.
- do: 'At 9.0 mm: B = 2 × 10^{−7} × [[45|0.0090]] = 1.0 × 10^{−3} T.'
  because: The current inside stays at 45 A, and the circle is three times as large as at the surface.
a: "1.0 mT, 3.0 mT and 1.0 mT"
check: 'At the surface the wire acts like a thin one: 20 A at 2 cm give 200 μT, so 45 A at 0.30 cm give 200 × [[45|20]] × [[2|0.30]] = 3,000 μT. Inside, the field is in step with r: a third of the way out it is a third of 3.0 mT. Outside, it is in step with one over r: at three times the radius it is a third again.'
```

## The trap

Using the whole current for a point inside a wire. With all 45 A in the formula for a thin wire, the field would grow without end toward the center. Inside, the current that lies outside your circle does not count.

## Other ways to see it

```quarry-ways
- label: How much the cutter catches
  text: The current is spread evenly over the cross-section, so a circle catches the share of the current that it has of the area. Areas grow with the square of the radius. Half the radius holds only a quarter of the current.
  visual:
    kind: fntable
    params:
      in: part of R
      out: current
      x:
      - "0"
      - "1/4"
      - "1/2"
      - "3/4"
      - "1"
      "y":
      - "0"
      - "1/16"
      - "1/4"
      - "9/16"
      - "1"
    caption: The part of the current inside circles of a quarter, a half and three quarters of the wire's radius R.
- label: Outward through a cable
  text: Move outward from the center of a coaxial cable. In the core you catch more and more current. In the insulation you hold all of it, and nothing is added. In the sheath the returning current begins to count against it. Outside, the two cancel.
  visual:
    kind: value_rows
    params:
      headings:
      - Place
      - Current inside
      - Field
      rows:
      - - core
        - from 0 to I
        - grows with r
      - - insulation
        - I
        - falls as 1/r
      - - sheath
        - from I to 0
        - falls to 0
      - - outside
        - I − I = 0
        - "0"
      focus:
      - 4
    caption: The current inside the circle and the distance r set the field.
```

## Common mistakes

```quarry-counter
- wrong: The field of a thick wire is strongest at its center, in the middle of all the current.
  why: A circle that shrinks to the center holds no current. On the axis, the pieces of current on all sides cancel each other's fields.
  right: It is zero on the axis and strongest at the surface.
- wrong: A toroid is a bent solenoid, so its field has one strength everywhere inside the ring.
  why: The same turns are spread over a short inner edge and a long outer edge. Near the hole they sit closer together.
  right: The field falls as [[1|r]] across the ring. It is nearly even only if the ring is thin beside its radius.
```

## Tips

- Do the counting first and write I_{enc} down. Where B runs along the circle, equally strong all along it, its size is 2 × 10^{−7} × [[I_{enc}|r]], with the size of I_{enc}.
- Inside a wire the field is in step with r, and outside with one over r. So half of the surface value is found twice: at half the radius and at twice the radius.

## Reminders

```quarry-remind
- skill: Ampere's law and solenoids
  text: Around a closed path the sum of B · ds is μ_{0}I_{enc}. On a circle with B along it, that sum is B · 2πr.
- skill: Area of a ring
  text: A ring between the radii a and b has the area π(b² − a²). From 2 cm to 3 cm that is 5π cm².
```

## Practice ladder

```quarry-ladder
- id: physics-2/magnetic-fields-and-forces/thick-wires-cables-and-toroids/ladder/rung-1-a-coaxial-cable
  title: 'Rung 1: a coaxial cable'
  q: The core of a coaxial cable carries 2.5 A out, and the sheath carries 2.5 A back. How strong is the field in the insulation, 2.0 mm from the center, and how strong is it outside, 8.0 mm from the center?
  steps:
  - do: 'In the insulation: B = 2 × 10^{−7} × [[2.5|0.0020]] = 2.5 × 10^{−4} T.'
    because: The circle holds the core's current. The sheath lies outside the circle and does not count.
  - do: 'Outside: I_{enc} = 2.5 − 2.5 = 0, so B = 0.'
    because: The circle holds both currents, and they run in opposite directions.
  a: "0.25 mT in the insulation\nzero outside"
  check: "20 A at 2 cm give 200 μT. An eighth of that current at a tenth of the distance gives 200 × [[10|8]] = 250 μT. Outside, at four times the distance, the core alone would make a quarter of 0.25 mT, and the sheath makes the same amount the other way."
- id: physics-2/magnetic-fields-and-forces/thick-wires-cables-and-toroids/ladder/rung-2-a-ring-of-400-turns
  title: 'Rung 2: a ring of 400 turns'
  q: A toroid has 400 turns and carries 1.5 A. The ring reaches from 5.0 cm to 8.0 cm from the center of the hole. How strong is the field at the inner and at the outer edge of the ring?
  steps:
  - do: I_{enc} = 400 × 1.5 = 600 A.
    because: A circle inside the ring is crossed by every turn once.
  - do: 'Inner edge: B = 2 × 10^{−7} × [[600|0.050]] = 2.4 × 10^{−3} T.'
    because: Here r = 5.0 cm.
  - do: 'Outer edge: B = 2 × 10^{−7} × [[600|0.080]] = 1.5 × 10^{−3} T.'
    because: Here r = 8.0 cm. The current inside is the same, and the circle is longer.
  a: "2.4 mT at the inner edge\n1.5 mT at the outer edge"
  check: 'Field times circle must be μ_{0} × 600 A ≈ 7.54 × 10^{−4} T·m both times: 2.4 × 10^{−3} × 2π(0.050) ≈ 7.54 × 10^{−4}, and 1.5 × 10^{−3} × 2π(0.080) ≈ 7.54 × 10^{−4}.'
- id: physics-2/magnetic-fields-and-forces/thick-wires-cables-and-toroids/ladder/rung-3-a-pipe
  title: 'Rung 3: a pipe'
  q: A straight copper pipe has an inner radius of 4.0 mm and an outer radius of 6.0 mm. A steady 60 A runs along it, spread evenly over the metal. Find the field 3.0 mm, 5.0 mm and 6.0 mm from the center.
  steps:
  - do: 'At 3.0 mm: I_{enc} = 0, so B = 0.'
    because: The circle lies in the hollow part, where there is no current.
  - do: 'At 5.0 mm: I_{enc} = 60 × [[5.0² − 4.0²|6.0² − 4.0²]] = 60 × [[9|20]] = 27 A.'
    because: The metal is a ring, and its area is π times the difference of the squares. The π cancels.
  - do: B = 2 × 10^{−7} × [[27|0.0050]] ≈ 1.1 × 10^{−3} T.
    because: Only these 27 A lie inside the circle.
  - do: 'At 6.0 mm: B = 2 × 10^{−7} × [[60|0.0060]] = 2.0 × 10^{−3} T.'
    because: At the surface the circle holds the whole current.
  a: zero, about 1.1 mT and 2.0 mT
  check: 'The other 33 A lie outside the circle at 5.0 mm: 60 × [[36 − 25|20]] = 33, and 27 + 33 = 60. The circle at 3.0 mm holds none of the metal. At the surface all 60 A count: 20 A at 2 cm give 200 μT, so 60 A at 0.60 cm give 200 × 3 × [[2|0.60]] = 2,000 μT. Measured against that, the field at 5.0 mm is 2.0 mT × [[27|60]] × [[6.0|5.0]] = 1.08 mT.'
- id: physics-2/magnetic-fields-and-forces/thick-wires-cables-and-toroids/ladder/rung-4-a-ring-that-finds-a-leak
  title: 'Rung 4: a ring that finds a leak'
  q: A safety device has a sensor ring that closes around both wires of a power cord. In a test with direct current, a steady 8.00 A runs out through one wire and a steady 7.97 A runs back through the other. Count the outgoing current as plus. What is the sum of B · ds along a closed path in the air, once around both wires? What does it tell you?
  steps:
  - do: I_{enc} = 8.00 − 7.97 = 0.03 A.
    because: Both wires pass through the path, in opposite directions.
  - do: The sum is (4π × 10^{−7})(0.03) ≈ 3.8 × 10^{−8} T·m.
    because: Ampere's law needs only the net current, wherever the wires sit inside the path.
  - do: The missing 0.03 A comes back some other way, for example through a damp wall.
    because: The currents are steady, so charge does not pile up along the way. What goes out comes back, and here not all of it comes back through the cord.
  a: |-
    about 3.8 × 10^{−8} T·m
    A current of 0.03 A leaks out of the cord's circuit.
  check: 'Wire by wire: μ_{0} × 8.00 A ≈ 1.0053 × 10^{−5} T·m one way and μ_{0} × 7.97 A ≈ 1.0015 × 10^{−5} T·m the other way, which leaves 3.8 × 10^{−8} T·m. In a sound cord the two are equal, and the sensor shows nothing, however large the current is.'
- id: physics-2/magnetic-fields-and-forces/thick-wires-cables-and-toroids/ladder/rung-5-a-ring-with-a-lowest-field
  title: 'Rung 5: a ring with a lowest field'
  q: A toroid reaches from 6.0 cm to 9.0 cm from the center of the hole. Its wire carries 2.5 A. The field must be at least 5.0 mT everywhere inside the ring. How many turns does it need, and how strong is the field where it is strongest?
  steps:
  - do: The weakest field is at the outer edge, 9.0 cm out.
    because: B = [[μ_{0}NI|2πr]] falls with r.
  - do: N = [[Br|(2 × 10^{−7})I]] = [[(5.0 × 10^{−3})(0.090)|(2 × 10^{−7})(2.5)]] = 900 turns.
    because: Solve for N, with the distance of the weakest place.
  - do: 'At the inner edge: 5.0 × [[9.0|6.0]] = 7.5 mT.'
    because: The field grows as the distance shrinks, in the same ratio.
  a: "900 turns\n7.5 mT at the inner edge"
  check: 'Direct: 2 × 10^{−7} × [[900 × 2.5|0.090]] = 5.0 × 10^{−3} T at the outer edge, and 2 × 10^{−7} × [[900 × 2.5|0.060]] = 7.5 × 10^{−3} T at the inner one.'
```

## Flash cards

```quarry-flash
- id: physics-2/magnetic-fields-and-forces/thick-wires-cables-and-toroids/flash/a-circle-inside-a-solid-wire
  q: A solid wire has its current spread evenly over it. A circle around its axis has half of the wire's radius. Which part of the current does it hold?
  a: A quarter, because the area grows with the square of the radius.
- id: physics-2/magnetic-fields-and-forces/thick-wires-cables-and-toroids/flash/where-is-the-field-of-a
  q: Where is the field of a solid wire with an even current the strongest?
  a: At its surface.
- id: physics-2/magnetic-fields-and-forces/thick-wires-cables-and-toroids/flash/what-is-the-field-in-the
  q: What is the field in the hole of a toroid, and why?
  a: Close to zero. By symmetry a field there could only run along circles around the axis, and a circle in the hole has no current through it.
```
