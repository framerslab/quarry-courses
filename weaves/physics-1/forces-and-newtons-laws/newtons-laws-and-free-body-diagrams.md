---
id: a93f236b-1d4e-589c-854e-a4696f392832
slug: newtons-laws-and-free-body-diagrams
title: Newton's laws and free-body diagrams
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/forces-and-newtons-laws/newtons-laws-and-free-body-diagrams
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Newton's laws and free-body diagrams

## In plain words

Tap a puck on an air-hockey table, and it glides on in a straight line at a nearly steady speed, with nothing pushing it along. Pushes and pulls are not needed to keep a thing going. They change how it goes. A push or a pull that one thing gives another is a **force**. To predict how a thing will move, draw it alone, with one arrow for each force that something else puts on it. That sketch is called a **free-body diagram**. Add the arrows as vectors, and you have the **net force**. If it is 0, the velocity stays as it is. If it is not, the thing accelerates in the direction of the net force: more for a larger force, less for a larger mass.

## Picture

```quarry-visual
kind: labeled_schematic
params:
  template: free_body
  callouts:
  - x: 150
    "y": 32
    label: snow pushes
  - x: 150
    "y": 168
    label: Earth pulls
  - x: 222
    "y": 100
    label: rope pulls
  - x: 82
    "y": 100
    label: snow drags
caption: A sled of mass m pulled across snow, drawn alone. Each arrow has something that gives it.
```

![Free-body force diagram: rope pulls points to the right, Earth pulls points down, snow drags points to the left, snow pushes points up](./assets/diagrams/newtons-laws-and-free-body-diagrams-picture-1.svg)

## Why it works

These laws are not proved from anything simpler. They sum up how things are seen to move. A sliding box stops because the floor rubs against it. The smoother the floor, the farther it goes, and nothing suggests that with no rubbing at all it would ever stop. Two equal carts side by side need twice the force of one for the same acceleration, so the force is shared out over the mass, and a is ΣF divided by m. The third law says that forces come in pairs. The two forces of a pair act on two different things, so the diagram of one thing never shows both.

## The rule

First law: if the net force on an object is 0, its velocity does not change. At rest it stays at rest, and moving it keeps its speed and its direction. This tendency is called **inertia**, and an object with a net force of 0 is in **equilibrium**. Second law: ΣF = ma, where Σ, the Greek letter sigma, means "the sum of". It holds along each axis by itself: ΣF_{x} = ma_{x} and ΣF_{y} = ma_{y}. Third law: if A puts a force on B, then B puts a force of the same size and the opposite direction on A. The unit of force is the **newton**, N: 1 N = 1 kg·m/s². Measure the motion from the ground, or from something that moves over it in a straight line at a steady speed without turning, never from something that is itself accelerating.

## How to do it

1. Choose one object. Draw it as a dot or a box, with nothing around it.
2. Draw the pull of the Earth first, straight down. Then go around the object: whatever touches it can give an arrow. Last, look for a magnet or anything else that can pull or push from a distance.
3. Choose axes, one of them along the acceleration if you can, and split every slanted force into its components.
4. For each axis write the forces with their signs on the left and ma on the right.
5. Solve, and read the sign of each answer as a direction.

## Table

```quarry-table
head:
- Force on a book that lies on a table
- Given by
- Its third-law partner
rows:
- - the pull of the Earth, called its weight, downward
  - the Earth
  - the book pulls the Earth upward
- - the table's push, upward
  - the table
  - the book pushes the table downward
```

## Worked example

```quarry-example
id: physics-1/forces-and-newtons-laws/newtons-laws-and-free-body-diagrams/example
title: A rowboat on a towrope
q: A 160 kg rowboat floats on a still canal. A level rope pulls it forward with 90 N, and the water drags it back with 26 N. What is its acceleration?
steps:
- do: Draw the boat alone. The Earth pulls it down, the water holds it up, the rope pulls it forward and the water drags it back.
  because: Each arrow is given by something outside the boat.
- do: 'Up and down: ΣF_{y} = 0, so the two vertical forces cancel.'
  because: The boat does not accelerate up or down.
- do: 'Along the canal, with forward positive: ΣF_{x} = 90 − 26 = +64 N.'
  because: The rope pulls forward and the drag points backward.
- do: a_{x} = [[64 N|160 kg]] = +0.40 m/s².
  because: ΣF_{x} = ma_{x}, solved for a_{x}.
a: "0.40 m/s² forward"
check: Speeding up 160 kg at 0.40 m/s² takes 160 × 0.40 = 64 N, and 26 N more cancels the drag. Together that is 90 N, the pull of the rope.
visual:
  kind: vector_plane
  params:
    arrows:
    - - 0
      - 0
      - 4.5
      - 0
      - "90 N"
    - - 0
      - 0
      - -1.3
      - 0
      - "26 N"
    guides: []
    angle: []
  caption: The forces along the canal, 20 N to a square. The vertical ones cancel and are left out here.
```

