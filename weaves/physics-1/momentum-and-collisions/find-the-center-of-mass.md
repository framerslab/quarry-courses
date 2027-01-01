---
id: "80657bd8-2f08-5461-82e7-914ab20e0479"
slug: find-the-center-of-mass
title: Finding the center of mass
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/momentum-and-collisions/find-the-center-of-mass
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Finding the center of mass

## In plain words

Lay a hammer across one finger and slide it until it balances. The balance point is not halfway along. It sits close to the head, because most of the mass is there. Inside the hammer, right above your finger, lies the point that stands for where its mass is on average. It is called the **center of mass**. You can also find it on paper. Give each part a position on a ruler, let each position count in proportion to its mass, and take the average. A part with three times the mass pulls the average three times as strongly. The next lesson shows why this one point matters: a thing as a whole moves as if all its mass were there.

## Picture

```quarry-visual
kind: number_line
params:
  lo: 0
  hi: 4
  lo_closed: true
  hi_closed: true
  marks:
  - - 0
    - "1 kg"
  - - 3
    - center of mass
  - - 4
    - "3 kg"
caption: "1 kg at 0 m and 3 kg at 4 m: the center of mass is at 3 m, close to the heavier one."
```

![A number line with the interval \[0, 4\] marked, and a tick at 0, 3 and 4.](./assets/diagrams/find-the-center-of-mass-picture-1.svg)

## Why it works

Think of a thing as cut into equal lumps of 1 kg. The average position of the lumps is the sum of their positions divided by their number. If six lumps lie at one spot, that position enters the sum six times, as 6 × the position. So the sum of mass × position, divided by the total mass, is the average. In a uniform bar, each lump on one side of the middle has a partner equally far away on the other side, so the average is the middle. So a uniform bar, disc or box counts as if all its mass sat at its middle.

## The rule

x_{cm} = [[m_{1}x_{1} + m_{2}x_{2} + ⋯|m_{1} + m_{2} + ⋯]] = [[Σmx|M]], where M is the total mass, and in the same way y_{cm} = [[Σmy|M]]. A uniform bar, disc, ball or box counts as its whole mass at its middle. A hole counts as a piece of negative mass. Wherever you put the zero, the center of mass is the same spot, and it may lie outside the material.

## How to do it

1. Choose a zero and a positive direction. One end, or the middle of one part, saves work.
2. Split the thing into parts whose middles you know, and list the mass and the position of each.
3. Multiply each mass by its position, sign included, and add the products.
4. Divide by the total mass.
5. In a plane, do the same again with the y positions.

## Worked example

```quarry-example
id: physics-1/momentum-and-collisions/find-the-center-of-mass/example
title: The balance point of a mop
q: A mop has a uniform handle, 1.20 m long, with a mass of 0.50 kg. Its wet head, 0.75 kg, is fixed to the lower end and has its center right at that end. How far below the top of the handle is the center of mass of the mop?
steps:
- do: Measure down from the top. The handle is 0.50 kg at 0.60 m, and the head is 0.75 kg at 1.20 m.
  because: A uniform handle counts as its whole mass at its middle.
- do: "0.50 × 0.60 + 0.75 × 1.20 = 0.30 + 0.90 = 1.20 kg·m."
  because: Each position counts in proportion to its mass.
- do: x_{cm} = [[1.20|0.50 + 0.75]] = [[1.20|1.25]] = 0.96 m.
  because: Divide by the total mass.
a: "0.96 m below the top"
check: Measured from that point, the handle's middle is 0.36 m above and the head 0.24 m below. 0.50 × 0.36 = 0.18 and 0.75 × 0.24 = 0.18, so the two sides balance.
visual:
  kind: number_line
  params:
    lo: 0
    hi: 1.2
    lo_closed: true
    hi_closed: true
    marks:
    - - 0.6
      - handle
    - - 0.96
      - CM
    - - 1.2
      - head
  caption: 'The mop laid along a ruler, in meters from the top: handle 0.50 kg at 0.60, head 0.75 kg at 1.20, center of mass (CM) at 0.96.'
```

## The trap

Averaging the positions and leaving out the masses. For the mop that would put the center of mass halfway between 0.60 and 1.20 m, at 0.90 m. The head is heavier than the handle, so the true point, 0.96 m, lies closer to the head. You can count on a plain average only when all the masses are equal.

## Other ways to see it

```quarry-ways
- label: As a balance
  text: 'Measure from the center of mass itself. On its left, 1 kg sits 3 m away, and on its right 3 kg sit 1 m away. Mass times distance is 3 on both sides. That is always so: the two sides match at the center of mass and nowhere else.'
- label: As a part of the way
  text: For two objects, walk from the first toward the second. Stop when you have gone the fraction of the way that is the second one's share of the mass. From 1 kg toward 3 kg, the second has [[3|4]] of the mass, so go [[3|4]] of the 4 m, which is 3 m.
```

## Common mistakes

```quarry-counter
- wrong: The center of mass is always a point of the thing itself.
  why: A uniform ring has its mass spread evenly around an empty middle.
  right: The ring's center of mass is at the center of the hole, where there is no material.
- wrong: The center of mass cuts a thing into two parts of equal mass.
  why: Divide the mop on paper at 0.96 m. The upper part is 0.40 kg of handle. The lower part is 0.10 kg of handle and the 0.75 kg head.
  right: Mass times distance matches on the two sides. The masses themselves need not.
```

## Tips

