---
id: c67928b3-4939-5079-a09f-cc6f3f608680
slug: practice
title: 'Number theory and cryptography: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/number-theory-and-modular-arithmetic
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Number theory and cryptography: practice

## Worked examples

```quarry-examples
- id: discrete-mathematics/number-theory-and-modular-arithmetic/example/solving-linear-congruence-with-common-factor
  title: Solving a linear congruence when gcd(a, m) > 1
  q: Find all solutions modulo 12 to 4x ≡ 8 (mod 12).
  steps:
  - do: Compute d = gcd(4, 12) = 4 and verify 4 ∣ 8, so exactly 4 distinct solutions exist modulo 12.
    because: ax ≡ b (mod m) has solutions iff d = gcd(a, m) divides b, giving d solutions mod m.
  - do: 'Divide a, b, AND the modulus m by d = 4: x ≡ 2 (mod 3).'
    because: "4x − 8 = 12k divides cleanly by 4 to x − 2 = 3k."
  - do: 'List all integers in {0..11} congruent to 2 mod 3: x ∈ {2, 5, 8, 11}.'
    because: Stepping by 3 covers every solution in one full period modulo 12.
  a: x ≡ 2, 5, 8, or 11 (mod 12).
  check: 'Substitution verifies all four work: 4(2) = 8, 4(5) = 20 ≡ 8, 4(8) = 32 ≡ 8, and 4(11) = 44 ≡ 8 (mod 12). Conversely, any solution satisfies 12 ∣ (4x − 8), hence 3 ∣ (x − 2), so x ≡ 2 (mod 3); the only integers in {0, ..., 11} congruent to 2 mod 3 are 2, 5, 8, and 11, proving no other solutions exist.'
- id: discrete-mathematics/number-theory-and-modular-arithmetic/example/rsa-toy-encrypt-decrypt-33
  title: Full RSA encryption and decryption with n = 33
  q: With p = 3, q = 11, e = 7, find d, encrypt message m = 2, and decrypt the ciphertext back to m.
  steps:
  - do: Compute n = 3 · 11 = 33 and φ(33) = 2 · 10 = 20. Since 7 · 3 = 21 ≡ 1 (mod 20), private exponent d = 3.
    because: d is the inverse of e = 7 modulo φ(33) = 20.
  - do: 'Encrypt m = 2: c = 2⁷ mod 33 = 128 mod 33 = 29 (since 128 = 3 · 33 + 29).'
    because: Encryption raises the message to the public exponent e modulo n.
  - do: 'Decrypt c = 29: 29 ≡ −4 (mod 33), so 29³ ≡ (−4)³ = −64 ≡ −64 + 66 = 2 (mod 33).'
    because: Decryption computes c^{d} mod n = 29³ mod 33; since 29 ≡ −4 (mod 33) and congruent bases have congruent cubes, 29³ ≡ (−4)³ = −64 (mod 33), and adding 66 = 2 · 33 preserves the residue modulo 33 to land on 2 = m.
  a: d = 3, ciphertext c = 29, decrypted message m = 2.
  check: "7 · 3 = 21 ≡ 1 (mod 20) confirms d = 3; 2⁷ = 128 = 3 · 33 + 29 confirms c = 29; 29³ = 24,389 = 739 · 33 + 2 confirms decryption returns m = 2."
- id: discrete-mathematics/number-theory-and-modular-arithmetic/example/crt-packing-word-problem
  title: Counting packed items with the Chinese Remainder Theorem
  q: A group of fewer than 40 items leaves remainder 1 when grouped by 4 and remainder 3 when grouped by 9. How many items are there?
  steps:
  - do: Write x ≡ 1 (mod 4) and x ≡ 3 (mod 9). Since gcd(4, 9) = 1, M = 36 gives a unique solution in {0..35}.
    because: Because gcd(4, 9) = 1, the Chinese Remainder Theorem guarantees that the pair of congruences determines one unique solution class modulo 4 · 9 = 36 (so one unique integer in {0..35} works).
  - do: 'List all nonnegative candidates below 40 congruent to 3 (mod 9): 3, 12, 21, 30, and 39. Check modulo 4: 3 ≡ 3, 12 ≡ 0, 21 ≡ 1, 30 ≡ 2, and 39 ≡ 3 (mod 4).'
    because: Stepping by 9 from 3 covers every count below 40 that leaves remainder 3 mod 9, and only 21 leaves remainder 1 mod 4 (the next match is 21 + 36 = 57 ≥ 40).
  a: "21 items."
  check: "21 = 4(5) + 1 and 21 = 9(2) + 3; next match is 21 + 36 = 57 > 40."
```

