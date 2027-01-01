---
id: "224e13c8-21f0-5607-b15e-bb8211fc9faa"
slug: sets-operations-and-power-sets
title: Sets, operations, and power sets
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/sets-functions-and-relations/sets-operations-and-power-sets
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Sets, operations, and power sets

## In plain words

Think of a **set** as an unordered collection of distinct items, like a club's member roll where sorting names differently or listing the same name twice does not change who belongs. You can write a set in **roster notation** by listing its members inside braces, like {2, 4, 6}, or in **set-builder notation** by stating a membership rule, like {x ∈ ℤ : x is even and 1 ≤ x ≤ 6}, writing x ∈ A when x belongs to A, and writing |A| for the number of elements in a finite set A (so |{2, 4, 6}| = 3). Sets combine by pooling all members (**union**, A ∪ B), keeping shared members (**intersection**, A ∩ B), removing one set from another (**difference**, A ∖ B), or taking everything outside a set inside a universe (**complement**, A'). Two higher constructions collect every subset of A into the **power set** P(A) and every ordered pair from A and B into the **Cartesian product** A × B.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Power set size |P(A)| = 2^n
    data:
      values:
      - "n": "0"
        subsets: 1
      - "n": "1"
        subsets: 2
      - "n": "2"
        subsets: 4
      - "n": "3"
        subsets: 8
      - "n": "4"
        subsets: 16
      - "n": "5"
        subsets: 32
    mark: bar
    encoding:
      x:
        field: "n"
        type: nominal
        title: Elements |A|
      "y":
        field: subsets
        type: quantitative
        title: Subsets |P(A)|
caption: Adding one element to A doubles the power set because every existing subset can either include or omit it.
```

![Power set size |P(A)| = 2^n. Subsets |P(A)| by Elements |A|. 1 at 0, 2 at 1, 4 at 2, 8 at 3, 16 at 4 and 32 at 5.](./assets/diagrams/sets-operations-and-power-sets-picture-1.svg)

## Why it works

Every object in discrete mathematics (languages, graphs, databases, relations, and probability sample spaces) is built out of sets. Mastering membership proofs, power sets, and Cartesian products lets you reason cleanly about collections and translate logical laws directly into set identities.

## The rule

Set A is a subset of B (written A ⊆ B) iff ∀x (x ∈ A → x ∈ B); A = B iff A ⊆ B and B ⊆ A. For finite sets, |P(A)| = 2^{|A|} and |A × B| = |A| · |B|.

## How to do it

1. Distinguish element membership (x ∈ A) from subset inclusion (every element of S is in A), especially inside power sets.
2. Unpack compound set expressions by applying the table's membership tests layer by layer to an arbitrary element x (for example, x ∈ A ∩ (B ∖ C) unpacks first to x ∈ A ∧ x ∈ B ∖ C, then to x ∈ A ∧ x ∈ B ∧ x ∉ C).
3. Prove set equality A = B by double inclusion: first assume x ∈ A and deduce x ∈ B, then assume x ∈ B and deduce x ∈ A.
4. List every subset of a finite set systematically by size (0 elements, 1 element, ..., n elements) to verify P(A) has 2^{n} members.
5. Form A × B by pairing each element of A with every element of B in ordered pairs (a, b), remembering that A × B ≠ B × A whenever A and B are both nonempty and A ≠ B (if either set is ∅, both products equal ∅).

## Table

```quarry-table
head:
- Operation
- Notation
- Membership test
- Example (U = {1,2,3,4}, A = {1,2}, B = {2,3})
rows:
- - Union
  - A ∪ B
  - x ∈ A ∨ x ∈ B
  - '{1, 2, 3}'
- - Intersection
  - A ∩ B
  - x ∈ A ∧ x ∈ B
  - '{2}'
- - Difference
  - A ∖ B
  - x ∈ A ∧ x ∉ B
  - '{1}'
- - Complement
  - A'
  - x ∈ U ∧ x ∉ A
  - '{3, 4}'
