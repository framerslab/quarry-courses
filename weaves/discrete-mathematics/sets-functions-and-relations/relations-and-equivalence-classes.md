---
id: e5493c2a-9b1a-5ad3-ae80-f3491f3b0fbc
slug: relations-and-equivalence-classes
title: Relations and equivalence classes
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/sets-functions-and-relations/relations-and-equivalence-classes
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Relations and equivalence classes

## In plain words

Sorting playing cards by suit or tracking who precedes whom in a queue both describe structured links between elements. In general, a **binary relation** from set A to set B is any subset of A × B; when A = B, a **binary relation** R on A is a subset of A × A, written a R b when (a, b) ∈ R. Relations on a set are classified by four properties: **reflexivity**, **symmetry**, **antisymmetry**, and **transitivity**. An **equivalence relation** satisfies reflexivity, symmetry, and transitivity, which automatically partitions A into disjoint **equivalence classes** [a] = {x ∈ A : x R a}.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart LR
      A[1] --> A
      B[3] --> B
      A --> B
      B --> A
      C[2] --> C
      D[4] --> D
      C --> D
      D --> C
  title: Parity equivalence on {1, 2, 3, 4}
caption: Including all four reflexive self-loops (1 → 1, 2 → 2, 3 → 3, 4 → 4) alongside two-way same-parity links splits {1, 2, 3, 4} into odds {1, 3} and evens {2, 4}.
```

![Parity equivalence on {1, 2, 3, 4}. 1 leads to 3. 1 leads back to itself. 3 leads to 1. 3 leads back to itself. 2 leads to 4. 2 leads back to itself. 4 leads to 2. 4 leads back to itself.](./assets/diagrams/relations-and-equivalence-classes-picture-1.svg)

## Why it works

Equivalence relations formalize 'same for our purpose' across mathematics and computing: fractions [[1|2]] and [[2|4]] represent the same rational number, integers with the same remainder modulo m behave identically in modular arithmetic, and equivalent states collapse to minimize finite automata.

## The rule

A relation R on A is an equivalence relation iff it is reflexive (∀a, aRa), symmetric (aRb → bRa), and transitive (aRb ∧ bRc → aRc). Two equivalence classes [a] and [b] are either identical (when aRb) or completely disjoint.

## How to do it

1. For a relation R on a finite underlying set A = {a₁, ..., aₙ}, represent R as a directed graph (vertices in A with arrow a → b when (a, b) ∈ R) or an n × n 0/1 adjacency matrix M (one row and column per element of A, setting Mᵢⱼ = 1 when (aᵢ, aⱼ) ∈ R and Mᵢⱼ = 0 otherwise) and apply the reference checks in the table below.
2. To prove a property on an infinite set, pick arbitrary domain elements (such as a ∈ A for reflexivity, or a, b ∈ A with a R b for symmetry) and deduce the required relation directly from the rule defining R.
3. To disprove a property, supply one concrete counterexample (such as one missing (a, a) for reflexivity, one one-way pair (a, b) for symmetry, or one chain a R b and b R c with ~(a R c) for transitivity).
4. Test antisymmetry independently of symmetry by checking whether any two distinct elements a ≠ b satisfy both a R b and b R a (equality satisfies both symmetry and antisymmetry).
5. Once reflexivity, symmetry, and transitivity all hold, group elements into equivalence classes [a] = {x ∈ A : x R a} and confirm the distinct classes are nonempty, pairwise disjoint, and cover all of A.

## Table

```quarry-table
head:
- Property
- Formal condition
- Matrix signature
- Digraph signature
rows:
- - Reflexive
  - ∀a ∈ A, (a, a) ∈ R
  - All 1s on main diagonal
  - Self-loop on every vertex
- - Symmetric
  - (a, b) ∈ R → (b, a) ∈ R
  - Mᵢⱼ = Mⱼᵢ (symmetric matrix)
  - Every edge between distinct nodes is two-way
