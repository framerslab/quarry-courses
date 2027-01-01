---
id: a5a807c5-f3ff-5a44-bde9-1c5b208216b2
slug: overview
title: Acids, thermo, electrochem, and nuclear
version: "1.0.0"
contentType: reference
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
  lessons:
  - acids-bases-and-the-ph-scale
  - acids-bases-ph-and-weak-equilibria
  - buffers-titrations-and-solubility-ksp
  - titration-curves-and-indicators
  - entropy-gibbs-free-energy-and-cells
  - galvanic-cells-and-the-nernst-equation
  - electrolysis-and-faradays-law
  - nuclear-chemistry-and-coordination-intro
  - nuclear-binding-energy-fission-and-fusion
  - coordination-complexes-and-their-colors
---

# Acids, thermo, electrochem, and nuclear

## The story

Much of chemistry is about what passes from one particle to another. This unit starts with protons: acids, bases, pH, buffers, titrations, and salts that barely dissolve. Then it asks which way a change goes and finds the answer in entropy and Gibbs free energy. The same free energy drives electrons through a wire in a battery, and electricity from outside can push them back. The last lessons look inside the nucleus, at decay and binding energy, and at the metal complexes behind many colors.

## In picture-book words

```quarry-eli5
text: |-
  Let go of a ball on a hillside and it rolls down until it reaches the bottom of the valley. You can push it back up, but it will not climb by itself. At a steady temperature and pressure, chemical changes have a landscape of their own, and its height is called free energy. The way down leads to the bottom, which is equilibrium. Some changes get there at once, and others are held up on the way for years.

  In this unit you watch different things roll. Acids hand protons to bases, and pH tells you how crowded with them the water is. One metal hands electrons to another, and if you send those electrons through a wire you have a battery. Push them back uphill with a charger and you have electrolysis.

  Then you look inside the nucleus, where the hills are about a million times higher. Some nuclei fall apart by themselves, at a pace so steady that it tells you the age of old wood. At the end you meet metal ions with molecules or other ions bonded all around them, which is where many colors come from.
visual:
  kind: vega_lite
  params:
    spec:
      title: Downhill to equilibrium
      data:
        values:
        - x: 0
          g: 0
        - x: 2
          g: -0.28
        - x: 5
          g: -0.59
        - x: 10
          g: -1.01
        - x: 20
          g: -1.64
        - x: 30
          g: -2.11
        - x: 40
          g: -2.47
        - x: 50
          g: -2.72
        - x: 60
          g: -2.87
        - x: 69
          g: -2.91
        - x: 80
          g: -2.84
        - x: 90
          g: -2.61
        - x: 95
          g: -2.39
        - x: 98
          g: -2.2
        - x: 100
          g: -2
      layer:
      - mark: line
        encoding:
          x:
            field: x
            type: quantitative
            title: Percent changed to product
          "y":
            field: g
            type: quantitative
            title: Free energy (kJ/mol)
            scale:
              domain:
              - -3.5
              - 0.5
      - data:
          values:
          - x: 69
            g: -2.91
        mark: point
        encoding:
          x:
            field: x
            type: quantitative
          "y":
            field: g
            type: quantitative
      - data:
          values:
          - x: 69
            g: -2.55
            t: equilibrium
        mark: text
        encoding:
          x:
            field: x
            type: quantitative
          "y":
            field: g
            type: quantitative
          text:
            field: t
  caption: The free energy of a mixture in which A turns into B, for a reaction with ΔG° = −2.0 kJ/mol at 298 K. From either end the mixture rolls to the lowest point, at 69% B, and rests there.
```

## The plan

