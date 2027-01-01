---
id: a481a807-9aeb-576c-bef8-d5b56bb061a1
slug: conductors-and-shielding
title: Conductors and Faraday cages
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/electrostatics-and-electric-fields/conductors-and-shielding
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Conductors and Faraday cages

## In plain words

In a metal, some electrons are free to travel. Bring a charge near a metal box, and these electrons shift at once. They pile up on one side and leave the other side short, and the shifted charge makes a field of its own. The shifting stops only when the total field in the metal is zero, because any field left there would push the free electrons on. So a metal whose charges have come to rest has no field inside it. The same is true of an empty hole within the metal, whatever charges sit outside the box. A closed metal box used to keep fields out is called a **Faraday cage**. A cage of fine wire mesh keeps out most of the field and lets a little through.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Field of a charged metal ball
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
        - r: 5
          E: 0
        - r: 5
          E: 7.19
        - r: 5.5
          E: 5.94
        - r: 6
          E: 4.99
        - r: 7
          E: 3.67
        - r: 8
          E: 2.81
        - r: 10
          E: 1.8
        - r: 12
          E: 1.25
        - r: 15
          E: 0.8
        - r: 20
          E: 0.45
    - mark: text
      data:
        values:
        - r: 2.5
          E: 0
          t: metal
        - r: 12
          E: 1.25
          t: outside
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
          - 20
      "y":
        field: E
        type: quantitative
        title: Field (kN/C)
        scale:
          domain:
          - 0
          - 8
caption: A metal ball of radius 5 cm carries +2.0 nC. The field is zero in the metal, jumps to 7.2 kN/C at the surface, and falls as 1/r² outside.
```

![Field of a charged metal ball. Field (kN/C) by Distance from center (cm). From 0 at 0 level to 0 at 5, up to 7.19 at 5 and down to 0.45 at 20. Marked: metal and outside.](./assets/diagrams/conductors-and-shielding-picture-1.svg)

## Why it works

The other rules follow from the first. Imagine any closed surface that lies wholly in the metal. The field on it is zero, so its flux is zero, and by Gauss's law it holds no net charge. Extra charge must therefore sit on a surface of the metal. Right outside, the field has no part along the surface, because such a part would drive electrons along it. To find its size, push a short can halfway into the metal, with flat ends of area S. Flux leaves only through the outer end, so ES = [[σS|ε_{0}]], and S cancels.

## The rule

In a conductor whose charges are at rest, the field is zero, and extra charge sits only on the surfaces. Right outside, the field stands square to the surface: E = [[σ|ε_{0}]], where σ is the charge density at that spot. It points out of the metal where σ is positive. Where σ is negative, E is negative too, and the field points into the metal. The wall of a closed hole in the metal carries exactly minus the charge that sits in the hole. If the hole is empty, its wall has no charge and there is no field in it.

## How to do it

1. Check that the charges are at rest. These rules do not hold in a wire that carries a current.
2. Write E = 0 for every point in the metal.
3. For a hollow piece, imagine a closed surface that runs inside the metal all the way around the hole. The field on it is zero, so the charges inside it add to zero.
4. That gives the charge on the wall of the hole: minus the charge that sits in the hole.
5. The outside surface has the rest: the metal's own total charge minus the charge on the wall.
6. For the field outside a round shell with no other charges near, use [[kQ|r²]] with Q the sum of all the charges closer to the center than r.

## Worked example

```quarry-example
id: physics-2/electrostatics-and-electric-fields/conductors-and-shielding/example
title: A bead inside a metal shell
q: A round metal shell carries −2.0 nC in all. A bead with +7.0 nC hangs at its center on a silk thread and touches nothing. Find the charge on the inner wall of the shell, the charge on its outer surface, and the field 30 cm from the center, outside the shell.
steps:
- do: Imagine a sphere inside the metal of the shell. The bead and the inner wall together have the charge 0.
  because: The field in the metal is zero, so the flux through the sphere is zero, and so is the charge it holds.
