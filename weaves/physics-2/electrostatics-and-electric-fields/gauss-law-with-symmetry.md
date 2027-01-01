---
id: "57a7824f-428d-576b-a62f-1f15f13e7c47"
slug: gauss-law-with-symmetry
title: Gauss's law for balls, lines and sheets
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/electrostatics-and-electric-fields/gauss-law-with-symmetry
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Gauss's law for balls, lines and sheets

## In plain words

How strong is the field near an evenly charged ball? Gauss's law gives the total flux through a closed surface. So imagine a sphere around the ball. The field is equally strong all over it and crosses it head on. The flux is then the field times the area, and one division gives the field. Three shapes of evenly spread charge come up again and again. Around a ball, imagine a larger or smaller sphere. Around a long straight line, imagine a can with the line as its axis. Through a wide flat sheet, imagine a short can that pokes out on both sides. For a shape without such symmetry the law is true too, but it gives only the total flux and not the field at each point.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Field around three shapes
    data:
      values:
      - r: 1
        E: 1
    layer:
    - mark: line
      data:
        values:
        - r: 1
          E: 1
        - r: 4
          E: 1
    - mark: line
      data:
        values:
        - r: 1
          E: 1
        - r: 1.2
          E: 0.833
        - r: 1.5
          E: 0.667
        - r: 2
          E: 0.5
        - r: 2.5
          E: 0.4
        - r: 3
          E: 0.333
        - r: 3.5
          E: 0.286
        - r: 4
          E: 0.25
    - mark: line
      data:
        values:
        - r: 1
          E: 1
        - r: 1.1
          E: 0.826
        - r: 1.25
          E: 0.64
        - r: 1.5
          E: 0.444
        - r: 1.75
          E: 0.327
        - r: 2
          E: 0.25
        - r: 2.5
          E: 0.16
        - r: 3
          E: 0.111
        - r: 3.5
          E: 0.082
        - r: 4
          E: 0.0625
    - mark: text
      data:
        values:
        - r: 3.5
          E: 1
          t: sheet
        - r: 3.5
          E: 0.286
          t: line
        - r: 3.5
          E: 0.082
          t: ball
      encoding:
        text:
          field: t
          type: nominal
    encoding:
      x:
        field: r
        type: quantitative
        title: Distance (times the first)
        scale:
          domain:
          - 1
          - 4
      "y":
        field: E
        type: quantitative
        title: Field (share of first)
        scale:
          domain:
          - 0
          - 1.15
caption: Each field starts at 1. At twice the distance, one quarter is left outside a ball and one half beside a long line. Beside a wide sheet the field does not change.
```

![Field around three shapes. Field (share of first) by Distance (times the first). Solid line: 1 at 1 and 1 at 4. Dashed line: 1 at 1, 0.833 at 1.2, 0.667 at 1.5, 0.5 at 2, 0.4 at 2.5, 0.333 at 3, 0.286 at 3.5 and 0.25 at 4. Dotted line: from 1 at 1 down to 0.0625 at 4. Marked: sheet, line and ball.](./assets/diagrams/gauss-law-with-symmetry-picture-1.svg)

## Why it works

Symmetry lets you take the field out of the sum over patches. Turn an evenly charged ball about its center, and nothing looks different. So the field cannot be stronger at one point of a sphere around it than at another, and it cannot lean to one side. An endless line looks the same when you turn it about itself or slide it along, and an endless sheet when you slide it or flip it over. So their fields point straight out and are equally strong at equal distances. In each case one number E serves for the whole surface that the field crosses.

## The rule

Let the field cross an area A of a closed surface head on, equally strong everywhere, and all of it outward or all of it inward. Let it not cross the rest. Then EA = [[Q_{enc}|ε_{0}]]. E is positive when the field points out of the surface and negative when it points in. In the table, R is the ball's radius, Q its whole charge, and r the distance from its center or from the line. The results for a line and a sheet are exact only if they never end. For real ones they are close to right near the middle, at points much nearer to the charge than to its ends or edges.

## How to do it

1. Name the shape: ball, long line or wide sheet, with its charge spread evenly around the center, along the line or over the sheet. For a shape with no such symmetry, add small pieces instead.
2. Imagine the matching surface, and let it pass through the point where you want the field.
3. Find the area that the field passes through. Leave out the parts that it runs along, such as the flat ends of the can around a line.
4. Find the charge inside that surface, and only that charge.
5. Solve EA = [[Q_{enc}|ε_{0}]] for E. The field points away from positive charge and toward negative charge.

## Table

```quarry-table
head:
- Even charge on or in
- Imagined surface
- Area A
- Charge inside
- Field E
rows:
- - A ball or thin shell, seen from outside
  - Sphere of radius r
  - "4πr²"
  - Q
  - '[[kQ|r²]]'
