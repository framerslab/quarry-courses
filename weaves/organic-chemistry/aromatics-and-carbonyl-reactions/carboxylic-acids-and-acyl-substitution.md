---
id: "39ef1d1a-509a-5dfb-a02a-81215491d3fb"
slug: carboxylic-acids-and-acyl-substitution
title: 'Carboxylic acid derivatives: add, then leave'
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/aromatics-and-carbonyl-reactions/carboxylic-acids-and-acyl-substitution
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Carboxylic acid derivatives: add, then leave

## In plain words

An elevator has room for three people. A fourth squeezes in, and at the next floor the one who is readiest to go steps out. The C=O carbon of a **carboxylic acid derivative** works like that elevator. It holds three things: a carbon group, the oxygen of the C=O, and a third group that is able to leave, such as Cl, OR or NH₂. A nucleophile joins this carbon as it joins a ketone, and for a moment the carbon holds four groups. Then the third group steps out, and the C=O closes again. This two-step swap is called **nucleophilic acyl substitution**. How fast it goes depends most of all on the group that has to leave.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - R−CO−L
  - L⁻
  - pKa of HL
  rows:
  - - acid chloride
    - Cl⁻
    - −8
  - - anhydride
    - RCO₂⁻
    - "5"
  - - ester
    - RO⁻
    - "16"
  - - amide
    - H₂N⁻
    - "38"
  focus:
  - 1
caption: 'The ladder, fastest at the top. The pKa is that of the acid of L⁻: the lower it is, the weaker a base L⁻ is, and the more readily the group leaves. The N of an amide hardly ever leaves as H₂N⁻. It takes an H⁺ first.'
```

![Values compared in marked rows](./assets/diagrams/carboxylic-acids-and-acyl-substitution-picture-1.svg)

## Why it works

Two bases compete for the carbon: the one that came in and the one that was there. When the C=O closes, the weaker base is pushed out, because it is the more content with the pair of electrons. So the balance favors a swap when the newcomer is the stronger base of the two. That is why reactions run down the ladder and not up. Let H⁺ settle before you compare. An amine that has joined an ester gives up an H⁺, and after that its N is a far poorer leaving group than OR. The newcomer must also get to the carbon: with a carboxylic acid, an amine takes the H⁺ first. The swap takes two steps, because the π bond of the C=O can open and make room. An sp³ carbon has no such bond to open. In SN2, one group has to leave while the other comes.

## The rule

R−CO−L + Nu⁻ → R−CO−Nu + L⁻, in two steps: Nu⁻ adds to the C=O, then L⁻ leaves.
From fastest to slowest: acid chloride, anhydride, ester and carboxylic acid, amide, carboxylate ion (R−CO₂⁻).
As a rule a compound can be turned into one lower on the list, the slow ones with heat or a catalyst. A carboxylic acid with an amine is the exception: they give a salt. One sure way up is to make the carboxylic acid and turn it into the acid chloride with SOCl₂.

## How to do it

1. Find the C=O and the group L on its carbon: Cl, O−CO−R, OR or N. Name the family and its place on the ladder.
2. Find the place of the product. If it is lower, go directly, except from a carboxylic acid to an amide. If it is higher, or if it is that amide, go by way of the acid and SOCl₂.
3. Join the nucleophile to the C=O carbon, and write O⁻ for the old =O.
4. If the nucleophile was neutral, such as water, an alcohol or an amine, it has an H⁺ too many. With an acid chloride Cl⁻ is so ready to go that it may leave before that H⁺ does. With an ester or an amide, take the H⁺ off first.
5. Compare the two groups that could leave now. The one whose acid has the lower pKa goes. Close the C=O.
6. With an amine and an acid chloride, count two amines: one joins, and the other takes up the HCl. Another base can do the second job.

## Table

```quarry-table
head:
- Nucleophile
- With R−CO−Cl or an anhydride
- With an ester
rows:
- - H₂O
  - carboxylic acid, quickly
  - with acid the carboxylic acid, with HO⁻ its ion, both slowly
- - R″−OH
  - ester
  - another ester, with acid or R″O⁻, at equilibrium