- do: The inner wall carries −7.0 nC.
  because: "+7.0 − 7.0 = 0."
- do: The outer surface carries −2.0 − (−7.0) = +5.0 nC.
  because: The shell's own charge is −2.0 nC, and it can only sit on the two surfaces.
- do: E = [[(8.99 × 10^{9})(5.0 × 10^{−9})|0.30²]] = 5.0 × 10^{2} N/C, away from the center.
  because: A sphere of radius 30 cm holds +7.0 − 7.0 + 5.0 = +5.0 nC, and the charge outside is spread evenly over a round surface.
a: |-
  Inner wall: −7.0 nC.
  Outer surface: +5.0 nC.
  Field: 5.0 × 10^{2} N/C, away from the center.
check: The two surfaces add to −7.0 + 5.0 = −2.0 nC, the shell's own charge. A sphere of radius 30 cm holds the bead and the shell, +7.0 − 2.0 = +5.0 nC, so by Gauss's law the field there is [[5.0 × 10^{−9}|(8.85 × 10^{−12}) · 4π(0.30)²]] = 5.0 × 10^{2} N/C.
visual:
  kind: value_rows
  params:
    headings:
    - Where
    - Charge (nC)
    rows:
    - - Bead
      - "+7.0"
    - - Inner wall
      - −7.0
    - - Outer surface
      - "+5.0"
    - - All together
      - "+5.0"
    focus:
    - 2
    - 3
  caption: The inner wall cancels the bead. The wall and the outer surface together carry the shell's own −2.0 nC.
```

## The trap

Using [[σ|2ε_{0}]], the field of a single sheet, right outside a metal surface. A lone sheet sends flux out on both of its sides. Behind the charge on a metal surface lies metal with no field, so all the flux leaves on one side, and for the same σ the field there is twice as large.

## Other ways to see it

```quarry-ways
- label: Why the hole is empty too
  text: Start with a solid piece of metal. Everywhere in it the field is zero and there is no net charge. Now cut a piece out of its middle and take it away. You removed nothing that carried net charge or made a field, so no charge has a reason to move. The field stays zero in the rest of the metal, and it stays zero in the hole.
- label: Why charge crowds at a tip
  text: On a lone ball, extra charge spreads evenly. On a pear-shaped piece it crowds at the narrow end. Charge rests only when nothing pushes it along the surface anywhere, and the shape of the whole piece decides how the charge has to lie for that. A rough picture shows the trend. On a flat part two charges push each other straight along the surface, and so apart. At a sharp tip the same push points partly out of the metal, where they cannot go, so they can settle closer together. The density σ is largest in size there, and so is the field right outside.
```

## Going further

```quarry-parts
- title: A charge inside the box
  plain: A closed metal box keeps outside fields out. It does not hide a charge that sits inside it. Hang a charge +Q in the hole of a neutral shell, touching nothing. The inner wall takes −Q, so +Q is left for the outer surface, and that charge makes a field outside. Now connect the shell to the ground with a wire. With no other charges near, the +Q on the outside is canceled by electrons that come up the wire, and the field outside is gone.
  facts:
  - 'Neutral shell, not grounded: −Q on the inner wall, +Q on the outer surface, and a field outside.'
  - 'Grounded shell, with no other charges near: −Q on the inner wall, 0 on the outer surface, and no field outside.'
  visual:
    kind: value_rows
    params:
      headings:
      - Where
      - Not grounded
      - Grounded
      rows:
      - - In the hole
        - +Q
        - +Q
      - - Inner wall
        - −Q
        - −Q
      - - Outer surface
        - +Q
        - "0"
      - - Field outside
        - "yes"
        - none
      focus:
      - 3
    caption: Grounding changes only the charge on the outer surface of the shell.
