---
id: "7698ee9d-1304-5752-bb8b-4ea36b8cd6ed"
slug: overview
title: Electric potential and capacitance
version: "1.0.0"
contentType: reference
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
  lessons:
  - potential-energy-and-voltage
  - equipotentials-and-field-slope
  - capacitors-energy-and-dielectrics
---

# Electric potential and capacitance

## The story

This unit gives every point in space a number, the electric potential, measured in volts. It tells how much energy each coulomb of charge would have there. Numbers are quicker to add than arrows, so the potential is often the short way to a speed or to a field. The second lesson reads a map of the potential: where it is steep the field is strong, and the field points downhill. The third lesson builds the capacitor, two conductors that hold opposite charges and store energy in the field between them, and shows what an insulator in the gap does to it.

## In picture-book words

```quarry-eli5
text: |-
  Picture a map of a hill with the height written at each spot. Each spot has one number, and no arrow. Voltage is like that: one number for each spot in space. A ball let go on the hill starts to roll straight down the slope. A positive charge let go from rest starts toward lower voltage in the same way. An electron is negative, and it starts toward higher voltage.

  The map has lines that join spots of equal height. Walk along one and you neither climb nor drop. Where the lines crowd together, the hill is steep. On a map of voltage, steep means a strong electric field.

  Now pump water up into a tank on the hill. Lifting it takes work, and the water can do work again on its way down. A capacitor stores energy in this way. A battery moves charge from one metal plate to another, and later the charge can run back all at once, as in the flash of a camera.
visual:
  kind: vega_lite
  params:
    spec:
      title: Voltage between two metal plates
      data:
        values:
        - x: 0
          V: 100
        - x: 1
          V: 75
        - x: 2
          V: 50
        - x: 3
          V: 25
        - x: 4
          V: 0
      mark: line
      encoding:
        x:
          field: x
          type: quantitative
          title: Position x (cm)
        "y":
          field: V
          type: quantitative
          title: Potential V (V)
  caption: Between two flat metal plates 4 cm apart, the voltage falls evenly from 100 V to 0 V, like an even slope. The field there is 100 V ÷ 0.04 m = 2,500 V/m, the same at each point.
```

## The plan

```quarry-plan
know:
- 'Potential is energy for each coulomb: V = [[U|q]], and 1 V = 1 J/C.'
- 'Point charges: V = Σ[[kq|r]] and U = [[kq_{1}q_{2}|r]], with the signs of the charges and with zero far away.'
- If only electric forces do work, ΔK = −q ΔV.
- The field points toward lower potential, and E_{x} = −[[dV|dx]].
- C = [[Q|V]]. In parallel, capacitances add. In series, their reciprocals add.
rebuild:
- V = [[kq|r]] around a point charge. Rebuild it from V = −∫_{∞}^{r} [[kq|s²]] ds.
- C = [[Kε_{0}A|d]] for two flat plates. Rebuild it from E = [[Q|Kε_{0}A]] and V = Ed.
- U = [[Q²|2C]]. Rebuild it by adding the work [[q|C]] dq from 0 to Q.
- 'What a dielectric changes. Rebuild it from what stays the same: Q with the battery off, V with the battery on.'
sheet:
- k = 8.99 × 10^{9} N·m²/C², ε_{0} = 8.85 × 10^{−12} F/m, 1 eV = 1.60 × 10^{−19} J.
- "1 V/m = 1 N/C. A step d along a uniform field: ΔV = −Ed."
- 'Two long metal cylinders on one axis, with λ on each meter of the inner one: V(a) − V(b) = [[λ|2πε_{0}]] ln([[b|a]]).'
- 'Stored energy: U = [[1|2]]CV² = [[1|2]]QV = [[Q²|2C]]. In each cubic meter of field: u = [[1|2]]Kε_{0}E².'
devices:
- Let go from rest, plus starts down the volts and minus starts up.
- Steep volts, strong field.
- Battery off, Q stays. Battery on, V stays.
- 'Capacitors: parallel adds.'
```

