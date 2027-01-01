---
id: "29f12f5f-02b5-5df7-8916-fe7ebef30e0f"
slug: rotational-kinematics-and-rolling
title: Rotational kinematics and rolling
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/rotation-equilibrium-and-solids/rotational-kinematics-and-rolling
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Rotational kinematics and rolling

## In plain words

Watch a ceiling fan speed up. A screw near the center and the tip of a blade turn through the same angle in the same time, but the tip covers far more distance. So one angle describes the whole fan, and a point's distance from the center tells you how far and how fast that point goes. The angle turned is Δθ, in radians. The **angular velocity** ω is how fast the angle changes, in radians per second (rad/s). The **angular acceleration** α is how fast ω changes, in rad/s². A wheel that rolls without skidding adds one more link: each full turn carries it forward by exactly one circumference, so its axle moves at speed v = Rω, where R is its radius.

## Picture

```quarry-visual
kind: circle
params:
  deg: 60
  show:
  - radius
  - arc
  labels:
    r: r
    s: s = rθ
    theta: θ
caption: While the body turns through θ, a point at distance r from the axis moves along the arc s = rθ, with θ in radians.
```

![A circle with a central angle of 60°, its radius r and its arc s = rθ.](./assets/diagrams/rotational-kinematics-and-rolling-picture-1.svg)

## Why it works

A radian measure is an arc divided by its radius, so s = rθ needs no conversion factor. In a rigid body, one that keeps its shape, a point's r never changes, so dividing the change in s by the time gives v = rω, and doing the same with v gives the acceleration along the rim, a_{t} = rα. The constant-acceleration equations carry over because θ, ω and α are tied to each other exactly as x, v and a are. In rolling without slipping, the rim lays its arc along the road, so the axle's distance equals that arc, d = RΔθ, and its speed is Rω.

## The rule

For constant α: ω = ω_{0} + αt, Δθ = ω_{0}t + [[1|2]]αt², ω² = ω_{0}² + 2αΔθ and Δθ = [[1|2]](ω_{0} + ω)t. Counterclockwise is positive. With angles in radians, and all as sizes without a sign, a point at distance r from an axis that stays in place has the arc s = rθ, the speed v = rω, tangential acceleration a_{t} = rα along the rim, and centripetal acceleration a_{c} = rω² = [[v²|r]] toward the axis. On a wheel that also moves along, these are what someone measures who rides with the axle without turning. For a wheel of radius R that is **rolling without slipping**, count its turning as positive the way it rolls. Then its axle has the speed v = Rω and the acceleration a = Rα.

## How to do it

1. Change every angle to radians and every rate to rad/s: one turn is 2π rad, so multiply turns per minute (rpm) by [[2π|60]].
2. List Δθ, ω_{0}, ω, α and t. Mark the one you want and the one the problem never mentions.
3. Use the equation that leaves out the one never mentioned.
4. To go from the whole body to one point, multiply by its distance from the axis: s = rθ, v = rω, a_{t} = rα.
5. For the full acceleration of a rim point on a body that turns about a fixed axis, join the two parts, which are at right angles: a = √{a_{t}² + a_{c}²}.
6. For a wheel that rolls straight ahead without slipping, use d = RΔθ, v = Rω and a = Rα for its axle, with the way it rolls as positive.

## Worked example

```quarry-example
id: physics-1/rotation-equilibrium-and-solids/rotational-kinematics-and-rolling/example
title: A wheelbarrow gets going
q: The wheel of a wheelbarrow has radius 0.20 m. You start from rest and speed up evenly to 1.5 m/s over a distance of 3.0 m, and the wheel does not slip. Count the way it rolls as positive. How many turns does the wheel make, what is its final angular velocity, and what is its angular acceleration?
steps:
- do: 'Angle turned: Δθ = [[d|R]] = [[3.0|0.20]] = 15 rad, which is [[15|2π]] ≈ 2.4 turns.'
  because: Without slipping, the rim lays down an arc as long as the distance moved.
- do: 'Final angular velocity: ω = [[v|R]] = [[1.5|0.20]] = 7.5 rad/s.'
  because: The axle moves with the wheelbarrow, at v = Rω.
- do: 'The time is never mentioned, so use ω² = ω_{0}² + 2αΔθ with ω_{0} = 0: 56.25 = 2α · 15.'
  because: This is the equation without t, and the wheel starts from rest.
- do: α = [[56.25|30]] = 1.875 rad/s², about 1.9 rad/s².
  because: Divide both sides by 30 rad.
a: |-
  About 2.4 turns
  ω = 7.5 rad/s
  α ≈ 1.9 rad/s²
check: Along the ground, a = [[v²|2d]] = [[2.25|6.0]] = 0.375 m/s², and [[a|R]] = [[0.375|0.20]] = 1.875 rad/s², the same α.
```

