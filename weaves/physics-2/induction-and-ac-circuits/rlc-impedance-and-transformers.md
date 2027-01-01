---
id: "146510d5-2be8-50cb-9dad-aa6fff91ffef"
slug: rlc-impedance-and-transformers
title: RLC resonance and transformers
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/induction-and-ac-circuits/rlc-impedance-and-transformers
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# RLC resonance and transformers

## In plain words

Push a child on a swing in time with its own rhythm, and small pushes build up a large swing. At any other rhythm they mostly cancel. A circuit with a coil and a capacitor has a rhythm of its own too. Feed it at that one frequency, and a small voltage drives a large current. This is **resonance**, and a radio uses it to pick one station out of many. The second idea of this lesson is the **transformer**: two coils on one iron core. The alternating current in the first coil makes a voltage in the second, higher or lower, as the numbers of turns decide. Both ideas need a current that keeps changing. A battery's steady current can do neither.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Current against frequency, 4.0 V rms
    data:
      values:
      - f: 30
        i: 11.6
        R: "40 Ω"
      - f: 31
        i: 12.5
        R: "40 Ω"
      - f: 32
        i: 13.4
        R: "40 Ω"
      - f: 33
        i: 14.4
        R: "40 Ω"
      - f: 34
        i: 15.5
        R: "40 Ω"
      - f: 35
        i: 16.8
        R: "40 Ω"
      - f: 36
        i: 18.2
        R: "40 Ω"
      - f: 37
        i: 19.8
        R: "40 Ω"
      - f: 38
        i: 21.7
        R: "40 Ω"
      - f: 39
        i: 23.8
        R: "40 Ω"
      - f: 40
        i: 26.3
        R: "40 Ω"
      - f: 41
        i: 29.3
        R: "40 Ω"
      - f: 42
        i: 32.8
        R: "40 Ω"
      - f: 43
        i: 37.2
        R: "40 Ω"
      - f: 44
        i: 42.5
        R: "40 Ω"
      - f: 44.5
        i: 45.6
        R: "40 Ω"
      - f: 45
        i: 49.1
        R: "40 Ω"
      - f: 45.5
        i: 53.1
        R: "40 Ω"
      - f: 46
        i: 57.5
        R: "40 Ω"
      - f: 46.5
        i: 62.4
        R: "40 Ω"
      - f: 47
        i: 67.8
        R: "40 Ω"
      - f: 47.5
        i: 73.8
        R: "40 Ω"
      - f: 48
        i: 80
        R: "40 Ω"
      - f: 48.5
        i: 86.3
        R: "40 Ω"
      - f: 49
        i: 92.1
        R: "40 Ω"
      - f: 49.5
        i: 96.7
        R: "40 Ω"
      - f: 50
        i: 99.5
        R: "40 Ω"
      - f: 50.33
        i: 100
        R: "40 Ω"
      - f: 50.5
        i: 99.9
        R: "40 Ω"
      - f: 51
        i: 97.9
        R: "40 Ω"
      - f: 51.5
        i: 94
        R: "40 Ω"
      - f: 52
        i: 88.9
        R: "40 Ω"
      - f: 52.5
        i: 83.2
        R: "40 Ω"
      - f: 53
        i: 77.4
        R: "40 Ω"
      - f: 53.5
        i: 71.9
        R: "40 Ω"
      - f: 54
        i: 66.8
        R: "40 Ω"
      - f: 54.5
        i: 62.2
        R: "40 Ω"
      - f: 55
        i: 58
        R: "40 Ω"
      - f: 55.5
        i: 54.2
        R: "40 Ω"
      - f: 56
        i: 50.9
        R: "40 Ω"
      - f: 56.5
        i: 47.9
        R: "40 Ω"
      - f: 57
        i: 45.2
        R: "40 Ω"
      - f: 57.5
        i: 42.8
        R: "40 Ω"
      - f: 58
        i: 40.6
        R: "40 Ω"
      - f: 59
        i: 36.8
        R: "40 Ω"
      - f: 60
        i: 33.7
        R: "40 Ω"
      - f: 61
        i: 31.1
        R: "40 Ω"
      - f: 62
        i: 28.8
        R: "40 Ω"
      - f: 63
        i: 26.9
        R: "40 Ω"
      - f: 64
        i: 25.2
        R: "40 Ω"
      - f: 65
        i: 23.8
        R: "40 Ω"
      - f: 66
        i: 22.5
        R: "40 Ω"
      - f: 67
        i: 21.3
        R: "40 Ω"
      - f: 68
        i: 20.3
        R: "40 Ω"
      - f: 69
        i: 19.3
        R: "40 Ω"
      - f: 70
        i: 18.5
        R: "40 Ω"
      - f: 71
        i: 17.7
        R: "40 Ω"
      - f: 72
        i: 17
        R: "40 Ω"
      - f: 73
        i: 16.4
        R: "40 Ω"
      - f: 74
        i: 15.8
        R: "40 Ω"
      - f: 75
        i: 15.3
        R: "40 Ω"
      - f: 76
        i: 14.8
        R: "40 Ω"
      - f: 77
        i: 14.3
        R: "40 Ω"
      - f: 78
        i: 13.8
        R: "40 Ω"
      - f: 79
        i: 13.4
        R: "40 Ω"
      - f: 80
        i: 13.1
        R: "40 Ω"
      - f: 30
        i: 11
        R: "120 Ω"
      - f: 31
        i: 11.7
        R: "120 Ω"
      - f: 32
        i: 12.5
        R: "120 Ω"
      - f: 33
        i: 13.3
        R: "120 Ω"
      - f: 34
        i: 14.2
        R: "120 Ω"
      - f: 35
        i: 15.2
        R: "120 Ω"
      - f: 36
        i: 16.2
        R: "120 Ω"
      - f: 37
        i: 17.3
        R: "120 Ω"
      - f: 38
        i: 18.5
        R: "120 Ω"
      - f: 39
        i: 19.8
        R: "120 Ω"
      - f: 40
        i: 21.1
        R: "120 Ω"
      - f: 41
        i: 22.6
        R: "120 Ω"
      - f: 42
        i: 24.1
        R: "120 Ω"
      - f: 43
        i: 25.6
        R: "120 Ω"
      - f: 44
        i: 27.2
        R: "120 Ω"
      - f: 44.5
        i: 27.9
        R: "120 Ω"
      - f: 45
        i: 28.7
        R: "120 Ω"
      - f: 45.5
        i: 29.4
        R: "120 Ω"
      - f: 46
        i: 30.1
        R: "120 Ω"
      - f: 46.5
        i: 30.8
        R: "120 Ω"
      - f: 47
        i: 31.4
        R: "120 Ω"
      - f: 47.5
        i: 31.9
        R: "120 Ω"
      - f: 48
        i: 32.3
        R: "120 Ω"
      - f: 48.5
        i: 32.7
        R: "120 Ω"
      - f: 49
        i: 33
        R: "120 Ω"
      - f: 49.5
        i: 33.2
        R: "120 Ω"
      - f: 50
        i: 33.3
        R: "120 Ω"
      - f: 50.33
        i: 33.3
        R: "120 Ω"
      - f: 50.5
        i: 33.3
        R: "120 Ω"
      - f: 51
        i: 33.3
        R: "120 Ω"
      - f: 51.5
        i: 33.1
        R: "120 Ω"
      - f: 52
        i: 32.9
        R: "120 Ω"
      - f: 52.5
        i: 32.5
        R: "120 Ω"
      - f: 53
        i: 32.2
        R: "120 Ω"
      - f: 53.5
        i: 31.7
        R: "120 Ω"
      - f: 54
        i: 31.2
        R: "120 Ω"
      - f: 54.5
        i: 30.7
        R: "120 Ω"
      - f: 55
        i: 30.2
        R: "120 Ω"
      - f: 55.5
        i: 29.6
        R: "120 Ω"
      - f: 56
        i: 29
        R: "120 Ω"
      - f: 56.5
        i: 28.4
        R: "120 Ω"
      - f: 57
        i: 27.8
        R: "120 Ω"
      - f: 57.5
        i: 27.3
        R: "120 Ω"
      - f: 58
        i: 26.7
        R: "120 Ω"
      - f: 59
        i: 25.5
        R: "120 Ω"
      - f: 60
        i: 24.4
        R: "120 Ω"
      - f: 61
        i: 23.3
        R: "120 Ω"
      - f: 62
        i: 22.3
        R: "120 Ω"
      - f: 63
        i: 21.4
        R: "120 Ω"
      - f: 64
        i: 20.5
        R: "120 Ω"
      - f: 65
        i: 19.7
        R: "120 Ω"
      - f: 66
        i: 19
        R: "120 Ω"
      - f: 67
        i: 18.2
        R: "120 Ω"
      - f: 68
        i: 17.6
        R: "120 Ω"
      - f: 69
        i: 17
        R: "120 Ω"
      - f: 70
        i: 16.4
        R: "120 Ω"
      - f: 71
        i: 15.9
        R: "120 Ω"
      - f: 72
        i: 15.3
        R: "120 Ω"
      - f: 73
        i: 14.9
        R: "120 Ω"
      - f: 74
        i: 14.4
        R: "120 Ω"
      - f: 75
        i: 14
        R: "120 Ω"
      - f: 76
        i: 13.6
        R: "120 Ω"
      - f: 77
        i: 13.2
        R: "120 Ω"
      - f: 78
        i: 12.9
        R: "120 Ω"
      - f: 79
        i: 12.6
        R: "120 Ω"
      - f: 80
        i: 12.2
        R: "120 Ω"
    mark: line
    encoding:
      x:
        field: f
        type: quantitative
        title: Frequency (kHz)
        scale:
          domain:
          - 30
          - 80
      "y":
        field: i
        type: quantitative
        title: Rms current (mA)
        scale:
          domain:
          - 0
          - 110
      color:
        field: R
        type: nominal
        title: Resistance
