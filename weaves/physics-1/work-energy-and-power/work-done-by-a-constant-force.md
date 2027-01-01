---
id: f40f9734-83b9-5e22-ada2-fb21571a5f46
slug: work-done-by-a-constant-force
title: Work done by a constant force
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/work-energy-and-power/work-done-by-a-constant-force
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Work done by a constant force

## In plain words

Push a box across a floor, straight along the way it moves. What your push does for the box depends on two things: how hard you push, and how far the box moves while you push it. Multiply the two and you have the **work** done by the push. Twice the force, or twice the distance, is twice the work. Direction counts as well. The floor holds the box up, at a right angle to the motion, so that upward push does no work. Friction points backward, against the motion, so its work is negative. The unit of work, one newton times one meter, has a name of its own, the **joule** (J). Lifting a 100 g bar of chocolate by 1 m takes about 1 J.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 0
    - 6
    - 0
    - d
  - - 0
    - 0
    - 4
    - 3
    - F
  guides:
  - - 4
    - 3
    - 4
    - 0
  angle:
  - - 0
    - 1
    - θ
caption: The arrow F is 5 units long. Its part along the displacement d reaches the dashed line, 4 units out. Only those 4 units do work.
```

![d from (0, 0) to (6, 0). F from (0, 0) to (4, 3). Dashed guides: (4, 3) to (4, 0). Angle θ between d and F.](./assets/diagrams/work-done-by-a-constant-force-picture-1.svg)

## Why it works

Split any force into two parts: F cos θ along the displacement and F sin θ across it, where θ is the angle between the two arrows. The part across neither helps the object along its path nor holds it back, so it does no work. The part along acts over the whole distance d and does the work (F cos θ) × d. The cosine brings the sign with it. Multiplying two arrows like this, size times size times the cosine between them, is called the **dot product**, written F · d. It gives a plain number, so work has a sign but no direction.

## The rule

A constant force F acting on an object that moves through a straight displacement d does the work W = F · d = Fd cos θ. In Fd cos θ, F and d are the sizes of the two arrows and θ, from 0° to 180°, is the angle between them. With components, W = F_{x}d_{x} + F_{y}d_{y}. The unit is the joule: 1 J = 1 N·m = 1 kg·m²/s². The works of all the forces on an object add, with their signs, to the **net work** W_{net}.

## How to do it

1. Choose the object and the stretch of motion, and draw its displacement d.
2. Draw every force that acts on the object: weight, normal force, friction, pushes and pulls.
3. For each force, find the angle θ between its arrow and d, with both arrows drawn from one point.
4. Work out W = Fd cos θ for each force and keep the sign.
5. Add the works if the question asks for the net work.

## Table

```quarry-table
head:
- Force on a box that slides to the right
- Angle θ to the motion
- Its work
rows:
- - A push to the right
  - "0°"
  - positive
- - A pull forward and upward
  - between 0° and 90°
  - positive
- - Normal force of a level floor, upward
  - "90°"
  - zero
- - Weight, downward, on a level floor
  - "90°"
  - zero
- - Kinetic friction from the floor
  - "180°"
  - negative
```

## Worked example

```quarry-example
id: physics-1/work-energy-and-power/work-done-by-a-constant-force/example
title: Pushing a mop
q: A cleaner pushes a mop head 4.0 m across a level floor. The push is 45 N along a handle that slopes down at 50° to the floor. Kinetic friction on the mop head is 24 N. How much work does each force do on the mop head, and what is the net work?
steps:
- do: 'The push: W = 45 × 4.0 × cos 50° ≈ 180 × 0.643 ≈ +115.7 J.'
  because: The handle points forward and down, 50° away from the displacement.
- do: 'Friction: W = 24 × 4.0 × cos 180° = −96 J.'
  because: Friction points straight against the motion, and cos 180° = −1.
- do: 'The weight and the normal force: 0 J each.'
  because: Both are at 90° to the level displacement.
- do: 'Net work: 115.7 − 96 ≈ +19.7 J.'
  because: Works add like ordinary signed numbers.
