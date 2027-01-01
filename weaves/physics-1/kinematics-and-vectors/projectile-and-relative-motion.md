---
id: "8797208f-0e1b-5e64-83f0-c6fb6b29bde4"
slug: projectile-and-relative-motion
title: Projectile and relative motion
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/kinematics-and-vectors/projectile-and-relative-motion
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Projectile and relative motion

## In plain words

Where the air hardly matters, a thrown ball does two things at once, and neither disturbs the other: it moves sideways at a steady rate, and it rises and falls like a ball thrown straight up. While you walk straight down a level hall at a steady pace, toss your keys straight up, as you see it, and catch them. You see them go straight up and straight down. A friend standing by the wall sees them follow an arc, because the keys also move forward with you. You are both right, since each of you measures from your own **reference frame**, the surroundings you treat as standing still. An object that has been launched and then moves under gravity alone is called a **projectile**, and the path it follows is its **trajectory**.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Height (m) against distance (m)
    data:
      values:
      - x: 0
        "y": 0.784
        toy: dropped
      - x: 0
        "y": 0.735
        toy: dropped
      - x: 0
        "y": 0.588
        toy: dropped
      - x: 0
        "y": 0.343
        toy: dropped
      - x: 0
        "y": 0
        toy: dropped
      - x: 0
        "y": 0.784
        toy: batted
      - x: 0.16
        "y": 0.735
        toy: batted
      - x: 0.32
        "y": 0.588
        toy: batted
      - x: 0.48
        "y": 0.343
        toy: batted
      - x: 0.64
        "y": 0
        toy: batted
    mark: point
    encoding:
      x:
        field: x
        type: quantitative
        title: Distance (m)
        scale:
          domain:
          - -0.05
          - 0.7
      "y":
        field: "y"
        type: quantitative
        title: Height (m)
        scale:
          domain:
          - 0
          - 0.9
      color:
        field: toy
caption: 'One toy dropped and one batted sideways off the same shelf, shown every 0.1 s: always at equal heights.'
```

![Height (m) against distance (m). Height (m) by Distance (m). dropped: 0.784 at 0, 0.735 at 0, 0.588 at 0, 0.343 at 0 and 0 at 0. batted: 0.784 at 0, 0.735 at 0.16, 0.588 at 0.32, 0.343 at 0.48 and 0 at 0.64.](./assets/diagrams/projectile-and-relative-motion-picture-1.svg)

## Why it works

Gravity pulls straight down. With no sideways pull and no air, nothing changes the sideways velocity, so a_{x} = 0 while a_{y} = −g. The walker's view says the same: she moves steadily beside the keys, and to her the motion is a vertical throw. Add her velocity to it, and you have the friend's view. The two motions share the clock. Take t = [[x|v_{0x}]] from the sideways motion, put it into the equation for the height, and y becomes a quadratic in x. So the trajectory is a parabola whenever v_{0x} is not 0.

## The rule

For a launch at speed v_{0} and angle θ above the horizontal, v_{0x} = v_{0} cos θ and v_{0y} = v_{0} sin θ. Horizontal, with x measured from the launch point: v_{x} = v_{0x} all the way, and x = v_{0x}t. Vertical: v_{y} = v_{0y} − gt, and y = y_{0} + v_{0y}t − [[1|2]]gt². Air resistance is left out. Between two frames that pass each other steadily, the velocity seen from the ground is the velocity seen from the moving frame plus that frame's own velocity, added as vectors.

## How to do it

1. Split the launch velocity into v_{0x} and v_{0y} before anything else.
2. Make two columns, horizontal and vertical, and put every number of the problem in one of them.
3. Find the time in the column that knows enough. Usually it is the vertical one: "lands" is y = the ground's height, and "at the top" is v_{y} = 0.
4. Carry that time across into the other column.
5. For the speed at any moment, combine the two: √{v_{x}² + v_{y}²}.

## Table

```quarry-table
head:
- Quantity
- Horizontal
- Vertical, up positive
rows:
- - Acceleration
  - "0"
  - −g = −9.8 m/s²
