---
id: ba5c8803-a2d2-583e-aa8c-d754f3d7e3be
slug: buffers-titrations-and-solubility-ksp
title: Buffers, the common ion, and solubility
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/acids-thermo-electrochem-nuclear/buffers-titrations-and-solubility-ksp
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Buffers, the common ion, and solubility

## In plain words

In a healthy body the blood keeps its pH close to 7.4 all day. Your lungs and kidneys do much of that work, and a buffer in the blood catches each sudden change before they can act. A buffer is a solution whose pH hardly moves when you add a little strong acid or strong base. It holds a weak acid HA and its conjugate base A⁻ in similar amounts. Think of a shop till with both coins and bills in it: whichever a customer hands over, the till can take it. HA takes up added OH⁻, and A⁻ takes up added H₃O⁺. The A⁻ already in the water also holds HA back from splitting. A salt that barely dissolves behaves the same way: if the water already contains one of the salt's ions, less of the salt comes apart. An ion shared like this is called a **common ion**, and it is the one idea behind both halves of this lesson.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: pH before and after 0.030 mol HCl
    data:
      values:
      - w: Water
        t: Before
        pH: 7
      - w: Water
        t: After
        pH: 1.52
      - w: Buffer
        t: Before
        pH: 4.77
      - w: Buffer
        t: After
        pH: 4.67
    mark: bar
    encoding:
      x:
        field: w
        type: nominal
        title: One liter of each
      "y":
        field: pH
        type: quantitative
        title: pH
        scale:
          domain:
          - 0
          - 9
      color:
        field: t
        type: nominal
      xOffset:
        field: t
        type: nominal
caption: The same 0.030 mol of HCl takes a liter of pure water from pH 7.00 to 1.52, and the buffer of the worked example from 4.77 to 4.67.
```

![pH before and after 0.030 mol HCl. pH by One liter of each. Before: Water 7 and Buffer 4.77. After: Water 1.52 and Buffer 4.67.](./assets/diagrams/buffers-titrations-and-solubility-ksp-picture-1.svg)

## Why it works

Solve the acid's constant for hydronium: [H₃O⁺] = K_{a} · [[ [HA] | [A⁻] ]]. Take −log₁₀ of both sides, and the product turns into a sum: pH = pK_{a} + log₁₀[[ [A⁻] | [HA] ]]. The pH follows the ratio. Start with equal parts and turn a tenth of the HA into A⁻: the ratio goes from 1 to [[1.1|0.9]] = 1.22, and its logarithm is only 0.09. For a solid in contact with its ions, the product of the ion concentrations is fixed, so when one ion is plentiful the other has to be scarce.

## The rule

Henderson-Hasselbalch equation: pH = pK_{a} + log₁₀[[ [A⁻] | [HA] ]]. A buffer is useful while the ratio is between 0.1 and 10, which keeps the pH within 1 of pK_{a}. How much acid or base it can take depends on how much of both partners it holds. The amounts you mixed can stand in for the equilibrium concentrations while both partners are far more concentrated than the H₃O⁺ and OH⁻ in the solution. The **solubility product** K_{sp} is the equilibrium constant for a solid coming apart into its ions, with the solid left out: AgCl(s) ⇌ Ag⁺ + Cl⁻ has K_{sp} = [Ag⁺][Cl⁻], and SrF₂(s) ⇌ Sr²⁺ + 2 F⁻ has K_{sp} = [Sr²⁺][F⁻]².

## How to do it

1. For a buffer, list the moles of HA and of A⁻.
2. If strong acid or base was added, let it react completely first. Each mole of OH⁻ turns one mole of HA into A⁻. Each mole of H₃O⁺ turns one mole of A⁻ into HA.
3. Put the new moles into pH = pK_{a} + log₁₀[[ [A⁻] | [HA] ]].
4. For a solid, let s be the moles that dissolve in a liter. Write each ion's concentration with s, raise it to its coefficient, and set the product equal to K_{sp}. If an ion is already in the water, start its row of the ICE table at that amount.
5. To see whether a solid forms when solutions mix, find each ion's concentration in the mixture, work out the same product, called Q_{sp}, and compare it with K_{sp}.

## Worked example

```quarry-example
id: general-chemistry/acids-thermo-electrochem-nuclear/buffers-titrations-and-solubility-ksp/example
title: A buffer takes up acid
q: One liter of a buffer holds 0.30 mol of propanoic acid (pK_{a} = 4.87) and 0.24 mol of its conjugate base, propanoate. Find the pH. Then, on paper, 0.030 mol of HCl is added (the real acid burns skin and eyes), and the volume stays at one liter. Find the new pH.
steps:
- do: 'Before: pH = 4.87 + log₁₀[[0.24|0.30]] = 4.87 − 0.10 = 4.77.'
  because: HA and A⁻ are in the same liter, so moles go straight into the ratio.
