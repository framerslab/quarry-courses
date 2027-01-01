---
id: "6e097452-f481-56ad-a722-8102ae5a3e01"
slug: acetals-imines-and-enamines
title: 'Acetals, imines and enamines: water leaves'
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/aromatics-and-carbonyl-reactions/acetals-imines-and-enamines
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Acetals, imines and enamines: water leaves

## In plain words

A library desk keeps your card while you have a book. Bring the book back, and you get the card again. A C=O can make a trade of that kind. It gives up its oxygen, which goes off as water, and holds something else in its place. With an alcohol, R−OH, it ends up with two OR groups on its carbon, and that is an **acetal**. With an amine that has two hydrogens on N, R−NH₂, it ends up as a C=N, an **imine**. With an amine that has one, R₂NH, it ends up as a C=C with the nitrogen on it, an **enamine**, if the next carbon has an H to give. A little acid helps each trade. Plenty of water and acid turn it around, and the C=O is back.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      A[C=O, acid] -->|2 R−OH| B[acetal]
      A -->|R−NH₂| C[imine]
      A -->|R₂NH| D[enamine]
  title: Three trades for one oxygen
caption: 'In each trade the oxygen of the C=O leaves as water. Count the hydrogens on the N of the amine you start with: two give an imine, one an enamine. An enamine also needs an H on the carbon next to the C=O.'
```

![Three trades for one oxygen. C=O, acid leads to acetal (2 R−OH), imine (R−NH₂) and enamine (R₂NH).](./assets/diagrams/acetals-imines-and-enamines-picture-1.svg)

## Why it works

Every step can run both ways, so the amounts decide. Take the water out as it forms, and the mixture moves toward the acetal, the imine or the enamine. Add a large amount of water, and it moves back. Acid is needed because OH leaves only as water. That is also why an acetal is safe from bases. Without H⁺ its OR groups would have to leave as RO⁻, a strong base and a poor leaving group. For amines the mixture should be only a little acidic, often about pH 5. If it is much more acidic, nearly every amine has taken an H⁺, and then its N has no lone pair to attack with.

## The rule

C=O + 2 R−OH ⇌ acetal + H₂O, with a little strong acid. Halfway there is a **hemiacetal**, with one OH and one OR on the same carbon.
C=O + R−NH₂ ⇌ imine + H₂O, in a mixture that is a little acidic.
C=O + R₂NH ⇌ enamine + H₂O, in such a mixture, if a carbon next to the C=O has an H.
Water and acid turn each of them back into the C=O. Bases, hydride and Grignard reagents leave an acetal alone.

## How to do it

1. Look at the reagent. An alcohol leads to an acetal, R−NH₂ to an imine, R₂NH to an enamine. An amine with no H on N leads to none of them.
2. Acetal: rub out =O and put two OR groups on that carbon. One molecule of a diol, such as HO−CH₂CH₂−OH, supplies both and closes a ring.
3. Imine: write =N−R in the place of =O.
4. Enamine: put NR₂ on the C=O carbon with a single bond, and draw a C=C from there to a neighbor that has an H.
5. Check with a sum: the C=O compound plus the reagent, less one H₂O. An acetal takes two R−OH or one diol.
6. To go back, find the carbon that holds two single-bonded O, or the carbon on N at the double bond, and write C=O there.

## Table

```quarry-table
head:
- Reagent
- Halfway
- Product
- What settles the + charge
rows:
- - "2 R−OH"
  - OH and OR on one carbon
  - acetal, C(OR)₂
  - a second R−OH joins and then loses H⁺
- - R−NH₂
  - OH and NHR on one carbon
  - imine, C=N−R
  - H⁺ leaves the nitrogen
- - R₂NH
  - OH and NR₂ on one carbon
  - enamine, C=C−NR₂, if the next carbon has an H
  - H⁺ leaves the next carbon
```

## Worked example

```quarry-example
id: organic-chemistry/aromatics-and-carbonyl-reactions/acetals-imines-and-enamines/example
title: One ketone, two amines
q: Pentan-3-one, CH₃CH₂−CO−CH₂CH₃, is mixed, in a slightly acidic solution, (a) with propan-1-amine, CH₃CH₂CH₂−NH₂, and (b) with pyrrolidine, a ring of four CH₂ groups and one NH. Water is taken away. What forms in each?
steps:
- do: '(a) Two H on N: an imine. Write =N−CH₂CH₂CH₃ in the place of =O.'
  because: One H leaves with the water, and the other leaves as the last H⁺.