- - A solid ball, at a point inside
  - Sphere of radius r
  - "4πr²"
  - Q[[r³|R³]]
  - '[[kQr|R³]]'
- - A thin shell, at a point inside
  - Sphere of radius r
  - "4πr²"
  - "0"
  - "0"
- - A long line, far from its ends
  - Can of radius r and length L
  - "2πrL"
  - λL
  - '[[λ|2πε_{0}r]]'
- - A wide sheet, far from its edges
  - Can with flat ends of area S, one on each side
  - "2S"
  - σS
  - '[[σ|2ε_{0}]]'
```

## Worked example

```quarry-example
id: physics-2/electrostatics-and-electric-fields/gauss-law-with-symmetry/example
title: Inside and outside a charged ball
q: A solid plastic ball of radius 6.0 cm carries +9.0 nC, spread evenly through it. Leave out the polarization of the plastic itself. Find the electric field 2.0 cm from its center, and 12 cm from its center.
steps:
- do: Imagine a sphere of radius 2.0 cm around the center. It holds the charge 9.0 × (2.0 ÷ 6.0)³ = 9.0 ÷ 27 = 0.333 nC.
  because: The charge is even, so the share inside is the share of the volume, and volume grows as the cube of the radius.
- do: E · 4πr² = [[Q_{enc}|ε_{0}]] gives E = [[kQ_{enc}|r²]] = [[(8.99 × 10^{9})(0.333 × 10^{−9})|0.020²]] = 7.5 × 10^{3} N/C.
  because: The field is even over the sphere, and [[1|4πε_{0}]] = k.
- do: A sphere of radius 12 cm holds the whole charge, so E = [[(8.99 × 10^{9})(9.0 × 10^{−9})|0.12²]] = 5.6 × 10^{3} N/C.
  because: From outside, the ball acts as if all its charge sat at its center.
a: "7.5 × 10^{3} N/C at 2.0 cm and 5.6 × 10^{3} N/C at 12 cm, both pointing away from the center"
check: At the surface the field is [[kQ|0.060²]] = 2.25 × 10^{4} N/C. Inside it grows in step with r, so one third of the way out it is one third of that, 7.5 × 10^{3}. Outside, at twice the radius, it is one quarter, 5.6 × 10^{3}.
visual:
  kind: vega_lite
  params:
    spec:
      title: Field of the solid ball
      data:
        values:
        - r: 0
          E: 0
      layer:
      - mark: line
        data:
          values:
          - r: 0
            E: 0
          - r: 6
            E: 22.48
          - r: 6.5
            E: 19.15
          - r: 7
            E: 16.51
          - r: 8
            E: 12.64
          - r: 9
            E: 9.99
          - r: 10
            E: 8.09
          - r: 12
            E: 5.62
          - r: 14
            E: 4.13
          - r: 16
            E: 3.16
          - r: 18
            E: 2.5
      - mark: point
        data:
          values:
          - r: 2
            E: 7.49
          - r: 6
            E: 22.48
          - r: 12
            E: 5.62
      - mark: text
        data:
          values:
          - r: 2
            E: 7.49
            t: "7.5"
          - r: 6
            E: 22.48
            t: "22.5"
          - r: 12
            E: 5.62
            t: "5.6"
        encoding:
          text:
            field: t
            type: nominal
      encoding:
        x:
          field: r
          type: quantitative
          title: Distance from center (cm)
          scale:
            domain:
            - 0
            - 18
        "y":
          field: E
          type: quantitative
          title: Field (kN/C)
          scale:
            domain:
            - 0
            - 25
  caption: Inside the ball the field grows in a straight line, up to 22.5 kN/C at the surface, 6 cm from the center. Outside it falls as 1/r².
