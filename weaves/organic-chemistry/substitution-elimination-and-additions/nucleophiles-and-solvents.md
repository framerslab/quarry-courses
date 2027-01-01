---
id: "4f038a1a-e2e7-53a1-83a4-bb51499f5af1"
slug: nucleophiles-and-solvents
title: Nucleophiles and solvents
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/substitution-elimination-and-additions/nucleophiles-and-solvents
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Nucleophiles and solvents

## In plain words

The liquid a reaction happens in takes part in it. Picture a guest trying to leave a party. Friends who help with the coat make leaving quick, and friends who hang on the arms of a newcomer slow her down. Water and alcohols do both. Each has a hydrogen on an oxygen, and that hydrogen holds on to negative ions. A polar solvent with such a hydrogen, on O or on N, is called **polar protic**. It helps a leaving group go, and it slows a small negative nucleophile. A polar solvent with no such hydrogen, such as acetone or DMSO (dimethyl sulfoxide), is called **polar aprotic**. It leaves negative ions nearly bare and ready to attack.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Solvent
  - O−H, N−H
  - Anions
  rows:
  - - Polar protic
    - "yes"
    - held
  - - Polar aprotic
    - "no"
    - held weakly
  focus: []
caption: Look in the formula for an O−H or N−H bond. With one, the solvent holds a small anion such as Cl⁻. Without one, it holds the anion only weakly.
```

![Values compared in marked rows](./assets/diagrams/nucleophiles-and-solvents-picture-1.svg)

## Why it works

SN1 begins by making ions out of a neutral molecule, and a solvent that surrounds both ions lowers the cost of that step. SN2 with a negative nucleophile is different. It begins with a small, concentrated charge and spreads that charge over two groups at the top of the climb. Water holds the concentrated charge more tightly than the spread one, so it makes the climb higher. An aprotic solvent holds the ion only weakly, so the climb stays low. Size matters for the same reason: F⁻ packs its charge into little space and is held hardest, while I⁻ is large and is held least.

## The rule

A polar protic solvent speeds SN1. A polar aprotic solvent speeds SN2 with a negative nucleophile. When two nucleophiles attack with the same atom and neither is bulky, the stronger base is usually the better one, so HO⁻ beats H₂O. Down a column of the periodic table, a protic solvent favors the larger ion. For the halide ions an aprotic solvent usually turns the order around and favors the smaller one, as long as the salt is dissolved and its ions are apart.

## How to do it

1. Look for a hydrogen on O or N in the solvent. If there is one, the solvent is protic.
2. Look at the atoms that attack. If they are the same in both nucleophiles, pick the stronger base, the one whose acid has the higher pKa.
3. If they are in one column of the periodic table, pick the larger in a protic solvent. For two halide ions in an aprotic solvent, pick the smaller.
4. Look at bulk. A crowded ion such as tert-butoxide, (CH₃)₃C−O⁻, is a poor nucleophile, however strong a base it is.
5. Match the solvent to the path you want: protic for SN1, aprotic for SN2 with a negative nucleophile.

## Table

```quarry-table
head:
- Solvent
- Formula
- H on O or N?
- Class
rows:
- - water
  - H₂O
  - "yes"
  - protic
- - methanol
  - CH₃OH
  - "yes"
  - protic
- - acetic acid
  - CH₃CO₂H
  - "yes"
  - protic
- - acetone
  - CH₃COCH₃
  - "no"
  - aprotic
- - DMSO
  - CH₃SOCH₃
  - "no"
  - aprotic
- - DMF (dimethylformamide)
  - HCON(CH₃)₂
  - "no"
  - aprotic
- - acetonitrile
  - CH₃CN
  - "no"
  - aprotic
```

## Worked example

```quarry-example
id: organic-chemistry/substitution-elimination-and-additions/nucleophiles-and-solvents/example
title: Chloride in two solvents
q: Chloride ion replaces the iodide of 1-iodobutane by SN2, once in methanol and once in DMF. (a) In which solvent is it faster? (b) In each solvent, is bromide ion a faster or a slower nucleophile than chloride?
steps:
- do: Methanol, CH₃OH, has a hydrogen on O. DMF, HCON(CH₃)₂, has all its hydrogens on carbon.
  because: So methanol is protic and DMF is aprotic.
