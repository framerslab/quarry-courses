---
id: "48061f5e-33b3-5151-84e8-3a5b8325cfd2"
slug: electron-shells-orbitals-and-configurations
title: Shells, orbitals, and electron configurations
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/electrons-bonding-and-imfs/electron-shells-orbitals-and-configurations
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Shells, orbitals, and electron configurations

## In plain words

An atom's electrons are sorted the way guests are sorted in a hotel. The floors are **shells**, numbered n = 1, 2, 3 from the nucleus outward. Each floor has wings, the **subshells**, lettered s, p, d and f, and each wing has rooms, the **orbitals**: one room in an s wing, three in p, five in d, seven in f. A room holds at most two electrons. Electrons take the lowest-energy rooms first, and the list of which wings are filled, such as 1s² 2s² 2p⁶ for neon, is the atom's **electron configuration**. The groups of electrons that PES found are these subshells: neon's peaks of 2, 2 and 6 electrons are 1s, 2s and 2p.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - 'Oxygen, 8 electrons: 1s² 2s² 2p⁴'
  - "1s   [↑↓]"
  - "2s   [↑↓]"
  - "2p   [↑↓] [↑] [↑]"
  - "2 unpaired electrons"
caption: 'Oxygen''s eight electrons, with one box for each orbital and one arrow for each electron. The 2p subshell holds four electrons: one orbital has a pair and two orbitals have a single electron, so two electrons are unpaired.'
```

## Why it works

Each electron in an atom is labeled by four quantum numbers, and no two electrons in one atom may have the same four labels. That is the Pauli exclusion principle, and it is why an orbital, which fixes three of the labels, holds only two electrons, one of each spin. In an atom with more than one electron, an s electron of a given shell spends more time close to the nucleus than a p electron, so s lies lower in energy than p, and p lower than d. Electrons repel one another, so in a set of equal orbitals they spread out, one to an orbital, before any pair up: Hund's rule.

## The rule

Quantum numbers: n = 1, 2, 3 and so on names the shell. l runs from 0 to n − 1 and names the subshell: 0 is s, 1 is p, 2 is d, 3 is f. m_{l} runs from −l to +l and names the orbital, so a subshell has 2l + 1 orbitals. m_{s} tells which of its two ways the spin points, +[[1|2]] or −[[1|2]]. The usual filling order for the arrangement of lowest energy, which is the one this unit writes (the Aufbau principle, from the German for building up): 1s, 2s, 2p, 3s, 3p, 4s, 3d, 4p, 5s, 4d, 5p, 6s. A few atoms, chromium and copper among them, depart from it. Pauli exclusion principle: an orbital holds at most 2 electrons, with opposite spins. Hund's rule, also for the arrangement of lowest energy: orbitals of one subshell each take one electron, with the same spin, before any takes two. When an atom forms one of its common positive ions, electrons leave the shell with the highest n first.

## How to do it

1. Count the electrons: the atomic number for a neutral atom, fewer by the charge for a positive ion, more by the size of the charge for a negative ion.
2. Fill the subshells in order: 2 electrons in each s, up to 6 in each p, up to 10 in each d, until the electrons run out.
3. Shorten the inner part with the noble gas before the element, in square brackets: [Ne] stands for 1s² 2s² 2p⁶.
4. To count unpaired electrons, draw each subshell that is not full as boxes. Put one arrow in every box before you pair any.
5. For a positive ion of a metal, write the neutral atom first, then remove electrons from the highest shell: 4s before 3d.
6. Add the superscripts. They must equal the number of electrons.

## Table

```quarry-table
head:
- Subshell
- l
- Orbitals, 2l + 1
- Electrons it holds
rows:
- - s
  - "0"
  - "1"
  - "2"
- - p
  - "1"
  - "3"
  - "6"
- - d
  - "2"
  - "5"
  - "10"
- - f
  - "3"
  - "7"
  - "14"
```

## Worked example

```quarry-example
title: Selenium, in full and in short
q: Write the electron configuration of selenium (Z = 34) in full and in noble-gas form, and find how many unpaired electrons the atom has.
steps:
- do: 'Selenium has 34 electrons. Fill in order: 1s² 2s² 2p⁶ 3s² 3p⁶ uses 18, 4s² makes 20, 3d¹⁰ makes 30, and the last 4 go into 4p.'
  because: A neutral atom has as many electrons as protons. After 3p the order is 4s, then 3d, then 4p.
- do: 'In full: 1s² 2s² 2p⁶ 3s² 3p⁶ 4s² 3d¹⁰ 4p⁴. In short: [Ar] 4s² 3d¹⁰ 4p⁴.'
  because: The first 18 electrons are argon's configuration, so [Ar] stands for them.