caption: The coil and the capacitor of the worked example, once with 40 Ω and once with 120 Ω. Both currents peak at 50.3 kHz. The smaller resistance gives the higher and narrower peak, 100 mA against 33 mA.
```

![Current against frequency, 4.0 V rms. Rms current (mA) by Frequency (kHz). 40 Ω: from 11.6 at 30 up to 100 at 50.33 and down to 13.1 at 80. 120 Ω: from 11 at 30 up to 33.3 at 50, level to 33.3 at 51 and down to 12.2 at 80.](./assets/diagrams/rlc-impedance-and-transformers-picture-1.svg)

## Why it works

As the frequency rises, X_{L} = ωL grows and X_{C} = [[1|ωC]] shrinks. At one frequency they are equal and cancel, and Z falls to R, the smallest it can be. From ωL = [[1|ωC]] comes ω_{0} = [[1|√{LC}]]. This is the rhythm in which the coil and the capacitor would swing by themselves.

In a good transformer the iron leads almost the same flux through every turn of both coils. So [[dΦ|dt]] is the same in each turn, and by Faraday's law each turn has the same voltage. The coil with more turns has more of these voltages in a row.

## The rule

A resistor, a coil and a capacitor in series resonate at ω_{0} = [[1|√{LC}]], which is f_{0} = [[1|2π√{LC}]]. There X_{L} = X_{C}, Z = R, the power factor is 1, and I_{rms} = [[V_{rms}|R]] is as large as it gets.
An ideal transformer loses no energy, its coils share all their flux, and almost no current is needed to magnetize its iron. Then [[V_{2}|V_{1}]] = [[N_{2}|N_{1}]]. Coil 1, the **primary**, is joined to an alternating source, and coil 2, the **secondary**, to whatever uses the power. For a load that acts like a resistor, V_{1}I_{1} = V_{2}I_{2}. So [[I_{2}|I_{1}]] = [[N_{1}|N_{2}]].

## How to do it

1. For resonance, find ω_{0} = [[1|√{LC}]] and divide by 2π for the frequency in hertz. To choose a part, solve ω_{0}² = [[1|LC]] for L or C.
2. At resonance work with Z = R. Away from it, go back to Z = √{R² + (X_{L} − X_{C})²}.
3. For the voltage across the coil or the capacitor alone, multiply the current by that part's reactance. It can be far larger than the voltage of the source.
4. For a transformer, find the voltage from the turns, then the power that the load takes, then the current on the other side from the same power.

## Table

```quarry-table
head:
- Frequency
- Which is larger
- Impedance
- Current
rows:
- - below f_{0}
  - X_{C}
  - larger than R
  - ahead of the voltage
