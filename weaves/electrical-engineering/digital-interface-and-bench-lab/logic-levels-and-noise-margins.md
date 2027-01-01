---
id: "54319f2e-97a3-513f-b8fa-72f94a68b30d"
slug: logic-levels-and-noise-margins
title: Logic levels and noise margins
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/digital-interface-and-bench-lab/logic-levels-and-noise-margins
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Logic levels and noise margins

## In plain words

A digital wire carries an ordinary voltage, and the chip at its end asks one question about it: high or low? High stands for 1, and low stands for 0. Between the two lies a middle zone in which the chip promises nothing. Interference on the way can push the voltage up or down, so the sender is held to a stricter rule than the receiver. A sender might promise at least 2.9 V for a 1, while the receiver takes anything from 2.31 V up as a 1. The 0.59 V between those numbers is spare. Interference can eat that much, and the 1 is still read correctly. This spare voltage is called the **noise margin**.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Bit
  - Sender
  - Receiver
  rows:
  - - "1"
    - "2.9 V or more"
    - "2.31 V or more"
  - - none
    - never sent
    - no promise
  - - "0"
    - "0.35 V or less"
    - "0.99 V or less"
  focus:
  - 2
caption: The worked example. In each row for a bit, the sender's rule is stricter than the receiver's, by 0.59 V for a 1 and by 0.64 V for a 0.
```

![Values compared in marked rows](./assets/diagrams/logic-levels-and-noise-margins-picture-1.svg)

## Why it works

A receiver switches over somewhere between its two bands, in many CMOS chips near the middle of the supply. The exact voltage differs from chip to chip and drifts with temperature, so the maker can promise only the two bands on either side. The spare voltage also stops errors from piling up. Each chip that reads a worn 1 correctly sends out a fresh 1 at full strength, so interference on one wire does not add to the interference on the next. An analog signal has no such repair. A filter can take out interference at other frequencies, but what lies among the signal's own frequencies stays. That is why long chains of digital parts can work without a mistake.

## The rule

A sender promises V_{OH} or more for a 1, and V_{OL} or less for a 0. A receiver takes V_{IH} or more as a 1, and V_{IL} or less as a 0. O is for output, I for input, H for high and L for low. The two margins are NM_{H} = V_{OH} − V_{IH} and NM_{L} = V_{IL} − V_{OL}. Both must be above 0 to leave any room for interference, and the smaller one is the one that counts.

## How to do it

1. In the sender's data sheet, find V_{OH} and V_{OL} at your supply voltage and at the current the wire will draw.
2. In the receiver's data sheet, find V_{IH} and V_{IL}, and the highest voltage its input may get.
3. Work out both margins: output minus input for the 1, input minus output for the 0.
4. If a margin is 0 or less, do not join the two, even if they seem to work on the day. Use a receiver with other levels, or a level shifter, which is a small chip that passes bits between two supply voltages.
5. If the sender can go above the highest voltage the input may get, bring it down first, for example with a divider.

## Worked example

```quarry-example
id: electrical-engineering/digital-interface-and-bench-lab/logic-levels-and-noise-margins/example
title: How much interference is too much
q: A sender promises V_{OH} = 2.9 V and V_{OL} = 0.35 V. The receiver has V_{IH} = 2.31 V and V_{IL} = 0.99 V. Find both noise margins. Is a 1 safe when interference takes away 0.5 V? Is a 0 safe when interference adds 0.7 V?
steps:
- do: NM_{H} = 2.9 − 2.31 = 0.59 V.
  because: For a 1, the sender's promise lies above what the receiver needs.
- do: NM_{L} = 0.99 − 0.35 = 0.64 V.
  because: For a 0, the sender's promise lies below what the receiver needs, so the order turns around.
- do: The 1 arrives at 2.9 − 0.5 = 2.4 V at worst, which is above 2.31 V.
  because: "0.5 V is less than the margin of 0.59 V."
- do: The 0 can arrive at 0.35 + 0.7 = 1.05 V, which is above 0.99 V.
  because: "0.7 V is more than the margin of 0.64 V, so the voltage can reach the middle zone."
a: |-
  NM_{H} = 0.59 V and NM_{L} = 0.64 V
  The 1 is safe
  The 0 is not safe
