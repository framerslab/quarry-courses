---
id: "96aadadc-cc28-5f05-baa6-60eb10f6a449"
slug: uniform-circular-motion-and-turns
title: Uniform circular motion and turns
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/forces-and-newtons-laws/uniform-circular-motion-and-turns
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Uniform circular motion and turns

## In plain words

Let a puck on a cord circle around your hand on a smooth, level table. The cord always pulls the puck toward your hand, and that inward pull bends its path. Let go, and the pull is gone. The puck glides straight ahead, the way it was moving at that moment. So going around a bend is an acceleration, even at a steady speed, because the direction of the velocity keeps changing. Motion in a circle at a steady speed is called **uniform circular motion**. Its acceleration points to the center at every moment and is called the **centripetal acceleration**, from words that mean center-seeking. Something must supply the force inward: a string, the road's grip on your tires, or gravity. At twice the speed, the same bend needs four times the force.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 3
    - 3
    - 3
    - v
  - - 0
    - 3
    - 0
    - 1
    - a
  - - 3
    - 0
    - 3
    - -3
    - v
  - - 3
    - 0
    - 1
    - 0
    - a
  guides:
  - - 0
    - 0
    - 0
    - 3
  - - 0
    - 0
    - 3
    - 0
  angle: []
caption: One ball on a circle around the point (0, 0), at two moments a quarter turn apart. The velocity v turns, and the acceleration a always points to the center.
```

![v from (0, 3) to (3, 3). a from (0, 3) to (0, 1). v from (3, 0) to (3, −3). a from (3, 0) to (1, 0). Dashed guides: (0, 0) to (0, 3); (0, 0) to (3, 0).](./assets/diagrams/uniform-circular-motion-and-turns-picture-1.svg)

## Why it works

In a short time Δt the body covers the distance vΔt on a circle of radius r. The velocity is always at right angles to the radius, so radius and velocity turn through the same angle. Two radii with the short, straight step between their ends, and two velocities with the change Δv between them, make triangles of the same shape. For a very short time the step is as good as the arc, vΔt. So Δv is to v very nearly as vΔt is to r. That makes the size of Δv very nearly [[v²Δt|r]], and dividing by Δt leaves v²/r. The shorter the time, the better this fits, and the closer Δv points straight at the center.

## The rule

Uniform circular motion with radius r and speed v: one lap, 2πr, takes the **period** T, so v = [[2πr|T]]. (This T is a time, not a tension.) The centripetal acceleration is a_{c} = [[v²|r]] = [[4π²r|T²]], toward the center. The net force points to the center too. Its size is [[mv²|r]], and real forces such as tension, friction, a normal force or gravity must supply it. On a flat curve taken at a steady speed, static friction is taken as the only force toward the center, and it cannot be more than μ_{s}mg. So the largest speed is v_{max} = √{μ_{s}gr}.

## How to do it

1. Find the circle: its center, its radius and the plane it lies in.
2. Draw the free-body diagram with real forces only.
3. Point one axis at the center. Along it, the inward forces minus the outward ones equal [[mv²|r]].
4. At right angles to the plane of the circle the forces add to 0.
5. Solve. For a largest or smallest speed, put in the limit of the force that does the turning.

## Table

```quarry-table
head:
- What goes around
- What pulls or pushes it inward
rows:
- - a puck on a cord, on a smooth table
  - the tension in the cord
- - a car on a flat curve
  - static friction on the tires
- - clothes in a washer drum that spins on an upright axle
  - the normal force of the drum
- - a satellite
  - gravity
```

## Worked example

```quarry-example
id: physics-1/forces-and-newtons-laws/uniform-circular-motion-and-turns/example
title: A flat bend
q: A 1,400 kg car takes a flat bend of radius 45 m at a steady 12 m/s. What is its acceleration, what friction does it need, and how large must μ_{s} be at least?
steps:
- do: a_{c} = [[12²|45]] = [[144|45]] = 3.2 m/s², toward the center of the bend.
  because: The speed is steady, so the whole acceleration is the centripetal one.
- do: 'Friction: 1,400 × 3.2 = 4,480 N, toward the center.'
  because: On a flat road the weight and the normal force are vertical. Only friction can point to the center.
- do: μ_{s} ≥ [[4,480|1,400 × 9.8]] = [[4,480|13,720]] ≈ 0.33.
  because: Static friction is at most μ_{s}F_{N}, and here F_{N} = mg.
