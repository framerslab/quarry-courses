---
id: f1b3cfa2-747e-5d51-b27c-83b128fccd86
slug: fields-of-spread-out-charge
title: Fields of spread-out charge
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/electrostatics-and-electric-fields/fields-of-spread-out-charge
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Fields of spread-out charge

## In plain words

A rubbed ruler does not hold its charge at one point. The charge lies all along it. To find the field near the ruler, cut it in your mind into pieces so short that each one acts as a point charge. Each piece makes a small field arrow at the place you ask about. Add all the arrows, and the sum is the field of the ruler. To say how much charge a piece holds, you need the **charge density**: the charge on each meter of a thread, on each square meter of a surface, or in each cubic meter of a solid. A thread with 30 nC on each meter holds 0.30 nC on each centimeter.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 3.25
    - 4
    - 12.25
    - 4
    - M
  - - 3.25
    - 4
    - 5.19
    - 1.41
    - T
  - - 3.25
    - 4
    - 5.19
    - 6.59
    - B
  guides:
  - - 1
    - 1
    - 1
    - 7
  - - 1
    - 7
    - 3.25
    - 4
  - - 1
    - 4
    - 3.25
    - 4
  - - 1
    - 1
    - 3.25
    - 4
  angle: []
caption: The upright dashed line is a charged thread. M, T and B are the fields of its middle, its top end and its bottom end at one point beside it. The nearest piece makes the longest arrow. The sideways parts of T and B, here down and up, cancel.
```

![M from (3.25, 4) to (12.25, 4). T from (3.25, 4) to (5.19, 1.41). B from (3.25, 4) to (5.19, 6.59). Dashed guides: (1, 1) to (1, 7); (1, 7) to (3.25, 4); (1, 4) to (3.25, 4); (1, 1) to (3.25, 4).](./assets/diagrams/fields-of-spread-out-charge-picture-1.svg)

## Why it works

Forces from several charges add, so their fields add, and nothing limits how many charges there are. An integral is such a sum, carried to the limit where the pieces shrink toward points and their number grows without end. In that limit the sum is exact. Symmetry shortens the work. When the pieces come in pairs that mirror each other, the sideways parts of each pair cancel. Then only the part along the line of symmetry is left to add.

## The rule

A piece with the small charge dq makes the field dE = [[k dq|r²]] at the distance r. Count it as positive when it points away from the piece. A negative dq makes dE negative, and that field points toward the piece. The table gives dq for a thread, a surface and a solid. To get E, add the parts of dE along each axis, each with its own integral.

## How to do it

1. Draw the charged object and the point P where you want the field. Mark one small piece and its distance r from P.
2. Write the charge of the piece with the density: λ dx, σ dA or ρ dV.
3. Look for pieces that mirror each other, and leave out every part of the field that cancels.
4. Write the part of dE that is left, with a variable for the place of the piece. One variable is enough for the shapes here. A surface or a solid with less symmetry needs two or three.
5. Integrate from one end of the charge to the other.
6. Test the result from very far away. If the object has a net charge Q, it should come close to [[kQ|r²]], the field of a point charge.

## Table

```quarry-table
head:
- Where the charge lies
- Density when it is spread evenly
- Unit
- Charge of a small piece
rows:
- - Along a thread of length L
  - λ = [[Q|L]] (say lambda)
  - C/m
  - dq = λ dx
- - On a surface of area A
  - σ = [[Q|A]] (say sigma)
  - C/m²
  - dq = σ dA
- - Through a solid of volume V
  - ρ = [[Q|V]] (say rho)
  - C/m³
  - dq = ρ dV
```

## Worked example

```quarry-example
id: physics-2/electrostatics-and-electric-fields/fields-of-spread-out-charge/example
title: Past the end of a thread
q: A straight thread 24 cm long carries +7.2 nC, spread evenly. Find the electric field at a point P on the line of the thread, 6.0 cm past one end.
steps:
- do: λ = [[7.2 × 10^{−9} C|0.24 m]] = 3.0 × 10^{−8} C/m.
  because: The charge is spread evenly, so each meter's share is Q ÷ L.
- do: A piece of length dx at the distance x from P makes dE = [[kλ dx|x²]], pointing away from the thread.
  because: The piece holds the charge λ dx and acts as a point charge.
