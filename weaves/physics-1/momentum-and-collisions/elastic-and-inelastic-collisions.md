---
id: "29b34419-0929-59e8-8274-b560d53f7f5f"
slug: elastic-and-inelastic-collisions
title: Elastic and inelastic collisions
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/momentum-and-collisions/elastic-and-inelastic-collisions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Elastic and inelastic collisions

## In plain words

Things that collide may bounce apart cleanly, stick together, or do something in between. What sets these apart is how much kinetic energy is left. Two steel balls click and part almost as fast as they met. Two lumps of dough squash into one. If nothing outside interferes, both pairs keep their total momentum. A collision that keeps the total kinetic energy as well is an **elastic collision**. After an **inelastic collision** the total kinetic energy is not what it was. Mostly some of it has gone into heat, sound and dents. When the two stick and leave as one, it is a **completely inelastic collision**, and that kind loses the most. Hard steel comes close to elastic. Colliding cars are far from it.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Velocities
  - "5.0 kg cart"
  - "3.0 kg cart"
  rows:
  - - before
    - "2.4 m/s"
    - "0"
  - - if they stick
    - "1.5 m/s"
    - "1.5 m/s"
  - - if elastic
    - "0.60 m/s"
    - "3.0 m/s"
  focus:
  - 1
caption: One start and two endings. The total momentum is 12 kg·m/s in every row.
```

![Values compared in marked rows](./assets/diagrams/elastic-and-inelastic-collisions-picture-1.svg)

## Why it works

The two objects push on each other equally hard, in opposite directions, for the same time, so their impulses cancel in the sum. That is why every kind keeps the total momentum. Kinetic energy has no such guard. During the contact both objects are squeezed, and what they do not give back as they spring apart stays behind as heat and dents. Sticking loses the most, because the total momentum must survive. The joined pair has to keep the one velocity that carries it, with the kinetic energy that goes with that velocity. All the rest can go, and it does.

## The rule

Every collision of an isolated pair: m_{1}v_{1i} + m_{2}v_{2i} = m_{1}v_{1f} + m_{2}v_{2f}. Completely inelastic: v_{f} = [[m_{1}v_{1i} + m_{2}v_{2i}|m_{1} + m_{2}]]. Elastic: the total kinetic energy is the same before and after, and along a line this means v_{2f} − v_{1f} = v_{1i} − v_{2i}: the two part as fast as they met. For an elastic collision along a line with the second object at rest, v_{1f} = [[m_{1} − m_{2}|m_{1} + m_{2}]]v_{1i} and v_{2f} = [[2m_{1}|m_{1} + m_{2}]]v_{1i}.

## How to do it

1. Choose the positive direction, and write the total momentum before the contact.
2. Do they stick? Divide the total momentum by the total mass. That is the velocity of both.
3. Is it elastic, along a line? Write v_{2f} = v_{1f} + (v_{1i} − v_{2i}), put it into the momentum equation, and solve for v_{1f}.
4. Is it neither? Momentum is one equation, so you need one more fact, such as one velocity after the contact.
5. Compare the total kinetic energy before and after. It must not grow unless stored energy was let go, as by a spring or a blast.
6. If a swing or a slide follows, start a second stage with the velocities right after the contact. On a smooth swing K + U is conserved.

## Table

```quarry-table
head:
- Kind
- What you see
- Total momentum
- Total kinetic energy
rows:
- - Elastic
  - they part as fast as they met
  - same
  - same
- - Inelastic, in the usual case
  - they part more slowly than they met
  - same
  - falls
- - Completely inelastic
  - they leave as one
  - same
  - falls the most
- - Push-apart, by a spring or a blast
  - one thing becomes two
  - same
  - grows, out of stored energy
```

## Worked example

```quarry-example
id: physics-1/momentum-and-collisions/elastic-and-inelastic-collisions/example
title: One start, two endings
q: On a level track without friction, a 5.0 kg cart at +2.4 m/s runs into a 3.0 kg cart at rest. Find the velocities afterward (a) if the carts hook together, and (b) if spring bumpers make the collision elastic. How much kinetic energy is lost in (a)?
steps:
- do: 'Total momentum: 5.0 × 2.4 + 3.0 × 0 = 12 kg·m/s.'
  because: Both endings must keep it.
