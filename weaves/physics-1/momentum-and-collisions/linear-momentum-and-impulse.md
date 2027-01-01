---
id: "318faa2d-58ad-52a2-9c1f-4ceebc6a3e38"
slug: linear-momentum-and-impulse
title: Linear momentum and impulse
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/momentum-and-collisions/linear-momentum-and-impulse
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Linear momentum and impulse

## In plain words

Stop a rolling cart with a steady push, with nothing else to speed it up or slow it down. How long that takes depends on how heavy the cart is and how fast it moves. Twice the mass takes twice as long, and so does twice the speed. So physics multiplies the two. Mass times velocity is called **linear momentum**, or momentum for short, and it points the way the thing moves. To change it takes a push that lasts for some time. A gentle push for 4 seconds does as much as one four times as strong for 1 second. This product, force times time, is called **impulse**, and the impulse of the net force equals the change in momentum. That is why you let your hands give as you catch a heavy bag: the same change, spread over a longer time, needs less force on average.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - t: 0
        F: 0
        stop: cushioned
      - t: 0.3
        F: 200
        stop: cushioned
      - t: 0.6
        F: 0
        stop: cushioned
      - t: 0
        F: 0
        stop: hard
      - t: 0.05
        F: 1200
        stop: hard
      - t: 0.1
        F: 0
        stop: hard
    mark: area
    encoding:
      x:
        field: t
        type: quantitative
        title: Time (s)
      "y":
        field: F
        type: quantitative
        title: Force (N)
        stack: null
      color:
        field: stop
        type: nominal
caption: Two ways to stop the same cart. The hard stop peaks at 1,200 N and lasts 0.1 s; the cushioned one peaks at 200 N and lasts 0.6 s. Both areas are 60 N·s.
```

![Force (N) by Time (s). cushioned: 0 at 0, 200 at 0.3 and 0 at 0.6. hard: 0 at 0, 1200 at 0.05 and 0 at 0.1.](./assets/diagrams/linear-momentum-and-impulse-picture-1.svg)

## Why it works

Newton's second law says ΣF = ma. Take a steady net force first. Then the acceleration is steady too, the change in velocity over the time, a = [[Δv|Δt]]. Put the second into the first and multiply by Δt: ΣF Δt = mΔv. The left side is the impulse, and for a fixed mass the right side is the change in the momentum p = mv. Divided by Δt again, this is the second law in momentum form: ΣF = [[Δp|Δt]] for a steady net force, and its average over the time Δt for one that changes. If the force changes during the contact, cut the time into thin strips. In each strip the force is nearly steady, and the strips add up to the area under the force-time graph.

## The rule

Momentum: p = mv, a vector along the velocity, in kg·m/s. Impulse: J = F_{avg}Δt, the average force times the time it acts, in N·s. On a force-time graph, J is the signed area under the curve. Impulse-momentum theorem: the impulse of the net force on an object equals the change in its momentum, J = Δp = mv_{f} − mv_{i}, where i marks the value before (initial) and f the value after (final). The units agree: 1 N·s = 1 kg·m/s.

## How to do it

1. Choose a positive direction, and give each velocity its sign.
2. Multiply by the mass to get the momentum before and the momentum after.
3. Subtract, after minus before. The result is Δp, and it equals the impulse of the net force.
4. For the average net force, divide Δp by the time in seconds. For a graph of the net force against time, find the area first and use it as Δp.
5. If the question asks for one of several forces, such as the push of the floor, take the others away from the net force.

## Worked example

```quarry-example
id: physics-1/momentum-and-collisions/linear-momentum-and-impulse/example
title: A boat nudges a dock
q: A rowboat and its rower, 180 kg together, drift toward a dock at 0.50 m/s, press against a rubber fender for 0.60 s, and drift back the way they came at 0.30 m/s. Find the change in momentum and the average net force during the contact.
steps:
- do: 'Take "away from the dock" as positive: v_{i} = −0.50 m/s and v_{f} = +0.30 m/s.'
  because: The boat reverses, so its two velocities have different signs.
- do: p_{i} = 180 × (−0.50) = −90 kg·m/s and p_{f} = 180 × 0.30 = +54 kg·m/s.
  because: Momentum is mass times velocity, and it keeps the sign of the velocity.
- do: Δp = 54 − (−90) = +144 kg·m/s.
  because: After minus before. The fender stops the boat and then sends it back, so the change is larger than either momentum.
- do: F_{avg} = [[144 N·s|0.60 s]] = +240 N.
  because: F_{avg}Δt = Δp, so divide the change by the time.
a: |-
  Change in momentum: 144 kg·m/s, away from the dock
  Average net force: 240 N, away from the dock
check: The average acceleration is [[0.80 m/s|0.60 s]] ≈ 1.333 m/s², and 180 × 1.333 ≈ 240 N.
visual:
  kind: stage_tiles
  params:
    stages:
    - - Before
      - −90 kg·m/s
    - - After
      - "+54 kg·m/s"
    - - Change
      - "+144 kg·m/s"
    - - Over 0.60 s
      - "+240 N"
  caption: From −90 to +54 kg·m/s is a change of +144, and over 0.60 s that takes 240 N.
