---
id: "4550ce22-c7ca-574f-81dc-e894c7cf1925"
slug: overview
title: Digital interface and bench lab
version: "1.0.0"
contentType: reference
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
  lessons:
  - logic-levels-and-noise-margins
  - cmos-logic-gates-and-flip-flops
  - switching-power-and-decoupling
  - pwm-and-adc-dac-sampling
  - quantization-noise-and-signal-to-noise-ratio
  - sampling-rate-and-aliasing
  - reading-schematics-and-breadboards
  - multimeter-connections-and-loading
  - oscilloscope-traces-and-probes
  - schematics-scopes-and-lab-safety
---

# Digital interface and bench lab

## The story

Voltages in the world vary smoothly, and a computer works with two levels only. This unit is about the border between them. It starts with the voltage bands that stand for 0 and 1, the gates and flip-flops that work on them, and the power they use. Then it goes from voltage to number and back, through converters, rounding noise, sample rates and pulses. The last lessons are about the bench: reading a schematic, building it on a breadboard, measuring it with a multimeter and an oscilloscope, and the rules that keep such work safe. All bench work stays at 24 V DC or less, with a current limit.

## In picture-book words

```quarry-eli5
text: |-
  Think of two ways to light a room. A dimmer slides through every brightness between dark and bright. A switch knows only on and off. The world is like the dimmer: warmth, sound and pressure take every value in between. A computer is like the switch. It is built from a huge number of tiny switches, and each one is on or off.

  So something has to translate. An **ADC** measures a smooth voltage and gives a number for it. A **DAC** turns a number back into a voltage. Even a plain on-off pin can play the dimmer, if it flicks on and off fast enough.

  To see whether all this works, you connect a meter or an **oscilloscope**. But a tool that touches a circuit becomes part of it. It can change the very thing you came to see, and clipped to the wrong point it can short the circuit out. The end of the unit is about measuring gently and safely.
visual:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        S[Sensor: smooth voltage] --> F[Filter]
        F --> A[ADC: voltage to number]
        A --> L[Logic: works with 0 and 1]
        L --> D[DAC or PWM: number to voltage]
        D --> O[Motor, lamp or speaker]
  caption: The way of a signal, from the smooth world into numbers and back out.
```

## The plan

```quarry-plan
know:
- NM_{H} = V_{OH} − V_{IH} and NM_{L} = V_{IL} − V_{OL}. The smaller margin is the one that counts.
- NMOS closes on 1 and pulls to 0 V. PMOS closes on 0 and pulls to the supply. Series on one side is parallel on the other.
- One step of a converter is Q = [[V_{ref}|2^{N}]], and rounding is off by [[Q|2]] at most, from 0 V to half a step above the top code.
- Sample faster than 2f_{max}, with a low-pass filter before the ADC for everything that could fold onto your signal.
- 'Voltage: across the two points. Current: in the path. Resistance: across, with the power off.'
- The ground clip of a bench scope goes on 0 V and nowhere else. Bench work stays at 24 V DC or less, with a current limit.
rebuild:
- Switching power CV²f. Rebuild it from the charge CV, drawn from a supply at V, f times a second.
- The average of a PWM wave. Rebuild it from the area under one period, divided by the period.
- The frequency of an alias. Rebuild it by taking away the nearest whole number of sample rates and dropping the sign.
- A reading that is too low. Rebuild it by putting the meter across the node's Thevenin equivalent.
- "6 dB for each bit. Rebuild it from one step that halves: 20 log 2 ≈ 6.02."
sheet:
- Shortest clock period = clock to Q + slowest gates + setup time, when the clock's edge reaches every flip-flop at once. The hold time is a check of its own.
- 'P = CV²f and I = CVf. Dip of a decoupling capacitor: [[Q|C_{d}]].'
- 'DAC: V_{out} = code · Q, at most V_{ref} − Q. PWM: D · V_{DD}.'
- 'RMS rounding noise of a busy signal: [[Q|√{12}]]. Best SNR, for a sine that fills the range: 6.02N + 1.76 dB.'
- 'Alias: |f − m · f_{s}|, with m the whole number nearest to [[f|f_{s}]].'
- 'Meter: V_{m} = V_{Th} · [[R_{m}|R_{Th} + R_{m}]]. Probe, with R_{Th} far below the probe''s own resistance: f_{c} ≈ [[1|2πR_{Th}C_{p}]] and a rise time of 2.2R_{Th}C_{p}.'
devices:
- 'N sits near nothing: NMOS is the half beside 0 V.'
- Setup before the edge, hold after it.
- Volts go across. Amperes go through.
- Say the node aloud before you clip. If it is not 0 V, stop.
```

