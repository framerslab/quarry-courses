---
id: fc47c938-4597-5af4-899c-2f30accbcdd0
slug: practice
title: 'Momentum and collisions: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/momentum-and-collisions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Momentum and collisions: practice

## Worked examples

```quarry-examples
- id: physics-1/momentum-and-collisions/example/sand-into-a-bucket
  title: Sand into a bucket
  q: A bucket stands on a scale that is set to 0 with the empty bucket on it. A steady stream of sand, 0.80 kg each second, falls straight down into it, arrives at 3.5 m/s and comes to rest without bouncing. What force does the scale show at the moment when 5.0 kg of sand lies in the bucket? Use g = 9.8 m/s².
  steps:
  - do: The sand at rest weighs 5.0 × 9.8 = 49 N.
    because: The scale must hold up what is already in the bucket.
  - do: In each second 0.80 kg of sand loses 0.80 × 3.5 = 2.8 kg·m/s.
    because: Each grain arrives with a momentum and ends with none.
  - do: That takes 2.8 kg·m/s per second, a force of 2.8 N.
    because: Force is the change in momentum divided by the time.
  - do: 'Together: 49 + 2.8 = 51.8 N.'
    because: 'The scale does both jobs at once: it holds the sand that lies there and stops the sand that lands.'
  a: "51.8 N"
  check: 'Take the weight off the reading: 51.8 − 49 = 2.8 N is left for stopping the stream. At 3.5 m/s that stops 2.8 ÷ 3.5 = 0.80 kg each second, as given.'
- id: physics-1/momentum-and-collisions/example/a-hit-and-then-a-slide
  title: A hit, and then a slide
  q: A 0.60 kg box slides across a level floor and hits a 0.90 kg box at rest. The two hook together and slide 0.90 m before they stop. The coefficient of kinetic friction is 0.25, and g = 9.8 m/s². How fast was the first box right before the hit?
  steps:
  - do: 'The slide: [[1|2]]mv² = μ_{k}mg × 0.90, so v = √{2 × 0.25 × 9.8 × 0.90} = √{4.41} = 2.1 m/s.'
    because: Friction, μ_{k}mg on a level floor, takes away all the kinetic energy over the 0.90 m. The mass cancels.
  - do: 'The hit: 0.60v_{0} = 1.50 × 2.1 = 3.15, so v_{0} = 5.25 m/s.'
    because: Momentum is conserved across the short contact, and the joined mass is 1.50 kg.
  a: "5.25 m/s"
  check: The hit leaves [[1|2]] × 1.50 × 2.1² ≈ 3.31 J of [[1|2]] × 0.60 × 5.25² ≈ 8.27 J, a share of 0.40. That is the first box's share of the total mass, [[0.60|1.50]], as K = [[p²|2m]] says it must be.
- id: physics-1/momentum-and-collisions/example/a-cart-in-the-middle
  title: A cart in the middle
  q: A 1.0 kg cart at 6.0 m/s is used to set a 4.0 kg cart moving. All collisions are elastic and along one line. How fast does the 4.0 kg cart move (a) if it is hit directly, and (b) if a 2.0 kg cart stands at rest between the two and passes the hit on?
  steps:
  - do: (a) v = [[2 × 1.0|1.0 + 4.0]] × 6.0 = 2.4 m/s.
    because: The target is at rest, so v_{2f} = [[2m_{1}|m_{1} + m_{2}]]v_{1i}.
  - do: '(b) The middle cart: v = [[2 × 1.0|1.0 + 2.0]] × 6.0 = 4.0 m/s.'
    because: It is the target of the first collision.
  - do: 'The last cart: v = [[2 × 2.0|2.0 + 4.0]] × 4.0 ≈ 2.67 m/s.'
    because: Now the middle cart is the one that comes in, at 4.0 m/s.
  a: |-
    (a) 2.4 m/s
    (b) about 2.67 m/s, faster than without the cart in the middle
  check: The gap rule holds each time. (a) The first cart leaves at [[1.0 − 4.0|5.0]] × 6.0 = −3.6 m/s, and 2.4 − (−3.6) = 6.0. (b) They leave at −2.0 and 4.0 m/s, 6.0 apart, and then at −1.33 and 2.67 m/s, 4.0 apart.
- id: physics-1/momentum-and-collisions/example/two-sacks-one-throw-or-two
  title: Two sacks, one throw or two
  q: You sit at rest on a sled on perfectly slick ice. You, the sled and two sacks of 10 kg each come to 100 kg. A throw sends a sack straight backward at 5.0 m/s, measured from the sled after the throw. How fast do you end up (a) if both sacks go in one throw, and (b) if they go one after the other?
  steps:
  - do: (a) Let the sled leave at V. The sacks then move at V − 5.0, and 80V + 20(V − 5.0) = 0.
    because: The total momentum was 0. The speed of 5.0 m/s is measured from the sled, so seen from the ground it is less.
  - do: "100V = 100, so V = 1.0 m/s."
    because: Collect the terms with V.
  - do: '(b) First sack: 90V + 10(V − 5.0) = 0, so V = 0.50 m/s.'
    because: The second sack is on board and has to be moved too.
  - do: 'Second sack: 80V + 10(V − 5.0) = 90 × 0.50, so 90V = 95 and V ≈ 1.06 m/s.'
    because: The 90 kg already move at 0.50 m/s, and that total is kept.
  a: |-
    (a) 1.0 m/s
    (b) about 1.06 m/s
  check: 'Add the momenta seen from the ground. (a) 80 × 1.0 + 20 × (1.0 − 5.0) = 80 − 80 = 0. (b) The sled has 80 × 1.0556 ≈ 84.4, the first sack −10 × 4.5 = −45 and the second −10 × 3.944 ≈ −39.4, which add up to 0. Sacks thrown in ever smaller portions would come close to a rocket: 5.0 × ln([[100|80]]) ≈ 1.12 m/s.'
```