## Traps

```quarry-traps
- Allowing a negative remainder in the Division Algorithm instead of keeping 0 ≤ r < b.
- Writing a ∣ b as if it were the quotient b ÷ a rather than a True/False divisibility claim.
- Multiplying out numbers during Extended Euclidean back-substitution and losing Bézout coefficients.
- Canceling a factor c in ac ≡ bc (mod m) when gcd(c, m) > 1 without dividing the modulus m by gcd(c, m).
- Reducing an exponent modulo m, or reducing modulo φ(m) without checking gcd(a, m) = 1 (coprimality is required to guarantee that reducing exponents modulo φ(m) holds for every nonnegative exponent).
- Solving ed ≡ 1 modulo n instead of modulo φ(n) when generating RSA keys.
```

## Quick checks

```quarry-quick
- id: discrete-mathematics/number-theory-and-modular-arithmetic/quick/division-algorithm-negative-19-by-4
  q: Find q and r (0 ≤ r < 4) for dividing −19 by 4.
  a: q = −5 and r = 1, because −19 = 4(−5) + 1.
- id: discrete-mathematics/number-theory-and-modular-arithmetic/quick/max-prime-to-check-for-101
  q: What is the largest prime you must test to confirm 101 is prime?
  a: "7, because 7² = 49 ≤ 101 < 121 = 11²."
- id: discrete-mathematics/number-theory-and-modular-arithmetic/quick/euclid-gcd-48-18
  q: Compute gcd(48, 18) using Euclid's algorithm.
  a: "6, via 48 = 2(18) + 12, 18 = 1(12) + 6, 12 = 2(6) + 0."
- id: discrete-mathematics/number-theory-and-modular-arithmetic/quick/bezout-gcd-coprime
  q: If 5a + 7b = 1 for integers a, b, what is gcd(a, b)?
  a: "1, because any positive common divisor of a and b must divide 1."
- id: discrete-mathematics/number-theory-and-modular-arithmetic/quick/inverse-of-5-mod-12
  q: Explain why 5 is its own multiplicative inverse modulo 12, and use that fact to solve 5x ≡ 7 (mod 12).
  a: "5 · 5 = 25 = 2(12) + 1 ≡ 1 (mod 12), so 5⁻¹ ≡ 5 (mod 12); multiplying both sides by 5 gives x ≡ 5 · 7 = 35 ≡ 11 (mod 12) (check: 5 · 11 = 55 = 4(12) + 7 ≡ 7 mod 12)."
- id: discrete-mathematics/number-theory-and-modular-arithmetic/quick/does-6-have-inverse-mod-9
  q: Does 6 have a multiplicative inverse modulo 9?
  a: No, because gcd(6, 9) = 3 ≠ 1.
- id: discrete-mathematics/number-theory-and-modular-arithmetic/quick/compute-phi-of-21
  q: Compute Euler's totient φ(21).
  a: "12, because 21 = 3 · 7 gives φ(21) = (3 − 1)(7 − 1) = 2 · 6 = 12."
- id: discrete-mathematics/number-theory-and-modular-arithmetic/quick/fermat-5-pow-6-mod-7
  q: Use Fermat's Little Theorem to evaluate 5⁶ mod 7.
  a: "1, because 7 is prime and does not divide 5."
```
