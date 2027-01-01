---
id: "99a0cbe3-f334-5aef-b450-6a73924cb77b"
slug: practice
title: 'Rotation, equilibrium, and solids: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/rotation-equilibrium-and-solids
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Rotation, equilibrium, and solids: practice

## Worked examples

```quarry-examples
- id: physics-1/rotation-equilibrium-and-solids/example/a-log-rolls-down-a-ramp
  title: A log rolls down a ramp
  q: A uniform round log of mass 12 kg starts from rest and rolls without slipping down a ramp 3.0 m long that slopes at 20°. Find its acceleration, its speed at the bottom, and the smallest coefficient of static friction that keeps it from slipping (g = 9.8 m/s²).
  steps:
  - do: 'Down the ramp: Mg sin 20° − f = Ma.'
    because: Part of the log's weight pulls it down the slope, and static friction f holds back the point that touches the ramp.
  - do: 'About the log''s own axis: fR = [[1|2]]MR² · [[a|R]], so f = [[1|2]]Ma.'
    because: Friction is the only force with a lever arm about that axis, and α = [[a|R]]. Στ = Iα holds about an axis through the center of mass even while the body moves along.
  - do: 'Put f in: g sin 20° = [[3|2]]a, so a ≈ [[2|3]] · 9.8 · 0.342 ≈ 2.23 m/s².'
    because: M cancels, and so does R.
  - do: v = √{2ad} ≈ √{2 · 2.234 · 3.0} ≈ 3.66 m/s.
    because: The acceleration is constant and the log starts from rest.
  - do: f ≈ [[1|2]] · 12 · 2.234 ≈ 13.4 N, and the ramp pushes square to itself with N = 12 · 9.8 · cos 20° ≈ 110.5 N. So μ_{s} must be at least [[13.40|110.5]] ≈ 0.1213.
    because: Static friction can be at most μ_{s}N.
  a: |-
    a ≈ 2.2 m/s²
    v ≈ 3.7 m/s
    μ_{s} of at least about 0.1213, so 0.13 is enough
  check: 'By energy: the drop is h = 3.0 · sin 20° ≈ 1.026 m, and with c = [[1|2]], v = √{[[2 · 9.8 · 1.026|1.5]]} ≈ 3.66 m/s.'
- id: physics-1/rotation-equilibrium-and-solids/example/a-ladder-on-a-smooth-wall
  title: A ladder on a smooth wall
  q: A uniform ladder 4.0 m long weighs 180 N. It leans on a wall so smooth that the wall can push only straight out, and it makes 75° with the level ground. A person who weighs 720 N stands 3.0 m up along it. How hard does the wall push, and how much friction must the ground supply?
  steps:
  - do: Take torques about the ladder's foot.
    because: The ground's push and its friction both act there, so neither has a lever arm.
  - do: 'Wall: a push N_{w} at a height of 4.0 sin 75°. Weights: 180 N at 2.0 cos 75° out from the foot, and 720 N at 3.0 cos 75° out.'
    because: The lever arm of a level push is a height, and the lever arm of a weight is a level distance.
  - do: N_{w} · 4.0 sin 75° = (180 · 2.0 + 720 · 3.0) cos 75° = 2,520 cos 75°.
    because: The wall's push turns the ladder one way about the foot and the weights turn it the other way.
  - do: N_{w} = [[630|tan 75°]] ≈ [[630|3.73]] ≈ 169 N.
    because: Divide by 4.0 sin 75°, and sine over cosine is the tangent.
  - do: 'Friction at the foot: 169 N, toward the wall. The ground''s push up: 180 + 720 = 900 N.'
    because: ΣF_{x} = 0 and ΣF_{y} = 0. The wall and the friction are the only level forces.
  a: |-
    The wall pushes with about 169 N
    The ground needs about 169 N of friction, toward the wall
  check: 'About the top: the ground''s 900 N at 4.0 cos 75° ≈ 1.035 m gives about 932 N·m one way. The friction gives 168.8 · 3.864 ≈ 652, and the weights give 180 · 0.518 + 720 · 0.259 ≈ 280. Together that is 932 N·m the other way.'
- id: physics-1/rotation-equilibrium-and-solids/example/a-bucket-unwinds-a-drum
  title: A bucket unwinds a drum
  q: A 4.0 kg bucket hangs from a light cord wound round a solid drum, a uniform cylinder of mass 6.0 kg and radius 0.12 m on a frictionless axle. The bucket is let go from rest, and the cord does not slip. Find its acceleration, the tension in the cord, and the bucket's speed after it has dropped 2.0 m (g = 9.8 m/s²).
  steps:
  - do: 'Bucket, down positive: 39.2 − T = 4.0a.'
    because: Its weight is 4.0 · 9.8 = 39.2 N, and the cord pulls up.
  - do: 'Drum: T · 0.12 = [[1|2]] · 6.0 · 0.12² · [[a|0.12]], so T = 3.0a.'
    because: The cord pulls at the rim with lever arm R, I = [[1|2]]MR², and α = [[a|R]]. Both factors of 0.12 cancel.
  - do: 'Add the two: 39.2 = 7.0a, so a = 5.6 m/s² and T = 3.0 · 5.6 = 16.8 N.'
    because: T cancels. The drum counts like half of its mass, 3.0 kg.
  - do: v = √{2 · 5.6 · 2.0} = √{22.4} ≈ 4.7 m/s.
    because: Constant acceleration from rest over 2.0 m.
  a: |-
    a = 5.6 m/s²
    T = 16.8 N
    v ≈ 4.7 m/s
  check: The bucket loses 39.2 · 2.0 = 78.4 J of potential energy. It holds [[1|2]] · 4.0 · 22.4 = 44.8 J, and the drum holds [[1|4]] · 6.0 · 22.4 = 33.6 J. They add up to 78.4 J.
- id: physics-1/rotation-equilibrium-and-solids/example/a-bar-hung-from-two-metals
  title: A bar hung from two metals
  q: A light bar 2.7 m long hangs level from two upright wires, one at each end, that are fixed to one level ceiling and stay elastic. Both wires are 2.0 m long with a cross-section of 2.0 × 10^{−6} m². The left one is steel (Y = 2.0 × 10^{11} Pa) and the right one is aluminum (Y = 7.0 × 10^{10} Pa). Where must a 540 N load hang for the bar to stay level, and how far does each wire stretch?
  steps:
  - do: Equal stretches need [[T_{1}|T_{2}]] = [[2.0 × 10^{11}|7.0 × 10^{10}]] = [[20|7]], with T_{1} in the steel wire.
    because: The bar stays level only if both wires stretch by the same ΔL = [[TL_{0}|AY]], and L_{0} and A are the same for both.
  - do: T_{1} + T_{2} = 540, so T_{1} = [[20|27]] · 540 = 400 N and T_{2} = [[7|27]] · 540 = 140 N.
    because: The two pulls up must equal the load.
  - do: 'About the steel wire''s end: 540x = 140 · 2.7, so x = [[378|540]] = 0.70 m.'
    because: The steel wire's own pull has no lever arm there.
  - do: ΔL = [[400 · 2.0|2.0 × 10^{−6} · 2.0 × 10^{11}]] = [[800|4.0 × 10^{5}]] = 2.0 × 10^{−3} m.
    because: Use the steel wire's own pull and modulus.
  a: "0.70 m from the steel wire\nEach wire stretches 2.0 mm"
  check: 'The aluminum wire: [[140 · 2.0|2.0 × 10^{−6} · 7.0 × 10^{10}]] = [[280|1.4 × 10^{5}]] = 2.0 × 10^{−3} m, the same stretch.'
```

