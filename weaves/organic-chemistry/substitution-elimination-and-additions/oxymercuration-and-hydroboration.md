---
id: "21782693-71de-525a-935c-d08917f21387"
slug: oxymercuration-and-hydroboration
title: Oxymercuration and hydroboration
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/substitution-elimination-and-additions/oxymercuration-and-hydroboration
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Oxymercuration and hydroboration

## In plain words

Adding water to an alkene puts H on one carbon and OH on the other, and there are three ways to do it. They are like three tools for one job, each good at something the others are not. Acid and water go through a carbocation, so OH lands on the more substituted carbon, the one with more carbon groups, but the cation may shift first. **Oxymercuration** starts with a mercury compound. The mercury sits across both carbons like a saddle, no open cation forms, and OH reaches the more substituted carbon with nothing moved. **Hydroboration** starts with a boron compound. Boron and hydrogen join together, boron on the less crowded carbon, and OH then takes boron's place. So OH ends on the less substituted carbon.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Route
  - OH goes
  - Shift
  rows:
  - - acid, water
    - to more
    - can
  - - mercury
    - to more
    - "no"
  - - boron
    - to fewer
    - "no"
  focus: []
caption: OH goes to the carbon of the C=C with more carbon groups, or to the one with fewer. Only the route through acid can shift.
```

![Values compared in marked rows](./assets/diagrams/oxymercuration-and-hydroboration-picture-1.svg)

## Why it works

In oxymercuration the mercury ion holds on to both carbons, so neither carries a full positive charge and no group is drawn over. The more substituted carbon carries more of the charge, and water joins there. In hydroboration the boron is short of electrons and the π pair flows to it. For a moment some positive charge builds on the carbon that boron does not take, and the more substituted carbon bears that best. So boron takes the other one, which is also less crowded. Its hydrogen crosses over in the same step, which puts both on one face.

## The rule

Oxymercuration: 1. Hg(OAc)₂ and H₂O, 2. NaBH₄. OH goes to the more substituted carbon, with no shift. The second step puts H where mercury was. Hydroboration and oxidation: 1. BH₃, 2. H₂O₂ and HO⁻. OH goes to the less substituted carbon, with no shift, and H and OH end on the same face. The second step puts OH exactly where boron was.

## How to do it

1. Mark the more and the less substituted carbon of the C=C.
2. Decide which one the OH has to be on.
3. For the less substituted one, choose hydroboration and oxidation.
4. For the more substituted one, draw the cation that acid would make. If it would shift, choose oxymercuration.
5. After hydroboration on a ring, draw the new H and the new OH on one face, and then see where the old groups are.

## Worked example

```quarry-example
id: organic-chemistry/substitution-elimination-and-additions/oxymercuration-and-hydroboration/example
title: One alkene, three alcohols
q: Ethenylcyclohexane is a six-membered ring with a −CH=CH₂ group on it. Which alcohol does it mainly give (a) with water and a strong acid, (b) by oxymercuration and (c) by hydroboration and oxidation?
steps:
- do: (a) H⁺ joins the CH₂ end and leaves a secondary cation next to the ring. The H of the ring carbon moves over, and water joins the ring carbon.
  because: The ring carbon is joined to three carbons, so the shift gives a tertiary cation.
- do: (b) OH goes to the inner carbon of the C=C, and H to the end.
  because: That carbon is the more substituted of the two, and with mercury in place nothing shifts.
- do: (c) OH goes to the end carbon, and H to the inner one.
  because: Boron takes the less crowded carbon, and OH then takes boron's place.
a: |-
  (a) 1-Ethylcyclohexan-1-ol
  (b) 1-Cyclohexylethan-1-ol
  (c) 2-Cyclohexylethan-1-ol
check: 'Water was added each time, so all three have the formula C₈H₁₄ + H₂O = C₈H₁₆O. The class of the alcohol tells them apart: tertiary, secondary, primary.'
```

## The trap

Thinking that OH ends cis to the group that was there before. In hydroboration it is the new H and the new OH that share a face. On 1-ethylcyclopentene that pushes the old ethyl group to the other face, so OH and ethyl come out trans.

## Other ways to see it

```quarry-ways
- label: By where the atoms come from
  text: All three routes add H and OH, but they take them from different places. With acid, the H comes from H₃O⁺, the acid in the water, and the OH from a water molecule. With mercury, the OH comes from water and the H from NaBH₄. With boron, the H comes from BH₃ and the O of the OH from H₂O₂.
- label: As a map of one alkene
  text: 'Ethenylcyclohexane has its C=C on a chain beside a ring carbon that holds an H. Each route puts the OH on a different carbon: the ring carbon after a shift, the inner carbon of the C=C, or its end.'
  visual:
    kind: smiles
    params:
      smiles: C=CC1CCCCC1
      formula: C8H14
      name: Ethenylcyclohexane
    caption: Three routes, three carbons for the OH. The worked example takes them one at a time.
```

## Common mistakes

```quarry-counter
- wrong: The boron route puts H on the less substituted carbon, since H always goes there.
  why: Boron takes the less substituted carbon and holds the place for OH. The hydrogen goes to the other one.
  right: After hydroboration and oxidation, OH is on the less substituted carbon and H on the more substituted one.
