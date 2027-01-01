---
id: "2a99a94e-c267-5efa-9f4d-ab2a39c165cf"
slug: alcohols-ethers-and-epoxides
title: Alcohols, ethers, and epoxides
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/alcohols-ethers-radicals-and-spectra/alcohols-ethers-and-epoxides
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Alcohols, ethers, and epoxides

## In plain words

Take a molecule of water, H−O−H, and trade one hydrogen for a carbon group. You have an **alcohol**, R−O−H. Trade both, and you have an **ether**, R−O−R. Bend an ether round into a ring of three atoms, two carbons and the oxygen, and you have an **epoxide**. Put sulfur where the oxygen of an alcohol was, and you have a **thiol**, R−S−H. Think of these molecules as toolboxes. An alcohol holds two tools: an O−H bond, whose hydrogen can go as H⁺, and a C−O bond, which can break. An ether has lost the first tool and keeps only the second. An epoxide has the second one under tension, like a bent spring.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Family
  - Pattern
  - O−H?
  rows:
  - - Water
    - H−O−H
    - two
  - - Alcohol
    - R−O−H
    - one
  - - Ether
    - R−O−R
    - none
  - - Thiol
    - R−S−H
    - S−H
  focus:
  - 2
caption: Each step away from water trades a hydrogen for a carbon group, R. The thiol has sulfur in the place of oxygen, so its hydrogen sits on S.
```

![Values compared in marked rows](./assets/diagrams/alcohols-ethers-and-epoxides-picture-1.svg)

## Why it works

Oxygen pulls bonding electrons toward itself, so the H of an O−H is a little positive. It can form hydrogen bonds with its neighbors, and a base can take it. An ether has no such H: it boils low, and most bases leave it alone. In an epoxide the three bonds of the ring meet at about 60°, where the atoms would prefer about 109.5°. The strain is let go when the ring opens. Sulfur is a larger atom than oxygen and spreads a negative charge over more space, so a thiol, pKa about 10.6, gives up its H⁺ more readily than an alcohol, pKa about 16.

## The rule

OH on an sp³ carbon: **alcohol**. It is primary, secondary or tertiary when the carbon that holds the OH is joined to one, two or three carbons. OH on an aromatic ring: **phenol**. R−O−R′: ether, and with C−O−C in a ring of three, epoxide. R−SH: thiol. R−S−R′: **sulfide**. A base takes H⁺ from O−H or S−H when the acid it forms has the higher pKa. An alcohol that has lost its H⁺ is an **alkoxide** ion, RO⁻. Water counts here as an acid of pKa 14, its value on the scale used for dilute solutions in water.

## How to do it

1. Find the O or S and list the two atoms bonded to it.
2. One carbon and one H: an alcohol if that carbon is sp³, a phenol if it is in a benzene ring, a thiol if the atom is S. Two carbons: an ether or a sulfide, and an epoxide if an O sits in a ring of three atoms. An O on the carbon of a C=O is another matter: there it belongs to an acid or an ester.
3. For an alcohol, count the carbons joined to the carbon that holds the OH. That gives its class.
4. To test a base, subtract: the pKa of the acid it forms minus the pKa of the O−H or S−H. A clear positive number means the H⁺ goes over.

## Table

```quarry-table
head:
- Group
- Example
- pKa of its O−H or S−H
- Does NaOH take the H⁺?
rows:
- - Alcohol
  - CH₃CH₂OH, ethanol
  - "16"
  - hardly
- - Phenol
  - C₆H₅OH, phenol
  - "10"
  - "yes"
- - Thiol
  - CH₃CH₂SH, ethanethiol
  - "10.6"
  - "yes"
- - Ether
  - CH₃OCH₂CH₃, methoxyethane
  - has no O−H
  - "no"
- - Epoxide
  - oxirane, a ring of two CH₂ and one O
  - has no O−H
  - no, but HO⁻ can open the ring
- - Sulfide
  - CH₃SCH₃, dimethyl sulfide
  - has no S−H
  - "no"
