---
id: b0181eb3-e59e-5138-89dc-794a4df70833
slug: practice
title: 'Logic and Boolean algebra: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/propositional-and-predicate-logic
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Logic and Boolean algebra: practice

## Worked examples

```quarry-examples
- id: discrete-mathematics/propositional-and-predicate-logic/example/access-control-de-morgan
  title: Simplifying a server access-control rule
  q: A firewall blocks a request if and only if the access rule 'the token is valid AND (the user is an admin OR the IP is allowlisted)' fails. Write the blocking condition without an outer negation.
  steps:
  - do: Let t = valid token, a = admin, i = allowlisted IP. Access is t ∧ (a ∨ i); because the firewall blocks exactly when access fails, blocking is ~(t ∧ (a ∨ i)).
    because: '''Blocks if and only if the access rule fails'' makes blocking the exact negation of access.'
  - do: 'Apply De Morgan''s law to the outer AND: ~t ∨ ~(a ∨ i).'
    because: Negating a conjunction yields the disjunction of the negations.
  - do: Apply De Morgan's law to ~(a ∨ i) to get ~t ∨ (~a ∧ ~i).
    because: Negating an OR flips it to AND of the negations.
  a: Block if the token is invalid, OR (the user is not an admin AND the IP is not allowlisted).
  check: 'Check both directions: if ~t holds (invalid token) or (~a ∧ ~i) holds (neither admin nor allowlisted), then t ∧ (a ∨ i) is False and the firewall blocks the request. Conversely, if ~t ∨ (~a ∧ ~i) is False, then t is True and at least one of a or i is True, so t ∧ (a ∨ i) is True and the firewall does not block the request.'
- id: discrete-mathematics/propositional-and-predicate-logic/example/negating-epsilon-delta-style-claim
  title: Negating a nested quantified inequality
  q: 'For a real-valued function f : ℝ → ℝ, negate the statement: ''∀M > 0, there exists x ∈ ℝ such that f(x) > M''.'
  steps:
  - do: Flip the outer universal quantifier ∀M > 0 to 'there exists M > 0'.
    because: By ~(∀M (M > 0 → P(M))) ⇔ ∃M (M > 0 ∧ ~P(M)), negating a restricted universal claim keeps the domain bound M > 0 intact while flipping ∀ to ∃.
  - do: Flip the inner existential 'there exists x ∈ ℝ' to '∀x ∈ ℝ'.
    because: Negating an existential claim asserts failure across the entire domain.
  - do: Negate the inequality f(x) > M to f(x) ≤ M.
    because: The strict negation of > on real numbers is ≤.
  a: There exists M > 0 such that ∀x ∈ ℝ, f(x) ≤ M.
  check: 'Verify both directions: if f has any real upper bound B, then M = max(1, B) > 0 is a positive upper bound satisfying ∀x ∈ ℝ, f(x) ≤ M (making the negation True and the original False); conversely, a positive upper bound M prevents any x ∈ ℝ from satisfying f(x) > M, while if none exists, every M > 0 has a witness x ∈ ℝ with f(x) > M.'
- id: discrete-mathematics/propositional-and-predicate-logic/example/majority-vote-dnf
  title: Designing a three-input majority circuit
  q: Find a simplified DNF for M(x, y, z) that outputs 1 whenever at least two of the three binary inputs are 1.
  steps:
  - do: 'List the four 1-rows: (1,1,0), (1,0,1), (0,1,1), and (1,1,1), giving xy~z + x~yz + ~xyz + xyz.'
    because: Each row with two or three 1s contributes one minterm.
  - do: Combine xyz with each of the other three minterms using idempotence (xyz = xyz + xyz + xyz).
    because: Duplicating xyz lets each pair factor out two variables.
  - do: 'Factor each pair: xy(~z + z) + xz(~y + y) + yz(~x + x) = xy + xz + yz.'
    because: Each complementary sum equals 1.
  a: xy + xz + yz
  check: Whenever at least two inputs equal 1, their pairwise product equals 1 so xy + xz + yz = 1; whenever at most one input equals 1 (including the all-zero row (0, 0, 0)), every pair contains at least one 0, so all three pairwise products equal 0 and the sum is 0.
```

## Traps

```quarry-traps
- 'Diagnostic check (grouping): Do (p → q) → r and p → (q → r) share the same truth table? At (F, T, F), the first is False while the second is True, so always parenthesize chained implications.'
- 'Diagnostic check (quantifier distribution): Does ∀x (P(x) ∨ Q(x)) match (∀x P(x)) ∨ (∀x Q(x))? Over ℤ with Even(x) and Odd(x), the first is True while the second is False.'
- 'Diagnostic check (witness scope): Can a fresh witness name c from Existential Instantiation appear in the final conclusion? No: apply Existential Generalization and discharge P(c) before exiting the subderivation.'
- 'Diagnostic check (soundness vs validity): Does having true premises and a true conclusion guarantee an argument is valid? No: validity requires no assignment to make all premises True and the conclusion False.'
- 'Diagnostic check (DNF structure): Does factoring xy + xz into x(y + z) keep the expression in DNF? No: x(y + z) is a product containing a sum rather than a sum of products.'
- 'Diagnostic check (zero-input constants): Can a circuit of NAND gates alone with zero input wires produce the constant 1? No: functional completeness for {NAND} and {NOR} applies to positive-arity functions unless a constant source is supplied.'
```

## Quick checks

```quarry-quick
- id: discrete-mathematics/propositional-and-predicate-logic/quick/truth-value-false-implies-false
  q: For which truth assignments (p, q, r) do (p → q) → r and p → (q → r) disagree?
  a: 'At (F, T, F) and (F, F, F): whenever p = F and r = F, (F → q) → F = T → F = F, whereas F → (q → F) = T.'
- id: discrete-mathematics/propositional-and-predicate-logic/quick/contrapositive-of-implication
  q: Write the contrapositive of p → ~q.
  a: q → ~p (swap and negate both sides, simplifying ~(~q) to q).
- id: discrete-mathematics/propositional-and-predicate-logic/quick/negate-existential-prime
  q: Negate 'There exists an even integer greater than 2 that is prime'.
  a: Every even integer greater than 2 is not prime (composite).
- id: discrete-mathematics/propositional-and-predicate-logic/quick/nested-quantifier-order
  q: Over ℕ, is 'there exists y such that ∀x, x ≤ y' True or False?
  a: False, because there is no largest natural number.
- id: discrete-mathematics/propositional-and-predicate-logic/quick/apply-modus-tollens
  q: From 'If n is divisible by 10 then n is even' and 'n is odd' (for an integer n), what follows by modus tollens?
  a: n is not divisible by 10.
- id: discrete-mathematics/propositional-and-predicate-logic/quick/apply-disjunctive-syllogism
  q: From (~a ∨ b) and a, what follows by disjunctive syllogism?
  a: b, because a contradicts ~a.
- id: discrete-mathematics/propositional-and-predicate-logic/quick/minterm-for-011
  q: Write the minterm for (x, y, z) = (0, 1, 1).
  a: ~x · y · z.
- id: discrete-mathematics/propositional-and-predicate-logic/quick/boolean-simplify-absorption
  q: Simplify (x + y)(x + ~y) using Boolean algebra.
  a: x, because x + (y · ~y) = x + 0 = x.
```
