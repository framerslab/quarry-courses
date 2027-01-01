---
id: "97c10be7-bcfe-5e9e-af9c-7cc86c881200"
slug: naming-molecules-and-acids
title: The names of molecules and acids
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/matter-atoms-and-nomenclature/naming-molecules-and-acids
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# The names of molecules and acids

## In plain words

Carbon and oxygen make two different gases. CO₂ is in every breath you let out, and CO is a poison. There are no ions in either one, so there are no charges to work the numbers out from, and the name has to say them: carbon dioxide has two oxygens, and carbon monoxide has one. Compounds of nonmetals are mostly made of **molecules**, which are small groups of atoms joined together with no charge overall. The names of two-element molecules count the atoms with prefixes. **Acids** are a second family. An acid gives up hydrogen ions, H⁺, in water, and it takes its name from the anion that is left: nitrate, NO₃⁻, belongs to nitric acid, HNO₃.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      F[Formula] --> A{An acid, in water?}
      A -->|Yes| AC[Acid: use the anion]
      A -->|No| M{Metal or NH4 first?}
      M -->|Yes| IO[Ionic: use the charge]
      M -->|No| H{H first?}
      H -->|Yes| HX[Hydrogen and -ide: no prefixes]
      H -->|No| CV[Nonmetals, or a metalloid with a nonmetal: prefixes]
  title: Which naming rule?
caption: 'Some molecules keep an old name: water, ammonia, methane, hydrogen peroxide. For the other formulas of this lesson up to three questions choose the rule. The acid names of this lesson are for a compound dissolved in water, and its formula usually starts with H. If it is no acid, a metal or ammonium at the front means an ionic name. Hydrogen at the front of another formula, as in HCl gas or H₂S, means hydrogen and an -ide name with no prefixes. Any other molecule of nonmetals, or of a nonmetal with a metalloid such as boron, takes prefixes.'
```

![Which naming rule? Formula leads to An acid, in water? An acid, in water? leads to Acid: use the anion (Yes) and Metal or NH4 first? (No). Metal or NH4 first? leads to Ionic: use the charge (Yes) and H first? (No). H first? leads to Hydrogen and -ide: no prefixes (Yes) and Nonmetals, or a metalloid with a nonmetal: prefixes (No). An acid, in water?, Metal or NH4 first? and H first? stand in diamonds.](./assets/diagrams/naming-molecules-and-acids-picture-1.svg)

## Why it works

Two nonmetals often join in more than one ratio. Nitrogen and oxygen alone make N₂O, NO, NO₂, N₂O₃, N₂O₄ and N₂O₅, and "nitrogen oxide" would fit all six. So each name carries its counts. An acid needs no prefixes, because its anion settles the formula: there is one H⁺ for each negative charge. Sulfate is SO₄²⁻, so sulfuric acid can only be H₂SO₄. The name has to say no more than which anion it is.

## The rule

**Molecule of two nonmetals**, where a metalloid such as boron counts as one, unless it has an older name such as water or starts with hydrogen, as hydrogen sulfide does: a prefix and the first element, then a prefix and the second element with the ending -ide. Leave mono- off the first element. **Acid in water**: an anion in -ide that holds no oxygen gives hydro- and -ic acid; an anion in -ate gives -ic acid; an anion in -ite gives -ous acid. The number of H atoms at the front usually equals the size of the charge of the anion.

## How to do it

1. Decide which family the formula belongs to: acid in water, ionic compound, or molecule of nonmetals.
2. For a molecule, name the elements in the order written and put the count in front of each as a prefix. The second element ends in -ide.
3. For an acid, take off the hydrogens that it gives up, usually the ones at the front, and name the anion that is left.
4. Change the anion's ending: -ide, for an anion with no oxygen, to hydro- and -ic, -ate to -ic, -ite to -ous. Then add the word acid.
5. To go back to a formula, read the prefixes as numbers, or give the anion enough H⁺ to cancel its charge.

## Table

```quarry-table
head:
- Count
- Prefix
- Example
rows:
- - "1"
  - mono-
  - CO, carbon monoxide
- - "2"
  - di-
  - CS₂, carbon disulfide
- - "3"
  - tri-
  - BF₃, boron trifluoride
- - "4"
  - tetra-
  - CCl₄, carbon tetrachloride
- - "5"
  - penta-
  - PF₅, phosphorus pentafluoride
- - "6"
  - hexa-
  - SF₆, sulfur hexafluoride
- - "7"
  - hepta-
  - IF₇, iodine heptafluoride
- - "8"
  - octa-
  - S₈, octasulfur, a molecule of one element
- - "9"
  - nona-
  - P₄S₉, tetraphosphorus nonasulfide
- - "10"
  - deca-
  - S₂F₁₀, disulfur decafluoride
```

## Worked example

```quarry-example
id: general-chemistry/matter-atoms-and-nomenclature/naming-molecules-and-acids/example
title: The compound on a match head
q: The tip of a match that lights on any rough surface contains P₄S₃. What does the naming rule call it?
steps:
- do: 'Choose the rule: phosphorus and sulfur are both nonmetals, so use prefixes.'
  because: The formula has no metal and no ammonium, and it does not start with H. There are no charges to rely on.