## Refreshers

```quarry-refresh
id: physics-2/electric-potential-and-capacitance/refresh/conservative-work-and-energy
title: Conservative work and energy
plain: 'A force is conservative when the work it does between two places is the same along every path. Gravity is one such force, and the force between charges at rest is another. For such a force you can keep a ledger called potential energy, U. When the force does the work W on an object, U falls by that amount: ΔU = −W. If no other force does work, the motion gains what U loses. Then K + U stays the same from start to end, where K = [[1|2]]mv² is the energy of motion.'
why: Because the path does not matter, the work depends only on the start and the end. So each place can have its own value of U, as each place on a hill has its own height. Any other force that does work, such as friction, drag or the push of a hand, changes K + U by the amount of that work.
steps:
- 'The problem: a 0.50 kg ball falls from rest through 1.6 m, and air drag is too small to matter. Find its speed.'
- Gravity does the work mgh = (0.50 kg)(9.8 m/s²)(1.6 m) = 7.84 J. The work is positive, because the ball moves the way gravity pulls.
- So ΔU = −7.84 J. The potential energy falls by the work that gravity does.
- K rises from 0 to 7.84 J, because no other force does work.
- 'Solve [[1|2]](0.50)v² = 7.84: v² = 31.36, so v = 5.6 m/s.'
- 'Check with the motion alone: v² = 2gh = 2(9.8)(1.6) = 31.36, the same.'
tryit:
- id: physics-2/electric-potential-and-capacitance/refresh/conservative-work-and-energy/try-1
  q: A conservative force does +24 J of work on a particle that starts from rest, and no other force does work on it. What are ΔU and the final kinetic energy?
  a: ΔU = −24 J and K = 24 J. The potential energy falls by the work done, and the motion gains it.
- id: physics-2/electric-potential-and-capacitance/refresh/conservative-work-and-energy/try-2
  q: A bead of 2.0 g starts from rest and loses 0.016 J of potential energy. No other force does work on it. Find its final speed.
  a: "4.0 m/s, because [[1|2]](2.0 × 10^{−3})v² = 0.016 gives v² = 16."
visual:
  kind: value_rows
  params:
    headings:
    - Energy (J)
    - At the top
    - At the bottom
    rows:
    - - U
      - "7.84"
      - "0"
    - - K
      - "0"
      - "7.84"
    - - K + U
      - "7.84"
      - "7.84"
    focus:
    - 3
  caption: The falling ball of the steps, with U = 0 at the bottom. The motion gains what U loses, and the sum stays the same.
counter:
- wrong: A force does the work W, so the potential energy rises by W.
  why: When the force itself does positive work, it spends stored energy.
  right: ΔU = −W for the work of the conservative force. If a push from outside carries the object from rest to rest, and nothing else does work, the push does the work +ΔU.
tips:
- 'Test the sign on a falling ball: gravity does positive work, and U goes down.'
```