- - at f_{0}
  - neither
  - R, the smallest
  - the largest, and in step
- - above f_{0}
  - X_{L}
  - larger than R
  - behind the voltage
```

## Worked example

```quarry-example
id: physics-2/induction-and-ac-circuits/rlc-impedance-and-transformers/example
title: A circuit at its own frequency
q: A resistor of 40 Ω, a coil of 1.0 mH and a capacitor of 1.0 × 10^{−8} F are in series on 4.0 V rms, and the frequency can be changed. At what frequency is the current greatest? How large is it there, and what is the voltage across the coil? How large is the current at 60 kHz?
steps:
- do: LC = 1.0 × 10^{−3} × 1.0 × 10^{−8} = 1.0 × 10^{−11} s², so ω_{0} = [[1|√{1.0 × 10^{−11}}]] ≈ 3.16 × 10^{5} rad/s, and f_{0} = [[ω_{0}|2π]] ≈ 50.3 kHz.
  because: The current is greatest where the two reactances cancel.
- do: There I_{rms} = [[4.0|40]] = 0.10 A.
  because: At resonance Z = R.
- do: X_{L} = 3.16 × 10^{5} × 1.0 × 10^{−3} = 316 Ω, so the coil has 0.10 × 316 ≈ 32 V.
  because: The current runs through the coil's own reactance. The capacitor has the same 32 V, the opposite way.
