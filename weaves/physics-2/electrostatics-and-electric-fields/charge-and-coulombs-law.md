---
id: d95ea0c3-f89d-571b-9c90-0baa90c14b3f
slug: charge-and-coulombs-law
title: Charge and Coulomb's law
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/electrostatics-and-electric-fields/charge-and-coulombs-law
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Charge and Coulomb's law

## In plain words

Two charges push or pull on each other, and the force fades fast as they move apart. Move them twice as far apart and one quarter of the force is left. Move them three times as far and one ninth is left. The force also grows with each charge: double one of them and the force doubles. **Coulomb's law** puts these facts in one formula. It is for point charges at rest, which means charged objects so small beside the gap between them that their size does not matter. The force lies along the line that joins the two charges. With three or more charges, find the force that each of the others puts on the one you care about, as if the rest were absent, and add those arrows.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Force at 1 to 4 times the gap
    data:
      values:
      - r: 1
        F: 1
    layer:
    - mark: line
      data:
        values:
        - r: 0.95
          F: 1.108
        - r: 1
          F: 1
        - r: 1.1
          F: 0.826
        - r: 1.25
          F: 0.64
        - r: 1.4
          F: 0.51
        - r: 1.6
          F: 0.391
        - r: 1.8
          F: 0.309
        - r: 2
          F: 0.25
        - r: 2.25
          F: 0.198
        - r: 2.5
          F: 0.16
        - r: 2.75
          F: 0.132
        - r: 3
          F: 0.111
        - r: 3.5
          F: 0.082
        - r: 4
          F: 0.0625
        - r: 4.5
          F: 0.049
    - mark: point
      data:
        values:
        - r: 1
          F: 1
        - r: 2
          F: 0.25
        - r: 3
          F: 0.111
        - r: 4
          F: 0.0625
    - mark: text
      data:
        values:
        - r: 1
          F: 1
          t: all
        - r: 2
          F: 0.25
          t: "1/4"
        - r: 3
          F: 0.111
          t: "1/9"
        - r: 4
          F: 0.0625
          t: "1/16"
      encoding:
        text:
          field: t
          type: nominal
    encoding:
      x:
        field: r
        type: quantitative
        title: Gap (times the first gap)
        scale:
          domain:
          - 0.5
          - 4.5
      "y":
        field: F
        type: quantitative
        title: Force (share of first)
        scale:
          domain:
          - 0
          - 1.15
caption: One quarter of the force is left at twice the gap, one ninth at three times, and one sixteenth at four times. The curve gives the force as a share of the force at the first gap.
```

![Force at 1 to 4 times the gap. Force (share of first) by Gap (times the first gap). From 1.108 at 0.95 down to 0.049 at 4.5. 1 at 1, 0.25 at 2, 0.111 at 3 and 0.0625 at 4. Marked: all, 1/4, 1/9 and 1/16.](./assets/diagrams/charge-and-coulombs-law-picture-1.svg)

## Why it works

Experiment gave this law, and careful tests have upheld it. A picture helps you remember the square. Whatever spreads evenly from a point crosses larger and larger spheres, and a sphere of radius r has the area 4πr². Twice as far out, the same amount covers four times the area, so each patch gets one quarter. The two charges enter as a product, q_{1}q_{2}, so swapping them changes nothing. Each charge feels a force of the same size, in the opposite direction, as Newton's third law says.

## The rule

The force between two point charges at rest has the size F = [[kq_{1}q_{2}|r²]]. Here q_{1} and q_{2} are the sizes of the charges in coulombs, without signs. The distance between them in meters is r, and k = 8.99 × 10^{9} N·m²/C². Like signs push apart; unlike signs pull together. Forces from several charges add as vectors. The value of k is for empty space, and air makes almost no difference.

## How to do it

1. Write every charge in coulombs and every distance in meters.
2. Sketch the charges. On the one you care about, draw one arrow for each of the others: away from a like charge, toward an unlike one.
3. Find the size of each force from F = [[kq_{1}q_{2}|r²]], with the sizes of the charges and no signs.
4. Split every force arrow into x and y parts, and give each part the sign your sketch shows.
5. Add the x parts, add the y parts, and join the two sums: F_{net} = √{F_{x}² + F_{y}²}.

## Worked example

```quarry-example
id: physics-2/electrostatics-and-electric-fields/charge-and-coulombs-law/example
title: Two charged beads
q: Two tiny beads sit 2.0 cm apart, with B to the right of A. Bead A carries +3.0 nC and bead B carries −5.0 nC. Find the force on each bead.
steps:
- do: q_{1} = 3.0 × 10^{−9} C, q_{2} = 5.0 × 10^{−9} C and r = 0.020 m, so r² = 4.0 × 10^{−4} m².
  because: k is given in newtons, meters and coulombs, so the other numbers must be too.