a: "3.2 m/s² toward the center\n4,480 N of static friction\nμ_{s} of about 0.33 or more"
check: With μ_{s} = 0.3265 the largest speed is √{0.3265 × 9.8 × 45} ≈ √{144} = 12 m/s, the speed of the car.
```

## The trap

Adding one more arrow called "centripetal force". Centripetal names a job, not a new kind of force. On a flat bend friction does the job, and on a string the tension does it. If you draw the friction and a centripetal force besides, you count one force twice. Keep [[mv²|r]] on the other side of the equation, where ma stands.

## Other ways to see it

```quarry-ways
- label: As two arrows
  text: Draw the velocity before and after a short piece of the bend from one point. They are equally long but point different ways. The arrow from the head of the first to the head of the second is the change Δv. It is not 0, and it points to the inside of the bend.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 4
        - 0
        - v₁
      - - 0
        - 0
        - 3.06
        - -2.57
        - v₂
      - - 4
        - 0
        - 3.06
        - -2.57
        - Δv
      guides: []
      angle: []
    caption: A turn to the right through 40° at a steady speed. The change Δv points to the right-hand side, where the center is.
- label: As a straight line bent inward
  text: With no net force a body goes straight on. On a circle, going straight would carry it away from the center. The inward force pulls it back onto the circle at every moment, exactly as much as going straight would have carried it off.
- label: With numbers
  text: On a bend with a radius of 50 m, raise the speed in equal steps. The acceleration climbs in steps that grow, because the speed is squared.
  visual:
    kind: fntable
    params:
      in: v (m/s)
      out: a (m/s²)
      x:
      - "5"
      - "10"
      - "15"
      - "20"
      - "25"
      "y":
      - "0.5"
      - "2"
      - "4.5"
      - "8"
      - "12.5"
    caption: v² ÷ 50 m. From 10 to 20 m/s the speed doubles and the acceleration goes from 2 to 8 m/s².
```

## Common mistakes

```quarry-counter
- wrong: In a car that turns left, a force throws you to the right.
  why: Seen from the road, your body tends to go straight on while the car turns left under you. Then the seat and the door push you to the left, toward the center.
  right: The force on you points inward. The outward "centrifugal force" appears only when you measure from the turning car, which is itself accelerating.
- wrong: A cyclist who circles a track at a steady speed has no acceleration.
  why: The speed is steady, but the velocity changes direction all the time.
  right: The acceleration is v²/r, toward the center of the track.
```

## Tips

- The speed is squared: 10% more speed needs 21% more force, because 1.1² = 1.21.
- For a rate in turns per minute, divide 60 s by it to get the period T in seconds.

## Reminders

```quarry-remind
- skill: Static friction
  text: A rolling tire does not slide on the road, so the friction that turns the car is static, with the limit μ_{s}F_{N}.
- skill: Position, velocity and acceleration
  text: Velocity has a direction. A turn from east to north at a steady speed is a change of velocity.
```

## Practice ladder

```quarry-ladder
- id: physics-1/forces-and-newtons-laws/uniform-circular-motion-and-turns/ladder/rung-1-from-the-time-of-a-lap
  title: 'Rung 1: from the time of a lap'
  q: A child sits 2.0 m from the center of a merry-go-round that turns once every 8.0 s. Find the child's speed and centripetal acceleration.
  steps:
  - do: v = [[2π × 2.0|8.0]] ≈ 1.57 m/s.
    because: One lap is 2πr, and it takes one period.
  - do: a_{c} = [[1.571²|2.0]] ≈ 1.23 m/s².
    because: a_{c} = [[v²|r]].
  a: |-
    about 1.57 m/s
    about 1.23 m/s² toward the center
  check: 'The other formula: [[4π² × 2.0|64]] ≈ [[78.96|64]] ≈ 1.23 m/s².'
- id: physics-1/forces-and-newtons-laws/uniform-circular-motion-and-turns/ladder/rung-2-twice-as-far-out
  title: 'Rung 2: twice as far out'
  q: A second child sits 4.0 m from the center of the same merry-go-round, which turns once every 8.0 s. The first child, at 2.0 m, has an acceleration of 1.23 m/s². Is the second child's acceleration half as large, because r is doubled in v²/r?
  steps:
  - do: Both children have the period T = 8.0 s.
    because: The whole floor turns together.
  - do: The outer child moves at [[2π × 4.0|8.0]] ≈ 3.14 m/s, twice as fast.
    because: The lap is twice as long and takes the same time.
  - do: a_{c} = [[3.142²|4.0]] ≈ 2.47 m/s².
    because: v² is four times as large and r is twice as large.
  a: No. It is twice as large, about 2.47 m/s².
  check: 'a_{c} = [[4π²r|T²]] shows it at once: for a fixed T, the acceleration grows in step with r. For a fixed v it would be halved.'
