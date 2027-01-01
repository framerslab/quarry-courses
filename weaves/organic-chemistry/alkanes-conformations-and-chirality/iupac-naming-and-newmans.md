---
id: "5e930ce4-7330-573d-90e4-ee391da9674f"
slug: iupac-naming-and-newmans
title: Name an alkane and look down one bond
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/alkanes-conformations-and-chirality/iupac-naming-and-newmans
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Name an alkane and look down one bond

## In plain words

Two questions pin down an alkane: which carbon is joined to which, and how is the chain twisted right now? The name answers the first one. Chemists everywhere follow the rules of **IUPAC**, the International Union of Pure and Applied Chemistry: find the longest chain of carbons, and give each branch the number of the carbon it hangs from, the way a street address gives a street and a house number. A drawing answers the second. In a **Newman projection** you look straight along one carbon-carbon bond, as you would sight along a pencil. The front carbon is the point where three bonds meet, the back carbon is a circle behind it, and you see how the two sets of bonds stand.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Butane, seen down C2 to C3
    width: 242
    height: 142
    data:
      values: []
    encoding:
      x:
        field: x
        type: quantitative
        title: 'solid: front, dashed: back'
        scale:
          domain:
          - -2.9
          - 2.9
      "y":
        field: "y"
        type: quantitative
        title: 'solid: front, dashed: back'
        scale:
          domain:
          - -1.7
          - 1.7
    layer:
    - mark: line
      data:
        values:
        - x: -0.5
          "y": 0
        - x: -0.48
          "y": 0.13
        - x: -0.43
          "y": 0.25
        - x: -0.35
          "y": 0.35
        - x: -0.25
          "y": 0.43
        - x: -0.13
          "y": 0.48
        - x: 0
          "y": 0.5
        - x: 0.13
          "y": 0.48
        - x: 0.25
          "y": 0.43
        - x: 0.35
          "y": 0.35
        - x: 0.43
          "y": 0.25
        - x: 0.48
          "y": 0.13
        - x: 0.5
          "y": 0
    - mark:
        type: line
        strokeDash:
        - 5
        - 3
      data:
        values:
        - x: 0.43
          "y": 0.25
        - x: 1
          "y": 0.58
    - mark: text
      data:
        values: []
    - mark: line
      data:
        values:
        - x: -0.5
          "y": 0
        - x: -0.48
          "y": -0.13
        - x: -0.43
          "y": -0.25
        - x: -0.35
          "y": -0.35
        - x: -0.25
          "y": -0.43
        - x: -0.13
          "y": -0.48
        - x: 0
          "y": -0.5
        - x: 0.13
          "y": -0.48
        - x: 0.25
          "y": -0.43
        - x: 0.35
          "y": -0.35
        - x: 0.43
          "y": -0.25
        - x: 0.48
          "y": -0.13
        - x: 0.5
          "y": 0
    - mark:
        type: line
        strokeDash:
        - 5
        - 3
      data:
        values:
        - x: 0
          "y": -0.5
        - x: 0
          "y": -1.15
    - mark: text
      data:
        values: []
    - mark: line
      data:
        values:
        - x: 0
          "y": 0
        - x: 0
          "y": 1.15
    - mark:
        type: line
        strokeDash:
        - 5
        - 3
      data:
        values:
        - x: -0.43
          "y": 0.25
        - x: -1
          "y": 0.58
    - mark: text
      data:
        values: []
    - mark: line
      data:
        values:
        - x: 0
          "y": 0
        - x: 1
          "y": -0.57
    - mark: text
      data:
        values: []
    - mark: text
      data:
        values: []
    - mark: line
      data:
        values:
        - x: 0
          "y": 0
        - x: -1
          "y": -0.58
    - mark: text
      data:
        values:
        - x: 0
          "y": 1.22
          t: CH₃
        - x: 1.26
          "y": -0.95
          t: H
        - x: -1.26
          "y": -0.95
          t: H
        - x: 1.26
          "y": 0.5
          t: H
        - x: 0
          "y": -1.68
          t: CH₃
        - x: -1.26
          "y": 0.5
          t: H
      encoding:
        text:
          field: t