- - Velocity
  - v_{0x}, constant
  - v_{0y} − gt
- - Position, with x = 0 at the launch
  - x = v_{0x}t
  - y = y_{0} + v_{0y}t − [[1|2]]gt²
```

## Worked example

```quarry-example
id: physics-1/kinematics-and-vectors/projectile-and-relative-motion/example
title: A toy batted off a shelf
q: A cat bats a toy off a shelf. The toy leaves at 1.6 m/s, moving horizontally, 0.784 m above the floor. How long is it in the air, and how far from the foot of the shelf does it land?
steps:
- do: 'Horizontal column: v_{0x} = 1.6 m/s. Vertical column: v_{0y} = 0, y_{0} = 0.784 m, lands at y = 0.'
  because: A horizontal launch has no upward part.
- do: "0 = 0.784 − 4.9t², so t² = [[0.784|4.9]] = 0.16 and t = 0.40 s."
  because: The vertical column has one unknown, the time. Take the positive root.
- do: x = 1.6 × 0.40 = 0.64 m.
  because: The sideways velocity stays 1.6 m/s until the floor.
a: "0.40 s in the air, landing 0.64 m from the shelf"
check: The vertical velocity at the floor is −9.8 × 0.40 = −3.92 m/s. Its average over the fall is −1.96 m/s, and 1.96 × 0.40 = 0.784 m, the height of the shelf. Sideways, 0.64 m in 0.40 s is 1.6 m/s, the speed it left with.
```

## The trap

Letting a number cross from one column to the other. In a slanted launch the full launch speed v_{0} belongs in neither column. In any launch, g never belongs in the horizontal one, and v_{0x} never belongs in the vertical one. Only the time is shared.

## Other ways to see it

```quarry-ways
- label: Two toys, one shelf
  text: Two toys leave one shelf at the same moment. One is dropped, and the other is batted off level at 1.6 m/s. Every 0.1 s they are at the same height, and they reach the floor together. The batted one has also moved 0.16 m sideways in each step, always the same amount.
- label: From a moving frame
  text: Walk beside a projectile at its own sideways velocity and the sideways motion disappears. What is left is motion straight up or down, the free fall you know already. So the flight of any projectile is a vertical throw or a drop, seen by someone past whom it all moves sideways at a steady rate.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 4
        - 0
        - walk
      - - 4
        - 0
        - 4
        - 3
        - up
      - - 0
        - 0
        - 4
        - 3
        - seen
      guides: []
      angle: []
    caption: 'One square is 0.5 m/s: a walk at 2.0 m/s and a toss at 1.5 m/s make the 2.5 m/s that the friend sees.'
- label: As two columns
  text: 'Follow the batted toy of the picture for 0.4 s, in steps of 0.1 s. Left column, sideways: 0.16, 0.32, 0.48 and 0.64 m. Right column, fallen: 0.049, 0.196, 0.441 and 0.784 m. The left one grows by equal steps. The steps on the right are 0.049, 0.147, 0.245 and 0.343 m, in the ratio 1 to 3 to 5 to 7. Each column was worked out without a look at the other. The clock beside them is the same.'
```

## Common mistakes

```quarry-counter
- wrong: At the top of its path a projectile has velocity 0.
  why: Only the vertical component is 0 there. The horizontal one has not changed since the launch.
  right: After a launch that slants upward, the velocity at the top is horizontal and its size is v_{0} cos θ, the smallest speed of the flight. It is 0 only for a launch straight up.
- wrong: A ball thrown fast and level from a height stays in the air longer than one dropped beside it.
  why: The time in the air comes from the vertical column, and both start with v_{0y} = 0.
  right: Over level ground, with no air resistance, they land at the same moment. The thrown one lands farther away.
