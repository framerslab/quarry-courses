---
id: "310c439f-0afe-519a-9f26-59db7a5de11f"
slug: unit-cells-and-crystal-density
title: Unit cells and the density of a crystal
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/gases-solids-and-solutions/unit-cells-and-crystal-density
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Unit cells and the density of a crystal

## In plain words

You can describe a tiled floor with one tile and the instruction to repeat it. A crystal works the same way in three dimensions. Its **unit cell** is a small box that builds the whole crystal when copies of it are stacked face to face. Many metals have one of two cubic cells. A body-centered cube has an atom at each corner and one in the middle. A face-centered cube has an atom at each corner and one in the center of each face. An atom on the outside of the box is shared with the boxes next door, so only part of it belongs to your cell. Count the parts, find their mass, divide by the volume of the box, and you have the density of the metal.

## Picture

```quarry-visual
kind: fraction_bars
params:
  fractions:
  - - 1
    - 8
  - - 1
    - 4
  - - 1
    - 2
  - - 1
    - 1
caption: 'How much of an atom belongs to one cubic cell: 1/8 at a corner, 1/4 on an edge, 1/2 on a face, and all of it inside.'
```

![Fraction bars for 1/8, 1/4, 1/2 and 1/1.](./assets/diagrams/unit-cells-and-crystal-density-picture-1.svg)

## Why it works

An atom on a boundary is divided equally among the cells that touch it. When the boxes fill space, every piece is then counted once and none twice, so one cell has the density of the whole crystal. The size of an atom follows from the line along which atoms touch. In a face-centered cube they touch across a face. By Pythagoras's rule that line is √{a² + a²} = √{2}a long, where a is the edge, and it holds 4 radii. In a body-centered cube they touch from corner to corner through the middle, along a line √{2a² + a²} = √{3}a long that also holds 4 radii. The space filled is the volume of the cell's z spheres divided by the volume of the cell: z × [[4|3]]πr³ ÷ a³. For the simple cube, z = 1 and r = [[a|2]], which gives [[π|6]] = 0.524.

## The rule

For a cubic cell with edge a, the atoms that belong to it number z = [[corners|8]] + [[edges|4]] + [[faces|2]] + inside. Its density is d = [[zM|N_{A}a³]], where M is the molar mass and N_{A} = 6.022 × 10^{23} per mole. For a compound, count each kind of ion on its own. Then z is the number of formula units in the cell, and M is the molar mass of the formula. With M in g/mol and a in centimeters, d comes out in g/cm³. The **coordination number** is the number of nearest neighbors that each atom has.

## How to do it

1. Count the atoms at corners, on edges, on faces and inside, and multiply by [[1|8]], [[1|4]], [[1|2]] and 1.
2. Find the mass in the cell: z times the molar mass, divided by N_{A}.
3. Convert the edge to centimeters, with 1 pm = 10^{−10} cm, and cube it.
4. Divide the mass by the volume.
5. For a radius, use the line along which the atoms touch: r = [[√{3}a|4]] for body-centered, r = [[√{2}a|4]] for face-centered.

## Table

```quarry-table
head:
- Cubic cell of equal atoms that touch
- Atoms in it, z
- Coordination number
- Radius
- Space filled
rows:
- - 'Simple: corners only'
  - "1"
  - "6"
  - '[[a|2]]'
  - "52.4%"
- - Body-centered
  - "2"
  - "8"
  - '[[√{3}a|4]]'
  - "68.0%"
- - Face-centered
  - "4"
  - "12"
  - '[[√{2}a|4]]'
  - "74.0%"
```

## Worked example

