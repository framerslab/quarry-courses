---
id: "0a2fee3b-9de4-5ca5-bfd2-fce419ee85ea"
slug: position-velocity-and-acceleration
title: Position, velocity and acceleration
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/kinematics-and-vectors/position-velocity-and-acceleration
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Position, velocity and acceleration

## In plain words

Picture a street with a lamp post marked 0 and meters to the east counted as positive. Your position x is your address on that street. Your **displacement** is the change of address, end minus start. Walk 30 m east and 10 m back, and your displacement is +20 m, although you walked 40 m. Two more numbers complete the picture: how fast and which way you go, and how that is changing. **Velocity** is the rate at which position changes, in meters per second, and its sign says which way. A speedometer shows its size, the **speed**. **Acceleration** is the rate at which velocity changes. A car gaining 2 m/s every second has an acceleration of 2 meters per second, per second.

## Picture

```quarry-visual
kind: walk
params:
  lo: 0
  hi: 40
  start: 0
  moves:
  - 30
  - -10
caption: "30 m east, then 10 m back: 40 m walked, and a displacement of +20 m."
```

![A walk on a number line: from 0, 30 right and 10 left, landing on 20.](./assets/diagrams/position-velocity-and-acceleration-picture-1.svg)

## Why it works

Distance adds up all the ground you cover. Displacement only compares the end with the start, and it has a sign. As soon as you turn around, even their sizes differ. So dividing each by the time gives two different numbers, the average speed and the average velocity. An average can also hide a stop or a turn. To find the velocity at one instant, shorten the time: take the average over 1 s, then over 0.1 s, then over 0.01 s. For smooth motion these averages settle on one number, and that number is the velocity at that instant. Acceleration repeats the same step with velocity in place of position. That is why its unit is meters per second, per second, written m/s².

## The rule

Displacement: Δx = x_{end} − x_{start}. Average velocity: v_{avg} = [[Δx|Δt]]. Average speed: the distance covered divided by Δt. Velocity v at an instant is the value that [[Δx|Δt]] settles on as Δt shrinks toward 0, and speed is |v|, the size of v without its sign. Average acceleration: a_{avg} = [[Δv|Δt]], with Δv = v_{end} − v_{start}. Acceleration a at an instant is the value that [[Δv|Δt]] settles on as Δt shrinks toward 0. The symbol Δ, read "delta", means "the change of".

## How to do it

1. Choose the zero and the positive direction, write them down, and keep them for the whole problem.
2. For a displacement, subtract the start from the end. For a distance, add the sizes of all the legs.
3. Divide the displacement by the time for the average velocity, and the distance by the time for the average speed.
4. For an average acceleration, subtract the velocities with their signs, end minus start, then divide by the time.
5. Read the signs of v and a together: the table tells speeding up from slowing down.

## Table

```quarry-table
head:
- Sign of v
- Sign of a
- What you see
rows:
- - +
  - +
  - moving in the + direction and speeding up
- - +
  - −
  - moving in the + direction and slowing down
- - −
  - −
  - moving in the − direction and speeding up
- - −
  - +
  - moving in the − direction and slowing down
```

## Worked example

```quarry-example
id: physics-1/kinematics-and-vectors/position-velocity-and-acceleration/example
title: A dog beside a marked wall
q: A wall is marked in meters. A dog trots along it from the 4 m mark to the 22 m mark in 6 s, turns at once, and trots back to the 10 m mark in 4 s. Find its average velocity and its average speed for the 10 s.
steps:
- do: 'Displacement: 10 − 4 = +6 m.'
  because: 'Only the start and the end count: the dog starts at 4 m and ends at 10 m.'
- do: 'Average velocity: [[+6 m|10 s]] = +0.6 m/s.'
  because: Average velocity is displacement over time.
- do: 'Distance: 18 m out and 12 m back, 30 m in all.'
  because: "22 − 4 = 18 and 22 − 10 = 12, and a distance adds sizes."
- do: 'Average speed: [[30 m|10 s]] = 3.0 m/s.'
  because: Average speed is distance over time.
a: |-
  Average velocity: +0.6 m/s
  Average speed: 3.0 m/s
check: The average velocity is [[18|6]] = +3 m/s going out and [[−12|4]] = −3 m/s coming back. So the displacement is +3 × 6 + (−3) × 4 = +6 m, and the distance is 3 × 6 + 3 × 4 = 30 m. Over the 10 s that is 6 ÷ 10 = +0.6 m/s and 30 ÷ 10 = 3.0 m/s.
visual:
  kind: walk
  params:
    lo: 0
    hi: 24
    start: 4
    moves:
    - 18
    - -12
  caption: 'From 4 m, 18 m forward and 12 m back: the dog ends at the 10 m mark.'
```

