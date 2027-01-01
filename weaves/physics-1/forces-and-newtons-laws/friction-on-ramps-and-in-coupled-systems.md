---
id: "4db6c01d-8d33-572d-b9c1-5c8c3573443c"
slug: friction-on-ramps-and-in-coupled-systems
title: Friction on ramps and in coupled systems
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/forces-and-newtons-laws/friction-on-ramps-and-in-coupled-systems
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Friction on ramps and in coupled systems

## In plain words

Lay a book on a board and slowly raise one end. At first static friction holds the book. But tilting does two things: the pull along the board grows, and the book presses less on the board, so the limit of friction shrinks. At one angle the pull reaches the limit, and if you tilt any further, the book slides. That angle is called the **angle of repose**, and it depends on the two surfaces, not on the book's weight. Once a thing slides, friction points against the sliding: up the slope for a book that slides down, down the slope for one you shoved upward. Friction can also drive: on a truck that speeds up, the bed's friction pushes a box forward.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 0
    - 0
    - -4
    - mg
  - - 0
    - 0
    - 1.73
    - 3
    - "N"
  - - 0
    - 0
    - -1.73
    - 1
    - f
  guides:
  - - -3
    - 1.73
    - 3
    - -1.73
  angle: []
caption: A book at rest on a board (dashed) tilted at 30°. The weight mg, the normal force N and the friction f, which points up the slope, add to 0.
```

![mg from (0, 0) to (0, −4). N from (0, 0) to (1.73, 3). f from (0, 0) to (−1.73, 1). Dashed guides: (−3, 1.73) to (3, −1.73).](./assets/diagrams/friction-on-ramps-and-in-coupled-systems-picture-1.svg)

## Why it works

On a ramp the pull along the slope is mg sin θ, and static friction can hold up to μ_{s}F_{N} = μ_{s}mg cos θ. At the angle of repose the two are equal. Divide both by mg cos θ, and tan θ = μ_{s} is left. The mass is gone, because a heavier book is pulled harder and gripped harder in the same measure. When a book slides down, kinetic friction takes μ_{k}mg cos θ away from the pull. When it slides up, its own weight and friction both act down the slope, so it slows down faster than on a smooth ramp.

## The rule

On a ramp at angle θ where only the weight, the normal force and friction act, F_{N} = mg cos θ. An object at rest that can slide but not tip or roll stays at rest as long as tan θ ≤ μ_{s}. The angle of repose is the θ with tan θ = μ_{s}. Sliding down the slope: a = g(sin θ − μ_{k} cos θ), down the slope; a negative result means that it slows down. Sliding up the slope: a = g(sin θ + μ_{k} cos θ), also directed down the slope. In a coupled system, take the direction of motion along the rope as positive. Kinetic friction from a surface at rest points the other way, so it counts with a minus sign.

## How to do it

1. Find F_{N} from the axis across the surface.
2. Ask which way the surfaces slide, or would slide. Draw friction the other way.
3. At rest: work out the friction that is needed and compare it with μ_{s}F_{N}.
4. Sliding: put f_{k} = μ_{k}F_{N} into ΣF = ma along the slope or along the rope.
5. When something that slides uphill stops, go back to the third step. It may stay, or it may slide back down.

## Worked example

```quarry-example
id: physics-1/forces-and-newtons-laws/friction-on-ramps-and-in-coupled-systems/example
title: A parcel in a chute
q: A parcel is let go at the top of a straight chute, 4.0 m long and tilted at 35°, and slides down it. The coefficient of kinetic friction is 0.30. Find its acceleration and its speed at the bottom.
steps:
- do: 'Across the chute: F_{N} = mg cos 35°, so f_{k} = 0.30 × mg cos 35° ≈ 0.2457mg.'
  because: The parcel does not leave the chute, and cos 35° ≈ 0.8192.
- do: 'Along the chute: ma = mg sin 35° − 0.2457mg ≈ (0.5736 − 0.2457)mg.'
  because: The parcel slides down, so friction points up the slope.
- do: a ≈ 0.3279 × 9.8 ≈ 3.21 m/s².
  because: The mass divides out.
- do: v² = 2 × 3.21 × 4.0 ≈ 25.7, so v ≈ 5.07 m/s.
  because: v² = v_{0}² + 2aΔx with v_{0} = 0.
a: |-
  about 3.21 m/s² down the chute
  about 5.07 m/s at the bottom
