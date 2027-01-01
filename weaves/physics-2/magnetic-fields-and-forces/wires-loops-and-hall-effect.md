---
id: "5785005c-b06e-540e-beb7-098b0f1a518b"
slug: wires-loops-and-hall-effect
title: Wires in a magnetic field and the Hall effect
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/magnetic-fields-and-forces/wires-loops-and-hall-effect
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Wires in a magnetic field and the Hall effect

## In plain words

In a loudspeaker a magnet's field pushes a coil of wire back and forth as its current changes direction, and the coil shakes a cone. A magnetic field pushes a wire that carries a current across it, because the charges that move inside are pushed sideways. They cannot leave the wire, so they pass the push on to the metal. Now take a flat strip. The field drives the moving charges toward one edge. Charge gathers there, the other edge is left with the opposite charge, and a small voltage appears across the strip. This is the **Hall effect**. The voltage's size tells you how strong the field is. When you know the directions of current and field, the positive edge tells you the sign of the moving charges.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 0
    - 6
    - 0
    - L
  - - 0
    - 0
    - 4
    - 3
    - B
  guides:
  - - 4
    - 3
    - 4
    - 0
  angle:
  - - 0
    - 1
    - θ
caption: The arrow L runs along the wire in the direction of the current. Only the part of B across the wire, as long as the dashed line, pushes on it. Here the push is straight out of the page, toward you.
```

![L from (0, 0) to (6, 0). B from (0, 0) to (4, 3). Dashed guides: (4, 3) to (4, 0). Angle θ between L and B.](./assets/diagrams/wires-loops-and-hall-effect-picture-1.svg)

## Why it works

Take a straight wire of length L and cross-section A at right angles to the field, with n moving charges of size q in each cubic meter. It holds nAL of them, and each feels the push qv_{d}B, where v_{d} is the drift speed. The whole push is nAL · qv_{d}B. Since nqAv_{d} is the current I, that is ILB. At an angle θ only the part of the field across the wire, B sin θ, pushes. In the strip, charge gathers at the edge until its own electric field stops the sideways drift: qE = qv_{d}B. Across the width w this field makes the voltage Ew = v_{d}Bw.

## The rule

A straight wire of length L with the current I, at the angle θ to a uniform field, feels F = ILB sin θ. As arrows, F = I L × B, with L along the current. A bent wire in a uniform field feels the same force as a straight one from its start to its end. So a closed loop feels none in all.
Let the field pass straight through the flat side of a strip of width w. One kind of charge, of size q, carries the current. The edge toward which the charges are pushed takes their sign. The **Hall voltage** from edge to edge has the size V_{H} = v_{d}Bw. Put in v_{d} = [[I|nqA]] with A = wt, where t is the thickness of the strip along the field, and it becomes V_{H} = [[IB|nqt]].

## How to do it

1. Draw the arrow L along the wire, in the direction of the current. If the wire is bent and the field is uniform, draw it from the start to the end.
2. Find the angle between L and B, and work out F = ILB sin θ.
3. Right hand: fingers along the current, curl toward B, and the thumb shows the force. Do not reverse it for electrons, because the direction of the current already allows for their sign.
4. For a Hall strip, measure the thickness t along the field, and use V_{H} = [[IB|nqt]].
5. If the voltage is known and the field is not, solve for B.

## Worked example

```quarry-example
id: physics-2/magnetic-fields-and-forces/wires-loops-and-hall-effect/example
title: A cable over a magnet
q: A straight cable carries 6.0 A toward the east. Over a stretch of 40 cm it runs through a field of 0.15 T that points straight down. How large is the force on this stretch, and which way does it point?
steps:
- do: θ = 90°, so sin θ = 1.
  because: East and down are at right angles.
- do: F = ILB = (6.0)(0.40)(0.15) = 0.36 N.
  because: 'The length must be in meters: 40 cm is 0.40 m.'
- do: The force points north.
  because: Fingers of the right hand point east and curl down, and the thumb points north.
