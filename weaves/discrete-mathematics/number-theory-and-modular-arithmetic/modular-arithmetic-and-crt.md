---
id: d5543d6f-8f29-5e05-a89a-f8ae9594c9b6
slug: modular-arithmetic-and-crt
title: Modular arithmetic and the CRT
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/number-theory-and-modular-arithmetic/modular-arithmetic-and-crt
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Modular arithmetic and the CRT

## In plain words

Think of a clock face that wraps every integer onto one of m dial positions: two numbers are **congruent modulo m** (written **a ≡ b (mod m)**) when they land on the same dial position, meaning m divides their difference. You can add, subtract, and multiply right on the dial, and undo multiplication with a **modular multiplicative inverse** whenever a and m are coprime (sharing no positive factor above 1). That same coprimality condition lets two cycles like day of the week (length 7) and day of a 30-day cycle align into every pair once across a 210-day window without repeating early, illustrating the **Chinese Remainder Theorem (CRT)**, which stitches remainders across pairwise coprime moduli into one unique residue modulo their product.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart LR
      X[8 mod 15] --> R3[8 mod 3 = 2]
      X --> R5[8 mod 5 = 3]
      R3 --> CRT[CRT Recombine]
      R5 --> CRT
      CRT ==> ANS((x ≡ 8 mod 15))
  title: Chinese Remainder Theorem bijection
caption: Because gcd(3, 5) = 1, the residue 8 mod 15 corresponds bijectively to the remainder pair (2 mod 3, 3 mod 5).
```

![Chinese Remainder Theorem bijection. 8 mod 15 leads to 8 mod 3 = 2 and 8 mod 5 = 3. 8 mod 3 = 2 leads to CRT Recombine. 8 mod 5 = 3 leads to CRT Recombine. CRT Recombine leads to x ≡ 8 mod 15 (a heavy line). x ≡ 8 mod 15 has round ends.](./assets/diagrams/modular-arithmetic-and-crt-picture-1.svg)

## Why it works

Modular arithmetic keeps values inside a bounded residue set for hash functions, checksums, and ciphers, though multiplying two residues can produce an intermediate up to (m − 1)² before reduction, so implementations must accommodate that width or use overflow-safe modular multiplication. The CRT splits large arithmetic problems modulo M = m₁m₂···m_{k} into smaller independent problems modulo each pairwise coprime factor and stitches the answer back uniquely: each weighted partial product aᵢ Mᵢ yᵢ (with Mᵢ = M/mᵢ and Mᵢ yᵢ ≡ 1 mod mᵢ) contributes aᵢ modulo mᵢ and 0 modulo every other mⱼ, so their sum satisfies every congruence, and any two solutions x and x' satisfy mᵢ ∣ (x − x') for all i, forcing M ∣ (x − x') because the moduli are pairwise coprime.

## The rule

For a positive integer modulus m > 0, if a ≡ b (mod m) and c ≡ d (mod m), then a + c ≡ b + d and ac ≡ bd (mod m). A linear congruence ax ≡ b (mod m) has solutions iff d = gcd(a, m) divides b, reducing to (a/d)x ≡ (b/d) (mod m/d) with a unique solution mod m/d (and d solutions mod m; unique mod m when d = 1 via x ≡ a⁻¹b). For positive integer moduli m₁, ..., m_{k} that are pairwise coprime, any system x ≡ aᵢ (mod mᵢ) has a unique solution modulo M = m₁···m_{k}.

## How to do it

1. Reduce intermediate sums, products, and bases modulo m at every step to keep numbers small.
2. Compute large modular powers b^{e} mod m via binary repeated squaring rather than computing b^{e} directly.
3. Find a⁻¹ mod m by running the Extended Euclidean algorithm on (a, m) to get d = gcd(a, m) and sa + tm = d: if d > 1, stop and report that no inverse exists; if d = 1, reduce s modulo m to obtain a⁻¹ ≡ s (mod m).
4. Solve a linear congruence ax ≡ b (mod m) by finding d = gcd(a, m): if d does not divide b, zero solutions exist; otherwise divide a, b, and m by d to get (a/d)x ≡ (b/d) (mod m/d) with gcd(a/d, m/d) = 1, multiply by (a/d)⁻¹ mod (m/d) for the unique residue modulo m/d, and lift to d solutions modulo m by adding multiples of m/d.
5. Combine a pairwise coprime CRT system x ≡ aᵢ (mod mᵢ) with M = ∏ mᵢ, Mᵢ = M / mᵢ, and yᵢ ≡ Mᵢ⁻¹ (mod mᵢ) into x ≡ ∑ aᵢ Mᵢ yᵢ (mod M).

## Table

```quarry-table
head:
- Operation modulo m
- Always valid?
- Condition or formula
rows:
- - Addition / Subtraction
  - "Yes"
  - (a ± c) mod m = ((a mod m) ± (c mod m)) mod m
