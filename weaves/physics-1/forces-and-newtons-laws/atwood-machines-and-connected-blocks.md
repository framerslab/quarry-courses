---
id: "47ef2764-375b-504f-9a6a-9ed0bb1255d8"
slug: atwood-machines-and-connected-blocks
title: Atwood machines and connected blocks
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/forces-and-newtons-laws/atwood-machines-and-connected-blocks
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Atwood machines and connected blocks

## In plain words

Picture a well with a bucket at each end of one rope over a wheel. Equal buckets balance. Put more water in one, and it sinks and lifts the other. With 4 kg against 6 kg, only the extra 2 kg drives, yet all 10 kg must speed up, so the heavy bucket goes down far more gently than in free fall. The difference of the two weights drives the motion, but both must be moved. Two weights hung like this are called an **Atwood machine**. The same thinking fits things in a row, such as pushed boxes or the cars of a train. The whole row has one acceleration, and each joint carries only what the part beyond it needs.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - -3
    - 0
    - -3
    - 4.7
    - T
  - - -3
    - 0
    - -3
    - -3.92
    - m₁g
  - - 3
    - 0
    - 3
    - 4.7
    - T
  - - 3
    - 0
    - 3
    - -5.88
    - m₂g
  guides: []
  angle: []
caption: 'The buckets of 4 kg (left) and 6 kg (right), 10 N to a square. One rope, one tension T: it beats the lighter weight and loses to the heavier one.'
```

![T from (−3, 0) to (−3, 4.7). m₁g from (−3, 0) to (−3, −3.92). T from (3, 0) to (3, 4.7). m₂g from (3, 0) to (3, −5.88).](./assets/diagrams/atwood-machines-and-connected-blocks-picture-1.svg)

## Why it works

Take the motion as positive for each bucket and write ΣF = ma twice: T − m_{1}g = m_{1}a for the lighter one, which rises, and m_{2}g − T = m_{2}a for the heavier one, which sinks. Add them. T drops out and leaves (m_{2} − m_{1})g = (m_{1} + m_{2})a. In a row of boxes the two forces at a joint are a third-law pair, so they drop out of the sum in the same way. Now draw only the part beyond a joint. If nothing else acts on it along the row, the force at the joint is its net force: its mass times a.

## The rule

Atwood machine with m_{2} > m_{1}, a light rope and a light pulley without friction: a = [[(m_{2} − m_{1})g|m_{1} + m_{2}]] and T = [[2m_{1}m_{2}g|m_{1} + m_{2}]]. Row of bodies on a level surface without friction, touching and pushed, or tied tightly and pulled, with a force F along the row at one end: a = [[F|total mass]], and the force at a joint is the mass beyond it times a. Beyond means on the far side of the joint from F.

## How to do it

1. Sketch the system and mark on each part the way it will speed up. From rest, the heavier hanging side goes down.
2. Add the outside forces along the rope or the row: plus with the motion, minus against it.
3. Divide by the whole mass for the acceleration.
4. For the force at a joint, cut the system there in your mind. Draw the part on one side alone and solve its ΣF = ma.
5. Test with extremes. Equal weights must give a = 0. With no mass on one side the other falls freely, so a must be g.

## Table

```quarry-table
head:
- Setup, no friction
- Drives
- Holds back
- Mass that moves
rows:
- - row of blocks, pushed with F
  - F
  - nothing
  - all the blocks
- - m_{1} on a level table, m_{2} hanging
  - m_{2}g
  - nothing
  - m_{1} + m_{2}
- - m_{1} on a ramp at θ, m_{2} hanging and going down
  - m_{2}g
  - m_{1}g sin θ
  - m_{1} + m_{2}
- - both hanging, m_{2} heavier
  - m_{2}g
  - m_{1}g
  - m_{1} + m_{2}
```

## Worked example

```quarry-example
id: physics-1/forces-and-newtons-laws/atwood-machines-and-connected-blocks/example
title: A curtain and its counterweight
q: A 52 kg stage curtain hangs on one end of a light rope and a 60 kg counterweight on the other. The rope runs over a light pulley without friction. Find the acceleration after the brake is let go, and the tension in the rope.
steps:
- do: 'Net driving force: 60 × 9.8 − 52 × 9.8 = 8 × 9.8 = 78.4 N.'
  because: The counterweight pulls the system one way and the curtain pulls it the other way.
