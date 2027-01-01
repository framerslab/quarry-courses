---
id: "7fd22605-9161-56c7-b1c9-093cd0808980"
slug: amperes-law-and-solenoids
title: Ampere's law and solenoids
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/magnetic-fields-and-forces/amperes-law-and-solenoids
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Ampere's law and solenoids

## In plain words

Picture a wind that blows in rings around a post. Walk once around the post, and at every step add up how much the wind helps you along. A wide round is longer, but the wind out there is weaker, and the total comes out the same. The magnetic field around a wire is like that, and the total depends only on the current inside your path. This is **Ampere's law**. Its best use is a long coil wound like a spring, a **solenoid**. Away from its ends, the fields of all the turns add up to one strong, even field inside it, and outside almost nothing is left. The field depends on the current and on how closely the turns sit, not on how wide the coil is.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 1
    - 1
    - 9
    - 1
    - B
  - - 1
    - 0
    - 9
    - 0
    - B
  - - 1
    - -1
    - 9
    - -1
    - B
  guides:
  - - 0
    - 2
    - 10
    - 2
  - - 0
    - -2
    - 10
    - -2
  angle: []
caption: The middle part of a long coil, cut open along its length. The dashed lines are the two rows of cut wire. Far from the ends, B runs along the coil inside and is equally strong everywhere. Outside, beside this part, it is close to zero.
```

![B from (1, 1) to (9, 1). B from (1, 0) to (9, 0). B from (1, −1) to (9, −1). Dashed guides: (0, 2) to (10, 2); (0, −2) to (10, −2).](./assets/diagrams/amperes-law-and-solenoids-picture-1.svg)

## Why it works

Around a straight wire, any path can be cut into tiny steps along the wire, outward, inward and around. Only the steps around run along the field. The others add nothing. A step around, through the small angle α, is rα long and adds [[μ_{0}I|2πr]] · rα = [[μ_{0}I|2π]] · α, whatever r is. Once around the wire the angles add to 2π, and the total is μ_{0}I. On a path beside the wire they add to 0, so a current outside gives nothing. Fields of several wires add, so their currents add too. For a solenoid the rectangle gives BL = μ_{0}(nL)I, and the length L cancels.

## The rule

For steady currents with nothing magnetic near, such as a core of iron or nickel, and for any closed path, ∮ B · ds = μ_{0}I_{enc}. The circle on the integral sign says that the path is closed. On the left you add, for every step ds, its length times the part of B along it. I_{enc} is the net current through the path. Curl the fingers of your right hand the way you walk: currents along the thumb count as plus, the others as minus. Take a closely wound solenoid without a core, much longer than it is wide, with n turns on each meter. Away from its ends, to a good approximation, B = μ_{0}nI inside, along its axis, and B = 0 outside. With N turns on the length L, n = [[N|L]].

## How to do it

1. Choose a closed path on which the field is equally strong and along the path, or runs across it, or is zero: a circle around a wire, a rectangle through a coil.
2. Add up the left side: B times the length of the part that runs along the field.
3. Count the currents through the path, with their signs. Leave out every current that passes outside.
4. Set the sum equal to μ_{0}I_{enc} and solve for B.
5. For a solenoid, find n = [[N|L]] with the length in meters first, and then use B = μ_{0}nI.

## Worked example

```quarry-example
id: physics-2/magnetic-fields-and-forces/amperes-law-and-solenoids/example
title: A coil on a cardboard tube
q: "600 turns of wire are wound evenly on a cardboard tube, over a length of 25 cm. The tube is 3.0 cm wide. The wire carries 1.8 A. How strong is the field inside, near the middle?"
steps:
- do: n = [[N|L]] = [[600|0.25]] = 2,400 turns on each meter.
  because: The formula needs the turns on a meter, not the turns in all.
- do: B = μ_{0}nI = (4π × 10^{−7})(2,400)(1.8) ≈ 5.4 × 10^{−3} T.
  because: The coil is about eight times as long as it is wide, so near the middle it counts as long.
a: about 5.4 mT, along the tube
check: 'By a rectangle with a side of 5.0 cm inside: it catches 2,400 × 0.050 = 120 turns, so I_{enc} = 120 × 1.8 = 216 A. Then B × 0.050 = 4π × 10^{−7} × 216 ≈ 2.71 × 10^{−4}, and B ≈ 5.4 × 10^{−3} T. The width of the tube never came in.'
```

## The trap

Putting the number of all turns, N, where n belongs. 600 turns squeezed into 25 cm and 600 turns stretched over a meter have very different fields. Divide by the length of the coil, in meters, before you multiply by anything else.

## Other ways to see it

```quarry-ways
- label: Two rounds with numbers
  text: A long wire carries 10 A. Go around it once at 2 cm and once at 5 cm. The field is weaker on the larger circle, and the circle is longer by the same factor. Field times length is the same both times, and it equals μ_{0} times 10 A.
  visual:
    kind: value_rows
    params:
      headings:
      - Field
      - Length
      - Product
      rows:
      - - "100 μT"
        - "0.126 m"
        - "12.6 μT·m"
      - - "40 μT"
        - "0.314 m"
        - "12.6 μT·m"
      focus: []
    caption: 'First the circle of 2 cm, then the one of 5 cm. The product depends on the current alone: 4π × 10⁻⁷ × 10 = 12.6 × 10⁻⁶ T·m.'