```

## Worked example

```quarry-example
id: organic-chemistry/alcohols-ethers-radicals-and-spectra/alcohols-ethers-and-epoxides/example
title: Two OH groups in one molecule
q: Tyrosol, HO−C₆H₄−CH₂CH₂−OH, is found in olive oil. C₆H₄ is a benzene ring with its two groups at opposite ends. One mole of NaOH is added to one mole of tyrosol. Name the group each OH belongs to, and say which one loses its H⁺.
visual:
  kind: smiles
  params:
    smiles: OCCc1ccc(O)cc1
    formula: C8H10O2
    name: Tyrosol
  caption: One OH sits on the ring, and the other at the end of a chain of two carbons.
  given: true
steps:
- do: The OH on the ring makes that end a phenol, pKa about 10. The OH on the chain is a primary alcohol, pKa about 16.
  because: One OH is on an aromatic carbon. The other is on an sp³ carbon joined to one carbon.
- do: For the phenol, K = 10^{14 − 10} = 10^{4}. For the alcohol, K = 10^{14 − 16} = 10^{−2}.
  because: The acid that forms from HO⁻ is water, pKa 14.
- do: So the H⁺ comes from the OH on the ring, and the product is Na⁺ ⁻O−C₆H₄−CH₂CH₂−OH.
  because: There is one mole of base, and the phenol holds its H⁺ far less tightly.
a: The OH on the ring is a phenol, and the OH on the chain is a primary alcohol. The phenol loses its H⁺.
check: Compare the two ions directly. If the base had taken the alcohol's H⁺ first, the alkoxide would take one from the phenol with K = 10^{16 − 10} = 10^{6}. That equals 10^{4} ÷ 10^{−2}, so the two ways agree.
```

## The trap

Reading every OH as an alcohol. An OH on a benzene ring is a phenol, and an OH on the carbon of a C=O belongs to a carboxylic acid. Their pKa values are about 16, 10 and 5, so each is a far stronger acid than the one before it.

## Other ways to see it

```quarry-ways
- label: With three boiling points
  text: Butane, methoxyethane and propan-1-ol have nearly the same mass, 58, 60 and 60. Only the last one has an O−H, so only its molecules hold on to one another by hydrogen bonds. It boils about 90 degrees higher than the ether.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Boiling point in °C
        data:
          values:
          - m: alkane
            t: 0
          - m: ether
            t: 7
          - m: alcohol
            t: 97
        mark: bar
        encoding:
          x:
            field: m
            type: nominal
            title: Mass 58, 60 and 60
            sort:
            - alkane
            - ether
            - alcohol
          "y":
            field: t
            type: quantitative
            title: °C
    caption: Butane boils at about 0 °C, methoxyethane at about 7 °C and propan-1-ol at about 97 °C.
- label: As three places to react
  text: An alcohol R₂CH−O−H can be changed in three places. A base takes the H of the O−H. An acid or a sulfonyl chloride makes the C−O bond ready to break. An oxidant takes the H on the carbon that holds the oxygen, together with the H on the oxygen. The next two lessons take up the second and the third.
- label: By comparing two pKa values
  text: 'Hydroxide becomes water when it takes an H⁺, and water counts as 14 here. A phenol, about 10, and a thiol, about 10.6, stand below 14, so hydroxide, if there is enough of it, takes nearly all of their H⁺. Ethanol, about 16, stands above it, so most of the ethanol keeps its H⁺. To turn an alcohol wholly into its alkoxide, chemists take a base whose acid is far weaker than the alcohol, such as sodium hydride: its acid is H₂, with a pKa of about 35.'
