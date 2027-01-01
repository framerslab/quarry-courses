---
id: "36f6b4a9-5db1-5c4b-8552-fd1585e5865c"
slug: free-fall
title: Free fall
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/kinematics-and-vectors/free-fall
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Free fall

## In plain words

Drop a key and a coin side by side and they land together. Near the ground, wherever air hardly matters, everything falls with the same acceleration, about 9.8 m/s² downward, whatever its mass. The size of that acceleration is written g. An object is in **free fall** when gravity is the only thing acting on it, and that includes going up. Throw a ball straight up. From the moment it leaves your hand, every second takes 9.8 m/s off its upward velocity. At the top the velocity is 0 for an instant, and then the same 9.8 m/s per second builds up downward. Nothing about the acceleration changes at any point of the flight.

## Picture

```quarry-visual
kind: graph
params:
  fn: square
  a: -4.9
  h: 1.5
  k: 11.025
  xr:
  - 0
  - 3
  yr:
  - 0
  - 13
  points:
  - - 0
    - 0
    - thrown
  - - 1.5
    - 11.025
    - top
  - - 3
    - 0
    - back
caption: 'Height in meters against time in seconds for a throw straight up at 14.7 m/s: top at 1.5 s, back at 3 s.'
```

![The graph of y = −4.9(x − 1.5)² + 11.025 for x from 0 to 3.](./assets/diagrams/free-fall-picture-1.svg)

## Why it works

This is constant acceleration with the value filled in. That mass does not matter is an observed fact. The next unit explains it: a body with twice the mass is pulled twice as hard and is also twice as hard to speed up. The number itself is a rounded one. At the surface g runs from about 9.78 m/s² at the equator to about 9.83 m/s² at the poles, and this course uses 9.8 m/s². A feather in air is not in free fall: very soon after the release, the air pushes up on it nearly as hard as gravity pulls down.

## The rule

With +y upward, an object in free fall has the acceleration a = −g at every moment, where g = 9.8 m/s². So v = v_{0} − gt, y = y_{0} + v_{0}t − [[1|2]]gt², and v² = v_{0}² − 2g(y − y_{0}). Thrown upward with v_{0} > 0, it reaches its top at t = [[v_{0}|g]], a height of [[v_{0}²|2g]] above the start, and, if nothing stops it before, passes the starting height again at t = [[2v_{0}|g]] with the velocity −v_{0}.

## How to do it

1. Take up as positive and say where y = 0 is.
2. Write v_{0} with its sign: positive if thrown up, negative if thrown down, 0 if let go at rest.
3. Turn the question's words into a condition. "At the top" is v = 0. "Hits the ground" is y = the ground's height.
4. Put a = −9.8 m/s² into the equation that leaves out what you neither know nor want, and solve.
5. If a quadratic gives two times, keep the ones that lie within the flight, after the release and up to the landing.

## Worked example

```quarry-example
id: physics-1/kinematics-and-vectors/free-fall/example
title: A juggler's high throw
q: A juggler lets go of a ball 1.2 m above the floor, moving straight up at 6.3 m/s. How high above the floor does it get, and how long after the release is it back at the height of her hand?
steps:
- do: Up is positive, y = 0 at the floor, y_{0} = 1.2 m, v_{0} = +6.3 m/s. At the top, v = 0.
  because: The question's word "high" is about the top, where the ball stops rising.
- do: "0 = 6.3² − 2 × 9.8 × (y − 1.2), so y − 1.2 = [[39.69|19.6]] = 2.025 m and y ≈ 3.2 m."
  because: No time is known, so use the equation without t.
- do: 'Time to the top: 0 = 6.3 − 9.8t, so t = [[6.3|9.8]] ≈ 0.643 s. Back at the hand: 2 × 0.643 ≈ 1.29 s.'
  because: The fall back to the starting height takes as long as the rise.
a: |-
  about 3.2 m above the floor
  back at the hand after about 1.29 s
check: 'At t = 1.286 s: 6.3 × 1.286 − 4.9 × 1.286² ≈ 8.10 − 8.10 = 0 m above the hand. At the top, t = 0.643 s: 1.2 + 6.3 × 0.643 − 4.9 × 0.643² ≈ 1.2 + 4.05 − 2.03 ≈ 3.2 m above the floor.'
```