```

## The trap

Saying that a cushion makes the impulse smaller. A cup that falls on tile and an equal cup that falls from the same height on a rug meet the floor with the same momentum. If neither bounces, both lose all of it, so the impulse of the net force is the same. The rug makes the time longer, and that makes the average force smaller.

## Other ways to see it

```quarry-ways
- label: As an area
  text: Draw the force against the time. The height of the graph is force and its width is time, so the area under it is the impulse. A knock against a wall is tall and narrow, and a landing on foam is low and wide. If both bring the same cart from the same velocity to rest, the two areas are equal.
- label: As a table
  text: A cart has to lose 60 kg·m/s to come to rest. Any force in the lower row does it, if it lasts for the time above it. Every pair multiplies to 60 N·s.
  visual:
    kind: fntable
    params:
      in: time (s)
      out: force (N)
      x:
      - "0.1"
      - "0.5"
      - "1"
      - "2"
      - "5"
      "y":
      - "600"
      - "120"
      - "60"
      - "30"
      - "12"
    caption: The same change of 60 kg·m/s, bought with five different forces.
- label: Time or distance
  text: The net force added up over time changes momentum. The part of it along the motion, added up over distance, changes kinetic energy. A 2 kg cart at 6 m/s and a 6 kg cart at 2 m/s both have a momentum of 12 kg·m/s, so a brake of 3 N stops each in 4 s. In those 4 s the light cart rolls 12 m and the heavy one 4 m, because their kinetic energies are 36 J and 12 J.
  visual:
    kind: value_rows
    params:
      headings:
      - "3 N brake"
      - "2 kg cart"
      - "6 kg cart"
      rows:
      - - speed
        - "6 m/s"
        - "2 m/s"
      - - time to stop
        - "4 s"
        - "4 s"
      - - way to stop
        - "12 m"
        - "4 m"
      - - kinetic energy
        - "36 J"
        - "12 J"
      focus:
      - 2
    caption: Equal momenta stop in equal times, but not in equal distances.
```

## Common mistakes

```quarry-counter
- wrong: A 0.20 kg ball that meets a wall at 4 m/s and comes back at 4 m/s has not changed its momentum.
  why: 'Its speed is the same, but its direction is reversed: from +0.80 to −0.80 kg·m/s.'
  right: The momentum changed by −1.6 kg·m/s, twice what stopping the ball would take.
- wrong: A parked truck has a large momentum because it is so heavy.
  why: Momentum is mass times velocity, and its velocity is 0.
  right: A parked truck has no momentum. Its large mass means that a large impulse is needed to change its velocity.
```

## Tips

- Contact times are often given in milliseconds. Write 5 ms as 0.005 s before you divide.
- Momentum gives kinetic energy directly: [[p²|2m]] = [[m²v²|2m]] = [[1|2]]mv².

## Reminders

```quarry-remind
- skill: Newton's laws and free-body diagrams
  text: The net force ΣF is the vector sum of all the forces on one object. It alone sets the acceleration.
```

## Practice ladder

```quarry-ladder
- id: physics-1/momentum-and-collisions/linear-momentum-and-impulse/ladder/rung-1-the-same-momentum
  title: 'Rung 1: the same momentum'
  q: A 70 kg runner moves at 3.0 m/s. How fast must a 1,400 kg car move to have the same momentum?
  steps:
  - do: 'The runner: p = 70 × 3.0 = 210 kg·m/s.'
    because: Momentum is mass times velocity.
  - do: 'The car: 1,400v = 210, so v = 0.15 m/s.'
    because: The momenta are equal, so divide by the car's mass.
  a: "0.15 m/s, in the runner's direction"
  check: 'The car has 20 times the mass, so it needs a twentieth of the speed: 3.0 ÷ 20 = 0.15.'
- id: physics-1/momentum-and-collisions/linear-momentum-and-impulse/ladder/rung-2-from-rest
  title: 'Rung 2: from rest'
  q: A 45 kg sled stands still on level, slick ice. A net force of 30 N pushes it for 4.5 s. How fast does it move then?
  steps:
  - do: J = 30 × 4.5 = 135 N·s.
    because: A steady net force gives an impulse of force times time.
  - do: "45v_{f} − 0 = 135, so v_{f} = 3.0 m/s."
    because: The impulse is the change in momentum, and the sled started with none.
  a: "3.0 m/s, in the direction of the push"
  check: a = [[30|45]] ≈ 0.667 m/s², and 0.667 × 4.5 ≈ 3.0 m/s.