- label: The rectangle through a coil
  text: To find the field of a solenoid, walk around a rectangle that has one long side inside the coil and the other outside. Side 1 runs along the field, which is very nearly even there, and gives B times its length L. Sides 2 and 4 run across the field, so they give nothing. Side 3 lies outside, far from the ends, where there is almost no field. So for a long coil the whole round gives BL, very nearly. The current inside the path is one I for each turn that the rectangle catches, and that is nL turns.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 2
        - 0
        - 7
        - 0
        - "1"
      - - 7
        - 0
        - 7
        - 4
        - "2"
      - - 7
        - 4
        - 2
        - 4
        - "3"
      - - 2
        - 4
        - 2
        - 0
        - "4"
      guides:
      - - 0
        - 1.3
        - 9
        - 1.3
      angle: []
    caption: The dashed line is one row of the coil's wire. Below it is the inside, with B to the right. The turns between side 4 and side 2 are the ones that pass through the rectangle.
- label: Next to Gauss's law
  text: Both laws tie a sum over a boundary to what is inside. Gauss's law takes a closed surface and counts the charge in it. Ampere's law takes a closed path and counts the current through it. Neither cares about the shape of the boundary, though Ampere's law in this form needs steady currents. Both give the field quickly only when the arrangement is symmetric.
  visual:
    kind: value_rows
    params:
      headings:
      - Law
      - Boundary
      - Counts
      rows:
      - - Gauss
        - closed surface
        - charge inside
      - - Ampere
        - closed path
        - current through
      focus: []
    caption: The totals are Q/ε₀ for the charge Q inside and μ₀I for the current I through the path.
```

## Common mistakes

```quarry-counter
- wrong: The sum around a path is zero, so there is no field along it.
  why: Parts of the walk that go with the field can cancel parts that go against it. Beside a wire the sum is zero, and yet the field is there at every point.
  right: A zero sum tells you that the net current through the path is zero, and no more.
- wrong: A wider solenoid has a weaker field, as a wider loop has.
  why: In the rectangle the radius never appears. A wider turn is weaker at its own center, but the field of each turn then reaches farther along the axis, so more turns help at any one point.
  right: For long coils with the same n and I, the field is the same at any width.
```

## Tips

- A round number to keep: 1,000 turns on a meter with 1 A give about 1.3 mT.
- Ampere's law needs a complete circuit and a steady current. For a short piece of wire alone, go back to the Biot-Savart law.

## Reminders

```quarry-remind
- skill: Straight wires and the force between them
  text: Around a long straight wire B = [[μ_{0}I|2πr]], in circles. Ampere's law gives the same in one line, from B · 2πr = μ_{0}I.
- skill: Electric flux and Gauss's law
  text: The total flux out of a closed surface is [[Q_{enc}|ε_{0}]], and charges outside add nothing.
```

## Practice ladder

```quarry-ladder
- id: physics-2/magnetic-fields-and-forces/amperes-law-and-solenoids/ladder/rung-1-count-the-current
  title: 'Rung 1: count the current'
  q: Three wires pass through a loop drawn on paper. Two carry 4.0 A and 2.0 A toward you, and the third carries 7.0 A away from you. A fourth wire, with 9.0 A, passes outside the loop. You go around the loop counterclockwise. What is I_{enc}, and what is the sum of B · ds around the loop?
  steps:
  - do: I_{enc} = 4.0 + 2.0 − 7.0 = −1.0 A.
    because: 'Fingers counterclockwise, thumb toward you: currents toward you count as plus. The fourth wire is outside and does not count.'
  - do: The sum is μ_{0}I_{enc} = (4π × 10^{−7})(−1.0) ≈ −1.3 × 10^{−6} T·m.
    because: Ampere's law holds for any closed path, whatever its shape.
  a: |-
    I_{enc} = −1.0 A
    the sum is about −1.3 × 10^{−6} T·m
  check: 'By directions: 6.0 A come toward you and 7.0 A go away, so 1.0 A more goes away, against your thumb. Go around clockwise instead, and the sum is +1.3 × 10^{−6} T·m. The field is the same, only your steps are reversed.'
