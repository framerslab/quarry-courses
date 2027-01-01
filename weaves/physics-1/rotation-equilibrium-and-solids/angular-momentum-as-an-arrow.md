---
id: "82ebf3e8-7cc4-55dd-8a3e-b7683b1ec8cd"
slug: angular-momentum-as-an-arrow
title: 'Angular momentum as an arrow: moving objects and gyroscopes'
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/rotation-equilibrium-and-solids/angular-momentum-as-an-arrow
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Angular momentum as an arrow: moving objects and gyroscopes

## In plain words

A ball flies past you in a straight line. It is not turning about anything, yet if it hit the edge of a door it would set the door turning. So it already carries angular momentum about the hinges. For a small object the amount is its momentum times the shortest distance from the axis to its line of motion. Angular momentum has a direction too. For a wheel that spins on its axle, it lies along the axle. Curl the fingers of your right hand the way the motion goes round, and your thumb shows it. A torque changes this arrow by adding a piece in the torque's direction. On a fast wheel held at one end of its axle, the added piece points sideways, so the axle swings round instead of dropping. That slow swing is called **precession**.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 0
    - 7
    - 0
    - L
  - - 7
    - 0
    - 7
    - 2
    - ΔL
  - - 0
    - 0
    - 7
    - 2
    - new L
  guides: []
  angle: []
caption: A spinning wheel's axle seen from above, held up at the origin. Gravity's torque adds ΔL sideways, so the axle turns toward the new L. The step is drawn far too large. In a very short time ΔL is tiny, and the length of L hardly changes.
```

![L from (0, 0) to (7, 0). ΔL from (7, 0) to (7, 2). new L from (0, 0) to (7, 2).](./assets/diagrams/angular-momentum-as-an-arrow-picture-1.svg)

## Why it works

Take a wheel spinning on a level axle that rests on a support at one end, a distance r from the wheel's center of mass. Gravity's torque about the support is Mgr. By the right-hand rule it lies level and at right angles to the axle, so in a short time Δt it adds ΔL = MgrΔt sideways. An arrow of length L pushed sideways by a tiny ΔL turns through very nearly the angle Δφ = [[ΔL|L]], so the axle goes round at Ω = [[Δφ|Δt]] = [[Mgr|L]]. A wheel that is not spinning has no arrow to turn. The torque then makes a new L, sideways: the wheel tips over.

## The rule

A small object of mass m and speed v, moving at right angles to the direction of an axis, has an angular momentum of size L = rmv sin θ = mvℓ about it. Here r is the distance from the axis, θ is the angle between r and the velocity, and ℓ is the lever arm of the line of motion. It counts as positive if the object passes the axis counterclockwise, and as negative if clockwise. As a vector, L = r × p. For any system, with every L and τ taken about one fixed point, a net outside torque Στ that stays steady for a time Δt changes the total by ΣτΔt = ΔL, added as arrows. A torque that varies does the same with its average. If the net outside torque about an axis is zero, the total L about that axis is the same before and after. A gyroscope is a fast-spinning wheel or top whose axle is free to swing. Held up at a distance r from its center of mass and spinning fast, it can settle into a slow, steady swing without bobbing, at very nearly Ω = [[Mgr|Iω]].

## How to do it

1. For a hit on a body that turns on a hinge or an axle, measure every angular momentum about that hinge or axle. Its own force then has no lever arm.
2. Give each small object that moves at right angles to the axis mvℓ, and each body that turns about the axis Iω, plus for counterclockwise and minus for clockwise.
3. If nothing outside twists the group about that axis, or has time to, set the total before equal to the total after. If an object sticks, add its mr² to I.
4. For a gyroscope with a level axle, find the torque Mgr about the support and its direction, then L = Iω along the axle.
5. Divide: Ω = [[Mgr|L]], in rad/s. The axle swings toward the direction of the torque.

## Worked example

```quarry-example
id: physics-1/rotation-equilibrium-and-solids/angular-momentum-as-an-arrow/example
title: A snowball hits a revolving sign
q: A flat sign, a uniform board 1.0 m wide with mass 3.0 kg, turns freely on an upright post through its middle. It is at rest. A 0.20 kg snowball flying level at 9.0 m/s hits it square on and sticks at one edge, 0.50 m from the post. How fast does the sign turn afterward, and how much kinetic energy is lost?
steps:
- do: 'The snowball about the post, before: L = mvℓ = 0.20 · 9.0 · 0.50 = 0.90 kg·m²/s.'
  because: Its line of flight passes 0.50 m from the post, and the post's own force has no lever arm about the post.