```quarry-plan
know:
- pH = −log₁₀[H₃O⁺]. At 25 °C, pH + pOH = 14.00, and K_{a} · K_{b} = 1.0 × 10⁻¹⁴ for a conjugate pair.
- pH = pK_{a} + log₁₀[[ [A⁻] | [HA] ]] for a buffer.
- At constant temperature and pressure, ΔG = ΔH − TΔS. Negative means spontaneous.
- Oxidation at the anode, reduction at the cathode, electrons from anode to cathode.
- In a nuclear equation the A row and the Z row each add up.
rebuild:
- The Henderson-Hasselbalch equation. Rebuild it by solving K_{a} for [H₃O⁺] and taking −log₁₀ of both sides.
- 'The pH at an equivalence point. Rebuild it by asking what is left in the flask: a weak base, a weak acid, or neither.'
- The Nernst equation. Rebuild it from ΔG = ΔG° + RT ln Q with ΔG = −nFE.
- The four sign cases of ΔG. Rebuild them from ΔH − TΔS at a very low and a very high temperature.
sheet:
- K_{w} = [H₃O⁺][OH⁻] = 1.0 × 10⁻¹⁴ at 25 °C.
- K_{sp} is s² for AgCl and 4s³ for SrF₂, in pure water.
- ΔG° = −RT ln K = −nFE_{cell}°, with R = 8.314 J/(mol·K) and F = 96,485 C/mol.
- E_{cell} = E_{cell}° − [[0.0592 V|n]] log₁₀Q at 25 °C.
- Moles of electrons = [[I · t|96,485 C/mol]].
- N = N_{0}([[1|2]])^{t/t_{1/2}}, and k = [[ln 2|t_{1/2}]].
- "1 u of mass defect is 931.5 MeV."
devices:
- 'AN OX and RED CAT: anode oxidation, reduction cathode.'
- 'Weak acid, strong base: halfway there, pH is close to pK_{a}, while HA and A⁻ far outnumber H₃O⁺ and OH⁻.'
- 'ΔH in kilojoules, ΔS in joules: divide by 1,000 before they meet.'
- Beta-minus out, Z up.
```

## Refreshers

```quarry-refresh
id: general-chemistry/acids-thermo-electrochem-nuclear/refresh/base-ten-logarithms-for-ph-and-pka
title: Base-ten logarithms
plain: 'log₁₀ of a number is the power of ten that makes the number: log₁₀(1,000) = 3, because 10³ = 1,000. For small numbers the power is negative, so chemists change the sign and write p for it: pX = −log₁₀(X). To go back, raise ten to the power −pX.'
why: Multiplying powers of ten adds their exponents, so a logarithm turns products into sums. That is why log₁₀(4.2 × 10⁻⁹) splits into log₁₀(4.2) + log₁₀(10⁻⁹).
steps:
- 'The problem: find −log₁₀(4.2 × 10⁻⁹), and find X when −log₁₀(X) = 11.60.'
- log₁₀(4.2 × 10⁻⁹) = log₁₀(4.2) + log₁₀(10⁻⁹) = 0.62 − 9 = −8.38, so the first answer is 8.38.
- 'Undo the second one: X = 10^{−11.60} = 2.5 × 10⁻¹².'
- 'Check: 10^{−8.38} ≈ 4.2 × 10⁻⁹, and −log₁₀(2.5 × 10⁻¹²) ≈ 11.60.'
tryit:
- id: general-chemistry/acids-thermo-electrochem-nuclear/refresh/base-ten-logarithms-for-ph-and-pka/try/what-is-log10-6-5-103
  q: What is −log₁₀(6.5 × 10⁻³)?
  a: "2.19, because log₁₀(6.5) = 0.81 and 0.81 − 3 = −2.19."
- id: general-chemistry/acids-thermo-electrochem-nuclear/refresh/base-ten-logarithms-for-ph-and-pka/try/which-number-has-log10-equal-to
  q: Which number has −log₁₀ equal to 5.00?
  a: "1.0 × 10⁻⁵, because 10^{−5.00} = 1.0 × 10⁻⁵."
counter:
- wrong: −log₁₀(4.2 × 10⁻⁹) = 9.42.
  why: The 4.2 makes the number larger than 10⁻⁹, so the answer must be smaller than 9.
  right: "9 − 0.62 = 8.38."
tips:
- 'Only the digits after the decimal point of a logarithm carry the precision: 4.2 × 10⁻⁹ has two significant figures, so write 8.38.'
visual:
  kind: fntable
  params:
    in: X
    out: −log₁₀(X)
    x:
    - "10"
    - "1"
    - "10⁻³"
    - "10⁻⁹"
    "y":
    - -1
    - 0
    - 3
    - 9
    eval:
    - "10⁻³"
  caption: Each step down by a factor of ten adds 1. Above 1 the value is negative.
```

