---
id: "7c2380ec-2c00-545b-a7d1-f2adb69be452"
slug: laplace-s-domain-and-poles-zeros
title: Laplace s-domain, poles, and zeros
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/frequency-laplace-and-fourier/laplace-s-domain-and-poles-zeros
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Laplace s-domain, poles, and zeros

## In plain words

Strike a bell and it sounds its own note, whatever you struck it with. A circuit has motions of its own too: a fade, a ringing, or a runaway growth. Its transfer function shows them. Write s where jω stood, and output over input becomes a fraction H(s). Each s that makes the bottom 0 is a **pole**, and it stands for one motion, e^{st} at that s. Each s that makes the top 0 is a **zero**, an input shape e^{st} that leaves nothing in the output but the circuit's own motions. A pole with a negative real part is a motion that dies away. When every pole is like that, the circuit is **stable**: an input that stays within limits always gives an output that stays within limits.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - re: -6
        im: 0
      - re: -3
        im: 7
      - re: -3
        im: -7
      - re: 0
        im: 4
      - re: 0
        im: -4
      - re: 3
        im: 0
    layer:
    - mark: point
      encoding:
        x:
          field: re
          type: quantitative
          title: real part (per s)
          scale:
            domain:
            - -8
            - 6
        "y":
          field: im
          type: quantitative
          title: imaginary part
          scale:
            domain:
            - -10
            - 10
    - mark: rule
      data:
        values:
        - re: 0
      encoding:
        x:
          field: re
          type: quantitative
          title: real part (per s)
          scale:
            domain:
            - -8
            - 6
    - mark: rule
      data:
        values:
        - im: 0
      encoding:
        "y":
          field: im
          type: quantitative
          title: imaginary part
          scale:
            domain:
            - -10
            - 10
    - mark: text
      data:
        values:
        - re: -6
          im: 0
          label: fades
        - re: -3
          im: 7
          label: rings and fades
        - re: 0
          im: 4
          label: rings on
        - re: 3
          im: 0
          label: grows
      encoding:
        x:
          field: re
          type: quantitative
          title: real part (per s)
          scale:
            domain:
            - -8
            - 6
        "y":
          field: im
          type: quantitative
          title: imaginary part
          scale:
            domain:
            - -10
            - 10
        text:
          field: label
caption: The map of poles. Left of the vertical axis a motion fades, and right of it a motion grows. A single pair of poles on the axis rings on for ever.
```

![imaginary part by real part (per s). 0 at −6, 7 at −3, −7 at −3, 4 at 0, −4 at 0 and 0 at 3. An upright line at 0. A line at 0. Marked: fades, rings and fades, rings on and grows.](./assets/diagrams/laplace-s-domain-and-poles-zeros-picture-1.svg)

## Why it works

With nothing stored at the start, v = L[[di|dt]] becomes V = sLI, and i = C[[dv|dt]] becomes I = sCV. So every part has a fixed ratio V ÷ I, and the methods for resistor circuits work once more, now for any input that has a transform. The output is Y = HX. Split it into simple fractions. When H and X have no pole in common and nothing cancels between them, the input's poles give the part that follows the input, and the poles of H give the circuit's own motions e^{pt}. The size of e^{(σ + jω)t} is e^{σt}. It shrinks only when σ, the real part, is negative.

## The rule

With no energy stored at t = 0, use the impedances R, sL and [[1|sC]], and H(s) = [[Y(s)|X(s)]], where X and Y are the transforms of the input and the output. Cancel common factors first. Then the poles are the roots of the bottom and the zeros are the roots of the top. When the top's highest power of s is no higher than the bottom's, the circuit is stable exactly when every pole has a negative real part. For a stable circuit, H(s) at s = jω is the frequency response H(jω).

## How to do it

1. Replace each coil by sL and each capacitor by [[1|sC]], and find H(s) as you would in a DC circuit.
2. Clear the small fractions, and make the highest power of s in the bottom stand alone with the factor 1.
3. Find the roots of the bottom and of the top: poles and zeros.
4. Read the motions. A real pole p gives e^{pt}, with the time constant [[1|−p]] when p is negative. A pair −a ± jb gives a ringing at b radians per second that fades as e^{−at}.
5. For the output, multiply H(s) by the input's transform, split, and look up the parts.
6. If the circuit is stable, check with H(0), the gain long after a step.

## Worked example

```quarry-example
id: electrical-engineering/frequency-laplace-and-fourier/laplace-s-domain-and-poles-zeros/example
title: A loop with two fades
q: A 50 Ω resistor, a 40 mH coil and a 100 μF capacitor are in series across the input, with nothing stored. The output is the capacitor's voltage. Find H(s) and its poles. Then find the output after a 6 V supply is switched on at t = 0.
steps:
- do: H(s) = [[1/(sC)|R + sL + 1/(sC)]] = [[1/(LC)|s² + (R/L)s + 1/(LC)]].
  because: The output is the capacitor's share. Multiplying top and bottom by [[s|L]] leaves s² alone in front.
