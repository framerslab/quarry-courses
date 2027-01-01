---
id: aac179f3-3cf1-5177-8b13-2d6569c1d6d2
slug: ionic-covalent-and-metallic-bonds
title: Ionic, covalent, and metallic bonds
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/electrons-bonding-and-imfs/ionic-covalent-and-metallic-bonds
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Ionic, covalent, and metallic bonds

## In plain words

Salt shatters under a hammer, copper bends, and wax softens in a warm hand. What holds the atoms together differs in the three. Atoms stick together when that lowers their energy, and their outer electrons do the sticking. There are three ways. In an **ionic bond** a positive ion attracts a negative ion, as if one atom had handed electrons to the other. In a **covalent bond** two atoms share a pair of electrons, the way two people under one umbrella both hold its handle. In a **metallic bond** the atoms of a metal put their outer electrons into one pool, and the pool moves among all of them and holds the piece together. Which way it goes depends on how hard each atom pulls on electrons. A large difference means handing over, a small difference means sharing, and a weak pull on every side means pooling. These are the clear cases, and many bonds lie somewhere between them.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Difference in electronegativity
    description: 'Five bars that rise from left to right: Cl–Cl 0, C–H 0.35, H–Cl 0.96, H–F 1.78 and Na–Cl 2.23.'
    data:
      values:
      - bond: Cl–Cl
        d: 0
      - bond: C–H
        d: 0.35
      - bond: H–Cl
        d: 0.96
      - bond: H–F
        d: 1.78
      - bond: Na–Cl
        d: 2.23
    mark: bar
    encoding:
      x:
        field: bond
        type: nominal
        sort: null
        title: Bond
      "y":
        field: d
        type: quantitative
        title: Difference
caption: How unevenly five pairs of atoms pull on electrons. Cl–Cl, 0, and C–H, 0.35, share about evenly. H–Cl, 0.96, and H–F, 1.78, share unevenly. In Na–Cl, 2.23, sodium has handed its electron over.
```

![Difference in electronegativity. Difference by Bond. Cl–Cl 0, C–H 0.35, H–Cl 0.96, H–F 1.78 and Na–Cl 2.23.](./assets/diagrams/ionic-covalent-and-metallic-bonds-picture-1.svg)

## Why it works

A pair of electrons between two nuclei is attracted by both, so the energy falls as two atoms approach. Closer still, the two nuclei and the two clouds of electrons push each other apart, and the energy rises again. The distance with the lowest energy is the bond length. If one atom has the higher electronegativity, the pair sits nearer to it. That end of the bond becomes slightly negative, written δ−, and the other end slightly positive, written δ+. The larger the difference, the more lopsided the sharing, until the electron belongs almost wholly to one atom. So the kinds of bond shade into one another.

## The rule

Take the difference in electronegativity between two bonded atoms. Below about 0.4 the sharing is nearly even, a **nonpolar covalent bond**. From about 0.4 to about 1.8 it is usually uneven, a **polar covalent bond**, with δ− at the atom of higher electronegativity. Above about 1.8, between a metal and a nonmetal, the bond is ionic. The ranges are rough guides and the borders a convention, not a law of nature: some compounds of a metal with a nonmetal are ionic solids with a difference under 1.8. A quicker guide: metal with nonmetal is usually ionic, nonmetal with nonmetal is covalent, metal with metal is metallic.

## How to do it

1. Say whether each atom is a metal or a nonmetal. A solid piece of metal atoms: metallic, and you are done.
2. Otherwise look up the two electronegativities and subtract the smaller from the larger.
3. Compare the difference with the borders, 0.4 and 1.8.
4. If the bond is polar covalent, write δ− beside the atom with the higher value and δ+ beside the other.
5. Near a border, let the substance decide: does it conduct when it is melted, or is it made of separate molecules?

## Table

```quarry-table
head:
- Feature
- Ionic
- Covalent
- Metallic
rows:
- - Usual partners
  - metal and nonmetal
  - nonmetal and nonmetal
  - atoms of metals
- - The outer electrons
  - handed over
  - shared in pairs
  - pooled by all the atoms
- - What attracts what
  - a positive ion and a negative ion
  - two nuclei and the pair between them
  - metal ions and the pool around them
- - Conducts electricity
  - melted or dissolved; an ordinary salt hardly at all as a solid
  - most such substances do not
  - as a solid and melted
