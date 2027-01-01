---
id: "79e64f2c-543f-5e43-bfcd-c4feb120af6a"
slug: schematics-scopes-and-lab-safety
title: Schematics, scopes, and lab safety
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/digital-interface-and-bench-lab/schematics-scopes-and-lab-safety
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Schematics, scopes, and lab safety

## In plain words

A schematic shows the wires you drew. It often leaves out one that runs through the wall. On most bench oscilloscopes, the ground clip of the probe is joined to the metal case, and the case is joined to the earth pin of the power plug, the round grounding pin of a US plug. Other instruments and desktop computers are often joined to earth in the same way. So two points on your bench may already be connected, through the building, before you add a wire. Put the scope's clip on a point that is not 0 V, and you may short that point out. The cure costs a minute. Draw each instrument into the schematic, with its earth wire, and the hidden connection is there to see.

## Picture

```quarry-visual
kind: stage_tiles
params:
  stages:
  - - Probe clip
    - scope case
  - - Scope case
    - earth pin
  - - Earth pin
    - earth wiring
  - - Earth wiring
    - supply 0 V
caption: The wire that is missing from the schematic, one link in each tile. It joins the clip to the 0 V of any circuit whose 0 V is itself joined to earth.
```

![A calculation drawn in stages](./assets/diagrams/schematics-scopes-and-lab-safety-picture-1.svg)

## Why it works

Current needs a closed path, and a clip on the wrong node closes one through earth. That path has a small fraction of an ohm, so at 5 V a supply without a limit could push many amperes through a thin lead. The earth pin protects you. If the wiring inside an instrument fails and touches the metal case, the earth wire gives the current a path away from you, so that the breaker can open. Without the pin, the case stays live and waits for a hand. A low voltage protects you from most shocks. It does not protect you from burns: a short circuit at a few volts can make a wire red hot.

## The rule

Clip the ground lead to the circuit's 0 V only, and first make sure that no other point of the circuit is joined to earth. To see the voltage between two points that are both above 0 V, use two probes with both clips on 0 V, and let the scope show channel 1 minus channel 2. Keep rings of ground wire few and small, and leave every earth pin in place. The limits of this course: Low-voltage circuit study and current-limited DC bench experiments (24 V or less) only. Never probe, modify, or service live mains AC wiring or energized high-voltage equipment.

## How to do it

1. Draw the instruments in. A probe is 10 MΩ and about 12 pF across the node's Thevenin equivalent, its clip is a wire to earth, and every earth pin in the room ends at one shared earth symbol.
2. Follow each path through earth. If a clip would join two different nodes, change the plan. A clip on 0 V is right when 0 V is the only node joined to earth. If another node is, find what joins it to earth, and choose a supply or an instrument without that link. Never touch an earth pin for it. Then follow every path again before you clip.
3. Before power: supply off, 24 V DC or less, current limit set, dry hands, no rings or metal watch bands, and no loose wire on the bench.
4. Connect the clip first and the tip second. Take them off in the reverse order.
5. Switch the supply off before you move a wire. Let large capacitors empty through a resistor that can take their voltage and energy, and check with a meter that they are empty.
6. If something smokes, smells or gets hot, switch off first. Never open an instrument that plugs into the wall.
7. If someone gets a shock, cut the power before you touch them, and call your local emergency number (911 in the US).

## Worked example

```quarry-example
id: electrical-engineering/digital-interface-and-bench-lab/schematics-scopes-and-lab-safety/example
title: The voltage across the middle resistor
q: A 5 V supply, limited to 50 mA, feeds R1 = 1 kΩ to node A, R2 = 1.5 kΩ from A to node B, and R3 = 2.5 kΩ from B to 0 V. The 0 V is joined to earth, and so is the scope. You want the voltage across R2. What do you see with one probe, its tip on A and its clip on B? What if the clip were on the 5 V rail? Which way is right?
steps:
- do: 'As designed: I = [[5 V|5 kΩ]] = 1 mA, so A is at 4.0 V, B is at 2.5 V, and R2 has 1.5 V across it.'
  because: "1 + 1.5 + 2.5 = 5 kΩ in series."
- do: 'With the clip on B: earth joins B to 0 V, so R3 has no voltage left. I = [[5 V|1 + 1.5 kΩ]] = 2 mA, and the scope shows 2 · 1.5 = 3.0 V.'
  because: The clip, the case and the earth wires are nearly a plain wire beside R3.
- do: 'With the clip on the 5 V rail: the supply is shorted through earth, and it goes to its limit of 50 mA.'
  because: Now the hidden wire runs from 5 V to 0 V. Without the limit, the full current of the supply would run through the thin clip lead.
- do: 'Right: both clips on 0 V, tip 1 on A and tip 2 on B. Channel 1 minus channel 2 is 4.0 − 2.5 = 1.5 V.'
  because: Both voltages are measured from 0 V, so their difference is the voltage from A to B.
a: |-
  Clip on B: 3.0 V, twice the true value
  Clip on 5 V: a short circuit
  Two probes, both clips on 0 V: 1.5 V, which is right
check: 'Around the loop, the voltages of the three resistors add up to 5 V. As designed: 1 + 1.5 + 2.5 = 5. With the clip on B: 2 + 3 + 0 = 5. The scope did not lie. It measured a different circuit. With the clip on the rail, 5 V across a small fraction of an ohm asks for many amperes, so the limit of 50 mA does act.'
```