- do: '(b) One H on N: an enamine. Put the N on the middle carbon with a single bond.'
  because: Its one H leaves with the water. The N then has no H to give, so H⁺ must come from carbon.
- do: 'Draw the C=C from the middle carbon to one neighbor: CH₃−CH=C(N)−CH₂CH₃.'
  because: Each neighbor is a CH₂ and has an H to lose. The ketone reads the same from both ends, so either neighbor gives the same bonds.
a: |-
  (a) The imine (CH₃CH₂)₂C=N−CH₂CH₂CH₃
  (b) The enamine CH₃−CH=C(CH₂CH₃)−N(CH₂)₄, with N in the ring of pyrrolidine
check: '(a) C₅H₁₀O + C₃H₉N − H₂O = C₈H₁₇N. (b) C₅H₁₀O + C₄H₉N − H₂O = C₉H₁₇N. By their bonds: the N of (a) has a double bond to C, and the N of (b) has three single bonds and sits on a C=C.'
visual:
  kind: smiles
  params:
    smiles: CCCN=C(CC)CC.CC=C(CC)N1CCCC1
    name: The imine and the enamine
  caption: Left, the double bond goes to nitrogen. Right, it goes to the next carbon.
```

## The trap

Drawing C=N with a neutral nitrogen from an amine such as (CH₃)₂NH. That nitrogen would hold four bonds and a + charge, with no H⁺ to lose. Take the H from the next carbon and draw the enamine.

## Other ways to see it

```quarry-ways
- label: By the last step
  text: All three trades share a path. The newcomer joins the carbon, the old oxygen becomes OH, and acid turns that OH into water, which leaves. A lone pair on the new O or N pushes it out, and a + charge is left on that O or N. How does the charge settle? At the oxygen ion a second alcohol molecule joins the carbon and then loses H⁺. The nitrogen ion of R−NH₂ gives up the H⁺ it has left. The nitrogen ion of R₂NH has none, so the H⁺ comes from the carbon next door, if that carbon has an H.
- label: On one ketone
  text: Cyclohexanone shows all three. Methanol puts two OCH₃ groups on the carbon that held the oxygen. Methylamine, CH₃−NH₂, puts N there with a double bond. Dimethylamine, (CH₃)₂NH, puts N there with a single bond, and the double bond moves into the ring.
  visual:
    kind: smiles
    params:
      smiles: COC1(OC)CCCCC1.CN=C1CCCCC1.CN(C)C1=CCCCC1
      name: Acetal, imine, enamine
    caption: All three come from cyclohexanone. In each, the carbon that lost its oxygen holds the new O or N.
