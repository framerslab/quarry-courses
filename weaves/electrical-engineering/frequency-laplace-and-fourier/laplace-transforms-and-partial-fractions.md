---
id: "6d587d29-61f3-56f1-84e7-1f39f8ca5643"
slug: laplace-transforms-and-partial-fractions
title: The Laplace transform and the way back
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/frequency-laplace-and-fourier/laplace-transforms-and-partial-fractions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# The Laplace transform and the way back

## In plain words

Some hard calculations become short when you translate them, work in the other language, and translate back. Before calculators, people multiplied long numbers that way: they looked up two logarithms, added them, and looked up the answer. The **Laplace transform** does this for circuits. It turns a voltage v(t), a function of time, into V(s), a function of a new variable s. In that language, taking a slope becomes multiplying by s. So the equation of a capacitor or a coil, which holds slopes, becomes plain algebra. You solve it for V(s), split the answer into simple fractions, and look each one up in a short table to read v(t). The starting voltage is built in from the first line.

## Picture

```quarry-visual
kind: stage_tiles
params:
  stages:
  - - Equation
    - slopes in t
  - - Transform
    - algebra in s
  - - Split
    - "5/s − 3/(s + 5)"
  - - Look up
    - "5 − 3e^(−5t)"
caption: 'The worked example''s trip: from time to s, through algebra, and back to time.'
```

![A calculation drawn in stages](./assets/diagrams/laplace-transforms-and-partial-fractions-picture-1.svg)

## Why it works

The rule for a slope comes from integration by parts. The integral of [[df|dt]]e^{−st} is f(t)e^{−st} taken between its two ends, plus s times the integral of f(t)e^{−st}. At the far end the product f(t)e^{−st} has faded to 0. At the near end the weight is 1, which leaves minus the starting value. So the slope's transform is s times F(s), less f(0⁻). The transform is an integral, so a sum goes to a sum and a constant factor stays outside. That is all a linear circuit's equation asks for.

## The rule

F(s) = ∫_{0}^{∞} f(t)e^{−st} dt, for every s whose real part is large enough for the integral to settle. The integral starts an instant before t = 0, written 0⁻. Sums go to sums, and constant factors stay in front. The slope [[df|dt]] has the transform sF(s) − f(0⁻). In the table below, a and ω are constants and t > 0.

## How to do it

1. Write the circuit's equation for t > 0, with its slopes.
2. Transform every term. A slope becomes s times the transform, less the starting value. A steady value V becomes [[V|s]].
3. Solve for V(s) as one fraction, and factor its bottom.
4. Split it into simple fractions. For a factor such as s + 5 that appears once, cover it up in the bottom and put in the s that makes it 0. What comes out is the number over that factor.
5. Look each fraction up in the table, and add the results.
6. Check the value at t = 0 and the value long after.

## Table

```quarry-table
head:
- f(t)
- F(s)
rows:
- - "1"
  - '[[1|s]]'
- - t
  - '[[1|s²]]'
- - e^{−at}
  - '[[1|s + a]]'
- - cos ωt
  - '[[s|s² + ω²]]'
- - sin ωt
  - '[[ω|s² + ω²]]'
- - e^{−at} cos ωt
  - '[[s + a|(s + a)² + ω²]]'
- - e^{−at} sin ωt
  - '[[ω|(s + a)² + ω²]]'
```

## Worked example

```quarry-example
id: electrical-engineering/frequency-laplace-and-fourier/laplace-transforms-and-partial-fractions/example
title: A capacitor that is not empty
q: A 50 μF capacitor holds 2 V. At t = 0 it is joined through 4 kΩ to a 5 V supply, + end to + end. Use the Laplace transform to find its voltage v(t).
steps:
- do: RC = (4,000)(50 × 10^{−6}) = 0.2 s, and for t > 0 the loop gives 0.2[[dv|dt]] + v = 5.
  because: The resistor has RC[[dv|dt]] across it, since i = C[[dv|dt]]. The two voltages add to the supply's 5 V.
- do: 'Transform: 0.2(sV(s) − 2) + V(s) = [[5|s]].'
  because: The slope becomes sV(s) less the starting 2 V, and the steady 5 V becomes [[5|s]].
- do: 'Multiply by 5 and solve: V(s)(s + 5) = [[25|s]] + 2, so V(s) = [[2s + 25|s(s + 5)]].'
  because: Collect the V(s) terms, then put the right side over s.
- do: 'Cover up s and put in s = 0: 25 ÷ 5 = 5. Cover up s + 5 and put in s = −5: 15 ÷ (−5) = −3. So V(s) = [[5|s]] − [[3|s + 5]].'
  because: Each factor appears once, so covering it gives the number that stands over it.
- do: v(t) = 5 − 3e^{−5t} V.
  because: From the table, [[1|s]] is 1 and [[1|s + 5]] is e^{−5t}.
a: v(t) = 5 − 3e^{−5t} V, with t in seconds
check: Start 5 − 3 = 2 V, end 5 V, and e^{−5t} = e^{−t/0.2} has the time constant 0.2 s. The first-order formula gives 5 + (2 − 5)e^{−t/0.2}, the same.
```