- - Power set
  - P(A)
  - S is a subset of A
  - '{∅, {1}, {2}, {1, 2}}'
- - Cartesian product
  - A × B
  - (a, b) with a ∈ A, b ∈ B
  - '{(1,2), (1,3), (2,2), (2,3)}'
```

## Worked example

```quarry-example
id: discrete-mathematics/sets-functions-and-relations/sets-operations-and-power-sets/example
title: Proving De Morgan's set law by element chasing
q: Prove that for any subsets A and B of a universal set U, (A ∪ B)' = A' ∩ B'.
steps:
- do: Let x ∈ U be arbitrary. By definition of complement, x ∈ (A ∪ B)' ⇔ x ∉ (A ∪ B).
  because: An element sits in the complement iff it does not sit in the set.
- do: 'Unpack union: x ∉ (A ∪ B) ⇔ ~(x ∈ A ∨ x ∈ B).'
  because: Membership in A ∪ B means x ∈ A or x ∈ B.
- do: 'Apply propositional De Morgan''s law: ~(x ∈ A ∨ x ∈ B) ⇔ (x ∉ A) ∧ (x ∉ B).'
  because: Negating a disjunction produces the conjunction of negations.
- do: 'Apply the definition of complement to each conjunct and repack intersection: for arbitrary x ∈ U, (x ∉ A) ∧ (x ∉ B) ⇔ (x ∈ A'') ∧ (x ∈ B'') ⇔ x ∈ A'' ∩ B''. Since every step is ⇔ for arbitrary x ∈ U, (A ∪ B)'' = A'' ∩ B''.'
  because: Within U, x ∉ A is equivalent to x ∈ A' and x ∉ B is equivalent to x ∈ B', so both sides contain the exact same elements of U.
a: (A ∪ B)' = A' ∩ B'
check: 'Check all four membership combinations for an arbitrary x ∈ U: x ∈ (A ∪ B)'' holds only when x ∉ A and x ∉ B, which is also the only case where x ∈ A'' and x ∈ B'' both hold (so x ∈ A'' ∩ B''); in the other three cases (x in A only, B only, or both), x belongs to neither set, verifying both inclusions.'
```

## The trap

Confusing ∈ (is an element of) with being a subset, or thinking P(∅) = ∅ instead of {∅}. Because ∅ is a subset of every set, |P(∅)| = 2⁰ = 1.

## Other ways to see it

```quarry-ways
- label: As logical mirrors of connectives
  text: 'Every propositional equivalence translates straight into a set identity: De Morgan''s law ~(p ∨ q) ⇔ ~p ∧ ~q becomes (A ∪ B)'' = A'' ∩ B'', and distribution p ∧ (q ∨ r) ⇔ (p ∧ q) ∨ (p ∧ r) becomes A ∩ (B ∪ C) = (A ∩ B) ∪ (A ∩ C).'
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart LR
          O1["Logic: OR / AND / NOT"] --> S1["Sets: Union / Intersect / Comp"]
          O2["For all x in U: x in A => x in B"] --> S2["Subset: A ⊆ B"]
          O3["For all x in U: x in A <=> x in B"] --> S3["Set Equality: A = B"]
      title: Logic-to-sets dictionary
    caption: Boolean connectives match set operations pointwise, while universally quantified implication and equivalence over x ∈ U define subset inclusion (A ⊆ B) and set equality (A = B).
- label: As bit-vector encodings
  text: In computer science, any subset of a fixed n-element universe U is stored as an n-bit string where bit i is 1 iff element i belongs to the subset. Union becomes bitwise OR, intersection becomes bitwise AND, and |P(U)| equals the 2^{n} bit strings.
- label: As distinguishing ∅ from {∅}
  text: The empty set ∅ is an empty box containing 0 elements (|∅| = 0). By contrast, {∅} is a box containing one empty box inside it, so |{∅}| = 1 and P(∅) = {∅}.