```quarry-refresh
id: physics-2/electric-potential-and-capacitance/refresh/capacitance-metric-prefixes
title: Prefixes for farads
plain: 'The farad (F) is the unit of capacitance. One farad is far more than most capacitors have, so their values carry a prefix: 1 mF = 10^{−3} F, 1 µF = 10^{−6} F, 1 nF = 10^{−9} F and 1 pF = 10^{−12} F. A farad times a volt is a coulomb, the unit of charge. So you can change to farads first, multiply by volts and read off coulombs. Or you can leave the prefix on: microfarads times volts give microcoulombs.'
why: 'One farad is one coulomb for each volt, and one volt is one joule for each coulomb. So farads times volts are coulombs, and farads times volts squared are joules. A prefix is a power of ten, and it passes through a multiplication unchanged: 10^{−6} F times 1 V is 10^{−6} C. Two prefixes multiply. Microfarads times kilovolts squared have the factor 10^{−6} × 10^{6} = 1, so they give joules too.'
steps:
- 'The problem: multiply 4.7 µF by 12 V, and write the answer in coulombs.'
- "4.7 µF = 4.7 × 10^{−6} F, because micro stands for 10^{−6}."
- (4.7 × 10^{−6} F)(12 V) = 56.4 × 10^{−6} C, because a farad times a volt is a coulomb.
- In the usual form that is 5.64 × 10^{−5} C. Dividing the number by 10 raises the exponent by 1.
- 'Check with the prefix left on: 4.7 × 12 = 56.4, so the charge is 56.4 µC, and micro is 10^{−6}.'
tryit:
- id: physics-2/electric-potential-and-capacitance/refresh/capacitance-metric-prefixes/try-1
  q: How many microfarads equal 2,500 nF?
  a: "2.5 µF, because 1 µF is 1,000 nF."
- id: physics-2/electric-potential-and-capacitance/refresh/capacitance-metric-prefixes/try-2
  q: Multiply 4.0 µF by 20 V. What charge is that, in microcoulombs and in coulombs?
  a: "80 µC, which is 80 × 10^{−6} = 8.0 × 10^{−5} C."
visual:
  kind: value_rows
  params:
    headings:
    - Unit
    - Capacitance
    rows:
    - - mF
      - "0.001"
    - - µF
      - "1"
    - - nF
      - "1,000"
    - - pF
      - "1,000,000"
    focus: []
  caption: One capacitance written four ways. Each step from milli to micro to nano to pico multiplies the number by 1,000.
counter:
- wrong: "4.0 µF × 20 V = 80 C."
  why: The factor 10^{−6} of the prefix stays in the product.
  right: "4.0 µF × 20 V = 80 µC = 8.0 × 10^{−5} C."
tips:
- ε_{0} = 8.85 × 10^{−12} F/m is 8.85 pF for each meter. That makes the capacitance of two plates quick to estimate in picofarads.
```

## Vocabulary

