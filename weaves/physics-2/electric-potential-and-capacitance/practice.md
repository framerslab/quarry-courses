---
id: f8748c12-2da3-56d3-81cb-3eee3ccfe964
slug: practice
title: 'Electric potential and capacitance: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/electric-potential-and-capacitance
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Electric potential and capacitance: practice

## Worked examples

```quarry-examples
- id: physics-2/electric-potential-and-capacitance/example/charge-sharing-spheres
  title: Two metal balls on one wire
  q: A metal ball of radius 0.10 m carries +12 nC. A second metal ball of radius 0.20 m carries no charge. They stand far apart. Then a long thin wire joins them. Find the charge on each ball afterward, and their potential. Use k = 9.0 × 10^{9} N·m²/C², and leave out the charge on the wire.
  steps:
  - do: 'Both end at one potential: [[kq_{1}|0.10]] = [[kq_{2}|0.20]], so q_{2} = 2q_{1}.'
    because: Charge flows through the wire until nothing pushes it any more. Far apart, each ball has the potential [[kq|R]] of a lone ball.
  - do: q_{1} + q_{2} = 12 nC, so 3q_{1} = 12 nC. That gives q_{1} = 4.0 nC and q_{2} = 8.0 nC.
    because: No charge is lost on the way.
  - do: V = [[(9.0 × 10^{9})(4.0 × 10^{−9})|0.10]] = 360 V.
    because: The potential of the smaller ball is the potential of both.
  a: |-
    Smaller ball: +4.0 nC.
    Larger ball: +8.0 nC.
    Potential: 360 V, with V = 0 far away.
  check: The larger ball gives [[(9.0 × 10^{9})(8.0 × 10^{−9})|0.20]] = 360 V too, and 4.0 + 8.0 = 12 nC.
- id: physics-2/electric-potential-and-capacitance/example/charged-capacitor-sharing
  title: When two capacitors share a charge
  q: A capacitor of 4.0 µF is charged to 30 V and cut off from its battery. Then it is joined in parallel to an empty capacitor of 2.0 µF. Find the voltage that both end at, and how much of the stored energy is lost.
  steps:
  - do: The charge is Q = (4.0 µF)(30 V) = 120 µC, and it stays 120 µC in all.
    because: With the battery off, the charge can only move from one capacitor to the other.
  - do: In parallel C_{eq} = 4.0 + 2.0 = 6.0 µF, so V = [[120 µC|6.0 µF]] = 20 V.
    because: Charge flows until both have the same voltage.
  - do: The energy was [[1|2]](4.0 × 10^{−6})(30)² = 1.8 × 10^{−3} J and is [[1|2]](6.0 × 10^{−6})(20)² = 1.2 × 10^{−3} J. So 0.6 × 10^{−3} J is lost.
    because: The charge is kept, but not the stored energy. The lost part heats the wires as the charge runs through them, and a little can leave as a spark or as radio waves.
  a: |-
    Both end at 20 V.
    The stored energy falls by 6.0 × 10^{−4} J, from 1.8 mJ to 1.2 mJ.
  check: 'The second capacitor takes (2.0 µF)(20 V) = 40 µC, and the first keeps 80 µC: 120 µC in all. The voltage between the two falls in step with the charge that has crossed, from 30 V to 0. So the 40 µC cross 15 V on average, and 40 µC × 15 V = 600 µJ, the lost energy.'
- id: physics-2/electric-potential-and-capacitance/example/a-spark-at-the-doorknob
  title: A spark at the doorknob
  q: On a dry day a person walks over a carpet and reaches +6,000 V, with the ground at 0 V. The body acts as a capacitor of about 100 pF. How much charge does it hold, and how many electrons has it lost? How much energy is set free when a spark to a grounded metal doorknob takes it down to 0 V? How wide a gap can the spark jump? Dry air gives way at 3.0 × 10^{6} V/m. Treat the field in the gap as uniform.
  steps:
  - do: Q = CV = (1.00 × 10^{−10} F)(6,000 V) = 6.0 × 10^{−7} C.
    because: "100 pF is 100 × 10^{−12} F, and a farad times a volt is a coulomb."
  - do: The number of electrons is [[6.0 × 10^{−7}|1.60 × 10^{−19}]] = 3.75 × 10^{12}.
    because: The body is positive because electrons have left it. Each took a charge of −1.60 × 10^{−19} C along, so dividing by its size counts them.
  - do: U = [[1|2]]CV² = [[1|2]](1.00 × 10^{−10} F)(6,000 V)² = 1.8 × 10^{−3} J.
    because: At 0 V the body holds no charge, so all the stored energy has been set free.
  - do: d = [[V|E]] = [[6,000 V|3.0 × 10^{6} V/m]] = 2.0 × 10^{−3} m.
    because: In a uniform field V = Ed. A wider gap would have a weaker field than the air can hold.
  a: |-
    Charge: +0.60 µC, because about 3.8 × 10^{12} electrons have left.
    Energy: 1.8 × 10^{−3} J.
    Gap: 2.0 mm.
  check: (3.75 × 10^{12})(1.60 × 10^{−19} C) = 6.0 × 10^{−7} C, the charge. [[1|2]]QV = [[1|2]](6.0 × 10^{−7})(6,000) = 1.8 × 10^{−3} J, and 6,000 ÷ 0.0020 = 3.0 × 10^{6} V/m. For comparison, the flash capacitor of the last lesson has only 300 V but holds 9 J. That is 9 ÷ (1.8 × 10^{−3}) = 5,000 times as much, and dangerous.
```

