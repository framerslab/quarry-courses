---
id: "4f94fcbb-7053-542f-b4de-f25eb3c165fc"
slug: pwm-and-adc-dac-sampling
title: PWM, ADC, and DAC quantization
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/digital-interface-and-bench-lab/pwm-and-adc-dac-sampling
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# PWM, ADC, and DAC quantization

## In plain words

Voltages in the world change smoothly. Numbers in a computer move in steps. An **ADC**, an analog-to-digital converter, measures a voltage the way a ruler measures a length. It divides a range into equal steps and gives the number of the nearest mark. This rounding is called **quantization**. A **DAC**, a digital-to-analog converter, goes the other way: give it the number of a mark, and it puts out that voltage. There is also a way to get in-between voltages from a pin that knows only on and off. Switch it on and off quickly, and smooth the result. On for a quarter of the time gives a quarter of the supply voltage. That is **pulse-width modulation**, or PWM.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - x: 0
        "y": 0
      - x: 0.25
        "y": 0
      - x: 0.25
        "y": 0.5
      - x: 0.75
        "y": 0.5
      - x: 0.75
        "y": 1
      - x: 1.25
        "y": 1
      - x: 1.25
        "y": 1.5
      - x: 1.75
        "y": 1.5
      - x: 1.75
        "y": 2
      - x: 2.25
        "y": 2
      - x: 2.25
        "y": 2.5
      - x: 2.75
        "y": 2.5
      - x: 2.75
        "y": 3
      - x: 3.25
        "y": 3
      - x: 3.25
        "y": 3.5
      - x: 4
        "y": 3.5
    encoding:
      x:
        field: x
        type: quantitative
        title: Input voltage (V)
      "y":
        field: "y"
        type: quantitative
        title: Code times step (V)
        scale:
          domain:
          - 0
          - 4
    layer:
    - mark: line
    - mark:
        type: line
        strokeDash:
        - 4
        - 3
      data:
        values:
        - x: 0
          "y": 0
        - x: 4
          "y": 4
caption: The 3-bit ADC of rung 1. The solid staircase is what the codes stand for, and the dashed line is the true voltage. They are never more than 0.25 V apart until the input passes 3.75 V, where the codes run out.
```

![Code times step (V) by Input voltage (V). Solid line: from 0 at 0 level to 0 at 0.25, up to 3.5 at 3.25 and level to 3.5 at 4. Dashed line: 0 at 0 and 4 at 4.](./assets/diagrams/pwm-and-adc-dac-sampling-picture-1.svg)

## Why it works

N bits can be set in 2^{N} ways, so they can name 2^{N} marks. The nearest mark is at most half a step away, which limits the error. For PWM, look at the filter: a resistor from the pin, then a capacitor to 0 V. Once settled, with nothing else drawing current, the capacitor gains no charge over a period. So the average current through the resistor is 0, and so is the average voltage across it. The output's average then equals the pin's. The pin is at the supply voltage V_{DD} for a share D of the time and at 0 for the rest, which makes D · V_{DD}.

## The rule

One step is Q = [[V_{ref}|2^{N}]], also called an LSB, for least significant bit. ADC that rounds to the nearest step: the code is [[V_{in}|Q]] rounded to a whole number, but never below 0 or above 2^{N} − 1, and written with N bits. Code · Q is then within [[Q|2]] of V_{in}, from 0 V to half a step above the top code. DAC: V_{out} = code · Q, so the highest output is V_{ref} − Q. PWM: the average is D · V_{DD}, where the **duty cycle** D = [[t_{on}|T]] is the share of each period T for which the pin is on.

## How to do it

1. Find the step from the reference voltage and the number of bits.
2. Voltage to code: divide by the step and round. Below 0 the code stays 0, and above the top it stays 2^{N} − 1.
3. Code to voltage: multiply by the step.
4. If a divider or an amplifier stands before the ADC, undo it as the last step.
5. For PWM, divide the voltage you want by V_{DD}. That is D. A timer that counts through 2^{n} steps in each period can set it in steps of [[1|2^{n}]].
6. Smooth PWM with a resistor and a capacitor whose time constant RC is many times the period T.

## Worked example

```quarry-example
id: electrical-engineering/digital-interface-and-bench-lab/pwm-and-adc-dac-sampling/example
title: A battery gauge
q: A 10-bit ADC has V_{ref} = 2.56 V. A battery of up to 8.4 V reaches it through a divider that passes on one quarter of the voltage. The battery is at 7.413 V. Which code does the ADC give, and which battery voltage does the program work out from it? How far off can rounding make that number?
steps:
- do: Q = [[2.56 V|1,024]] = 2.5 mV.
  because: "10 bits give 2^{10} = 1,024 steps."
- do: The ADC sees [[7.413|4]] = 1.85325 V.
  because: The divider passes on one quarter.
- do: '[[1.85325 V|0.0025 V]] = 741.3, so the code is 741.'
  because: The nearest whole number.
