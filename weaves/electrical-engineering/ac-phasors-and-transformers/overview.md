---
id: "80640f3e-719f-5108-9f53-808d77b90e1e"
slug: overview
title: AC phasors and transformers
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/ac-phasors-and-transformers
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - sinusoids-and-complex-phasors
  - impedance-and-ac-steady-state
  - rms-and-ac-power-factor
  - complex-power-and-power-factor-correction
  - mutual-inductance-and-the-dot-convention
  - coupled-inductors-and-transformers
  - impedance-reflection-and-matching
---

# AC phasors and transformers

## The story

This unit covers circuits driven by one steady sinusoid. It packs the peak and the timing of each voltage and current into one complex number, a phasor, and gives every resistor, coil and capacitor an impedance, so that the methods of DC analysis solve AC circuits. It then measures AC by its heating with RMS values, sorts power into real, reactive and apparent power, and corrects a lagging power factor with a capacitor. The last three lessons put two coils side by side: mutual inductance and the dot convention, transformers, and the impedance a source sees through one.

## In picture-book words

```quarry-eli5
text: |-
  Push a child's swing in a steady rhythm. After a while it settles: it moves in your rhythm, and only two things about it are its own. One is how far it swings. The other is how late it runs behind your push.

  A circuit of resistors, coils and capacitors fed by a steady alternating voltage settles in the same way, once its own motion has died out. Every voltage and current in it moves in the source's rhythm, so two numbers describe each one: how big and how late. Draw them as one arrow, with its length for how big and its direction for how late. That arrow is a **phasor**, and adding arrows takes the place of calculus.

  Now hang two swings from one loose rope. Move the first and the second begins to stir, although nobody touched it. Two coils that share a magnetic field do the same with voltage. Together they are a **transformer**, which trades voltage for current.
visual:
  kind: vector_plane
  params:
    arrows:
    - - 0
      - 0
      - 6
      - 0
      - push
    - - 0
      - 0
      - 4
      - -1.5
      - swing
    guides: []
    angle: []
  caption: Two arrows for one rhythm. The swing's arrow is shorter than the push's, and it is turned clockwise because the swing runs late.
```

## The plan

```quarry-plan
know:
- V_{m} cos(ωt + φ) has the phasor V_{m} ∠ φ, and only phasors of one ω may be added.
- Z is R for a resistor, jωL for a coil and [[1|jωC]] for a capacitor.
- A sinusoid's RMS value is its peak divided by √{2}.
- P = V_{rms}I_{rms} cos θ, and cos θ is the power factor.
- In an ideal transformer voltage goes with the turns and current goes the other way.
rebuild:
- The three impedances. Rebuild them by putting jω in place of [[d|dt]] in v = L[[di|dt]] and i = C[[dv|dt]].
- The conjugate in S = VI^{*}. Rebuild it from the need for the difference of the two angles.
- The square in reflected impedance. Rebuild it by dividing V_{1} by I_{1}.
sheet:
- A sin(ωt + θ) = A cos(ωt + θ − 90°).
- S = VI^{*} = P + jQ with RMS phasors; a coil has Q > 0.
- M = k√{L_{1}L_{2}}; in series, L_{1} + L_{2} ± 2M.
- Z_{in} = ([[N_{1}|N_{2}]])²Z_{L} for an ideal transformer, and Z_{11} + [[ω²M²|Z_{22}]] for loose coils.
- 'Most power: the load is Z_{th}^{*}, and P = [[V_{th}²|4R_{th}]] with V_{th} as an RMS value.'
devices:
- 'ELI the ICE man: voltage E before I in L, I before E in C.'
- 'RMS from right to left: square, mean, root.'
- 'Into the dot and growing: plus at the other dot.'
```

## Refreshers

