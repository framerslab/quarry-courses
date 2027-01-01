---
id: "55819b03-49a1-5540-b8ed-2acd12c96fa5"
slug: divisibility-and-prime-factorization
title: Divisibility and prime factorization
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/number-theory-and-modular-arithmetic/divisibility-and-prime-factorization
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Divisibility and prime factorization

## In plain words

Picture sorting a pile of items into equal groups of size b with a small leftover pile smaller than b: when zero leftovers remain, b **divides** the total (written b ∣ a). Even for negative totals, picking the right group count leaves a unique nonnegative leftover, and every whole number from 2 upward breaks into one unique collection of prime building blocks.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      N84[84] --> N4[4]
      N84 --> N21[21]
      N4 --> P2A((2))
      N4 --> P2B((2))
      N21 --> P3((3))
      N21 --> P7((7))
  title: One prime factor tree of 84 (unique multiset of prime leaves)
caption: 'Splitting 84 in any order (starting with 4 · 21 or 7 · 12) always terminates at the exact same multiset of prime leaves: 2² · 3 · 7.'
```

![One prime factor tree of 84 (unique multiset of prime leaves). 84 leads to 4 and 21. 4 leads to the first 2 and the second 2. 21 leads to 3 and 7. The first 2, the second 2, 3 and 7 stand in circles.](./assets/diagrams/divisibility-and-prime-factorization-picture-1.svg)

## Why it works

Unique prime factorization turns multiplicative questions about integers into exponent comparisons. Knowing that any composite n must have a prime factor at most √{n} shrinks primality testing drastically, and the Division Algorithm defines the exact remainders that make modular arithmetic possible.

## The rule

For every integer a and positive integer b, there are unique integers q and r with a = bq + r and 0 ≤ r < b. Every integer n ≥ 2 has a unique prime factorization up to factor order, and every composite integer n has a prime divisor p ≤ √{n}.

## How to do it

1. Check divisibility directly through the definition b = ak (never confuse the vertical bar 'a ∣ b' with the fraction a/b).
2. Use the linear-combination rule: if d ∣ a and d ∣ b, then d ∣ (ma + nb) for all integers m and n.
3. Apply the Division Algorithm with 0 ≤ r < b: choose q as the greatest integer with bq ≤ a (equivalently, if a calculator truncates a/b toward zero by dropping the fractional part, subtract 1 from q only when a negative dividend leaves a negative remainder; for −14 divided by 7, exact division already gives q = −2 and r = 0).
4. Test primality of an integer n ≥ 2 by trial dividing only by primes p with p² ≤ n (equivalently p ≤ √{n}).
5. For positive integers a and b, gcd(a, b) is the greatest positive integer dividing both a and b, and lcm(a, b) is the smallest positive integer divisible by both a and b; from their prime factorizations, take the minimum exponent at each prime for gcd(a, b) and the maximum exponent for lcm(a, b) (treating any absent prime as exponent 0, and 1 as the empty product with all exponents 0), then check gcd(a, b) · lcm(a, b) = ab.
6. Extend gcd and lcm to signed and zero inputs: for nonzero signed integers, factor |a| and |b| and verify gcd(a, b) · lcm(a, b) = |ab|; when either input is 0, apply gcd(a, 0) = |a| and the standard convention lcm(a, 0) = lcm(0, b) = 0 (since no positive common multiple exists when an input is 0).

## Table

```quarry-table
head:
- Property / Theorem
- Statement
- Why it matters
rows:
- - Linear combination
  - d ∣ a ∧ d ∣ b ⇒ d ∣ (ma + nb)
  - Foundation of Euclid's GCD algorithm
- - Division Algorithm
  - a = bq + r with unique q, r ∈ ℤ and 0 ≤ r < b (b > 0)
  - Defines a div b and a mod b uniquely
- - Trial division bound
  - Composite n ⇒ some prime p ≤ √{n} divides n
  - 'Practical savings: for an input near 1,000 (such as 997, where 31² = 961 < 997 < 32²), you test only the 11 primes up to 31 instead of hundreds of candidates'
- - Fundamental Theorem of Arithmetic
  - Every integer n ≥ 2 is a unique product of primes up to order
  - Makes gcd, lcm, and prime exponents well-defined
```

## Worked example

```quarry-example
id: discrete-mathematics/number-theory-and-modular-arithmetic/divisibility-and-prime-factorization/example
title: Testing primality of 127 using the √{n} bound
q: Determine whether 127 is prime or composite using trial division up to √{127}.
steps:
- do: 'Bound √{127}: since 11² = 121 ≤ 127 < 144 = 12², we only need to test primes p ≤ 11.'
  because: If 127 were composite, it would factor as 127 = ab with integers 1 < a ≤ b, forcing a² ≤ ab = 127 < 12² so a ≤ 11; any prime divisor p of a then also divides 127 and satisfies p ≤ a ≤ 11.
