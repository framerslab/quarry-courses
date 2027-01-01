---
id: "25a4af92-c768-5c06-aad0-b6cf57638331"
slug: banked-curves-and-vertical-circles
title: Banked curves and vertical circles
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/forces-and-newtons-laws/banked-curves-and-vertical-circles
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Banked curves and vertical circles

## In plain words

Tilt a road toward the inside of a bend, and the road itself helps to turn the car. On a flat bend the road pushes straight up, and only the grip of the tires pulls the car around. A road that rises toward the outside leans its push inward, so part of that push points to the center. Such a road is called a **banked curve**. At one speed the lean alone is enough, even on ice. A vertical circle adds another twist, because gravity points down all the way around. At the bottom of a dip, the seat must hold you up and also bend your path upward, so it presses harder. On top of a hill it presses less, and you feel light.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 0
    - -2
    - 4
    - "N"
  - - 0
    - 0
    - 0
    - -4
    - mg
  - - 0
    - 0
    - -2
    - 0
    - net
  guides:
  - - 0
    - 0
    - 3.4
    - 1.7
  - - -2
    - 4
    - -2
    - 0
  angle: []
caption: A car on a bank, seen from behind, with the center of the bend to the left. The road (dashed) rises to the right, so its push N leans left. N and mg together leave a level net force.
```

![N from (0, 0) to (−2, 4). mg from (0, 0) to (0, −4). net from (0, 0) to (−2, 0). Dashed guides: (0, 0) to (3.4, 1.7); (−2, 4) to (−2, 0).](./assets/diagrams/banked-curves-and-vertical-circles-picture-1.svg)

## Why it works

On a bank the acceleration is level, toward the center of the bend, not down the slope. So keep the axes level and upright. Up and down nothing accelerates: F_{N} cos θ = mg. Toward the center: F_{N} sin θ = [[mv²|r]]. Divide, and tan θ = [[v²|rg]], with no mass in it. On a vertical circle the speed usually changes on the way around. Even so, [[v²|r]] with the speed of the moment is the inward part of the acceleration. A change of speed only adds a part along the path. So at the top and at the bottom, the inward forces minus the outward ones are [[mv²|r]].

## The rule

Banked curve without friction: tan θ = [[v²|rg]], with the tilt θ and the radius r of the level circle. Vertical circle of radius r, with the speed v at that point, and with only the weight and the push F_{N} of the surface acting. At the bottom: F_{N} − mg = [[mv²|r]]. At the top, on the inside of a loop: F_{N} + mg = [[mv²|r]]. On top of a hill: mg − F_{N} = [[mv²|r]]. A surface cannot pull, so F_{N} cannot be negative. Hence the inside of a loop needs v ≥ √{gr} at the top, and a car stays on a hilltop only while v ≤ √{gr}.

## How to do it

1. Say where the center of the circle is: to the side on a bank, above you at the bottom of a dip, below you at a top.
2. Draw the real forces and point one axis at the center. On a bank keep the axes level and upright, so that the acceleration does not have to be split.
3. Inward forces minus outward forces equal [[mv²|r]]. On a bank, add the vertical equation with a = 0.
4. Solve for F_{N}, v or θ.
5. If F_{N} comes out negative, the surface would have to pull. At that speed the object cannot be in contact at that point.

## Table

```quarry-table
head:
- Place
- Toward the center
- Away from the center
- Contact is lost
rows:
- - bottom of a dip or a loop
  - F_{N}
  - mg
  - never
- - top of a loop, inside
  - F_{N} and mg
  - nothing
  - when v is below √{gr}
- - top of a hill
  - mg
  - F_{N}
  - when v is above √{gr}
```

## Worked example

```quarry-example
id: physics-1/forces-and-newtons-laws/banked-curves-and-vertical-circles/example
title: A bend on an ice track
q: A bend on an ice track has a radius of 25 m. Sleds are to take it at 12 m/s with no help from friction. At what angle must the ice be banked?
steps:
- do: 'Up and down: F_{N} cos θ = mg.'
  because: The sled stays at one height, and the only forces are its weight and the push of the ice.
- do: 'Toward the center: F_{N} sin θ = [[mv²|r]].'
  because: The leaning push has a level part, and it is the whole force toward the center.
- do: tan θ = [[v²|rg]] = [[144|25 × 9.8]] = [[144|245]] ≈ 0.588.
  because: Divide the second equation by the first. F_{N} and m drop out.
- do: θ ≈ 30.4°.
  because: The angle between 0° and 90° whose tangent is 0.588.