a: |-
  Push: about +115.7 J
  Friction: −96 J
  Weight and normal force: 0 J
  Net work: about +19.7 J
check: 'Add the forces first: along the floor, 45 cos 50° − 24 ≈ 28.93 − 24 = 4.93 N, and 4.93 × 4.0 ≈ 19.7 J.'
visual:
  kind: vector_plane
  params:
    arrows:
    - - 0
      - 0
      - 7
      - 0
      - d
    - - 0
      - 0
      - 3.21
      - -3.83
      - push
    - - 0
      - 0
      - -2.67
      - 0
      - friction
    guides:
    - - 3.21
      - -3.83
      - 3.21
      - 0
    angle:
    - - 0
      - 1
      - "50°"
  caption: The two forces that do work, drawn to one scale. The dashed line marks how much of the push lies along d.
```

## The trap

Multiplying force by distance without looking at the directions. Carry an 80 N bag 100 m along a level path at a steady speed. The answer is not 8,000 J. Your upward pull is at 90° to the motion, so it does 0 J of work on the bag.

## Other ways to see it

```quarry-ways
- label: Walking beside a cart
  text: 'Push a rolling cart from behind and you help it along: positive work. Hold it back from behind and you slow it: negative work. Press on it straight from the side and you do neither: no work, however hard you press.'
- label: One force, five angles
  text: A force of 10 N acts while an object moves 3 m. Turn the force from straight ahead to straight back and watch the work go from +30 J through 0 to −30 J.
  visual:
    kind: fntable
    params:
      in: θ
      out: W (J)
      x:
      - "0°"
      - "60°"
      - "90°"
      - "120°"
      - "180°"
      "y":
      - "30"
      - "15"
      - "0"
      - −15
      - −30
      solve: "0"
    caption: Each entry is 10 × 3 × cos θ. At a right angle the work is 0.
```

## Common mistakes

```quarry-counter
- wrong: Holding a heavy box in place for a minute does a lot of work on it.
  why: The box does not move, so d = 0. You do get tired, because your muscles use up fuel to stay tight, but none of that reaches the box as work.
  right: W = F × 0 = 0 J on the box.
- wrong: Negative work is work that points backward.
  why: Work is a scalar. Its sign tells whether the force helps the motion along or holds it back.
  right: A force that holds the motion back does negative work.
```

## Tips

- Draw F and d from the same point before you measure the angle.
- The size of a work is never more than F times d. If yours is, look at the cosine again.

## Reminders

```quarry-remind
- skill: Vectors and components
  text: The part of an arrow F along a line at the angle θ to it is F cos θ, and it is negative when θ is more than 90°.
- skill: Newton's laws and free-body diagrams
  text: Draw one arrow for each thing that pushes or pulls on the object. A force you forget is a work you forget.
```

## Practice ladder

```quarry-ladder
- id: physics-1/work-energy-and-power/work-done-by-a-constant-force/ladder/rung-1-straight-ahead-and-straight-back
  title: 'Rung 1: straight ahead and straight back'
  q: A tugboat pulls a barge 200 m with a force of 15,000 N straight ahead. The water drags on the barge with 15,000 N straight back. Find the work of each force and the net work.
  steps:
  - do: 'The tug: 15,000 × 200 × cos 0° = +3,000,000 J.'
    because: The pull points along the motion, and cos 0° = 1.
  - do: 'The water: 15,000 × 200 × cos 180° = −3,000,000 J.'
    because: The drag points against the motion.
  - do: 'Net work: 0 J.'
    because: The two works cancel. The forces cancel too, so the barge keeps a steady velocity.
  a: "+3,000,000 J, −3,000,000 J, and a net work of 0 J"
  check: The net force is 0, and 0 × 200 = 0.