check: The slide takes 5.07 ÷ 3.21 ≈ 1.58 s at an average of 2.53 m/s, and 2.53 × 1.58 ≈ 4.0 m.
```

## The trap

Writing μmg on a ramp. The ramp carries only the part mg cos θ, so the limit of static friction is μ_{s}mg cos θ and kinetic friction is μ_{k}mg cos θ. At 35° that is 18% less than on level ground. A slanted push or pull changes F_{N} again. Find F_{N} first, each time.

## Other ways to see it

```quarry-ways
- label: As two curves that cross
  text: Take a block that weighs 10 N, with μ_{s} = 0.5. As the board rises, the pull along it climbs and the limit of friction sinks. They meet a little below 27°. Before that point the block stays, and after it the block slides.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Force (N) against tilt (degrees)
        data:
          values:
          - t: 0
            F: 0
            s: pull
          - t: 10
            F: 1.74
            s: pull
          - t: 20
            F: 3.42
            s: pull
          - t: 30
            F: 5
            s: pull
          - t: 40
            F: 6.43
            s: pull
          - t: 0
            F: 5
            s: limit
          - t: 10
            F: 4.92
            s: limit
          - t: 20
            F: 4.7
            s: limit
          - t: 30
            F: 4.33
            s: limit
          - t: 40
            F: 3.83
            s: limit
        mark: line
        encoding:
          x:
            field: t
            type: quantitative
            title: Tilt (degrees)
          "y":
            field: F
            type: quantitative
            title: Force (N)
            scale:
              domain:
              - 0
              - 8
          color:
            field: s
    caption: The pull 10 sin θ against the limit 0.5 × 10 cos θ. They cross where tan θ = 0.5, at about 26.6°.
- label: As a question before the arrow
  text: Before you draw friction, ask whether the surfaces slide. If they do, friction points against the sliding. If they do not, ask which way they would begin to slide without friction. A parked car would slide down the hill, so friction points uphill. A box on a truck that starts to move would be left behind, so friction points forward. The arrow always points against that slide.
```

## Common mistakes

```quarry-counter
- wrong: A heavy box starts to slide at a smaller tilt than a light one.
  why: Twice the mass doubles the pull along the slope and doubles the limit of friction too.
  right: With the same surfaces both start to slide at the same angle, tan θ = μ_{s}.
- wrong: On a ramp friction always points up the slope.
  why: It points against the sliding. A crate that slides uphill is slowed by friction that points downhill.
  right: Up the slope for something at rest or sliding down, if only its weight pulls it along the slope. Down the slope for something sliding up.
```

## Tips

- For a thing set down at rest on a ramp, with only its weight to pull it along the slope, compare tan θ with μ_{s} before you compute anything else.
- When an object slides down at a steady speed, a = 0 and tan θ = μ_{k}. That is a way to measure μ_{k}.

## Reminders

```quarry-remind
- skill: Inclines, pulleys, and coupled systems
  text: On a ramp at θ, mg sin θ pulls down the slope and mg cos θ presses into it.
- skill: Friction, drag, and terminal velocity
  text: f_{s} ≤ μ_{s}F_{N} at rest, and f_{k} = μ_{k}F_{N} while sliding.
```

## Practice ladder

```quarry-ladder
- id: physics-1/forces-and-newtons-laws/friction-on-ramps-and-in-coupled-systems/ladder/rung-1-friction-from-an-angle
  title: 'Rung 1: friction from an angle'
  q: A coin lies on the cover of a cookbook. You raise one edge slowly, and the coin starts to slide at 22°. What is μ_{s} for coin and cover?
  steps:
  - do: At that angle mg sin 22° = μ_{s}mg cos 22°.
    because: The pull has reached the limit of static friction.
  - do: μ_{s} = tan 22° ≈ 0.40.
    because: Divide both sides by mg cos 22°.
  a: about 0.40
  check: sin 22° ≈ 0.375 and 0.404 × cos 22° ≈ 0.404 × 0.927 ≈ 0.375.
- id: physics-1/forces-and-newtons-laws/friction-on-ramps-and-in-coupled-systems/ladder/rung-2-does-it-stay
  title: 'Rung 2: does it stay'
  q: A 20 kg box is set down on a loading ramp tilted at 18°, with μ_{s} = 0.35. Does it stay? How large is the friction?
  steps:
  - do: tan 18° ≈ 0.325, which is less than 0.35. The box stays.
    because: It stays as long as tan θ ≤ μ_{s}.
  - do: 'Friction: 20 × 9.8 × sin 18° ≈ 60.6 N, up the slope.'
    because: At rest the forces along the slope add to 0, so friction matches the pull and not the limit.
  a: It stays. The friction is about 60.6 N.
  check: "196 × 0.309 ≈ 60.6 N is needed. The limit is 0.35 × 196 × cos 18° ≈ 65.2 N, a little more than that."
