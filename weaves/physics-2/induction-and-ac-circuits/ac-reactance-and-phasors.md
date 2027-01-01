---
id: ce94242d-c728-5a00-81c2-1927a3083d09
slug: ac-reactance-and-phasors
title: AC reactance and phasors
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/induction-and-ac-circuits/ac-reactance-and-phasors
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# AC reactance and phasors

## In plain words

In many loudspeaker boxes one cable feeds two speakers, yet the small one plays the high notes and the large one the low notes. A capacitor and a coil do the sorting. Both limit an alternating current, but they do not turn its energy into heat, as a resistor does. On a slow swing of the voltage, the current in a coil has time to grow large. On a fast one it has hardly begun. So a coil passes slow swings and holds back fast ones. A capacitor does the opposite: on a slow swing it fills up, and then little more can flow. The volts such a part asks for each ampere are its **reactance**. Voltage and current also peak a quarter of a cycle apart.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: One current and the two voltages it needs
    data:
      values:
      - t: 0
        "y": 0
        wave: current
      - t: 0.025
        "y": 0.156
        wave: current
      - t: 0.05
        "y": 0.309
        wave: current
      - t: 0.075
        "y": 0.454
        wave: current
      - t: 0.1
        "y": 0.588
        wave: current
      - t: 0.125
        "y": 0.707
        wave: current
      - t: 0.15
        "y": 0.809
        wave: current
      - t: 0.175
        "y": 0.891
        wave: current
      - t: 0.2
        "y": 0.951
        wave: current
      - t: 0.225
        "y": 0.988
        wave: current
      - t: 0.25
        "y": 1
        wave: current
      - t: 0.275
        "y": 0.988
        wave: current
      - t: 0.3
        "y": 0.951
        wave: current
      - t: 0.325
        "y": 0.891
        wave: current
      - t: 0.35
        "y": 0.809
        wave: current
      - t: 0.375
        "y": 0.707
        wave: current
      - t: 0.4
        "y": 0.588
        wave: current
      - t: 0.425
        "y": 0.454
        wave: current
      - t: 0.45
        "y": 0.309
        wave: current
      - t: 0.475
        "y": 0.156
        wave: current
      - t: 0.5
        "y": 0
        wave: current
      - t: 0.525
        "y": -0.156
        wave: current
      - t: 0.55
        "y": -0.309
        wave: current
      - t: 0.575
        "y": -0.454
        wave: current
      - t: 0.6
        "y": -0.588
        wave: current
      - t: 0.625
        "y": -0.707
        wave: current
      - t: 0.65
        "y": -0.809
        wave: current
      - t: 0.675
        "y": -0.891
        wave: current
      - t: 0.7
        "y": -0.951
        wave: current
      - t: 0.725
        "y": -0.988
        wave: current
      - t: 0.75
        "y": -1
        wave: current
      - t: 0.775
        "y": -0.988
        wave: current
      - t: 0.8
        "y": -0.951
        wave: current
      - t: 0.825
        "y": -0.891
        wave: current
      - t: 0.85
        "y": -0.809
        wave: current
      - t: 0.875
        "y": -0.707
        wave: current
      - t: 0.9
        "y": -0.588
        wave: current
      - t: 0.925
        "y": -0.454
        wave: current
      - t: 0.95
        "y": -0.309
        wave: current
      - t: 0.975
        "y": -0.156
        wave: current
      - t: 1
        "y": 0
        wave: current
      - t: 0
        "y": 1
        wave: coil voltage
      - t: 0.025
        "y": 0.988
        wave: coil voltage
      - t: 0.05
        "y": 0.951
        wave: coil voltage
      - t: 0.075
        "y": 0.891
        wave: coil voltage
      - t: 0.1
        "y": 0.809
        wave: coil voltage
      - t: 0.125
        "y": 0.707
        wave: coil voltage
      - t: 0.15
        "y": 0.588
        wave: coil voltage
      - t: 0.175
        "y": 0.454
        wave: coil voltage
      - t: 0.2
        "y": 0.309
        wave: coil voltage
      - t: 0.225
        "y": 0.156
        wave: coil voltage
      - t: 0.25
        "y": 0
        wave: coil voltage
      - t: 0.275
        "y": -0.156
        wave: coil voltage
      - t: 0.3
        "y": -0.309
        wave: coil voltage
      - t: 0.325
        "y": -0.454
        wave: coil voltage
      - t: 0.35
        "y": -0.588
        wave: coil voltage
      - t: 0.375
        "y": -0.707
        wave: coil voltage
      - t: 0.4
        "y": -0.809
        wave: coil voltage
      - t: 0.425
        "y": -0.891
        wave: coil voltage
      - t: 0.45
        "y": -0.951
        wave: coil voltage
      - t: 0.475
        "y": -0.988
        wave: coil voltage
      - t: 0.5
        "y": -1
        wave: coil voltage
      - t: 0.525
        "y": -0.988
        wave: coil voltage
      - t: 0.55
        "y": -0.951
        wave: coil voltage
      - t: 0.575
        "y": -0.891
        wave: coil voltage
      - t: 0.6
        "y": -0.809
        wave: coil voltage
      - t: 0.625
        "y": -0.707
        wave: coil voltage
      - t: 0.65
        "y": -0.588
        wave: coil voltage
      - t: 0.675
        "y": -0.454
        wave: coil voltage
      - t: 0.7
        "y": -0.309
        wave: coil voltage
      - t: 0.725
        "y": -0.156
        wave: coil voltage
      - t: 0.75
        "y": 0
        wave: coil voltage
      - t: 0.775
        "y": 0.156
        wave: coil voltage
      - t: 0.8
        "y": 0.309
        wave: coil voltage
      - t: 0.825
        "y": 0.454
        wave: coil voltage
      - t: 0.85
        "y": 0.588
        wave: coil voltage
      - t: 0.875
        "y": 0.707
        wave: coil voltage
      - t: 0.9
        "y": 0.809
        wave: coil voltage
      - t: 0.925
        "y": 0.891
        wave: coil voltage
      - t: 0.95
        "y": 0.951
        wave: coil voltage
      - t: 0.975
        "y": 0.988
        wave: coil voltage
      - t: 1
        "y": 1
        wave: coil voltage
      - t: 0
        "y": -1
        wave: capacitor voltage
      - t: 0.025
        "y": -0.988
        wave: capacitor voltage
      - t: 0.05
        "y": -0.951
        wave: capacitor voltage
      - t: 0.075
        "y": -0.891
        wave: capacitor voltage
      - t: 0.1
        "y": -0.809
        wave: capacitor voltage
      - t: 0.125
        "y": -0.707
        wave: capacitor voltage
      - t: 0.15
        "y": -0.588
        wave: capacitor voltage
      - t: 0.175
        "y": -0.454
        wave: capacitor voltage
      - t: 0.2
        "y": -0.309
        wave: capacitor voltage
      - t: 0.225
        "y": -0.156
        wave: capacitor voltage
      - t: 0.25
        "y": 0
        wave: capacitor voltage
      - t: 0.275
        "y": 0.156
        wave: capacitor voltage
      - t: 0.3
        "y": 0.309
        wave: capacitor voltage
      - t: 0.325
        "y": 0.454
        wave: capacitor voltage
      - t: 0.35
        "y": 0.588
        wave: capacitor voltage
      - t: 0.375
        "y": 0.707
        wave: capacitor voltage
      - t: 0.4
        "y": 0.809
        wave: capacitor voltage
      - t: 0.425
        "y": 0.891
        wave: capacitor voltage
      - t: 0.45
        "y": 0.951
        wave: capacitor voltage
      - t: 0.475
        "y": 0.988
        wave: capacitor voltage
      - t: 0.5
        "y": 1
        wave: capacitor voltage
      - t: 0.525
        "y": 0.988
        wave: capacitor voltage
      - t: 0.55
        "y": 0.951
        wave: capacitor voltage
      - t: 0.575
        "y": 0.891
        wave: capacitor voltage
      - t: 0.6
        "y": 0.809
        wave: capacitor voltage
      - t: 0.625
        "y": 0.707
        wave: capacitor voltage
      - t: 0.65
        "y": 0.588
        wave: capacitor voltage
      - t: 0.675
        "y": 0.454
        wave: capacitor voltage
      - t: 0.7
        "y": 0.309
        wave: capacitor voltage
      - t: 0.725
        "y": 0.156
        wave: capacitor voltage
      - t: 0.75
        "y": 0
        wave: capacitor voltage
      - t: 0.775
        "y": -0.156
        wave: capacitor voltage
      - t: 0.8
        "y": -0.309
        wave: capacitor voltage
      - t: 0.825
        "y": -0.454
        wave: capacitor voltage
      - t: 0.85
        "y": -0.588
        wave: capacitor voltage
      - t: 0.875
        "y": -0.707
        wave: capacitor voltage
      - t: 0.9
        "y": -0.809
        wave: capacitor voltage
      - t: 0.925
        "y": -0.891
        wave: capacitor voltage
      - t: 0.95
        "y": -0.951
        wave: capacitor voltage
      - t: 0.975
        "y": -0.988
        wave: capacitor voltage
      - t: 1
        "y": -1
        wave: capacitor voltage
    mark: line
    encoding:
      x:
        field: t
        type: quantitative
        title: Time (cycles)
      "y":
        field: "y"
        type: quantitative
        title: Share of its own peak
      color:
        field: wave
        type: nominal
