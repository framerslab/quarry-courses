---
id: "653bc1b2-b062-52d6-83e4-685944869d40"
slug: overview
title: Proof techniques and induction
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/proof-techniques-and-induction
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - direct-proofs-and-proof-by-cases
  - contrapositive-and-contradiction
  - mathematical-induction
  - strong-induction-and-invariants
---

# Proof techniques and induction

## The story

Checking ten examples can spot a pattern, yet only a proof establishes truth for infinitely many cases. This unit builds the core proof toolkit of discrete mathematics: direct proofs, case analysis, counterexamples, contrapositive and contradiction proofs, ordinary mathematical induction, strong and structural induction, the well-ordering principle, and loop invariants.

## In picture-book words

```quarry-eli5
text: |-
  Testing a mathematical claim on a hundred numbers is like checking a hundred bricks in an infinite wall: the very next brick could crumble. A proof is a blueprint showing that every brick is locked in place by definitions and valid logic.

  Sometimes you walk straight from the starting assumption to the finish line (a direct proof). Other times it is easier to split the path into a few exhaustive cases, flip the direction with a contrapositive, or assume the claim fails and watch the assumption collide with a known fact (contradiction).

  For infinite chains indexed by 0, 1, 2, ..., mathematical induction acts like an infinite row of dominoes: knock over the first domino and prove each falling tile tips the next, and every single tile down the line must fall.
visual:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        B[Base P 0] --> D1[P 1]
        D1 --> D2[P 2]
        D2 -.-> DK[P k]
        DK -->|Step| DK1[P k+1]
    title: Domino chain of induction
  caption: Proving the base case P(0) and the universal link P(k) → P(k + 1) establishes P(n) for all n ≥ 0.
```

## The plan

```quarry-plan
know:
- A direct proof assumes P, applies relevant definitions and valid deductions, and derives Q without assuming Q as an unjustified premise.
- One single counterexample disproves a universal claim ∀x P(x), while checking a few examples never proves a universal claim over an infinite domain (or any domain with unchecked elements).
- Proving the contrapositive (~Q → ~P) is logically identical to proving P → Q and helps whenever ~Q unpacks more cleanly than P.
- Proof by contradiction assumes ~S for a general statement S (or P ∧ ~Q for an implication P → Q) and derives a logical impossibility such as an integer being both even and odd.
- Mathematical induction requires both a verified base case and a valid inductive step; strong induction assumes all earlier cases up to k.
rebuild:
- 'Irrationality of √{2}: assume √{2} = a/b in lowest terms, deduce a² = 2b² so a is even, substitute a = 2m to find b² = 2m² so b is even too, contradicting gcd(a, b) = 1.'
- 'Why Well-Ordering implies strong induction (for b ∈ ℕ): assume P(b) and ∀k ≥ b ((∀j ∈ {b, ..., k}, P(j)) → P(k + 1)), yet C = {n ≥ b : ~P(n)} ⊆ ℕ is nonempty; by Well-Ordering C has a least element c, which satisfies c > b since P(b) holds, so every j ∈ {b, ..., c − 1} lies outside C and satisfies P(j), and applying the strong step at k = c − 1 forces P(c), contradicting c ∈ C.'
sheet:
- 'Even: n = 2k for some k ∈ ℤ. Odd: n = 2k + 1 for some k ∈ ℤ.'
- 'Divisibility: a divides b (a ∣ b) iff b = ak for some integer k.'
- 'Sum of first n positive integers: 1 + 2 + ... + n = [[n(n + 1)|2]].'
- 'Well-Ordering Principle: every nonempty subset of nonnegative integers ℕ has a smallest element.'
- 'Loop invariant obligations: Initialization, Maintenance, and Exit step (partial correctness), plus a Halting proof (total correctness).'
devices:
- 'Unpack definitions first: write 2k or 2k + 1 before touching any algebra.'
- Use different letter names for independent variables (2k and 2m, never 2k for both).
- Base case anchors the chain; inductive step moves the chain forward.
```

## Refreshers