- do: 'The board: I = [[1|12]] · 3.0 · 1.0² = 0.25 kg·m².'
  because: Seen from above it is a uniform thin rod turning about its middle.
- do: 'Board and snowball: I = 0.25 + 0.20 · 0.50² = 0.30 kg·m².'
  because: The snowball has stuck 0.50 m from the axis.
- do: "0.30ω = 0.90, so ω = 3.0 rad/s."
  because: No outside torque acts about the post, so L is the same before and after.
- do: 'Before: [[1|2]] · 0.20 · 9.0² = 8.1 J. After: [[1|2]] · 0.30 · 3.0² = 1.35 J. Lost: 6.75 J.'
  because: The snowball squashes and sticks, so kinetic energy turns into heat.
a: "3.0 rad/s\n6.75 J, about 6.8 J"
check: The snowball slows from 9.0 m/s to 0.50 · 3.0 = 1.5 m/s and loses 0.20 · 7.5 · 0.50 = 0.75 kg·m²/s. The board gains 0.25 · 3.0 = 0.75 kg·m²/s.
```

## The trap

Setting mv before equal to mv after when something hits a body on a hinge or an axle. The hinge can push back during the hit, so you cannot count on the momentum of the pair. The angular momentum about the hinge is, because the hinge's force has no lever arm there and the hit is too short for other outside forces to matter.

## Other ways to see it

```quarry-ways
- label: As a straight line past a point
  text: A 2 kg object moves at 3 m/s along a line that passes 4 m from you. As it comes nearer and then goes away, its distance r changes, but the shortest distance from you to its line stays 4 m. So its angular momentum about you is 2 · 3 · 4 = 24 kg·m²/s all along the way.
- label: As a sideways push on an arrow
  text: A force at right angles to a car's velocity turns the velocity without changing the speed, and the car goes round a curve. In the same way, a torque that stays at right angles to L turns L without changing its length. On a wheel that precesses steadily, gravity's torque is level and turns along with the axle, so the axle's free end goes round a circle.
```

## Common mistakes

```quarry-counter
- wrong: An object that moves in a straight line has no angular momentum.
  why: Take an axis at right angles to the motion. If it is off the object's line, the lever arm ℓ is not 0.
  right: About such an axis L = mvℓ. It is 0 when the line of motion passes through the axis.
- wrong: A spinning wheel held at one end stays up because its spin cancels gravity.
  why: Gravity pulls as hard as ever, and the support carries the wheel's full weight. What the spin changes is the effect of gravity's torque.
  right: The torque turns the arrow L sideways, so the axle swings round instead of dropping.
```

## Tips

- Say about which axis before you write an L. The same ball can have a different L about a different point.
- Faster spin, slower swing: doubling ω halves Ω, because L is in the bottom of [[Mgr|L]].

## Reminders

```quarry-remind
- skill: Torque and moment of inertia
  text: The lever arm is the shortest distance from the axis to a line, ℓ = r sin θ. At r = 2 m and θ = 30° it is 1 m.
- skill: Linear momentum and impulse
  text: 'p = mv, and a force changes it by FΔt: 4 N for 3 s adds 12 kg·m/s in the direction of the force.'
```

## Practice ladder

```quarry-ladder
- id: physics-1/rotation-equilibrium-and-solids/angular-momentum-as-an-arrow/ladder/rung-1-a-ball-going-past
  title: 'Rung 1: a ball going past'
  q: A 0.15 kg ball moves at a steady 20 m/s along a straight line that passes 1.5 m from you. What is its angular momentum about you when it is nearest, and when it is 10 m farther along?
  steps:
  - do: 'Nearest: L = mvℓ = 0.15 · 20 · 1.5 = 4.5 kg·m²/s.'
    because: The shortest distance from you to the line is 1.5 m.
  - do: 'Farther along: ℓ is the same 1.5 m, so L is again 4.5 kg·m²/s.'
    because: The lever arm belongs to the line of motion, not to where the ball is on it.
  a: "4.5 kg·m²/s both times"
  check: "10 m along, r = √{1.5² + 10²} ≈ 10.11 m and sin θ = [[1.5|10.11]], so r sin θ is 1.5 m again."