```

## Tips

- If you do not know where to start, find the time. Almost every projectile problem turns on it.
- Test a component at 90°, straight up: cos 90° = 0 leaves no horizontal motion, as it should.

## Reminders

```quarry-remind
- skill: Vectors and components
  text: The component along the axis the angle is measured from takes the cosine. A launch angle is measured from the horizontal.
- skill: Free fall
  text: The vertical column is a throw straight up with v_{0y} in place of v_{0}.
```

## Practice ladder

```quarry-ladder
- id: physics-1/kinematics-and-vectors/projectile-and-relative-motion/ladder/rung-1-the-velocity-a-moment-later
  title: 'Rung 1: the velocity a moment later'
  q: A ball is thrown at 15 m/s, 40° above the horizontal. What are the two components of its velocity at the start, and 0.50 s later?
  steps:
  - do: 'At the start: v_{0x} = 15 cos 40° ≈ 11.5 m/s and v_{0y} = 15 sin 40° ≈ 9.64 m/s.'
    because: The angle is measured from the horizontal.
  - do: 'After 0.50 s: v_{x} ≈ 11.5 m/s and v_{y} ≈ 9.64 − 9.8 × 0.50 = 4.74 m/s.'
    because: Only the vertical component changes, by −9.8 m/s each second.
  a: |-
    At the start: 11.5 m/s across and 9.64 m/s up
    After 0.50 s: 11.5 m/s across and 4.74 m/s up
  check: 'Go back by 0.50 s: 4.74 + 9.8 × 0.50 = 9.64 m/s upward, the value at the start. And √{11.49² + 9.64²} ≈ 15.0, the launch speed.'
- id: physics-1/kinematics-and-vectors/projectile-and-relative-motion/ladder/rung-2-the-velocity-at-the-floor
  title: 'Rung 2: the velocity at the floor'
  q: The toy of the worked example leaves the shelf at 1.6 m/s horizontally and falls for 0.40 s. How fast is it moving as it reaches the floor, and in what direction?
  steps:
  - do: v_{x} = 1.6 m/s and v_{y} = 0 − 9.8 × 0.40 = −3.92 m/s.
    because: Each column gives its own component.
  - do: 'Speed: √{1.6² + 3.92²} ≈ 4.23 m/s.'
    because: The two components are at right angles.
  - do: 'Direction: tan^{−1}([[3.92|1.6]]) ≈ 67.8° below the horizontal.'
    because: v_{x} is positive and v_{y} is negative, so the arrow points forward and down.
  a: about 4.23 m/s, at 67.8° below the horizontal
  check: 'The trip gained 2 × 9.8 × 0.784 ≈ 15.37 in v_{y}², and √{1.6² + 15.37} ≈ 4.23 m/s. For the direction: 4.23 cos 67.8° ≈ 1.60 m/s across and 4.23 sin 67.8° ≈ 3.92 m/s down, the two components.'
- id: physics-1/kinematics-and-vectors/projectile-and-relative-motion/ladder/rung-3-over-the-line
  title: 'Rung 3: over the line'
  q: A rolled towel is thrown from 1.5 m above the ground at 9.0 m/s, 50° above the horizontal. A clothesline hangs 4.0 m away and 3.0 m up. Does the towel pass over it?
  steps:
  - do: v_{0x} = 9.0 cos 50° ≈ 5.79 m/s and v_{0y} = 9.0 sin 50° ≈ 6.89 m/s.
    because: Split the launch velocity first.
  - do: It is 4.0 m away at t ≈ [[4.0|5.79]] ≈ 0.691 s.
    because: This time the horizontal column knows enough to give the time.
  - do: y ≈ 1.5 + 6.89 × 0.691 − 4.9 × 0.691² ≈ 1.5 + 4.76 − 2.34 = 3.92 m.
    because: Carry the time into the vertical column.
  a: yes, about 0.9 m above the line
  check: At that moment v_{y} ≈ 6.89 − 9.8 × 0.691 ≈ +0.1 m/s, so the towel is a hair below its top. The top is 1.5 + [[(9.0 sin 50°)²|19.6]] ≈ 3.93 m high.
