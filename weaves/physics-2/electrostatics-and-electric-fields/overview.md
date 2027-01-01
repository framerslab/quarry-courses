---
id: "074bf3d3-a76c-554c-bf7d-55f171bb8f83"
slug: overview
title: Electrostatics and electric fields
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/electrostatics-and-electric-fields
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - charge-conductors-and-insulators
  - charge-and-coulombs-law
  - electric-fields-and-dipoles
  - fields-of-spread-out-charge
  - dipoles-in-a-field
  - electric-flux-and-gauss-law
  - gauss-law-with-symmetry
  - conductors-and-shielding
---

# Electrostatics and electric fields

## The story

This unit is about electric charges at rest. It starts with what charge is and how it moves in metals and stays put in plastics. Then it gives the force between two charges, and the field that charges set up in the space around them. It adds up the field of charge spread along a thread or a ring, and shows what a field does to a dipole. Gauss's law gives a shorter way to the field of balls, long lines and wide sheets, and the last lesson shows why a closed metal box keeps outside fields out.

## In picture-book words

```quarry-eli5
text: |-
  Picture a small sprinkler head that hangs in the air and sprays water evenly in every direction. Stand close and you get soaked. Stand twice as far away and only one quarter as much water hits you, because the same water is spread over a larger ball. The push of an electric charge thins out in the same way. Nothing flows out of the charge, though. What gets thinner is the push.

  That push is there at every spot, whether or not anybody stands in it. Draw one arrow at each spot, and you have a map of the electric field. Around a positive charge the arrows point out. A negative charge is like a drain, and the arrows point in. With two charges, you add the two arrows at each spot.

  Now hang a bag of thin netting around the sprinkler. All its water comes out through the netting, whatever the shape of the bag. Water from a sprinkler outside goes in on one side and out on another, so it adds nothing to the count. Count what comes out, take away what goes in, and you know what is inside. For electric charge, that is Gauss's law.
visual:
  kind: vector_plane
  params:
    arrows:
    - - 0
      - 0
      - 6
      - 0
      - out
    - - 0
      - 0
      - -6
      - 0
      - out
    - - 0
      - 0
      - 0
      - -6
      - out
    - - 1
      - 6
      - 6
      - 1
      - passing
    guides:
    - - -4
      - -4
      - 4
      - -4
    - - 4
      - -4
      - 4
      - 4
    - - 4
      - 4
      - -4
      - 4
    - - -4
      - 4
      - -4
      - -4
    angle: []
  caption: The dashed box is the bag, with the sprinkler at its center. Each of the three jets from the center comes out once. The passing jet, from a sprinkler outside, goes in and comes out again.
```

## The plan

```quarry-plan
know:
- Net charge comes in whole numbers of e = 1.60 × 10^{−19} C, and the total changes only if charge comes in or goes out.
- F = [[kq_{1}q_{2}|r²]] for point charges at rest, with the sizes of the charges and no signs. Like signs push apart, unlike signs pull together.
- F = qE. Around a point charge of size Q, E = [[kQ|r²]].
- Φ = [[Q_{enc}|ε_{0}]] for the total flux out of a closed surface.
- There is no field in a metal whose charges are at rest.
rebuild:
- The field of an evenly charged ball, long line or wide sheet. Rebuild it from EA = [[Q_{enc}|ε_{0}]] and the area that the field passes through.
- The field right outside a metal, [[σ|ε_{0}]]. Rebuild it with a short can that has one end in the metal.
- The field far from a dipole. Rebuild it by subtracting the fields of two point charges.
- The charges on the two walls of a metal shell. Rebuild them from zero flux in the metal and the shell's own total.
sheet:
- k = 8.99 × 10^{9} N·m²/C², ε_{0} = [[1|4πk]] = 8.85 × 10^{−12} C²/(N·m²).
- 'Spread-out charge: dq = λ dx, σ dA or ρ dV, and dE = [[k dq|r²]].'
- 'Evenly charged ring, on its axis: E = [[kQx|(x² + R²)^{3/2}]].'
- 'Dipole: p = qd, τ = pE sin θ, U = −pE cos θ. Far away: [[2kp|r³]] on its line, [[kp|r³]] beside it.'
- 'Evenly charged solid ball, inside: [[kQr|R³]]. Long line: [[λ|2πε_{0}r]]. Wide sheet: [[σ|2ε_{0}]].'
devices:
- Away from plus, toward minus.
- Inside counts, outside cancels.
- Sine for the twist, cosine for the energy.
- 'Ball: r squared. Line: r. Sheet: no r.'
```

