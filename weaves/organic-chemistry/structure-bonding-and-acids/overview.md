---
id: e6b7c2ca-8b48-529e-9c89-0e2f007481e0
slug: overview
title: Structure, bonding, and acids
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/structure-bonding-and-acids
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - skeletal-structures-and-groups
  - carbonyl-groups-told-apart
  - hybrid-orbitals-sigma-and-pi-bonds
  - curved-arrow-resonance
  - hybridization-and-resonance
  - pka-and-the-direction-of-proton-transfer
  - organic-acids-ario-and-arrows
  - nucleophiles-electrophiles-and-arrow-moves
---

# Structure, bonding, and acids

## The story

Organic chemistry is the chemistry of carbon compounds, from fuels and flavors to medicines. This unit covers the language the rest of the course is written in. It starts with skeletal structures and the functional groups you find in them, then turns to the shapes of atoms and the electrons that spread over several atoms at once. With that in hand it takes up acids: what a pKa says, and why one molecule gives up a proton more readily than another. It ends with nucleophiles, electrophiles and the curved arrows that join them. Every reaction here is worked on paper.

## In picture-book words

```quarry-eli5
text: |-
  Think of the plan of a house. The walls are plain lines, and only the places you use are marked: a door, a tap, a socket. A chemist's drawing of a carbon molecule works the same way. Plain lines stand for the carbon frame, and letters mark the other atoms, where much of the action is.

  What happens there is about electrons, the tiny negative particles that hold atoms together. Some places on a molecule have electrons to spare, and some are short of them. Electrons can also be spread over several atoms, the way a heavy shelf rests on several brackets, and a load that is spread out is a steady one.

  Most reactions follow from that. Electrons go from a place that has them to a place that lacks them, and a curved arrow shows the trip. In this unit you learn to read the plan, find those places, and draw the arrow between them.
visual:
  kind: smiles
  params:
    smiles: CCO
    formula: C2H6O
    name: Ethanol
  caption: 'Ethanol, C₂H₆O: the line end and the corner are its two carbons, and the OH is written out.'
```

## The plan

```quarry-plan
know:
- A corner or a line end without a letter or a charge is a carbon with enough hydrogens for four bonds.
- Read the two neighbors of a C=O carbon before you name its group.
- "4 directions: sp³. 3: sp². 2: sp. A bonded atom or a lone pair is one direction, except a lone pair that joins a conjugated row."
- In resonance only lone pairs and π bonds move.
- 'Typical pKa values: carboxylic acid about 5, phenol about 10, alcohol about 16, C≡C−H about 25, NH₃ 38, alkane about 50.'
- A nucleophile gives an electron pair, and an electrophile takes it.
rebuild:
- The number of hidden hydrogens. Rebuild it from carbon's four bonds.
- Formal charge. Rebuild it by giving the atom its lone pairs and one electron from each bond, then comparing with its valence electrons.
- The constant of a proton transfer. Rebuild it by dividing the Ka of the acid used up by the Ka of the acid formed.
- Which lone pairs are in a row. Rebuild it by trying to draw the resonance arrow.
sheet:
- Formal charge = valence electrons − unshared electrons − bonds.
- 'Single bond: 1 σ. Double bond: 1 σ + 1 π. Triple bond: 1 σ + 2 π.'
- 'Best resonance structure: most full octets, then fewest charges, then − on the more electronegative atom.'
- K = 10^{pKa of the acid formed − pKa of the acid used up}.
- 'Four moves: proton transfer, nucleophilic attack, loss of a leaving group, rearrangement.'
devices:
- 'ARIO: Atom, Resonance, Induction, Orbital, asked about the conjugate base.'
- Higher pKa, tighter grip.
- Tail at the pair, head where the pair goes.
```

## Refreshers

