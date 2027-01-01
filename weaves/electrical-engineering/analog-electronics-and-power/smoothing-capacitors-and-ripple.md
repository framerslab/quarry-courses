---
id: "00b61bbf-decb-5bb8-8d54-ef22eea32796"
slug: smoothing-capacitors-and-ripple
title: Smoothing capacitors and ripple
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/analog-electronics-and-power/smoothing-capacitors-and-ripple
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Smoothing capacitors and ripple

## In plain words

A rectifier delivers its current in bursts, like water that arrives by the bucket. To get a steady flow from buckets, you pour them into a tank and draw from the tank. Here the tank is a large capacitor across the load, called a **smoothing capacitor**. Near each peak of the wave, the diodes top it up. Between the peaks they block, and the capacitor feeds the load alone, so its voltage sags a little until the next peak. That small fall and rise is called **ripple**. A larger capacitor sags less. A load that takes more current makes it sag more. With a capacitor that is large enough, the voltage stays well above zero, and a regulator can take off the rest.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Bridge output with and without 2,200 μF
    data:
      values:
      - t: 0
        v: 16.36
        w: with capacitor
      - t: 3
        v: 15.91
        w: with capacitor
      - t: 3.5
        v: 16.41
        w: with capacitor
      - t: 4
        v: 16.95
        w: with capacitor
      - t: 4.5
        v: 16.94
        w: with capacitor
      - t: 6
        v: 16.71
        w: with capacitor
      - t: 8
        v: 16.41
        w: with capacitor
      - t: 10
        v: 16.11
        w: with capacitor
      - t: 11.5
        v: 15.89
        w: with capacitor
      - t: 12
        v: 16.66
        w: with capacitor
      - t: 12.5
        v: 16.98
        w: with capacitor
      - t: 14
        v: 16.76
        w: with capacitor
      - t: 16
        v: 16.46
        w: with capacitor
      - t: 16.5
        v: 16.39
        w: with capacitor
      - t: 16.67
        v: 16.36
        w: with capacitor
      - t: 0
        v: 0
        w: without
      - t: 0.5
        v: 2.04
        w: without
      - t: 1
        v: 5.37
        w: without
      - t: 1.5
        v: 8.45
        w: without
      - t: 2
        v: 11.19
        w: without
      - t: 2.5
        v: 13.47
        w: without
      - t: 3
        v: 15.24
        w: without
      - t: 3.5
        v: 16.41
        w: without
      - t: 4
        v: 16.95
        w: without
      - t: 4.5
        v: 16.84
        w: without
      - t: 5
        v: 16.08
        w: without
      - t: 5.5
        v: 14.71
        w: without
      - t: 6
        v: 12.77
        w: without
      - t: 6.5
        v: 10.32
        w: without
      - t: 7
        v: 7.46
        w: without
      - t: 7.5
        v: 4.28
        w: without
      - t: 8
        v: 0.9
        w: without
      - t: 8.5
        v: 0
        w: without
      - t: 9
        v: 3.17
        w: without
      - t: 9.5
        v: 6.43
        w: without
      - t: 10
        v: 9.41
        w: without
      - t: 10.5
        v: 12
        w: without
      - t: 11
        v: 14.12
        w: without
      - t: 11.5
        v: 15.69
        w: without
      - t: 12
        v: 16.66
        w: without
      - t: 12.5
        v: 16.98
        w: without
      - t: 13
        v: 16.66
        w: without
      - t: 13.5
        v: 15.69
        w: without
      - t: 14
        v: 14.12
        w: without
      - t: 14.5
        v: 12
        w: without
      - t: 15
        v: 9.41
        w: without
      - t: 15.5
        v: 6.43
        w: without
      - t: 16
        v: 3.17
        w: without
      - t: 16.5
        v: 0
        w: without
      - t: 16.67
        v: 0
        w: without
    mark: line
    encoding:
      x:
        field: t
        type: quantitative
        title: Time (ms)
      "y":
        field: v
        type: quantitative
        title: Voltage (V)
      color:
        field: w
        type: nominal
        title: Bridge output