caption: The current peaks at 0.25 of a cycle. The coil's voltage peaks at 0, a quarter cycle before it. The capacitor's voltage peaks at 0.5, a quarter cycle after it.
```

![One current and the two voltages it needs. Share of its own peak by Time (cycles). current: from 0 at 0 up to 1 at 0.25, down to −1 at 0.75 and up to 0 at 1. coil voltage: from 1 at 0 down to −1 at 0.5 and up to 1 at 1. capacitor voltage: from −1 at 0 up to 1 at 0.5 and down to −1 at 1.](./assets/diagrams/ac-reactance-and-phasors-picture-1.svg)

## Why it works

Let the current be I = I_{0} sin ωt. The coil's voltage is L[[dI|dt]] = ωLI_{0} cos ωt. Its peak is ωL times the current's, and a cosine peaks a quarter cycle before a sine.

In a capacitor the current is the rate at which the charge changes. With no steady charge beside it, the charge that changes at the rate I_{0} sin ωt is −[[I_{0}|ω]] cos ωt. So the voltage is −[[I_{0}|ωC]] cos ωt. Its peak is [[1|ωC]] times the current's, a quarter cycle after it.

The power is voltage times current, a sine times a cosine. It is negative as often as positive, and averages 0.

## The rule

For sine waves, the coil's reactance is X_{L} = ωL and the capacitor's is X_{C} = [[1|ωC]], both in ohms, with ω = 2πf. For each part V = IX, with the peaks of both or the rms values of both. In a coil the voltage is a quarter cycle, 90°, ahead of the current. In a capacitor it is 90° behind. In a resistor the two are in step. A coil or a capacitor without resistance takes no power on average.

## How to do it

1. Turn the frequency into ω = 2πf.
2. Find X_{L} = ωL or X_{C} = [[1|ωC]], with L in henries and C in farads.
3. Divide the voltage by the reactance to get the current. An rms voltage gives an rms current.
4. Say which of the two is ahead. Coil: the voltage. Capacitor: the current.
5. Judge the size. A higher frequency makes the coil's ohms grow and the capacitor's shrink.

## Table

```quarry-table
head:
- Part
- Its ohms
- Its voltage against its current
- Steady current, 0 Hz
- Very high frequency
rows:
- - resistor
  - R
  - in step
  - R
  - R