- id: physics-1/momentum-and-collisions/linear-momentum-and-impulse/ladder/rung-3-a-force-that-changes
  title: 'Rung 3: a force that changes'
  q: The graph shows the net force on a 5.0 kg cart. It climbs steadily from 0 to 20 N in 1.0 s, stays at 20 N for 2.0 s, and falls steadily to 0 in 1.0 s. The cart moves at −4.0 m/s at the start. What is its velocity at the end?
  steps:
  - do: 'Area: [[1|2]] × 1.0 × 20 + 2.0 × 20 + [[1|2]] × 1.0 × 20 = 10 + 40 + 10 = 60 N·s.'
    because: 'The impulse is the area under the graph: a triangle, a rectangle and a triangle.'
  - do: p_{i} = 5.0 × (−4.0) = −20 kg·m/s, so p_{f} = −20 + 60 = +40 kg·m/s.
    because: The impulse is added to the momentum that was there.
  - do: v_{f} = [[40|5.0]] = +8.0 m/s.
    because: Velocity is momentum divided by mass.
  a: "+8.0 m/s"
  check: The average force is [[60 N·s|4.0 s]] = 15 N, so the average acceleration is 3.0 m/s², and −4.0 + 3.0 × 4.0 = +8.0 m/s.
  visual:
    kind: vega_lite
    given: true
    params:
      spec:
        data:
          values:
          - t: 0
            F: 0
          - t: 1
            F: 20
          - t: 3
            F: 20
          - t: 4
            F: 0
        mark: area
        encoding:
          x:
            field: t
            type: quantitative
            title: Time (s)
          "y":
            field: F
            type: quantitative
            title: Net force (N)
    caption: 'Net force against time: up to 20 N in 1 s, level for 2 s, down to 0 in 1 s.'
- id: physics-1/momentum-and-collisions/linear-momentum-and-impulse/ladder/rung-4-a-landing-with-its-weight
  title: 'Rung 4: a landing, with its weight'
  q: A 2.5 kg bag falls 0.80 m from rest onto a foam pad, which brings it to rest in 0.16 s. What average force does the pad exert on the bag? Use g = 9.8 m/s².
  steps:
  - do: 'Speed at the pad: √{2 × 9.8 × 0.80} = √{15.68} ≈ 3.96 m/s, downward.'
    because: 'Free fall from rest: v² = 2g × height.'
  - do: With up as positive, Δp = 0 − 2.5 × (−3.96) ≈ +9.90 kg·m/s.
    because: The bag comes in with a negative velocity and ends at rest.
  - do: 'Net force: [[9.90|0.16]] ≈ 61.9 N upward.'
    because: The change in momentum over the time is the average net force.
  - do: F_{pad} − 24.5 = 61.9, so F_{pad} ≈ 86.4 N.
    because: The net force is the pad's push up minus the weight, 2.5 × 9.8 = 24.5 N down.
  a: about 86.4 N upward
  check: The bag slows at [[3.96|0.16]] ≈ 24.75 m/s², so F_{pad} = m(a + g) = 2.5 × (24.75 + 9.8) ≈ 86.4 N.
- id: physics-1/momentum-and-collisions/linear-momentum-and-impulse/ladder/rung-5-a-turn
  title: 'Rung 5: a turn'
  q: A 2.0 kg drone flies level toward the east at 6.0 m/s. Then it turns, and 2.5 s later it flies level toward the north at 8.0 m/s. Find the impulse of the net force and the size of the average net force.
  steps:
  - do: 'With east as +x and north as +y: p_{i} = (12, 0) kg·m/s and p_{f} = (0, 16) kg·m/s.'
    because: Momentum is a vector, so it has a component along each axis.
  - do: J = (0 − 12, 16 − 0) = (−12, +16) N·s, of size √{144 + 256} = 20 N·s.
    because: Subtract component by component, then use the Pythagorean theorem.
  - do: tan θ = [[16|12]], so θ ≈ 53.1°, measured from west toward north.
    because: The x part is negative and the y part positive, so the impulse points north of west.
  - do: F_{avg} = [[20 N·s|2.5 s]] = 8.0 N.
    because: The impulse is the average net force times the time.
  a: |-
    Impulse: 20 N·s, about 53.1° north of west
    Average net force: 8.0 N in the same direction
  check: 'The average acceleration is (−2.4, +3.2) m/s². After 2.5 s: 6.0 − 2.4 × 2.5 = 0 and 0 + 3.2 × 2.5 = 8.0 m/s.'
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 12
        - 0
        - before
      - - 0
        - 0
        - 0
        - 16
        - after
      - - 12
        - 0
        - 0
        - 16
        - J
      guides: []
      angle: []
    caption: Momenta in kg·m/s. The impulse J runs from the head of the momentum before to the head of the momentum after.
```

## Flash cards

```quarry-flash
- id: physics-1/momentum-and-collisions/linear-momentum-and-impulse/flash/what-is-momentum-and-in-which
  q: What is momentum, and in which unit is it measured?
  a: Mass times velocity, p = mv, in kg·m/s. It points along the velocity.
- id: physics-1/momentum-and-collisions/linear-momentum-and-impulse/flash/the-area-under-a-graph-of
  q: The area under a graph of net force against time is 8 N·s. What does it tell you?
  a: The momentum changed by 8 kg·m/s in that time.
- id: physics-1/momentum-and-collisions/linear-momentum-and-impulse/flash/the-same-stop-now-takes-ten
  q: The same stop now takes ten times as long. What happens to the average net force?
  a: It falls to a tenth, because F_{avg}Δt must stay the same.
```
