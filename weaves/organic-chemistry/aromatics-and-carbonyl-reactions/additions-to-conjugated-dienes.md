---
id: "9aac7306-dd85-5448-a936-be34d386dc20"
slug: additions-to-conjugated-dienes
title: Additions to conjugated dienes
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/aromatics-and-carbonyl-reactions/additions-to-conjugated-dienes
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Additions to conjugated dienes

## In plain words

Two doors lead out of one room, and people leave by either of them. An addition to a conjugated diene has two ways out like that. Buta-1,3-diene, CH₂=CH−CH=CH₂, has two double bonds with one single bond between them. When HBr adds, H⁺ joins an end carbon first. The positive charge that is left does not sit on one carbon. Carbon 2 and carbon 4 share it, and Br⁻ can join either one. So one diene and one HBr can give two products. If Br⁻ joins carbon 2, the result is the **1,2-product**. If it joins carbon 4, it is the **1,4-product**. The two numbers name the carbons that gained the H and the Br.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      A[CH₂=CH−CH=CH₂] -->|H⁺ on C1| B[C2 and C4 share +]
      B -->|Br⁻ on C2| C[1,2-product]
      B -->|Br⁻ on C4| D[1,4-product]
  title: HBr adds to buta-1,3-diene
caption: One cation, two places for Br⁻. C1 to C4 are the four carbons of the diene, counted from the end that takes the H⁺.
```

![HBr adds to buta-1,3-diene. CH₂=CH−CH=CH₂ leads to C2 and C4 share + (H⁺ on C1). C2 and C4 share + leads to 1,2-product (Br⁻ on C2) and 1,4-product (Br⁻ on C4).](./assets/diagrams/additions-to-conjugated-dienes-picture-1.svg)

## Why it works

Bromide is set free next to carbon 2, and carbon 2 also bears more of the charge, so the 1,2-product forms faster. The 1,4-product is the more stable of the two, because its C=C holds two carbon groups and not one. In the cold, each molecule keeps the first shape it takes, and the faster path wins. This is **kinetic control**. When it is warm, the C−Br bond next to the C=C breaks and forms again and again. The two products come to equilibrium, and the more stable one wins. This is **thermodynamic control**.

## The rule

H⁺ joins the end of the diene that leaves the steadier **allylic cation**, a cation whose charge sits next to a C=C and is shared across three carbons. X⁻ joins either end of those three. Cold: the faster product leads, as a rule the 1,2-product. Warm, with time for the reaction to run both ways: the more stable product leads, often the 1,4-product.

## How to do it

1. Number the four carbons of the diene, starting at the end that takes the H⁺.
2. Draw the cation with the charge on carbon 2. Move the C=C with one arrow and draw it with the charge on carbon 4.
3. Join X⁻ to the charged carbon of each drawing. That gives the 1,2-product and the 1,4-product.
4. Count the carbon groups on the C=C of each product. The one with more is the more stable, as a rule.
5. Cold: choose the 1,2-product, as a rule. Warm, with time for the addition to run both ways: choose the more stable one.

## Table

```quarry-table
head:
- Question
- Cold
- Warm
rows:
- - Temperature, for HBr and buta-1,3-diene
  - "0 °C or below"
  - about 40 °C
- - Does the addition run backward?
  - hardly
  - yes, all the time
- - What decides?
  - which product forms faster
  - which product is more stable
- - Main product
  - "3-bromobut-1-ene (1,2)"
  - "1-bromobut-2-ene (1,4)"
```

## Worked example

```quarry-example
id: organic-chemistry/aromatics-and-carbonyl-reactions/additions-to-conjugated-dienes/example
title: Two products from one diene
q: HBr adds once to 2,3-dimethylbuta-1,3-diene, CH₂=C(CH₃)−C(CH₃)=CH₂. Draw both products, and say which one leads when the mixture is kept warm.
steps:
- do: 'H⁺ joins carbon 1 and leaves the charge on carbon 2: (CH₃)₂C⁺−C(CH₃)=CH₂.'
  because: The two ends of the diene are alike, and this puts the charge on a tertiary carbon next to the C=C.
- do: 'Move the C=C: (CH₃)₂C=C(CH₃)−CH₂⁺.'
  because: A π bond next to a + charge moves over, so carbon 4 shares the charge.
- do: Br⁻ on carbon 2 gives (CH₃)₂CBr−C(CH₃)=CH₂. Br⁻ on carbon 4 gives (CH₃)₂C=C(CH₃)−CH₂Br.
  because: Bromide joins a carbon that has a share of the charge.