## Refreshers

```quarry-refresh
id: electrical-engineering/digital-interface-and-bench-lab/refresh/binary-powers-and-bit-weights
title: Powers of two and binary codes
plain: 'A bit is a 0 or a 1. One bit has two settings, and each further bit doubles the number of settings, so N bits have 2^{N} of them. To read bits as a number, give them weights from the right: 1, 2, 4, 8 and so on. Add up the weights that stand over a 1. The count starts at 0, so the largest number is 2^{N} − 1.'
why: Take every setting you have so far and put a new bit in front of it. The new bit can be 0 or 1, so each old setting turns into two. The weights double for the same reason. A new weight is one more than all the smaller weights together, so the numbers go on without a gap.
steps:
- 'The problem: which number is the 5-bit code 10110, and which is the largest number with 5 bits?'
- 'Write the weights over the bits, because each place is worth twice the place on its right: 16, 8, 4, 2, 1.'
- 'Add the weights that stand over a 1: 16 + 4 + 2 = 22.'
- "5 bits have 2^{5} = 32 settings. The first one means 0, so the last one means 31."
- 'Check: 22 − 16 − 4 − 2 = 0, so nothing is left over. And 11111 is 16 + 8 + 4 + 2 + 1 = 31.'
tryit:
- id: electrical-engineering/digital-interface-and-bench-lab/refresh/binary-powers-and-bit-weights/try/which-number-is-the-6-bit
  q: Which number is the 6-bit code 101101?
  a: "45, because 32 + 8 + 4 + 1 = 45."
- id: electrical-engineering/digital-interface-and-bench-lab/refresh/binary-powers-and-bit-weights/try/how-many-settings-have-9-bits
  q: How many settings do 9 bits have, and what is the largest number they can write?
  a: "2^{9} = 512 settings, and the largest number is 511."
counter:
- wrong: "3 bits count from 1 to 8."
  why: The code 000 is used as well, and it means 0.
  right: "3 bits count from 0 to 7. Those are 8 numbers."
tips:
- "2^{10} = 1,024 is close to a thousand. So 12 bits give about 4 thousand settings, and 16 bits about 65 thousand."
visual:
  kind: bit_place_values
  params:
    bits: "10110"
  caption: 'The code 10110 of the worked steps: the lit places are worth 16, 4 and 2, which makes 22.'
```

