---
id: "196f897f-8998-5a87-a730-dc911a309215"
slug: contrapositive-and-contradiction
title: Contrapositive and contradiction
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/proof-techniques-and-induction/contrapositive-and-contradiction
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Contrapositive and contradiction

## In plain words

Sometimes the clearest way to verify a rule like 'if the alarm sounded during the interval, a door opened during that interval' is to show its exact contrapositive: 'if no door opened during the interval, then the alarm did not sound during that interval.' When a direct proof stalls on an awkward hypothesis like 'n² is even', indirect methods switch to a more workable starting assumption and reason forward from it. A **proof by contrapositive** proves P → Q by swapping and negating the statements (assuming ~Q and deriving ~P). A **proof by contradiction** proves any statement S by assuming ~S and deriving an impossible contradiction, as in the classic proofs that √{2} is irrational and infinitely many primes exist.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart LR
      G[Goal: P -> Q] --> M1[Direct: P -> Q]
      G --> M2[Contrapositive: ~Q -> ~P]
      G --> M3[Contradiction: P and ~Q -> False]
  title: Three proof paths for P -> Q
caption: Direct, contrapositive, and contradiction each prove P → Q through a distinct starting assumption.
```

![Three proof paths for P -> Q. Goal: P -> Q leads to Direct: P -> Q, Contrapositive: ~Q -> ~P and Contradiction: P and ~Q -> False.](./assets/diagrams/contrapositive-and-contradiction-picture-1.svg)

## Why it works

Starting directly from n² = 2k (for an integer n) does not immediately exhibit n as twice an integer without an extra bridge (such as subtracting from the even integer n² + n), whereas starting from the contrapositive 'n is odd (n = 2k + 1)' squares algebraically into 4k² + 4k + 1 = 2(2k² + 2k) + 1, directly exposing a multiple of 2 plus 1. Contradiction unlocks non-existence and irrationality theorems that have no positive algebraic formula to unpack directly.

## The rule

For P → Q, try contrapositive (~Q → ~P) whenever ~Q unpacks more cleanly than P. For contradiction, assume ~S and derive a contradiction R ∧ ~R when proving a general statement S (for S = P → Q, the negation is P ∧ ~Q), which fits statements like 'irrational', 'no solution exists', or 'infinitely many'.

## How to do it

1. Check whether negating Q gives a clean algebraic handle (for instance, 'not even' gives n = 2k + 1).
2. For contrapositive, declare 'We prove the contrapositive: assume ~Q' and reason directly until you reach ~P.
3. For contradiction, declare 'Suppose for the sake of contradiction that ~S' (for P → Q, assume P ∧ ~Q).
4. Deduce consequences until two statements directly clash (such as 'gcd(a, b) = 1' and '2 divides both a and b').
5. Close explicitly: 'This contradiction shows that the assumption is false, so the original claim holds.'

## Table

```quarry-table
head:
- Method
- Assume
- Target
- Best fit
rows:
- - Direct
  - P
  - Q
  - P unpacks into a clean formula
- - Contrapositive
  - ~Q
  - ~P
  - ~Q is simpler than P (e.g., n² even → n even)
- - Contradiction
  - P ∧ ~Q (or ~S)
  - Any false R ∧ ~R
  - Irrationality, infinitude, impossibility
```

## Worked example

```quarry-example
id: discrete-mathematics/proof-techniques-and-induction/contrapositive-and-contradiction/example
title: Proving √{2} is irrational by contradiction
q: Prove that √{2} is irrational.
steps:
- do: Suppose for contradiction that √{2} is rational. Write √{2} = [[a|b]] with a, b ∈ ℤ, b > 0, reduced to lowest terms so gcd(a, b) = 1.
  because: Every rational number has a unique reduced fraction with positive denominator b > 0 and no common factor above 1.
- do: 'Square both sides and clear the denominator: 2 = [[a²|b²]], so a² = 2b². Thus a² is even, which forces a to be even (by contrapositive: odd² is odd).'
  because: Since a² is twice an integer, a cannot be odd.
- do: 'Write a = 2k for some k ∈ ℤ and substitute: (2k)² = 2b², giving 4k² = 2b², so b² = 2k².'
  because: Dividing both sides by 2 reveals that b² is also even.
- do: Since b² is even, b must also be even. Therefore 2 divides both a and b, contradicting gcd(a, b) = 1.
  because: A reduced fraction cannot have numerator and denominator both divisible by 2.