a: about 30.4°
check: The level acceleration that the bank gives is g tan θ ≈ 9.8 × 0.588 ≈ 5.76 m/s², and the bend needs [[12²|25]] = 5.76 m/s².
```

## The trap

Tilting the axes along a banked road and writing F_{N} = mg cos θ, as for a cart on a ramp. The cart speeds up along the slope. The car on the bank accelerates level, toward the center. Without friction, its vertical equation gives F_{N} = [[mg|cos θ]], which is more than the weight.

## Other ways to see it

```quarry-ways
- label: As a marble in a bowl
  text: Think of a marble that circles steadily inside a round, slippery bowl, with its rubbing and its spin too small to matter. On a low circle, where the wall is nearly flat, it has to go slowly. On a high circle, where the wall is steeper and its push leans more toward the middle, it has to go fast. For each tilt of the wall there is one speed that keeps the marble at its height.
- label: As what a scale in the seat would show
  text: Drive at 14 m/s over a road with a dip, a level stretch and a hill, both curves with a radius of 50 m. Here [[v²|r]] is 3.92 m/s², or 0.4 of g. In the dip it adds to what the seat must do, and on the hill it takes away.
  visual:
    kind: value_rows
    params:
      headings:
      - Place
      - Seat's push
      rows:
      - - bottom of dip
        - "1.4 × mg"
      - - level road
        - "1.0 × mg"
      - - top of hill
        - "0.6 × mg"
      focus:
      - 1
    caption: The push of the seat at 14 m/s, compared with your weight mg.
```

## Common mistakes

```quarry-counter
- wrong: At the top of a loop taken at v = √{gr}, no force acts on the rider.
  why: The push of the seat is 0 there, but the weight still acts and bends the path.
  right: The net force is mg, toward the center. The rider feels weightless because nothing presses.
- wrong: A heavy truck needs a steeper bank than a car at the same speed.
  why: Weight, normal force and the force needed for the turn all grow in step with the mass.
  right: In tan θ = [[v²|rg]] there is no mass. One bank serves both.
```

## Tips

- Test the bank formula at v = 0: tan θ = 0, a flat road, as it should be.
- Inside a loop you can fall off by going too slowly. On a hilltop you take off by going too fast.

## Reminders

```quarry-remind
- skill: Uniform circular motion and turns
  text: The net force toward the center is [[mv²|r]], and it is always supplied by real forces.
- skill: The tangent
  text: '[[sin θ|cos θ]] = tan θ. That is why dividing the two equations leaves tan θ.'
```

## Practice ladder

```quarry-ladder
- id: physics-1/forces-and-newtons-laws/banked-curves-and-vertical-circles/ladder/rung-1-the-speed-that-suits-a-bank
  title: 'Rung 1: the speed that suits a bank'
  q: A bend with a radius of 80 m is banked at 14°. At what speed does a car need no sideways grip at all?
  steps:
  - do: v² = rg tan θ = 80 × 9.8 × tan 14° ≈ 784 × 0.2493 ≈ 195.5.
    because: Solve tan θ = [[v²|rg]] for v².
  - do: v ≈ 14.0 m/s.
    because: Take the positive root.
  a: about 14.0 m/s, or 50 km/h
  check: '[[195.5|80]] ≈ 2.44 m/s², and g tan 14° ≈ 2.44 m/s².'
- id: physics-1/forces-and-newtons-laws/banked-curves-and-vertical-circles/ladder/rung-2-the-lowest-point-of-a-swing
  title: 'Rung 2: the lowest point of a swing'
  q: A 30 kg child on a swing moves on a circle of radius 2.5 m and passes the lowest point at 3.5 m/s. How hard does the seat push up on the child there?
  steps:
  - do: '[[v²|r]] = [[12.25|2.5]] = 4.9 m/s², upward.'
    because: At the lowest point the center is straight above.
  - do: F_{N} − 30 × 9.8 = 30 × 4.9.
    because: The seat pushes toward the center and the weight points away from it.
  - do: F_{N} = 294 + 147 = 441 N.
    because: Solve for F_{N}.
  a: "441 N"
  check: "4.9 is half of 9.8, so the push must be one and a half times the weight: 1.5 × 294 = 441 N."
