---
id: eb80cc3b-e90a-5b88-9c83-0ad9d44707e0
slug: practice
title: 'Digital interface and bench lab: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/digital-interface-and-bench-lab
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Digital interface and bench lab: practice

## Worked examples

```quarry-examples
- id: electrical-engineering/digital-interface-and-bench-lab/example/a-flip-flop-that-halves-a
  title: A flip-flop that halves a clock
  q: An inverter joins the output Q of a D flip-flop back to its own input D. The clock runs at 8 MHz, and Q starts at 0. What does Q do? The line at Q has 15 pF and works at 3.3 V. How much switching power does it take? A new Q appears 5 ns after the edge, the inverter takes 2 ns, and the setup time is 3 ns. The hold time is shorter than the 7 ns that a new D takes. How fast could the clock run?
  steps:
  - do: 'At every rising edge D is the opposite of Q. So Q changes at each of them: 1, 0, 1, 0 and so on.'
    because: The inverter has made D from the old Q well before the edge, and at the edge the flip-flop copies D.
  - do: One full cycle of Q takes two clock periods, so Q runs at [[8 MHz|2]] = 4 MHz.
    because: Q goes up at one rising edge and down at the next.
  - do: P = (15 × 10⁻¹²)(3.3²)(4 × 10⁶) ≈ 0.65 mW.
    because: CV²f counts the full cycles of the line, not those of the clock.
  - do: The shortest period is 5 + 2 + 3 = 10 ns, so the clock could run at up to 100 MHz.
    because: The new D has to be ready one setup time before the next edge.
  a: |-
    Q changes at every rising edge, which makes 4 MHz, half of the clock
    About 0.65 mW
    Up to 100 MHz
  check: 'In 1 μs the clock has 8 rising edges, so Q changes 8 times, and that is 4 full cycles. The average current is CVf ≈ 0.198 mA, and 0.198 mA · 3.3 V ≈ 0.65 mW. At 100 MHz a period is 10 ns: the new D is there after 5 + 2 = 7 ns, and 3 ns are left for the setup time.'
  visual:
    kind: fntable
    params:
      in: edge
      out: Q after
      x:
      - 1
      - 2
      - 3
      - 4
      - 5
      - 6
      "y":
      - 1
      - 0
      - 1
      - 0
      - 1
      - 0
    caption: Six rising edges of the clock make three full cycles of Q.
- id: electrical-engineering/digital-interface-and-bench-lab/example/a-pump-that-disturbs-its-own
  title: A pump that disturbs its own sensor
  q: A pressure sensor gives 0.4 V at 0 bar and 0.25 V more for each bar. (1 bar is about the pressure of the air around you.) A 12-bit ADC with V_{ref} = 2.048 V reads it 40 times a second, and one sample is the code 2,345. Which pressure is that? The pump shakes the pressure at 130 Hz with an amplitude of 0.2 bar. Where does that shaking show up in the samples? What is its amplitude in steps, without a filter and behind an RC low-pass filter with a cutoff of 2 Hz?
  steps:
  - do: Q = [[2.048 V|4,096]] = 0.5 mV, and 2,345 · 0.5 mV = 1.1725 V.
    because: Code times step gives the voltage at the ADC.
  - do: The pressure is [[1.1725 − 0.4|0.25]] = 3.09 bar.
    because: Take away the voltage at 0 bar, then divide by the volts for each bar.
  - do: '[[130|40]] = 3.25, so m = 3 and |130 − 3 · 40| = 10 Hz.'
    because: "130 Hz is far above the Nyquist frequency of 20 Hz, so it folds."
  - do: "0.2 bar is 0.2 · 0.25 = 0.05 V, and [[0.05 V|0.5 mV]] = 100 steps."
    because: Without a filter, the alias is as strong as the shaking itself.
  - do: The filter passes [[1|√{1 + 65²}]] ≈ 0.0154 of it, which leaves about 1.5 steps.
    because: '[[130|2]] = 65, and an RC filter passes [[1|√{1 + (f/f_{c})²}]] of an amplitude.'
  a: "3.09 bar\nA false tone at 10 Hz\n100 steps without the filter, and about 1.5 steps with it"
  check: 'Forward again: 0.4 + 3.09 · 0.25 = 1.1725 V, which is 2,345 steps. The ADC reaches its top at about [[2.048 − 0.4|0.25]] ≈ 6.6 bar, so 3.09 bar is well inside its range. From one sample to the next the shaking makes 3.25 cycles, which looks like 0.25 of a cycle, and 0.25 · 40 = 10 Hz. Of its 100 steps, 100 · 0.0154 ≈ 1.5 get through the filter.'
- id: electrical-engineering/digital-interface-and-bench-lab/example/a-steady-voltage-from-an-on
  title: A steady voltage from an on-off pin
  q: A 5 V pin switches at 2 kHz with a duty cycle of 40%. From the pin, 10 kΩ leads to a capacitor of 1 μF, whose other end is at 0 V. At what voltage does the capacitor settle? How large is its ripple, the small swing that is left? What happens to the voltage when a load of 10 kΩ is joined across the capacitor?
  steps:
  - do: The average is 0.4 · 5 = 2 V.
    because: The filter keeps the average of the pin, D · V_{DD}.
  - do: One period is [[1|2,000 Hz]] = 0.5 ms, so the pin is on for 0.4 · 0.5 = 0.2 ms.
    because: The duty cycle is the share of the period.
  - do: While the pin is on, the resistor has about 5 − 2 = 3 V across it and carries 0.3 mA.
    because: The capacitor stays close to 2 V all the time.
  - do: The ripple is [[0.3 mA · 0.2 ms|1 μF]] = 60 mV.
    because: A nearly steady current i raises a capacitor by [[i · t|C]] in the time t.
  - do: With the load, the average drops to 2 · [[10|10 + 10]] = 1 V.
    because: Seen from the load, the filter is a source of 2 V behind its own 10 kΩ, and the two resistors share the voltage.
  a: "2 V, with a ripple of about 60 mV from bottom to top\n1 V with the load. A buffer between filter and load prevents that."
  check: While the pin is off, the resistor has 2 V across it and takes 0.2 mA away for 0.3 ms. That is 60 nC out, and 0.3 mA · 0.2 ms is 60 nC in. The two match, so each cycle ends where it began, with a swing of 60 mV on the way. With the load, the average current through the filter's resistor is (2 − 1) ÷ 10 = 0.1 mA, and the load takes 1 ÷ 10 = 0.1 mA.
- id: electrical-engineering/digital-interface-and-bench-lab/example/how-fast-is-the-edge-when
  title: How fast is the edge when nobody looks?
  q: A very fast chip on a 3.3 V supply drives a line through 3.3 kΩ. You clip a 10x probe of 12 pF to the circuit's 0 V and touch the far end of the line. On the screen, the edge takes 3.9 divisions from 10% to 90% at 50 ns per division. The scope itself is much faster than that. How much capacitance does the line have, and what is its rise time without the probe?
  steps:
  - do: The rise time on the screen is 3.9 · 50 = 195 ns.
    because: Divisions times the time per division.
  - do: The whole capacitance is [[195 ns|2.2 · 3.3 kΩ]] ≈ 26.9 pF.
    because: The rise time is 2.2RC, so solve for C.
  - do: The line has 26.9 − 12 = 14.9 pF.
    because: The line and the probe both go from the same node to 0 V. They are in parallel, and parallel capacitances add.
  - do: Without the probe, the rise time is 2.2 · 3.3 kΩ · 14.9 pF ≈ 108 ns.
    because: Only the line's own capacitance is left.
  a: About 14.9 pF, and about 108 ns without the probe
  check: The probe's own share is 2.2 · 3.3 kΩ · 12 pF ≈ 87 ns, and 195 − 87 = 108 ns.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - On the screen
        - "195 ns"
      - - Probe's share
        - "87 ns"
      - - Line alone
        - "108 ns"
    caption: Nearly half of the time on the screen belongs to the probe.
```