- do: F = [[(8.99 × 10^{9})(3.0 × 10^{−9})(5.0 × 10^{−9})|4.0 × 10^{−4}]] = 3.4 × 10^{−4} N.
  because: The numbers give 8.99 · 3.0 · 5.0 ÷ 4.0 = 33.7, and the powers of ten give 9 − 9 − 9 + 4 = −5, so F = 33.7 × 10^{−5} N.
- do: A is pulled to the right, and B is pulled to the left.
  because: The signs are unlike, so each bead is pulled toward the other.
a: "3.4 × 10^{−4} N on each bead: to the right on A, to the left on B."
check: At 1.0 m apart the force would be (8.99 × 10^{9})(15 × 10^{−18}) = 1.35 × 10^{−7} N. The real gap is 50 times smaller, so the force is 50² = 2,500 times larger, which gives 3.4 × 10^{−4} N.
visual:
  kind: vector_plane
  params:
    arrows:
    - - 0
      - 0
      - 3
      - 0
      - on A
    - - 8
      - 0
      - 5
      - 0
      - on B
    guides: []
    angle: []
  caption: 'Bead A at the left and bead B at the right: the two pulls have the same length and point at each other.'
```

## The trap

Putting the signs of the charges into the formula and reading a minus sign as "to the left". Let the formula give the size and the sketch give the direction. A pair that attracts pulls the left charge to the right and the right charge to the left.

## Other ways to see it

```quarry-ways
- label: One pair at a time
  text: 'Suppose A pushes a charge with 3 mN to the east and B pushes it with 4 mN to the north. A''s push is the same whether B is there or not. So lay the two arrows tip to tail: the total is √{3² + 4²} = 5 mN. Adding forces in this way is called **superposition**.'
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 3
        - 0
        - from A
      - - 3
        - 0
        - 3
        - 4
        - from B
      - - 0
        - 0
        - 3
        - 4
        - total
      guides: []
      angle: []
    caption: 'Two pushes laid tip to tail: 3 mN east and 4 mN north make 5 mN.'
- label: Next to gravity
  text: 'Gravity between two masses has the same shape: a product on top and r² below. There are two differences. Charge has two signs, so electric forces can push as well as pull. And electric forces are far stronger: between two electrons, the electric push is about 4 × 10^{42} times the pull of gravity.'
- label: Why the two forces match
  text: Give A +1 nC and B +10 nC. It is tempting to draw a longer arrow on A. But the formula has one product, 1 · 10, and no place to say whose force it is. The arrow on A and the arrow on B have the same length. Let both go from rest with no other force on them, and the lighter bead speeds up faster, because the same force acts on less mass.
```

## Common mistakes

```quarry-counter
- wrong: Pushes of 5 mN east and 12 mN north add to 17 mN.
  why: The arrows do not point the same way, so their lengths do not add.
  right: √{5² + 12²} = 13 mN, pointing between east and north.
- wrong: Two metal balls that almost touch follow F = [[kq_{1}q_{2}|r²]], with r measured between their centers.
  why: The charge on each ball shifts toward or away from the other ball, so the charges do not act from the centers.
  right: Use the formula when the objects are small beside the gap.
```

## Tips

- Check the powers of ten first: nC times nC times 10^{9} gives 10^{−9}.
- If a question changes only the distance or a charge, work with ratios and leave k out.

## Reminders

```quarry-remind
- skill: Inverse-square scaling
  text: Distance times 3 means force divided by 3² = 9.
- skill: Splitting an arrow into parts
  text: An arrow of size F from the origin toward the point (3, 4) has the parts 0.6F and 0.8F, because the point is 5 away.
```

## Practice ladder

```quarry-ladder
- id: physics-2/electrostatics-and-electric-fields/charge-and-coulombs-law/ladder/rung-1-by-ratio
  title: 'Rung 1: by ratio'
  q: Two charges push each other with 0.36 mN. One charge is doubled and the gap is tripled. What is the force now?
  steps:
  - do: Doubling a charge multiplies the force by 2.
    because: The charge stands on top of the formula, to the first power.
  - do: Tripling the gap divides the force by 9, so F = 0.36 × [[2|9]] = 0.080 mN.
    because: The distance is squared below the line.
  a: "0.080 mN"
  check: "0.080 × 9 ÷ 2 = 0.36."
- id: physics-2/electrostatics-and-electric-fields/charge-and-coulombs-law/ladder/rung-2-find-the-gap
  title: 'Rung 2: find the gap'
  q: Two small beads carry 40 nC and 25 nC and push each other with 1.0 mN. How far apart are they?
  steps:
  - do: r² = [[kq_{1}q_{2}|F]] = [[(8.99 × 10^{9})(40 × 10^{−9})(25 × 10^{−9})|1.0 × 10^{−3}]] = 8.99 × 10^{−3} m².
    because: Multiply F = [[kq_{1}q_{2}|r²]] by r² and divide by F.
  - do: r = √{8.99 × 10^{−3}} = 0.095 m.
    because: A distance is positive, so take the positive root.
  a: "0.095 m, about 9.5 cm"
  check: '[[(8.99 × 10^{9})(1.0 × 10^{−15})|0.095²]] = 1.0 × 10^{−3} N.'
