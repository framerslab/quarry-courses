---
id: "54e2a447-660c-57cc-9e4f-9c6920d911e2"
slug: conservative-forces-and-potential-energy
title: Conservative forces and potential energy
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/work-energy-and-power/conservative-forces-and-potential-energy
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Conservative forces and potential energy

## In plain words

Lift a book onto a high shelf, and gravity works against you all the way up. Let the book come down again, and gravity gives back exactly as much. Straight up or around by the stairs makes no difference: only the change in height counts. A force like this is called a **conservative force**: its work depends on where you start and where you end, not on the path between. For such a force you can keep an account of the work it has ready to give back. That account is the **potential energy**, written U. Raise the book and U grows. Stretch a spring and U grows too. Friction has no such account. Slide the book out and back, and friction works against it both ways.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 0
    - 8
    - 0
    - B
  - - 8
    - 0
    - 8
    - 4
    - B
  - - 0
    - 0
    - 8
    - 4
    - A
  guides: []
  angle: []
caption: Path A is a ramp. Path B runs along the floor and then straight up. Both climb 4 units, so gravity does the same work on both.
```

![B from (0, 0) to (8, 0). B from (8, 0) to (8, 4). A from (0, 0) to (8, 4).](./assets/diagrams/conservative-forces-and-potential-energy-picture-1.svg)

## Why it works

Cut any path into short steps. The weight mg points straight down, so in each step only the change in height matters, and gravity's work is −mg times that change. Sideways steps add nothing, and a step up is canceled by an equal step down. What is left is −mg(y_{f} − y_{i}), whatever the path was. A spring's work is fixed by its first and last stretch in the same way. So each position can be given one number, U. The rule ΔU = −W_{c} says how U changes: positive work by the force comes out of U, and negative work makes U grow by as much.

## The rule

A force is conservative if its work between two points is the same on every path. Its work around any closed path is then 0. Its potential energy U is defined by ΔU = U_{f} − U_{i} = −W_{c}, where W_{c} is the work the conservative force does. Near the ground, U_{g} = mgy, with y measured upward from a level you choose. For an ideal spring, U_{s} = [[1|2]]kx², with x measured from the relaxed length. U is in joules.

## How to do it

1. Name the conservative force: gravity or a spring.
2. For gravity, choose the level where y = 0 and keep it for the whole problem. For a spring, the formula [[1|2]]kx² counts x from the relaxed length.
3. Work out U at the start and at the end.
4. Subtract: ΔU = U_{f} − U_{i}. It is positive if the object rises or the spring ends up more stretched or squeezed.
5. If you want the work of the force itself, change the sign: W_{c} = −ΔU.

## Table

```quarry-table
head:
- Force
- Conservative?
- Potential energy
rows:
- - Gravity near the ground
  - "yes"
  - U_{g} = mgy
- - Ideal spring
  - "yes"
  - U_{s} = [[1|2]]kx²
- - Kinetic friction
  - "no"
  - none
- - Air drag
  - "no"
  - none
```

## Worked example

```quarry-example
id: physics-1/work-energy-and-power/conservative-forces-and-potential-energy/example
title: Over the ridge to camp
q: A hiker with her pack has a mass of 68 kg. She starts at a height of 1,240 m, crosses a ridge at 1,610 m and camps at 1,420 m. How much has the gravitational potential energy changed, and how much work has gravity done on her?
steps:
- do: Δy = 1,420 − 1,240 = 180 m.
  because: Only the start and the end count. The ridge lies between them and does not enter.
- do: ΔU_{g} = 68 × 9.8 × 180 = 119,952 J ≈ 120,000 J.
  because: ΔU_{g} = mgΔy, and it is positive because she ends higher.
- do: W_{g} = −ΔU_{g} ≈ −120,000 J.
  because: Gravity pulls down while she gains height, so its work is negative.
a: |-
  ΔU_{g} ≈ +120,000 J
  Gravity's work ≈ −120,000 J
