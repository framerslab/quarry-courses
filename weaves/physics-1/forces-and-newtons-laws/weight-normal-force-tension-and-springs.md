---
id: "93762764-95f9-52f3-9f77-d88f168d47d2"
slug: weight-normal-force-tension-and-springs
title: Weight, normal force, tension and springs
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/forces-and-newtons-laws/weight-normal-force-tension-and-springs
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Weight, normal force, tension and springs

## In plain words

Stand on a scale in an elevator. As the elevator starts upward, the scale shows more, although nothing about you has changed. The Earth pulls you down as before, and that pull is your **weight**. What has grown is the push of the scale, which now has to hold you up and speed you up as well. A surface pushes at right angles to itself, as hard as it must to keep things from sinking in, and that push is called the **normal force**; here normal means perpendicular. Two more givers of force fill this unit. A taut rope pulls along its own length, and its pull is called the **tension**. A spring pushes or pulls harder the more you squeeze or stretch it.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - -3
    - 0
    - -3
    - 4
    - "N"
  - - -3
    - 0
    - -3
    - -4
    - mg
  - - 3
    - 0
    - 3
    - 5.2
    - "N"
  - - 3
    - 0
    - 3
    - -4
    - mg
  guides: []
  angle: []
caption: 'You in an elevator. Left, at rest: the floor''s push N, the normal force, matches your weight mg. Right, starting upward: N is longer.'
```

![N from (−3, 0) to (−3, 4). mg from (−3, 0) to (−3, −4). N from (3, 0) to (3, 5.2). mg from (3, 0) to (3, −4).](./assets/diagrams/weight-normal-force-tension-and-springs-picture-1.svg)

## Why it works

In free fall the weight is the only force, and every mass falls with the same acceleration g. By ΣF = ma, the weight must be m times g. A floor and a rope give way too, but so little that you cannot see it, until they push or pull as hard as the motion requires. So in these lessons you find those forces from ΣF = ma. A spring gives way so far that the change can be measured, and measuring shows the rule: twice the stretch takes twice the force, as long as the stretch stays small enough for that spring.

## The rule

Near the ground, the weight of a mass m is mg, straight down, with g = 9.8 m/s². The normal force F_{N} points straight out of the surface, and a surface can only push. The tension T points along the rope, away from the object, and a rope can only pull. In a light rope, one whose mass is small enough to leave out, T is the same at both ends if nothing rubs or pulls on the rope in between. For a spring, Hooke's law says F = −kx. Here x is the change from the natural length, and the **spring constant** k, in N/m, says how stiff the spring is. The minus sign means that the force points back toward the natural length.

## How to do it

1. Draw the weight mg, straight down.
2. Draw the arrows for whatever touches the object, a surface, a rope or a spring, in the direction the table gives. A rough surface can give two: the normal force and friction.
3. Choose axes, one of them along the acceleration if there is one. Write ΣF = ma along each axis you need, with a = 0 where nothing accelerates.
4. Solve for the unknown push or pull.
5. If F_{N} or T comes out negative, the surface would have to pull or the rope would have to push. So the object has left the surface, or the rope has gone slack.

## Table

```quarry-table
head:
- Force
- Given by
- Direction
- Size
rows:
- - weight
  - the Earth
  - straight down
  - mg
- - normal force F_{N}
  - a surface
  - out of the surface, at right angles
  - from ΣF = ma
- - tension T
  - a rope
  - along the rope, away from the object
  - from ΣF = ma
- - spring force
  - a spring
  - back toward its natural length
  - k times the stretch or squeeze
```

## Worked example

```quarry-example
id: physics-1/forces-and-newtons-laws/weight-normal-force-tension-and-springs/example
title: A suitcase in an elevator
q: A 6.0 kg suitcase stands on the floor of an elevator. The elevator starts upward with an acceleration of 1.5 m/s². How hard does the floor push on the suitcase?
steps:
- do: The weight is mg = 6.0 × 9.8 = 58.8 N, downward.
  because: The Earth pulls the same way in a moving elevator as in a parked one.
- do: 'With up as positive: F_{N} − 58.8 = 6.0 × 1.5.'
  because: The floor is the only thing that touches the suitcase, and the acceleration points up.
- do: F_{N} = 58.8 + 9.0 = 67.8 N.
  because: The floor cancels the weight and supplies the net force of 9.0 N besides.