- id: physics-1/kinematics-and-vectors/projectile-and-relative-motion/ladder/rung-4-a-landing-below-the-launch
  title: 'Rung 4: a landing below the launch'
  q: Water leaves a hose nozzle 1.2 m above a level lawn at 12 m/s, 35° above the horizontal. How far away does it come down, with air resistance left out?
  steps:
  - do: v_{0x} = 12 cos 35° ≈ 9.83 m/s and v_{0y} = 12 sin 35° ≈ 6.88 m/s.
    because: Each drop of water is a projectile.
  - do: "0 ≈ 1.2 + 6.88t − 4.9t², so t ≈ [[6.88 + √{6.88² + 4 × 4.9 × 1.2}|9.8]] ≈ [[6.88 + 8.42|9.8]] ≈ 1.56 s."
    because: The lawn is y = 0. The other root is negative, before the launch.
  - do: x ≈ 9.83 × 1.56 ≈ 15.3 m.
    because: The horizontal velocity is steady for the whole flight.
  a: about 15.3 m away
  check: 'Rise: [[6.88|9.8]] ≈ 0.702 s to a height of 1.2 + [[6.88²|19.6]] ≈ 3.62 m. Fall from there: √{[[3.62|4.9]]} ≈ 0.860 s. The sum is 1.56 s. And 15.3 m in 1.56 s is about 9.8 m/s, the forward speed.'
- id: physics-1/kinematics-and-vectors/projectile-and-relative-motion/ladder/rung-5-one-throw-from-two-frames
  title: 'Rung 5: one throw from two frames'
  q: A ferry moves past a pier at a steady 5.0 m/s. A passenger tosses an apple straight up, as she sees it, at 3.0 m/s and catches it at the same height. What launch speed and angle does a person on the pier see, and how far along the pier does the apple travel?
  steps:
  - do: 'Seen from the pier: v_{0x} = 5.0 m/s and v_{0y} = 3.0 m/s.'
    because: Add the ferry's velocity to the velocity seen on the ferry. The first is all horizontal, the second all vertical.
  - do: Speed √{5.0² + 3.0²} ≈ 5.83 m/s at tan^{−1}([[3.0|5.0]]) ≈ 31.0° above the horizontal.
    because: Turn the components back into an arrow.
  - do: 'Time in the air: [[2 × 3.0|9.8]] ≈ 0.612 s. Along the pier: 5.0 × 0.612 ≈ 3.06 m.'
    because: The vertical column gives one time in both frames, since both people use the same clock.
  a: |-
    about 5.83 m/s at 31.0° above the horizontal
    about 3.06 m along the pier
  check: In those 0.612 s the ferry and the passenger's hand also move 3.06 m, so the apple comes down into her hand. And 5.83 cos 31.0° ≈ 5.0 m/s with 5.83 sin 31.0° ≈ 3.0 m/s, the two parts that the pier sees.
```

## Flash cards

```quarry-flash
- id: physics-1/kinematics-and-vectors/projectile-and-relative-motion/flash/what-are-the-horizontal-and-the
  q: What are the horizontal and the vertical acceleration of a projectile, with +y upward?
  a: Horizontal 0, vertical −9.8 m/s².
- id: physics-1/kinematics-and-vectors/projectile-and-relative-motion/flash/which-one-quantity-do-the-horizontal
  q: Which one quantity do the horizontal and the vertical motion of a projectile share?
  a: The time.
- id: physics-1/kinematics-and-vectors/projectile-and-relative-motion/flash/you-jog-at-a-steady-pace
  q: You jog in a straight line over level ground at a steady pace and toss a ball straight up, as you see it. What path does a person sitting on a bench see?
  a: An arc, a parabola, because the ball also moves forward at your pace.
```
