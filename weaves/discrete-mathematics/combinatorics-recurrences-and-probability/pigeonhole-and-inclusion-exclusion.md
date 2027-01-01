---
id: ffd20d42-8068-5ab6-a463-2fb8b1357193
slug: pigeonhole-and-inclusion-exclusion
title: Pigeonhole and inclusion-exclusion
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/combinatorics-recurrences-and-probability/pigeonhole-and-inclusion-exclusion
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Pigeonhole and inclusion-exclusion

## In plain words

Pull 3 socks from a drawer holding only 2 colors and at least two must match; count students in choir or band and anyone in both clubs gets counted twice until you subtract the overlap. The **Pigeonhole Principle** generalizes the sock drawer: placing N objects into k containers forces at least one container to hold at least ceil(N / k) objects, where the ceiling ceil(x) rounds x up to the next integer when x has a fractional part and leaves an integer x unchanged (for instance, ceil(10 / 3) = 4 and ceil(12 / 3) = 4). The **Principle of Inclusion-Exclusion (PIE)** generalizes overlapping groups: it computes the exact size of a union by alternating addition and subtraction across single sets, pairs, triples, and higher intersections.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart LR
      P1[P1] --> H1[Hole 1]
      P2[P2] --> H2[Hole 2]
      P3[P3] --> H3[Hole 3]
      P4[P4] --> H4[Hole 4]
      P5[P5] ==> H2
  title: "5 pigeons into 4 holes"
caption: With 5 objects mapped into 4 holes, at least one hole is forced to hold 2 or more objects.
```

![5 pigeons into 4 holes. P1 leads to Hole 1. P2 leads to Hole 2. P3 leads to Hole 3. P4 leads to Hole 4. P5 leads to Hole 2 (a heavy line).](./assets/diagrams/pigeonhole-and-inclusion-exclusion-picture-1.svg)

## Why it works

Hash-table collisions, lossless compression limits (no compressor can shrink every file), and loop-free routing bounds (in a network of V routers, any route taking V hops visits V + 1 router positions as objects across V distinct routers as boxes, so it must revisit some router and contain a loop, capping loop-free paths at V − 1 hops) all follow directly from the pigeonhole principle. The generalized bound ceil(N / k) holds by contradiction: because ceil(N / k) − 1 < N / k, if every one of the k boxes held at most ceil(N / k) − 1 objects, all k boxes combined could hold at most k(ceil(N / k) − 1) < N objects, leaving at least one object unplaced. Inclusion-exclusion likewise solves exact counting problems with overlapping forbidden rules, such as counting multiples, valid passwords, or derangements where no item lands in its home slot.

## The rule

Generalized Pigeonhole: N objects in k boxes ⇒ some box holds ≥ ceil(N / k) objects. Inclusion-Exclusion: |A ∪ B| = |A| + |B| − |A ∩ B|, and |A ∪ B ∪ C| = |A| + |B| + |C| − |A ∩ B| − |A ∩ C| − |B ∩ C| + |A ∩ B ∩ C|.

## How to do it

1. For Pigeonhole proofs, define clearly what counts as a 'pigeon' (objects N) and what counts as a 'hole' (equivalence classes or buckets k).
2. To guarantee at least m objects in one hole, solve ceil(N / k) ≥ m, which holds iff N ≥ k(m − 1) + 1 (the worst-case 'm − 1 per box plus 1 more' rule).
3. For Inclusion-Exclusion on 'none of conditions A, B, C hold', define the bad sets A, B, C, compute |A ∪ B ∪ C| with alternating signs, and subtract from the total universe |U|.
4. Check signs carefully: intersections of an odd number of sets carry +, and intersections of an even number of sets carry −.
5. Use PIE for derangements Dₙ (permutations with zero fixed points): Dₙ = n! · ∑_{k=0}^{n} [[(−1)^{k}|k!]].

## Table

```quarry-table
head:
- Principle
- Formula
- Key design step
rows:
- - Basic Pigeonhole
  - N > k ⇒ some hole has ≥ 2 pigeons
  - Define holes so two items in one hole satisfy the claim
- - Generalized Pigeonhole
  - For k ≥ 1 holes, some hole holds ≥ ceil(N / k); for m ≥ 1, every N ≥ k(m − 1) + 1 guarantees ≥ m in some hole (minimum k(m − 1) + 1; for m = 0, minimum is 0)
  - Fill all k holes with m − 1 items, then add 1
- - "2-Set PIE"
  - '|A ∪ B| = |A| + |B| − |A ∩ B|'
  - Subtract overlap counted twice
