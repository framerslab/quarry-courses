---
id: "159ff12b-b823-5806-9a79-0de354058899"
slug: overview
title: Electrons, bonding, and IMFs
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/electrons-bonding-and-imfs
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - waves-photons-and-the-photoelectric-effect
  - light-spectra-pes-and-beer-lambert
  - electron-shells-orbitals-and-configurations
  - quantum-orbitals-and-periodic-trends
  - ionic-covalent-and-metallic-bonds
  - lewis-structures-formal-charge-and-resonance
  - lewis-structures-vsepr-and-hybridization
  - molecular-orbitals-and-bond-order
  - intermolecular-forces-and-properties
---

# Electrons, bonding, and IMFs

## The story

This unit follows one thread, the electrons of an atom, from the light they give off to the way water boils. It starts with light, because light is how chemists found out where electrons are. It then sorts electrons into shells and orbitals, and uses the outermost ones to explain the periodic table, the three kinds of bond and the shapes of molecules. It ends with the attractions between molecules, called intermolecular forces or IMFs, which help to decide, with the temperature and the pressure, whether a substance is a gas, a liquid or a solid.

## In picture-book words

```quarry-eli5
text: |-
  Picture an atom as a small theater with the nucleus on the stage. Electrons fill the seats mostly from the front row back, and there is no place to stand between two rows. To move to a row farther back, an electron has to pay an exact fare, and light carries the money. Falling straight back to its old row, it can hand the same fare back as light. That is why a glowing gas gives out only certain colors.

  The electrons in the front rows mostly stay where they are. The ones in the last row, farthest from the stage, deal with the neighbors. They can be handed over to another atom, shared with it, or put into a common pool. Those are the three kinds of bond. Pairs of electrons like elbow room, so they spread out around an atom, and that gives each molecule its shape.

  Some molecules end up with a slightly positive side and a slightly negative side, and the positive side of one clings to the negative side of the next. The harder they cling, the more heat it takes to pull them apart. That is why water is a liquid on your table while methane, which weighs nearly the same, is a gas.
visual:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        E[Electrons] --> B[Bonds]
        B --> S[Shape]
        S --> F[Forces]
    title: The thread of the unit
  caption: Where the electrons are decides the bonds. The bonds and lone pairs decide the shape. The shape helps to decide the forces between molecules.
```

## The plan

```quarry-plan
know:
- 'E = hν = [[hc|λ]]: a shorter wavelength means more energy in each photon.'
- 'The order of filling: 1s, 2s, 2p, 3s, 3p, 4s, 3d, 4p. Two electrons to an orbital, one to each orbital of a subshell before any gets two.'
- As general trends with a few exceptions, across a row atoms shrink and hold electrons more tightly, and down a column they grow and hold them more loosely.
- Formal charge = valence electrons − nonbonding electrons − number of bonds.
- "2, 3 and 4 domains: 180°, 120° and 109.5°, with sp, sp² and sp³."
- The usual hydrogen bond has an H bonded to N, O or F.
rebuild:
- The trends of the periodic table. Ask which shell the outer electrons are in and how strongly the nucleus pulls on them.
- The number of electrons a subshell holds. Count m_{l} from −l to +l and give each orbital two electrons.
- The shape of a molecule. Count domains, spread them out, then look at the atoms only.
- The order of boiling points. Compare the kinds of force if the sizes are similar, and the number of electrons if the kinds are the same.
sheet:
- c = λν, c = 2.998 × 10⁸ m/s, h = 6.626 × 10⁻³⁴ J·s, hc = 1.986 × 10⁻²⁵ J·m. 1 nm = 10⁻⁹ m.
- 'Photoelectric effect: greatest KE = hν − φ. Photoelectron spectrum: binding energy = hν − KE.'
- 'Hydrogen: E_{n} = −[[2.18 × 10⁻¹⁸ J|n²]]. Beer-Lambert: A = εbc, and A = log([[I_{0}|I]]).'
- l from 0 to n − 1 (s, p, d, f); m_{l} from −l to +l; m_{s} = +[[1|2]] or −[[1|2]].
- Bond order = [[bonding electrons − antibonding electrons|2]].
- 'Electronegativity: F 3.98, O 3.44, Cl 3.16, N 3.04, Br 2.96, S 2.58, C 2.55, H 2.20.'
devices:
- Short wave, strong photon.
- Fill 4s first, empty 4s first.
- Count domains with lone pairs, name the shape without them.
- 'H on N, O or F, with a lone pair nearby: hydrogen bonds are on.'
```