```quarry-refresh
id: electrical-engineering/digital-interface-and-bench-lab/refresh/and-or-and-not
title: And, or, and not
plain: Let A and B each be 1 for true or 0 for false. "A and B" is 1 only when both are 1. "A or B" is 1 when at least one of them is 1, so it is also 1 when both are. "Not A" is the opposite of A. When "not" stands before a bracket, work out the bracket first.
why: In everyday talk, "or" sometimes means one but not both, as in tea or coffee. Circuits need one fixed meaning. They take the wider one, because two switches side by side let current through when one is closed and also when both are.
steps:
- 'The problem: A = 1 and B = 0. Find not (A and B), and compare it with (not A) or (not B).'
- 'The bracket first: A and B is 0, because B is 0.'
- 'Turn it around: not 0 is 1.'
- 'The other one: not A is 0 and not B is 1, and 0 or 1 is 1.'
- They agree, and they always do. "A and B" fails as soon as one of the two is 0.
- 'Check another case, A = 1 and B = 1: not 1 is 0, and 0 or 0 is 0.'
tryit:
- id: electrical-engineering/digital-interface-and-bench-lab/refresh/and-or-and-not/try/a-0-and-b-1-find
  q: A = 0 and B = 1. Find A or B, and then not (A or B).
  a: A or B is 1, and not (A or B) is 0.
- id: electrical-engineering/digital-interface-and-bench-lab/refresh/and-or-and-not/try/for-which-values-of-a-and
  q: For which values of A and B is not (A or B) equal to 1?
  a: Only for A = 0 and B = 0, because any 1 makes "A or B" true.
counter:
- wrong: Not (A and B) is the same as (not A) and (not B).
  why: Try A = 1 and B = 0. The first is 1, and the second is 0 and 1, which is 0.
  right: Not (A and B) is the same as (not A) or (not B).
tips:
- When "not" moves into a bracket, "and" turns into "or", and "or" turns into "and".
visual:
  kind: value_rows
  params:
    headings:
    - A, B
    - A and B
    - A or B
    rows:
    - - "0, 0"
      - "0"
      - "0"
    - - "0, 1"
      - "0"
      - "1"
    - - "1, 0"
      - "0"
      - "1"
    - - "1, 1"
      - "1"
      - "1"
    focus:
    - 2
    - 3
  caption: The two differ only in the marked rows, where exactly one of the inputs is 1.
```

```quarry-refresh
id: electrical-engineering/digital-interface-and-bench-lab/refresh/rounding-and-percent-error
title: Rounding and percent error
plain: 'To round a number above 0 to the nearest whole number, look at the part after the point. Below one half, go down. At one half or more, go up. The error is the value you have minus the true value. A percent error compares the error with the true value: divide the error by the true value, then multiply by 100.'
why: The same error can be nothing or a disaster. (There is no percent error when the true value is 0.) An error of 2 mV hardly matters on 5 V, and it ruins a reading of 4 mV. Dividing by the true value turns the error into a share, and shares can be compared.
steps:
- 'The problem: a point is truly at 2.40 V, and a meter shows 2.34 V. Find the error and the percent error.'
- 'The error: 2.34 − 2.40 = −0.06 V. The minus sign says that the meter reads low.'
- 'The share: −0.06 ÷ 2.40 = −0.025, because the true value is what you compare with.'
- 'In percent: −0.025 · 100 = −2.5%.'
- 'Check: 2.5% of 2.40 V is 0.06 V, and 2.40 − 0.06 = 2.34 V, the reading.'
tryit:
- id: electrical-engineering/digital-interface-and-bench-lab/refresh/rounding-and-percent-error/try/round-18-6-to-the-nearest
  q: Round 18.6 to the nearest whole number. What is the error of the rounded value?
  a: "19, with an error of 19 − 18.6 = +0.4."
- id: electrical-engineering/digital-interface-and-bench-lab/refresh/rounding-and-percent-error/try/a-meter-shows-5-15-v
  q: A meter shows 5.15 V for a true 5.00 V. What is the percent error?
  a: "+3%, because 0.15 ÷ 5.00 = 0.03."
counter:
- wrong: The error is 0.06 V, so the meter is good to 0.06 V everywhere.
  why: Many errors grow with the voltage. An error of 2.5% is 0.06 V at 2.40 V, and it is 0.5 V at 20 V.
  right: 'Say which kind it is: an error in volts, or a share of the true value.'
tips:
- Rounding to the nearest whole number is never off by more than one half.
visual:
  kind: stage_tiles
  params:
    stages:
    - - True value
      - "2.40 V"
    - - Shown
      - "2.34 V"
    - - Error
      - −0.06 V
    - - Share
      - −2.5%
  caption: 'The worked steps in a row: subtract the true value, then divide by it.'
```

## Vocabulary

