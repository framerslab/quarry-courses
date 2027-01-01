---
id: "478b7da8-37d9-534d-bcad-c781b9f8edfa"
slug: sinusoids-and-complex-phasors
title: Sinusoids and complex phasors
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/ac-phasors-and-transformers/sinusoids-and-complex-phasors
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Sinusoids and complex phasors

## In plain words

One arrow can stand for a whole wave: its length says how high the wave goes, and its direction says when it peaks. To see how, hold a stick by one end and turn it counterclockwise at a steady rate, under a lamp high above. The shadow of its tip slides right and left. That smooth motion is a **sinusoid**. Feed a circuit of resistors, coils and capacitors one sinusoid and let it settle: every voltage and current in it moves this way at the same rate, so you can set the rate aside. What is left is a length and a starting angle, and one complex number holds both: the **phasor**. The voltage 8 cos(ωt + 30°) V has the phasor 8 ∠ 30° V.

## Picture

```quarry-visual
kind: graph
params:
  fn: cos
  A: 8
  w: 1
  phi: -0.5236
  B: 0
  xr:
  - -1.2
  - 6.9
  yr:
  - -10
  - 10
  compare:
    fn: cos
    A: 8
    w: 1
    phi: 0
    B: 0
  points:
  - - -0.5236
    - 8
    - "30° early"
caption: The horizontal axis is ωt. The solid wave 8 cos(ωt + 30°) peaks 30° before the dashed wave 8 cos(ωt). The phasor 8 ∠ 30° records the 8 and the 30°.
```

![The graph of y = 8 cos(x + 0.5236) for x from −1.2 to 6.9, solid, beside y = 8 cos x, dashed.](./assets/diagrams/sinusoids-and-complex-phasors-picture-1.svg)

## Why it works

Euler's formula says e^{jx} = cos x + j sin x, so V_{m} cos(ωt + φ) is the real part of V_{m}e^{jφ} times e^{jωt}. The factor e^{jωt} does the turning, and it is the same for every voltage and current in the circuit. Adding sinusoids, or multiplying them by real numbers, leaves that factor alone. So you may set it aside, work with the numbers V_{m}e^{jφ}, and put it back at the end. A time derivative brings a factor jω down from e^{jωt}, which is how calculus turns into multiplication.

## The rule

A sinusoid is a cosine wave of time, fixed by a peak, a frequency and a phase. With cosine as the reference, v(t) = V_{m} cos(ωt + φ) has the phasor V = V_{m} ∠ φ = V_{m}e^{jφ}, where V_{m} is the peak and φ the phase. Turn a sine into a cosine first: A sin(ωt + θ) = A cos(ωt + θ − 90°). For sinusoids of one frequency ω, a sum of sinusoids has the sum of their phasors, and [[dv|dt]] has the phasor jωV.

## How to do it

1. Check that every sinusoid has the same ω. Different frequencies are never added as phasors.
2. Turn each sine into a cosine by taking 90° from its angle. Turn a minus sign in front into 180° more or less.
3. Write each phasor as peak ∠ angle.
4. To add, change each one to a + jb with a = V_{m} cos φ and b = V_{m} sin φ, then add the parts.
5. Change the sum back to a length and an angle, and write it as a cosine with ωt in it.

## Worked example

```quarry-example
id: electrical-engineering/ac-phasors-and-transformers/sinusoids-and-complex-phasors/example
title: Two guitar pickups in series
q: 'Two guitar pickups are joined in series, so their voltages add: v_{1}(t) = 2 cos(250t) mV and v_{2}(t) = 6√{2} sin(250t + 45°) mV. Write the total voltage as one cosine.'
steps:
- do: 'v_{2} is a sine, so take 90° from its angle: v_{2}(t) = 6√{2} cos(250t − 45°) mV.'
  because: Every phasor is read from a cosine. Both voltages have ω = 250 rad/s, so they may be added as phasors.
- do: The phasors are V_{1} = 2 ∠ 0° = 2 and V_{2} = 6√{2} ∠ −45° = 6 − j6, in mV.
  because: "6√{2} cos 45° = 6 and 6√{2} sin 45° = 6. The angle is −45°, whose sine is negative, so the imaginary part is −6."
- do: 'Add them: V = (2 + 6) − j6 = 8 − j6 mV.'
  because: Real parts add to real parts and imaginary parts to imaginary parts.
- do: Its length is √{8² + 6²} = 10 and its angle is −arctan([[6|8]]) ≈ −36.9°, so v(t) = 10 cos(250t − 36.9°) mV.
  because: The real part is positive, so the angle from arctan needs no change of quadrant.
a: v(t) ≈ 10 cos(250t − 36.9°) mV
check: At t = 0 the pickups give 2 + 6√{2} sin 45° = 8 mV, and 10 cos(−36.9°) ≈ 8 mV. A quarter cycle later, at 250t = 90°, they give 0 + 6√{2} sin 135° = 6 mV, and 10 cos(53.1°) ≈ 6 mV.
visual:
  kind: vector_plane
  params:
    arrows:
    - - 0
      - 0
      - 8
      - 0
      - "2 + 6"
    - - 8
      - 0
      - 8
      - -6
      - −j6
    - - 0
      - 0
      - 8
      - -6
      - V
    guides: []
    angle:
    - - 0
      - 2
      - φ
  caption: One square is 1 mV. The real parts 2 and 6 go to the right and the imaginary part −6 goes down. V is 10 mV long, at φ ≈ −36.9°.
```