caption: 'A Newman projection of butane along the bond from carbon 2 to carbon 3. Front carbon: CH₃, H and H on solid bonds. Back carbon: CH₃, H and H on dashed bonds. The numbers on the edges only mark the grid of the drawing.'
```

![Butane, seen down C2 to C3. solid: front, dashed: back by solid: front, dashed: back. 8 lines make the drawing. Marked: CH₃, H, H, H, CH₃ and H.](./assets/diagrams/iupac-naming-and-newmans-picture-1.svg)

## Why it works

One molecule should have one name, or an index would list it twice. A branched skeleton holds many chains, but only one greatest length, so the longest chain is the natural parent. A chain can be counted from either end, so a rule must choose: the end that reaches a branch sooner. Alphabetical order is a plain convention, chosen so that two people write the same word. The name leaves the twist out on purpose. Single bonds turn all the time at room temperature, so a twist belongs to a moment and not to the substance. That is why a second kind of picture is needed.

## The rule

**Parent**: the longest continuous carbon chain. If two chains tie, take the one with more branches.
**Numbers**: count from the end that gives the lower number at the first place where the two lists differ. If both ends give the same list, the branch named first gets the lower number.
**Order**: branches alphabetically. Skip sec and tert when you sort, and di, tri and tetra where they count equal branches; count iso and cyclo.
**Rings**: under the present IUPAC rules a ring is the parent and a chain on it is a branch. Many textbooks let the part with more carbons be the parent.

## How to do it

1. Trace every path through the carbons, around corners too, and keep the longest. Its length gives the parent name.
2. Number that chain from both ends. Write the two lists of branch numbers and compare them place by place. Keep the list that is lower at the first difference.
3. Name each unbranched branch by its own carbon count, with the ending -yl. A branched one, such as isopropyl, has a name of its own. Join equal branches with di, tri or tetra, and give each its own number.
4. Write the branches in alphabetical order, then the parent. Commas go between numbers, hyphens between numbers and words.
5. For a Newman projection, pick the bond and stand at one end of it. Draw a point with three bonds for the front carbon and a circle with three bonds from its rim for the back carbon.
6. Write on each of the six bonds what that carbon holds, apart from the bond you are looking along.

## Table

```quarry-table
head:
- Carbons
- Chain
- As a branch
rows:
- - "1"
  - methane
  - methyl, CH₃
- - "2"
  - ethane
  - ethyl, CH₂CH₃
- - "3"
  - propane
  - propyl, CH₂CH₂CH₃
- - "4"
  - butane
  - butyl
- - "5"
  - pentane
  - pentyl
- - "6"
  - hexane
  - hexyl
- - "7"
  - heptane
  - heptyl
- - "8"
  - octane
  - octyl
- - "9"
  - nonane
  - nonyl
- - "10"
  - decane
  - decyl
```

## Worked example

```quarry-example
title: A parent chain that turns a corner
q: Name CH₃CH₂CH(CH₂CH₂CH₃)CH₂CH(CH₃)₂.
steps:
- do: 'Read across the row: CH₃, CH₂, CH, CH₂, CH, CH₃ is 6 carbons. Now start at the end of the CH₂CH₂CH₃ branch, pass through the third carbon and go on to the right end: 3 + 1 + 1 + 1 + 1 = 7 carbons.'
  because: The longest path wins, whether or not it is written in a straight row. Seven carbons make a heptane.
- do: The parts left over are CH₃ and CH₂CH₃. From the right end they hang on carbons 2 and 4. From the other end they hang on 4 and 6.
  because: 'Lists: 2,4 against 4,6. At the first place 2 is lower than 4, so count from the right.'
- do: 'Write ethyl before methyl: 4-ethyl-2-methylheptane.'
  because: e comes before m. The order of the words does not follow the order of the numbers.
a: "4-ethyl-2-methylheptane"
check: 'Count carbons two ways. The name: 7 + 2 + 1 = 10. The formula, group by group: 1 + 1 + 1 + 3 + 1 + 1 + 2 = 10. The branches stand at 2 and 4, lower than 4 and 6, and ethyl comes before methyl.'
visual:
  kind: smiles
  params:
    smiles: CCC(CCC)CC(C)C
    formula: C10H22
  caption: The same molecule as a bond-line drawing. The longest path has seven corners and ends, and it does not run straight.
  given: true
id: organic-chemistry/alkanes-conformations-and-chirality/iupac-naming-and-newmans/example
```

## The trap

Taking the row that is written straight for the longest chain. The paper decides how a formula is laid out; the longest path may turn a corner into what looks like a branch. Count every path that ends in a CH₃.

## Other ways to see it

```quarry-ways
- label: As a street address
  text: 'The parent chain is the street. The number is the house. The branch is who lives there. 3-Methylhexane says: on Hexane Street, at number 3, lives a methyl group. Two methyl groups at number 3 need the number twice: 3,3-dimethyl.'
- label: As a wheel seen from the end of its axle
  text: Hold a pencil so that you see only its tip. The near hand on the pencil is the front carbon, the far hand is the back carbon. Fingers of the near hand hide or show fingers of the far hand as you turn one hand. A Newman projection is that view, drawn.
```

## Common mistakes

```quarry-counter
- wrong: "3,4,10-Trimethylundecane is right, because 3 + 4 + 10 = 17 is less than 2 + 8 + 9 = 19."
  why: The rule never adds the numbers. It compares the two lists from the left and stops at the first difference.
  right: "2,8,9-Trimethylundecane, because 2 is lower than 3."
- wrong: CH₃CH(CH₂CH₃)CH₂CH₂CH₃ is 2-ethylpentane.
  why: 'The path through the ethyl group is longer: 2 + 1 + 3 = 6 carbons.'
  right: "3-Methylhexane. A 2-ethyl branch on an open chain always means that the longest path was missed."