- - coil
  - ωL
  - a quarter cycle ahead
  - "0, like a wire"
  - very large, like a cut
- - capacitor
  - '[[1|ωC]]'
  - a quarter cycle behind
  - no current, like a cut
  - close to 0, like a wire
```

## Worked example

```quarry-example
id: physics-2/induction-and-ac-circuits/ac-reactance-and-phasors/example
title: The same two parts at two frequencies
q: A supply gives 12 V rms. First a coil of 40 mH is joined to it, then, in its place, a capacitor of 10 µF. Both have no resistance to speak of. Find each current at 60 Hz and at 600 Hz.
steps:
- do: At 60 Hz ω ≈ 377 rad/s, so X_{L} = 377 × 0.040 ≈ 15.1 Ω and X_{C} = [[1|377 × 10 × 10^{−6}]] ≈ 265 Ω.
  because: ω = 2πf, then X_{L} = ωL and X_{C} = [[1|ωC]].
- do: The coil draws [[12|15.1]] ≈ 0.80 A and the capacitor [[12|265]] ≈ 0.045 A.
  because: I = [[V|X]], with rms values throughout.
- do: At 600 Hz X_{L} ≈ 151 Ω and X_{C} ≈ 26.5 Ω.
  because: 'Ten times the frequency: ten times the coil''s ohms, a tenth of the capacitor''s.'