```quarry-refresh
id: discrete-mathematics/proof-techniques-and-induction/refresh/algebraic-definitions-of-parity
title: Algebraic definitions of parity
plain: 'Parity splits every integer into two exact classes: an integer is even if it equals 2k for some integer k, and odd if it equals 2k + 1 for some integer k. Turning words into these formulas lets algebra carry the proof.'
why: 'Writing an even or odd integer explicitly as 2k or 2k + 1 lets a reader verify every claim mechanically: once an expression in arbitrary integer parameters factors as 2 times an integer combination, the definition of evenness holds for every value of those parameters.'
steps:
- 'The problem: write the product of an odd integer and an even integer in factored form.'
- Let the even integer be a = 2k and the odd integer be b = 2m + 1 for integers k and m.
- 'Multiply: ab = (2k)(2m + 1) = 2(k(2m + 1)).'
- Set r = k(2m + 1), which is an integer because integers are closed under addition and multiplication.
- 'Since ab = 2r, the product is even. Check: 4 · 7 = 28 = 2 · 14.'
tryit:
- id: discrete-mathematics/proof-techniques-and-induction/refresh/algebraic-definitions-of-parity/try/sum-of-two-odds
  q: Write the difference of two odd integers 2k + 1 and 2m + 1 in factored form to show it is even.
  a: (2k + 1) − (2m + 1) = 2k − 2m = 2(k − m), which is even because k − m is an integer.
- id: discrete-mathematics/proof-techniques-and-induction/refresh/algebraic-definitions-of-parity/try/independent-variables-reason
  q: Show that the sum of an even integer 2k and an odd integer 2m + 1 is odd.
  a: "2k + (2m + 1) = 2(k + m) + 1, which is odd because k + m is an integer."
counter:
- wrong: Let both odd integers be 2k + 1, so their sum is 4k + 2.
  why: Reusing k assumes the two integers are equal, missing cases like 1 + 3 = 4.
  right: 'Use distinct letters k and m: (2k + 1) + (2m + 1) = 2(k + m + 1).'
tips:
- Introduce a fresh integer variable each time you unpack a separate hypothesis.
- State explicitly why the combined expression is an integer (closure of ℤ under +, −, and ·).
visual:
  kind: value_rows
  params:
    headings:
    - Property
    - Algebraic form
    - Example
    rows:
    - - Even
      - n = 2k
      - "14 = 2(7)"
    - - Odd
      - n = 2k + 1
      - "15 = 2(7) + 1"
    - - Divisible by d
      - n = dk
      - "21 = 3(7)"
    focus:
    - 1
    - 2
  caption: Exact algebraic definitions convert verbal parity and divisibility claims into manipulable equations.
```

```quarry-refresh
id: discrete-mathematics/proof-techniques-and-induction/refresh/summation-sigma-notation
title: Summation sigma notation
plain: Sigma notation ∑_{i=1}^{n} a_{i} compactly writes the sum a₁ + a₂ + ... + aₙ. Splitting off the last term, rewriting a sum up to k + 1 as the sum up to k plus the (k + 1)-th term, is the standard move inside induction proofs.
why: Induction proofs on series work by isolating the k-term prefix so the inductive hypothesis can replace it in one clean substitution.
steps:
- 'The problem: peel off the final term from ∑_{i=1}^{k+1} (2i − 1).'
- 'List the terms: 1 + 3 + 5 + ... + (2k − 1) + (2(k + 1) − 1).'
- 'Group the first k terms back into sigma notation: ∑_{i=1}^{k} (2i − 1).'
- 'Simplify the separated final term: 2(k + 1) − 1 = 2k + 1.'
- 'Write the identity: ∑_{i=1}^{k+1} (2i − 1) = (∑_{i=1}^{k} (2i − 1)) + (2k + 1). Check at k = 2: the original sum ∑_{i=1}^{3} (2i − 1) = 1 + 3 + 5 = 9, and the split expression gives (1 + 3) + (2 · 2 + 1) = 4 + 5 = 9.'
tryit:
- id: discrete-mathematics/proof-techniques-and-induction/refresh/summation-sigma-notation/try/compute-sum-of-squares-1-to-4
  q: Evaluate ∑_{i=1}^{4} i².
  a: "1² + 2² + 3² + 4² = 1 + 4 + 9 + 16 = 30."
- id: discrete-mathematics/proof-techniques-and-induction/refresh/summation-sigma-notation/try/peel-last-term-powers-of-2
  q: Rewrite ∑_{i=0}^{k+1} 2^{i} by peeling off the final term.
  a: (∑_{i=0}^{k} 2^{i}) + 2^{k+1}.
counter:
- wrong: When peeling off the last term of ∑_{i=1}^{k+1} i², the last term is k².
  why: The upper bound is k + 1, so substituting i = k + 1 gives (k + 1)², not k².
  right: ∑_{i=1}^{k+1} i² = (∑_{i=1}^{k} i²) + (k + 1)².
tips:
- Always check both the starting index (i = 0 vs i = 1) and the ending index before splitting a sum.
- Verify in general that the prefix stops at index k and the separated term evaluates the summand at i = k + 1, then test k = 1 or k = 2 as a quick check against indexing slips.
visual:
  kind: fntable
  params:
    in: "n"
    out: ∑_{i=1}^{n} (2i − 1)
    x:
    - 1
    - 2
    - 3
    - 4
    - 5
    "y":
    - 1
    - 4
    - 9
    - 16
    - 25
    eval:
    - 4
  caption: Peeling off the fourth odd number 7 adds to the previous sum 9 to land on 16 = 4².
```

## Vocabulary