## Refreshers

```quarry-refresh
id: physics-2/electrostatics-and-electric-fields/refresh/metric-charge-prefixes
title: Metric prefixes for charge
plain: 'Everyday static charges are millionths or billionths of a coulomb (C), so they are written with a prefix in front of the C. A prefix stands for a power of ten: milli (m) is 10^{−3}, micro (µ) is 10^{−6}, nano (n) is 10^{−9} and pico (p) is 10^{−12}. Lengths work in the same way: 1 cm is 10^{−2} m and 1 mm is 10^{−3} m. Before you put a number into a formula, swap its prefix for the power of ten.'
why: 'A constant such as k is measured in newtons, meters and coulombs, so every number beside it must be in those units. To multiply powers of ten, add their exponents: 10³ × 10² is three factors of ten times two more, which makes five factors of ten, 10^{5}. A negative exponent counts divisions by ten, and the same rule holds.'
steps:
- 'The problem: multiply a charge of 40 nC by a charge of 0.30 µC, and give the product in C².'
- "40 nC = 40 × 10^{−9} C, because nano stands for 10^{−9}."
- "0.30 µC = 0.30 × 10^{−6} C, because micro stands for 10^{−6}."
- 'Multiply the numbers and add the exponents: 40 × 0.30 = 12 and −9 + (−6) = −15.'
- The product is 12 × 10^{−15} = 1.2 × 10^{−14} C². Dividing the number by 10 raises the exponent by 1.
- 'Check in nanocoulombs: 0.30 µC is 300 nC, and 40 × 300 = 12,000. One nC² is 10^{−18} C², and 12,000 × 10^{−18} = 1.2 × 10^{−14}.'
tryit:
- id: physics-2/electrostatics-and-electric-fields/refresh/metric-charge-prefixes/try/write-0-045-uc-in-nanocoulombs
  q: Write 0.045 µC in nanocoulombs, and then in coulombs.
  a: "45 nC, because 1 µC is 1,000 nC. In coulombs it is 45 × 10^{−9} = 4.5 × 10^{−8} C."
- id: physics-2/electrostatics-and-electric-fields/refresh/metric-charge-prefixes/try/a-gap-of-8-0-mm
  q: A formula needs the square of a gap of 8.0 mm. How much is that in square meters?
  a: "6.4 × 10^{−5} m², because (8.0 × 10^{−3})² = 64 × 10^{−6}."
visual:
  kind: value_rows
  params:
    headings:
    - Unit
    - The same charge
    rows:
    - - µC
      - "0.002"
    - - nC
      - "2"
    - - pC
      - "2,000"
    focus: []
  caption: One charge written three ways. Each step from micro to nano to pico multiplies the number by 1,000.
counter:
- wrong: (5.0 cm)² = 25 × 10^{−2} m².
  why: The 10^{−2} is squared along with the 5.0.
  right: (5.0 × 10^{−2} m)² = 25 × 10^{−4} m² = 2.5 × 10^{−3} m².
tips:
- From m to µ to n to p, each step is a factor of 1,000.
- An answer in this unit is rounded to about as many digits as the numbers in its question have. The steps keep one or two more.
```