- do: The coil draws about 0.080 A and the capacitor about 0.45 A.
  because: I = [[V|X]] again. Ten times the ohms leave the coil a tenth of its current, and a tenth of the ohms gives the capacitor ten times its current.
a: |-
  At 60 Hz: coil 0.80 A, capacitor 0.045 A
  At 600 Hz: coil 0.080 A, capacitor 0.45 A
check: 'X_{L} × X_{C} = [[L|C]] at any frequency, because ω cancels. Here [[0.040|10 × 10^{−6}]] = 4,000, and 15.1 × 265 and 151 × 26.5 are both about 4,000. So the two currents multiply to [[12²|4,000]] = 0.036 each time: 0.80 × 0.045 and 0.080 × 0.45 both do.'
```

## The trap

Putting the frequency in hertz in the place of ω. A 40 mH coil at 60 Hz does not have 60 × 0.040 = 2.4 Ω. It has 2π × 60 × 0.040 ≈ 15 Ω. The missing 2π makes a coil's ohms about six times too small and a capacitor's about six times too large.

## Other ways to see it

```quarry-ways
- label: By the slope
  text: A coil's voltage follows the slope of the current. The current is steepest where it crosses 0, so the voltage peaks there, and at the current's peak the voltage is 0. Keep the current's peak and double the frequency, and every slope doubles. So does the voltage.
- label: By filling and emptying
  text: While current flows into a capacitor, its voltage climbs. It stops climbing when the current turns around. So the voltage peaks at the moment the current crosses 0, after the current's own peak. At twice the frequency there is half the time to fill, so the same current builds only half the voltage.
- label: As two dancers
  text: 'Two dancers do the same steps, but one is always a quarter of the dance behind. They are equally quick, and neither ever catches up. A shift in time is like that: the same wave, a little earlier or a little later.'
```

## Going further

```quarry-parts
- title: Turning arrows
  plain: Two voltages in one loop that peak at different moments cannot be added by their peaks. A picture does the work. Draw each voltage as an arrow whose length is its peak. Let it turn counterclockwise, once around in each cycle. The height of its tip above the axis is then the voltage at that moment, because the height of a turning arrow is a sine wave. Such an arrow is a **phasor**. In a circuit with one frequency all arrows turn together, so the angles between them stay as they are. Place them tip to tail. The heights add up, at every moment. So the arrow from the first tail to the last tip is the phasor of the total.
  facts:
  - Draw the current pointing right. The resistor's voltage points right too, the coil's points up, 90° ahead, and the capacitor's points down, 90° behind.
  - Up and down lie on one line. So the coil's and the capacitor's voltages subtract, and one of them can cancel part of the other.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 7.5
        - 0
        - "30"
      - - 7.5
        - 0
        - 7.5
        - -4
        - "16"
      - - 0
        - 0
        - 7.5
        - -4
        - "34"
      guides: []
      angle: []
    caption: The example below, in volts, drawn with 1 unit for 4 V. The current points right. The resistor's 30 V lies along it and the capacitor's 16 V points down. The total is 34 V, a little behind the current.
  example:
    id: physics-2/induction-and-ac-circuits/ac-reactance-and-phasors/parts/turning-arrows/example
    title: Thirty and sixteen
    q: A resistor and a capacitor carry the same alternating current, one after the other. The peak of the resistor's voltage is 30 V and the peak of the capacitor's is 16 V. What is the peak of the voltage across both together, and how far is it behind the current?
    steps:
    - do: Draw 30 to the right and 16 down from its tip.
      because: The resistor's voltage is in step with the current, and the capacitor's is 90° behind.
    - do: The total is √{30² + 16²} = √{1,156} = 34 V.
      because: The two arrows stand at a right angle, so Pythagoras gives the third side.
    - do: The angle has the tangent [[16|30]], so it is about 28°.
      because: Opposite side over adjacent side.
    a: "34 V, about 28° behind the current"
    check: 'At the moment the resistor''s voltage peaks, the capacitor''s is 0, so the total is 30 V. A total that is 30 V at one moment and 34 V at its peak makes sense: 34 × cos 28° ≈ 30.'
