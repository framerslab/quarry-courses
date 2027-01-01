---
id: "0449d37f-63eb-5a2e-813c-17f384011cf2"
slug: counting-permutations-and-combinations
title: Counting, permutations, combinations
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/combinatorics-recurrences-and-probability/counting-permutations-and-combinations
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Counting, permutations, combinations

## In plain words

Compare setting a 4-digit PIN (where 1234 and 4321 differ and digits may repeat), picking a 3-person committee (where swapping names changes nothing and nobody is picked twice), and sorting identical coins into named jars. **Combinatorics** counts such configurations using two bedrock principles: the **sum rule** (add counts of disjoint cases) and the **product rule** (multiply sequential stage counts when every stage offers a fixed number of choices across all histories that reach it; if stage counts vary, split into branches and add their totals). Asking whether order matters and whether repetition is allowed sorts counting tasks into four core models: ordered strings with repetition, **permutations**, **combinations**, and **stars and bars**, whose exact formulas appear in the rule and table below.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Binomial row C(6, k), sum = 64
    data:
      values:
      - k: "0"
        ways: 1
      - k: "1"
        ways: 6
      - k: "2"
        ways: 15
      - k: "3"
        ways: 20
      - k: "4"
        ways: 15
      - k: "5"
        ways: 6
      - k: "6"
        ways: 1
    mark: bar
    encoding:
      x:
        field: k
        type: nominal
        title: Subset size k
      "y":
        field: ways
        type: quantitative
        title: C(6, k)
caption: Binomial coefficients C(6, k) peak in the middle at C(6, 3) = 20 and are symmetric across the axis k = 3, with C(6, k) = C(6, 6 − k).
```

![Binomial row C(6, k), sum = 64. C(6, k) by Subset size k. 1 at 0, 6 at 1, 15 at 2, 20 at 3, 15 at 4, 6 at 5 and 1 at 6.](./assets/diagrams/counting-permutations-and-combinations-picture-1.svg)

## Why it works

For equally likely finite outcomes, probability equals the count of favorable outcomes divided by total outcomes (whereas unequal weights require using the outcome probabilities directly); cryptographic keyspace sizes and brute-force runtime bounds likewise rely on counting valid configurations without double-counting or missing cases. Recognizing which of the four counting models fits a problem prevents off-by-k! errors.

## The rule

Permutations (ordered, no repeat): P(n, k) = [[n!|(n − k)!]] for 0 ≤ k ≤ n (and 0 for k > n). Combinations (unordered, no repeat): C(n, k) = [[n!|k!(n − k)!]] for 0 ≤ k ≤ n (and 0 for k > n). Stars and bars (n ≥ 0 identical items into k ≥ 1 labeled bins that may be empty): C(n + k − 1, k − 1). Binomial Theorem: (x + y)^{n} = ∑_{k=0}^{n} C(n, k) x^{n − k} y^{k} for integer n ≥ 0 (expanding n copies of (x + y) yields one x^{n − k} y^{k} term for each of the C(n, k) ways to choose which k of the n factors supply y and let the other n − k factors supply x).

## How to do it

1. Identify the most constrained choices first (such as a nonzero leading digit, a required ending bit, or minimum variable shifts xᵢ ≥ cᵢ), lock them in or shift variables before applying a standard formula, and check whether each remaining stage offers the same number of options regardless of earlier choices (even if the specific available options change, as in permutations).
2. When a later stage's option count depends on an earlier choice (for example, counting 3-digit numbers with distinct digits that end in an even digit, where ending in 0 leaves 9 first-digit choices while ending in 2, 4, 6, or 8 leaves 8), split the task into disjoint branches whose stage counts stay constant, multiply within each branch, and add the branch totals.
3. For anagrams of n = n₁ + n₂ + ... + n_{r} total letters having repeated-letter counts n₁, ..., n_{r}, divide total orderings n! by n₁! n₂! ... n_{r}! (multinomial coefficient).
4. To turn a row of n identical stars and k − 1 divider bars into a nonnegative solution tuple (x₁, ..., x_{k}) summing to n: if k = 1, there are 0 bars and all n stars go into the sole bin (giving the unique solution x₁ = n); for k ≥ 2, read x₁ as the stars left of bar 1, each middle xᵢ as the stars between bars i − 1 and i, and x_{k} as the stars right of bar k − 1 (two adjacent bars or a bar at either end encode a 0, as in '★★||★' for (2, 0, 1) and '|★★★|' for (0, 3, 0)).
5. Verify binomial identities combinatorially by counting one set two different ways (double counting), such as ∑_{k=0}^{n} C(n, k) = 2^{n}.

## Table

```quarry-table
head:
- Selection model
- Repetition allowed?
- Formula
- Example
rows:
- - Order matters (strings of length k from n types)
  - "Yes"
  - n^{k}
  - "4-digit PINs from 0..9: 10⁴"