```quarry-refresh
id: physics-2/electrostatics-and-electric-fields/refresh/inverse-square-scaling
title: Inverse-square scaling
plain: Suppose a quantity follows y = [[c|r²]], where r is a distance and c is a fixed number above 0. You do not need c to compare two distances. Divide the new distance by the old one, square the result, and divide y by that. If the new point is closer, the ratio is below 1, and y grows.
why: Write y_{1} = [[c|r_{1}²]] and y_{2} = [[c|r_{2}²]], and divide the second by the first. The c cancels, and [[y_{2}|y_{1}]] = [[r_{1}²|r_{2}²]] is left. Only the ratio of the distances counts, so even the unit of length does not matter, as long as both distances use the same one.
steps:
- 'The problem: a force follows the inverse-square rule and is 48 µN at 3.0 cm. Find it at 12 cm.'
- 'Ratio of the distances: 12 ÷ 3.0 = 4.'
- 'Square the ratio, because the distance is squared in the rule: 4² = 16.'
- 'Divide: 48 ÷ 16 = 3.0 µN.'
- 'Check: y times r² must be the same number at both places. 48 × 3.0² = 432 and 3.0 × 12² = 432.'
tryit:
- id: physics-2/electrostatics-and-electric-fields/refresh/inverse-square-scaling/try/an-inverse-square-force-is-90
  q: An inverse-square force is 90 µN at 2.0 cm. What is it at 6.0 cm?
  a: "10 µN, because the distance is 3 times as large and 90 ÷ 3² = 10."
- id: physics-2/electrostatics-and-electric-fields/refresh/inverse-square-scaling/try/an-inverse-square-quantity-is-7
  q: An inverse-square quantity is 7 at r = 20 cm. What is it at r = 5 cm?
  a: "112. The ratio is [[1|4]], its square is [[1|16]], and 7 ÷ [[1|16]] = 7 × 16 = 112."
visual:
  kind: fntable
  params:
    in: r
    out: "y"
    x:
    - 1
    - 2
    - 3
    - 4
    "y":
    - 144
    - 36
    - 16
    - 9
  caption: y is 144 divided by r². From r = 1 to r = 2 it is divided by 4, and from r = 1 to r = 3 by 9.
counter:
- wrong: Twice as far away, half as much.
  why: The distance stands below the line twice, once for each r in r · r.
  right: Twice as far away, one quarter as much.
tips:
- 'Before you compute, say which way it goes: farther means less, closer means more.'
```

```quarry-refresh
id: physics-2/electrostatics-and-electric-fields/refresh/splitting-an-arrow-into-parts
title: Splitting an arrow into parts
plain: A force has a size and a direction, so it is drawn as an arrow. You can replace any arrow on flat paper by two others, one along x and one along y. These are its parts. A part that points left or down counts as negative. To add several arrows, add all the x parts, add all the y parts, and turn the two sums back into one arrow.
why: Walk along the slanted arrow, or walk its x part and then its y part. You end at the same place. The arrow and its two parts make a right triangle, with the arrow as the longest side. So each part is a fixed share of the arrow, and the Pythagorean theorem gives the length of the arrow back from its parts.
steps:
- 'The problem: one force of 26 N points from the origin toward the point (5, 12), and another of 3 N points to the left. Find their sum.'
- The point is √{5² + 12²} = 13 away. So for each 13 of its length, the first arrow goes 5 to the right and 12 up.
- Its parts are [[5|13]] × 26 = 10 N along x and [[12|13]] × 26 = 24 N along y.
- The second force has the parts −3 N and 0, because it points straight to the left.
- 'Add x with x and y with y: 10 − 3 = 7 N and 24 + 0 = 24 N.'
- The size of the sum is √{7² + 24²} = 25 N. It points up and a little to the right.
- 'Check: take the second force away again. The parts are then 7 + 3 = 10 N and 24 N. They are in the ratio 5 to 12, and √{10² + 24²} = 26 N: the first force is back.'
tryit:
- id: physics-2/electrostatics-and-electric-fields/refresh/splitting-an-arrow-into-parts/try/a-force-of-50-n-points
  q: A force of 50 N points from the origin toward the point (−3, 4). What are its parts?
  a: −30 N along x and 40 N along y. The point is 5 away, so the shares are −[[3|5]] and [[4|5]].
- id: physics-2/electrostatics-and-electric-fields/refresh/splitting-an-arrow-into-parts/try/the-parts-of-a-net-force
  q: The parts of a net force are 9 N along x and −40 N along y. How large is the force?
  a: "41 N, because √{9² + 40²} = √{1,681} = 41."
visual:
  kind: vector_plane
  params:
    arrows:
    - - 0
      - 0
      - 5
      - 12
      - "26 N"
    - - 0
      - 0
      - 5
      - 0
      - "10 N"
    - - 0
      - 0
      - 0
      - 12
      - "24 N"
    guides:
    - - 5
      - 0
      - 5
      - 12
    - - 0
      - 12
      - 5
      - 12
    angle: []
  caption: One grid step is 2 N. The 26 N arrow toward (5, 12) has a part of 10 N along x and a part of 24 N along y.
counter:
- wrong: An arrow of 10 N halfway between the axes has two parts of 5 N each.
  why: The parts are the legs of a right triangle, so their squares add, and 5² + 5² = 50, not 100.
  right: Each part is √{50} N, about 7.07 N, because 50 + 50 = 100 = 10².
tips:
- Call θ the angle turned counterclockwise from the positive x axis to the arrow. Then the shares are cos θ along x and sin θ along y.
```