- do: (a) 8.0v_{f} = 12, so v_{f} = 1.5 m/s.
  because: Hooked together, the carts are one object of 8.0 kg.
- do: 'Kinetic energy: [[1|2]] × 5.0 × 2.4² = 14.4 J before and [[1|2]] × 8.0 × 1.5² = 9.0 J after, so 5.4 J is lost.'
  because: The loss is the total before minus the total after.
- do: (b) v_{2f} = v_{1f} + 2.4.
  because: In an elastic collision they part as fast as they met, and they met at 2.4 − 0 = 2.4 m/s.
- do: "5.0v_{1f} + 3.0(v_{1f} + 2.4) = 12, so 8.0v_{1f} = 4.8, v_{1f} = 0.60 m/s and v_{2f} = 3.0 m/s."
  because: Put the gap rule into the momentum equation, and one unknown is left.
a: |-
  (a) Both at +1.5 m/s, with 5.4 J lost
  (b) The first at +0.60 m/s and the second at +3.0 m/s
check: 'Kinetic energy after (b): [[1|2]] × 5.0 × 0.60² + [[1|2]] × 3.0 × 3.0² = 0.9 + 13.5 = 14.4 J, as before. Momentum after (b): 3.0 + 9.0 = 12 kg·m/s.'
visual:
  kind: vega_lite
  params:
    spec:
      title: Total kinetic energy (J)
      data:
        values:
        - when: before
          K: 14.4
        - when: hooked
          K: 9
        - when: elastic
          K: 14.4
      mark: bar
      encoding:
        x:
          field: when
          type: nominal
          title: The two carts together
        "y":
          field: K
          type: quantitative
          title: Kinetic energy (J)
  caption: "14.4 J before. Hooked together, the carts keep 9.0 J; with spring bumpers they keep all 14.4 J."
```

## The trap

Carrying energy straight through a collision in which things stick. For the clay and the flowerpot of rung 5, setting the clay's kinetic energy equal to the final mgh gives about 3.1 m/s, less than a third of the true 9.9 m/s. Nine tenths of the kinetic energy is lost in the hit, most of it in squashing the clay. Use momentum across the hit, and energy only after it.

## Other ways to see it

```quarry-ways
- label: As a gap that closes and opens
  text: Watch only the gap between two carts. Say it shrinks by 2.4 m every second before they touch. After an elastic collision it grows by 2.4 m every second. After they stick, it stays 0. After anything between these two it grows, but more slowly than it shrank.
- label: Where the formulas come from
  text: 'Take an elastic collision along a line, and sort each conservation equation by cart. Momentum: m_{1}(v_{1i} − v_{1f}) = m_{2}(v_{2f} − v_{2i}). Twice the kinetic energy, which is kept as well: m_{1}(v_{1i}² − v_{1f}²) = m_{2}(v_{2f}² − v_{2i}²). A difference of squares a² − b² is (a − b)(a + b). If the hit changed the velocities, neither side of the momentum equation is 0, and dividing the second equation by the first leaves v_{1i} + v_{1f} = v_{2f} + v_{2i}, which is the same as v_{2f} − v_{1f} = v_{1i} − v_{2i}. That is the gap rule. If the second cart was at rest, it says v_{2f} = v_{1f} + v_{1i}. Put this into the momentum equation and collect: (m_{1} + m_{2})v_{1f} = (m_{1} − m_{2})v_{1i}. Divide by the total mass to get v_{1f}, and add v_{1i} to that to get v_{2f}.'
- label: Three cases to picture
  text: 'Let the target be at rest, and let the collision be elastic and head-on, all along one line. Equal masses trade velocities: the first stops and the second leaves with all of it. A very heavy cart hardly notices a light target, which jumps ahead at nearly twice the heavy cart''s speed. A very light cart bounces back from a heavy target at nearly the speed it came with.'
  visual:
    kind: value_rows
    params:
      headings:
      - Elastic
      - First, after
      - Target, after
      rows:
      - - equal masses
        - "0"
        - v
      - - heavy on light
        - nearly v
        - nearly 2v
      - - light on heavy
        - nearly −v
        - nearly 0
      focus: []
    caption: The first cart comes in at v, and the target is at rest.
