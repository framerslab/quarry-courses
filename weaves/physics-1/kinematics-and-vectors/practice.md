---
id: "01081e65-528f-5f8c-944b-e38bb41cfd0f"
slug: practice
title: 'Kinematics and vectors: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/kinematics-and-vectors
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Kinematics and vectors: practice

## Worked examples

```quarry-examples
- id: physics-1/kinematics-and-vectors/example/a-relay-exchange
  title: A relay exchange
  q: In a relay race the incoming runner keeps a steady 8.0 m/s. The outgoing runner starts from rest and speeds up at 3.2 m/s². How far behind must the incoming runner be at that start, so that she draws level at the moment both have the same speed?
  steps:
  - do: 'Equal speeds: 3.2t = 8.0, so t = 2.5 s.'
    because: The outgoing runner's velocity is v = v_{0} + at with v_{0} = 0.
  - do: The outgoing runner covers [[1|2]] × 3.2 × 2.5² = 10 m.
    because: Constant acceleration from rest.
  - do: The incoming runner covers 8.0 × 2.5 = 20 m.
    because: Constant velocity.
  - do: 'The gap at the start: 20 − 10 = 10 m.'
    because: She must make up the gap besides the 10 m that the other runner covers.
  a: "10 m behind; they are level after 2.5 s"
  check: Measured from the outgoing runner, the incoming one comes closer at 8.0 m/s at first and at 0 after 2.5 s, falling steadily. The average is 4.0 m/s, and 4.0 × 2.5 = 10 m.
- id: physics-1/kinematics-and-vectors/example/from-seeing-to-stopping
  title: From seeing to stopping
  q: A car moves at 45 mi/h, where 1 mi is 1,609.344 m. The driver sees a branch on the road, needs 0.80 s before the brakes act, and then slows at a constant 6.5 m/s². How far does the car move from the sighting to the stop?
  steps:
  - do: "45 × [[1,609.344 m|3,600 s]] ≈ 20.12 m/s."
    because: The accelerations are in meters and seconds, so the speed must be too.
  - do: 'Before the brakes act: 20.12 × 0.80 ≈ 16.1 m.'
    because: The velocity is constant in this stage.
  - do: 'Braking: 0 = 20.12² − 2 × 6.5 × Δx, so Δx ≈ [[404.8|13]] ≈ 31.1 m.'
    because: The time of the braking is neither known nor wanted.
  - do: 'Together: 16.1 + 31.1 = 47.2 m.'
    because: The stages follow one another.
  a: about 47.2 m
  check: The braking lasts [[20.12|6.5]] ≈ 3.095 s at an average of 10.06 m/s, and 10.06 × 3.095 ≈ 31.1 m. With the 16.1 m before the brakes act, that makes 47.2 m.
- id: physics-1/kinematics-and-vectors/example/a-turn-at-constant-speed
  title: A turn at constant speed
  q: An electric scooter moves east at 6.0 m/s. It turns without changing its speed, and 4.0 s later it moves north at 6.0 m/s. What was its average acceleration?
  steps:
  - do: 'Start: (6.0, 0) m/s. End: (0, 6.0) m/s.'
    because: East is +x and north is +y.
  - do: 'Change: (0 − 6.0, 6.0 − 0) = (−6.0, 6.0) m/s, of magnitude √{72} ≈ 8.49 m/s.'
    because: Subtract component by component, end minus start.
  - do: 'Average acceleration: [[8.49 m/s|4.0 s]] ≈ 2.12 m/s², toward the northwest.'
    because: Dividing a vector by a time changes its length and keeps its direction.
  a: about 2.12 m/s² toward the northwest
  check: The components are −1.5 and +1.5 m/s², and √{1.5² + 1.5²} ≈ 2.12. The speed at the start and at the end is the same, and the acceleration is not 0, because the direction changed.
- id: physics-1/kinematics-and-vectors/example/two-throws-one-landing-speed
  title: Two throws, one landing speed
  q: A ball leaves a hand 1.8 m above level ground at 11 m/s. How fast is it moving as it reaches the ground if it was thrown 20° above the horizontal, and if it was thrown 60° above it?
  steps:
  - do: 'At 20°: v_{0x} ≈ 10.34 m/s and v_{0y} ≈ 3.76 m/s.'
    because: "11 cos 20° and 11 sin 20°."
  - do: 'At the ground: v_{y}² ≈ 3.76² + 2 × 9.8 × 1.8 ≈ 14.1 + 35.3 = 49.4, and the speed is √{10.34² + 49.4} ≈ 12.5 m/s.'
    because: The landing is 1.8 m below the launch, so v_{y}² gains 2g × 1.8. v_{x} has not changed.
  - do: 'At 60°: v_{0x} = 5.5 m/s and v_{0y} ≈ 9.53 m/s, so v_{y}² ≈ 90.8 + 35.3 = 126.1 and the speed is √{5.5² + 126.1} ≈ 12.5 m/s.'
    because: The same two steps with the other angle.
  a: about 12.5 m/s both times
  check: 'The angle drops out: v² = v_{0x}² + v_{0y}² + 2gh = v_{0}² + 2gh = 121 + 35.28 = 156.28, and √{156.28} ≈ 12.5.'
```