```quarry-refresh
id: general-chemistry/acids-thermo-electrochem-nuclear/refresh/solving-the-quadratic-an-equilibrium-leaves
title: Solving the quadratic an equilibrium leaves
plain: A weak acid leaves an equation such as [[x²|0.050 − x]] = 0.0020. Multiply out the bottom, move everything to one side, and you have ax² + bx + c = 0. The quadratic formula gives two roots, and only the positive one can be a concentration.
why: Multiplying both sides by 0.050 − x clears the fraction without changing the solution, as long as x is not 0.050. Then the formula x = [[−b ± √{b² − 4ac}|2a]] does the rest.
steps:
- 'The problem: solve [[x²|0.050 − x]] = 0.0020.'
- 'Multiply out: x² = 0.00010 − 0.0020x, so x² + 0.0020x − 0.00010 = 0, with a = 1, b = 0.0020 and c = −0.00010.'
- 'Inside the root: (0.0020)² + 4(0.00010) = 0.000404, and its root is 0.0201.'
- x = [[−0.0020 + 0.0201|2]] = 0.00905. The other root is negative, so drop it.
- 'Check: (0.00905)² ÷ (0.050 − 0.00905) = 0.0020.'
tryit:
- id: general-chemistry/acids-thermo-electrochem-nuclear/refresh/solving-the-quadratic-an-equilibrium-leaves/try/skip-the-x-in-the-bottom
  q: Skip the x in the bottom and solve [[x²|0.050]] = 0.0020. How far off is the answer from 0.00905?
  a: x = √{0.00010} = 0.010, about 10% too large. The shortcut is poor here, because x is 20% of 0.050.
- id: general-chemistry/acids-thermo-electrochem-nuclear/refresh/solving-the-quadratic-an-equilibrium-leaves/try/solve-x20-25-4-0-106
  q: Solve [[x²|0.25]] = 4.0 × 10⁻⁶ for the positive x.
  a: x² = 1.0 × 10⁻⁶, so x = 1.0 × 10⁻³.
counter:
- wrong: Both roots are possible answers, because the formula gives two.
  why: The formula knows nothing about chemistry. x is the amount of an ion that has formed.
  right: Keep the root that leaves every concentration positive.
tips:
- Put the answer back into the original fraction. It takes ten seconds and catches a wrong sign.
visual:
  kind: note
  params:
    lines:
    - x² + 0.0020x − 0.00010 = 0
    - x ≈ [[−0.0020 + 0.0201|2]]
    - x ≈ 0.00905
  caption: Clear the fraction, use the formula, keep the positive root.
```