- do: At 60 kHz X_{L} ≈ 377 Ω and X_{C} ≈ 265 Ω, so Z = √{40² + 112²} ≈ 119 Ω and I_{rms} = [[4.0|119]] ≈ 0.034 A.
  because: Away from resonance the difference of the reactances counts, here 112 Ω.
a: "50.3 kHz\n0.10 A, with about 32 V across the coil\nAbout 34 mA at 60 kHz"
check: X_{C} at resonance is [[1|3.16 × 10^{5} × 1.0 × 10^{−8}]] ≈ 316 Ω, the same as X_{L}. In the picture the curve for 40 Ω passes 34 mA at 60 kHz.
```

## The trap

Working out the heat in a power line as [[V²|R]] with the voltage of the line. Those 4,000 V stand between the two wires, where the line begins. Along the wires themselves only IR = 60 × 5.0 = 300 V is lost. Find the current first and use I²R.

## Other ways to see it

```quarry-ways
- label: By the two arrows
  text: Think of the current as held at one size while the frequency goes up from a low value. The coil's voltage points up and the capacitor's points down. The arrow that points up grows from almost nothing, and the one that points down shrinks from a great length. At one frequency they are equally long. They cancel, and only the resistor's arrow is left for the source to supply.
- label: By passing the energy around
  text: At resonance the coil fills with energy at the same rate at which the capacitor empties, and the other way around. The two pass it back and forth between themselves. The source has to make up only for the heat in the resistor.
- label: A transformer as a pair of gears
  text: On a bicycle a gear trades force for speed. You can have more of one only with less of the other, because the power is the same. A transformer without losses trades voltage for current in the same way.
