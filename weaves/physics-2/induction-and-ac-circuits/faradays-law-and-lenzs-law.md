---
id: "504f840a-a578-5c30-ac44-9775c25a5d8e"
slug: faradays-law-and-lenzs-law
title: Faraday's law and Lenz's law
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/induction-and-ac-circuits/faradays-law-and-lenzs-law
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Faraday's law and Lenz's law

## In plain words

Join a coil of wire to a meter and push a magnet into it. The needle jumps. Hold the magnet still inside, however strong it is, and the needle rests at zero. Pull the magnet out, and the needle jumps the other way. The coil does not answer to flux. It answers to flux that changes, and the faster the change, the larger the voltage. That is **Faraday's law**. A voltage made this way is called an **induced emf**. Its direction follows one rule: the loop works against the change. If the flux through it grows, its current makes a field that pushes back. If the flux shrinks, its current makes a field that props it up. That is **Lenz's law**.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Flux linkage and emf
    data:
      values:
      - t: 0
        "y": 0
      - t: 30
        "y": 3
      - t: 50
        "y": 3
      - t: 60
        "y": 0
      - t: 70
        "y": 0
    layer:
    - mark: line
      encoding:
        x:
          field: t
          type: quantitative
          title: Time (ms)
        "y":
          field: "y"
          type: quantitative
          title: NΦ (10 mWb) and emf (V)
          scale:
            domain:
            - -1.5
            - 4
    - mark:
        type: line
        strokeDash:
        - 6
        - 4
      data:
        values:
        - t: 0
          "y": -1
        - t: 30
          "y": -1
        - t: 30
          "y": 0
        - t: 50
          "y": 0
        - t: 50
          "y": 3
        - t: 60
          "y": 3
        - t: 60
          "y": 0
        - t: 70
          "y": 0
      encoding:
        x:
          field: t
          type: quantitative
        "y":
          field: "y"
          type: quantitative
    - mark: text
      data:
        values:
        - t: 15
          "y": 1.5
          label: NΦ
        - t: 55
          "y": 3
          label: emf
      encoding:
        x:
          field: t
          type: quantitative
        "y":
          field: "y"
          type: quantitative
        text:
          field: label
caption: The coil of the worked example below. The solid line is the flux linkage in units of 10 mWb, and the dashed line is the emf in volts. While the flux climbs slowly the emf is −1.0 V, while it stays level the emf is 0, and while it falls fast the emf is +3.0 V.
```

![Flux linkage and emf. NΦ (10 mWb) and emf (V) by Time (ms). Solid line: 0 at 0, 3 at 30, 3 at 50, 0 at 60 and 0 at 70. Dashed line: −1 at 0, −1 at 30, 0 at 30, 0 at 50, 3 at 50, 3 at 60, 0 at 60 and 0 at 70. Marked: NΦ and emf.](./assets/diagrams/faradays-law-and-lenzs-law-picture-1.svg)

## Why it works

That a changing flux drives a current was found by experiment, and this lesson takes it as given. The next lesson shows where it comes from when a wire moves.

The direction you can reason out. Suppose the loop helped the change. The flux would grow faster and drive more current, and that would make it grow even faster. One nudge would give energy without end. Energy is conserved, so the loop has to push back. The work you do against that push is the energy that warms the wire.

## The rule

Faraday's law: emf = −N[[dΦ|dt]], where Φ is the flux through each of the N turns. When the flux changes steadily, the size of the emf is N|[[ΔΦ|Δt]]|. The bars mean the size, without a sign. One weber per second is one volt. The minus sign is Lenz's law: the induced current flows so that its own magnetic field opposes the change of the flux. In a closed loop of resistance R the current is I = [[emf|R]], if that current's own flux is small enough to leave out. For the sign, point your right thumb along the normal you chose. A positive emf drives current the way your fingers curl.

## How to do it

1. Write the flux Φ = BA cos θ and see which of B, A and θ changes.
2. Find the size of the emf from the rate of change of the flux, times N. Then I = [[emf|R]].
3. For the direction, ask two things. Which way does the outside field go through the loop? Does its flux grow or shrink, in size?
4. If the flux grows, the loop's own field goes through the loop against the outside field. If it shrinks, the loop's own field goes the same way as the outside field.
5. Point your right thumb along the loop's own field. Your fingers show the current.

## Table

```quarry-table
head:
- Outside field, seen by you
- Its flux, in size
- Loop's own field
- Current, seen by you
rows:
- - toward you
  - grows
  - away from you
  - clockwise
- - toward you
  - shrinks
  - toward you
  - counterclockwise
- - away from you
  - grows
  - toward you
  - counterclockwise
