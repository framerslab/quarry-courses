---
id: a5e8af44-66b4-5a5f-ab33-62fba5d26347
slug: friction-drag-and-terminal-velocity
title: Friction, drag, and terminal velocity
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/forces-and-newtons-laws/friction-drag-and-terminal-velocity
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Friction, drag, and terminal velocity

## In plain words

Push lightly on a heavy sofa. It stays, because the floor pushes back exactly as hard. This is **static friction**, and it grows with your push up to a limit. Push past the limit, and the sofa slides. Now **kinetic friction** acts, with a nearly steady size that is usually below the limit. The force with which air or water holds back a thing moving through it is called **drag**, and it behaves differently. A thing at rest in still air meets none, and it grows fast with speed. So a falling hailstone speeds up less and less, as the drag comes closer and closer to its weight. The speed closes in on a limit, its **terminal velocity**.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Friction (N) against push (N)
    data:
      values:
      - push: 0
        f: 0
      - push: 105.84
        f: 105.84
    layer:
    - mark: line
      encoding:
        x:
          field: push
          type: quantitative
          title: Push (N)
        "y":
          field: f
          type: quantitative
          title: Friction (N)
          scale:
            domain:
            - 0
            - 120
    - mark:
        type: line
        strokeDash:
        - 5
        - 3
      data:
        values:
        - push: 105.84
          f: 82.32
        - push: 160
          f: 82.32
      encoding:
        x:
          field: push
          type: quantitative
          title: Push (N)
        "y":
          field: f
          type: quantitative
          title: Friction (N)
          scale:
            domain:
            - 0
            - 120
caption: A 24 kg box of books on a level floor, the one worked out in the example below. Up to a limit, here 105.8 N, friction matches the push (solid line) and the box stays. Beyond it the box slides, and friction is 82.3 N (dashed line).
```

![Friction (N) against push (N). Friction (N) by Push (N). Solid line: 0 at 0 and 105.84 at 105.84. Dashed line: 82.32 at 105.84 and 82.32 at 160.](./assets/diagrams/friction-drag-and-terminal-velocity-picture-1.svg)

## Why it works

Press two surfaces together harder, and they grip at more tiny points. So the limit of static friction, and the size of kinetic friction, grow in step with the normal force. This is a measured rule that holds roughly for dry surfaces, not a law like ΣF = ma. Drag has another cause: a moving body must push the air aside. At twice the speed it meets twice as much air each second and gives it twice the speed, so the force is four times as large. A dropped body starts with its weight as the net force. As it speeds up, drag takes away more and more. The net force shrinks toward 0, and the velocity settles.

## The rule

Static friction: f_{s} ≤ μ_{s}F_{N}. It is as large as it must be to prevent sliding, up to that limit. Kinetic friction: f_{k} = μ_{k}F_{N}, against the sliding. The **coefficient of friction** μ, the Greek letter mu, is a number without a unit that belongs to a pair of surfaces, and usually μ_{k} is less than μ_{s}. Drag on things of everyday size and speed, in air or water: F_{d} = [[1|2]]ρC_{d}Av², against its motion through the air or water. Here v is the speed of the thing relative to the air or water, not to the ground, and ρ, the Greek letter rho, is the density of the air or water, the mass of each cubic meter: about 1.2 kg/m³ for air near the ground. A is the area that faces the motion, and C_{d}, the drag coefficient, is a number set mostly by the shape and nearly steady at such speeds. At terminal velocity the net force is 0. For a body falling through air, with only its weight and the drag on it, that means F_{d} = mg and v_{t} = √{[[2mg|ρC_{d}A]]}.

## How to do it

1. Find F_{N} first, from the axis straight out of the surface: mg on a level floor, mg cos θ on a ramp, if nothing else pushes or pulls along that axis and nothing accelerates along it.
2. If the object does not slide over the surface, find from ΣF = ma how much static friction that takes, and compare it with the limit μ_{s}F_{N}.
3. Up to the limit it does not slide, and static friction is what you worked out. Above the limit it slides.
4. If it slides, take f_{k} = μ_{k}F_{N} against the sliding, and solve ΣF = ma.
5. For a fall through air, set F_{d} = mg to find the terminal velocity. Below that speed, a = g − [[F_{d}|m]].

## Table

```quarry-table
head:
- Force
- Size
- How it depends on speed
rows:
- - static friction
  - what prevents sliding, up to μ_{s}F_{N}
  - there is no sliding