```

## The trap

Using the whole charge of the ball for a point inside it. Only the charge closer to the center than your point counts. The layers farther out add nothing there, because each of them is a shell seen from inside.

## Other ways to see it

```quarry-ways
- label: Why a sheet's field does not fade
  text: Look at a wide sheet through a cone that starts at your eye. Step back to twice the distance, and the cone takes in four times as much of the sheet. In each direction the sheet is now twice as far off, so each square centimeter there acts with one quarter of the strength. Four times one quarter is one, so nothing changes, as long as the edges are far off.
  visual:
    kind: value_rows
    params:
      headings:
      - Distance
      - Sheet in cone
      - Patch strength
      rows:
      - - "1"
        - "1"
        - "1"
      - - "2"
        - "4"
        - "1/4"
      - - "3"
        - "9"
        - "1/9"
      focus: []
    caption: 'Multiply the last two columns: 1 × 1, 4 × 1/4 and 9 × 1/9 are all 1.'
- label: By the other road
  text: Adding rings gave a very wide disk the field 2πkσ. The wider the disk, the closer it comes to that. Put k = [[1|4πε_{0}]] into that, and you get [[σ|2ε_{0}]]. Two methods that share no steps agree.
- label: As an onion
  text: Think of an evenly charged solid ball as an onion made of thin shells. Stand somewhere inside. The shells you are inside of give no field where you stand. The shells below you act as if their charge sat at the center. Walk outward and more shells pass below you, so the field grows until you reach the skin.
```

## Going further

```quarry-parts
- title: Two sheets that face each other
  plain: Set a wide sheet with the density +σ beside a parallel one with −σ. Each makes a field of size [[σ|2ε_{0}]] on both of its sides. Between the sheets both fields point from the positive sheet to the negative one, so they add. Outside the pair they point opposite ways and cancel. This pair comes back in the next unit, as a capacitor.
  facts:
  - 'Between the sheets, away from the edges: E = [[σ|ε_{0}]], pointing from +σ to −σ.'
  - 'Outside the pair, away from the edges: E = 0.'
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 6
        - 6
        - 9
        - 6
        - from +σ
      - - 6
        - 3
        - 9
        - 3
        - from −σ
      - - 4
        - 6
        - 1
        - 6
        - from +σ
      - - 1
        - 3
        - 4
        - 3
        - from −σ
      guides:
      - - 5
        - 1
        - 5
        - 8
      - - 10
        - 1
        - 10
        - 8
      angle: []
    caption: 'The dashed lines are the sheets seen edge on: +σ at 5 and −σ at 10. Between them both fields point to the right. On the left of the pair they are opposite, and the same happens on the right.'
```

## Common mistakes

```quarry-counter
- wrong: The formula [[σ|2ε_{0}]] has no distance in it, so a charged playing card has the same field a mile away.
  why: The formula is for a sheet so wide that its edges are far off compared with your distance from it.
  right: Close to the middle of the card the formula is good. Far away the card acts as a point charge.
- wrong: A sphere around a charged cube gives the cube's field at each point of the sphere.
  why: On that sphere the field is stronger in some places than in others, so E cannot be taken out of the sum.
  right: Gauss's law gives the total flux of the cube. For the field at a point, add small pieces.
