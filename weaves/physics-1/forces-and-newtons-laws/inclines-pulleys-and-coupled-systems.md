---
id: f33a8849-d701-500f-8195-9ee0f91db04a
slug: inclines-pulleys-and-coupled-systems
title: Inclines, pulleys, and coupled systems
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/forces-and-newtons-laws/inclines-pulleys-and-coupled-systems
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Inclines, pulleys, and coupled systems

## In plain words

Set a cart on a ramp, also called an incline, and let go. Gravity pulls it straight down, but it can only move along the slope. So turn one axis along the slope and the other straight out of it, and split the weight. With such axes a ramp is no harder than a level floor. One part pulls the cart down the slope. The other presses it into the ramp, and the ramp pushes back as hard. Now tie the cart to a rope that runs over a pulley to a hanging bucket. The rope does not stretch, so cart and bucket move equally fast. Things joined like this are called a **coupled system**. The whole system gives the acceleration. Then one part alone gives the tension.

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
    - -3
    - B
  - - 1.73
    - -3
    - 0
    - -4
    - A
  guides:
  - - -1.9
    - -1.1
    - 1
    - 0.58
  angle:
  - - 0
    - 1
    - θ
caption: A ramp (dashed) that falls to the left at θ = 30°. The weight mg is made of B = mg cos θ, straight into the ramp, and A = mg sin θ, down the slope.
```

![mg from (0, 0) to (0, −4). B from (0, 0) to (1.73, −3). A from (1.73, −3) to (0, −4). Dashed guides: (−1.9, −1.1) to (1, 0.58). Angle θ between mg and B.](./assets/diagrams/inclines-pulleys-and-coupled-systems-picture-1.svg)

## Why it works

Turn level ground by an angle θ, and it is a ramp. The line straight out of the ground has turned by the same θ, so the weight makes the angle θ with the line into the ramp. That puts mg cos θ across the ramp and mg sin θ along it. Nothing accelerates across the ramp, and if nothing else pushes across it, F_{N} = mg cos θ. Without friction mg sin θ is the net force, and dividing by m leaves g sin θ. For bodies on one rope, write ΣF = ma for each and add. The tension pulls one body forward and the other back, so it drops out of the sum.

## The rule

Frictionless incline at angle θ to the horizontal, with nothing else pushing or pulling: F_{N} = mg cos θ and a = g sin θ down the slope, whatever the mass. Coupled system of two bodies tied to the ends of a light, taut rope that does not stretch, each moving straight along its end of the rope, over a light, fixed pulley that turns without friction: both bodies have the same size of acceleration, a = [[net driving force along the rope|total mass]], and the tension T is the same all along the rope. The net driving force adds the outside forces along the rope's path, plus when they pull the system forward and minus when they hold it back. The tension then follows from ΣF = ma for one part alone. In the problems of this unit, a smooth surface is one whose friction is left out.

## How to do it

1. On a ramp, set one axis along the slope and one straight out of it. Write mg sin θ down the slope and mg cos θ into it.
2. Across the slope the acceleration is 0. That equation gives F_{N}.
3. With a rope, choose one direction along it as positive for every part: if the bucket's positive is down, the cart's is up the slope.
4. Whole system: add the outside forces along the rope with their signs, and divide by the total mass. The tension is inside the system, so leave it out.
5. One part alone: put a into its ΣF = ma and solve for T. Check T with the other part.

## Worked example

```quarry-example
id: physics-1/forces-and-newtons-laws/inclines-pulleys-and-coupled-systems/example
title: Ice on a metal slide
q: A 3.5 kg block of ice slides down a metal slide that is tilted at 20°. The melting ice makes friction too small to matter. Find the block's acceleration and the push of the slide on it.
steps:
- do: 'The weight is 3.5 × 9.8 = 34.3 N. Along the slope: 34.3 sin 20° ≈ 11.73 N. Into the slide: 34.3 cos 20° ≈ 32.23 N.'
  because: The axes are turned to fit the slide, so only the weight needs splitting.
- do: 'Along the slope: a = [[11.73|3.5]] ≈ 3.35 m/s².'
  because: With no friction this part of the weight is the whole net force.
- do: 'Across the slope: F_{N} − 32.23 = 0, so F_{N} ≈ 32.2 N.'
  because: The block neither sinks into the slide nor leaves it.
a: |-
  about 3.35 m/s² down the slope
  F_{N} ≈ 32.2 N, straight out of the slide