a: Therefore √{2} is irrational.
check: 'Test a close rational candidate such as [[7|5]] = 1.4 in a² = 2b²: 7² = 49 is odd while 2 · 5² = 50 is even, illustrating why no reduced fraction with odd numerator can match 2b² and confirming odd squares stay odd (3² = 9, 5² = 25).'
```

## The trap

In Euclid's proof of infinitely many primes, claiming that N = p₁p₂···pₙ + 1 itself must be prime. N can be composite (for example, 2 · 3 · 5 · 7 · 11 · 13 + 1 = 30031 = 59 · 509); what matters is that every prime factor of N is missing from the finite list.

## Other ways to see it

```quarry-ways
- label: As Euclid's infinitude of primes
  text: Assume only finitely many primes p₁, p₂, ..., pₙ exist, then construct N = p₁p₂···pₙ + 1. Every listed prime leaves remainder 1 when dividing N, yet N ≥ 2 has a least divisor d > 1, and d must be prime (if d were composite, d = ab with 1 < a < d would give a smaller divisor a > 1 of N, contradicting minimality of d), creating an unavoidable contradiction.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Assume finite
        - p₁, ..., pₙ
      - - Build N
        - p₁···pₙ + 1
      - - Check divisors
        - None of pᵢ ∣ N
      - - Contradiction
        - New prime ∣ N
    caption: Euclid's N = p₁···pₙ + 1 has a prime divisor absent from the assumed complete list, yielding a contradiction.
- label: As contrapositive vs contradiction choice
  text: If you start a contradiction proof of P → Q by assuming P and ~Q, and you derive ~P without ever using P until the very last line (P ∧ ~P), you actually wrote a disguised contrapositive proof. Rewrite it cleanly as ~Q → ~P so the target is crystal clear from line one.
```

## Ways to say and write it

```quarry-forms
words: Choose contrapositive when you want one explicit target (~P) to aim for; choose contradiction when any logical clash (such as violating lowest terms or producing an unlisted prime) settles the claim.
sentence: Whenever a hypothesis resists unpacking, flip the implication to its contrapositive or negate the entire statement for contradiction.
math:
- (~Q → ~P) ⇔ (P → Q)
- ((P ∧ ~Q) → False) ⇔ (P → Q)
analogy: Proving a key cannot be inside a locked box by showing that if it were inside, the box would weigh more than its measured weight.
```

## Strategy

```quarry-strategy
title: Drafting and auditing an indirect proof
steps:
- Translate the claim into symbolic form P → Q (or S) first, and apply De Morgan's laws carefully when negating conclusions containing AND, OR, or quantifiers.
- Check whether negating the claim turns a universal statement into a concrete witness to manipulate (since ~(∀x P(x)) gives ∃x ~P(x)), or turns an existence claim into a global constraint (since ~(∃x P(x)) gives ∀x ~P(x)).
- Name the specific violated fact at the end (such as an arithmetic impossibility like 1 = 0, a parity clash, or an ordering violation like 0 < r < 1 for an integer r) instead of stopping on a vague claim of absurdity.
- Verify that every case or algebraic step in the derivation actually uses the assumed negation rather than an unstated extra assumption.
flow:
- ask: When proving 'for n ∈ ℤ, if n² is odd then n is odd', does negating the conclusion ('n is even') give an immediate algebraic formula?
  "yes": 'Use contrapositive: assume n = 2k, expand n² = 4k² = 2(2k²), and conclude n² is even directly.'
  "no": When negating a conclusion still leaves no single target (such as '√{2} is irrational' or 'infinitely many primes exist'), assume the negation and derive a contradiction (for instance, with lowest terms or an unlisted divisor).
```

## Common mistakes

```quarry-counter
- wrong: To prove 'if 4 divides n, then n is even' by contrapositive, assume 4 does not divide n and try to prove n is odd.
  why: Negating both halves without swapping produces the inverse (~P → ~Q), which is not logically equivalent to P → Q (and fails here at n = 6, since 4 does not divide 6 yet 6 is even).
  right: 'Swap and negate both halves to form the contrapositive (~Q → ~P): assume n is odd (n = 2k + 1) and prove 4 does not divide n (since every multiple 4m = 2(2m) is even).'
```

## Tips

- When proving irrationality by contradiction, reduce the assumed fraction a/b to lowest terms (gcd(a, b) = 1, b > 0) before squaring so any shared factor immediately creates a contradiction.
- When a conclusion is a disjunction (P → (Q ∨ R)), negating it via De Morgan's law yields two simultaneous facts (~Q and ~R), which often makes contrapositive much easier than a direct proof.

## Reminders

```quarry-remind
- skill: Propositional logic and truth tables
  text: The contrapositive ~Q → ~P is logically equivalent to P → Q, and ~(P → Q) ⇔ P ∧ ~Q sets up proof by contradiction.
