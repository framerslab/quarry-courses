---
id: fc5de308-9a3d-5efe-8a14-770837f0782e
slug: inverse-values-on-a-calculator-and-why-one-answer-is-not-all-the-answers
title: Inverse values on a calculator, and why one answer is not all the answers
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: trigonometry/inverse-trigonometric-functions/inverse-values-on-a-calculator-and-why-one-answer-is-not-all-the-answers
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Inverse values on a calculator, and why one answer is not all the answers

## In plain words

Picture a Ferris wheel. In every turn your seat passes each height between the bottom and the top twice: once on the way up and once on the way down. The top and the bottom themselves come once. Ask a careful friend when your seat was 0.6 of the way from the center up to the top, and you hear both moments. Ask your calculator and you hear one, the moment on the way up, because its sin⁻¹ key was built to give a single answer, the principal value. So the calculator is a quick helper with two habits you must manage. It speaks degrees or radians, and you choose which before you ask. It always gives one answer, so when a question wants every angle in a full turn, you find the twin yourself.

## Picture

```quarry-visual
kind: graph
params:
  fn: sin
  xr:
  - 0
  - 6.3
  yr:
  - -1.5
  - 1.5
  compare:
    fn: line
    m: 0
    c: 0.6
  points:
  - - 0.6435011087932844
    - 0.6
    - "0.6435: the calculator"
  - - 2.498091544796509
    - 0.6
    - "2.4981: the twin"
caption: The dashed level line y = 0.6 crosses one turn of the sine wave twice; the calculator reports only the first crossing.
```

![The graph of y = sin x for x from 0 to 6.3, solid, beside y = 0.6, dashed.](./assets/diagrams/inverse-values-on-a-calculator-and-why-one-answer-is-not-all-the-answers-picture-1.svg)

## Why it works

A key must print one number, so sin⁻¹ is the inverse function of sine on its restricted domain [−[[π|2]], [[π|2]]]: the inverse sine, giving one principal value. The equation sin t = 0.6 asks for more: every angle in a full turn with sine 0.6. Sine is the height of a point on the unit circle, and a level line at height 0.6 cuts the circle twice, at mirror images across the vertical axis. The mirror of α stops α short of a half turn: π − α. The mode matters because one angle has two names, 36.87° and 0.6435 radians, and the calculator prints the name its mode asks for.

## The rule

The sin⁻¹, cos⁻¹ and tan⁻¹ keys (arcsin, arccos and arctan: the inverse sine, inverse cosine and inverse tangent) give only the principal value: sin⁻¹ k in [−[[π|2]], [[π|2]]], cos⁻¹ k in [0, π], tan⁻¹ k in (−[[π|2]], [[π|2]]), named in the units the mode is set to.
On [0, 2π), sin t = k and cos t = k have two solutions when −1 < k < 1, one when k = 1 or k = −1, and none when k < −1 or k > 1; tan t = k has two for every k. With the reference angle α = the key pressed on |k|, the solutions are the angles among α, π − α, π + α and 2π − α (in degrees α, 180° − α, 180° + α, 360° − α) that lie in the quadrants where the function has the sign of k. When k is 0, for any of the three, or when k is 1 or −1 for sine or cosine, the answers sit on the axes, in no quadrant: keep each of those candidates in [0, 2π) that solves the equation (sin t = 0 at 0 and π, cos t = 0 at [[π|2]] and [[3π|2]], tan t = 0 at 0 and π).

## How to do it

1. Read the units in the question: π or [0, 2π) means radians; a degree sign, as in [0°, 360°), means degrees. Set that mode in the calculator's mode or setup menu.
2. Test the mode with one press: sin⁻¹(1). Radian mode shows 1.570796327, which is [[π|2]]; degree mode shows 90.
3. Find the inverse key: sin⁻¹, cos⁻¹ and tan⁻¹ are usually printed above sin, cos and tan, so press 2nd or SHIFT first. The x⁻¹ key is a different key: it means 1 over a number.
4. Type the number in parentheses and press enter. In radian mode sin⁻¹(0.6) shows 0.6435011088: one angle, the principal value.
5. Keep every digit: write the next step into the same line, such as π − sin⁻¹(0.6), or use the answer key. Use the π key, never 3.14.
6. Round only the final answer, to the place the question asks for (if it does not say, four decimal places is a common choice), and write ≈ to show it is rounded.

## Table

```quarry-table
head:
- Equation on [0, 2π)
- The key on k shows
- Quadrants of the answers
- The two answers, with α = the key on |k|
rows:
- - sin t = k, 0 < k < 1
  - α, in Quadrant I
  - I and II
  - α and π − α
- - sin t = k, −1 < k < 0
  - −α, a negative angle
  - III and IV
  - π + α and 2π − α
- - cos t = k, 0 < k < 1
  - α, in Quadrant I
  - I and IV
  - α and 2π − α
- - cos t = k, −1 < k < 0
  - π − α, in Quadrant II
  - II and III
  - π − α and π + α
- - tan t = k, k > 0
  - α, in Quadrant I
  - I and III
  - α and π + α
- - tan t = k, k < 0
  - −α, a negative angle
  - II and IV
  - π − α and 2π − α
```