## Traps

```quarry-traps
- 'Converting an area or a volume with the length factor: 1 m² is 10,000 cm², not 100 cm².'
- Giving the cosine to the horizontal component when the angle was measured from the vertical.
- Taking the calculator's tan^{−1} as the direction without looking at the signs of the components.
- Reading a negative acceleration as slowing down. Compare its sign with the sign of the velocity.
- Setting the acceleration to 0 at the top of a throw.
- Using the level-ground range formula when the ball lands higher or lower than it started.
- Adding speeds as plain numbers when the velocities point in different directions.
```

## Quick checks

```quarry-quick
- id: physics-1/kinematics-and-vectors/quick/how-many-square-centimeters-are-in
  q: How many square centimeters are in 0.25 m²?
  a: "2,500 cm², because 1 m² = (100 cm)² = 10,000 cm²."
- id: physics-1/kinematics-and-vectors/quick/a-vector-has-components-7-24
  q: A vector has components (−7, −24) m. What is its magnitude, and which way does it point?
  a: "25 m, because √{49 + 576} = √{625} = 25. It points left and down."
- id: physics-1/kinematics-and-vectors/quick/a-crab-moves-from-the-9
  q: A crab moves from the 9 m mark to the −3 m mark in 4 s. What is its average velocity?
  a: −3 m/s, because (−3 − 9) ÷ 4 = −3.
- id: physics-1/kinematics-and-vectors/quick/a-velocity-graph-climbs-in-a
  q: A velocity graph climbs in a straight line from 2 m/s to 14 m/s in 4 s. What are the acceleration and the displacement?
  a: 'Acceleration 3 m/s², the slope. Displacement 32 m, the area: the average of 2 and 14 is 8, and 8 × 4 = 32.'
- id: physics-1/kinematics-and-vectors/quick/a-ball-is-rising-at-3
  q: A ball is rising at 3 m/s after a throw. What is its acceleration at that moment, with +y upward and no air resistance?
  a: −9.8 m/s², the same as at every moment of the flight.
- id: physics-1/kinematics-and-vectors/quick/a-ball-is-launched-with-12
  q: A ball is launched with 12 m/s across and 5 m/s up. How fast is it moving at the top of its path?
  a: "12 m/s. At the top only the part across is left, and it has not changed."
- id: physics-1/kinematics-and-vectors/quick/a-launch-at-20-over-level
  q: A launch at 20° over level ground has a certain range. Which steeper angle has the same range at the same speed?
  a: "70°, because 20° + 70° = 90°."
- id: physics-1/kinematics-and-vectors/quick/you-walk-east-at-1-5
  q: You walk east at 1.5 m/s and a friend walks ahead of you, east at 2.0 m/s. What is your friend's velocity measured from you?
  a: "0.5 m/s east, because 2.0 − 1.5 = 0.5."
```
