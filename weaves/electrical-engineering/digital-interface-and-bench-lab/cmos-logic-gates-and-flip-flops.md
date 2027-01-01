---
id: b3194e84-82e5-5522-b0da-9da584dabb61
slug: cmos-logic-gates-and-flip-flops
title: CMOS logic gates and flip-flops
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/digital-interface-and-bench-lab/cmos-logic-gates-and-flip-flops
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# CMOS logic gates and flip-flops

## In plain words

A logic gate is a handful of switches that join its output to the supply, for a 1, or to 0 V, for a 0. The switches are transistors, worked by voltages. An NMOS switch closes when its input is 1. A PMOS switch closes when its input is 0. A **CMOS gate** has PMOS switches between the supply and the output, and NMOS switches between the output and 0 V. For every set of inputs, one side is closed and the other is open. So the output has a firm level, and apart from a tiny leak no steady current runs from the supply to 0 V. Gates have no memory. A **D flip-flop**, built from gates, remembers one bit: at each rising edge of a clock it copies its input D and holds it.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Gate
  - NMOS half
  - PMOS half
  rows:
  - - Inverter
    - one
    - one
  - - NAND
    - in series
    - in parallel
  - - NOR
    - in parallel
    - in series
  focus:
  - 2
  - 3
caption: The two halves of each gate. Whatever is in series on one side is in parallel on the other.
```

![Values compared in marked rows](./assets/diagrams/cmos-logic-gates-and-flip-flops-picture-1.svg)

## Why it works

The lower path of a NAND gate is broken when A is 0 or B is 0. In exactly those cases the upper half must close, and two PMOS switches side by side do that. The same turn works for every CMOS gate of one stage: what is in series below goes in parallel above. PMOS has to be on top because an NMOS switch there would shut itself off. It conducts only while its gate is well above its output end, and that end is climbing toward the supply. A flip-flop looks at D only at the clock's edge, so that thousands of bits change together, however unevenly the gates between them work.

## The rule

For a CMOS gate of one stage, fed by the inputs as they are. Below the output: NMOS, in series for "and", in parallel for "or". Above it: PMOS, the other way round. Each input in the sentence takes one switch below and one above, so a gate that uses each of its n inputs once has 2n transistors. Its output is the opposite of what its lower half says. A flip-flop works at the clock's edge, here the rising one. At each rising edge, Q takes the value of D and keeps it until the next rising edge. D must be steady for the setup time t_{su} before the edge and for the hold time t_{h} after it.

## How to do it

1. Say in one sentence when the output must be 0. Name the inputs that are 1, and join them with "and" or "or".
2. Draw that sentence below the output with NMOS switches: series for "and", parallel for "or".
3. Draw the upper half with PMOS switches, turning each series into a parallel and each parallel into a series.
4. Check each set of inputs. One half must be closed and the other open.
5. If you want the opposite output, add an inverter.
6. For a flip-flop, mark the rising edges of the clock first. Read D at each of them, and ignore D in between.

## Worked example

```quarry-example
id: electrical-engineering/digital-interface-and-bench-lab/cmos-logic-gates-and-flip-flops/example
title: A gate for an alarm line
q: An alarm line must be 0 when sensors A and B are both 1, or when the test button C is 1. In every other case it must be 1. Design one CMOS gate for it. Then find the line for A = 1, B = 0, C = 0 and for A = 0, B = 0, C = 1.
steps:
- do: 'Lower half: A and B in series, and C in parallel with that pair.'
  because: 'The sentence for a 0 is: (A and B) or C. NMOS switches close on 1s.'
- do: 'Upper half: A and B in parallel, and C in series with that pair.'
  because: Turn series into parallel and parallel into series. PMOS switches close on 0s.
- do: 'A = 1, B = 0, C = 0: below, B and C are open, so there is no path. Above, B and C are closed, so the line joins the supply. The line is 1.'
  because: Neither half of the sentence is true.