- do: 'The acid reacts: A⁻ = 0.24 − 0.030 = 0.21 mol and HA = 0.30 + 0.030 = 0.33 mol.'
  because: A⁻ + H₃O⁺ → HA + H₂O. Strong acid turns A⁻ into HA, mole for mole.
- do: 'After: pH = 4.87 + log₁₀[[0.21|0.33]] = 4.87 − 0.20 = 4.67.'
  because: The equation takes the moles left after the reaction.
a: pH 4.77 before, 4.67 after
check: 'By the constant itself: K_{a} = 10^{−4.87} ≈ 1.35 × 10⁻⁵, and [H₃O⁺] = (1.35 × 10⁻⁵) × [[0.33|0.21]] ≈ 2.12 × 10⁻⁵ M, whose pH is 4.67. The same HCl in a liter of pure water would give −log₁₀(0.030) = 1.52.'
```

## The trap

Putting added strong acid or base into the Henderson-Hasselbalch equation as if it were a third ingredient. It reacts first, and completely. Only the moles of HA and A⁻ that are left after the reaction go into the ratio.

## Other ways to see it

```quarry-ways
- label: By the ratio
  text: The pH of a buffer depends on [A⁻] ÷ [HA]. Equal amounts give pH = pK_{a}. Ten times as much A⁻ as HA gives one unit more, and ten times as much HA gives one unit less.
  visual:
    kind: fntable
    params:
      in: '[A⁻] ÷ [HA]'
      out: pH − pKa
      x:
      - 0.1
      - 0.5
      - 1
      - 2
      - 10
      "y":
      - −1
      - −0.30
      - "0"
      - "+0.30"
      - "+1"
      eval:
      - 1
    caption: A tenfold change in the ratio moves the pH by one unit.
- label: Why moles are enough
  text: 'HA and A⁻ share one flask, so the volume cancels from the ratio, and moles can go straight in. Adding water therefore hardly changes the pH. What it changes is how much each liter can take up: half as much acid or base once the volume has doubled.'
- label: As a crowded exit
  text: A solid keeps dissolving until its ions fill the water to a fixed product. If one of the ions is there from another source, that limit is reached sooner, and more of the solid stays solid.
```

## Going further

```quarry-parts
- title: Salts that barely dissolve
  plain: Stir more of a salt into water than can dissolve, and after a while dissolving and forming crystals run at the same rate. The solution is then saturated. The moles of salt that have dissolved in one liter are its molar solubility, s.
  facts:
  - 'In pure water, if the ions do not react any further: one ion of each kind, as in AgCl or BaSO₄: K_{sp} = s · s = s².'
  - 'In the same conditions, one ion of one kind and two of the other, as in SrF₂ or PbI₂: K_{sp} = s(2s)² = 4s³.'
  - K_{sp} changes with temperature. A common ion changes s and leaves K_{sp} alone.
  example:
    id: general-chemistry/acids-thermo-electrochem-nuclear/buffers-titrations-and-solubility-ksp/parts/salts-that-barely-dissolve/example
    title: How much barium sulfate dissolves
    q: For BaSO₄, K_{sp} = 1.0 × 10⁻¹⁰ at 25 °C, and its molar mass is 233.4 g/mol. Find its molar solubility in pure water, and the mass that dissolves in one liter.
    steps:
    - do: BaSO₄(s) ⇌ Ba²⁺ + SO₄²⁻, so s² = 1.0 × 10⁻¹⁰ and s = 1.0 × 10⁻⁵ M.
      because: Each unit that dissolves gives one ion of each kind.
    - do: "1.0 × 10⁻⁵ mol × 233.4 g/mol = 2.3 × 10⁻³ g, or 2.3 mg."
      because: Moles times molar mass is mass.
    a: s = 1.0 × 10⁻⁵ M, about 2.3 mg in a liter
    check: (1.0 × 10⁻⁵)(1.0 × 10⁻⁵) = 1.0 × 10⁻¹⁰, the given K_{sp}.