check: 'In two legs: up 370 m gives +246,568 J, down 190 m gives −126,616 J, and together they make +119,952 J.'
```

## The trap

Giving the work of gravity and the change in U the same sign. They are opposites. Raise a 10 N box by 2 m: gravity's work is −20 J and ΔU_{g} is +20 J. Before you go on, ask whether the object ended higher or lower. Higher means that U_{g} went up.

## Other ways to see it

```quarry-ways
- label: Three ways to one shelf
  text: Bring a 2 kg box to a shelf 1.5 m up. Lift it straight up, slide it up a smooth ramp 3 m long, or raise it 2 m and set it down 0.5 m. The weight is 19.6 N, and gravity's work comes out the same each time.
  visual:
    kind: value_rows
    params:
      headings:
      - Path
      - Gravity's work
      rows:
      - - straight up
        - −29.4 J
      - - ramp
        - −29.4 J
      - - over the top
        - −29.4 J
      focus: []
    caption: 'Over the top: −39.2 J on the way up and +9.8 J on the way down make −29.4 J.'
- label: Why friction has no U
  text: Push a box 2 m across a floor and 2 m back, against a friction force of 10 N. Friction does −20 J each way, −40 J in all, and the box is where it began. One place can hold only one value of U, so a round trip must bring ΔU = 0. Friction's −40 J fits no such account.
- label: Whose energy it is
  text: Gravity acts between two things, the book and Earth, and U belongs to the pair. Pull them apart and U grows. People say "the book's potential energy" for short, because Earth hardly moves.
```

## Common mistakes

```quarry-counter
- wrong: U_{g} can never be negative.
  why: U_{g} = mgy depends on where you put y = 0. Below that level y is negative, and U_{g} is too.
  right: A negative U_{g} means that the object is below your zero level. Only the changes in U_{g} matter.
- wrong: Taking the longer ramp gives the box more potential energy.
  why: Both ramps end at the same height. On the longer one you push with a smaller force over a longer distance.
  right: The same height is the same U_{g}, whatever the ramp.
```

## Tips

- Put y = 0 at the lowest point of the problem, and no U_{g} will be negative.
- mgy is good near the ground, where g hardly changes. Satellites need another formula, which comes with gravitation.

## Reminders

```quarry-remind
- skill: Work done by a changing force
  text: A spring's own work from x_{i} to x_{f} is [[1|2]]kx_{i}² − [[1|2]]kx_{f}². Change its sign and you have ΔU_{s}.
- skill: Work done by a constant force
  text: Gravity does positive work on the way down, negative on the way up, and none on a level path.
```

## Practice ladder

```quarry-ladder
- id: physics-1/work-energy-and-power/conservative-forces-and-potential-energy/ladder/rung-1-two-choices-of-zero
  title: 'Rung 1: two choices of zero'
  q: A 1.5 kg lamp stands on a shelf 1.8 m above the floor. A tabletop is 0.70 m above the floor. Find U_{g} of the lamp with y = 0 at the floor, and with y = 0 at the tabletop. Then find ΔU_{g} both ways if the lamp is brought down to the floor.
  steps:
  - do: 'From the floor: U_{g} = 1.5 × 9.8 × 1.8 = 26.46 J. From the tabletop: 1.5 × 9.8 × 1.1 = 16.17 J.'
    because: The shelf is 1.8 − 0.70 = 1.1 m above the tabletop.
  - do: 'On the floor: 0 J by the first choice, and 1.5 × 9.8 × (−0.70) = −10.29 J by the second.'
    because: The floor lies 0.70 m below the tabletop, so y is negative there.
  - do: 'ΔU_{g}: 0 − 26.46 = −26.46 J, and −10.29 − 16.17 = −26.46 J.'
    because: End minus start, each with its own zero.
  a: "26.46 J and 16.17 J on the shelf\nΔU_{g} = −26.46 J both ways"
  check: The drop is 1.8 m by either choice, and 1.5 × 9.8 × 1.8 = 26.46.
