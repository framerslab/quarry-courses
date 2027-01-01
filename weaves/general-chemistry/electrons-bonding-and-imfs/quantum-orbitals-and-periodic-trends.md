---
id: "60dbee51-3408-5939-840b-ed8a31c5628c"
slug: quantum-orbitals-and-periodic-trends
title: Quantum orbitals and periodic trends
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/electrons-bonding-and-imfs/quantum-orbitals-and-periodic-trends
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Quantum orbitals and periodic trends

## In plain words

Lithium lets go of an electron readily, and fluorine pulls one from almost anything it touches, although the two stand in the same row of the periodic table. Two questions explain the difference, and most of what an atom does: how strongly does the nucleus pull on the outermost electrons, and how far away are they? The outermost shell is the **valence shell**, and its electrons are the **valence electrons**. (Transition metals also use d electrons of the shell below.) The inner electrons stand between them and the nucleus, like people standing between you and a campfire, so a valence electron feels the pull of only part of the charge of the nucleus. That part is the **effective nuclear charge**, Z_{eff}. The pull also weakens with distance. Step right through the main groups of a row and the nucleus gains a proton while the new electron joins the same shell, so the pull grows and atoms shrink. Step down a column and a new shell opens farther out, so atoms grow and hold their outer electrons more loosely.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: First ionization energy (kJ/mol)
    description: A zigzag line over the first twenty elements. It peaks at helium, neon and argon and drops to a low point at lithium, sodium and potassium, the first element of each new row.
    data:
      values:
      - z: 1
        ie: 1312
        label: ""
      - z: 2
        ie: 2372
        label: He
      - z: 3
        ie: 520
        label: ""
      - z: 4
        ie: 900
        label: Be
      - z: 5
        ie: 801
        label: ""
      - z: 6
        ie: 1086
        label: ""
      - z: 7
        ie: 1402
        label: "N"
      - z: 8
        ie: 1314
        label: ""
      - z: 9
        ie: 1681
        label: ""
      - z: 10
        ie: 2081
        label: Ne
      - z: 11
        ie: 496
        label: ""
      - z: 12
        ie: 738
        label: Mg
      - z: 13
        ie: 578
        label: ""
      - z: 14
        ie: 787
        label: ""
      - z: 15
        ie: 1012
        label: P
      - z: 16
        ie: 1000
        label: ""
      - z: 17
        ie: 1251
        label: ""
      - z: 18
        ie: 1521
        label: Ar
      - z: 19
        ie: 419
        label: ""
      - z: 20
        ie: 590
        label: Ca
    layer:
    - mark: line
      encoding:
        x:
          field: z
          type: quantitative
          title: Atomic number
        "y":
          field: ie
          type: quantitative
          title: kJ/mol
          scale:
            domain:
            - 0
            - 2700
    - mark: point
      encoding:
        x:
          field: z
          type: quantitative
        "y":
          field: ie
          type: quantitative
    - mark: text
      encoding:
        x:
          field: z
          type: quantitative
        "y":
          field: ie
          type: quantitative
        text:
          field: label
caption: 'The energy that frees one electron from an atom, for the first twenty elements. It climbs along each row to a peak at helium (2,372), neon (2,081) and argon (1,521 kJ/mol), then falls to a low where the next row starts: lithium 520, sodium 496, potassium 419.'
```

![First ionization energy (kJ/mol). kJ/mol by Atomic number. From 1312 at 1 to 590 at 20, turning 14 times between 419 at 19 and 2372 at 2. Marked: He, Be, N, Ne, Mg, P, Ar and Ca.](./assets/diagrams/quantum-orbitals-and-periodic-trends-picture-1.svg)

## Why it works

Opposite charges attract more strongly when the charges are larger and when they are closer together. Across a row the shell stays the same. Electrons in one shell are all about equally far out, so none of them stands squarely between another and the nucleus, and they screen one another poorly. Most of each added proton's pull is therefore felt. Down a column the added protons are nearly matched by added inner electrons, so the pull changes little and the distance decides. Inner electrons cancel part of the nuclear charge; that is called shielding.

## The rule

These are trends, with a few exceptions. Across a row, left to right: Z_{eff} rises, atoms get smaller, and ionization energy and electronegativity rise. Down a column: a new shell is added, atoms get larger, and ionization energy and electronegativity fall. **Ionization energy** is the energy needed to remove the most loosely held electron from an atom in a gas. A positive ion is smaller than its atom, and a negative ion is larger. Among ions with the same number of electrons, the one with more protons is smaller.

## How to do it

1. Two atoms in one row: the one farther to the right is smaller and has the higher electronegativity. Its ionization energy is usually higher too. Check for the dips at Groups 13 and 16.
2. Two atoms in one column: the lower one is larger and usually has the lower ionization energy and electronegativity.
3. Two atoms in different rows and columns: go by way of a third atom that shares a row with one and a column with the other. If the two steps disagree, the trends alone cannot decide, and you need measured values.
4. Two ions with the same number of electrons: compare the protons. More protons, smaller ion.
5. Give the reason with two facts: which shell the electron is in, and how strong the pull on it is.

## Table

```quarry-table
head:
- Property
- Across a row
- Down a column
- Reason
rows:
- - Size of the atom
  - gets smaller
  - gets larger
  - stronger pull across; a new shell down
