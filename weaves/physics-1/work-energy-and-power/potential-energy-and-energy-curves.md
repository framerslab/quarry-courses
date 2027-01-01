---
id: "8058812c-b538-5f04-981c-3f9f99823e17"
slug: potential-energy-and-energy-curves
title: Potential energy and energy curves
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/work-energy-and-power/potential-energy-and-energy-curves
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Potential energy and energy curves

## In plain words

Draw the potential energy of an object at every position, and the graph looks like a landscape with hills and valleys. Read it like one. The force always pushes downhill, and a steeper slope means a stronger push. At the bottom of a valley there is no force, and after a small nudge the object comes back. On top of a hill there is no force either, but a nudge sends the object away. Now draw a level line at the object's total energy, kinetic plus potential. Where the curve is below the line, the object can be, and the gap between them is its kinetic energy. Where a sloping part of the curve meets the line the gap is gone. There the object stops for an instant and turns back.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: U (J) against position (m)
    data:
      values:
      - x: 0.5
        U: 8
      - x: 0.6
        U: 7.14
      - x: 0.7
        U: 6.356
      - x: 0.8
        U: 5.648
      - x: 0.9
        U: 5.012
      - x: 1
        U: 4.444
      - x: 1.1
        U: 3.944
      - x: 1.2
        U: 3.508
      - x: 1.3
        U: 3.132
      - x: 1.4
        U: 2.816
      - x: 1.5
        U: 2.556
      - x: 1.6
        U: 2.348
      - x: 1.7
        U: 2.192
      - x: 1.8
        U: 2.084
      - x: 1.9
        U: 2.02
      - x: 2
        U: 2
      - x: 2.1
        U: 2.02
      - x: 2.2
        U: 2.076
      - x: 2.3
        U: 2.168
      - x: 2.4
        U: 2.292
      - x: 2.5
        U: 2.444
      - x: 2.6
        U: 2.624
      - x: 2.7
        U: 2.828
      - x: 2.8
        U: 3.052
      - x: 2.9
        U: 3.296
      - x: 3
        U: 3.556
      - x: 3.1
        U: 3.828
      - x: 3.2
        U: 4.112
      - x: 3.3
        U: 4.404
      - x: 3.4
        U: 4.7
      - x: 3.5
        U: 5
      - x: 3.6
        U: 5.3
      - x: 3.7
        U: 5.596
      - x: 3.8
        U: 5.888
      - x: 3.9
        U: 6.172
      - x: 4
        U: 6.444
      - x: 4.1
        U: 6.704
      - x: 4.2
        U: 6.948
      - x: 4.3
        U: 7.172
      - x: 4.4
        U: 7.376
      - x: 4.5
        U: 7.556
      - x: 4.6
        U: 7.708
      - x: 4.7
        U: 7.832
      - x: 4.8
        U: 7.924
      - x: 4.9
        U: 7.98
      - x: 5
        U: 8
      - x: 5.1
        U: 7.98
      - x: 5.2
        U: 7.916
      - x: 5.3
        U: 7.808
      - x: 5.4
        U: 7.652
      - x: 5.5
        U: 7.444
      - x: 5.6
        U: 7.184
      - x: 5.7
        U: 6.868
      - x: 5.8
        U: 6.492
      - x: 5.9
        U: 6.056
      - x: 6
        U: 5.556
      - x: 6.1
        U: 4.988
      - x: 6.2
        U: 4.352
      - x: 6.3
        U: 3.644
      - x: 6.4
        U: 2.86
      - x: 6.5
        U: 2
    layer:
    - mark: line
      encoding:
        x:
          field: x
          type: quantitative
          title: Position x (m)
          scale:
            domain:
            - 0
            - 7
        "y":
          field: U
          type: quantitative
          title: U (J)
          scale:
            domain:
            - 0
            - 10
    - mark:
        type: rule
        strokeDash:
        - 4
        - 3
      data:
        values:
        - U: 5
      encoding:
        "y":
          field: U
          type: quantitative
    - mark: text
      data:
        values:
        - x: 2
          U: 0.4
          label: valley
        - x: 5
          U: 8.2
          label: hill
        - x: 2.1
          U: 5.1
          label: E = 5 J
      encoding:
        x:
          field: x
          type: quantitative
        "y":
          field: U
          type: quantitative
        text:
          field: label
