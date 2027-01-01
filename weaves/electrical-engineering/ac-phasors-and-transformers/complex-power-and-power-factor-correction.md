---
id: be42674b-8b2d-5570-a297-f1283f2bbab6
slug: complex-power-and-power-factor-correction
title: Complex power and power factor correction
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/ac-phasors-and-transformers/complex-power-and-power-factor-correction
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Complex power and power factor correction

## In plain words

A coil in a motor borrows energy to build its magnetic field and hands it back a quarter cycle later, over and over. That traffic does no lasting work, yet its current runs through every wire on the way. So a supply is described by three amounts. **Real power**, P, is the average rate at which energy is used, in watts (W). **Reactive power**, Q, measures the borrowing and returning, in volt-amperes reactive (var), plus for a coil and minus for a capacitor. **Apparent power** is RMS volts times RMS amperes, in volt-amperes (VA), and it sets the current the wires must carry. The three are the sides of a right triangle. A capacitor beside the coil lends when the coil borrows, so the traffic stays between them and the supply carries less current.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 0
    - 6
    - 0
    - P
  - - 6
    - 0
    - 6
    - 8
    - Q
  - - 0
    - 0
    - 6
    - 8
    - '|S|'
  guides: []
  angle:
  - - 0
    - 2
    - θ
caption: 'The power triangle of a coil-like load. One square is 10: P = 60 W, Q = 80 var, |S| = 100 VA, and cos θ = 0.6.'
```

![P from (0, 0) to (6, 0). Q from (6, 0) to (6, 8). |S| from (0, 0) to (6, 8). Angle θ between P and |S|.](./assets/diagrams/complex-power-and-power-factor-correction-picture-1.svg)

## Why it works

Take RMS phasors, the voltage at the angle θ_{v} and the current at θ_{i}. Multiplying them would add the angles, but power depends on their difference. The conjugate I^{*} is I with the sign of its angle flipped, so VI^{*} has the angle θ_{v} − θ_{i} = θ and the size V_{rms}I_{rms}. Its real part is V_{rms}I_{rms} cos θ, the average power. For loads in parallel the voltage is shared and the currents add, so the products VI^{*} add too. That is why a capacitor's negative Q cancels a coil's positive Q and leaves P alone.

## The rule

With V and I as RMS phasors, the **complex power** of a load is S = VI^{*} = P + jQ. Its size |S| = V_{rms}I_{rms} is the apparent power, P = |S| cos θ, and Q = |S| sin θ, which is positive for a coil and negative for a capacitor. In a circuit P adds, Q adds and S adds, but the sizes |S| do not. To bring a lagging load with P above 0 from the angle θ_{1} down to a smaller θ_{2}, with the same V_{rms} and ω across it as before, put C = [[P(tan θ_{1} − tan θ_{2})|ωV_{rms}²]] in parallel with it.

## How to do it

1. Write V and I as RMS phasors, flip the sign of the current's angle, and multiply: S = VI^{*}. Read P and Q as its two parts.
2. If you are given P and a power factor above 0 instead, find |S| = P ÷ cos θ and Q = P tan θ, positive when the current lags.
3. For several loads in parallel, add the P values, add the Q values with their signs, and then find |S|.
4. To correct a power factor, find the Q you may keep, P tan θ_{2}. The capacitor cancels the rest.
5. A capacitor across V_{rms} takes −ωCV_{rms}² var. Set the size, ωCV_{rms}², equal to the var it has to cancel, and solve for C.

## Worked example

```quarry-example
id: electrical-engineering/ac-phasors-and-transformers/complex-power-and-power-factor-correction/example
title: Raising a power factor from 0.6 to 0.8
q: On paper, a 20 V RMS supply with ω = 500 rad/s feeds a load that takes 60 W at a power factor of 0.6 lagging. What capacitor in parallel raises the power factor to 0.8 lagging, and what happens to the supply current?
steps:
- do: 'Before: |S| = 60 ÷ 0.6 = 100 VA, Q = √{100² − 60²} = 80 var, and the current is 100 ÷ 20 = 5 A.'
  because: P, Q and |S| are the sides of a right triangle, and |S| = V_{rms}I_{rms}. Q is positive because the current lags.
- do: 'After: |S| = 60 ÷ 0.8 = 75 VA, Q = √{75² − 60²} = 45 var, and the current is 75 ÷ 20 = 3.75 A.'
  because: The load gets the same 60 W. The capacitor takes no real power.
- do: The capacitor must cancel 80 − 45 = 35 var.
  because: In parallel, reactive powers add with their signs.
- do: C = [[35|500 · 20²]] = [[35|200,000]] = 0.000175 F.
  because: The capacitor's current is ωCV_{rms}, so its reactive power has the size ωCV_{rms}².
