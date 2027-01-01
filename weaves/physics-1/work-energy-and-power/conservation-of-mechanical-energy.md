---
id: "2addab93-c999-5ab7-a78f-0c5944f8b073"
slug: conservation-of-mechanical-energy
title: Conservation of mechanical energy
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/work-energy-and-power/conservation-of-mechanical-energy
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Conservation of mechanical energy

## In plain words

On a swing you trade height for speed and speed for height, again and again. At the highest points you stop for an instant, and at the lowest point you move fastest. Add your kinetic and your potential energy, and you have the **mechanical energy**. While gravity and springs are the only forces that do work, that sum keeps one value. This is the **conservation of mechanical energy**. To conserve means here to keep the same, not to use sparingly. It lets you skip the middle of a story. Pick two moments, write kinetic plus potential energy for each, and set them equal. The path between them and the time it took never enter. On a real swing the air takes a little each time. These problems leave that out.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Energy (J) of a falling 2 kg ball
    data:
      values:
      - h: 0
        E: 98
      - h: 5
        E: 98
    layer:
    - mark: line
      encoding:
        x:
          field: h
          type: quantitative
          title: Distance fallen (m)
        "y":
          field: E
          type: quantitative
          title: Energy (J)
          scale:
            domain:
            - 0
            - 120
    - mark: line
      data:
        values:
        - h: 0
          E: 98
        - h: 5
          E: 0
      encoding:
        x:
          field: h
          type: quantitative
        "y":
          field: E
          type: quantitative
    - mark: line
      data:
        values:
        - h: 0
          E: 0
        - h: 5
          E: 98
      encoding:
        x:
          field: h
          type: quantitative
        "y":
          field: E
          type: quantitative
    - mark: text
      data:
        values:
        - h: 2.5
          E: 100
          label: K + U = 98 J
        - h: 1.35
          E: 77
          label: U
        - h: 3.65
          E: 77
          label: K
      encoding:
        x:
          field: h
          type: quantitative
        "y":
          field: E
          type: quantitative
        text:
          field: label
caption: A 2 kg ball dropped from 5 m, with no air resistance. U falls from 98 J to 0 while K climbs from 0 to 98 J, and the sum stays level.
```

![Energy (J) of a falling 2 kg ball. Energy (J) by Distance fallen (m). Solid line: 98 at 0 and 98 at 5. Dashed line: 98 at 0 and 0 at 5. Dotted line: 0 at 0 and 98 at 5. Marked: K + U = 98 J, U and K.](./assets/diagrams/conservation-of-mechanical-energy-picture-1.svg)

## Why it works

Split the net work into two parts: W_{c}, done by the forces whose potential energies are counted in U, which here are gravity and springs, and W_{nc}, done by all other forces. The work-energy theorem then reads W_{c} + W_{nc} = ΔK. Put −ΔU in place of W_{c} and move it to the other side: W_{nc} = ΔK + ΔU. The right side is the change in K + U. So if the other forces do no work, K + U does not change. A smooth track that stays in place exerts such a force, and so does the rope of a swing. Both act at a right angle to the motion at every moment, so they steer and do no work.

## The rule

The mechanical energy of an object is E = K + U, where U is the sum of its potential energies: here U_{g} + U_{s}, and that of any other conservative force that acts, such as a magnet's. In every case W_{nc} = ΔK + ΔU = ΔE. If W_{nc} = 0, then K_{i} + U_{i} = K_{f} + U_{f}. If kinetic friction is the only other force that does work, W_{nc} is not 0: over a slide of length d on a surface at rest, a steady friction force f_{k} takes f_{k}d out of K + U.

## How to do it

1. Choose two moments: one where you know the most, and one that holds what you want.
2. Go through the forces between them. Gravity, springs and any other force whose potential energy you count go into U, and never into W_{nc} as well. A force at a right angle to the motion does no work. If any other force does work, use the next lesson.
3. Choose the level y = 0, often the lowest point.
4. Write K_{i} + U_{i} = K_{f} + U_{f}, with a term for gravity and one for each spring, and cross out what is 0.
5. Solve with letters first. If every term holds the mass, it cancels.

## Table

```quarry-table
head:
- Words in the question
- What they tell you
rows:
- - '"starts from rest", "comes to a stop"'
  - K = 0
- - the top of a throw straight up
  - K = 0
- - the top of a throw at an angle
  - 'K is not 0: the sideways speed is left'
- - at the level you chose as y = 0
  - U_{g} = 0
- - the spring is relaxed
  - U_{s} = 0
```

## Worked example

```quarry-example
id: physics-1/work-energy-and-power/conservation-of-mechanical-energy/example
title: On a swing
q: The seat of a swing is let go from rest 1.9 m above the ground. At its lowest point it is 0.50 m above the ground. How fast is it moving there, and how fast is it when it is 1.0 m above the ground? Leave out air resistance.
steps:
- do: 'Forces: gravity goes into U_{g}. The ropes pull at a right angle to the motion and do no work.'
  because: So K + U_{g} is conserved. Take y = 0 at the ground.
