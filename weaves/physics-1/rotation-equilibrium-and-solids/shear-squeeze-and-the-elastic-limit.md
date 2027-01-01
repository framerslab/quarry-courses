---
id: "6ac7ffc0-be8d-5aea-9277-128541bf5f62"
slug: shear-squeeze-and-the-elastic-limit
title: Shear, squeeze and the elastic limit
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/rotation-equilibrium-and-solids/shear-squeeze-and-the-elastic-limit
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Shear, squeeze and the elastic limit

## In plain words

Press your palm on a thick rubber eraser and push sideways. The top moves over, the bottom stays, and the block leans. That is **shear**. Now picture a rubber ball deep under water, where the water presses in from every side. It keeps its shape and gets a little smaller. That is an all-round squeeze. Each has a stress, a strain and a stiffness number of its own, as stretching does. In all three, the change grows in step with the load only while the load is small enough. Take the load off then, and the body springs back. Go past the **elastic limit** and part of the change stays, as when you bend a paper clip open.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 3
    - 1
    - 3
    - Δx
  - - 7
    - 3
    - 10
    - 3
    - F
  - - 0
    - 0
    - -3
    - 0
    - −F
  guides:
  - - 0
    - 0
    - 0
    - 3
  - - 0
    - 0
    - 1
    - 3
  - - 1
    - 3
    - 7
    - 3
  - - 6
    - 0
    - 7
    - 3
  angle: []
caption: A block seen from the side, 6 units wide, with only the level forces drawn. The floor also keeps it from tipping. The force F acts along its top, and the floor holds its bottom with −F. The upright dashed line is where its left side stood. The top has slid Δx = 1 unit at a height of h = 3 units, so the shear strain is [[1|3]], drawn far larger than in a real pad.
```

![Δx from (0, 3) to (1, 3). F from (7, 3) to (10, 3). −F from (0, 0) to (−3, 0). Dashed guides: (0, 0) to (0, 3); (0, 0) to (1, 3); (1, 3) to (7, 3); (6, 0) to (7, 3).](./assets/diagrams/shear-squeeze-and-the-elastic-limit-picture-1.svg)

## Why it works

A sideways push is shared out over the whole face it acts along, so the stress is again force over area. The strain has to be a fraction, so that a thick block and a thin one of the same material can be compared. In a metal, a small load moves the atoms a tiny way from their places, and the bonds between them pull back like small springs. That is why the change is in step with the load. Past the elastic limit, layers of atoms slip over one another and settle in new places. When the load comes off, they stay there.

## The rule

Shear: [[F|A]] = S · [[Δx|h]], where F acts along a face of area A, h is the distance between that face and the held one, and S is the **shear modulus**. Squeeze: ΔP = −B · [[ΔV|V_{0}]], where ΔP is the added pressure (the force that presses straight in on each square meter) and B is the **bulk modulus**. A bar is a spring with k = [[YA|L_{0}]], and stretching it by ΔL stores the energy [[1|2]]kΔL² = [[1|2]]FΔL. All of this holds for small strains, as long as stress and strain grow in step. The elastic limit is the largest stress from which a body goes back to its first size and shape.

## How to do it

1. Say what the load does: it changes a length, it slides one face past another, or it presses from every side.
2. Find the area that goes with it, in m²: across the force for a stretch, along the force for a shear. A squeeze needs no area, only the rise in pressure.
3. Work out the stress. Where a problem gives a limit, check that the stress is below it. If it is higher, stop, because the formulas do not hold there. Where a problem gives none, as in this lesson, take stress and strain to grow in step.
4. Divide the stress by the modulus to get the size of the strain. In a squeeze the volume gets smaller, so its strain is negative.
5. Multiply the strain by the size it is a fraction of: L_{0}, h or V_{0}.
6. For the energy stored in a stretched bar, take [[1|2]]FΔL.

## Table

```quarry-table
head:
- Load
- Stress
- Strain
- Modulus
rows:
- - Stretch or shorten, with F and ΔL as sizes
  - '[[F|A]], with A cut across the force'
  - '[[ΔL|L_{0}]]'
  - Young's modulus Y
- - Shear
  - '[[F|A]], with A lying along the force'
  - '[[Δx|h]]'
  - shear modulus S
- - All-round squeeze
  - ΔP
  - '[[ΔV|V_{0}]], negative when squeezed'
  - bulk modulus B
```

## Worked example

```quarry-example
id: physics-1/rotation-equilibrium-and-solids/shear-squeeze-and-the-elastic-limit/example
title: A rubber foot under a machine
q: A machine stands on a rubber pad glued to the floor. The pad is 10 cm by 10 cm and 4.0 cm thick, and its rubber has a shear modulus of 6.0 × 10^{5} Pa. As the machine runs, it pushes the top of the pad sideways with 90 N. How far does the top move?
steps:
- do: 'Area along the force: A = 0.10 · 0.10 = 0.010 m².'
  because: The push acts along the top face, so that face shares it.