caption: With a total energy of 5 J, an object in the valley moves between about x = 0.9 m and x = 3.5 m, where the curve crosses the dashed line.
```

![U (J) against position (m). U (J) by Position x (m). From 8 at 0.5 down to 2 at 2, up to 8 at 5 and down to 2 at 6.5. A dashed line at 5. Marked: valley, hill and E = 5 J.](./assets/diagrams/potential-energy-and-energy-curves-picture-1.svg)

## Why it works

The slope rule is the definition ΔU = −W_{c} used on a short step. While the object moves by Δx, the force does the work F_{x}Δx, so ΔU = −F_{x}Δx. Divide by Δx and F_{x} = −[[ΔU|Δx]]. The minus sign is what "downhill" means: where U rises to the right, the force points left. The level line comes from the work-energy theorem. If this force is the only one that does work, then ΔK = W_{c} = −ΔU. What U loses, K gains, so the sum K + U keeps one value E. And since K is never negative, the object is never found where U is greater than E.

## The rule

Along a line, the force is the slope of the U graph with its sign changed. Where the graph is straight, F_{x} = −[[ΔU|Δx]]. Where it bends, this is the average force over the step Δx. In the limit of ever shorter steps it becomes the force at one place. An **equilibrium** is a place where the force is 0, so the slope is 0. (In a graph made of straight pieces, think of each corner as slightly rounded.) The bottom of a valley is a stable equilibrium, and the top of a hill is an unstable one. If no other force does work, E = K + U is constant and K = E − U. The object stays where U ≤ E. A **turning point** is a place where U = E and the curve is not level: there K = 0 and the object turns back.

## How to do it

1. Find E. Add K and U at one moment you know. If the object is released from rest, E is the value of U there.
2. Draw a level line at E. Going left and right from the object, mark where the curve first climbs through it: these are the turning points.
3. For the kinetic energy at any place, take E − U there. For the speed, solve K = [[1|2]]mv².
4. For the force at a place, take the slope of the curve and change its sign.
5. For the equilibria, look for level places: valley, stable; hilltop, unstable.

## Table

```quarry-table
head:
- The U graph
- The force F_{x}
- What the object does
rows:
- - Rises to the right
  - negative, to the left
  - is pushed toward smaller x
- - Falls to the right
  - positive, to the right
  - is pushed toward larger x
- - Bottom of a valley
  - "0"
  - 'comes back after a nudge: stable'
- - Top of a hill
  - "0"
  - 'leaves after a nudge: unstable'
- - Level stretch
  - "0"
  - 'stays wherever it is put at rest: neutral'
```

## Worked example

```quarry-example
id: physics-1/work-energy-and-power/potential-energy-and-energy-curves/example
title: A cart between magnets
q: A 0.75 kg cart runs without friction on a straight, level track, and magnets at both ends push on it. The graph shows its potential energy. It is released from rest at x = 1.0 m. Where does it turn back on the right, what is its top speed, and what force acts on it at x = 7 m?
visual:
  kind: vega_lite
  given: true
  params:
    spec:
      title: U (J) against position (m)
      data:
        values:
        - x: 0
          U: 12
        - x: 3
          U: 3
        - x: 5
          U: 3
        - x: 9
          U: 11
      mark: line
      encoding:
        x:
          field: x
          type: quantitative
          title: Position x (m)
        "y":
          field: U
          type: quantitative
          title: U (J)
          scale:
            domain:
            - 0
            - 12
  caption: 'Straight pieces: 12 J at x = 0, 3 J from x = 3 m to 5 m, and 11 J at x = 9 m.'
steps:
- do: The first piece falls by 9 J in 3 m, or 3 J for each meter. At x = 1.0 m, U = 12 − 3 = 9 J, so E = 9 J.
  because: At rest K = 0, and all the energy is potential.
- do: The last piece climbs from 3 J by 8 J in 4 m, or 2 J for each meter. It reaches 9 J after 3 m, at x = 8 m.
  because: The cart turns back where U = E.
- do: 'Top speed: K = 9 − 3 = 6 J, so v = √{[[2 × 6|0.75]]} = √{16} = 4.0 m/s, all the way from x = 3 m to x = 5 m.'
  because: K is largest where U is lowest.