- do: mg × 1.9 = [[1|2]]mv² + mgy, so v² = 2g(1.9 − y).
  because: It starts from rest. Every term holds m, so the mass cancels, and it is no loss that nobody told you.
- do: 'At y = 0.50 m: v² = 2 × 9.8 × 1.4 = 27.44, so v ≈ 5.24 m/s.'
  because: The seat has dropped by 1.4 m.
- do: 'At y = 1.0 m: v² = 2 × 9.8 × 0.90 = 17.64, so v = 4.2 m/s.'
  because: The same formula with the other height.
a: |-
  about 5.24 m/s at the lowest point
  4.2 m/s at 1.0 m
check: For each kilogram, the energy at the start is 9.8 × 1.9 = 18.62 J. At the lowest point it is 13.72 + 4.90 = 18.62 J, and at 1.0 m it is 8.82 + 9.80 = 18.62 J.
```

## The trap

Counting gravity twice. Once mgy is in U, the work of gravity is in the equation already. Do not add it again as a work. Gravity and springs go into U, and only the other forces go into W_{nc}.

## Other ways to see it

```quarry-ways
- label: Two glasses of water
  text: Pour water back and forth between two glasses, one marked K and one marked U. Either can be full or empty, but the water in the two together stays the same. Sliding over a rough floor would be a leak, and a push from outside, along the motion, would be a tap.
- label: With numbers
  text: Follow a 2 kg ball that is dropped from 5 m, with no air resistance. Its weight is 19.6 N, so each meter of fall moves 19.6 J from U to K.
  visual:
    kind: value_rows
    params:
      headings:
      - Height
      - U
      - K
      rows:
      - - "5 m"
        - "98 J"
        - "0 J"
      - - "3 m"
        - "58.8 J"
        - "39.2 J"
      - - "1 m"
        - "19.6 J"
        - "78.4 J"
      - - "0 m"
        - "0 J"
        - "98 J"
      focus: []
    caption: Every row adds up to 98 J.
- label: Two slides, one speed
  text: One smooth slide runs straight down. Another has dips and humps, none as high as its top, and starts and ends at the same heights. Whoever takes either from rest arrives at the same speed, because K + U compares only the two ends. The times may differ. Comparing the two ends says nothing about time.
```

## Common mistakes

```quarry-counter
- wrong: A heavier child reaches the bottom of a smooth slide faster.
  why: In mgh = [[1|2]]mv² the mass is on both sides and cancels. Twice the mass has twice the energy and also needs twice as much for the same speed.
  right: Without friction and air resistance, v = √{2gh} for every mass.
- wrong: A kicked ball has K = 0 at the top of its arc.
  why: Only the vertical part of its velocity is 0 there. It is moving sideways.
  right: K is smallest at the top, and it is 0 only for a throw straight up.
```

## Tips

- Try an extreme case on your formula. With no drop, v² = 2gh gives no speed, as it should.
- Comparing two moments by energy gives a speed, not a direction or a time. For those, go back to forces and kinematics.

## Reminders

```quarry-remind
- skill: Conservative forces and potential energy
  text: U_{g} = mgy from the level you chose, and U_{s} = [[1|2]]kx² from the relaxed length.
- skill: Uniform circular motion and turns
  text: On a circle of radius r, the forces along the radius must add up to [[mv²|r]] toward the center.
```

## Practice ladder

```quarry-ladder
- id: physics-1/work-energy-and-power/conservation-of-mechanical-energy/ladder/rung-1-how-high-does-it-go
  title: 'Rung 1: how high does it go'
  q: A cork leaves a bottle straight up at 7.0 m/s. How far above the bottle does it rise, if air resistance is left out?
  steps:
  - do: '[[1|2]]mv_{i}² + 0 = 0 + mgh.'
    because: Take y = 0 at the bottle. At the top the cork stops for an instant, so K_{f} = 0.
  - do: h = [[v_{i}²|2g]] = [[49|19.6]] = 2.5 m.
    because: The mass cancels.
  a: "2.5 m"
  check: By kinematics the rise takes [[7.0|9.8]] ≈ 0.714 s at an average of 3.5 m/s, and 3.5 × 0.714 ≈ 2.5 m.