- id: physics-2/electrostatics-and-electric-fields/charge-and-coulombs-law/ladder/rung-3-three-beads-in-a-row
  title: 'Rung 3: three beads in a row'
  q: 'Three beads sit on the x axis: A (+6.0 nC) at 0, B (−2.0 nC) at 3.0 cm and C (+4.0 nC) at 5.0 cm. Find the net force on B.'
  steps:
  - do: A pulls B to the left with [[(8.99 × 10^{9})(12 × 10^{−18})|0.030²]] = 1.20 × 10^{−4} N.
    because: A and B have unlike signs, and they are 3.0 cm apart.
  - do: C pulls B to the right with [[(8.99 × 10^{9})(8.0 × 10^{−18})|0.020²]] = 1.80 × 10^{−4} N.
    because: C and B have unlike signs too, and they are 2.0 cm apart.
  - do: F_{x} = 1.80 × 10^{−4} − 1.20 × 10^{−4} = 6.0 × 10^{−5} N.
    because: Right is positive, and the pulls are opposite.
  a: "6.0 × 10^{−5} N to the right, toward C"
  check: 'A has 1.5 times the charge of C at 1.5 times the distance, so its pull is 1.5 ÷ 1.5² = [[2|3]] of C''s pull, and [[2|3]] of 1.80 is 1.20. One third of C''s pull is left: 1.80 × 10^{−4} ÷ 3 = 6.0 × 10^{−5} N.'
- id: physics-2/electrostatics-and-electric-fields/charge-and-coulombs-law/ladder/rung-4-a-slanted-push
  title: 'Rung 4: a slanted push'
  q: A bead P with +5.0 nC sits at the origin. Bead A (+10 nC) is at (3.0 cm, 4.0 cm) and bead B (+6.0 nC) is at (−5.0 cm, 0). Find the net force on P.
  steps:
  - do: A is √{3.0² + 4.0²} = 5.0 cm from P. Its push is [[(8.99 × 10^{9})(50 × 10^{−18})|0.050²]] = 1.80 × 10^{−4} N, away from A.
    because: Like signs push apart, so the arrow on P points down and to the left.
  - do: The parts of A's push are F_{x} = −0.60 × 1.80 × 10^{−4} = −1.08 × 10^{−4} N and F_{y} = −0.80 × 1.80 × 10^{−4} = −1.44 × 10^{−4} N.
    because: The line from A to P runs 3.0 left and 4.0 down for each 5.0 of length.
  - do: B is also 5.0 cm away. It pushes P to the right with [[(8.99 × 10^{9})(30 × 10^{−18})|0.050²]] = 1.08 × 10^{−4} N.
    because: B sits to the left of P, and like signs push apart.
  - do: The x parts add to 0 and the y part is −1.44 × 10^{−4} N.
    because: Add x with x and y with y.
  a: "1.4 × 10^{−4} N straight down, in the −y direction"
  check: 'At equal distances forces compare like charges: 0.60 of A''s 10 nC is 6.0 nC, the charge of B, so the x parts must cancel. Straight down, 0.80 of it counts, 8.0 nC: [[(8.99 × 10^{9})(5.0 × 10^{−9})(8.0 × 10^{−9})|0.050²]] = 1.44 × 10^{−4} N.'
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - -3
        - -4
        - from A
      - - 0
        - 0
        - 3
        - 0
        - from B
      - - 0
        - 0
        - 0
        - -4
        - net
      guides:
      - - 0
        - 0
        - 3
        - 4
      - - -5
        - 0
        - 0
        - 0
      angle: []
    caption: P is at the origin. A lies at the end of the dashed line, above and to the right, and B on the axis, 5 steps to the left. The two pushes leave a net force straight down.
```

## Flash cards

```quarry-flash
- id: physics-2/electrostatics-and-electric-fields/charge-and-coulombs-law/flash/the-gap-between-two-point-charges
  q: The gap between two point charges is halved. What happens to the force?
  a: It becomes 4 times as large.
- id: physics-2/electrostatics-and-electric-fields/charge-and-coulombs-law/flash/when-may-you-treat-a-charged
  q: When may you treat a charged object as a point charge?
  a: When it is so small beside the gap that its size does not matter.
- id: physics-2/electrostatics-and-electric-fields/charge-and-coulombs-law/flash/two-forces-act-on-a-charge
  q: 'Two forces act on a charge: 6 mN east and 8 mN south. How large is the net force?'
  a: "10 mN, because √{6² + 8²} = 10."
```