- - Multiplication
  - "Yes"
  - (ac) mod m = ((a mod m)(c mod m)) mod m
- - Division / Cancellation
  - Only when coprime
  - gcd(c, m) = 1 iff cancellation (ac ≡ bc (mod m) ⇒ a ≡ b (mod m)) holds for all integers a, b; in general, ac ≡ bc (mod m) iff a ≡ b (mod m / gcd(c, m))
- - Modular inverse a⁻¹
  - Iff gcd(a, m) = 1
  - Verify a candidate x by checking ax ≡ 1 (mod m) (e.g., 3 · 3 = 9 ≡ 1 mod 8 confirms 3⁻¹ ≡ 3; mod 6, 2x is always even and never hits 1, confirming gcd(2, 6) = 2 blocks any inverse)
- - CRT system
  - Guaranteed for pairwise coprime moduli
  - Pairwise coprime moduli guarantee a unique solution mod M = ∏ mᵢ for every choice of residues via x ≡ ∑ aᵢ Mᵢ yᵢ (mod M) with Mᵢ yᵢ ≡ 1 (mod mᵢ); in general, a solution exists iff aᵢ ≡ aⱼ (mod gcd(mᵢ, mⱼ)) for every pair, unique mod lcm(m₁, ..., m_{k}), constructed by splitting into coprime prime-power congruences or combining two congruences at a time via x = a₁ + m₁k
```

## Worked example

```quarry-example
id: discrete-mathematics/number-theory-and-modular-arithmetic/modular-arithmetic-and-crt/example
title: Solving a three-modulus CRT system
q: Find the smallest nonnegative integer x satisfying x ≡ 2 (mod 3), x ≡ 3 (mod 5), and x ≡ 2 (mod 7).
steps:
- do: Verify moduli 3, 5, 7 are pairwise coprime, and compute M = 3 · 5 · 7 = 105.
  because: Pairwise coprime moduli guarantee a unique solution in {0, 1, ..., 104}.
- do: 'Compute partial products: M₁ = 35, M₂ = 21, M₃ = 15.'
  because: Each Mᵢ is divisible by every modulus except mᵢ.
- do: 'Find inverses yᵢ ≡ Mᵢ⁻¹ (mod mᵢ): 35 ≡ 2 (mod 3) ⇒ y₁ = 2 (since 2 · 2 = 4 ≡ 1); 21 ≡ 1 (mod 5) ⇒ y₂ = 1; 15 ≡ 1 (mod 7) ⇒ y₃ = 1.'
  because: Each term Mᵢ yᵢ is congruent to 1 modulo mᵢ and congruent to 0 modulo all other moduli.