- - Antisymmetric
  - (a, b) ∈ R ∧ (b, a) ∈ R → a = b
  - Never Mᵢⱼ = Mⱼᵢ = 1 for i ≠ j
  - No two-way edges between distinct vertices
- - Transitive
  - (a, b) ∈ R ∧ (b, c) ∈ R → (a, c) ∈ R
  - If Mᵢⱼ = 1 and Mⱼₖ = 1 then Mᵢₖ = 1
  - Every directed two-step walk a → b → c requires an edge a → c, including when a = c
```

## Worked example

```quarry-example
id: discrete-mathematics/sets-functions-and-relations/relations-and-equivalence-classes/example
title: Proving congruence modulo 4 is an equivalence relation
q: Using divisibility (where 4 ∣ n means n = 4k for some integer k) and the division fact that every integer writes uniquely as 4q + r with q ∈ ℤ and remainder r ∈ {0, 1, 2, 3}, define a R b on ℤ by 4 ∣ (a − b). Prove R is an equivalence relation and list its distinct equivalence classes.
steps:
- do: 'Reflexive: for any a ∈ ℤ, a − a = 0 = 4 · 0, so 4 ∣ (a − a) and a R a.'
  because: Zero is divisible by every nonzero integer.
- do: 'Symmetric: if a R b, then a − b = 4k for some k ∈ ℤ. Negating gives b − a = 4(−k), so b R a.'
  because: −k is an integer whenever k is an integer.
- do: 'Transitive: if a R b and b R c, write a − b = 4k and b − c = 4m. Adding gives a − c = 4(k + m), so a R c.'
  because: The middle term b cancels cleanly and k + m ∈ ℤ.
- do: 'List the four distinct classes by remainder mod 4: [0] = {..., −4, 0, 4, 8, ...}, [1] = {..., −3, 1, 5, 9, ...}, [2] = {..., −2, 2, 6, 10, ...}, and [3] = {..., −1, 3, 7, 11, ...}.'
  because: Write a = 4q + r and b = 4p + s with r, s ∈ {0, 1, 2, 3}; then a − b = 4(q − p) + (r − s) is divisible by 4 iff 4 ∣ (r − s), which forces r = s because −3 ≤ r − s ≤ 3. Thus the equivalence classes match the four remainder classes.
a: 'R is an equivalence relation with 4 classes: [0], [1], [2], and [3].'
check: By the division algorithm, every integer writes uniquely as 4q + r with r ∈ {0, 1, 2, 3}, and 4 ∣ (a − b) holds iff a and b leave the same remainder r (for example, 13 = 4 · 3 + 1 and 5 = 4 · 1 + 1 give 13 − 5 = 8 = 4 · 2), confirming [0], [1], [2], [3] partition ℤ.
```

## The trap

Assuming 'antisymmetric' means 'not symmetric' (equality satisfies both), or treating a reflexive and symmetric 'closeness' relation as an equivalence relation without verifying transitivity.

## Other ways to see it

```quarry-ways
- label: As a 0/1 relation matrix
  text: 'Reading the 0/1 matrix for parity on {1, 2, 3} row by row identifies the equivalence classes directly: rows 1 and 3 carry the identical pattern [1, 0, 1] (class {1, 3}) while row 2 carries [0, 1, 0] (class {2}), and whenever a two-step link exists (such as M₁₃ = 1 and M₃₁ = 1), the required direct entry (M₁₁ = 1) is already present.'
  visual:
    kind: matrix_grid
    params:
      heading: Equivalence on {1, 2, 3}
      labels:
      - "1"
      - "2"
      - "3"
      rows:
      - - 1
        - 0
        - 1
      - - 0
        - 1
        - 0
      - - 1
        - 0
        - 1
      augmented: false
    caption: Diagonal 1s show reflexivity, symmetry across the diagonal shows symmetry, and {1, 3} separates from {2}.