```

## Going further

```quarry-parts
- title: Thiols and sulfides
  plain: Take the H⁺ off a thiol and you have a thiolate ion, RS⁻. The sulfur atom is large, and its lone pairs reach out far and shift readily toward a carbon. So a thiolate is a very good nucleophile, and it is a weaker base than an alkoxide. Give it a methyl or primary halide, and it swaps by SN2. The product is a sulfide, R−S−R′, the sulfur cousin of an ether.
  facts:
  - R−SH + HO⁻ → RS⁻ + H₂O, with K about 10^{3.4} for a thiol of pKa 10.6.
  - RS⁻ + R′−X → R−S−R′ + X⁻, by SN2.
  - Many thiols have a strong smell. Traces of one are added to natural gas so that a leak is noticed.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Thiol
        - R−SH
      - - Take H⁺ off
        - RS⁻
      - - Add CH₃−I
        - R−S−CH₃
    caption: 'Two steps from a thiol to a sulfide: a proton transfer, then an SN2 swap.'
  example:
    id: organic-chemistry/alcohols-ethers-radicals-and-spectra/alcohols-ethers-and-epoxides/thiols-and-sulfides/example
    title: From a thiol to a sulfide
    q: Propane-1-thiol, CH₃CH₂CH₂−SH, is treated with NaOH and then with iodomethane, CH₃I. What is the product?
    steps:
    - do: HO⁻ takes the H⁺ from sulfur and leaves CH₃CH₂CH₂−S⁻.
      because: The thiol has a pKa near 10.6, below the 14 of water.
    - do: The sulfur attacks the carbon of CH₃−I, and I⁻ leaves.
      because: A methyl carbon is wide open to SN2.
    a: CH₃CH₂CH₂−S−CH₃, methyl propyl sulfide
    check: Count atoms. C₃H₈S loses H and gains CH₃, which gives C₄H₁₀S, and the product drawn has 4 carbons, 10 hydrogens and 1 sulfur.
```

## Common mistakes

```quarry-counter
- wrong: Aqueous NaOH turns an alcohol fully into its alkoxide.
  why: An alkoxide ion is a somewhat stronger base than hydroxide. It takes the H⁺ back from water, so most of the alcohol keeps its own.
  right: NaOH is enough for a phenol or a thiol. For an alcohol take NaH, or sodium metal. Both set hydrogen free, which burns, so on paper only.
- wrong: Diethyl ether has an oxygen, so its molecules hydrogen-bond to one another as those of an alcohol do.
  why: The strong hydrogen bonds that raise a boiling point need an H on O, N or F, and every H of diethyl ether is on carbon.
  right: Diethyl ether can accept a hydrogen bond from water or an alcohol, but it has no such H to offer. An ether that also holds an OH has one.
```

## Tips

- Ask what the oxygen holds. H and H: water. An sp³ carbon and H: alcohol. Two carbons, neither of them a C=O carbon: ether.
- The names follow the pattern: -ol for an alcohol, -thiol for its sulfur twin, and oxirane for the ring of an epoxide.
- Many of the substances in this lesson are hazardous, and not all of them are named here. Sodium hydroxide burns skin and can blind an eye. Phenol burns too, and it poisons through the skin. Iodomethane is a poison that evaporates easily. Sodium hydride and sodium metal react violently with water, and with alcohols too, and set hydrogen free, which burns. The reactions of this lesson are for paper only.

## Reminders

```quarry-remind
- skill: SN2 and SN1 substitution
  text: Making an ether from an alkoxide and opening an epoxide with a strong nucleophile are both SN2 attacks from the back, so a crowded carbon slows them down.
