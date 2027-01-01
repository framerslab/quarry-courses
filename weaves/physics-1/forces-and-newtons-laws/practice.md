---
id: "64613e92-ebed-58d0-b253-7599104710a9"
slug: practice
title: 'Forces and Newton''s laws: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/forces-and-newtons-laws
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Forces and Newton's laws: practice

## Worked examples

```quarry-examples
- id: physics-1/forces-and-newtons-laws/example/a-lantern-between-two-trees
  title: A lantern between two trees
  q: A 1.2 kg lantern hangs from the middle of a light cord strung between two trees. On each side the cord rises at 10° from the horizontal to its tree. What is the tension in the cord?
  steps:
  - do: 'Three forces act on the point where it hangs: the weight 1.2 × 9.8 = 11.76 N, and a pull T along each half of the cord.'
    because: The two halves are alike, so their tensions are equal and their level parts cancel.
  - do: 'Up and down: 2T sin 10° − 11.76 = 0.'
    because: Each half pulls up with T sin 10°, since the angle is measured from the horizontal.
  - do: T ≈ [[11.76|2 × 0.1736]] ≈ 33.9 N.
    because: sin 10° ≈ 0.1736.
  a: about 33.9 N in each half
  check: Each half must carry half the weight, 5.88 N, and 33.86 × 0.1736 ≈ 5.88 N. The tension is almost three times the weight, because the cord is so flat.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 3.33
        - 0.59
        - T
      - - 0
        - 0
        - -3.33
        - 0.59
        - T
      - - 0
        - 0
        - 0
        - -1.18
        - mg
      guides: []
      angle: []
    caption: The two pulls T and the weight mg, 10 N to a square.
- id: physics-1/forces-and-newtons-laws/example/a-sled-on-a-slanted-rope
  title: A sled on a slanted rope
  q: You pull a loaded 32 kg sled over level snow with 95 N, on a rope that rises at 30° from the horizontal. The coefficient of kinetic friction is 0.10. What is the acceleration while the sled slides?
  steps:
  - do: The pull has a forward part 95 cos 30° ≈ 82.3 N and an upward part 95 sin 30° = 47.5 N.
    because: Level and upright axes fit, since the sled moves along level ground.
  - do: F_{N} = 32 × 9.8 − 47.5 = 266.1 N.
    because: The rope carries a part of the weight, so the snow carries less than mg.
  - do: f_{k} = 0.10 × 266.1 ≈ 26.6 N.
    because: Kinetic friction goes with the normal force.
  - do: a = [[82.3 − 26.6|32]] ≈ 1.74 m/s².
    because: ΣF = ma along the ground.
  a: about 1.74 m/s² forward
  check: "32 × 1.74 ≈ 55.7 N to speed the sled up and 26.6 N against friction make 82.3 N, the forward part of the pull."
- id: physics-1/forces-and-newtons-laws/example/two-carts-over-a-ridge
  title: Two carts over a ridge
  q: Two carts stand on the two sides of a ridge, joined by a light rope over a light pulley at the top. The 3.0 kg cart is on a smooth 30° slope and the 4.0 kg cart on a smooth 40° slope. Which way do they go, with what acceleration, and what is the tension?
  steps:
  - do: 'Pulls along the rope: 4.0 × 9.8 × sin 40° ≈ 25.2 N on one side and 3.0 × 9.8 × sin 30° = 14.7 N on the other.'
    because: The part mg sin θ of each weight acts along the rope. The tension does too, but it drops out when both carts are taken together.
  - do: The 4.0 kg cart goes down. a = [[25.2 − 14.7|7.0]] = 1.50 m/s².
    because: The larger pull wins, and both carts are moved.
  - do: 'The 3.0 kg cart alone: T − 14.7 = 3.0 × 1.50, so T = 19.2 N.'
    because: It is pulled up its slope by the rope and down it by its own weight.
  a: |-
    The 4.0 kg cart goes down its slope at about 1.50 m/s².
    T ≈ 19.2 N
  check: 'The 4.0 kg cart alone: 25.2 − 19.2 = 6.0 N, and 4.0 × 1.50 = 6.0 N.'
- id: physics-1/forces-and-newtons-laws/example/coasting-down-a-long-hill
  title: Coasting down a long hill
  q: A cyclist and a bicycle, 84 kg together, coast down a long, straight 4.0° hill without pedaling or braking. Take C_{d} = 0.90, A = 0.50 m² and ρ = 1.2 kg/m³, and leave out friction in the wheels. The air is still. What steady speed do they approach?
  steps:
  - do: 'Pull along the hill: 84 × 9.8 × sin 4.0° ≈ 57.4 N.'
    because: Only the part mg sin θ of the weight drives them. The road holds up the rest.
  - do: 'Drag: [[1|2]] × 1.2 × 0.90 × 0.50 × v² = 0.27v².'
    because: Everything but the speed is known.
  - do: "0.27v² = 57.4, so v² ≈ 212.6 and v ≈ 14.6 m/s."
    because: At the steady speed the net force along the hill is 0.
  a: about 14.6 m/s
  check: 'Drag at 14.6 m/s: 0.27 × 213.2 ≈ 57.6 N, the pull along the hill within the rounding.'
```