- - R″−NH₂
  - amide, with two amines for each amide, or one and another base
  - amide, slowly, with heat. One amine is enough
- - R″−CO₂⁻
  - anhydride, from the chloride
  - nothing
- - Cl⁻
  - nothing new
  - nothing
```

## Worked example

```quarry-example
id: organic-chemistry/aromatics-and-carbonyl-reactions/carboxylic-acids-and-acyl-substitution/example
title: One joins, one mops up
q: "3-Methylbutanoyl chloride, (CH₃)₂CHCH₂−CO−Cl, is treated with two equivalents of ethylamine, CH₃CH₂−NH₂. Follow the two steps, and say what the second equivalent is for."
steps:
- do: 'Add: the N joins the C=O carbon. That carbon now holds O⁻, Cl, the N group and the carbon chain.'
  because: The lone pair on N is the nucleophile, and the π pair moves to O.
- do: 'Leave: the C=O closes and Cl⁻ goes.'
  because: 'Cl⁻ is by far the weakest base here: its acid HCl has pKa about −8. Even with its + charge the N would be the poorer group to go, since CH₃CH₂−NH₃⁺ has about 10.7.'
- do: The N has a + charge and one H too many. A second ethylamine takes that H⁺.
  because: An amine is a base. Without a second one, half of the first would be tied up as CH₃CH₂−NH₃⁺, which has no lone pair.
a: N-Ethyl-3-methylbutanamide, (CH₃)₂CHCH₂−CO−NH−CH₂CH₃, and the salt CH₃CH₂−NH₃⁺ Cl⁻
check: C₅H₉ClO + 2 C₂H₇N = C₇H₁₅NO + C₂H₈NCl. Each side has 9 C, 23 H, 2 N, one O and one Cl.
visual:
  kind: smiles
  params:
    smiles: CC(C)CC(=O)Cl.CC(C)CC(=O)NCC
    name: Acid chloride, then amide
  caption: The C=O is there before and after. Only the group beside it has changed.
```

## The trap

Stopping after the addition. With a ketone the O⁻ waits for H⁺ and becomes OH. Here one of the four groups can leave, so close the C=O again before you draw the product.

## Other ways to see it

```quarry-ways
- label: As steps down and a way up
  text: 'Begin at the top, with benzoyl chloride, C₆H₅−CO−Cl. One move each leads down from it: to the anhydride with C₆H₅−CO₂⁻, to the methyl ester with methanol, to the amide with ammonia. From the methyl ester, ammonia leads on to the amide. The swaps of this lesson do not lead from the amide to the chloride in one move. Water with acid and heat takes the amide to benzoic acid, and SOCl₂ takes that to the chloride.'
- label: By the lone pair next door
  text: The group L has a lone pair beside the C=O and can share it, which steadies the compound and makes its carbon less poor. Nitrogen shares its pair most, oxygen less, chlorine hardly at all. The shared pair makes the C−N bond of an amide partly double. That is why an amide is flat around its N, and why it is the slowest of the four to react.
  visual:
    kind: smiles
    params:
      smiles: CC(=O)N.CC([O-])=[NH2+]
      name: An amide, drawn in two ways
    caption: The pair on N moves in to make C=N, and the C=O pair moves out to O. The real molecule lies between the two drawings.
- label: By how long they last in water
  text: 'Ethanoyl chloride, CH₃−CO−Cl, reacts with water within moments, and with some violence. The amide bonds that link the parts of a protein are at the other end of the scale: in plain water at 25 °C, it takes hundreds of years for half of them to break. So a protein such as collagen, whose fibers make up the frame of living bone, is not taken apart by the water around it. When the body does break proteins down, it uses enzymes.'
