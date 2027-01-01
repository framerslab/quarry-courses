---
id: "821b7978-7eaa-5781-aa56-a50061dbd4bc"
slug: electric-fields-and-dipoles
title: Electric fields and dipoles
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/electrostatics-and-electric-fields/electric-fields-and-dipoles
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Electric fields and dipoles

## In plain words

Bring a charged balloon near your arm and the hairs rise before it touches you. The balloon has changed the space around it. That change is the **electric field**. At every point it says how hard, and which way, each coulomb of positive charge placed there would be pushed. The charges that make the field are its sources. Any other charge q placed in the field feels the force F = qE. A field of 500 N/C pushes a charge of +2 nC with 1,000 nN along the field, and a charge of −2 nC equally hard the other way. Two charges of equal size and opposite sign, held a small distance apart, make an **electric dipole**. Many molecules are dipoles, and water is one of them.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 3
    - 9
    - 3
    - field
  - - 4
    - 1
    - 7
    - 1
    - on +2 nC
  - - 4
    - -1
    - 1
    - -1
    - on −2 nC
  guides: []
  angle: []
caption: The field points to the right. It pushes the positive charge to the right and the negative charge to the left, equally hard.
```

![field from (0, 3) to (9, 3). on +2 nC from (4, 1) to (7, 1). on −2 nC from (4, −1) to (1, −1).](./assets/diagrams/electric-fields-and-dipoles-picture-1.svg)

## Why it works

Coulomb's law gives the force on a charge q at the distance r from a source Q: kQq/r². Divide by q and you get kQ/r², which does not mention q. So the field belongs to the source, and it is there whether or not a second charge feels it. Fields from several sources add as arrows, because the forces do. The charge you imagine for measuring a field is called a test charge. Think of it as tiny, so that it does not push the sources out of place.

## The rule

E = [[F|q]], in newtons per coulomb (N/C). The force on a charge q is F = qE: along the field when q is positive, against it when q is negative. A point charge of size Q makes a field of size E = [[kQ|r²]], pointing away from a positive charge and toward a negative one. The **dipole moment** of charges +q and −q a distance d apart has the size p = qd and points from −q to +q.

## How to do it

1. Mark the point where you want the field. No charge has to be there.
2. From that point, draw one arrow for each source: away from a positive charge, toward a negative one.
3. Find the size of each arrow from E = [[kQ|r²]], with r measured from that source to the point.
4. Look for parts that cancel before you compute anything. Where the sources mirror each other, one part often adds to zero.
5. Add the x parts and the y parts that are left. Multiply by q at the end if a force is asked for.

## Worked example

```quarry-example
id: physics-2/electrostatics-and-electric-fields/electric-fields-and-dipoles/example
title: Beside a dipole
q: A charge of +5.0 nC sits at (0, 6.0 cm) and a charge of −5.0 nC at (0, −6.0 cm). Find the electric field at the point P, (8.0 cm, 0).
steps:
- do: Each charge is √{6.0² + 8.0²} = 10 cm = 0.10 m from P.
  because: The origin, P and either charge form a right triangle with legs of 6.0 cm and 8.0 cm.
- do: Each charge makes a field of size [[(8.99 × 10^{9})(5.0 × 10^{−9})|0.10²]] = 4,495 N/C at P.
  because: The two sizes and the two distances are equal.
- do: The field of the positive charge points right and down. The field of the negative charge points left and down. The x parts cancel.
  because: One arrow points away from the upper charge and the other toward the lower one, at the same slant.
- do: E = 2 × 0.60 × 4,495 = 5.4 × 10^{3} N/C, straight down.
  because: Each arrow drops 6.0 for each 10 of its length, so its y part is 0.60 of its size, and the two y parts add.
a: "5.4 × 10^{3} N/C in the −y direction, opposite to the dipole moment"
check: The steps multiply out to E = 2 · [[kq|R²]] · [[d/2|R]] = [[kp|R³]], with R = 0.10 m. Here p = (5.0 × 10^{−9})(0.12) = 6.0 × 10^{−10} C·m, and [[(8.99 × 10^{9})(6.0 × 10^{−10})|0.10³]] = 5.4 × 10^{3} N/C.
visual:
  kind: vector_plane
  params:
    arrows:
    - - 8
      - 0
      - 12
      - -3
      - from +
    - - 8
      - 0
      - 4
      - -3
      - from −
    - - 8
      - 0
      - 8
      - -6
      - total
    - - 0
      - -6
      - 0
      - 6
      - p
    guides:
    - - 0
      - 6
      - 8
      - 0
    - - 0
      - -6
      - 8
      - 0
    angle: []
  caption: The arrow p runs from the negative charge up to the positive one. At P the sideways parts of the two fields cancel and the downward parts add.