- do: 'Count the groups on each C=C: two in the first product, four in the second.'
  because: Carbon groups steady a double bond, and warmth lets the steadier product win.
a: "3-Bromo-2,3-dimethylbut-1-ene (1,2) and 1-bromo-2,3-dimethylbut-2-ene (1,4)\nWarm: the 1,4-product leads"
check: The diene is C₆H₁₀. Adding HBr gives C₆H₁₁Br, and both products have 6 carbons, 11 hydrogens, one Br and one C=C. The 1,2-product has its C=C at the end, and the 1,4-product in the middle, with more groups on it, so warmth favors the second.
visual:
  kind: smiles
  params:
    smiles: CC(C)(Br)C(C)=C.CC(C)=C(C)CBr
    name: The 1,2- and the 1,4-product
  caption: Left, Br on carbon 2 and the C=C at the end. Right, Br on carbon 4 and the C=C in the middle.
```

## The trap

Leaving the double bond where it was. In the 1,4-product the C=C lies between carbons 2 and 3, where the single bond used to be. Draw the second form of the cation first, then add Br to it.

## Other ways to see it

```quarry-ways
- label: As two valleys
  text: From a mountain hut, one trail climbs a little and drops into a high valley. The other climbs more and drops into a deep one. On a cold day walkers take the lower climb and stay where they land, so the high valley fills. On a warm day they have the energy to walk back up and choose again, many times over, and most end in the deep valley.
- label: With arrows
  text: After H⁺ has joined carbon 1, the + charge is on carbon 2, next to the C=C of carbons 3 and 4. One arrow moves that π pair toward carbon 2, and the charge is now on carbon 4. The real cation is a blend of the two drawings.
  visual:
    kind: smiles
    params:
      smiles: C[CH+]C=C.CC=C[CH2+]
      name: One cation, drawn twice
    caption: Left, the charge on carbon 2. Right, the charge on carbon 4. Carbon 1 is the CH₃ on the left end of each drawing.
```

## Common mistakes

```quarry-counter
- wrong: The 1,4-product is always the more stable one.
  why: In 1-phenylbuta-1,3-diene, C₆H₅−CH=CH−CH=CH₂, H⁺ joins the CH₂ end. Br⁻ on the very next carbon leaves the C=C beside the benzene ring, where it belongs to one long conjugated row. Br⁻ on the far carbon breaks that row.
  right: Here the 1,2-product, C₆H₅−CH=CH−CHBr−CH₃, is the more stable one, so it leads when warm. Compare the double bonds, not the numbers.
- wrong: H⁺ can join carbon 2 of buta-1,3-diene as well as carbon 1.
  why: That would leave ⁺CH₂−CH₂−CH=CH₂, a primary cation with a CH₂ between the charge and the C=C, so nothing shares the charge.
  right: H⁺ joins an end of the row, because only then is the cation allylic.
```

## Tips

- 1,2 and 1,4 count along the row of four carbons. They need not match the numbers in the product's name.
- A quick test: after one addition, one C=C is left, and Br sits on a carbon beside it.
- HBr, HCl and Br₂ burn skin and lungs, and buta-1,3-diene is a gas that burns readily and can cause cancer. Here they stay on paper.

## Reminders

```quarry-remind
- skill: Carbocation stability
  text: Tertiary is steadier than secondary, and secondary is steadier than primary. A C=C next to the charge steadies it further.
- skill: Conjugation
  text: Double bonds are conjugated when exactly one single bond stands between them, as in CH₂=CH−CH=CH₂.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/aromatics-and-carbonyl-reactions/additions-to-conjugated-dienes/ladder/rung-1-two-paths-one-product
  title: 'Rung 1: two paths, one product'
  q: HBr adds to penta-1,3-diene, CH₂=CH−CH=CH−CH₃, with H⁺ on carbon 1. Leave E and Z and mirror-image forms aside. Which bromide forms, and why is there only one?
  steps:
  - do: 'The charge is on carbon 2: CH₃−CH⁺−CH=CH−CH₃. After one arrow it is on carbon 4: CH₃−CH=CH−CH⁺−CH₃.'
    because: The C=C next to the charge moves over.
  - do: Turn the second drawing around. It is the first one.
    because: Each charged carbon holds a CH₃ and stands next to the same CH=CH.
  a: Both ways give 4-bromopent-2-ene, CH₃−CHBr−CH=CH−CH₃
  check: 'Count from either end of the cation: CH₃, CH, CH, CH, CH₃. A row that reads the same both ways has two like ends.'