- - "3-Set PIE"
  - ∑_{i=1}^{3} |Aᵢ| − ∑_{1 ≤ i < j ≤ 3} |Aᵢ ∩ Aⱼ| + |A₁ ∩ A₂ ∩ A₃| (with A₁, A₂, A₃ = A, B, C)
  - Add triple intersection back after 3 − 3 = 0 net count
- - Derangements Dₙ
  - Dₙ = n! · ∑_{k=0}^{n} [[(−1)^{k}|k!]] (for n ≥ 0, giving D₀ = 1, D₁ = 0, D₂ = 1, D₃ = 2, D₄ = 9)
  - Bad set Aᵢ = permutations fixing position i
```

## Worked example

```quarry-example
id: discrete-mathematics/combinatorics-recurrences-and-probability/pigeonhole-and-inclusion-exclusion/example
title: Counting integers not divisible by 2, 3, or 5
q: How many integers in {1, 2, ..., 60} are divisible by NONE of 2, 3, or 5?
steps:
- do: 'Let A, B, C be the subsets of {1..60} divisible by 2, 3, and 5 respectively: |A| = 30, |B| = 20, |C| = 12.'
  because: For a divisor d of 60, exactly 60 / d multiples lie in 1..60.
- do: 'Compute pairwise intersections (multiples of lcm): |A ∩ B| = 60/6 = 10, |A ∩ C| = 60/10 = 6, |B ∩ C| = 60/15 = 4.'
  because: Being divisible by two coprime numbers means being divisible by their product.
- do: 'Compute triple intersection: |A ∩ B ∩ C| = 60/30 = 2. By PIE, |A ∪ B ∪ C| = (30 + 20 + 12) − (10 + 6 + 4) + 2 = 62 − 20 + 2 = 44.'
  because: 'Every integer in A ∪ B ∪ C gets net count 1: integers in exactly one set contribute 1 − 0 + 0 = 1, integers in exactly two sets contribute 2 − 1 + 0 = 1 (added twice in singles, subtracted once in their pair), and integers in all three sets contribute 3 − 3 + 1 = 1 (restored by adding the triple intersection).'
- do: 'Subtract from 60: 60 − 44 = 16 integers divisible by none of 2, 3, or 5.'
  because: The set {1, ..., 60} partitions into the 44 integers divisible by at least one of 2, 3, or 5 and its complement of 60 − 44 = 16 integers divisible by none of them.
a: "16 integers."
check: 'Direct listing of integers in {1..60} divisible by none of 2, 3, or 5: 1, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 49, 53, 59, confirming 16 integers.'
```

## The trap

Computing k · m instead of k(m − 1) + 1 for worst-case pigeonhole draws, or forgetting to flip the sign back to PLUS for the triple intersection in 3-set PIE.

## Other ways to see it

```quarry-ways
- label: As tracking net counts in 3-set PIE
  text: For an element belonging to k ≥ 1 of the sets in m-set PIE, alternating intersections give net count C(k, 1) − C(k, 2) + ... + (−1)^{k − 1} C(k, k) = 1 − (1 − 1)^{k} = 1; the table below displays the 3-set cases (k = 1, 2, 3) side by side.
  visual:
    kind: value_rows
    params:
      headings:
      - Region
      - Sum − Pairs
      - Net after +ABC
      rows:
      - - Only in A
        - "1 − 0 = 1"
        - "1"
      - - In A and B only
        - "2 − 1 = 1"
        - "1"
      - - In A, B, C
        - "3 − 3 = 0"
        - "1"
      focus:
      - 3
    caption: Adding the triple intersection raises only the all-three region (A ∩ B ∩ C) from 0 to 1; every other union region already has net count 1.
- label: As proving lossless compression limits
  text: There are 2^{n} distinct n-bit files, yet only 1 + 2 + 4 + ... + 2^{n − 1} = 2^{n} − 1 strictly shorter binary strings of length under n. By the pigeonhole principle, any lossless (injective) compressor must map at least one n-bit file to an output of length ≥ n.