```

## Going further

```quarry-parts
- title: How sharp the peak is
  plain: A radio has to let one station in and keep its neighbor out. So the peak should be high at one frequency and low close by. The resistance decides that. A small resistance gives a high, narrow peak, and a large one gives a low, broad peak, as a swing with little friction answers strongly to its own rhythm and hardly to any other. The number that measures this is the **quality factor**, Q. At resonance the voltage across the coil alone is Q times the voltage of the source.
  facts:
  - Q = [[ω_{0}L|R]].
  - The circuit answers well over a band of width Δf = [[R|2πL]] = [[f_{0}|Q]]. At each edge of the band the power is half of its peak.
  - At the edges the size of X_{L} − X_{C} is R, so Z = √{2}R and the current is about 71% of its peak.
  example:
    id: physics-2/induction-and-ac-circuits/rlc-impedance-and-transformers/parts/how-sharp-the-peak-is/example
    title: The band of the higher peak
    q: The higher curve in the picture belongs to L = 1.0 mH and R = 40 Ω, with f_{0} = 50.3 kHz. Find Q and the width of the band.
    steps:
    - do: ω_{0}L = 2π × 50,300 × 0.0010 ≈ 316 Ω, so Q = [[316|40]] ≈ 7.9.
      because: Q is the coil's reactance at resonance divided by the resistance.
    - do: Δf = [[40|2π × 0.0010]] ≈ 6,400 Hz.
      because: Δf = [[R|2πL]].
    a: |-
      Q ≈ 7.9
      About 6.4 kHz
    check: By the other formula [[50.3|7.9]] ≈ 6.4 kHz. In the picture the curve stands at 71 mA near 47.2 kHz and near 53.6 kHz, and those are 6.4 kHz apart.
- title: Two coils on one core
  plain: 'The transformer of a doorbell makes 16 V from the 120 V of the house. The alternating current in its first coil sends an alternating flux around the iron, and that flux goes through the second coil as well. Every turn, on either side, gets the same small voltage. So a second coil with a tenth of the turns gives a tenth of the voltage. No energy is won. Where the voltage is ten times lower, the current can be ten times larger. A transformer with fewer turns on its second coil steps the voltage down. One with more turns steps it up. A real one loses a little energy as heat in its wires and its iron. Never join a loose coil to an outlet: it can overheat, and the voltage can kill.'
  facts:
  - The turns ratio [[N_{2}|N_{1}]] multiplies the voltage and divides the current.
  - The load decides the power. The primary draws from the source what the load takes, plus the losses.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - First coil
        - "900 turns, 120 V"
      - - Iron core
        - same flux
      - - Second coil
        - "120 turns, 16 V"
    caption: The transformer of a doorbell. The same flux goes through both coils, and the voltages stand to each other as the turns do.
  example:
    id: physics-2/induction-and-ac-circuits/rlc-impedance-and-transformers/parts/two-coils-on-one-core/example
    title: A doorbell
    q: A doorbell needs 16 V rms and draws 1.5 A. Its transformer sits on 120 V and has 900 turns on the first coil. How many turns does the second coil have, and what does the first coil draw while the bell rings? Leave out losses, and treat the bell as a resistor.
    steps:
    - do: N_{2} = 900 × [[16|120]] = 120 turns.
      because: The voltages stand to each other as the turns do.
    - do: The bell takes 16 × 1.5 = 24 W.
      because: P = V_{rms}I_{rms} for a resistor.
    - do: I_{1} = [[24|120]] = 0.20 A.
      because: The first coil takes in the same 24 W, at 120 V.
    a: "120 turns\n0.20 A"
    check: The turns go down by 7.5, and the current goes up by [[1.5|0.20]] = 7.5.