- do: a = [[78.4|60 + 52]] = 0.70 m/s².
  because: Both masses move, 112 kg in all.
- do: 'Curtain alone: T − 52 × 9.8 = 52 × 0.70, so T = 52 × 10.5 = 546 N.'
  because: The curtain speeds up upward, so the rope must pull harder than its weight.
a: "0.70 m/s², the curtain going up\nT = 546 N"
check: 'Counterweight alone: T = 60 × (9.8 − 0.70) = 60 × 9.1 = 546 N. It lies between the two weights, 509.6 N and 588 N.'
```

## The trap

Dividing the driving force by one mass only. With 4 kg against 6 kg the difference is 19.6 N. Dividing by 6 kg gives 3.27 m/s², but the lighter bucket has to be moved as well. The right divisor is 10 kg, and a = 1.96 m/s².

## Other ways to see it

```quarry-ways
- label: As a table of loads
  text: Keep 4 kg on one side and put more and more on the other. The acceleration grows, but it never reaches g, because the 4 kg must always be lifted.
  visual:
    kind: fntable
    params:
      in: other side (kg)
      out: a (m/s²)
      x:
      - 4
      - 5
      - 6
      - 8
      - 12
      "y":
      - "0"
      - "1.09"
      - "1.96"
      - "3.27"
      - "4.90"
    caption: "4 kg against five other masses. Twice the extra mass does not give twice the acceleration, because the total grows too."
- label: As a cut in the row
  text: To find the force at one joint of a train, imagine a cut there and look only at the cars behind it. The coupling is all that pulls them, so it must give them their full mass times a. The last coupling pulls one car, and the first pulls them all.
```

## Common mistakes

```quarry-counter
- wrong: The hook above the pulley always carries the whole weight of both buckets.
  why: The rope pulls the light pulley down with T on each side. For 4 kg and 6 kg, T = 47.04 N, so the hook carries 94.1 N, while the buckets weigh 98 N.
  right: It carries the whole weight only while the buckets do not accelerate.
- wrong: In a row of two boxes, the first passes your whole push on to the second.
  why: Then the net force on the first box would be 0, and it could not speed up.
  right: The first box keeps what it needs for itself, its mass times a, and passes on the rest.
```

## Tips

- The tension in an Atwood machine lies between the two weights. If yours does not, look for a wrong sign.
- A light pulley without friction leaves the size of the tension as it is. With a heavy pulley, or one with friction, the two sides can differ. The unit on rotation takes that up.

## Reminders

```quarry-remind
- skill: Third-law pairs
  text: At a joint each side pulls or pushes the other with the same size of force, in opposite directions.
- skill: Constant acceleration from rest
  text: Δx = [[1|2]]at². At 2 m/s² for 3 s the distance is [[1|2]] × 2 × 9 = 9 m.
```

## Practice ladder

```quarry-ladder
- id: physics-1/forces-and-newtons-laws/atwood-machines-and-connected-blocks/ladder/rung-1-two-boxes-in-a-row
  title: 'Rung 1: two boxes in a row'
  q: An 8.0 kg box and a 4.0 kg box stand touching on a level roller track without friction. You push the 8.0 kg box toward the other with 30 N. What is the acceleration, and with what force does the 8.0 kg box push the 4.0 kg box?
  steps:
  - do: a = [[30|12.0]] = 2.5 m/s².
    because: Your push is the only outside force along the track, and it moves both boxes.
  - do: 'The 4.0 kg box alone: 4.0 × 2.5 = 10 N.'
    because: The other box is the only thing that pushes it along the track.
  a: "2.5 m/s²\n10 N"
  check: 'The 8.0 kg box is pushed forward with 30 N and back with 10 N: 20 N, and 20 ÷ 8.0 = 2.5 m/s².'
- id: physics-1/forces-and-newtons-laws/atwood-machines-and-connected-blocks/ladder/rung-2-from-the-other-end
  title: 'Rung 2: from the other end'
  q: 'An 8.0 kg box and a 4.0 kg box stand touching on a level track without friction, as in rung 1. There a push of 30 N on the 8.0 kg box gave 2.5 m/s² and a force of 10 N between the boxes. Now you push from the other end: 30 N on the 4.0 kg box, toward the other. What changes?'
  steps:
  - do: a = [[30|12.0]] = 2.5 m/s² again, the other way.
    because: The outside force and the whole mass have the same sizes as before.
  - do: 'The 8.0 kg box alone: 8.0 × 2.5 = 20 N.'
    because: This time the heavier box is beyond the joint.
  a: The size of the acceleration stays 2.5 m/s². The force between the boxes is 20 N in place of 10 N.
  check: 'The 4.0 kg box: 30 − 20 = 10 N, and 10 ÷ 4.0 = 2.5 m/s².'