- id: physics-1/work-energy-and-power/conservative-forces-and-potential-energy/ladder/rung-2-a-number-you-do-not-need
  title: 'Rung 2: a number you do not need'
  q: A 22 kg child goes down a spiral slide. The track is 9.0 m long and ends 3.2 m lower than it starts. There is some friction. How much work does gravity do on the child?
  steps:
  - do: Δy = −3.2 m, so ΔU_{g} = 22 × 9.8 × (−3.2) ≈ −690 J.
    because: Gravity's work depends only on the change in height, so the length of the track is not needed.
  - do: W_{g} = −ΔU_{g} ≈ +690 J.
    because: Friction does work of its own. It does not change the work of gravity.
  a: about +690 J
  check: Along the track the weight has an average component of 215.6 × [[3.2|9.0]] ≈ 76.7 N, and 76.7 × 9.0 ≈ 690 J.
- id: physics-1/work-energy-and-power/conservative-forces-and-potential-energy/ladder/rung-3-gravity-and-a-spring-together
  title: 'Rung 3: gravity and a spring together'
  q: You hook a 0.50 kg bag onto a relaxed hanging spring with k = 35 N/m, and lower it slowly by hand until the spring holds it. Find ΔU_{g}, ΔU_{s} and the work your hand did on the bag.
  steps:
  - do: The spring holds the bag when 35x = 0.50 × 9.8 = 4.9, so x = 0.14 m.
    because: At rest, the spring's pull equals the weight.
  - do: ΔU_{g} = −4.9 × 0.14 = −0.686 J, and ΔU_{s} = [[1|2]] × 35 × 0.14² = +0.343 J.
    because: The bag goes down 0.14 m, and the spring stretches by as much.
  - do: W_{hand} = 0.343 J − 0.686 J = −0.343 J.
    because: 'K is 0 at both ends, so all the works add to 0: W_{hand} − ΔU_{g} − ΔU_{s} = 0.'
  a: |-
    ΔU_{g} = −0.686 J
    ΔU_{s} = +0.343 J
    Your hand: −0.343 J
  check: 'Your hand first carries the full 4.9 N upward and at the end nothing, 2.45 N on average, against the motion over 0.14 m: −0.343 J.'
- id: physics-1/work-energy-and-power/conservative-forces-and-potential-energy/ladder/rung-4-once-around-a-square
  title: 'Rung 4: once around a square'
  q: 'A puck is led once around a square with sides of 5.0 m: east, north, west, south. Force A is always 12 N toward the east. Force B is always 12 N straight against the motion. Find the work of each around the square. Which one cannot be conservative?'
  steps:
  - do: 'Force A: +60 J going east, 0 J going north, −60 J going west, 0 J going south. Total: 0 J.'
    because: The angle between the force and the motion is 0°, 90°, 180° and 90° in turn.
  - do: 'Force B: −60 J on every side. Total: −240 J.'
    because: The angle is 180° all the time.
  - do: Force B cannot be conservative.
    because: A conservative force does 0 J around every closed path.
  a: |-
    Force A: 0 J
    Force B: −240 J, so B is not conservative
  check: Force A does the work 12 × (change in the distance east) on any path, so it does have a potential energy, U = −12x. Force B behaves like friction.
```

## Flash cards

```quarry-flash
- id: physics-1/work-energy-and-power/conservative-forces-and-potential-energy/flash/what-makes-a-force-conservative
  q: What makes a force conservative?
  a: Its work depends only on where the path starts and ends, not on the path between.
- id: physics-1/work-energy-and-power/conservative-forces-and-potential-energy/flash/gravity-does-30-j-of-work
  q: Gravity does +30 J of work on a falling ball. What is ΔU_{g}?
  a: −30 J, because ΔU = −W_{c}.
- id: physics-1/work-energy-and-power/conservative-forces-and-potential-energy/flash/where-is-x-0-in
  q: Where is x = 0 in U_{s} = [[1|2]]kx²?
  a: At the relaxed length of the spring. The formula counts the stretch or the squeeze from there.
```