- title: Why power travels at high voltage
  plain: With a power factor of 1, power is voltage times current. So the same power can travel as a large current at a low voltage, or as a small current at a high voltage. The wires get warm by the current alone, as I²R. Raise the voltage ten times, and a tenth of the current is enough. The heat falls to a hundredth. So a transformer raises the voltage where a long line begins, and others lower it again, step by step, near the homes.
  facts:
  - 'Loss in the line: I²R. With a power factor of 1, I = [[P|V]], so the loss is [[P²R|V²]].'
  example:
    id: physics-2/induction-and-ac-circuits/rlc-impedance-and-transformers/parts/why-power-travels-at-high-voltage/example
    title: One line, two voltages
    q: A small power station sends 240 kW into a line whose wires have 5.0 Ω in all. How much is lost in the wires at 4.0 kV, and how much at 40 kV? Take the power factor as 1.
    steps:
    - do: 'At 4.0 kV: I = [[240,000|4,000]] = 60 A, and the loss is 60² × 5.0 = 18,000 W.'
      because: Current first, from the power sent. Then I²R in the wires.
    - do: 'At 40 kV: I = 6.0 A, and the loss is 6.0² × 5.0 = 180 W.'
      because: A tenth of the current, squared.
    a: "18 kW, or 7.5% of the power sent\n180 W, or 0.075%"
    check: "18,000 ÷ 180 = 100, the square of the ten times higher voltage."
```

## Common mistakes

```quarry-counter
- wrong: A transformer can turn the 12 V of a car battery into 120 V.
  why: A battery's current is steady, so the flux in the iron does not change, and a steady flux induces nothing. The first coil would only get hot.
  right: The current has to change. Devices that do this first switch the battery's current back and forth, many times a second.
- wrong: At resonance the coil and the capacitor have no voltage across them.
  why: Their voltages cancel each other. Neither is 0.
  right: Each has Q times the voltage of the source. In the worked example that is about 32 V from a source of 4.0 V.
```

## Tips

- The side with more turns has the higher voltage and the smaller current. Check every transformer answer against that line.
- A change of the resistance alone makes the peak higher or lower. It does not move f_{0}, because R does not stand in ω_{0} = [[1|√{LC}]].

## Reminders

```quarry-remind
- skill: Impedance and the power factor
  text: In series Z = √{R² + (X_{L} − X_{C})²}, and cos φ = [[R|Z]].
- skill: Faraday's law and Lenz's law
  text: A coil of N turns has an emf of the size N|[[dΦ|dt]]|, so a steady flux gives nothing.
```

## Practice ladder

```quarry-ladder
- id: physics-2/induction-and-ac-circuits/rlc-impedance-and-transformers/ladder/rung-1-find-the-station
  title: 'Rung 1: find the station'
  q: The coil in a radio has 0.20 mH. What capacitance tunes it to a station at 810 kHz?
  steps:
  - do: ω_{0} = 2π × 810,000 ≈ 5.09 × 10^{6} rad/s.
    because: ω = 2πf, with f in hertz.
  - do: C = [[1|ω_{0}²L]] = [[1|2.59 × 10^{13} × 2.0 × 10^{−4}]] ≈ 1.9 × 10^{−10} F.
    because: ω_{0}² = [[1|LC]], solved for C.
  a: About 1.9 × 10^{−10} F
  check: ω_{0}L ≈ 1,018 Ω, and [[1|ω_{0}C]] = [[1|5.09 × 10^{6} × 1.93 × 10^{−10}]] ≈ 1,018 Ω. The two are equal, as resonance asks.
- id: physics-2/induction-and-ac-circuits/rlc-impedance-and-transformers/ladder/rung-2-twice-the-frequency
  title: 'Rung 2: twice the frequency'
  q: A circuit resonates at 1.0 MHz with a capacitor of 2.8 × 10^{−10} F. The coil stays. Which capacitor makes it resonate at 2.0 MHz?
  steps:
  - do: f_{0} is proportional to [[1|√{C}]] while L stays the same.
    because: f_{0} = [[1|2π√{LC}]].
  - do: 'For twice the frequency √{C} has to halve, so C falls to a quarter: 7.0 × 10^{−11} F.'
    because: Halving a root means a quarter under the root.
  a: "7.0 × 10^{−11} F"
  check: '[[2.8 × 10^{−10}|7.0 × 10^{−11}]] = 4, and √{4} = 2.'