- - Order matters (permutations of k from n distinct items)
  - "No"
  - P(n, k) = [[n!|(n − k)!]] (0 ≤ k ≤ n; 0 if k > n)
  - 'Gold/Silver/Bronze from 8 runners: 8·7·6'
- - Order ignored (combinations of k from n distinct items)
  - "No"
  - C(n, k) = [[n!|k!(n − k)!]] (0 ≤ k ≤ n; 0 if k > n)
  - "3-person committee from 8: C(8, 3) = 56"
- - 'Order ignored (stars and bars: r identical items into n distinct types)'
  - "Yes"
  - C(r + n − 1, n − 1) = C(r + n − 1, r) (r ≥ 0, n ≥ 1)
  - "6 scoops from 4 flavors (r = 6, n = 4): C(6 + 4 − 1, 4 − 1) = C(9, 3) = 84"
```

## Worked example

```quarry-example
id: discrete-mathematics/combinatorics-recurrences-and-probability/counting-permutations-and-combinations/example
title: Stars and bars with a lower-bound constraint
q: How many integer solutions satisfy x₁ + x₂ + x₃ + x₄ = 15 with x₁ ≥ 1, x₂ ≥ 2, x₃ ≥ 0, and x₄ ≥ 0?
steps:
- do: 'Pre-allocate the mandatory minimums: set y₁ = x₁ − 1 ≥ 0 and y₂ = x₂ − 2 ≥ 0, leaving y₁ + y₂ + x₃ + x₄ = 15 − 1 − 2 = 12.'
  because: Shifting variables converts arbitrary lower bounds into standard nonnegative variables ≥ 0.
- do: 'Apply stars and bars for n = 12 identical stars and k = 4 bins (requiring k − 1 = 3 divider bars): C(12 + 4 − 1, 4 − 1) = C(15, 3).'
  because: Every placement of 3 dividers among 15 positions defines one unique solution tuple.
- do: Evaluate C(15, 3) = [[15 · 14 · 13|3 · 2 · 1]] = 5 · 7 · 13 = 455.
  because: Canceling 3 into 15 and 2 into 14 finishes the calculation cleanly.
a: "455 integer solutions."
check: Fixing y₁ = j (for j = 0 through 12) leaves y₂ + x₃ + x₄ = 12 − j across 3 bins, giving C((12 − j) + 3 − 1, 3 − 1) = C(14 − j, 2) possibilities for each j; summing over j = 0..12 gives C(14, 2) + C(13, 2) + ... + C(2, 2) = 91 + 78 + 66 + 55 + 45 + 36 + 28 + 21 + 15 + 10 + 6 + 3 + 1 = 455.
```

## The trap

Constructing an unordered set that requires 'at least one' special element by picking one special element first and filling the remaining slots freely (which secretly imposes a distinguished role where none exists; by contrast, picking a committee and then picking its chair IS valid because the chair truly is a distinguished role).

## Other ways to see it

```quarry-ways
- label: As a sequential decision tree
  text: 'A choice tree visualizes the product rule: when stage 1 offers 2 routes and stage 2 offers 3 routes for every stage-1 choice, the tree ends in 2 · 3 = 6 distinct leaves.'
  visual:
    kind: count_tree
    params:
      stages:
      - - Size
        - - S
          - L
      - - Color
        - - red
          - blue
          - gray
    caption: Multiplying 2 sizes by 3 colors generates all 6 outcomes along the leaves of the decision tree.
- label: As combinatorial double-counting proofs
  text: 'For 1 ≤ k ≤ n − 1, Pascal''s identity C(n, k) = C(n − 1, k − 1) + C(n − 1, k) needs no factorial algebra (and holds for all integers n ≥ 1 and k ∈ ℤ under the convention C(m, j) = 0 for m ≥ 0 outside 0 ≤ j ≤ m): pick one special person Alice out of n people. Every k-committee either includes Alice (choose k − 1 more from the remaining n − 1) or excludes Alice (choose all k from the remaining n − 1).'