## The trap

Leaving out the starting value. The transform of [[dv|dt]] is sV(s) − v(0⁻), and only an empty capacitor lets you drop the last term. In the worked example, dropping the 2 V gives 5 − 5e^{−5t}, which starts at 0 V and is wrong for every t until it settles.

## Other ways to see it

```quarry-ways
- label: As an area under a fading weight
  text: 'Take f(t) = 1 and pick s = 2 per second. Multiply f(t) by the weight e^{−2t}, which starts at 1 and fades, and find the whole area under the curve: [[1|2]]. With s = 4 the weight fades sooner, and the area is [[1|4]]. For every s above 0 it is [[1|s]]. That list of areas, one for each s, is the transform of a voltage that is 1 V from t = 0 on.'
  visual:
    kind: graph
    params:
      fn: exp
      a: 1
      b: -2
      h: 0
      k: 0
      xr:
      - 0
      - 3
      yr:
      - 0
      - 1.2
      points:
      - - 0
        - 1
        - "1"
      - - 0.5
        - 0.368
        - "0.37"
      - - 1
        - 0.135
        - "0.14"
    caption: e^{−2t} against t in seconds. The area under the whole curve is ½, the value of 1/s at s = 2.
- label: As a table read both ways
  text: From left to right, the table turns a function of time into a function of s. From right to left, it brings you back. Each simple fraction that you meet in this unit has a row that leads back to a function of time. A fade e^{−5t} is [[1|s + 5]], and a [[1|s + 5]] in your result is a fade e^{−5t}.
```

## Common mistakes

```quarry-counter
- wrong: The transform of a product is the product of the transforms.
  why: Try 1 · 1. The product is 1, with the transform [[1|s]], but [[1|s]] · [[1|s]] = [[1|s²]], which belongs to t.
  right: Only sums and constant factors pass through. Split a product in s into simple fractions before you look it up.
- wrong: '[[1|s + 4]] is the transform of e^{4t}.'
  why: 'The signs are opposite: e^{−at} goes with s + a.'
  right: '[[1|s + 4]] goes with e^{−4t}, which fades. e^{4t} goes with [[1|s − 4]].'
```

## Tips

- When the top's power of s is lower than the bottom's, sF(s) at very large s comes close to f(t) right after t = 0. That checks the start of a result in one line.
- s has the unit per second, so that st is a plain number. The unit of V(s) is volts times seconds.
- Put one value of s into both sides of your split, such as s = 1. If they differ, a number is wrong.

## Reminders

