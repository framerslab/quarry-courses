---
id: "033f0ec7-55df-5dec-ba3b-430fe82a19db"
slug: work-and-the-work-energy-theorem
title: Work and the work-energy theorem
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/work-energy-and-power/work-and-the-work-energy-theorem
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Work and the work-energy theorem

## In plain words

Push a cart that starts at rest on a smooth floor. The longer the stretch over which you keep up the push, the faster it goes. The net work on an object shows up as motion. Its motion can be given a number, the **kinetic energy**: half its mass times its speed squared. The **work-energy theorem** says that the two sides match exactly. Add up the work of every force on the object, and the total is the change in its kinetic energy. If the total is positive, the object ends faster than it began. If it is negative, it ends slower. If it is zero, it ends at the speed it began with. So you can find a speed from forces and distances alone, without asking how long anything took.

## Picture

```quarry-visual
kind: graph
params:
  fn: square
  a: 1
  h: 0
  k: 0
  xr:
  - 0
  - 7
  yr:
  - 0
  - 50
  points:
  - - 3
    - 9
    - "3 m/s: 9 J"
  - - 6
    - 36
    - "6 m/s: 36 J"
caption: Kinetic energy in joules against speed in m/s, for a mass of 2 kg. Twice the speed is four times the energy.
```

![The graph of y = x² for x from 0 to 7.](./assets/diagrams/work-and-the-work-energy-theorem-picture-1.svg)

## Why it works

Take a straight stretch with a constant net force. The kinematics unit gave v_{f}² − v_{i}² = 2aΔx, with i for the initial moment and f for the final one. Multiply both sides by [[1|2]]m. The left side becomes the change in [[1|2]]mv², and the right side becomes maΔx. By Newton's second law, ma is the net force along the motion, so maΔx is the net work. If the force varies or the path bends, cut the trip into short stretches, each nearly straight and with a nearly constant force. The works add up and the changes in [[1|2]]mv² add up, so the result holds for the whole trip.

## The rule

An object of mass m that moves at speed v as one piece, without spinning, has the kinetic energy K = [[1|2]]mv², in joules. Work-energy theorem: W_{net} = ΔK = K_{f} − K_{i} = [[1|2]]mv_{f}² − [[1|2]]mv_{i}². Here W_{net} is the sum of the works of all the forces on the object. K is never negative, but ΔK can be.

## How to do it

1. Mark two moments, initial and final, and write down what you know about the speed at each. "From rest" means v_{i} = 0.
2. Draw every force on the object, and find each force's work. For a constant force it is W = F · d = Fd cos θ.
3. Add the works, with their signs, to get W_{net}.
4. Set W_{net} = [[1|2]]mv_{f}² − [[1|2]]mv_{i}² and solve for the speed, force or distance you want.

## Worked example

```quarry-example
id: physics-1/work-energy-and-power/work-and-the-work-energy-theorem/example
title: Pushing off a bobsled
q: Two athletes push a 190 kg bobsled from rest along 25 m of level ice. Each pushes straight ahead with 160 N, and friction on the sled is 40 N. How fast is the sled after the 25 m?
steps:
- do: 'The pushes: 2 × 160 × 25 = +8,000 J. Friction: −40 × 25 = −1,000 J. Weight and normal force: 0 J.'
  because: The pushes point along the motion, friction points against it, and the other two are at 90° to it.
- do: W_{net} = 8,000 − 1,000 = 7,000 J.
  because: The theorem needs the work of all the forces.
- do: "7,000 = [[1|2]] × 190 × v_{f}² − 0, so v_{f}² = [[14,000|190]] ≈ 73.68."
  because: The sled starts at rest, so K_{i} = 0.
- do: v_{f} ≈ √{73.68} ≈ 8.58 m/s.
  because: A speed is not negative, so take the positive root.
a: about 8.58 m/s
check: The net force is 320 − 40 = 280 N, so a = [[280|190]] ≈ 1.474 m/s², and v² = 2 × 1.474 × 25 ≈ 73.7.
```

## The trap

Setting the work of one force equal to ΔK. The theorem adds the works of all the forces. Lift a book at a steady speed and your hand does positive work, yet K does not change, because gravity does the same amount of negative work.

## Other ways to see it