```quarry-refresh
id: general-chemistry/acids-thermo-electrochem-nuclear/refresh/balancing-redox-half-reactions-and-electrons
title: Balancing redox half-reactions and electrons
plain: In a redox reaction one substance loses electrons, which is oxidation, and another gains them, which is reduction. Write the two halves apart, each with its electrons, then multiply until the electrons lost equal the electrons gained. That shared number is called n.
why: Electrons are not stored up on the way or made from nothing, so every electron one side gives must be taken by the other.
steps:
- 'The problem: balance Cr(s) + Sn²⁺ → Cr³⁺ + Sn(s) and find n.'
- 'Oxidation: Cr → Cr³⁺ + 3 e⁻. Reduction: Sn²⁺ + 2 e⁻ → Sn.'
- The smallest number that 3 and 2 both divide is 6, so take the first twice and the second three times.
- 'Add them: 2 Cr + 3 Sn²⁺ → 2 Cr³⁺ + 3 Sn, with n = 6.'
- 'Check the charge: 3(+2) = +6 on the left and 2(+3) = +6 on the right.'
tryit:
- id: general-chemistry/acids-thermo-electrochem-nuclear/refresh/balancing-redox-half-reactions-and-electrons/try/what-is-n-for-mg-s
  q: What is n for Mg(s) + 2 Ag⁺ → Mg²⁺ + 2 Ag(s)?
  a: "2. Magnesium loses two electrons, and each of the two Ag⁺ gains one."
- id: general-chemistry/acids-thermo-electrochem-nuclear/refresh/balancing-redox-half-reactions-and-electrons/try/is-fe2-fe3-e
  q: Is Fe²⁺ → Fe³⁺ + e⁻ an oxidation or a reduction?
  a: An oxidation, because an electron is lost.
counter:
- wrong: Cr + Sn²⁺ → Cr³⁺ + Sn is balanced, because each element appears once on each side.
  why: The charges are +2 and +3, so an electron is missing.
  right: "2 Cr + 3 Sn²⁺ → 2 Cr³⁺ + 3 Sn."
tips:
- 'OIL RIG: oxidation is losing, reduction is gaining.'
visual:
  kind: stage_tiles
  params:
    stages:
    - - Oxidation × 2
      - "6 e⁻ lost"
    - - Reduction × 3
      - "6 e⁻ gained"
    - - Shared
      - n = 6
  caption: Two chromium atoms lose 6 electrons and three tin ions gain 6, so n = 6.
```

## Vocabulary