- id: physics-1/forces-and-newtons-laws/friction-on-ramps-and-in-coupled-systems/ladder/rung-3-shoved-uphill
  title: 'Rung 3: shoved uphill'
  q: You shove a crate up a 20° ramp and let go of it at 4.0 m/s. Here μ_{k} = 0.25 and μ_{s} = 0.45. How far up the ramp does it slide, and does it come back?
  steps:
  - do: a = 9.8 × (sin 20° + 0.25 cos 20°) ≈ 9.8 × (0.3420 + 0.2349) ≈ 5.65 m/s², down the slope.
    because: The crate slides up, so friction points down the slope, along with the pull.
  - do: Δx = [[4.0²|2 × 5.65]] = [[16|11.3]] ≈ 1.4 m.
    because: v² = v_{0}² + 2aΔx with v = 0 at the highest point.
  - do: tan 20° ≈ 0.364, which is less than 0.45. The crate stays there.
    because: Once it has stopped, static friction decides.
  a: about 1.4 m, and it stays there
  check: 'The stop takes 4.0 ÷ 5.65 ≈ 0.708 s at an average of 2.0 m/s: 2.0 × 0.708 ≈ 1.4 m.'
- id: physics-1/forces-and-newtons-laws/friction-on-ramps-and-in-coupled-systems/ladder/rung-4-a-rough-table-and-a-hanging-weight
  title: 'Rung 4: a rough table and a hanging weight'
  q: A 4.0 kg block lies on a level table, with μ_{s} = 0.35 and μ_{k} = 0.25. A light string runs from it over a light pulley without friction to a hanging 2.0 kg weight. Does the block start to move after you let go? If so, find the acceleration and the tension.
  steps:
  - do: The weight pulls with 2.0 × 9.8 = 19.6 N. The limit of static friction is 0.35 × 39.2 = 13.72 N.
    because: F_{N} = 4.0 × 9.8 = 39.2 N on the level table.
  - do: "19.6 is more than 13.72, so it moves, and friction becomes 0.25 × 39.2 = 9.8 N."
    because: To hold the system at rest, friction would have to match the whole 19.6 N.
  - do: a = [[19.6 − 9.8|6.0]] ≈ 1.63 m/s².
    because: The weight drives, friction holds back, and both bodies move.
  - do: 'Hanging weight alone: T = 2.0 × (9.8 − 1.633) ≈ 16.3 N.'
    because: "19.6 − T = 2.0 × a, with down as positive."
  a: |-
    It moves: a ≈ 1.63 m/s²
    T ≈ 16.3 N
  check: 'Block alone: 16.33 − 9.8 = 6.53 N, and 4.0 × 1.633 ≈ 6.53 N.'
- id: physics-1/forces-and-newtons-laws/friction-on-ramps-and-in-coupled-systems/ladder/rung-5-a-box-on-a-truck
  title: 'Rung 5: a box on a truck'
  q: A box stands loose on the level bed of a truck, with μ_{s} = 0.40 between box and bed. How fast may the truck speed up before the box slips? At that acceleration, how long does it take to reach 15 m/s from rest?
  steps:
  - do: The only force along the bed is static friction on the box, and it points forward.
    because: Without friction the box would be left behind as the truck pulls away.
  - do: ma ≤ 0.40mg, so a ≤ 0.40 × 9.8 = 3.92 m/s².
    because: Friction must give the box the truck's acceleration, and it cannot pass its limit.
  - do: t = [[15|3.92]] ≈ 3.83 s.
    because: v = at from rest.
  a: |-
    up to 3.92 m/s²
    about 3.83 s to reach 15 m/s
  check: '[[3.92|9.8]] = 0.40, which is μ_{s}, and 3.92 × 3.83 ≈ 15.0 m/s. The mass never entered, so a light box and a heavy one with the same μ_{s} slip at the same acceleration.'
```

## Flash cards

```quarry-flash
- id: physics-1/forces-and-newtons-laws/friction-on-ramps-and-in-coupled-systems/flash/for-a-block-on-a-board
  q: For a block on a board, μ_{s} = 1. At which tilt does it begin to slide?
  a: "45°, because tan 45° = 1."
- id: physics-1/forces-and-newtons-laws/friction-on-ramps-and-in-coupled-systems/flash/a-block-slides-down-a-ramp
  q: A block slides down a ramp of angle θ at a steady speed. What is μ_{k}?
  a: tan θ, because the pull mg sin θ equals the friction μ_{k}mg cos θ.
- id: physics-1/forces-and-newtons-laws/friction-on-ramps-and-in-coupled-systems/flash/a-box-rides-on-a-truck
  q: A box rides on a truck that speeds up, and it does not slip. Which way does friction push the box?
  a: Forward. It is the force that speeds the box up.
```