- do: 'A = 0, B = 0, C = 1: below, C closes. Above, C opens the only way through. The line is 0.'
  because: The second half of the sentence is true.
a: |-
  NMOS: (A in series with B) in parallel with C
  PMOS: (A in parallel with B) in series with C
  6 transistors; the line is 1, then 0
check: Count all 8 sets of inputs. The line should be 1 when C is 0 and A and B are not both 1. Those are the 3 sets 000, 010 and 100. In each of them the upper half is closed and the lower half is open, and in the other 5 it is the reverse.
```

## The trap

Leaving an unused input with nothing connected to it. Its voltage drifts into the middle zone, where both halves of the gate conduct a little. The gate then draws current from the supply, and its output can flicker. Join every unused input to 0 V or to the supply, whichever leaves the gate doing the job you want.

## Other ways to see it

```quarry-ways
- label: Switches in words
  text: Two switches in a row carry current only if the first and the second are closed. Two switches side by side carry it if the first or the second is closed. So series means "and", and parallel means "or".
- label: Read the lower half aloud
  text: 'NMOS switches close on 1s, so the lower half can be read as a sentence. A and B in series: the output is 0 when A and B are 1. That is NAND, short for not-and. A and B in parallel: the output is 0 when A or B is 1. That is NOR, short for not-or.'
- label: A flip-flop is a camera
  text: The clock is the finger on the button. At the click, the camera takes whatever D shows, and the picture stays on the output Q until the next click. If the subject moves during the click, the picture is blurred. That is why D has to hold still for a short time before and after the clock's edge.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          D[Input D] -->|look| F[D flip-flop]
          C[Clock edge] -->|now| F
          F --> Q[Q holds the bit]
    caption: D is looked at only at the clock's rising edge. Q holds what was seen.
```

## Going further

```quarry-parts
- title: The inverter
  plain: One PMOS switch above the output, one NMOS switch below it, and a single input that works both. A 1 closes the lower switch and opens the upper one. A 0 does the reverse. The output is the opposite of the input.
  facts:
  - 'Output: NOT A'
  - 'Transistors: 2'
  visual:
    kind: value_rows
    params:
      headings:
      - Input A
      - Closed switch
      - Output
      rows:
      - - "0"
        - upper, PMOS
        - "1"
      - - "1"
        - lower, NMOS
        - "0"
      focus: []
    caption: One input, two switches, and never both closed at rest.
- title: The NAND gate
  plain: The two NMOS switches are in series and the two PMOS switches in parallel. The output falls to 0 only when both inputs are 1. Any 0 opens the path below and closes one above.
  facts:
  - 'Output: NOT (A and B)'
  - 'Transistors: 4'
  - NAND followed by an inverter makes AND, with 6 transistors
  - With both inputs joined together, a NAND gate is an inverter, and NAND gates alone can build every other gate
  visual:
    kind: value_rows
    params:
      headings:
      - A, B
      - Output joins
      - Output
      rows:
      - - "0, 0"
        - the supply
        - "1"
      - - "0, 1"
        - the supply
        - "1"
      - - "1, 0"
        - the supply
        - "1"
      - - "1, 1"
        - "0 V"
        - "0"
      focus:
      - 4
    caption: Only the last row closes the whole path to 0 V.
- title: The NOR gate
  plain: 'The NAND gate turned over: NMOS in parallel, PMOS in series. A single 1 is enough to join the output to 0 V, and it also breaks the path to the supply.'
  facts:
  - 'Output: NOT (A or B)'
  - 'Transistors: 4'
  - NOR followed by an inverter makes OR, with 6 transistors
  visual:
    kind: value_rows
    params:
      headings:
      - A, B
      - Output joins
      - Output
      rows:
      - - "0, 0"
        - the supply
        - "1"
      - - "0, 1"
        - "0 V"
        - "0"
      - - "1, 0"
        - "0 V"
        - "0"
      - - "1, 1"
        - "0 V"
        - "0"
      focus:
      - 1
    caption: Only the first row closes the whole path to the supply.
