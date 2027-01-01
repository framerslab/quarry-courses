---
id: "25d7a61a-6e44-5c7b-a68c-c9696fe9af9f"
slug: naming-ionic-compounds
title: Ions and the names of ionic compounds
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/matter-atoms-and-nomenclature/naming-ionic-compounds
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Ions and the names of ionic compounds

## In plain words

Table salt is a crowd of charged atoms. Each sodium atom has lost one electron and each chlorine atom has gained one, so the solid is built from Na⁺ and Cl⁻ ions, and opposite charges hold it together. A compound made of positive and negative ions is an **ionic compound**. A spoonful of it has no charge overall, so the ions must come in a ratio whose charges add to zero. One Na⁺ balances one Cl⁻, and the formula is NaCl. One Ca²⁺ needs two Cl⁻, and the formula is CaCl₂. The name gives the positive ion first and the negative ion second: sodium chloride, calcium chloride.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Formula
  - Positive
  - Negative
  rows:
  - - NaCl
    - "1+"
    - "1−"
  - - CaCl₂
    - "2+"
    - "1− 1−"
  - - Al₂O₃
    - "3+ 3+"
    - "2− 2− 2−"
  - - Mg₃N₂
    - "2+ 2+ 2+"
    - "3− 3−"
  focus: []
caption: 'In each row the positive charges and the negative charges add up to totals of the same size: 1, 2, 6 and 6.'
```

![Values compared in marked rows](./assets/diagrams/naming-ionic-compounds-picture-1.svg)

## Why it works

Calcium in its compounds is Ca²⁺, so calcium chloride can only be CaCl₂, and nothing more needs saying. Iron forms both Fe²⁺ and Fe³⁺, so "iron chloride" could be FeCl₂ or FeCl₃, two different substances. The Roman numeral settles which. The formula uses the smallest whole numbers because the ions of an ionic solid are not grouped into separate molecules. Each ion is surrounded by ions of the other kind, in a pattern that repeats to the edge of the crystal, and all a formula can report is the ratio of the ions in that pattern.

## The rule

**Formula**: take the smallest whole numbers of the ions that make the total charge zero. **Name**: the cation, then the anion. A metal that has more than one common ion takes its charge as a Roman numeral in parentheses, so Fe³⁺ is iron(III). (Here all the ions of a metal in one formula have the same charge. A few compounds, such as Mn₃O₄, mix two.) An anion made from one atom ends in -ide. A **polyatomic ion**, which is a group of joined atoms with one charge, keeps its own name.

## How to do it

1. Split the formula into its cation and its anion. Look for a group from the table below, such as SO₄ or NH₄.
2. Name the cation. If its metal has more than one common ion, find the charge from the anions and write it as a Roman numeral.
3. Name the anion: the element with the ending -ide, or the polyatomic ion's own name.
4. To go from a name to a formula, write both ions with their charges, then take enough of each for the charges to cancel.
5. Put parentheses around a polyatomic ion only when you need more than one of it.

## Table

```quarry-table
head:
- Name
- Ion
- Relative with one oxygen fewer
rows:
- - ammonium
  - NH₄⁺
  - ""
- - hydroxide
  - OH⁻
  - ""
- - cyanide
  - CN⁻
  - ""
- - acetate
  - CH₃COO⁻
  - ""
- - permanganate
  - MnO₄⁻
  - ""
- - nitrate
  - NO₃⁻
  - nitrite, NO₂⁻
- - chlorate
  - ClO₃⁻
  - chlorite, ClO₂⁻
- - hydrogen carbonate (bicarbonate)
  - HCO₃⁻
  - ""
- - carbonate
  - CO₃²⁻
  - ""
- - sulfate
  - SO₄²⁻
  - sulfite, SO₃²⁻
- - chromate
  - CrO₄²⁻
  - ""
- - dichromate
  - Cr₂O₇²⁻
  - ""
