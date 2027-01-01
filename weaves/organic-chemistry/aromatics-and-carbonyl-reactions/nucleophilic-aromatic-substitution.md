---
id: "9ed02132-b4d5-510d-b996-ad936ab61d05"
slug: nucleophilic-aromatic-substitution
title: 'Nucleophiles on a ring: SNAr and benzyne'
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/aromatics-and-carbonyl-reactions/nucleophilic-aromatic-substitution
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Nucleophiles on a ring: SNAr and benzyne

## In plain words

Bring two north poles of magnets together, and they push each other away. A nucleophile that comes near a benzene ring meets something like that, because both are rich in electrons. So bromobenzene ignores the reagents that turn a bromoalkane into an ether. There are two ways around this. If the ring holds a strong puller such as NO₂ in the right place, the nucleophile can join first and the halide leaves second. That is **SNAr**, nucleophilic aromatic substitution. If the base is extremely strong, H⁺ and the halide leave first, from two neighboring carbons. That makes **benzyne**, a ring with a strained triple bond, and the nucleophile joins it second.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      A{Puller o or p?} -->|yes| B[SNAr]
      A -->|no| C{NH₂⁻, H next to X?}
      C -->|yes| D[Benzyne]
      C -->|no| E[Neither path]
  title: A halide X on a benzene ring
caption: 'First: is a strong puller, such as NO₂ or C≡N, ortho or para (o, p) to X? If not: is a base as strong as NH₂⁻ there, and an H on a carbon next to X? Only with both does benzyne form. Without them, neither path of this lesson is open.'
```

![A halide X on a benzene ring. Puller o or p? leads to SNAr (yes) and NH₂⁻, H next to X? (no). NH₂⁻, H next to X? leads to Benzyne (yes) and Neither path (no). Puller o or p? and NH₂⁻, H next to X? stand in diamonds.](./assets/diagrams/nucleophilic-aromatic-substitution-picture-1.svg)

## Why it works

SN2 is closed, because the back of the C−X bond lies inside the ring. In SNAr the nucleophile's pair goes into the ring, and three carbons share the − charge: the two ortho and the one para to the place of attack. A NO₂ on one of them takes the charge onto its oxygens. As a rule this first step is the slow one. So the halide that drains its own carbon best is the fastest, and that is fluoride, although C−F is the strongest of the four carbon-halogen bonds. That bond breaks only after the hard part is over.

## The rule

SNAr by the path of this lesson needs a leaving group, as a rule a halide, with a strong puller ortho or para to it. The nucleophile adds to the carbon with the halide, the halide leaves, and the nucleophile ends in its place. An amine with an H on N also loses an H⁺ on the way. Because the joining is the slow step as a rule, fluoride is the fastest halide, mostly by far.
The benzyne path needs a very strong base, such as NH₂⁻, and an H on a carbon next to the halide. The nucleophile can end on either carbon of the triple bond, so a mixture is common.

## How to do it

1. Find the halide X and look for NO₂, C≡N or C=O groups ortho or para to it.
2. One is there: draw the nucleophile on the carbon with X, move the − charge around to the puller, then push X out.
3. None is there: ask whether the base is as strong as NH₂⁻. If it is not, nothing happens.
4. With such a base, find each H next to X. Take H⁺ and X⁻ away and draw the triple bond.
5. Add the nucleophile to each end of the triple bond in turn, give H⁺ to the other end, and compare the products.

## Table

```quarry-table
head:
- ""
- SNAr
- Benzyne
rows:
- - Needs
  - as a rule a strong puller ortho or para to X
  - a very strong base and an H next to X
- - First
  - the nucleophile joins
  - H⁺ and X⁻ leave
- - In between
  - a ring with a − charge
  - a ring with a strained triple bond
- - Nucleophile ends
  - on the carbon that held X
  - on that carbon or the one next to it
- - Halides
  - F is fastest as a rule
  - Cl, Br and I are used, and F⁻ leaves poorly
```

## Worked example

```quarry-example
id: organic-chemistry/aromatics-and-carbonyl-reactions/nucleophilic-aromatic-substitution/example
title: Which fluoride goes?
q: "1,2-Difluoro-4-nitrobenzene meets one equivalent of sodium methoxide, CH₃O⁻ Na⁺. Which fluoride is replaced, and what is the product?"
steps:
- do: Find the places. NO₂ is on carbon 4. F on carbon 1 is para to it, and F on carbon 2 is meta to it.
  because: Carbon 1 is straight across from carbon 4, and carbon 2 is two steps away.
- do: Try CH₃O⁻ on carbon 1. The − charge is shared by carbons 2, 4 and 6, and carbon 4 holds the NO₂.
  because: Ortho and para to the place of attack are 2, 6 and 4.