- do: The program works out 741 · 2.5 mV = 1.8525 V, and 1.8525 · 4 = 7.41 V.
  because: Multiply by the step, then undo the divider.
- do: Rounding is off by at most 1.25 mV at the ADC, which is 5 mV at the battery.
  because: Half a step, and the factor 4 enlarges the error as well.
a: |-
  Code 741, shown as 7.41 V
  Rounding alone can put it off by up to 5 mV
check: One code is worth 4 · 2.5 mV = 10 mV at the battery, and [[7.413 V|0.010 V]] = 741.3 again. The shown value is 3 mV low, which is within 5 mV.
```

## The trap

Taking the top code for the full reference voltage. The codes start at 0, so an 8-bit converter ends at 255, and with 3.2 V that code stands for 3.1875 V. An input at or above that level also reads 255. If you see the top code, the true voltage may be anything higher, even one that harms the pin. Keep the input below the limit in the data sheet.

## Other ways to see it

```quarry-ways
- label: A ruler with few marks
  text: A ruler marked in whole centimeters turns 12.3 cm into 12. The 0.3 cm is gone, and nobody who reads the 12 can get it back. The error is never more than half a centimeter, because some mark is always that near. More marks make the error smaller.
- label: A staircase beside a ramp
  text: Let the input climb steadily, and plot code times step against it. The ramp becomes a staircase that crosses the ramp in the middle of every full tread. The gap between the two is the rounding error.
- label: A tap that is only open or shut
  text: Open a tap fully for 1 second in every 4. After an hour, the tub holds as much as if the tap had run at a quarter of its full flow all along. The tub smooths the bursts. In a circuit, a resistor and a capacitor do the smoothing.
  visual:
    kind: vega_lite
    params:
      spec:
        title: On for a quarter of the time
        data:
          values:
          - t: 0
            v: 4
          - t: 0.25
            v: 4
          - t: 0.25
            v: 0
          - t: 1
            v: 0
          - t: 1
            v: 4
          - t: 1.25
            v: 4
          - t: 1.25
            v: 0
          - t: 2
            v: 0
          - t: 2
            v: 4
          - t: 2.25
            v: 4
          - t: 2.25
            v: 0
          - t: 3
            v: 0
        encoding:
          x:
            field: t
            type: quantitative
            title: time (periods)
          "y":
            field: v
            type: quantitative
            title: volts
            scale:
              domain:
              - 0
              - 5
        layer:
        - mark: line
        - mark:
            type: line
            strokeDash:
            - 4
            - 3
          data:
            values:
            - t: 0
              v: 1
            - t: 3
              v: 1
    caption: The pin is at 4 V for a quarter of each period and at 0 V for the rest. The dashed line is the average, 1 V.
```

## Common mistakes

```quarry-counter
- wrong: A 12-bit ADC has steps 1.5 times as fine as an 8-bit ADC with the same reference.
  why: Each extra bit doubles the number of steps, and there are 4 extra bits.
  right: Its steps are 2^{4} = 16 times as fine.
- wrong: A 4 V pin with D = 25% puts out a steady 1 V.
  why: The pin itself is only ever at 4 V or at 0 V.
  right: Its average is 1 V. A filter turns that into a nearly steady voltage. A heater needs no filter, because its warmth cannot follow the quick pulses. With a steady resistance, and a switch that can carry its current, it gives a quarter of its full power.
- wrong: A 12-bit ADC is right to within half a step, so its reading is right to 1 part in 8,192.
  why: Rounding is one error among several. Say the reference is 1% too high, the program counts with its printed value, and the input does not depend on it. Then every reading is about 1% too low.
  right: More bits help only until the reference and the circuit in front of the ADC become the larger error.
```

## Tips

- One more bit halves the step.
- Some ADCs always round down. What their code stands for lies below the true voltage, by anything up to a whole step. The data sheet shows which kind you have.
- Find what one code is worth in the units you care about, such as 10 mV of battery voltage. After that, every code reads itself.

## Reminders

```quarry-remind
- skill: Fourier series
  text: The average of a PWM wave is the constant term a_{0} of its Fourier series. A low-pass filter passes that term and weakens the harmonics at the switching frequency f_{PWM} and its multiples.
- skill: Flip-flops
  text: The timer behind a PWM pin is a counter made of D flip-flops, and each rising clock edge moves it on by one.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/digital-interface-and-bench-lab/pwm-and-adc-dac-sampling/ladder/rung-1-three-bits
  title: 'Rung 1: three bits'
  q: A 3-bit ADC has V_{ref} = 4 V. Find its step, the code for 1.9 V, and the error.
  steps:
  - do: Q = [[4 V|8]] = 0.5 V.
    because: "2^{3} = 8 steps."
  - do: '[[1.9|0.5]] = 3.8, so the code is 4, which stands for 2.0 V.'
    because: "4 is the whole number nearest 3.8."
  - do: The error is 2.0 − 1.9 = 0.1 V.
    because: What the code stands for, minus the true voltage.
  a: "0.5 V, code 4, which is 100 in binary, and 0.1 V too high"
  check: Code 3 stands for 1.5 V and code 5 for 2.5 V, and both are farther from 1.9 V than the 2.0 V of code 4. And 2.0 is above 1.9, so the error is plus 0.1 V.
