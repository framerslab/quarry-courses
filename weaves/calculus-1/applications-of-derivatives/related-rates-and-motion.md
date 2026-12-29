---
id: "0df20624-6d54-5a3f-98de-3ce600836104"
slug: related-rates-and-motion
title: Related rates and motion
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: calculus-1/applications-of-derivatives/related-rates-and-motion
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Related rates and motion

## In plain words

Picture pulling one end of a taut rope across a pulley: the distance you pull down and the height the crate rises are locked together by the rope's fixed length, so changing one at a certain rate immediately fixes the rate of the other. **Related rates** problems extend that idea, connecting the signed rates of change of two or more linked quantities (such as length, area, volume, or position) by differentiating one shared differentiable relation (such as a geometric, physical, or algebraic equation) with respect to time t. A signed rate such as [[dy|dt]] records both magnitude and direction (a positive rate indicates instantaneous increase, and a negative rate indicates instantaneous decrease), whereas speed |v| is the nonnegative magnitude of velocity. When a ladder slides down a wall, its horizontal base x(t) and vertical height y(t) stay bound by x² + y² = L² at every instant, so their signed rates [[dx|dt]] and [[dy|dt]] stay linked by the Chain Rule. Along a straight line, position s(t) differentiates to velocity v(t) = s'(t) (with speed |v(t)|) and again to acceleration a(t) = v'(t).

## Picture

```quarry-visual
kind: triangle
params:
  hi:
  - opp
  - adj
  - hyp
  labels:
    opp: y(t)
    adj: x(t)
    hyp: "13 ft"
caption: As base x(t) slides right, fixed hypotenuse 13 ft forces height y(t) down via x² + y² = 169.
```

![A right triangle with the angle θ, its opposite side y(t), its adjacent side x(t) and its hypotenuse 13 ft, with the opposite side, adjacent side and hypotenuse highlighted.](./assets/diagrams/related-rates-and-motion-picture-1.svg)

## Why it works

Because every changing measurement is an implicit function of time t, a constraint such as x(t)² + y(t)² = 169 holds throughout the motion (while x = 5 is a single-instant snapshot value); differentiating the ongoing relation with respect to t triggers the Chain Rule on every variable and links their rates directly.

## The rule

Rectilinear motion: v(t) = s'(t), speed = |v(t)|, a(t) = v'(t) = s''(t). Related rates: when differentiable functions x(t) and y(t) satisfy a differentiable relation F(x(t), y(t)) = C, apply [[d|dt]] implicitly via the Chain Rule before substituting snapshot values into the governing equation at the target instant, then solve for the target rate when its coefficient is nonzero and all other variables and rates appearing in the differentiated equation are known (or eliminated or determined by additional constraints).

## How to do it

1. Sketch the figure; label changing lengths or angles with variables and fixed lengths with numbers.
2. Write the given rate(s) (with negative signs for decreasing quantities) and the target rate.
3. Write an equation connecting the variables without using snapshot values.
4. Differentiate both sides with respect to t, attaching [[dx|dt]], [[dy|dt]], or [[dr|dt]] via the Chain Rule.
5. Substitute snapshot measurements (finding missing ones from the original equation) and solve for the unknown rate with units.

## Worked example