## Traps

```quarry-traps
- Drawing a force that nothing gives, such as a "force of motion", or drawing ma as an arrow.
- Taking the weight of an object and the normal force on it for third-law partners. Both act on the same object.
- Writing F_{N} = mg in an accelerating elevator, on a ramp or under a slanted pull.
- Taking the weight of a hanging body for the tension while the body accelerates.
- Using μ_{s}F_{N} as the friction on something at rest that needs less to hold it.
- Adding a separate centripetal force, or an outward one, to the real forces on a bend.
- Tilting the axes along a banked curve and forgetting that the level acceleration then has a part along each of them.
```

## Quick checks

```quarry-quick
- id: physics-1/forces-and-newtons-laws/quick/a-kicked-ball-flies-through-the
  q: A kicked ball flies through the air. Which forces act on it, with drag left out?
  a: Only its weight. The foot pushed only while it touched the ball.
- id: physics-1/forces-and-newtons-laws/quick/a-65-kg-person-stands-in
  q: A 65 kg person stands in an elevator that starts downward at 0.80 m/s². How hard does the floor push up?
  a: "585 N, because 65 × (9.8 − 0.80) = 65 × 9.0."
- id: physics-1/forces-and-newtons-laws/quick/a-cart-rolls-freely-down-a
  q: A block slides down a smooth 10° ramp. What is its acceleration?
  a: About 1.70 m/s², because 9.8 sin 10° ≈ 9.8 × 0.1736.
- id: physics-1/forces-and-newtons-laws/quick/a-2-kg-block-and-a
  q: A 2 kg block and a 3 kg block stand touching on a level surface without friction. You push the 2 kg block toward the other with 10 N. What force pushes the 3 kg block?
  a: "6 N, because a = 10 ÷ 5 = 2 m/s² and 3 × 2 = 6."
- id: physics-1/forces-and-newtons-laws/quick/a-10-kg-box-slides-over
  q: A 10 kg box slides over a level floor with μ_{k} = 0.30, and nobody pushes it. What is its acceleration?
  a: "2.94 m/s² against its motion, because μ_{k}mg ÷ m = 0.30 × 9.8."
- id: physics-1/forces-and-newtons-laws/quick/a-box-rests-on-a-board
  q: A box rests on a board with μ_{s} = 0.60. Does it stay when the board is tilted to 30°?
  a: Yes, because tan 30° ≈ 0.577 is less than 0.60.
- id: physics-1/forces-and-newtons-laws/quick/you-take-a-bend-at-15
  q: You take a bend at 15 m/s in place of 10 m/s. By what factor does the force toward the center grow?
  a: "2.25, because it grows with v² and 1.5² = 2.25."
- id: physics-1/forces-and-newtons-laws/quick/an-icy-banked-curve-suits-a
  q: An icy banked curve suits a 1,000 kg car at 20 m/s. Which speed suits a 10,000 kg truck?
  a: "20 m/s as well. The mass drops out of tan θ = [[v²|rg]]."
```