- - away from you
  - shrinks
  - away from you
  - clockwise
```

## Worked example

```quarry-example
id: physics-2/induction-and-ac-circuits/faradays-law-and-lenzs-law/example
title: Slowly up, quickly down
q: A coil of 200 turns, each with an area of 3.0 cm², sits face on in the field of an electromagnet. The field climbs steadily from 0 to 0.50 T in 30 ms, holds for 20 ms, and falls steadily to 0 in 10 ms. The coil and the meter joined to it have 15 Ω. Find the size of the emf and of the current in each stage. Does the current run the same way on the way down as on the way up?
steps:
- do: At full field, NΦ = 200 × 0.50 × 3.0 × 10^{−4} = 0.030 Wb.
  because: Face on, cos θ = 1, and all 200 turns hold the same flux.
- do: 'On the way up: [[0.030|0.030]] = 1.0 V, and I = [[1.0|15]] ≈ 0.067 A.'
  because: The change is steady, so the emf is the flux linkage gained, divided by the time.
- do: 'While the field holds: 0 V and 0 A.'
  because: The flux is at its largest, but it does not change.
- do: 'On the way down: [[0.030|0.010]] = 3.0 V, and I = [[3.0|15]] = 0.20 A, the other way around.'
  because: The same change in a third of the time. The flux now shrinks, so the current has to prop it up.
a: |-
  Up: 1.0 V, 0.067 A
  Hold: 0
  Down: 3.0 V, 0.20 A
  No: on the way down it runs the opposite way.
check: 'Charge that passes: 0.0667 × 0.030 = 2.0 × 10^{−3} C on the way up and 0.20 × 0.010 = 2.0 × 10^{−3} C on the way down. The same charge goes there and back, as it should when the flux ends where it began.'
```

## The trap

Taking Lenz's law to mean that the loop opposes the field. It opposes the change. When an outside field that points into the page grows weaker, the loop's own field also points into the page, to make up for the loss.

## Other ways to see it

```quarry-ways
- label: By the slope of a graph
  text: Draw the flux linkage NΦ against time. The emf is the slope of the line, with its sign turned around. A level stretch gives nothing, however high it lies. While the line drops steeply, the emf is large and positive.
- label: As a small magnet
  text: A loop with a current is a small magnet. Its north pole is on the side from which you see the current run counterclockwise. When a north pole comes near, the loop turns a north pole toward it. When a north pole leaves, the loop turns a south pole toward it. So settle the pole first, then read the current from it.
- label: As a loop that hates change
  text: Think of someone who has got used to the room as it is. Turn the heat up, and they open a window. Turn it down, and they put on a sweater. They have nothing against warm or cold, only against the change. The loop does the same with flux. But its resistance wears the current down, so it can slow the change and not stop it.
```

## Going further

```quarry-parts
- title: The electric field without a wire
  plain: 'What pushes the charges around a coil that stands still? Not the magnetic field: it pushes only on charges that move. A changing magnetic field makes an electric field, and this one runs in closed loops around the change. Around a round solenoid they are circles. It is there with or without a wire. The wire only lets you see it, as a current. A field made by charges at rest can do no work on a charge that comes back to where it began. This one can. The work for each coulomb on one trip around is the emf.'
  facts:
  - Added up along a closed path that stays in place, ∮ E · ds = −[[dΦ|dt]], with Φ the flux through the path.
  - In and around a long solenoid of radius R, whose field changes at the rate [[dB|dt]], the size is E = [[r|2]] · |[[dB|dt]]| at a distance r from the axis inside, and E = [[R²|2r]] · |[[dB|dt]]| outside.
  example:
    id: physics-2/induction-and-ac-circuits/faradays-law-and-lenzs-law/parts/the-electric-field-without-a-wire/example
    title: Inside and outside a solenoid
    q: The field in a long solenoid of radius 4.0 cm grows by 3.0 T each second. How strong is the electric field 2.0 cm from the axis, and how strong is it 8.0 cm from the axis?
    steps:
    - do: Inside, a circle of radius r encloses the flux Bπr², so E · 2πr = πr² · [[dB|dt]], and E = [[0.020|2]] × 3.0 = 0.030 V/m.
      because: By symmetry E is the same all along the circle, so the sum is E times the length 2πr.
    - do: 'Outside, the circle encloses all of the solenoid''s flux and no more: E = [[0.040²|2 × 0.080]] × 3.0 = 0.030 V/m.'
      because: The magnetic field fills only the area πR², however large the circle is.
    a: "0.030 V/m at both places"
    check: At the edge, r = 4.0 cm, both formulas give [[0.040|2]] × 3.0 = 0.060 V/m, the largest value. It falls off in both directions, so two equal values, one inside and one outside, make sense.