```

## Tips

- Boron keeps a seat for oxygen: wherever B sits, OH will sit.
- These are reactions to work through on paper. Mercury compounds are toxic, and borane can catch fire in air.

## Reminders

```quarry-remind
- skill: Carbocation stability and shifts
  text: 'A secondary cation beside a tertiary carbon turns into a tertiary one: an H moves over with its two electrons, and the charge moves the other way.'
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/substitution-elimination-and-additions/oxymercuration-and-hydroboration/ladder/rung-1-a-straight-chain
  title: 'Rung 1: a straight chain'
  q: What does pent-1-ene give (a) by oxymercuration and (b) by hydroboration and oxidation?
  steps:
  - do: (a) OH goes to carbon 2.
    because: Carbon 2 has one carbon group on it and carbon 1 has none, so carbon 2 is the more substituted.
  - do: (b) OH goes to carbon 1.
    because: Boron takes the less crowded end, and OH replaces it there.
  a: |-
    (a) Pentan-2-ol
    (b) Pentan-1-ol
  check: Both are C₅H₁₂O, pent-1-ene plus water. Pentan-2-ol is secondary, with OH on the more substituted carbon, and pentan-1-ol is primary.
- id: organic-chemistry/substitution-elimination-and-additions/oxymercuration-and-hydroboration/ladder/rung-2-choose-the-route
  title: 'Rung 2: choose the route'
  q: "2,3-Dimethylbut-1-ene is to become 2,3-dimethylbutan-1-ol. Which route does it?"
  steps:
  - do: The C=C joins carbon 1, a CH₂, to carbon 2, which holds a methyl and an isopropyl group. The OH has to be on carbon 1.
    because: The name of the alcohol ends in 1-ol.
  - do: Carbon 1 is the less substituted one, so the route is hydroboration and oxidation.
    because: It is the only one of the three that puts OH there.
  a: "1. BH₃, 2. H₂O₂ and HO⁻"
  check: The other two routes aim at carbon 2 and would give 2,3-dimethylbutan-2-ol, a tertiary alcohol.
- id: organic-chemistry/substitution-elimination-and-additions/oxymercuration-and-hydroboration/ladder/rung-3-on-a-ring
  title: 'Rung 3: on a ring'
  q: "1-Ethylcyclopentene goes through hydroboration and oxidation. On which carbon is the OH, and is it cis or trans to the ethyl group?"
  steps:
  - do: Boron joins carbon 2 and H joins carbon 1, both on the same face, say the top.
    because: Carbon 2 is the less substituted carbon, and the two are added in one step.
  - do: The new H on the top of carbon 1 pushes the ethyl group to the bottom.
    because: Carbon 1 now has four groups, and the ring leaves one place above it and one below.
  - do: OH takes boron's place on the top of carbon 2.
    because: The oxidation step keeps the arrangement.
  a: 'On carbon 2, trans to the ethyl group: trans-2-ethylcyclopentan-1-ol'
  check: Adding from the bottom face instead gives the mirror image of this molecule, which is also trans. The product is an equal mixture of the two forms.
- id: organic-chemistry/substitution-elimination-and-additions/oxymercuration-and-hydroboration/ladder/rung-4-two-ways-to-one-alcohol
  title: 'Rung 4: two ways to one alcohol'
  q: Find two different alkenes that give 3-methylbutan-2-ol, CH₃−CH(OH)−CH(CH₃)₂, and name the route for each.
  steps:
  - do: 'The C=C joined the OH carbon, carbon 2, to one of its neighbors: carbon 1 or carbon 3.'
    because: When nothing shifts, H and OH land on the two carbons of the old C=C.
  - do: 'With carbon 1: 3-methylbut-1-ene. OH is on the more substituted carbon, so the route is oxymercuration.'
    because: Acid would shift the H of carbon 3 and give a tertiary alcohol.
  - do: 'With carbon 3: 2-methylbut-2-ene. OH is on the less substituted carbon, so the route is hydroboration and oxidation.'
    because: In that alkene, one carbon of the C=C holds two methyl groups and the other holds one.
  a: "3-Methylbut-1-ene by oxymercuration, and 2-methylbut-2-ene by hydroboration and oxidation"
  check: 'Acid and water turn both of these alkenes into 2-methylbutan-2-ol: the first by a shift, the second directly. So neither route can be replaced by acid.'
```

## Flash cards

```quarry-flash
- id: organic-chemistry/substitution-elimination-and-additions/oxymercuration-and-hydroboration/flash/which-route-adds-water-with-oh
  q: Which route adds water with OH on the more substituted carbon and no shift?
  a: 'Oxymercuration: 1. Hg(OAc)₂ and H₂O, 2. NaBH₄.'
- id: organic-chemistry/substitution-elimination-and-additions/oxymercuration-and-hydroboration/flash/after-hydroboration-and-oxidation-where-is
  q: After hydroboration and oxidation, where is the OH, and on which face?
  a: On the less substituted carbon, on the same face as the new H.
- id: organic-chemistry/substitution-elimination-and-additions/oxymercuration-and-hydroboration/flash/why-does-nothing-shift-in-oxymercuration
  q: Why does nothing shift in oxymercuration?
  a: The mercury bridges both carbons, so there is no open carbocation.
```