## The trap

Putting degrees or turns into s = rθ, v = rω or a_{c} = rω². These links come from the meaning of the radian, so a wheel at 1 turn per second goes in as 2π rad/s, never as 1 or as 360.

## Other ways to see it

```quarry-ways
- label: As a change of letters
  text: Take the equations for motion along a line with constant acceleration. Write θ for position, ω for velocity and α for acceleration, and each one stays true. From rest at α = 2 rad/s² for 3 s, a wheel reaches 6 rad/s and turns through [[1|2]] · 2 · 3² = 9 rad, as a cart at 2 m/s² would reach 6 m/s and cover 9 m.
- label: As two motions added
  text: Every point of a wheel that rolls without slipping shares the axle's forward speed v. The turning adds Rω, which equals v, forward at the top and backward at the bottom. So the top moves at 2v, the axle at v, and the point touching the road is at rest for that instant.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 4
        - 6
        - 4
        - "2v"
      - - 0
        - 2
        - 3
        - 2
        - v
      guides:
      - - 0
        - 0
        - 0
        - 4
      angle: []
    caption: The dashed line is the wheel's upright diameter, with the road at the bottom. The top moves at 2v, the axle at v, and the bottom point has no arrow because its speed is 0.
- label: With numbers
  text: A fan turns at 10 rad/s. A point 0.1 m from the center moves at 0.1 · 10 = 1 m/s, and the blade's tip, 0.6 m out, moves at 6 m/s. Six times the distance gives six times the speed, at one shared ω.
```

## Common mistakes

```quarry-counter
- wrong: A wheel that turns at a steady rate has no acceleration at its rim, because α = 0.
  why: α = 0 means that a_{t} = rα is 0. The rim point's direction keeps changing, and that is an acceleration too.
  right: Even when α = 0, every rim point accelerates inward with a_{c} = rω².
- wrong: A point twice as far from the axis has twice the angular velocity.
  why: Every point of a rigid body turns through the same angle in the same time.
  right: It has the same ω and twice the speed, since v = rω.
- wrong: v = Rω gives the axle's speed even when a car's wheels spin on ice.
  why: A spinning wheel slides, so the arc its rim turns through is longer than the distance the car moves.
  right: Use v = Rω for the axle only when the wheel rolls without slipping.
```

## Tips

- One turn per second is about 6.28 rad/s, and 60 rpm is the same rate.
- Check a rolling problem in turns: the distance moved divided by 2πR is the number of turns.

## Reminders

```quarry-remind
- skill: Motion graphs and 1D kinematics
  text: 'With constant acceleration, v = v_{0} + at and Δx = v_{0}t + [[1|2]]at². From rest at 2 m/s² for 3 s: v = 6 m/s and Δx = 9 m.'
- skill: Uniform circular motion and turns
  text: 'A point moving at speed v on a circle of radius r accelerates toward the center at [[v²|r]]: at 3 m/s on a circle of radius 1.5 m, that is 6 m/s².'
```

## Practice ladder