- do: 'First element, four atoms: tetraphosphorus.'
  because: Tetra- means 4. Only mono- is left off a first element.
- do: 'Second element, three atoms: trisulfide.'
  because: Tri- means 3, and the second element ends in -ide.
a: tetraphosphorus trisulfide
check: 'Read it back: tetra- gives P₄ and tri- gives S₃, so the formula is P₄S₃ and no other.'
```

## The trap

Choosing the rule by the look of the formula. MgF₂ and OF₂ look alike, but magnesium is a metal and oxygen is not. MgF₂ is magnesium fluoride, with no prefix, and OF₂ is oxygen difluoride. Ask what the first element is before you name anything.

## Other ways to see it

```quarry-ways
- label: As ordering food
  text: At a counter that sells one size of box, "eggs" is a full order. At a farm gate you have to say how many. Ionic names are the first case, because charges fix the numbers. Names of molecules are the second.
- label: As a family resemblance
  text: 'An acid and its anion are named like relatives, with matching endings: -ate with -ic, and -ite with -ous. Learn the anion and you get the acid with it: sulfate and sulfuric, sulfite and sulfurous.'
```

## Going further

```quarry-parts
- title: From anion to acid
  plain: The name of an acid is the name of its anion with a new ending. Chloride is Cl⁻, so HCl in water is hydrochloric acid. Nitrite is NO₂⁻, so HNO₂ in water is nitrous acid.
  facts:
  - 'Hydro- appears only with an anion in -ide: hydrobromic acid is HBr and hydrocyanic acid is HCN.'
  - 'Sulfur and phosphorus keep more of their names: sulfuric, sulfurous, phosphoric.'
  - 'HCl by itself, at room temperature, is a gas, hydrogen chloride. The name hydrochloric acid is for the gas dissolved in water, written HCl(aq), where aq stands for aqueous: in water.'
  - Acetic acid, the acid of vinegar, is written CH₃COOH. The H that it gives up is the last one, and acetate, CH₃COO⁻, is left.
  visual:
    kind: value_rows
    params:
      headings:
      - Anion
      - Acid
      rows:
      - - chloride
        - hydrochloric
      - - nitrate
        - nitric
      - - nitrite
        - nitrous
      - - phosphate
        - phosphoric
      focus: []
    caption: -ide becomes hydro- and -ic, -ate becomes -ic, and -ite becomes -ous.
- title: Names to learn as they are
  plain: 'Some molecules had names before there were rules, and those names stayed: H₂O is water, NH₃ is ammonia, CH₄ is methane and H₂O₂ is hydrogen peroxide.'
  facts:
  - 'Seven elements are made of two-atom molecules at everyday conditions: H₂, N₂, O₂, F₂, Cl₂, Br₂ and I₂. "Oxygen gas" means O₂.'
  - 'Hydrogen at the front usually goes without a prefix, because its partner settles the number: H₂S is hydrogen sulfide.'
  - 'A final a or o of a prefix is often dropped before oxide: monoxide, tetroxide, pentoxide. The international rules drop it only in monoxide and write pentaoxide, so you will meet both spellings.'
  - Most compounds of carbon with hydrogen, such as sugars and alcohols, belong to organic chemistry, which has naming rules of its own.
```

## Common mistakes

```quarry-counter
- wrong: S₂Cl₂ should be written SCl, because 2 and 2 reduce to 1 and 1.
  why: One molecule holds two sulfur atoms and two chlorine atoms, and the formula of a molecule reports that count.
  right: S₂Cl₂ is disulfur dichloride. SCl₂, sulfur dichloride, is another substance.
- wrong: HNO₃(aq) is hydronitric acid.
  why: Hydro- belongs to anions in -ide. This anion is nitrate, in -ate.
  right: HNO₃(aq) is nitric acid.
```

## Tips

- More oxygen goes with -ate and -ic. Less oxygen goes with -ite and -ous.
- In a two-element molecule the second element is usually the one nearer to fluorine in the periodic table. That is why it is CO₂ and SF₆, not O₂C and F₆S.

## Reminders

```quarry-remind
- skill: The -ate and -ite pair
  text: 'Same element and same charge, one oxygen apart: nitrate NO₃⁻, nitrite NO₂⁻.'
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/matter-atoms-and-nomenclature/naming-molecules-and-acids/ladder/rung-1-one-atom-first
  title: 'Rung 1: one atom first'
  q: What is the name of NF₃?
  steps:
  - do: 'One nitrogen: nitrogen.'
    because: Mono- is left off the first element.
  - do: 'Three fluorines: trifluoride.'
    because: Tri- counts them, and the second element ends in -ide.
  a: nitrogen trifluoride
  check: 'Back to a formula: one N and three F, NF₃.'