## The trap

Drawing a force that nothing gives. A ball that has left your hand has no "force of the throw" on it, however fast it flies: the hand pushed only while it touched the ball. Before you keep an arrow, name the thing that gives it. If you cannot, erase it. The product ma is not one of the arrows either. It is what the arrows add up to.

## Other ways to see it

```quarry-ways
- label: As a tug of war
  text: Two teams pull on the two ends of a rope, with 300 N each. The net force along the rope is 0, so if the rope was still, it stays still. Now one more hand adds 20 N on the right. The net force is 20 N to the right, not 320 N. What counts is what is left after the arrows are added.
- label: With one force and many masses
  text: Pull carts of different mass with the same net force of 12 N. Twice the mass gets half the acceleration, because the same force has twice as much to move.
  visual:
    kind: fntable
    params:
      in: mass (kg)
      out: a (m/s²)
      x:
      - 1
      - 2
      - 3
      - 4
      - 6
      "y":
      - 12
      - 6
      - 4
      - 3
      - 2
    caption: A net force of 12 N on five masses. In every column, mass times acceleration is 12.
- label: By swapping the names
  text: Every force has a partner. To find it, say the force as a sentence and swap the two names. "The foot pushes the ball forward" becomes "the ball pushes the foot backward". Both are true at the same moment, with the same number of newtons.
```

## Common mistakes

```quarry-counter
- wrong: A thing that moves straight ahead at a steady speed needs a net force to keep going.
  why: A net force changes the velocity. Here the velocity is not changing.
  right: At a steady velocity the net force is 0. The engine of a car on a straight, level road only cancels what holds the car back.
- wrong: When a bus bumps into a bicycle, the bus pushes harder than the bicycle does.
  why: The two pushes are a third-law pair, so they have the same size.
  right: The forces are equal. The bicycle's velocity changes far more because its mass is far smaller.
- wrong: A book rests on a table because its weight and the table's push are a third-law pair.
  why: The forces of a pair act on two different things. These two both act on the book.
  right: They cancel because the book does not accelerate. That is the second law with a = 0.
```

## Tips

- Draw the acceleration beside the diagram, never on it.
- Turn grams into kilograms before you use ΣF = ma, or the answer is not in newtons.

## Reminders

```quarry-remind
- skill: Vectors and components
  text: 'Arrows add axis by axis: (3, 0) and (−1, 2) make (2, 2).'
- skill: Position, velocity and acceleration
  text: Acceleration is the rate at which velocity changes. A change of direction counts as well as a change of speed.
```

## Practice ladder

