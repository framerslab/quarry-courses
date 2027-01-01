---
id: bb552f19-f0da-59d9-b024-ad9d40d2f2a2
slug: predicate-logic-and-quantifiers
title: Predicate logic and quantifiers
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/propositional-and-predicate-logic/predicate-logic-and-quantifiers
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Predicate logic and quantifiers

## In plain words

Checking whether every key on a ring fits a lock or whether at least one key fits goes beyond fixed single claims: here the ring of keys serves as the **domain of discourse** (the collection of values a variable x can take). **Predicate logic** generalizes propositions by introducing **predicates** P(x) over a chosen domain together with two quantifiers: the **universal quantifier** (∀x, meaning 'for every x') and the **existential quantifier** (∃x, meaning 'there exists at least one x'). Quantifier order matters: 'for every integer x there exists an integer y with y > x' is True, whereas reversing the quantifiers makes it False.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      U[NOT all x: P x] --> E[Some x: NOT P x]
      EX[NOT some x: P x] --> UN[All x: NOT P x]
      E --> W((Needs 1 counterexample))
      UN --> A(("Show ~P(x) for arbitrary x in domain"))
  title: Quantifier negation flip
caption: 'Pushing negation through a quantifier swaps the quantifier and negates the predicate: negating ∀x P(x) produces an existential counterexample claim ∃x ~P(x), while negating ∃x P(x) produces a universal denial ∀x ~P(x) proved for an arbitrary x in the domain.'
```

![Quantifier negation flip. NOT all x: P x leads to Some x: NOT P x. Some x: NOT P x leads to Needs 1 counterexample. NOT some x: P x leads to All x: NOT P x. All x: NOT P x leads to Show ~P(x) for arbitrary x in domain. Needs 1 counterexample and Show ~P(x) for arbitrary x in domain have round ends.](./assets/diagrams/predicate-logic-and-quantifiers-picture-1.svg)

## Why it works

Propositional logic can treat a claim like 'every even integer above 2 is a sum of two primes' only as one opaque atomic proposition, unable to represent or negate its internal quantifier structure over an infinite domain, and for finite collections of changing size it would require a separate conjunction for each size. Quantifiers let one formula represent, negate, and prove requirements like 'every database record has a unique key' uniformly over arbitrary domains.

## The rule

Universal claims ∀x P(x) fail on a single counterexample, while existential claims ('there exists x with P(x)') succeed on a single witness. Negating a quantifier flips it and negates the predicate: ~(∀x P(x)) ⇔ 'there exists x with ~P(x)'.

## How to do it

1. Name the domain of discourse explicitly (such as ℕ, ℤ, or ℝ), because the same quantified sentence can change truth value across domains.
2. Pair ∀ with implication (→) when restricting to a subdomain: over ℤ, 'All primes above 2 are odd' becomes ∀x ∈ ℤ ((Prime(x) ∧ x > 2) → Odd(x)).
3. Pair an existential claim with conjunction (∧) when restricting: over ℤ, 'Some even number is prime' becomes ∃x ∈ ℤ (Even(x) ∧ Prime(x)).
4. Read nested quantifiers strictly from left to right: inner variables may depend on outer variables, never the reverse.
5. Push negation past each quantifier one at a time, flipping universal to existential and existential to universal.

## Table

```quarry-table
head:
- Statement
- When True
- When False
- Negation
rows:
- - ∀x P(x)
  - P(x) holds for every x in domain
  - One counterexample c has ~P(c)
  - There exists x with ~P(x)
- - There exists x with P(x)
  - At least one witness c has P(c)
  - ~P(x) holds for every x
  - ∀x ~P(x)
- - '∀x, there exists y: Q(x, y)'
  - For each x, at least one matching y exists (the same y may work for multiple x)
  - Some x has no matching y
  - 'There exists x: ∀y ~Q(x, y)'
- - 'There exists y: ∀x Q(x, y)'
  - One single y works for every x
  - Every y fails for at least one x
  - '∀y, there exists x: ~Q(x, y)'
```

## Worked example

```quarry-example
id: discrete-mathematics/propositional-and-predicate-logic/predicate-logic-and-quantifiers/example
title: Comparing quantifier order over the integers
q: Over the domain of integers ℤ, determine the truth value of (a) ∀x, there exists y such that x + y = 0, and (b) there exists y such that ∀x, x + y = 0.
steps:
- do: 'Test (a): given any integer x, choose y = −x, which also lies in ℤ.'
  because: Because y sits inside ∀x, the choice of y is allowed to depend on x.
- do: Compute x + (−x) = 0, which holds for every x ∈ ℤ, so (a) is True.
  because: Every integer has an additive inverse.
- do: 'Test (b): suppose one fixed integer y works for all x. Checking x = 0 forces y = 0, yet at x = 1 we get 1 + 0 = 1 ≠ 0.'
  because: An outer existential choice y must work simultaneously for every x.
