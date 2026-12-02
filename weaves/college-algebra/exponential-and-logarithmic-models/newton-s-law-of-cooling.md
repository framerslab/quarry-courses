---
id: "2021014a-e19a-5056-9881-c563598b3c2b"
slug: newton-s-law-of-cooling
title: Newton's Law of Cooling
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-and-logarithmic-models/newton-s-law-of-cooling
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Newton's Law of Cooling

## In plain words

A hot drink left on a table cools fast at first and then more and more slowly, settling toward the temperature of the room. **Newton's Law of Cooling** models this: the gap between the object's temperature and the room's shrinks exponentially. T(t) = T_{s} + (T₀ − T_{s})e^{−kt}, where T_{s} is the temperature of the surroundings, T₀ the starting temperature and k > 0 a constant for that object and setting. The same formula covers warming: a cold drink in a warm room closes the gap from below.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - gap now = gap at the start · e^{−kt}
  - T(t) = T_{s} + (T₀ − T_{s})e^{−kt}
  - T(t) → T_{s}
caption: Newton's Law of Cooling
```

## Why it works

The rate at which an object's temperature changes is proportional to the gap between its temperature and its surroundings'. A quantity whose rate of change is proportional to itself changes exponentially, so the gap is (T₀ − T_{s})e^{−kt}. Adding T_{s} back gives the temperature. A larger gap means faster change, so a hot object falls toward the room's temperature and a cold one rises toward it, each more slowly as the gap closes.

## The rule

T(t) = T_{s} + (T₀ − T_{s})e^{−kt} with k > 0. As t grows, T(t) approaches T_{s}.

## How to do it

1. Write T_{s}, T₀ and the formula.
2. Use a reading taken at a known time t > 0, with a temperature strictly between T₀ and T_{s}, to find k: isolate e^{−kt}, then take ln of both sides.
3. Use the formula with that k to find a temperature at a time, or to find the time a temperature is reached (isolate e^{−kt} again and take ln); when T₀ ≠ T_{s}, a temperature is reached at some t > 0 only if it lies strictly between T₀ and T_{s}.
4. Check a predicted temperature by recomputing T(t) at that time, and a found time by putting it back into T(t); a temperature outside the span from T₀ to T_{s} signals an error.

## Worked example

```quarry-example
title: When the soup is cool enough
q: 'Soup at 90 °C is set in a 20 °C room. After 10 minutes it is 70 °C. When does it reach 40 °C? In plain words: find k from the 10-minute reading, then solve for the time.'
steps:
- do: T(t) = 20 + 70e^{−kt}.
  because: T_{s} = 20 and T₀ − T_{s} = 70.
- do: "70 = 20 + 70e^{−10k}, so e^{−10k} = [[50|70]] and k = [[ln (70 ÷ 50)|10]] ≈ 0.0336472."
  because: 'Subtract 20 and divide by 70: e^{−10k} is the fraction of the 70-degree gap left after 10 minutes; take ln of both sides and divide by −10.'
- do: "40 = 20 + 70e^{−kt}, so e^{−kt} = [[20|70]] and t = [[ln (70 ÷ 20)|k]] ≈ [[1.2527630|0.0336472]] ≈ 37.23."
  because: Isolate e^{−kt} and take ln; divide the full values.
a: about 37.2 minutes
check: "20 + 70e^{−0.0336472 · 37.23} ≈ 40.0 °C, and 37.2 minutes is after the 10-minute reading, as a lower temperature must be."
id: college-algebra/exponential-and-logarithmic-models/newton-s-law-of-cooling/example
```

## The trap

Using the starting temperature in place of the gap. The coefficient of e^{−kt} is T₀ − T_{s}, not T₀: soup at 90 °C in a 20 °C room has T(t) = 20 + 70e^{−kt}, not 20 + 90e^{−kt}, which would start at 110 °C.

## Other ways to see it

```quarry-ways
- label: The gap
  text: 'Subtract the room''s temperature: T(t) − T_{s} = (T₀ − T_{s})e^{−kt}. The gap starts at T₀ − T_{s} and decays exponentially, so it shrinks by the same factor in every equal stretch of time, like a half-life for the gap.'
- label: As a graph
  text: The curve starts at T₀ and levels off toward the horizontal asymptote T = T_{s}. For soup at 90 °C in a 20 °C room it falls toward 20 and never crosses it.
  visual:
    kind: graph
    params:
      fn: exp
      a: 70
      b: -0.0336
      k: 20
      xr:
      - 0
      - 120
      yr:
      - 0
      - 100
      marks:
      - asymptotes
    caption: 'Soup cooling in a 20 °C room: T(t) = 20 + 70e^{−0.0336t} levels off toward the dashed line T = 20.'
- label: Finding k
  text: 'When T₀ and T_{s} are known and differ, one reading at a known time t > 0, with a temperature strictly between T₀ and T_{s}, fixes k > 0: put the time and temperature into the formula, isolate e^{−kt}, and take the natural logarithm.'