- do: Try it on carbon 2. The charge is shared by carbons 1, 3 and 5, and none of them holds the NO₂.
  because: NO₂ is meta to this place.
- do: The attack on carbon 1 is the lower climb. F⁻ leaves from there.
  because: The nitro group holds the charge on its oxygens.
a: The fluoride on carbon 1, para to NO₂. The product is 2-fluoro-1-methoxy-4-nitrobenzene.
check: C₆H₃F₂NO₂ + CH₃O⁻ = C₇H₆FNO₃ + F⁻. One F is left, and it is next to the new OCH₃.
visual:
  kind: smiles
  params:
    smiles: COc1ccc([N+](=O)[O-])cc1F
    formula: C7H6FNO3
    name: The product
  caption: OCH₃ stands straight across from NO₂, and the remaining F is meta to NO₂.
```

## The trap

Judging the halide as in SN2. There a weak bond is good, and iodide leaves best. In SNAr the slow step comes before the bond breaks, so fluoride, the worst of them in SN2, is the best.

## Other ways to see it

```quarry-ways
- label: By the order of events
  text: 'SNAr, as this lesson has it: add, then leave. Benzyne: leave, then add. SN2: both at once, and a carbon of a benzene ring cannot do it. The event that comes first tells you what to look for: a ring that a puller has drained for SNAr, and a very strong base for benzyne.'
- label: As EAS with the signs turned
  text: In EAS a pair of ring electrons goes out to E⁺, the ring turns positive, and H⁺ leaves. In SNAr a pair comes in with the nucleophile, the ring turns negative, and a halide leaves with its pair. In both, three ring carbons share the charge, and the last step gives the closed loop back.
```

## Going further

```quarry-parts
- title: The benzyne path
  plain: Sodium amide, NaNH₂, is a base strong enough to pull H⁺ off a benzene ring, from a carbon next to the halogen. The halide leaves from the carbon beside it, and the two carbons share a third bond. It is weak, because its two orbitals lie in the plane of the ring and point away from each other, so they overlap poorly. Benzyne lives for a moment only. A nucleophile adds to one of its two carbons, and the other takes H⁺.
  facts:
  - The triple bond has no memory of which carbon held the halide.
  - No H on a carbon next to the halide means no benzyne.
  visual:
    kind: smiles
    params:
      smiles: C1=CC=CC#C1
      formula: C6H4
      name: Benzyne
    caption: Two hydrogens fewer than benzene. The triple bond is bent into a ring of six, which strains it.
  example:
    id: organic-chemistry/aromatics-and-carbonyl-reactions/nucleophilic-aromatic-substitution/the-benzyne-path/example
    title: One chloride, two amines
    q: "1-Chloro-4-ethylbenzene is treated with NaNH₂ in liquid ammonia. Which amines form?"
    steps:
    - do: 'There is no puller on the ring, and NH₂⁻ is a very strong base: benzyne.'
      because: An ethyl group gives electrons, so SNAr is out.
    - do: H⁺ leaves from carbon 3 or 5, next to Cl on carbon 4. The triple bond lies between that carbon and carbon 4.
      because: Here the ring is numbered from the ethyl group, on carbon 1. Carbons 3 and 5 are alike.
    - do: NH₂⁻ joins carbon 4 or carbon 3, and the other carbon takes H⁺ from ammonia.
      because: Either end of the triple bond can be attacked, and the ethyl group is too far off to matter much.
    a: A mixture of 4-ethylaniline and 3-ethylaniline
    check: 'Both are C₈H₁₁N: Cl has gone and NH₂ has come. The 3-isomer could not form by a plain swap at the carbon with Cl.'
```

## Common mistakes

```quarry-counter
- wrong: A NO₂ group anywhere on the ring makes SNAr possible.
  why: The − charge visits only the carbons ortho and para to the place of attack.
  right: The NO₂ must stand ortho or para to the halide. Two or three such groups speed the reaction up further.
- wrong: Bromobenzene and sodium methoxide give methoxybenzene by SN2, as 1-bromobutane gives an ether.
  why: The back of the C−Br bond lies inside the ring, where no nucleophile can come in.
  right: Without a puller and without a base as strong as NH₂⁻, bromobenzene stays as it is.
```

## Tips

- Two products with the nucleophile on neighboring carbons point to benzyne.
- Name the slow step first. It tells you what the ring, the base and the halide must be like.
- Sodium amide reacts violently with water, and liquid ammonia freezes skin and its vapor burns the lungs. Sodium methoxide burns skin and eyes and reacts with water. Diethylamine burns skin, and its vapor catches fire readily. Here all of them stay on paper.

## Reminders

```quarry-remind
- skill: Directing groups
  text: Ortho is next door, meta is two steps away, and para is straight across.