```quarry-refresh
id: physics-2/electrostatics-and-electric-fields/refresh/an-integral-as-a-sum-of-small-pieces
title: An integral as a sum of small pieces
plain: The integral ∫_{a}^{b} f(x) dx cuts the stretch from a to b into thin steps, multiplies f(x) by the width dx of each step, and adds the results. You need it when f changes along the way, so that one multiplication will not do. To work it out, find a function whose derivative is f. It is called an antiderivative. Take its value at b and subtract its value at a.
why: Call the antiderivative G. Over one thin step, G changes by about its slope times the width, which is f(x) dx. The changes of all the steps together make the whole change from a to b, which is G(b) − G(a). Where f has no breaks, the error shrinks to nothing in the limit of ever thinner steps.
steps:
- 'The problem: find ∫_{2}^{5} [[20|x²]] dx.'
- The derivative of −[[1|x]] is [[1|x²]], so an antiderivative of [[20|x²]] is −[[20|x]].
- At x = 5 it is −4, and at x = 2 it is −10.
- 'Subtract the start from the end: −4 − (−10) = 6.'
- 'Check with three steps of width 1, each with the value at its middle: 3.20 + 1.63 + 0.99 = 5.82. That is close to 6, and thinner steps come closer.'
tryit:
- id: physics-2/electrostatics-and-electric-fields/refresh/an-integral-as-a-sum-of-small-pieces/try/find-the-integral-of-8-x2
  q: Find ∫_{1}^{4} [[8|x²]] dx.
  a: "6, because an antiderivative is −[[8|x]], and −2 − (−8) = 6."
- id: physics-2/electrostatics-and-electric-fields/refresh/an-integral-as-a-sum-of-small-pieces/try/the-derivative-of-s4-is-4s3
  q: The derivative of s^{4} is 4s³. Use this to find ∫_{0}^{3} 4s³ ds.
  a: "81, because 3^{4} − 0^{4} = 81."
visual:
  kind: fntable
  params:
    in: Middle of the step
    out: "20 ÷ x²"
    x:
    - 2.5
    - 3.5
    - 4.5
    "y":
    - 3.2
    - 1.63
    - 0.99
  caption: Three steps of width 1 between 2 and 5. The values add to 5.82, close to the integral, 6.
counter:
- wrong: ∫_{2}^{5} [[1|x²]] dx = [[1|5]] − [[1|2]].
  why: The antiderivative of [[1|x²]] is −[[1|x]], with a minus sign. Without it, a sum of positive pieces comes out negative.
  right: ∫_{2}^{5} [[1|x²]] dx = −[[1|5]] + [[1|2]] = 0.3.
tips:
- 'A quick test: the integral lies between the smallest and the largest value of f, each times the length of the stretch.'
- 'Two rules give the slope of a function that is built from others. Chain rule: if s depends on u, and u on x, then the slope of s along x is the slope of s along u, times the slope of u along x. Quotient rule: the slope of [[u|w]] is w times the slope of u, less u times the slope of w, all divided by w².'
```