## The trap

Reading a negative acceleration as slowing down. The minus sign is a direction. A car backing up at −4 m/s with a steady acceleration of −1 m/s² is at −5 m/s one second later: it is going faster, in reverse. Compare the two signs. Alike means speeding up, different means slowing down.

## Other ways to see it

```quarry-ways
- label: As a bank account
  text: 'Your balance is the position, and what you add or take out each day is the velocity. A negative day is not a small day: taking out 80 dollars is a bigger change than putting in 50. Changing how much you put in each day is the acceleration.'
- label: As a table of seconds
  text: A cart starts at 3 m/s with an acceleration of 2 m/s². Each second the velocity goes up by 2 m/s. The acceleration is the step between neighbors in the lower row divided by the 1 s between them.
  visual:
    kind: fntable
    params:
      in: time (s)
      out: v (m/s)
      x:
      - 0
      - 1
      - 2
      - 3
      - 4
      "y":
      - 3
      - 5
      - 7
      - 9
      - 11
    caption: 'The velocity climbs by 2 m/s in every second: the acceleration is 2 m/s².'
```

## Common mistakes

```quarry-counter
- wrong: A cart moving at −8 m/s is slower than one moving at +5 m/s.
  why: The sign tells the direction, not the size.
  right: Its speed is 8 m/s, which is more than 5 m/s.
- wrong: If the velocity is 0 at some instant, the acceleration is 0 too.
  why: Acceleration is about change. The cart that bounces off the spring passes through velocity 0 while its velocity is changing quickly.
  right: An object can be at rest for an instant and have an acceleration then.
```

## Tips

- Say each sign out loud as a direction: "3 meters per second, down".
- Average speed is all the distance over all the time. The middle of two speeds gives it only when each speed lasts equally long.

## Reminders

```quarry-remind
- skill: Subtracting a negative number
  text: 'Subtracting a negative adds: 1.5 − (−2.5) = 1.5 + 2.5 = 4.0.'
- skill: Vectors and components
  text: Along one line a vector needs a single component, so its direction is carried by a plus or a minus sign.
```

## Practice ladder