a: "67.8 N upward"
check: '[[67.8|6.0]] = 11.3 m/s² is what the floor alone would give, and gravity takes off 9.8 m/s². That leaves 1.5 m/s², the acceleration of the elevator.'
```

## The trap

Writing F_{N} = mg out of habit. You can count on it only on a level surface, with no vertical acceleration and nothing else pushing or pulling up or down. In an elevator that speeds up or slows down, on a ramp, or under a slanted pull they differ. Solve ΣF = ma across the surface each time.

## Other ways to see it

```quarry-ways
- label: As a mattress
  text: 'Sit on a mattress. After a little bouncing you come to rest where its push up is as large as your weight. A wooden floor does the same, but it sinks too little to see. That is how a floor "knows" how hard to push: it gives way a tiny bit more under a heavier load.'
- label: As a table of stretches
  text: Hang more and more on one spring and measure it. Equal steps of force give equal steps of stretch.
  visual:
    kind: fntable
    params:
      in: stretch (cm)
      out: force (N)
      x:
      - 0
      - 2
      - 4
      - 6
      - 8
      "y":
      - 0
      - 5
      - 10
      - 15
      - 20
    caption: A spring that needs 5 N for every 2 cm. That is 2.5 N for each cm, or k = 250 N/m.
```

## Common mistakes

```quarry-counter
- wrong: In an elevator that starts upward you weigh more.
  why: The pull of the Earth on you, mg, has not changed. What grew is the push of the floor.
  right: A scale shows how hard you and it press on each other. If only the scale holds you up, that equals your weight as long as you do not accelerate up or down.
- wrong: Two people pull on the ends of a rope with 50 N each, so the tension is 100 N.
  why: 'Look at one half of the light rope: a hand pulls it with 50 N one way, so the other half must pull it with 50 N the other way.'
  right: The tension is 50 N, the same as if one end were tied to a wall and one person pulled.
```

## Tips

- A mass of 100 g weighs about 1 N, because 0.100 × 9.8 = 0.98.
- A floor can only push, a rope can only pull, and a spring can do both.

## Reminders

```quarry-remind
- skill: Newton's laws and free-body diagrams
  text: 'ΣF = ma: forces with their signs on the left, mass times acceleration on the right.'
- skill: Free fall
  text: With gravity alone, every object near the ground has the same acceleration, g = 9.8 m/s² downward, whatever its mass.
```

## Practice ladder

```quarry-ladder
- id: physics-1/forces-and-newtons-laws/weight-normal-force-tension-and-springs/ladder/rung-1-mass-and-weight
  title: 'Rung 1: mass and weight'
  q: A camera has a mass of 2.0 kg. What does it weigh on Earth, and on the Moon, where a dropped object gains 1.62 m/s of speed every second?
  steps:
  - do: 'On Earth: 2.0 × 9.8 = 19.6 N.'
    because: Weight is mass times the acceleration of free fall.
  - do: 'On the Moon: 2.0 × 1.62 = 3.24 N.'
    because: The mass is still 2.0 kg. Only g is different.
  a: "19.6 N on Earth\n3.24 N on the Moon"
  check: 'The two weights stand in the ratio of the two values of g: 19.6 ÷ 3.24 ≈ 6.05, and 9.8 ÷ 1.62 ≈ 6.05.'
- id: physics-1/forces-and-newtons-laws/weight-normal-force-tension-and-springs/ladder/rung-2-two-lamps-on-one-line
  title: 'Rung 2: two lamps on one line'
  q: A 1.5 kg lamp hangs from the ceiling on a light cord. A 0.50 kg lamp hangs from the first one on a second light cord. What is the tension in each cord?
  steps:
  - do: 'Lower lamp alone: T_{low} − 0.50 × 9.8 = 0, so T_{low} = 4.9 N.'
    because: It hangs still, so the net force on it is 0.
  - do: 'Upper lamp alone: T_{up} − 1.5 × 9.8 − 4.9 = 0.'
    because: Its weight and the lower cord both pull it down.
  - do: T_{up} = 14.7 + 4.9 = 19.6 N.
    because: Solve for the unknown pull.
  a: "4.9 N in the lower cord\n19.6 N in the upper cord"
  check: Take both lamps as one object of 2.0 kg. Only the upper cord holds it, so T_{up} = 2.0 × 9.8 = 19.6 N.
