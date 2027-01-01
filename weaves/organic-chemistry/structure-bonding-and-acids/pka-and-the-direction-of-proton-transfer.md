---
id: "552abca0-0c73-5a69-9d0c-22ee33d1fccf"
slug: pka-and-the-direction-of-proton-transfer
title: Use pKa to see which way a proton moves
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/structure-bonding-and-acids/pka-and-the-direction-of-proton-transfer
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Use pKa to see which way a proton moves

## In plain words

Two people reach for one coin, and it ends up with the one who grips harder. In a reaction of an acid with a base, the coin is a proton, H⁺. Write the acid as HA. When it gives its proton to a base B⁻, it leaves A⁻, called its **conjugate base**, and it makes HB, called the **conjugate acid** of B⁻. HA and HB can each hold that proton, and the **pKa** of each says how tight its grip is: a high pKa is a tight grip. So the balance lies toward the acid with the higher pKa, the weaker acid of the two. A short list of values goes a long way, because a pKa depends mostly on the group that holds the proton.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Acid
  - pKa
  rows:
  - - Acetic acid
    - "4.8"
  - - Phenol
    - "10"
  - - Ethanol
    - "16"
  - - Propyne
    - about 25
  focus: []
caption: 'Four grips on a proton, from loose to tight: acetic acid 4.8, phenol 10, ethanol 16, propyne about 25.'
```

![Values compared in marked rows](./assets/diagrams/pka-and-the-direction-of-proton-transfer-picture-1.svg)

## Why it works

For HA + B⁻ ⇌ A⁻ + HB, divide the Ka of HA by the Ka of HB. The H⁺ in the two expressions cancels, and what is left is the constant of the whole reaction: K = Ka(HA) ÷ Ka(HB). Since pKa = −log₁₀ Ka, each Ka is 10^{−pKa}. So K = 10^{−pKa(HA)} ÷ 10^{−pKa(HB)} = 10^{pKa(HB) − pKa(HA)}. When HB has the higher pKa, the exponent is positive, K is greater than 1, and the products are favored. Each unit of pKa is a factor of 10.

## The rule

For HA + B⁻ ⇌ A⁻ + HB, K = 10^{pKa(HB) − pKa(HA)}: the pKa of the acid formed minus the pKa of the acid used up. The side whose acid has the higher pKa is favored. Both pKa values have to be on one scale, here water at 25 °C. For acids weaker than water the values are estimates, so K then gives the direction and a rough size.

## How to do it

1. Write the reaction: move one H⁺ from the acid to the base.
2. Find the acid on each side. They are the two species that hold the proton that moves.
3. Write a pKa under each, from the table. For a neutral base such as NH₃, the acid on the other side is NH₄⁺.
4. The side with the higher pKa is favored.
5. For the size, subtract: K = 10 to the power of (pKa on the right − pKa on the left).

## Table

```quarry-table
head:
- Acid
- pKa
- Conjugate base
rows:
- - HCl
  - about −8
  - Cl⁻
- - H₃O⁺
  - "0"
  - H₂O
- - Carboxylic acid, CH₃CO₂H
  - "4.8"
  - CH₃CO₂⁻
- - Ammonium ion, NH₄⁺
  - "9.2"
  - NH₃
- - Phenol, C₆H₅OH
  - "10"
  - C₆H₅O⁻
- - Water, H₂O
  - "14"
  - HO⁻
- - Alcohol, CH₃CH₂OH
  - "16"
  - CH₃CH₂O⁻
- - Ketone, an H on the carbon next to C=O
  - about 19
  - CH₃COCH₂⁻, from propanone
- - Alkyne with C≡C−H
  - about 25
  - HC≡C⁻, from ethyne
- - Ammonia, NH₃
  - "38"
  - H₂N⁻
- - Alkane, CH₄
  - about 50
  - CH₃⁻
```

## Worked example

```quarry-example
title: Acetic acid and ammonia
q: Acetic acid, CH₃CO₂H, meets ammonia, NH₃, in water. Which side is favored, and about how large is K?
steps:
- do: CH₃CO₂H + NH₃ ⇌ CH₃CO₂⁻ + NH₄⁺.
  because: The acid gives one H⁺, and the lone pair on N takes it.
