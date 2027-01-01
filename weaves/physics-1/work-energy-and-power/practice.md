---
id: aef502b7-7175-547e-8526-2eb63eed9631
slug: practice
title: 'Work, energy, and power: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/work-energy-and-power
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Work, energy, and power: practice

## Worked examples

```quarry-examples
- id: physics-1/work-energy-and-power/example/a-soft-landing
  title: A soft landing
  q: An 8.0 kg crate falls from rest through 1.5 m onto a foam block and sinks 0.25 m into it before it stops. How large is the average force of the foam on the crate along these 0.25 m? Leave out air resistance.
  steps:
  - do: From the release to the stop the crate goes down 1.5 + 0.25 = 1.75 m. Gravity's work is 8.0 × 9.8 × 1.75 = 137.2 J.
    because: Gravity goes on working while the crate sinks into the foam.
  - do: 'The net work is 0: 137.2 − F × 0.25 = 0.'
    because: The crate is at rest at both moments, so ΔK = 0. The foam pushes up, against the motion, and only along the last 0.25 m.
  - do: F = [[137.2|0.25]] ≈ 549 N.
    because: Divide both sides by 0.25 m.
  a: about 549 N, seven times the weight of the crate
  check: At the foam K = 8.0 × 9.8 × 1.5 = 117.6 J. In the foam the net upward force is 549 − 78.4 ≈ 470 N, and 470 × 0.25 ≈ 117.6 J takes all of it away.
- id: physics-1/work-energy-and-power/example/let-go-on-a-spring
  title: Let go on a spring
  q: A 0.80 kg bag is hooked onto a relaxed hanging spring with k = 98 N/m and let go from rest. How far does it drop before it turns back, and how fast is it halfway down?
  steps:
  - do: K_{i} + U_{i} = 0.
    because: Take y = 0 at the release. The bag is at rest and the spring is relaxed.
  - do: 'At the turn: 0 = −mgx + [[1|2]]kx², so x = [[2mg|k]] = [[15.68|98]] = 0.16 m.'
    because: K = 0 there, the bag is x lower and the spring is stretched by x. Divide by x, since x = 0 is the start.
  - do: 'Halfway, x = 0.08 m: K = 0.80 × 9.8 × 0.08 − [[1|2]] × 98 × 0.08² = 0.6272 − 0.3136 = 0.3136 J.'
    because: K = −U_{g} − U_{s}, since the sum is 0.
  - do: v = √{[[2 × 0.3136|0.80]]} = √{0.784} ≈ 0.885 m/s.
    because: Solve K = [[1|2]]mv².
  a: "0.16 m\nabout 0.885 m/s halfway"
  check: At 0.16 m the spring holds [[1|2]] × 98 × 0.16² = 1.2544 J, and gravity has given 0.80 × 9.8 × 0.16 = 1.2544 J, so K is 0 there. Halfway down, [[1|2]] × 0.80 × 0.885² ≈ 0.313 J, as found.
- id: physics-1/work-energy-and-power/example/a-bus-that-charges-its-battery
  title: A bus that charges its battery
  q: An electric bus of 12,000 kg goes down an even hill road 700 m long that drops 35 m, at a steady 14 m/s. Air and tires hold it back with 1,200 N. The motor, running as a generator, holds it back too, and 60% of the energy it takes from the bus reaches the battery. How much energy reaches the battery, and at what average power?
  steps:
  - do: U_{g} falls by 12,000 × 9.8 × 35 = 4,116,000 J, and ΔK = 0.
    because: The speed is steady, so all of this must go somewhere else.
  - do: Air and tires take 1,200 × 700 = 840,000 J.
    because: Force times the length of the path.
  - do: 'The motor takes the rest: 4,116,000 − 840,000 = 3,276,000 J. The battery gets 0.60 × 3,276,000 = 1,965,600 J.'
    because: The energies must balance, and the efficiency is 0.60.
  - do: The trip lasts [[700|14]] = 50 s, so P = [[1,965,600|50]] ≈ 39,300 W.
    because: Average power is energy divided by time.
  a: |-
    about 1,970,000 J, or 0.55 kWh
    about 39.3 kW
  check: Along the road the weight has the part 117,600 × [[35|700]] = 5,880 N, so the motor holds back with 4,680 N. Then 4,680 × 14 = 65,520 W, and 60% of that is about 39,300 W.
- id: physics-1/work-energy-and-power/example/half-the-speed
  title: Half the speed
  q: A ball thrown straight up rises 8.0 m above the hand. How high is it when it moves at half of its first speed? Leave out air resistance.
  steps:
  - do: At half the speed, K is one quarter of what it was at the hand.
    because: K grows with the square of the speed, and ([[1|2]])² = [[1|4]].
  - do: So three quarters of the energy is in U_{g} there.
    because: K + U_{g} stays the same, and at the hand it was all K.
  - do: At the top all of it is in U_{g}, at 8.0 m. Three quarters of it is at [[3|4]] × 8.0 = 6.0 m.
    because: U_{g} = mgy grows in step with the height.
  a: "6.0 m above the hand"
  check: v_{i}² = 2 × 9.8 × 8.0 = 156.8. At 6.0 m, v² = 156.8 − 117.6 = 39.2, which is one quarter of 156.8.
```