## The trap

Setting the acceleration to 0 at the top. The velocity is 0 there for an instant, but it is changing from upward to downward, and that change is the acceleration, −9.8 m/s². If velocity and acceleration were both 0 and stayed so, the ball would hang in the air.

## Other ways to see it

```quarry-ways
- label: With numbers, second by second
  text: Throw a ball up at 19.6 m/s and write its velocity after each second. Every column is 9.8 less than the one before, on the way up, at the top and on the way down.
  visual:
    kind: fntable
    params:
      in: time (s)
      out: v (m/s)
      x:
      - "0"
      - "1"
      - "2"
      - "3"
      - "4"
      "y":
      - "19.6"
      - "9.8"
      - "0"
      - −9.8
      - −19.6
      solve: "0"
    caption: Upward is positive. The velocity is 0 at 2 s, and the steps are −9.8 m/s all along.
- label: As a film run backward
  text: Film the ball from its top to your hand, then run the film backward. It shows a ball rising and slowing at the same rate. The rise is the fall in reverse, so the two take equal times and pass each height at equal speeds.
```

## Common mistakes

```quarry-counter
- wrong: While a thrown ball rises, its acceleration points up.
  why: The push of the hand ended at the release. The ball is slowing as it rises, so its acceleration points against its velocity.
  right: With air resistance left out, the acceleration is 9.8 m/s² downward from the release to the landing.
- wrong: g = −9.8 m/s², so y = y_{0} + v_{0}t − [[1|2]]gt² gives a plus sign at the end.
  why: g is a size, 9.8 m/s². The minus sign is already written in front of it.
  right: With +y upward, a = −g = −9.8 m/s².
```

## Tips

- For a return to the starting height, find the time to the top and double it.
- For a quick estimate use g ≈ 10 m/s²: after 2 s of falling from rest the speed is about 20 m/s and the drop about 20 m.

## Reminders

```quarry-remind
- skill: Motion graphs and 1D kinematics
  text: These are the constant-acceleration equations with −g in place of a and y − y_{0} in place of Δx.
- skill: Position, velocity and acceleration
  text: Velocity up and acceleration down have different signs, so the ball slows. Both down, the signs agree, and it speeds up.
```

## Practice ladder