```quarry-ways
- label: As an account
  text: Think of energy as an amount kept in an account, in joules. Each force makes a deposit, makes a withdrawal or leaves the account alone. The net work is the total on the slip, and the kinetic energy is the balance. The slip tells you how much the balance changed. To know the balance itself, you must also know what it was before.
- label: With small numbers
  text: A 2 kg cart has K = v². Going from 0 to 1 m/s takes 1 J of net work. From 1 to 2 m/s takes 3 J, and from 2 to 3 m/s takes 5 J. Each extra meter per second costs more than the one before.
  visual:
    kind: fntable
    params:
      in: v (m/s)
      out: K (J)
      x:
      - "0"
      - "1"
      - "2"
      - "3"
      - "4"
      "y":
      - "0"
      - "1"
      - "4"
      - "9"
      - "16"
    caption: For 2 kg, K = [[1|2]] × 2 × v² = v².
- label: Braking from twice the speed
  text: Brake with the same force from twice the speed. The stop takes twice as long, and the average speed during it is twice as high, so the car covers 2 × 2 = 4 times the distance. The same force over four times the distance is four times the work. That is where the square comes from.
```

## Common mistakes

```quarry-counter
- wrong: An object moving to the left has a negative kinetic energy.
  why: The velocity is squared, and (−v)² = v².
  right: K is zero or positive for every motion. Only a change in K can be negative.
- wrong: Twice the kinetic energy means twice the speed.
  why: v = √{[[2K|m]]}, so twice the K gives √{2} ≈ 1.41 times the speed.
  right: Twice the speed takes four times the kinetic energy.
```

## Tips

- Force, distance and speed in the question, but no time: try the work-energy theorem first.
- Measure every speed and distance of one problem from the same place. A passenger asleep on a moving train has K = 0 as measured from the seat, and a large K as measured from the platform.

## Reminders

```quarry-remind
- skill: Motion graphs and 1D kinematics
  text: v² = v_{0}² + 2aΔx is the equation without the time. This unit writes v_{i} for v_{0} and v_{f} for v.
- skill: Work done by a constant force
  text: Along the motion the work is positive, against it negative, at a right angle zero.
```

## Practice ladder