- do: Conclude that (b) is False because no single integer cancels every integer at once.
  because: No single fixed integer y can satisfy both 0 + y = 0 (requiring y = 0) and 1 + y = 0 (requiring y = −1) simultaneously.
a: (a) True; (b) False
check: 'Verify both parts directly: in (a), for every x ∈ ℤ, subtracting x from x + y = 0 gives the unique integer solution y = −x; in (b), for any fixed candidate y ∈ ℤ, picking x = 1 − y ∈ ℤ yields x + y = 1 ≠ 0, confirming the negation ∀y ∃x (x + y ≠ 0).'
```

## The trap

Pairing an existential quantifier with implication (→) instead of conjunction (∧) when requiring a witness to satisfy both a class restriction and a property, or assuming that swapping ∀x and 'there exists y' keeps the same meaning.

## Other ways to see it

```quarry-ways
- label: As a two-player game
  text: Picture proving a nested statement against an adversary. Whenever you see ∀x, the adversary picks the worst-case x; whenever you see 'there exists y', you pick a witness y that may depend on every earlier choice. Choosing y after the adversary picks x (∀x ∃y) gives more flexibility than committing to one existentially quantified y up front before ∀x (∃y ∀x).
- label: As domain comparisons
  text: 'Compare the same sentence ''∃x (x² = 4)'' across domains: False over the odd integers (since 2 and −2 are even) and False over integers strictly above 2 (since x ≥ 3 implies x² ≥ 9 > 4), yet True over all integers ℤ with witnesses x = 2 and x = −2. Changing the domain can change the truth value without touching a single logical symbol.'
  visual:
    kind: value_rows
    params:
      headings:
      - Domain
      - 'Some x: x² = 4'
      - Witness
      rows:
      - - Odd integers
        - "False"
        - none
      - - Integers > 2
        - "False"
        - none
      - - All integers ℤ
        - "True"
        - x = 2 or −2
      focus:
      - 3
    caption: The truth of an existential statement depends directly on the chosen domain of discourse.