```quarry-refresh
id: electrical-engineering/ac-phasors-and-transformers/refresh/rectangular-and-polar-complex-numbers
title: Rectangular and polar complex numbers
plain: 'Electrical engineers write the imaginary unit as j, with j² = −1, because i already means current. A complex number has two forms. The rectangular form a + jb says how far right and how far up. The polar form r ∠ θ, read "r at the angle θ", says how long the arrow is and which way it points. They are linked by a = r cos θ and b = r sin θ. Add and subtract in rectangular form. Multiply and divide in polar form: sizes multiply or divide, and angles add or subtract.'
why: Rectangular parts add because steps to the right add to steps to the right, and steps up to steps up. Polar sizes multiply because r ∠ θ = re^{jθ}, and multiplying exponentials adds their exponents.
steps:
- 'The problem: write 5 + j12 in polar form, then divide 26 ∠ 10° by it.'
- The size is √{5² + 12²} = 13, by the Pythagorean theorem.
- The angle is arctan([[12|5]]) ≈ 67.4°. The real part is positive, so this angle stands. For a negative real part, add 180°, because arctan alone points to the right half of the plane.
- 'Divide: 26 ÷ 13 = 2 and 10° − 67.4° = −57.4°, so the answer is about 2 ∠ −57.4°.'
- 'Check by multiplying back: 2 · 13 = 26 and −57.4° + 67.4° = 10°.'
tryit:
- id: electrical-engineering/ac-phasors-and-transformers/refresh/rectangular-and-polar-complex-numbers/try/a-negative-real-part
  q: An arrow points 8 to the left and 15 up. Write it as a complex number, then in polar form.
  a: −8 + j15, which is about 17 ∠ 118.1°. The size is √{64 + 225} = 17. arctan([[15|−8]]) ≈ −61.9°, and the real part is negative, so add 180°.
- id: electrical-engineering/ac-phasors-and-transformers/refresh/rectangular-and-polar-complex-numbers/try/multiply-in-polar-form
  q: Multiply 6 ∠ 75° by 0.5 ∠ −20°.
  a: "3 ∠ 55°, because 6 · 0.5 = 3 and 75° − 20° = 55°."
- id: electrical-engineering/ac-phasors-and-transformers/refresh/rectangular-and-polar-complex-numbers/try/one-over-j
  q: Write the reciprocal of j5 in the form a + jb.
  a: "0 − j0.2. Multiply top and bottom by −j: the bottom becomes 5 and the top −j."
counter:
- wrong: "3 ∠ 0° + 4 ∠ 90° = 7 ∠ 90°."
  why: The first arrow points right and the second points up. Sizes add only when the arrows point the same way.
  right: "3 + j4 ≈ 5 ∠ 53.1°."
tips:
- Multiplying by j turns an arrow 90° counterclockwise. Dividing by j turns it 90° clockwise.
- Sketch the arrow before you trust an angle from a calculator.
visual:
  kind: vector_plane
  params:
    arrows:
    - - 0
      - 0
      - 5
      - 0
      - "5"
    - - 5
      - 0
      - 5
      - 12
      - "12"
    - - 0
      - 0
      - 5
      - 12
      - "13"
    guides: []
    angle: []
  caption: "5 + j12 as an arrow: 5 to the right, 12 up, 13 long, turned about 67.4° from the horizontal axis."
```

```quarry-refresh
id: electrical-engineering/ac-phasors-and-transformers/refresh/the-peak-the-period-and-the-phase-of-a-wave
title: The peak, the period and the phase of a wave
plain: 'The wave V_{m} cos(ωt + φ) swings between V_{m} and −V_{m}, and V_{m} is its peak. Its frequency f counts the cycles in one second, in hertz. Its period T = [[1|f]] is the time of one cycle. One cycle is a full turn of 2π radians, so ω = 2πf radians in each second. The phase φ says how early the wave peaks, as part of a turn: 90° is a quarter of a cycle.'
why: 'A cosine peaks when the angle inside it is 0. With φ = +30° the inside is already 30° at t = 0, so the wave peaked earlier: it leads. With φ = −30° the inside has 30° to go, so the wave peaks later: it lags.'
steps:
- 'The problem: read 9 cos(800πt − 45°) V and find when it first peaks after t = 0.'
- The peak is 9 V, the number in front.
- ω = 800π rad/s, so f = 800π ÷ 2π = 400 Hz and T = 1 ÷ 400 s = 2.5 ms.
- The phase is −45°, an eighth of a turn late. An eighth of 2.5 ms is 0.3125 ms, and there the wave peaks.
- 'Check: at t = 0.0003125 s, 800πt is 0.25π radians, which is 45°. The inside is 45° − 45° = 0, a peak.'
tryit:
- id: electrical-engineering/ac-phasors-and-transformers/refresh/the-peak-the-period-and-the-phase-of-a-wave/try/period-and-angular-frequency
  q: A wave has f = 2.5 kHz. Find its period and its ω.
  a: T = 1 ÷ 2,500 s = 0.4 ms and ω = 2π · 2,500 = 5,000π ≈ 15,700 rad/s.
- id: electrical-engineering/ac-phasors-and-transformers/refresh/the-peak-the-period-and-the-phase-of-a-wave/try/which-peaks-first
  q: Which wave peaks first, cos(ωt + 20°) or cos(ωt − 30°), and by what part of a cycle?
  a: The first, by 50°. That is [[50|360]] ≈ 0.139 of a cycle.
counter:
- wrong: At ωt = 2, the inside of cos(ωt + 30°) is 32.
  why: ωt comes out in radians and the phase is written in degrees. The two must be in one unit before you add them.
  right: "2 radians is about 114.6°, so the inside is about 144.6°."
tips:
- ω is in radians per second and f in cycles per second. ω is always the larger number, 2π times f.
visual:
  kind: graph
  params:
    fn: cos
    A: 9
    w: 1
    phi: 0.7854
    B: 0
    xr:
    - -0.5
    - 7.6
    yr:
    - -11
    - 11
    compare:
      fn: cos
      A: 9
      w: 1
      phi: 0
      B: 0
    points:
    - - 0.7854
      - 9
      - "45° late"
  caption: The horizontal axis is ωt in radians. The solid wave 9 cos(ωt − 45°) peaks an eighth of a turn after the dashed wave 9 cos(ωt).
```

