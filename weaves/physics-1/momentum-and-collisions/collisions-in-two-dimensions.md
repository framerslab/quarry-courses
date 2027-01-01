---
id: "90cfa4a2-7d2c-5bca-8812-07201de1c4fc"
slug: collisions-in-two-dimensions
title: Collisions in two dimensions
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/momentum-and-collisions/collisions-in-two-dimensions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Collisions in two dimensions

## In plain words

Slide a coin across a smooth table so that it clips a second coin off center. The struck coin shoots off to one side, and yours bends toward the other. Before the hit nothing moved sideways, so the sideways momentum was 0. It must be 0 after the hit too: what one coin carries to the left, the other carries to the right. The forward momentum that your coin brought is now shared between the two. So keep two accounts of momentum, one for each direction. Each balances by itself, and neither can pay for the other. A collision in a plane is two problems along a line, side by side.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 0
    - 10
    - 0
    - before
  - - 0
    - 0
    - 4
    - 3
    - first
  - - 4
    - 3
    - 10
    - 0
    - second
  guides:
  - - 4
    - 0
    - 4
    - 3
  angle: []
caption: Momenta in kg·m/s. After the hit the first object carries (4, 3) and the second (6, −3). Together they make the (10, 0) from before.
```

![before from (0, 0) to (10, 0). first from (0, 0) to (4, 3). second from (4, 3) to (10, 0). Dashed guides: (4, 0) to (4, 3).](./assets/diagrams/collisions-in-two-dimensions-picture-1.svg)

## Why it works

Momentum is a vector, and two vectors are equal only when both of their components are. The forces between the two objects are opposite arrows, so their x parts cancel each other and their y parts cancel each other. That leaves the total along x as it was and the total along y as it was. It also shows why nothing can move from one account to the other: a force along y has no x part, so it cannot change any p_{x}.

## The rule

In an isolated collision in a plane, Σp_{x} before = Σp_{x} after, and Σp_{y} before = Σp_{y} after. Each object has p_{x} = mv cos θ and p_{y} = mv sin θ, with θ measured counterclockwise from +x. If the objects stick and move off without turning, v_{fx} = [[Σp_{x}|M]] and v_{fy} = [[Σp_{y}|M]], where M is the total mass. The speed is √{v_{fx}² + v_{fy}²}, and tan θ = [[v_{fy}|v_{fx}]] for v_{fx} ≠ 0, with the direction read from the signs of v_{fx} and v_{fy}.

## How to do it

1. Lay the x axis along the velocity of one of the objects, and the y axis at right angles to it.
2. Split every known velocity into components, and multiply each by its mass.
3. Add up the x parts before the collision, then the y parts. These two totals also hold after it.
4. If the objects stick, divide each total by the total mass. If they part, take away the momentum of the one you know, axis by axis.
5. Two equations can give two unknowns at most. If more is unknown, look for more facts in the question, such as "elastic", and use them as well. If two answers come out, keep the one that fits the story.
6. Turn the components back into a speed and an angle.

## Worked example

```quarry-example
id: physics-1/momentum-and-collisions/collisions-in-two-dimensions/example
title: Two robots at a crossing
q: At a crossing in a warehouse, a 30 kg robot rolling east at 1.6 m/s and a 20 kg robot rolling north at 1.8 m/s run into each other and lock together, and the pair does not spin. How fast, and in which direction, do they move right after?
steps:
- do: 'East, +x: Σp_{x} = 30 × 1.6 + 0 = 48 kg·m/s.'
  because: The second robot has no eastward velocity.
- do: 'North, +y: Σp_{y} = 0 + 20 × 1.8 = 36 kg·m/s.'
  because: The first robot has no northward velocity.
- do: v_{fx} = [[48|50]] = 0.96 m/s and v_{fy} = [[36|50]] = 0.72 m/s.
  because: Locked together, they are one object of 50 kg.
- do: 'Speed: √{0.96² + 0.72²} = √{1.44} = 1.2 m/s. Direction: tan θ = [[0.72|0.96]] = 0.75, so θ ≈ 36.9°.'
  because: The components are the legs of a right triangle, and both are positive.
a: "1.2 m/s, about 36.9° north of east"
check: The total momentum is √{48² + 36²} = 60 kg·m/s, and [[60|50]] = 1.2 m/s. Kinetic energy falls from 38.4 + 32.4 = 70.8 J to 36 J, as it must when things stick.
visual:
  kind: vector_plane
  params:
    arrows:
    - - 0
      - 0
      - 4.8
      - 0
      - first
    - - 4.8
      - 0
      - 4.8
      - 3.6
      - second
    - - 0
      - 0
      - 4.8
      - 3.6
      - total
    guides: []
    angle:
    - - 0
      - 2
      - "37°"
  caption: One square stands for 10 kg·m/s. The robots' momenta, 48 east and 36 north, make a total of 60 at about 37°.