```

## Tips

- Remember the three powers: ball [[1|r²]], line [[1|r]], sheet no r at all.
- The length L of the can and the area S of its ends must cancel. If one is left in your answer, look for a slip.
- For a line, [[λ|2πε_{0}r]] and [[2kλ|r]] are the same thing.

## Reminders

```quarry-remind
- skill: Electric flux and Gauss's law
  text: The total flux out of a closed surface is [[Q_{enc}|ε_{0}]], and a surface that lies along the field has no flux.
- skill: Fields of spread-out charge
  text: λ is charge for each meter, σ for each square meter and ρ for each cubic meter.
```

## Practice ladder

```quarry-ladder
- id: physics-2/electrostatics-and-electric-fields/gauss-law-with-symmetry/ladder/rung-1-beside-a-long-thread
  title: 'Rung 1: beside a long thread'
  q: A long straight thread carries 20 nC on each meter. Find the field 5.0 cm from it, far from its ends.
  steps:
  - do: Around the thread, imagine a can of radius r and length L. The field passes through its curved side, 2πrL, and runs along its flat ends.
    because: The field points straight away from the thread on every side.
  - do: E · 2πrL = [[λL|ε_{0}]], so E = [[λ|2πε_{0}r]].
    because: The can holds the charge λL, and L cancels.
  - do: E = [[20 × 10^{−9}|2π(8.85 × 10^{−12})(0.050)]] = 7.2 × 10^{3} N/C.
    because: The distance goes in as 0.050 m.
  a: "7.2 × 10^{3} N/C, straight away from the thread"
  check: '[[2kλ|r]] = [[2(8.99 × 10^{9})(20 × 10^{−9})|0.050]] = 7.2 × 10^{3} N/C.'
- id: physics-2/electrostatics-and-electric-fields/gauss-law-with-symmetry/ladder/rung-2-from-the-field-to-the-sheet
  title: 'Rung 2: from the field to the sheet'
  q: Close to a wide plastic sheet the field is 4.0 × 10^{3} N/C and points toward the sheet on both sides. What is the charge density of the sheet? How many extra electrons sit on each square centimeter?
  steps:
  - do: The size of the density is σ = 2ε_{0}E = 2(8.85 × 10^{−12})(4.0 × 10^{3}) = 7.1 × 10^{−8} C/m².
    because: Solve E = [[σ|2ε_{0}]] for σ.
  - do: 'The sheet is negative: σ = −7.1 × 10^{−8} C/m².'
    because: The field points toward negative charge.
  - do: One square centimeter holds −7.08 × 10^{−8} × 10^{−4} = −7.08 × 10^{−12} C. That takes [[7.08 × 10^{−12}|1.60 × 10^{−19}]] = 4.4 × 10^{7} extra electrons.
    because: "1 cm² is 10^{−4} m², and each electron has a charge of −1.60 × 10^{−19} C. Dividing the sizes counts them."
  a: −7.1 × 10^{−8} C/m², about 44 million extra electrons on each square centimeter
  check: '[[7.08 × 10^{−8}|2(8.85 × 10^{−12})]] = 4.0 × 10^{3} N/C. A field that points toward the sheet says that its charge is negative, and 4.425 × 10^{7} × (−1.60 × 10^{−19} C) = −7.08 × 10^{−12} C.'