```quarry-vocab
- id: electrical-engineering/digital-interface-and-bench-lab/term/logic-level
  term: logic level
  plain: One of the two bands of voltage that stand for 0 and 1 on a digital wire. For a voltage between the bands, nothing is promised.
  like: 'A light switch: up or down, with no resting place between.'
  example: A 3.3 V input may take up to 0.99 V as a 0, and 2.31 V or more as a 1.
  visual:
    kind: value_rows
    params:
      headings:
      - Voltage
      - Read as
      rows:
      - - "2.31 V or more"
        - "1"
      - - between
        - no promise
      - - "0.99 V or less"
        - "0"
      focus:
      - 2
    caption: Two bands, and a middle zone to stay out of.
- id: electrical-engineering/digital-interface-and-bench-lab/term/noise-margin
  term: noise margin
  plain: 'The voltage that interference may add or take away before a bit can be misread: the gap between what the sender promises and what the receiver needs.'
  like: The space between the roof of a truck and a bridge.
  example: The sender promises 3.0 V or more for a 1, and the receiver needs 2.4 V. The margin is 0.6 V.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Sender promises
        - "3.0 V"
      - - Receiver needs
        - "2.4 V"
      - - Margin
        - "0.6 V"
    caption: The margin for a 1 is the first voltage minus the second.
- id: electrical-engineering/digital-interface-and-bench-lab/term/level-shifter
  term: level shifter
  plain: A small chip that passes bits between two parts of a circuit that run from different supply voltages.
  like: An interpreter between two people with different languages.
  example: A 1 comes in at 1.8 V and goes out at 5 V.
  visual:
    kind: machine
    params:
      input: "1 at 1.8 V"
      rule: same bit, new level
      output: "1 at 5 V"
    caption: The bit stays the same, and its voltage changes.
- id: electrical-engineering/digital-interface-and-bench-lab/term/cmos-gate
  term: CMOS gate
  aliases:
  - CMOS
  plain: A logic gate with PMOS switches between the supply and its output, and NMOS switches between its output and 0 V. At rest, one side is closed and the other is open.
  like: 'Two linked doors: opening one always shuts the other.'
  example: A CMOS inverter has one PMOS and one NMOS transistor.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          S[Supply] --- P[PMOS switches]
          P --- Y[Output]
          Y --- N[NMOS switches]
          N --- G[0 V]
    caption: The output sits between two sets of switches, and one set at a time joins it to an end.
- id: electrical-engineering/digital-interface-and-bench-lab/term/inverter
  term: inverter
  plain: A gate with one input. Its output is the opposite of the input.
  like: 'A seesaw: one end goes down, the other goes up.'
  example: In a 3.3 V circuit, 0 V goes in and 3.3 V comes out.
  visual:
    kind: machine
    params:
      input: "1"
      rule: not
      output: "0"
    caption: A 1 goes in, and a 0 comes out.
- id: electrical-engineering/digital-interface-and-bench-lab/term/nand-gate
  term: NAND gate
  aliases:
  - NAND
  plain: A gate whose output is 0 only when all of its inputs are 1. The name is short for not-and.
  like: A warning light that goes out only when every door is shut.
  example: Inputs 1 and 0 give 1. Inputs 1 and 1 give 0.
  visual:
    kind: value_rows
    params:
      headings:
      - A, B
      - NAND
      rows:
      - - "0, 0"
        - "1"
      - - "0, 1"
        - "1"
      - - "1, 0"
        - "1"
      - - "1, 1"
        - "0"
      focus:
      - 4
    caption: A single 0 among the inputs is enough for a 1.
- id: electrical-engineering/digital-interface-and-bench-lab/term/nor-gate
  term: NOR gate
  aliases:
  - NOR
  plain: A gate whose output is 1 only when all of its inputs are 0. The name is short for not-or.
  like: A room that is quiet only when nobody talks.
  example: Inputs 0 and 0 give 1. Inputs 0 and 1 give 0.
  visual:
    kind: value_rows
    params:
      headings:
      - A, B
      - NOR
      rows:
      - - "0, 0"
        - "1"
      - - "0, 1"
        - "0"
      - - "1, 0"
        - "0"
      - - "1, 1"
        - "0"
      focus:
      - 1
    caption: A single 1 among the inputs is enough for a 0.
- id: electrical-engineering/digital-interface-and-bench-lab/term/rising-edge
  term: rising edge
  aliases:
  - clock edge
  plain: The moment at which a signal goes from 0 to 1. In this unit every flip-flop acts at the rising edge of its clock.
  like: The beat of a drum that keeps rowers together.
  example: A 10 MHz clock has 10 million rising edges in each second, 100 ns apart.
  visual:
    kind: vega_lite
    params:
      spec:
        data:
          values:
          - t: 0
            v: 0
          - t: 50
            v: 0
          - t: 50
            v: 1
          - t: 100
            v: 1
          - t: 100
            v: 0
          - t: 150
            v: 0
          - t: 150
            v: 1
          - t: 200
            v: 1
          - t: 200
            v: 0
          - t: 250
            v: 0
        mark: line
        encoding:
          x:
            field: t
            type: quantitative
            title: time (ns)
          "y":
            field: v
            type: quantitative
            title: bit
            scale:
              domain:
              - 0
              - 1.2
    caption: A 10 MHz clock. Its rising edges here are at 50 ns and 150 ns.
- id: electrical-engineering/digital-interface-and-bench-lab/term/d-flip-flop
  term: D flip-flop
  aliases:
  - flip-flop
  plain: 'A memory for one bit. In this unit it works at each rising edge of a clock: it copies its input D to its output Q, and it keeps that bit until the next rising edge.'
  like: A camera that takes one picture at each click.
  example: D is 1 at the edge, stays at 1 for the hold time, and then drops to 0. Q stays at 1 until the next edge.
  visual:
    kind: fntable
    params:
      in: D at the edge
      out: Q after it
      x:
      - 1
      - 0
      - 0
      - 1
      "y":
      - 1
      - 0
      - 0
      - 1
    caption: 'Four edges in a row: Q takes whatever D is at that moment.'
- id: electrical-engineering/digital-interface-and-bench-lab/term/setup-time
  term: setup time
  plain: How long before the clock's edge the input D of a flip-flop has to be steady.
  like: Holding still before the photographer clicks.
  example: With a setup time of 3 ns and an edge at 20 ns, D must be steady from 17 ns on.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - D is steady
        - from 17 ns
      - - Clock edge
        - at 20 ns
    caption: The 3 ns between the two tiles are the setup time.
- id: electrical-engineering/digital-interface-and-bench-lab/term/hold-time
  term: hold time
  plain: How long after the clock's edge the input D of a flip-flop has to stay as it is.
  like: Keeping the smile for a moment after the click.
  example: With a hold time of 2 ns and an edge at 20 ns, D may change from 22 ns on.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Clock edge
        - at 20 ns
      - - D may change
        - from 22 ns
    caption: The 2 ns between the two tiles are the hold time.
- id: electrical-engineering/digital-interface-and-bench-lab/term/switching-power
  term: switching power
  plain: The power that a CMOS chip uses to fill and empty the capacitance of its lines. It is CV²f.
  like: Paying for water by the cup, again and again.
  example: "50 pF, filled to 2 V 5 million times a second, takes 1 mW."
  visual:
    kind: note
    params:
      lines:
      - P = CV²f
      - (50 × 10⁻¹²)(2²)(5 × 10⁶) = 0.001 W
    caption: Capacitance, voltage squared, and full cycles in each second.
- id: electrical-engineering/digital-interface-and-bench-lab/term/decoupling-capacitor
  term: decoupling capacitor
  plain: A small capacitor between a chip's supply pin and its 0 V pin. It feeds the chip's sudden gulps of charge from close by.
  like: A glass of water on your desk, refilled slowly from the kitchen.
  example: A gulp of 2 nC lowers the voltage of 100 nF by 20 mV.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Gulp
        - "2 nC"
      - - Capacitor
        - "100 nF"
      - - Dip
        - "20 mV"
    caption: The dip is the charge divided by the capacitance.
- id: electrical-engineering/digital-interface-and-bench-lab/term/analog-to-digital-converter
  term: analog-to-digital converter
  aliases:
  - ADC
  plain: A circuit that measures a voltage in equal steps and gives the number of the nearest step.
  like: A bathroom scale with a digital display.
  example: With steps of 10 mV, 0.437 V becomes the code 44.
  visual:
    kind: machine
    params:
      input: "0.437 V"
      rule: ÷ 10 mV, round
      output: "44"
    caption: "0.437 V is 43.7 steps, and the nearest whole number is 44."
- id: electrical-engineering/digital-interface-and-bench-lab/term/digital-to-analog-converter
  term: digital-to-analog converter
  aliases:
  - DAC
  plain: A circuit that turns a number into a voltage, the code times the step.
  like: A volume knob that clicks from one mark to the next.
  example: With steps of 10 mV, the code 44 gives 0.44 V.
  visual:
    kind: machine
    params:
      input: "44"
      rule: × 10 mV
      output: "0.44 V"
    caption: The code counts the steps.
- id: electrical-engineering/digital-interface-and-bench-lab/term/least-significant-bit
  term: least significant bit
  aliases:
  - LSB
  plain: The last bit of a code. A converter's step is called one LSB, because a change in that bit moves the voltage by one step.
  like: 'The smallest coin: no price can change by less.'
  example: With 10 bits and a reference of 5.12 V, one LSB is 5 mV.
  visual:
    kind: note
    params:
      lines:
      - "1 LSB = [[V_{ref}|2^{N}]]"
      - '[[5.12 V|1,024]] = 5 mV'
    caption: The size of one step.
- id: electrical-engineering/digital-interface-and-bench-lab/term/quantization
  term: quantization
  pronunciation: kwon-tih-ZAY-shun
  plain: Rounding a smooth value to the nearest one of a fixed set of steps.
  like: Reading a ruler to the nearest mark.
  example: With a step of 0.5 V, 2.3 V is read as 2.5 V.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - True voltage
        - "2.3 V"
      - - In steps
        - "4.6"
      - - Rounded
        - "5"
      - - Read as
        - "2.5 V"
    caption: Divide by the step of 0.5 V, round, and multiply back.
- id: electrical-engineering/digital-interface-and-bench-lab/term/pwm
  term: pulse-width modulation
  aliases:
  - PWM
  plain: Switching a pin on and off quickly, and setting its average voltage by the share of the time for which it is on.
  like: A fast flicker of a lamp that your eye takes for a dim light.
  example: A 5 V pin that is on for 20% of each period has an average of 1 V.
  visual:
    kind: machine
    params:
      input: "5 V"
      rule: on for 20%
      output: "1 V average"
    caption: The average is the supply voltage times the share.
- id: electrical-engineering/digital-interface-and-bench-lab/term/duty-cycle
  term: duty cycle
  plain: The share of each period for which a switched signal is on.
  like: The part of each day that a shop is open.
  example: On for 3 μs out of every 12 μs is a duty cycle of 25%.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - "On"
        - "3 μs"
      - - Period
        - "12 μs"
      - - Duty cycle
        - "25%"
    caption: Time on, divided by the whole period.
- id: electrical-engineering/digital-interface-and-bench-lab/term/quantization-noise
  term: quantization noise
  plain: The small rounding errors in the samples of an ADC, seen as a noise added to the signal. For a busy signal its RMS value is about 0.289 of a step.
  like: The grain in a photograph.
  example: A step of 1 mV gives about 0.29 mV RMS of noise.
  visual:
    kind: note
    params:
      lines:
      - noise = [[Q|√{12}]] ≈ 0.289Q
      - 'Q = 1 mV: 0.29 mV RMS'
    caption: A finer step makes less noise.
- id: electrical-engineering/digital-interface-and-bench-lab/term/signal-to-noise-ratio
  term: signal-to-noise ratio
  aliases:
  - SNR
  plain: The RMS value of a signal divided by the RMS value of the noise, given in decibels.
  like: A voice, compared with the murmur in the room.
  example: "100 mV of signal over 1 mV of noise is 40 dB."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Signal
        - "100 mV"
      - - Noise
        - "1 mV"
      - - Ratio
        - "100"
      - - "20 log 100"
        - "40 dB"
    caption: Divide first, then turn the ratio into decibels.
- id: electrical-engineering/digital-interface-and-bench-lab/term/effective-number-of-bits
  term: effective number of bits
  plain: The number of bits that an ideal ADC would need to be as good as a real one, measured with its noise and its distortion counted together.
  like: Rating an old car by the new one it can keep up with.
  example: An ADC is tested with a sine that fills its range. Its signal is 62 dB above its noise and distortion, so it is worth about 10 bits.
  visual:
    kind: note
    params:
      lines:
      - N = [[SINAD − 1.76|6.02]]
      - '[[62 − 1.76|6.02]] ≈ 10'
    caption: The SNR rule, solved for N. SINAD is the signal over noise and distortion together, in decibels.
- id: electrical-engineering/digital-interface-and-bench-lab/term/nyquist-frequency
  term: Nyquist frequency
  pronunciation: NY-kwist
  plain: Half of the sample rate. Only tones below it keep their own frequency in the samples.
  like: 'The top mark of a thermometer: beyond it, the reading is wrong.'
  example: At 8,000 samples a second it is 4,000 Hz.
  visual:
    kind: machine
    params:
      input: "8,000 a second"
      rule: ÷ 2
      output: "4,000 Hz"
    caption: Half of the sample rate.
- id: electrical-engineering/digital-interface-and-bench-lab/term/alias
  term: alias
  pronunciation: AY-lee-us
  plain: The false tone, no higher than the Nyquist frequency, that a faster tone turns into when it is sampled.
  like: A wagon wheel in a film that seems to roll backward.
  example: At 1,000 samples a second, a 900 Hz tone looks like 100 Hz.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - True tone
        - "900 Hz"
      - - Samples
        - "1,000 a second"
      - - Looks like
        - "100 Hz"
    caption: The alias is the distance from 900 to 1,000.
- id: electrical-engineering/digital-interface-and-bench-lab/term/anti-aliasing-filter
  term: anti-aliasing filter
  plain: A low-pass filter in front of an ADC. It weakens the tones that are too fast for the sample rate before they are sampled.
  like: A sieve that keeps stones out of a pipe.
  example: Before an ADC with 10,000 samples a second, an RC filter with a cutoff of 500 Hz weakens a 9,900 Hz tone about 20 times.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart LR
          S[Sensor] --> F[Low-pass filter] --> A[ADC]
    caption: The filter comes before the ADC. Behind it, it would be too late.
- id: electrical-engineering/digital-interface-and-bench-lab/term/schematic
  term: schematic
  pronunciation: skih-MAT-ik
  plain: A drawing of a circuit, with symbols for the parts and lines for the connections. It shows what is joined to what, and not where things are.
  like: A subway map.
  example: Two lines that meet at a dot are one node, wherever they run on the page.
  visual:
    kind: value_rows
    params:
      headings:
      - Two lines
      - Joined?
      rows:
      - - meet at a dot
        - "yes"
      - - cross, no dot
        - "no"
      - - same label
        - "yes"
      focus:
      - 2
    caption: Three things to look for when you count nodes.
- id: electrical-engineering/digital-interface-and-bench-lab/term/breadboard
  term: breadboard
  plain: A board full of holes for building a circuit without solder. Strips of metal under the holes join each short row of five.
  like: 'A set of small tables: whoever sits at one table is in touch.'
  example: A wire and a resistor's lead in the same row of five holes are joined.
  visual:
    kind: value_rows
    params:
      headings:
      - Two holes
      - Joined?
      rows:
      - - in one row
        - "yes"
      - - in two rows
        - "no"
      - - over the groove
        - "no"
      focus:
      - 1
    caption: One short row is one node.
- id: electrical-engineering/digital-interface-and-bench-lab/term/loading
  term: loading
  plain: The change that a measuring instrument makes in the circuit it is connected to.
  like: A cold thermometer that cools the tea it measures.
  example: A 10 MΩ meter on a node with R_{Th} = 2.5 MΩ shows 80% of the voltage.
  visual:
    kind: machine
    params:
      input: "5 V, no meter"
      rule: × 10 ÷ (2.5 + 10)
      output: "4 V shown"
    caption: The meter and the node's own resistance share the voltage.
- id: electrical-engineering/digital-interface-and-bench-lab/term/oscilloscope
  term: oscilloscope
  aliases:
  - scope
  pronunciation: uh-SIL-uh-skohp
  plain: An instrument that draws a voltage against time on a screen.
  like: A pen that moves up and down on a strip of running paper.
  example: A wave that takes 5 divisions at 2 ms per division has a period of 10 ms.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - One cycle
        - "5 divisions"
      - - Each division
        - "2 ms"
      - - Period
        - "10 ms"
    caption: Count the divisions, then multiply by the setting.
- id: electrical-engineering/digital-interface-and-bench-lab/term/trigger
  term: trigger
  plain: 'The rule by which an oscilloscope times each picture: a voltage, and the direction in which the signal passes it. A repeating signal that passes this point once in each cycle then stands still on the screen.'
  like: 'A photo finish: every picture is taken at the same line.'
  example: For a square wave between 0 V and 3 V, a trigger at 1.5 V going up times each picture by a rising edge.
  visual:
    kind: note
    params:
      lines:
      - 'signal: 0 V to 3 V'
      - 'trigger: 1.5 V, going up'
    caption: A level that the signal passes through in every cycle.
- id: electrical-engineering/digital-interface-and-bench-lab/term/10x-probe
  term: "10x probe"
  plain: An oscilloscope probe with 9 MΩ in series, made for a scope input of 1 MΩ. It passes on a tenth of the voltage, and it loads the circuit far less than a 1x probe.
  like: 'Sunglasses: less light gets through, and you see better for it.'
  example: A 5 V signal at the tip reaches the scope as 0.5 V.
  visual:
    kind: machine
    params:
      input: "5 V at the tip"
      rule: ÷ 10
      output: "0.5 V"
    caption: The scope multiplies by 10 again when it is set for this probe.
- id: electrical-engineering/digital-interface-and-bench-lab/term/rise-time
  term: rise time
  plain: The time a step takes to climb from 10% to 90% of its height. Through a resistance R into a capacitance C it is about 2.2RC.
  like: Timing a runner between two marks on the track.
  example: Through 10 kΩ into 12 pF, the rise time is about 0.26 μs.
  visual:
    kind: note
    params:
      lines:
      - RC = 10 kΩ · 12 pF = 0.12 μs
      - "2.2RC ≈ 0.26 μs"
    caption: The time constant first, then the factor 2.2.
- id: electrical-engineering/digital-interface-and-bench-lab/term/earth-pin
  term: earth pin
  plain: The pin of a power plug that joins an instrument's metal case to the earth wire of the building. If a fault makes the case live, the breaker can open.
  like: 'A drain in the floor: a leak has somewhere to go.'
  example: On most bench oscilloscopes, the ground clip of the probe is joined to this pin.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Probe clip
        - scope case
      - - Scope case
        - earth pin
      - - Earth pin
        - earth wire
    caption: The clip on your circuit is joined to the wall. Leave the pin in place.
- id: electrical-engineering/digital-interface-and-bench-lab/term/ground-loop
  term: ground loop
  plain: A ring that forms when two grounded points are joined by two different paths. Currents around the ring add a small voltage to your signal, often a hum.
  like: 'A moat with two bridges: water runs all the way around.'
  example: "10 mA through 0.1 Ω of ground wire puts 1 mV between two points that should both be at 0 V."
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          A[Scope case] ---|ground clip| B[Circuit 0 V]
          A ---|earth pin of the scope| E[Earth wires]
          B ---|earth pin of the supply| E
    caption: Two paths join the scope's case to the circuit's 0 V, so they make a ring.
```
