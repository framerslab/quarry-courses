---
id: "1acf2fc8-7e54-5461-8481-f13fd9b0f90e"
slug: torque-and-moment-of-inertia
title: Torque and moment of inertia
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/rotation-equilibrium-and-solids/torque-and-moment-of-inertia
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Torque and moment of inertia

## In plain words

Push a heavy door close to its hinges and it hardly moves. Push equally hard at the handle and it swings. A force turns a body better when it acts farther from the axis, and when it pushes across the door instead of toward the hinges. **Torque** τ measures that turning effect. How quickly the door answers also depends on its mass and on how far that mass lies from the hinges. Together those make its **moment of inertia** I. Torque does for turning what force does for motion along a line, and moment of inertia plays the part of mass: the net torque gives an angular acceleration, Στ = Iα.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 0
    - 6
    - 0
    - r
  - - 6
    - 0
    - 9
    - 4
    - F
  guides:
  - - 6
    - 0
    - 3.84
    - -2.88
  - - 0
    - 0
    - 3.84
    - -2.88
  angle: []
caption: The axis is at the origin and F acts at the end of r, 6 units away, at 53° to r. Extend the force's line backward. The dashed line from the axis that meets it squarely is the lever arm, 6 sin 53° ≈ 4.8 units.
```

![r from (0, 0) to (6, 0). F from (6, 0) to (9, 4). Dashed guides: (6, 0) to (3.84, −2.88); (0, 0) to (3.84, −2.88).](./assets/diagrams/torque-and-moment-of-inertia-picture-1.svg)

## Why it works

Take one small mass m on a light rod of length r. A force F across the rod speeds it up along its circle: F = ma_{t} = mrα. Multiply both sides by r to get rF = mr²α. The left side is the torque, and mr² is what resists it. One r is the force's leverage. The other is there because a mass farther out must gain more speed for the same α. A rigid body is many such masses with one shared α. The forces between them come in opposite pairs along one line, so their torques cancel, and adding up leaves Στ = (Σmr²)α.

## The rule

A force F in the plane in which the body turns, acting at distance r from the axis and at angle θ to the line from the axis, has a torque of size τ = rF sin θ, in newton-meters (N·m). It counts as positive if it tends to turn the body counterclockwise, and as negative if clockwise. The same size is Fℓ, where the **lever arm** ℓ = r sin θ is the perpendicular distance from the axis to the force's line. The moment of inertia is I = Σmr², in kg·m², with r measured from the axis. For a rigid body turning about a fixed axis, the net torque from outside gives Στ = Iα, with counterclockwise positive.

## How to do it

1. Choose the axis and mark counterclockwise as positive.
2. For each force, find the distance r from the axis to the point where it acts, and the angle θ between that line and the force.
3. Work out rF sin θ for each force. Give it a plus sign if it tends to turn the body counterclockwise and a minus sign if clockwise. Add them.
4. Find I about the same axis: add mr² for each small mass.
5. Solve Στ = Iα for the unknown.
6. If a cord drives a freely turning pulley that has a moment of inertia, without slipping on it, give each side its own tension. With T_{1} on the side whose pull turns the pulley the positive way, (T_{1} − T_{2})R = Iα for the pulley and a = Rα for the cord.

## Worked example

```quarry-example
id: physics-1/rotation-equilibrium-and-solids/torque-and-moment-of-inertia/example
title: Pushing a weighted bar round
q: A light bar 1.2 m long turns freely about its middle on an upright axle. A small 3.0 kg weight is fixed at each end, and the bar's own mass is small enough to leave out. You push on one end with 10 N, level and at right angles to the bar. Find the bar's angular acceleration.
steps:
- do: 'Torque: τ = rF sin θ = 0.60 · 10 · sin 90° = 6.0 N·m.'
  because: The end is 0.60 m from the axle, and the push is square to the bar.
- do: 'Moment of inertia: I = 3.0 · 0.60² + 3.0 · 0.60² = 2.16 kg·m².'
  because: Both weights turn, so both count, each at 0.60 m from the axle.
- do: α = [[τ|I]] = [[6.0|2.16]] ≈ 2.8 rad/s².
  because: Στ = Iα, and yours is the only torque about the axle.