## Refreshers

```quarry-refresh
title: Inverse proportionality and metric wavelengths
plain: 'Two quantities are inversely proportional when their product never changes. Four people clean a hall in 6 hours, so 8 people need 3 hours: 4 × 6 = 8 × 3 = 24. When one doubles, the other is cut in half. Wavelength and frequency are tied in this way, and wavelengths of light are given in nanometers. One nanometer, 1 nm, is 10⁻⁹ m.'
why: If x · y = k and x becomes 2x, then y has to become [[y|2]], because 2x · [[y|2]] = x · y = k. The product survives only if one factor shrinks as much as the other grows.
steps:
- 'The problem: write 620 nm in meters, then divide 3.00 × 10⁸ by it.'
- 'Replace nm by 10⁻⁹ m: 620 × 10⁻⁹ m.'
- 'Move the decimal point two places to the left and raise the exponent by 2: 6.20 × 10⁻⁷ m.'
- 'Divide the front numbers: 3.00 ÷ 6.20 = 0.484. Subtract the exponents: 8 − (−7) = 15. The result is 0.484 × 10¹⁵ = 4.84 × 10¹⁴.'
- 'Check: (6.20 × 10⁻⁷)(4.84 × 10¹⁴) = 30.0 × 10⁷ = 3.00 × 10⁸.'
tryit:
- q: Write 415 nm in meters, in scientific notation.
  a: "4.15 × 10⁻⁷ m, because 415 × 10⁻⁹ = 4.15 × 10⁻⁷."
  id: general-chemistry/electrons-bonding-and-imfs/refresh/inverse-proportionality-and-wave-units/try/write-415-nm-in-meters-in
- q: x · y is always 60. When x is 5, y is 12. What is y when x is 15?
  a: "4. x is three times as large, so y is a third of 12."
  id: general-chemistry/electrons-bonding-and-imfs/refresh/inverse-proportionality-and-wave-units/try/x-y-is-always-60
counter:
- wrong: "620 nm = 6.20 × 10⁻¹¹ m."
  why: Moving the point left makes the front number 100 times smaller, so the power of ten must become 100 times larger, not smaller.
  right: "620 × 10⁻⁹ m = 6.20 × 10⁻⁷ m."
tips:
- Visible light runs from about 380 to 700 nm, so in meters, written in scientific notation, it is always a few times 10⁻⁷. Any other power of ten is a slip.
visual:
  kind: note
  params:
    lines:
    - "620 nm = 620 × 10⁻⁹ m"
    - = 6.20 × 10⁻⁷ m
    - 'x · y = 24: 4 × 6 = 8 × 3'
  caption: One wavelength in nanometers and in meters, and a product that stays the same while its two factors change.
id: general-chemistry/electrons-bonding-and-imfs/refresh/inverse-proportionality-and-wave-units
```

