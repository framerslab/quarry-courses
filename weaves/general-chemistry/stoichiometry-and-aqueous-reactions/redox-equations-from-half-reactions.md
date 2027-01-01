---
id: "27a77f1d-5c78-575d-b244-cbadb6cbaf4a"
slug: redox-equations-from-half-reactions
title: Redox equations from half-reactions
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/stoichiometry-and-aqueous-reactions/redox-equations-from-half-reactions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Redox equations from half-reactions

## In plain words

Buns come in packs of 3 and sausages in packs of 2. To have none left over, buy 2 packs of buns and 3 packs of sausages: 6 and 6. Redox equations come out even in the same way, with electrons lost and gained in place of buns and sausages. Split the reaction in two. One **half-reaction** shows the electrons lost and the other shows the electrons gained. For aluminum in a nickel(II) solution they are Al → Al³⁺ + 3 e⁻ and Ni²⁺ + 2 e⁻ → Ni, where e⁻ is an electron. Take the first twice and the second three times, and 6 electrons leave and 6 arrive: 2 Al + 3 Ni²⁺ → 2 Al³⁺ + 3 Ni.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Half
  - e⁻ count
  - Total e⁻
  rows:
  - - Al
    - "3 × 2"
    - "6 lost"
  - - Ni²⁺
    - "2 × 3"
    - "6 gained"
  focus: []
caption: 'Each Al loses 3 electrons and each Ni²⁺ gains 2. Two Al and three Ni²⁺ make the totals equal: 6 lost and 6 gained.'
```

![Values compared in marked rows](./assets/diagrams/redox-equations-from-half-reactions-picture-1.svg)

## Why it works

Atoms alone do not settle a redox equation. Al + Ni²⁺ → Al³⁺ + Ni has matching atoms and is wrong: the charge is +2 on the left and +3 on the right. What it leaves out is the electrons. Written into each half they make its charge balance, and once both halves hold the same number they cancel, so none is left over. H₂O, H⁺ and OH⁻ may be added because the solution is full of water, and an acidic one has plenty of H⁺ and a basic one plenty of OH⁻.

## The rule

In acidic solution, balance each half-reaction in this order: the atoms other than O and H, then O with H₂O, then H with H⁺, then the charge with e⁻. Multiply the halves so that both have the same number of electrons, add them, and cancel what stands on both sides. For a basic solution, then add one OH⁻ to each side for every H⁺ in the equation, and join each H⁺ and OH⁻ on the same side into H₂O.

## How to do it

1. Find the elements whose oxidation numbers change. Write one half for the rise and one for the fall, each with its before and after. One element may stand in both.
2. Balance the atoms that are not O or H.
3. Add one H₂O for each O that a side is short of. Then add one H⁺ for each H that a side is short of.
4. Find the charge of each side. Add e⁻ to the side with the higher charge until the two are equal.
5. Multiply each half by a whole number so that the electrons match. Add the halves and cancel.
6. For a basic solution, add OH⁻ to both sides until every H⁺ has become H₂O, and cancel water again.
7. Check the atoms and the charge of the finished equation.

## Worked example

```quarry-example
id: general-chemistry/stoichiometry-and-aqueous-reactions/redox-equations-from-half-reactions/example
title: Permanganate and peroxide
q: In an acidic solution, purple permanganate ions, MnO₄⁻, react with hydrogen peroxide, H₂O₂, and give Mn²⁺ and oxygen gas. Write the balanced net ionic equation.
steps:
- do: 'First half, atoms: MnO₄⁻ + 8 H⁺ → Mn²⁺ + 4 H₂O.'
  because: The right side is short of 4 O, so it gets 4 H₂O. Those bring 8 H, so the left side gets 8 H⁺.
- do: 'First half, charge: −1 + 8 = +7 on the left and +2 on the right. MnO₄⁻ + 8 H⁺ + 5 e⁻ → Mn²⁺ + 4 H₂O.'
  because: 'Five electrons bring the left side down from +7 to +2. This half gains electrons: it is the reduction.'
- do: 'Second half: H₂O₂ → O₂ + 2 H⁺ + 2 e⁻.'
  because: The O atoms match already. The right side needs 2 H⁺, and then 2 e⁻ to bring its charge back to 0. This is the oxidation.
- do: 'Take the first half 2 times and the second 5 times, and add: 2 MnO₄⁻ + 16 H⁺ + 5 H₂O₂ → 2 Mn²⁺ + 8 H₂O + 5 O₂ + 10 H⁺.'
  because: Both halves now have 10 electrons, and those cancel.