- skill: Organic acids, ARIO, and arrows
  text: Phenoxide, the ion left by phenol, spreads its charge into the ring by resonance, and ethoxide holds its charge on one oxygen. That is why HO⁻ takes the H⁺ of phenol, pKa 10, and hardly touches ethanol, pKa 16.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/alcohols-ethers-and-epoxides/ladder/rung-1-two-neighbors
  title: 'Rung 1: two neighbors'
  q: 'Name the group in each molecule: (a) CH₃−O−CH₂CH₂CH₃, (b) (CH₃)₂CH−S−H.'
  steps:
  - do: In (a) the oxygen is bonded to two carbons.
    because: CH₃ stands on one side and the CH₂ of the longer chain on the other.
  - do: In (b) the sulfur is bonded to one carbon and one hydrogen.
    because: The group (CH₃)₂CH is joined through its middle carbon.
  a: |-
    (a) An ether
    (b) A thiol
  check: Trade S for O in (b), and it reads (CH₃)₂CH−O−H, an alcohol, so with S it is a thiol. In (a), trade both carbon groups for H, and it reads H−O−H, water. An ether is water with both hydrogens traded.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/alcohols-ethers-and-epoxides/ladder/rung-2-the-class-of-an-alcohol
  title: 'Rung 2: the class of an alcohol'
  q: 'Give the class of each alcohol: hexan-3-ol, 2-methylpropan-1-ol and 1-methylcyclohexan-1-ol.'
  steps:
  - do: In hexan-3-ol, carbon 3 holds the OH and is joined to carbons 2 and 4.
    because: It stands inside a straight chain, so it has two carbon neighbors.
  - do: In 2-methylpropan-1-ol, (CH₃)₂CH−CH₂−OH, carbon 1 is joined to one carbon.
    because: The branch is on carbon 2, and only the carbon with the OH counts.
  - do: In 1-methylcyclohexan-1-ol, carbon 1 is joined to two carbons of the ring and to the methyl group.
    because: The OH and the methyl group share one carbon.
  a: Secondary, primary, tertiary
  check: 'Count the hydrogens on the same carbon: one, two, none. With the OH, each carbon then has four bonds.'
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/alcohols-ethers-and-epoxides/ladder/rung-3-one-formula-two-boiling-points
  title: 'Rung 3: one formula, two boiling points'
  q: Two liquids have the formula C₄H₁₀O. One boils at about 35 °C and the other at about 117 °C. One is butan-1-ol and the other is diethyl ether, CH₃CH₂−O−CH₂CH₃. Which is which?
  steps:
  - do: Only butan-1-ol has an H on oxygen.
    because: In the ether both bonds of the oxygen go to carbon.
  - do: So molecules of butan-1-ol are held together by hydrogen bonds, and more heat is needed to pull them apart.
    because: The masses are equal, so the hydrogen bonds make the difference.
  a: Butan-1-ol boils at about 117 °C, and diethyl ether at about 35 °C.
  check: Pentane, an alkane of nearly the same mass with no oxygen at all, boils at about 36 °C. The ether behaves like the alkane.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/alcohols-ethers-and-epoxides/ladder/rung-4-a-base-strong-enough
  title: 'Rung 4: a base strong enough'
  q: You want to turn cyclohexanol, pKa about 16, almost fully into its alkoxide ion. Sodium hydroxide, NaOH, and sodium hydride, NaH, are on the list. The hydride ion, H⁻, becomes H₂, pKa about 35. Which one do you choose?
  steps:
  - do: With HO⁻, K = 10^{14 − 16} = 10^{−2}.
    because: The acid formed is water.
  - do: With H⁻, K = 10^{35 − 16} = 10^{19}.
    because: The acid formed is H₂.
  - do: Choose NaH.
    because: K is enormous, and the H₂ leaves as a gas, so the step cannot run back.
  a: Sodium hydride, NaH
  check: 'Compare the two bases without the alcohol: 35 − 14 = 21, so hydride should do better by a factor of 10^{21}. And 10^{19} ÷ 10^{−2} = 10^{21}.'
```

## Flash cards

```quarry-flash
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/alcohols-ethers-and-epoxides/flash/what-is-an-epoxide
  q: What is an epoxide?
  a: An ether bent round into a ring of three atoms, two carbons and the oxygen.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/alcohols-ethers-and-epoxides/flash/why-does-an-alcohol-boil-higher
  q: Why does an alcohol boil higher than an ether of the same mass?
  a: It has an O−H, so its molecules hold on to one another by hydrogen bonds.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/alcohols-ethers-and-epoxides/flash/which-of-these-lose-h-to
  q: 'Which of these lose H⁺ to NaOH: an alcohol, a phenol, a thiol?'
  a: The phenol, pKa about 10, and the thiol, pKa about 10.6. An alcohol, pKa about 16, hardly does.
```
