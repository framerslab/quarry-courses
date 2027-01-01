---
id: "539a77f9-4b3c-5092-bfc2-27c64b2f79bf"
slug: euler-totient-fermat-and-rsa
title: Euler's totient, Fermat, and RSA
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/number-theory-and-modular-arithmetic/euler-totient-fermat-and-rsa
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Euler's totient, Fermat, and RSA

## In plain words

Picture an open padlock that anyone can snap shut while a private combination built from two secret primes unlocks it. Watch repeated powers of a number coprime to a modulus: modulo 5, the powers of 2 cycle through 2, 4, 3, 1 and repeat every 4 steps (so 4 is the shortest cycle length, or shortest period, returning to 1). **Fermat's Little Theorem** guarantees that for a prime modulus p, this shortest period always divides p − 1. **Euler's Theorem** extends that guarantee to any modulus n using the count of integers in 1..n coprime to n (**Euler's totient** φ(n)), so the shortest period always divides φ(n). Finally, **RSA public-key cryptography** picks exponents e and d whose product leaves remainder 1 modulo φ(n) (inverse exponents on the cycle), so raising a message to e locks it and raising the result to d restores the original message.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    sequenceDiagram
      participant A as Alice (p, q, d)
      participant B as Bob
      A->>B: Public key (e, n)
      B->>A: Ciphertext c = m^e mod n
      A->>A: Decrypt m = c^d mod n
  title: RSA public-key protocol
caption: Alice shares (e, n) openly while keeping p, q, and d = e⁻¹ mod φ(n) strictly private.
```

![RSA public-key protocol. Alice (p, q, d) to Bob: Public key (e, n). Bob to Alice (p, q, d): Ciphertext c = m^e mod n. Alice (p, q, d) to itself: Decrypt m = c^d mod n.](./assets/diagrams/euler-totient-fermat-and-rsa-picture-1.svg)

## Why it works

When gcd(a, n) = 1, multiplying the φ(n) invertible residues u₁, ..., u_{φ(n)} modulo n by a permutes them without repetition (because a has an inverse, distinct invertible residues stay distinct and invertible). Multiplying all φ(n) congruences together gives a^{φ(n)} · (u₁···u_{φ(n)}) ≡ u₁···u_{φ(n)} (mod n), and canceling the invertible product leaves Euler's Theorem a^{φ(n)} ≡ 1 (mod n) (and Fermat's Little Theorem when n = p is prime). Moreover, if d ≥ 1 is the shortest period with a^{d} ≡ 1 (mod n), dividing φ(n) by d gives φ(n) = dq + r (0 ≤ r < d) and a^{r} ≡ (a^{d})^{q} · a^{r} = a^{φ(n)} ≡ 1 (mod n); minimality of d forces r = 0, proving the shortest period divides φ(n) (and p − 1 for prime n = p). Multiplicativity of the totient follows from the Chinese Remainder Theorem: when gcd(m, n) = 1, the CRT bijection pairs each residue x mod mn with (x mod m, x mod n), and gcd(x, mn) = 1 holds iff both gcd(x, m) = 1 and gcd(x, n) = 1, so the invertible residues modulo mn match pairs of invertible residues modulo m and modulo n one-to-one, giving φ(mn) = φ(m)φ(n). That predictable exponent cycle powers HTTPS and digital signatures by letting this lesson's RSA construction pair positive inverse exponents e and d modulo φ(pq) = (p − 1)(q − 1) (any positive inverse of e modulo lcm(p − 1, q − 1) also decrypts).

## The rule

For prime p with p not dividing a: a^{p − 1} ≡ 1 (mod p). For coprime (a, n): a^{φ(n)} ≡ 1 (mod n), with φ(p^{k}) = p^{k} − p^{k − 1} and φ(mn) = φ(m)φ(n) when gcd(m, n) = 1. In this lesson's RSA construction, n = pq for distinct primes p and q, positive integers e and d satisfy ed ≡ 1 (mod (p − 1)(q − 1)), encrypt c ≡ m^{e} (mod n), and decrypt m ≡ c^{d} (mod n).

## How to do it

1. To compute φ(n), factor n into prime powers and multiply φ(pᵢ^{kᵢ}) = pᵢ^{kᵢ − 1}(pᵢ − 1) across distinct primes.
2. Reduce a large nonnegative exponent k in a^{k} mod n by taking the remainder r = k mod φ(n) when gcd(a, n) = 1 (or r = k mod (p − 1) when n = p is prime and p does not divide a).
3. Set up textbook RSA keys (a mathematical demonstration, not production cryptography): pick distinct primes p and q with lcm(p − 1, q − 1) > 2, compute n = pq and φ(n) = (p − 1)(q − 1), pick an integer e > 1 with gcd(e, φ(n)) = 1 and e ≢ 1 (mod lcm(p − 1, q − 1)) (an exponent with e ≡ 1 (mod lcm(p − 1, q − 1)), such as e = 21 for p = 5, q = 11 where lcm(4, 10) = 20, leaves every message m unchanged modulo n), and solve ed ≡ 1 (mod φ(n)) via Extended Euclid for a positive integer d (such as the least positive representative in {1, ..., φ(n) − 1}).
4. In this textbook demonstration, encrypt a message integer 0 ≤ m < n by computing ciphertext c = m^{e} mod n using repeated squaring (practical RSA implementations apply a secure randomized padding and encoding scheme such as OAEP before exponentiation).
5. Decrypt ciphertext c by computing c^{d} mod n, which satisfies c^{d} ≡ m^{ed} ≡ m (mod n), so c^{d} mod n = m^{ed} mod n = m for 0 ≤ m < n.

## Table

```quarry-table
head:
- Theorem / Step
- Formula
- Required condition
rows:
- - Fermat's Little Theorem
  - a^{p − 1} ≡ 1 (mod p)
  - p is prime and p does not divide a
- - Totient of prime power
  - φ(p^{k}) = p^{k} − p^{k − 1}
  - p is prime, k ≥ 1
- - Totient multiplicativity
  - φ(mn) = φ(m)φ(n)
  - gcd(m, n) = 1
- - Euler's Theorem
  - a^{φ(n)} ≡ 1 (mod n)
  - gcd(a, n) = 1
- - RSA key & cipher
  - ed ≡ 1 (mod φ(n)), c ≡ m^{e}, m ≡ c^{d} (mod n)
  - n = pq for distinct secret primes p, q; positive integers e, d with gcd(e, φ(n)) = 1 and ed ≡ 1 (mod φ(n))
```

## Worked example

```quarry-example
id: discrete-mathematics/number-theory-and-modular-arithmetic/euler-totient-fermat-and-rsa/example
title: Reducing a huge exponent via Fermat's Little Theorem
q: Compute 3^{202} mod 11.
steps:
- do: Verify 11 is prime and 11 does not divide 3, so Fermat's Little Theorem gives 3^{10} ≡ 1 (mod 11).
  because: Since 3² = 9 ≤ 11 < 16 = 4² and neither 2 nor 3 divides 11, 11 is prime; because 11 does not divide 3, Fermat's Little Theorem applies with p − 1 = 11 − 1 = 10.
- do: 'Divide exponent 202 by 10: 202 = 10 · 20 + 2.'
  because: Pulling out multiples of 10 lets 3^{10} collapse to 1.
- do: Rewrite 3^{202} = (3^{10})^{20} · 3² ≡ 1^{20} · 9 = 9 (mod 11).
  because: Every factor of 3^{10} simplifies to 1 modulo 11.
a: "9"
check: 'Check powers of 3 modulo 11: 3¹ = 3 ≡ 3, 3² = 9 ≡ 9, 3³ = 27 ≡ 5, 3⁴ = 81 ≡ 4, and 3⁵ = 243 ≡ 1 (mod 11), so the powers repeat with period 5 (which divides 10); since 202 = 5 · 40 + 2, 3^{202} = (3⁵)^{40} · 3² ≡ 1^{40} · 9 = 9 (mod 11).'
```

## The trap

Computing the RSA decryption exponent d as e⁻¹ mod n instead of e⁻¹ mod φ(n), or reducing exponents modulo φ(n) when gcd(a, n) > 1. Coprimality gcd(a, n) = 1 guarantees exponent reduction modulo φ(n) holds for every nonnegative exponent; for a noncoprime base it can hold for some exponents (for example, 2^{k} ≡ 2^{k mod 2} (mod 6) with φ(6) = 2 holds for every positive odd k), yet is unreliable in general (for instance, φ(8) = 4 while 2⁴ ≡ 0 (mod 8) and 2⁰ ≡ 1 (mod 8)).

## Other ways to see it

```quarry-ways
- label: As an RSA trace when gcd(m, n) > 1
  text: 'Pick p = 5, q = 11 so n = 55, φ(55) = 40, e = 3 (gcd(3, 40) = 1 and 3 ≢ 1 mod 20), and d = 27 (3 · 27 = 81 ≡ 1 mod 40). Take message m = 5, which shares factor 5 with n = 55 so Euler''s theorem does not apply directly. Encrypting computes 5³ = 125 = 2(55) + 15, giving ciphertext c = 125 mod 55 = 15. To decrypt 15^{27} mod 55 via 27 = 16 + 8 + 2 + 1, compute repeated squares modulo 55: 15¹ = 15, 15² = 225 ≡ 5, 15⁴ ≡ 5² = 25, 15⁸ ≡ 25² = 625 ≡ 20, and 15^{16} ≡ 20² = 400 ≡ 15 (mod 55); multiplying gives 15^{27} = 15^{16} · 15⁸ · 15² · 15¹ ≡ (15 · 20)(5 · 15) = 300 · 75 ≡ 25 · 20 = 500 = 9(55) + 5 ≡ 5 (mod 55), recovering m = 5.'
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Keys
        - n=55, e=3, d=27
      - - Encrypt m=5
        - "5³ mod 55 = 15"
      - - "15²..15¹⁶ mod55"
        - "5, 25, 20, 15"
      - - Decrypt 15²⁷
        - "15·20·5·15 ≡ 5"
    caption: Even with gcd(5, 55) = 5 > 1, encrypting m = 5 to c = 15 and decrypting 15^{27} via repeated squaring recovers 5 modulo 55.
- label: As why RSA stays valid even when gcd(m, n) > 1
  text: 'With positive integers e and d satisfying ed ≡ 1 (mod (p − 1)(q − 1)), write ed − 1 = k(p − 1)(q − 1) for a nonnegative integer k ≥ 0 (if k = 0, then ed = 1 and m^{ed} = m directly). Modulo p: if p ∣ m, then m^{ed} ≡ 0 ≡ m (mod p) since ed ≥ 1; if p does not divide m, Fermat''s Little Theorem gives m^{p − 1} ≡ 1 (mod p), so m^{ed} = m · (m^{p − 1})^{k(q − 1)} ≡ m · 1 = m (mod p). The exact same two cases show m^{ed} ≡ m (mod q). Since p and q are distinct primes, gcd(p, q) = 1, and the CRT combines both congruences into m^{ed} ≡ m (mod pq) for every 0 ≤ m < n.'
```

## Ways to say and write it

```quarry-forms
words: If gcd(a, n) = 1, the powers of a modulo n have period dividing φ(n), and raising to inverse exponents modulo φ(n) reverses those operations on the units modulo n.
sentence: For n = pq with distinct primes p and q, recovering φ(n) = (p − 1)(q − 1) from n is equivalent in difficulty to factoring n, while multiplying p · q is fast.
math:
- 'Prime-modulus inverse via Fermat: if p is prime and p does not divide a, then a⁻¹ ≡ a^{p − 2} (mod p) (since a · a^{p − 2} = a^{p − 1} ≡ 1 mod p)'
- 'Euler''s product formula: for any integer n ≥ 2, φ(n) = n · ∏_{p ∣ n} (1 − [[1|p]]) over distinct prime divisors p of n'
- 'For n = pq with distinct primes p, q and positive integers e, d with ed = 1 + kφ(n) (k ≥ 0): (m^{e})^{d} = m^{1 + kφ(n)} ≡ m (mod n) for every integer m'
analogy: 'Picture a circular dial of exponent steps modulo φ(n): raising a coprime base m to the power e multiplies e copies of m starting from 1, jumping from exponent 1 to exponent e on the dial, and raising the result to the power d scales that exponent position by d to land at ed = 1 + kφ(n), completing k full turns of the cycle and returning to exponent 1 (the original residue m).'
```

## Strategy

```quarry-strategy
title: Reducing huge modular powers with Fermat or Euler
steps:
- Reduce the base a modulo n first (using a small negative representative such as n − 1 ≡ −1 when helpful), because base reduction holds regardless of gcd(a, n).
- When gcd(a, n) = 1, follow the decision check below to pick the exponent modulus, and test whether a small power of a already hits 1 or −1 modulo n (since a^{d} ≡ −1 implies a^{2d} ≡ 1) to shrink the exponent further.
- When gcd(a, n) > 1, skip exponent reduction modulo φ(n); instead split n into pairwise coprime prime powers pᵢ^{eᵢ}, evaluate a^{k} modulo each factor separately (any factor sharing a prime with a drops to 0 once k ≥ eᵢ), and recombine via CRT.
flow:
- ask: Is the modulus n prime and not dividing a?
  "yes": 'Apply Fermat''s Little Theorem: reduce the exponent modulo (n − 1).'
  "no": Check gcd(a, n) = 1; if yes, compute φ(n) and reduce the exponent modulo φ(n).
```

## Common mistakes

```quarry-counter
- wrong: For n = 15, φ(15) = 8, so 3⁸ ≡ 1 (mod 15).
  why: gcd(3, 15) = 3 ≠ 1. In fact 3⁸ = 6,561 = 15(437) + 6 ≡ 6 (mod 15), not 1.
  right: Euler's theorem a^{φ(n)} ≡ 1 (mod n) requires gcd(a, n) = 1.
```

## Tips

- Using λ(n) = lcm(p − 1, q − 1) in place of φ(n) = (p − 1)(q − 1) works because ed ≡ 1 (mod lcm(p − 1, q − 1)) implies both ed ≡ 1 (mod p − 1) and ed ≡ 1 (mod q − 1); Fermat's Little Theorem then yields m^{ed} ≡ m (mod p) and m^{ed} ≡ m (mod q), and CRT combines those two congruences into m^{ed} ≡ m (mod pq).
- For a prime p, Fermat's theorem also reads a^{p} ≡ a (mod p) for ALL integers a (even multiples of p).

## Reminders

```quarry-remind
- skill: Modular arithmetic and the CRT
  text: RSA key generation relies on modular inverses modulo φ(n), and the CRT verifies decryption even if a message shares a factor with n.
- skill: Divisibility and prime factorization
  text: For n = pq with distinct primes p and q, expanding φ(n) = (p − 1)(q − 1) = pq − (p + q) + 1 yields p + q = n + 1 − φ(n); knowing both p + q and pq = n recovers p and q as the roots of t² − (p + q)t + n = 0.
```

## Practice ladder

```quarry-ladder
- id: discrete-mathematics/number-theory-and-modular-arithmetic/euler-totient-fermat-and-rsa/ladder/compute-euler-totient-of-36
  title: Computing φ(36) from prime powers
  q: Calculate Euler's totient φ(36).
  steps:
  - do: Factor 36 = 2² · 3², where 2² and 3² are coprime.
    because: Multiplicativity splits φ across distinct prime powers.
  - do: 'Apply φ(p^{k}) = p^{k} − p^{k − 1}: φ(4) = 4 − 2 = 2 and φ(9) = 9 − 3 = 6.'
    because: Subtract multiples of p from 1..p^{k}.
  - do: 'Multiply: φ(36) = φ(4) · φ(9) = 2 · 6 = 12.'
    because: gcd(4, 9) = 1 permits multiplying totients.
  a: "12"
  check: The 12 integers in 1..36 coprime to 36 are 1, 5, 7, 11, 13, 17, 19, 23, 25, 29, 31, 35.
- id: discrete-mathematics/number-theory-and-modular-arithmetic/euler-totient-fermat-and-rsa/ladder/last-digit-via-euler-theorem
  title: Finding the last decimal digit using Euler's theorem
  q: Find the last decimal digit of 7^{103} (that is, 7^{103} mod 10).
  steps:
  - do: Confirm gcd(7, 10) = 1 and compute φ(10) = φ(2)φ(5) = 1 · 4 = 4.
    because: Because 2 and 5 are coprime primes, multiplicativity gives φ(10) = φ(2)φ(5) = (2 − 1)(5 − 1) = 4, and gcd(7, 10) = 1 then permits Euler's theorem (7⁴ ≡ 1 (mod 10)).
  - do: 'Divide exponent 103 by 4: 103 = 4(25) + 3, so 7^{103} = (7⁴)^{25} · 7³ ≡ 1^{25} · 343 ≡ 3 (mod 10).'
    because: Only the remainder 3 mod 4 determines the final digit.
  a: "3"
  check: Powers of 7 end in 7, 9, 3, 1 repeating every 4 steps; step 3 of the cycle is 3.
- id: discrete-mathematics/number-theory-and-modular-arithmetic/euler-totient-fermat-and-rsa/ladder/rsa-private-exponent-calculation
  title: Computing an RSA modulus, totient, and private exponent d
  q: An RSA key uses p = 7, q = 11, and public exponent e = 13. Find n, φ(n), and the private decryption exponent d chosen as the least positive inverse of e modulo φ(n).
  steps:
  - do: Compute n = 7 · 11 = 77 and φ(77) = (7 − 1)(11 − 1) = 6 · 10 = 60.
    because: "7 and 11 are distinct primes."
  - do: 'Solve 13d ≡ 1 (mod 60) via Extended Euclid. Forward: 60 = 4(13) + 8; 13 = 1(8) + 5; 8 = 1(5) + 3; 5 = 1(3) + 2; 3 = 1(2) + 1. Back-substitute: 1 = 3 − 2 = 3 − (5 − 3) = 2(3) − 5 = 2(8 − 5) − 5 = 2(8) − 3(5) = 2(8) − 3(13 − 8) = 5(8) − 3(13) = 5(60 − 4 · 13) − 3(13) = 5(60) − 23(13).'
    because: Each back-substitution replaces the smallest remaining remainder using the division line above it while collecting coefficients of 60 and 13, yielding (−23)(13) ≡ 1 (mod 60).
  - do: Convert −23 mod 60 = 37, so d = 37.
    because: Keep d in {1, ..., φ(n) − 1}.
  a: n = 77, φ(77) = 60, d = 37.
  check: n = 7 · 11 = 77; counting integers in 1..77 coprime to 77 removes 11 multiples of 7 and 7 multiples of 11 while adding back 77 once, giving φ(77) = 77 − 11 − 7 + 1 = 60; and 13 · 37 = 481 = 8(60) + 1 ≡ 1 (mod 60) verifies d = 37.
```

## Flash cards

```quarry-flash
- id: discrete-mathematics/number-theory-and-modular-arithmetic/euler-totient-fermat-and-rsa/flash/fermat-little-theorem
  q: State Fermat's Little Theorem for a prime p and integer a not divisible by p.
  a: a^{p − 1} ≡ 1 (mod p).
- id: discrete-mathematics/number-theory-and-modular-arithmetic/euler-totient-fermat-and-rsa/flash/totient-of-product-of-primes
  q: For distinct primes p and q, what is φ(pq)?
  a: (p − 1)(q − 1).
- id: discrete-mathematics/number-theory-and-modular-arithmetic/euler-totient-fermat-and-rsa/flash/rsa-exponent-modulus
  q: In this lesson's RSA construction with n = pq, what modulus links the public exponent e and private exponent d?
  a: φ(n) = (p − 1)(q − 1), via ed ≡ 1 (mod φ(n)) (an inverse modulo lcm(p − 1, q − 1) also works).
```