- - First ionization energy
  - rises, with two dips in rows 2 and 3
  - falls
  - stronger pull across; the electron is farther out down
- - Electronegativity
  - rises
  - falls
  - a small atom with a strong pull draws shared electrons in
```

## Worked example

```quarry-example
title: Three atoms, two orders
q: Take magnesium (row 3, Group 2), sulfur (row 3, Group 16) and calcium (row 4, Group 2). Order them by size, from the smallest, and by first ionization energy, from the lowest.
steps:
- do: 'Magnesium against sulfur: sulfur is smaller and has the higher ionization energy.'
  because: Both use shell 3. Sulfur has 16 protons to magnesium's 12 behind the same 10 inner electrons, so its pull is stronger.
- do: 'Magnesium against calcium: calcium is larger and has the lower ionization energy.'
  because: They share a column. Calcium's valence electrons are in shell 4, farther from the nucleus.
- do: 'Put the two results together. Size: S, Mg, Ca. Ionization energy: Ca, Mg, S.'
  because: Magnesium shares a row with sulfur and a column with calcium, so it links the two.
a: |-
  Size, smallest first: S < Mg < Ca
  Ionization energy, lowest first: Ca < Mg < S
check: Covalent radii are about 105 pm for sulfur, 141 pm for magnesium and 176 pm for calcium. The chart gives 1,000, 738 and 590 kJ/mol. Both orders hold.
id: general-chemistry/electrons-bonding-and-imfs/quantum-orbitals-and-periodic-trends/example
```

## The trap

Giving the trend as its own reason. "Because fluorine is farther to the right" says where fluorine is, not why it is small. The reason is that its valence electrons are in the same shell as carbon's while its nucleus pulls on them harder. Name the shell and the pull each time.

## Other ways to see it

```quarry-ways
- label: As a count
  text: 'For a rough size of the pull, take the protons and subtract the inner electrons. Lithium has 3 protons and 2 inner electrons: 3 − 2 = 1. Fluorine has 9 protons and the same 2 inner electrons: 9 − 2 = 7. The count is crude, because electrons of the same shell also screen one another a little and outer electrons spend some time close to the nucleus. The direction it gives is right.'
  visual:
    kind: fntable
    params:
      in: Atom
      out: Z − 2
      x:
      - Li
      - Be
      - B
      - C
      - "N"
      - O
      - F
      - Ne
      "y":
      - 1
      - 2
      - 3
      - 4
      - 5
      - 6
      - 7
      - 8
    caption: Protons minus the two inner electrons, across row 2. The rough pull grows by 1 with every step, from 1 at lithium to 8 at neon.
- label: As a dog on a leash
  text: 'Lithium, sodium and potassium all give a count of 1: 3 − 2, 11 − 10 and 19 − 18. The count is the same, but the leash gets longer: the outer electron sits in shell 2, then 3, then 4, and from farther away the same charge pulls less. A dog on a long leash slips away more readily, and so does the electron. The ionization energy falls from 520 to 496 to 419 kJ/mol.'
- label: With the exceptions
  text: The climb from lithium to neon dips twice, and orbitals explain both dips. From beryllium (900) to boron (801), the new electron is the first one in 2p, which lies higher in energy than 2s, so it leaves more readily. From nitrogen (1,402) to oxygen (1,314), the fourth 2p electron has to share an orbital, and the two electrons in it repel each other, so one of them leaves more readily.
