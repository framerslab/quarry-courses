---
id: bdccc95c-0b57-57fc-a3ca-595aedb343cc
slug: acids-bases-and-the-ph-scale
title: Acids, bases, and the pH scale
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/acids-thermo-electrochem-nuclear/acids-bases-and-the-ph-scale
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Acids, bases, and the pH scale

## In plain words

Lemon juice tastes sour because it holds an acid, and soapy water feels slippery because it holds a base. An acid is a substance that hands a hydrogen ion, H⁺, to something else, and a base is a substance that takes one. Think of a ball passed between two players: a throw needs a catcher, so an acid always acts on a base. H⁺ is a hydrogen atom without its one electron, a bare proton, so chemists call it a proton. In water the proton lands on a water molecule and makes H₃O⁺, the **hydronium ion**. The more hydronium in each liter, the more acidic the solution. That amount, written [H₃O⁺] and counted in moles per liter (M), runs over many powers of ten. So we write the power of ten alone, with its sign changed, and call it the **pH**. A low pH means a lot of hydronium.

## Picture

```quarry-visual
kind: number_line
params:
  lo: null
  hi: null
  notation: false
  marks:
  - - -1
    - "10 M HCl"
  - - 1
    - "0.1 M HCl"
  - - 7
    - pure water
  - - 13
    - "0.1 M NaOH"
  - - 15
    - "10 M NaOH"
  - - 0
    - "0"
  - - 7
    - "7"
  - - 14
    - "14"
caption: 'pH at 25 °C as the formula gives it from the molarity: 10 M HCl near −1, 0.1 M HCl at 1, pure water at 7, 0.1 M NaOH at 13 and 10 M NaOH near 15. At 10 M this is only arithmetic, and a pH meter reads another value. The line has no end at 0 or 14.'
```

![A number line with the interval (−∞, ∞) marked, and a tick at −1, 1, 7, 13, 15, 0, 7 and 14.](./assets/diagrams/acids-bases-and-the-ph-scale-picture-1.svg)

## Why it works

Water passes protons to itself. Now and then one molecule hands a proton to another: 2 H₂O ⇌ H₃O⁺ + OH⁻. At 25 °C this equilibrium has the constant K_{w} = [H₃O⁺][OH⁻] = 1.0 × 10⁻¹⁴. Water itself is left out, because its concentration hardly changes. The product is fixed, so when an acid raises [H₃O⁺], [OH⁻] has to fall. In pure water the two are equal, 1.0 × 10⁻⁷ M each, and the pH is 7.00. The logarithm is a convention, and it turns this fixed product into a fixed sum: pH + pOH = 14.00.

## The rule

A Brønsted-Lowry acid gives a proton, and a Brønsted-Lowry base accepts one. In dilute solutions pH = −log₁₀[H₃O⁺], so [H₃O⁺] = 10^{−pH} M, and pOH = −log₁₀[OH⁻]. In dilute water solutions at 25 °C, [H₃O⁺][OH⁻] = 1.0 × 10⁻¹⁴ and pH + pOH = 14.00. Acidic means [H₃O⁺] > [OH⁻], neutral means the two are equal, and basic means [H₃O⁺] < [OH⁻].

## How to do it

1. Ask whether the substance is strong. Strong means that in dilute solution practically every unit gives its ions. The common strong acids are HCl, HBr, HI, HNO₃, HClO₄ and, for its first proton, H₂SO₄. The strong bases are the hydroxides of the group 1 metals and of calcium, strontium and barium.
2. Write the concentration of the ion it makes. One HNO₃ gives one H₃O⁺; one Ba(OH)₂ gives two OH⁻. (Near 10⁻⁷ M you have to add the ions of water itself, as in rung 4. H₂SO₄ gives between one and two, and closer to two the more dilute it is.)
3. Take −log₁₀ of that concentration. From [H₃O⁺] you get the pH. From [OH⁻] you get the pOH, and at 25 °C the pH is 14.00 − pOH.
4. Give the pH as many decimals as the concentration has significant figures. 0.0070 M has two, so −log₁₀(0.0070) is written 2.15.
5. Check the side: at 25 °C an acid lands below 7 and a base above 7.

