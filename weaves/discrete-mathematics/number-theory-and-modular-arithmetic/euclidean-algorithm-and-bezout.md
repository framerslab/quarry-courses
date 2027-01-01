---
id: "3ed1365b-41de-534a-a656-a5413504c183"
slug: euclidean-algorithm-and-bezout
title: Euclidean algorithm and Bézout
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/number-theory-and-modular-arithmetic/euclidean-algorithm-and-bezout
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Euclidean algorithm and Bézout

## In plain words

Imagine measuring water with two unmarked jugs: repeatedly pouring full multiples of the smaller jug out of the larger jug shrinks the leftover amount without ever changing the smallest positive volume obtainable by combining fills and pours of the two jug sizes. The **Euclidean algorithm** repeats that remainder step to find **gcd(a, b)** without factoring, and reversing those pours in the **Extended Euclidean algorithm** builds **Bézout coefficients** s, t ∈ ℤ satisfying sa + tb = gcd(a, b).

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart LR
      S1[252, 105] -->|252 = 2x105 + 42| S2[105, 42]
      S2 -->|105 = 2x42 + 21| S3[42, 21]
      S3 -->|42 = 2x21 + 0| S4((gcd = 21))
  title: Euclidean algorithm remainder chain
caption: Three divisions shrink (252, 105) to (21, 0), revealing gcd(252, 105) = 21 with zero factoring.
```

![Euclidean algorithm remainder chain. 252, 105 leads to 105, 42 (252 = 2x105 + 42). 105, 42 leads to 42, 21 (105 = 2x42 + 21). 42, 21 leads to gcd = 21 (42 = 2x21 + 0). gcd = 21 stands in a circle.](./assets/diagrams/euclidean-algorithm-and-bezout-picture-1.svg)

## Why it works

Any common divisor d of a and b also divides r = a − bq, and any common divisor of b and r also divides a = bq + r, so replacing (a, b) with (b, r) preserves the entire set of common divisors and shrinks huge inputs in O(log b) divisions without factoring. Reversing those divisions through Bézout's identity computes modular inverses for RSA keys and proves Euclid's lemma.

## The rule

For b > 0, gcd(a, b) = gcd(b, a mod b), stopping at gcd(d, 0) = |d| (which equals d when d ≥ 0 at the end of the remainder algorithm). Back-substituting each remainder r = a − bq expresses gcd(a, b) = sa + tb, and gcd(a, b) = 1 iff 1 = sa + tb for some s, t ∈ ℤ.

## How to do it

1. Handle zero inputs directly: if b = 0 and a ≠ 0, then gcd(a, 0) = |a| with Bézout coefficients s = 1 (if a > 0) or s = −1 (if a < 0) and t = 0; if a = 0 and b ≠ 0, then gcd(0, b) = |b| with s = 0 and t = 1 (if b > 0) or t = −1 (if b < 0); if a = b = 0, then gcd(0, 0) = 0 with s = t = 0.
2. For nonzero inputs a and b, normalize to positive integers (a', b') = (|a|, |b|) (recording the original signs and whether you swap so a' ≥ b' to save at most one step), then divide a' by b' to write a' = b'q + r with 0 ≤ r < b'.
3. Replace (a', b') with (b', r) and repeat until a division leaves remainder 0; the GCD is the divisor in that final exact division (equivalently, the first entry of the terminal pair (d, 0), as in 12 = 2 · 6 + 0 giving gcd(12, 6) = 6).
4. To find Bézout coefficients (u, v) for the normalized pair (a', b'): if the first division is exact (a' = b'q), take u = 0 and v = 1 (since 0 · a' + 1 · b' = b'); otherwise rearrange each division with a nonzero remainder into r = dividend − quotient · divisor, start from the last nonzero remainder, and substitute earlier remainder equations upward until u · a' + v · b' = d.
5. Convert (u, v) back to Bézout coefficients (s, t) for the original (a, b): undo any swap first (swapping u and v back if a' and b' were swapped), then negate the coefficient of each input that was originally negative (for example, 1(15) + (−2)(6) = 3 gives s = −1 and t = −2 for the original pair (−15, 6) because (−1)(−15) + (−2)(6) = 3).

## Table

```quarry-table
head:
- Method
- Inputs needed
- Outputs
- Efficiency on big integers
rows:
- - Prime factoring
  - Full prime factors of a and b
  - gcd and lcm
  - No known polynomial-time classical algorithm for arbitrary integers (though special forms factor quickly and Shor's quantum algorithm runs in polynomial time)
- - Euclidean algorithm
  - a and b only
  - gcd(a, b) (and lcm(a, b) = ab / gcd(a, b) for positive a, b; use |ab| for nonzero signed inputs and handle (0, 0) separately)
  - 'Fast: O(log b) divisions for positive b (O(log(2 + |b|)) for integer inputs; b = 0 returns |a| with 0 divisions)'
- - Extended Euclidean
  - a and b only
  - gcd(a, b) AND Bézout s, t
  - 'Fast: O(log b) steps for positive b (O(log(2 + |b|)) for integer inputs); finds modular inverses'
```

## Worked example

```quarry-example
id: discrete-mathematics/number-theory-and-modular-arithmetic/euclidean-algorithm-and-bezout/example
title: Extended Euclidean algorithm for 99 and 78
q: Compute gcd(99, 78) and find integers s and t such that 99s + 78t = gcd(99, 78).
steps:
- do: 'Forward divisions: 99 = 1(78) + 21; 78 = 3(21) + 15; 21 = 1(15) + 6; 15 = 2(6) + 3; 6 = 2(3) + 0. Thus gcd(99, 78) = 3.'
  because: Applying gcd(a, b) = gcd(b, r) across each division yields gcd(99, 78) = gcd(78, 21) = gcd(21, 15) = gcd(15, 6) = gcd(6, 3) = gcd(3, 0) = 3.
- do: 'Start from 3 = 15 − 2(6) and substitute 6 = 21 − 1(15): 3 = 15 − 2(21 − 15) = 3(15) − 2(21).'
  because: Collecting coefficients of 15 gives 1 + 2 = 3.
- do: 'Substitute 15 = 78 − 3(21): 3 = 3(78 − 3 · 21) − 2(21) = 3(78) − 11(21).'
  because: Collecting coefficients of 21 gives −9 − 2 = −11.
- do: 'Substitute 21 = 99 − 1(78): 3 = 3(78) − 11(99 − 78) = −11(99) + 14(78), so s = −11 and t = 14.'
  because: Collecting coefficients of 78 gives 3 + 11 = 14.
a: gcd(99, 78) = 3 = (−11)(99) + 14(78)
check: (−11)(99) + 14(78) = −1,089 + 1,092 = 3 confirms the Bézout equation, while 99 = 3 · 33 and 78 = 3 · 26 confirm 3 divides both inputs; together those prove gcd(99, 78) = 3.
```

## The trap

Multiplying out products like 3 · 21 = 63 during Extended Euclidean back-substitution hides the Bézout coefficients in that line; return to the last symbolic line where the remainders stayed unexpanded and collect their coefficients from there.

## Other ways to see it

```quarry-ways
- label: As back-substitution stages
  text: 'Unwinding the exact same remainders for (252, 105) yields Bézout coefficients: 21 = 105 − 2(42) = 105 − 2(252 − 2 · 105) = −2(252) + 5(105).'
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Last nonzero
        - "105 − 2(42)"
      - - Sub 42
        - "105−2(252−2·105)"
      - - Collect terms
        - −2·252 + 5·105
    caption: Substituting remainders backward produces −2(252) + 5(105) = −504 + 525 = 21.
- label: As proving Euclid's lemma (FTA uniqueness)
  text: Suppose a prime p divides ab and p does not divide a. Then gcd(p, a) = 1, so Bézout gives sp + ta = 1. Multiplying by b yields spb + tab = b. Since p divides both spb and tab (as p ∣ ab), p divides b. This proves Euclid's lemma. To prove uniqueness of prime factorization, use Euclid's lemma to match a prime from one factorization to an equal prime in the other, cancel the matched pair, and repeat until no primes remain.
```

## Ways to say and write it

```quarry-forms
words: For integers a and b not both zero, gcd(a, b) is the smallest positive integer writable as sa + tb, and the integer linear combinations sa + tb are precisely the multiples of gcd(a, b).
sentence: Dividing integers a and b (not both zero) by d = gcd(a, b) always yields a coprime pair (gcd(a/d, b/d) = 1), because any common divisor k > 1 of a/d and b/d would make kd a larger common divisor of a and b.
math:
- gcd(a, b) = gcd(b, a mod b) for b > 0; gcd(a, 0) = |a|
- sa + tb = gcd(a, b)
- p prime, p ∣ ab ⇒ p ∣ a or p ∣ b
analogy: 'Tiling an a-by-b rectangle (a ≥ b > 0) evenly with congruent squares and no leftover strip: removing q squares of side b either finishes the rectangle cleanly when r = 0 (so the process stops and gcd(a, b) = b) or leaves a smaller b-by-r rectangle tiled evenly by the exact same largest uniform square tile of side gcd(a, b).'
```

## Strategy

```quarry-strategy
title: Running the Extended Euclidean algorithm without algebra slips
steps:
- Box or highlight each nonzero remainder during forward divisions, and omit the final exact-division line (remainder 0) from back-substitution.
- Keep the original inputs a and b wrapped in parentheses during back-substitution; combine only their integer coefficients instead of multiplying products out.
- Evaluate the running linear combination numerically after each intermediate substitution so a sign slip is caught immediately instead of compounding.
- 'Verify the final pair (s, t) and claimed positive GCD d with two checks: confirm sa + tb = d numerically and confirm d divides both a and b (together those prove d = gcd(a, b)).'
flow:
- ask: Do you need Bézout coefficients s, t or a modular inverse (not only gcd(a, b))?
  "yes": Record every division quotient so you can recover (s, t) by back-substituting boxed remainders or tracking coefficient pairs forward.
  "no": Discard quotients as you divide and keep only the active pair (b, r) until remainder 0 appears.
```

## Common mistakes

```quarry-counter
- wrong: Turn 3(78 − 3 · 21) − 2(21) into 234 − 189 − 42 = 3.
  why: Collapsing everything to plain numbers verifies 3 = 3 but erases the Bézout coefficients you were solving for.
  right: 'Keep the dividend and divisor unevaluated in parentheses: 3(78) − 11(21).'
```

## Tips

- Bézout pairs (s, t) are not unique: for nonzero inputs with d = gcd(a, b), shifting (s, t) by any integer multiple of (b/d, −a/d) gives another valid pair (since (b/d)a + (−a/d)b = 0), and for a zero input such as (15, 0), any integer t satisfies 1(15) + t(0) = 15, so sign slips on a zero input's coefficient do not show up in the sum.
- Remember Lamé's worst case: consecutive Fibonacci numbers (like 89 and 55) take the most Euclidean steps for their size, yet require only O(log b) steps.

## Reminders

```quarry-remind
- skill: Divisibility and prime factorization
  text: The linear-combination divisibility rule and the Division Algorithm together guarantee gcd(a, b) = gcd(b, a mod b).
```

## Practice ladder

```quarry-ladder
- id: discrete-mathematics/number-theory-and-modular-arithmetic/euclidean-algorithm-and-bezout/ladder/euclidean-gcd-coprime-pair
  title: Verifying coprimality via Euclid
  q: Use the Euclidean algorithm to show gcd(35, 18) = 1 and find s, t with 35s + 18t = 1.
  steps:
  - do: 'Forward divisions: 35 = 1(18) + 17; 18 = 1(17) + 1; 17 = 17(1) + 0, so gcd(35, 18) = 1.'
    because: Last nonzero remainder is 1.
  - do: 'Back-substitute: 1 = 18 − 1(17) = 18 − 1(35 − 18) = −1(35) + 2(18), giving s = −1, t = 2.'
    because: Rearranging the second division gives 1 = 18 − 1(17) and rearranging the first gives 17 = 35 − 1(18); substituting for 17 and collecting coefficients of 35 and 18 yields −1(35) + 2(18) = 1.
  a: gcd(35, 18) = 1 = (−1)(35) + 2(18)
  check: −35 + 36 = 1.
- id: discrete-mathematics/number-theory-and-modular-arithmetic/euclidean-algorithm-and-bezout/ladder/linear-diophantine-solvability
  title: Testing a linear Diophantine equation
  q: Does 12x + 18y = 10 have any integer solutions (x, y)? Explain using Bézout's identity.
  steps:
  - do: Compute gcd(12, 18) = 6 (since 18 = 1(12) + 6 and 12 = 2(6) + 0).
    because: In the Euclidean divisions, 6 is the divisor in 12 = 2(6) + 0 (the last nonzero remainder), so gcd(12, 18) = 6.
  - do: 'Check whether 6 divides 10: 6 does not divide 10, so no integer solution (x, y) exists.'
    because: Every integer linear combination 12x + 18y is divisible by gcd(12, 18) = 6; for integers a, b not both zero, ax + by = c has integer solutions iff gcd(a, b) ∣ c (when a = b = 0, solutions exist iff c = 0).
  a: No integer solutions exist because gcd(12, 18) = 6 does not divide 10.
  check: "12x + 18y = 6(2x + 3y) is always a multiple of 6, whereas 10 is not."
- id: discrete-mathematics/number-theory-and-modular-arithmetic/euclidean-algorithm-and-bezout/ladder/consecutive-integers-coprime
  title: Proving consecutive integers are always coprime
  q: Prove that gcd(n, n + 1) = 1 for every integer n.
  steps:
  - do: 'Write an explicit linear combination: (1)(n + 1) + (−1)(n) = 1.'
    because: Any positive common divisor d of n and n + 1 must divide every integer linear combination of them.
  - do: Since d > 0 divides 1, we must have d = 1, proving gcd(n, n + 1) = 1.
    because: "1 is the only positive divisor of 1."
  a: gcd(n, n + 1) = 1 for all n ∈ ℤ.
  check: 'Checking every integer case by Euclid''s algorithm: for n ≥ 2, dividing n + 1 by n leaves remainder 1 so gcd(n + 1, n) = gcd(n, 1) = 1; for n = 1, 2 = 2(1) + 0 gives gcd(2, 1) = 1; for n = 0, gcd(0, 1) = 1 directly; and for n ≤ −1, taking absolute values yields −n and −n − 1, reducing the pair to consecutive nonnegative integers whose GCD is 1.'
```

## Flash cards

```quarry-flash
- id: discrete-mathematics/number-theory-and-modular-arithmetic/euclidean-algorithm-and-bezout/flash/euclidean-step-identity
  q: What identity lets the Euclidean algorithm shrink (a, b) without changing the GCD?
  a: For any integer a and positive integer b > 0, gcd(a, b) = gcd(b, a mod b); when b = 0, stop with gcd(a, 0) = |a|.
- id: discrete-mathematics/number-theory-and-modular-arithmetic/euclidean-algorithm-and-bezout/flash/bezout-equation
  q: What equation does Bézout's identity guarantee for any integers a, b not both zero?
  a: There exist integers s and t such that sa + tb = gcd(a, b).
- id: discrete-mathematics/number-theory-and-modular-arithmetic/euclidean-algorithm-and-bezout/flash/diophantine-existence-condition
  q: When does the linear Diophantine equation ax + by = c have integer solutions?
  a: For integers a and b not both zero, if and only if gcd(a, b) divides c; when a = b = 0, if and only if c = 0.
```