- id: physics-2/induction-and-ac-circuits/rlc-impedance-and-transformers/ladder/rung-3-room-for-one-station
  title: 'Rung 3: room for one station'
  q: In the United States the frequencies of AM stations go up in steps of 10 kHz. The radio of rung 1, with its 0.20 mH coil tuned to 810 kHz, should answer over a band 10 kHz wide. What Q does its circuit need, and what resistance may it have?
  steps:
  - do: Q = [[f_{0}|Δf]] = [[810|10]] = 81.
    because: Both are in kilohertz, so the unit cancels.
  - do: R = [[ω_{0}L|Q]] = [[1,018|81]] ≈ 13 Ω.
    because: Q = [[ω_{0}L|R]], solved for R, with the 1,018 Ω of rung 1.
  a: |-
    Q = 81
    About 13 Ω
  check: 'Directly: R = 2πLΔf = 2π × 2.0 × 10^{−4} × 10,000 ≈ 12.6 Ω.'
- id: physics-2/induction-and-ac-circuits/rlc-impedance-and-transformers/ladder/rung-4-a-neon-sign
  title: 'Rung 4: a neon sign'
  q: The transformer of a neon sign has 150 turns on its first coil, which is joined to 120 V rms, and 7,500 turns on its second. The sign draws 30 mA. Treat it as a resistor and leave out losses. Find the voltage at the sign, its power, and the current from the outlet.
  steps:
  - do: V_{2} = 120 × [[7,500|150]] = 120 × 50 = 6,000 V.
    because: 'Fifty times the turns, fifty times the voltage. So many volts can kill: nobody opens such a sign while it is plugged in.'
  - do: P = 6,000 × 0.030 = 180 W.
    because: P = V_{rms}I_{rms}.
  - do: I_{1} = [[180|120]] = 1.5 A.
    because: The outlet has to deliver the same power, at 120 V.
  a: "6,000 V and 180 W\n1.5 A"
  check: '[[1.5|0.030]] = 50, the turns ratio the other way around.'
- id: physics-2/induction-and-ac-circuits/rlc-impedance-and-transformers/ladder/rung-5-what-the-outlet-sees
  title: 'Rung 5: what the outlet sees'
  q: The doorbell from the transformer example takes 1.5 A at 16 V, and its transformer draws 0.20 A from the 120 V of the house. Seen from the outlet, the transformer with its bell acts like one resistor. How large is it? How does it compare with the bell's own resistance?
  steps:
  - do: The bell has R_{2} = [[16|1.5]] ≈ 10.67 Ω.
    because: Ohm's law on the side of the bell.
  - do: The outlet delivers 0.20 A at 120 V. That is [[120|0.20]] = 600 Ω.
    because: Volts for each ampere, this time on the side of the outlet.
  - do: '[[600|10.67]] ≈ 56, and ([[N_{1}|N_{2}]])² = ([[900|120]])² = 7.5² = 56.25.'
    because: The voltage grows by 7.5 and the current shrinks by 7.5, so volts per ampere grow by 7.5 twice.
  a: "600 Ω\nAbout 56 times the bell's own, which is ([[N_{1}|N_{2}]])²"
  check: 'The bell''s own resistance times ([[N_{1}|N_{2}]])²: 10.67 × 56.25 ≈ 600 Ω.'
```

## Flash cards

```quarry-flash
- id: physics-2/induction-and-ac-circuits/rlc-impedance-and-transformers/flash/what-limits-the-current-in-a
  q: What limits the current in a series circuit with a coil and a capacitor at resonance?
  a: Only the resistance, because X_{L} and X_{C} cancel.
- id: physics-2/induction-and-ac-circuits/rlc-impedance-and-transformers/flash/a-transformer-without-losses-triples-the
  q: A transformer without losses triples the voltage. What does it do to the current?
  a: The current on the second side is a third of the current on the first, because the power is the same.
- id: physics-2/induction-and-ac-circuits/rlc-impedance-and-transformers/flash/a-power-line-goes-to-5
  q: A power line goes to 5 times the voltage and carries the same power. What happens to the heat in its wires?
  a: It falls to [[1|25]], because the current is a fifth and the heat goes with I².
```