check: 'The formula gives a = 9.8 sin 20° ≈ 3.35 m/s² without the mass. And the two parts make up the weight again: √{11.73² + 32.23²} ≈ 34.3 N.'
visual:
  kind: triangle
  params:
    hi:
    - opp
    - adj
    labels:
      opp: "11.7 N"
      adj: "32.2 N"
      hyp: "34.3 N"
  caption: 'The weight is the hypotenuse, with θ = 20°: 34.3 sin θ along the slope and 34.3 cos θ into the slide. The triangle is turned to lie flat.'
```

## The trap

Swapping sine and cosine. Test your formula on level ground, where θ = 0. Nothing pulls a cart along a level floor, so the part along the slope must vanish there: sin 0° = 0. The floor then carries the whole weight: cos 0° = 1.

## Other ways to see it

```quarry-ways
- label: As a turned page
  text: Turn the page until the ramp lies level. Now it is an ordinary floor, and the cart moves along it. Only gravity comes in at a slant, so there is a single arrow to split. With level axes you would have to split the ramp's push and the acceleration instead.
- label: As a table of tilts
  text: The number sin θ tells which part of the weight pulls along the slope. It is nothing on level ground, half at 30° and all of the weight at 90°, where the ramp is a wall and the cart falls freely.
  visual:
    kind: fntable
    params:
      in: tilt θ
      out: sin θ
      x:
      - "0°"
      - "10°"
      - "20°"
      - "30°"
      - "60°"
      - "90°"
      "y":
      - "0"
      - "0.17"
      - "0.34"
      - "0.50"
      - "0.87"
      - "1"
    caption: The part of the weight that pulls along the slope, rounded to two decimals.
- label: As one train
  text: Picture cart, rope and bucket as a train on a track that bends over the pulley. The bucket's weight pulls the train forward, and the cart's mg sin θ holds it back. The train has one mass, the two added, and one acceleration along its track.
```

## Common mistakes

```quarry-counter
- wrong: A heavy sled speeds up faster than a light one on the same smooth slope.
  why: Twice the mass means twice the pull along the slope, and also twice the mass to move.
  right: Without friction and drag both have a = g sin θ.
- wrong: The tension in the rope equals the weight of the hanging bucket.
  why: Then the net force on the bucket would be 0, and it could not speed up.
  right: While the bucket speeds up downward, T is less than its weight. In rung 4 it is 26.1 N against 29.4 N.
- wrong: The cart's acceleration in rung 3 is g, because a falling weight pulls it.
  why: The weight of 0.20 kg must move 2.0 kg, itself included.
  right: a = [[0.20 × 9.8|2.0]] = 0.98 m/s², a tenth of g.
```

## Tips

- A pulley changes the direction of the rope's pull. A light one without friction does not change its size.
- If a comes out negative, the acceleration points against your positive direction. A system let go from rest then moves that way. The size is right when nothing depends on the direction, as here without friction.

## Reminders

```quarry-remind
- skill: Splitting an arrow along tilted axes
  text: The part next to the angle takes the cosine and the part across from it takes the sine.
- skill: Adding two equations
  text: From 10 − T = 2a and T − 4 = a, adding gives 6 = 3a, so a = 2.
```

## Practice ladder

```quarry-ladder
- id: physics-1/forces-and-newtons-laws/inclines-pulleys-and-coupled-systems/ladder/rung-1-holding-a-trolley
  title: 'Rung 1: holding a trolley'
  q: A 40 kg trolley with free wheels stands on a 12° ramp. What push along the slope holds it still?
  steps:
  - do: 'Down the slope: mg sin 12° ≈ 40 × 9.8 × 0.2079 ≈ 81.5 N.'
    because: This is the only part of the weight along the slope.
  - do: The push up the slope must be 81.5 N too.
    because: The trolley stays at rest, so the forces along the slope add to 0.
  a: about 81.5 N up the slope
  check: '[[81.5|392]] ≈ 0.208, and that is sin 12°. The full weight is 392 N, so the slope leaves about a fifth of it to hold.'
- id: physics-1/forces-and-newtons-laws/inclines-pulleys-and-coupled-systems/ladder/rung-2-up-the-slope
  title: 'Rung 2: up the slope'
  q: A puck is sent up a smooth 15° slope at 3.0 m/s. How far along the slope does it get?
  steps:
  - do: With up the slope as positive, a = −9.8 sin 15° ≈ −2.536 m/s².
    because: The push that sent the puck off is over. Along the slope only mg sin θ acts, and it points down.
  - do: "0 = 3.0² − 2 × 2.536 × Δx."
    because: v² = v_{0}² + 2aΔx, and at the farthest point v = 0.
  - do: Δx = [[9.0|5.072]] ≈ 1.77 m.
    because: Solve for Δx.
  a: about 1.77 m
  check: The trip takes 3.0 ÷ 2.536 ≈ 1.183 s at an average of 1.5 m/s, and 1.5 × 1.183 ≈ 1.77 m.