- do: 'Stress: [[F|A]] = [[90|0.010]] = 9,000 Pa.'
  because: Shear stress is the force divided by the area it acts along.
- do: 'Strain: [[9,000|6.0 × 10^{5}]] = 0.015.'
  because: Strain is stress over modulus, here S.
- do: Δx = 0.015 · 0.040 = 6.0 × 10^{−4} m.
  because: The strain is Δx as a fraction of the thickness, h = 0.040 m.
a: "6.0 × 10^{−4} m, or 0.60 mm"
check: 'Treat the pad as a spring for sideways pushes: k = [[SA|h]] = [[6.0 × 10^{5} · 0.010|0.040]] = 1.5 × 10^{5} N/m, and [[90|1.5 × 10^{5}]] = 6.0 × 10^{−4} m.'
```

## The trap

Taking the wrong area for a shear. It is the face that the force lies along, not the side that the force points at. For the pad in the worked example that is the 10 cm by 10 cm top, never the 10 cm by 4.0 cm side.

## Other ways to see it

```quarry-ways
- label: As a deck of cards
  text: Push the top of a thick deck sideways and every card slides a little over the one below it. A deck twice as tall leans twice as far at the top, though each card has slid no more than before. So the fair measure of shear is the slide divided by the height, [[Δx|h]].
- label: As a spring
  text: Turn ΔL = [[FL_{0}|AY]] round and it reads F = ([[YA|L_{0}]])ΔL, which is a spring's law. So a uniform bar, pulled a little along its length, is a spring with k = [[YA|L_{0}]]. A longer bar is a softer spring and a thicker one is stiffer, though Y is the same for both.
- label: As a graph
  text: 'Load a metal bar more and more, and plot the stress against the strain. At first the line is straight, and its slope is Y. Higher up it bends over: a little more stress now gives a lot more strain. Past the elastic limit, which for steel lies close to the bend, the bar will not go all the way back.'
  visual:
    kind: vega_lite
    params:
      spec:
        title: Stress and strain of a metal bar
        data:
          values:
          - e: 0
            s: 0
          - e: 0.125
            s: 250
          - e: 0.2
            s: 262
          - e: 0.4
            s: 275
          - e: 0.6
            s: 285
        mark: line
        encoding:
          x:
            field: e
            type: quantitative
            title: Strain (%)
          "y":
            field: s
            type: quantitative
            title: Stress (10⁶ Pa)
    caption: A sketch with made-up numbers for a steel bar. The straight part ends at 250 × 10^{6} Pa and a strain of 0.125%, which is 0.00125. So its slope is Y = 250 × 10^{6} ÷ 0.00125 = 2.0 × 10^{11} Pa.
```

## Common mistakes

```quarry-counter
- wrong: Steel is not elastic, because it hardly stretches.
  why: In physics, elastic means that a body goes back to its first size when the load comes off. How far it stretches on the way is a matter of stiffness.
  right: Steel is elastic up to its elastic limit, and it is far stiffer than rubber.
- wrong: Two wires of the same steel and the same thickness are equally stiff springs.
  why: They share Y, but k = [[YA|L_{0}]] has the length in the bottom.
  right: The shorter wire is the stiffer spring. Cut a wire in half, and each half has twice the k.
```

## Tips

- A modulus comes out in pascals and a spring constant in N/m. The units tell you which of the two you have found.
- For a metal part, a strain above about 0.01 nearly always means a slip in the units or a load past the elastic limit.

## Reminders

```quarry-remind
- skill: Static equilibrium and elasticity
  text: 'Stress over strain is the modulus: 100 N on 10^{−5} m² is 10^{7} Pa, and with Y = 10^{11} Pa the strain is 10^{−4}.'
- skill: Potential energy and energy curves
  text: 'A spring stretched by x holds [[1|2]]kx²: with k = 200 N/m and x = 0.10 m, that is 1.0 J.'
```

## Practice ladder

```quarry-ladder
- id: physics-1/rotation-equilibrium-and-solids/shear-squeeze-and-the-elastic-limit/ladder/rung-1-from-a-stretch-back-to-a-stress
  title: 'Rung 1: from a stretch back to a stress'
  q: An aluminum strip 2.5 m long is pulled until it is 1.0 mm longer. Find its strain and the stress in it (Y = 7.0 × 10^{10} Pa).
  steps:
  - do: 'Strain: [[1.0 × 10^{−3}|2.5]] = 4.0 × 10^{−4}.'
    because: Strain is the change in length over the length before loading, both in meters.
  - do: 'Stress: 7.0 × 10^{10} · 4.0 × 10^{−4} = 2.8 × 10^{7} Pa.'
    because: σ = Yε.
  a: |-
    Strain 4.0 × 10^{−4}
    Stress 2.8 × 10^{7} Pa
  check: 'Forward again: 2.8 × 10^{7} ÷ (7.0 × 10^{10}) · 2.5 = 1.0 × 10^{−3} m.'