```

## Ways to say and write it

```quarry-forms
words: 'Keep two concrete contrasts in mind: ordered pairs track position so (1, 2) ≠ (2, 1) even though {1, 2} = {2, 1}, and while {1} × {2} ≠ {2} × {1}, pairing any set with ∅ collapses both products to ∅.'
sentence: 'The empty set behaves differently under each operation: A ∪ ∅ = A and A ∩ ∅ = ∅, yet P(∅) = {∅} has size 1 while A × ∅ = ∅ has size 0.'
math:
- (A ∪ B)' = A' ∩ B'
- (A ∩ B)' = A' ∪ B'
- '|P(A)| = 2^{|A|}, |A × B| = |A| · |B|'
analogy: An element x ∈ A is a single item chosen from a shelf, whereas a subset S ⊆ A is a tray holding zero or more items selected from that same shelf.
```

## Strategy

```quarry-strategy
title: Proving a set identity by double inclusion
steps:
- 'Direction 1 (LHS ⊆ RHS): write ''Let x ∈ LHS'', unpack set operations into logic (∧, ∨, ~), and apply propositional laws (De Morgan, distributive, associative) to deduce x ∈ RHS.'
- 'Direction 2 (RHS ⊆ LHS): write ''Let x ∈ RHS'' and reason back to x ∈ LHS (or verify that every logical step in Direction 1 is reversible).'
- Audit each line so every logical connective (∧, ∨, ~) matches the exact definition of ∩, ∪, ∖, or complement.
- Conclude LHS = RHS once both inclusions LHS ⊆ RHS and RHS ⊆ LHS are established.
flow:
- ask: Is every logical transformation step strictly reversible (⇔)?
  "yes": You can write one clean chain of ⇔ equivalences, proving both inclusions simultaneously.
  "no": Write the two inclusion directions (LHS inside RHS, then RHS inside LHS) separately.
```

## Common mistakes

```quarry-counter
- wrong: Because a ∈ {a, b}, we also have {a} ∈ {a, b} and a ⊆ {a, b}.
  why: Membership (∈) checks whether an object appears directly as a top-level item of the set, whereas subset inclusion (⊆) compares two sets by checking every member of the left set lies in the right set.
  right: Write a ∈ {a, b} (element membership) and {a} ⊆ {a, b} (subset inclusion); {a} ∈ P({a, b}) holds in the power set.
```

## Tips

- Always declare the universal set U before writing a complement A', because A' = U ∖ A changes whenever U changes; in proofs, rewriting A ∖ B as A ∩ B' often turns set-difference identities into routine De Morgan or distributive steps.
- Check set identities on small finite examples like A = {1, 2}, B = {2, 3} before writing a general proof.

## Reminders

```quarry-remind
- skill: Propositional logic and truth tables
  text: Set union, intersection, and complement mirror logical OR, AND, and NOT, giving identical De Morgan and distributive laws.
```

## Practice ladder

```quarry-ladder
- id: discrete-mathematics/sets-functions-and-relations/sets-operations-and-power-sets/ladder/power-set-of-three-elements
  title: Listing a power set completely
  q: Write P({a, b, c}) and verify its cardinality.
  steps:
  - do: 'Group subsets by size: size 0 gives ∅; size 1 gives {a}, {b}, {c}; size 2 gives {a, b}, {a, c}, {b, c}; size 3 gives {a, b, c}.'
    because: Grouping subsets by size (0, 1, 2, 3) breaks the search into small disjoint buckets of combinations so each size class can be enumerated systematically.
  - do: 'Count the entries: 1 + 3 + 3 + 1 = 8 = 2³.'
    because: The four size groups (sizes 0, 1, 2, 3) are pairwise disjoint and together hold every subset of {a, b, c}, so their counts add directly to 8 = 2³.
  a: '{∅, {a}, {b}, {c}, {a, b}, {a, c}, {b, c}, {a, b, c}} (size 8)'
  check: 'Verify the list directly: every entry uses only elements of {a, b, c} (all 8 are subsets), and matching (a, b, c) to 3-bit include/exclude patterns gives 000 = ∅, 100 = {a}, 010 = {b}, 001 = {c}, 110 = {a, b}, 101 = {a, c}, 011 = {b, c}, and 111 = {a, b, c}, covering all 2³ = 8 distinct patterns.'