```

## Going further

```quarry-parts
- title: Up the ladder with SOCl₂
  plain: A carboxylic acid has a poor leaving group, OH, and a base takes its H⁺ before it can do anything else. Thionyl chloride, SOCl₂, solves both problems. It turns the OH into O−SO−Cl, a group that leaves well. Chloride joins the C=O carbon, and the O−SO−Cl leaves and falls apart into SO₂ and Cl⁻. The products beside the acid chloride are SO₂ and HCl. Both are gases and escape, so the reaction cannot run back. Both are also poisonous, and SOCl₂ reacts violently with water, so this is for paper only.
  facts:
  - R−CO₂H + SOCl₂ → R−CO−Cl + SO₂ + HCl.
  - To make an amide from an acid without a chloride, chemists use a coupling reagent such as DCC. It too turns the OH into a group that leaves well.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - R−CO₂H
        - OH stays on
      - - add SOCl₂
        - O−SO−Cl on C=O
      - - Cl⁻ joins
        - R−CO−Cl
    caption: OH leaves badly, O−SO−Cl leaves well, as SO₂ and Cl⁻. From the acid chloride every other family can be reached in one more step.
```

## Common mistakes

```quarry-counter
- wrong: A carboxylic acid and an amine, stirred together at room temperature, give an amide.
  why: Moving an H⁺ is much faster than joining a carbon. The acid becomes R−CO₂⁻ and the amine R−NH₃⁺, and neither can react with the other.
  right: They give a salt. Make the acid chloride first, or use a coupling reagent.
- wrong: Chlorine has three lone pairs and nitrogen one, so chlorine must feed the C=O more.
  why: The pair has to overlap with the p orbital of carbon. The orbitals of chlorine belong to the next shell and are larger, so they fit it badly. Chlorine also holds its electrons more tightly than nitrogen does.
  right: Chlorine pulls far more than it gives, and acid chlorides are the most reactive of the family.
```

## Tips

- To see which of two groups leaves, put H⁺ on each and compare the pKa values. The lower one goes.
- A thioester, R−CO−SR, stands between the anhydride and the ester. Cells use it where a chemist would use an acid chloride.
- Ethylamine, methylamine and dimethylamine catch fire readily and burn skin and eyes. Methanol burns and can blind or kill. DCC can cause a lasting allergy, and acid chlorides burn skin and lungs. Here all of them stay on paper.

## Reminders

```quarry-remind
- skill: Adding to a C=O
  text: 'Acyl substitution begins exactly as the addition to a ketone does: the nucleophile joins the carbon, and the π pair goes to the oxygen. It goes on, because this carbon holds a group that can leave.'
- skill: Leaving groups
  text: A good leaving group is a weak base, and a weak base is the partner of a strong acid, one with a low pKa.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/aromatics-and-carbonyl-reactions/carboxylic-acids-and-acyl-substitution/ladder/rung-1-put-four-in-order
  title: 'Rung 1: put four in order'
  q: 'Order these by how fast they react with water, fastest first: C₆H₅−CO−NH₂, C₆H₅−CO−Cl, C₆H₅−CO−OCH₃, C₆H₅−CO−O−CO−C₆H₅.'
  steps:
  - do: 'Name them: amide, acid chloride, ester, anhydride.'
    because: The group on the C=O carbon names the family.
  - do: 'Write the group L as an ion, and the pKa of its acid: NH₂⁻ 38, Cl⁻ −8, CH₃O⁻ about 16, C₆H₅−CO₂⁻ about 4.'
    because: 'The lower the pKa, the better the group leaves. For the amide this is only a comparison: its N takes an H⁺ before it goes.'
  a: C₆H₅−CO−Cl, then C₆H₅−CO−O−CO−C₆H₅, then C₆H₅−CO−OCH₃, then C₆H₅−CO−NH₂
  check: 'Compare neighbors in the list: −8 is below 4, 4 is below 16, and 16 is below 38. The lone pairs tell the same story: Cl shares its pair least with the C=O, and N shares it most.'
- id: organic-chemistry/aromatics-and-carbonyl-reactions/carboxylic-acids-and-acyl-substitution/ladder/rung-2-will-it-go
  title: 'Rung 2: will it go?'
  q: 'Two proposals: (a) NaCl turns methyl benzoate into benzoyl chloride. (b) Methylamine turns benzoic anhydride into an amide. Which one works?'
  steps:
  - do: (a) An ester to an acid chloride is a step up. After Cl⁻ has joined, either Cl⁻ or CH₃O⁻ must leave.
    because: Cl⁻ is the weaker base, so it is Cl⁻ that leaves again.
  - do: (b) An anhydride to an amide is a step down. After the amine has joined, C₆H₅−CO₂⁻ leaves.
    because: Its acid has pKa about 4, far below that of an amine.
  a: Only (b). It gives N-methylbenzamide, C₆H₅−CO−NH−CH₃.
  check: 'Half of the anhydride ends as C₆H₅−CO₂⁻. With two methylamines: C₁₄H₁₀O₃ + 2 CH₅N = C₈H₉NO + C₈H₁₁NO₂, the amide and the salt CH₃−NH₃⁺ C₆H₅−CO₂⁻.'