- id: physics-1/work-energy-and-power/work-done-by-a-constant-force/ladder/rung-2-lowering-a-suitcase
  title: 'Rung 2: lowering a suitcase'
  q: You lower a 12 kg suitcase 0.75 m at a steady speed. How much work does gravity do on it, and how much do your hands do?
  steps:
  - do: The weight is 12 × 9.8 = 117.6 N, downward. Gravity's work is 117.6 × 0.75 = +88.2 J.
    because: The suitcase moves down too, so the angle is 0°.
  - do: Your hands pull up with 117.6 N and do 117.6 × 0.75 × cos 180° = −88.2 J.
    because: At a steady speed the forces balance, and your pull points against the motion.
  a: |-
    Gravity: +88.2 J
    Hands: −88.2 J
  check: 'The net force is 0, so the net work must be 0: 88.2 − 88.2 = 0.'
- id: physics-1/work-energy-and-power/work-done-by-a-constant-force/ladder/rung-3-components-in-place-of-an-angle
  title: 'Rung 3: components in place of an angle'
  q: A drone moves through the displacement (30, −20) m while a steady wind pushes on it with the force (−1.5, 0.6) N. How much work does the wind do on the drone?
  steps:
  - do: 'Along x: −1.5 × 30 = −45 J.'
    because: W = F_{x}d_{x} + F_{y}d_{y}, so multiply the x components first.
  - do: 'Along y: 0.6 × (−20) = −12 J.'
    because: The wind pushes toward +y and the drone moves toward −y.
  - do: W = −45 + (−12) = −57 J.
    because: The two products are plain numbers, so add them.
  a: −57 J
  check: 'With arrows: F is about 1.616 N long and points at about 158°, and d is about 36.06 m long and points at about −34°. The angle between them is about 168°, and 1.616 × 36.06 × cos 168° ≈ −57 J.'
- id: physics-1/work-energy-and-power/work-done-by-a-constant-force/ladder/rung-4-gravity-on-a-slope
  title: 'Rung 4: gravity on a slope'
  q: A child and a sled, 25 kg together, slide 40 m down a hill that slopes 12° below the horizontal. How much work does gravity do on them?
  steps:
  - do: The weight is 25 × 9.8 = 245 N, straight down.
    because: Gravity does not follow the slope.
  - do: The angle between the weight and the displacement is 90° − 12° = 78°.
    because: Straight down is 90° below the horizontal, and the hill is 12° below it.
  - do: W = 245 × 40 × cos 78° ≈ 9,800 × 0.2079 ≈ 2,040 J.
    because: W = Fd cos θ, with the angle between the two arrows and not the angle of the hill.
  a: about 2,040 J
  check: The sled drops 40 sin 12° ≈ 8.32 m, and weight times drop is 245 × 8.32 ≈ 2,040 J. A later lesson shows why that must agree.
- id: physics-1/work-energy-and-power/work-done-by-a-constant-force/ladder/rung-5-find-the-angle
  title: 'Rung 5: find the angle'
  q: Someone on a towpath pulls a canal boat with a rope. A steady pull of 120 N does 6,840 J of work while the boat moves 60 m straight along the canal. What is the angle between the rope and the canal?
  steps:
  - do: "6,840 = 120 × 60 × cos θ = 7,200 cos θ."
    because: Put what you know into W = Fd cos θ.
  - do: cos θ = [[6,840|7,200]] = 0.95.
    because: Divide both sides by 7,200.
  - do: θ = cos^{−1}(0.95) ≈ 18.2°.
    because: The inverse cosine gives the angle from 0° to 180° that has this cosine.
  a: about 18.2°
  check: The part of the pull along the canal is 120 × 0.95 = 114 N, and 114 × 60 = 6,840 J.
```

## Flash cards

```quarry-flash
- id: physics-1/work-energy-and-power/work-done-by-a-constant-force/flash/in-w-fd-cos
  q: In W = Fd cos θ, which angle is θ?
  a: The angle between the force and the displacement, with both arrows drawn from one point.
- id: physics-1/work-energy-and-power/work-done-by-a-constant-force/flash/a-force-acts-at-a-right
  q: A force acts at a right angle to the motion. How much work does it do?
  a: None, because cos 90° = 0.
- id: physics-1/work-energy-and-power/work-done-by-a-constant-force/flash/what-is-one-joule-in-newtons
  q: What is one joule in newtons and meters?
  a: "1 J = 1 N·m: the work of a 1 N force along 1 m in its own direction."
```