```

## Common mistakes

```quarry-counter
- wrong: When two carts stick together, all their kinetic energy is lost.
  why: If the total momentum is not 0, the joined carts must keep moving to carry it.
  right: They lose as much as momentum allows. They lose all of it only when the total momentum is 0.
- wrong: In an elastic collision each cart keeps its own kinetic energy.
  why: In the worked example the first cart goes from 14.4 J to 0.9 J, and the second from 0 to 13.5 J.
  right: The sum is kept. The carts trade energy between them.
```

## Tips

- If the total kinetic energy grew, and no spring, blast or other store of energy is in the story, look for a wrong sign.
- The energy equation with its squares also has the solution "nothing happened". The gap rule leaves that one out and saves you a quadratic.

## Reminders

```quarry-remind
- skill: Conservation of momentum
  text: Forces inside an isolated system come in pairs that cancel, so its total momentum stays the same.
- skill: Conservation of mechanical energy
  text: While only gravity does work, K + U stays the same. A pendulum that has the speed v at its lowest point, and stops before the top of its circle, rises by h = [[v²|2g]].
```

## Practice ladder

```quarry-ladder
- id: physics-1/momentum-and-collisions/elastic-and-inelastic-collisions/ladder/rung-1-two-lumps-that-stick
  title: 'Rung 1: two lumps that stick'
  q: A 0.30 kg lump of dough sliding at +5.0 m/s meets a 0.20 kg lump sliding at −4.0 m/s, and they stick. What is their velocity right after?
  steps:
  - do: 'Total: 0.30 × 5.0 + 0.20 × (−4.0) = 1.5 − 0.8 = +0.70 kg·m/s.'
    because: The second lump comes the other way, so its momentum is negative.
  - do: v_{f} = [[0.70|0.50]] = +1.4 m/s.
    because: Stuck together they are one lump of 0.50 kg.
  a: "+1.4 m/s"
  check: The first lump lost 0.30 × 3.6 = 1.08 kg·m/s, and the second gained 0.20 × 5.4 = 1.08 kg·m/s.
- id: physics-1/momentum-and-collisions/elastic-and-inelastic-collisions/ladder/rung-2-a-light-cart-bounces-back
  title: 'Rung 2: a light cart bounces back'
  q: A 0.20 kg glider at +3.5 m/s has an elastic collision with a 0.50 kg glider at rest. Find both velocities afterward.
  steps:
  - do: v_{1f} = [[0.20 − 0.50|0.20 + 0.50]] × 3.5 = [[−0.30|0.70]] × 3.5 = −1.5 m/s.
    because: The target is at rest, so the short formulas hold. The top is negative, so the light glider turns back.
  - do: v_{2f} = [[2 × 0.20|0.70]] × 3.5 = +2.0 m/s.
    because: The same bottom, with twice the first mass on top.
  a: The first at −1.5 m/s and the second at +2.0 m/s
  check: 'They part at 2.0 − (−1.5) = 3.5 m/s, as fast as they met. Momentum: 0.20 × (−1.5) + 0.50 × 2.0 = 0.70 = 0.20 × 3.5.'
- id: physics-1/momentum-and-collisions/elastic-and-inelastic-collisions/ladder/rung-3-elastic-with-both-moving
  title: 'Rung 3: elastic, with both moving'
  q: A 2.0 kg cart at +4.0 m/s and a 3.0 kg cart at −1.0 m/s have an elastic collision along a line. Find both velocities afterward.
  steps:
  - do: 'Momentum: 2.0v_{1f} + 3.0v_{2f} = 8.0 − 3.0 = 5.0.'
    because: The total before is 2.0 × 4.0 + 3.0 × (−1.0).
  - do: 'Gap: v_{2f} − v_{1f} = 4.0 − (−1.0) = 5.0, so v_{2f} = v_{1f} + 5.0.'
    because: They meet at 5.0 m/s, so they part at 5.0 m/s.
  - do: "2.0v_{1f} + 3.0(v_{1f} + 5.0) = 5.0, so 5.0v_{1f} = −10, v_{1f} = −2.0 m/s and v_{2f} = +3.0 m/s."
    because: Replace v_{2f}, solve, and go back for the second velocity.
  a: The first at −2.0 m/s and the second at +3.0 m/s
  check: 'Kinetic energy before: 16 + 1.5 = 17.5 J. After: 4.0 + 13.5 = 17.5 J.'