- do: E = kλ ∫_{0.060}^{0.30} [[1|x²]] dx.
  because: The near end is 0.060 m from P and the far end is 0.060 + 0.24 = 0.30 m from it. All the arrows point the same way, so their sizes add.
- do: E = kλ([[1|0.060]] − [[1|0.30]]) = (8.99 × 10^{9})(3.0 × 10^{−8})(13.3) = 3.6 × 10^{3} N/C.
  because: An antiderivative of [[1|x²]] is −[[1|x]].
a: "3.6 × 10^{3} N/C, along the line of the thread and away from it"
check: With all the charge at the near end the field would be [[(8.99 × 10^{9})(7.2 × 10^{−9})|0.060²]] = 1.8 × 10^{4} N/C, and with all of it at the far end 7.2 × 10^{2} N/C. The answer lies between them, as it must. The sum of 40 short pieces, in this lesson's table of sums, is 3,592 N/C.
visual:
  kind: vector_plane
  params:
    arrows:
    - - 6
      - 1
      - 8
      - 1
      - E at P
    guides:
    - - 1
      - 1
      - 5
      - 1
    - - 6
      - 0.5
      - 6
      - 1.5
    angle: []
  caption: One grid step is 6.0 cm. The long dashed line from 1 to 5 is the thread. P is at 6, and the field there points away from the thread.
```

## The trap

Putting all the charge of a nearby object at its middle and using [[kQ|r²]]. In the worked example the middle of the thread is 18 cm from P, and this shortcut gives 2.0 × 10^{3} N/C where the true field is 3.6 × 10^{3} N/C. The near pieces gain more from being close than the far pieces lose.

## Other ways to see it

```quarry-ways
- label: As a row of lamps
  text: 'A row of lamps lights a page. The near lamps give the page the most light, the far lamps give it less, and the page gets the sum. A charged thread works in the same way, with one difference: field arrows can point different ways, and then opposite parts cancel.'
- label: With a few big pieces
  text: Do the worked example with 4 pieces of 6.0 cm, each with 1.8 nC at its own middle. The middles are 9, 15, 21 and 27 cm from P, and the fields are 1,998, 719, 367 and 222 N/C. They add to 3,306 N/C. With more pieces the sum creeps up to the integral, 3,596 N/C.
  visual:
    kind: fntable
    params:
      in: Pieces
      out: Sum (N/C)
      x:
      - 1
      - 2
      - 4
      - 8
      - 40
      "y":
      - 1998
      - 2809
      - 3306
      - 3510
      - 3592
    caption: The sum for the thread of the worked example, cut into more and more pieces. The integral gives 3,596 N/C.
```

## Going further

```quarry-parts
- title: A ring, seen along its axis
  plain: Take a thin ring of radius R with the charge Q spread evenly along it. Its axis is the line through its center, at right angles to the ring. Let P be on the axis, a distance x from the center. Every piece of the ring is equally far from P, at √{x² + R²}. The parts of the field across the axis cancel, because each piece has a partner on the opposite side of the ring. Along the axis each piece gives [[x|√{x² + R²}]] of its dE. That factor is the same for all pieces, so adding them puts Q in place of dq.
  facts:
  - 'On the axis: E = [[kQx|(x² + R²)^{3/2}]], pointing away from the ring when Q is positive.'
  - At the center, x = 0 and the field is zero.
  - The field is largest at x = [[R|√{2}]], about 0.71R, where its slope with respect to x is zero.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Field on the axis of a ring
        data:
          values:
          - x: 0
            E: 0
        layer:
        - mark: line
          data:
            values:
            - x: 0
              E: 0
            - x: 0.15
              E: 0.145
            - x: 0.25
              E: 0.228
            - x: 0.4
              E: 0.32
            - x: 0.55
              E: 0.37
            - x: 0.707
              E: 0.385
            - x: 0.85
              E: 0.376
            - x: 1
              E: 0.354
            - x: 1.25
              E: 0.305
            - x: 1.5
              E: 0.256
            - x: 2
              E: 0.179
            - x: 2.5
              E: 0.128
            - x: 3
              E: 0.095
            - x: 4
              E: 0.057
        - mark: point
          data:
            values:
            - x: 0
              E: 0
            - x: 0.707
              E: 0.385
        - mark: text
          data:
            values:
            - x: 0.707
              E: 0.385
              t: largest
          encoding:
            text:
              field: t
              type: nominal
        encoding:
          x:
            field: x
            type: quantitative
            title: Distance from center (in R)
            scale:
              domain:
              - 0
              - 4
          "y":
            field: E
            type: quantitative
            title: Field (in kQ/R²)
            scale:
              domain:
              - 0
              - 0.45
    caption: The field is zero at the center of the ring, is largest at about 0.71 of the radius, and then fades.