## Worked example

```quarry-example
title: 'Solving tan θ = 1.8 on [0°, 360°): the key gives one angle, and the second is 180° later'
q: Solve tan θ = 1.8 on [0°, 360°). Round each answer to the nearest tenth of a degree.
steps:
- do: Read the units. The interval [0°, 360°) has a degree sign, so set the calculator to degree mode in its mode or setup menu.
  because: The inverse keys answer in whatever units the mode is set to. In radian mode tan⁻¹(1.8) would show 1.063697822, which is a radian measure, but the question asks for degrees.
- do: 'Test the mode with one press: sin⁻¹(1). The screen shows 90.'
  because: "90 is the degree measure of the angle whose sine is 1, so the mode is right. If the screen showed 1.570796327, which is [[π|2]], the calculator would still be in radian mode."
- do: Count the solutions before computing. On [0°, 360°), tan θ = k has two solutions for every k, so tan θ = 1.8 has two, even though 1.8 > 1.
  because: Sine and cosine stay between −1 and 1, so sin θ = 1.8 would have no solution. Tangent takes every real value. The key shows only one angle, so the work is not finished when the screen gives its answer.
- do: Press SHIFT (or 2nd) and then tan to get tan⁻¹. Type (1.8) and press enter. The screen shows 60.9453959. Call this angle α.
  because: 'tan⁻¹ is printed above tan as a second function. The x⁻¹ key is a different key: it would give [[1|1.8]] ≈ 0.5555555556, which is a reciprocal, not an angle. Because 1.8 is positive, the principal value is also the reference angle, α = tan⁻¹(|k|).'
- do: Pick the quadrants. tan θ > 0 in Quadrants I and III, so the solutions are θ = α and θ = 180° + α.
  because: For the point (x, y) on the unit circle, tan θ = [[y|x]]. This is positive when x and y have the same sign, which happens in Quadrants I and III. Of α, 180° − α, 180° + α and 360° − α, only α and 180° + α lie in those quadrants. The angle 180° − α is in Quadrant II, where tan θ = −1.8.
- do: Right after the α line, type 180 + Ans. The screen shows 240.9453959.
  because: Ans holds every digit of α, so no rounding enters from retyping. The key alone can never show this angle, because tan⁻¹ answers only between −90° and 90°. The point at 180° + α is directly opposite the point at α. Its coordinates are (−x, −y), and [[−y|−x]] = [[y|x]] = 1.8.
- do: 'Round only now, to the nearest tenth of a degree: θ ≈ 60.9° and θ ≈ 240.9°.'
  because: The question asks for tenths. In both unrounded values the hundredths digit is 4, so both round down. Rounding once, at the end, keeps the answers accurate, and ≈ shows that they are rounded.
a: θ ≈ 60.9° or θ ≈ 240.9°
check: 'Both answers lie in [0°, 360°): 60.9° is in Quadrant I and 240.9° is in Quadrant III. They differ by exactly 180°, the period of tangent. In degree mode, tan(60.9453959) and tan(240.9453959) each show 1.8. For contrast, the Quadrant II candidate 180° − α gives tan(119.0546041) = −1.8, so it is not a solution. Testing the rounded angles is only approximate: tan 60.9° ≈ 1.7966, a little under 1.8, because tangent climbs steeply near 61°. That is why the check uses the unrounded values.'
write:
- 'Degree mode: sin⁻¹(1) shows 90'
- tan θ = k has two solutions on [0°, 360°) for every k
- α = tan⁻¹(1.8) ≈ 60.9453959°
- tan θ > 0 in Quadrants I and III, so θ = α or θ = 180° + α
- "180° + α ≈ 240.9453959°"
- θ ≈ 60.9° or θ ≈ 240.9°
id: trigonometry/inverse-trigonometric-functions/inverse-values-on-a-calculator-and-why-one-answer-is-not-all-the-answers/example
visual:
  kind: unit_circle
  params:
    deg: 240.9
    coords: false
    label: P
  caption: Unit circle with P at about 240.9°. This is the Quadrant III solution of tan θ = 1.8, which the tan⁻¹ key never shows. P is directly opposite the point at about 60.9°, the key's answer. Both of P's coordinates are negative, so tan θ = [[y|x]] = 1.8 at P too.
```

## The trap

**The one-answer trap.** Writing only the calculator's number, t ≈ 0.6435, for sin t = 0.6 on [0, 2π). The key gives one principal value, but the circle has a second point at the same height. Whenever a question asks for every solution on a full turn, expect sin t = k and cos t = k to have two answers when k is strictly between −1 and 1, one when k is 1 or −1, and none beyond, and tan t = k to have two for every k; find the twin with the quadrant rule.
**The mode trap.** Pressing the key in the wrong mode. In degree mode sin⁻¹(0.6) shows 36.87, which cannot be a radian answer on [0, 2π) because it is bigger than 2π ≈ 6.2832. Match the mode to the question (π means radians, a degree sign means degrees) and test with sin⁻¹(1) before you start.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'On the unit circle, sine is the height of the point. Draw a level line at height 0.6. It cuts the circle at two points: one in Quadrant I, at t ≈ 0.6435, and its mirror image across the vertical axis in Quadrant II, at t ≈ 2.4981. The calculator shows only the Quadrant I point.'
  visual:
    kind: unit_circle
    params:
      deg: 36.87
      coords: true
      label: t ≈ 0.6435
    caption: The calculator's point sits at height 0.6 in Quadrant I; its mirror image at about 143.13° has the same height.