## Traps

```quarry-traps
- Leaving a rate in rpm or an angle in degrees when the formula needs radians.
- Using v = Rω for a wheel that skids or a cord that slips over its pulley.
- Working out the torques about one axis and the moment of inertia about another. Both belong to the same axis.
- Giving a pulley that has mass the same tension on both sides while it speeds up.
- Conserving kinetic energy because angular momentum is conserved. When a body changes shape, or two bodies join, with no torque from outside, L keeps its value and the kinetic energy usually does not.
- Forgetting a beam's own weight, or the sideways part of a hinge's force.
- Putting an area in mm² or cm² into [[F|A]] and calling the result pascals. 1 N/mm² is 10^{6} Pa, and 1 N/cm² is 10^{4} Pa.
```

## Quick checks

```quarry-quick
- id: physics-1/rotation-equilibrium-and-solids/quick/a-wheel-of-radius-0-30
  q: A wheel of radius 0.30 m rolls 12 m without slipping. Through what angle does it turn?
  a: "40 rad, because Δθ = [[d|R]] = [[12|0.30]]."
- id: physics-1/rotation-equilibrium-and-solids/quick/a-30-n-pull-acts-0-40
  q: A 30 N pull acts 0.40 m from an axis, at 30° to the line from the axis. What is its torque?
  a: "6.0 N·m, because 0.40 · 30 · sin 30° = 12 · [[1|2]]."
- id: physics-1/rotation-equilibrium-and-solids/quick/a-uniform-rod-has-mass-3-0
  q: A uniform rod has mass 3.0 kg and length 1.0 m, so I_{cm} = 0.25 kg·m². What is I about a parallel axis 0.50 m from its middle?
  a: "1.0 kg·m², because 0.25 + 3.0 · 0.50² = 1.0. If the axis crosses the rod at its end, [[1|3]]ML² gives the same."
- id: physics-1/rotation-equilibrium-and-solids/quick/a-solid-ball-and-a-thin
  q: A uniform solid ball and a thin hollow ball start from rest together and roll without slipping down the same ramp. Which one arrives first?
  a: The solid ball. Its I is [[2|5]]MR² against [[2|3]]MR², so less of its energy goes into turning.
- id: physics-1/rotation-equilibrium-and-solids/quick/a-freely-spinning-body-pulls-in
  q: A freely spinning body pulls its mass in until its moment of inertia is one third of what it was. What happens to ω and to the kinetic energy?
  a: Both become 3 times as large. Iω is fixed, so ω triples, and K = [[L²|2I]] triples too.
- id: physics-1/rotation-equilibrium-and-solids/quick/a-2-0-kg-object-slides
  q: A 2.0 kg object slides at 3.0 m/s straight at a post. What is its angular momentum about the post?
  a: "0, because its line of motion passes through the post and the lever arm is 0."
- id: physics-1/rotation-equilibrium-and-solids/quick/a-uniform-shelf-weighs-60-n
  q: A uniform shelf weighs 60 N and rests on a bracket at each end. A 40 N plant stands one quarter of the way along from the left. How much does each bracket carry?
  a: Left 60 N, right 40 N. Each takes 30 N of the shelf, and the plant's 40 N splits 30 and 10, with more on the nearer side.
- id: physics-1/rotation-equilibrium-and-solids/quick/two-steel-wires-carry-the-same
  q: Two steel wires carry the same load. One is twice as long as the other and has twice the cross-section. Which stretches more?
  a: Neither. In ΔL = [[FL_{0}|AY]], the top and the bottom both double.
```
