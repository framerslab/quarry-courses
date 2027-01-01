---
id: "92d24824-9dd3-53f3-8c81-4bf54e209d36"
slug: practice
title: 'Acids, thermo, electrochem, and nuclear: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/acids-thermo-electrochem-nuclear
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Acids, thermo, electrochem, and nuclear: practice

## Worked examples

```quarry-examples
- id: general-chemistry/acids-thermo-electrochem-nuclear/example/a-solubility-worked-out-from-heat-and-entropy
  title: A solubility worked out from heat and entropy
  q: Use the values in the picture to find ΔG° at 298 K for AgCl(s) ⇌ Ag⁺ + Cl⁻. Then find K_{sp} and the molar solubility of AgCl in pure water.
  visual:
    kind: value_rows
    params:
      headings:
      - Substance
      - ΔHf°
      - S°
      rows:
      - - AgCl(s)
        - −127.0
        - "96.3"
      - - Ag⁺(aq)
        - "105.8"
        - "73.5"
      - - Cl⁻(aq)
        - −167.1
        - "56.6"
      focus: []
    caption: ΔH_{f}° in kJ/mol and S° in J/(mol·K), at 25 °C.
  steps:
  - do: ΔH° = 105.8 − 167.1 − (−127.0) = +65.7 kJ.
    because: Products minus reactant.
  - do: ΔS° = 73.5 + 56.6 − 96.3 = +33.8 J/K = +0.0338 kJ/K.
    because: Ions free in water have more arrangements than ions fixed in a crystal, and here the sum shows it.
  - do: ΔG° = 65.7 − 298(0.0338) = +55.6 kJ.
    because: The entropy helps, but not enough at this temperature.
  - do: ln K_{sp} = −[[55,600|(8.314)(298)]] = −22.4, so K_{sp} = 1.8 × 10⁻¹⁰.
    because: ΔG° = −RT ln K, with ΔG° in joules. The calculator's −22.44 is kept for the power of e.
  - do: s = √{1.8 × 10⁻¹⁰} = 1.3 × 10⁻⁵ M.
    because: One ion of each kind, so K_{sp} = s².
  a: |-
    ΔG° = +55.6 kJ
    K_{sp} = 1.8 × 10⁻¹⁰
    s = 1.3 × 10⁻⁵ M
  check: A positive ΔG° goes with a K below 1, and a salt that barely dissolves has a very small one. (1.34 × 10⁻⁵)² ≈ 1.8 × 10⁻¹⁰.
- id: general-chemistry/acids-thermo-electrochem-nuclear/example/a-voltage-that-reads-ph
  title: A voltage that reads pH
  q: 'A cell joins a hydrogen electrode, H₂ at 1 bar in a solution of unknown pH, to a copper electrode in 1 M Cu²⁺: Cu²⁺ + H₂(g) → Cu(s) + 2 H⁺. E° of Cu²⁺/Cu is +0.34 V. At 25 °C the cell gives 0.56 V. Take both solutions as ideal and leave out the small voltage where they meet. Find the pH of the solution.'
  steps:
  - do: E_{cell}° = 0.34 − 0 = 0.34 V, with n = 2.
    because: Copper is the cathode. The hydrogen electrode is the anode, and its standard potential is 0 V.
  - do: Q = [H⁺]², because [Cu²⁺] = 1 M and H₂ is at 1 bar.
    because: Products over reactants, without the solid copper. H⁺ here is the same thing as H₃O⁺.
  - do: E_{cell} = 0.34 − [[0.0592|2]] log₁₀([H⁺]²) = 0.34 + 0.0592 · pH.
    because: log₁₀ of a square is twice the logarithm, the 2 cancels, and −log₁₀[H⁺] is the pH.
  - do: pH = [[0.56 − 0.34|0.0592]] = 3.7.
    because: Solve for the pH.
  a: pH 3.7
  check: '[H⁺] = 10^{−3.7} ≈ 2.0 × 10⁻⁴ M, so Q = 4.0 × 10⁻⁸, log₁₀Q = −7.4, and 0.34 + 0.0296 × 7.4 = 0.56 V.'
- id: general-chemistry/acids-thermo-electrochem-nuclear/example/the-warmth-of-radium
  title: The warmth of radium
  q: Radium-226 (half-life 1,600 years) gives out alpha particles. The atomic masses are 226.025410 u for ²²⁶Ra, 222.017578 u for ²²²Rn and 4.002603 u for ⁴He. Find the energy of one decay in MeV. Then find how many decays one gram gives each second, and the power in watts from this step alone.
  steps:
  - do: Δm = 226.025410 − 222.017578 − 4.002603 = 0.005229 u, and × 931.5 = 4.871 MeV.
    because: ²²⁶₈₈Ra → ²²²₈₆Rn + ⁴₂He. The mass that is gone is the energy given out.
  - do: One gram holds [[6.022 × 10²³|226.03]] = 2.664 × 10²¹ nuclei.
    because: Avogadro's number divided by the molar mass.
  - do: "1,600 years = 5.05 × 10¹⁰ s, so k = [[0.693|5.05 × 10¹⁰]] = 1.372 × 10⁻¹¹ per second."
    because: k = 0.693 ÷ t_{1/2}, with a year of 3.156 × 10⁷ s.
  - do: 'Decays: (1.372 × 10⁻¹¹)(2.664 × 10²¹) = 3.7 × 10¹⁰ per second.'
    because: In a first-order law the rate is kN.
  - do: 'Power: (3.7 × 10¹⁰)(4.871)(1.602 × 10⁻¹³) = 0.029 W.'
    because: Decays per second times joules per decay is joules per second.
  a: "4.871 MeV for one decay\n3.7 × 10¹⁰ decays per second\n0.029 W"
  check: 'By mass: 0.029 W for a year of 3.156 × 10⁷ s is 9.2 × 10⁵ J. The share of nuclei that decay in a year is 0.693 ÷ 1,600 ≈ 0.000433, or 1.15 × 10¹⁸ of them, and at 7.80 × 10⁻¹³ J each that is 9.0 × 10⁵ J, the same within rounding.'
- id: general-chemistry/acids-thermo-electrochem-nuclear/example/choose-the-acid-then-make-the-buffer
  title: Choose the acid, then make the buffer
  q: You need a buffer of pH 7.00 with 0.200 mol of the two partners together. On the shelf are formic acid (pK_{a} 3.74), acetic acid (pK_{a} 4.76) and the ion H₂PO₄⁻ (pK_{a} 7.20), each with its conjugate base. Which one do you use, and how many moles of each partner?
  steps:
  - do: Use H₂PO₄⁻ and its conjugate base HPO₄²⁻.
    because: Only 7.20 is within 1 of the target. With the others the ratio would be above 100.
  - do: log₁₀[[ [HPO₄²⁻] | [H₂PO₄⁻] ]] = 7.00 − 7.20 = −0.20, so the ratio is 10^{−0.20} = 0.631.
    because: Rearrange the Henderson-Hasselbalch equation.
  - do: 'H₂PO₄⁻: [[0.200|1.631]] = 0.123 mol. HPO₄²⁻: 0.200 − 0.123 = 0.077 mol.'
    because: If the acid is 1 part, the base is 0.631 parts, 1.631 parts in all.
  a: H₂PO₄⁻ 0.123 mol and HPO₄²⁻ 0.077 mol
  check: "7.20 + log₁₀(0.077 ÷ 0.123) = 7.20 − 0.20 = 7.00, and the target is below pK_{a}, so there is more acid than base."
```