- id: physics-1/momentum-and-collisions/elastic-and-inelastic-collisions/ladder/rung-4-which-kind-was-it
  title: 'Rung 4: which kind was it?'
  q: A 1.5 kg cart at +2.0 m/s hits a 0.50 kg cart at rest. Afterward the first one moves at +1.2 m/s. Find the velocity of the second. Was the collision elastic, inelastic or completely inelastic?
  steps:
  - do: "3.0 = 1.5 × 1.2 + 0.50v_{2f}, so v_{2f} = [[1.2|0.50]] = +2.4 m/s."
    because: The total momentum before is 1.5 × 2.0 = 3.0 kg·m/s.
  - do: They met at 2.0 m/s and part at 2.4 − 1.2 = 1.2 m/s.
    because: Parting more slowly than they met rules out elastic. Parting at all rules out completely inelastic.
  - do: 'Kinetic energy: 3.0 J before and 1.08 + 1.44 = 2.52 J after, so 0.48 J is lost.'
    because: 'The energies must agree with the verdict: some is lost.'
  a: "+2.4 m/s; the collision was inelastic, but not completely"
  check: 'Momentum after: 1.5 × 1.2 + 0.50 × 2.4 = 1.8 + 1.2 = 3.0 kg·m/s, as before. If they had stuck, they would have [[1|2]] × 2.0 × 1.5² = 2.25 J. The 2.52 J found is more than that and less than 3.0 J, as it should be.'
- id: physics-1/momentum-and-collisions/elastic-and-inelastic-collisions/ladder/rung-5-a-hit-and-then-a-swing
  title: 'Rung 5: a hit, and then a swing'
  q: A 0.15 kg lump of wet clay flies level into a 1.35 kg flowerpot that hangs at rest on a long cord. The clay sticks, and the two swing up until they are 0.050 m higher. How fast was the clay? Use g = 9.8 m/s².
  steps:
  - do: 'Work backward. The swing: [[1|2]]mv² = mgh, so v = √{2 × 9.8 × 0.050} = √{0.98} ≈ 0.990 m/s.'
    because: After the hit only gravity does work, so K + U is conserved. The mass cancels.
  - do: 'The hit: 0.15v_{0} = 1.50 × 0.990, so v_{0} ≈ 9.90 m/s.'
    because: The cord hangs straight down, so nothing outside pushes sideways during the short hit, and the level momentum is as good as kept. The kinetic energy is not. The joined mass is 1.35 + 0.15 = 1.50 kg.
  a: about 9.9 m/s
  check: 'Kinetic energy falls from [[1|2]] × 0.15 × 9.90² ≈ 7.35 J to [[1|2]] × 1.50 × 0.990² ≈ 0.735 J, a tenth. That fits K = [[p²|2m]]: the same momentum in ten times the mass has a tenth of the kinetic energy.'
```

## Flash cards

```quarry-flash
- id: physics-1/momentum-and-collisions/elastic-and-inelastic-collisions/flash/what-does-an-elastic-collision-keep
  q: What does an elastic collision keep that an inelastic one does not?
  a: The total kinetic energy. Both keep the total momentum.
- id: physics-1/momentum-and-collisions/elastic-and-inelastic-collisions/flash/two-carts-meet-at-6-m
  q: Two carts meet at 6 m/s along a line, and the collision is elastic. How fast do they part?
  a: At 6 m/s. In an elastic collision they part as fast as they met.
- id: physics-1/momentum-and-collisions/elastic-and-inelastic-collisions/flash/a-1-kg-cart-at-8
  q: A 1 kg cart at 8 m/s hits a 3 kg cart at rest and sticks. What is the velocity right after?
  a: "2 m/s, because 1 × 8 = 4 × 2."
```