- do: Chloride is faster in DMF.
  because: Methanol's hydrogen bonds hold the ion back, and DMF leaves it nearly bare.
- do: Bromide is faster than chloride in methanol and slower in DMF.
  because: The two are in one column. The larger ion wins in a protic solvent and the smaller in an aprotic one.
a: |-
  (a) In DMF.
  (b) Bromide is faster than chloride in methanol and slower than chloride in DMF.
check: 'Count DMF''s hydrogens: one on the C=O carbon and three on each methyl group, 7 in all. None is on the nitrogen, so DMF cannot cage either ion. The two orders agree with the lesson''s chart of the halide ions: Br⁻ ahead of Cl⁻ in methanol, and Cl⁻ ahead of Br⁻ in DMSO, which is aprotic as DMF is.'
```

## The trap

Choosing a solvent by the word polar alone. Water and DMSO are both polar, and for a negative nucleophile they pull in opposite directions: water holds the ion back, and DMSO leaves it nearly free.

## Other ways to see it

```quarry-ways
- label: As a cage
  text: In water, several hydrogens point at a chloride ion from all sides. Before the ion can attack, some of that cage has to come apart, and that costs energy. In DMSO the positive end of the molecule is buried between two methyl groups, so the ion is held only weakly and no cage of hydrogen bonds forms around it.
- label: As an order that turns around
  text: 'The four halide ions usually rank one way as nucleophiles in methanol and the other way in DMSO. The cage explains it: F⁻ is the smallest and is caged hardest, so it is last in methanol, and with the cage gone it is first. The exact order can vary with the halide attacked and with the positive ion of the salt.'
  visual:
    kind: value_rows
    params:
      headings:
      - Place
      - CH₃OH
      - DMSO
      rows:
      - - first
        - I⁻
        - F⁻
      - - second
        - Br⁻
        - Cl⁻
      - - third
        - Cl⁻
        - Br⁻
      - - fourth
        - F⁻
        - I⁻
      focus: []
    caption: The usual order of the halide ions as nucleophiles, fastest first, in a protic and in an aprotic solvent.
```

## Common mistakes

```quarry-counter
- wrong: The strongest base is always the best nucleophile.
  why: A base is judged by how firmly it holds H⁺, and a nucleophile by how fast it attacks a carbon. In water HS⁻ is a weaker base than HO⁻ and a faster nucleophile, and tert-butoxide is a strong base that is too bulky to attack well.
  right: Base strength ranks two nucleophiles only when the same atom attacks and neither is crowded.
```

## Tips

- Protic solvents carry an O−H or an N−H bond. Look for that bond, not for the letters O and N.
- Both classes in this lesson are polar for a reason: they have to dissolve salts such as sodium azide.
- Hydrogen sulfide is a poisonous gas, and sodium azide is a strong poison. Compare them on paper.

## Reminders

```quarry-remind
- skill: Hydrogen bonds
  text: A hydrogen on O or N carries a small positive charge, so it is drawn to a negative ion or to a lone pair.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/substitution-elimination-and-additions/nucleophiles-and-solvents/ladder/rung-1-protic-or-aprotic
  title: 'Rung 1: protic or aprotic'
  q: 'Sort these solvents: ethanol, CH₃CH₂OH; acetonitrile, CH₃CN; formamide, HCONH₂.'
  steps:
  - do: Ethanol has a hydrogen on O, and formamide has two on N.
    because: Either place makes a solvent protic.
  - do: Acetonitrile has three hydrogens, all on carbon.
    because: Its nitrogen is bonded to carbon alone, so it has no hydrogen to give.
  a: Ethanol and formamide are protic. Acetonitrile is aprotic.
  check: Put a methyl group in place of each N−H hydrogen of formamide and you have DMF, which is aprotic. Ethanol's O−H bond and acetonitrile's three C−H bonds settle the other two.