```

## Common mistakes

```quarry-counter
- wrong: The metal stops the outside charge's field at its surface, as a wall stops light.
  why: The field of the outside charge is there in the hole as before. The shifted charges on the metal make a second field, equal and opposite to it.
  right: The two fields add to zero in the metal and in the hole.
- wrong: A hollow metal ball holds its extra charge on both of its surfaces, half on each.
  why: With nothing in the hole, there is no field in it. Right outside a metal surface the field is [[σ|ε_{0}]], so σ is zero all over the inner wall.
  right: All the extra charge is on the outer surface. Hollow or solid, the field outside is the same.
```

## Tips

- For a shell, keep three numbers apart: the charge in the hole, on the inner wall and on the outer surface. The last two add up to the shell's own charge.
- For a lone metal ball, [[σ|ε_{0}]] and [[kQ|R²]] are the same field, so each checks the other.

## Reminders

```quarry-remind
- skill: Electric charge, conductors and insulators
  text: Charge can travel through a conductor. In an insulator it stays close to where it was put.
- skill: Electric flux and Gauss's law
  text: If the field is zero all over a closed surface, the net charge inside it is zero.
```

## Practice ladder

```quarry-ladder
- id: physics-2/electrostatics-and-electric-fields/conductors-and-shielding/ladder/rung-1-a-charged-table-top
  title: 'Rung 1: a charged table top'
  q: Right above a flat metal table top the field is 1.2 × 10^{4} N/C and points straight down, into the metal. How much charge sits on 50 cm² of the top?
  steps:
  - do: The size of the density is σ = ε_{0}E = (8.85 × 10^{−12})(1.2 × 10^{4}) = 1.06 × 10^{−7} C/m².
    because: Right outside a metal, E = [[σ|ε_{0}]].
  - do: The charge is negative.
    because: The field points toward the surface.
  - do: On 50 cm² = 5.0 × 10^{−3} m² sits −(1.06 × 10^{−7})(5.0 × 10^{−3}) = −5.3 × 10^{−10} C.
    because: Charge is density times area.
  a: −5.3 × 10^{−10} C, which is −0.53 nC
  check: '[[5.3 × 10^{−10}|(5.0 × 10^{−3})(8.85 × 10^{−12})]] = 1.2 × 10^{4} N/C.'
- id: physics-2/electrostatics-and-electric-fields/conductors-and-shielding/ladder/rung-2-one-ball-two-formulas
  title: 'Rung 2: one ball, two formulas'
  q: A lone metal ball of radius 3.0 cm carries +1.5 nC. Find its surface charge density, and the field right outside it.
  steps:
  - do: The surface has the area 4πR² = 4π(0.030)² = 1.13 × 10^{−2} m².
    because: The charge sits only on the surface, and on a lone ball it is spread evenly.
  - do: σ = [[1.5 × 10^{−9}|1.13 × 10^{−2}]] = 1.33 × 10^{−7} C/m².
    because: Density is charge divided by area.
  - do: E = [[σ|ε_{0}]] = [[1.33 × 10^{−7}|8.85 × 10^{−12}]] = 1.5 × 10^{4} N/C, pointing outward.
    because: This is the field right outside any metal surface.
  a: σ = 1.3 × 10^{−7} C/m² and E = 1.5 × 10^{4} N/C, pointing outward
  check: '[[kQ|R²]] = [[(8.99 × 10^{9})(1.5 × 10^{−9})|0.030²]] = 1.5 × 10^{4} N/C.'