## Traps

```quarry-traps
- Subtracting speeds in place of signed velocities when a thing bounces back.
- Calling the impulse smaller because a landing is soft. If both landings begin with the same momentum and end at rest, the change in momentum is the same, and the average net force is smaller because the time is longer.
- Using conservation of momentum over a long skid, where friction from outside has time to change the total.
- Using conservation of kinetic energy across a collision that nobody called elastic.
- Adding the sizes of momenta that point in different directions.
- Averaging positions without the masses when you look for the center of mass.
- Putting the mass of the fuel, and not the mass that is left, under the line in the rocket equation.
```

## Quick checks

```quarry-quick
- id: physics-1/momentum-and-collisions/quick/a-0-50-kg-ball-moving
  q: A 0.50 kg ball moving at +6 m/s is struck and leaves at −8 m/s. What impulse did it receive?
  a: −7 N·s, because 0.50 × (−8 − 6) = −7.
- id: physics-1/momentum-and-collisions/quick/two-people-in-two-boats-pull
  q: Two people in two boats, at rest on calm water, pull on the ends of one light rope. Count each person with the boat, and leave out the drag of the water. Which boat gains the momentum of larger size?
  a: Neither. The pulls are equal and opposite and last equally long, so the momenta have equal size. The lighter boat gains more speed.
- id: physics-1/momentum-and-collisions/quick/two-carts-with-momenta-of-7
  q: Two carts with momenta of +7 and −7 kg·m/s collide and stick. How do they move afterward?
  a: They stand still, because the total momentum is 0. This is the one case in which sticking loses all the kinetic energy.
- id: physics-1/momentum-and-collisions/quick/two-balls-meet-at-5-m
  q: Two balls meet at 5 m/s along a line and part at 3 m/s. Which kind of collision was it?
  a: Inelastic. In an elastic one they would part at 5 m/s, and in a completely inelastic one they would not part.
- id: physics-1/momentum-and-collisions/quick/a-1-kg-lump-sliding-east
  q: A 1 kg lump sliding east at 3 m/s and a 1 kg lump sliding north at 4 m/s stick together. How fast do they move?
  a: "2.5 m/s, because the total momentum is √{3² + 4²} = 5 kg·m/s and the total mass is 2 kg."
- id: physics-1/momentum-and-collisions/quick/a-4-kg-weight-hangs-at
  q: A 4 kg weight hangs at the 1 m mark of a light rod and a 1 kg weight at the 6 m mark. Where is their center of mass?
  a: At 2 m, because (4 × 1 + 1 × 6) ÷ 5 = 2.
- id: physics-1/momentum-and-collisions/quick/an-engine-with-an-exhaust-speed
  q: An engine with an exhaust speed of 3,000 m/s must give a thrust of 9,000 N. What burn rate does it need?
  a: "3 kg/s, because 9,000 ÷ 3,000 = 3."
- id: physics-1/momentum-and-collisions/quick/a-craft-goes-from-1-000
  q: A craft goes from 1,000 kg to 500 kg in one burn and from 500 kg to 250 kg in the next, with the same exhaust speed. Which burn adds more speed?
  a: They add the same, because the mass ratio is 2 both times. The second does it with half the fuel.
```