- label: As a story
  text: On a day when the sun rises and sets, it climbs to one midday peak and sinks again, so it passes each height between the horizon and that peak twice, once in the morning and once in the afternoon, about equally far from the moment it is highest; the peak itself comes only once. A friend who only ever thinks about mornings tells you the morning time and stops. The calculator is that friend. You supply the afternoon time yourself, by mirroring across the middle of the day.
- label: With numbers
  text: 'Press sin(0.6435) and sin(2.4981): both show about 0.6. Two different angles, one sine. The sin⁻¹ key can print only one number, and it prints 0.6435 because only that one lies in its range, [−[[π|2]], [[π|2]]], which runs from about −1.5708 to 1.5708.'
- label: As a rule of thumb
  text: 'One key press, one answer. One full turn, two answers: for sine and cosine when the number is strictly between −1 and 1, and for tangent always. When a question says [0, 2π), check the number first: strictly between −1 and 1, or any number for tangent, means two answers, so go find the second; 1 or −1 means one; past them, none.'
- label: The mode, as a story
  text: 'A thermometer can show one temperature as 68 in Fahrenheit or 20 in Celsius. An angle works the same way: sin⁻¹(0.6) prints about 36.87 in degree mode and about 0.6435 in radian mode, two names for one angle. The mode switch decides which name the calculator prints, and the calculator cannot guess which name your question wants.'
```

## Ways to say and write it

```quarry-forms
words: 'Sine of t equals 0.6 on one full turn has two answers: the one the calculator shows, about 0.64, and its twin, pi minus that, about 2.50.'
sentence: The calculator gives only the principal value, sin⁻¹(0.6) ≈ 0.6435; the equation sin t = 0.6 on [0, 2π) has two solutions, that value and π − sin⁻¹(0.6) ≈ 2.4981.
math:
- sin t = 0.6 and 0 <= t < 2π
- t = sin⁻¹(0.6) or t = π − sin⁻¹(0.6)
- t ≈ 0.6435 or t ≈ 2.4981
- '{t | sin t = 0.6 and 0 <= t < 2π} = {sin⁻¹(0.6), π − sin⁻¹(0.6)}'
analogy: A Ferris wheel seat passes each height strictly between its lowest and highest points twice per turn, going up and coming down; the calculator reports only the trip up.
visual:
  kind: unit_circle
  params:
    deg: 143.13010235415598
    coords: true
    label: t ≈ 2.4981, height 0.6
  caption: 'The twin the calculator never shows: the same height 0.6, mirrored into Quadrant II.'
```

## Strategy

```quarry-strategy
title: Every solution of sin t = k, cos t = k or tan t = k on [0, 2π)
steps:
- 'Read the units and set the mode: π or [0, 2π) means radians, a degree sign means degrees. Test with sin⁻¹(1).'
- For sine or cosine, check that −1 <= k <= 1. If k is outside, write no solution and stop.
- 'Find the reference angle α: press the inverse key on |k|, the number without its minus sign. Keep every digit.'
- 'Name the two quadrants from the sign of k, using All Silver Tea Cups. If k is 0, or 1 or −1 for sine or cosine, there are no quadrants to name: the answers sit on the axes.'
- 'Write each answer from α: Quadrant I, α; Quadrant II, π − α; Quadrant III, π + α; Quadrant IV, 2π − α (in degrees 180° − α, 180° + α, 360° − α). When k is 0, or 1 or −1 for sine or cosine, the answers sit on the axes: keep each different angle among α, π − α, π + α and 2π − α that lies in [0, 2π) and solves the equation.'
- 'If the answers came from the key, round only now and write ≈; exact answers keep =. Check: press sin, cos or tan of each answer and see k, up to rounding.'
flow:
- ask: Does the question use π, say radians, or give the interval [0, 2π)?
  "yes": Set radian mode.
  "no": If it uses a degree sign, as in [0°, 360°), set degree mode.
- ask: Is it sin t = k or cos t = k with k < −1 or k > 1?
  "yes": 'No solution: no point of the unit circle has that height or that left-right position, and the calculator usually shows an error. Stop.'
  "no": Go on.
- ask: Is it sin t = k or cos t = k with k = 1 or k = −1?
  "yes": 'One answer only, because the point and its mirror image are the same point: sin t = 1 gives [[π|2]], sin t = −1 gives [[3π|2]], cos t = 1 gives 0, cos t = −1 gives π.'
  "no": Expect two answers. Go on.
- ask: 'Is |k| a special value from the unit circle, such as [[1|2]], [[√{2}|2]] or [[√{3}|2]] (for tangent: [[√{3}|3]], 1 or √{3})?'
  "yes": Use the exact reference angle from the unit circle, such as [[π|6]] when sin t = [[1|2]] (for cos t = [[1|2]] it is [[π|3]]), and give exact answers; the calculator is not needed.
  "no": Press the inverse key on |k| to get α, keeping every digit.