- do: 'Combine: x ≡ 2(35)(2) + 3(21)(1) + 2(15)(1) = 140 + 63 + 30 = 233 ≡ 23 (mod 105).'
  because: Modulo each mᵢ, its own weighted term aᵢ Mᵢ yᵢ reduces to aᵢ · 1 = aᵢ while the other two terms are multiples of mᵢ and vanish, so the sum 233 solves all three congruences; subtracting 2(105) = 210 then reduces 233 to 23 in 0 ≤ x < 105.
a: x ≡ 23 (mod 105), so the smallest nonnegative solution is x = 23.
check: "23 = 3(7) + 2 ≡ 2 (mod 3), 23 = 5(4) + 3 ≡ 3 (mod 5), and 23 = 7(3) + 2 ≡ 2 (mod 7)."
```

## The trap

Canceling a common factor c from ac ≡ bc (mod m) without checking gcd(c, m) = 1, or reducing an exponent modulo the base modulus m as if exponents obeyed the same congruence rules as bases.

## Other ways to see it

```quarry-ways
- label: As repeated squaring stages
  text: Computing 3^{13} mod 7 organizes into four displayed stages (three modular squarings and two modular multiplications) using 13 = 8 + 4 + 1 instead of calculating 1,594,323.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - "3¹ and 3²"
        - "3 and 2 mod 7"
      - - "3⁴ = (3²)²"
        - "2² = 4 mod 7"
      - - "3⁸ = (3⁴)²"
        - "4² = 16 ≡ 2"
      - - "3⁸·3⁴·3¹"
        - "2·4·3 ≡ 3 mod 7"
    caption: Repeated squaring computes 3^{13} mod 7 = 3 while keeping every intermediate value under 25.
- label: As why cancellation fails for shared factors
  text: Modulo 6, notice 2 · 1 ≡ 2 · 4 (mod 6) since 2 ≡ 8 (mod 6), yet 1 is not congruent to 4 (mod 6). Because gcd(2, 6) = 2 ≠ 1, 2 is a zero divisor (2 · 3 ≡ 0 mod 6) and cannot be canceled without dividing the modulus by gcd(2, 6) = 2 to get 1 ≡ 4 (mod 3).
```

## Ways to say and write it

```quarry-forms
words: When modulus m is prime, every nonzero residue 1, ..., m − 1 is coprime to m and invertible (so arithmetic mod p behaves like a field with no zero divisors); when m is composite, factors of m create zero divisors like 2 · 3 ≡ 0 (mod 6) that block ordinary cancellation.
sentence: Because CRT preserves addition and multiplication componentwise, arithmetic modulo a product of pairwise coprime moduli can be run independently modulo each smaller modulus and recombined once at the end.
math:
- ax ≡ 1 (mod m) has a solution x ∈ ℤ ⇔ gcd(a, m) = 1
- 'CRT bijection (pairwise coprime mᵢ, M = ∏ mᵢ): x mod M ↔ (x mod m₁, ..., x mod m_{k}) is a 1-to-1 correspondence between {0, ..., M − 1} and {0, ..., m₁ − 1} × ... × {0, ..., m_{k} − 1} preserving addition and multiplication componentwise'
analogy: Modular arithmetic wraps a long tape measure around a cylinder of circumference m so every multiple of m lands on the same vertical seam; CRT reads a hidden length off several different-sized cylinders at once, pinpointing one exact mark along the full M-unit tape.
```

## Strategy

```quarry-strategy
title: Choosing how to solve a congruence system
steps:
- 'Test pairwise coprimality first: if any pair shares d = gcd(mᵢ, mⱼ) > 1, check whether aᵢ ≡ aⱼ (mod d). Any mismatch proves zero solutions exist; if all pairs agree, either split each modulus into prime powers (retaining the highest power p^{e} of each prime p with remainder aᵢ mod p^{e} from an original congruence whose modulus is divisible by p^{e}) to form a pairwise coprime system, or merge congruences two at a time: write x = a₁ + m₁k, solve m₁k ≡ a₂ − a₁ (mod m₂) to get k ≡ k₀ (mod m₂/d) where d = gcd(m₁, m₂), and substitute k = k₀ + (m₂/d)t back into x = a₁ + m₁k to produce the single merged congruence x ≡ a₁ + m₁k₀ (mod lcm(m₁, m₂)), repeating until one congruence remains.'
- When solving a pairwise coprime system by CRT recombination, reduce each partial product Mᵢ modulo mᵢ before computing its inverse yᵢ ≡ Mᵢ⁻¹ (mod mᵢ) so Extended Euclid runs on small integers (if you merged congruences two at a time instead, skip straight to reducing and checking the single remaining congruence).
- Reduce the combined solution modulo the combined modulus L (where L = M = ∏ mᵢ for pairwise coprime moduli, or L = lcm(m₁, ..., m_{k}) for compatible non-coprime moduli) into the canonical range 0 ≤ x < L.
- Verify the final reduced residue by substituting it back into every original congruence.
flow:
- ask: After confirming compatibility and reducing to pairwise coprime moduli, do you have only two small moduli?
  "yes": Step upward from the residue of the larger modulus by multiples of that modulus until the smaller congruence matches.
  "no": Use the CRT recombination formula x ≡ ∑ aᵢ Mᵢ yᵢ (mod M) with Extended Euclid for each inverse yᵢ.