- - peroxide
  - O₂²⁻
  - ""
- - phosphate
  - PO₄³⁻
  - ""
```

## Worked example

```quarry-example
id: general-chemistry/matter-atoms-and-nomenclature/naming-ionic-compounds/example
title: A name that hides a charge
q: What is the name of Co₃(PO₄)₂?
steps:
- do: 'Split it: Co is cobalt, a metal, and PO₄ is phosphate, PO₄³⁻.'
  because: The 2 outside the parentheses says that there are two whole phosphate ions.
- do: 'Size of the negative charge: 2 × 3 = 6.'
  because: The charge of phosphate is known, so start from it.
- do: 'Positive charge: 6, shared by 3 cobalt ions, so each one is Co²⁺.'
  because: The total has to be zero, and 6 ÷ 3 = 2.
- do: The name is cobalt(II) phosphate.
  because: Cobalt has more than one common ion, so its charge is part of the name. Phosphate keeps its own name.
a: cobalt(II) phosphate
check: 'Go back from the name. Co²⁺ and PO₄³⁻ first reach equal totals at 6, which takes three Co²⁺ and two PO₄³⁻: Co₃(PO₄)₂.'
```

## The trap

Reading the small number after the metal as its charge. In Cu₂O the 2 counts the copper ions. One O²⁻ is shared between two of them, so each is Cu⁺, and the name is copper(I) oxide. The numeral is the charge of one metal ion, and you work it out from the anions.

## Other ways to see it

```quarry-ways
- label: As paying with fixed coins
  text: 'Suppose you have only 3-dollar coins and a friend has only 2-dollar coins. The smallest even trade is two of yours for three of theirs, 6 dollars each way. Al³⁺ and O²⁻ meet in the same way: two of one, three of the other, 6 charges each way, and the formula is Al₂O₃.'
- label: As an address
  text: 'If a town has one Mill Street, the name is enough. If it has two, the letter needs one more fact. Calcium has one common ion, so calcium chloride is enough. Iron has two common ones, so the name adds the charge: iron(II) chloride or iron(III) chloride.'
```

## Going further

```quarry-parts
- title: The charge an atom takes
  plain: '**Metals** fill the left and the middle of the periodic table, and their atoms lose electrons to become cations. **Nonmetals** sit at the upper right, apart from hydrogen at the top left, and most of them can gain electrons to become anions. The columns of the table are numbered 1 to 18 from the left, and elements in one column often form ions of the same charge.'
  facts:
  - Metals with one common ion need no numeral. Besides columns 1 and 2, learn Al³⁺, Zn²⁺ and Ag⁺.
  - 'Metals with more than one common ion need a numeral: iron 2+ or 3+, copper 1+ or 2+, chromium 2+ or 3+, cobalt 2+ or 3+, tin 2+ or 4+, lead 2+ or 4+, and most others in the middle of the table.'
  - 'Anions made from one atom change the end of the element''s name to -ide: chloride Cl⁻, bromide Br⁻, oxide O²⁻, sulfide S²⁻, nitride N³⁻, phosphide P³⁻.'
  - Why the columns behave this way comes from how electrons are arranged, which is the subject of a later unit.
  visual:
    kind: value_rows
    params:
      headings:
      - Column
      - Ions
      rows:
      - - "1 (metals)"
        - Li⁺ Na⁺ K⁺
      - - "2"
        - Mg²⁺ Ca²⁺ Ba²⁺
      - - "16"
        - O²⁻ S²⁻
      - - "17"
        - F⁻ Cl⁻ Br⁻ I⁻
      focus: []
    caption: The common ions of some metals and nonmetals. Those shown from columns 1 and 2 have lost one and two electrons. Those from columns 16 and 17 have gained two and one.