```quarry-vocab
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/conjugate-acid-base-pair
  term: conjugate acid-base pair
  plain: Two substances that differ by one H⁺. Take the proton from the acid and its conjugate base is left.
  like: A player with the ball and the same player after the throw.
  example: HNO₂ and NO₂⁻; H₃O⁺ and H₂O.
  visual:
    kind: note
    params:
      lines:
      - HNO₂ − H⁺ → NO₂⁻
      - H₂O + H⁺ → H₃O⁺
    caption: One proton separates the two members of a pair.
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/hydronium-ion
  term: hydronium ion
  plain: H₃O⁺, a water molecule that has taken a proton. Its concentration tells how acidic a solution is.
  like: The player who caught the ball.
  example: HCl + H₂O → H₃O⁺ + Cl⁻.
  visual:
    kind: note
    params:
      lines:
      - H₂O + H⁺ → H₃O⁺
    caption: Water plus a proton.
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/ph
  term: pH
  plain: In a dilute solution, minus the base-ten logarithm of the hydronium concentration in moles per liter. One unit lower means ten times the hydronium.
  like: 'Counting steps of ten down from 1 M: 0.001 M is three steps down, and its pH is 3.'
  example: '[H₃O⁺] = 10⁻³ M is pH 3.'
  visual:
    kind: fntable
    params:
      in: '[H₃O⁺] in M'
      out: pH
      x:
      - "10⁻¹"
      - "10⁻⁴"
      - "10⁻⁷"
      - "10⁻¹⁰"
      "y":
      - 1
      - 4
      - 7
      - 10
    caption: The exponent with its sign changed.
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/lewis-acid
  term: Lewis acid
  plain: A substance that accepts an electron pair to form a bond. A Lewis base gives the pair.
  like: An empty seat for two.
  example: BF₃ accepts the lone pair of NH₃.
  visual:
    kind: note
    params:
      lines:
      - BF₃ + :NH₃ → F₃B:NH₃
      - acid + base
    caption: The two dots are the electron pair. It belongs to NH₃ first and is shared afterward.
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/weak-acid
  term: weak acid
  plain: An acid of which only part has given its proton to water at equilibrium. How far it goes is measured by K_{a}.
  like: Someone who lends a book and keeps asking for it back.
  example: In 0.45 M formic acid, 2.0% is ionized.
  visual:
    kind: note
    params:
      lines:
      - HA + H₂O ⇌ H₃O⁺ + A⁻
      - K_{a} = [[ [H₃O⁺][A⁻] | [HA] ]]
    caption: The arrows point both ways, and K_{a} says where they settle.
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/buffer-solution
  term: buffer
  plain: A solution of a weak acid and its conjugate base in similar amounts, whose pH hardly moves when a little strong acid or base is added.
  like: A till with both coins and bills in it.
  example: "0.30 mol of propanoic acid with 0.24 mol of propanoate: pH 4.77."
  aliases:
  - buffer solution
  visual:
    kind: note
    params:
      lines:
      - 'added H₃O⁺: A⁻ → HA'
      - 'added OH⁻: HA → A⁻'
    caption: Each partner takes up one kind of addition.
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/common-ion
  term: common ion
  plain: An ion that is already in the solution from another source and also belongs to the equilibrium you look at. It pushes that equilibrium away from the side on which it stands.
  like: A parking lot already half full when you arrive.
  example: F⁻ from NaF, for SrF₂.
  visual:
    kind: note
    params:
      lines:
      - SrF₂(s) ⇌ Sr²⁺ + 2 F⁻
      - more F⁻, less SrF₂ dissolves
    caption: The extra ion pushes the equilibrium toward the solid.
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/solubility-product
  term: solubility product
  plain: 'K_{sp}, the equilibrium constant for a solid coming apart into its ions: their concentrations multiplied, each raised to its coefficient.'
  like: A limit on how crowded the water may get.
  example: 'SrF₂: K_{sp} = [Sr²⁺][F⁻]² = 2.6 × 10⁻⁹.'
  visual:
    kind: note
    params:
      lines:
      - 'Q_{sp} < K_{sp}: no solid forms'
      - 'Q_{sp} = K_{sp}: saturated'
      - 'Q_{sp} > K_{sp}: solid can form'
    caption: Compare the product you have with the product allowed.
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/equivalence-point
  term: equivalence point
  plain: A point in a titration where the acid and the base have come together in exactly the proportions of the balanced equation. For an acid with one proton and a base with one OH⁻, the moles are then equal.
  like: The balance tips.
  example: "30.0 mL of 0.200 M NaOH for 6.00 mmol of acid."
  visual:
    kind: note
    params:
      lines:
      - "30.0 mL × 0.200 M = 6.00 mmol"
      - "40.0 mL × 0.150 M = 6.00 mmol"
    caption: 'Base added and acid at the start: the same moles.'
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/indicator
  term: indicator
  plain: A dye, most often a weak acid, that has different colors in its acid and base forms, so its color shows where the pH is.
  like: A traffic light for pH.
  example: In an ordinary titration phenolphthalein is colorless below pH 8.0 and pink-red from 10.0 to about 12.
  visual:
    kind: note
    params:
      lines:
      - 'HIn: one color'
      - 'In⁻: another color'
      - change near pH = pK_{a}
    caption: The color turns around the pK_{a} of the dye.
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/entropy
  term: entropy
  plain: S, a measure of how many ways the particles of a system and their energy can be arranged.
  like: The number of orders a deck of cards can be in.
  example: A gas has far more entropy than the liquid it came from.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Solid
        - low S
      - - Liquid
        - higher S
      - - Gas
        - highest S
    caption: For equal amounts of one substance under like conditions, entropy rises from solid to liquid to gas.
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/spontaneous
  term: spontaneous
  plain: Able to go on by itself, with nothing pushing from outside. It says nothing about speed.
  like: A ball that can roll downhill, whether or not it has started.
  example: Ice melting at 10 °C.
  visual:
    kind: note
    params:
      lines:
      - 'ΔG < 0: spontaneous'
      - 'ΔG = 0: at equilibrium'
      - 'ΔG > 0: the reverse is'
    caption: The sign of ΔG gives the direction.
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/gibbs-free-energy
  term: Gibbs free energy
  plain: G = H − TS. At constant temperature and pressure its change, ΔG = ΔH − TΔS, is negative for a spontaneous change and zero at equilibrium.
  like: The height of the hill a change rolls down.
  example: 'Ice at 283 K: 6.01 − 283(0.0220) = −0.22 kJ/mol.'
  visual:
    kind: value_rows
    params:
      headings:
      - ΔH
      - ΔS
      - ΔG < 0
      rows:
      - - −
        - +
        - always
      - - −
        - −
        - when cold
      - - +
        - +
        - when hot
      - - +
        - −
        - never
      focus:
      - 1
    caption: The signs of ΔH and ΔS decide when ΔG is negative.
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/galvanic-cell
  term: galvanic cell
  plain: Two half-reactions kept apart and joined by a wire and a salt bridge, so that a spontaneous reaction drives a current.
  like: A stream sent through a water wheel.
  example: 'Lead and silver, each in a 1 M solution of its ions: 0.93 V.'
  visual:
    kind: note
    params:
      lines:
      - Pb(s) | Pb²⁺ || Ag⁺ | Ag(s)
      - "0.80 − (−0.13) = 0.93 V"
    caption: Anode on the left, cathode on the right.
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/anode
  term: anode
  plain: The electrode where oxidation happens. Electrons leave the cell there and go into the wire.
  like: The exit door for electrons.
  example: 'Zinc in a zinc and copper cell: Zn → Zn²⁺ + 2 e⁻.'
  visual:
    kind: note
    params:
      lines:
      - 'anode: oxidation'
      - Zn → Zn²⁺ + 2 e⁻
    caption: Oxidation, in every kind of cell.
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/cathode
  term: cathode
  plain: The electrode where reduction happens. Electrons come in from the wire there.
  like: The entrance door for electrons.
  example: 'Copper in a zinc and copper cell: Cu²⁺ + 2 e⁻ → Cu.'
  visual:
    kind: note
    params:
      lines:
      - 'cathode: reduction'
      - Cu²⁺ + 2 e⁻ → Cu
    caption: Reduction, in every kind of cell.
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/salt-bridge
  term: salt bridge
  plain: A tube of salt solution, or something soaked in it, that lets ions pass between two half-cells so that no charge piles up.
  like: A side door that only ions may use.
  example: Potassium nitrate solution set in a gel.
  visual:
    kind: note
    params:
      lines:
      - negative ions → anode side
      - positive ions → cathode side
    caption: Ions drift both ways and keep each side neutral.
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/standard-reduction-potential
  term: standard reduction potential
  plain: E°, how strongly a half-reaction pulls electrons, in volts, compared with hydrogen, which is set to zero. Dissolved substances at 1 M, gases at 1 bar, all taken as ideal.
  like: A team's strength in a tug of war.
  example: Ag⁺ + e⁻ → Ag has +0.80 V, and Zn²⁺ + 2 e⁻ → Zn has −0.76 V.
  visual:
    kind: note
    params:
      lines:
      - 'Ag⁺/Ag: +0.80 V'
      - 'H⁺/H₂: 0 V'
      - 'Zn²⁺/Zn: −0.76 V'
    caption: The higher one takes the electrons.
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/faraday-constant
  term: Faraday constant
  plain: 'F, the size of the charge of one mole of electrons: 96,485 coulombs.'
  like: The weight of a full crate, used to count what is inside.
  example: "2,250 C ÷ 96,485 C/mol = 0.02332 mol of electrons."
  visual:
    kind: note
    params:
      lines:
      - "6.022 × 10²³ × 1.602 × 10⁻¹⁹ C ≈ 96,500 C"
      - F = 96,485 C/mol, from unrounded values
    caption: Electrons in a mole times the size of the charge of one.
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/electrolysis
  term: electrolysis
  plain: Using electricity from an outside supply to force a reaction that would not go by itself.
  like: Pumping water back uphill.
  example: Splitting water into H₂ and O₂.
  visual:
    kind: note
    params:
      lines:
      - electricity + 2 H₂O
      - → 2 H₂ + O₂
    caption: The reverse of a reaction that gives out energy.
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/radioactive-decay
  term: radioactive decay
  plain: The change of an unstable nucleus, which gives out a particle or a burst of energy and often becomes another element.
  like: One coin toss among a great many.
  example: ²²⁶₈₈Ra → ²²²₈₆Rn + ⁴₂He.
  visual:
    kind: note
    params:
      lines:
      - ²²⁶₈₈Ra → ²²²₈₆Rn + ⁴₂He
      - "226 = 222 + 4"
      - "88 = 86 + 2"
    caption: Both rows add up.
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/half-life
  term: half-life
  plain: The time in which half of the nuclei in a radioactive sample decay. It does not depend on how many there are.
  like: A round of coin tosses that sends half the crowd home.
  example: 'Fluorine-18: 110 minutes.'
  visual:
    kind: fntable
    params:
      in: half-lives
      out: left
      x:
      - 0
      - 1
      - 2
      - 3
      "y":
      - "100%"
      - "50%"
      - "25%"
      - "12.5%"
    caption: Each half-life halves what is there.
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/mass-defect
  term: mass defect
  plain: The mass of the separate hydrogen atoms and neutrons that an atom could be made from, minus the mass of the atom.
  like: A parcel that weighs less than the things packed into it.
  example: 'Lithium-7: 7.058135 − 7.016003 = 0.042132 u.'
  visual:
    kind: note
    params:
      lines:
      - parts 7.058135 u
      - atom 7.016003 u
      - defect 0.042132 u
    caption: 'Lithium-7: parts minus whole.'
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/binding-energy
  term: binding energy
  plain: The energy it takes to pull a nucleus apart into protons and neutrons. It equals the mass defect times c².
  like: The pull it takes to get a magnet off the fridge.
  example: 'Lithium-7: 39.25 MeV, or 5.61 MeV for each nucleon.'
  visual:
    kind: note
    params:
      lines:
      - "0.042132 u × 931.5 MeV/u"
      - = 39.25 MeV
    caption: Mass defect turned into energy.
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/coordination-complex
  term: coordination complex
  plain: A metal atom or ion with molecules or ions bonded around it, each of which gave the electron pair of its bond.
  like: A hub with its spokes.
  example: '[Ni(en)₂(H₂O)₂]²⁺.'
  aliases:
  - complex ion
  visual:
    kind: note
    params:
      lines:
      - '[Cr(H₂O)₄Cl₂]⁺ and Cl⁻'
      - 'inside: bonded to Cr'
      - 'outside: free in water'
    caption: The brackets hold the metal and its ligands.
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/ligand
  term: ligand
  plain: A molecule or ion that gives an electron pair to the metal in a complex.
  like: A spoke of the wheel.
  example: H₂O, NH₃, Cl⁻, CN⁻, ethylenediamine.
  visual:
    kind: smiles
    params:
      smiles: NCCN
      formula: C2H8N2
      name: Ethylenediamine (en)
    caption: Each nitrogen of ethylenediamine can give a pair, so this ligand fills two places.
- id: general-chemistry/acids-thermo-electrochem-nuclear/term/coordination-number
  term: coordination number
  plain: The number of ligand atoms bonded to the metal in a complex.
  like: Count the grips, not the hands.
  example: '[Fe(en)₃]³⁺: three ligands, six nitrogen atoms, coordination number 6.'
  visual:
    kind: note
    params:
      lines:
      - "3 en × 2 N each = 6"
    caption: Atoms bonded, not ligands.
```