```quarry-vocab
- id: physics-2/electric-potential-and-capacitance/term/electric-potential
  term: electric potential
  pronunciation: ih-LEK-trik puh-TEN-shul
  plain: 'The potential energy that a charge has at a point, divided by that charge: V = [[U|q]]. It is one number with a sign, in volts, and 1 V = 1 J/C.'
  like: 'The height written on a map: one number at each place, and no arrow.'
  example: Where a charge of +2.0 µC has 18 µJ of potential energy, the potential is 9.0 V.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Energy U
        - "18 µJ"
      - - Divide by q
        - ÷ 2.0 µC
      - - Potential V
        - "9.0 V"
    caption: Divide the potential energy of a charge by the charge, and you have the potential at that place.
- id: physics-2/electric-potential-and-capacitance/term/electron-volt
  term: electron-volt
  pronunciation: ih-LEK-tron vohlt
  plain: 'A small unit of energy. It is what one charge of size e gains or loses when it crosses 1 V: 1 eV = 1.60 × 10^{−19} J.'
  like: A small coin for the energy of atoms, where a joule is far too large.
  example: In a vacuum, an electron that starts from rest and goes up by 1,000 V gains 1,000 eV, or 1.60 × 10^{−16} J.
  visual:
    kind: value_rows
    params:
      headings:
      - Unit
      - In eV
      - In joules
      rows:
      - - "1 eV"
        - "1"
        - "1.60 × 10⁻¹⁹"
      - - "1 keV"
        - "1,000"
        - "1.60 × 10⁻¹⁶"
      - - "1 MeV"
        - "1,000,000"
        - "1.60 × 10⁻¹³"
      focus:
      - 1
    caption: Kilo is a thousand and mega a million, with electron-volts as with other units.
- id: physics-2/electric-potential-and-capacitance/term/equipotential-surface
  term: equipotential surface
  pronunciation: ee-kwih-puh-TEN-shul SUR-fis
  plain: A surface on which the potential is the same at each point. The electric force does no work on a charge that moves along it.
  like: 'A contour line on a hiking map: walk along it and you neither climb nor drop.'
  example: The surface of a piece of metal whose charges are at rest is an equipotential surface.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 6
        - 8
        - 6
        - 1
        - E
      guides:
      - - 1
        - 7
        - 11
        - 7
      - - 1
        - 5
        - 11
        - 5
      - - 1
        - 3
        - 11
        - 3
      angle: []
    caption: The dashed lines are equipotential surfaces seen edge on. The field E crosses them at a right angle, toward lower potential.
- id: physics-2/electric-potential-and-capacitance/term/capacitance
  term: capacitance
  pronunciation: kuh-PAS-ih-tuns
  plain: 'The charge that a capacitor holds for each volt between its plates: C = [[Q|V]]. It is set by the plates, the gap between them and what fills it. Its unit is the farad (F).'
  like: 'The floor area of an upright water tank: a wider tank takes more water for each meter of height.'
  example: Two plates that hold 24 µC at 12 V have a capacitance of 2.0 µF.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Charge on a 5 µF capacitor
        data:
          values:
          - V: 0
            Q: 0
          - V: 2
            Q: 10
          - V: 4
            Q: 20
          - V: 6
            Q: 30
          - V: 8
            Q: 40
        mark: area
        encoding:
          x:
            field: V
            type: quantitative
            title: Voltage V (V)
          "y":
            field: Q
            type: quantitative
            title: Charge Q (µC)
    caption: 'The charge grows by 5 µC for each volt. The energy stored at 8 V is the shaded triangle: half of 40 µC times 8 V, which is 160 µJ.'
- id: physics-2/electric-potential-and-capacitance/term/dielectric
  term: dielectric
  pronunciation: dy-ih-LEK-trik
  plain: An insulator that fills the gap of a capacitor. With the charge on the plates fixed, its molecules weaken the field, so the capacitance becomes K times as large. K is its dielectric constant.
  like: A cushion that takes up part of the push, so that more fits in.
  example: Glass with K = 5.6 that fills the gap turns a capacitor of 10 pF into one of 56 pF.
  visual:
    kind: value_rows
    params:
      headings:
      - In the gap
      - K
      - C
      rows:
      - - Air
        - "1.0"
        - "1.0 times"
      - - Paraffin wax
        - "2.3"
        - "2.3 times"
      - - Paper
        - "3.7"
        - "3.7 times"
      - - Pyrex glass
        - "5.6"
        - "5.6 times"
      focus: []
    caption: A dielectric that fills the gap multiplies the capacitance by its constant K.
- id: physics-2/electric-potential-and-capacitance/term/electric-potential-energy
  term: electric potential energy
  pronunciation: ih-LEK-trik puh-TEN-shul EN-er-jee
  plain: The energy that charges have because of where they are. For two point charges it is [[kq_{1}q_{2}|r]], with their signs, counted from zero when they are far apart.
  like: A spring between the charges, pressed together or pulled apart.
  example: Two charges of +1.0 µC, 1.0 m apart, have 9.0 × 10^{−3} J of potential energy.
  visual:
    kind: value_rows
    params:
      headings:
      - Two charges
      - Their U
      - Let go
      rows:
      - - Like signs
        - positive
        - fly apart
      - - Unlike signs
        - negative
        - come together
      focus: []
    caption: Two charges let go from rest move so that their potential energy falls.
- id: physics-2/electric-potential-and-capacitance/term/capacitor
  term: capacitor
  pronunciation: kuh-PAS-ih-ter
  plain: Two conductors close together with an insulator between them. They hold equal and opposite charges, +Q and −Q, and store energy in the field between them.
  like: A tank that fills slowly and can empty all at once.
  example: The flash of a camera runs on a capacitor charged to a few hundred volts.
  visual:
    kind: value_rows
    params:
      headings:
      - Plate
      - Charge
      rows:
      - - First
        - +Q
      - - Second
        - −Q
      - - Together
        - "0"
      focus:
      - 3
    caption: The battery moves the charge Q from one plate to the other, so the two plates together have no net charge.
```