- do: '[[R|L]] = 1,250 and [[1|LC]] = 250,000, so the bottom is s² + 1,250s + 250,000 = (s + 250)(s + 1,000).'
  because: "250 + 1,000 = 1,250 and 250 · 1,000 = 250,000."
- do: The poles are −250 and −1,000 per second. The circuit is stable and does not ring.
  because: Both are real and negative. There is no zero, since the top is a constant.
- do: V_{out}(s) = [[6|s]] · [[250,000|(s + 250)(s + 1,000)]] = [[6|s]] − [[8|s + 250]] + [[2|s + 1,000]].
  because: 'Cover up each factor in turn: 1,500,000 ÷ 250,000 = 6, then 1,500,000 ÷ (−250 · 750) = −8, then 1,500,000 ÷ (1,000 · 750) = 2.'
- do: v_{out}(t) = 6 − 8e^{−250t} + 2e^{−1,000t} V.
  because: The step's own pole at 0 gives the steady 6, and each pole of H gives one fade.
a: |-
  H(s) = [[250,000|(s + 250)(s + 1,000)]], with poles at −250 and −1,000 per second
  v_{out}(t) = 6 − 8e^{−250t} + 2e^{−1,000t} V
check: At t = 0 the voltage is 6 − 8 + 2 = 0, and its slope is 2,000 − 2,000 = 0, as it must be while the coil holds the current at 0. Long after, it is 6 · H(0) = 6 V.
```

## The trap

Asking for the final value when there is none. For Y(s) = [[1|s − 2]], sY(s) at s = 0 is 0, yet y(t) = e^{2t} grows without end. Look at the poles first. The final value theorem speaks only when every pole of sY(s) has a negative real part.

## Other ways to see it

```quarry-ways
- label: As a map
  text: Mark each pole on a plane, with its real part across and its imaginary part up. Left of the vertical axis is where motions fade, and the farther left, the faster. Right of it they grow. Height is the pace of the ringing, and on the horizontal axis there is none. Poles off that axis come in pairs, one above and one below, because a real voltage needs both.
  visual:
    kind: value_rows
    params:
      headings:
      - Pole at
      - Motion
      - In words
      rows:
      - - −6
        - e^(−6t)
        - fades
      - - −3 ± j7
        - rings at 7
        - fades, ringing
      - - ±j4
        - rings at 4
        - goes on
      - - "3"
        - e^(3t)
        - grows
      focus:
      - 1
      - 2
    caption: Four places on the map and what each one does, for poles that appear once. Only the first two rows belong to a stable circuit.
- label: As frequency response
  text: A steady sinusoid is made of e^{jωt} and e^{−jωt}, two motions that neither fade nor grow. So walk along the vertical axis of the map, where s = jω, and read H(s) as you go. In a stable circuit that gives the gain and phase shift of the Bode plot. Passing close to a pole makes one factor of the bottom small. That lifts the gain, unless a zero close by undoes it. A resonance peak comes about in this way.