- ask: Is k negative?
  "yes": 'The answers lie where the function is negative: sine in III and IV, cosine in II and III, tangent in II and IV. For sine or cosine with k = −1 there is one answer, on an axis: [[3π|2]] for sine, π for cosine.'
  "no": 'The answers lie where the function is positive: sine in I and II, cosine in I and IV, tangent in I and III. When k is 0, or 1 for sine or cosine, the answers sit on the axes: keep each different angle among α, π − α, π + α and 2π − α that lies in [0, 2π) and solves the equation.'
```

## Common mistakes

```quarry-counter
- wrong: sin t = 0.6 on [0, 2π), so t = sin⁻¹(0.6) ≈ 0.6435, and that is the whole answer.
  why: The sin⁻¹ key gives one principal value from [−[[π|2]], [[π|2]]]. The question asks for every angle in a full turn, and the height 0.6 is reached twice on the circle.
  right: t ≈ 0.6435 and t = π − sin⁻¹(0.6) ≈ 2.4981.
- wrong: In degree mode sin⁻¹(0.6) shows 36.86989765, so t ≈ 36.8699 and t ≈ π − 36.8699 ≈ −33.7283.
  why: "36.87 counts degrees and π counts radians, so the subtraction mixes units and lands on a negative number outside [0, 2π). Every radian answer on [0, 2π) lies between 0 and 6.2832."
  right: 'Switch to radian mode and test with sin⁻¹(1): t ≈ 0.6435 and t ≈ 2.4981.'
- wrong: 'For sin θ = 0.6 on [0°, 360°) with the calculator in radian mode: θ ≈ 0.6435° and θ ≈ 180° − 0.6435° = 179.3565°.'
  why: "0.6435 is a radian number wearing a degree sign. The check exposes it: sin(0.6435°) is about 0.0112, not 0.6."
  right: 'In degree mode: θ ≈ 36.8699° and θ ≈ 180° − 36.8699° = 143.1301°.'
- wrong: 'Rounding first: α ≈ 0.64, so the twin is π − 0.64 ≈ 2.5016.'
  why: The 0.0035 dropped at the start rides along into the answer, which comes out 0.0035 too big.
  right: 'Keep every digit: π − sin⁻¹(0.6) shows 2.498091545, which rounds to 2.4981.'
- wrong: 'Typing 3.14 for π: 3.14 − 0.6435011088 ≈ 2.4965.'
  why: "3.14 is π cut short by about 0.0016, and the answer comes out short by the same amount."
  right: 'Use the π key: π − 0.6435011088 ≈ 2.4981.'
- wrong: Pressing sin(0.6), then the x⁻¹ key, and reading 1.7710 as sin⁻¹(0.6).
  why: The x⁻¹ key means 1 over the number, so this computes [[1|sin(0.6)]], about 1.7710, which is not an angle with sine 0.6. The inverse sine is the second function printed above the sin key.
  right: 'Press 2nd (or SHIFT), then sin, then 0.6: radian mode shows 0.6435011088.'
- wrong: 'For cos t = 0.3 on [0, 2π), copying the sine pattern: t ≈ 1.2661 and t ≈ π − 1.2661 ≈ 1.8755.'
  why: π − α mirrors the point across the vertical axis, which keeps the height but flips the left-right position, so cos(1.8755) ≈ −0.3, the wrong sign.
  right: 'Cosine mirrors across the x-axis: t ≈ 1.2661 and t = 2π − cos⁻¹(0.3) ≈ 5.0171.'
- wrong: sin⁻¹(1.2) shows an error, so the mode must be wrong and sin t = 1.2 needs another method.
  why: Sine is a height on a circle of radius 1, so it is never above 1. No angle has sine 1.2, in any mode, and the error is the calculator saying so.
  right: sin t = 1.2 has no solution.
- wrong: 'For sin t = 1 on [0, 2π): t = [[π|2]] and t = π − [[π|2]], two answers.'
  why: 'π − [[π|2]] is [[π|2]] again: the top of the circle is its own mirror image.'
  right: 'One answer: t = [[π|2]].'
```

## Tips

- One-press mode test: sin⁻¹(1) shows 90 in degree mode and 1.570796327 in radian mode. Do it every time you pick up the calculator.
- Size check: answers on [0, 2π) lie between 0 and 6.2832, and answers on [0°, 360°) between 0 and 360. A radian answer like 36.87 means the calculator is in degree mode.
- Twin check: two cosine answers always add to 2π (360°); two tangent answers always differ by π (180°); two sine answers add to π (180°) when k is positive and to 3π (540°) when k is negative.
- Memory cue for the four positions, going around from Quadrant I: α, then half minus (π − α), half plus (π + α), full minus (2π − α).
- Press the inverse key on the positive number |k| every time. The result is always the reference angle, an angle from 0 to [[π|2]], which keeps the quadrant rule the same for sine, cosine and tangent.
- What to write down: the reference angle, the quadrants with the reason, and every answer: with = when it is exact, such as t = [[5π|6]], and with ≈ and the rounding place when it is rounded, such as t ≈ 2.4981 (four decimal places).

## Reminders

```quarry-remind
- skill: Signs by quadrant
  text: 'All Silver Tea Cups: all three positive in Quadrant I, Sine in II, Tangent in III, Cosine in IV. Example: a point in Quadrant III has negative sine and negative cosine, so its tangent is positive.'