- do: The acids are CH₃CO₂H on the left, pKa 4.8, and NH₄⁺ on the right, pKa 9.2.
  because: These two hold the proton that moves.
- do: The right side is favored.
  because: "9.2 is the higher pKa, so NH₄⁺ has the tighter grip."
- do: K = 10^{9.2 − 4.8} = 10^{4.4}, about 25,000.
  because: Subtract the pKa on the left from the pKa on the right.
a: The products are favored, with K about 25,000
check: 'Run it backward: K = 10^{4.8 − 9.2} = 10^{−4.4}, about 0.00004. Forward times backward is 25,000 · 0.00004 = 1, as it must be.'
id: organic-chemistry/structure-bonding-and-acids/pka-and-the-direction-of-proton-transfer/example
```

## The trap

Looking up the pKa of the base itself. When NH₃ acts as a base, the number you need is the pKa of NH₄⁺, 9.2. The 38 beside NH₃ in the table is for NH₃ giving up a proton, which is a different reaction.

## Other ways to see it

```quarry-ways
- label: As places in the table
  text: 'Read the table from top to bottom: the pKa climbs. A proton transfer is favored when the acid that gives the proton stands above the acid that is formed. So acetic acid, at 4.8, is favored to give its proton to NH₃, to HO⁻ and to CH₃CH₂O⁻, whose acids stand below it, and not to Cl⁻, whose acid stands above it.'
- label: With small numbers
  text: 'Say the acid on the left has pKa 6 and the acid on the right has pKa 9. The gap is 3, so K = 10³ = 1,000, and the right side is favored. Swap the two acids and K = 10^{−3} = 0.001: the left side is favored.'
```

## Common mistakes

```quarry-counter
- wrong: Ethyne, pKa about 25, is a stronger acid than ethanol, pKa 16, because 25 is larger.
  why: pKa has a minus sign in it, so a larger pKa means a smaller Ka.
  right: Ethanol is the stronger acid, by a factor of about 10^{9}.
- wrong: HO⁻ is a strong base, so it takes a proton from anything.
  why: The outcome depends on both acids, and HO⁻ turns into water, pKa 14.
  right: It is favored to take a proton from an acid with a pKa below 14, such as phenol, pKa 10. From ethyne, pKa about 25, it takes hardly any.
```

## Tips

- When the acid formed has a pKa 4 units above that of the acid used up, K = 10^{4}, or 10,000. Turn the two around and K = 10^{−4}.
- Values between about 0 and 14 are measured in water. Those far outside are estimates, so books differ by a unit or more, most of all for alkanes.
- Many organic chemistry books give water 15.7 and H₃O⁺ −1.7, because they put the concentration of water into the constant. This unit uses 14 and 0. No answer here changes direction with the other pair.
- Strong acids and strong bases burn skin and eyes. Here they are worked on paper only.

## Reminders

```quarry-remind
- skill: Dividing powers of ten
  text: 'Subtract the exponents: 10^{−5} ÷ 10^{−9} = 10^{−5 − (−9)} = 10^{4}.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: compare two acids'
  q: Phenol has pKa 10 and water has pKa 14. Which is the stronger acid, and by what factor in Ka?
  steps:
  - do: Phenol has the lower pKa, so it is the stronger acid.
    because: A low pKa is a loose grip on the proton.
  - do: The gap is 14 − 10 = 4, so the factor is 10^{4} = 10,000.
    because: Each unit of pKa is a factor of 10.
  a: Phenol, by a factor of about 10,000
  check: Ka of phenol ÷ Ka of water = 10^{−10} ÷ 10^{−14} = 10^{4}.
  id: organic-chemistry/structure-bonding-and-acids/pka-and-the-direction-of-proton-transfer/ladder/rung-1-compare-two-acids