```

## Common mistakes

```quarry-counter
- wrong: A coil with a reactance of 100 Ω gets as warm as a resistor of 100 Ω with the same current.
  why: The coil's voltage and current are a quarter cycle apart, so it gives back in one quarter cycle what it took in the one before.
  right: Without an iron core, only resistance makes heat in a coil. Its wire warms by its resistance, not by the reactance.
- wrong: For a coil and a capacitor in series, peaks of 30 V and 16 V make a peak of 46 V.
  why: One voltage is a quarter cycle ahead of the current and the other a quarter cycle behind. So their arrows point opposite ways.
  right: They subtract. The peak of the two together is 14 V.
```

## Tips

- The word CIVIL helps. In a capacitor (C) the current I comes before the voltage V. In a coil (L) the voltage V comes before the current I.
- Test a formula at 0 Hz. A coil has to become a plain wire, 0 Ω, and a capacitor a cut, with no limit to its ohms.

## Reminders

```quarry-remind
- skill: Inductors, RL, and LC circuits
  text: In every loop the coil's voltage is L[[dI|dt]] and the capacitor's is [[q|C]], with I = [[dq|dt]]. Nothing in these two rules changes when the source swings.
- skill: Derivatives of sine and cosine
  text: The slope of sin ωt is ω cos ωt, and the slope of cos ωt is −ω sin ωt.
```

## Practice ladder

```quarry-ladder
- id: physics-2/induction-and-ac-circuits/ac-reactance-and-phasors/ladder/rung-1-ohms-of-a-coil
  title: 'Rung 1: ohms of a coil'
  q: What is the reactance of a 3.0 mH coil at 1,000 Hz? At what frequency is it 5.0 Ω?
  steps:
  - do: X_{L} = 2π × 1,000 × 0.0030 ≈ 19 Ω.
    because: X_{L} = 2πfL.
  - do: f = [[5.0|2π × 0.0030]] ≈ 265 Hz.
    because: Solve X_{L} = 2πfL for f.
  a: |-
    About 19 Ω
    About 265 Hz
  check: 'Reactance and frequency go in step: [[5.0|18.85]] ≈ 0.265, and 0.265 × 1,000 = 265.'
- id: physics-2/induction-and-ac-circuits/ac-reactance-and-phasors/ladder/rung-2-find-the-capacitor
  title: 'Rung 2: find the capacitor'
  q: At 2,500 Hz a capacitor has a reactance of 8.0 Ω. What is its capacitance? What is its reactance at 5,000 Hz?
  steps:
  - do: C = [[1|2πfX_{C}]] = [[1|2π × 2,500 × 8.0]] ≈ 8.0 × 10^{−6} F.
    because: In X_{C} = [[1|2πfC]] the reactance and the capacitance can trade places.
  - do: At 5,000 Hz X_{C} = 4.0 Ω.
    because: Twice the frequency, half the reactance.
  a: |-
    About 8.0 µF
    4.0 Ω
  check: "2π × 5,000 × 7.96 × 10^{−6} ≈ 0.25, and [[1|0.25]] = 4.0."