- skill: sin⁻¹ means the inverse, not 1 over
  text: sin⁻¹(0.6) is the angle whose sine is 0.6, about 0.6435. The number [[1|sin(0.6)]] is a different thing, about 1.7710.
- skill: Rounding to a decimal place
  text: 'Look at the first digit you drop: 5 or more, raise the last kept digit by one; 4 or less, leave it. To four decimal places 2.4980915 becomes 2.4981; to the nearest tenth 14.4775 becomes 14.5.'
- skill: Reading [0, 2π)
  text: 'The square bracket keeps 0; the round bracket leaves out 2π, which lands on the same point as 0. So each point of the circle is counted once: 0 <= t < 2π.'
- skill: Reference angle
  text: 'The angle from 0 to [[π|2]] between the terminal side and the x-axis: acute off the axes, and 0 or [[π|2]] for an angle on an axis. Example: [[5π|6]] has reference angle π − [[5π|6]] = [[π|6]].'
- skill: Principal values
  text: 'sin⁻¹ answers in [−[[π|2]], [[π|2]]], cos⁻¹ in [0, π], tan⁻¹ in (−[[π|2]], [[π|2]]). Example: cos⁻¹(−[[1|2]]) = [[2π|3]], an angle past [[π|2]], while sin⁻¹(−[[1|2]]) = −[[π|6]], a negative angle.'
- skill: A full turn lands on the same point
  text: 'Adding 2π (or 360°) brings an angle back to the same point of the circle. Example: −0.4115 + 2π ≈ 5.8717.'
```

## Practice ladder

```quarry-ladder
- title: 'rung 1: reading the mode from one key press'
  q: You press sin⁻¹(1) and the screen shows 90. Which mode is the calculator in, and what would the screen show in the other mode?
  steps:
  - do: 'Say what it asks: sin⁻¹(1) is the angle in [−[[π|2]], [[π|2]]] whose sine is 1. The number on the screen names that angle in the calculator''s current units.'
    because: The angle itself never changes; only its name changes with the mode, so the number reveals the mode.
  - do: 'Find the angle: sine is 1 only at the top of the unit circle, a quarter turn from the start.'
    because: Sine is the height of the point, and the highest point of a circle of radius 1 has height 1.
  - do: 'Name a quarter turn both ways: 90° in degrees, [[π|2]] ≈ 1.570796327 in radians.'
    because: A full turn is 360° or 2π, and a quarter of each is 90° or [[π|2]].
  - do: The screen shows 90, so the calculator is in degree mode.
    because: In radians a quarter turn is about 1.57, nowhere near 90.
  a: |-
    Degree mode.
    In radian mode the screen would show 1.570796327, which is [[π|2]].
  check: 'Still in degree mode, press sin(90): the screen shows 1, so 90° really has sine 1. Press π ÷ 2: the screen shows 1.570796327, the radian name of the same quarter turn.'
  visual:
    kind: unit_circle
    params:
      deg: 90
      coords: true
      label: sine 1 at the top
    caption: 'Sine is 1 only at the top of the circle, a quarter turn: 90° or about 1.5708 radians.'
  id: trigonometry/inverse-trigonometric-functions/inverse-values-on-a-calculator-and-why-one-answer-is-not-all-the-answers/ladder/rung-1-almost-trivial-reading-the-mode-from-one-key-press
- title: 'rung 2: one key press, rounded two ways'
  q: Find tan⁻¹(2.5) in degrees, rounded to the nearest tenth of a degree, and in radians, rounded to four decimal places.
  steps:
  - do: 'Say what it asks: the one angle between −90° and 90° whose tangent is 2.5, named first in degrees and then in radians.'
    because: tan⁻¹(2.5) is one value of the inverse tangent. No interval such as [0, 2π) is given, so no second answer is wanted.
  - do: 'Set degree mode and test: sin⁻¹(1) shows 90. Press tan⁻¹(2.5): the screen shows 68.19859051.'
    because: The first answer is wanted in degrees, and the key returns the principal value, a Quadrant I angle because 2.5 is positive.
  - do: 'Round to the nearest tenth: 68.2°.'
    because: In 68.19859051 the digit after the tenths place is 9, which is 5 or more, so the 1 in the tenths place goes up to 2.
  - do: 'Set radian mode and test: sin⁻¹(1) shows 1.570796327. Press tan⁻¹(2.5): the screen shows 1.19028995.'
    because: It is the same angle, now named in radians.
  - do: 'Round to four decimal places: 1.1903.'
    because: In 1.19028995 the fifth decimal digit is 8, so the fourth decimal digit, 2, goes up to 3.
  a: |-
    tan⁻¹(2.5) ≈ 68.2°
    tan⁻¹(2.5) ≈ 1.1903 radians
  check: 'In degree mode press tan(68.2): about 2.5002. In radian mode press tan(1.1903): about 2.5001. Both are 2.5 apart from the rounding. Second way: 1.19028995 × 180 ÷ π ≈ 68.19859, the degree answer before rounding.'
  visual:
    kind: point_r
    params:
      x: 2
      "y": 5
    caption: 'A terminal side through (2, 5) rises 5 for every 2 across: tangent 5 ÷ 2 = 2.5, an angle of about 68.2°.'
  id: trigonometry/inverse-trigonometric-functions/inverse-values-on-a-calculator-and-why-one-answer-is-not-all-the-answers/ladder/rung-2-one-key-press-rounded-two-ways