- id: physics-2/electrostatics-and-electric-fields/conductors-and-shielding/ladder/rung-3-four-places-one-method
  title: 'Rung 3: four places, one method'
  q: A metal ball of radius 2.0 cm carries +3.0 nC. A round metal shell around it, with the same center, has the inner radius 5.0 cm, the outer radius 6.0 cm and the charge −8.0 nC. Find the field 1.0, 4.0, 5.5 and 12 cm from the center.
  steps:
  - do: At 1.0 cm and at 5.5 cm the field is 0.
    because: 'Both places are in metal: the first in the ball, the second in the shell.'
  - do: At 4.0 cm, E = [[(8.99 × 10^{9})(3.0 × 10^{−9})|0.040²]] = 1.7 × 10^{4} N/C, away from the center.
    because: A sphere of this radius holds only the ball's charge.
  - do: At 12 cm the charge inside is +3.0 − 8.0 = −5.0 nC, so E = [[(8.99 × 10^{9})(5.0 × 10^{−9})|0.12²]] = 3.1 × 10^{3} N/C, toward the center.
    because: The sphere holds the ball and the whole shell, and their sum is negative.
  a: "1.0 cm: 0.\n4.0 cm: 1.7 × 10^{4} N/C, away from the center.\n5.5 cm: 0.\n12 cm: 3.1 × 10^{3} N/C, toward the center."
  check: The inner wall of the shell carries −3.0 nC, so its outer surface carries −8.0 + 3.0 = −5.0 nC, the same number that rules the field at 12 cm. By Gauss's law the field is [[Q_{enc}|ε_{0} · 4πr²]], counted as positive when it points outward. At 0.040 m, with +3.0 nC, that is +1.7 × 10^{4} N/C, and at 0.12 m, with −5.0 nC, it is −3.1 × 10^{3} N/C, so it points inward. At 0.010 m the sphere lies in the ball's metal and holds no charge, and at 0.055 m it holds 3.0 − 3.0 = 0, so the field is 0 at both.
- id: physics-2/electrostatics-and-electric-fields/conductors-and-shielding/ladder/rung-4-ground-it-then-empty-it
  title: 'Rung 4: ground it, then empty it'
  q: A bead with −4.0 nC hangs inside a neutral metal shell and touches nothing. The shell is connected to the ground for a moment, and then the wire is taken away. After that, the bead is pulled out through a hole so small that its effect can be left out, without touching, and carried far off. Follow the charges on the shell. What charge does it have at the end, and where?
  steps:
  - do: Before grounding, the inner wall carries +4.0 nC and the outer surface −4.0 nC.
    because: The wall cancels the bead, and the shell is neutral.
  - do: While the wire is there, the outer surface loses its −4.0 nC. That is [[4.0 × 10^{−9}|1.60 × 10^{−19}]] = 2.5 × 10^{10} electrons.
    because: The extra electrons on the outside push each other away, and the wire gives them a path. The charge on the wall is held by the bead.
  - do: With the wire gone, the shell has +4.0 nC, all on the inner wall.
    because: No charge can come or go any more.
  - do: With the bead gone, the +4.0 nC is on the outer surface.
    because: Now the hole is empty, so its wall can carry no charge.
  a: "+4.0 nC, all on the outer surface"
  check: 'This is charging by induction: the sign left on the metal is opposite to the sign of the bead. The neutral shell lost −4.0 nC through the wire and nothing after that, so it ends with 0 − (−4.0) = +4.0 nC.'
```

## Flash cards

```quarry-flash
- id: physics-2/electrostatics-and-electric-fields/conductors-and-shielding/flash/why-is-there-no-field-in
  q: Why is there no field in a metal whose charges are at rest?
  a: Any field there would push the free electrons on, so they would not be at rest.
- id: physics-2/electrostatics-and-electric-fields/conductors-and-shielding/flash/how-does-the-field-stand-right
  q: How does the field stand right outside a metal surface with its charges at rest?
  a: Square to the surface. It is [[σ|ε_{0}]], out of the metal where σ is positive and into it where σ is negative.
- id: physics-2/electrostatics-and-electric-fields/conductors-and-shielding/flash/does-a-closed-metal-box-hide
  q: A neutral, closed metal box is not grounded. Does it hide the field of a charge placed inside it?
  a: No. The outer surface takes a charge equal to the one inside, and that charge makes a field outside.
```