- label: As a relation that is neither symmetric nor antisymmetric
  text: A relation can fail both symmetry and antisymmetry at once. On {1, 2, 3}, R = {(1, 2), (2, 1), (2, 3)} is not symmetric because (2, 3) ∈ R while (3, 2) ∉ R, and it is not antisymmetric because both (1, 2) and (2, 1) lie in R with 1 ≠ 2. Together with = (both), {(1, 2), (2, 1)} (only symmetric), and ≤ (only antisymmetric), this completes all four combinations of the two properties.
```

## Ways to say and write it

```quarry-forms
words: Reflexive, symmetric, and transitive relations divide their ground set into clean, non-overlapping buckets.
sentence: Every partition of a set defines an equivalence relation ('in the same block'), and every equivalence relation defines a partition.
math:
- '[a] = {x ∈ A : x R a}'
- a R b ⇔ [a] = [b]; ~(a R b) ⇔ [a] ∩ [b] = ∅
analogy: Grouping files by file extension partitions a folder so every file sits in exactly one group.
```

## Strategy

```quarry-strategy
title: Proving R is an equivalence relation and finding its classes
steps:
- 'Prove reflexivity: let a ∈ A be arbitrary and show a R a holds.'
- 'Prove symmetry: assume a R b and derive b R a.'
- 'Prove transitivity: assume a R b and b R c and derive a R c.'
- Pick representative elements and describe each distinct equivalence class [a] so their union equals A.
flow:
- ask: Can R be written as 'f(a) = f(b)' for some function f (such as remainder mod m or string length)?
  "yes": 'Reflexivity, symmetry, and transitivity follow immediately from properties of ''='', and each class is one fiber {x : f(x) = c}.'
  "no": Check reflexivity, symmetry, and transitivity directly from the definition of R.
```

## Common mistakes

```quarry-counter
- wrong: R = {(1, 2), (2, 1)} is transitive because there is no third distinct element c.
  why: Transitivity does not require a, b, c to be distinct. From (1, 2) ∈ R and (2, 1) ∈ R, transitivity requires (1, 1) ∈ R, which is missing.
  right: Always test transitivity with c = a as well whenever (a, b) and (b, a) both belong to R.
```

## Tips

- To remember the difference between symmetric and antisymmetric: 'not symmetric' means at least one one-way arrow exists; 'antisymmetric' means zero two-way arrows between distinct nodes exist.
- Symmetry and transitivity alone do not guarantee reflexivity: if an element x ∈ A relates to nothing at all (for instance, the empty relation on a nonempty set A), symmetry and transitivity hold vacuously while (x, x) is missing, so always verify reflexivity directly.

## Reminders

```quarry-remind
- skill: Sets, operations, and power sets
  text: A binary relation on A is literally a subset of the Cartesian product A × A.
```

## Practice ladder

```quarry-ladder
- id: discrete-mathematics/sets-functions-and-relations/relations-and-equivalence-classes/ladder/testing-transitivity-counterexample
  title: Disproving transitivity with a three-element witness
  q: On ℤ, define a R b iff |a − b| ≤ 2. Which of reflexive, symmetric, and transitive hold?
  steps:
  - do: 'Reflexive: |a − a| = 0 ≤ 2 (True). Symmetric: |b − a| = |a − b| ≤ 2 (True).'
    because: Distance to self is 0 and distance is symmetric.
  - do: 'Transitive: test a = 0, b = 2, c = 4. Here |0 − 2| = 2 ≤ 2 and |2 − 4| = 2 ≤ 2, yet |0 − 4| = 4 > 2, so 0 R 4 fails.'
    because: Small steps can accumulate past the threshold 2.
  a: Reflexive and symmetric, not transitive (hence not an equivalence relation).
  check: For arbitrary a, b ∈ ℤ, |a − a| = 0 ≤ 2 verifies reflexivity and |b − a| = |a − b| verifies symmetry; meanwhile the 'within 2' neighborhoods of 0 and 4 ({−2, −1, 0, 1, 2} and {2, 3, 4, 5, 6}) share 2 while |0 − 4| = 4 > 2, confirming transitivity fails.