- - Example
  - NaCl
  - H₂O
  - Cu
```

## Worked example

```quarry-example
title: Three bonds sorted
q: 'Classify the bond in each pair, and mark δ+ and δ− where they belong: (a) nitrogen and chlorine, (b) potassium and bromine, (c) carbon and fluorine. The electronegativities are N 3.04, Cl 3.16, K 0.82, Br 2.96, C 2.55 and F 3.98.'
steps:
- do: '(a) 3.16 − 3.04 = 0.12. This is below 0.4: nonpolar covalent.'
  because: Two nonmetals that pull almost equally share the pair almost evenly.
- do: '(b) 2.96 − 0.82 = 2.14. This is above 1.8, between a metal and a nonmetal: ionic, K⁺ and Br⁻.'
  because: Bromine pulls so much harder that potassium's one valence electron goes over to it.
- do: '(c) 3.98 − 2.55 = 1.43. This is between 0.4 and 1.8: polar covalent, with δ+ on carbon and δ− on fluorine.'
  because: The pair is shared, but it sits closer to fluorine, the atom with the higher electronegativity.
a: |-
  (a) Nonpolar covalent
  (b) Ionic: K⁺ and Br⁻
  (c) Polar covalent: δ+ on C, δ− on F
check: "0.12 lies below 0.4, 1.43 between 0.4 and 1.8, and 2.14 above 1.8, one in each range. In (c) fluorine, 3.98, beats carbon, 2.55, so δ− belongs on fluorine. In (b) potassium, 0.82, is the one that lets go."
id: general-chemistry/electrons-bonding-and-imfs/ionic-covalent-and-metallic-bonds/example
```

## The trap

Treating the borders 0.4 and 1.8 as walls. Hydrogen and fluorine differ by 1.78, almost at the ionic border, and yet HF is made of molecules in which the atoms share a pair. Use the number as a first guess, then ask whether a metal is present.

## Other ways to see it

```quarry-ways
- label: As a tug of war
  text: 'Two equal teams leave the flag in the middle: that is Cl₂. A stronger team drags the flag toward itself, but both teams keep hold of the rope: that is HCl, with the shared pair closer to chlorine. Match a very strong team with a very weak one and the rope leaves the weak team''s hands: that is NaCl, where chlorine has the electron and sodium has let go.'
- label: With the evidence
  text: 'Electricity needs charged particles that can move, so it gives a clue to the kind of bond a substance has. Solid salt does not conduct, because its ions are locked in place. Melted salt, at 801 °C in a laboratory furnace, does, because the ions are free. Melted wax does not conduct: its atoms share electrons in neutral molecules. A copper wire conducts as a solid, because its pool of electrons is always free to move.'
```

## Going further

```quarry-parts
- title: How strong is an ionic attraction?
  plain: 'Two things set the attraction between a positive ion and a negative ion: how large the charges are, and how close the centers of the ions can get. Small ions sit closer together, so they attract more strongly. The charges usually matter more, because simple ions carry charges of 1, 2 or 3, while the distance between neighbors never varies that much from one simple salt to another.'
  facts:
  - The energy that holds a pair of ions together is proportional to [[q_{1} · q_{2}|r]], where q_{1} and q_{2} are the sizes of the charges and r is the distance between the centers. (The force goes with 1 ÷ r², but the energy is what it takes to part them.)
  - Doubling both charges makes the attraction 2 × 2 = 4 times as strong at the same distance.
  - In a crystal each ion is surrounded by ions of the opposite charge and attracts all of them. There is no single partner, so a salt has no molecules.
  visual:
    kind: value_rows
    params:
      headings:
      - Salt
      - Charges
      - Product
      rows:
      - - NaBr
        - "1 and 1"
        - "1"
      - - NaF
        - "1 and 1"
        - "1"
      - - CaO
        - "2 and 2"
        - "4"
      focus:
      - 3
    caption: The sizes of the charges in three salts, and their product. CaO, marked, has a product of 4 against 1 for the two sodium salts.
  example:
    title: Three salts in order
    q: Order NaBr, NaF and CaO by the energy that holds two neighboring ions together, from the weakest.
    steps:
    - do: 'NaBr against NaF: the charges are 1 and 1 in both, and F⁻ is smaller than Br⁻, so NaF is stronger.'
      because: F and Br are in one column with F at the top. A smaller ion lets the centers sit closer, and r is on the bottom of the fraction.
    - do: 'CaO: the charges are 2 and 2, a product of 4. It is the strongest of the three.'
      because: To cancel a factor of 4, the ions in CaO would have to sit 4 times as far apart as those in NaF. The check shows that the two distances are almost the same.
    a: NaBr < NaF < CaO
    check: The measured distances between neighbors are 298 pm in NaBr, 231 pm in NaF and 240 pm in CaO. The charges multiplied and divided by the distance give 1 ÷ 298 = 0.0034, 1 ÷ 231 ≈ 0.0043 and 4 ÷ 240 ≈ 0.0167, the same order.
    id: general-chemistry/electrons-bonding-and-imfs/ionic-covalent-and-metallic-bonds/parts/how-strong-is-an-ionic-attraction/example