```

## Common mistakes

```quarry-counter
- wrong: A coil in a very strong field must carry a current.
  why: The emf comes from the rate of change. A steady flux has the rate 0, at any strength.
  right: Make the field stronger or weaker, turn the coil from face on toward edge on, or pull it out of the field. While the flux changes there is an emf.
- wrong: If the coil is cut open, nothing happens in it when the flux changes.
  why: The emf does not need a closed path. Only the current does.
  right: A voltmeter across the cut reads the emf. With no closed circuit there is no current, no heat and no push back.
```

## Tips

- A magnet that comes near is pushed away, and a magnet that leaves is held back. If your directions say otherwise, look for a slip.
- The emf needs a time. If a problem gives you two fluxes and no time, it is probably asking for the charge.

## Reminders

```quarry-remind
- skill: Current, Ohm's law, and power
  text: An emf is the energy a source gives to each coulomb, in volts. Here the source is the whole loop, with no plus end and no minus end.
- skill: Wires, loops, and Hall effect
  text: A wire of length w that carries the current I at a right angle to a field B feels the force IwB.
```

## Practice ladder

```quarry-ladder
- id: physics-2/induction-and-ac-circuits/faradays-law-and-lenzs-law/ladder/rung-1-a-magnet-through-a-ring
  title: 'Rung 1: a magnet through a ring'
  q: A bar magnet falls through a copper ring that lies flat, north pole first. You look down from above. Which way does the current run while the magnet comes near, and which way while it moves off below? Does the ring slow the magnet or speed it up?
  steps:
  - do: 'Coming near: the magnet''s field points down through the ring, and it grows. So the ring''s own field points up, and the current is counterclockwise.'
    because: Field leaves a magnet at its north pole. With your right thumb toward your face, the fingers curl counterclockwise.
  - do: 'Moving off: above the magnet its field also points down, into the south pole, and it shrinks. So the ring''s own field points down, and the current is clockwise.'
    because: A field that shrinks is propped up.
  - do: The ring slows the magnet both times.
    because: Coming near, the ring's upper face is a north pole and pushes the magnet's north pole back. Moving off, its lower face is a north pole and pulls at the magnet's south pole.
  a: |-
    Counterclockwise, then clockwise
    The ring slows the magnet both times
  check: 'The flux through the ring is 0 before and 0 after, so the charge that ran one way has to come back: the two currents run opposite ways. And the ring gets warm. That energy can only come from the magnet, which arrives at the bottom a little slower than in free fall.'
- id: physics-2/induction-and-ac-circuits/faradays-law-and-lenzs-law/ladder/rung-2-a-field-that-swings
  title: 'Rung 2: a field that swings'
  q: A small coil of 400 turns, each 6.0 cm², is held face on to the field that leaks out of a motor. The field is B = B_{0} sin ωt with B_{0} = 2.0 × 10^{−4} T, and it swings 60 times a second. Find the largest emf in the coil.
  steps:
  - do: NΦ = NAB_{0} sin ωt, with NAB_{0} = 400 × 6.0 × 10^{−4} × 2.0 × 10^{−4} = 4.8 × 10^{−5} Wb.
    because: Only the field changes. The turns and the area stay as they are.
  - do: The slope of sin ωt is ω cos ωt, so the emf is −NAB_{0}ω cos ωt.
    because: Faraday's law asks for the rate of change.
  - do: ω = 2π × 60 ≈ 377 rad/s, and the largest value is 4.8 × 10^{−5} × 377 ≈ 0.018 V.
    because: The cosine never exceeds 1.
  a: About 18 mV
  check: In a quarter cycle, [[1|240]] s, the flux linkage climbs from 0 to 4.8 × 10^{−5} Wb. The average emf there has the size 4.8 × 10^{−5} × 240 ≈ 0.012 V, below the peak of 0.018 V, as an average has to be.