- skill: Direct proofs and proof by cases
  text: Once you state the contrapositive ~Q → ~P, the proof itself proceeds directly from ~Q to ~P using exact definitions.
```

## Practice ladder

```quarry-ladder
- id: discrete-mathematics/proof-techniques-and-induction/contrapositive-and-contradiction/ladder/contrapositive-3n-plus-2-odd
  title: Contrapositive proof on parity
  q: Prove that for any integer n, if 3n + 2 is odd, then n is odd.
  steps:
  - do: 'State the contrapositive: ''If n is even, then 3n + 2 is even.'''
    because: Swapping and negating the halves over ℤ turns 'n is odd' into 'n is even' and '3n + 2 is odd' into '3n + 2 is even', and assuming n = 2k is cleaner than unpacking 3n + 2 = 2m + 1.
  - do: Assume n = 2k for some k ∈ ℤ, then compute 3n + 2 = 3(2k) + 2 = 6k + 2 = 2(3k + 1).
    because: Factoring out 2 displays 3n + 2 as twice an integer.
  - do: Since 3k + 1 ∈ ℤ, 3n + 2 is even, proving the contrapositive and thus the original claim.
    because: An implication is logically equivalent to its contrapositive.
  a: Proved via the contrapositive.
  check: If n = 4 (even), 3(4) + 2 = 14 (even); if 3n + 2 = 17 (odd), then n = 5 (odd).
- id: discrete-mathematics/proof-techniques-and-induction/contrapositive-and-contradiction/ladder/pigeonhole-sum-contrapositive
  title: Contrapositive on a sum of two numbers
  q: Prove that for real numbers x and y, if x + y ≥ 10, then x ≥ 5 or y ≥ 5.
  steps:
  - do: 'Write the contrapositive using De Morgan''s law: if x < 5 and y < 5, then x + y < 10.'
    because: 'Negating ''x ≥ 5 or y ≥ 5'' turns OR into AND: ''x < 5 and y < 5''.'
  - do: 'Assume x < 5 and y < 5, and add the two inequalities: x + y < 5 + 5 = 10.'
    because: Adding two strict inequalities preserves the strict direction.
  a: Proved via the contrapositive.
  check: Any pair summing to 10 or more (like 4 and 6, or 5 and 5) has at least one entry ≥ 5.
- id: discrete-mathematics/proof-techniques-and-induction/contrapositive-and-contradiction/ladder/rational-plus-irrational
  title: Sum of rational and irrational is irrational
  q: Prove by contradiction that if r is rational and x is irrational, then r + x is irrational.
  steps:
  - do: Assume for contradiction that r ∈ ℚ, x ∉ ℚ, and s = r + x is rational.
    because: We negate the conclusion while keeping both hypotheses.
  - do: 'Solve for x: x = s − r.'
    because: Subtracting r isolates the irrational number x.
  - do: Write r = [[a|b]] (a, b ∈ ℤ, b ≠ 0), so −r = [[−a|b]] ∈ ℚ; then x = s − r = s + (−r) ∈ ℚ by closure of ℚ under addition, contradicting x ∉ ℚ.
    because: Negating the integer numerator keeps −r rational, adding two rationals stays rational, and x cannot be both rational and irrational.
  a: Therefore r + x is irrational.
  check: For example, 3 + √{2} is irrational because if 3 + √{2} = q ∈ ℚ then √{2} = q − 3 would be rational.
```

## Flash cards

```quarry-flash
- id: discrete-mathematics/proof-techniques-and-induction/contrapositive-and-contradiction/flash/contrapositive-setup
  q: What do you assume and what do you prove in a contrapositive proof of P → Q?
  a: Assume ~Q and prove ~P.
- id: discrete-mathematics/proof-techniques-and-induction/contrapositive-and-contradiction/flash/contradiction-setup
  q: What do you assume at the start of a proof by contradiction for P → Q?
  a: Assume both P and ~Q, then derive a contradiction.
- id: discrete-mathematics/proof-techniques-and-induction/contrapositive-and-contradiction/flash/key-hypothesis-sqrt2
  q: Which hypothesis about a/b generates the contradiction in the proof that √{2} is irrational?
  a: That a/b is reduced to lowest terms (gcd(a, b) = 1), which clashes with both a and b being even.
```