```quarry-example
id: calculus-1/applications-of-derivatives/related-rates-and-motion/example
title: A 13-foot sliding ladder
q: A 13-foot ladder rests against a vertical wall. Its base is pulled away from the wall at 2 ft/s. How fast is the top of the ladder sliding down the wall when the base is 5 ft from the wall?
steps:
- do: 'Relate base x(t) and height y(t) with the fixed length 13: x² + y² = 169.'
  because: The ladder, wall, and floor form a right triangle at every instant.
- do: 'Differentiate both sides with respect to t: 2x [[dx|dt]] + 2y [[dy|dt]] = 0, so [[dy|dt]] = −[[x|y]] [[dx|dt]].'
  because: Both x and y depend on t, while 169 is constant.
- do: 'At the snapshot x = 5, find y = √{169 − 25} = 12 ft, and substitute [[dx|dt]] = 2: [[dy|dt]] = −[[5|12]](2) = −[[5|6]] ft/s.'
  because: Solving 5² + y² = 169 with height y > 0 gives the positive Pythagorean root y = √{144} = 12 ft; substituting x = 5, y = 12, and [[dx|dt]] = 2 then yields [[dy|dt]] = −[[5|6]] ft/s, where the negative sign shows the top moves downward.
a: Sliding down at [[5|6]] ft/s ([[dy|dt]] = −[[5|6]] ft/s).
check: Measuring time t from the snapshot with x(t) = 5 + 2t gives y(t) = √{169 − (5 + 2t)²} and y(0) = 12. Rationalizing the height difference quotient yields [[y(t) − y(0)|t]] = [[−20 − 4t|√{169 − (5 + 2t)²} + 12]], which tends to [[−20|12 + 12]] = −[[5|6]] ≈ −0.833 ft/s as t → 0 (close to, though slightly less steep than, the short-interval average of about −0.853 ft/s over the next 0.1 s as the ladder speeds up).
```

## The trap

Substituting x = 5 into x² + y² = 169 before differentiating, which gives 25 + y² = 169 and forces [[dy|dt]] = 0. Snapshot values belong only after taking [[d|dt]].

## Other ways to see it

```quarry-ways
- label: Speeding up versus slowing down
  text: Velocity v(t) tells direction (+ right, − left), while speed |v(t)| ignores sign. An object speeds up when v(t) · a(t) > 0 (strictly same nonzero sign, giving [[d|dt]]|v(t)| > 0) and slows down when v(t) · a(t) < 0 (opposite nonzero signs, giving [[d|dt]]|v(t)| < 0). If v(t) ≠ 0 and a(t) = 0, the instantaneous rate of change of speed is 0; if v(t) = 0, the sign test does not apply.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 2
        - 4
        - 2
        - v > 0
      - - 0
        - 1
        - 3
        - 1
        - a > 0
      - - 0
        - -1
        - 4
        - -1
        - v > 0
      - - 0
        - -2
        - -3
        - -2
        - a < 0
      guides:
      - - 0
        - -3
        - 0
        - 3
      angle: []
    caption: Same-direction v and a (top) speed motion up; opposing v and a (bottom) slow motion down.
- label: Unit-checking every differentiated equation
  text: Units act as a built-in error detector in related rates. In [[dA|dt]] = 2πr [[dr|dt]], r is in cm and [[dr|dt]] is in cm/s, so their product is in cm²/s, matching area per second. Missing a chain-rule factor like [[dr|dt]] immediately leaves the units unbalanced.
- label: Reducing extra variables before differentiating
  text: When a geometric formula links two changing dimensions, such as radius r and height h in a cone V = [[π|3]] r² h, differentiating directly introduces two rates ([[dr|dt]] and [[dh|dt]]). Substituting a geometric relation first, such as r = [[1|2]] h from similar triangles, rewrites V = [[π|12]] h³ so differentiating gives [[dV|dt]] = [[π|4]] h² [[dh|dt]], connecting the one unknown rate straight to the given volume rate.
```

## Ways to say and write it

```quarry-forms
words: for a fixed-length ladder with y ≠ 0, the rate of change of y with respect to time equals minus x over y times the rate of change of x
sentence: Differentiating a constraint with respect to time produces a rate equation relating the derivatives of the participating variables (allowing you to solve for a target rate wherever its coefficient is nonzero and the other terms are known).
math:
- v(t) = [[ds|dt]]
- a(t) = [[dv|dt]]
- "2x [[dx|dt]] + 2y [[dy|dt]] = 0"
analogy: Pulling the base of a sliding ladder forces the top to move with an instantaneous velocity ratio [[dy/dt|dx/dt]] = −[[x|y]] (when dx/dt ≠ 0 and y ≠ 0) that changes with position (for instance, −[[5|12]] at the snapshot x = 5, y = 12).
```