- - kinetic friction
  - μ_{k}F_{N}
  - hardly at all
- - drag, everyday sizes and speeds
  - '[[1|2]]ρC_{d}Av²'
  - grows with v²
- - drag on a body both tiny and slow, such as a drop of mist in air
  - bv, with a constant b
  - grows with v
```

## Worked example

```quarry-example
id: physics-1/forces-and-newtons-laws/friction-drag-and-terminal-velocity/example
title: A box of books, pushed twice
q: A 24 kg box of books stands on a level floor, with μ_{s} = 0.45 and μ_{k} = 0.35. You push it horizontally, first with 90 N and then with 120 N. Find the friction and the acceleration each time.
steps:
- do: F_{N} = 24 × 9.8 = 235.2 N, so the limit of static friction is 0.45 × 235.2 = 105.84 N.
  because: The floor is level and nothing else pushes up or down.
- do: 'Push of 90 N: the box stays. Friction is 90 N and a = 0.'
  because: "90 N is below the limit, so static friction matches the push."
- do: 'Push of 120 N: the box slides, and friction is 0.35 × 235.2 = 82.32 N.'
  because: "120 N is above the limit, so kinetic friction takes over."
- do: a = [[120 − 82.32|24]] = [[37.68|24]] = 1.57 m/s².
  because: ΣF = ma along the floor.
a: "90 N push: friction 90 N, no acceleration\n120 N push: friction about 82.3 N, 1.57 m/s² forward"
check: "24 × 1.57 = 37.68 N speeds the box up, and 82.32 N cancels the friction. Together they are the 120 N of the push."
```

## The trap

Writing μ_{s}F_{N} for the friction on anything that is at rest. That product is the limit, not the force. Under a push of 90 N, the box with the limit of 105.8 N feels 90 N of friction. If it felt 105.8 N, it would start to move toward you.

## Other ways to see it

```quarry-ways
- label: When you ease off the push
  text: Push the 24 kg box of the graph with 90 N, and it stays. Raise the push to 120 N, and it slides, with 82.3 N of friction against it. Now ease off to 90 N again. This time the box slides on and even gains a little speed, because 90 N is more than 82.3 N. Whether a push of 90 N moves the box depends on whether it is sliding already.
  visual:
    kind: value_rows
    params:
      headings:
      - Push
      - The box
      - Friction
      rows:
      - - "90 N"
        - stays
        - "90 N"
      - - "120 N"
        - starts to slide
        - "82.3 N"
      - - "90 N again"
        - slides on
        - "82.3 N"
      focus:
      - 1
      - 3
    caption: The same push of 90 N, first on the box at rest and later on the sliding box.
- label: As wind on a bicycle
  text: Ride through still air at 5 m/s and you hardly notice it. At 10 m/s it pushes back four times as hard, and at 15 m/s nine times as hard. The air is the same. Only your speed has changed.