## Traps

```quarry-traps
- Leaving out the signs of the charges in V = Σ[[kq|r]].
- Taking V = 0 to mean E = 0, or E = 0 to mean V = 0. One is a value, and the other is a slope.
- Losing the minus sign in E_{x} = −[[dV|dx]], so that the field points uphill.
- Mixing up the rules for capacitors with those for resistors, which the next unit brings. Capacitances add in parallel, and resistances add in series.
- Using U = [[1|2]]CV² with the old voltage after the battery has been taken off and C has changed.
- Thinking that the stored energy is kept when two capacitors at different voltages are joined. The charge is kept, and some of the energy is lost.
```

## Quick checks

```quarry-quick
- id: physics-2/electric-potential-and-capacitance/quick/1
  q: A fast proton and a fast electron each cross from a region at 25 V into a region at 62 V, with only electric forces on them. By how many electron-volts does the kinetic energy of each one change?
  a: The proton loses 37 eV and the electron gains 37 eV. Both cross ΔV = +37 V, and ΔK = −q ΔV has the opposite sign for the opposite charge.
- id: physics-2/electric-potential-and-capacitance/quick/2
  q: What is the potential midway between charges of +5.0 nC and −5.0 nC, with V = 0 far away and no other charges near?
  a: "0 V. The distances are equal and the signs are opposite, so the two numbers cancel."
- id: physics-2/electric-potential-and-capacitance/quick/3
  q: A proton and an electron are near each other. Is their potential energy positive or negative, counted from zero far apart?
  a: 'Negative: U = −[[ke²|r]]. They attract, so it takes work to pull them apart.'
- id: physics-2/electric-potential-and-capacitance/quick/4
  q: Between two wide, flat metal plates the potential falls evenly by 60 V over the 0.030 m from the left plate to the right one. What is the field in the gap?
  a: "2,000 V/m to the right, from higher potential to lower: 60 ÷ 0.030 = 2,000."
- id: physics-2/electric-potential-and-capacitance/quick/5
  q: A charge of 5.0 µC moves 10 cm along an equipotential surface at 40 V. How much work does the field do?
  a: None. The potential does not change along the surface, so ΔV = 0.
- id: physics-2/electric-potential-and-capacitance/quick/6
  q: The potential is V = 8x + 5, in volts with x in meters. What is E_{x}?
  a: −8 V/m. The slope of V is +8 V/m, and the field is minus the slope.
- id: physics-2/electric-potential-and-capacitance/quick/7
  q: The area of two flat plates is doubled and the gap between them is halved. What happens to the capacitance?
  a: 'It becomes 4 times as large: 2 for the area and 2 for the gap, in C = [[ε_{0}A|d]].'
- id: physics-2/electric-potential-and-capacitance/quick/8
  q: What is the capacitance of 12 µF and 4.0 µF in series?
  a: "3.0 µF, because [[1|12]] + [[1|4]] = [[4|12]] = [[1|3]]."
- id: physics-2/electric-potential-and-capacitance/quick/9
  q: A capacitor of 10 µF is charged to 20 V. How much energy does it store?
  a: "2.0 mJ, because [[1|2]](10 × 10^{−6})(20)² = 2.0 × 10^{−3} J."
```