## Vocabulary

```quarry-vocab
- id: electrical-engineering/ac-phasors-and-transformers/term/phasor
  term: phasor
  plain: A complex number that holds the peak and the phase of a sinusoid whose frequency is known.
  like: A photograph of a turning arrow, taken at t = 0.
  example: "12 cos(300t − 20°) V has the phasor 12 ∠ −20° V."
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 8
        - 0
        - V₁
      - - 0
        - 0
        - 6.93
        - 4
        - V₂
      guides: []
      angle:
      - - 0
        - 1
        - φ
    caption: Two phasors of size 8. V₂ = 8 ∠ 30° leads V₁ = 8 ∠ 0° by φ = 30°.
- id: electrical-engineering/ac-phasors-and-transformers/term/sinusoidal-steady-state
  term: sinusoidal steady state
  plain: 'What is left in a linear circuit, such as one of fixed resistors, coils and capacitors, when one sinusoid feeds it and the switching-on effects have died out: every voltage and current is a sinusoid at the source''s frequency.'
  like: A swing that has settled into the rhythm of the pushes.
  example: A 60 Hz source leaves every voltage in such a circuit at 60 Hz.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Switch on
        - two motions mix
      - - Wait
        - one dies out
      - - Steady state
        - only ω is left
    caption: The circuit's own motion fades, and the source's ω remains.
- id: electrical-engineering/ac-phasors-and-transformers/term/impedance
  term: impedance
  plain: The ratio of a part's voltage phasor to its current phasor, in ohms. Its size is volts per ampere, and its angle is how far the current lags.
  like: Resistance with a sense of timing.
  example: At ω = 1,000 rad/s, 6 Ω in series with 8 mH has Z = 6 + j8 Ω.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 6
        - 0
        - "6"
      - - 6
        - 0
        - 6
        - 8
        - "8"
      - - 0
        - 0
        - 6
        - 8
        - Z
      guides: []
      angle:
      - - 0
        - 2
        - θ
    caption: 'Z = 6 + j8 Ω: 6 Ω of resistance along, 8 Ω of reactance up, 10 Ω in size.'
- id: electrical-engineering/ac-phasors-and-transformers/term/reactance
  term: reactance
  plain: 'The imaginary part X of an impedance, in ohms: ωL for a coil and −[[1|ωC]] for a capacitor.'
  like: 'A spring: it pushes back and returns the energy you put in.'
  example: A 5 μF capacitor at ω = 10,000 rad/s has X = −20 Ω.
  visual:
    kind: note
    params:
      lines:
      - Z = R + jX
      - 'Coil: X = ωL'
      - 'Capacitor: X = −[[1|ωC]]'
    caption: A coil's reactance is positive and a capacitor's is negative, so the two can cancel.
- id: electrical-engineering/ac-phasors-and-transformers/term/rms-value
  term: RMS value
  plain: The steady DC value that heats a resistor as much, on average, as the changing voltage or current does.
  like: The steady heater that warms a room as much as one that keeps switching.
  example: A sinusoid with a peak of 10 V has an RMS value of about 7.07 V.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Square
        - v²
      - - Mean
        - average of v²
      - - Root
        - √ of the mean
    caption: The three steps, in the order you do them. The name lists them backward.
- id: electrical-engineering/ac-phasors-and-transformers/term/power-factor
  term: power factor
  plain: The average power a load takes, divided by its RMS volts times its RMS amperes. For sinusoids it is cos θ, lagging or leading with the current.
  like: The share of a delivery that is kept and not sent back.
  example: A load that takes 40 W and 50 VA has a power factor of 0.8.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Real power
        - "40 W"
      - - Divide by
        - "50 VA"
      - - Power factor
        - "0.8"
    caption: 'Of 50 VA, 40 W is delivered: 40 ÷ 50 = 0.8.'
- id: electrical-engineering/ac-phasors-and-transformers/term/complex-power
  term: complex power
  plain: 'The RMS voltage phasor times the conjugate of the RMS current phasor: S = P + jQ, with real power P and reactive power Q.'
  like: 'One receipt with two lines: energy used, and energy lent and returned.'
  example: V = 10 ∠ 0° V and I = 3 ∠ −90° A give S = j30 VA, all of it reactive.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 4
        - 0
        - P
      - - 4
        - 0
        - 4
        - -3
        - Q
      - - 0
        - 0
        - 4
        - -3
        - S
      guides: []
      angle:
      - - 0
        - 2
        - θ
    caption: 'S = 4 − j3 VA, a load that acts like a capacitor: 4 W of real power, −3 var of reactive power, 5 VA in size.'
- id: electrical-engineering/ac-phasors-and-transformers/term/reactive-power
  term: reactive power
  plain: The amount Q of the energy traffic between a source and a coil or capacitor, in var, positive for a coil and negative for a capacitor. On average it delivers nothing.
  like: 'A library book: borrowed, returned, borrowed again.'
  example: A pure coil with 6 V RMS and 2 A RMS takes 0 W and 12 var.
  visual:
    kind: value_rows
    params:
      headings:
      - Part
      - P
      - Q
      rows:
      - - Resistor
        - above 0
        - "0"
      - - Coil
        - "0"
        - above 0
      - - Capacitor
        - "0"
        - below 0
      focus:
      - 2
      - 3
    caption: A resistor uses energy. An ideal coil or capacitor only borrows it and returns it.
- id: electrical-engineering/ac-phasors-and-transformers/term/mutual-inductance
  term: mutual inductance
  plain: 'The number M, in henries: the volts that a neighboring coil adds on this one for each ampere per second of change in the neighbor''s current.'
  like: 'Two swings on one rope: move one and the other stirs.'
  example: With M = 3 mH, a current changing at 1,000 A/s puts 3 V on the neighbor.
  visual:
    kind: machine
    params:
      input: "1,000 A/s"
      rule: times 3 mH
      output: "3 V"
    caption: The slope of one coil's current goes in, and the voltage it adds on the other coil comes out.
- id: electrical-engineering/ac-phasors-and-transformers/term/coupling-coefficient
  term: coupling coefficient
  plain: The number k, from 0 to 1, that says what share of the largest possible mutual inductance √{L_{1}L_{2}} two coils have.
  like: How much of one person's voice reaches another.
  example: Coils of 2 mH and 8 mH with M = 3 mH have k = 3 ÷ 4 = 0.75.
  visual:
    kind: note
    params:
      lines:
      - 'k = 0: no voltage on each other'
      - 'k = 1: all of the field is shared'
      - M = k√{L_{1}L_{2}}
    caption: Move two coils apart and k falls. Wind them on one iron ring and k comes close to 1.
- id: electrical-engineering/ac-phasors-and-transformers/term/dot-convention
  term: dot convention
  plain: The agreement that a growing current into one coil's dotted end adds a voltage on the other coil with its + at the dotted end.
  like: Matching paint marks on two gears that turn together.
  example: A growing current into the plain end adds a voltage with its + at the other coil's plain end.
  visual:
    kind: value_rows
    params:
      headings:
      - Current into
      - Other coil +
      rows:
      - - dot, growing
        - dotted end
      - - dot, falling
        - plain end
      - - plain, growing
        - plain end
      - - plain, falling
        - dotted end
      focus:
      - 1
    caption: The + end of the voltage that one coil's current adds on the other. Row 1 is the convention. Each change, of the end or of the direction, swaps the positive end.
- id: electrical-engineering/ac-phasors-and-transformers/term/ideal-transformer
  term: ideal transformer
  plain: Two perfectly coupled coils that lose no energy and need no current to magnetize their iron. Their voltages go with their turns and their currents go the other way, so power in equals power out.
  like: A pair of gears without friction.
  example: "100 turns at 12 V RMS and a coil of 25 turns: 3 V RMS, with four times the current."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Primary
        - "100 turns, 12 V"
      - - Each turn
        - "0.12 V"
      - - Secondary
        - "25 turns, 3 V"
    caption: Every turn has the same voltage, so a quarter of the turns has a quarter of the voltage.
- id: electrical-engineering/ac-phasors-and-transformers/term/reflected-impedance
  term: reflected impedance
  plain: What a load looks like from the other side of a transformer. For an ideal one, it is the load times the square of the turns ratio.
  like: How heavy a load feels from your end of a lever.
  example: "4 Ω behind a 5 : 1 ideal transformer looks like 5² · 4 = 100 Ω."
  visual:
    kind: machine
    params:
      input: "4 Ω"
      rule: times 5²
      output: "100 Ω"
    caption: Seen from the side with five times the turns, 4 Ω looks like 100 Ω.
```