caption: The worked example, over one cycle at 60 Hz. The capacitor carries the load between the humps. Worked out in full, its lowest point is about 15.9 V, slightly above the 15.7 V of the formula.
```

![Bridge output with and without 2,200 μF. Voltage (V) by Time (ms). with capacitor: from 16.36 at 0 down to 15.91 at 3, up to 16.95 at 4, down to 15.89 at 11.5, up to 16.98 at 12.5 and down to 16.36 at 16.67. without: from 0 at 0 up to 16.95 at 4, down to 0 at 8.5, up to 16.98 at 12.5, down to 0 at 16.5 and level to 0 at 16.67.](./assets/diagrams/smoothing-capacitors-and-ripple-picture-1.svg)

## Why it works

A capacitor follows i = C[[dv|dt]]. While it feeds the load alone, the load current I leaves it, so i = −I, and its voltage falls by [[I|C]] volts each second. The wait between two refills is 1 ÷ f_{r}, where f_{r} is the number of refills each second. Together they give a fall of [[I|f_{r}C]]. This counts the whole wait, although the diodes begin to refill a little before the peak. So with ideal parts the true ripple is somewhat smaller than the formula says. A real capacitor may hold less than its label says, so leave some room all the same.

## The rule

Highest voltage: the peak of the AC wave less the drops of the diodes on the path. Ripple, from highest to lowest: ΔV ≈ [[I|f_{r}C]], where I is the load current, f_{r} = f for a half-wave rectifier and f_{r} = 2f for a bridge, and f is the frequency of the AC. This holds while ΔV is small beside the highest voltage. Lowest voltage: highest − ΔV. With a smoothing capacitor, a diode in a bridge has to stand about the peak of the wave in reverse, and a single diode about twice the peak.

## How to do it

1. For a sine wave, turn RMS into a peak: multiply by √{2}.
2. Subtract 0.7 V for one silicon diode, or 1.4 V for a bridge. That is the highest voltage.
3. Find f_{r}: the AC frequency for one diode, twice that for a bridge.
4. Work out ΔV = [[I|f_{r}C]] with I in amperes and C in farads.
5. Subtract ΔV for the lowest voltage, and ask whether what follows can work with it.

## Worked example

```quarry-example
id: electrical-engineering/analog-electronics-and-power/smoothing-capacitors-and-ripple/example
title: The raw supply of a small radio
q: On paper, the low-voltage side of a transformer gives 13 V RMS at 60 Hz. It feeds a bridge of silicon diodes, a 2,200 μF capacitor and a radio that draws 0.33 A. Between which two voltages does the capacitor move?
steps:
- do: 'Highest: 13 · √{2} − 1.4 ≈ 18.38 − 1.4 = 16.98 V.'
  because: The capacitor charges to the peak, less the two diodes on the path.
- do: f_{r} = 2 · 60 = 120 refills each second.
  because: A bridge uses both halves of the wave.
- do: ΔV ≈ [[0.33|120 · 0.0022]] = [[0.33|0.264]] = 1.25 V.
  because: "2,200 μF is 0.0022 F, and the load draws the capacitor down between refills."
- do: 'Lowest: 16.98 − 1.25 = 15.73 V.'
  because: The voltage has sagged by the ripple when the next refill comes.
a: Between about 17.0 V and 15.7 V
check: The charge taken in one wait is 0.33 · 0.00833 = 0.00275 C, and 0.00275 ÷ 0.0022 = 1.25 V. That is small beside 17 V, so the formula may be used.
```

## The trap

Using the frequency of the AC for a bridge. A bridge refills the capacitor twice in every cycle, so 60 Hz gives 120 refills a second. With 60 in the formula, the ripple comes out twice too large.

## Other ways to see it

```quarry-ways
- label: How deep the tank falls
  text: A tank with a floor of 2 square meters that loses 1 cubic meter falls by half a meter. A capacitor works the same way. The charge that leaves is current times time, and the fall is that charge divided by the capacitance. In the worked example, 0.33 A for 8.33 ms takes 2.75 mC out of 2,200 μF, and the voltage falls by 1.25 V.
- label: One diode or a bridge
  text: With a single diode the tank is filled once in every cycle. With a bridge it is filled twice, so each wait is half as long, and the same load and capacitor have about half the ripple. At 60 Hz the waits are 16.7 ms and 8.33 ms.
  visual:
    kind: value_rows
    params:
      headings:
      - Rectifier
      - Refills
      - Wait
      rows:
      - - one diode
        - "60 a second"
        - "16.7 ms"
      - - bridge
        - "120 a second"
        - "8.33 ms"
      focus:
      - 2
    caption: Refills at 60 Hz. The bridge halves the wait, and with it the ripple.
```

## Common mistakes

```quarry-counter
- wrong: A smoothing capacitor brings the output down to the average of the humps.
  why: The diodes charge it up to the peak and then block, so it cannot empty back into the source.
  right: The output stays near the peak and dips by the ripple. Take the load away, and it stays at the peak.
- wrong: A single diode on a wave with a peak of 15 V needs to stand 15 V in reverse.
  why: The capacitor holds its cathode near +15 V while the source swings to −15 V.
  right: With a smoothing capacitor it has to stand about twice the peak, near 30 V.
```

## Tips

- Milliamperes times milliseconds, divided by microfarads, give volts: 330 mA · 8.33 ms ÷ 2,200 μF = 1.25 V.
- The diodes conduct only for a short time near each peak, so their current then is several times the load current.
- Large capacitors of the electrolytic kind have a + end and a − end, marked on the case, and a highest voltage. Reversed or overloaded, they can burst. They stay charged after the supply is off, so let them empty through a resistor before you touch the circuit.

## Reminders

```quarry-remind
- skill: Capacitors and inductors
  text: 'i = C[[dv|dt]]: a steady current changes a capacitor''s voltage at a steady rate.'