```quarry-refresh
id: organic-chemistry/structure-bonding-and-acids/refresh/formal-charge-and-octets
title: Formal charge and octets
plain: 'Formal charge compares the electrons an atom owns in a drawing with the electrons it brought. An atom owns its unshared electrons and one electron from each of its bonds. If it owns one more than it brought, its formal charge is −1. If it owns one fewer, the charge is +1. An octet is a different count: there an atom counts both electrons of each bond, and C, N, O and F never go above eight.'
why: A bond is a pair of electrons shared by two atoms, so for the charge each atom is given half of it. For the octet both atoms count the whole pair, because both have it in their outer shell. C, N, O and F have room for eight electrons and no more, since their outer shell has one s and three p orbitals.
steps:
- 'The problem: find the formal charge on the oxygen of the ion CH₃O⁻, drawn with one bond and three lone pairs.'
- 'Oxygen brings 6 valence electrons: it is in group 16.'
- 'Unshared electrons: three lone pairs are 6.'
- 'Bonds: 1, which gives the oxygen one electron.'
- Formal charge = 6 − 6 − 1 = −1.
- 'Check: 6 unshared and 2 shared electrons make a full octet, and −1 is the charge of the whole ion.'
tryit:
- id: organic-chemistry/structure-bonding-and-acids/refresh/formal-charge-and-octets/try/nitrogen-with-four-bonds
  q: What is the formal charge on a nitrogen with four bonds and no lone pair?
  a: "+1, because 5 − 0 − 4 = +1."
- id: organic-chemistry/structure-bonding-and-acids/refresh/formal-charge-and-octets/try/carbon-with-three-bonds-and-a-lone-pair
  q: What is the formal charge on a carbon with three bonds and one lone pair?
  a: −1, because 4 − 2 − 3 = −1.
visual:
  kind: value_rows
  params:
    headings:
    - Drawn with
    - Unshared
    - Charge
    rows:
    - - C, 4 bonds
      - "0"
      - "0"
    - - C, 3 bonds
      - "0"
      - "+1"
    - - O, 2 bonds
      - "4"
      - "0"
    - - O, 1 bond
      - "6"
      - −1
    focus: []
  caption: 'Carbon brings 4 valence electrons and oxygen 6. Take away the unshared electrons and the bonds, and the formal charge is left: 4 − 0 − 3 = +1 in the second row, 6 − 6 − 1 = −1 in the last.'
counter:
- wrong: A carbon with three bonds always has a + charge.
  why: 'The lone pair counts too: with one lone pair the carbon has 4 − 2 − 3 = −1.'
  right: Three bonds and no lone pair is +1. Three bonds and one lone pair is −1.
tips:
- 'Neutral atoms and their usual bonds: C 4, N 3, O 2, a halogen 1.'
- The formal charges of all the atoms add up to the charge of the molecule or ion.
```