- do: 'List all primes ≤ 11: 2, 3, 5, 7, and 11.'
  because: Testing composite divisors like 4, 6, 8, 9, 10 is redundant once primes are checked.
- do: 'Divide 127 by each prime: 127 = 2 · 63 + 1 (not 2); 127 = 3 · 42 + 1 (not 3); 127 = 5 · 25 + 2 (not 5); 127 = 7 · 18 + 1 (not 7); 127 = 11 · 11 + 6 (not 11).'
  because: By the division algorithm, a divisor divides 127 if and only if the remainder is 0, so each nonzero remainder rules out that prime as a factor of 127.
- do: Conclude that 127 is prime.
  because: Zero prime divisors ≤ √{127} guarantees 127 has no nontrivial divisors at all.
a: "127 is prime."
check: 'Verify each candidate prime by nearby multiples: 127 is odd (not divisible by 2), 127 sits between consecutive multiples 126 = 3 · 42 and 129 = 3 · 43 (not divisible by 3), 127 sits between 125 = 5 · 25 and 130 = 5 · 26 (not divisible by 5), 127 = 140 − 13 sits 13 below 7 · 20 with 7 not dividing 13 (not divisible by 7), and 127 = 121 + 6 sits 6 above 11² (not divisible by 11); since the next prime is 13 with 13² = 169 > 127, no prime divisor at or below √{127} divides 127, proving 127 is prime.'
```

## The trap

Writing a ∣ b when you mean the fraction a/b (a ∣ b is a True/False proposition, not a number) or letting a remainder r be negative when dividing a negative integer.

## Other ways to see it

```quarry-ways
- label: As equal groups plus remainder
  text: 'Dividing 23 by 5 fills 4 complete groups of 5 with 3 left over: 23 = 5 · 4 + 3 with 0 ≤ 3 < 5.'
  visual:
    kind: grouped_marks
    params:
      groups: 4
      solid: 5
      open: 0
      loose: 3
      label: Groups
    caption: Four groups of 5 plus 3 loose marks picture the Division Algorithm 23 = 5 · 4 + 3.
- label: As why the √{n} cutoff must include equality
  text: 'Stopping strictly below √{n} misses squares of primes: for n = 49 = 7², none of 2, 3, or 5 divides 49, so stopping at p < √{49} = 7 would falsely call 49 prime. Because 7 is the sole prime divisor of 49, testing p ≤ √{n} (equivalently p² ≤ n) is both necessary and sufficient.'
- label: As why 1 is excluded from the primes
  text: If 1 counted as prime, 6 = 2 · 3 = 1 · 2 · 3 = 1² · 2 · 3 would have infinitely many prime factorizations, breaking the uniqueness half of the Fundamental Theorem of Arithmetic.