- id: organic-chemistry/substitution-elimination-and-additions/nucleophiles-and-solvents/ladder/rung-2-the-better-nucleophile
  title: 'Rung 2: the better nucleophile'
  q: 'Pick the better nucleophile in each pair, both in water: (a) HS⁻ or H₂S; (b) HO⁻ or acetate, CH₃CO₂⁻; (c) HS⁻ or HO⁻.'
  steps:
  - do: '(a) Sulfur attacks in both, so take the stronger base: HS⁻.'
    because: An ion that has lost its H⁺ holds a more available pair of electrons than the acid it came from.
  - do: '(b) Oxygen attacks in both, so take the stronger base: HO⁻.'
    because: Water has pKa about 15.7 and acetic acid about 4.8, so hydroxide is the stronger base.
  - do: '(c) Sulfur is below oxygen in its column and water is protic, so take the larger: HS⁻.'
    because: Water cages the small oxygen ion more tightly.
  a: |-
    (a) HS⁻
    (b) HO⁻
    (c) HS⁻
  check: In (c) the base test would pick HO⁻, since H₂S has pKa about 7. That test is for one attacking atom only, so it does not apply here. In (a) and in (b) one and the same atom attacks, so there it does.
- id: organic-chemistry/substitution-elimination-and-additions/nucleophiles-and-solvents/ladder/rung-3-which-change-helps
  title: 'Rung 3: which change helps'
  q: Name a change of solvent that speeds each swap. (a) 2-Bromo-2-methylbutane reacts with water in a mixture of water and acetone. (b) 1-Bromohexane reacts with azide ion in methanol.
  steps:
  - do: (a) The carbon is tertiary, so the path is SN1. Use more water and less acetone.
    because: Water surrounds the two ions that form in the slow step better than acetone does.
  - do: (b) The carbon is primary and azide is a strong nucleophile, so the path is SN2. Use DMSO or DMF in place of methanol.
    because: Without O−H hydrogens around it, azide attacks faster.
  a: |-
    (a) A larger share of water
    (b) A polar aprotic solvent, such as DMSO or DMF
  check: The changes go in opposite directions, toward protic and toward aprotic, as they should for SN1 and for SN2 with a negative nucleophile.
- id: organic-chemistry/substitution-elimination-and-additions/nucleophiles-and-solvents/ladder/rung-4-same-rate-new-product
  title: 'Rung 4: the same rate, a new product'
  q: "3-Bromo-3-ethylpentane reacts with methanol. In a second mixture some sodium azide is dissolved as well. What happens to the rate, and what happens to the products?"
  steps:
  - do: Carbon 3 is joined to three ethyl groups, so the swap is SN1, and the slow step is the loss of bromide.
    because: A tertiary carbon is closed to SN2, even for a strong nucleophile.
  - do: The rate stays nearly the same.
    because: Azide takes no part in the slow step.
  - do: Azide and methanol then compete for the same positive carbon.
    because: The fast second step belongs to whichever nucleophile gets there.
  a: The rate hardly changes. Part of the swap product is now 3-azido-3-ethylpentane, beside 3-ethyl-3-methoxypentane.
  check: If azide had opened an SN2 path, the rate would have a term with [N₃⁻] in it and would climb as azide is added. The cation has its charge on carbon 3, so azide and methanol both end there.
```

## Flash cards

```quarry-flash
- id: organic-chemistry/substitution-elimination-and-additions/nucleophiles-and-solvents/flash/which-solvent-class-speeds-sn1-and
  q: Which solvent class speeds SN1, and which speeds SN2 with a negative nucleophile?
  a: Polar protic speeds SN1. Polar aprotic speeds SN2 with a negative nucleophile.
- id: organic-chemistry/substitution-elimination-and-additions/nucleophiles-and-solvents/flash/order-the-halide-ions-as-nucleophiles
  q: Order the halide ions as nucleophiles in methanol, fastest first.
  a: I⁻, Br⁻, Cl⁻, F⁻. The smallest ion is caged hardest.
- id: organic-chemistry/substitution-elimination-and-additions/nucleophiles-and-solvents/flash/why-is-tert-butoxide-a-poor-nucleophile
  q: Why is tert-butoxide a poor nucleophile, though it is a strong base?
  a: It is bulky, so it cannot get close to the back of a carbon.
```