```quarry-ladder
- id: physics-1/rotation-equilibrium-and-solids/rotational-kinematics-and-rolling/ladder/rung-1-from-rpm-to-rim-speed
  title: 'Rung 1: from rpm to rim speed'
  q: The basket of a salad spinner has radius 0.12 m and turns at a steady 300 rpm. Count its turning as positive. Find its angular velocity in rad/s and the speed of a leaf held against the rim.
  steps:
  - do: ω = 300 · [[2π|60]] = 10π ≈ 31.4 rad/s.
    because: Each turn is 2π rad and each minute is 60 s.
  - do: v = rω ≈ 0.12 · 31.4 ≈ 3.8 m/s.
    because: The leaf is 0.12 m from the axis.
  a: |-
    ω ≈ 31.4 rad/s
    v ≈ 3.8 m/s
  check: "300 rpm is 5 turns a second, and 5 circumferences are 5 · 2π · 0.12 ≈ 3.8 m each second."
- id: physics-1/rotation-equilibrium-and-solids/rotational-kinematics-and-rolling/ladder/rung-2-speeding-up
  title: 'Rung 2: speeding up'
  q: A sanding disk is turning at 20 rad/s when it starts to speed up at 15 rad/s². What is its angular velocity 4.0 s later, and through what angle does it turn in that time?
  steps:
  - do: ω = ω_{0} + αt = 20 + 15 · 4.0 = 80 rad/s.
    because: ω gains 15 rad/s in each second.
  - do: Δθ = ω_{0}t + [[1|2]]αt² = 20 · 4.0 + [[1|2]] · 15 · 16 = 80 + 120 = 200 rad.
    because: The first term is the angle at the starting rate, and the second is the extra from speeding up.
  a: "80 rad/s\n200 rad"
  check: The average rate is [[1|2]](20 + 80) = 50 rad/s, and 50 · 4.0 = 200 rad.
- id: physics-1/rotation-equilibrium-and-solids/rotational-kinematics-and-rolling/ladder/rung-3-coasting-to-a-stop
  title: 'Rung 3: coasting to a stop'
  q: A fan turning at 18 rad/s is switched off. It slows evenly and stops after 12 turns. Find its angular acceleration and the time it takes to stop.
  steps:
  - do: Δθ = 12 · 2π ≈ 75.4 rad.
    because: The equations need radians, not turns.
  - do: "0 = 18² + 2α · 75.4, so α = −[[324|150.8]] ≈ −2.15 rad/s²."
    because: The time is unknown, so use the equation without t. The final ω is 0.
  - do: "75.4 = [[1|2]](18 + 0)t, so t = [[75.4|9]] ≈ 8.4 s."
    because: Slowing evenly, the fan averages 9 rad/s.
  a: |-
    α ≈ −2.15 rad/s², where the minus sign means it is slowing
    t ≈ 8.4 s
  check: "18 + (−2.15) · 8.4 ≈ −0.06, which is 0 within the rounding."
- id: physics-1/rotation-equilibrium-and-solids/rotational-kinematics-and-rolling/ladder/rung-4-both-accelerations-at-once
  title: 'Rung 4: both accelerations at once'
  q: A carousel starts from rest with α = 0.050 rad/s². A wooden horse is 4.0 m from the axis. What is the size of the horse's acceleration 10 s after the start?
  steps:
  - do: ω = 0.050 · 10 = 0.50 rad/s.
    because: Constant α from rest.
  - do: 'Along the circle: a_{t} = rα = 4.0 · 0.050 = 0.20 m/s².'
    because: The horse's speed is growing.
  - do: 'Toward the axis: a_{c} = rω² = 4.0 · 0.50² = 1.0 m/s².'
    because: The horse's direction is changing.
  - do: a = √{0.20² + 1.0²} = √{1.04} ≈ 1.02 m/s².
    because: The two parts are at right angles, so they join by the Pythagorean theorem.
  a: About 1.02 m/s²
  check: The horse's speed is 4.0 · 0.50 = 2.0 m/s, and [[v²|r]] = [[4.0|4.0]] = 1.0 m/s², the same a_{c}. And 1.02² ≈ 1.04 = 0.20² + 1.0².
```

## Flash cards

```quarry-flash
- id: physics-1/rotation-equilibrium-and-solids/rotational-kinematics-and-rolling/flash/what-do-all-points-of-a
  q: 'What do all points of a turning rigid body share: speed, or angular velocity?'
  a: Angular velocity. The speed v = rω grows with the distance from the axis.
- id: physics-1/rotation-equilibrium-and-solids/rotational-kinematics-and-rolling/flash/how-fast-does-the-top-of
  q: How fast does the top of a wheel move over the road when its axle moves at v and it rolls without slipping?
  a: "2v: the axle's v, plus Rω = v from the turning."
- id: physics-1/rotation-equilibrium-and-solids/rotational-kinematics-and-rolling/flash/which-part-of-a-rim-point
  q: On a body that turns about a fixed axis, which part of a rim point's acceleration changes its speed, and which its direction?
  a: a_{t} = rα, along the rim, changes the speed. a_{c} = rω², toward the axis, changes the direction.
```