- label: As complementary counting
  text: 'When a condition says ''at least one'', count ALL outcomes and subtract the ''zero'' outcomes instead of summing many overlapping cases: binary strings of length 8 with at least one 1 total 2⁸ − 1 = 255.'
```

## Ways to say and write it

```quarry-forms
words: 'A bijection counts an unfamiliar set without new formulas by pairing its outcomes one-to-one with a known model: for nonnegative integers a, b ≥ 0, shortest grid paths from (0, 0) to (a, b) pair one-to-one with length-(a + b) strings of a right steps and b up steps, giving C(a + b, a) paths (for arbitrary integer endpoints (a, b), stepping toward the endpoint gives C(|a| + |b|, |a|) shortest paths).'
sentence: 'Distributing n identical items among k labeled bins with no binding upper caps gives C(n + k − 1, k − 1): non-binding caps (such as xᵢ ≤ n) leave that count unchanged, while binding upper caps (such as xᵢ ≤ 5 when n > 5) cause plain stars and bars to overcount and can be handled by Inclusion-Exclusion or disjoint cases; for n distinguishable items into k labeled bins, unrestricted assignments total k^{n}, and fixed bin occupancies use a multinomial count.'
math:
- P(n, k) = k! · C(n, k)
- 'Hockey-stick identity (integers 0 ≤ k ≤ n): ∑_{i=k}^{n} C(i, k) = C(n + 1, k + 1) (partitioning (k + 1)-subsets of {1..n + 1} by their largest element i + 1)'
- ∑_{k=0}^{n} C(n, k) = 2^{n}
analogy: Stars and bars turns distributing identical coins into named jars into arranging dividers along a row of coins.
```

## Strategy

```quarry-strategy
title: Picking the right counting formula
steps:
- List one concrete valid outcome (for example, a string, a subset, or an integer tuple) so you see the object's exact structure.
- 'Run a two-outcome multiplicity diagnostic before trusting a multi-stage count: pick two structurally different valid outcomes and trace how many construction paths generate each one; divide by m only if every valid outcome shares the same count m, and switch to disjoint cases or Total − None if the two counts differ.'
flow:
- ask: Does swapping two chosen elements create a different outcome (order matters)?
  "yes": Narrow to the two ordered models (strings with repetition or permutations without repetition) and answer the repetition check next.
  "no": Narrow to the two unordered models (stars and bars with repetition or combinations without repetition) and answer the repetition check next.
- ask: May the same element or type be chosen more than once (repetition allowed)?
  "yes": Ordered (k items from n ≥ 1 types) gives n^{k} (k ≥ 0); unordered (r ≥ 0 identical items across n ≥ 1 distinct types/bins) gives stars and bars C(r + n − 1, n − 1) = C(r + n − 1, r).
  "no": If k > n the count is 0; for 0 ≤ k ≤ n, ordered gives P(n, k) and unordered gives C(n, k).
```

## Common mistakes

```quarry-counter
- wrong: "5-card hands with at least one Ace equal 4 · C(51, 4)."
  why: A hand containing j Aces gets generated j times (once for each Ace picked first), so 1-Ace hands are counted once, 2-Ace hands twice, 3-Ace hands three times, and 4-Ace hands four times; because outcomes do not share a single common multiplicity, the uniform-division rule (dividing by one constant multiplicity m) does not apply here.
  right: 'Use complementary counting: total hands minus zero-Ace hands = C(52, 5) − C(48, 5).'
```

## Tips

- Sanity-check any proposed counting formula at extreme boundaries (such as k = 1 bin, n = 0 items, or choosing all n items): an off-by-one slip like C(n + k, k) instead of C(n + k − 1, k − 1) fails immediately at k = 1, where there must be 1 way rather than n + 1.
- Check every formula on tiny numbers (n = 2, k = 2) by listing all outcomes manually.

## Reminders

```quarry-remind
- skill: Sets, operations, and power sets
  text: The sum of row n of Pascal's triangle ∑ C(n, k) = 2^{n} counts all subsets in the power set 𝒫(A) grouped by subset size.