## Traps

```quarry-traps
- Reading −log₁₀[OH⁻] as the pH. It is the pOH, and at 25 °C the pH is 14.00 minus it.
- Treating a weak acid as if all of it had split, or reading x as [H₃O⁺] when a weak base has made OH⁻.
- Forgetting that a titration adds volume. At equivalence, divide by the volume that was in the flask plus the volume that has run in.
- Putting ΔH in kilojoules and ΔS in joules into the same line of ΔG = ΔH − TΔS.
- Multiplying E° when a half-reaction is multiplied. The potential stays, while n and ΔG° grow.
- Leaving the time in minutes when you multiply current by time. An ampere is a coulomb per second.
- Lowering Z in a beta-minus decay. The electron carries −1, so the nucleus gains +1.
```

## Quick checks

```quarry-quick
- id: general-chemistry/acids-thermo-electrochem-nuclear/quick/a-solution-at-25-c-has
  q: A solution at 25 °C has pOH 4.50. Is it acidic or basic?
  a: Basic. Its pH is 14.00 − 4.50 = 9.50, above 7.
- id: general-chemistry/acids-thermo-electrochem-nuclear/quick/which-pair-makes-a-buffer-hno3
  q: 'Which pair makes a buffer: HNO₃ with KNO₃, or NH₃ with NH₄Cl?'
  a: NH₃ with NH₄Cl. It is a weak base with its conjugate acid. HNO₃ is strong, so NO₃⁻ takes no protons.
- id: general-chemistry/acids-thermo-electrochem-nuclear/quick/where-does-caf2-dissolve-best-in
  q: 'Where does CaF₂ dissolve best: in pure water, in NaF solution or in dilute HNO₃?'
  a: In dilute HNO₃. The acid removes F⁻ by turning it into HF. In NaF the common ion holds CaF₂ back.
- id: general-chemistry/acids-thermo-electrochem-nuclear/quick/a-reaction-has-negative-h-and
  q: A reaction has negative ΔH and negative ΔS. Does heating help it or hurt it?
  a: It hurts. −TΔS is positive and grows with T. If ΔH and ΔS stay about the same, the reaction stops being spontaneous above T = ΔH ÷ ΔS.
- id: general-chemistry/acids-thermo-electrochem-nuclear/quick/a-cell-reaction-as-you-wrote
  q: A cell reaction, as you wrote it, has E_{cell}° = −0.30 V. What does that tell you?
  a: Under standard conditions it runs the other way. ΔG° is positive and K is below 1.
- id: general-chemistry/acids-thermo-electrochem-nuclear/quick/how-much-charge-deposits-one-mole
  q: How much charge deposits one mole of copper from Cu²⁺?
  a: "2 × 96,485 = 192,970 C, because each ion takes two electrons."
- id: general-chemistry/acids-thermo-electrochem-nuclear/quick/iodine-131-z-53-gives-out
  q: Iodine-131 (Z = 53) gives out a beta-minus particle. What is made?
  a: Xenon-131, ¹³¹₅₄Xe. A stays 131 and Z rises to 54.
- id: general-chemistry/acids-thermo-electrochem-nuclear/quick/in-co-nh3-5cl-cl2-how-many-chlorides-are
  q: In [Co(NH₃)₅Cl]Cl₂, how many chlorides are bonded to cobalt, and what is the coordination number?
  a: One is bonded and two are counterions. The coordination number is 5 + 1 = 6.
```