- id: physics-1/forces-and-newtons-laws/inclines-pulleys-and-coupled-systems/ladder/rung-3-a-cart-and-a-hanging-weight
  title: 'Rung 3: a cart and a hanging weight'
  q: A 1.8 kg cart stands on a level track without friction. A light string runs from it over a light pulley to a hanging 0.20 kg weight. Find the acceleration and the tension after you let go.
  steps:
  - do: 'Driving force: 0.20 × 9.8 = 1.96 N.'
    because: Along the string only the hanging weight is pulled by an outside force. The track is level, so the cart's weight does not count.
  - do: a = [[1.96|1.8 + 0.20]] = 0.98 m/s².
    because: The hanging weight must move itself and the cart.
  - do: 'Cart alone: T = 1.8 × 0.98 = 1.764 N.'
    because: The string gives the only force along the track.
  a: "0.98 m/s²\nT ≈ 1.76 N"
  check: 'Hanging weight alone: 1.96 − 1.764 = 0.196 N, and 0.20 × 0.98 = 0.196 N.'
- id: physics-1/forces-and-newtons-laws/inclines-pulleys-and-coupled-systems/ladder/rung-4-a-ramp-and-a-pulley
  title: 'Rung 4: a ramp and a pulley'
  q: A 5.0 kg cart stands on a smooth 25° ramp. A light rope runs from it up the slope, over a light pulley at the top, and down to a hanging 3.0 kg bucket. Which way does the system move, with what acceleration, and what is the tension?
  steps:
  - do: The bucket pulls with 3.0 × 9.8 = 29.4 N. The cart holds back with 5.0 × 9.8 × sin 25° ≈ 20.71 N.
    because: These are the outside forces along the rope.
  - do: "29.4 is more than 20.71, so the bucket goes down and the cart goes up. Net: 8.69 N."
    because: The larger pull wins.
  - do: a = [[8.69|8.0]] ≈ 1.086 m/s².
    because: The whole 8.0 kg moves.
  - do: 'Bucket alone: 29.4 − T = 3.0 × 1.086, so T ≈ 26.1 N.'
    because: For the bucket down is positive, and the rope pulls it up.
  a: |-
    the bucket goes down at about 1.09 m/s²
    T ≈ 26.1 N
  check: 'Cart alone: T − 20.71 = 5.0 × 1.086 = 5.43, so T ≈ 26.1 N again.'
- id: physics-1/forces-and-newtons-laws/inclines-pulleys-and-coupled-systems/ladder/rung-5-a-level-push-on-a-ramp
  title: 'Rung 5: a level push on a ramp'
  q: A 10 kg box stands on a smooth 20° ramp. A level push toward the ramp holds it still. How large is the push, and how hard does the ramp push back?
  steps:
  - do: Use level and upright axes here. The ramp's push F_{N} leans 20° away from the vertical.
    because: The box is at rest, so no axis needs to follow an acceleration, and this way only F_{N} has to be split.
  - do: 'Up and down: F_{N} cos 20° = 98, so F_{N} ≈ [[98|0.9397]] ≈ 104.3 N.'
    because: Only F_{N} has a part that points up.
  - do: 'Level: P = F_{N} sin 20° ≈ 104.3 × 0.3420 ≈ 35.7 N.'
    because: The push P cancels the level part of F_{N}.
  a: |-
    the push: about 35.7 N
    the ramp: about 104.3 N
  check: 'Along the slope: P cos 20° ≈ 33.5 N up, and mg sin 20° ≈ 33.5 N down. F_{N} is more than mg cos 20° ≈ 92.1 N because the level push presses the box into the ramp.'
```

## Flash cards

```quarry-flash
- id: physics-1/forces-and-newtons-laws/inclines-pulleys-and-coupled-systems/flash/which-part-of-the-weight-pulls
  q: Which part of the weight pulls an object down a slope tilted by θ?
  a: mg sin θ. The other part, mg cos θ, presses into the slope.
- id: physics-1/forces-and-newtons-laws/inclines-pulleys-and-coupled-systems/flash/what-is-the-acceleration-down-a
  q: What is the acceleration down a smooth 30° ramp?
  a: "4.9 m/s², because 9.8 × sin 30° = 9.8 × 0.5."
- id: physics-1/forces-and-newtons-laws/inclines-pulleys-and-coupled-systems/flash/a-bucket-on-a-rope-speeds
  q: A bucket on a rope speeds up as it goes down. Is the tension more or less than its weight?
  a: Less. The net force on the bucket must point down.
```