- title: Reading -ate and -ite
  plain: 'Many polyatomic ions are one atom of a nonmetal with several oxygens. In the pairs learned here, the ending tells you which of two relatives you have: -ate has one more oxygen than -ite, and the charge is the same. Nitrate is NO₃⁻ and nitrite is NO₂⁻.'
  facts:
  - The ending does not tell you the number of oxygens. Nitrate has three and sulfate has four, so the -ate ions are learned by heart.
  - 'When a family has four members, per- marks one oxygen more than -ate, and hypo- marks one fewer than -ite: ClO₄⁻ perchlorate, ClO₃⁻ chlorate, ClO₂⁻ chlorite, ClO⁻ hypochlorite.'
  - Hydroxide, cyanide and peroxide end in -ide although each has more than one atom.
- title: Water in the crystal
  plain: 'Some crystals hold water molecules in a fixed ratio, and such a solid is called a **hydrate**. The formula shows the water after a dot, and the name counts it with a prefix: CuSO₄·5H₂O is copper(II) sulfate pentahydrate.'
  facts:
  - The first prefixes are mono- 1, di- 2, tri- 3, tetra- 4, penta- 5, hexa- 6 and hepta- 7.
  - The dot is not a multiplication sign. It says that five water molecules come with each CuSO₄.
```

## Common mistakes

```quarry-counter
- wrong: Magnesium chloride is MgCl, one ion of each.
  why: "2+ and 1− leave a charge of 1+, and a compound has none."
  right: 'Two Cl⁻ balance one Mg²⁺: MgCl₂.'
- wrong: Calcium nitrate can be written CaNO₃₂.
  why: Without parentheses this reads as one nitrogen and thirty-two oxygens.
  right: 'Ca(NO₃)₂: one Ca²⁺ and two whole NO₃⁻ ions.'
- wrong: Sodium peroxide, Na₂O₂, should be reduced to NaO.
  why: The peroxide ion O₂²⁻ is one unit of two oxygen atoms. Cutting it in half would make a different ion.
  right: Na₂O₂ is two Na⁺ and one O₂²⁻. Reduce the count of ions, never the inside of an ion.
```

## Tips

- A quick route to a formula: let each ion's charge become the other's small number, then reduce. Al³⁺ and O²⁻ give Al₂O₃. Ca²⁺ and O²⁻ give Ca₂O₂, which reduces to CaO.
- You may meet iron trichloride for iron(III) chloride. International naming rules accept both. This course gives ionic compounds the charge and keeps the counting prefixes for molecules.

## Reminders

```quarry-remind
- skill: The charge of an ion
  text: 'A cation has lost electrons and an anion has gained them: Fe³⁺ has three electrons fewer than protons.'
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/matter-atoms-and-nomenclature/naming-ionic-compounds/ladder/rung-1-two-single-atoms
  title: 'Rung 1: two single atoms'
  q: What is the name of K₂S?
  steps:
  - do: 'K is potassium, in column 1: K⁺, with no numeral.'
    because: Column 1 metals have one common ion.
  - do: S is sulfur, so its anion is sulfide.
    because: An anion made from one atom ends in -ide.
  a: potassium sulfide
  check: Two K⁺ give 2+, and one S²⁻ gives 2−. The total is zero, as it should be.
- id: general-chemistry/matter-atoms-and-nomenclature/naming-ionic-compounds/ladder/rung-2-from-name-to-formula
  title: 'Rung 2: from name to formula'
  q: What is the formula of barium nitride?
  steps:
  - do: The ions are Ba²⁺ and N³⁻.
    because: Barium is in column 2, and nitride is the anion of nitrogen, 3−.
  - do: 'The first total that 2 and 3 share is 6: three Ba²⁺ and two N³⁻.'
    because: "3 × 2 = 6 positive charges cancel 2 × 3 = 6 negative ones."
  a: Ba₃N₂
  check: "3 × (+2) + 2 × (−3) = 0, and 3 and 2 share no factor, so the ratio is the smallest."