```quarry-refresh
title: Logarithms to base 10
plain: 'The base-10 logarithm of a number answers one question: 10 to what power gives this number? So log 100 = 2, because 10² = 100, and log 1 = 0, because 10⁰ = 1. A logarithm turns multiplying into adding: each time a number becomes 10 times larger, its log goes up by 1.'
why: Multiplying powers of ten adds their exponents, 10² × 10³ = 10⁵, and a logarithm is the exponent. So log(ab) = log a + log b for positive a and b.
steps:
- 'The problem: 100 units of light go into a glass and 25 come out. Find log([[100|25]]).'
- 'Divide first: 100 ÷ 25 = 4.'
- Ask which power of 10 gives 4. It lies between 10⁰ = 1 and 10¹ = 10, so the answer is between 0 and 1.
- A calculator gives log 4 = 0.602.
- 'Check: 10^{0.602} = 4.00.'
tryit:
- q: What is log 1,000?
  a: "3, because 10³ = 1,000."
  id: general-chemistry/electrons-bonding-and-imfs/refresh/logarithms-to-base-10/try/what-is-log-1-000
- q: log x = 2. What is x?
  a: "100, because 10² = 100."
  id: general-chemistry/electrons-bonding-and-imfs/refresh/logarithms-to-base-10/try/log-x-2-what-is
counter:
- wrong: log 200 is twice log 100.
  why: Doubling the number adds log 2 = 0.301 to the logarithm. It does not double it.
  right: log 200 = 2.301.
tips:
- 'For a 1 followed only by zeros, the number of zeros is the logarithm: 10,000 has four, so its log is 4.'
visual:
  kind: fntable
  params:
    in: x
    out: log x
    x:
    - "1"
    - "10"
    - "100"
    - "1,000"
    "y":
    - 0
    - 1
    - 2
    - 3
  caption: Each step to the right makes x ten times larger and adds 1 to its logarithm.
id: general-chemistry/electrons-bonding-and-imfs/refresh/logarithms-to-base-10
```

```quarry-refresh
title: Attraction between charges
plain: 'Opposite charges attract, and like charges repel. Two things set how strong the force is. Larger charges pull harder: double one charge and the force doubles. Greater distance weakens the pull, and it does so fast: at twice the distance the force is only a quarter. A nucleus and each of its electrons obey this, and so do two ions. Between whole molecules the pull fades even faster.'
why: The force is proportional to [[q_{1} · q_{2}|r²]], a law found by measuring. Here q_{1} and q_{2} are the sizes of the charges. They are on top, so they raise the force. The distance r is on the bottom and squared, so doubling it divides the force by 2² = 4.
steps:
- 'The problem: two opposite charges, each of size 1, stand at distance 2. Compare the force with that between opposite charges of sizes 2 and 1 at distance 1.'
- 'First pair: [[1 · 1|2²]] = [[1|4]].'
- 'Second pair: [[2 · 1|1²]] = 2.'
- 'Divide: 2 ÷ [[1|4]] = 8. The second pair attracts 8 times as strongly.'
- 'Check in two moves: doubling a charge gives a factor of 2, and halving the distance gives a factor of 4, and 2 × 4 = 8.'
tryit:
- q: Two opposite charges are moved from distance 1 to distance 3. What happens to the force?
  a: It falls to one ninth, because 3² = 9.
  id: general-chemistry/electrons-bonding-and-imfs/refresh/attraction-between-charges/try/two-opposite-charges-are-moved-from
- q: 'Which attracts an electron more strongly at the same distance: a charge of 3+ or a charge of 11+?'
  a: "11+, because the force is proportional to the charge."
  id: general-chemistry/electrons-bonding-and-imfs/refresh/attraction-between-charges/try/which-attracts-an-electron-more-strongly
counter:
- wrong: At twice the distance the force is half as strong.
  why: The distance is squared in the law.
  right: It is a quarter as strong.
tips:
- The energy needed to pull two opposite charges far apart follows a close relative of this law, [[q_{1} · q_{2}|r]], with the sizes of the charges on top and r not squared.
visual:
  kind: fntable
  params:
    in: Distance
    out: Force
    x:
    - "1"
    - "2"
    - "3"
    - "4"
    "y":
    - "1"
    - '[[1|4]]'
    - '[[1|9]]'
    - '[[1|16]]'
  caption: The force between two charges, with the force at distance 1 counted as 1. At distances 2, 3 and 4 it is 1/4, 1/9 and 1/16.
id: general-chemistry/electrons-bonding-and-imfs/refresh/attraction-between-charges
```

## Vocabulary