## The trap

Reading the angle straight off a sine. The phasor of 10 sin(ωt) is 10 ∠ −90°, not 10 ∠ 0°, because the reference is the cosine. One sine read as a cosine turns its arrow a quarter turn, and every sum that uses it comes out wrong.

## Other ways to see it

```quarry-ways
- label: As arrows that add
  text: 'Draw each phasor as an arrow from the origin, as long as the peak and turned by the starting angle. To add 5 cos(ωt) and 4 cos(ωt + 60°), put the second arrow''s tail at the first one''s head. The arrow that closes the triangle is the phasor of the sum: about 7.81 long, at about 26.3°. Both arrows turn at the same rate, so the triangle keeps its shape as it turns.'
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 5
        - 0
        - V₁
      - - 5
        - 0
        - 7
        - 3.46
        - V₂
      - - 0
        - 0
        - 7
        - 3.46
        - sum
      guides: []
      angle:
      - - 0
        - 2
        - φ
    caption: 'V₁ = 5 ∠ 0° and V₂ = 4 ∠ 60°, tip to tail: the sum is about 7.81 ∠ 26.3°.'
- label: As a snapshot
  text: Photograph every turning arrow at t = 0. The photograph does not move, and it tells you the whole story as long as you know that every arrow turns ω radians in each second. Write ω beside it. To get a voltage back, let the arrow turn again and read its shadow on the horizontal axis.
- label: With small numbers
  text: cos(ωt) has the phasor 1. sin(ωt) peaks a quarter turn later, so its phasor is 1 ∠ −90° = −j. Then 3 cos(ωt) − 4 sin(ωt) has the phasor 3 − 4(−j) = 3 + j4 ≈ 5 ∠ 53.1°. The two waves are one wave, about 5 cos(ωt + 53.1°).
```

## Common mistakes

```quarry-counter
- wrong: "5 cos(ωt) + 5 cos(ωt + 90°) has a peak of 10."
  why: The two waves peak at different moments, so their peaks never add. Their arrows are at right angles.
  right: The phasors add to 5 + j5 ≈ 7.07 ∠ 45°, so the peak is about 7.07.
- wrong: cos(100t) and cos(200t) both have the phasor 1, so their sum has the phasor 2.
  why: The second arrow turns twice as fast as the first, so the angle between them keeps changing and no single arrow is their sum.
  right: 'Work with each frequency on its own, and add the results as functions of time: cos(100t) + cos(200t).'
```

## Tips

- Write ω in the corner of the page. The phasor does not carry it, and you need it to write the answer.
- When two angles are less than half a turn apart, the larger one peaks first: a wave at 30° leads a wave at 0°, and a wave at −30° lags it.
- Check any sum at t = 0: the value of the wave there is the real part of its phasor.

## Reminders