- id: physics-2/induction-and-ac-circuits/ac-reactance-and-phasors/ladder/rung-3-sort-the-notes
  title: 'Rung 3: sort the notes'
  q: An 8.0 µF capacitor sits in the wire to the small speaker of a loudspeaker box. The speaker itself has about 8 Ω. Find the capacitor's reactance for a note of 200 Hz and for one of 10,000 Hz. Which notes reach the small speaker?
  steps:
  - do: At 200 Hz X_{C} = [[1|2π × 200 × 8.0 × 10^{−6}]] ≈ 99 Ω.
    because: That is much more than the speaker's 8 Ω, so the capacitor sets the current, and the current is small.
  - do: At 10,000 Hz X_{C} ≈ 2.0 Ω.
    because: Fifty times the frequency, a fiftieth of the reactance. Now the capacitor hardly matters. A coil in the wire to the large speaker does the reverse and passes the low notes.
  a: |-
    About 99 Ω and 2.0 Ω
    The high notes
  check: Treat the speaker as a resistor of 8 Ω and add the voltages as arrows at a right angle. At 200 Hz it gets [[8|√{8² + 99²}]] ≈ 0.08 of the voltage, and at 10,000 Hz [[8|√{8² + 2.0²}]] ≈ 0.97 of it.
- id: physics-2/induction-and-ac-circuits/ac-reactance-and-phasors/ladder/rung-4-a-current-that-heats-nothing
  title: 'Rung 4: a current that heats nothing'
  q: A coil of 0.20 H, whose resistance is small enough to leave out, is joined to a source of 12 V rms at 60 Hz. Find its rms current, the most energy it holds at any moment, and its average power.
  steps:
  - do: X_{L} = 2π × 60 × 0.20 ≈ 75.4 Ω, and I_{rms} = [[12|75.4]] ≈ 0.16 A.
    because: I = [[V|X]] with rms values.
  - do: I_{0} = 0.159 × 1.414 ≈ 0.225 A, and the energy at the peak is [[1|2]] × 0.20 × 0.225² ≈ 5.1 × 10^{−3} J.
    because: The energy [[1|2]]LI² at one moment needs the current at that moment.
  - do: The average power is 0.
    because: The coil takes in 5.1 mJ during one quarter cycle and gives it back during the next. A resistor of 75.4 Ω would draw the same current and take about 1.9 W.
  a: |-
    About 0.16 A
    About 5.1 mJ
    0 W
  check: 'A peak is √{2} times the rms value, so [[1|2]]LI_{0}² is also LI_{rms}² = 0.20 × 0.159² ≈ 5.1 × 10^{−3} J. In each cycle the coil takes that in twice and gives it back twice, so nothing is left over: 0 W.'
- id: physics-2/induction-and-ac-circuits/ac-reactance-and-phasors/ladder/rung-5-where-the-two-are-equal
  title: 'Rung 5: where the two are equal'
  q: At what frequency do a coil of 25 mH and a capacitor of 0.10 µF have the same reactance, and how large is it?
  steps:
  - do: ωL = [[1|ωC]], so ω² = [[1|LC]] = [[1|0.025 × 1.0 × 10^{−7}]] = 4.0 × 10^{8}, and ω = 2.0 × 10^{4} rad/s.
    because: One grows with ω and the other shrinks, so they meet once.
  - do: f = [[2.0 × 10^{4}|2π]] ≈ 3,200 Hz.
    because: ω = 2πf.
  - do: X_{L} = 2.0 × 10^{4} × 0.025 = 500 Ω.
    because: Either formula gives it.
  a: |-
    About 3,200 Hz
    500 Ω
  check: X_{C} = [[1|2.0 × 10^{4} × 1.0 × 10^{−7}]] = [[1|0.0020]] = 500 Ω. And √{[[L|C]]} = √{250,000} = 500.
```

## Flash cards

```quarry-flash
- id: physics-2/induction-and-ac-circuits/ac-reactance-and-phasors/flash/in-a-coil-which-peaks-first
  q: 'In a coil, which peaks first: the voltage or the current?'
  a: The voltage, a quarter of a cycle before the current.
- id: physics-2/induction-and-ac-circuits/ac-reactance-and-phasors/flash/the-frequency-doubles-what-happens-to
  q: The frequency doubles. What happens to the reactance of a coil and to that of a capacitor?
  a: The coil's doubles and the capacitor's halves.
- id: physics-2/induction-and-ac-circuits/ac-reactance-and-phasors/flash/why-does-a-coil-without-resistance
  q: Why does a coil without resistance take no power on average?
  a: It gives back in one quarter cycle the energy it took in the one before.
```