- skill: First-order RC and RL transients
  text: A capacitor that empties through a resistor falls as e^{−t ÷ RC}. Over a time much shorter than RC, that is nearly a straight line.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/analog-electronics-and-power/smoothing-capacitors-and-ripple/ladder/rung-1-once-or-twice-a-cycle
  title: 'Rung 1: once or twice a cycle'
  q: A load draws 30 mA from a 1,000 μF capacitor. The AC has 50 Hz. Find the ripple with one diode and with a bridge.
  steps:
  - do: 'One diode: [[0.03|50 · 0.001]] = 0.6 V.'
    because: It refills the capacitor once in a cycle, 50 times a second.
  - do: 'Bridge: [[0.03|100 · 0.001]] = 0.3 V.'
    because: It refills twice in a cycle, 100 times a second.
  a: "0.6 V with one diode, 0.3 V with a bridge"
  check: The waits are 20 ms and 10 ms, and 30 mA takes 0.6 mC and 0.3 mC in those times. Divided by 1 mF, that is 0.6 V and 0.3 V.
- id: electrical-engineering/analog-electronics-and-power/smoothing-capacitors-and-ripple/ladder/rung-2-choose-the-capacitor
  title: 'Rung 2: choose the capacitor'
  q: A bridge runs from 50 Hz and feeds 0.24 A. The ripple must not pass 0.8 V. How much capacitance does the formula ask for? Large capacitors are sold as 3,300 μF and 4,700 μF, and a part may hold 20% less than its label says. Which one do you take?
  steps:
  - do: C = [[I|f_{r}ΔV]] = [[0.24|100 · 0.8]] = 0.003 F.
    because: Solve the ripple formula for C.
  - do: Take 4,700 μF.
    because: "0.8 · 3,300 = 2,640 μF could be too little. 0.8 · 4,700 = 3,760 μF is enough."
  a: About 3,000 μF by the formula, so take the 4,700 μF part
  check: With only 3,760 μF the ripple is 0.24 ÷ (100 · 0.00376) ≈ 0.64 V, below 0.8 V.
- id: electrical-engineering/analog-electronics-and-power/smoothing-capacitors-and-ripple/ladder/rung-3-is-the-lowest-point-high-enough
  title: 'Rung 3: is the lowest point high enough'
  q: A voltage regulator needs at least 8.5 V at its input at every moment. The low-voltage side of a transformer gives 8 V RMS at 60 Hz to a silicon bridge and 1,500 μF, and the load draws 0.18 A. Is that enough?
  steps:
  - do: 'Highest: 8 · √{2} − 1.4 ≈ 9.91 V.'
    because: Peak less two diode drops.
  - do: ΔV ≈ [[0.18|120 · 0.0015]] = 1 V.
    because: The bridge refills 120 times a second.
  - do: 'Lowest: 9.91 − 1 = 8.91 V, which is more than 8.5 V.'
    because: The regulator meets the lowest point of the ripple in every wait, so that is the one that counts.
  a: Yes, with about 0.4 V to spare
  check: From the top, the voltage may fall by 9.91 − 8.5 = 1.41 V. The load takes 0.18 · 0.00833 = 0.0015 C in one wait, and 0.0015 ÷ 0.0015 = 1 V, so 0.41 V is left.
- id: electrical-engineering/analog-electronics-and-power/smoothing-capacitors-and-ripple/ladder/rung-4-how-good-is-the-formula
  title: 'Rung 4: how good is the formula'
  q: A 4,700 μF capacitor is charged to 15 V, and then feeds a 50 Ω resistor alone for 10 ms. Compare the fall by the ripple formula with the true exponential fall.
  steps:
  - do: 'The formula: I = 15 ÷ 50 = 0.3 A, and ΔV ≈ 0.3 · 0.01 ÷ 0.0047 ≈ 0.638 V.'
    because: It takes the current as steady at its first value.
  - do: The time constant is 50 · 0.0047 = 0.235 s.
    because: It is R times C.
  - do: 'The true fall: 15(1 − e^{−0.01 ÷ 0.235}) ≈ 15 · 0.04166 ≈ 0.625 V.'
    because: A capacitor that empties into a resistor follows v = V_{0}e^{−t ÷ RC}.
  a: "0.638 V by the formula, 0.625 V in truth"
  check: The current shrinks along with the voltage, so the true fall is a little smaller. The formula is 2% high.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/analog-electronics-and-power/smoothing-capacitors-and-ripple/flash/a-bridge-runs-from-60-hz
  q: A bridge runs from 60 Hz. How many times a second is the smoothing capacitor refilled?
  a: "120 times, once for each half of the wave."
- id: electrical-engineering/analog-electronics-and-power/smoothing-capacitors-and-ripple/flash/what-does-the-ripple-do-when
  q: What does the ripple do when the load current doubles?
  a: It doubles, because ΔV ≈ [[I|f_{r}C]].
- id: electrical-engineering/analog-electronics-and-power/smoothing-capacitors-and-ripple/flash/why-is-the-ripple-formula-a
  q: Why is the ripple formula a little too large?
  a: It counts the whole wait between two peaks, but the diodes begin to refill the capacitor before the peak.
```