```quarry-example
id: general-chemistry/gases-solids-and-solutions/unit-cells-and-crystal-density/example
title: Aluminum from its cell
q: Aluminum (26.98 g/mol) has a face-centered cubic cell with an edge of 404.9 pm. Find its density.
steps:
- do: z = 8 × [[1|8]] + 6 × [[1|2]] = 4 atoms.
  because: Corners count an eighth and faces a half.
- do: Mass = [[4 × 26.98|6.022 × 10^{23}]] = 1.792 × 10^{−22} g.
  because: The molar mass over N_{A} is the mass of one atom.
- do: a = 404.9 × 10^{−10} cm = 4.049 × 10^{−8} cm, and a³ = 6.638 × 10^{−23} cm³.
  because: Convert first, then cube.
- do: d = [[1.792 × 10^{−22} g|6.638 × 10^{−23} cm³]] = 2.70 g/cm³.
  because: Density is mass over volume.
a: "2.70 g/cm³"
check: The density that is measured on a block of aluminum is 2.70 g/cm³. If you had counted 14 whole atoms, you would have found 9.45, which is denser than iron.
```

## The trap

Cubing the edge in picometers and converting afterward by 10^{−10}. The conversion has to be cubed as well: 1 pm³ = 10^{−30} cm³. Convert the edge first and the slip cannot happen.

## Other ways to see it

```quarry-ways
- label: As sugar cubes
  text: Stack sugar cubes into a solid block and pick a corner deep inside it. Eight cubes meet at that point. Pick a point on an edge and four cubes meet. Pick a point on a face and two do. An atom centered there is split evenly among them.
- label: As a count
  text: The table shares each atom among the boxes that touch it. You can check it with no sharing at all. Slide the box a little, so that no center lies on its surface, and count the centers inside. One corner atom and three face atoms have come in whole, 4 in all, and the rest are outside.
  visual:
    kind: value_rows
    params:
      headings:
      - Place
      - Count
      - Total
      rows:
      - - Corners
        - "8 × 1/8"
        - "1"
      - - Faces
        - "6 × 1/2"
        - "3"
      - - In all
        - ""
        - "4"
      focus:
      - 3
    caption: The atoms that belong to one face-centered cubic cell.
```

## Common mistakes

```quarry-counter
- wrong: A face-centered cubic cell holds 8 + 6 = 14 atoms.
  why: Those 14 atoms are shared with the cells around it.
  right: It holds [[8|8]] + [[6|2]] = 4 atoms.
- wrong: In a body-centered cube the corner atoms touch each other along the edge.
  why: 'The atom in the middle holds the corners apart. The edge is longer than 2 radii: a = [[4r|√{3}]] = 2.31r.'
  right: Each corner atom touches the atom in the middle, along the line through the middle of the cube.
```

## Tips

- Simple, body-centered, face-centered: 1, 2, 4 atoms.
- z must come out very close to a whole number. If it does not, look for a slip in the units.

## Reminders