a: "0.36 N toward the north"
check: 'A whole meter would feel 6.0 × 0.15 = 0.90 N, and 0.40 of that is 0.36 N. The units: 1 A · 1 m · 1 T is 1 N, because 1 T = 1 N/(A·m). North is at right angles to the cable and to the field, and a screw that is turned from east toward down moves north.'
```

## The trap

Putting the width of the strip where its thickness belongs. A wider strip gives the voltage more room to build up, but it also spreads the current out and slows the drift by the same factor. So the width cancels. What stays at the bottom of [[IB|nqt]] is t, the size of the strip along the field.

## Other ways to see it

```quarry-ways
- label: A huge crowd, slowly
  text: One meter of copper wire with a cross-section of 1 mm² holds about 13,000 C of moving electrons. At 10 A they drift at less than a millimeter per second. In a field of 0.10 T straight across the wire the slow crowd is pushed with 1.0 N. The speed is tiny, but the charge is huge.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Charge in 1 m
        - "13,440 C"
      - - Drift speed
        - "0.744 mm/s"
      - - Push, 0.10 T
        - "1.0 N"
    caption: "13,440 C × 0.000744 m/s × 0.10 T ≈ 1.0 N. The short way gives the same: 10 A × 1 m × 0.10 T = 1.0 N."
- label: The strip from the front
  text: Let the current run to the right and the field point into the page. Positive carriers would move to the right. Electrons move to the left, but their charge is negative. The two reversals cancel, so both kinds are pushed up. The top edge therefore takes the sign of whatever is moving.
  visual:
    kind: value_rows
    params:
      headings:
      - Carriers
      - Move
      - Top edge
      rows:
      - - positive
        - right
        - +
      - - electrons
        - left
        - −
      focus:
      - 2
    caption: The current runs to the right in both rows, and the field points into the page. A voltmeter across the strip tells the two apart. In copper the top edge is negative.
```

## Common mistakes

```quarry-counter
- wrong: Electrons carry the current in a metal, so the force on a wire must be reversed.
  why: Electrons are negative, and they also move against the direction given to the current. The two reversals cancel.
  right: Use the direction of the current with the right hand and leave the answer as it is.
- wrong: A wire that lies along the field is pushed hardest, because the field runs through its whole length.
  why: Along the field θ = 0° and sin 0° = 0. The charges move along the field and feel nothing.
  right: The push is largest when the wire crosses the field at right angles.
```

## Tips

- Field meters use thin strips of material with few moving charges. The fewer there are, the faster they must drift for the same current, and the larger the voltage.
- A quick measure: 1 A in 1 m of wire across 1 T feels 1 N, about the weight of an apple.

## Reminders

```quarry-remind
- skill: Magnetic fields and the magnetic force
  text: A charge of size q that crosses a field at right angles at speed v feels the push qvB.
- skill: Resistivity and drift velocity
  text: 'The current is I = nqAv_{d}: charge in each meter of wire times the drift speed.'
```

## Practice ladder

```quarry-ladder
- id: physics-2/magnetic-fields-and-forces/wires-loops-and-hall-effect/ladder/rung-1-a-wire-at-a-slant
  title: 'Rung 1: a wire at a slant'
  q: A straight wire of 1.2 m carries 3.0 A at an angle of 30° to a uniform field of 0.50 T. How large is the force? How large would it be if the wire lay along the field?
  steps:
  - do: F = (3.0)(1.2)(0.50) sin 30° = 1.8 × 0.50 = 0.90 N.
    because: Only the part of the field across the wire pushes on it.
  - do: 'Along the field: F = 1.8 × sin 0° = 0.'
    because: Then no part of the field runs across the wire.
  a: "0.90 N at 30°\nzero along the field"
  check: The part of the field across the wire is 0.50 × sin 30° = 0.25 T, and 3.0 × 1.2 × 0.25 = 0.90 N. Along the field that part is 0.50 × sin 0° = 0, and so is the push.
- id: physics-2/magnetic-fields-and-forces/wires-loops-and-hall-effect/ladder/rung-2-a-field-measured-on-a-scale
  title: 'Rung 2: a field measured on a scale'
  q: A magnet with a gap stands on a digital scale, and the field in the gap is level. A stiff wire, held by a stand, runs level through the gap at right angles to the field. When 2.5 A flows, the scale shows 1.2 g more than before. The field fills 6.0 cm of the wire. How strong is it?
  steps:
  - do: The extra force on the scale is 0.0012 × 9.8 = 0.01176 N.
    because: The scale turns a force into grams by dividing by g.
  - do: The magnet pushes the wire straight up with 0.01176 N.
    because: By Newton's third law, the wire presses the magnet down exactly as hard as the magnet pushes the wire up. Wire and field are both level, so the push has no sideways part.
  - do: B = [[F|IL]] = [[0.01176|(2.5)(0.060)]] ≈ 0.078 T.
    because: Solve F = ILB for the field, with sin 90° = 1.
  a: about 0.078 T
  check: 'Forward: 2.5 × 0.060 × 0.0784 ≈ 0.01176 N, and 0.01176 ÷ 9.8 = 0.0012 kg = 1.2 g.'