a: About 2.8 rad/s²
check: Each weight gains speed at rα = 0.60 · 2.78 ≈ 1.67 m/s², which takes a force of 3.0 · 1.67 ≈ 5.0 N along its circle. Two such forces at 0.60 m make 2 · 5.0 · 0.60 = 6.0 N·m, the torque you supply.
```

## The trap

Multiplying the full force by the full distance when the force slants. Only the part across the arm turns the body. At 30° to a wrench's handle, a 100 N pull turns the bolt no better than a 50 N pull square to it, because sin 30° = [[1|2]].

## Other ways to see it

```quarry-ways
- label: As a lever arm
  text: Extend the force's arrow both ways into a long line, then measure from the axis to that line by the shortest route. That distance is the lever arm ℓ, and the torque is Fℓ. A force aimed straight at the axis has a lever arm of 0, so it turns nothing, however strong it is.
- label: As mass that counts its place
  text: 'A 1 kg weight resists a straight push the same way anywhere. For turning, its place counts, and counts squared: at 1 m from the axis mr² is 1 kg·m², at 2 m it is 4 kg·m², and at 3 m it is 9 kg·m².'
  visual:
    kind: vega_lite
    params:
      spec:
        title: mr² for a 1 kg weight
        data:
          values:
          - r: "1 m"
            I: 1
          - r: "2 m"
            I: 4
          - r: "3 m"
            I: 9
        mark: bar
        encoding:
          x:
            field: r
            type: nominal
            title: Distance from the axis
          "y":
            field: I
            type: quantitative
            title: mr² (kg·m²)
    caption: The same 1 kg at 1 m, 2 m and 3 m from the axis gives 1, 4 and 9 kg·m².
- label: As an arrow along the axis
  text: Torque has a direction, and the full statement is τ = r × F, read r cross F. Curl the fingers of your right hand the way the force tends to turn the body. Your thumb then points along τ. On a flat page a counterclockwise torque points out toward you and a clockwise one points into the page, so while the axis stays fixed a plus or a minus sign says it all.
```

## Common mistakes

```quarry-counter
- wrong: A strong pull straight out along a wrench's handle turns the bolt.
  why: The line of the pull passes through the bolt, so its lever arm is 0 and sin 0° = 0.
  right: The torque is 0. Pull across the handle.
- wrong: One cord has one tension, so the two sides of any pulley pull equally.
  why: Equal tensions give the pulley a net torque of 0, so a pulley with a moment of inertia could not speed up.
  right: A light cord has equal tensions on both sides when the pulley's own mass and friction are small enough to leave out, or when the pulley is not speeding up or slowing down on a frictionless axle.
```

## Tips

- The units N·m of torque look like the joules of work. Write N·m for a torque. It does work only while the body turns, and then the work of a steady torque is the torque times the angle in radians.
- To check a sign, picture the body pinned at the axis with only that one force acting, and see which way it goes round.
- Mass on the axis itself has r = 0 and adds nothing to I.

## Reminders

```quarry-remind
- skill: Newton's laws and free-body diagrams
  text: 'Net force equals mass times acceleration: 10 N on 5 kg gives 2 m/s². Στ = Iα is the same law for turning.'
- skill: Rotational kinematics and rolling
  text: A point at distance r from the axis has a_{t} = rα. A cord that does not slip on a pulley of radius R has a = Rα.
```

## Practice ladder

```quarry-ladder
- id: physics-1/rotation-equilibrium-and-solids/torque-and-moment-of-inertia/ladder/rung-1-a-slanted-pull
  title: 'Rung 1: a slanted pull'
  q: The tiller of a sailboat reaches 0.80 m from the rudder's axis. You pull its end with 45 N, first at right angles to the tiller and then at 40° to it. Find each torque.
  steps:
  - do: 'At right angles: τ = 0.80 · 45 · sin 90° = 36 N·m.'
    because: sin 90° = 1, so the whole pull turns the tiller.
  - do: 'At 40°: τ = 0.80 · 45 · sin 40° ≈ 36 · 0.643 ≈ 23 N·m.'
    because: Only the part of the pull across the tiller turns it.
  a: "36 N·m\nAbout 23 N·m"
  check: The lever arm at 40° is 0.80 · sin 40° ≈ 0.514 m, and 45 · 0.514 ≈ 23 N·m.