```

## Going further

```quarry-parts
- title: An acetal as a cap
  plain: Put the cap on a pen, and you can carry it in a pocket without a stain. An acetal caps a C=O in the same way. Suppose a molecule holds an aldehyde and another group, and you want to change the other group with a reagent that would also attack the aldehyde. Turn the aldehyde into an acetal first. Do the work. Then take the cap off with water and acid. A group used like this is called a **protecting group**. Ethane-1,2-diol, HO−CH₂CH₂−OH, is the usual choice, because one molecule brings both oxygens and closes a ring of five.
  facts:
  - The cap holds against bases, hydride and Grignard reagents, and comes off in water and acid.
  - Esters do not form acetals this way, so an ester and a ketone in one molecule can be told apart.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Cap on
        - C=O → acetal
      - - Do the work
        - acetal stays
      - - Cap off
        - acetal → C=O
    caption: The C=O goes into hiding with a diol and H⁺, waits through the work with a base or R−MgBr, and comes back with water and H⁺.
  example:
    id: organic-chemistry/aromatics-and-carbonyl-reactions/acetals-imines-and-enamines/an-acetal-as-a-cap/example
    title: A Grignard reagent with an aldehyde aboard
    q: Plan a route from 3-bromobenzaldehyde, Br−C₆H₄−CHO, to 3-(1-hydroxyethyl)benzaldehyde, in which CH₃−CH(OH)− stands where Br was.
    steps:
    - do: The new piece is ethanal, CH₃−CHO, joined to a ring carbon. So the ring carbon with Br has to become a Grignard reagent.
      because: A Grignard reagent and an aldehyde other than methanal make a secondary alcohol.
    - do: Cap the CHO first with HO−CH₂CH₂−OH and acid, taking the water away.
      because: Without the cap, each molecule of the Grignard reagent would attack the CHO of another.
    - do: Separate the acetal from the acid and dry it. Then magnesium in dry ether turns C−Br into C−MgBr, and ethanal is added.
      because: Water or acid would use up the Grignard reagent, and the acetal is not touched by it.
    - do: Water and acid put the H on the O⁻ and take the cap off.
      because: Both ask for H₃O⁺, so one step does the two jobs.
    a: "1. HO−CH₂CH₂−OH, H⁺, water taken out\n2. Mg, dry ether\n3. CH₃−CHO\n4. H₃O⁺"
    check: 'Br leaves and C₂H₅O comes: C₇H₅BrO becomes C₉H₁₀O₂. The CHO is there at the start and at the end.'
    visual:
      kind: smiles
      params:
        smiles: O=Cc1cccc(Br)c1.O=Cc1cccc(C(C)O)c1
        name: At the start, and at the end
      caption: Left, 3-bromobenzaldehyde. Right, CH₃−CH(OH)− stands where Br was. The CHO is there in both, and in between it waits under its cap.
```

## Common mistakes

```quarry-counter
- wrong: Warm NaOH in water takes an acetal apart.
  why: HO⁻ would have to push out RO⁻, and neither OR group can leave that way.
  right: Acid and water take it apart. In base an acetal lasts.
- wrong: An acetal is two ethers, so it needs hot HI, as an ether does.
  why: When one OR leaves the acetal as R−OH, the other oxygen shares a lone pair with the carbon and steadies the ion. An ordinary ether has no second oxygen there.
  right: Dilute acid in water opens an acetal and leaves an ordinary ether whole.
```

## Tips

- A carbon with two single-bonded oxygens hides a C=O, provided that neither oxygen belongs to a C=O group next to it.
- The word tells you the bond. An enamine is an alkene and an amine in one: N sits on a C=C.
- Ether catches fire very readily, and a Grignard reagent reacts violently with water and acid. Methanol burns and can blind or kill. Ethane-1,2-diol is a poison when it is swallowed. Ethanal and small amines catch fire readily, and the amines burn skin and eyes. Here all of them stay on paper.

## Reminders

```quarry-remind
- skill: OH as a leaving group
  text: HO⁻ is too strong a base to leave. After H⁺ joins the oxygen, what leaves is H₂O.