## The trap

Cutting off the earth pin, or using an adapter that leaves it out, so that the scope's clip can go anywhere. The metal case then takes on whatever voltage the clip touches, and a fault inside the scope can make it deadly to touch. Keep the pin, put the clip on 0 V, and measure with two probes.

## Other ways to see it

```quarry-ways
- label: The hidden wire
  text: Say the supply's 0 V is joined to earth, and so is the scope. Then node B has two ways to reach 0 V. One leads through R3, as designed. The other leads through the clip, the scope's case and the earth wires in the wall, and it has almost no resistance. Nearly all of the current takes the second way.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          B[Node B] -->|as designed| R[R3, 2.5 kΩ]
          B -->|clip on B| S[Scope case]
          S --> E[Earth in the wall]
          R --> Z[0 V]
          E --> Z
    caption: Two paths from node B to 0 V. The one on the right is not in the schematic, and it wins.
- label: Where the clip goes, and what follows
  text: Here the supply's 0 V is joined to earth, as in the worked example. Go through its nodes one by one and ask what the clip would do there.
  visual:
    kind: value_rows
    params:
      headings:
      - Clip on
      - It joins
      - Result
      rows:
      - - "0 V"
        - "0 V to 0 V"
        - nothing
      - - node B
        - B to 0 V
        - wrong reading
      - - "+5 V rail"
        - "5 V to 0 V"
        - short circuit
      focus:
      - 1
    caption: Only the first row leaves the circuit as it was.
- label: A ring that hums
  text: Two grounded points joined by two different paths form a ring, which is called a **ground loop**. Changing magnetic fields from power wiring drive a current around the ring, and other parts may send their current through it too. The wire's small resistance turns that current into a small voltage, which adds to your signal. A hum at the frequency of the wall outlet is the usual sign. Keep the ring small, with short ground leads close to the signal wires and the instruments on one outlet strip. Never open it by removing an earth pin.
```

## Common mistakes

```quarry-counter
- wrong: The minus terminal of my bench supply is 0 V, so it is joined to earth.
  why: On many supplies neither output terminal is joined to earth. A third terminal is there for that.
  right: Read the manual, and treat the circuit as earthed until you know. The clip goes on 0 V, and only when no other node is joined to earth.
- wrong: It is only 5 V, so nothing can happen.
  why: Heat depends on current and resistance. A battery or a strong supply can push many amperes through a short circuit at 5 V.
  right: A shock from 5 V is unlikely, and a burn is possible. Set the current limit, and take off metal jewelry.
```

## Tips

- Before each clip goes on, say aloud which node it touches. If the answer is not 0 V, stop.
- If a reading changes when you connect a second instrument, look for a path through earth or for loading.
- To avoid a shared ground wire, run one wire from each part to a single point at the supply's 0 V.

## Reminders