- id: general-chemistry/matter-atoms-and-nomenclature/naming-ionic-compounds/ladder/rung-3-find-the-numeral
  title: 'Rung 3: find the numeral'
  q: What is the name of SnO₂?
  steps:
  - do: Two O²⁻ carry 4 negative charges.
    because: Oxide is 2−, and there are two of them.
  - do: The one tin ion must be Sn⁴⁺.
    because: It alone has to supply the 4 positive charges.
  - do: The name is tin(IV) oxide.
    because: Tin can be 2+ or 4+, so the name says which.
  a: tin(IV) oxide
  check: 'One Sn⁴⁺ and two O²⁻ add up to 4 − 4 = 0. Tin(II) oxide would be Sn²⁺ with one O²⁻, SnO: a different formula.'
- id: general-chemistry/matter-atoms-and-nomenclature/naming-ionic-compounds/ladder/rung-4-two-polyatomic-ions
  title: 'Rung 4: two polyatomic ions'
  q: What is the formula of ammonium sulfite?
  steps:
  - do: The ions are NH₄⁺ and SO₃²⁻.
    because: Sulfate is SO₄²⁻, and -ite has one oxygen fewer with the same charge.
  - do: Two NH₄⁺ balance one SO₃²⁻.
    because: "2 × 1 = 2."
  - do: Write (NH₄)₂SO₃.
    because: There are two ammonium ions, so they need parentheses. There is one sulfite, so it does not.
  a: (NH₄)₂SO₃
  check: "2 × (+1) − 2 = 0. Two NH₄⁺ and one SO₃²⁻ hold 2 N, 8 H, 1 S and 3 O, and so does (NH₄)₂SO₃."
- id: general-chemistry/matter-atoms-and-nomenclature/naming-ionic-compounds/ladder/rung-5-everything-at-once
  title: 'Rung 5: everything at once'
  q: What is the name of Ni(ClO₃)₂·6H₂O? Nickel is one of the metals that take a numeral.
  steps:
  - do: 'The anion is chlorate, ClO₃⁻, and there are two: 2 negative charges.'
    because: ClO₃⁻ is the -ate ion of chlorine, with charge 1−.
  - do: The nickel ion is Ni²⁺, nickel(II).
    because: One ion supplies both positive charges.
  - do: 'Six waters: hexahydrate.'
    because: The water carries no charge, so it plays no part in finding the numeral. A prefix counts it.
  a: nickel(II) chlorate hexahydrate
  check: 'From the name: Ni²⁺, two ClO₃⁻ to cancel it, and hexa- for 6H₂O give Ni(ClO₃)₂·6H₂O.'
```

## Flash cards

```quarry-flash
- id: general-chemistry/matter-atoms-and-nomenclature/naming-ionic-compounds/flash/what-is-the-formula-of-aluminum
  q: What is the formula of aluminum sulfate?
  a: 'Al₂(SO₄)₃: two Al³⁺ and three SO₄²⁻, 6 charges each way.'
- id: general-chemistry/matter-atoms-and-nomenclature/naming-ionic-compounds/flash/how-does-an-ite-ion-differ
  q: 'Nitrite, chlorite and sulfite: how does each of these -ite ions differ from its -ate relative?'
  a: It has one oxygen fewer and the same charge.
- id: general-chemistry/matter-atoms-and-nomenclature/naming-ionic-compounds/flash/when-does-a-cation-s-name
  q: When does a cation's name need a Roman numeral?
  a: When its metal has more than one common ion. The numeral is the charge of one ion.
- id: general-chemistry/matter-atoms-and-nomenclature/naming-ionic-compounds/flash/what-is-the-name-of-pbs
  q: What is the name of PbS?
  a: 'Lead(II) sulfide: one S²⁻ needs one Pb²⁺.'
- id: general-chemistry/matter-atoms-and-nomenclature/naming-ionic-compounds/flash/ionic-compound
  q: ionic compound
  a: A compound made of positive and negative ions is an ionic compound.
```