```

## Practice ladder

```quarry-ladder
- id: discrete-mathematics/combinatorics-recurrences-and-probability/counting-permutations-and-combinations/ladder/anagrams-with-repeated-letters
  title: Permutations with repeated letters
  q: How many distinct strings can be formed by rearranging all letters of the word 'DISCRETE'?
  steps:
  - do: 'Count total letters and repeats: ''DISCRETE'' has 8 letters, with ''E'' appearing twice and all other six letters appearing once.'
    because: Swapping the two identical E's does not create a distinct string.
  - do: 'Divide total permutations by the identical-letter permutations: [[8!|2!]] = [[40,320|2]] = 20,160.'
    because: Each distinct word corresponds to exactly 2! = 2 labelings of the two E's.
  a: "20,160 distinct arrangements."
  check: 'Independent count: choose 2 of the 8 positions for the identical E''s in C(8, 2) = 28 ways, then arrange the 6 distinct remaining letters (D, I, S, C, R, T) in 6! = 720 ways, giving C(8, 2) · 6! = 28 · 720 = 20,160 distinct arrangements.'
- id: discrete-mathematics/combinatorics-recurrences-and-probability/counting-permutations-and-combinations/ladder/binomial-theorem-specific-term
  title: Extracting a term from the Binomial Theorem
  q: Find the coefficient of x³ y⁴ in the expansion of (2x − y)⁷.
  steps:
  - do: 'Match the term in ∑ C(7, k)(2x)^{7 − k}(−y)^{k}: we need 7 − k = 3, so k = 4.'
    because: Exponents of x and y sum to n = 7.
  - do: Compute C(7, 4) · 2³ · (−1)⁴ = [[7 · 6 · 5|6]] · 8 · 1 = 35 · 8 = 280.
    because: (−1)⁴ = +1 and C(7, 4) = C(7, 3) = 35.
  a: "280"
  check: There are C(7, 4) = 35 ways to pick the 4 factors supplying −y (giving (−1)⁴ = +1), and the remaining 3 factors contribute (2x)³ = 8x³, so 35 · 8 = 280.
- id: discrete-mathematics/combinatorics-recurrences-and-probability/counting-permutations-and-combinations/ladder/alternating-binomial-sum-zero
  title: Evaluating an alternating binomial sum
  q: Prove using the Binomial Theorem that ∑_{k=0}^{n} (−1)^{k} C(n, k) = 0 for every n ≥ 1.
  steps:
  - do: Substitute x = 1 and y = −1 into (x + y)^{n} = ∑_{k=0}^{n} C(n, k) x^{n − k} y^{k}.
    because: "1^{n − k} = 1 leaves only (−1)^{k} C(n, k) in the sum."
  - do: 'Evaluate the left side: (1 + (−1))^{n} = 0^{n} = 0 for every n ≥ 1.'
    because: Adding 1 + (−1) equals 0, and raising 0 to any positive integer power n ≥ 1 gives 0 (at n = 0, the sum has the single term (−1)⁰ C(0, 0) = 1 ≠ 0, which is why the identity requires n ≥ 1).
  a: "0 for all n ≥ 1."
  check: 'Combinatorial verification for every n ≥ 1: fix one element x of an n-element set and toggle whether x belongs to a subset S (mapping S to S ∪ {x} if x ∉ S and to S \ {x} if x ∈ S). This bijection pairs each even-sized subset with a unique odd-sized subset, proving ∑_{k even} C(n, k) = ∑_{k odd} C(n, k) and therefore ∑_{k=0}^{n} (−1)^{k} C(n, k) = 0.'
```

## Flash cards

```quarry-flash
- id: discrete-mathematics/combinatorics-recurrences-and-probability/counting-permutations-and-combinations/flash/stars-and-bars-formula
  q: For integers n ≥ 0 and k ≥ 1, how many nonnegative integer solutions exist for x₁ + x₂ + ... + x_{k} = n?
  a: C(n + k − 1, k − 1) (if n < 0, there are 0 nonnegative integer solutions).
- id: discrete-mathematics/combinatorics-recurrences-and-probability/counting-permutations-and-combinations/flash/permutations-vs-combinations
  q: How are P(n, k) and C(n, k) related?
  a: P(n, k) = k! · C(n, k), because each unordered k-subset can be arranged in k! orders.
- id: discrete-mathematics/combinatorics-recurrences-and-probability/counting-permutations-and-combinations/flash/pascals-identity
  q: State Pascal's identity linking row n to row n − 1.
  a: C(n, k) = C(n − 1, k − 1) + C(n − 1, k) for 1 ≤ k ≤ n − 1 (and for all integers n ≥ 1, k ∈ ℤ under the convention C(m, j) = 0 for m ≥ 0 outside 0 ≤ j ≤ m).
```