```

## Ways to say and write it

```quarry-forms
words: More pigeons than holes guarantee a collision; alternating sums of intersections count every union element exactly once.
sentence: 'The Pigeonhole Principle proves existence without identifying which bucket overflows, so the key step is designing the holes: for example, pairing {1, ..., 2n} into n adjacent buckets {1, 2}, {3, 4}, ..., {2n − 1, 2n} guarantees any n + 1 chosen integers include two consecutive numbers.'
math:
- 'Average-value derivation (integer counts n₁ + ... + n_{k} = N, k ≥ 1): max(n₁, ..., n_{k}) ≥ [[N|k]], and since max(n₁, ..., n_{k}) is an integer, max(n₁, ..., n_{k}) ≥ ceil(N / k)'
- 'Complement PIE (none of A₁, ..., A_{m}): |U \ (A₁ ∪ ... ∪ A_{m})| = |U| − ∑ |Aᵢ| + ∑_{i < j} |Aᵢ ∩ Aⱼ| − ... + (−1)^{m} |A₁ ∩ ... ∩ A_{m}|'
analogy: 'Pigeonhole is worst-case adversarial packing: even if an adversary spreads items as evenly as possible, the very next item forces a pileup.'
```

## Strategy

```quarry-strategy
title: Applying Inclusion-Exclusion cleanly
steps:
- Define the universal set U and one 'bad' property set Aᵢ for each condition you want to count or avoid.
- Compute every j-set intersection size |A_{i₁} ∩ ... ∩ A_{iⱼ}| from j = 1 through the full number of property sets m.
- 'Exploit symmetry before evaluating intersections one by one: when all j-set intersections have equal size, multiply one representative size by C(m, j), and verify the final union count against the bounds 0 ≤ |A₁ ∪ ... ∪ A_{m}| ≤ min(|U|, ∑ |Aᵢ|).'
- Subtract from |U| if the question asks for elements satisfying NONE of the bad properties.
flow:
- ask: Does the question ask to prove 'at least two share property X' rather than finding an exact count?
  "yes": Apply the Pigeonhole Principle by choosing holes that correspond to distinct values of property X.
  "no": When the exact count involves an overlapping union or its complement, use Inclusion-Exclusion over the overlapping property sets.
```

## Common mistakes

```quarry-counter
- wrong: To guarantee 3 cards of the same suit (from 4 suits), you need 4 · 3 = 12 cards.
  why: After pulling 2 cards from each of the 4 suits (8 cards), the very 9th card must make a 3rd card of one suit.
  right: Use k(m − 1) + 1 = 4(3 − 1) + 1 = 9 cards.
```

## Tips

- Verify a claimed pigeonhole threshold N by testing N − 1: you should be able to build a valid counterexample of N − 1 items where every box stays below m (an even split of m − 1 per box when capacities are unrestricted, or an uneven split respecting box caps such as 1 and 3 when targeting m = 4 with two colors whose inventories are 1 and 9, giving threshold 5 and worst case 1 + 3 = 4).
- Use the Bonferroni bracket to catch PIE sign or arithmetic slips: in union PIE, the 1-set sum S₁ always overcounts (|⋃ Aᵢ| ≤ S₁) and subtracting pairs S₁ − S₂ always undercounts (S₁ − S₂ ≤ |⋃ Aᵢ|), so your final union size must land in [S₁ − S₂, S₁].

## Reminders

```quarry-remind
- skill: Counting, permutations, combinations
  text: Each k-fixed-point intersection counts (n − k)! permutations of the remaining items, and complementary counting (Total − Bad) turns a PIE union count into the valid count.
```

## Practice ladder

```quarry-ladder
- id: discrete-mathematics/combinatorics-recurrences-and-probability/pigeonhole-and-inclusion-exclusion/ladder/pigeonhole-congruence-mod-7
  title: Pigeonhole proof using remainders
  q: Prove that among any 8 integers, at least two have a difference divisible by 7.
  steps:
  - do: Choose the 7 possible remainders modulo 7 ({0, 1, 2, 3, 4, 5, 6}) as the k = 7 holes, and the N = 8 integers as the pigeons.
    because: Each integer lands in the hole matching its remainder mod 7.
  - do: Since 8 > 7, by the Pigeonhole Principle at least two integers a and b share the same remainder r mod 7, so 7 ∣ (a − b).
    because: Equal remainders mod 7 mean a ≡ b (mod 7), hence 7 divides a − b.
  a: Guaranteed because 8 integers into 7 remainder classes force a shared remainder.
  check: For any 8 integers, replacing each integer aᵢ by its remainder rᵢ = aᵢ mod 7 ∈ {0, 1, 2, 3, 4, 5, 6} preserves divisibility of differences (7 ∣ (aᵢ − aⱼ) iff rᵢ = rⱼ) and places 8 entries into at most 7 distinct residue values, forcing rᵢ = rⱼ for some pair i ≠ j (while 7 integers can avoid a match, as shown by {0, 1, 2, 3, 4, 5, 6}).