```

## Common mistakes

```quarry-counter
- wrong: Since 10 ≡ 0 (mod 5), we have 2^{10} ≡ 2⁰ (mod 5).
  why: Reducing an exponent modulo the base modulus m is not valid in general (even though it works for isolated pairs such as 3^{k} mod 8 because 3² ≡ 1 mod 8). Here 10 ≡ 0 (mod 5), yet 2^{10} = 1,024 ≡ 4 (mod 5) whereas 2⁰ = 1 ≡ 1 (mod 5).
  right: Reduce bases modulo m and evaluate powers via repeated squaring; exponent reduction uses a separate exponent modulus (the multiplicative period, covered in the next lesson).
```

## Tips

- Whenever a problem asks to divide by a modulo m, ask first: 'Is gcd(a, m) = 1?' If yes, multiply by a⁻¹.
- For a modular power or product with a residue near the modulus, swap in its negative representative (such as 29 ≡ −4 (mod 33) or 10 ≡ −1 (mod 11)) so squaring and multiplying stay tiny.

## Reminders

```quarry-remind
- skill: Euclidean algorithm and Bézout
  text: Bézout's identity sa + tm = 1 directly produces the modular inverse s ≡ a⁻¹ (mod m).
- skill: Relations and equivalence classes
  text: Congruence modulo m is an equivalence relation that splits ℤ into exactly m residue classes [0], [1], ..., [m − 1].
```

## Practice ladder

```quarry-ladder
- id: discrete-mathematics/number-theory-and-modular-arithmetic/modular-arithmetic-and-crt/ladder/modular-inverse-via-extended-euclid
  title: Finding a modular inverse via Extended Euclid
  q: Find the inverse of 7 modulo 26 and solve 7x ≡ 3 (mod 26).
  steps:
  - do: 'Run Extended Euclid on (26, 7): 26 = 3(7) + 5; 7 = 1(5) + 2; 5 = 2(2) + 1. Back-substituting gives 1 = 5 − 2(7 − 5) = 3(5) − 2(7) = 3(26 − 3 · 7) − 2(7) = 3(26) − 11(7).'
    because: Bézout expresses 1 as a combination of 26 and 7.
  - do: 'Read modulo 26: −11 · 7 ≡ 1 (mod 26), and −11 + 26 = 15, so 7⁻¹ ≡ 15 (mod 26).'
    because: Adding the modulus 26 gives the standard inverse in {0..25}.
  - do: 'Multiply both sides of 7x ≡ 3 (mod 26) by 15: x ≡ 15 · 3 = 45 ≡ 19 (mod 26).'
    because: Multiplying by 7⁻¹ isolates x cleanly.
  a: "7⁻¹ ≡ 15 (mod 26) and x ≡ 19 (mod 26)."
  check: "7 · 15 = 105 = 4(26) + 1 ≡ 1 (mod 26) verifies the inverse, and 7 · 19 = 133 = 5(26) + 3 ≡ 3 (mod 26) verifies x."