```quarry-ladder
- id: physics-1/kinematics-and-vectors/position-velocity-and-acceleration/ladder/rung-1-a-negative-velocity
  title: 'Rung 1: a negative velocity'
  q: Heights in a building are measured upward from the street. An elevator goes from 14 m to 5 m in 3 s. What is its average velocity?
  steps:
  - do: 'Displacement: 5 − 14 = −9 m.'
    because: End minus start. The minus sign means down.
  - do: '[[−9 m|3 s]] = −3 m/s.'
    because: Divide by the time.
  a: −3 m/s, which is 3 m/s downward
  check: "14 + (−3) × 3 = 5, the end height."
- id: physics-1/kinematics-and-vectors/position-velocity-and-acceleration/ladder/rung-2-slowing-down
  title: 'Rung 2: slowing down'
  q: A tram moving in the + direction slows from 12 m/s to 3 m/s in 6 s. What is its average acceleration?
  steps:
  - do: Δv = 3 − 12 = −9 m/s.
    because: End minus start.
  - do: a_{avg} = [[−9 m/s|6 s]] = −1.5 m/s².
    because: Acceleration is the change of velocity over the time.
  a: −1.5 m/s²
  check: "12 + (−1.5) × 6 = 12 − 9 = 3 m/s, the velocity at the end. The signs differ, as they must when a thing slows down."
- id: physics-1/kinematics-and-vectors/position-velocity-and-acceleration/ladder/rung-3-a-bounce
  title: 'Rung 3: a bounce'
  q: A toy cart rolls into a spring at −2.5 m/s and comes back at +1.5 m/s. The spring touches it for 0.20 s. What is its average acceleration while they touch?
  steps:
  - do: Δv = 1.5 − (−2.5) = +4.0 m/s.
    because: The velocity went from 2.5 m/s one way to 1.5 m/s the other way, so the change is larger than either.
  - do: a_{avg} = [[4.0 m/s|0.20 s]] = +20 m/s².
    because: Divide by the time of contact.
  a: "+20 m/s², away from the spring"
  check: −2.5 + 20 × 0.20 = −2.5 + 4.0 = +1.5 m/s.
- id: physics-1/kinematics-and-vectors/position-velocity-and-acceleration/ladder/rung-4-out-and-back
  title: 'Rung 4: out and back'
  q: A ferry crosses 600 m of water at 4.0 m/s and comes straight back at 6.0 m/s. What are its average speed and its average velocity for the round trip, leaving out the stop?
  steps:
  - do: 'Times: [[600|4.0]] = 150 s out and [[600|6.0]] = 100 s back.'
    because: Time is distance over speed.
  - do: 'Average speed: [[1,200 m|250 s]] = 4.8 m/s.'
    because: Average speed is all the distance over all the time.
  - do: 'Average velocity: [[0 m|250 s]] = 0.'
    because: It ends where it started, so the displacement is 0.
  a: |-
    Average speed: 4.8 m/s
    Average velocity: 0
  check: "4.8 × 250 = 1,200 m, the whole way. The displacements are +600 m and −600 m, and they add up to 0."
- id: physics-1/kinematics-and-vectors/position-velocity-and-acceleration/ladder/rung-5-the-velocity-at-one-instant
  title: 'Rung 5: the velocity at one instant'
  q: A cart's position is x = 3t², with x in meters and t in seconds. Find its velocity at t = 2 s by shortening the time interval.
  steps:
  - do: At t = 2 the position is 12 m. At t = 3 it is 27 m, so over 1 s the average velocity is [[27 − 12|1]] = 15 m/s.
    because: Average velocity is Δx over Δt.
  - do: 'From 2 to 2.1 s: [[13.23 − 12|0.1]] = 12.3 m/s. From 2 to 2.01 s: [[12.1203 − 12|0.01]] = 12.03 m/s.'
    because: "3 × 2.1² = 13.23 and 3 × 2.01² = 12.1203."
  - do: The averages 15, 12.3 and 12.03 settle on 12.
    because: Over an interval of length h that starts at 2 s, the average is [[3(2 + h)² − 12|h]] = 12 + 3h, and 3h shrinks toward 0.
  a: "12 m/s"
  check: 'Come from the other side, from 1.99 to 2 s: 3 × 1.99² = 11.8803 and [[12 − 11.8803|0.01]] = 11.97 m/s, close to 12 from below.'
  visual:
    kind: fntable
    params:
      in: interval (s)
      out: average v
      x:
      - "1"
      - "0.1"
      - "0.01"
      "y":
      - "15"
      - "12.3"
      - "12.03"
    caption: As the interval shrinks, the average velocity in m/s settles on 12.
```

## Flash cards

```quarry-flash
- id: physics-1/kinematics-and-vectors/position-velocity-and-acceleration/flash/you-walk-70-m-east-and
  q: You walk 70 m east and then 25 m west. What are your distance and your displacement, with east positive?
  a: Distance 95 m, displacement +45 m.
- id: physics-1/kinematics-and-vectors/position-velocity-and-acceleration/flash/velocity-is-negative-and-acceleration-is
  q: Velocity is negative and acceleration is positive. Is the object speeding up or slowing down?
  a: Slowing down, because the signs differ.
- id: physics-1/kinematics-and-vectors/position-velocity-and-acceleration/flash/how-does-average-velocity-differ-from
  q: How does average velocity differ from average speed?
  a: Average velocity is displacement over time and has a sign. Average speed is distance covered over time and has none.
```