- do: 'Draw 4p as three boxes. The first three electrons go one to a box, and the fourth pairs up in the first box: [↑↓] [↑] [↑]. Two electrons are unpaired.'
  because: 'Hund''s rule: one electron in each orbital of the subshell before any orbital gets two.'
a: "1s² 2s² 2p⁶ 3s² 3p⁶ 4s² 3d¹⁰ 4p⁴, or [Ar] 4s² 3d¹⁰ 4p⁴\n2 unpaired electrons"
check: 'The superscripts add up: 2 + 2 + 6 + 2 + 6 + 2 + 10 + 4 = 34. On the periodic table selenium sits in row 4, in the fourth column of the p block, which also says 4p⁴.'
id: general-chemistry/electrons-bonding-and-imfs/electron-shells-orbitals-and-configurations/example
```

## The trap

Removing 3d electrons before 4s electrons when a transition metal forms a positive ion. The order of filling is not the order of leaving. Write the neutral atom, then remove from the highest shell: iron is [Ar] 4s² 3d⁶, and Fe²⁺ is [Ar] 3d⁶, not [Ar] 4s² 3d⁴.

## Other ways to see it

```quarry-ways
- label: As a cloud
  text: 'The hotel gives the count, not the look. A real orbital is not a room with walls or a track that the electron runs along. It is a cloud that shows where the electron is likely to be: thick where you would often find it, thin where you would seldom find it. An s orbital is a round cloud centered on the nucleus. A p orbital has two lobes, one on each side of the nucleus, and the three p orbitals of a subshell point along three lines at right angles to one another.'
- label: As a map
  text: 'The periodic table is the filling order drawn as a map. The two columns on the left are the s block, the six columns on the right are the p block (apart from helium, which is 1s²), and the ten columns between them are the d block, which fills one shell behind: the 3d elements sit in row 4. Read the rows left to right like lines of text and the subshells come in filling order: 1s, then 2s 2p, then 3s 3p, then 4s 3d 4p.'
- label: With the evidence
  text: 'Argon''s photoelectron spectrum, idealized, has five peaks, at 309, 31.5, 24.0, 2.83 and 1.52 MJ/mol, with heights 2, 2, 6, 2 and 6. Those are five subshells, the most tightly held first: 1s² 2s² 2p⁶ 3s² 3p⁶. The 2s and 2p peaks sit at different energies, which shows that the subshells of one shell are not equal in energy.'
```

## Common mistakes

```quarry-counter
- wrong: 'Carbon''s two 2p electrons share one orbital: [↑↓] [ ] [ ].'
  why: Two electrons in one orbital repel each other more than two electrons in separate orbitals of the same energy.
  right: '[↑] [↑] [ ]: one electron in each of two orbitals, with the same spin. Carbon has 2 unpaired electrons.'
- wrong: Every atom follows the filling order exactly.
  why: The order is a pattern with exceptions. Where 4s and 3d are close in energy, a half-filled or a filled 3d subshell can win.
  right: Chromium is [Ar] 4s¹ 3d⁵ and copper is [Ar] 4s¹ 3d¹⁰. Learn these two as exceptions.
```

## Tips

- A shell holds 2n² electrons: 2, 8, 18 and 32 for n = 1 to 4.
- You do not need to memorize the filling order. Read it from the periodic table: s block, then the d block one shell behind, then the p block. From row 6 on, the f block, two shells behind, comes in before the d block.
- A negative ion adds its extra electrons to the next open subshell: Cl is [Ne] 3s² 3p⁵, and Cl⁻ is [Ne] 3s² 3p⁶, the same as argon.

## Reminders

```quarry-remind
- skill: Atoms, isotopes, and mass spectra
  text: The atomic number Z is the number of protons, and a neutral atom has Z electrons. An ion with charge 2+ has Z − 2 electrons, and an ion with charge 1− has Z + 1.
- skill: Light, spectra, PES, and Beer-Lambert
  text: Each peak of an idealized photoelectron spectrum is one group of electrons held equally tightly, and its height counts them.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: allowed quantum numbers'
  q: 'Which of these sets (n, l, m_{l}, m_{s}) can describe an electron: (a) (2, 1, −1, +[[1|2]]) or (b) (3, 3, 0, −[[1|2]])?'
  steps:
  - do: (a) n = 2 allows l = 0 or 1, so l = 1 passes. l = 1 allows m_{l} = −1, 0 or +1, so −1 passes. The spin +[[1|2]] is one of the two allowed values.
    because: l is tested against n, and m_{l} against l. The spin has the same two choices in every orbital.
  - do: (b) n = 3 allows l = 0, 1 or 2. An l of 3 is not on that list, so the set fails.
    because: l stops at n − 1. Shell 3 has s, p and d subshells and no f subshell.
  a: |-
    (a) Allowed: an electron in a 2p orbital
    (b) Not allowed
  check: An l of 3 means an f subshell, and the first f subshell is 4f, in shell 4.
  id: general-chemistry/electrons-bonding-and-imfs/electron-shells-orbitals-and-configurations/ladder/rung-1-allowed-quantum-numbers