```

## The trap

Dropping the sign of a sideways part. If one object came in along x and the other was at rest, the total p_{y} is 0, so the two p_{y} afterward are opposite. An object that leaves below the x axis has a negative p_{y}. Written with a plus, it would give a sideways total out of nothing.

## Other ways to see it

```quarry-ways
- label: As a triangle of arrows
  text: Draw the total momentum before the hit as one arrow. Then draw the two momenta after it, the tail of the second at the head of the first. If nothing outside pushed during the hit, they begin where the first arrow begins and end where it ends. If a gap is left, go over the numbers and the drawing again.
- label: The right angle of equal discs
  text: 'A disc hits an equal disc at rest, off center, the collision is elastic, and neither disc is set spinning. Cancel the mass in the momentum equation: the velocity before is the arrow sum of the two velocities after, so the three make a triangle. Cancel [[1|2]]m in the energy equation: v_{1i}² = v_{1f}² + v_{2f}². That is the Pythagorean theorem for this triangle, so the two paths leave at 90° to each other.'
```

## Common mistakes

```quarry-counter
- wrong: The robots bring 48 and 36 kg·m/s, so together they have 84 kg·m/s.
  why: The two momenta point in different directions, and sizes add only when the directions agree.
  right: The total is √{48² + 36²} = 60 kg·m/s.
- wrong: After any off-center hit on a target at rest, the two paths make a right angle.
  why: Equal masses and an elastic collision make sure of it. Without them it is only a rare chance. In rung 1 the paths leave at about 37° and 27° to the x axis, on opposite sides of it. That is nearer to 60° than to 90°.
  right: Count on 90° only for equal masses, a target at rest and an elastic collision that is not head-on and sets nothing spinning.
```

## Tips

- With the x axis along the incoming velocity and the target at rest, the total p_{y} is 0, and half of the problem is a balance.
- Sketch the arrows before you calculate. The sketch shows the signs.

## Reminders

```quarry-remind
- skill: Vectors and components
  text: With θ measured from +x, the x part of an arrow of length A is A cos θ and the y part is A sin θ.
- skill: Conservation of momentum
  text: The total along an axis is conserved when no outside force acts along that axis.
```

## Practice ladder

```quarry-ladder
- id: physics-1/momentum-and-collisions/collisions-in-two-dimensions/ladder/rung-1-two-accounts
  title: 'Rung 1: two accounts'
  q: A 2.0 kg puck slides along +x at 5.0 m/s and hits a 3.0 kg puck at rest. Afterward the first puck has the velocity (2.0, 1.5) m/s. What are the components of the second puck's velocity?
  steps:
  - do: 'Before: Σp_{x} = 10 and Σp_{y} = 0. The first puck after: (4.0, 3.0). All in kg·m/s.'
    because: Multiply each component by the mass.
  - do: 'The second puck after: p_{x} = 10 − 4.0 = 6.0 and p_{y} = 0 − 3.0 = −3.0.'
    because: What the first does not carry, the second must, axis by axis.
  - do: 'Divide by 3.0 kg: (2.0, −1.0) m/s.'
    because: Velocity is momentum over mass, for each component.
  a: (2.0, −1.0) m/s
  check: 'Add the momenta after: (4.0, 3.0) + 3.0 × (2.0, −1.0) = (10, 0) kg·m/s, the total before.'
- id: physics-1/momentum-and-collisions/collisions-in-two-dimensions/ladder/rung-2-a-speed-and-an-angle
  title: 'Rung 2: a speed and an angle'
  q: A 0.40 kg ball rolls along +x at 3.0 m/s and hits a 0.60 kg ball at rest. The first ball leaves straight along +y at 1.2 m/s. Find the speed and the direction of the second.
  steps:
  - do: 'Before: Σp_{x} = 1.2 and Σp_{y} = 0. The first ball after: (0, 0.48). All in kg·m/s.'
    because: It leaves straight along +y, so its velocity has no x part, and neither has its momentum.
  - do: 'The second ball: (1.2, −0.48) kg·m/s, so its velocity is (2.0, −0.80) m/s.'
    because: It takes all of the x-momentum, and it balances the y-momentum of the first.
  - do: 'Speed: √{4.0 + 0.64} ≈ 2.15 m/s. Direction: tan θ = [[−0.80|2.0]] = −0.40, so θ ≈ −21.8°.'
    because: x is positive and y is negative, so it points below the x axis.
  a: about 2.15 m/s, 21.8° below the +x axis
  check: The second ball carries 0.60 × 2.15 × cos 21.8° ≈ 1.20 along x and −0.60 × 2.15 × sin 21.8° ≈ −0.48 along y. With the first ball's +0.48 the total along y is 0, as before.