- id: physics-1/forces-and-newtons-laws/uniform-circular-motion-and-turns/ladder/rung-3-the-same-bend-in-the-rain
  title: 'Rung 3: the same bend in the rain'
  q: A flat bend has a radius of 60 m. For a set of tires, take μ_{s} = 0.80 on the dry road and 0.45 on the wet one. What is the largest speed in each case, by this model?
  steps:
  - do: 'Dry: v_{max} = √{0.80 × 9.8 × 60} = √{470.4} ≈ 21.7 m/s.'
    because: 'At the largest speed, friction is at its limit: μ_{s}mg = [[mv²|r]].'
  - do: 'Wet: v_{max} = √{0.45 × 9.8 × 60} = √{264.6} ≈ 16.3 m/s.'
    because: Only μ_{s} has changed.
  a: about 21.7 m/s dry and 16.3 m/s wet (78 and 59 km/h)
  check: The speeds stand in the ratio √{[[0.45|0.80]]} = √{0.5625} = 0.75, and 21.7 × 0.75 ≈ 16.3.
- id: physics-1/forces-and-newtons-laws/uniform-circular-motion-and-turns/ladder/rung-4-the-cord-that-holds-15-n
  title: 'Rung 4: the cord that holds 15 N'
  q: A 0.25 kg puck circles on a smooth level table at the end of a 0.60 m cord. The cord breaks if its tension passes 15 N. How fast may the puck go, and how many laps a second is that?
  steps:
  - do: "15 = [[0.25v²|0.60]], so v² = [[15 × 0.60|0.25]] = 36."
    because: The tension is the only force toward the center.
  - do: v = 6.0 m/s.
    because: A speed is not negative, so take the positive root.
  - do: One lap is 2π × 0.60 ≈ 3.77 m, so there are [[6.0|3.77]] ≈ 1.59 laps each second.
    because: Distance per second over distance per lap.
  a: up to 6.0 m/s, about 1.59 laps a second
  check: '[[6.0²|0.60]] = 60 m/s², and 0.25 × 60 = 15 N.'
- id: physics-1/forces-and-newtons-laws/uniform-circular-motion-and-turns/ladder/rung-5-a-strap-that-leans
  title: 'Rung 5: a strap that leans'
  q: A drone carries a first-aid kit that hangs below it on a light strap. The kit moves in a level circle at a steady 7.0 m/s, and the strap hangs steadily at 9.0° from the vertical. What is the radius of the kit's circle? Leave out the drag of the air.
  steps:
  - do: 'Up and down: T cos 9.0° = mg.'
    because: The kit stays at one height. Here T is the tension in the strap and m the mass of the kit.
  - do: 'Toward the center: T sin 9.0° = [[mv²|r]].'
    because: The pull of the leaning strap has a level part, and nothing else pulls the kit toward the center.
  - do: 'Divide the second by the first: tan 9.0° = [[v²|rg]].'
    because: Both T and m drop out.
  - do: r ≈ [[7.0²|9.8 × 0.1584]] ≈ 31.6 m.
    because: tan 9.0° ≈ 0.1584.
  a: about 31.6 m
  check: The kit's acceleration is 9.8 × 0.1584 ≈ 1.55 m/s², and [[7.0²|31.6]] ≈ 1.55 m/s².
```

## Flash cards

```quarry-flash
- id: physics-1/forces-and-newtons-laws/uniform-circular-motion-and-turns/flash/a-runner-takes-a-bend-of
  q: A runner takes a bend of radius 20 m at 6 m/s. What is the centripetal acceleration?
  a: "1.8 m/s² toward the center, because 36 ÷ 20 = 1.8."
- id: physics-1/forces-and-newtons-laws/uniform-circular-motion-and-turns/flash/a-ball-circles-on-a-string
  q: A puck circles on a cord on a smooth, level table, and the cord breaks. Which way does the puck go?
  a: Straight on, in the direction it was moving when the cord broke.
- id: physics-1/forces-and-newtons-laws/uniform-circular-motion-and-turns/flash/at-the-same-speed-a-bend
  q: At the same speed, a bend has half the radius of another. How does the force needed compare?
  a: It is twice as large, because r stands below in [[mv²|r]].
```