- id: organic-chemistry/aromatics-and-carbonyl-reactions/additions-to-conjugated-dienes/ladder/rung-2-bromine-in-place-of-hbr
  title: 'Rung 2: Br₂ in place of HBr'
  q: One Br₂ adds to buta-1,3-diene. Give the 1,2-product and the 1,4-product.
  steps:
  - do: 'Draw it as for H⁺ to see which carbons can get the second Br: with Br on carbon 1, carbons 2 and 4 share the charge.'
    because: Br₂ is an electrophile, and Br⁻ is left over. In the real ion the first Br can also lean on carbon 2 and form a bridge. That changes the arrangement in space, and the two places stay the same.
  - do: Br⁻ joins carbon 2 or carbon 4.
    because: Those two carbons have the charge.
  a: "1,2: CH₂Br−CHBr−CH=CH₂, 3,4-dibromobut-1-ene\n1,4: CH₂Br−CH=CH−CH₂Br, 1,4-dibromobut-2-ene"
  check: 'Each product has the four carbons, two Br and one C=C: C₄H₆Br₂, which is C₄H₆ + Br₂. In the first the two Br are on neighbors and the C=C is at the end. In the second they are on both ends and the C=C is in the middle.'
- id: organic-chemistry/aromatics-and-carbonyl-reactions/additions-to-conjugated-dienes/ladder/rung-3-a-diene-in-a-ring
  title: 'Rung 3: a diene in a ring'
  q: HCl adds once to cyclohexa-1,3-diene. Number the ring so that the C=C bonds are 1,2 and 3,4, put H⁺ on carbon 1, and name each product.
  steps:
  - do: Carbon 2 has the charge next to the C=C of carbons 3 and 4, so carbon 4 shares it.
    because: It is the same three-carbon row as in an open chain.
  - do: Cl on carbon 2 leaves the C=C at 3,4. Cl on carbon 4 leaves it at 2,3.
    because: The C=C ends between the two carbons of the row that did not take Cl, so it stands next to the carbon with Cl both times.
  a: "3-Chlorocyclohexene both times"
  check: In each product, the carbon with Cl has a C=C on one side and a CH₂ on the other, and the ring has three CH₂ groups. The names must be the same.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/additions-to-conjugated-dienes/ladder/rung-4-when-the-count-is-a-tie
  title: 'Rung 4: when the count is a tie'
  q: HBr adds to hexa-2,4-diene, CH₃−CH=CH−CH=CH−CH₃, and the mixture is kept warm. Which two bromides form, and does the count of carbon groups on the C=C favor one of them?
  steps:
  - do: H⁺ joins carbon 2, an end of the row of four sp² carbons. The charge is shared by carbons 3 and 5.
    because: The row of p orbitals runs from carbon 2 to carbon 5, so its ends are 2 and 5.
  - do: The products are CH₃CH₂−CHBr−CH=CH−CH₃ and CH₃CH₂−CH=CH−CHBr−CH₃.
    because: Br⁻ joins carbon 3 or carbon 5.
  - do: Each C=C holds two carbon groups, one at each end.
    because: The rule of thumb for stability looks at this count, and here the count is the same.
  a: "4-Bromohex-2-ene and 2-bromohex-3-ene. The count is a tie, two groups on each C=C, so it favors neither, and a mixture is to be expected."
  check: C₆H₁₀ + HBr = C₆H₁₁Br, for both. Take Br⁻ off either one, and the same cation comes back, with its charge on carbons 3 and 5, so the two belong together. In both, Br is on a secondary carbon next to the C=C, so that does not break the tie either.
```

## Flash cards

```quarry-flash
- id: organic-chemistry/aromatics-and-carbonyl-reactions/additions-to-conjugated-dienes/flash/why-does-a-conjugated-diene-give
  q: Why can a conjugated diene give two products with one HBr?
  a: The cation shares its charge between two carbons, and Br⁻ can join either one. When the two ends of the cation are alike, both ways give one product.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/additions-to-conjugated-dienes/flash/hbr-and-buta-1-3-diene-which
  q: 'HBr and buta-1,3-diene: which product leads in the cold, and why?'
  a: The 1,2-product, because it forms faster and does not turn back.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/additions-to-conjugated-dienes/flash/what-does-thermodynamic-control-mean
  q: What does thermodynamic control mean?
  a: The products come to equilibrium, and the more stable one leads.
```