```

## Ways to say and write it

```quarry-forms
words: Negating 'all primes are odd' changes 'all' to 'some' and negates 'is odd' (among integers, not odd means even), giving 'some prime is even', where the prime 2 is both a counterexample to the universal claim and a witness to its negation.
sentence: Reading nested quantifiers left to right distinguishes ∀x ∈ ℤ ∃y ∈ ℤ (x + y > 0) (True, choosing y = 1 − x) from ∃y ∈ ℤ ∀x ∈ ℤ (x + y > 0) (False, since for any fixed y, picking x = −y gives x + y = 0).
math:
- ~(∀x (A(x) → B(x))) ⇔ ∃x (A(x) ∧ ~B(x))
- (∃y ∀x Q(x, y)) → (∀x ∃y Q(x, y))
analogy: Saying 'not every key opens this lock' means 'at least one key fails to open it', not 'every key fails'.
```

## Strategy

```quarry-strategy
title: Negating a multi-quantifier statement
steps:
- Start with a statement already in prefix form (all quantifiers leading the formula, as in ∀x ∃y Q(x, y)); if a quantifier appears inside a compound subformula instead, apply propositional equivalences (such as ~(a → b) ⇔ a ∧ ~b and De Morgan's laws) to push negation inward step by step rather than moving quantifiers outward.
- Move ~ across each quantifier left to right, flipping ∀ to 'there exists' and 'there exists' to ∀.
- Negate the inner propositional body using De Morgan's laws and ~(p → q) ⇔ p ∧ ~q.
- Read the negated result back into plain English to verify it says the exact logical opposite.
flow:
- ask: Is the inner body an implication A(x) → B(x) or a biconditional A(x) ↔ B(x)?
  "yes": Negate A(x) → B(x) to A(x) ∧ ~B(x) (hypothesis holds while conclusion fails); negate A(x) ↔ B(x) to (A(x) ∧ ~B(x)) ∨ (~A(x) ∧ B(x)) (the two sides take different truth values).
  "no": Apply De Morgan's laws to an inner conjunction or disjunction, negate an atomic P(x) to ~P(x), and cancel double negation on ~P(x) to P(x).
```

## Common mistakes

```quarry-counter
- wrong: '''Some integer is both even and prime'' translates to ''there exists x ∈ ℤ such that Even(x) → Prime(x)''.'
  why: Any odd integer like x = 9 makes Even(9) False, which makes False → Prime(9) vacuously True even if no even prime existed.
  right: 'Use conjunction under existential quantifiers: ''there exists x ∈ ℤ such that Even(x) ∧ Prime(x)''.'
- wrong: The negation of 'All birds fly' is 'No birds fly'.
  why: Both claims can be False at the same time when some birds fly and penguins do not.
  right: The negation of 'All birds fly' is 'At least one bird does not fly'.
```

## Tips

- Before proving or disproving a quantified claim, test small sample inputs that belong to the stated domain (such as 0, 1, or −1 when the domain is ℤ): one failing domain element refutes ∀x P(x), while one passing domain element proves ∃x P(x).
- Never commute mixed quantifiers (∀ and existential) without checking whether the inner value depends on the outer one.

## Reminders

```quarry-remind
- skill: Propositional logic and truth tables
  text: De Morgan's laws flip AND and OR under negation, and ~(p → q) ⇔ p ∧ ~q guides how we negate universal conditionals.
```

## Practice ladder

```quarry-ladder
- id: discrete-mathematics/propositional-and-predicate-logic/predicate-logic-and-quantifiers/ladder/negating-universal-implication
  title: Negating a universal conditional
  q: Negate the claim 'Every positive integer divisible by 6 is divisible by 4' and find a counterexample.
  steps:
  - do: 'Write formally over positive integers: ∀n (6 divides n → 4 divides n).'
    because: Restricted universal claims use implication.
  - do: 'Push negation inward: ''There exists a positive integer n such that 6 divides n and 4 does not divide n.'''
    because: Flip ∀ to existential and rewrite ~(p → q) as p ∧ ~q.
  - do: 'Pick n = 6: 6 divides 6, while 4 does not divide 6.'
    because: One witness makes the negation True and disproves the original claim.
  a: 'Negation: There exists a positive integer divisible by 6 that is not divisible by 4 (witness: n = 6).'
  check: "6 = 6 · 1 and 6 ÷ 4 leaves remainder 2, confirming n = 6 is a valid counterexample."
- id: discrete-mathematics/propositional-and-predicate-logic/predicate-logic-and-quantifiers/ladder/translating-existential-restriction
  title: Choosing ∧ versus → under quantifiers
  q: Translate 'Some real number is both positive and greater than its square' into predicate logic over ℝ.
  steps:
  - do: Identify the existential quantifier ('some real number x') and the two conditions x > 0 and x² < x.
    because: Separating the quantifier from the two conditions lets us verify that both predicates are defined on ℝ and choose the right connective to join them.
  - do: 'Combine the properties with ∧: ''∃x ∈ ℝ (x > 0 ∧ x² < x)''.'
    because: Using → instead of ∧ would make x > 0 → x² < x vacuously True for any x ≤ 0 (such as x = −1), even if no positive solution existed.
  - do: 'Verify truth with witness x = [[1|4]]: [[1|4]] > 0 and ([[1|4]])² = [[1|16]] < [[1|4]].'
    because: One valid witness in ℝ proves the existential statement True.
  a: ∃x ∈ ℝ (x > 0 ∧ x² < x) (True, witness x = [[1|4]]).
  check: At x = [[1|4]], [[1|4]] > 0 and ([[1|4]])² = [[1|16]] < [[1|4]], so both conjuncts hold; at any negative input such as x = −1, the conjunction is False rather than vacuously True.
- id: discrete-mathematics/propositional-and-predicate-logic/predicate-logic-and-quantifiers/ladder/vacuous-truth-false-hypothesis
  title: Checking vacuous truth
  q: Determine whether '∀x ∈ ℤ, if x² = −1 then x = 99' is True or False.
  steps:
  - do: 'Show that the hypothesis x² = −1 fails for every x ∈ ℤ: every integer satisfies x² ≥ 0, whereas −1 < 0, so x² = −1 is False for every x ∈ ℤ.'
    because: Squaring any positive, zero, or negative integer always produces a nonnegative integer.
  - do: Conclude the implication is True for every x ∈ ℤ, so the universal claim is vacuously True.
    because: False → q is True for every x ∈ ℤ, leaving zero counterexamples.
  a: True (vacuously true)
  check: Its negation 'there exists x ∈ ℤ with x² = −1 and x ≠ 99' has no integer witness, so the negation is False.
```

## Flash cards

```quarry-flash
- id: discrete-mathematics/propositional-and-predicate-logic/predicate-logic-and-quantifiers/flash/negate-universal-statement
  q: What is the logical negation of ∀x P(x)?
  a: There exists x in the domain such that ~P(x).
- id: discrete-mathematics/propositional-and-predicate-logic/predicate-logic-and-quantifiers/flash/connective-for-existential
  q: Over a domain of all people (not restricted to students), why should 'Some student passed' translate as ∃x (Student(x) ∧ Passed(x)) rather than ∃x (Student(x) → Passed(x))?
  a: Because with →, any non-student makes Student(x) False and therefore makes the implication vacuously True without any student passing (whereas if the domain already consists only of students, ∃x Passed(x) suffices).
- id: discrete-mathematics/propositional-and-predicate-logic/predicate-logic-and-quantifiers/flash/swapping-mixed-quantifiers
  q: 'Which is stronger: ''there exists y such that ∀x Q(x, y)'' or ''∀x, there exists y such that Q(x, y)''?'
  a: '''There exists y such that ∀x Q(x, y)'' is stronger because one single y must work for every x.'
```