## Table

```quarry-table
head:
- Definition
- An acid
- A base
- Example
rows:
- - Arrhenius
  - makes H₃O⁺ in water
  - makes OH⁻ in water
  - HCl is an acid, NaOH is a base
- - Brønsted-Lowry
  - gives a proton
  - accepts a proton
  - 'NH₃ + H₂O ⇌ NH₄⁺ + OH⁻: water is the acid, NH₃ the base'
- - Lewis
  - accepts an electron pair
  - gives an electron pair
  - 'BF₃ + NH₃ → F₃BNH₃: BF₃ is the acid, NH₃ the base'
```

## Worked example

```quarry-example
id: general-chemistry/acids-thermo-electrochem-nuclear/acids-bases-and-the-ph-scale/example
title: The pH of a potassium hydroxide solution
q: Potassium hydroxide, KOH (molar mass 56.11 g/mol), burns skin and heats the water it dissolves in. A technician in goggles and gloves dissolves 1.40 g of it, lets the solution cool, and fills the flask to 500.0 mL with water at 25 °C. Find [OH⁻], the pOH, the pH and [H₃O⁺].
steps:
- do: 'Moles: 1.40 g ÷ 56.11 g/mol = 0.02495 mol. Molarity: 0.02495 mol ÷ 0.5000 L = 0.0499 M.'
  because: Molarity is moles per liter of solution, and 500.0 mL is 0.5000 L.
- do: '[OH⁻] = 0.0499 M.'
  because: KOH is a strong base, and each unit gives one OH⁻.
- do: pOH = −log₁₀(0.0499) = 1.302.
  because: Minus the logarithm of a hydroxide concentration is a pOH, not a pH.
- do: pH = 14.00 − 1.302 = 12.70, and [H₃O⁺] = [[1.0 × 10⁻¹⁴|0.0499]] = 2.0 × 10⁻¹³ M.
  because: At 25 °C the two logarithms add to 14.00 and the two concentrations multiply to 1.0 × 10⁻¹⁴. The 14.00 has two decimals, so the pH keeps two.
a: |-
  [OH⁻] = 0.0499 M
  pOH = 1.302
  pH = 12.70
  [H₃O⁺] = 2.0 × 10⁻¹³ M
check: "10^{−12.70} ≈ 2.0 × 10⁻¹³, the same [H₃O⁺], and 12.70 is above 7, as a base must be."
```

## The trap

Taking −log₁₀ of a hydroxide concentration and calling it the pH. For 0.0499 M OH⁻ that gives 1.302, and a base cannot have a pH that low. It is the pOH; the pH is 14.00 − 1.302 = 12.70.

## Other ways to see it

```quarry-ways
- label: As a ball game
  text: 'When HCl meets water, HCl throws the proton and H₂O catches it: HCl + H₂O → H₃O⁺ + Cl⁻. What is left of the acid, Cl⁻, is its conjugate base. The water with the ball, H₃O⁺, is the conjugate acid of water. The two members of a **conjugate acid-base pair** always differ by exactly one H⁺.'
- label: With numbers
  text: '[H₃O⁺] = 0.001 M is 10⁻³ M, so the pH is 3. Make it 0.01 M, which is 10⁻² M, and the pH is 2. Ten times the hydronium is one step down the scale.'
  visual:
    kind: fntable
    params:
      in: '[H₃O⁺] in M'
      out: pH
      x:
      - "10⁻²"
      - "10⁻³"
      - "10⁻⁷"
      - "10⁻¹¹"
      "y":
      - 2
      - 3
      - 7
      - 11
      eval:
      - "10⁻³"
    caption: The pH is the exponent with its sign changed.
- label: As a shared electron pair
  text: 'A proton has no electrons, so it needs a pair of electrons from its partner. Most often that is a lone pair, a pair of valence electrons that is not in a bond. Look at the pair in place of the proton and you get a wider idea: a **Lewis acid** accepts an electron pair and a Lewis base gives one. It covers reactions with no proton in them. The boron in BF₃ has only six valence electrons, NH₃ has a lone pair to spare, and when they meet the pair becomes a bond.'
```