- title: Will a solid form?
  plain: Two clear solutions can turn cloudy when they meet. The product Q_{sp}, worked out with the concentrations in the mixture, tells you.
  facts:
  - 'Q_{sp} < K_{sp}: no solid forms, and more salt could dissolve.'
  - 'Q_{sp} = K_{sp}: the solution is exactly saturated.'
  - 'Q_{sp} > K_{sp}: solid can form. It may start at once or after a delay, and it goes on until the product has fallen to K_{sp}.'
```

## Common mistakes

```quarry-counter
- wrong: The salt with the smaller K_{sp} is always the less soluble one.
  why: K_{sp} is s² for AgCl and 4s³ for Ag₂CrO₄, so the two numbers cannot be compared directly.
  right: AgCl (1.8 × 10⁻¹⁰) has s = 1.3 × 10⁻⁵ M and Ag₂CrO₄ (2.6 × 10⁻¹²) has s = 8.7 × 10⁻⁵ M. The smaller K_{sp} belongs to the more soluble salt.
- wrong: Adding NaF lowers the K_{sp} of SrF₂.
  why: K_{sp} is an equilibrium constant. In dilute solution at ordinary pressure, only temperature changes it.
  right: The solubility s falls and K_{sp} stays 2.6 × 10⁻⁹.
- wrong: HCl mixed with NaCl is a buffer.
  why: HCl is strong, so Cl⁻ does not take protons back.
  right: A buffer needs a weak acid with its conjugate base, or a weak base with its conjugate acid.
```

## Tips

- To choose a buffer, look for a weak acid whose pK_{a} is within 1 of the pH you want.
- More moles of both partners at the same ratio give the same pH and take up more acid or base.
- If a salt's negative ion is a base, as in SrF₂ or CaCO₃, the salt dissolves better in acid, because the acid keeps removing that ion.

## Reminders

```quarry-remind
- skill: Equilibrium, ICE tables, Le Chatelier
  text: 'The common-ion effect is Le Chatelier''s principle at work between a solid and its ions: more F⁻ pushes SrF₂(s) ⇌ Sr²⁺ + 2 F⁻ to the left.'
- skill: Weak acids, weak bases, and their salts
  text: K_{a} and K_{b} of a conjugate pair multiply to K_{w}, so either one gives you the other.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/acids-thermo-electrochem-nuclear/buffers-titrations-and-solubility-ksp/ladder/rung-1-a-recipe-for-a-buffer
  title: 'Rung 1: a recipe for a buffer'
  q: You want a buffer of pH 5.00 made from acetic acid (pK_{a} = 4.76) and sodium acetate. The flask holds 0.100 mol of the acid. How many moles of sodium acetate do you add?
  steps:
  - do: log₁₀[[ [A⁻] | [HA] ]] = 5.00 − 4.76 = 0.24.
    because: Rearrange the Henderson-Hasselbalch equation.
  - do: The ratio is 10^{0.24} = 1.74, so A⁻ = 1.74 × 0.100 = 0.174 mol.
    because: Raising 10 to a power undoes log₁₀.
  a: "0.174 mol, or 0.17 mol to two figures"
  check: "4.76 + log₁₀(0.174 ÷ 0.100) = 4.76 + 0.24 = 5.00, and the target is above pK_{a}, so there must be more A⁻ than HA."
- id: general-chemistry/acids-thermo-electrochem-nuclear/buffers-titrations-and-solubility-ksp/ladder/rung-2-a-buffer-used-up
  title: 'Rung 2: a buffer used up'
  q: One liter of solution holds 0.050 mol of acetic acid (K_{a} = 1.75 × 10⁻⁵) and 0.050 mol of acetate. On paper, add 0.050 mol of NaOH and keep the volume at one liter. (Real NaOH burns skin and gives off heat as it dissolves.) Find the pH at 25 °C.
  steps:
  - do: HA + OH⁻ → A⁻ + H₂O uses all 0.050 mol of HA. A⁻ becomes 0.050 + 0.050 = 0.100 mol.
    because: There is exactly enough base to use up the acid, so there is no ratio left to take a logarithm of.
  - do: K_{b} = [[1.0 × 10⁻¹⁴|1.75 × 10⁻⁵]] = 5.71 × 10⁻¹⁰.
    because: Once strong base has turned every HA into A⁻, the pH is a weak base calculation with K_{b} = K_{w} ÷ K_{a}.
  - do: '[OH⁻] = √{(5.71 × 10⁻¹⁰)(0.100)} = 7.6 × 10⁻⁶ M, pOH = 5.12, pH = 8.88.'
    because: A⁻ + H₂O ⇌ HA + OH⁻, solved as in the lesson on weak bases.
  a: pH 8.88
  check: '(7.6 × 10⁻⁶)² ÷ 0.100 ≈ 5.8 × 10⁻¹⁰, which matches K_{b} within rounding. The pH went from 4.76 to 8.88: the buffer gave out.'