- id: physics-1/work-energy-and-power/conservation-of-mechanical-energy/ladder/rung-2-a-ball-over-a-wall
  title: 'Rung 2: a ball over a wall'
  q: A ball is kicked from the ground at 15 m/s and barely clears a wall 4.0 m high. How fast is it moving as it passes over the top of the wall? The angle of the kick is not given. Leave out air resistance.
  steps:
  - do: '[[1|2]]mv_{i}² = [[1|2]]mv_{f}² + mgy, with y = 4.0 m.'
    because: Gravity is the only force in flight. K depends on the speed and not on its direction, so the angle is not needed.
  - do: v_{f}² = 15² − 2 × 9.8 × 4.0 = 225 − 78.4 = 146.6.
    because: Multiply by 2 and divide by m.
  - do: v_{f} ≈ 12.1 m/s.
    because: √{146.6} ≈ 12.1.
  a: about 12.1 m/s
  check: By kinematics v_{y}² falls by 2 × 9.8 × 4.0 = 78.4 and v_{x} does not change, so v² falls by 78.4 for any angle that clears the wall.
- id: physics-1/work-energy-and-power/conservation-of-mechanical-energy/ladder/rung-3-spring-to-height
  title: 'Rung 3: spring to height'
  q: A toy launcher squeezes a light spring with k = 320 N/m by 0.050 m and shoots a 0.020 kg foam dart straight up. How high above its starting point does the dart rise? Leave out friction and air resistance.
  steps:
  - do: 'At the start: K = 0, U_{g} = 0 and U_{s} = [[1|2]] × 320 × 0.050² = 0.40 J.'
    because: Take y = 0 where the dart starts, with the spring squeezed.
  - do: 'At the top: K = 0, U_{s} = 0 and U_{g} = 0.020 × 9.8 × h = 0.196h.'
    because: The dart has left the spring and stops for an instant.
  - do: "0.40 = 0.196h, so h ≈ 2.04 m."
    because: K + U is the same at both moments.
  a: about 2.04 m
  check: "0.020 × 9.8 × 2.04 ≈ 0.40 J. Here the mass does not cancel: a dart twice as heavy would rise half as far."
- id: physics-1/work-energy-and-power/conservation-of-mechanical-energy/ladder/rung-4-two-buckets-on-one-rope
  title: 'Rung 4: two buckets on one rope'
  q: Buckets of 6.0 kg and 4.0 kg hang from the two ends of a light rope over a light, smooth pulley. They are let go from rest. How fast do they move when the heavier one has dropped 1.2 m?
  steps:
  - do: ΔU_{g} = −6.0 × 9.8 × 1.2 + 4.0 × 9.8 × 1.2 = −70.56 + 47.04 = −23.52 J.
    because: Take both buckets together. One goes down 1.2 m and the other goes up 1.2 m.
  - do: ΔK = +23.52 J = [[1|2]] × (6.0 + 4.0) × v².
    because: The rope gives both the same speed. It pulls one bucket back as hard as it pulls the other on, over equal distances, so its two works cancel.
  - do: v² = 4.704, so v ≈ 2.17 m/s.
    because: Divide 23.52 by 5.0 and take the root.
  a: about 2.17 m/s
  check: By Newton's second law a = [[(6.0 − 4.0) × 9.8|10]] = 1.96 m/s², and v² = 2 × 1.96 × 1.2 = 4.704.
- id: physics-1/work-energy-and-power/conservation-of-mechanical-energy/ladder/rung-5-the-pull-of-the-cord
  title: 'Rung 5: the pull of the cord'
  q: A 0.30 kg lantern hangs on a cord. Its center is 0.80 m below the hook. Someone pulls it aside until it is 0.20 m higher, with the cord tight, and lets go. How hard does the cord pull on it as it swings through the lowest point?
  steps:
  - do: v² = 2 × 9.8 × 0.20 = 3.92.
    because: 'Energy first: mgh = [[1|2]]mv², and the cord does no work.'
  - do: T − mg = [[mv²|r]], with r = 0.80 m.
    because: 'Then Newton: the lantern moves on a circle around the hook, and at the lowest point the net force must point up, toward the center.'
  - do: T = 0.30 × 9.8 + [[0.30 × 3.92|0.80]] = 2.94 + 1.47 = 4.41 N.
    because: Add the weight to both sides.
  a: "4.41 N, one and a half times the weight"
  check: With letters T = mg(1 + [[2h|r]]), and 1 + [[0.40|0.80]] = 1.5, so T = 1.5 × 2.94 = 4.41 N.
```

## Flash cards

```quarry-flash
- id: physics-1/work-energy-and-power/conservation-of-mechanical-energy/flash/when-does-k-u-stay
  q: When does K + U stay the same?
  a: When the forces that have no potential energy do no net work, W_{nc} = 0. That is so when only gravity and springs do work.
- id: physics-1/work-energy-and-power/conservation-of-mechanical-energy/flash/why-do-the-ropes-of-a
  q: Why do the ropes of a swing not change its mechanical energy?
  a: They pull at a right angle to the motion at every moment, so they do no work.
- id: physics-1/work-energy-and-power/conservation-of-mechanical-energy/flash/a-falling-stone-loses-12-j
  q: A falling stone loses 12 J of potential energy, and air resistance is left out. What happens to its kinetic energy?
  a: It grows by 12 J.
```