- label: As a fall in slow steps
  text: At the start only the weight acts, and a = g. As the speed grows, drag cancels more and more of the weight, so each second adds less speed than the one before. The speed closes in on the limit, and the curve flattens.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Speed (m/s) against time (s)
        data:
          values:
          - t: 0
            v: 0
            s: fall
          - t: 0.5
            v: 4.8
            s: fall
          - t: 1
            v: 9.1
            s: fall
          - t: 1.5
            v: 12.5
            s: fall
          - t: 2
            v: 15
            s: fall
          - t: 3
            v: 17.9
            s: fall
          - t: 4
            v: 19.1
            s: fall
          - t: 5
            v: 19.6
            s: fall
          - t: 6
            v: 19.8
            s: fall
          - t: 8
            v: 19.9
            s: fall
          - t: 0
            v: 19.9
            s: limit
          - t: 8
            v: 19.9
            s: limit
        mark: line
        encoding:
          x:
            field: t
            type: quantitative
            title: Time (s)
          "y":
            field: v
            type: quantitative
            title: Speed (m/s)
            scale:
              domain:
              - 0
              - 25
          color:
            field: s
    caption: 'A hailstone 2.0 cm across, the one of rung 3 below, let go from rest: its speed climbs toward its terminal velocity of 19.9 m/s.'
```

## Common mistakes

```quarry-counter
- wrong: Friction always acts against the motion of an object.
  why: It acts against the sliding of one surface over the other. When you push off for a step, your shoe would slip backward on the ground, so static friction pushes it forward.
  right: Ask which way the surface would slide. Friction on it points the other way.
- wrong: A heavy ball and a light ball of the same size and surface fall equally fast through air.
  why: Both meet the same drag at the same speed, but the heavy one needs more drag to balance its weight.
  right: The heavy one ends up faster. With drag that grows as v², four times the mass has twice the terminal velocity.
- wrong: Turn a brick onto its wide side, and it is harder to drag.
  why: In f_{k} = μ_{k}F_{N} there is no area. The weight is spread over more surface, which is pressed less at each point.
  right: With the same two surfaces and the same weight, friction is about the same.
```

## Tips

- Before you reach for a coefficient, ask one question: do the two surfaces slide over each other? The answer picks the formula.
- These formulas leave out buoyancy, the upward push that air and water give even to a body at rest. For a stone in air it is tiny. For a balloon in air or a swimmer in water it is not.

## Reminders

```quarry-remind
- skill: The normal force
  text: F_{N} comes from ΣF = ma across the surface. You can count on mg only on a level surface, with no acceleration up or down and nothing else pushing or pulling up or down.
- skill: Solving for a squared unknown
  text: From 3v² = 75, first v² = 25, then v = 5 for a speed.
```

## Practice ladder

```quarry-ladder
- id: physics-1/forces-and-newtons-laws/friction-drag-and-terminal-velocity/ladder/rung-1-getting-it-to-move
  title: 'Rung 1: getting it to move'
  q: A 60 kg wardrobe stands on a level floor, with μ_{s} = 0.40. What horizontal push must you pass to get it moving?
  steps:
  - do: F_{N} = 60 × 9.8 = 588 N.
    because: On a level floor, with a horizontal push, the floor carries the weight.
  - do: 'Limit: 0.40 × 588 = 235.2 N.'
    because: Static friction holds up to μ_{s}F_{N}.
  a: about 235 N
  check: '[[235.2|588]] = 0.40, which is μ_{s}.'
- id: physics-1/forces-and-newtons-laws/friction-drag-and-terminal-velocity/ladder/rung-2-friction-read-from-the-motion
  title: 'Rung 2: friction read from the motion'
  q: A puck slides over level ice. It starts at 6.0 m/s and stops after 36 m. What is the coefficient of kinetic friction, with drag left out?
  steps:
  - do: "0 = 6.0² + 2a × 36, so a = −[[36|72]] = −0.50 m/s²."
    because: v² = v_{0}² + 2aΔx holds, because the friction and so the acceleration are constant.
  - do: μ_{k}mg = m × 0.50, so μ_{k} = [[0.50|9.8]] ≈ 0.051.
    because: Friction is the only force along the ice, and the mass divides out.
  a: about 0.051
  check: At 0.50 m/s² the stop takes 12 s. The average speed is 3.0 m/s, and 3.0 × 12 = 36 m.