- id: general-chemistry/acids-thermo-electrochem-nuclear/buffers-titrations-and-solubility-ksp/ladder/rung-3-a-salt-and-a-common-ion
  title: 'Rung 3: a salt and a common ion'
  q: For strontium fluoride, SrF₂, K_{sp} = 2.6 × 10⁻⁹ at 25 °C. Find its molar solubility in (a) pure water and (b) 0.040 M NaF.
  steps:
  - do: (a) [Sr²⁺] = s and [F⁻] = 2s, so s(2s)² = 4s³ = 2.6 × 10⁻⁹.
    because: Each unit gives one Sr²⁺ and two F⁻.
  - do: s³ = 6.5 × 10⁻¹⁰, so s = 8.7 × 10⁻⁴ M.
    because: Divide by 4 and take the cube root.
  - do: (b) [F⁻] = 0.040 + 2s, close to 0.040, so s(0.040)² = 2.6 × 10⁻⁹ and s = 1.6 × 10⁻⁶ M.
    because: The NaF supplies nearly all the fluoride. F⁻ is the common ion.
  a: |-
    (a) 8.7 × 10⁻⁴ M
    (b) 1.6 × 10⁻⁶ M
  check: In (b), 2s = 3.2 × 10⁻⁶ M is tiny beside 0.040 M, so leaving it out was fair. The common ion cut the solubility more than 500 times.
- id: general-chemistry/acids-thermo-electrochem-nuclear/buffers-titrations-and-solubility-ksp/ladder/rung-4-does-it-turn-cloudy
  title: 'Rung 4: does it turn cloudy?'
  q: Work this one on paper only, because lead compounds are poisonous. 30.0 mL of 0.0040 M Pb(NO₃)₂ is mixed with 50.0 mL of 0.0060 M KI. For lead iodide, PbI₂, K_{sp} = 7.9 × 10⁻⁹. Does solid PbI₂ form?
  steps:
  - do: The mixture is 80.0 mL. [Pb²⁺] = 0.0040 × [[30.0|80.0]] = 0.0015 M and [I⁻] = 0.0060 × [[50.0|80.0]] = 0.00375 M.
    because: Mixing spreads each ion through the whole volume.
  - do: Q_{sp} = [Pb²⁺][I⁻]² = (0.0015)(0.00375)² = 2.1 × 10⁻⁸.
    because: PbI₂(s) ⇌ Pb²⁺ + 2 I⁻, so iodide is squared.
  - do: "2.1 × 10⁻⁸ > 7.9 × 10⁻⁹, so solid forms."
    because: Q_{sp} is above K_{sp}.
  a: Yes, solid PbI₂ forms
  check: Q_{sp} ÷ K_{sp} = 2.7. The product is 2.7 times what a saturated solution can hold.
```

## Flash cards

```quarry-flash
- id: general-chemistry/acids-thermo-electrochem-nuclear/buffers-titrations-and-solubility-ksp/flash/what-is-the-ph-of-a
  q: What is the pH of a buffer with equal moles of HA and A⁻?
  a: pH = pK_{a}, because log₁₀(1) = 0.
- id: general-chemistry/acids-thermo-electrochem-nuclear/buffers-titrations-and-solubility-ksp/flash/a-solid-gives-one-metal-ion
  q: In pure water a solid gives one metal ion and three OH⁻. What is K_{sp} in terms of s, if the solid supplies practically all of both ions and they react no further?
  a: s(3s)³ = 27s⁴.
- id: general-chemistry/acids-thermo-electrochem-nuclear/buffers-titrations-and-solubility-ksp/flash/you-double-the-volume-of-a
  q: You double the volume of a buffer with water. What happens to its pH and to what a liter can take up?
  a: The pH hardly changes, because the ratio stays the same. Each liter can take up half as much acid or base.
- id: general-chemistry/acids-thermo-electrochem-nuclear/buffers-titrations-and-solubility-ksp/flash/qsp-is-larger-than-ksp-what
  q: Q_{sp} is larger than K_{sp}. What happens?
  a: Solid can form, at once or after a delay, until the product has fallen to K_{sp}.
```