- id: physics-2/electrostatics-and-electric-fields/gauss-law-with-symmetry/ladder/rung-3-a-thread-inside-a-pipe
  title: 'Rung 3: a thread inside a pipe'
  q: A long thread with +12 nC on each meter runs along the axis of a thin plastic pipe. The pipe has a radius of 3.0 cm and carries −30 nC on each meter, spread evenly over it. Find the field 2.0 cm and 6.0 cm from the axis.
  steps:
  - do: 'At 2.0 cm, only the thread is inside the can: E = [[2k(12 × 10^{−9})|0.020]] = 1.1 × 10^{4} N/C, away from the axis.'
    because: The pipe lies outside the can, so its charge does not count.
  - do: At 6.0 cm, each meter of the can holds 12 − 30 = −18 nC.
    because: Now both the thread and the pipe are inside.
  - do: E = [[2k(18 × 10^{−9})|0.060]] = 5.4 × 10^{3} N/C, toward the axis.
    because: The net charge inside is negative.
  a: "1.1 × 10^{4} N/C away from the axis at 2.0 cm.\n5.4 × 10^{3} N/C toward the axis at 6.0 cm."
  check: By the other form of the formula, [[λ|2πε_{0}r]], the field at 2.0 cm is [[12 × 10^{−9}|2π(8.85 × 10^{−12})(0.020)]] = 1.1 × 10^{4} N/C. At 6.0 cm the thread alone gives 3,596 N/C outward and the pipe alone gives 8,990 N/C inward. The difference is 5,394 N/C inward.
- id: physics-2/electrostatics-and-electric-fields/gauss-law-with-symmetry/ladder/rung-4-a-ball-denser-toward-its-skin
  title: 'Rung 4: a ball that is denser toward its skin'
  q: 'A ball of radius R = 5.0 cm carries charge whose density grows with the distance s from the center: ρ = bs, with b = 2.0 × 10^{−4} C/m⁴. Find a formula for the field inside at the distance r from the center, and its value at r = 2.0 cm. How much charge does the whole ball carry?'
  steps:
  - do: A thin shell of radius s and thickness ds has the volume 4πs² ds and holds the charge bs · 4πs² ds.
    because: On such a shell the density has one value, bs.
  - do: Q_{enc} = ∫_{0}^{r} 4πbs³ ds = πbr⁴.
    because: Add the shells from the center out to r. An antiderivative of s³ is [[s⁴|4]].
  - do: E · 4πr² = [[πbr⁴|ε_{0}]], so E = [[br²|4ε_{0}]].
    because: The density depends only on the distance from the center, so the ball looks the same from every side, and Gauss's law on a sphere works.
  - do: At r = 0.020 m, E = [[(2.0 × 10^{−4})(4.0 × 10^{−4})|4(8.85 × 10^{−12})]] = 2.3 × 10^{3} N/C.
    because: r² = 4.0 × 10^{−4} m².
  - do: The whole charge is πbR⁴ = π(2.0 × 10^{−4})(0.050)⁴ = 3.9 × 10^{−9} C.
    because: For r = R the sphere holds the whole ball.
  a: |-
    E = [[br²|4ε_{0}]] inside, which is 2.3 × 10^{3} N/C at 2.0 cm, pointing outward.
    The ball carries 3.9 nC.
  check: At the skin the inside formula gives [[bR²|4ε_{0}]] = 1.41 × 10^{4} N/C. The outside formula [[kQ|R²]] gives 1.41 × 10^{4} N/C too.
```

## Flash cards

```quarry-flash
- id: physics-2/electrostatics-and-electric-fields/gauss-law-with-symmetry/flash/what-field-does-a-thin-evenly
  q: What field does a thin, round, evenly charged shell make inside itself?
  a: None. The shell looks the same from every side, and a sphere inside it holds no charge.
- id: physics-2/electrostatics-and-electric-fields/gauss-law-with-symmetry/flash/which-imagined-surface-fits-a-long
  q: Which imagined surface fits a long charged line, and which part of it does the field pass through?
  a: A can with the line as its axis. The field passes through the curved side only.
- id: physics-2/electrostatics-and-electric-fields/gauss-law-with-symmetry/flash/what-is-the-field-between-two
  q: What is the field between two wide parallel sheets with +σ and −σ, away from their edges?
  a: '[[σ|ε_{0}]], pointing from the positive sheet to the negative one.'
```