a: C = 175 μF, and the supply current falls from 5 A to 3.75 A
check: 'With currents: the load takes 3 − j4 A and the capacitor takes j(500)(0.000175)(20) = j1.75 A. Together 3 − j2.25 A, whose size is √{9 + 5.0625} = 3.75 A.'
visual:
  kind: vector_plane
  params:
    arrows:
    - - 0
      - 0
      - 6
      - 0
      - P
    - - 0
      - 0
      - 6
      - 4.5
      - S
    - - 6
      - 0
      - 6
      - 4.5
      - "45"
    - - 6
      - 8
      - 6
      - 4.5
      - "35"
    guides:
    - - 0
      - 0
      - 6
      - 8
    angle: []
  caption: One square is 10. The dashed side is the 100 VA from before, and S is the 75 VA after. The capacitor takes 35 var off the 80, which leaves 45. P stays at 60 W.
```

## The trap

Forgetting the conjugate. V = 16 ∠ 20° V and I = 2.5 ∠ −10° A multiply to 40 ∠ 10°, but the load's angle is 30°. Flip the current's angle first: VI^{*} = 40 ∠ 30° VA.

## Other ways to see it

```quarry-ways
- label: As a triangle
  text: 'Draw P to the right. Draw Q upward for a coil and downward for a capacitor. The slanted side is the apparent power, and the angle at the corner is the θ of the power factor. Two loads fed side by side join their triangles corner to corner: the P sides add and the Q sides add, and the new slanted side is drawn last.'
- label: As two shares of the current
  text: Split the current into a part in step with the voltage and a part at a right angle to it. The first part times the voltage is P. The second times the voltage is the size of Q, which counts as plus when the current lags. The wire feels both parts at once. When the current lags, a capacitor of the right size beside the load supplies the whole second part, and then the long wire carries only the first. A smaller one takes some of it off.
- label: With small numbers
  text: A load takes 3 W and 4 var at 1 V RMS. Its current is √{3² + 4²} = 5 A. A capacitor beside it that takes −4 var cancels the 4 var. The supply now gives 3 W at 1 V, which needs 3 A. The load gets the same 3 W and the wire carries 40% less current.
```

## Common mistakes

```quarry-counter
- wrong: Loads of 50 VA and 30 VA in parallel need 80 VA from the supply.
  why: Apparent powers are lengths of slanted sides that may point in different directions. They add up only when the two loads have the same angle.
  right: Add P and Q first. For 40 W with 30 var and 24 W with −18 var the supply gives about 65.1 VA.
- wrong: Correcting the power factor makes the motor use fewer watts.
  why: The motor has the same voltage across it as before, so it takes the same current and the same P. The capacitor changes what the supply wires carry.
  right: P into the motor stays the same. The supply current falls, so less energy is lost as heat in the wires that feed it.
```

## Tips

- The unit names the quantity: W for real power, var for reactive power, VA for apparent power.
- More capacitance is not always better. Past a power factor of 1 the current leads and starts to grow again.
- I_{rms}² times Z gives P + jQ in one step.
- On paper only: real correction capacitors sit across the mains, and they can hold their charge after the power is off. Either can kill.

## Reminders

```quarry-remind
- skill: RMS values and AC power factor
  text: P = V_{rms}I_{rms} cos θ, with θ the voltage's angle minus the current's.
- skill: Conjugates
  text: The conjugate of a + jb is a − jb, and the conjugate of r ∠ θ is r ∠ −θ. A number times its conjugate is its size squared.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/ac-phasors-and-transformers/complex-power-and-power-factor-correction/ladder/rung-1-the-third-side
  title: 'Rung 1: the third side'
  q: A small motor takes 35 W and 12 var, with its current lagging. Find its apparent power and power factor.
  steps:
  - do: '|S| = √{35² + 12²} = √{1,369} = 37 VA.'
    because: P and Q are at right angles, so the Pythagorean theorem gives the third side.
  - do: The power factor is [[35|37]] ≈ 0.946, lagging.
    because: cos θ is the side along θ over the slanted side, P ÷ |S|.
  a: "37 VA, and about 0.946 lagging"
  check: The angle is arctan([[12|35]]) ≈ 18.9°, and cos 18.9° ≈ 0.946. Then 37 sin 18.9° ≈ 12 var.