```

## The trap

Sending a negative charge along the field. The field shows the push on a positive charge. An electron is pushed straight against it.

## Other ways to see it

```quarry-ways
- label: As a wind map
  text: 'A wind map shows an arrow at every town. The wind at a town is there whether or not anybody is flying a kite. The electric field is such a map: one arrow at each point of space, for the push on each coulomb of positive charge there.'
- label: As a price for each unit
  text: If apples cost $3 a pound, your bill depends on how many pounds you buy, but the price does not. The field E is the price, in newtons for each coulomb. The charge q is the amount. The force F = qE is the bill.
- label: With numbers
  text: At one spot near a charged bead you test three small charges. Divide each force by its charge and you get 4,000 N/C each time. That one number is the size of the field there.
  visual:
    kind: fntable
    params:
      in: q (nC)
      out: F (µN)
      x:
      - 1
      - 2
      - 5
      "y":
      - 4
      - 8
      - 20
    caption: 'Force on three test charges at the same spot: F ÷ q is 4 µN for each nC, which is 4,000 N/C.'
```

## Going further

```quarry-parts
- title: Field lines
  plain: You cannot draw an arrow at every point, so draw lines that run along the field. A line starts on a positive charge or comes in from far away. It ends on a negative charge or runs off into the distance. In empty space a line can begin or end only at a point where the field is zero. Where the lines crowd together the field is strong. Where they spread apart it is weak.
  facts:
  - The field at a point has the direction of the line through it.
  - Two lines never cross where there is a field, because the field at a point has only one direction.
  - A line is in general not the path of a moving charge. It shows which way a positive charge is pushed, and the push changes the velocity that the charge already has.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 2
        - 0
        - 6
        - 0
        - near
      - - 0
        - 2
        - 0
        - 6
        - near
      - - -4
        - 0
        - -5
        - 0
        - far
      - - 0
        - -4
        - 0
        - -5
        - far
      guides: []
      angle: []
    caption: A positive charge sits at the center. The field points away from it on every side. At twice the distance the arrow is one quarter as long.
- title: Far from a dipole
  plain: Far away, the two charges of a dipole are at almost the same distance from you, so their fields almost cancel. What is left fades as [[1|r³]], faster than the field of one charge. Take a point on the line through both charges, and let each charge be a distance a from the middle, so d = 2a. The two fields differ by [[kq|(r − a)²]] − [[kq|(r + a)²]] = [[4kqar|(r² − a²)²]]. For r much larger than a, this is close to [[4kqa|r³]], which is [[2kp|r³]].
  facts:
  - 'On the line through the charges, far away: E ≈ [[2kp|r³]], in the direction of p.'
  - 'Beside the dipole, level with its middle and far away: E ≈ [[kp|r³]], opposite to p.'
  visual:
    kind: value_rows
    params:
      headings:
      - Distance
      - One charge
      - Dipole
      rows:
      - - r
        - "1"
        - "1"
      - - "2r"
        - "1/4"
        - "1/8"
      - - "3r"
        - "1/9"
        - "1/27"
      focus: []
    caption: Each column starts at 1 at the distance r. The field of a dipole fades faster than the field of a single charge.
```

## Common mistakes

```quarry-counter
- wrong: There is no charge at the point P, so there is no field at P.
  why: The field at P is made by the sources, wherever they are.
  right: A field can fill empty space. A charge at P would feel it, and no charge is needed for it to be there.
- wrong: Halfway between +q and −q the two fields cancel.
  why: The field of +q points away from it, and the field of −q points toward −q. Between them those are the same direction.
  right: Halfway between them the fields add, and the total points from +q to −q.
```

## Tips

- Away from plus, toward minus.
- Read N/C as "newtons for each coulomb": multiply by coulombs and you have newtons.

## Reminders

```quarry-remind
- skill: Charge and Coulomb's law
  text: The force between Q and q is [[kQq|r²]]; the field of Q is the same formula with q divided out.
- skill: Splitting an arrow into parts
  text: Add x parts with x parts and y parts with y parts. Sizes add by themselves only when the arrows point the same way.
```

## Practice ladder

```quarry-ladder
- id: physics-2/electrostatics-and-electric-fields/electric-fields-and-dipoles/ladder/rung-1-from-field-to-force
  title: 'Rung 1: from field to force'
  q: The electric field at a spot is 250 N/C and points north. What force acts on a dust grain there that carries −8.0 nC?
  steps:
  - do: The size is F = qE = (8.0 × 10^{−9})(250) = 2.0 × 10^{−6} N.
    because: The field is the force on each coulomb.
  - do: The force points south.
    because: The charge is negative, so it is pushed against the field.
  a: "2.0 × 10^{−6} N to the south"
  check: '[[2.0 × 10^{−6} N|8.0 × 10^{−9} C]] = 250 N/C.'