- id: organic-chemistry/aromatics-and-carbonyl-reactions/carboxylic-acids-and-acyl-substitution/ladder/rung-3-climb-first
  title: 'Rung 3: climb first'
  q: Plan two steps from cyclopentanecarboxylic acid, C₅H₉−CO₂H, to its amide with dimethylamine, C₅H₉−CO−N(CH₃)₂.
  steps:
  - do: 'Ask what happens if the two are mixed: H⁺ moves from the acid to the amine, and a salt forms.'
    because: The acid has pKa about 5 and (CH₃)₂NH₂⁺ about 11. A carboxylate ion is at the very bottom of the ladder.
  - do: 'So climb first: SOCl₂ gives C₅H₉−CO−Cl.'
    because: It turns OH into a good leaving group.
  - do: Then add two equivalents of (CH₃)₂NH.
    because: One joins the carbon, and the other takes up the HCl.
  a: "1. SOCl₂\n2. (CH₃)₂NH, two equivalents"
  check: The acid is C₆H₁₀O₂. C₆H₁₀O₂ + C₂H₇N − H₂O = C₈H₁₅NO, the formula of the amide. The route has taken out one H₂O by a detour.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/carboxylic-acids-and-acyl-substitution/ladder/rung-4-a-ring-that-opens
  title: 'Rung 4: a ring that opens'
  q: The cyclic anhydride drawn here is warmed with one equivalent of methanol. What forms, and why does it hold one ester group and not two?
  visual:
    kind: smiles
    params:
      smiles: O=C1CCC(=O)O1
      formula: C4H4O3
      name: Butanedioic anhydride
    caption: Two C=O groups share one oxygen in a ring of five.
    given: true
  steps:
  - do: Methanol joins one C=O carbon, and the oxygen of the ring leaves it.
    because: That oxygen leaves as a carboxylate, the good leaving group of an anhydride.
  - do: The group that left is tied to the other end of the chain, so nothing floats away. With H⁺ it is a CO₂H group.
    because: Both ends of the anhydride belong to one ring.
  - do: The CO₂H does not go on to an ester under these conditions.
    because: A carboxylic acid is lower on the ladder than an anhydride, and no strong acid is there to help.
  a: CH₃O−CO−CH₂CH₂−CO₂H, an ester at one end and an acid at the other
  check: C₄H₄O₃ + CH₄O = C₅H₈O₄, with nothing lost. That fits a ring that opens.
  visuals:
  - kind: smiles
    params:
      smiles: COC(=O)CCC(=O)O
      formula: C5H8O4
      name: The product
    caption: The ring has opened into a chain with two different ends.
```

## Flash cards

```quarry-flash
- id: organic-chemistry/aromatics-and-carbonyl-reactions/carboxylic-acids-and-acyl-substitution/flash/what-are-the-two-steps-of
  q: What are the two steps of a nucleophilic acyl substitution?
  a: The nucleophile adds to the C=O carbon, and then the leaving group goes and the C=O closes.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/carboxylic-acids-and-acyl-substitution/flash/rank-ester-acid-chloride-amide-and
  q: Rank ester, acid chloride, amide and anhydride, fastest first.
  a: Acid chloride, anhydride, ester, amide.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/carboxylic-acids-and-acyl-substitution/flash/how-do-you-turn-a-carboxylic
  q: How do you turn a carboxylic acid into an acid chloride?
  a: With SOCl₂. SO₂ and HCl escape as gases.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/carboxylic-acids-and-acyl-substitution/flash/why-does-an-acid-chloride-need
  q: Why is an acid chloride given two equivalents of an amine?
  a: One joins the carbon, and the other takes up the HCl. Another base can do the second job.
```