```

## Tips

- When you have a name, draw the molecule from the name and compare. A wrong parent shows at once.
- Two branched groups keep short names of their own: (CH₃)₂CH is isopropyl, and (CH₃)₃C is tert-butyl. IUPAC now prefers propan-2-yl for isopropyl, and both names are in use.
- In a Newman projection, front bonds reach the center and back bonds stop at the rim.

## Reminders

```quarry-remind
- skill: Skeletal structures and groups
  text: In a bond-line drawing every corner and every free end is a carbon, so run a finger along each path and count corners and ends before you choose the parent chain.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: one branch'
  q: Name CH₃CH₂CH₂CH(CH₃)CH₃.
  steps:
  - do: 'The longest chain has 5 carbons: pentane.'
    because: CH₃, CH₂, CH₂, CH, CH₃. The CH₃ in parentheses is a branch.
  - do: The branch is on carbon 2 from the right and carbon 4 from the left. Use 2.
    because: "2 is lower than 4."
  a: "2-methylpentane"
  check: "5 + 1 = 6 carbons in the name, and 6 carbons in the formula. Counted from the other end the branch would be on 4, which is higher."
  id: organic-chemistry/alkanes-conformations-and-chirality/iupac-naming-and-newmans/ladder/rung-1-one-branch
- title: 'Rung 2: two branches on one carbon'
  q: Name CH₃CH₂C(CH₃)₂CH₂CH₂CH₃.
  steps:
  - do: 'The longest chain has 6 carbons: hexane.'
    because: CH₃, CH₂, C, CH₂, CH₂, CH₃.
  - do: Both CH₃ branches sit on carbon 3 from the left, or carbon 4 from the right. Use 3,3.
    because: Each branch gets its own number, even when the numbers are equal, and 3 is lower than 4.
  a: "3,3-dimethylhexane"
  check: "6 + 2 = 8 carbons in the name, and 1 + 1 + 1 + 2 + 1 + 1 + 1 = 8 in the formula. Counted from the other end the branches would be on 4 and 4."
  id: organic-chemistry/alkanes-conformations-and-chirality/iupac-naming-and-newmans/ladder/rung-2-two-branches-on-one-carbon
- title: 'Rung 3: a ring that can be numbered two ways'
  q: A cyclopentane ring carries an ethyl group on one carbon and a methyl group two carbons away. Name it.
  steps:
  - do: 'Start at either branch and go the short way round: the numbers are 1 and 3 both times.'
    because: The long way round would give 1 and 4, and 1,3 is lower than 1,4.
  - do: 'Give number 1 to ethyl: 1-ethyl-3-methylcyclopentane.'
    because: The number lists tie, so the branch that comes first in the alphabet gets the lower number.
  a: "1-ethyl-3-methylcyclopentane"
  check: Number from the methyl group and the list is again 1 and 3, but then ethyl, which is named first, holds the 3. So the first name stands.
  id: organic-chemistry/alkanes-conformations-and-chirality/iupac-naming-and-newmans/ladder/rung-3-a-ring-that-can-be-numbered-two-ways
- title: 'Rung 4: what each carbon shows in a Newman projection'
  q: Look along the bond from carbon 2 to carbon 3 of 2-methylbutane, with carbon 2 in front. Which three groups does each carbon show?
  steps:
  - do: 'Write the molecule out: CH₃CH(CH₃)CH₂CH₃. Carbon 2 is the CH, and carbon 3 is the CH₂.'
    because: Numbering from the left gives the branch its lower number, 2.
  - do: 'Front carbon 2: CH₃ (carbon 1), CH₃ (the branch) and H. Back carbon 3: CH₃ (carbon 4), H and H.'
    because: Each carbon has four bonds. One is the bond you look along, so three are left to show.
  a: |-
    Front: CH₃, CH₃, H.
    Back: CH₃, H, H.
  check: 'Add up the carbons: the two you look along, plus two CH₃ in front and one behind, make 5, as in C₅H₁₂. Hydrogens: 6 + 1 in front and 3 + 2 behind make 12.'
  id: organic-chemistry/alkanes-conformations-and-chirality/iupac-naming-and-newmans/ladder/rung-4-what-each-carbon-shows-in-a-newman-projection
```

## Flash cards

```quarry-flash
- q: Which list of branch numbers wins, 2,5,5 or 3,3,6?
  a: "2,5,5. At the first place, 2 is lower than 3, and the comparison stops there."
  id: organic-chemistry/alkanes-conformations-and-chirality/iupac-naming-and-newmans/flash/which-list-of-branch-numbers-wins
- q: In what order do tert-butyl, ethyl and dimethyl stand in a name?
  a: tert-Butyl (b), ethyl (e), dimethyl (m). The prefixes tert and di are skipped when you sort.
  id: organic-chemistry/alkanes-conformations-and-chirality/iupac-naming-and-newmans/flash/in-what-order-do-tert-butyl-ethyl
- q: In a Newman projection, how do you tell the front carbon from the back carbon?
  a: The front carbon is the point where its three bonds meet. The back carbon is the circle, and its bonds start at the rim.
  id: organic-chemistry/alkanes-conformations-and-chirality/iupac-naming-and-newmans/flash/in-a-newman-projection-how-do
```
