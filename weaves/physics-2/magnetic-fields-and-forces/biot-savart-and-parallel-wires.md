---
id: "046e6e99-5f94-5571-96c3-2b7986d1a7ce"
slug: biot-savart-and-parallel-wires
title: Straight wires and the force between them
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/magnetic-fields-and-forces/biot-savart-and-parallel-wires
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Straight wires and the force between them

## In plain words

A long straight wire with a current has its magnetic field wrapped around it in circles, like rings on a finger. The field is strong close to the wire and weaker farther out: at twice the distance it is half as strong. Now put a second wire with a current beside the first. It lies in the first wire's field, and a field pushes on a wire that carries a current. The first wire lies in the second one's field and is pushed too. So the two wires act on each other without touching. If their currents run the same way, the wires pull together. If the currents run opposite ways, the wires push apart. Electric charges do the reverse: there, like repels like.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 3
    - 0
    - 3
    - 2
    - B
  - - 0
    - 3
    - -2
    - 3
    - B
  - - -3
    - 0
    - -3
    - -2
    - B
  - - 0
    - -3
    - 2
    - -3
    - B
  guides:
  - - 0
    - 0
    - 3
    - 0
  - - 0
    - 0
    - 0
    - 3
  - - 0
    - 0
    - -3
    - 0
  - - 0
    - 0
    - 0
    - -3
  angle: []
caption: A wire seen from its end at (0, 0), with the current coming toward you. The field runs counterclockwise around it. At each point B stands at right angles to the dashed line from the wire.
```

![B from (3, 0) to (3, 2). B from (0, 3) to (−2, 3). B from (−3, 0) to (−3, −2). B from (0, −3) to (2, −3). Dashed guides: (0, 0) to (3, 0); (0, 0) to (0, 3); (0, 0) to (−3, 0); (0, 0) to (0, −3).](./assets/diagrams/biot-savart-and-parallel-wires-picture-1.svg)

## Why it works

Put the point at the distance r from the wire, and let s run along the wire. A piece ds is √{s² + r²} away, and sin θ = [[r|√{s² + r²}]]. All pieces give a field in the same direction, so the Biot-Savart sum is B = [[μ_{0}I|4π]] ∫_{−∞}^{∞} [[r ds|(s² + r²)^{3/2}]]. An antiderivative is [[s|r√{s² + r²}]], which goes from −[[1|r]] to [[1|r]]. So the integral is [[2|r]], and B = [[μ_{0}I|2πr]]. For the force, wire 2 lies at right angles to the field B_{1} = [[μ_{0}I_{1}|2πd]] of wire 1. A length L of it feels F = I_{2}LB_{1}.

## The rule

At the distance r from a long straight wire, B = [[μ_{0}I|2πr]], in circles around the wire. **Right-hand grip rule**: thumb along the current, fingers along the field. Long means that the wire runs on, both ways, much farther than r. Two long parallel wires a distance d apart push on each other with [[F|L]] = [[μ_{0}I_{1}I_{2}|2πd]], the force on each meter of either wire. Currents in the same direction attract, and currents in opposite directions repel. For numbers, use [[μ_{0}|2π]] ≈ 2 × 10^{−7} T·m/A.

## How to do it

1. Draw the wires as seen from their ends, and mark which currents come toward you.
2. For each wire, measure the distance r to your point and work out B = 2 × 10^{−7} × [[I|r]].
3. Find each direction with the grip rule. The field stands at right angles to the line from the wire to the point.
4. Add the fields as arrows: along one line with plus and minus, at right angles with the Pythagorean theorem.
5. For the force on a wire, use only the fields of the other wires. The same direction attracts and opposite directions repel.

## Worked example

```quarry-example
id: physics-2/magnetic-fields-and-forces/biot-savart-and-parallel-wires/example
title: Between two unequal currents
q: Two long wires are 12 cm apart, and both currents come toward you. The left wire carries 6.0 A and the right one 9.0 A. Find the field on the line between them, 4.0 cm from the left wire. Then find the force on each meter of wire.
steps:
- do: 'Left wire: B = 2 × 10^{−7} × [[6.0|0.040]] = 3.0 × 10^{−5} T, up.'
  because: Its field runs counterclockwise, and that is up on its right side.