- id: discrete-mathematics/number-theory-and-modular-arithmetic/modular-arithmetic-and-crt/ladder/divisibility-by-9-via-mod
  title: Proving the digit-sum rule for 9 using mod
  q: Use modular arithmetic to show that 4,752 ≡ 4 + 7 + 5 + 2 (mod 9).
  steps:
  - do: Note 10 ≡ 1 (mod 9), so every power satisfies 10^{k} ≡ 1^{k} = 1 (mod 9).
    because: Congruence preserves nonnegative integer powers for arbitrary bases (negative powers require an invertible base).
  - do: Expand 4,752 = 4(10³) + 7(10²) + 5(10¹) + 2 ≡ 4(1) + 7(1) + 5(1) + 2 = 18 ≡ 0 (mod 9).
    because: Replacing every 10^{k} with 1 reduces the integer to its digit sum mod 9.
  a: "4,752 ≡ 18 ≡ 0 (mod 9), so 9 divides 4,752."
  check: "4,752 = 9 · 528 + 0 (remainder 0) and 4 + 7 + 5 + 2 = 18 = 9 · 2 + 0 (remainder 0), so both sides leave remainder 0 modulo 9 and 4,752 ≡ 4 + 7 + 5 + 2 (mod 9)."
- id: discrete-mathematics/number-theory-and-modular-arithmetic/modular-arithmetic-and-crt/ladder/fast-modular-exponentiation
  title: Fast modular exponentiation
  q: Compute 2^{20} mod 11 by repeated squaring.
  steps:
  - do: Decompose exponent 20 = 16 + 4 = 2⁴ + 2².
    because: Writing 20 = 16 + 4 turns 2^{20} into 2^{16} · 2⁴ by the product rule for exponents, so repeated squaring supplies both factors.
  - do: 'Square modulo 11: 2¹ ≡ 2, 2² ≡ 4, 2⁴ ≡ 16 ≡ 5, 2⁸ ≡ 25 ≡ 3, 2^{16} ≡ 9 (mod 11).'
    because: Squaring and reducing at each step keeps values below 100.
  - do: Multiply 2^{16} · 2⁴ ≡ 9 · 5 = 45 ≡ 1 (mod 11).
    because: "45 = 4(11) + 1."
  a: "1"
  check: From the powers computed above, 2^{10} = 2⁸ · 2² ≡ 3 · 4 = 12 ≡ 1 (mod 11), so squaring gives 2^{20} = (2^{10})² ≡ 1² = 1 (mod 11).
```

## Flash cards

```quarry-flash
- id: discrete-mathematics/number-theory-and-modular-arithmetic/modular-arithmetic-and-crt/flash/when-inverse-exists
  q: Under what exact condition does a have a multiplicative inverse modulo m?
  a: If and only if gcd(a, m) = 1.
- id: discrete-mathematics/number-theory-and-modular-arithmetic/modular-arithmetic-and-crt/flash/crt-modulus-condition
  q: What condition must moduli m₁, ..., m_{k} satisfy for the Chinese Remainder Theorem to guarantee a unique solution modulo their product?
  a: 'They must be pairwise coprime: gcd(mᵢ, mⱼ) = 1 for all i ≠ j.'
- id: discrete-mathematics/number-theory-and-modular-arithmetic/modular-arithmetic-and-crt/flash/inverse-of-4-mod-9
  q: Find the multiplicative inverse of 4 modulo 9.
  a: "7, because 4 · 7 = 28 = 3(9) + 1 ≡ 1 (mod 9)."
```