```quarry-remind
- skill: First-order RC and RL transients
  text: With constant sources, start, end and time constant already give the first-order curve. The transform gives the same curve, and it goes on working for inputs that change with time.
- skill: Splitting a fraction into simple ones
  text: '[[51|(x + 3)(x + 20)]] = [[3|x + 3]] − [[3|x + 20]]: cover a factor, and put in the x that makes it 0.'
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/frequency-laplace-and-fourier/laplace-transforms-and-partial-fractions/ladder/rung-1-from-the-integral
  title: 'Rung 1: from the integral'
  q: Find the transform of f(t) = 6e^{−3t} from the integral.
  steps:
  - do: F(s) = ∫_{0}^{∞} 6e^{−3t}e^{−st} dt = 6∫_{0}^{∞} e^{−(s + 3)t} dt.
    because: Multiplying powers of e adds their exponents.
  - do: The integral is [[1|s + 3]], so F(s) = [[6|s + 3]], for every s with a real part above −3.
    because: −[[1|s + 3]]e^{−(s + 3)t} has the slope e^{−(s + 3)t}. It is 0 at the far end and −[[1|s + 3]] at t = 0, and end minus start is [[1|s + 3]].
  a: F(s) = [[6|s + 3]]
  check: The table has [[1|s + a]] for e^{−at}. With a = 3 and the factor 6 in front, it gives the same.
- id: electrical-engineering/frequency-laplace-and-fourier/laplace-transforms-and-partial-fractions/ladder/rung-2-two-simple-fractions
  title: 'Rung 2: two simple fractions'
  q: Find f(t) for F(s) = [[7s + 18|s(s + 6)]].
  steps:
  - do: 'Cover up s and put in s = 0: 18 ÷ 6 = 3.'
    because: This is the number over s.
  - do: 'Cover up s + 6 and put in s = −6: (−42 + 18) ÷ (−6) = 4.'
    because: This is the number over s + 6.
  - do: F(s) = [[3|s]] + [[4|s + 6]], so f(t) = 3 + 4e^{−6t}.
    because: Read both fractions from the table.
  a: f(t) = 3 + 4e^{−6t}
  check: 'Put the fractions back together: 3(s + 6) + 4s = 7s + 18.'
- id: electrical-engineering/frequency-laplace-and-fourier/laplace-transforms-and-partial-fractions/ladder/rung-3-a-steady-wave
  title: 'Rung 3: a steady wave'
  q: Find f(t) for F(s) = [[4s + 15|s² + 25]], and write it as one cosine.
  steps:
  - do: F(s) = 4 · [[s|s² + 5²]] + 3 · [[5|s² + 5²]].
    because: ω = 5. The sine's entry needs 5 on top, and 15 is 3 · 5.
  - do: f(t) = 4 cos 5t + 3 sin 5t.
    because: Read the cosine and the sine from the table.
  - do: The phasor is 4 − j3 = 5 ∠ −36.9°, so f(t) = 5 cos(5t − 36.9°).
    because: A sine has the phasor −j.
  a: f(t) = 4 cos 5t + 3 sin 5t ≈ 5 cos(5t − 36.9°)
  check: At t = 0 the first form gives 4, and 5 cos(−36.9°) ≈ 4.0. A quarter cycle later, at 5t = 90°, it gives 3, and 5 cos(53.1°) ≈ 3.0.
- id: electrical-engineering/frequency-laplace-and-fourier/laplace-transforms-and-partial-fractions/ladder/rung-4-a-ring-that-fades
  title: 'Rung 4: a ring that fades'
  q: Find f(t) for F(s) = [[2s + 22|s² + 6s + 73]].
  steps:
  - do: The bottom is (s + 3)² + 64 = (s + 3)² + 8².
    because: Half of 6 is 3, 3² = 9, and 73 − 9 = 64. The bottom has no real roots, so the entries with (s + a)² + ω² fit.
  - do: The top is 2(s + 3) + 16 = 2(s + 3) + 2 · 8.
    because: The table's entries need s + 3 or 8 on top.
  - do: f(t) = e^{−3t}(2 cos 8t + 2 sin 8t).
    because: a = 3 and ω = 8 in the last two rows of the table.
  a: f(t) = 2e^{−3t}(cos 8t + sin 8t)
  check: 'Put the two entries back together: 2(s + 3) + 2 · 8 = 2s + 22, over (s + 3)² + 8² = s² + 6s + 73.'
```

## Flash cards

```quarry-flash
- id: electrical-engineering/frequency-laplace-and-fourier/laplace-transforms-and-partial-fractions/flash/the-transform-of-e-at
  q: The transform of e^{−at}?
  a: '[[1|s + a]].'
- id: electrical-engineering/frequency-laplace-and-fourier/laplace-transforms-and-partial-fractions/flash/the-transform-of-a-slope-df
  q: The transform of a slope, [[df|dt]]?
  a: 'sF(s) − f(0⁻): s times the transform, less the starting value.'
- id: electrical-engineering/frequency-laplace-and-fourier/laplace-transforms-and-partial-fractions/flash/which-f-t-has-the-transform
  q: Which f(t) has the transform [[19|s² + 361]]?
  a: sin 19t, because ω = 19 stands on top and ω² = 361 in the bottom.
```