- title: 'rung 3: two answers for a positive sine, in degrees'
  q: Solve sin θ = 0.25 on [0°, 360°). Round each answer to the nearest tenth of a degree.
  steps:
  - do: 'Say what it asks: every angle θ from 0° up to but not including 360° whose sine is 0.25.'
    because: A full turn is wanted, so expect two answers.
  - do: 'Set degree mode and test: sin⁻¹(1) shows 90. Check that 0.25 is between −1 and 1.'
    because: The interval is written in degrees, and a sine between −1 and 1 has angles to find.
  - do: 'Press sin⁻¹(0.25): the screen shows 14.47751219. Call it α.'
    because: "0.25 is positive, so the principal value is a Quadrant I angle: the reference angle."
  - do: Sine is positive in Quadrants I and II.
    because: 'The point is above the x-axis there (All Silver Tea Cups: All in I, Sine in II).'
  - do: 'Quadrant I: θ = α ≈ 14.47751219°. Quadrant II: θ = 180° − α ≈ 165.52248781°.'
    because: In degrees a half turn is 180°, and the mirror image across the vertical axis stops α short of it.
  - do: 'Round to the nearest tenth: 14.5° and 165.5°.'
    because: In 14.47751219 the digit after the tenths place is 7, so the 4 goes up to 5. In 165.52248781 that digit is 2, so the 5 stays.
  a: |-
    θ ≈ 14.5°
    θ ≈ 165.5°
  check: 'In degree mode press sin(14.5) and sin(165.5): both show about 0.2504, which is 0.25 apart from rounding to tenths. Second way: 14.5 + 165.5 = 180, as two positive-sine answers, mirror images across the vertical axis, must add to a half turn.'
  visuals:
  - kind: unit_circle
    params:
      deg: 14.48
      coords: true
      label: θ ≈ 14.5°
    caption: 'Quadrant I: height 0.25.'
  - kind: unit_circle
    params:
      deg: 165.52
      coords: true
      label: θ ≈ 165.5°
    caption: The mirror image in Quadrant II has the same height 0.25.
  id: trigonometry/inverse-trigonometric-functions/inverse-values-on-a-calculator-and-why-one-answer-is-not-all-the-answers/ladder/rung-3-two-answers-for-a-positive-sine-in-degrees
- title: 'rung 4: two answers for a positive cosine, a different mirror'
  q: Solve cos t = 0.3 on [0, 2π). Round each answer to four decimal places.
  steps:
  - do: 'Say what it asks: every angle t in one full turn, from 0 up to but not including 2π, whose cosine is 0.3.'
    because: Cosine is the left-right position of the point on the unit circle, and a full turn passes the position 0.3 twice.
  - do: 'Set radian mode and test: sin⁻¹(1) shows 1.570796327. Check that 0.3 is between −1 and 1.'
    because: The interval uses π, and a cosine between −1 and 1 has angles to find.
  - do: 'Press cos⁻¹(0.3): the screen shows 1.266103673. Call it α.'
    because: "0.3 is positive, so the principal value, which lies in [0, π], is in Quadrant I: it is the reference angle."
  - do: Cosine is positive in Quadrants I and IV.
    because: 'The point is right of the vertical axis there (All Silver Tea Cups: Cosine in IV).'
  - do: 'Quadrant I: t = α ≈ 1.266103673. Quadrant IV: type 2π − cos⁻¹(0.3), which shows 5.017081634.'
    because: 'Mirroring the point across the x-axis keeps its left-right position 0.3, and the mirror stops α short of a full turn: 2π − α. The sine pattern π − α would mirror across the vertical axis and give cosine −0.3.'
  - do: 'Round to four decimal places: 1.2661 and 5.0171.'
    because: In 1.266103673 the fifth decimal digit is 0, so 1.2661 stays. In 5.017081634 the fifth decimal digit is 8, so the 0 before it goes up to 1.
  a: |-
    t ≈ 1.2661
    t ≈ 5.0171
  check: 'Press cos(1.2661) and cos(5.0171): both show 0.3000 when rounded to four decimal places. Second way: 1.2661 + 5.0171 = 6.2832 ≈ 2π, as two cosine answers, mirror images across the x-axis, must add to a full turn.'
  visuals:
  - kind: unit_circle
    params:
      deg: 72.54
      coords: true
      label: t ≈ 1.2661
    caption: 'Quadrant I: left-right position 0.3.'
  - kind: unit_circle
    params:
      deg: 287.46
      coords: true
      label: t ≈ 5.0171
    caption: The mirror image across the x-axis, in Quadrant IV, has the same left-right position 0.3.
  id: trigonometry/inverse-trigonometric-functions/inverse-values-on-a-calculator-and-why-one-answer-is-not-all-the-answers/ladder/rung-4-two-answers-for-a-positive-cosine-a-different-mirror