- title: Why metals bend and salts shatter
  plain: Under a hammer a piece of copper dents, and a crystal of salt flies into pieces. Both are rows of particles held by attraction between opposite charges, so the difference lies in what happens when one row slides past the next.
  facts:
  - In a metal the pool of electrons surrounds the atoms wherever they move, so a layer can slide and still be held.
  - In a salt a slide of one place brings positive ions next to positive ions and negative next to negative. They repel, and the crystal splits.
  - 'The same pool explains why metals carry electricity and heat well: its electrons are free to travel.'
  visual:
    kind: note
    params:
      lines:
      - 'Salt before the push:'
      - +  −  +  −
      - −  +  −  +
      - 'After a slide of one place:'
      - +  −  +  −
      - +  −  +  −
    caption: Two layers of a salt crystal. Before the push each ion faces an ion of the opposite charge. After a slide of one place, plus faces plus and minus faces minus, and the layers push apart.
```

## Common mistakes

```quarry-counter
- wrong: A crystal of salt is a pile of NaCl molecules.
  why: No sodium ion belongs to one chloride ion. In the crystal each ion has six neighbors of the opposite charge and attracts them all alike.
  right: 'NaCl is a ratio: one Na⁺ for each Cl⁻ through the whole crystal.'
- wrong: In every covalent bond the two atoms share the electrons equally.
  why: Equal sharing needs equal pull. In H–Cl the electronegativities are 2.20 and 3.16.
  right: The pair sits closer to chlorine, which makes the chlorine end δ− and the hydrogen end δ+.
```

## Tips

- δ is a small Greek letter d, delta. Read δ+ as "partly positive": less than the full charge of an ion.
- A compound can hold both kinds of bond. In NaOH, Na⁺ and OH⁻ attract as ions, and inside OH⁻ the O and the H share a pair.
- C–H, with a difference of 0.35, counts as nonpolar. That is why oil and wax, which are nearly all C–C and C–H bonds, behave as nonpolar substances.

## Reminders

```quarry-remind
- skill: Quantum orbitals and periodic trends
  text: Electronegativity rises to the right and falls going down. Fluorine has the highest value, 3.98.
- skill: Ions and the names of ionic compounds
  text: A metal of Group 1 forms a 1+ ion and one of Group 2 a 2+ ion. A halogen forms a 1− ion, and oxygen a 2− ion.
```

## Flash cards

```quarry-flash
- q: What holds an ionic compound together?
  a: The attraction between positive ions and negative ions.
  id: general-chemistry/electrons-bonding-and-imfs/ionic-covalent-and-metallic-bonds/flash/what-holds-an-ionic-compound-together
- q: In the bond O–H, which atom is δ−, and why?
  a: Oxygen, because its electronegativity is higher (3.44 against 2.20), so the shared pair sits closer to it.
  id: general-chemistry/electrons-bonding-and-imfs/ionic-covalent-and-metallic-bonds/flash/in-the-bond-oh-which-atom
- q: Why does solid salt not conduct electricity when melted salt does?
  a: In the solid the ions are locked in place. In the melt they are free to move and carry charge.
  id: general-chemistry/electrons-bonding-and-imfs/ionic-covalent-and-metallic-bonds/flash/why-does-solid-salt-not-conduct
- q: What is a metallic bond?
  a: The attraction between metal ions and the pool of outer electrons that all the atoms share.
  id: general-chemistry/electrons-bonding-and-imfs/ionic-covalent-and-metallic-bonds/flash/what-is-a-metallic-bond
```