- id: physics-2/magnetic-fields-and-forces/wires-loops-and-hall-effect/ladder/rung-3-a-wire-with-a-corner
  title: 'Rung 3: a wire with a corner'
  q: A wire lies on a table in a uniform field of 0.50 T that points straight up. It runs 30 cm toward the east and then 40 cm toward the north, and it carries 2.0 A along that way. Find the size of the total force on it.
  steps:
  - do: The straight line from start to end is √{0.30² + 0.40²} = 0.50 m long.
    because: In a uniform field the pieces of L add up to the arrow from the start to the end.
  - do: F = ILB = (2.0)(0.50)(0.50) = 0.50 N.
    because: The arrow lies on the table, at right angles to the field.
  a: "0.50 N"
  check: 'Piece by piece: the first feels 2.0 × 0.30 × 0.50 = 0.30 N toward the south, the second 2.0 × 0.40 × 0.50 = 0.40 N toward the east. Together that is √{0.30² + 0.40²} = 0.50 N.'
- id: physics-2/magnetic-fields-and-forces/wires-loops-and-hall-effect/ladder/rung-4-the-hall-voltage-of-copper
  title: 'Rung 4: the Hall voltage of copper'
  q: A copper strip is 1.5 cm wide and 0.10 mm thick. It carries 20 A, and a field of 1.2 T passes straight through its flat side. Copper has 8.4 × 10^{28} moving electrons in each cubic meter. How large is the Hall voltage?
  steps:
  - do: The thickness along the field is t = 1.0 × 10^{−4} m.
    because: The field goes in through the flat side, so it runs along the thin direction.
  - do: V_{H} = [[IB|nqt]] = [[(20)(1.2)|(8.4 × 10^{28})(1.60 × 10^{−19})(1.0 × 10^{−4})]] = [[24|1.344 × 10^{6}]] ≈ 1.8 × 10^{−5} V.
    because: Work out the bottom first.
  a: about 18 μV, which is 18 millionths of a volt
  check: 'By the drift speed: v_{d} = [[20|(8.4 × 10^{28})(1.60 × 10^{−19})(1.5 × 10^{−6})]] ≈ 9.92 × 10^{−4} m/s, and v_{d}Bw = 9.92 × 10^{−4} × 1.2 × 0.015 ≈ 1.8 × 10^{−5} V.'
- id: physics-2/magnetic-fields-and-forces/wires-loops-and-hall-effect/ladder/rung-5-a-hall-probe
  title: 'Rung 5: a Hall probe'
  q: A field meter holds a strip 0.50 mm thick that carries a steady 10 mA. In a known field of 0.25 T its Hall voltage is 4.0 mV. In another field it is 7.0 mV. How strong is that field? How many moving charges, each of size 1.60 × 10^{−19} C, does the strip have in a cubic meter?
  steps:
  - do: B = 0.25 × [[7.0|4.0]] ≈ 0.44 T.
    because: With I, n, q and t unchanged, the Hall voltage grows in step with the field.
  - do: n = [[IB|V_{H}qt]] = [[(0.010)(0.25)|(4.0 × 10^{−3})(1.60 × 10^{−19})(5.0 × 10^{−4})]] ≈ 7.8 × 10^{21} for each cubic meter.
    because: Solve V_{H} = [[IB|nqt]] for n and use the known field.
  a: |-
    about 0.44 T
    about 7.8 × 10^{21} moving charges in a cubic meter
  check: With this n, a field of 0.4375 T gives [[(0.010)(0.4375)|(7.8125 × 10^{21})(1.60 × 10^{−19})(5.0 × 10^{−4})]] = 7.0 × 10^{−3} V.
```

## Flash cards

```quarry-flash
- id: physics-2/magnetic-fields-and-forces/wires-loops-and-hall-effect/flash/1-5-m-of-straight-wire
  q: "1.5 m of straight wire carries 4.0 A at right angles to a field of 0.20 T. How large is the force?"
  a: "1.2 N, because 4.0 × 1.5 × 0.20 = 1.2."
- id: physics-2/magnetic-fields-and-forces/wires-loops-and-hall-effect/flash/what-does-the-sign-of-a
  q: In a Hall strip you know which way the current and the field point, and you find which of the two edges is the positive one. What does that tell you?
  a: Whether the moving charges are positive or negative.
- id: physics-2/magnetic-fields-and-forces/wires-loops-and-hall-effect/flash/a-hall-strip-is-replaced-by
  q: A Hall strip is replaced by one of the same material that is half as thick. The current and the field stay the same. What happens to the Hall voltage?
  a: It doubles, because t stands at the bottom of [[IB|nqt]].
```