```quarry-vocab
- id: discrete-mathematics/proof-techniques-and-induction/term/counterexample
  term: counterexample
  pronunciation: KOWN-ter-ig-ZAM-pul
  plain: A single concrete element from the domain that satisfies all hypotheses of a universal claim yet makes its conclusion False.
  like: One black swan refuting the rule 'all swans are white'.
  example: n = 40 is a counterexample to 'n² + n + 41 is prime for every integer n ≥ 0', since 40² + 40 + 41 = 1681 = 41².
  visual:
    kind: fntable
    params:
      in: "n"
      out: n² + n + 41
      x:
      - 0
      - 1
      - 2
      - 40
      - 41
      "y":
      - "41 (P)"
      - "43 (P)"
      - "47 (P)"
      - "1681"
      - "1763"
      eval:
      - 40
    caption: Even after forty primes in a row, n = 40 gives 41² = 1681, disproving the universal claim.
- id: discrete-mathematics/proof-techniques-and-induction/term/contrapositive
  term: contrapositive
  pronunciation: kon-truh-POZ-ih-tiv
  plain: The statement ~Q → ~P formed by swapping and negating both halves of P → Q, always carrying the exact same truth value.
  like: Proving 'if it is raining, the ground is wet' by showing 'if the ground is dry, it is not raining'.
  example: The contrapositive of 'if n² is even then n is even' is 'if n is odd then n² is odd'.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart LR
          P[P -> Q] <==>|equiv| CP[~Q -> ~P]
      title: Logical equivalence of contrapositive
    caption: Proving ~Q → ~P proves the original implication P → Q with zero extra steps.
- id: discrete-mathematics/proof-techniques-and-induction/term/contradiction
  term: proof by contradiction
  pronunciation: PROOF by kon-truh-DIK-shun
  plain: An indirect proof method that assumes the target claim is False and derives an impossible consequence (R ∧ ~R), forcing the claim to be True.
  like: Ruling out a suspect's alibi by showing it would require them to be in two cities at the same second.
  example: Assuming √{2} is rational in lowest terms forces both numerator and denominator to be even, contradicting lowest terms.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Assume
        - P and ~Q
      - - Deduce
        - R and ~R
      - - Conclude
        - P → Q holds
    caption: Deriving an impossible pair R ∧ ~R rules out P ∧ ~Q and proves P → Q.
- id: discrete-mathematics/proof-techniques-and-induction/term/inductive-hypothesis
  term: inductive hypothesis
  pronunciation: in-DUK-tiv hy-POTH-uh-sis
  plain: The temporary assumption inside an induction step that P(k) holds (or that P(b), ..., P(k) hold in strong induction) used to derive P(k + 1).
  like: Assuming domino k falls so you can check whether it knocks over domino k + 1.
  example: Assume 1 + 2 + ... + k = [[k(k + 1)|2]], then add k + 1 to both sides to reach [[(k + 1)(k + 2)|2]].
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Base
        - Check P(1)
      - - Hypothesis
        - Assume P(k)
      - - Step
        - Prove P(k + 1)
    caption: The inductive hypothesis P(k) acts as the bridge to prove P(k + 1).
- id: discrete-mathematics/proof-techniques-and-induction/term/well-ordering-principle
  term: well-ordering principle
  pronunciation: wel-OR-der-ing PRIN-suh-pul
  plain: The axiom that every nonempty subset of the nonnegative integers ℕ = {0, 1, 2, ...} contains a smallest element.
  like: Any nonempty pile of numbered tickets starting at 0 must have one ticket with the lowest number.
  example: Used to prove every integer n ≥ 2 has a prime divisor by inspecting the smallest counterexample.
  visual:
    kind: value_rows
    params:
      headings:
      - Subset
      - Elements
      - Minimum
      rows:
      - - S ⊆ ℕ
        - '{3, 5, 7}'
        - "3 (minimum)"
      - - T ⊆ ℤ
        - '{..., −2, −1}'
        - None
      - - U ⊆ ℝ⁺
        - (0, 1)
        - None
      focus:
      - 1
    caption: The nonempty discrete subset {3, 5, 7} of ℕ has minimum element 3, whereas nonempty subsets of ℤ or ℝ⁺ can have no smallest element.
- id: discrete-mathematics/proof-techniques-and-induction/term/loop-invariant
  term: loop invariant
  pronunciation: LOOP in-VAIR-ee-unt
  plain: A logical assertion about program variables that holds before a loop starts, after every iteration, and at termination.
  like: A conservation law ensuring total cash across two pockets stays fixed after every transfer.
  example: In a running-sum loop over A[0..i − 1], total equals the sum of all visited elements before and after each step.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart LR
          I[Init: Inv holds] --> C{Guard true?}
          C -->|Yes| B[Run loop body]
          B -->|Inv preserved| C
          C -->|No| E(("Inv ∧ ~Guard"))
      title: Loop invariant cycle
    caption: An invariant holds before entry, survives every iteration, and combines with loop exit to prove partial correctness (adding a halting proof gives total correctness).
```