- id: physics-2/induction-and-ac-circuits/faradays-law-and-lenzs-law/ladder/rung-3-pull-a-loop-out-of-a-field
  title: 'Rung 3: pull a loop out of a field'
  q: A square wire loop, w = 0.10 m on a side, has a resistance of 0.020 Ω. It lies face on in a field of 0.60 T that ends at a straight edge. One side of the loop is already outside the field, parallel to that edge. You pull the loop out at a right angle to the edge, at a steady 0.50 m/s. Find the emf, the current, and the force and the power your pull needs.
  steps:
  - do: The area in the field shrinks by wv = 0.10 × 0.50 = 0.050 m² each second, so the emf is 0.60 × 0.050 = 0.030 V.
    because: B stays the same, so the flux changes only through the area.
  - do: I = [[0.030|0.020]] = 1.5 A.
    because: Ohm's law for the closed loop.
  - do: The current in the one side that lies fully in the field feels the force F = IwB = 1.5 × 0.10 × 0.60 = 0.090 N, back into the field.
    because: By Lenz's law the force has to hinder the pull that changes the flux. The forces on the other two sides in the field cancel.
  - do: P = Fv = 0.090 × 0.50 = 0.045 W.
    because: At a steady speed your pull is as large as the force that holds the loop back.
  a: "0.030 V and 1.5 A\n0.090 N and 0.045 W"
  check: The heat in the wire is I²R = 1.5² × 0.020 = 0.045 W, the same as the mechanical power Fv of the pull.
- id: physics-2/induction-and-ac-circuits/faradays-law-and-lenzs-law/ladder/rung-4-a-field-from-a-charge
  title: 'Rung 4: a field from a charge'
  q: 'To measure a magnet''s field, you hold a small coil face on to it: 50 turns of 4.0 cm² each. The coil is joined to a meter that adds up the charge that passes. The circuit has 8.0 Ω. You turn the coil over, and the meter shows 1.2 mC. How strong is the field?'
  steps:
  - do: In size, the average current is I = [[N|R]] · |[[ΔΦ|Δt]]|, so the charge is Q = IΔt = [[N|R]] · |ΔΦ|.
    because: The time cancels. A quick turn gives a large current for a short time, a slow turn a small one for longer.
  - do: ΔΦ = 2BA in size.
    because: Turning the coil over takes the flux from BA to −BA.
  - do: B = [[QR|2NA]] = [[1.2 × 10^{−3} × 8.0|2 × 50 × 4.0 × 10^{−4}]] = [[0.0096|0.040]] = 0.24 T.
    because: Solve Q = [[2NBA|R]] for B.
  a: "0.24 T"
  check: 'Forward: ΔΦ = 2 × 0.24 × 4.0 × 10^{−4} = 1.92 × 10^{−4} Wb, and [[50 × 1.92 × 10^{−4}|8.0]] = 1.2 × 10^{−3} C.'
- id: physics-2/induction-and-ac-circuits/faradays-law-and-lenzs-law/ladder/rung-5-a-current-switched-off-next-door
  title: 'Rung 5: a current switched off next door'
  q: A closed one-turn frame of 0.012 Ω lies in one plane with a long straight cable. The cable's 30 A sends 2.4 × 10^{−6} Wb through it. The cable's current falls steadily to 0 in 4.0 ms. How large is the current in the frame meanwhile? Does it run in the frame's near side the same way as in the cable, or the opposite way?
  steps:
  - do: emf = [[2.4 × 10^{−6}|4.0 × 10^{−3}]] = 6.0 × 10^{−4} V, and I = [[6.0 × 10^{−4}|0.012]] = 0.050 A.
    because: The flux falls to 0 along with the current that makes it.
  - do: The frame's own field must go through the frame the same way as the cable's field did.
    because: The flux shrinks, so the frame props it up.
  - do: So the near side carries its current the same way as the cable.
    because: The cable and the near side lie on the same side of the frame's area. There, currents that run the same way make fields that point the same way.
  a: "0.050 A\nIn the near side it runs the same way as in the cable"
  check: 'By charge: 0.050 × 0.0040 = 2.0 × 10^{−4} C passes, and [[2.4 × 10^{−6}|0.012]] is 2.0 × 10^{−4} C too. The direction: currents that run the same way attract, so the frame is drawn toward the cable, into the stronger field. That too would hold up its flux.'
```

## Flash cards

```quarry-flash
- id: physics-2/induction-and-ac-circuits/faradays-law-and-lenzs-law/flash/what-does-a-steady-flux-of
  q: What does a steady flux of 5 Wb through a coil at rest induce?
  a: Nothing. Only a change of the flux gives an emf.
- id: physics-2/induction-and-ac-circuits/faradays-law-and-lenzs-law/flash/a-field-into-the-page-grows
  q: A field into the page grows weaker inside a loop. Which way does the loop's current run, seen by you?
  a: Clockwise. Its own field goes into the page, to prop up the flux.
- id: physics-2/induction-and-ac-circuits/faradays-law-and-lenzs-law/flash/you-turn-a-coil-over-twice
  q: You turn a coil over twice as fast. What happens to the emf, and what happens to the charge that passes?
  a: 'The emf doubles. The charge stays the same: its size [[N|R]] · |ΔΦ| has no time in it.'
```