```

## Common mistakes

```quarry-counter
- wrong: T(t) = 90e^{−kt} for soup at 90 °C in a 20 °C room.
  why: That curve falls toward 0 °C, below the room's temperature.
  right: T(t) = 20 + 70e^{−kt}, which falls toward 20 °C.
- wrong: The soup will reach 15 °C if we wait long enough.
  why: The model never goes below the room's 20 °C.
  right: It approaches 20 °C.
```

## Tips

- Model the gap, then add the room back.
- One reading, its temperature between T₀ and T_{s}, gives k.
- A predicted temperature lies between T₀ and T_{s}.

## Reminders

```quarry-remind
- skill: Isolating a power
  text: 'In 20 + 70e^{−kt} = 40, subtract 20 and divide by 70 first: e^{−kt} = [[2|7]].'
- skill: ln undoes e
  text: ln (e^{x}) = x, so e^{−kt} = 0.7 gives −kt = ln 0.7.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a temperature at a time'
  q: T(t) = 22 + 60e^{−0.05t}, with T in degrees Celsius and t in minutes. Find T(20) to one decimal place.
  steps:
  - do: T(20) = 22 + 60e^{−1}.
    because: "0.05 · 20 = 1."
  - do: e^{−1} ≈ 0.3678794, so T(20) ≈ 22 + 22.0728 ≈ 44.1.
    because: Multiply, add and round at the end.
  a: about 44.1 °C
  check: 'After 20 minutes the gap of 60 °C is multiplied by e^{−1}: 60e^{−1} ≈ 22.0728, and 22 + 22.0728 ≈ 44.07.'
  id: college-algebra/exponential-and-logarithmic-models/newton-s-law-of-cooling/ladder/rung-1-a-temperature-at-a-time
- title: 'Rung 2: the long run'
  q: For T(t) = 22 + 60e^{−0.05t}, with T in degrees Celsius, what temperature does the object approach?
  steps:
  - do: As t grows, e^{−0.05t} shrinks toward 0.
    because: A negative exponent that grows in size makes the power smaller.
  - do: So T(t) approaches 22 + 0 = 22.
    because: The term 60e^{−0.05t} tends to 0, which leaves the constant 22.
  a: "22 °C"
  check: "60e^{−0.05t} is positive for every t and shrinks toward 0 as t grows, so T(t) stays above 22 and comes as close to 22 as you like."
  id: college-algebra/exponential-and-logarithmic-models/newton-s-law-of-cooling/ladder/rung-2-the-long-run
- title: 'Rung 3: k for warming'
  q: A drink at 4 °C is set in a 24 °C room and is 10 °C after 15 minutes. Find k.
  steps:
  - do: T(t) = 24 + (4 − 24)e^{−kt} = 24 − 20e^{−kt}.
    because: Here T₀ − T_{s} is negative, because the drink warms.
  - do: "10 = 24 − 20e^{−15k}, so e^{−15k} = [[14|20]] = 0.7."
    because: Isolate the power of e.
  - do: k = [[−ln 0.7|15]] ≈ 0.0237783.
    because: Take ln of both sides and divide by −15.
  a: about 0.0238 per minute
  check: With the exact k = [[−ln 0.7|15]], e^{−15k} = 0.7 and 24 − 20 · 0.7 = 10; with the rounded answer k = 0.0238, 24 − 20e^{−0.357} ≈ 10.005.
  id: college-algebra/exponential-and-logarithmic-models/newton-s-law-of-cooling/ladder/rung-3-k-for-warming
- title: 'Rung 4: the time to a temperature'
  q: With T(t) = 24 − 20e^{−0.0237783t}, when does the drink reach 20 °C?
  steps:
  - do: "20 = 24 − 20e^{−0.0237783t}, so e^{−0.0237783t} = 0.2."
    because: Isolate the power of e.
  - do: t = [[ln 5|0.0237783]] ≈ [[1.6094379|0.0237783]] ≈ 67.685.
    because: −ln 0.2 = ln 5; divide.
  a: about 67.7 minutes
  check: "24 − 20e^{−0.0237783 · 67.685} ≈ 20.000."
  id: college-algebra/exponential-and-logarithmic-models/newton-s-law-of-cooling/ladder/rung-4-the-time-to-a-temperature
```

## Flash cards

```quarry-flash
- q: State Newton's Law of Cooling.
  a: T(t) = T_{s} + (T₀ − T_{s})e^{−kt} with k > 0.
  id: college-algebra/exponential-and-logarithmic-models/newton-s-law-of-cooling/flash/state-newton-s-law-of-cooling
- q: What does T(t) approach as t grows?
  a: T_{s}, the temperature of the surroundings.
  id: college-algebra/exponential-and-logarithmic-models/newton-s-law-of-cooling/flash/what-does-t-t-approach-as-t
- q: A pie at 180 °C cools in a 25 °C kitchen. What is T₀ − T_{s}?
  a: "155 °C."
  id: college-algebra/exponential-and-logarithmic-models/newton-s-law-of-cooling/flash/a-pie-at-180-c-cools
```