```

## Common mistakes

```quarry-counter
- wrong: At the center of an evenly charged ring the field is strong, because there is charge on every side.
  why: Each piece has a partner straight across. Their two fields are equal in size and opposite in direction.
  right: At the center the field is zero.
- wrong: To get the field on the axis of a ring, add the sizes dE of all the pieces.
  why: The arrows lean away from the axis, and the leaning parts cancel each other.
  right: Multiply each dE by [[x|√{x² + R²}]] first, and then add.
```

## Tips

- Check the units. k times λ, divided by one length, must come out in N/C.
- For a point level with the middle of an evenly charged thread, add up one half of the thread and double the part that is left.

## Reminders

```quarry-remind
- skill: An integral as a sum of small pieces
  text: For a and b above 0, ∫_{a}^{b} [[1|x²]] dx = [[1|a]] − [[1|b]]. With a = 1 and b = 2 it is [[1|2]].
- skill: Electric fields and dipoles
  text: A point charge of size Q makes a field of size [[kQ|r²]]. Fields from several charges add as arrows.
```

## Practice ladder

```quarry-ladder
- id: physics-2/electrostatics-and-electric-fields/fields-of-spread-out-charge/ladder/rung-1-charge-on-a-patch
  title: 'Rung 1: charge on a patch'
  q: A plastic strip is 4.0 cm wide and 15 cm long. One face carries −9.0 nC, spread evenly. What is its charge density, and how much charge lies on 1.0 cm² of it?
  steps:
  - do: The area is (0.040 m)(0.15 m) = 6.0 × 10^{−3} m².
    because: The density is asked for in coulombs per square meter.
  - do: σ = [[−9.0 × 10^{−9} C|6.0 × 10^{−3} m²]] = −1.5 × 10^{−6} C/m².
    because: The charge lies on a surface, so divide it by the area.
  - do: "1.0 cm² is 1.0 × 10^{−4} m², so it holds (−1.5 × 10^{−6})(1.0 × 10^{−4}) = −1.5 × 10^{−10} C."
    because: The charge of a piece is its density times its area.
  a: σ = −1.5 × 10^{−6} C/m², and −0.15 nC on each square centimeter
  check: The strip has 4.0 × 15 = 60 square centimeters, and 60 × (−0.15 nC) = −9.0 nC.
- id: physics-2/electrostatics-and-electric-fields/fields-of-spread-out-charge/ladder/rung-2-a-ring-with-numbers
  title: 'Rung 2: a ring with numbers'
  q: A thin ring of radius 5.0 cm carries +2.0 nC, spread evenly. Find the field on its axis, 12 cm from its center.
  steps:
  - do: Every piece of the ring is √{12² + 5.0²} = 13 cm from the point.
    because: The radius and the axis are the two legs of a right triangle.
  - do: E = [[kQx|(x² + R²)^{3/2}]] = [[(8.99 × 10^{9})(2.0 × 10^{−9})(0.12)|0.13³]] = 9.8 × 10^{2} N/C.
    because: (x² + R²)^{3/2} is the distance of 0.13 m, cubed.
  a: "9.8 × 10^{2} N/C along the axis, away from the ring"
  check: 'With all the charge at one point 13 cm away the field would be 1,064 N/C. The part along the axis is [[12|13]] of that: 982 N/C.'