```

## Going further

```quarry-parts
- title: The size of atoms and ions
  plain: 'An atom has no hard edge, so its size is worked out from how close it sits to its neighbors. Making an ion changes that size. Take electrons away and the rest are held closer. Often a whole shell empties: sodium, [Ne] 3s¹, becomes Na⁺, [Ne]. Add electrons and the same protons must hold a larger crowd whose members repel one another, so the cloud swells.'
  facts:
  - Na⁺ is smaller than Na. Cl⁻ is larger than Cl.
  - Atoms and ions with the same number of electrons are called **isoelectronic**. F⁻, Ne and Na⁺ all have 10 electrons.
  - In such a set the electrons are equal in number, so the protons decide. F⁻ has 9, Ne has 10 and Na⁺ has 11, so F⁻ is held most loosely and is the largest of the three.
  visual:
    kind: value_rows
    params:
      headings:
      - Particle
      - Protons
      - Electrons
      rows:
      - - F⁻
        - "9"
        - "10"
      - - Ne
        - "10"
        - "10"
      - - Na⁺
        - "11"
        - "10"
      focus: []
    caption: Three particles with 10 electrons each. The protons rise from 9 to 11, so the pull on the same crowd grows and the size falls from F⁻ to Na⁺.
  example:
    title: Three ions with 18 electrons
    q: Order K⁺, P³⁻ and Sc³⁺ from the largest to the smallest. The atomic numbers are 19 for K, 15 for P and 21 for Sc.
    steps:
    - do: 'Count electrons. K⁺: 19 − 1 = 18. P³⁻: 15 + 3 = 18. Sc³⁺: 21 − 3 = 18.'
      because: A positive charge means electrons lost, and a negative charge means electrons gained. All three have the same 18.
    - do: 'Compare protons: P has 15, K has 19, Sc has 21. The order is P³⁻, then K⁺, then Sc³⁺.'
      because: With the same electrons, more protons pull the cloud in tighter.
    a: P³⁻ > K⁺ > Sc³⁺
    check: 'Compare protons with electrons: P³⁻ has 3 fewer protons than electrons, K⁺ has 1 more and Sc³⁺ has 3 more. The hold tightens in that order.'
    id: general-chemistry/electrons-bonding-and-imfs/quantum-orbitals-and-periodic-trends/parts/the-size-of-atoms-and-ions/example
- title: Taking electrons off one at a time
  plain: You can remove a second electron, and a third. Each one costs more than the one before, because the ion left behind is more positive. While you are taking valence electrons the cost climbs in moderate steps. In a light main-group atom the first inner electron costs several times as much, because it sits in a shell closer to the nucleus, with fewer electrons to shield it.
  facts:
  - 'Magnesium: 738, then 1,451, then 7,733 kJ/mol. The great jump comes after 2 electrons, so magnesium has 2 valence electrons and forms Mg²⁺.'
  - The jump comes after the last valence electron. Count the electrons removed before it.
  - On a photoelectron spectrum the first ionization energy is the peak at the lowest binding energy.
  visual:
    kind: fntable
    params:
      in: Electron
      out: kJ/mol
      x:
      - "1st"
      - "2nd"
      - "3rd"
      "y":
      - "738"
      - "1,451"
      - "7,733"
      eval:
      - "3rd"
    caption: The energy to remove magnesium's first, second and third electron. The third, marked, comes from the inner shell and costs more than five times as much as the second.
  example:
    title: An element from its jump
    q: Removing electrons one after another from an atom of a row 2 element takes 801, 2,427, 3,660 and 25,026 kJ/mol. Which element is it?
    steps:
    - do: 'Divide each value by the one before: 2,427 ÷ 801 = 3.0, 3,660 ÷ 2,427 = 1.5, and 25,026 ÷ 3,660 = 6.8.'
      because: The 4th electron costs almost 7 times as much as the 3rd, far more than either step before it. That jump marks the inner shell.
    - do: The largest ratio is between the 3rd and the 4th electron, so 3 electrons are valence electrons.
      because: The 4th electron is the first one taken from the inner shell.
    - do: In row 2 the element with 3 valence electrons is boron, 1s² 2s² 2p¹.
      because: Row 2 fills shell 2, and 2 + 1 = 3.
    a: Boron, B
    check: Boron has 5 electrons in all. After 3 are gone, 2 are left in 1s, the shell that the 4th electron came from.
    id: general-chemistry/electrons-bonding-and-imfs/quantum-orbitals-and-periodic-trends/parts/taking-electrons-off-one-at-a-time/example