- id: physics-1/forces-and-newtons-laws/banked-curves-and-vertical-circles/ladder/rung-3-over-the-top-of-a-hill
  title: 'Rung 3: over the top of a hill'
  q: The top of a hill is a circle with a radius of 50 m. A 1,000 kg car crosses it at 14 m/s. How hard does the road push on the car there? At what speed would the car lose contact?
  steps:
  - do: '[[v²|r]] = [[196|50]] = 3.92 m/s², downward.'
    because: On top of a hill the center is below.
  - do: "1,000 × 9.8 − F_{N} = 1,000 × 3.92, so F_{N} = 5,880 N."
    because: The weight points to the center and the road's push points away from it.
  - do: 'Contact is on the point of being lost when F_{N} = 0: v = √{gr} = √{490} ≈ 22.1 m/s.'
    because: Then the whole weight is used up in bending the path. Any faster, and the path of the car would be flatter than the hill.
  a: "5,880 N\nabout 22.1 m/s"
  check: '[[5,880|9,800]] = 0.6. The road carries 0.6 of the weight, as in the picture above.'
- id: physics-1/forces-and-newtons-laws/banked-curves-and-vertical-circles/ladder/rung-4-a-bucket-swung-overhead
  title: 'Rung 4: a bucket swung overhead'
  q: You swing a bucket with 3.0 kg of water in a vertical circle. Treat the water as one small body that moves with the bucket on a circle of radius 0.90 m. What is the least speed at the top that keeps the water in? How hard does the bucket push on the water there at 4.0 m/s?
  steps:
  - do: 'Least speed: v = √{gr} = √{9.8 × 0.90} = √{8.82} ≈ 2.97 m/s.'
    because: At that speed gravity alone bends the path of the water, and the bucket pushes with 0.
  - do: 'At 4.0 m/s: F_{N} + 3.0 × 9.8 = [[3.0 × 16|0.90]] ≈ 53.3 N.'
    because: At the top the weight and the push of the bucket's bottom both point down, to the center.
  - do: F_{N} ≈ 53.3 − 29.4 = 23.9 N.
    because: Solve for F_{N}.
  a: |-
    about 2.97 m/s
    about 23.9 N, downward
  check: '[[16|0.90]] ≈ 17.8 m/s² is 8.0 m/s² more than g, and 3.0 × 8.0 ≈ 24 N.'
- id: physics-1/forces-and-newtons-laws/banked-curves-and-vertical-circles/ladder/rung-5-a-bank-with-friction
  title: 'Rung 5: a bank with friction'
  q: The bend of rung 1, with a radius of 80 m and a bank of 14°, has μ_{s} = 0.30. What is the largest speed at which a car does not slide outward?
  steps:
  - do: Friction is at its limit, 0.30F_{N}, and points down the slope.
    because: Above 14.0 m/s the car would slide up the bank, and friction points against that.
  - do: 'Up and down: F_{N}(cos 14° − 0.30 sin 14°) = mg, so 0.8977F_{N} ≈ mg.'
    because: The down-slope friction has a small part that points down.
  - do: 'Toward the center: F_{N}(sin 14° + 0.30 cos 14°) = [[mv²|r]], so 0.5330F_{N} ≈ [[mv²|r]].'
    because: The rest of the friction points inward and helps to turn the car.
  - do: '[[v²|rg]] ≈ [[0.5330|0.8977]] ≈ 0.5937, so v² ≈ 0.5937 × 784 ≈ 465.5 and v ≈ 21.6 m/s.'
    because: Divide the second equation by the first.
  a: about 21.6 m/s, or 78 km/h
  check: Take m = 1 kg. F_{N} ≈ [[9.8|0.8977]] ≈ 10.92 N. Toward the center, F_{N} gives 10.92 sin 14° ≈ 2.64 N and friction gives 0.30 × 10.92 × cos 14° ≈ 3.18 N, 5.82 N together. The turn needs [[465.5|80]] ≈ 5.82 N, the same.
```

## Flash cards

```quarry-flash
- id: physics-1/forces-and-newtons-laws/banked-curves-and-vertical-circles/flash/you-pass-the-bottom-of-a
  q: You pass the bottom of a dip. Is the push of the seat more or less than your weight?
  a: More. It must cancel your weight and also bend your path upward.
- id: physics-1/forces-and-newtons-laws/banked-curves-and-vertical-circles/flash/on-an-icy-bank-a-sled
  q: On a bank so icy that friction is too small to matter, a sled moves more slowly than the speed the bank is made for. Which way does it slide?
  a: Down the bank, toward the inside of the bend.
- id: physics-1/forces-and-newtons-laws/banked-curves-and-vertical-circles/flash/a-small-cart-runs-around-the
  q: A small cart runs around the inside of a loop of radius 5 m. What is the least speed at the top?
  a: "7 m/s, because √{9.8 × 5} = √{49} = 7."
```