- id: physics-1/rotation-equilibrium-and-solids/torque-and-moment-of-inertia/ladder/rung-2-two-hands-on-a-wheel
  title: 'Rung 2: two hands on a wheel'
  q: A steering wheel has radius 0.18 m. The left hand pulls straight down on the left edge with 12 N, and the right hand pulls straight down on the right edge with 7.0 N. Find the net torque and the way the wheel tends to turn.
  steps:
  - do: 'Left hand: +0.18 · 12 = +2.16 N·m.'
    because: Pulling the left edge down turns the wheel counterclockwise.
  - do: 'Right hand: −0.18 · 7.0 = −1.26 N·m.'
    because: Pulling the right edge down turns it clockwise.
  - do: 'Net: 2.16 − 1.26 = +0.90 N·m.'
    because: Torques about one axis add with their signs.
  a: "0.90 N·m, counterclockwise"
  check: Both hands have the same lever arm, so the net is 0.18 · (12 − 7.0) = 0.18 · 5.0 = 0.90 N·m.
- id: physics-1/rotation-equilibrium-and-solids/torque-and-moment-of-inertia/ladder/rung-3-moving-the-weights-in
  title: 'Rung 3: moving the weights in'
  q: On the light bar of the worked example, which turns about its middle, both 3.0 kg weights are moved in to 0.30 m from the axle. You push on the end as before, 0.60 m from the axle, with 10 N, level and at right angles to the bar. What is the angular acceleration now?
  steps:
  - do: The torque is 0.60 · 10 = 6.0 N·m, as before.
    because: Your push has not changed, nor has the place where it acts.
  - do: I = 2 · 3.0 · 0.30² = 0.54 kg·m².
    because: Each weight is now 0.30 m from the axle.
  - do: α = [[6.0|0.54]] ≈ 11 rad/s².
    because: Στ = Iα.
  a: About 11 rad/s²
  check: Half the distance makes each mr² one quarter as large, so α should be 4 times 2.78, which is 11.1.
- id: physics-1/rotation-equilibrium-and-solids/torque-and-moment-of-inertia/ladder/rung-4-a-pulley-that-has-mass
  title: 'Rung 4: a pulley that has mass'
  q: A light cord runs over a pulley of radius 0.10 m and moment of inertia 0.020 kg·m², on a frictionless axle. A 3.0 kg pail of sand hangs from one side and a 2.0 kg pail from the other. The cord does not slip. Find the pails' acceleration and the tension on each side (g = 9.8 m/s²).
  steps:
  - do: 'Heavy pail, down positive: 3.0g − T_{1} = 3.0a. Light pail, up positive: T_{2} − 2.0g = 2.0a.'
    because: Each pail obeys Newton's second law, and one cord gives both the same size of a.
  - do: 'Pulley: (T_{1} − T_{2}) · 0.10 = 0.020 · [[a|0.10]], so T_{1} − T_{2} = 2.0a.'
    because: Στ = Iα, with α = [[a|R]] because the cord does not slip.
  - do: 'Add the three equations: 3.0g − 2.0g = (3.0 + 2.0 + 2.0)a, so a = [[9.8|7.0]] = 1.4 m/s².'
    because: The tensions cancel, and the pulley counts like 2.0 kg more to speed up.
  - do: T_{1} = 3.0 · (9.8 − 1.4) = 25.2 N and T_{2} = 2.0 · (9.8 + 1.4) = 22.4 N.
    because: Put a back into the pails' own equations.
  a: |-
    a = 1.4 m/s²
    25.2 N on the heavy side
    22.4 N on the light side
  check: 'Torque on the pulley: (25.2 − 22.4) · 0.10 = 0.28 N·m. And Iα = 0.020 · [[1.4|0.10]] = 0.28 N·m.'
```

## Flash cards

```quarry-flash
- id: physics-1/rotation-equilibrium-and-solids/torque-and-moment-of-inertia/flash/what-is-the-lever-arm-of
  q: What is the lever arm of a force?
  a: The perpendicular distance from the axis to the line along which the force acts, ℓ = r sin θ.
- id: physics-1/rotation-equilibrium-and-solids/torque-and-moment-of-inertia/flash/what-is-newton-s-second-law
  q: What is Newton's second law for a rigid body that turns about a fixed axis?
  a: 'Στ = Iα: the net torque equals the moment of inertia times the angular acceleration.'
- id: physics-1/rotation-equilibrium-and-solids/torque-and-moment-of-inertia/flash/a-weight-on-a-light-rod
  q: A weight on a light rod is moved to three times its distance from the axis. What happens to its moment of inertia?
  a: It becomes 9 times as large, because I = mr².
```