- Put the zero at the middle of one part, and its product is 0.
- If no part is a hole, the answer must lie between the outermost parts, and with two parts it lies closer to the heavier one. If it does not, look for a slip.

## Reminders

```quarry-remind
- skill: The average of a list
  text: 'Add the numbers and divide by how many there are: the average of 3, 5 and 10 is [[18|3]] = 6.'
```

## Practice ladder

```quarry-ladder
- id: physics-1/momentum-and-collisions/find-the-center-of-mass/ladder/rung-1-two-things-on-a-shelf
  title: 'Rung 1: two things on a shelf'
  q: A 5.0 kg toolbox has its center 0.40 m from the left end of a shelf, and a 3.0 kg drill case has its center 2.0 m from it. Where is the center of mass of the two?
  steps:
  - do: "5.0 × 0.40 + 3.0 × 2.0 = 2.0 + 6.0 = 8.0 kg·m."
    because: Mass times position, for each.
  - do: x_{cm} = [[8.0|8.0]] = 1.0 m.
    because: The total mass is 5.0 + 3.0 = 8.0 kg.
  a: "1.0 m from the left end"
  check: 'The toolbox is 0.60 m to its left and the case 1.0 m to its right: 5.0 × 0.60 = 3.0 × 1.0.'
- id: physics-1/momentum-and-collisions/find-the-center-of-mass/ladder/rung-2-three-lamps-on-a-tray
  title: 'Rung 2: three lamps on a tray'
  q: Measured from one corner of a tray, three small lamps stand at (10, 10) cm, (30, 10) cm and (20, 40) cm. Their masses are 0.20 kg, 0.30 kg and 0.50 kg. Where is the center of mass of the lamps?
  steps:
  - do: 'x: 0.20 × 10 + 0.30 × 30 + 0.50 × 20 = 2 + 9 + 10 = 21.'
    because: Use only the first number of each position.
  - do: 'y: 0.20 × 10 + 0.30 × 10 + 0.50 × 40 = 2 + 3 + 20 = 25.'
    because: The same masses, with the second number of each position.
  - do: 'Divide both by 1.00 kg: (21, 25) cm.'
    because: The total mass is 0.20 + 0.30 + 0.50 = 1.00 kg.
  a: (21, 25) cm
  check: Measured from x = 21, the products are 0.20 × (−11) + 0.30 × 9 + 0.50 × (−1) = −2.2 + 2.7 − 0.5 = 0. Measured from y = 25, they are 0.20 × (−15) + 0.30 × (−15) + 0.50 × 15 = −3 − 4.5 + 7.5 = 0.
- id: physics-1/momentum-and-collisions/find-the-center-of-mass/ladder/rung-3-an-l-shaped-board
  title: 'Rung 3: an L-shaped board'
  q: A uniform board has the shape of an L. It is a square of 40 cm by 40 cm with the upper right quarter, 20 cm by 20 cm, cut away. Where is its center of mass, measured from the lower left corner?
  steps:
  - do: Split it into three squares of 20 cm. Their middles are (10, 10), (30, 10) and (10, 30) cm.
    because: Each square is uniform, so it counts at its middle.
  - do: x_{cm} = [[10 + 30 + 10|3]] = [[50|3]] ≈ 16.7 cm.
    because: The three masses are equal, so the common mass cancels and a plain average is left.
  - do: y_{cm} = [[10 + 10 + 30|3]] ≈ 16.7 cm.
    because: The shape is the same seen from either side.
  a: about (16.7, 16.7) cm
  check: 'With the hole as negative mass: the whole square is 4 parts at 20 cm and the hole is −1 part at 30 cm, so [[4 × 20 − 30|4 − 1]] = [[50|3]] ≈ 16.7 cm.'
- id: physics-1/momentum-and-collisions/find-the-center-of-mass/ladder/rung-4-where-to-put-the-bag
  title: 'Rung 4: where to put the bag'
  q: A uniform plank is 2.0 m long and has a mass of 6.0 kg. Where must a 4.0 kg bag lie, counted to its own center of mass, so that the center of mass of plank and bag is 0.80 m from the left end?
  steps:
  - do: '[[6.0 × 1.0 + 4.0x|10.0]] = 0.80, where x is the bag''s position.'
    because: The plank counts at its middle, 1.0 m, and the total mass is 10.0 kg.
  - do: "6.0 + 4.0x = 8.0, so x = 0.50 m."
    because: Multiply both sides by 10.0, then solve for x.
  a: "0.50 m from the left end"
  check: 'The plank''s middle is 0.20 m to the right of the 0.80 m point and the bag 0.30 m to its left: 6.0 × 0.20 = 4.0 × 0.30 = 1.2.'
```

## Flash cards

```quarry-flash
- id: physics-1/momentum-and-collisions/find-the-center-of-mass/flash/a-2-kg-ball-is-at
  q: A 2 kg ball is at 0 m and a 6 kg ball at 8 m. Where is their center of mass?
  a: At 6 m, because (2 × 0 + 6 × 8) ÷ 8 = 6.
- id: physics-1/momentum-and-collisions/find-the-center-of-mass/flash/how-does-a-uniform-symmetric-piece
  q: How does a uniform bar, disc or box enter the sum for the center of mass?
  a: As its whole mass at its middle.
- id: physics-1/momentum-and-collisions/find-the-center-of-mass/flash/name-a-thing-whose-center-of
  q: Name a thing whose center of mass lies outside its material.
  a: 'A ring: its center of mass is in the middle of the hole.'
```