- id: physics-1/forces-and-newtons-laws/friction-drag-and-terminal-velocity/ladder/rung-3-a-falling-hailstone
  title: 'Rung 3: a falling hailstone'
  q: A round hailstone is 2.0 cm across and has a mass of 3.8 g. Take C_{d} = 0.50 and ρ = 1.2 kg/m³. What is its terminal velocity?
  steps:
  - do: 'Weight: 0.0038 × 9.8 ≈ 0.0372 N.'
    because: "3.8 g is 0.0038 kg."
  - do: 'Area: π × 0.010² ≈ 3.14 × 10^{−4} m².'
    because: From below a ball looks like a disk. Its radius is 1.0 cm = 0.010 m.
  - do: F_{d} = [[1|2]] × 1.2 × 0.50 × 3.14 × 10^{−4} × v² ≈ 9.42 × 10^{−5} × v².
    because: Put everything but the speed into the drag formula.
  - do: v_{t}² ≈ [[0.0372|9.42 × 10^{−5}]] ≈ 395, so v_{t} ≈ 19.9 m/s.
    because: At terminal velocity the drag equals the weight.
  a: about 19.9 m/s, or 72 km/h
  check: 'Drag at 19.9 m/s: 9.42 × 10^{−5} × 396 ≈ 0.0373 N, the weight within the rounding.'
- id: physics-1/forces-and-newtons-laws/friction-drag-and-terminal-velocity/ladder/rung-4-halfway-to-the-limit
  title: 'Rung 4: halfway to the limit'
  q: The same hailstone falls from rest. What is its acceleration at the moment when it moves at half its terminal velocity?
  steps:
  - do: The drag is ([[1|2]])² = [[1|4]] of the weight.
    because: Drag grows with v², and at the full terminal velocity it equals the weight.
  - do: 'Net force: mg − [[1|4]]mg = [[3|4]]mg, downward.'
    because: Weight points down and drag points up.
  - do: a = [[3|4]] × 9.8 = 7.35 m/s².
    because: Divide by m.
  a: "7.35 m/s² downward"
  check: 'With numbers: at 9.94 m/s the drag is 9.42 × 10^{−5} × 98.8 ≈ 0.00931 N. The weight is 0.0038 × 9.8 = 0.03724 N, and (0.03724 − 0.00931) ÷ 0.0038 = 7.35 m/s².'
- id: physics-1/forces-and-newtons-laws/friction-drag-and-terminal-velocity/ladder/rung-5-more-load-on-one-parachute
  title: 'Rung 5: more load on one parachute'
  q: A parachute and its load, 90 kg together, come down at a steady 5.0 m/s. At what steady speed do they come down when the load is raised so that the whole has 120 kg?
  steps:
  - do: v_{t}² is proportional to the mass.
    because: In v_{t}² = [[2mg|ρC_{d}A]] everything but m stays the same.
  - do: v_{t}² = 25 × [[120|90]] ≈ 33.3.
    because: "5.0² = 25, and the mass is [[4|3]] as large."
  - do: v_{t} ≈ 5.77 m/s.
    because: Take the square root at the end.
  a: about 5.8 m/s
  check: Drag was 90 × 9.8 = 882 N at 5.0 m/s. At 5.77 m/s it is 882 × [[33.3|25]] ≈ 1,175 N, close to the new weight of 1,176 N.
```

## Flash cards

```quarry-flash
- id: physics-1/forces-and-newtons-laws/friction-drag-and-terminal-velocity/flash/you-push-a-crate-with-50
  q: A crate stands on a level floor. You push it horizontally with 50 N, nothing else pushes it sideways, and it does not move. How large is the friction?
  a: "50 N. At rest, static friction matches the push."
- id: physics-1/forces-and-newtons-laws/friction-drag-and-terminal-velocity/flash/what-is-the-acceleration-of-a
  q: What is the acceleration of a body that falls at its terminal velocity?
  a: "0, because the drag is as large as the weight."
- id: physics-1/forces-and-newtons-laws/friction-drag-and-terminal-velocity/flash/a-cyclist-in-still-air-goes
  q: A cyclist in still air goes three times as fast as before. How does the drag change?
  a: It is 9 times as large, because it grows with v².
```