## Common mistakes

```quarry-counter
- wrong: The pH scale stops at 0 and at 14.
  why: At 25 °C, 0 and 14 are the values for 1 M H₃O⁺ and 1 M OH⁻, and a solution can be more concentrated than that.
  right: By this arithmetic 10 M HCl has a pH near −1, and 10 M NaOH has a pH near 15.
- wrong: pH 3 is twice as acidic as pH 6.
  why: The scale counts powers of ten, not equal amounts.
  right: pH 3 has 10³ = 1,000 times the hydronium of pH 6.
- wrong: Neutral always means pH 7.
  why: Neutral means [H₃O⁺] = [OH⁻]. Splitting water takes in heat, so in hotter water K_{w} is larger and there is more of both ions.
  right: At 50 °C, K_{w} is about 5.5 × 10⁻¹⁴ and neutral water has pH 6.63.
```

## Tips

- Estimate before you press the key: 4.5 × 10⁻⁴ lies between 10⁻⁴ and 10⁻³, so the pH lies between 3 and 4.
- One step of pH is a factor of 10, two steps are 100, three are 1,000.

## Reminders

```quarry-remind
- skill: Common logarithms
  text: 'The logarithm of a power of ten is its exponent: log₁₀(10⁻³) = −3, so −log₁₀(10⁻³) = 3.'
- skill: Molarity and aqueous reactions
  text: 'Molarity is moles of solute in one liter of solution: 0.02495 mol in 0.5000 L is 0.0499 M.'
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/acids-thermo-electrochem-nuclear/acids-bases-and-the-ph-scale/ladder/rung-1-find-the-pairs
  title: 'Rung 1: find the pairs'
  q: In HNO₂ + H₂O ⇌ H₃O⁺ + NO₂⁻, read from left to right, which substance is the acid and which is the base? Name the conjugate of each.
  steps:
  - do: 'HNO₂ becomes NO₂⁻, so it lost H⁺: it is the acid, and NO₂⁻ is its conjugate base.'
    because: An acid gives a proton.
  - do: 'H₂O becomes H₃O⁺, so it gained H⁺: it is the base, and H₃O⁺ is its conjugate acid.'
    because: A base accepts a proton.
  a: |-
    Acid HNO₂, conjugate base NO₂⁻
    Base H₂O, conjugate acid H₃O⁺
  check: Within each pair the formulas differ by one H and the charges differ by one.
- id: general-chemistry/acids-thermo-electrochem-nuclear/acids-bases-and-the-ph-scale/ladder/rung-2-from-ph-back-to-concentration
  title: 'Rung 2: from pH back to concentration'
  q: A sparkling drink reads pH 3.35 and a rainwater sample reads pH 5.35. Find [H₃O⁺] in each. How many times more hydronium does a liter of the drink hold?
  steps:
  - do: 'Drink: 10^{−3.35} = 4.5 × 10⁻⁴ M. Rain: 10^{−5.35} = 4.5 × 10⁻⁶ M.'
    because: Raising 10 to the power −pH undoes the logarithm.
  - do: The readings differ by 2.00, so the ratio is 10² = 100.
    because: Each whole step of pH is a factor of ten.
  a: Drink 4.5 × 10⁻⁴ M, rain 4.5 × 10⁻⁶ M; 100 times more in the drink
  check: (4.5 × 10⁻⁴) ÷ (4.5 × 10⁻⁶) = 100.
- id: general-chemistry/acids-thermo-electrochem-nuclear/acids-bases-and-the-ph-scale/ladder/rung-3-two-hydroxides-from-each-unit
  title: 'Rung 3: two hydroxides from each unit'
  q: Find the pH of 0.0035 M barium hydroxide, Ba(OH)₂, at 25 °C.
  steps:
  - do: '[OH⁻] = 2 × 0.0035 = 0.0070 M.'
    because: Ba(OH)₂ is a strong base and each unit gives two OH⁻.
  - do: pOH = −log₁₀(0.0070) = 2.15.
    because: Two significant figures, so two decimals.
  - do: pH = 14.00 − 2.15 = 11.85.
    because: pH + pOH = 14.00 at 25 °C.
  a: pH 11.85
  check: '[H₃O⁺] = 1.0 × 10⁻¹⁴ ÷ 0.0070 = 1.4 × 10⁻¹² M, and −log₁₀(1.4 × 10⁻¹²) = 11.85.'
- id: general-chemistry/acids-thermo-electrochem-nuclear/acids-bases-and-the-ph-scale/ladder/rung-4-the-two-ends-of-the-scale
  title: 'Rung 4: the two ends of the scale'
  q: Estimate the pH at 25 °C of (a) 6.0 M HNO₃ and (b) 2.0 × 10⁻⁸ M HCl.
  steps:
  - do: (a) [H₃O⁺] = 6.0 M, so pH = −log₁₀(6.0) = −0.78.
    because: The logarithm of a number above 1 is positive, so the pH falls below 0. At this concentration the ions crowd one another and a pH meter responds to an effective concentration, called the activity, so −0.78 is an estimate.
  - do: (b) −log₁₀(2.0 × 10⁻⁸) = 7.70 cannot be the answer.
    because: Adding acid to water cannot make it basic. The acid is so dilute that water's own ions matter.
  - do: Let h = [H₃O⁺]. Then h = 2.0 × 10⁻⁸ + [[1.0 × 10⁻¹⁴|h]].
    because: The solution carries no net charge, so H₃O⁺ balances Cl⁻ and OH⁻ together, and [OH⁻] is K_{w} ÷ h.
  - do: h² − (2.0 × 10⁻⁸)h − 1.0 × 10⁻¹⁴ = 0, so h = [[2.0 × 10⁻⁸ + √{4.0 × 10⁻¹⁶ + 4.0 × 10⁻¹⁴}|2]] = 1.1 × 10⁻⁷ M, and pH = 6.96.
    because: Multiply through by h and use the quadratic formula. Only the positive root can be a concentration.
  a: |-
    (a) about −0.78
    (b) 6.96
  check: For (b), [OH⁻] = 1.0 × 10⁻¹⁴ ÷ (1.105 × 10⁻⁷) ≈ 9.05 × 10⁻⁸ M, and 1.105 × 10⁻⁷ − 9.05 × 10⁻⁸ = 2.0 × 10⁻⁸, the chloride that was added.
```

## Flash cards

```quarry-flash
- id: general-chemistry/acids-thermo-electrochem-nuclear/acids-bases-and-the-ph-scale/flash/what-do-you-call-what-is
  q: What do you call what is left of an acid after it gives away its proton?
  a: Its conjugate base.
- id: general-chemistry/acids-thermo-electrochem-nuclear/acids-bases-and-the-ph-scale/flash/what-is-the-ph-of-0-0010
  q: What is the pH of 0.0010 M HBr?
  a: "3.00, because HBr is strong and −log₁₀(0.0010) = 3.00."
- id: general-chemistry/acids-thermo-electrochem-nuclear/acids-bases-and-the-ph-scale/flash/bf3-holds-no-hydrogen-how-can
  q: BF₃ holds no hydrogen. How can it be an acid?
  a: It accepts an electron pair, so it is a Lewis acid.
- id: general-chemistry/acids-thermo-electrochem-nuclear/acids-bases-and-the-ph-scale/flash/what-does-neutral-mean-at-any
  q: What does neutral mean at any temperature?
  a: '[H₃O⁺] = [OH⁻].'
```