## Strategy

```quarry-strategy
title: Solving a related rates problem
steps:
- Separate constants (never change) from variables (change over time).
- Relate variables with one equation (Pythagorean, area, volume, trig, or similar triangles).
- Differentiate with respect to t, then plug in snapshot values.
flow:
- ask: Does your equation contain a variable whose rate is neither given nor asked for?
  "yes": Eliminating that extra variable before differentiating (for example via similar triangles r = [[h|3]]) is the standard move; you can also keep it when its coefficient vanishes at the snapshot or when a second differentiated constraint determines its rate.
  "no": Differentiate both sides with respect to t and substitute snapshot values.
```

## Common mistakes

```quarry-counter
- wrong: For a conical tank with V = [[π|3]] r² h whose height h is rising, plug in the snapshot h = 6 first to get V = 2πr² before differentiating.
  why: Replacing a changing variable h with a snapshot number treats [[dh|dt]] as 0 and drops its contribution to [[dV|dt]].
  right: Differentiate V = [[π|3]] r² h with respect to t (or eliminate r using similar triangles first) before substituting h = 6.
- wrong: A particle with a(t) < 0 is always slowing down.
  why: If v(t) < 0 as well, negative acceleration makes velocity more negative and increases speed |v(t)|.
  right: 'Compare the signs of v(t) and a(t): same nonzero sign means speeding up, opposite signs means slowing down.'
```

## Tips