```quarry-ladder
- id: physics-1/work-energy-and-power/work-and-the-work-energy-theorem/ladder/rung-1-small-and-fast-large-and-slow
  title: 'Rung 1: small and fast, large and slow'
  q: 'Which has more kinetic energy: a 0.060 kg tennis ball at 50 m/s or a 75 kg person walking at 1.4 m/s?'
  steps:
  - do: 'The ball: [[1|2]] × 0.060 × 50² = 0.030 × 2,500 = 75 J.'
    because: Square the speed first, then multiply by half the mass.
  - do: 'The person: [[1|2]] × 75 × 1.4² = 37.5 × 1.96 = 73.5 J.'
    because: The same formula, with the numbers of the walker.
  a: 'The ball, by a little: 75 J against 73.5 J'
  check: The person has 1,250 times the mass. The square of the ratio of the speeds is ([[50|1.4]])² ≈ 1,276, which is a little more.
- id: physics-1/work-energy-and-power/work-and-the-work-energy-theorem/ladder/rung-2-from-speeds-back-to-a-force
  title: 'Rung 2: from speeds back to a force'
  q: A 0.16 kg hockey puck slides over level ice. Its speed drops from 9.0 m/s to 6.0 m/s in 30 m. How large is the friction force, if it is constant and nothing else slows the puck?
  steps:
  - do: ΔK = [[1|2]] × 0.16 × (6.0² − 9.0²) = 0.08 × (36 − 81) = −3.6 J.
    because: Final minus initial. The puck slows down, so the change is negative.
  - do: 'Friction is the only force that does work: −f × 30 = −3.6.'
    because: Weight and normal force are at 90° to the motion.
  - do: f = [[3.6|30]] = 0.12 N.
    because: Divide both sides by −30.
  a: "0.12 N"
  check: a = [[36 − 81|2 × 30]] = −0.75 m/s², and 0.16 × 0.75 = 0.12 N.
- id: physics-1/work-energy-and-power/work-and-the-work-energy-theorem/ladder/rung-3-the-same-work-twice
  title: 'Rung 3: the same work twice'
  q: A cyclist and her bicycle, 80 kg together, roll at 5.0 m/s. Leave out the turning of the wheels. Forces do 1,000 J of net work on them, and later another 1,000 J. What is the speed after each?
  steps:
  - do: At the start K = [[1|2]] × 80 × 5.0² = 1,000 J.
    because: The work adds to the kinetic energy that is already there.
  - do: 'After the first 1,000 J: K = 2,000 J, so v² = [[2 × 2,000|80]] = 50 and v ≈ 7.07 m/s.'
    because: Solve K = [[1|2]]mv² for v² = [[2K|m]].
  - do: 'After the second: K = 3,000 J, so v² = 75 and v ≈ 8.66 m/s.'
    because: The same step again.
  a: about 7.07 m/s, then about 8.66 m/s
  check: '[[1|2]] × 80 × 7.07² ≈ 2,000 J and [[1|2]] × 80 × 8.66² ≈ 3,000 J. The speed gains 2.07 m/s the first time and only 1.59 m/s the second.'
- id: physics-1/work-energy-and-power/work-and-the-work-energy-theorem/ladder/rung-4-lifting-with-a-crane
  title: 'Rung 4: lifting with a crane'
  q: A pallet of 240 kg is already rising at 0.50 m/s when the crane's cable begins to pull on it with 2,500 N straight up. How fast does it rise 3.0 m higher?
  steps:
  - do: 'The cable: +2,500 × 3.0 = 7,500 J. Gravity: −240 × 9.8 × 3.0 = −7,056 J.'
    because: The pull is along the motion, and the weight, 2,352 N, is against it.
  - do: W_{net} = 7,500 − 7,056 = 444 J.
    because: Most of the cable's work goes against gravity.
  - do: K_{f} = [[1|2]] × 240 × 0.50² + 444 = 30 + 444 = 474 J.
    because: W_{net} = K_{f} − K_{i}, so K_{f} = K_{i} + W_{net}.
  - do: v_{f} = √{[[2 × 474|240]]} = √{3.95} ≈ 1.99 m/s.
    because: Solve K = [[1|2]]mv² for the speed.
  a: about 1.99 m/s
  check: The net force is 148 N, so a = [[148|240]] ≈ 0.617 m/s², and v² = 0.25 + 2 × 0.617 × 3.0 ≈ 3.95.
- id: physics-1/work-energy-and-power/work-and-the-work-energy-theorem/ladder/rung-5-a-force-from-the-side
  title: 'Rung 5: a force from the side'
  q: A 0.50 kg puck glides east over smooth ice at 4.0 m/s. A steady wind then pushes it north with 0.60 N. By the time it is 8.0 m farther east, it has drifted 2.4 m north. How fast is it moving?
  steps:
  - do: 'The wind''s work: 0 × 8.0 + 0.60 × 2.4 = 1.44 J.'
    because: The force has only a north component, so only the northward part of the displacement counts.
  - do: K_{f} = [[1|2]] × 0.50 × 4.0² + 1.44 = 4.0 + 1.44 = 5.44 J.
    because: Nothing else does work on level, smooth ice.
  - do: v_{f} = √{[[2 × 5.44|0.50]]} = √{21.76} ≈ 4.66 m/s.
    because: K gives the speed and not its direction.
  a: about 4.66 m/s
  check: The crossing takes [[8.0|4.0]] = 2.0 s. The wind gives 1.2 m/s² northward, so v_{y} = 2.4 m/s after a drift of [[1|2]] × 1.2 × 2.0² = 2.4 m, and √{4.0² + 2.4²} = √{21.76}.
```

## Flash cards

```quarry-flash
- id: physics-1/work-energy-and-power/work-and-the-work-energy-theorem/flash/what-does-the-work-energy-theorem-say
  q: What does the work-energy theorem say?
  a: 'The net work done on an object equals the change in its kinetic energy: W_{net} = K_{f} − K_{i}.'
- id: physics-1/work-energy-and-power/work-and-the-work-energy-theorem/flash/an-object-slows-to-half-its
  q: An object slows to half its speed. What happens to its kinetic energy?
  a: It falls to one quarter, because K grows with the square of the speed.
- id: physics-1/work-energy-and-power/work-and-the-work-energy-theorem/flash/the-net-work-over-a-trip
  q: The net work over a trip is 0. What do you know about the speed?
  a: It is the same at the end as at the start. In between it may have changed.
```