```

## Ways to say and write it

```quarry-forms
words: Write two positive integers in prime-exponent form to read divisibility (every prime exponent in the divisor is at most the dividend's), compute gcd by taking the minimum of each prime's exponent, and compute lcm by taking the maximum; because min(e, f) + max(e, f) = e + f for every prime, gcd(a, b) · lcm(a, b) = ab follows directly.
sentence: A positive integer n is a perfect square iff every prime exponent in its factorization is even, which by the divisor-count product (e₁ + 1)···(e_{k} + 1) happens iff n has an odd number of positive divisors.
math:
- a = bq + r, 0 ≤ r < b
- n = p₁^{e₁} · p₂^{e₂} · ... · p_{k}^{e_{k}}
- gcd(a, b) · lcm(a, b) = ab (a, b > 0)
analogy: 'Prime factorization acts like an exponent barcode over the primes (2, 3, 5, 7, ...): 12 is (2, 1, 0, 0, ...) and 18 is (1, 2, 0, 0, ...), so multiplying two integers adds their bars componentwise while gcd takes the shorter bar and lcm takes the taller bar at every prime.'
```

## Strategy

```quarry-strategy
title: Testing whether an integer n is prime
steps:
- 'Rule out edge cases before dividing: integers below 2 (including 1, 0, and negatives) are neither prime nor composite, and any even integer above 2 is immediately composite.'
- Stop at the first prime divisor p ≤ √{n} (recording p and continuing on n / p if you need the full prime factorization), or declare n prime once every prime p with p² ≤ n leaves a nonzero remainder.
flow:
- ask: Does any prime p ≤ √{n} divide n?
  "yes": n is composite; factor out p and repeat on n / p to get the full prime factorization.
  "no": n is prime (assuming n ≥ 2); if you arrived here while factoring a larger number, record this final prime factor n to complete its prime factorization.
```

## Common mistakes

```quarry-counter
- wrong: "3 ∣ 12 = 4."
  why: "3 ∣ 12 is the true statement '3 divides 12', whereas 12 ÷ 3 = 4 is the numeric quotient."
  right: Write '3 ∣ 12 because 12 = 3 · 4'.
```

## Tips

- Read a ∣ b aloud as 'a divides b' (divisor on the left, multiple on the right; the divisor need not be smaller than the multiple, since 5 ∣ 5 and 5 ∣ 0 both hold).
- To count all positive divisors of p₁^{e₁} · ... · p_{k}^{e_{k}}, multiply (e₁ + 1)···(e_{k} + 1).

## Reminders

```quarry-remind
- skill: Strong induction and invariants
  text: Strong induction proved every integer n ≥ 2 factors into primes; Euclid's lemma in the next lesson locks in uniqueness.
```

## Practice ladder

```quarry-ladder
- id: discrete-mathematics/number-theory-and-modular-arithmetic/divisibility-and-prime-factorization/ladder/linear-combination-divisibility-proof
  title: Proving the linear-combination divisibility rule
  q: Prove that if d ∣ a and d ∣ b, then d ∣ (3a − 5b).
  steps:
  - do: 'Unpack d ∣ a and d ∣ b: write a = dk and b = dm for integers k and m.'
    because: By the definition of divisibility, d ∣ a provides an integer quotient k with a = dk, and d ∣ b provides an integer quotient m with b = dm (distinct letters since the quotients need not match).
  - do: 'Substitute: 3a − 5b = 3(dk) − 5(dm) = d(3k − 5m).'
    because: Factor out the common divisor d.
  - do: Since 3k − 5m ∈ ℤ, d ∣ (3a − 5b).
    because: "3a − 5b equals d times an integer."
  a: d ∣ (3a − 5b) proved directly.
  check: For any nonzero d and integers k, m with a = dk and b = dm, the quotient (3a − 5b)/d simplifies to 3(a/d) − 5(b/d) = 3k − 5m, which is an integer because integers are closed under multiplication and subtraction (for instance, d = 4, a = 12, b = 8 gives k = 3, m = 2, and (36 − 40)/4 = −1 = 3(3) − 5(2)).
- id: discrete-mathematics/number-theory-and-modular-arithmetic/divisibility-and-prime-factorization/ladder/prime-factorization-of-360
  title: Unique prime factorization and divisor count
  q: Find the prime factorization of 360 and count all its positive divisors.
  steps:
  - do: 'Factor step by step: 360 = 36 · 10 = (4 · 9)(2 · 5) = 2³ · 3² · 5¹.'
    because: Replacing 4 = 2² and 9 = 3² turns (4 · 9)(2 · 5) into (2² · 3²)(2¹ · 5¹), combining 2² · 2¹ = 2³ to give 2³ · 3² · 5¹, and factoring stops because 2, 3, and 5 are all prime.
  - do: Count positive divisors using exponents (e₁ + 1)(e₂ + 1)(e₃ + 1) = (3 + 1)(2 + 1)(1 + 1) = 4 · 3 · 2 = 24.
    because: Any positive divisor 2^{a} · 3^{b} · 5^{c} chooses a ∈ {0..3}, b ∈ {0..2}, c ∈ {0..1} independently.
  a: "360 = 2³ · 3² · 5, with 24 positive divisors."
  check: "8 · 9 · 5 = 360 confirms the factorization, and listing the 12 divisor pairs (1, 360), (2, 180), (3, 120), (4, 90), (5, 72), (6, 60), (8, 45), (9, 40), (10, 36), (12, 30), (15, 24), and (18, 20) confirms 24 positive divisors."
- id: discrete-mathematics/number-theory-and-modular-arithmetic/divisibility-and-prime-factorization/ladder/gcd-lcm-product-identity
  title: Finding LCM from GCD without factoring
  q: Given gcd(84, 120) = 12, compute lcm(84, 120).
  steps:
  - do: 'Use gcd(a, b) · lcm(a, b) = ab: lcm(84, 120) = [[84 · 120|12]].'
    because: At each prime p, min(e, f) + max(e, f) = e + f.
  - do: 'Cancel 12 into 120 first: 84 · 10 = 840.'
    because: Simplifying before multiplying keeps arithmetic small.
  a: "840"
  check: "84 = 2² · 3 · 7 and 120 = 2³ · 3 · 5 give max powers 2³ · 3 · 5 · 7 = 840."
```

## Flash cards

```quarry-flash
- id: discrete-mathematics/number-theory-and-modular-arithmetic/divisibility-and-prime-factorization/flash/remainder-range-division-algorithm
  q: In the Division Algorithm a = bq + r (b > 0), what inequality must r satisfy?
  a: "0 ≤ r < b."
- id: discrete-mathematics/number-theory-and-modular-arithmetic/divisibility-and-prime-factorization/flash/trial-division-cutoff
  q: Up to what value must you test prime divisors to prove an integer n ≥ 2 is prime?
  a: Up to √{n}.
- id: discrete-mathematics/number-theory-and-modular-arithmetic/divisibility-and-prime-factorization/flash/divisor-count-formula
  q: How many positive divisors does 2⁴ · 5² have?
  a: (4 + 1)(2 + 1) = 15 positive divisors.
```