- id: physics-2/electrostatics-and-electric-fields/electric-fields-and-dipoles/ladder/rung-2-read-the-source
  title: 'Rung 2: read the source from its field'
  q: At 10 cm from a small bead the field is 1.8 × 10^{3} N/C and points toward the bead. What charge does the bead carry, and what is the field 30 cm from it?
  steps:
  - do: Q = [[Er²|k]] = [[(1.8 × 10^{3})(0.10)²|8.99 × 10^{9}]] = 2.0 × 10^{−9} C in size.
    because: Solve E = [[kQ|r²]] for Q.
  - do: The bead carries −2.0 nC.
    because: The field points toward a negative charge.
  - do: At 30 cm the field is 1.8 × 10^{3} ÷ 9 = 2.0 × 10^{2} N/C, toward the bead.
    because: Three times the distance divides the field by 3².
  a: −2.0 nC, and 2.0 × 10^{2} N/C toward the bead
  check: 'Forward: [[(8.99 × 10^{9})(2.0 × 10^{−9})|0.10²]] = 1.8 × 10^{3} N/C, the given field, and with 0.30 m in place of 0.10 m it is 2.0 × 10^{2} N/C. Around a negative charge the field points toward it, as the question says.'
- id: physics-2/electrostatics-and-electric-fields/electric-fields-and-dipoles/ladder/rung-3-where-the-field-is-zero
  title: 'Rung 3: where the field is zero'
  q: A charge of +9.0 nC sits at x = 0 and a charge of −4.0 nC at x = 10 cm. At which point on the x axis is the total field zero?
  steps:
  - do: Between the charges the field cannot be zero.
    because: 'There, both fields point to the right: away from the positive charge and toward the negative one.'
  - do: To the left of x = 0 it cannot be zero either.
    because: There, the larger charge is also the nearer one, so its field is always the larger.
  - do: 'To the right of x = 10 cm the two fields are opposite. Set their sizes equal, with x in centimeters: [[9.0|x²]] = [[4.0|(x − 10)²]].'
    because: k and the factor for nanocoulombs stand on both sides and cancel, and so does the factor for centimeters.
  - do: 'Take square roots: [[3.0|x]] = [[2.0|x − 10]], so 3.0x − 30 = 2.0x and x = 30 cm.'
    because: Both x and x − 10 are positive here, so the positive roots are the ones to use.
  a: x = 30 cm, on the far side of the smaller charge
  check: '[[9.0|30²]] = 0.010 and [[4.0|20²]] = 0.010.'
- id: physics-2/electrostatics-and-electric-fields/electric-fields-and-dipoles/ladder/rung-4-a-small-dipole-from-far-away
  title: 'Rung 4: a small dipole from far away'
  q: Charges of +3.0 nC and −3.0 nC are 2.0 mm apart. Find the field 10 cm from their middle, on the line through both charges and on the side of the positive one. Compare it with the field that the positive charge would make alone at 10 cm.
  steps:
  - do: p = qd = (3.0 × 10^{−9})(2.0 × 10^{−3}) = 6.0 × 10^{−12} C·m.
    because: The distance between the charges goes in as meters.
  - do: E ≈ [[2kp|r³]] = [[2(8.99 × 10^{9})(6.0 × 10^{−12})|0.10³]] = 108 N/C, away from the dipole.
    because: "10 cm is 50 times the 2.0 mm between the charges, so the far formula applies, and on the line through the charges the field runs along p."
  - do: Alone, the positive charge gives [[(8.99 × 10^{9})(3.0 × 10^{−9})|0.10²]] = 2,697 N/C, about 25 times as much.
    because: The negative charge cancels most of its field.
  a: About 108 N/C, pointing away from the dipole. The positive charge alone would give about 2,700 N/C.
  check: 'Subtract the two fields without the far formula: (8.99 × 10^{9})(3.0 × 10^{−9})([[1|0.099²]] − [[1|0.101²]]) = 107.9 N/C.'
```

## Flash cards

```quarry-flash
- id: physics-2/electrostatics-and-electric-fields/electric-fields-and-dipoles/flash/what-does-a-field-of-1
  q: What does a field of 1 N/C pointing east mean?
  a: Each coulomb of positive charge placed there would be pushed east with 1 newton.
- id: physics-2/electrostatics-and-electric-fields/electric-fields-and-dipoles/flash/what-does-it-mean-when-field
  q: What does it mean when field lines crowd together?
  a: The field is strong there.
- id: physics-2/electrostatics-and-electric-fields/electric-fields-and-dipoles/flash/which-way-does-a-dipole-moment
  q: Which way does a dipole moment point?
  a: From the negative charge to the positive one.
- id: physics-2/electrostatics-and-electric-fields/electric-fields-and-dipoles/flash/what-is-the-size-of-the
  q: What is the size of the field at a distance r from a point charge of size Q?
  a: E = [[kQ|r²]].
```