- id: physics-2/magnetic-fields-and-forces/amperes-law-and-solenoids/ladder/rung-2-the-long-wire-again
  title: 'Rung 2: the long wire again'
  q: Use Ampere's law to find the field 3.0 cm from a long straight wire that carries 7.5 A.
  steps:
  - do: Take a circle of radius r around the wire. The sum along it is B · 2πr.
    because: Every point of the circle is equally far from the wire, so B is the same all along, and it runs along the circle.
  - do: B · 2πr = μ_{0}I gives B = [[μ_{0}I|2πr]].
    because: The whole current passes through the circle.
  - do: B = 2 × 10^{−7} × [[7.5|0.030]] = 5.0 × 10^{−5} T.
    because: '[[μ_{0}|2π]] is about 2 × 10^{−7} T·m/A.'
  a: "5.0 × 10^{−5} T, or 50 μT"
  check: The lesson before found the same formula by adding up pieces. By its numbers 20 A at 2 cm give 200 μT, so 7.5 A at 3.0 cm give 200 × [[7.5|20]] × [[2|3]] = 50 μT.
- id: physics-2/magnetic-fields-and-forces/amperes-law-and-solenoids/ladder/rung-3-turns-for-a-wanted-field
  title: 'Rung 3: turns for a wanted field'
  q: A long coil has to give 12 mT inside. It will be 30 cm long, and its wire can carry at most 4.0 A. How many turns does it need at least?
  steps:
  - do: n = [[B|μ_{0}I]] = [[0.012|(4π × 10^{−7})(4.0)]] ≈ 2,387.3 turns on each meter.
    because: Solve B = μ_{0}nI for n. The largest current needs the fewest turns.
  - do: N = nL = 2,387.3 × 0.30 ≈ 716.2, so 717 turns.
    because: "716 turns would fall a little short, so round up."
  a: at least 717 turns
  check: 'Forward: 717 ÷ 0.30 = 2,390 turns on a meter, and 4π × 10^{−7} × 2,390 × 4.0 ≈ 0.01201 T.'
- id: physics-2/magnetic-fields-and-forces/amperes-law-and-solenoids/ladder/rung-4-a-fixed-length-of-wire
  title: 'Rung 4: a fixed length of wire'
  q: You have 50 m of wire and wind all of it evenly on a tube of radius 2.5 cm, over a length of 20 cm. It carries 3.0 A. What does the formula for a long coil give for the field near the middle? What does it give on a tube twice as wide, over the same 20 cm?
  steps:
  - do: N = [[50|2π(0.025)]] ≈ 318 turns.
    because: One turn uses up 2πR of wire.
  - do: B = (4π × 10^{−7}) × [[318|0.20]] × 3.0 ≈ 6.0 × 10^{−3} T.
    because: n is the number of turns over the length of the coil, not of the wire.
  - do: On the wider tube there are half as many turns, so B ≈ 3.0 × 10^{−3} T.
    because: Each turn uses twice the wire. The width matters here only because it changes the number of turns.
  a: |-
    about 6.0 mT
    about 3.0 mT on the wider tube
  check: 'Put N into the formula first: B = 2 × 10^{−7} × [[50 × 3.0|0.025 × 0.20]] = 6.0 × 10^{−3} T, and half of that with twice the radius. These are the values for a long coil. At the center of coils as short as these the true field is lower, by about 3% on the first tube and about 11% on the wider one.'
- id: physics-2/magnetic-fields-and-forces/amperes-law-and-solenoids/ladder/rung-5-at-the-end-of-the-coil
  title: 'Rung 5: at the end of the coil'
  q: Well inside a long solenoid the field is 8.0 mT. How strong is it on the axis right at the end of the coil, where the turns stop?
  steps:
  - do: In your mind, set a second coil like the first against that end, with its current running the same way. The field at the joint is then 8.0 mT.
    because: The two make one longer coil, and the joint now lies well inside it.
  - do: 'Each coil gives half of it: 4.0 mT.'
    because: Seen from the joint, the two coils are alike, and both of their fields point the same way along the axis.
  a: "4.0 mT, half of the field inside"
  check: 'Add up the loops from the end inward: B = ∫_{0}^{∞} [[μ_{0}nIR²|2(R² + x²)^{3/2}]] dx = [[μ_{0}nI|2]], half of μ_{0}nI.'
```

## Flash cards

```quarry-flash
- id: physics-2/magnetic-fields-and-forces/amperes-law-and-solenoids/flash/a-current-passes-outside-your-closed
  q: A current passes outside your closed path. What does it add to the sum of B · ds around the path?
  a: Nothing. It does change the field along the path, but its parts with and against your steps cancel.
- id: physics-2/magnetic-fields-and-forces/amperes-law-and-solenoids/flash/a-long-coil-is-pulled-out
  q: A long coil is pulled out to twice its length, with the same turns and the same current. How does the field inside change?
  a: It is halved, because n = [[N|L]] is halved.
- id: physics-2/magnetic-fields-and-forces/amperes-law-and-solenoids/flash/a-long-coil-has-3-000
  q: A long coil has 3,000 turns on each meter and carries 2.0 A. How strong is the field inside?
  a: About 7.5 mT, because 4π × 10^{−7} × 3,000 × 2.0 ≈ 7.5 × 10^{−3}.
```