```quarry-remind
- skill: Probe loading
  text: The probe's capacitance C_{p} and the node's R_{Th} form an RC low-pass filter. While R_{Th} is far below the probe's resistance, its cutoff is f_{c} ≈ [[1|2πR_{Th}C_{p}]].
- skill: Voltage is a difference
  text: The voltage from A to B is the voltage of A minus the voltage of B, both measured from the same point.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/digital-interface-and-bench-lab/schematics-scopes-and-lab-safety/ladder/rung-1-a-battery-and-two-clips
  title: 'Rung 1: a battery and two clips'
  q: A circuit runs from a battery and touches nothing else. You clip probe 1 to its 0 V and probe 2 to a node at 3 V. Is that safe for the circuit?
  steps:
  - do: Both clips are joined to the scope's case, so they are joined to each other.
    because: A scope has one ground for all of its probes, whatever the circuit is.
  - do: The 3 V node is now shorted to 0 V.
    because: The two clips are the two ends of one wire.
  a: No. The two clips short the node, with a battery as well.
  check: 'Draw the whole loop: the battery''s plus side, the 3 V node, clip 2, case, clip 1, 0 V, and back to the battery. From the node to 0 V there is nothing but wire.'
- id: electrical-engineering/digital-interface-and-bench-lab/schematics-scopes-and-lab-safety/ladder/rung-2-what-the-limit-saves
  title: 'Rung 2: what the limit saves'
  q: A clip slips onto a 5 V rail. The path through earth has 0.25 Ω. How much heat appears in it with a supply limited to 0.1 A, and with one limited to 10 A?
  steps:
  - do: The path would take [[5 V|0.25 Ω]] = 20 A, so both supplies go to their limits.
    because: Ohm's law, to see whether the limit is reached.
  - do: 'At 0.1 A: P = 0.1² · 0.25 = 0.0025 W.'
    because: P = I²R.
  - do: 'At 10 A: P = 10² · 0.25 = 25 W.'
    because: "100 times the current makes 10,000 times the heat."
  a: "2.5 mW with the limit at 0.1 A, and 25 W with the limit at 10 A"
  check: The path has 0.025 V across it at 0.1 A and 2.5 V at 10 A. And 0.025 · 0.1 = 0.0025 W, and 2.5 · 10 = 25 W, enough to make a thin lead burning hot.
- id: electrical-engineering/digital-interface-and-bench-lab/schematics-scopes-and-lab-safety/ladder/rung-3-find-the-hidden-path
  title: 'Rung 3: find the hidden path'
  q: A small board gets its power over USB from a desktop computer, and it is connected to nothing else. The computer's case is joined to earth, and so is the ground of its USB port. May you put the scope's clip on the board's 3.3 V pin?
  steps:
  - do: 'Draw the earth wires: the board''s 0 V, the USB cable, the computer''s case, earth.'
    because: The board has no plug of its own, but the cable joins its 0 V to earth.
  - do: 'Add the scope: the 3.3 V pin, the clip, the scope''s case, earth.'
    because: Both paths end at the same earth.
  - do: The clip would join 3.3 V to 0 V, so it must go on the board's 0 V.
    because: The two paths together close a ring with no part in it.
  a: No. The USB cable has already joined the board's 0 V to earth, so the clip would short the 3.3 V supply.
  check: Put the clip on the board's 0 V, and both paths join 0 V to 0 V. Nothing is shorted.
- id: electrical-engineering/digital-interface-and-bench-lab/schematics-scopes-and-lab-safety/ladder/rung-4-where-the-difference-fails
  title: 'Rung 4: where the difference fails'
  q: You want the voltage across a small resistor whose ends are at 4.00 V and 3.96 V. Each channel of the scope may be off by 2% of its reading. Is channel 1 minus channel 2 good enough?
  steps:
  - do: The true difference is 4.00 − 3.96 = 0.04 V.
    because: This is what you want to see.
  - do: Channel 1 may be off by 0.02 · 4.00 = 0.08 V, and channel 2 by 0.02 · 3.96 ≈ 0.08 V.
    because: The error goes with the full reading, not with the difference.
  - do: In the worst case the errors add up to 0.16 V, four times what you are looking for.
    because: One channel may read high while the other reads low.
  a: No. The error can be four times the difference. Measure across the resistor itself, with a meter that is joined to no earth and whose error on its millivolt range is small beside 40 mV. Many battery-powered multimeters are good enough.
  check: "0.02 · (4.00 + 3.96) ≈ 0.16 V, against the 0.04 V you are looking for. For the 1.5 V of the worked example the same scope could be off by 0.02 · (4.0 + 2.5) = 0.13 V, about 9%. The method suits differences that are not small beside the voltages themselves."
```

## Flash cards

```quarry-flash
- id: electrical-engineering/digital-interface-and-bench-lab/schematics-scopes-and-lab-safety/flash/which-node-may-the-ground-clip
  q: Which node may the ground clip of a bench scope touch?
  a: Only the circuit's 0 V, because the clip is joined to earth.
- id: electrical-engineering/digital-interface-and-bench-lab/schematics-scopes-and-lab-safety/flash/how-do-you-see-the-voltage
  q: How do you see the voltage between two points that are both above 0 V?
  a: Two probes, both clips on 0 V, and channel 1 minus channel 2.
- id: electrical-engineering/digital-interface-and-bench-lab/schematics-scopes-and-lab-safety/flash/what-is-the-earth-pin-of
  q: What is the earth pin of an instrument for?
  a: If a fault makes the case live, it gives the current a path to earth, so that the breaker can open.
- id: electrical-engineering/digital-interface-and-bench-lab/schematics-scopes-and-lab-safety/flash/the-voltage-limit-of-this-course
  q: The voltage limit of this course's bench work?
  a: "24 V DC or less, from a source with a current limit."
```