- do: 'Right wire: B = 2 × 10^{−7} × [[9.0|0.080]] = 2.25 × 10^{−5} T, down.'
  because: The point is 12 − 4.0 = 8.0 cm away, on the left side of this wire, where counterclockwise is down.
- do: 'Together: 30 − 22.5 = 7.5 μT, up.'
  because: The two fields lie along one line and point opposite ways.
- do: '[[F|L]] = 2 × 10^{−7} × [[(6.0)(9.0)|0.12]] = 9.0 × 10^{−5} N/m, pulling together.'
  because: For the force, the distance is the one between the wires. The currents run the same way.
a: "7.5 μT, up\n9.0 × 10^{−5} N on each meter, an attraction"
check: 'The two fields cancel where 6.0 ÷ r equals 9.0 ÷ (12 − r), which is at r = 4.8 cm from the left wire. At 4.0 cm you are closer to the left wire than that, so its upward field should win, and it does. By numbers, [[6.0|0.040]] − [[9.0|0.080]] = 150 − 112.5 = 37.5, and 2 × 10^{−7} × 37.5 = 7.5 × 10^{−6} T. The force in two steps: the left wire makes 2 × 10^{−7} × [[6.0|0.12]] = 1.0 × 10^{−5} T at the right one, and 9.0 × 1.0 × 10^{−5} = 9.0 × 10^{−5} N on each meter.'
```

## The trap

Carrying the rule for charges over to currents. Like charges repel, but like currents attract. If you are not sure, take the two steps: the field of the first wire at the second, and then the force on the second wire in that field.

## Other ways to see it

```quarry-ways
- label: With the right hand
  text: 'Imagine that you grip the wire with your right hand, with the thumb along the current. Your fingers then wrap around the wire the way the field does. For a loop you used the hand the other way: fingers with the current, thumb along the field. Both give the same field, because close to any piece of a loop the field wraps around that piece.'
  visual:
    kind: value_rows
    params:
      headings:
      - Current
      - Right of it
      - Left of it
      rows:
      - - toward you
        - up
        - down
      - - away from you
        - down
        - up
      focus: []
    caption: The field beside a wire that you see from its end. Up on the right and down on the left is counterclockwise.
- label: Why half, and not a quarter
  text: One short piece of wire gives a quarter of the field at twice the distance in the same direction. A long wire has more to offer. Double the size of the whole picture, wire and distance together. Every piece is twice as far away, but it is also twice as long. Twice a quarter is a half.
  visual:
    kind: fntable
    params:
      in: distance
      out: field
      x:
      - "1 cm"
      - "2 cm"
      - "5 cm"
      - "10 cm"
      "y":
      - "400 μT"
      - "200 μT"
      - "80 μT"
      - "40 μT"
    caption: The field of a long straight wire with 20 A. Distance times field is the same in every column.
- label: Two wires, one step at a time
  text: 'Two wires stand side by side, and both currents run up the page. To the right of wire 1 its field points into the page. That is where wire 2 stands. Now use the hand for a force: fingers up along the current of wire 2, curl into the page, and the thumb points left, toward wire 1. Do the same for wire 1, and its force points right, toward wire 2.'
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 0
        - 4
        - I₁
      - - 5
        - 0
        - 5
        - 4
        - I₂
      - - 0
        - 1
        - 1.5
        - 1
        - F
      - - 5
        - 1
        - 3.5
        - 1
        - F
      guides: []
      angle: []
    caption: Two currents that run the same way. Each wire is pulled toward the other, and the two forces are equally strong.
```

## Common mistakes

```quarry-counter
- wrong: The wire with the stronger current pulls harder on the weaker one than the other way around.
  why: Both currents stand in the same formula as a product, so the two forces are equally large.
  right: The two forces are equal and opposite, whatever the currents are.
- wrong: Halfway between two equal currents that run the same way, the field is twice that of one wire.
  why: At the middle one wire's field points up and the other's points down.
  right: There the two fields cancel. With opposite currents they point the same way at the middle, and then they add.