- id: physics-1/rotation-equilibrium-and-solids/angular-momentum-as-an-arrow/ladder/rung-2-throwing-from-a-chair
  title: 'Rung 2: throwing from a chair'
  q: A person sits at rest on a swivel chair. The chair and person together have I = 3.0 kg·m². She throws a 0.60 kg ball level at 10 m/s over the floor, along a line that passes 0.50 m from the chair's axis. Which way and how fast does she turn? Leave out friction, and count the ball's way round as positive.
  steps:
  - do: Before the throw the total is 0.
    because: Nothing is moving.
  - do: The ball leaves with 0.60 · 10 · 0.50 = 3.0 kg·m²/s.
    because: L = mvℓ.
  - do: "0 = 3.0 + 3.0ω, so ω = −1.0 rad/s."
    because: Her push on the ball is inside the system, so the total stays 0.
  a: "1.0 rad/s, the opposite way round from the ball"
  check: She has 3.0 · (−1.0) = −3.0 kg·m²/s and the ball has +3.0, which add to 0.
- id: physics-1/rotation-equilibrium-and-solids/angular-momentum-as-an-arrow/ladder/rung-3-a-sign-already-turning
  title: 'Rung 3: a sign already turning'
  q: Take the sign of the worked example again, a uniform board 1.0 m wide with a mass of 3.0 kg, free to turn on a post through its middle. This time it is already turning at 2.0 rad/s. A 0.20 kg snowball flying level at 9.0 m/s hits it square on and sticks at one edge, 0.50 m from the post, pushing against the turning. How does the sign turn afterward?
  steps:
  - do: 'Count the snowball''s way round as positive. Before: 0.90 − 0.25 · 2.0 = 0.40 kg·m²/s.'
    because: The sign's own Iω has the opposite sign.
  - do: 'After: 0.30ω = 0.40, so ω ≈ 1.3 rad/s.'
    because: The total L about the post is unchanged.
  a: About 1.3 rad/s, now the way the snowball pushed it
  check: The snowball gave the sign 0.25 · (1.33 + 2.0) ≈ 0.83 kg·m²/s and kept 0.05 · 1.33 ≈ 0.07, which add to the 0.90 it brought.
- id: physics-1/rotation-equilibrium-and-solids/angular-momentum-as-an-arrow/ladder/rung-4-a-hanging-wheel
  title: 'Rung 4: a wheel on a post'
  q: A bicycle wheel has mass 2.0 kg and radius 0.30 m; treat it as a hoop. It spins at 40 rad/s on a level, light axle. One end of the axle rests on the top of a fixed post, 0.15 m from the wheel's center, and the axle swings round slowly and steadily without bobbing. How long does the axle take to swing once round (g = 9.8 m/s²)?
  steps:
  - do: I = MR² = 2.0 · 0.30² = 0.18 kg·m², so L = 0.18 · 40 = 7.2 kg·m²/s along the axle.
    because: A hoop turning about its own axis.
  - do: 'Torque about the top of the post: Mgr = 2.0 · 9.8 · 0.15 = 2.94 N·m, level and at right angles to the axle.'
    because: Gravity pulls down at the wheel's center, 0.15 m from the support.
  - do: Ω = [[2.94|7.2]] ≈ 0.408 rad/s.
    because: Ω = [[Mgr|L]].
  - do: 'Once round is 2π rad: [[2π|0.408]] ≈ 15 s.'
    because: Time is angle divided by rate.
  a: About 15 s
  check: In 15.4 s at 0.408 rad/s the axle turns through 0.408 · 15.4 ≈ 6.28 rad, one full turn. The swing is about 100 times slower than the spin, so treating L as lying along the axle is fair.
```

## Flash cards

```quarry-flash
- id: physics-1/rotation-equilibrium-and-solids/angular-momentum-as-an-arrow/flash/how-much-angular-momentum-does-a
  q: How much angular momentum does a small object have about an axis, if it moves in a straight line at right angles to the axis?
  a: mvℓ, where ℓ is the shortest distance from the axis to its line of motion.
- id: physics-1/rotation-equilibrium-and-solids/angular-momentum-as-an-arrow/flash/why-does-a-fast-wheel-held
  q: Why does a fast wheel held at one end of its axle swing round instead of dropping?
  a: Gravity's torque is at right angles to L, so it turns L sideways.
- id: physics-1/rotation-equilibrium-and-solids/angular-momentum-as-an-arrow/flash/a-gyroscope-s-spin-slows-down
  q: The spin of a fast gyroscope slows down a little. What happens to its precession?
  a: It gets faster, because Ω = [[Mgr|Iω]] has ω in the bottom.
```