- Write a negative sign on any given rate whose quantity is shrinking (such as water draining out or distance shortening).
- Keep changing quantities as variables inside the governing equation until after differentiating with respect to t; snapshot values may be used separately beforehand to find missing snapshot coordinates (such as the ladder's height from its base distance) without substituting them into the equation being differentiated.

## Reminders

```quarry-remind
- skill: Chain Rule and implicit derivatives
  text: Differentiating a function of a time-varying quantity u(t) with respect to t multiplies by [[du|dt]].
- skill: Pythagorean, area, and volume formulas
  text: 'Right triangle: x² + y² = z²; circle: A = πr²; cone: V = [[1|3]]πr²h.'
```

## Practice ladder

```quarry-ladder
- id: calculus-1/applications-of-derivatives/related-rates-and-motion/ladder/rung-1-motion-speeding-up
  title: 'Rung 1: velocity, acceleration, and speeding up'
  q: A particle moves along a line with position s(t) = t³ − 9t² + 15t (meters, t ≥ 0). Find v(2) and a(2), and state whether the particle is speeding up or slowing down at t = 2.
  steps:
  - do: 'Differentiate twice: v(t) = 3t² − 18t + 15 and a(t) = 6t − 18.'
    because: Velocity is s'(t) and acceleration is v'(t).
  - do: 'Evaluate at t = 2: v(2) = 12 − 36 + 15 = −9 m/s and a(2) = 12 − 18 = −6 m/s². Because both are negative, the particle is speeding up.'
    because: Acceleration pushes in the same direction the particle is already moving.
  a: v(2) = −9 m/s, a(2) = −6 m/s²; speeding up.
  check: Because v(t) is continuous and v(2) = −9 < 0, we have v(t) < 0 throughout a neighborhood of t = 2, so speed equals |v(t)| = −v(t) near t = 2. Differentiating gives [[d|dt]]|v(t)| = −a(t), whose value at t = 2 is −a(2) = −(−6) = 6 m/s² > 0, confirming that speed is increasing at t = 2 (illustrated by speed rising from 9 m/s to 9.57 m/s at t = 2.1).
- id: calculus-1/applications-of-derivatives/related-rates-and-motion/ladder/rung-2-expanding-circle
  title: 'Rung 2: expanding ripple on a pond'
  q: A circular ripple's radius grows at [[dr|dt]] = 3 cm/s. How fast is the enclosed area growing when r = 7 cm?
  steps:
  - do: 'Differentiate A = πr² with respect to t: [[dA|dt]] = 2πr [[dr|dt]].'
    because: Chain Rule attaches [[dr|dt]] when differentiating r².
  - do: 'Substitute r = 7 and [[dr|dt]] = 3: [[dA|dt]] = 2π(7)(3) = 42π cm²/s.'
    because: The instantaneous rate equals the circumference 14π times radial growth speed 3.
  a: "42π cm²/s"
  check: Measuring time t from the snapshot with constant radial speed 3 cm/s gives r(t) = 7 + 3t and A(t) = π(7 + 3t)² = π(49 + 42t + 9t²), whose derivative at t = 0 is 42π cm²/s (and the units cm · (cm/s) = cm²/s match area per second).
- id: calculus-1/applications-of-derivatives/related-rates-and-motion/ladder/rung-3-conical-tank
  title: 'Rung 3: filling a conical water tank'
  q: Water pours into a vertex-down conical tank of radius 4 m and height 12 m at 6 m³/min. How fast is the water depth h rising when h = 6 m?
  steps:
  - do: Use similar triangles [[r|h]] = [[4|12]] = [[1|3]] to write r = [[h|3]], so V = [[1|3]]π([[h|3]])²h = [[π|27]]h³.
    because: Taking a half-axial vertical cross-section of the inverted cone forms two similar right triangles (water triangle of legs r and h inside full-tank triangle of legs 4 and 12), giving [[r|h]] = [[4|12]] = [[1|3]] (as in the refresher); substituting r = [[h|3]] leaves V in terms of h alone.
  - do: 'Differentiate with respect to t: [[dV|dt]] = [[π|9]]h² [[dh|dt]].'
    because: '[[d|dt]](h³) = 3h² [[dh|dt]], and [[3|27]] = [[1|9]].'
  - do: 'Plug in [[dV|dt]] = 6 and h = 6: 6 = [[π|9]](36) [[dh|dt]] = 4π [[dh|dt]], so [[dh|dt]] = [[3|2π]] m/min.'
    because: Dividing the inflow rate by the water surface area 4π yields the vertical rise rate.
  a: '[[3|2π]] m/min'
  check: From V(h) = [[π|27]]h³, differentiating with respect to h gives [[dV|dh]] = [[π|9]]h². At h = 6 m, [[dV|dh]] = [[π|9]](36) = 4π m² (matching the water surface area π(2)² = 4π m²), so [[dh|dt]] = [[dV/dt|dV/dh]] = [[6|4π]] = [[3|2π]] m/min.
```

## Flash cards

```quarry-flash
- id: calculus-1/applications-of-derivatives/related-rates-and-motion/flash/related-rates
  q: related rates
  a: Problems that link the time derivatives of two or more changing quantities by differentiating a connecting equation with respect to time t.
- id: calculus-1/applications-of-derivatives/related-rates-and-motion/flash/speeding-up-rule
  q: How do the signs of velocity v(t) and acceleration a(t) tell whether a particle is speeding up?
  a: It speeds up when v(t) · a(t) > 0 (strictly same nonzero sign, so [[d|dt]]|v(t)| > 0) and slows down when v(t) · a(t) < 0 (opposite nonzero signs, so [[d|dt]]|v(t)| < 0). When v(t) ≠ 0 and a(t) = 0, the instantaneous rate of change of speed is 0, and when v(t) = 0, the sign test does not apply.
- id: calculus-1/applications-of-derivatives/related-rates-and-motion/flash/snapshot-timing
  q: When should snapshot numbers be substituted in a related rates problem?
  a: Substitute snapshot values into the governing equation only after differentiating it with respect to t, keeping every changing quantity as a variable until then (you can use snapshot values beforehand in a separate calculation to find a missing snapshot value, such as solving for y = 12 from x = 5, without plugging them into the equation before differentiating).
```