```quarry-refresh
id: organic-chemistry/structure-bonding-and-acids/refresh/pka-and-logarithmic-acidity
title: Logarithms and pKa
plain: 'A logarithm to the base 10, written log₁₀, answers one question: 10 to what power gives this number? log₁₀ 1,000 = 3, because 10³ = 1,000. The constant Ka measures how far an acid gives up its proton in water, and for most acids it is a very small number, such as 0.000016. So chemists quote the power instead, with its sign changed: pKa = −log₁₀ Ka.'
why: 'Small numbers have negative powers of ten, so the minus sign makes the usual pKa a positive number. It also turns the order around: a larger Ka, which is a stronger acid, has a smaller pKa.'
steps:
- 'The problem: an acid has Ka = 0.000016. Find its pKa.'
- 'Write it as a power of ten: 0.000016 = 1.6 × 10^{−5}.'
- 'The logarithm of a product is the sum of the logarithms: log₁₀ 1.6 + log₁₀ 10^{−5}.'
- log₁₀ 1.6 is about 0.2, and log₁₀ 10^{−5} = −5, so the sum is about −4.8.
- 'Change the sign: pKa is about 4.8.'
- 'Check: Ka lies between 10^{−5} and 10^{−4}, so pKa has to lie between 4 and 5, and it does.'
tryit:
- id: organic-chemistry/structure-bonding-and-acids/refresh/pka-and-logarithmic-acidity/try/pka-from-a-power-of-ten
  q: The Ka of an acid is ten to the power of minus ten. What is its pKa?
  a: "10, because −log₁₀ 10^{−10} = 10."
- id: organic-chemistry/structure-bonding-and-acids/refresh/pka-and-logarithmic-acidity/try/how-many-times-larger
  q: One acid has pKa 3 and another has pKa 5. How many times larger is the first acid's Ka?
  a: "100 times, because 10^{−3} ÷ 10^{−5} = 10²."
visual:
  kind: value_rows
  params:
    headings:
    - Ka
    - pKa
    rows:
    - - "0.01"
      - "2"
    - - "0.0001"
      - "4"
    - - "0.000001"
      - "6"
    focus: []
  caption: Each time Ka becomes 100 times smaller, pKa goes up by 2.
counter:
- wrong: An acid with pKa 8 is twice as weak as an acid with pKa 4.
  why: pKa counts powers of ten, so a gap of 4 is a factor of 10^{4}.
  right: Its Ka is 10,000 times smaller.
tips:
- Smaller pKa, stronger acid.
- Some very strong acids have a negative pKa, which means a Ka greater than 1.
```

## Vocabulary