- skill: Shifting an equilibrium
  text: When a product is taken away, more of it forms. When it is added, the reaction runs back.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/aromatics-and-carbonyl-reactions/acetals-imines-and-enamines/ladder/rung-1-two-methanols
  title: 'Rung 1: two methanols'
  q: Propanal, CH₃CH₂−CHO, stands in an excess of methanol with a trace of strong acid. What is the acetal, and what is halfway to it?
  steps:
  - do: 'One CH₃OH joins the C=O carbon: CH₃CH₂−CH(OH)(OCH₃).'
    because: That is the hemiacetal, with OH and OCH₃ on one carbon.
  - do: The OH leaves as water, and a second CH₃OH takes its place and loses H⁺.
    because: The oxygen of the OCH₃ group steadies the ion in between.
  a: The acetal is 1,1-dimethoxypropane, CH₃CH₂−CH(OCH₃)₂. The hemiacetal is 1-methoxypropan-1-ol.
  check: C₃H₆O + 2 CH₄O − H₂O = C₅H₁₂O₂. The acetal has 3 + 2 carbons and two O.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/acetals-imines-and-enamines/ladder/rung-2-read-an-acetal-backward
  title: 'Rung 2: read an acetal backward'
  q: Which C=O compound and which alcohol does this acetal give with water and acid?
  visual:
    kind: smiles
    params:
      smiles: CCC1(C)OCCCO1
      formula: C7H14O2
    caption: A ring of six with two oxygens. One ring carbon stands between them.
    given: true
  steps:
  - do: 'Find the carbon that holds both O: it also holds a methyl and an ethyl group.'
    because: That is the carbon that had the C=O.
  - do: 'Cut its two C−O bonds and write C=O there: butan-2-one.'
    because: Water supplies the oxygen for the new C=O.
  - do: 'The rest is O−CH₂CH₂CH₂−O with an H on each O: propane-1,3-diol.'
    because: The two alcohol groups are the ends of one chain.
  a: Butan-2-one and propane-1,3-diol
  check: C₄H₈O + C₃H₈O₂ − H₂O = C₇H₁₄O₂.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/acetals-imines-and-enamines/ladder/rung-3-count-the-hydrogens-on-nitrogen
  title: 'Rung 3: count the hydrogens on nitrogen'
  q: 'Cyclopentanone meets three amines in a slightly acidic solution: CH₃CH₂−NH₂, (CH₃CH₂)₂NH and (CH₃CH₂)₃N. Which gives what?'
  steps:
  - do: 'CH₃CH₂−NH₂ has two H on N: the imine, with C=N−CH₂CH₃.'
    because: Both are lost, one with the water and one at the end.
  - do: '(CH₃CH₂)₂NH has one: the enamine, with N(CH₂CH₃)₂ on a C=C of the ring.'
    because: The last H⁺ comes from the CH₂ beside the old C=O.
  - do: '(CH₃CH₂)₃N has none: no product.'
    because: It could join the carbon, but its N would keep a + charge with no H⁺ to lose, so it falls off again.
  a: An imine, an enamine, and nothing
  check: C₅H₈O + C₂H₇N − H₂O = C₇H₁₃N, and C₅H₈O + C₄H₁₁N − H₂O = C₉H₁₇N. The third amine has no H to make water with.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/acetals-imines-and-enamines/ladder/rung-4-a-chain-that-closes-on-itself
  title: 'Rung 4: a chain that closes on itself'
  q: "5-Hydroxypentanal, HO−CH₂CH₂CH₂CH₂−CHO, sits mostly in the form of a ring with the same formula. What is that ring, and what does it become with methanol and acid?"
  steps:
  - do: The OH at one end joins the C=O carbon at the other. The ring holds five carbons and one oxygen.
    because: The alcohol and the C=O are in one molecule, and a ring of six closes without strain.
  - do: 'The old C=O carbon now holds an OH and the O of the ring: a hemiacetal.'
    because: No water has left, so the formula is unchanged.
  - do: 'With methanol and acid, that OH leaves as water and OCH₃ comes in: an acetal.'
    because: Only the OH on the carbon with two oxygens trades places. The ion left there is steadied by the ring oxygen.
  a: The ring is a hemiacetal, C₅H₁₀O₂. With methanol and acid it becomes the acetal with OCH₃ in the place of OH, C₆H₁₂O₂.
  check: C₅H₁₀O₂ + CH₄O − H₂O = C₆H₁₂O₂. Glucose closes into a ring of six in this way, and links between sugar units are mostly acetals.
  visual:
    kind: smiles
    params:
      smiles: OC1CCCCO1.COC1CCCCO1
      name: Hemiacetal, then acetal
    caption: Left, OH beside the ring oxygen. Right, OCH₃ in its place.
```

## Flash cards

```quarry-flash
- id: organic-chemistry/aromatics-and-carbonyl-reactions/acetals-imines-and-enamines/flash/which-amine-gives-an-imine-and
  q: Which amine gives an imine, and which an enamine?
  a: R−NH₂, with two H on N, gives an imine. R₂NH, with one, gives an enamine, if a carbon next to the C=O has an H.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/acetals-imines-and-enamines/flash/what-takes-an-acetal-apart-and
  q: What takes an acetal apart, and what leaves it alone?
  a: Water with acid takes it apart. Bases, hydride and Grignard reagents leave it alone.
- id: organic-chemistry/aromatics-and-carbonyl-reactions/acetals-imines-and-enamines/flash/why-is-strong-acid-bad-for
  q: Why is too much acid bad for making an imine?
  a: Nearly all of the amine takes an H⁺, and then its N has no lone pair to attack with.
```