- id: electrical-engineering/ac-phasors-and-transformers/complex-power-and-power-factor-correction/ladder/rung-2-from-phasors
  title: 'Rung 2: from phasors'
  q: A load has the RMS phasors V = 16 ∠ 20° V and I = 2.5 ∠ −10° A. Find P and Q.
  steps:
  - do: I^{*} = 2.5 ∠ 10° A.
    because: The conjugate flips the sign of the angle.
  - do: S = (16 ∠ 20°)(2.5 ∠ 10°) = 40 ∠ 30° VA.
    because: Sizes multiply and angles add, which makes 20° − (−10°) = 30°.
  - do: P = 40 cos 30° ≈ 34.6 W and Q = 40 sin 30° = 20 var.
    because: P is the real part of S and Q is its imaginary part.
  a: P ≈ 34.6 W and Q = 20 var, a lagging load
  check: Z = V ÷ I = 6.4 ∠ 30° Ω has the real part 6.4 cos 30° ≈ 5.54 Ω, and 2.5² · 5.54 ≈ 34.6 W. Its imaginary part is 6.4 sin 30° = 3.2 Ω, and 2.5² · 3.2 = 20 var.
- id: electrical-engineering/ac-phasors-and-transformers/complex-power-and-power-factor-correction/ladder/rung-3-two-loads-side-by-side
  title: 'Rung 3: two loads side by side'
  q: Load A takes 40 W and 30 var with its current lagging. Load B, in parallel, takes 24 W at a power factor of 0.8 leading. Find the apparent power and the power factor the supply sees.
  steps:
  - do: Load B has |S| = 24 ÷ 0.8 = 30 VA and Q = −√{30² − 24²} = −18 var.
    because: A leading current makes Q negative.
  - do: Together P = 40 + 24 = 64 W and Q = 30 − 18 = 12 var.
    because: P adds and Q adds, each with its sign.
  - do: '|S| = √{64² + 12²} ≈ 65.1 VA, and the power factor is 64 ÷ 65.1 ≈ 0.983.'
    because: The size of the sum is found after the parts are added.
  a: About 65.1 VA at about 0.983 lagging
  check: Add the currents instead. At 1 V RMS, load A would draw 40 − j30 A and load B 24 + j18 A. Together that is 64 − j12 A, of size √{4,240} ≈ 65.1 A, and the minus sign says that it lags. Then 64 ÷ 65.1 ≈ 0.983.
- id: electrical-engineering/ac-phasors-and-transformers/complex-power-and-power-factor-correction/ladder/rung-4-all-the-way-to-1
  title: 'Rung 4: all the way to 1'
  q: A coil of 4 mH with 6 Ω of resistance in series runs from 10 V RMS at ω = 2,000 rad/s. What capacitor across it makes the power factor 1, and what is the supply current then?
  steps:
  - do: Z = 6 + j(2,000)(0.004) = 6 + j8 Ω, of size 10 Ω, so the coil takes 1 A RMS.
    because: Resistance and reactance in series add as R + jωL.
  - do: P = 1² · 6 = 6 W and Q = 1² · 8 = 8 var.
    because: VI^{*} = ZII^{*} = I_{rms}²Z, so P goes with the real part of Z and Q with the imaginary part.
  - do: C = [[8|2,000 · 10²]] = 0.00004 F = 40 μF.
    because: To reach a power factor of 1 the capacitor cancels all 8 var.
  - do: The supply current becomes 6 ÷ 10 = 0.6 A.
    because: At a power factor of 1, P = V_{rms}I_{rms}.
  a: "40 μF, and 0.6 A in place of 1 A"
  check: The coil's admittance is [[1|6 + j8]] = 0.06 − j0.08 S and the capacitor's is j(2,000)(0.00004) = j0.08 S. They add to 0.06 S, and 0.06 · 10 = 0.6 A.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/ac-phasors-and-transformers/complex-power-and-power-factor-correction/flash/complex-power-from-rms-phasors
  q: Complex power from RMS phasors?
  a: S = VI^{*} = P + jQ, with the current's angle flipped.
- id: electrical-engineering/ac-phasors-and-transformers/complex-power-and-power-factor-correction/flash/which-unit-goes-with-real-reactive
  q: Which unit goes with real, reactive and apparent power?
  a: Watts (W), vars (var) and volt-amperes (VA), in that order.
- id: electrical-engineering/ac-phasors-and-transformers/complex-power-and-power-factor-correction/flash/p-9-w-and-q
  q: P = 9 W and Q = 12 var. The apparent power?
  a: "15 VA, because √{9² + 12²} = 15."
- id: electrical-engineering/ac-phasors-and-transformers/complex-power-and-power-factor-correction/flash/why-does-a-capacitor-beside-a
  q: Why does a capacitor beside a coil lower the supply current?
  a: Its negative Q cancels part of the coil's positive Q, so the supply carries less of the borrowed energy. P does not change.
- id: electrical-engineering/ac-phasors-and-transformers/complex-power-and-power-factor-correction/flash/apparent-power
  q: Apparent power is what?
  a: RMS volts times RMS amperes, in volt-amperes (VA)
```