## Vocabulary

```quarry-vocab
- id: physics-2/electrostatics-and-electric-fields/term/electric-charge
  term: electric charge
  pronunciation: ih-LEK-trik chahrj
  plain: A property of matter that comes in two kinds, positive and negative. Like kinds push apart and unlike kinds pull together. It is counted in coulombs (C).
  like: 'Water poured between two glasses: one gains what the other loses.'
  example: An object with 1,000 extra electrons carries −1.6 × 10^{−16} C.
  visual:
    kind: value_rows
    params:
      headings:
      - Particle
      - Charge
      rows:
      - - Proton
        - +e
      - - Electron
        - −e
      - - Neutron
        - "0"
      focus:
      - 1
      - 2
    caption: A proton and an electron carry charges of the same size and opposite sign.
- id: physics-2/electrostatics-and-electric-fields/term/conductor
  term: conductor
  pronunciation: kun-DUK-ter
  plain: A material that lets charge travel through it. In a metal, some electrons can move through the whole piece.
  like: An open floor where people can walk anywhere.
  example: Charge put on one end of a copper bar spreads over its whole surface.
  visual:
    kind: value_rows
    params:
      headings:
      - Copper bar
      - Charge at first
      - A moment later
      rows:
      - - Left end
        - −4 nC
        - −2 nC
      - - Right end
        - "0"
        - −2 nC
      focus: []
    caption: Far from other charges, charge put on one end of a metal bar spreads until both halves have the same share.
- id: physics-2/electrostatics-and-electric-fields/term/insulator
  term: insulator
  pronunciation: IN-suh-lay-ter
  plain: A material in which electrons stay close to where they are, such as rubber, glass or dry plastic.
  like: A theater where everybody keeps to one seat.
  example: A plastic comb stays charged at the end you rubbed.
  visual:
    kind: value_rows
    params:
      headings:
      - Plastic bar
      - Charge at first
      - A moment later
      rows:
      - - Left end
        - −4 nC
        - −4 nC
      - - Right end
        - "0"
        - "0"
      focus: []
    caption: Charge put on one end of a plastic bar stays there.
- id: physics-2/electrostatics-and-electric-fields/term/polarization
  term: polarization
  pronunciation: poh-ler-ih-ZAY-shun
  plain: A shift of charge inside an object when another charge is near. One side becomes slightly positive and the other slightly negative. The total does not change.
  like: A crowd that leans away from a loud noise, while nobody leaves the room.
  example: A charged comb polarizes a neutral scrap of paper, and then pulls it.
  visual:
    kind: value_rows
    params:
      headings:
      - Scrap of paper
      - Charge
      rows:
      - - Near side
        - slightly +
      - - Far side
        - slightly −
      - - Total
        - "0"
      focus:
      - 3
    caption: A neutral scrap of paper near a negative comb. The two sides differ, and the total is zero as before.
- id: physics-2/electrostatics-and-electric-fields/term/coulombs-law
  term: Coulomb's law
  pronunciation: KOO-lahmz law
  plain: The rule for the force between two point charges at rest. Its size is [[kq_{1}q_{2}|r²]], with the sizes of the charges and no signs. It acts along the line that joins them.
  like: The warmth of a candle, which fades fast as you step back.
  example: Two charges of +1.0 nC, 1.0 cm apart, push each other with 9.0 × 10^{−5} N.
  visual:
    kind: value_rows
    params:
      headings:
      - Gap
      - Force
      rows:
      - - "1.0 cm"
        - "90 µN"
      - - "2.0 cm"
        - "22 µN"
      - - "3.0 cm"
        - "10 µN"
      focus: []
    caption: The push between two charges of +1.0 nC. Twice the gap leaves one quarter of the force, and three times the gap one ninth.
- id: physics-2/electrostatics-and-electric-fields/term/superposition
  term: superposition
  pronunciation: soo-per-puh-ZISH-un
  plain: Adding the forces, or the fields, of several charges as arrows. Each charge acts as if the others were not there.
  like: Two people pushing one cart, each with a push of their own.
  example: Forces of 8 mN to the right and 6 mN to the left add to 2 mN to the right.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 2
        - 8
        - 2
        - "8 mN"
      - - 8
        - 0
        - 2
        - 0
        - "6 mN"
      - - 0
        - -2
        - 2
        - -2
        - sum
      guides:
      - - 8
        - 0
        - 8
        - 2
      - - 2
        - -2
        - 2
        - 0
      angle: []
    caption: A dashed line takes the end of each arrow down to the next row. 8 mN to the right and 6 mN back leave 2 mN to the right.
- id: physics-2/electrostatics-and-electric-fields/term/electric-field
  term: electric field
  pronunciation: ih-LEK-trik feeld
  plain: The force on each coulomb of positive charge at a point. Where it is not zero, it has a size and a direction. Its unit is N/C.
  like: A weather map with a wind arrow at every town.
  example: In a field of 300 N/C that points up, a charge of +2.0 nC is pushed up with 6.0 × 10^{−7} N.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 6
        - 0
        - 2
        - 0
        - E
      - - -6
        - 0
        - -2
        - 0
        - E
      - - 0
        - 6
        - 0
        - 2
        - E
      - - 0
        - -6
        - 0
        - -2
        - E
      guides: []
      angle: []
    caption: A negative charge sits at the center. At equal distances the field is equally strong, and it points toward the charge from every side.
- id: physics-2/electrostatics-and-electric-fields/term/electric-dipole
  term: electric dipole
  pronunciation: ih-LEK-trik DY-pohl
  plain: Two charges of equal size and opposite sign, held a small distance apart.
  like: A stick with a positive bead at one end and a negative bead at the other.
  example: 'A water molecule: its oxygen side is slightly negative, its hydrogen side slightly positive.'
  visual:
    kind: value_rows
    params:
      headings:
      - End
      - Charge
      - Push
      rows:
      - - Positive
        - +q
        - along field
      - - Negative
        - −q
        - against field
      - - Both
        - "0"
        - none
      focus:
      - 3
    caption: The two charges of a dipole add to zero, and so do the pushes on them in a uniform field.
- id: physics-2/electrostatics-and-electric-fields/term/dipole-moment
  term: dipole moment
  pronunciation: DY-pohl MOH-ment
  plain: An arrow p from the negative to the positive charge of a dipole. Its size is p = qd, one charge times the distance between the two.
  like: 'A handle: the longer it is, the harder a field can twist the dipole.'
  example: Charges of ±2.0 nC held 1.0 cm apart have p = 2.0 × 10^{−11} C·m.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - -4
        - 0
        - 4
        - 0
        - p
      guides:
      - - -4
        - -1
        - -4
        - 1
      - - 4
        - -1
        - 4
        - 1
      angle: []
    caption: The negative charge is at the dashed line on the left, and the positive one at the dashed line on the right. The arrow p runs from minus to plus.
- id: physics-2/electrostatics-and-electric-fields/term/charge-density
  term: charge density
  pronunciation: chahrj DEN-sih-tee
  plain: The charge on each meter of a line (λ), on each square meter of a surface (σ) or in each cubic meter of a solid (ρ).
  like: 'Butter on toast: how much lies on each square inch.'
  example: "6.0 nC spread evenly along 2.0 m is λ = 3.0 nC/m."
  visual:
    kind: value_rows
    params:
      headings:
      - Letter
      - Charge for each
      - Unit
      rows:
      - - λ
        - meter
        - C/m
      - - σ
        - square meter
        - C/m²
      - - ρ
        - cubic meter
        - C/m³
      focus: []
    caption: Three densities, for charge on a line, on a surface and in a solid.
- id: physics-2/electrostatics-and-electric-fields/term/electric-flux
  term: electric flux
  pronunciation: ih-LEK-trik fluks
  plain: How much field passes through a surface. For a flat surface in a uniform field it is EA cos θ, with θ measured from the normal.
  like: 'The rain that a bucket catches: less when you tilt it.'
  example: A field of 100 N/C straight through 0.50 m² has a flux of 50 N·m²/C.
  visual:
    kind: value_rows
    params:
      headings:
      - Angle θ
      - cos θ
      - Flux
      rows:
      - - "0°"
        - "1"
        - the most
      - - "60°"
        - "0.5"
        - half of that
      - - "90°"
        - "0"
        - none
      focus: []
    caption: The flux is largest when the field runs along the normal, and zero when it runs along the surface.
- id: physics-2/electrostatics-and-electric-fields/term/normal
  term: normal
  pronunciation: NOR-mul
  plain: The line that stands square to a surface at a point. On a closed surface it points outward.
  like: A flagpole on level ground.
  example: The normal of a level table top points straight up.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 2
        - 3
        - 7
        - 3
        - normal
      guides:
      - - 2
        - 1
        - 2
        - 5
      angle: []
    caption: The dashed line is a surface seen edge on. The normal makes a right angle with it.
- id: physics-2/electrostatics-and-electric-fields/term/gauss-law
  term: Gauss's law
  pronunciation: GOWS-iz law
  plain: The total flux out of a closed surface is the net charge inside it divided by ε_{0}, whatever the shape of the surface.
  like: Water that leaves a net bag, minus water that enters it, tells you what the sprinklers inside give.
  example: A charge of +17.7 nC inside a closed box sends a total flux of 2,000 N·m²/C out of it.
  visual:
    kind: note
    params:
      lines:
      - Φ = [[Q_{enc}|ε_{0}]]
      - 'Charge inside: counts'
      - 'Charge outside: adds 0'
    caption: Only the net charge inside the surface sets the total flux.
- id: physics-2/electrostatics-and-electric-fields/term/gaussian-surface
  term: Gaussian surface
  pronunciation: GOW-see-un SUR-fis
  plain: A closed surface that you imagine in order to use Gauss's law on it. Nothing solid has to be there.
  like: A fence drawn on a map, not built on the ground.
  example: A sphere of radius 10 cm, imagined around a charged bead.
  visual:
    kind: value_rows
    params:
      headings:
      - Charge on
      - Surface
      rows:
      - - A ball
        - A sphere
      - - A long line
        - A can around it
      - - A wide sheet
        - A short can
      focus: []
    caption: The surface you imagine is chosen to match the shape of the charge. The short can pokes out on both sides of the sheet.
- id: physics-2/electrostatics-and-electric-fields/term/faraday-cage
  term: Faraday cage
  pronunciation: FAIR-uh-day kayj
  plain: A closed metal box that keeps outside electric fields out. Free electrons in the metal shift until their field cancels the outside one. A box of fine wire mesh keeps out most of the field.
  like: A tug of war that ends in a draw everywhere inside the box.
  example: 'A charged rod is held next to a closed, empty metal box: the field inside the box is zero.'
  visual:
    kind: value_rows
    params:
      headings:
      - Place
      - Total field
      rows:
      - - Near the rod
        - strong
      - - In the metal
        - "0"
      - - Inside the box
        - "0"
      focus:
      - 2
      - 3
    caption: Next to a charged rod, the total field is zero in the metal of a closed box and in the empty space inside it.
```