- id: electrical-engineering/digital-interface-and-bench-lab/pwm-and-adc-dac-sampling/ladder/rung-2-back-to-a-voltage
  title: 'Rung 2: back to a voltage'
  q: An 8-bit DAC has V_{ref} = 3.2 V. What does it put out for code 200, and what is the highest voltage it can put out?
  steps:
  - do: Q = [[3.2 V|256]] = 12.5 mV.
    because: "2^{8} = 256."
  - do: Code 200 gives 200 · 12.5 mV = 2.5 V.
    because: Code times step.
  - do: The top code is 255, and 255 · 12.5 mV = 3.1875 V.
    because: The codes start at 0, so the last of 256 codes is 255.
  a: "2.5 V, and at most 3.1875 V"
  check: "3.2 V − 12.5 mV = 3.1875 V, one step below the reference. Code 200 is [[200|256]] of it, and [[200|256]] · 3.2 = 2.5 V."
- id: electrical-engineering/digital-interface-and-bench-lab/pwm-and-adc-dac-sampling/ladder/rung-3-a-timer-sets-the-share
  title: 'Rung 3: a timer sets the share'
  q: A 3.3 V pin is to give an average of 0.9 V. Its timer counts from 0 to 255 over and over, and the pin is on while the count is below a stored number. Which number comes nearest, and what average does it give?
  steps:
  - do: D = [[0.9|3.3]] ≈ 0.2727.
    because: The average is D · V_{DD}.
  - do: "0.2727 · 256 ≈ 69.8, so store 70."
    because: The pin is on for the counts 0 to 69, which are 70 of the 256.
  - do: '[[70|256]] · 3.3 ≈ 0.902 V.'
    because: Use the share you really get.
  a: "70, which gives about 0.902 V"
  check: "69 would give 0.889 V, which is further from 0.9 V."
- id: electrical-engineering/digital-interface-and-bench-lab/pwm-and-adc-dac-sampling/ladder/rung-4-how-many-bits
  title: 'Rung 4: how many bits?'
  q: An ADC has to cover 0 to 5 V with a step of 1 mV or less. How many bits does it need?
  steps:
  - do: The number of steps must be at least [[5 V|1 mV]] = 5,000.
    because: Smaller steps mean more of them.
  - do: "2^{12} = 4,096 is too few, and 2^{13} = 8,192 is enough."
    because: The number of steps is always a power of 2.
  a: "13 bits, which gives a step of about 0.61 mV"
  check: With 12 bits the step would be about 1.22 mV, above 1 mV.
- id: electrical-engineering/digital-interface-and-bench-lab/pwm-and-adc-dac-sampling/ladder/rung-5-a-signal-that-is-too
  title: 'Rung 5: a signal that is too small'
  q: A sensor gives 0 to 60 mV. A 10-bit ADC covers 0 to 3.3 V. How many steps does the signal cross, and how many with an amplifier of gain 50 in between?
  steps:
  - do: Q = [[3.3 V|1,024]] ≈ 3.2227 mV, and [[60|3.2227]] ≈ 18.6.
    because: Count how many steps fit into the signal's range.
  - do: With gain 50 the signal runs from 0 to 3.0 V, and [[3,000|3.2227]] ≈ 931.
    because: "60 mV · 50 = 3.0 V, which fits below 3.3 V."
  a: About 19 steps without the amplifier, and about 931 with it
  check: 'As shares of the range: [[60|3,300]] · 1,024 ≈ 18.6 steps, and [[3,000|3,300]] · 1,024 ≈ 930.9 steps.'
```

## Flash cards

```quarry-flash
- id: electrical-engineering/digital-interface-and-bench-lab/pwm-and-adc-dac-sampling/flash/the-step-of-an-n-bit
  q: The step of an N-bit converter?
  a: Q = [[V_{ref}|2^{N}]].
- id: electrical-engineering/digital-interface-and-bench-lab/pwm-and-adc-dac-sampling/flash/how-far-can-rounding-to-the
  q: How far can rounding to the nearest code be off, for an input between 0 V and half a step above the top code?
  a: Half a step, [[Q|2]].
- id: electrical-engineering/digital-interface-and-bench-lab/pwm-and-adc-dac-sampling/flash/a-5-v-pin-is-on
  q: A 5 V pin is on for 30% of each period. Its average voltage?
  a: "1.5 V."
- id: electrical-engineering/digital-interface-and-bench-lab/pwm-and-adc-dac-sampling/flash/what-is-the-highest-code-of
  q: What is the highest code of a 10-bit ADC?
  a: "1,023, because the 1,024 codes start at 0."
```