- do: At x = 7 m the slope is +2 J/m, so F_{x} = −2 N.
  because: The force is the slope with its sign changed. It pushes to the left.
a: |-
  It turns back at x = 8 m
  Top speed: 4.0 m/s, between 3 m and 5 m
  Force at 7 m: 2 N to the left
check: From 5 m to 8 m the force of −2 N does −2 × 3 = −6 J of work, which takes away all of the 6 J.
```

## The trap

Reading the force from the height of the curve. The force is in the slope. At the top of a hill U is large and the force is 0. On a steep part near U = 0 the force can be large.

## Other ways to see it

```quarry-ways
- label: A landscape that nobody walks on
  text: The curve is a graph and not a track. The object moves left and right along x, on a straight line. The height of the curve only tells how much potential energy it has at each place.
- label: Try it on a spring
  text: Take U_{s} = [[1|2]]kx² with k = 100 N/m. From x = 0.10 m to 0.12 m, U climbs from 0.50 J to 0.72 J. The slope is 0.22 J ÷ 0.02 m = 11 J/m, so the force is −11 N. That is −kx at the middle of the step, x = 0.11 m.
  visual:
    kind: graph
    params:
      fn: square
      a: 50
      h: 0
      k: 0
      xr:
      - -0.25
      - 0.25
      yr:
      - 0
      - 3
      points:
      - - -0.2
        - 2
        - "2 J"
      - - 0
        - 0
        - relaxed
      - - 0.2
        - 2
        - "2 J"
    caption: 'U in joules against x in meters for k = 100 N/m: one valley, steeper the farther you go from the relaxed length.'
```

## Common mistakes

```quarry-counter
- wrong: At a turning point the object stops, so the force on it is 0.
  why: Its speed is 0 for an instant, but the curve slopes there, so the force is not 0. That force is what sends it back.
  right: At a turning point K = 0. The force is 0 only where the curve is level.
- wrong: A negative total energy E is impossible.
  why: The zero of U is a choice, so U can be negative, and E = K + U can be too.
  right: Only K cannot be negative. An object is found only where U ≤ E, and only on its own side of any hill that is higher than E.
```

## Tips

- Shade the parts of the graph where the curve is above the line for E. The object is never there, and it cannot jump across them.
- A joule per meter is a newton, so the unit of a slope tells you that it is a force.

## Reminders

```quarry-remind
- skill: Conservative forces and potential energy
  text: 'ΔU = −W_{c}: when the force does positive work, U goes down by as much.'
- skill: Work and the work-energy theorem
  text: W_{net} = ΔK. When only one force does work, its work alone is the change in K.
```

## Practice ladder

```quarry-ladder
- id: physics-1/work-energy-and-power/potential-energy-and-energy-curves/ladder/rung-1-force-from-a-straight-piece
  title: 'Rung 1: force from a straight piece'
  q: Between x = 2.0 m and x = 6.0 m, U climbs in a straight line from −3.0 J to 9.0 J. What is the force there?
  steps:
  - do: 'Slope: [[9.0 − (−3.0)|6.0 − 2.0]] = [[12|4.0]] = 3.0 J/m.'
    because: Rise over run, end minus start. It makes no difference that U is negative at first.
  - do: F_{x} = −3.0 N.
    because: Change the sign of the slope. One joule per meter is one newton.
  a: "3.0 N toward smaller x"
  check: Over the 4.0 m this force does −3.0 × 4.0 = −12 J of work, and −W_{c} = +12 J is the rise of U.
- id: physics-1/work-energy-and-power/potential-energy-and-energy-curves/ladder/rung-2-over-the-hill
  title: 'Rung 2: over the hill'
  q: In the lesson's first graph the valley is at 2 J and the hill at 8 J. A 3.0 kg object rests in the valley. How fast must you start it to get it over the hill?
  steps:
  - do: It needs more than E = 8 J, so more than K = 8 − 2 = 6 J in the valley.
    because: To get across, the line for E must lie above the top of the hill.
  - do: K = 6 J is v = √{[[2 × 6|3.0]]} = 2.0 m/s.
    because: Solve K = [[1|2]]mv².
  a: More than 2.0 m/s
  check: '[[1|2]] × 3.0 × 2.0² = 6.0 J, and 2 + 6 = 8 J, the height of the hill. At 2.0 m/s nothing would be left to carry it across.'