check: 'Start from the sender: 2.9 − 0.59 = 2.31 V and 0.35 + 0.64 = 0.99 V are the receiver''s two limits. So 0.5 V less leaves the 1 inside its band, and 0.7 V more takes the 0 out of its band.'
```

## The trap

Joining a 5 V output straight to an input that allows 3.3 V. The bit may be read correctly, so the mistake hides. But the extra voltage can drive a current through the input into the 3.3 V supply, and that can damage the chip. Look up the highest voltage the input may get before you join two supplies.

## Other ways to see it

```quarry-ways
- label: Trucks and bridges
  text: On some road, a truck may be at most 4.0 m tall, and every bridge leaves at least 4.5 m. The half meter between the two rules is there for a load that bounces. A sender's limit and a receiver's limit leave room in the same way.
- label: On a line of voltages
  text: Mark what the receiver accepts as two bands with a gap between them. Then mark what the sender promises. Its dots lie inside the bands, some way in from the inner edges. The distance from each dot to the inner edge of its band is the noise margin.
  visual:
    kind: number_line
    params:
      pieces:
      - - 0
        - 0.99
        - true
        - true
      - - 2.31
        - 3.3
        - true
        - true
      notation: false
      marks:
      - - 0.35
        - "0 sent"
      - - 0.99
        - "0.99"
      - - 2.31
        - "2.31"
      - - 2.9
        - "1 sent"
    caption: Volts at a 3.3 V receiver. It accepts 0 up to 0.99 V and 1 from 2.31 V. The sender promises 0.35 V or less for a 0, and 2.9 V or more for a 1.
- label: With numbers
  text: Send 2.9 V, and let interference take away 0.5 V. The receiver sees 2.4 V, which is above 2.31 V, so it reads 1. Take away 0.7 V and it sees 2.2 V, in the middle zone. Now it may read 1, or 0, or waver between them.
```

## Common mistakes

```quarry-counter
- wrong: "1.8 V is more than half of 3.3 V, so the receiver reads a 1."
  why: The receiver promises a 1 only from V_{IH} up, which is 2.31 V here. Its real switching point is not known.
  right: "1.8 V lies in the middle zone, and two chips of the same type may read it differently."
- wrong: NM_{H} = V_{IH} − V_{OH} = 2.31 − 2.9 = −0.59 V.
  why: For a 1, the sender's promise is the higher number, so this turns a good margin into a negative one.
  right: NM_{H} = V_{OH} − V_{IH} = 0.59 V.
```

## Tips

- In a pair that fits, the order from the bottom up is V_{OL}, V_{IL}, V_{IH}, V_{OH}. Each margin is the gap between two neighbors at one end.
- Many inputs have V_{IL} near 30% and V_{IH} near 70% of their supply voltage. Use the numbers in the data sheet when you have them.
- Both chips must share one 0 V wire. Every level is measured from it.

## Reminders

```quarry-remind
- skill: Voltage divider
  text: 'V_{2} = V_{s} · [[R_{2}|R_{1} + R_{2}]]: across two resistors in series, each takes its share of the voltage.'
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/digital-interface-and-bench-lab/logic-levels-and-noise-margins/ladder/rung-1-which-bit
  title: 'Rung 1: which bit?'
  q: An input has V_{IL} = 0.9 V and V_{IH} = 2.1 V. What is it sure to read at 0.4 V, at 1.6 V and at 2.8 V?
  steps:
  - do: "0.4 V is below 0.9 V, so it reads 0. 2.8 V is above 2.1 V, so it reads 1."
    because: Those two voltages lie inside the promised bands.
  - do: "1.6 V lies between 0.9 V and 2.1 V, so nothing is sure."
    because: The data sheet makes no promise for the middle zone.
  a: "0 at 0.4 V, nothing sure at 1.6 V, and 1 at 2.8 V"
  check: "0.4 is not above 0.9, 1.6 is above 0.9 and below 2.1, and 2.8 is not below 2.1. So each voltage is in its place."
- id: electrical-engineering/digital-interface-and-bench-lab/logic-levels-and-noise-margins/ladder/rung-2-find-the-weak-side
  title: 'Rung 2: find the weak side'
  q: Two chips run from 1.8 V. The sender has V_{OH} = 1.55 V and V_{OL} = 0.20 V. The receiver has V_{IH} = 1.17 V and V_{IL} = 0.63 V. How much interference can this pair stand?
  steps:
  - do: NM_{H} = 1.55 − 1.17 = 0.38 V.
    because: Output minus input for the 1.
  - do: NM_{L} = 0.63 − 0.20 = 0.43 V.
    because: Input minus output for the 0.
  - do: The smaller of the two is 0.38 V.
    because: Interference does not choose which bit it meets, so the weaker side sets the limit.
  a: Up to 0.38 V
  check: A 1 that loses 0.38 V arrives at 1.17 V, exactly the least that counts as a 1. A 0 that gains 0.38 V arrives at 0.58 V and is below 0.63 V.