```quarry-vocab
- term: wavelength
  plain: The distance from one crest of a wave to the next. For light it is often given in nanometers.
  like: The gap between two ripples on a pond.
  example: Red light at the edge of what you can see has a wavelength of about 700 nm.
  visual:
    kind: value_rows
    params:
      headings:
      - Light
      - Wavelength
      rows:
      - - red
        - "700 nm"
      - - violet
        - "400 nm"
      focus: []
    caption: Red light has a longer wavelength, 700 nm, than violet light, 400 nm.
  id: general-chemistry/electrons-bonding-and-imfs/term/wavelength
- term: frequency
  plain: How many crests of a wave pass a point each second. Its unit is 1/s, also called hertz.
  like: How many cars pass your window in a minute.
  example: Blue light of 470 nm has a frequency of 6.38 × 10¹⁴ per second.
  visual:
    kind: note
    params:
      lines:
      - c = λν
      - ν = [[c|λ]]
    caption: The speed of light is wavelength times frequency, so the frequency is the speed divided by the wavelength.
  id: general-chemistry/electrons-bonding-and-imfs/term/frequency
- term: photon
  plain: One packet of light. Its energy depends only on the frequency of the light, not on the brightness.
  like: One coin of a payment that comes only in whole coins.
  example: A photon of 550 nm green light carries 3.61 × 10⁻¹⁹ J.
  visual:
    kind: note
    params:
      lines:
      - E = hν = [[hc|λ]]
      - "550 nm: 3.61 × 10⁻¹⁹ J"
    caption: The energy of one photon, with green light of 550 nm as the example.
  id: general-chemistry/electrons-bonding-and-imfs/term/photon
- term: photoelectric effect
  plain: Light knocks electrons out of a metal, but only if its frequency is high enough for one photon to free one electron.
  like: A turnstile that opens only for a coin worth at least the fare.
  example: Light of 600 nm frees no electrons from a metal whose threshold is 581 nm.
  visual:
    kind: note
    params:
      lines:
      - 'hν < φ: no electron'
      - 'hν ≥ φ: KE up to hν − φ'
    caption: Below the work function φ no electron leaves. Above it, what is left of the photon's energy is the most energy of motion the electron can have.
  id: general-chemistry/electrons-bonding-and-imfs/term/photoelectric-effect
- term: line spectrum
  plain: The separate sharp colors that a glowing gas gives off. Each one is a jump between two energy levels of its atoms.
  like: A fingerprint made of colors.
  example: Hydrogen gives a red line at 656 nm and a blue-green line at 486 nm.
  visual:
    kind: value_rows
    params:
      headings:
      - Jump
      - Line
      rows:
      - - "3 to 2"
        - "656 nm"
      - - "4 to 2"
        - "486 nm"
      focus: []
    caption: Two of hydrogen's visible lines and the jumps that make them.
  id: general-chemistry/electrons-bonding-and-imfs/term/line-spectrum
- term: photoelectron spectroscopy
  plain: A method that knocks electrons out of atoms with high-energy photons and shows how tightly each group of electrons was held, and how many are in it.
  like: Shaking a tree and noting how hard each apple was to loosen.
  example: Idealized, the spectrum of neon has three peaks with heights 2, 2 and 6.
  visual:
    kind: fntable
    params:
      in: Neon, MJ/mol
      out: Electrons
      x:
      - "84.0"
      - "4.68"
      - "2.08"
      "y":
      - 2
      - 2
      - 6
    caption: 'Neon''s three peaks: 2 electrons at 84.0 MJ/mol, 2 at 4.68 and 6 at 2.08.'
  id: general-chemistry/electrons-bonding-and-imfs/term/photoelectron-spectroscopy
- term: absorbance
  plain: 'A measure of how much light a solution removes from a beam: the base-10 logarithm of the light going in over the light coming out.'
  like: Counting equal pairs of sunglasses, one behind another.
  example: If one tenth of the light gets through, the absorbance is 1.
  visual:
    kind: fntable
    params:
      in: Light through
      out: A
      x:
      - all
      - '[[1|10]]'
      - '[[1|100]]'
      "y":
      - 0
      - 1
      - 2
    caption: Absorbance 0, 1 and 2 when all, a tenth and a hundredth of the light gets through.
  id: general-chemistry/electrons-bonding-and-imfs/term/absorbance
- term: Beer-Lambert law
  plain: The absorbance of a dilute solution is proportional to its concentration and to the length of the path that the light takes through it.
  like: Twice as much syrup in the glass, twice the absorbance.
  example: A dye with ε = 1.20 × 10⁴ M⁻¹·cm⁻¹ that reads 0.540 in 1.00 cm is 4.50 × 10⁻⁵ M.
  visual:
    kind: note
    params:
      lines:
      - A = εbc
      - c = [[A|εb]]
    caption: The law, and the same law solved for the concentration.
  id: general-chemistry/electrons-bonding-and-imfs/term/beer-lambert-law
- term: orbital
  plain: The cloud that shows where an electron of a certain energy is likely to be in an atom. It holds at most two electrons.
  like: A long exposure photo of a firefly.
  example: A p subshell has three orbitals, so it holds up to 6 electrons.
  visual:
    kind: fntable
    params:
      in: Subshell
      out: Orbitals
      x:
      - s
      - p
      - d
      - f
      "y":
      - 1
      - 3
      - 5
      - 7
    caption: 'The number of orbitals in each kind of subshell: 1, 3, 5 and 7.'
  id: general-chemistry/electrons-bonding-and-imfs/term/orbital
- term: electron configuration
  plain: The list of an atom's subshells with the number of electrons in each, written as superscripts.
  like: A hotel's list of which rooms are taken.
  example: Phosphorus is 1s² 2s² 2p⁶ 3s² 3p³, or [Ne] 3s² 3p³.
  visual:
    kind: note
    params:
      lines:
      - P, 15 electrons
      - "1s² 2s² 2p⁶ 3s² 3p³"
      - '[Ne] 3s² 3p³'
    caption: Phosphorus in full and in short. The superscripts add up to 15.
  id: general-chemistry/electrons-bonding-and-imfs/term/electron-configuration
- term: valence electrons
  plain: The outer electrons of an atom, the ones that form its bonds. In the main groups they are the electrons of the outermost shell.
  like: The people at the edge of a crowd, who meet the next crowd first.
  example: Oxygen, 1s² 2s² 2p⁴, has 6 valence electrons.
  visual:
    kind: fntable
    params:
      in: Atom
      out: Valence
      x:
      - C
      - "N"
      - O
      - F
      "y":
      - 4
      - 5
      - 6
      - 7
    caption: 'The valence electrons of carbon, nitrogen, oxygen and fluorine: 4, 5, 6 and 7.'
  id: general-chemistry/electrons-bonding-and-imfs/term/valence-electrons
- term: effective nuclear charge
  plain: The part of the nucleus's pull that a valence electron feels, after the inner electrons have shielded some of it.
  like: The warmth that reaches you past the people in front of the campfire.
  example: Fluorine has 9 protons and 2 inner electrons, so its valence electrons feel a pull of roughly 9 − 2 = 7.
  visual:
    kind: fntable
    params:
      in: Atom
      out: Z − 2
      x:
      - Li
      - C
      - F
      "y":
      - 1
      - 4
      - 7
    caption: 'The rough pull on the valence electrons of lithium, carbon and fluorine: 1, 4 and 7.'
  id: general-chemistry/electrons-bonding-and-imfs/term/effective-nuclear-charge
- term: ionization energy
  plain: The energy needed to remove the most loosely held electron from an atom in a gas.
  like: The effort it takes to pull the last guest away from a party.
  example: 'Sodium: 496 kJ/mol. Argon: 1,521 kJ/mol.'
  visual:
    kind: fntable
    params:
      in: Atom
      out: kJ/mol
      x:
      - Na
      - Mg
      - S
      - Ar
      "y":
      - "496"
      - "738"
      - "1,000"
      - "1,521"
    caption: First ionization energies of four elements of row 3, rising from sodium to argon.
  id: general-chemistry/electrons-bonding-and-imfs/term/ionization-energy
- term: electronegativity
  plain: How strongly an atom pulls on the electrons it shares in a bond.
  like: How hard each child tugs at a shared blanket.
  example: Fluorine has the highest value, 3.98. Potassium has 0.82.
  visual:
    kind: fntable
    params:
      in: Atom
      out: Value
      x:
      - K
      - H
      - C
      - O
      - F
      "y":
      - "0.82"
      - "2.20"
      - "2.55"
      - "3.44"
      - "3.98"
    caption: Five values, from potassium, 0.82, to fluorine, 3.98.
  id: general-chemistry/electrons-bonding-and-imfs/term/electronegativity
- term: electron affinity
  plain: The energy released when an atom in a gas takes on an electron. A few kinds of atom take in energy instead.
  like: The snap when a magnet finds its place.
  example: Chlorine releases 349 kJ/mol when it becomes Cl⁻.
  visual:
    kind: note
    params:
      lines:
      - Cl + e⁻ → Cl⁻
      - releases 349 kJ/mol
    caption: A chlorine atom takes on an electron and becomes a chloride ion, releasing 349 kJ/mol.
  id: general-chemistry/electrons-bonding-and-imfs/term/electron-affinity
- term: ionic bond
  plain: The attraction between a positive ion and a negative ion.
  like: Two magnets, north end to south end.
  example: In table salt, Na⁺ and Cl⁻ attract each other.
  visual:
    kind: note
    params:
      lines:
      - Na → Na⁺ + e⁻
      - Cl + e⁻ → Cl⁻
      - Na⁺ attracts Cl⁻
    caption: Sodium gives up an electron, chlorine takes one on, and the two ions attract.
  id: general-chemistry/electrons-bonding-and-imfs/term/ionic-bond
- term: covalent bond
  plain: A pair of electrons shared by two atoms, which holds them together.
  like: Two people under one umbrella, each with a hand on it.
  example: In Cl₂ the two chlorine atoms share one pair.
  visual:
    kind: value_rows
    params:
      headings:
      - Bond
      - Shared pairs
      rows:
      - - single
        - "1"
      - - double
        - "2"
      - - triple
        - "3"
      focus: []
    caption: A single, a double and a triple bond share 1, 2 and 3 pairs of electrons.
  id: general-chemistry/electrons-bonding-and-imfs/term/covalent-bond
- term: metallic bond
  plain: The attraction between the ions of a metal and the pool of outer electrons that all its atoms share.
  like: Marbles held in a thick glue that flows between them.
  example: Copper conducts electricity because its pool of electrons can move.
  visual:
    kind: note
    params:
      lines:
      - Cu⁺  e⁻  Cu⁺  e⁻
      - e⁻  Cu⁺  e⁻  Cu⁺
    caption: 'A sketch of a metal: positive ions in a pool of electrons that belong to all of them.'
  id: general-chemistry/electrons-bonding-and-imfs/term/metallic-bond
- term: Lewis structure
  plain: A drawing of a molecule's valence electrons, with a line for each shared pair and two dots for each lone pair.
  like: A seating plan for electrons.
  example: Carbon dioxide is O=C=O, with two lone pairs on each O.
  visual:
    kind: note
    params:
      lines:
      - ':Ö=C=Ö:'
      - "16 valence electrons"
    caption: 'Carbon dioxide: four shared pairs and four lone pairs, 16 electrons in all.'
  id: general-chemistry/electrons-bonding-and-imfs/term/lewis-structure
- term: lone pair
  plain: A pair of valence electrons that belongs to one atom alone and is not shared.
  like: Two seats kept for one family at a shared table.
  example: Nitrogen in NH₃ has one lone pair, and oxygen in H₂O has two.
  visual:
    kind: fntable
    params:
      in: Atom in
      out: Lone pairs
      x:
      - CH₄
      - NH₃
      - H₂O
      "y":
      - 0
      - 1
      - 2
    caption: The central atoms of methane, ammonia and water have 0, 1 and 2 lone pairs.
  id: general-chemistry/electrons-bonding-and-imfs/term/lone-pair
- term: formal charge
  plain: 'A score for an atom in a Lewis structure: its valence electrons, minus its electrons that are in no bond, minus its number of bonds.'
  like: 'A balance sheet: what the atom brought, minus what it holds.'
  example: 'Nitrogen in NH₄⁺: 5 − 0 − 4 = +1.'
  visual:
    kind: fntable
    params:
      in: Bonds on O
      out: Charge
      x:
      - 1
      - 2
      - 3
      "y":
      - −1
      - "0"
      - "+1"
    caption: 'Oxygen with an octet: one bond gives −1, two give 0 and three give +1.'
  id: general-chemistry/electrons-bonding-and-imfs/term/formal-charge
- term: resonance
  plain: Describing one real molecule by two or more Lewis structures that differ only in where the electrons are. The molecule is one blend of them.
  like: Calling a green wall something between blue and yellow.
  example: Each oxygen of the formate ion has 1.5 bonds to carbon on average.
  visual:
    kind: value_rows
    params:
      headings:
      - Formate
      - "1st O"
      - "2nd O"
      rows:
      - - drawing 1
        - "2 bonds"
        - "1 bond"
      - - drawing 2
        - "1 bond"
        - "2 bonds"
      - - real ion
        - "1.5"
        - "1.5"
      focus:
      - 3
    caption: The bonds from carbon to each oxygen of the formate ion, in the two drawings and in the real ion, marked, where both are 1.5.
  id: general-chemistry/electrons-bonding-and-imfs/term/resonance
- term: electron domain
  plain: 'One direction in which an atom holds valence electrons: a bond of any kind to one atom, or a lone pair.'
  like: One balloon in a bunch tied at the necks.
  example: 'Nitrogen in NH₃ has 4: three bonds and one lone pair.'
  visual:
    kind: fntable
    params:
      in: Domains
      out: Angle
      x:
      - 2
      - 3
      - 4
      "y":
      - "180°"
      - "120°"
      - "109.5°"
    caption: 'The ideal angles: two, three and four domains stand 180°, 120° and 109.5° apart.'
  id: general-chemistry/electrons-bonding-and-imfs/term/electron-domain
- term: dipole
  plain: A separation of charge with a slightly negative end, δ−, and a slightly positive end, δ+.
  like: A bar magnet, with electric ends in place of north and south.
  example: In H–Cl the chlorine end is δ− and the hydrogen end is δ+.
  visual:
    kind: note
    params:
      lines:
      - δ+ H–Cl δ−
    caption: 'Hydrogen chloride: the shared pair sits closer to chlorine, so that end is slightly negative.'
  id: general-chemistry/electrons-bonding-and-imfs/term/dipole
- term: hybridization
  plain: Describing a bonded atom by blending its s orbital with one, two or three p orbitals into equal orbitals that point along its domains.
  like: Mixing one red and three yellow paints into four equal pots of orange.
  example: Carbon in CH₄ has 4 domains and is sp³.
  visual:
    kind: fntable
    params:
      in: Domains
      out: Label
      x:
      - 2
      - 3
      - 4
      "y":
      - sp
      - sp²
      - sp³
    caption: Two, three and four domains go with the labels sp, sp² and sp³.
  id: general-chemistry/electrons-bonding-and-imfs/term/hybridization
- term: sigma bond
  plain: A bond made by two orbitals that meet head on, along the line between the two nuclei. Every single bond is one.
  like: Two fists meeting knuckle to knuckle.
  example: A triple bond holds one sigma bond and two pi bonds.
  visual:
    kind: fntable
    params:
      in: Bond
      out: Sigma
      x:
      - single
      - double
      - triple
      "y":
      - 1
      - 1
      - 1
    caption: Every bond, whether single, double or triple, has one sigma bond.
  id: general-chemistry/electrons-bonding-and-imfs/term/sigma-bond
- term: pi bond
  plain: A bond made by two p orbitals side by side, with electrons on both sides of the line between the nuclei.
  like: Two people walking side by side, holding both a rope above and a rope below.
  example: The C=O bond of formic acid holds one pi bond.
  visual:
    kind: fntable
    params:
      in: Bond
      out: Pi
      x:
      - single
      - double
      - triple
      "y":
      - 0
      - 1
      - 2
    caption: A single bond has no pi bond, a double bond has one and a triple bond has two.
  id: general-chemistry/electrons-bonding-and-imfs/term/pi-bond
- term: bond order
  plain: Half the difference between the bonding and the antibonding electrons of a molecule. It counts the bonds between two atoms.
  like: Votes for minus votes against, two votes to a bond.
  example: O₂ has 8 bonding and 4 antibonding electrons, so its bond order is 2.
  visual:
    kind: fntable
    params:
      in: Molecule
      out: Order
      x:
      - N₂
      - O₂
      - F₂
      "y":
      - 3
      - 2
      - 1
    caption: 'The bond orders of N₂, O₂ and F₂: 3, 2 and 1.'
  id: general-chemistry/electrons-bonding-and-imfs/term/bond-order
- term: paramagnetic
  plain: Drawn into a magnetic field, because some of the electrons are unpaired.
  like: A paper clip near a magnet, though the pull is far weaker.
  example: O₂ has two unpaired electrons, so liquid oxygen hangs between the poles of a strong magnet.
  visual:
    kind: note
    params:
      lines:
      - 'O₂: [↑] [↑]  drawn in'
      - 'N₂: [↑↓]  not drawn in'
    caption: The highest occupied orbitals of O₂ hold two unpaired electrons. That of N₂ holds a pair.
  id: general-chemistry/electrons-bonding-and-imfs/term/paramagnetic
- term: intermolecular forces
  plain: The attractions between neighboring molecules. They are much weaker than the bonds inside a molecule.
  like: 'Couples in a crowd: hands held within a couple, only a loose crowd around them.'
  example: Boiling water overcomes them and leaves each H₂O molecule whole.
  visual:
    kind: value_rows
    params:
      headings:
      - For 1 mol water
      - Energy
      rows:
      - - to boil it
        - "41 kJ"
      - - to break bonds
        - "926 kJ"
      focus: []
    caption: At 100 °C, separating the molecules of a mole of liquid water takes about 41 kJ. Breaking all the O–H bonds in a mole of water vapor would take about 926 kJ.
  id: general-chemistry/electrons-bonding-and-imfs/term/intermolecular-forces
- term: Dispersion forces
  plain: Attractions between brief dipoles that arise as electrons move. All molecules have them, and larger clouds of electrons have stronger ones.
  like: A sway that passes from one person to the next in a crowded train.
  example: They are the only force between CCl₄ molecules, which boil at 77 °C.
  visual:
    kind: fntable
    params:
      in: Molecule
      out: Boils, °C
      x:
      - C₃H₈
      - C₅H₁₂
      - C₆H₁₄
      "y":
      - −42
      - "36"
      - "69"
    caption: Three straight chains with dispersion forces only. More electrons, higher boiling point.
  id: general-chemistry/electrons-bonding-and-imfs/term/dispersion-forces
- term: hydrogen bond
  plain: A strong attraction, most often between an H that is bonded to N, O or F and a lone pair on an N, O or F nearby.
  like: 'A strip of hook and loop tape: strong, and it opens again.'
  example: Water has them and boils at 100 °C. H₂S does not and boils at −60 °C.
  visual:
    kind: note
    params:
      lines:
      - O–H ··· O
      - 'line: covalent bond'
      - 'dots: hydrogen bond'
    caption: The dots are the hydrogen bond, from an H of one water molecule to the O of the next.
  id: general-chemistry/electrons-bonding-and-imfs/term/hydrogen-bond
```