- title: 'rung 5: a negative sine, where the calculator''s answer is outside the interval'
  q: Solve sin t = −0.4 on [0, 2π). Round each answer to four decimal places.
  steps:
  - do: 'Say what it asks: every angle t in one full turn, from 0 up to but not including 2π, whose sine is −0.4, a height below the center.'
    because: A full turn is wanted, so expect two answers, both below the x-axis.
  - do: 'Set radian mode and test: sin⁻¹(1) shows 1.570796327. Check that −0.4 is between −1 and 1.'
    because: The interval uses π, and a sine between −1 and 1 has angles to find.
  - do: 'Notice what sin⁻¹(−0.4) shows: −0.4115168461. It is negative, so it is not in [0, 2π) at all.'
    because: The principal value of sin⁻¹ for a negative number is a clockwise angle between −[[π|2]] and 0.
  - do: 'Find α from the positive number: sin⁻¹(0.4) shows 0.4115168461.'
    because: The reference angle is acute and positive, and the key on |k| = 0.4 gives it directly.
  - do: Sine is negative in Quadrants III and IV.
    because: The point is below the x-axis there; sine is positive only in Quadrants I and II.
  - do: 'Quadrant III: type π + sin⁻¹(0.4), which shows 3.553109500. Quadrant IV: type 2π − sin⁻¹(0.4), which shows 5.871668461.'
    because: π + α goes α past a half turn, landing below the x-axis on the left; 2π − α stops α short of a full turn, landing below the x-axis on the right.
  - do: 'Round to four decimal places: 3.5531 and 5.8717.'
    because: In 3.553109500 the fifth decimal digit is 0, so 3.5531 stays. In 5.871668461 the fifth decimal digit is 6, so the 6 before it goes up to 7.
  a: |-
    t ≈ 3.5531
    t ≈ 5.8717
  check: 'Press sin(3.5531) and sin(5.8717): both show −0.4000 when rounded to four decimal places. Second way: add a full turn to the calculator''s own answer: −0.4115168461 + 2π ≈ 5.8717, the Quadrant IV answer.'
  visual:
    kind: graph
    params:
      fn: sin
      xr:
      - -1.6
      - 6.3
      yr:
      - -1.5
      - 1.5
      compare:
        fn: line
        m: 0
        c: -0.4
      points:
      - - -0.4115
        - -0.4
        - 'calculator: −0.4115'
      - - 3.5531
        - -0.4
        - "3.5531"
      - - 5.8717
        - -0.4
        - "5.8717"
    caption: The calculator's crossing lies left of 0, outside the interval; the two crossings inside one turn are the answers.
  id: trigonometry/inverse-trigonometric-functions/inverse-values-on-a-calculator-and-why-one-answer-is-not-all-the-answers/ladder/rung-5-a-negative-sine-where-the-calculator-s-answer-is-outside-the-interval
- title: 'rung 6: a negative cosine, where the calculator''s answer is not the reference angle'
  q: Solve cos θ = −0.7 on [0°, 360°). Round each answer to the nearest tenth of a degree.
  steps:
  - do: 'Say what it asks: every angle θ from 0° up to but not including 360° whose cosine, the left-right position on the unit circle, is −0.7.'
    because: A full turn is wanted, so expect two answers, both left of the vertical axis.
  - do: 'Set degree mode and test: sin⁻¹(1) shows 90. Check that −0.7 is between −1 and 1.'
    because: The interval is in degrees, and a cosine between −1 and 1 has angles to find.
  - do: 'Notice what cos⁻¹(−0.7) shows: 134.427004. It is one answer, but it is not the reference angle, because it is bigger than 90°.'
    because: The principal value of cos⁻¹ lies in [0°, 180°], and a negative input lands past 90°, in Quadrant II.
  - do: 'Find α from the positive number: cos⁻¹(0.7) shows 45.572996.'
    because: The reference angle is acute, and the key on |k| = 0.7 gives it directly.
  - do: Cosine is negative in Quadrants II and III.
    because: 'The point is left of the vertical axis there (All Silver Tea Cups: cosine is positive only in I and IV).'
  - do: 'Quadrant II: θ = 180° − α ≈ 180 − 45.572996 = 134.427004°. Quadrant III: θ = 180° + α ≈ 180 + 45.572996 = 225.572996°.'
    because: "180° − α stops α short of a half turn; 180° + α goes α past it. The Quadrant II answer matches the calculator's 134.427004, as it should."
  - do: 'Round to the nearest tenth: 134.4° and 225.6°.'
    because: In 134.427004 the digit after the tenths place is 2, so 134.4 stays. In 225.572996 that digit is 7, so the 5 goes up to 6.
  a: |-
    θ ≈ 134.4°
    θ ≈ 225.6°
  check: 'In degree mode press cos(134.4) and cos(225.6): both show about −0.6997, which is −0.7 apart from rounding to tenths. Second way: 134.4 + 225.6 = 360, as two cosine answers must add to a full turn. The tempting move of treating 134.427 as α gives 180 + 134.427 = 314.427°, whose cosine is +0.7, the wrong sign.'
  visuals:
  - kind: unit_circle
    params:
      deg: 134.43
      coords: true
      label: θ ≈ 134.4°
    caption: 'Quadrant II: left-right position −0.7, the calculator''s own answer.'
  - kind: unit_circle
    params:
      deg: 225.57
      coords: true
      label: θ ≈ 225.6°
    caption: 'Quadrant III: the mirror image across the x-axis, the same left-right position −0.7.'
  id: trigonometry/inverse-trigonometric-functions/inverse-values-on-a-calculator-and-why-one-answer-is-not-all-the-answers/ladder/rung-6-a-negative-cosine-where-the-calculator-s-answer-is-not-the-reference-angle