- id: physics-1/work-energy-and-power/potential-energy-and-energy-curves/ladder/rung-3-a-block-on-a-spring
  title: 'Rung 3: a block on a spring'
  q: A 0.25 kg block on a smooth table is tied to a spring with k = 40 N/m. It passes the relaxed position at 1.6 m/s. Where are its turning points, and how fast is it halfway to one of them?
  steps:
  - do: E = [[1|2]] × 0.25 × 1.6² + 0 = 0.32 J.
    because: At the relaxed position U_{s} = 0.
  - do: '[[1|2]] × 40 × x² = 0.32, so x² = 0.016 and x ≈ ±0.126 m.'
    because: At a turning point all of E is potential.
  - do: Halfway out U_{s} is one quarter of 0.32 J, which is 0.08 J, so K = 0.24 J.
    because: U_{s} grows with x², and half of x gives a quarter of x².
  - do: v = √{[[2 × 0.24|0.25]]} = √{1.92} ≈ 1.39 m/s.
    because: Solve K = [[1|2]]mv².
  a: |-
    x ≈ ±0.126 m
    about 1.39 m/s halfway out
  check: Three quarters of K is left halfway out, and √{0.75} × 1.6 ≈ 1.39.
- id: physics-1/work-energy-and-power/potential-energy-and-energy-curves/ladder/rung-4-two-valleys
  title: 'Rung 4: two valleys'
  q: The graph shows a U with two valleys. An object with E = 4 J starts in the left one, and only the force that belongs to U does work on it. Between which positions does it move, how large does K get, and can it ever be found at x = 5 m?
  visual:
    kind: vega_lite
    given: true
    params:
      spec:
        title: U (J) against position (m)
        data:
          values:
          - x: 0
            U: 5
          - x: 1
            U: 0
          - x: 3
            U: 5
          - x: 5
            U: 2
          - x: 6
            U: 6
        layer:
        - mark: line
          encoding:
            x:
              field: x
              type: quantitative
              title: Position x (m)
            "y":
              field: U
              type: quantitative
              title: U (J)
              scale:
                domain:
                - 0
                - 6
        - mark:
            type: rule
            strokeDash:
            - 4
            - 3
          data:
            values:
            - U: 4
          encoding:
            "y":
              field: U
              type: quantitative
    caption: Straight pieces through (0, 5), (1, 0), (3, 5), (5, 2) and (6, 6). The dashed line is E = 4 J.
  steps:
  - do: 'Left piece: U falls 5 J in 1 m and is 4 J at x = 0.2 m. Next piece: U climbs 2.5 J for each meter and is 4 J at x = 1 + [[4|2.5]] = 2.6 m.'
    because: The turning points are where U = E.
  - do: The largest K is 4 − 0 = 4 J, at x = 1 m.
    because: That is where the gap between the line and the curve is widest.
  - do: It is never found at x = 5 m.
    because: U is only 2 J there, but between the valleys U rises to 5 J, more than E. The object turns back before the hill.
  a: |-
    Between x = 0.2 m and x = 2.6 m
    Largest K: 4 J, at x = 1 m
    Never at x = 5 m
  check: At x = 0.2 m, U = 5 − 5 × 0.2 = 4 J, and at x = 2.6 m, U = 2.5 × 1.6 = 4 J, both equal to E. The hill at x = 3 m needs 5 J, more than the object has.
```

## Flash cards

```quarry-flash
- id: physics-1/work-energy-and-power/potential-energy-and-energy-curves/flash/how-do-you-read-the-force
  q: How do you read the force from a graph of U against x?
  a: It is the slope of the curve with its sign changed. The force pushes downhill.
- id: physics-1/work-energy-and-power/potential-energy-and-energy-curves/flash/what-happens-at-a-place-where
  q: What happens at a place where a sloping U curve meets the line for E?
  a: K is 0 there, so the object stops for an instant and turns back. It is a turning point.
- id: physics-1/work-energy-and-power/potential-energy-and-energy-curves/flash/on-a-u-graph-which-equilibrium
  q: On a U graph, which equilibrium is stable and which is unstable?
  a: The bottom of a valley is stable. The top of a hill is unstable.
```