```

## Tips

- Remember one case: 20 A at 2 cm gives 200 μT. Scale it up with the current and down with the distance.
- This force once defined the ampere. From 1948 to 2019, 1 A was the current that makes two such wires, 1 m apart in empty space, push on each other with 2 × 10^{−7} N on each meter. Today the ampere rests on a fixed value for the elementary charge, the size of the charge of a proton or an electron.

## Reminders

```quarry-remind
- skill: 'The Biot-Savart law: arcs and loops'
  text: A short piece ds with the current I gives the field [[μ_{0}|4π]] · [[I ds sin θ|r²]] at the distance r.
- skill: Wires in a magnetic field and the Hall effect
  text: A wire of length L at right angles to a field B feels ILB. With 2 A, 3 m and 0.5 T that is 3 N.
```

## Practice ladder

```quarry-ladder
- id: physics-2/magnetic-fields-and-forces/biot-savart-and-parallel-wires/ladder/rung-1-a-compass-beside-a-wire
  title: 'Rung 1: a compass beside a wire'
  q: A long straight wire carries 12 A. A compass is held 5.0 cm from it. How strong is the wire's field there? Is that enough to disturb the compass?
  steps:
  - do: B = 2 × 10^{−7} × [[12|0.050]] = 4.8 × 10^{−5} T = 48 μT.
    because: The distance goes in as 0.050 m.
  - do: The Earth's field is 25 to 65 μT, so the wire's field is about as strong.
    because: A compass needle lines up with the level part of both fields together. How far it turns depends on the directions of the two.
  a: "48 μT\nYes, it can turn the needle far from north."
  check: 'The table for 20 A shows 80 μT at 5 cm. For 12 A take [[12|20]] of it: 48 μT. Say that the level part of the Earth''s field is 20 μT, and that the wire''s field is level and at right angles to it. Then the needle turns by the angle whose tangent is [[48|20]], about 67°.'
- id: physics-2/magnetic-fields-and-forces/biot-savart-and-parallel-wires/ladder/rung-2-two-fields-at-right-angles
  title: 'Rung 2: two fields at right angles'
  q: You look at two long wires from their ends. Wire A is 2.0 cm to the left of a point P and carries 5.0 A toward you. Wire B is 1.0 cm below P and carries 6.0 A toward you. Find the size and the direction of the field at P.
  steps:
  - do: 'Wire A: 2 × 10^{−7} × [[5.0|0.020]] = 50 μT, up.'
    because: P lies to the right of A, and counterclockwise is up there.
  - do: 'Wire B: 2 × 10^{−7} × [[6.0|0.010]] = 120 μT, to the left.'
    because: P lies above B, and counterclockwise is to the left there.
  - do: 'Together: √{50² + 120²} = √{16,900} = 130 μT.'
    because: The two arrows are at right angles.
  - do: The angle above the direction left has the tangent [[50|120]], so it is about 23°.
    because: The upward part is the side opposite that angle, and the part to the left is the side next to it.
  a: "130 μT, to the left and 23° upward"
  check: The parts of 130 μT at 22.6° are 130 cos 22.6° ≈ 120 and 130 sin 22.6° ≈ 50.
- id: physics-2/magnetic-fields-and-forces/biot-savart-and-parallel-wires/ladder/rung-3-a-wire-behind-a-wall
  title: 'Rung 3: a wire behind a wall'
  q: One long straight wire runs behind a wall. A field meter on the wall, right in front of the wire, shows 9.0 μT from it. Pulled 3.0 cm straight back, the meter shows 6.0 μT. How deep does the wire lie, and what current does it carry?
  steps:
  - do: Call the depth r, in centimeters. Then 9.0 · r = 6.0 · (r + 3.0).
    because: For one wire, field times distance is always [[μ_{0}I|2π]], the same number at both places.
  - do: "3.0 · r = 18, so r = 6.0 cm."
    because: Take 6.0 · r from both sides.
  - do: I = [[Br|2 × 10^{−7}]] = [[(9.0 × 10^{−6})(0.060)|2 × 10^{−7}]] = 2.7 A.
    because: Solve the formula for the current, with the distance in meters.
  a: "6.0 cm deep\n2.7 A"
  check: 'From the second place: [[(6.0 × 10^{−6})(0.090)|2 × 10^{−7}]] = 2.7 A as well.'