- id: physics-1/rotation-equilibrium-and-solids/shear-squeeze-and-the-elastic-limit/ladder/rung-2-the-largest-pull
  title: 'Rung 2: the largest pull'
  q: A round steel rod has radius 4.0 mm and an elastic limit of 2.5 × 10^{8} Pa. What is the largest pull after which it returns to its first length? How much longer is a 1.0 m rod under that pull (Y = 2.0 × 10^{11} Pa, with stress and strain in step up to the limit)?
  steps:
  - do: 'Area: π · (4.0 × 10^{−3})² ≈ 5.03 × 10^{−5} m².'
    because: The pull runs along the rod, so the area across it is a circle.
  - do: F = 2.5 × 10^{8} · 5.03 × 10^{−5} ≈ 1.26 × 10^{4} N.
    because: Force is stress times area, taken at the limit.
  - do: 'Strain: [[2.5 × 10^{8}|2.0 × 10^{11}]] = 1.25 × 10^{−3}, so ΔL = 1.25 × 10^{−3} m.'
    because: The rod is 1.0 m long, so its stretch in meters equals its strain.
  a: |-
    About 1.26 × 10^{4} N
    1.25 mm longer
  check: 'In mm², the area is about 50.3 and the limit is 250 N on each: 50.3 · 250 ≈ 12,600 N.'
- id: physics-1/rotation-equilibrium-and-solids/shear-squeeze-and-the-elastic-limit/ladder/rung-3-squeezing-water
  title: 'Rung 3: squeezing water'
  q: Deep in the sea, the pressure is 1.1 × 10^{7} Pa higher than at the surface. How much volume does 1.0 m³ of water from the surface lose when it is taken there (B = 2.2 × 10^{9} Pa for water)?
  steps:
  - do: '[[ΔV|V_{0}]] = −[[ΔP|B]] = −[[1.1 × 10^{7}|2.2 × 10^{9}]] = −0.0050.'
    because: Turn ΔP = −B · [[ΔV|V_{0}]] round. The minus sign says that the volume gets smaller.
  - do: ΔV = −0.0050 · 1.0 = −0.0050 m³.
    because: The strain is a fraction of the first volume.
  a: It loses 0.0050 m³, which is 5.0 liters
  check: "1.0 m³ is 1,000 liters, and 5.0 of 1,000 is 0.50%, the same fraction. Water gives very little, even under a great load."
- id: physics-1/rotation-equilibrium-and-solids/shear-squeeze-and-the-elastic-limit/ladder/rung-4-a-cable-as-a-spring
  title: 'Rung 4: a cable as a spring'
  q: 'Go back to the gangplank''s steel cable: 4.0 m long, cross-section 3.0 × 10^{−5} m², pulled with 630 N. Find its spring constant and the energy it holds while stretched (Y = 2.0 × 10^{11} Pa).'
  steps:
  - do: k = [[YA|L_{0}]] = [[2.0 × 10^{11} · 3.0 × 10^{−5}|4.0]] = 1.5 × 10^{6} N/m.
    because: Y and the cable's two sizes set how stiff it is as a spring.
  - do: ΔL = [[F|k]] = [[630|1.5 × 10^{6}]] = 4.2 × 10^{−4} m.
    because: A spring pulled with force F stretches by F over k.
  - do: 'Energy: [[1|2]]FΔL = [[1|2]] · 630 · 4.2 × 10^{−4} ≈ 0.13 J.'
    because: The pull grows evenly from 0 to 630 N, so its average over the stretch is half of 630 N.
  a: |-
    k = 1.5 × 10^{6} N/m
    About 0.13 J
  check: The stretch agrees with the 0.42 mm of the earlier lesson, and [[1|2]]kΔL² = [[1|2]] · 1.5 × 10^{6} · (4.2 × 10^{−4})² ≈ 0.13 J.
```

## Flash cards

```quarry-flash
- id: physics-1/rotation-equilibrium-and-solids/shear-squeeze-and-the-elastic-limit/flash/what-is-the-elastic-limit
  q: What is the elastic limit?
  a: The largest stress from which a body goes back to its first size and shape.
- id: physics-1/rotation-equilibrium-and-solids/shear-squeeze-and-the-elastic-limit/flash/which-area-goes-into-a-shear
  q: Which area goes into a shear stress?
  a: The face that the force lies along, not the side that it points at.
- id: physics-1/rotation-equilibrium-and-solids/shear-squeeze-and-the-elastic-limit/flash/why-does-the-squeeze-law
  q: Why does the squeeze law, ΔP = −B · [[ΔV|V_{0}]], have a minus sign?
  a: More pressure means less volume, so ΔV is negative when ΔP is positive. The minus sign keeps B positive.
```