- id: discrete-mathematics/combinatorics-recurrences-and-probability/pigeonhole-and-inclusion-exclusion/ladder/generalized-pigeonhole-minimum-draws
  title: Worst-case draws for a guaranteed match
  q: A drawer holds at least 16 socks across 5 distinct colors (with at least 3 socks available in each color). How many socks must you pull blindly to guarantee at least 4 socks of the same color in the worst case?
  steps:
  - do: Apply the worst-case bound N = k(m − 1) + 1 with k = 5 colors and target m = 4.
    because: Across unrestricted 5-color inventories with at least 3 of each color, the worst case lets you pull 3 socks of each of the 5 colors before reaching 4.
  - do: Compute N = 5(4 − 1) + 1 = 15 + 1 = 16 socks.
    because: If the first 15 socks already contain 4 of one color, the guarantee is already satisfied; otherwise each of the 5 colors appears exactly 3 times, and the 16th sock brings its own color count to 4.
  a: "16 socks."
  check: ceil(16 / 5) = ceil(3.2) = 4 guarantees 4 of one color for every 5-color inventory with at least 16 socks, and sharpness follows from an inventory permitting 3 of each color among the first 15 draws.
- id: discrete-mathematics/combinatorics-recurrences-and-probability/pigeonhole-and-inclusion-exclusion/ladder/derangements-of-four-hats
  title: Counting derangements of 4 items via PIE
  q: Four guests check their hats. In how many ways can the hats be returned so NO guest gets their own hat (D₄)?
  steps:
  - do: 'Total permutations = 4! = 24. Let Aᵢ be permutations fixing guest i. Using PIE over the 4 bad sets: C(4,1)·3! − C(4,2)·2! + C(4,3)·1! − C(4,4)·0!.'
    because: Fixing k specific guests leaves (4 − k)! ways to arrange the remaining hats.
  - do: 'Compute bad union: 4(6) − 6(2) + 4(1) − 1(1) = 24 − 12 + 4 − 1 = 15.'
    because: Any hat return fixing j ≥ 1 guests contributes net count C(j, 1) − C(j, 2) + ... + (−1)^{j − 1}C(j, j) = 1 across the alternating intersection terms, so 15 permutations fix at least one hat.
  - do: 'Subtract from 24: D₄ = 24 − 15 = 9 derangements.'
    because: Every one of the 24 hat returns either fixes at least one guest's hat (15 returns) or fixes zero hats (a derangement); because these two sets partition all 24 returns, subtracting 24 − 15 = 9 leaves the exact derangement count.
  a: D₄ = 9 derangements.
  check: 'Write each hat return as (h₁, h₂, h₃, h₄) with hᵢ ≠ i for every i. Follow the chain 1 → h₁ → ... until it first repeats a guest: because every guest receives a distinct hat, the first repeat must close back onto 1 in a cycle of length 2, 3, or 4 (length 1 is forbidden since h₁ ≠ 1). Length 3 is impossible because the 1 leftover guest would get their own hat. Thus either all 4 guests form one 4-cycle (3 · 2 · 1 = 6 ways, such as (2, 3, 4, 1)), or guest 1 swaps with one partner (3 choices) and the remaining two guests must swap with each other (3 ways: (2, 1, 4, 3), (3, 4, 1, 2), (4, 3, 2, 1)), totaling 6 + 3 = 9.'
```

## Flash cards

```quarry-flash
- id: discrete-mathematics/combinatorics-recurrences-and-probability/pigeonhole-and-inclusion-exclusion/flash/generalized-pigeonhole-threshold
  q: For k ≥ 1 boxes and a positive target m ≥ 1, what is the minimum number of objects N needed to guarantee at least m objects in one box?
  a: k(m − 1) + 1 (if m = 0, the minimum is 0 objects).
- id: discrete-mathematics/combinatorics-recurrences-and-probability/pigeonhole-and-inclusion-exclusion/flash/three-set-pie-triple-sign
  q: In the 3-set inclusion-exclusion formula for |A ∪ B ∪ C|, is |A ∩ B ∩ C| added or subtracted?
  a: Added (+), because elements in all three sets were added 3 times and subtracted 3 times in earlier terms.
- id: discrete-mathematics/combinatorics-recurrences-and-probability/pigeonhole-and-inclusion-exclusion/flash/derangements-d3
  q: How many derangements exist for 3 items (D₃)?
  a: "2 (for {1, 2, 3}, only (2, 3, 1) and (3, 1, 2) fix no position)."
```