- title: 'Rung 2: what a shell holds'
  q: How many orbitals are in the n = 3 shell, and how many electrons can the shell hold?
  steps:
  - do: 'Shell 3 has l = 0, 1 and 2: the 3s, 3p and 3d subshells, with 1 + 3 + 5 = 9 orbitals.'
    because: A subshell has 2l + 1 orbitals, which is 1, 3 and 5 here.
  - do: "9 orbitals × 2 electrons = 18 electrons."
    because: Each orbital holds two electrons of opposite spin.
  a: "9 orbitals, 18 electrons"
  check: 'Count by subshell: 2 in 3s, 6 in 3p and 10 in 3d make 18.'
  id: general-chemistry/electrons-bonding-and-imfs/electron-shells-orbitals-and-configurations/ladder/rung-2-what-a-shell-holds
- title: 'Rung 3: a main-group atom'
  q: Write the electron configuration of phosphorus (Z = 15) and count its unpaired electrons.
  steps:
  - do: "15 electrons: 1s² 2s² 2p⁶ is 10, 3s² makes 12, and the last 3 go into 3p. Phosphorus is 1s² 2s² 2p⁶ 3s² 3p³, or [Ne] 3s² 3p³."
    because: Fill in order until the electrons run out.
  - do: "3p has three orbitals and three electrons, one in each: [↑] [↑] [↑]. All 3 are unpaired."
    because: Hund's rule spreads the electrons out before pairing any.
  a: '[Ne] 3s² 3p³, with 3 unpaired electrons'
  check: "2 + 2 + 6 + 2 + 3 = 15."
  id: general-chemistry/electrons-bonding-and-imfs/electron-shells-orbitals-and-configurations/ladder/rung-3-a-main-group-atom
- title: 'Rung 4: a transition metal and its ion'
  q: Write the electron configurations of titanium (Z = 22) and of the ion Ti²⁺. How many unpaired electrons does Ti²⁺ have?
  steps:
  - do: 'Titanium: 18 electrons make [Ar], then 4s² and 3d². Ti is [Ar] 4s² 3d².'
    because: In the neutral atom 4s fills before 3d.
  - do: 'Ti²⁺ has lost 2 electrons, and they come from 4s: Ti²⁺ is [Ar] 3d².'
    because: Electrons leave the highest shell first, and n = 4 is higher than n = 3.
  - do: The two 3d electrons sit in separate orbitals, so Ti²⁺ has 2 unpaired electrons.
    because: Five 3d orbitals are open, and Hund's rule puts one electron in each before pairing.
  a: |-
    Ti: [Ar] 4s² 3d²
    Ti²⁺: [Ar] 3d², with 2 unpaired electrons
  check: Ti²⁺ has 22 − 2 = 20 electrons, and [Ar] 3d² has 18 + 2 = 20.
  id: general-chemistry/electrons-bonding-and-imfs/electron-shells-orbitals-and-configurations/ladder/rung-4-a-transition-metal-and-its-ion
```

## Flash cards

```quarry-flash
- q: How many orbitals does a d subshell have, and how many electrons can it hold?
  a: "5 orbitals and 10 electrons."
  id: general-chemistry/electrons-bonding-and-imfs/electron-shells-orbitals-and-configurations/flash/how-many-orbitals-does-a-d
- q: What does Hund's rule say?
  a: Orbitals of one subshell each take one electron, with the same spin, before any takes two.
  id: general-chemistry/electrons-bonding-and-imfs/electron-shells-orbitals-and-configurations/flash/what-does-hund-s-rule-say
- q: Which electrons does iron lose first when it forms Fe²⁺?
  a: The two 4s electrons. Fe is [Ar] 4s² 3d⁶, and Fe²⁺ is [Ar] 3d⁶.
  id: general-chemistry/electrons-bonding-and-imfs/electron-shells-orbitals-and-configurations/flash/which-electrons-does-iron-lose-first
- q: What does the Pauli exclusion principle say about one orbital?
  a: It holds at most 2 electrons, and they have opposite spins.
  id: general-chemistry/electrons-bonding-and-imfs/electron-shells-orbitals-and-configurations/flash/what-does-the-pauli-exclusion-principle
```