```quarry-ladder
- id: physics-1/forces-and-newtons-laws/newtons-laws-and-free-body-diagrams/ladder/rung-1-the-force-behind-an-acceleration
  title: 'Rung 1: the force behind an acceleration'
  q: A 0.15 kg toy car speeds up at 4.0 m/s² along the floor. What is the net force on it?
  steps:
  - do: ΣF = ma = 0.15 kg × 4.0 m/s².
    because: The mass and the acceleration are known, and the second law ties them to the net force.
  - do: "0.15 × 4.0 = 0.60, so ΣF = 0.60 N."
    because: "1 kg·m/s² is 1 N."
  a: "0.60 N, in the direction in which it speeds up"
  check: '[[0.60 N|0.15 kg]] = 4.0 m/s².'
- id: physics-1/forces-and-newtons-laws/newtons-laws-and-free-body-diagrams/ladder/rung-2-steady-motion
  title: 'Rung 2: steady motion'
  q: A cable car cabin moves in a straight, level line at a steady 5 m/s. The cable pulls it forward with 1,900 N. How large are the forces that hold it back, taken together?
  steps:
  - do: a = 0.
    because: Neither the speed nor the direction changes.
  - do: ΣF_{x} = 1,900 N − F_{back} = 0, so F_{back} = 1,900 N.
    because: With no acceleration the net force is 0, whatever the speed.
  a: "1,900 N"
  check: "1,900 − 1,900 = 0 N, and 0 divided by any mass is an acceleration of 0. That is what steady motion in a straight line asks for."
- id: physics-1/forces-and-newtons-laws/newtons-laws-and-free-body-diagrams/ladder/rung-3-two-directions-at-once
  title: 'Rung 3: two directions at once'
  q: The air pushes straight up on the rotors of a 2.5 kg drone with 30 N. The Earth pulls it down with 24.5 N, and the wind pushes it east with 4.0 N. Find its acceleration.
  steps:
  - do: 'East: a_{x} = [[4.0|2.5]] = 1.6 m/s².'
    because: The wind gives the only force along this axis.
  - do: 'Up: ΣF_{y} = 30 − 24.5 = 5.5 N, so a_{y} = [[5.5|2.5]] = 2.2 m/s².'
    because: Up is positive, and the pull of the Earth points down.
  - do: 'Size: √{1.6² + 2.2²} = √{7.4} ≈ 2.72 m/s².'
    because: The two components are the legs of a right triangle.
  - do: 'Direction: tan θ = [[2.2|1.6]] = 1.375, so θ ≈ 54° above east.'
    because: Both components are positive, so the arrow points up and to the east.
  a: about 2.72 m/s², 54° above the horizontal toward the east
  check: The net force is √{4.0² + 5.5²} ≈ 6.80 N, and 6.80 ÷ 2.5 ≈ 2.72 m/s².
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 1.6
        - 0
        - "1.6"
      - - 1.6
        - 0
        - 1.6
        - 2.2
        - "2.2"
      - - 0
        - 0
        - 1.6
        - 2.2
        - a
      guides: []
      angle: []
    caption: "1.6 m/s² to the east and 2.2 m/s² upward, placed head to tail, make the acceleration a."
- id: physics-1/forces-and-newtons-laws/newtons-laws-and-free-body-diagrams/ladder/rung-4-one-push-two-accelerations
  title: 'Rung 4: one push, two accelerations'
  q: You stand still on a raft and push a floating log away with a level pole whose mass is small enough to leave out. You and the raft move as one, with a mass of 240 kg, and the log has 90 kg. While you push with 54 N, what are the accelerations of the log and of the raft? Leave out the drag of the water.
  steps:
  - do: 'The log: a = [[54|90]] = 0.60 m/s², away from the raft.'
    because: Your push is the only level force on the log.
  - do: 'The force on you and the raft: 54 N, the other way.'
    because: 'Third law: the log pushes back on the pole with 54 N. The pole has next to no mass, so it passes the same push on to you.'
  - do: 'The raft: a = [[54|240]] = 0.225 m/s², away from the log.'
    because: The same force has more mass to move.
  a: |-
    the log: 0.60 m/s²
    the raft: 0.225 m/s² the other way
  check: 'With equal forces the accelerations stand in the opposite ratio to the masses: 0.60 ÷ 0.225 ≈ 2.67, and 240 ÷ 90 ≈ 2.67.'
- id: physics-1/forces-and-newtons-laws/newtons-laws-and-free-body-diagrams/ladder/rung-5-a-slanted-pull
  title: 'Rung 5: a slanted pull'
  q: You pull the handle of a 25 kg cart with 60 N, 35° above the horizontal. The level path holds the cart back with 14 N, and the wheels stay on the path. What is its acceleration?
  steps:
  - do: 'Forward part of the pull: 60 cos 35° ≈ 49.15 N.'
    because: The angle is measured from the horizontal, so the horizontal component takes the cosine.
  - do: ΣF_{x} = 49.15 − 14 = 35.15 N.
    because: The path pushes backward.
  - do: a_{x} = [[35.15|25]] ≈ 1.41 m/s².
    because: The upward part of the pull, about 34.4 N, takes some load off the path. It does not push the cart forward.
  a: about 1.41 m/s² forward
  check: "25 × 1.406 ≈ 35.15 N speeds the cart up, and 14 N more meets the push of the path. Together that is 49.15 N, the forward part of the pull."
```

## Flash cards

```quarry-flash
- id: physics-1/forces-and-newtons-laws/newtons-laws-and-free-body-diagrams/flash/an-object-moves-at-7-m-s
  q: An object moves at 7 m/s and the net force on it is 0. What will it do next?
  a: It keeps moving at 7 m/s in the same direction.
- id: physics-1/forces-and-newtons-laws/newtons-laws-and-free-body-diagrams/flash/a-net-force-of-18-n
  q: A net force of 18 N acts on 4.5 kg. What is the acceleration?
  a: "4 m/s², because 18 ÷ 4.5 = 4."
- id: physics-1/forces-and-newtons-laws/newtons-laws-and-free-body-diagrams/flash/the-earth-pulls-an-apple-down
  q: The Earth pulls an apple down with 1.5 N. What is the partner of this force?
  a: The apple pulls the Earth up with 1.5 N.
```