- title: 'rung 7: the hardest, a negative tangent'
  q: Solve tan t = −2 on [0, 2π). Round each answer to four decimal places.
  steps:
  - do: 'Say what it asks: every angle t in one full turn, from 0 up to but not including 2π, whose tangent is −2.'
    because: A full turn is wanted, and tan t = k has two answers in a full turn for every k.
  - do: 'Set radian mode and test: sin⁻¹(1) shows 1.570796327. Skip the −1 to 1 check.'
    because: Tangent is [[y|x]], a slope, and a slope can be any real number, so tan t = k always has answers.
  - do: 'Notice what tan⁻¹(−2) shows: −1.107148718. It is negative, so it is outside [0, 2π).'
    because: The principal value of tan⁻¹ lies in (−[[π|2]], [[π|2]]), and a negative input gives a clockwise angle.
  - do: 'Find α from the positive number: tan⁻¹(2) shows 1.107148718.'
    because: The key on the positive number gives the acute reference angle.
  - do: Tangent is negative in Quadrants II and IV.
    because: Tangent is [[y|x]]. In Quadrant II, y is positive and x negative; in Quadrant IV, y is negative and x positive. A positive divided by a negative, or a negative divided by a positive, is negative.
  - do: 'Quadrant II: type π − tan⁻¹(2), which shows 2.034443936. Quadrant IV: type 2π − tan⁻¹(2), which shows 5.176036589.'
    because: π − α stops α short of a half turn; 2π − α stops α short of a full turn.
  - do: 'Round to four decimal places: 2.0344 and 5.1760.'
    because: In 2.034443936 the fifth decimal digit is 4, so 2.0344 stays. In 5.176036589 the fifth decimal digit is 3, so 5.1760 stays; write the final 0 to show four places.
  a: |-
    t ≈ 2.0344
    t ≈ 5.1760
  check: 'Press tan(2.0344) and tan(5.1760): both show about −2.0002, which is −2 apart from rounding. Second way: add a half turn and a full turn to the calculator''s own answer: −1.107148718 + π ≈ 2.0344 and −1.107148718 + 2π ≈ 5.1760. A half turn moves the point to the opposite side of the circle, where x and y both change sign and [[y|x]] stays the same.'
  visual:
    kind: graph
    params:
      fn: tan
      xr:
      - 0
      - 6.3
      yr:
      - -4
      - 4
      compare:
        fn: line
        m: 0
        c: -2
      marks:
      - asymptotes
      points:
      - - 2.0344
        - -2
        - "2.0344"
      - - 5.176
        - -2
        - "5.1760"
    caption: The level line y = −2 crosses the tangent graph twice in one turn, at about 2.0344 and 5.1760, each in a branch where tangent is negative.
  id: trigonometry/inverse-trigonometric-functions/inverse-values-on-a-calculator-and-why-one-answer-is-not-all-the-answers/ladder/rung-7-the-hardest-a-negative-tangent
```

## Flash cards

```quarry-flash
- id: trigonometry/inverse-trigonometric-functions/inverse-values-on-a-calculator-and-why-one-answer-is-not-all-the-answers/flash/why-does-the-sin1-key-show
  q: Why does the sin⁻¹ key show only one angle?
  a: 'A key must print one number, so sin⁻¹ gives the principal value: the one angle in [−[[π|2]], [[π|2]]] with that sine. When a question wants every angle in a full turn, you find the second one yourself when there is one: an input of 1 or −1 has only one angle per turn.'
- id: trigonometry/inverse-trigonometric-functions/inverse-values-on-a-calculator-and-why-one-answer-is-not-all-the-answers/flash/what-one-press-tells-you-whether
  q: What one press tells you whether the calculator is in degrees or radians?
  a: |-
    Press sin⁻¹(1).
    Radian mode shows 1.570796327, which is [[π|2]].
    Degree mode shows 90.
- id: trigonometry/inverse-trigonometric-functions/inverse-values-on-a-calculator-and-why-one-answer-is-not-all-the-answers/flash/on-0-2-how-many-solutions
  q: On [0, 2π), how many solutions does sin t = k have?
  a: |-
    Two when −1 < k < 1: a level line at height k cuts the unit circle twice.
    One when k = 1 or k = −1: the line touches the circle only at the top or the bottom.
    None when k < −1 or k > 1: the line misses the circle.
```