```quarry-vocab
- id: organic-chemistry/structure-bonding-and-acids/term/skeletal-structure
  term: skeletal structure
  plain: A drawing of a molecule in which carbons are unlabeled corners and line ends, the hydrogens on carbon are left out, and every other atom is written.
  like: A road map that names only the places where you might stop.
  example: Ethanol, CH₃CH₂OH, is a line end, a corner and the letters OH.
  visual:
    kind: smiles
    params:
      smiles: CCO
      formula: C2H6O
      name: Ethanol
    caption: One line end, one corner, and OH.
- id: organic-chemistry/structure-bonding-and-acids/term/heteroatom
  term: heteroatom
  pronunciation: HET-er-oh-at-um
  plain: Any atom in an organic molecule other than carbon or hydrogen.
  like: The names printed on a map of plain lines.
  example: Chloroethane, CH₃CH₂Cl, has one heteroatom, Cl.
  visual:
    kind: smiles
    params:
      smiles: CCCl
      formula: C2H5Cl
      name: Chloroethane
    caption: The Cl is the only heteroatom, so it is the only letter drawn.
- id: organic-chemistry/structure-bonding-and-acids/term/functional-group
  term: functional group
  plain: An atom, or a set of atoms and bonds, that reacts in much the same way in every molecule that holds it.
  like: A plug that fits the same socket on any machine.
  example: 'In ethyl acetate the group is a C=O with an O beside it that leads on to a carbon chain: an ester.'
  visual:
    kind: smiles
    params:
      smiles: CC(=O)OCC
      formula: C4H8O2
      name: Ethyl acetate
    caption: Ethyl acetate holds one functional group, an ester.
- id: organic-chemistry/structure-bonding-and-acids/term/carbonyl
  term: carbonyl
  pronunciation: KAR-buh-nil
  plain: 'The piece C=O: a carbon joined to an oxygen by a double bond. The two other neighbors of the carbon decide which functional group it belongs to.'
  like: A door whose use depends on the rooms beside it.
  example: Propanone, CH₃COCH₃, is a carbonyl with a carbon on each side, a ketone.
  visual:
    kind: smiles
    params:
      smiles: CC(=O)C
      formula: C3H6O
      name: Propanone (acetone)
    caption: 'A C=O between two carbons: a ketone.'
- id: organic-chemistry/structure-bonding-and-acids/term/hybrid-orbital
  term: hybrid orbital
  plain: 'An orbital made by mixing an atom''s s orbital with one, two or three of its p orbitals: sp, sp² or sp³. It points one way from the atom, and there it makes a bond or holds a lone pair.'
  like: Paints mixed so that the new color fits the wall.
  example: The carbon of methane, CH₄, has four sp³ orbitals, 109.5° apart.
  visual:
    kind: value_rows
    params:
      headings:
      - Mixed
      - Hybrids
      rows:
      - - "1 s + 3 p"
        - "4 of sp³"
      - - "1 s + 2 p"
        - "3 of sp²"
      - - "1 s + 1 p"
        - "2 of sp"
      focus: []
    caption: As many hybrids come out as orbitals went in.
- id: organic-chemistry/structure-bonding-and-acids/term/sigma-bond
  term: sigma bond
  plain: The bond between two atoms made by orbitals that point straight at each other. Every pair of bonded atoms has one. It is written σ.
  like: Two hands that meet in a handshake.
  example: 'Ethane, CH₃−CH₃, has seven σ bonds: one C−C and six C−H.'
  visual:
    kind: value_rows
    params:
      headings:
      - Bond
      - σ
      - π
      rows:
      - - Single
        - "1"
        - "0"
      - - Double
        - "1"
        - "1"
      - - Triple
        - "1"
        - "2"
      focus: []
    caption: Every bond, single, double or triple, has exactly one σ bond.
- id: organic-chemistry/structure-bonding-and-acids/term/pi-bond
  term: pi bond
  plain: The bond made by two p orbitals that stand side by side on neighboring atoms. A double bond has one and a triple bond has two. It is written π.
  like: Two people walking side by side with their shoulders touching.
  example: Ethene, CH₂=CH₂, has one π bond.
  visual:
    kind: smiles
    params:
      smiles: C=C
      formula: C2H4
      name: Ethene
    caption: A C=C is one σ bond and one π bond.
- id: organic-chemistry/structure-bonding-and-acids/term/curved-arrow
  term: curved arrow
  plain: An arrow that shows an electron pair moving. Its tail starts at the pair, and its head points to where the pair goes.
  like: An arrow on a map that shows where the traffic goes.
  example: An arrow from a lone pair on N to an H shows the N taking the proton.
  visual:
    kind: value_rows
    params:
      headings:
      - Part
      - Marks
      rows:
      - - Tail
        - the pair
      - - Head
        - its new place
      focus: []
    caption: Tail at the pair, head at its new place.
- id: organic-chemistry/structure-bonding-and-acids/term/resonance-structure
  term: resonance structure
  plain: One of two or more drawings of the same molecule that differ only in where the lone pairs and the π bonds are.
  like: One photograph of a statue, taken from one side.
  example: CH₂=CH−CH₂⁺ and ⁺CH₂−CH=CH₂ are resonance structures of one ion.
  visual:
    kind: smiles
    params:
      smiles: C=C[CH2+].[CH2+]C=C
    caption: 'The same three carbons twice: the double bond and the + charge have traded ends.'
- id: organic-chemistry/structure-bonding-and-acids/term/resonance-hybrid
  term: resonance hybrid
  plain: The one real structure of a molecule that no single drawing describes. It is a blend of its resonance structures, and it is most like the best of them.
  like: The statue itself, not any one photograph of it.
  example: In the acetate ion, the two oxygens share the −1 charge equally.
  visual:
    kind: smiles
    params:
      smiles: CC(=O)[O-].CC([O-])=O
      name: Acetate ion, drawn twice
    caption: The real ion is halfway between these two drawings.
- id: organic-chemistry/structure-bonding-and-acids/term/conjugation
  term: conjugation
  plain: The overlap of p orbitals that stand side by side on three or more atoms in a row, which lets electrons spread along the whole row.
  like: A bucket line in which every person can reach the next.
  example: The four carbons of buta-1,3-diene, CH₂=CH−CH=CH₂, are conjugated.
  aliases:
  - conjugated
  visual:
    kind: smiles
    params:
      smiles: C=CC=C
      formula: C4H6
      name: Buta-1,3-diene
    caption: 'Double, single, double: four p orbitals in a row.'
- id: organic-chemistry/structure-bonding-and-acids/term/pka
  term: pKa
  plain: 'A number that says how tightly an acid holds its proton: pKa = −log₁₀ Ka. The lower it is, the stronger the acid.'
  like: 'The strength of a grip: the higher the number, the harder it is to open.'
  example: Phenol, pKa 10, is a stronger acid than ethanol, pKa 16.
  visual:
    kind: value_rows
    params:
      headings:
      - Acid
      - pKa
      rows:
      - - Phenol
        - "10"
      - - Ethanol
        - "16"
      focus:
      - 1
    caption: The lower number, 10, belongs to the stronger acid.
- id: organic-chemistry/structure-bonding-and-acids/term/conjugate-base
  term: conjugate base
  plain: What is left of an acid after it has given up its proton. It keeps the pair of electrons that held the proton.
  like: The hand that stays open after it lets go of a coin.
  example: The conjugate base of CH₃CO₂H is CH₃CO₂⁻.
  visual:
    kind: value_rows
    params:
      headings:
      - Acid
      - Conj. base
      rows:
      - - CH₃CO₂H
        - CH₃CO₂⁻
      - - NH₄⁺
        - NH₃
      - - H₂O
        - HO⁻
      focus: []
    caption: 'Take one H⁺ from the acid: the charge goes down by 1.'
- id: organic-chemistry/structure-bonding-and-acids/term/induction
  term: induction
  plain: The pull of electronegative atoms on nearby electrons through the σ bonds. It grows with the number of such atoms and fades with distance.
  like: A friend who takes some of the weight of your bag.
  example: One Cl on the carbon beside the CO₂H group lowers the pKa of acetic acid from 4.8 to 2.9.
  visual:
    kind: value_rows
    params:
      headings:
      - Cl atoms
      - pKa
      rows:
      - - "0"
        - "4.8"
      - - "1"
        - "2.9"
      - - "2"
        - "1.3"
      - - "3"
        - "0.7"
      focus: []
    caption: Acetic acid with 0, 1, 2 or 3 of the H on its CH₃ traded for Cl.
- id: organic-chemistry/structure-bonding-and-acids/term/nucleophile
  term: nucleophile
  pronunciation: NOO-klee-oh-file
  plain: A molecule or ion that gives an electron pair, a lone pair or a π bond, to form a new bond to an atom short of electrons.
  like: The full cup, from which the pouring starts.
  example: The N of methylamine, CH₃NH₂, is a nucleophile through its lone pair.
  visual:
    kind: smiles
    params:
      smiles: CN
      formula: CH5N
      name: Methylamine
    caption: The lone pair on N is not drawn. It is the pair that N can give.
- id: organic-chemistry/structure-bonding-and-acids/term/electrophile
  term: electrophile
  pronunciation: ee-LEK-troh-file
  plain: A molecule or ion with an atom that is short of electrons, marked + or δ+, which takes an electron pair from a nucleophile.
  like: The empty cup, into which the pair is poured.
  example: The carbon of the C=O in methanal, CH₂=O, is δ+, so methanal is an electrophile.
  visual:
    kind: smiles
    params:
      smiles: C=O
      formula: CH2O
      name: Methanal
    caption: The O draws the shared electrons toward itself and leaves the carbon δ+.
- id: organic-chemistry/structure-bonding-and-acids/term/leaving-group
  term: leaving group
  plain: An atom or group that goes away from a molecule with the electron pair of the bond that held it.
  like: A guest who leaves and takes the shared umbrella along.
  example: When (CH₃)₃C−Br becomes (CH₃)₃C⁺ and Br⁻, the leaving group is Br⁻.
  visual:
    kind: smiles
    params:
      smiles: CC(C)(C)Br
      formula: C4H9Br
    caption: The C−Br bond breaks, and Br⁻ takes both of its electrons.
```