- id: general-chemistry/matter-atoms-and-nomenclature/naming-molecules-and-acids/ladder/rung-2-a-formula-that-stays-unreduced
  title: 'Rung 2: a formula that stays unreduced'
  q: What is the formula of diphosphorus tetraiodide?
  steps:
  - do: 'Di- gives two P, and tetra- gives four I: P₂I₄.'
    because: Each prefix is the count for the element behind it.
  - do: Leave it as P₂I₄. Do not reduce it to PI₂.
    because: The formula of a molecule counts the atoms in one molecule. Smallest ratios are for ionic compounds.
  a: P₂I₄
  check: Name P₂I₄ again and you get diphosphorus tetraiodide. PI₂ would be named phosphorus diiodide.
- id: general-chemistry/matter-atoms-and-nomenclature/naming-molecules-and-acids/ladder/rung-3-two-acids
  title: 'Rung 3: two acids'
  q: Name the acids HBr(aq) and HClO₂(aq).
  steps:
  - do: 'Take off the H: Br⁻ is bromide and ClO₂⁻ is chlorite.'
    because: An acid is named after its anion.
  - do: Bromide ends in -ide, so the first is hydrobromic acid.
    because: -ide gives hydro- and -ic.
  - do: Chlorite ends in -ite, so the second is chlorous acid.
    because: -ite gives -ous, with no hydro-.
  a: |-
    hydrobromic acid
    chlorous acid
  check: Go back from the names. Hydrobromic comes from bromide, Br⁻, and chlorous from chlorite, ClO₂⁻. One H⁺ with each gives HBr and HClO₂.
- id: general-chemistry/matter-atoms-and-nomenclature/naming-molecules-and-acids/ladder/rung-4-an-acid-from-a-relative
  title: 'Rung 4: an acid from a relative'
  q: The selenate ion is SeO₄²⁻. What is the formula of selenous acid?
  steps:
  - do: Selenous acid belongs to the anion selenite.
    because: -ous goes with -ite.
  - do: Selenite is SeO₃²⁻.
    because: -ite has one oxygen fewer than -ate, with the same charge.
  - do: 'Add two H⁺: H₂SeO₃.'
    because: The charge is 2−, so two hydrogens cancel it.
  a: H₂SeO₃
  check: 'Compare selenic acid: selenate SeO₄²⁻ with two H⁺ gives H₂SeO₄. The two acids are one oxygen apart, and so are the two ions.'
- id: general-chemistry/matter-atoms-and-nomenclature/naming-molecules-and-acids/ladder/rung-5-three-look-alikes
  title: 'Rung 5: three look-alikes'
  q: Name Na₂SO₃, SO₃ and H₂SO₃(aq).
  steps:
  - do: 'Na₂SO₃ starts with a metal: two Na⁺ and one SO₃²⁻, sodium sulfite.'
    because: It is ionic, and sodium has one common ion, so there is no numeral and no prefix.
  - do: 'SO₃ alone, with no charge, is a molecule of two nonmetals: sulfur trioxide.'
    because: There is no cation here, so there is no sulfite ion either.
  - do: 'H₂SO₃ in water is the acid of sulfite: sulfurous acid.'
    because: -ite gives -ous.
  a: |-
    sodium sulfite
    sulfur trioxide
    sulfurous acid
  check: 'Go back from the names. Sulfite is SO₃²⁻, and two Na⁺ or two H⁺ balance it: Na₂SO₃ and H₂SO₃. Sulfur trioxide is one S and three O with no charge: SO₃.'
```

## Flash cards

```quarry-flash
- id: general-chemistry/matter-atoms-and-nomenclature/naming-molecules-and-acids/flash/when-do-you-use-counting-prefixes
  q: When do you use counting prefixes for the elements in a name?
  a: For a molecule of two nonmetals, or of a metalloid with a nonmetal, that has no older name and does not start with hydrogen. No charges fix its numbers.
- id: general-chemistry/matter-atoms-and-nomenclature/naming-molecules-and-acids/flash/which-acid-ending-goes-with-an
  q: Which acid ending goes with an anion in -ide that holds no oxygen, in -ate and in -ite?
  a: '-ide: hydro- and -ic. -ate: -ic. -ite: -ous.'
- id: general-chemistry/matter-atoms-and-nomenclature/naming-molecules-and-acids/flash/what-is-the-formula-of-phosphoric
  q: What is the formula of phosphoric acid?
  a: 'H₃PO₄: phosphate is PO₄³⁻, so it takes three H⁺.'
- id: general-chemistry/matter-atoms-and-nomenclature/naming-molecules-and-acids/flash/which-seven-elements-are-made-of
  q: Which seven elements are made of two-atom molecules at everyday conditions?
  a: H₂, N₂, O₂, F₂, Cl₂, Br₂ and I₂.
- id: general-chemistry/matter-atoms-and-nomenclature/naming-molecules-and-acids/flash/acids
  q: acids
  a: 'An acid gives up hydrogen ions, H⁺, in water, and it takes its name from the anion that is left: nitrate, NO₃⁻, belongs to nitric acid, HNO₃.'
```