```quarry-remind
- skill: The Avogadro constant
  text: One mole is 6.022 × 10^{23} atoms, so one aluminum atom has a mass of [[26.98|6.022 × 10^{23}]] = 4.480 × 10^{−23} g.
- skill: Cubing a power of ten
  text: (4 × 10^{−8})³ = 64 × 10^{−24} = 6.4 × 10^{−23}.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/gases-solids-and-solutions/unit-cells-and-crystal-density/ladder/rung-1-count-an-unusual-cell
  title: 'Rung 1: count an unusual cell'
  q: A box-shaped cell has an atom at each of its 8 corners and one in the center of its top face and of its bottom face. How many atoms belong to it?
  steps:
  - do: 'Corners: 8 × [[1|8]] = 1.'
    because: Eight cells meet at each corner.
  - do: 'Faces: 2 × [[1|2]] = 1.'
    because: Two cells share each face.
  - do: z = 1 + 1 = 2.
    because: Add the parts.
  a: "2 atoms"
  check: Slide the box a little in all three directions. Now the centers of two atoms lie inside it and none on its surface.
- id: general-chemistry/gases-solids-and-solutions/unit-cells-and-crystal-density/ladder/rung-2-a-radius-from-an-edge
  title: 'Rung 2: a radius from an edge'
  q: Molybdenum has a body-centered cubic cell with an edge of 314.7 pm. What is the radius of a molybdenum atom?
  steps:
  - do: The atoms touch along the line through the middle of the cube, so 4r = √{3}a.
    because: That line crosses one corner radius, the whole middle atom and another corner radius.
  - do: r = [[√{3} × 314.7|4]] = 136.3 pm.
    because: √{3} = 1.7321.
  a: "136.3 pm"
  check: "4 × 136.3 = 545.2, and √{3} × 314.7 = 545.1."
- id: general-chemistry/gases-solids-and-solutions/unit-cells-and-crystal-density/ladder/rung-3-find-the-cell-from-the-density
  title: 'Rung 3: find the cell from the density'
  q: 'Palladium (106.4 g/mol) has a density of 12.0 g/cm³ and a cubic cell with an edge of 389.0 pm. Which of these cubic cells is it: simple, body-centered or face-centered?'
  steps:
  - do: a³ = (3.890 × 10^{−8} cm)³ = 5.886 × 10^{−23} cm³.
    because: "389.0 pm is 3.890 × 10^{−8} cm."
  - do: Mass in the cell = 12.0 × 5.886 × 10^{−23} = 7.06 × 10^{−22} g.
    because: Mass is density times volume.
  - do: One atom has a mass of [[106.4|6.022 × 10^{23}]] = 1.767 × 10^{−22} g, so z = [[7.06|1.767]] = 4.00.
    because: Divide the mass in the cell by the mass of one atom.
  a: Face-centered cubic, with 4 atoms in the cell
  check: Four atoms in the cell give [[4 × 1.767 × 10^{−22} g|5.886 × 10^{−23} cm³]] = 12.0 g/cm³, the measured density. A body-centered cell of this size would hold 2 atoms and have a density of 6.0 g/cm³.
- id: general-chemistry/gases-solids-and-solutions/unit-cells-and-crystal-density/ladder/rung-4-a-cell-of-ions
  title: 'Rung 4: a cell of ions'
  q: In magnesium oxide, MgO (40.30 g/mol), O²⁻ ions sit at the corners and face centers of a cube, and Mg²⁺ ions sit at the middle of each of the 12 edges and at the center. The edge is 421.3 pm. How many MgO units are in the cell, and what is the density?
  steps:
  - do: 'O²⁻: 8 × [[1|8]] + 6 × [[1|2]] = 4. Mg²⁺: 12 × [[1|4]] + 1 = 4.'
    because: Four cells share each edge.
  - do: Mass = [[4 × 40.30|6.022 × 10^{23}]] = 2.677 × 10^{−22} g.
    because: Four units of MgO.
  - do: a³ = (4.213 × 10^{−8} cm)³ = 7.478 × 10^{−23} cm³, so d = [[2.677 × 10^{−22}|7.478 × 10^{−23}]] = 3.58 g/cm³.
    because: Mass over volume.
  a: "4 units of MgO, and 3.58 g/cm³"
  check: 'From the density back to the count: 3.58 × 7.478 × 10^{−23} × 6.022 × 10^{23} ÷ 40.30 ≈ 4.00 units in the cell. Four of each ion is a ratio of 1 to 1, as in MgO.'
```

## Flash cards

```quarry-flash
- id: general-chemistry/gases-solids-and-solutions/unit-cells-and-crystal-density/flash/how-much-of-a-corner-atom
  q: How much of a corner atom belongs to one cubic cell?
  a: One eighth, because 8 cells meet at a corner.
- id: general-chemistry/gases-solids-and-solutions/unit-cells-and-crystal-density/flash/how-many-atoms-belong-to-a
  q: How many atoms belong to a body-centered cubic cell?
  a: "2: one from the 8 corners and one in the middle."
- id: general-chemistry/gases-solids-and-solutions/unit-cells-and-crystal-density/flash/what-is-the-coordination-number-of
  q: What is the coordination number of an atom in a crystal?
  a: The number of nearest neighbors it has.
```