- label: As the value it settles at
  text: 'At s = 0, H(s) is the gain for a steady input. Put a step of height A into a stable circuit and the output settles at A · H(0). The general form is the **final value theorem**: when every pole of sY(s) has a negative real part, y(t) settles at the value of sY(s) at s = 0.'
```

## Common mistakes

```quarry-counter
- wrong: Poles at −4 ± j90 mean an unstable circuit, because 90 is so large.
  why: "90 is only the pace of the ringing. The size of the motion is e^{−4t}, which shrinks."
  right: The circuit is stable. It rings at 90 rad/s and settles in a little over a second.
- wrong: A zero with a positive real part makes a circuit unstable.
  why: A zero makes the top 0, not the bottom. It stands for no motion of the circuit.
  right: Only poles decide. [[5 − s|s + 5]] has a zero at 5 and is stable, because its one pole is −5.
```

## Tips

- The circuit's own motions do not depend on the output you chose. But H(s) for one output can miss one of them, when a factor cancels.
- A real pole p of a stable circuit is a corner at −p radians per second on the Bode plot.
- Motions of poles far to the left fade first. As a rule the pole nearest the vertical axis sets the time to settle.
- A pole p that appears twice also gives the motion te^{pt}. That one fades too, as long as the real part of p is negative.

## Reminders

```quarry-remind
- skill: First-order RC and RL transients
  text: An RC circuit fades as e^{−t/RC}. In H(s) that is one pole, at s = −[[1|RC]].
- skill: Transfer functions and Bode plots
  text: Put s = jω into the H(s) of a stable circuit and you have H(jω), the transfer function for a steady sinusoid.
- skill: The Laplace transform and the way back
  text: The transform of e^{−at} is ∫_{0}^{∞} e^{−at}e^{−st} dt = [[1|s + a]], found with the substitution u = (s + a)t.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/frequency-laplace-and-fourier/laplace-s-domain-and-poles-zeros/ladder/rung-1-read-poles-and-zeros
  title: 'Rung 1: read poles and zeros'
  q: Find the poles, the zeros and the steady gain of H(s) = [[6(s + 9)|(s + 2)(s + 15)]]. Is the circuit stable?
  steps:
  - do: The poles are −2 and −15, and there is one zero, at −9.
    because: These values of s make the bottom and the top 0.
  - do: Both poles are negative, so the circuit is stable, with the motions e^{−2t} and e^{−15t}.
    because: Each pole gives one motion, and both fade.
  - do: H(0) = [[6 · 9|2 · 15]] = 1.8.
    because: A steady input has s = 0.
  a: Poles −2 and −15, zero −9, stable, steady gain 1.8
  check: At s = −9 the top is 0, and at s = −2 and s = −15 the bottom is. A step of 1 has the transform [[1|s]], and covering up s in H(s) · [[1|s]] leaves H(0) = 1.8 as the steady part.
- id: electrical-engineering/frequency-laplace-and-fourier/laplace-s-domain-and-poles-zeros/ladder/rung-2-a-zero-at-0
  title: 'Rung 2: a zero at 0'
  q: A 0.8 μF capacitor and a 25 kΩ resistor are in series across the input, with nothing stored, and the output is taken across the resistor. Find H(s), its pole and its zero. What comes out when a 3 V supply is switched on?
  steps:
  - do: H(s) = [[R|R + 1/(sC)]] = [[s|s + 1/(RC)]] = [[s|s + 50]].
    because: Multiply top and bottom by [[s|R]]. RC = (25,000)(0.8 × 10^{−6}) = 0.02 s.
  - do: The pole is −50 per second and the zero is 0.
    because: s = 0 is a steady input, so a zero there blocks DC.
  - do: V_{out}(s) = [[s|s + 50]] · [[3|s]] = [[3|s + 50]], so v_{out}(t) = 3e^{−50t} V.
    because: The zero cancels the step's pole at 0, so no steady part is left.
  a: H(s) = [[s|s + 50]]; pole −50, zero 0; v_{out}(t) = 3e^{−50t} V
  check: At t = 0 the empty capacitor has 0 V, so the resistor has all 3 V. Long after, no current flows and it has 0 V. On the way it fades with the time constant RC = 0.02 s, so as e^{−t/0.02} = e^{−50t}.