- id: discrete-mathematics/sets-functions-and-relations/relations-and-equivalence-classes/ladder/symmetric-and-antisymmetric-together
  title: Checking symmetric and antisymmetric simultaneously
  q: On A = {1, 2, 3}, classify R = {(1, 1), (2, 2), (3, 3)} for reflexivity, symmetry, antisymmetry, and transitivity.
  steps:
  - do: 'Reflexive: (1, 1), (2, 2), (3, 3) are all present (True). Symmetric: reversing any (a, a) yields (a, a) ∈ R (True).'
    because: Self-pairs reverse to themselves.
  - do: 'Antisymmetric: whenever (a, b) ∈ R and (b, a) ∈ R we have a = b (True). Transitive: (a, a) and (a, a) give (a, a) (True).'
    because: No distinct pair ever appears in R.
  a: Reflexive, symmetric, antisymmetric, and transitive.
  check: 'Digraph check: drawing R = {(1, 1), (2, 2), (3, 3)} puts one self-loop on each of 1, 2, 3 and zero edges between distinct vertices, so every vertex has its loop (reflexive), no one-way edge exists (symmetric), no two-way edge joins distinct vertices (antisymmetric), and every two-step walk a → a → a stays at a where the loop a → a is already present (transitive).'
- id: discrete-mathematics/sets-functions-and-relations/relations-and-equivalence-classes/ladder/rational-equivalence-pairs
  title: Equivalence relation defining rational numbers
  q: On ℤ × (ℤ ∖ {0}), define (a, b) ~ (c, d) iff ad = bc. Verify that ~ is an equivalence relation and find two pairs in [(1, 2)].
  steps:
  - do: 'Reflexivity: ab = ba gives (a, b) ~ (a, b). Symmetry: if (a, b) ~ (c, d) then ad = bc, so cb = da and (c, d) ~ (a, b).'
    because: Integer multiplication is commutative and equality is symmetric.
  - do: 'Transitivity: if (a, b) ~ (c, d) and (c, d) ~ (e, f), then ad = bc and cf = de; multiplying ad = bc by f gives adf = bcf = bde, and canceling d ≠ 0 leaves af = be, so (a, b) ~ (e, f).'
    because: Multiplying by f and canceling the nonzero integer d preserves equality.
  - do: 'Solve 1 · d = 2 · c (d = 2c, d ≠ 0): picking c = 2 gives (2, 4) and c = −3 gives (−3, −6).'
    because: Every nonzero scaled copy (k, 2k) satisfies 1(2k) = 2k and represents the rational number [[1|2]].
  a: ~ is reflexive, symmetric, and transitive; e.g., (2, 4) and (−3, −6) lie in [(1, 2)].
  check: Since b, d ≠ 0, dividing by bd gives ad = bc iff [[a|b]] = [[c|d]], so equality of rational values independently verifies reflexivity, symmetry, and transitivity; and cross-multiplying (1, 2) with (2, 4) gives 1 · 4 = 2 · 2 = 4 and with (−3, −6) gives 1(−6) = 2(−3) = −6, verifying both pairs lie in [(1, 2)].
```

## Flash cards

```quarry-flash
- id: discrete-mathematics/sets-functions-and-relations/relations-and-equivalence-classes/flash/three-properties-equivalence
  q: What three properties define an equivalence relation?
  a: Reflexive, symmetric, and transitive.
- id: discrete-mathematics/sets-functions-and-relations/relations-and-equivalence-classes/flash/equivalence-classes-overlap
  q: Can two distinct equivalence classes [a] and [b] share a single common element x?
  a: No; if x ∈ [a] ∩ [b], then by symmetry and transitivity a R b, which forces [a] = [b].
- id: discrete-mathematics/sets-functions-and-relations/relations-and-equivalence-classes/flash/antisymmetric-vs-not-symmetric
  q: Can a relation be both symmetric and antisymmetric?
  a: 'Yes: any subset of the identity relation {(a, a) : a ∈ A} is both symmetric and antisymmetric.'
```