- id: electrical-engineering/digital-interface-and-bench-lab/logic-levels-and-noise-margins/ladder/rung-3-two-supply-voltages
  title: 'Rung 3: two supply voltages'
  q: The sender of the worked example, with V_{OH} = 2.9 V and V_{OL} = 0.35 V, is to drive a chip that runs from 5 V. Chip P has V_{IH} = 3.5 V and V_{IL} = 1.5 V. Chip S has V_{IH} = 2.0 V and V_{IL} = 0.8 V. Which one can it drive?
  steps:
  - do: 'Chip P: NM_{H} = 2.9 − 3.5 = −0.6 V.'
    because: The least the sender promises for a 1 is below what this input needs.
  - do: 'Chip S: NM_{H} = 2.9 − 2.0 = 0.9 V and NM_{L} = 0.8 − 0.35 = 0.45 V.'
    because: Its input levels were chosen low so that 3.3 V chips can drive it.
  a: Chip S, with margins of 0.9 V and 0.45 V. Chip P needs a level shifter.
  check: A 1 at 2.9 V lies between 1.5 V and 3.5 V for chip P, which is its middle zone, and above 2.0 V for chip S. A 0 at 0.35 V is below the 0.8 V of chip S.
- id: electrical-engineering/digital-interface-and-bench-lab/logic-levels-and-noise-margins/ladder/rung-4-step-5-v-down
  title: 'Rung 4: step 5 V down'
  q: A 5 V sender puts out 4.6 V to 5.0 V for a 1 and 0.4 V at most for a 0. The receiver's input must not go above 3.3 V, and it has V_{IH} = 2.31 V and V_{IL} = 0.99 V. The signal goes through a divider with 10 kΩ on top and 18 kΩ from the input to 0 V. Take both resistors as exact. Is the pair safe?
  steps:
  - do: The divider passes on [[18|10 + 18]] = 0.643 of the voltage.
    because: The input takes the voltage across the lower resistor, and it draws almost no current itself.
  - do: A 1 arrives between 4.6 · 0.643 ≈ 2.96 V and 5.0 · 0.643 ≈ 3.21 V.
    because: 'Check both ends: the high end against the limit of 3.3 V, and the low end against V_{IH}.'
  - do: A 0 arrives at 0.4 · 0.643 ≈ 0.26 V at most. The margins are 2.96 − 2.31 = 0.65 V and 0.99 − 0.26 = 0.73 V.
    because: After the divider, the divided levels play the part of the sender's promises.
  a: Yes, with exact resistors. The input gets 3.21 V at most, and the margins are about 0.65 V and 0.73 V.
  check: 'The current is the voltage over 28 kΩ: 0.1786 mA at 5.0 V, 0.1643 mA at 4.6 V and 0.0143 mA at 0.4 V. Times 18 kΩ, that is 3.21 V, 2.96 V and 0.26 V. Real resistors matter here: 5% off the wrong way, 18.9 kΩ and 9.5 kΩ give 3.33 V, which is too much. With 1% parts it stays below 3.24 V.'
```

## Flash cards

```quarry-flash
- id: electrical-engineering/digital-interface-and-bench-lab/logic-levels-and-noise-margins/flash/noise-margin-for-a-1
  q: Noise margin for a 1?
  a: 'NM_{H} = V_{OH} − V_{IH}: what the sender promises minus what the receiver needs.'
- id: electrical-engineering/digital-interface-and-bench-lab/logic-levels-and-noise-margins/flash/put-v-ih-v-ol-v-oh
  q: A sender and a receiver fit, with room for interference on both bits. Put V_{IH}, V_{OL}, V_{OH} and V_{IL} in order, lowest first.
  a: V_{OL}, V_{IL}, V_{IH}, V_{OH}.
- id: electrical-engineering/digital-interface-and-bench-lab/logic-levels-and-noise-margins/flash/a-sender-promises-0-25-v
  q: A sender promises 0.25 V or less for a 0. The receiver takes up to 0.80 V as a 0. The margin?
  a: "0.55 V."
```