- id: physics-1/forces-and-newtons-laws/atwood-machines-and-connected-blocks/ladder/rung-3-a-toy-train
  title: 'Rung 3: a toy train'
  q: A toy engine pulls three wagons of 5.0 kg, 3.0 kg and 2.0 kg, in that order from the engine. It pulls the first with 9.0 N, and friction is too small to matter. What does each of the two couplings between the wagons carry?
  steps:
  - do: a = [[9.0|10.0]] = 0.90 m/s².
    because: The three wagons together have 10.0 kg.
  - do: 'Between the first and the second: (3.0 + 2.0) × 0.90 = 4.5 N.'
    because: Two wagons hang behind this coupling.
  - do: 'Between the second and the third: 2.0 × 0.90 = 1.8 N.'
    because: One wagon hangs behind it.
  a: "4.5 N, then 1.8 N"
  check: 'Middle wagon: 4.5 − 1.8 = 2.7 N, and 3.0 × 0.90 = 2.7 N.'
- id: physics-1/forces-and-newtons-laws/atwood-machines-and-connected-blocks/ladder/rung-4-the-unknown-load
  title: 'Rung 4: the unknown load'
  q: A 2.0 kg bucket and a second bucket hang on one light rope over a light pulley without friction. After you let go, the 2.0 kg bucket rises with an acceleration of 1.4 m/s². What is the mass of the second bucket?
  steps:
  - do: 'The rising bucket: T = 2.0 × (9.8 + 1.4) = 22.4 N.'
    because: T − mg = ma, with up as positive.
  - do: 'The sinking bucket: 9.8m − 22.4 = 1.4m.'
    because: The same tension and the same size of acceleration, with down as positive.
  - do: "8.4m = 22.4, so m ≈ 2.67 kg."
    because: Collect the terms with m.
  a: about 2.67 kg
  check: 'The extra [[2|3]] kg weighs 6.53 N and moves 4.667 kg: 6.53 ÷ 4.667 ≈ 1.40 m/s².'
- id: physics-1/forces-and-newtons-laws/atwood-machines-and-connected-blocks/ladder/rung-5-how-long-until-it-lands
  title: 'Rung 5: how long until it lands'
  q: Two hanging planters, 3.0 kg and 3.5 kg, are joined by a light rope over a light pulley without friction. The heavier one is held 1.3 m above the ground and let go. How long does it take to land?
  steps:
  - do: a = [[0.5 × 9.8|6.5]] = [[4.9|6.5]] ≈ 0.7538 m/s².
    because: The difference of 0.5 kg drives, and 6.5 kg is moved.
  - do: "1.3 = [[1|2]] × 0.7538 × t², so t² ≈ 3.449."
    because: It starts from rest and speeds up at a constant rate.
  - do: t = √{3.449} ≈ 1.86 s.
    because: Only the positive root is a time after the start.
  a: about 1.86 s
  check: 'Falling freely, 1.3 m takes √{[[2.6|9.8]]} ≈ 0.515 s. Here a is [[1|13]] of g, so the fall takes √{13} ≈ 3.61 times as long: 0.515 × 3.61 ≈ 1.86 s.'
```

## Flash cards

```quarry-flash
- id: physics-1/forces-and-newtons-laws/atwood-machines-and-connected-blocks/flash/two-equal-buckets-hang-over-a
  q: Two equal buckets hang over a light pulley without friction. You start one downward and let go. What happens?
  a: They keep moving at a steady speed. The weights are equal, so nothing drives and a = 0.
- id: physics-1/forces-and-newtons-laws/atwood-machines-and-connected-blocks/flash/an-atwood-machine-has-2-kg
  q: An Atwood machine has 2 kg on one side and 3 kg on the other. What is its acceleration?
  a: "1.96 m/s², because [[1 × 9.8|5]] = 1.96."
- id: physics-1/forces-and-newtons-laws/atwood-machines-and-connected-blocks/flash/an-engine-pulls-three-equal-cars
  q: An engine pulls three equal cars with 600 N, without friction. What does the last coupling carry?
  a: "200 N: it pulls one car of the three, so it needs a third of the force."
```