- id: physics-2/magnetic-fields-and-forces/biot-savart-and-parallel-wires/ladder/rung-4-a-short-circuit
  title: 'Rung 4: a short circuit'
  q: Two straight copper bars in a switch room run side by side, 3.0 cm apart. One carries the current out and the other carries it back. In a short circuit 8,000 A flows for a moment. What force acts on each meter of a bar, and which way?
  steps:
  - do: '[[F|L]] = 2 × 10^{−7} × [[(8,000)(8,000)|0.030]] ≈ 430 N/m.'
    because: The same current flows in both bars.
  - do: The bars are pushed apart.
    because: Out and back are opposite directions.
  a: about 430 N on each meter, pushing the bars apart
  check: 'In two steps: one bar makes 2 × 10^{−7} × [[8,000|0.030]] ≈ 0.05333 T at the other, and 8,000 × 1 × 0.05333 ≈ 427 N. That is the weight of about 44 kg, so such bars need strong supports. The hand agrees: let the left bar''s current run up the page. Its field points into the page at the right bar, where the current runs down. Fingers down, curl into the page, and the thumb points right, away from the left bar.'
- id: physics-2/magnetic-fields-and-forces/biot-savart-and-parallel-wires/ladder/rung-5-three-wires-in-a-row
  title: 'Rung 5: three wires in a row'
  q: Three long wires lie side by side, 5.0 cm from one to the next. Each carries 20 A. The left and the middle current run the same way, and the right one runs the other way. Find the force on each meter of every wire.
  steps:
  - do: 'At 5.0 cm: 2 × 10^{−7} × [[(20)(20)|0.050]] = 1.6 × 10^{−3} N/m. At 10 cm it is half: 0.8 × 10^{−3} N/m.'
    because: Every pair is made of 20 A and 20 A, and the force falls as one over the distance.
  - do: 'Middle wire: (1.6 + 1.6) × 10^{−3} = 3.2 × 10^{−3} N/m to the left.'
    because: The left wire attracts it and the right wire pushes it away. Both act to the left.
  - do: 'Left wire: (1.6 − 0.8) × 10^{−3} = 0.8 × 10^{−3} N/m to the right.'
    because: The middle wire attracts it, and the right wire, 10 cm away, pushes it to the left.
  - do: 'Right wire: (1.6 + 0.8) × 10^{−3} = 2.4 × 10^{−3} N/m to the right.'
    because: Both of the others push it away.
  a: |-
    left: 0.8 × 10^{−3} N/m to the right
    middle: 3.2 × 10^{−3} N/m to the left
    right: 2.4 × 10^{−3} N/m to the right
  check: 'By fields: let the left and the middle current run up the page. At the middle wire both of the others make 80 μT into the page, 160 μT in all, and 20 × 160 × 10^{−6} = 3.2 × 10^{−3} N/m, to the left by the hand. At the left wire the middle one makes 80 μT out of the page and the right one 40 μT into it. That leaves 40 μT out of the page, and 20 × 40 × 10^{−6} = 0.8 × 10^{−3} N/m, to the right. By Newton''s third law the three forces add to zero, so the right wire has (3.2 − 0.8) × 10^{−3} = 2.4 × 10^{−3} N/m, to the right.'
```

## Flash cards

```quarry-flash
- id: physics-2/magnetic-fields-and-forces/biot-savart-and-parallel-wires/flash/a-wire-carries-a-current-straight
  q: A wire carries a current straight away from you. Which way does its field run around it?
  a: Clockwise, by the right-hand grip rule.
- id: physics-2/magnetic-fields-and-forces/biot-savart-and-parallel-wires/flash/both-currents-in-a-pair-of
  q: Both currents in a pair of parallel wires are doubled, and so is the distance between them. How does the force change?
  a: It doubles, because [[2 × 2|2]] = 2 in [[μ_{0}I_{1}I_{2}|2πd]].
- id: physics-2/magnetic-fields-and-forces/biot-savart-and-parallel-wires/flash/do-the-two-wires-of-a
  q: Do the two wires of a lamp cord attract or repel each other?
  a: They repel, because the current runs out in one and back in the other.
```