- id: electrical-engineering/frequency-laplace-and-fourier/laplace-s-domain-and-poles-zeros/ladder/rung-3-a-pair-of-poles
  title: 'Rung 3: a pair of poles'
  q: A circuit at rest has H(s) = [[436|s² + 12s + 436]]. Describe in words what it does after a 5 V step.
  steps:
  - do: The poles are s = −6 ± √{36 − 436} = −6 ± j20.
    because: The quadratic formula with half of 12, and √{−400} = j20.
  - do: The output rings at 20 rad/s, about 3.2 Hz, and the ringing fades as e^{−6t}, with a time constant of [[1|6]] s.
    because: The imaginary part is the pace of the ringing, and the real part is the pace of the fade.
  - do: It settles at 5 · H(0) = 5 V.
    because: H(0) = 436 ÷ 436 = 1.
  a: It swings around 5 V at about 3.2 Hz, and settles there within about a second
  check: The two poles add up to −12 and multiply to 6² + 20² = 436, as the bottom asks. Five time constants are about 0.83 s.
- id: electrical-engineering/frequency-laplace-and-fourier/laplace-s-domain-and-poles-zeros/ladder/rung-4-when-a-knob-ruins-it
  title: 'Rung 4: when a knob ruins it'
  q: An amplifier with a knob K has H(s) = [[10|s² + (4 − K)s + 25]], with K from 0 to 8. For which K is it stable, and what does it do at K = 4 and at K = 6?
  steps:
  - do: The two poles add up to −(4 − K) = K − 4 and multiply to 25.
    because: For s² + bs + c the roots add up to −b and multiply to c.
  - do: For K < 4 both real parts are negative, so it is stable.
    because: With a positive product, the two real parts have one sign, and their sum shows which.
  - do: 'At K = 4 the poles are ±j5: a ringing at 5 rad/s that never fades. The circuit is not stable.'
    because: The real part is 0. An input at 5 rad/s would make the output grow without limit.
  - do: 'At K = 6 the poles are 1 ± j√{24}: a ringing at about 4.9 rad/s that grows as e^{t}.'
    because: s² − 2s + 25 = 0 gives s = 1 ± √{1 − 25}.
  a: |-
    Stable for K below 4
    At K = 4 it rings on at 5 rad/s
    At K = 6 it rings at about 4.9 rad/s and grows, until something in the real amplifier gives way or limits it
  check: At K = 6 the roots add up to 2 and multiply to 1 + 24 = 25, as s² − 2s + 25 asks. At K = 4, (j5)² + 25 = 0. The sum of the poles, K − 4, is below 0 for every K below 4 and above 0 for every K above 4.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/frequency-laplace-and-fourier/laplace-s-domain-and-poles-zeros/flash/what-is-a-pole-of-h
  q: What is a pole of H(s)?
  a: An s that makes the bottom of H(s) 0 once common factors are cancelled. It stands for one of the circuit's own motions, e^{st} at that s.
- id: electrical-engineering/frequency-laplace-and-fourier/laplace-s-domain-and-poles-zeros/flash/when-is-a-circuit-stable
  q: When is a circuit stable, judged by its poles?
  a: When every pole of H(s) has a negative real part, with the top's power of s no higher than the bottom's.
- id: electrical-engineering/frequency-laplace-and-fourier/laplace-s-domain-and-poles-zeros/flash/poles-at-2-j30-what-does
  q: Poles at −2 ± j30. What does the circuit do on its own?
  a: It rings at 30 rad/s and fades with a time constant of 0.5 s.
- id: electrical-engineering/frequency-laplace-and-fourier/laplace-s-domain-and-poles-zeros/flash/the-impedances-of-l-and-c
  q: The impedances of L and C in terms of s, with nothing stored?
  a: sL and [[1|sC]].
```