- id: physics-2/electrostatics-and-electric-fields/fields-of-spread-out-charge/ladder/rung-3-level-with-the-middle
  title: 'Rung 3: level with the middle of a thread'
  q: A straight thread 16 cm long carries +4.0 nC, spread evenly. The point P is 6.0 cm from the middle of the thread, straight out to its side. Find the field at P.
  steps:
  - do: Let y be the distance of P from the thread, and x the place of a piece, measured from the middle. The piece is √{x² + y²} from P.
    because: x and y are the legs of a right triangle.
  - do: Only the part of dE straight away from the thread is left, [[y|√{x² + y²}]] of each dE.
    because: The piece at x and the piece at −x mirror each other, so their parts along the thread cancel.
  - do: E = kλy ∫_{−b}^{b} [[1|(x² + y²)^{3/2}]] dx, where b = 0.080 m is half the length.
    because: Each piece gives [[kλ dx|x² + y²]] times that share, and k, λ and y are the same for every piece.
  - do: The integral is [[2b|y²√{b² + y²}]], so E = [[kλ · 2b|y√{b² + y²}]] = [[kQ|y√{b² + y²}]].
    because: An antiderivative is [[x|y²s]] with s = √{x² + y²}. Test it by its slope along x. By the chain rule the slope of s is [[x|s]]. By the quotient rule the slope of [[x|s]] is s − x · x/s, divided by s². That is [[s² − x²|s³]] = [[y²|s³]], and divided by y² it is [[1|s³]]. And λ · 2b is the whole charge Q.
  - do: E = [[(8.99 × 10^{9})(4.0 × 10^{−9})|(0.060)(0.10)]] = 6.0 × 10^{3} N/C.
    because: √{0.080² + 0.060²} = 0.10 m.
  a: "6.0 × 10^{3} N/C, straight away from the thread"
  check: Cut the thread into four pieces of 1.0 nC, two of them 2.0 cm and two 6.0 cm from the middle. Straight away from the thread each gives [[kqy|(x² + y²)^{3/2}]], which is 2,132 N/C for a near piece and 883 N/C for a far one. Together that is 2(2,132 + 883) = 6,030 N/C, close to the 5,993 N/C of the formula.
- id: physics-2/electrostatics-and-electric-fields/fields-of-spread-out-charge/ladder/rung-4-a-disk-made-of-rings
  title: 'Rung 4: a disk made of rings'
  q: A thin flat disk of radius R has the even charge density σ. Find the field on its axis at the distance x from its center, with x above 0 and the field counted as positive away from the disk. What does it become when the disk is very wide?
  steps:
  - do: Cut the disk into thin rings. A ring of radius s and width ds holds the charge dq = σ · 2πs ds.
    because: Cut open and laid flat, a thin ring is a strip with the length 2πs and the width ds.
  - do: Each ring gives dE = [[kx dq|(x² + s²)^{3/2}]] = 2πkσx · [[s ds|(x² + s²)^{3/2}]].
    because: This is the field of a ring on its axis, with s for its radius and dq for its charge.
  - do: ∫_{0}^{R} [[s|(x² + s²)^{3/2}]] ds = [[1|x]] − [[1|√{x² + R²}]].
    because: An antiderivative is −[[1|√{x² + s²}]].
  - do: E = 2πkσ(1 − [[x|√{x² + R²}]]).
    because: Multiply the integral by 2πkσx.
  - do: When R is much larger than x, the fraction is close to 0, so E ≈ 2πkσ.
    because: Then √{x² + R²} is much larger than x.
  a: |-
    E = 2πkσ(1 − [[x|√{x² + R²}]]) on the axis, away from the disk when σ is positive.
    Very wide disk: E ≈ 2πkσ, whatever the distance x is, as long as x is small next to R.
  check: Far away the disk should act as a point charge. At x = 10R the bracket is 0.00496, close to [[R²|2x²]] = 0.00500. With that value, 2πkσ · [[R²|2x²]] = [[k · σπR²|x²]] = [[kQ|x²]].
```

## Flash cards

```quarry-flash
- id: physics-2/electrostatics-and-electric-fields/fields-of-spread-out-charge/flash/which-charge-density-has-the-unit
  q: Which charge density has the unit C/m²?
  a: σ, the charge on each square meter of a surface.
- id: physics-2/electrostatics-and-electric-fields/fields-of-spread-out-charge/flash/how-much-charge-lies-on-a
  q: How much charge lies on a short piece dx of a thread with the density λ?
  a: dq = λ dx.
- id: physics-2/electrostatics-and-electric-fields/fields-of-spread-out-charge/flash/why-do-the-sideways-fields-of
  q: Why do the sideways fields of an evenly charged ring cancel at a point on its axis?
  a: Each piece has a partner on the opposite side of the ring, and their parts across the axis are equal and opposite.
```