## Traps

```quarry-traps
- Multiplying a force by a distance without the cosine of the angle between them.
- Setting the work of one force equal to ΔK, when the theorem needs the work of all of them.
- Taking the last pull of a spring times the whole stretch, kx × x, in place of [[1|2]]kx².
- Writing [[1|2]]k(x_{f} − x_{i})² for the change in a spring's energy. Square first, then subtract.
- Counting gravity both as a potential energy and as a work in the same equation.
- Using the displacement in place of the length of the path for the work of friction.
- Multiplying the output by the efficiency to get the input. The input is the output divided by the efficiency.
```

## Quick checks

```quarry-quick
- id: physics-1/work-energy-and-power/quick/you-carry-a-90-n-suitcase
  q: You carry a 90 N suitcase 20 m along a level hall at a steady speed. How much work does your upward pull do on it?
  a: "0 J, because the pull is at a right angle to the motion."
- id: physics-1/work-energy-and-power/quick/a-0-50-kg-ball-speeds-up
  q: A 0.50 kg ball speeds up from 2 m/s to 6 m/s. How much net work was done on it?
  a: "8 J, because [[1|2]] × 0.50 × (36 − 4) = 8."
- id: physics-1/work-energy-and-power/quick/a-pull-along-the-motion-climbs
  q: A pull along the motion climbs in a straight line from 10 N to 30 N over 5 m. How much work does it do?
  a: "100 J: the average of 10 N and 30 N is 20 N, and 20 × 5 = 100."
- id: physics-1/work-energy-and-power/quick/a-5-kg-bag-is-raised
  q: A 5 kg bag is raised 3 m and then lowered 1 m. How much work does gravity do on it in all?
  a: −98 J, because the bag ends 2 m higher, and −5 × 9.8 × 2 = −98.
- id: physics-1/work-energy-and-power/quick/u-falls-steadily-by-6-j
  q: U falls steadily by 6 J for every 2 m to the right. What is the force?
  a: "3 N to the right. The slope is −3 J/m, and the force is the slope with its sign changed."
- id: physics-1/work-energy-and-power/quick/a-cart-on-a-smooth-track
  q: A cart on a smooth track has K = 50 J and U = 30 J. A little later U = 65 J. What is K then?
  a: "15 J, because K + U stays at 80 J."
- id: physics-1/work-energy-and-power/quick/a-box-with-90-j-of
  q: A box with 90 J of kinetic energy slides onto a rough level floor, where friction is 15 N. How far does it slide?
  a: "6 m, because friction takes 15 J from each meter."
- id: physics-1/work-energy-and-power/quick/a-motor-takes-in-800-w
  q: A motor takes in 800 W and delivers 600 W. What is its efficiency, and how much energy does it waste in 10 s?
  a: "75%, because [[600|800]] = 0.75. It wastes 200 W, which is 2,000 J in 10 s."
```