## Traps

```quarry-traps
- Joining a 5 V output to an input that allows 3.3 V, because the bits happen to come through.
- Leaving an unused CMOS input with nothing connected to it.
- Putting the clock's frequency into CV²f for a line that changes only once in each clock period. Such a line makes half as many full cycles.
- Taking the top code of an ADC for the reference voltage itself, or for a sure reading.
- Trying to filter out an alias after the ADC, when only a circuit in front of it can help.
- Reading a voltage while the red lead is in the meter's current jack.
- Putting the ground clip of an oscilloscope on a node that is not 0 V.
```

## Quick checks

```quarry-quick
- id: electrical-engineering/digital-interface-and-bench-lab/quick/a-sender-has-v-oh-4
  q: A sender has V_{OH} = 4.3 V and V_{OL} = 0.3 V. The receiver has V_{IH} = 3.6 V and V_{IL} = 1.4 V. Which bit is in more danger from interference?
  a: The 1. Its margin is 4.3 − 3.6 = 0.7 V, and the margin of the 0 is 1.4 − 0.3 = 1.1 V.
- id: electrical-engineering/digital-interface-and-bench-lab/quick/a-single-cmos-gate-with-three
  q: A single CMOS gate with three inputs gives 0 only when all three are 1. Which gate is it, and how are its transistors joined?
  a: 'A NAND gate: three NMOS in series below the output and three PMOS in parallel above it.'
- id: electrical-engineering/digital-interface-and-bench-lab/quick/a-new-q-appears-3-ns
  q: A new Q appears 3 ns after the clock's edge, the slowest gates take 12 ns, and the setup time is 5 ns. One clock drives every flip-flop at once, and the hold time is kept. What is the fastest clock?
  a: "50 MHz, because the period must be at least 3 + 12 + 5 = 20 ns."
- id: electrical-engineering/digital-interface-and-bench-lab/quick/what-saves-more-switching-power-half
  q: 'A chip does the same work in every clock cycle. What saves more switching power: half the clock, or half the supply voltage?'
  a: Half the supply voltage. It leaves a quarter of the power, and half the clock leaves a half, because P = CV²f.
- id: electrical-engineering/digital-interface-and-bench-lab/quick/an-8-bit-adc-with-v
  q: An 8-bit ADC with V_{ref} = 5.12 V gives the code 130. Which voltage does that stand for, and how far off can rounding make it?
  a: "2.6 V, off by 10 mV at most, because one step is [[5.12 V|256]] = 20 mV."
- id: electrical-engineering/digital-interface-and-bench-lab/quick/you-take-250-samples-a-second
  q: You take 250 samples a second of a signal with a 240 Hz tone in it. Where does the tone show up?
  a: At 10 Hz, because |240 − 250| = 10.
- id: electrical-engineering/digital-interface-and-bench-lab/quick/a-10-m-meter-shows-4
  q: A 10 MΩ meter shows 4.5 V at a node with R_{Th} = 2 MΩ. What is the voltage without the meter?
  a: "5.4 V, because 4.5 · [[2 + 10|10]] = 5.4."
- id: electrical-engineering/digital-interface-and-bench-lab/quick/two-points-are-at-3-v
  q: Two points of a circuit are at 3 V and at 7 V. You want to see the voltage between them on a bench oscilloscope. Where do the two tips and the two ground clips go?
  a: Tip 1 goes on the 7 V point and tip 2 on the 3 V point, and both clips go on 0 V. Channel 1 minus channel 2 shows 4 V.
```
