---
id: bbf52aba-01db-5b64-9978-113f596f0b1c
slug: vectors-and-components
title: Vectors and components
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/kinematics-and-vectors/vectors-and-components
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Vectors and components

## In plain words

Some quantities need a direction as well as a size. "Walk 50 meters" does not tell a friend where you will be; "walk 50 meters toward the river" does. A quantity with a size and a direction is called a **vector**. You draw it as an arrow, and the size, shown by the arrow's length, is its **magnitude**. A quantity that is one number with a unit and no direction, such as a mass or a time, is called a **scalar**. A slanted arrow is awkward to add, so you trade it for two that run along the streets: 4 blocks east and then 3 north end at the same corner. Those two signed numbers, one for each direction, are the vector's **components**.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 0
    - 5
    - 1
    - A
  - - 5
    - 1
    - 4
    - 3
    - B
  - - 0
    - 0
    - 4
    - 3
    - R
  guides:
  - - 4
    - 0
    - 4
    - 3
  angle: []
caption: 'A = (5, 1), then B = (−1, 2) from its head: R runs from the start to the end, (4, 3), and its length is 5.'
```

![A from (0, 0) to (5, 1). B from (5, 1) to (4, 3). R from (0, 0) to (4, 3). Dashed guides: (4, 0) to (4, 3).](./assets/diagrams/vectors-and-components-picture-1.svg)

## Why it works

The arrow is the longest side of a right triangle whose other two sides lie along the axes. Cosine is the side next to the angle over the longest side, and sine is the side across from it over the longest side, so the two sides are A cos θ and A sin θ, and the Pythagorean theorem turns them back into the length. For an arrow that points left or down, the triangle gives the sizes of the components, and the direction gives their signs. Adding works one axis at a time because a step east never changes how far north you are. All the east steps can be counted first and all the north steps after them, and you reach the same corner.

## The rule

Take the +y axis a quarter turn counterclockwise from the +x axis. For a vector of magnitude A at angle θ measured counterclockwise from the +x axis: A_{x} = A cos θ and A_{y} = A sin θ. To add vectors, add the x components and add the y components: R_{x} = A_{x} + B_{x} and R_{y} = A_{y} + B_{y}. To go back, R = √{R_{x}² + R_{y}²}, and tan θ = [[R_{y}|R_{x}]] for R_{x} ≠ 0, with θ chosen so that the arrow points the way the signs of R_{x} and R_{y} show.

## How to do it

1. Draw the axes, say which way is +x and which way is +y, and draw the arrow from the origin.
2. Find an angle under 90° that the arrow makes with one axis. The component along that axis takes the cosine, and the other one takes the sine.
3. Give each component the sign of its direction. With +x right and +y up, left and down are negative. If you use the full counterclockwise angle from +x in the rule instead, the sine and cosine bring the signs with them.
4. To add vectors, add the x components, then add the y components.
5. To go back to an arrow, find R from the squares. Find the angle with tan^{−1} of the sizes, [[&#124;R_{y}&#124;|&#124;R_{x}&#124;]], and use the table to place it in its quadrant. If only R_{y} is 0, the angle is 0° for a positive R_{x} and 180° for a negative one. If only R_{x} is 0, the arrow points straight up or straight down, as the sign of R_{y} shows. If both are 0, nothing is left, and there is no direction to find.

## Table

```quarry-table
head:
- Signs of (R_{x}, R_{y})
- Points
- Angle from +x, with α = tan^{−1}([[&#124;R_{y}&#124;|&#124;R_{x}&#124;]])
rows:
- - (+, +)
  - right and up
  - α
- - (−, +)
  - left and up
  - "180° − α"
- - (−, −)
  - left and down
  - "180° + α"
- - (+, −)
  - right and down
  - "360° − α"
```

## Worked example

```quarry-example
id: physics-1/kinematics-and-vectors/vectors-and-components/example
title: A drone's flight, east and north
q: A drone flies 60 m in a straight line, 35° north of east. How far east and how far north of its start does it end?
steps:
- do: Take +x east and +y north. The angle of 35° is measured from +x.
  because: North of east means starting from east and turning toward north.
- do: 'East: 60 cos 35° ≈ 60 × 0.819 ≈ 49.1 m.'
  because: East is the axis the angle is measured from, so it takes the cosine.
- do: 'North: 60 sin 35° ≈ 60 × 0.574 ≈ 34.4 m.'
  because: North is the other axis, so it takes the sine.
a: about 49.1 m east and 34.4 m north
check: √{49.1² + 34.4²} = √{2,410.81 + 1,183.36} ≈ 59.95, which is 60 m within the rounding.
visual:
  kind: triangle
  params:
    hi:
    - opp
    - adj
    labels:
      opp: "34.4 m north"
      adj: "49.1 m east"
      hyp: "60 m"
  caption: The flight of 60 m is the longest side; θ is 35°.
```

## The trap

Taking the calculator's angle without looking at the signs. A calculator's tan^{−1} answers only between −90° and 90°. For components (−8, 15) it is given [[15|−8]] and answers −61.9°, which points right and down, exactly opposite to the true direction, 118.1°.

## Other ways to see it

```quarry-ways
- label: As shadows
  text: 'Lay the x axis along a floor and stand the y axis up a wall at its end. Hold a stick at a slant in the upright plane that holds both axes. Rays from far away that all fall straight down throw its shadow on the floor, and the length of that shadow is the size of the x component. Rays that all run level along the x direction throw the size of the y component on the wall. The signs come from the way the stick points. Lay the stick flat and the floor shadow is as long as the stick. Stand it upright and the floor shadow shrinks to nothing. Cosine does the same: cos 0° = 1 and cos 90° = 0.'
- label: Head to tail
  text: 'To add two arrows, start the second where the first ends, without turning it. The sum is the one arrow from the first start to the last end. The order does not matter: B and then A ends at the same place.'
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - -1
        - 2
        - B
      - - -1
        - 2
        - 4
        - 3
        - A
      - - 0
        - 0
        - 4
        - 3
        - R
      guides: []
      angle: []
    caption: 'The other order: B = (−1, 2) first and A = (5, 1) second. R is again (4, 3).'
- label: As two columns
  text: 'Write each vector as a row with an x entry and a y entry, and add down the columns: 5 and −1 make 4, 1 and 2 make 3. Nothing in the x column ever touches the y column.'
```

## Common mistakes

```quarry-counter
- wrong: "5 blocks east and 12 blocks north put you 17 blocks from the start, in a straight line."
  why: "17 is the length of the walk. The straight line is the longest side of a right triangle."
  right: √{5² + 12²} = √{169} = 13 blocks.
- wrong: The x component always takes the cosine.
  why: The cosine goes with the axis the angle is measured from. For an angle given from the vertical, that is the y axis.
  right: At 25° from the vertical, the horizontal part is A sin 25°.
```

## Tips

- No component is ever larger in size than the magnitude. If one is, a sine or a cosine went wrong.
- Test the choice of sine or cosine at 0°: the component along the axis you measure from must be the whole vector, and cos 0° = 1.

## Reminders

```quarry-remind
- skill: Right-triangle sine and cosine
  text: The side next to the angle is the longest side times cos θ, and the side across from it is the longest side times sin θ. The tangent of an angle, tan θ, is the side across from it divided by the side next to it, and the calculator key tan^{−1} turns that ratio back into the angle.
- skill: Units and dimensional analysis
  text: Components carry the vector's unit. Bring all of them to one unit before you add.
```

## Practice ladder

```quarry-ladder
- id: physics-1/kinematics-and-vectors/vectors-and-components/ladder/rung-1-an-arrow-along-an-axis
  title: 'Rung 1: an arrow along an axis'
  q: A diver sinks 12 m straight down. With +x to the right and +y up, what are the components of that move?
  steps:
  - do: The x component is 0.
    because: The arrow does not go left or right.
  - do: The y component is −12 m.
    because: Down is the negative direction of y.
  a: (0, −12) m
  check: √{0² + (−12)²} = 12, the length of the move.
- id: physics-1/kinematics-and-vectors/vectors-and-components/ladder/rung-2-from-components-to-an-arrow
  title: 'Rung 2: from components to an arrow'
  q: A vector has components (−8, 15) m. Find its magnitude and its angle from the +x axis.
  steps:
  - do: 'Magnitude: √{(−8)² + 15²} = √{64 + 225} = √{289} = 17 m.'
    because: The components are the two short sides of the right triangle.
  - do: 'Angle of the sizes: tan^{−1}([[15|8]]) ≈ 61.9°.'
    because: Use 8 and 15 without signs, then place the angle.
  - do: The signs (−, +) mean left and up, so the angle is 180° − 61.9° = 118.1°.
    because: "61.9° is measured from the −x axis, and the table gives 180° − α."
  a: "17 m at 118.1° from the +x axis"
  check: "17 cos 118.1° ≈ −8.0 and 17 sin 118.1° ≈ 15.0."
- id: physics-1/kinematics-and-vectors/vectors-and-components/ladder/rung-3-an-angle-from-the-vertical
  title: 'Rung 3: an angle from the vertical'
  q: A cable 4.0 m long runs from the top of a mast down to the right, making 25° with the vertical mast. With +x right and +y up, what are the components of the arrow from the top of the cable to its bottom?
  steps:
  - do: 'Down the mast: 4.0 cos 25° ≈ 3.63 m, so the y component is −3.63 m.'
    because: The angle is measured from the vertical, so the vertical part takes the cosine. It points down.
  - do: 'Out from the mast: 4.0 sin 25° ≈ 1.69 m, so the x component is +1.69 m.'
    because: The horizontal part is across from the angle, so it takes the sine. It points right.
  a: (1.69, −3.63) m
  check: The cable is steep, so the vertical part should be the larger one, and it is. √{1.69² + 3.63²} ≈ 4.0.
- id: physics-1/kinematics-and-vectors/vectors-and-components/ladder/rung-4-add-two-moves
  title: 'Rung 4: add two moves'
  q: A warehouse robot rolls 10 m at 30° from the +x axis, toward +y, then 6.0 m straight in the −x direction. How far from its start is it, and at what angle?
  steps:
  - do: 'First move: (10 cos 30°, 10 sin 30°) ≈ (8.66, 5.00) m. Second move: (−6.0, 0) m.'
    because: The angle is measured from +x. The second move has no y part.
  - do: 'Add the columns: R_{x} = 8.66 − 6.00 = 2.66 m and R_{y} = 5.00 + 0 = 5.00 m.'
    because: Each axis is added on its own.
  - do: R = √{2.66² + 5.00²} ≈ 5.66 m and θ = tan^{−1}([[5.00|2.66]]) ≈ 62.0°.
    because: Both components are positive, so the angle needs no adjustment.
  a: about 5.66 m from the start, at about 62.0° from the +x axis
  check: "5.66 cos 62.0° ≈ 2.66 and 5.66 sin 62.0° ≈ 5.00."
- id: physics-1/kinematics-and-vectors/vectors-and-components/ladder/rung-5-the-change-of-a-vector
  title: 'Rung 5: the change of a vector'
  q: A vector changes from A = (2, −3) to B = (−1, 1). What vector must be added to A to make B, and what is its magnitude?
  steps:
  - do: 'The change is B − A, component by component: (−1 − 2, 1 − (−3)).'
    because: What you add to 2 to reach −1 is −1 − 2, and the y column works the same way.
  - do: (−3, 4), with magnitude √{9 + 16} = 5.
    because: Subtracting −3 adds 3.
  a: (−3, 4), of magnitude 5
  check: '(2, −3) + (−3, 4) = (−1, 1), which is B. For the magnitude: (−3)² + 4² = 9 + 16 = 25 = 5².'
```

## Flash cards

```quarry-flash
- id: physics-1/kinematics-and-vectors/vectors-and-components/flash/an-angle-is-measured-from-the
  q: An angle is measured from the vertical. Which component takes the cosine?
  a: 'The vertical one: the cosine goes with the axis the angle is measured from.'
- id: physics-1/kinematics-and-vectors/vectors-and-components/flash/a-vector-has-components-6-8
  q: A vector has components (−6, −8). What is its magnitude, and which way does it point?
  a: "10, because √{36 + 64} = 10. It points left and down."
- id: physics-1/kinematics-and-vectors/vectors-and-components/flash/what-does-a-vector-have-that
  q: What does a vector have that a scalar does not?
  a: A direction, unless its size is 0.
```

## More pictures

```quarry-visuals
- kind: explorer
  name: point-p
  params:
    x: 4
    "y": 3
  caption: Type the two components as x and y. The r it gives back is the magnitude.
```

![building a right triangle from a point](./assets/diagrams/vectors-and-components-picture-2.svg)