```

## Common mistakes

```quarry-counter
- wrong: A NAND gate has its NMOS switches in series, so its PMOS switches are in series too.
  why: With A = 1 and B = 0, both halves would then be open, and the output would be joined to nothing.
  right: The PMOS switches are in parallel, so that the single 0 at B closes a path to the supply.
- wrong: While the clock is high, a D flip-flop passes every change of D on to Q.
  why: That describes a latch, another kind of memory, which stays open for as long as the clock is high.
  right: Q changes only right after a rising edge. D has to hold still through the hold time. After that it may move until the next setup time begins.
```

## Tips

- NMOS sits near 0 V and closes on 1. PMOS sits near the supply and closes on 0. Each kind pulls toward its own end.
- Setup time is before the edge, hold time is after it.
- If a gate gets warm at rest, look for an input that is connected to nothing.

## Reminders

```quarry-remind
- skill: MOSFET switches
  text: An NMOS transistor with its source at 0 V conducts when its gate is high. A PMOS transistor with its source at the supply conducts when its gate is low.
- skill: Logic levels
  text: A wire stands for 0 in a low band of voltages and for 1 in a high band, and the noise margin keeps small interference from changing the bit.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/digital-interface-and-bench-lab/cmos-logic-gates-and-flip-flops/ladder/rung-1-one-inverter
  title: 'Rung 1: one inverter'
  q: An inverter runs from 3.3 V, and its input is at 0 V. Which switch is closed, and what is the output voltage?
  steps:
  - do: The input is a 0, so the PMOS switch is closed and the NMOS switch is open.
    because: PMOS closes on 0, and NMOS closes on 1.
  - do: The output is joined to the supply, so it is at 3.3 V.
    because: The PMOS switch sits between the output and the supply.
  a: The PMOS switch is closed, and the output is 3.3 V, a 1
  check: The PMOS switch has 0 V at its gate and 3.3 V at the supply end, so it conducts. The NMOS switch has 0 V at its gate and 0 V at its lower end, so it does not. And the opposite of 0 is 1.
- id: electrical-engineering/digital-interface-and-bench-lab/cmos-logic-gates-and-flip-flops/ladder/rung-2-one-gate-both-halves
  title: 'Rung 2: one gate, both halves'
  q: A NOR gate has A = 1 and B = 0. Follow both halves, and give the output.
  steps:
  - do: Below, NMOS A is closed and NMOS B is open. They are in parallel, so there is a path to 0 V.
    because: One closed switch is enough in parallel.
  - do: Above, PMOS A is open and PMOS B is closed. They are in series, so there is no path to the supply.
    because: One open switch breaks a series path.
  a: The output is 0
  check: One of the inputs is 1, so OR would give 1. NOR gives the opposite, 0.
- id: electrical-engineering/digital-interface-and-bench-lab/cmos-logic-gates-and-flip-flops/ladder/rung-3-an-or-gate
  title: 'Rung 3: an OR gate'
  q: How many transistors does an OR gate of two inputs take in CMOS, and why can a single stage not do it?
  steps:
  - do: An input that goes from 0 to 1 closes an NMOS switch below and opens a PMOS switch above.
    because: Each input works one switch of each kind.
  - do: Both changes can only pull the output of a single stage down, never up. OR must go up when one input goes up while the other is 0.
    because: The lower half joins the output to 0 V, and the upper half holds it at the supply.
  - do: 'So take a NOR gate and an inverter: 4 + 2 = 6 transistors.'
    because: NOR is the opposite of OR, and the inverter turns it back.
  a: "6 transistors, because a single stage, fed by the inputs as they are, always inverts"
  check: 'For the inputs 00, 01, 10 and 11 the NOR gate gives 1, 0, 0 and 0. The inverter turns that into 0, 1, 1 and 1, which is OR. The NOR gate has two switches below and two above, and the inverter has one and one: 6.'