- id: physics-1/forces-and-newtons-laws/weight-normal-force-tension-and-springs/ladder/rung-3-going-up-and-slowing-down
  title: 'Rung 3: going up and slowing down'
  q: A 12 kg dog sits on a scale in an elevator. The elevator is on its way up and slows down at 1.2 m/s². What push, in newtons, does the scale show?
  steps:
  - do: With up as positive, a = −1.2 m/s².
    because: The velocity is upward and shrinking, so the acceleration points down.
  - do: F_{N} − 12 × 9.8 = 12 × (−1.2).
    because: The scale pushes up, and the weight points down.
  - do: F_{N} = 117.6 − 14.4 = 103.2 N.
    because: Solve for F_{N}.
  a: "103.2 N"
  check: The dog weighs 117.6 N. The net force must point down here, so the push must be smaller than that, by 12 × 1.2 = 14.4 N.
- id: physics-1/forces-and-newtons-laws/weight-normal-force-tension-and-springs/ladder/rung-4-a-spring-as-a-scale
  title: 'Rung 4: a spring as a scale'
  q: A light spring hangs from a hook and is 12.0 cm long. With 0.30 kg of plums on it, it hangs still at 19.5 cm. Find its spring constant. What mass would stretch it to 22.0 cm?
  steps:
  - do: The stretch is 19.5 − 12.0 = 7.5 cm = 0.075 m.
    because: x is measured from the natural length, not from the hook.
  - do: The spring pulls with 0.30 × 9.8 = 2.94 N, so k = [[2.94 N|0.075 m]] = 39.2 N/m.
    because: The plums hang still, so the pull matches their weight.
  - do: At 22.0 cm the stretch is 0.100 m and the pull is 39.2 × 0.100 = 3.92 N.
    because: Hooke's law with the same k.
  - do: m = [[3.92|9.8]] = 0.40 kg.
    because: The pull matches the weight mg again.
  a: |-
    k = 39.2 N/m
    0.40 kg
  check: 'Stretch and mass grow together: 10.0 cm ÷ 7.5 cm = [[4|3]], and [[4|3]] × 0.30 kg = 0.40 kg.'
- id: physics-1/forces-and-newtons-laws/weight-normal-force-tension-and-springs/ladder/rung-5-a-strap-that-lifts-a-little
  title: 'Rung 5: a strap that lifts a little'
  q: A 14 kg bag stands on a level floor. You pull its strap with 40 N, 50° above the horizontal, and the bag stays on the floor. How hard does the floor push up? How hard would it push if you pushed down on the bag with 40 N at the same slant?
  steps:
  - do: The weight is 14 × 9.8 = 137.2 N. The vertical part of your force is 40 sin 50° ≈ 30.6 N.
    because: The angle is measured from the horizontal, so the vertical part takes the sine.
  - do: 'Pulling up: F_{N} + 30.6 − 137.2 = 0, so F_{N} ≈ 106.6 N.'
    because: The bag does not accelerate up or down, and your pull carries part of the weight.
  - do: 'Pushing down: F_{N} − 30.6 − 137.2 = 0, so F_{N} ≈ 167.8 N.'
    because: Now the floor must hold the weight and the push.
  a: |-
    about 106.6 N with the pull
    about 167.8 N with the push
  check: 'The two lie equally far from the weight, one below and one above: (106.6 + 167.8) ÷ 2 = 137.2 N.'
```

## Flash cards

```quarry-flash
- id: physics-1/forces-and-newtons-laws/weight-normal-force-tension-and-springs/flash/what-is-the-weight-of-a
  q: What is the weight of a 5 kg bag of rice near the ground?
  a: "49 N, because 5 × 9.8 = 49."
- id: physics-1/forces-and-newtons-laws/weight-normal-force-tension-and-springs/flash/an-elevator-moves-up-at-a
  q: An elevator moves up at a steady 3 m/s. How does the floor's push on you compare with your weight?
  a: They are equal, because at a steady velocity your acceleration is 0.
- id: physics-1/forces-and-newtons-laws/weight-normal-force-tension-and-springs/flash/a-spring-with-k-300-n-m
  q: A spring with k = 300 N/m is squeezed by 4 cm. How hard does it push?
  a: "12 N, because 300 × 0.04 = 12."
```