```quarry-ladder
- id: physics-1/kinematics-and-vectors/free-fall/ladder/rung-1-a-drop-for-a-known-time
  title: 'Rung 1: a drop for a known time'
  q: A sandbag is dropped from a balloon tethered at rest and falls for 1.5 s. How fast is it moving then, and how far has it fallen?
  steps:
  - do: v = 0 − 9.8 × 1.5 = −14.7 m/s.
    because: Dropped from rest means v_{0} = 0. The minus sign means down.
  - do: y − y_{0} = −[[1|2]] × 9.8 × 1.5² = −4.9 × 2.25 ≈ −11.0 m.
    because: With v_{0} = 0, only the gt² term is left.
  a: moving at 14.7 m/s downward, after falling about 11.0 m
  check: The average velocity is half of −14.7 m/s, and −7.35 × 1.5 ≈ −11.0 m, a fall of about 11.0 m.
- id: physics-1/kinematics-and-vectors/free-fall/ladder/rung-2-a-drop-from-a-known-height
  title: 'Rung 2: a drop from a known height'
  q: A paint brush slips off a window ledge 10 m above the ground. Treat it as a drop from rest. How fast is it moving as it reaches the ground, and how long did it fall?
  steps:
  - do: v² = 0 − 2 × 9.8 × (0 − 10) = 196, so v = −14 m/s.
    because: It starts at y_{0} = 10 m and lands at y = 0. It is moving down, so take the negative root.
  - do: −14 = 0 − 9.8t, so t = [[14|9.8]] ≈ 1.43 s.
    because: v = v_{0} − gt.
  a: "14 m/s downward, after about 1.43 s"
  check: "4.9 × 1.43² ≈ 10.0 m. For any drop from rest the speed is √{2gh}, so the pure number C of the first lesson's formula v = C√{gh} is √{2}."
- id: physics-1/kinematics-and-vectors/free-fall/ladder/rung-3-the-same-height-twice
  title: 'Rung 3: the same height twice'
  q: A tennis ball is hit straight up at 11 m/s. When is it 4.0 m above the point where it left the racket, and what is its velocity each time?
  steps:
  - do: "4.0 = 11t − 4.9t², which is 4.9t² − 11t + 4.0 = 0."
    because: Set y − y_{0} equal to 4.0 m.
  - do: t = [[11 ± √{121 − 78.4}|9.8]] ≈ [[11 ± 6.53|9.8]], so t ≈ 0.46 s or t ≈ 1.79 s.
    because: "4 × 4.9 × 4.0 = 78.4 and √{42.6} ≈ 6.53. Both times lie within the flight."
  - do: v² = 121 − 2 × 9.8 × 4.0 = 42.6, so v ≈ +6.53 m/s, then −6.53 m/s.
    because: It passes the height going up and again coming down.
  a: |-
    at about 0.46 s, moving up at 6.53 m/s
    at about 1.79 s, moving down at 6.53 m/s
  check: "11 × 0.456 − 4.9 × 0.456² ≈ 4.0 m, and 11 × 1.788 − 4.9 × 1.788² ≈ 4.0 m. The two times also lie equally far from the top, which comes at [[11|9.8]] ≈ 1.12 s. The velocities: 11 − 9.8 × 0.4564 ≈ +6.53 m/s and 11 − 9.8 × 1.7885 ≈ −6.53 m/s."
- id: physics-1/kinematics-and-vectors/free-fall/ladder/rung-4-up-first-then-past-the-start
  title: 'Rung 4: up first, then past the start'
  q: From a roof edge 9.8 m above the yard, a worker tosses a glove straight up at 4.9 m/s, and it falls past the edge to the yard. When does it land, and at what velocity? Leave out air resistance.
  steps:
  - do: 'y = 0 at the yard: 0 = 9.8 + 4.9t − 4.9t².'
    because: One equation covers the rise and the fall, since the acceleration never changes.
  - do: 'Divide by −4.9: t² − t − 2 = 0, so (t − 2)(t + 1) = 0 and t = 2 s or t = −1 s.'
    because: A factored product is 0 when one factor is 0.
  - do: Keep t = 2 s.
    because: −1 s is before the toss, when the glove was not yet in flight.
  - do: v = 4.9 − 9.8 × 2 = −14.7 m/s.
    because: v = v_{0} − gt.
  a: after 2.0 s, at 14.7 m/s downward
  check: 'v² = 4.9² + 2 × 9.8 × 9.8 = 24.01 + 192.08 = 216.09 = 14.7². The time: 9.8 + 4.9 × 2 − 4.9 × 2² = 9.8 + 9.8 − 19.6 = 0, the height of the yard. The velocity there is negative, so the glove is moving down.'
```

## Flash cards

```quarry-flash
- id: physics-1/kinematics-and-vectors/free-fall/flash/what-are-the-velocity-and-the
  q: What are the velocity and the acceleration of a ball at the top of a throw straight up, with +y upward?
  a: The velocity is 0 and the acceleration is −9.8 m/s².
- id: physics-1/kinematics-and-vectors/free-fall/flash/a-ball-leaves-your-hand-at
  q: A ball leaves your hand at 9.8 m/s straight up. How long until it is back at your hand?
  a: "2 s: one second up and one second down."
- id: physics-1/kinematics-and-vectors/free-fall/flash/how-fast-does-something-dropped-from
  q: How fast does something dropped from rest move after falling a height h, with no air resistance?
  a: At √{2gh}, whatever its mass.
```

## More pictures

```quarry-visuals
- kind: graph
  params:
    fn: line
    m: -9.8
    c: 14.7
    xr:
    - 0
    - 3
    yr:
    - -16
    - 16
    points:
    - - 0
      - 14.7
      - "14.7 m/s"
    - - 1.5
      - 0
      - 'top: v = 0'
    - - 3
      - -14.7
      - −14.7 m/s
  caption: 'The same throw, velocity against time: one straight line of slope −9.8 m/s², through 0 at the top.'
```

![The graph of y = −9.8x + 14.7 for x from 0 to 3.](./assets/diagrams/free-fall-picture-2.svg)