- title: Pulling on more electrons
  plain: 'Two properties describe an atom''s pull on electrons that are not its own. **Electronegativity** is how strongly an atom pulls on the electrons it shares in a bond, given on a scale that runs up to about 4. **Electron affinity** is about a free electron: the energy released when an atom in a gas takes one on.'
  facts:
  - On the Pauling scale, with the noble gases left out, fluorine has the highest electronegativity, 3.98. Then come oxygen, 3.44, chlorine, 3.16, and nitrogen, 3.04. Carbon has 2.55 and hydrogen 2.20.
  - 'Metals sit at the low end: sodium has 0.93 and potassium 0.82.'
  - The halogens release the most energy when they gain an electron. For chlorine it is 349 kJ/mol. The added electron completes the p subshell.
  - 'A noble gas''s outer shell has no room at the same energy: helium''s 1s is full, and in the others the outer s and p subshells are. An added electron would have to go into an orbital of much higher energy, and the atom does not hold on to it.'
  visual:
    kind: fntable
    params:
      in: Atom
      out: Value
      x:
      - Li
      - Be
      - B
      - C
      - "N"
      - O
      - F
      "y":
      - "0.98"
      - "1.57"
      - "2.04"
      - "2.55"
      - "3.04"
      - "3.44"
      - "3.98"
    caption: Electronegativity across row 2. It rises at every step, from 0.98 for lithium to 3.98 for fluorine.
  example:
    title: What the trends can and cannot settle
    q: Compare the electronegativity of phosphorus, nitrogen and chlorine by position alone. Phosphorus is directly below nitrogen, and chlorine is two places to the right of phosphorus. Which comparison do the trends leave open?
    steps:
    - do: 'Phosphorus against nitrogen: nitrogen is higher.'
      because: They share a column, and electronegativity falls going down.
    - do: 'Phosphorus against chlorine: chlorine is higher.'
      because: They share a row, and electronegativity rises going right.
    - do: Nitrogen against chlorine stays open. From nitrogen you go down, which lowers the value, and then right, which raises it.
      because: The two steps disagree, and the trends do not say which one is larger.
    a: |-
      Phosphorus is the lowest of the three.
      Nitrogen against chlorine cannot be settled by position.
    check: The measured scale gives phosphorus 2.19, nitrogen 3.04 and chlorine 3.16. The last two are close together, as you would expect when two trends nearly cancel.
    id: general-chemistry/electrons-bonding-and-imfs/quantum-orbitals-and-periodic-trends/parts/pulling-on-more-electrons/example
```

## Common mistakes

```quarry-counter
- wrong: Neon is larger than lithium because it has more electrons.
  why: The added electrons go into the same shell, and seven added protons pull that shell in.
  right: Neon is smaller than lithium. Size grows when a new shell opens, as it does from neon to sodium.
- wrong: Oxygen must have a higher first ionization energy than nitrogen, because it is farther to the right.
  why: Oxygen's fourth 2p electron shares an orbital, and the two electrons in that orbital repel each other.
  right: 'Nitrogen''s is higher: 1,402 against 1,314 kJ/mol.'
```

## Tips

- One corner helps you remember it: fluorine, near the top right, is small, holds its electrons tightly and pulls hardest on shared ones. Atoms toward the bottom left are the opposite.
- For the main groups the valence electrons can be read from the group number: 1 and 2 for Groups 1 and 2, then the last digit for Groups 13 to 18. Helium, with 2, is the exception.
- When two trends disagree, say so. A measured value settles it, and a guess does not.

## Reminders

```quarry-remind
- skill: Shells, orbitals, and electron configurations
  text: 'A new row starts a new shell: lithium is [He] 2s¹ and sodium is [Ne] 3s¹. Hund''s rule puts one electron in each orbital of a subshell before any orbital gets two.'
```

## Flash cards

```quarry-flash
- q: Why do atoms get smaller from left to right across a row?
  a: Each step adds a proton while the new electron joins the same shell, so the pull on that shell grows.
  id: general-chemistry/electrons-bonding-and-imfs/quantum-orbitals-and-periodic-trends/flash/why-do-atoms-get-smaller-from
- q: What is ionization energy?
  a: The energy needed to remove the most loosely held electron from an atom in a gas.
  id: general-chemistry/electrons-bonding-and-imfs/quantum-orbitals-and-periodic-trends/flash/what-is-ionization-energy
- q: Mg²⁺ and O²⁻ both have 10 electrons. Which is smaller?
  a: Mg²⁺. It has 12 protons to oxygen's 8 pulling on the same number of electrons.
  id: general-chemistry/electrons-bonding-and-imfs/quantum-orbitals-and-periodic-trends/flash/mg2-and-o2-both-have-10
- q: A light main-group element's ionization energies jump sharply after the second electron. How many valence electrons does it have?
  a: Two. The third electron is the first one taken from an inner shell.
  id: general-chemistry/electrons-bonding-and-imfs/quantum-orbitals-and-periodic-trends/flash/an-element-s-ionization-energies-jump-sharply
- q: valence shell
  a: The outermost shell is the valence shell, and its electrons are the valence electrons.
  id: general-chemistry/electrons-bonding-and-imfs/quantum-orbitals-and-periodic-trends/flash/valence-shell
```