- id: electrical-engineering/digital-interface-and-bench-lab/cmos-logic-gates-and-flip-flops/ladder/rung-4-follow-a-flip-flop
  title: 'Rung 4: follow a flip-flop'
  q: Q starts at 0. The picture shows D at the first five rising edges of the clock. Between edges 3 and 4, well away from both, D also jumps to 1 and back to 0 twice. Find Q after each edge, and count how often Q changes.
  visual:
    kind: fntable
    params:
      in: edge
      out: D
      x:
      - 1
      - 2
      - 3
      - 4
      - 5
      "y":
      - 1
      - 1
      - 0
      - 1
      - 0
    caption: D at the moment of each rising edge.
  steps:
  - do: Q after the edges is 1, 1, 0, 1, 0.
    because: At each edge Q copies the D below it in the picture.
  - do: The two jumps between edges 3 and 4 do nothing.
    because: There is no rising edge while they last.
  - do: Q changes at edges 1, 3, 4 and 5.
    because: It starts at 0, and at edge 2 it stays at 1.
  a: Q is 1, 1, 0, 1, 0, with 4 changes
  check: 'From the start, Q runs 0, 1, 1, 0, 1, 0. Compare neighbors: different, equal, different, different, different. That is 4 changes.'
- id: electrical-engineering/digital-interface-and-bench-lab/cmos-logic-gates-and-flip-flops/ladder/rung-5-the-fastest-clock
  title: 'Rung 5: how many gates fit'
  q: Bits pass from one flip-flop to the next through a chain of equal gates, and one 40 MHz clock drives both flip-flops at the same moment. A new Q appears between 1.3 ns and 5.5 ns after the edge. Each gate takes between 0.8 ns and 2.6 ns. The setup time is 2.3 ns and the hold time is 1.9 ns. How many gates may the chain have?
  steps:
  - do: One period is [[1|40 MHz]] = 25 ns.
    because: The period is 1 divided by the frequency, and the next edge has to read the new bit.
  - do: 'Setup, with n gates: 5.5 + 2.6n + 2.3 ≤ 25, so n ≤ [[17.2|2.6]] ≈ 6.6. At most 6 gates fit.'
    because: The latest Q and the slowest gates have to leave D steady for the setup time before the next edge.
  - do: 'Hold: 1.3 + 0.8n ≥ 1.9, so n ≥ [[0.6|0.8]] = 0.75. At least 1 gate is needed.'
    because: The old bit has to stay at D for 1.9 ns after the same edge, so even the quickest new bit may not come sooner.
  a: From 1 to 6 gates
  check: With 6 gates the bit needs 5.5 + 15.6 + 2.3 = 23.4 ns, inside the 25 ns. With 7 it would need 26 ns. With 1 gate the quickest new bit comes after 2.1 ns, later than the 1.9 ns. With none it would come after 1.3 ns, too soon.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/digital-interface-and-bench-lab/cmos-logic-gates-and-flip-flops/flash/which-input-closes-an-nmos-switch
  q: Which input closes an NMOS switch, and which closes a PMOS switch?
  a: NMOS closes on 1. PMOS closes on 0.
- id: electrical-engineering/digital-interface-and-bench-lab/cmos-logic-gates-and-flip-flops/flash/the-two-halves-of-a-nand
  q: The two halves of a NAND gate?
  a: NMOS in series below, PMOS in parallel above.
- id: electrical-engineering/digital-interface-and-bench-lab/cmos-logic-gates-and-flip-flops/flash/when-can-q-of-a-d
  q: A D flip-flop works on rising edges. When can its Q change?
  a: Only right after a rising edge of the clock.
- id: electrical-engineering/digital-interface-and-bench-lab/cmos-logic-gates-and-flip-flops/flash/setup-time-and-hold-time
  q: Setup time and hold time?
  a: How long D must be steady before the clock's edge, and how long after it.
```