- do: 'Cancel 10 H⁺: 2 MnO₄⁻(aq) + 5 H₂O₂(aq) + 6 H⁺(aq) → 2 Mn²⁺(aq) + 5 O₂(g) + 8 H₂O(l).'
  because: "16 H⁺ on the left and 10 on the right leave 6 on the left."
a: "2 MnO₄⁻(aq) + 5 H₂O₂(aq) + 6 H⁺(aq) → 2 Mn²⁺(aq) + 5 O₂(g) + 8 H₂O(l)"
check: 'Charge: −2 + 6 = +4 on the left and 2 × 2 = +4 on the right. Oxygen: 8 + 10 = 18 and 10 + 8 = 18. Hydrogen: 10 + 6 = 16 and 16. Manganese: 2 and 2.'
```

## The trap

Adding the two halves before their electrons match. If e⁻ is left in the final equation, go back and multiply. A finished equation has no free electrons in it.

## Other ways to see it

```quarry-ways
- label: As a shared number
  text: 'The shared number is the smallest that both can reach, and it is often less than the product. With 4 electrons in one half and 2 in the other it is 4: take the first half once and the second twice. With 3 and 1 it is 3. With 5 and 3 no number above 1 divides both, so it is 15.'
- label: From oxidation numbers
  text: In the worked example, manganese falls from +7 to +2, a fall of 5. Each oxygen in H₂O₂ rises from −1 to 0, and a molecule has two of them, a rise of 2. Falls and rises match when 2 MnO₄⁻ meet 5 H₂O₂. That gives the two main coefficients without any half-reactions, and the water and H⁺ follow from the count of atoms.
```

## Common mistakes

```quarry-counter
- wrong: Al + Ag⁺ → Al³⁺ + Ag is balanced, because each side has one Al and one Ag.
  why: The charge is +1 on the left and +3 on the right.
  right: Al + 3 Ag⁺ → Al³⁺ + 3 Ag.
- wrong: A half that is short of oxygen gets O₂.
  why: O₂ is a substance of its own with its own oxidation number, so adding it changes the reaction.
  right: Add H₂O for the oxygen, then H⁺ for the hydrogen.
```

## Tips

- Check the number of electrons with oxidation numbers: Mn falls from +7 in MnO₄⁻ to +2, a fall of 5, so its half has 5 e⁻.
- The electrons stand on the left in one half and on the right in the other. If both are on the left, one half is written backward.

## Reminders

```quarry-remind
- skill: Oxidation numbers and redox reactions
  text: The numbers in a formula add up to its charge. In MnO₄⁻, Mn + 4 × (−2) = −1, so Mn is +7.
- skill: Adding equations
  text: Add left sides together and right sides together, then take away what is on both. 16 H⁺ on the left and 10 H⁺ on the right leave 6 H⁺ on the left.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/stoichiometry-and-aqueous-reactions/redox-equations-from-half-reactions/ladder/rung-1-a-metal-and-an-ion
  title: 'Rung 1: a metal and an ion'
  q: Balance Al(s) + Ag⁺(aq) → Al³⁺(aq) + Ag(s).
  steps:
  - do: The halves are Al → Al³⁺ + 3 e⁻ and Ag⁺ + e⁻ → Ag.
    because: Aluminum loses three electrons, and each silver ion gains one.
  - do: 'Take the second half 3 times and add: Al + 3 Ag⁺ → Al³⁺ + 3 Ag.'
    because: Then 3 electrons are lost and 3 are gained.
  a: Al(s) + 3 Ag⁺(aq) → Al³⁺(aq) + 3 Ag(s)
  check: The charge is +3 on each side, and each side has 1 Al and 3 Ag.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/redox-equations-from-half-reactions/ladder/rung-2-with-h-and-water
  title: 'Rung 2: with H⁺ and water'
  q: In acidic solution, hydrogen peroxide turns Fe²⁺ into Fe³⁺ and becomes water. Write the balanced equation.
  steps:
  - do: 'Iron: Fe²⁺ → Fe³⁺ + e⁻.'
    because: One electron on the right brings +3 down to +2.
  - do: 'Peroxide: H₂O₂ + 2 H⁺ + 2 e⁻ → 2 H₂O.'
    because: Two O on the left make two H₂O. Those hold 4 H, so 2 H⁺ are added, and 2 e⁻ bring +2 to 0.
  - do: 'Take the iron half 2 times and add: 2 Fe²⁺ + H₂O₂ + 2 H⁺ → 2 Fe³⁺ + 2 H₂O.'
    because: Both halves then have 2 electrons.
  a: "2 Fe²⁺(aq) + H₂O₂(aq) + 2 H⁺(aq) → 2 Fe³⁺(aq) + 2 H₂O(l)"
  check: 'Charge: 4 + 2 = +6 on the left and 2 × 3 = +6 on the right. Atoms: 2 Fe, 4 H and 2 O on each side. Here H₂O₂ takes electrons; with permanganate it gives them.'