- id: physics-1/momentum-and-collisions/collisions-in-two-dimensions/ladder/rung-3-equal-discs-elastic
  title: 'Rung 3: equal discs, elastic'
  q: On an air table, a disc at 5.0 m/s hits an equal disc at rest, off center. The collision is elastic, neither disc is set spinning, and the first disc leaves at 3.0 m/s. Find the speed of the second disc and the angles at which both leave, measured from the first disc's old path.
  steps:
  - do: "5.0² = 3.0² + v_{2f}², so v_{2f} = √{16} = 4.0 m/s."
    because: The masses are equal, so [[1|2]]m cancels from the energy equation.
  - do: The velocities 3.0, 4.0 and 5.0 form a right triangle whose longest side is the old path.
    because: The velocity before is the arrow sum of the two after.
  - do: 'First disc: cos α = [[3.0|5.0]], so α ≈ 53.1°. Second disc: cos β = [[4.0|5.0]], so β ≈ 36.9°, on the other side.'
    because: In a right triangle, cosine is the side next to the angle over the longest side.
  a: |-
    The second leaves at 4.0 m/s
    The first at 53.1° to one side, the second at 36.9° to the other
  check: 'Sideways: 3.0 sin 53.1° ≈ 2.4 and 4.0 sin 36.9° ≈ 2.4, which cancel. Forward: 3.0 × 0.60 + 4.0 × 0.80 = 1.8 + 3.2 = 5.0. And 53.1° + 36.9° = 90°.'
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 5
        - 0
        - before
      - - 0
        - 0
        - 1.8
        - 2.4
        - first
      - - 1.8
        - 2.4
        - 5
        - 0
        - second
      guides: []
      angle:
      - - 0
        - 1
        - "53°"
    caption: Velocities in m/s. The two after the hit, 3.0 and 4.0, meet at a right angle and add up to the 5.0 from before.
- id: physics-1/momentum-and-collisions/collisions-in-two-dimensions/ladder/rung-4-three-pieces
  title: 'Rung 4: three pieces'
  q: A 6.0 kg spring toy lies at rest on slick, level ice and springs apart into three pieces. A 1.0 kg piece slides east at 8.0 m/s and a 2.0 kg piece slides north at 3.0 m/s. How fast does the third piece slide, and in which direction?
  steps:
  - do: The first two carry (8.0, 0) + (0, 6.0) = (8.0, 6.0) kg·m/s.
    because: East is +x and north is +y.
  - do: The third carries (−8.0, −6.0) kg·m/s.
    because: The toy was at rest, so both totals must be 0.
  - do: Its size is √{64 + 36} = 10 kg·m/s, and its speed is [[10|3.0]] ≈ 3.33 m/s.
    because: The mass left for the third piece is 6.0 − 1.0 − 2.0 = 3.0 kg.
  - do: tan θ = [[6.0|8.0]], so θ ≈ 36.9° from west toward south.
    because: Both components are negative, so it goes west and south.
  a: about 3.33 m/s, 36.9° south of west
  check: "3.0 × 3.33 × cos 36.9° ≈ 8.0 to the west, and 3.0 × 3.33 × sin 36.9° ≈ 6.0 to the south."
```

## Flash cards

```quarry-flash
- id: physics-1/momentum-and-collisions/collisions-in-two-dimensions/flash/a-puck-moving-along-x-hits
  q: A puck moving along +x hits a puck at rest and leaves with p_{y} = +4 kg·m/s. What is p_{y} of the other puck?
  a: −4 kg·m/s, because the total along y was 0.
- id: physics-1/momentum-and-collisions/collisions-in-two-dimensions/flash/when-do-two-objects-leave-at
  q: Which conditions make sure that two objects leave a collision at 90° to each other?
  a: Their masses are equal, one was at rest, and the collision is elastic, not head-on, and sets nothing spinning.
- id: physics-1/momentum-and-collisions/collisions-in-two-dimensions/flash/two-objects-stick-the-total-momentum
  q: Two objects stick. The total momentum is (6, 8) kg·m/s and the total mass is 5 kg. How fast do they move?
  a: "2 m/s, because √{36 + 64} = 10 and 10 ÷ 5 = 2."
```