- skill: Strong bases
  text: The higher the pKa of the acid, the stronger its base. NH₃ has pKa 38, so NH₂⁻ is far stronger than CH₃O⁻, whose acid, methanol, has pKa about 16.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/aromatics-and-carbonyl-reactions/nucleophilic-aromatic-substitution/ladder/rung-1-place-the-puller
  title: 'Rung 1: place the puller'
  q: "1-Chloro-2-nitrobenzene and 1-chloro-3-nitrobenzene are warmed with sodium methoxide. Which one reacts well by SNAr?"
  steps:
  - do: 'In the first, NO₂ is next to the carbon with Cl: ortho. It can hold the charge.'
    because: Carbon 2 is one of the three carbons that share it.
  - do: In the second, NO₂ is meta. The charge never reaches its carbon.
    because: Attack on carbon 1 puts the charge on carbons 2, 4 and 6.
  a: "1-Chloro-2-nitrobenzene"
  check: Its product, 1-methoxy-2-nitrobenzene, has OCH₃ where Cl was.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/nucleophilic-aromatic-substitution/ladder/rung-2-rank-three-halides
  title: 'Rung 2: rank three halides'
  q: Three rings hold NO₂ on carbon 4 and I, F or Cl on carbon 1. Diethylamine replaces the halide, and its arrival is the slow step. Which ring reacts fastest?
  steps:
  - do: The amine has to join the carbon with the halide, and that carbon takes up a pair.
    because: It costs the ring its loop.
  - do: Fluorine draws the most electrons from that carbon, so the ring with F is attacked fastest.
    because: The poorer the carbon, the better it takes a pair.
  a: The ring with F
  check: NO₂ stands at the same place in all three rings, so only the halide makes the difference, and F draws electrons more than Cl or I. If the bond to the halide broke in the slow step, I would be first, as in SN2.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/nucleophilic-aromatic-substitution/ladder/rung-3-no-hydrogen-next-door
  title: 'Rung 3: no hydrogen next door'
  q: "2-Bromo-1,3-dimethylbenzene is treated with NaNH₂ in liquid ammonia. What happens to the bromine?"
  steps:
  - do: 'Look for a puller: there is none, only two CH₃ groups.'
    because: SNAr needs one.
  - do: 'Look for an H on a carbon next to Br: both neighbors hold a CH₃.'
    because: Benzyne forms by losing H⁺ and Br⁻ from neighboring carbons.
  a: Nothing. There is no puller for SNAr and no H next door for benzyne, so the bromine stays on.
  check: 'Look at the two carbons next to C−Br once more: one holds CH₃, and so does the other. Each has its four bonds without an H. And neither CH₃ is a puller.'
- id: organic-chemistry/aromatics-and-carbonyl-reactions/nucleophilic-aromatic-substitution/ladder/rung-4-a-labeled-carbon
  title: 'Rung 4: a labeled carbon'
  q: Chlorobenzene is made with a heavy form of carbon, ¹⁴C, at the carbon that holds Cl. With NH₂⁻ it gives aniline. Where is the label, if the path runs through benzyne?
  steps:
  - do: Losing HCl gives benzyne with the label on one end of the triple bond.
    because: The triple bond joins the labeled carbon and a neighbor.
  - do: NH₂⁻ joins the labeled carbon or its neighbor with equal chance.
    because: Apart from the label the two ends are alike, and the label hardly changes how a carbon reacts.
  a: In half of the aniline it is on the carbon with N, and in the other half on the carbon next to it
  check: A plain swap would leave all of the label on the carbon with N. The experiment was done in 1953, and it found the two halves. ¹⁴C is radioactive, so such work needs a licensed laboratory.
```

## Flash cards

```quarry-flash
- id: organic-chemistry/aromatics-and-carbonyl-reactions/nucleophilic-aromatic-substitution/flash/what-does-snar-need-on-the
  q: What does SNAr need on the ring besides a halide?
  a: As a rule a strong puller, such as NO₂, ortho or para to the halide.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/nucleophilic-aromatic-substitution/flash/why-is-fluoride-the-fastest-halide
  q: Why is fluoride the fastest halide in SNAr?
  a: As a rule the slow step is the arrival of the nucleophile, and fluorine drains the carbon it goes to.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/nucleophilic-aromatic-substitution/flash/why-does-the-benzyne-path-give
  q: Why can the benzyne path give a mixture?
  a: The nucleophile can join either carbon of the triple bond. Two products form if those two carbons are not alike.
```