- id: general-chemistry/stoichiometry-and-aqueous-reactions/redox-equations-from-half-reactions/ladder/rung-3-in-basic-solution
  title: 'Rung 3: in basic solution'
  q: In a weakly basic solution, permanganate, MnO₄⁻, turns sulfite, SO₃²⁻, into sulfate, SO₄²⁻, and leaves brown solid MnO₂. Write the balanced equation.
  steps:
  - do: 'Manganese: MnO₄⁻ + 4 H⁺ + 3 e⁻ → MnO₂ + 2 H₂O.'
    because: The right side is short of 2 O, so 2 H₂O and then 4 H⁺. The charge falls from +3 to 0 with 3 e⁻.
  - do: 'Sulfur: SO₃²⁻ + H₂O → SO₄²⁻ + 2 H⁺ + 2 e⁻.'
    because: The left side is short of 1 O. The right side has −2 + 2 = 0 and needs 2 e⁻ to reach −2.
  - do: 'Take the first 2 times and the second 3 times: 2 MnO₄⁻ + 3 SO₃²⁻ + 2 H⁺ → 2 MnO₂ + 3 SO₄²⁻ + H₂O.'
    because: Six electrons each. 8 H⁺ against 6 leaves 2 on the left, and 3 H₂O against 4 leaves 1 on the right.
  - do: 'Add 2 OH⁻ to each side. On the left 2 H⁺ + 2 OH⁻ become 2 H₂O, and one H₂O cancels: 2 MnO₄⁻ + 3 SO₃²⁻ + H₂O → 2 MnO₂ + 3 SO₄²⁻ + 2 OH⁻.'
    because: A basic solution has OH⁻ to offer and hardly any H⁺.
  a: "2 MnO₄⁻(aq) + 3 SO₃²⁻(aq) + H₂O(l) → 2 MnO₂(s) + 3 SO₄²⁻(aq) + 2 OH⁻(aq)"
  check: 'Charge: −2 − 6 = −8 and −6 − 2 = −8. Oxygen: 8 + 9 + 1 = 18 and 4 + 12 + 2 = 18. Each side also has 2 Mn, 3 S and 2 H.'
- id: general-chemistry/stoichiometry-and-aqueous-reactions/redox-equations-from-half-reactions/ladder/rung-4-a-redox-titration
  title: 'Rung 4: a redox titration'
  q: In a laboratory, a 5.00 mL sample of a hydrogen peroxide solution, made acidic, takes 18.40 mL of 0.0200 M KMnO₄ until all the peroxide has reacted. What is the molarity of the H₂O₂? In the equation of the worked example, 2 MnO₄⁻ react with 5 H₂O₂.
  steps:
  - do: 'MnO₄⁻: 0.0200 M × 18.40 mL = 0.368 mmol.'
    because: KMnO₄ gives one MnO₄⁻ for each formula, and K⁺ is a spectator.
  - do: 'H₂O₂: 0.368 mmol × [[5|2]] = 0.920 mmol.'
    because: Five H₂O₂ react with two MnO₄⁻.
  - do: "0.920 mmol ÷ 5.00 mL = 0.184 M."
    because: The peroxide was in the 5.00 mL sample.
  a: "0.184 M H₂O₂"
  check: 'Count electrons: 0.368 × 5 = 1.84 mmol gained by manganese, and 0.920 × 2 = 1.84 mmol lost by peroxide. And 0.184 M × 5.00 mL gives back the 0.920 mmol.'
```

## Flash cards

```quarry-flash
- id: general-chemistry/stoichiometry-and-aqueous-reactions/redox-equations-from-half-reactions/flash/what-does-a-half-reaction-show
  q: What does a half-reaction show?
  a: Either the electrons lost or the electrons gained in a redox reaction, never both.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/redox-equations-from-half-reactions/flash/in-acidic-solution-what-do-you
  q: In acidic solution, what do you add to a half-reaction that is short of oxygen?
  a: One H₂O for each O atom, then H⁺ for the hydrogen.
- id: general-chemistry/stoichiometry-and-aqueous-reactions/redox-equations-from-half-reactions/flash/one-half-loses-3-electrons-and
  q: One half loses 3 electrons and the other gains 2. How do you match them?
  a: Take the first half twice and the second three times, so 6 are lost and 6 are gained.
```