```quarry-remind
- skill: Second-order RLC and resonance
  text: 'An underdamped circuit rings at a frequency of its own when it is disturbed, and resistance makes that ringing die out. A phasor describes what is left: a sinusoid at the source''s ω.'
- skill: The derivative of a cosine
  text: 'The derivative of cos(ωt) is −ω sin(ωt) = ω cos(ωt + 90°): ω times as tall and a quarter turn earlier, which is what multiplying by jω does.'
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/ac-phasors-and-transformers/sinusoids-and-complex-phasors/ladder/rung-1-read-the-phasor
  title: 'Rung 1: read the phasor'
  q: Write the phasor of i(t) = 0.6 cos(70t − 25°) A, and say what the phasor leaves out.
  steps:
  - do: It is a cosine with a plus sign in front, so read the peak, 0.6 A, and the phase, −25°.
    because: A phasor holds exactly those two numbers.
  - do: 'I = 0.6 ∠ −25° A. The frequency, 70 rad/s, is left out: write it beside your work.'
    because: Every voltage and current in the circuit shares ω, so it is kept once and not in each phasor.
  a: I = 0.6 ∠ −25° A; it leaves out ω = 70 rad/s
  check: At t = 0 the current is 0.6 cos(−25°) ≈ 0.544 A, which is the real part of the phasor. It peaks when 70t is 25°, after t = 0, and a late wave has a negative angle.
- id: electrical-engineering/ac-phasors-and-transformers/sinusoids-and-complex-phasors/ladder/rung-2-a-sine-with-a-minus-sign
  title: 'Rung 2: a sine with a minus sign'
  q: Find the phasor of v(t) = −14 sin(60t + 20°) mV.
  steps:
  - do: 'Turn the sine into a cosine: −14 sin(60t + 20°) = −14 cos(60t − 70°).'
    because: "20° − 90° = −70°."
  - do: 'Take in the minus sign: −14 cos(60t − 70°) = 14 cos(60t + 110°).'
    because: 'A minus sign points the arrow the opposite way, which is a half turn: −70° + 180° = 110°.'
  a: V = 14 ∠ 110° mV
  check: At t = 0, −14 sin 20° ≈ −4.79 mV and 14 cos 110° ≈ −4.79 mV. When 60t = 90°, −14 sin 110° ≈ −13.2 mV and 14 cos 200° ≈ −13.2 mV.
- id: electrical-engineering/ac-phasors-and-transformers/sinusoids-and-complex-phasors/ladder/rung-3-equal-waves-out-of-step
  title: 'Rung 3: equal waves out of step'
  q: Two microphones each pick up a hum with a peak of 6 mV, one 120° ahead of the other. Write the sum of 6 cos(ωt) and 6 cos(ωt + 120°) as one cosine, in mV.
  steps:
  - do: The phasors are 6 and 6 ∠ 120° = −3 + j3√{3}.
    because: "6 cos 120° = −3 and 6 sin 120° = 3√{3} ≈ 5.196."
  - do: The sum is 3 + j3√{3}, with length √{9 + 27} = 6.
    because: Add the parts, then use the Pythagorean theorem.
  - do: Its angle is arctan(√{3}) = 60°, so the sum is 6 cos(ωt + 60°) mV.
    because: '[[3√{3}|3]] = √{3}, and both parts are positive.'
  a: "6 cos(ωt + 60°) mV"
  check: Two arrows of length 6 at 0° and 120° form two sides of a rhombus made of two equilateral triangles. Its diagonal is 6 long and lies halfway between them, at 60°.
- id: electrical-engineering/ac-phasors-and-transformers/sinusoids-and-complex-phasors/ladder/rung-4-with-a-derivative
  title: 'Rung 4: with a derivative'
  q: Let v(t) = 2 cos(500t + 30°), in volts. Write [[dv|dt]] + 500v as one cosine, in volts per second.
  steps:
  - do: The phasor of v is V = 2 ∠ 30°. The derivative has the phasor j500V, so the sum has the phasor (j500 + 500)V.
    because: Differentiating multiplies a phasor by jω, and here ω = 500.
  - do: "500 + j500 = 500√{2} ∠ 45°."
    because: Equal real and imaginary parts, both positive, make an angle of 45°.
  - do: 'Multiply: 500√{2} ∠ 45° times 2 ∠ 30° is 1,000√{2} ∠ 75°.'
    because: Lengths multiply and angles add.
  a: "1,000√{2} cos(500t + 75°) ≈ 1,414 cos(500t + 75°)"
  check: At t = 0 the derivative is −1,000 sin 30° = −500 and 500v is 1,000 cos 30° ≈ 866, which add to about 366. And 1,000√{2} cos 75° ≈ 366. When 500t = 90°, −866 and −500 add to −1,366, and 1,000√{2} cos 165° ≈ −1,366.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/ac-phasors-and-transformers/sinusoids-and-complex-phasors/flash/the-phasor-of-6-cos-t
  q: The phasor of 6 cos(ωt − 40°) V?
  a: "6 ∠ −40° V: the peak and the phase of the cosine."
- id: electrical-engineering/ac-phasors-and-transformers/sinusoids-and-complex-phasors/flash/the-phasor-of-3-sin-t
  q: The phasor of 3 sin(ωt + 10°) A?
  a: "3 ∠ −80° A, because a sine is a cosine with 90° taken from its angle."
- id: electrical-engineering/ac-phasors-and-transformers/sinusoids-and-complex-phasors/flash/what-does-a-time-derivative-do
  q: What does a time derivative do to a phasor?
  a: 'It multiplies the phasor by jω: ω times as long, and turned 90° ahead.'
- id: electrical-engineering/ac-phasors-and-transformers/sinusoids-and-complex-phasors/flash/sinusoid
  q: Sinusoid is what?
  a: A sinusoid is a cosine wave of time, fixed by a peak, a frequency and a phase.
```