- id: discrete-mathematics/sets-functions-and-relations/sets-operations-and-power-sets/ladder/element-vs-subset-check
  title: Distinguishing ∈ from subset on nested sets
  q: Let S = {1, {2}, 3}. Decide whether (a) {2} ∈ S, (b) 2 ∈ S, and (c) {{2}} is a subset of S.
  steps:
  - do: 'Inspect the three direct members of S: 1, {2}, and 3. Thus {2} ∈ S is True, while 2 ∈ S is False.'
    because: The second member of S is the set {2}, not the bare number 2.
  - do: 'Check {{2}}: its only element is {2}, which is a member of S, so {{2}} is a subset of S (True).'
    because: A set T is a subset of S whenever every member of T belongs to S (a condition that ∅ also satisfies vacuously, and {{2}} satisfies because {2} ∈ S).
  a: (a) True; (b) False; (c) True
  check: 'Write the direct-member roster of S as [1, {2}, 3]: scanning the three slots tests membership directly ({2} appears in slot 2, so (a) is True; 2 appears in no slot, so (b) is False), while expanding the universal subset test ∀x (x ∈ {{2}} → x ∈ S) reduces to the single condition {2} ∈ S, confirming (c) is True.'
- id: discrete-mathematics/sets-functions-and-relations/sets-operations-and-power-sets/ladder/cartesian-product-distributes-over-union
  title: Cartesian product over union
  q: Compute {0, 1} × ({a} ∪ {b, c}) and verify it equals ({0, 1} × {a}) ∪ ({0, 1} × {b, c}).
  steps:
  - do: Compute {a} ∪ {b, c} = {a, b, c}, then take {0, 1} × {a, b, c} = {(0,a), (0,b), (0,c), (1,a), (1,b), (1,c)}.
    because: "2 elements paired with 3 elements yield 6 ordered pairs."
  - do: Compute ({0, 1} × {a}) ∪ ({0, 1} × {b, c}) = {(0,a), (1,a)} ∪ {(0,b), (0,c), (1,b), (1,c)}, giving the exact same 6 ordered pairs.
    because: Taking {0, 1} × {a} pairs each bit with a, taking {0, 1} × {b, c} pairs each bit with b and c, and taking their union collects the exact same six ordered pairs.
  a: '{(0, a), (0, b), (0, c), (1, a), (1, b), (1, c)}'
  check: 'Comparing both lists element by element confirms they contain the exact same six ordered pairs: (0, a), (0, b), (0, c), (1, a), (1, b), and (1, c) (with sizes 2 · 3 = 6 = 2 · 1 + 2 · 2).'
```

## Flash cards

```quarry-flash
- id: discrete-mathematics/sets-functions-and-relations/sets-operations-and-power-sets/flash/cardinality-of-power-set
  q: If |A| = 5, how many elements does the power set P(A) have?
  a: "2⁵ = 32 subsets."
- id: discrete-mathematics/sets-functions-and-relations/sets-operations-and-power-sets/flash/power-set-of-empty-set
  q: What is P(∅) and what is its size?
  a: P(∅) = {∅}, with size 2⁰ = 1.
- id: discrete-mathematics/sets-functions-and-relations/sets-operations-and-power-sets/flash/cartesian-product-size
  q: If |A| = 4 and |B| = 7, what is |A × B|?
  a: "4 · 7 = 28 ordered pairs."
- id: discrete-mathematics/sets-functions-and-relations/sets-operations-and-power-sets/flash/set
  q: set
  a: an unordered collection of distinct elements determined solely by its members (often described by roster or set-builder notation, with membership written x ∈ A).
```