- title: 'Rung 2: choose a base'
  q: You want to take the proton from the C≡C−H end of propyne, CH₃C≡CH, pKa about 25. Is HO⁻ strong enough? Is H₂N⁻? On the water scale, water has pKa 14 and ammonia, NH₃, has 38. Water itself reacts violently with H₂N⁻, so H₂N⁻ is used in liquid ammonia. There the direction is the same, and K has another size.
  steps:
  - do: 'With HO⁻ the acid formed is H₂O, pKa 14: K = 10^{14 − 25} = 10^{−11}.'
    because: HO⁻ picks up a proton and becomes water.
  - do: 'With H₂N⁻ the acid formed is NH₃, pKa 38: K = 10^{38 − 25} = 10^{13}.'
    because: H₂N⁻ picks up a proton and becomes ammonia.
  a: HO⁻ is far too weak. H₂N⁻ is strong enough.
  check: 'The rule of thumb agrees: a base works when its conjugate acid has a higher pKa than the acid it has to beat, and 14 < 25 < 38.'
  id: organic-chemistry/structure-bonding-and-acids/pka-and-the-direction-of-proton-transfer/ladder/rung-2-choose-a-base
- title: 'Rung 3: two numbers for ammonia'
  q: Equal amounts of ammonia and phenol, C₆H₅OH, are mixed in water. Does ammonia take most of the protons from phenol? Phenol has pKa 10. The table has two lines with ammonia in them, NH₄⁺ at 9.2 and NH₃ at 38, so choose the right one.
  steps:
  - do: C₆H₅OH + NH₃ ⇌ C₆H₅O⁻ + NH₄⁺. The acids are phenol, 10, and NH₄⁺, 9.2.
    because: Ammonia is the base here, so its conjugate acid is the one on the right.
  - do: K = 10^{9.2 − 10} = 10^{−0.8}, about 0.16.
    because: Right minus left.
  a: No. K is about 0.16, so with equal amounts the balance lies somewhat to the left.
  check: 'Run it backward: for C₆H₅O⁻ taking H⁺ from NH₄⁺, K = 10^{10 − 9.2} = 10^{0.8}, about 6.3. Forward times backward is 0.16 · 6.3, about 1, as it should be. The value 38 is for NH₃ giving up a proton, which does not happen here.'
  id: organic-chemistry/structure-bonding-and-acids/pka-and-the-direction-of-proton-transfer/ladder/rung-3-two-numbers-for-ammonia
- title: 'Rung 4: two acidic groups in one molecule'
  q: This molecule has two OH groups. One hydroxide ion, HO⁻, is added for each molecule. Which proton leaves?
  visual:
    kind: smiles
    params:
      smiles: OC(=O)CCc1ccc(O)cc1
    caption: One OH on the carbon of a C=O at the left, one OH on an aromatic ring at the right.
    given: true
  steps:
  - do: The OH on the C=O carbon is part of a carboxylic acid, pKa about 5. The OH on the ring is a phenol, pKa about 10.
    because: A pKa depends mostly on the group that holds the proton.
  - do: 'The group with the lower pKa loses its proton: the CO₂H.'
    because: Its grip is the looser one.
  - do: If the phenol had lost its proton first, its O⁻ would take the one on the CO₂H, with K = 10^{10 − 5} = 100,000.
    because: The proton moves on until the tightest grip has it.
  a: The proton of the CO₂H group
  check: 'HO⁻ becomes water, pKa 14, so K for the CO₂H is about 10^{14 − 5} = 10^{9}: nearly every one of those protons is gone.'
  id: organic-chemistry/structure-bonding-and-acids/pka-and-the-direction-of-proton-transfer/ladder/rung-4-two-acidic-groups-in-one-molecule
```

## Flash cards

```quarry-flash
- q: Which side of a proton transfer is favored?
  a: The side whose acid has the higher pKa, which is the weaker acid.
  id: organic-chemistry/structure-bonding-and-acids/pka-and-the-direction-of-proton-transfer/flash/which-side-of-a-proton-transfer
- q: What is the conjugate base of ethanol, CH₃CH₂OH?
  a: CH₃CH₂O⁻, which is what is left when the OH gives up its proton.
  id: organic-chemistry/structure-bonding-and-acids/pka-and-the-direction-of-proton-transfer/flash/what-is-the-conjugate-base-of
- q: About what pKa does a carboxylic acid have? A phenol? An alcohol?
  a: About 5, about 10 and about 16.
  id: organic-chemistry/structure-bonding-and-acids/pka-and-the-direction-of-proton-transfer/flash/about-what-pka-does-a-carboxylic
```
