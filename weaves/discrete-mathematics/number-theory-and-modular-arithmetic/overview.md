---
id: "29f5e20f-99a8-51ab-917c-d033eaf1ff0b"
slug: overview
title: Number theory and cryptography
version: "1.0.0"
contentType: reference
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
  lessons:
  - divisibility-and-prime-factorization
  - euclidean-algorithm-and-bezout
  - modular-arithmetic-and-crt
  - euler-totient-fermat-and-rsa
---

# Number theory and cryptography

## The story

Properties of whole numbers and remainders power hash tables, error-detecting codes, and public-key encryption across the internet. This unit develops the division algorithm, unique prime factorization, Euclid's GCD algorithm and Bézout's identity, modular arithmetic, modular inverses, the Chinese Remainder Theorem, Fermat's Little Theorem, Euler's totient, and RSA.

## In picture-book words

```quarry-eli5
text: |-
  Every time you read a 12-hour clock, you perform modular arithmetic: 9 hours after 5 o'clock lands on 2 o'clock because 14 wraps around 12 with remainder 2. Two numbers that land on the same clock position are congruent modulo m, and you can add, subtract, and multiply them right on the clock face.

  In the same way that molecules break into unique atoms, every integer above 1 breaks into a unique product of prime numbers. Factoring a 600-digit product of two suitably chosen large primes has no known fast classical algorithm, whereas computing remainders, greatest common divisors, and modular powers runs fast for standard cryptographic exponent sizes and implementations.

  RSA public-key encryption builds on this asymmetry: anyone can lock a message with the public key, while a holder of the private exponent d can decrypt without keeping the prime factors (in textbook RSA, messages 0 and 1 remain unchanged). Recovering Euler's totient from the modulus is equivalent in difficulty to factoring, though the hardness of factoring alone does not by itself prove that decrypting arbitrary RSA ciphertexts is equally hard.
visual:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        M[Message m] -->|m^e mod n| C[Ciphertext c]
        C -->|c^d mod n| R((Recovered m))
    title: Modular lock and key in RSA
  caption: Raising m to the public exponent e locks it modulo n; raising c to the private inverse d recovers m.
```

## The plan

```quarry-plan
know:
- The Division Algorithm writes any integer a and divisor b > 0 uniquely as a = bq + r with 0 ≤ r < b (even when a is negative).
- The Fundamental Theorem of Arithmetic guarantees every integer n ≥ 2 has a unique prime factorization up to factor order.
- Euclid's algorithm computes gcd(a, b) via repeated remainders, and the Extended Euclidean algorithm yields Bézout integers s, t with sa + tb = gcd(a, b).
- An integer a has a modular inverse modulo m iff gcd(a, m) = 1; pairwise coprime moduli solve uniquely modulo their product by the Chinese Remainder Theorem.
- Fermat's Little Theorem and Euler's Theorem reduce large modular exponents and make RSA decryption (m^{e})^{d} ≡ m (mod pq) work.
rebuild:
- 'Euclidean invariant: any common divisor d of a and b also divides r = a − bq, and any common divisor of b and r divides a = bq + r, so gcd(a, b) = gcd(b, r).'
- 'RSA decryption exponent: choose e coprime to φ(n) = (p − 1)(q − 1) and run the Extended Euclidean algorithm on (e, φ(n)) to get ed ≡ 1 (mod φ(n)).'
sheet:
- 'Division Algorithm: for every integer a and positive integer b > 0, there are unique integers q and r with a = bq + r and 0 ≤ r < b.'
- 'Bézout''s Identity: sa + tb = gcd(a, b) for some integers s, t.'
- 'Congruence: a ≡ b (mod m) iff m ∣ (a − b).'
- 'Euler''s totient: φ(p) = p − 1, φ(pq) = (p − 1)(q − 1) for distinct primes p, q.'
- 'Euler''s Theorem: if gcd(a, n) = 1, then a^{φ(n)} ≡ 1 (mod n).'
devices:
- 'Remainder r is always nonnegative and strictly less than the divisor: 0 ≤ r < b.'
- Extended Euclid walks down by remainders, then walks back up to express gcd as sa + tb.
- Inverses exist mod m exactly when gcd(a, m) = 1.
```

## Refreshers

```quarry-refresh
id: discrete-mathematics/number-theory-and-modular-arithmetic/refresh/remainders-for-negative-dividends
title: Remainders for negative dividends
plain: In number theory, the remainder r when dividing a by b > 0 must satisfy 0 ≤ r < b, even when a is negative. For negative dividends, pick the greatest multiple of b that is less than or equal to a so r stays nonnegative.
why: Requiring 0 ≤ r < b gives every integer a unique canonical remainder in {0, 1, ..., b − 1}, selecting one standard representative for each congruence class modulo b.
steps:
- 'The problem: find the quotient q and remainder r when dividing −17 by 5.'
- 'Check multiples of 5 near −17: 5(−3) = −15 is above −17, while 5(−4) = −20 sits directly below −17.'
- Choose q = −4 so the remainder r = −17 − (−20) = 3.
- 'Verify the remainder bound: 0 ≤ 3 < 5 holds.'
- 'Write −17 = 5(−4) + 3. Check: −20 + 3 = −17.'
tryit:
- id: discrete-mathematics/number-theory-and-modular-arithmetic/refresh/remainders-for-negative-dividends/try/minus-23-mod-6
  q: Find the quotient q and remainder r (0 ≤ r < 6) when dividing −23 by 6.
  a: q = −4 and r = 1, because −23 = 6(−4) + 1 = −24 + 1.
- id: discrete-mathematics/number-theory-and-modular-arithmetic/refresh/remainders-for-negative-dividends/try/minus-14-mod-7
  q: What is the remainder when −14 is divided by 7?
  a: "0, because −14 = 7(−2) + 0."
counter:
- wrong: Dividing −17 by 5 gives quotient −3 and remainder −2.
  why: A remainder of −2 violates the Division Algorithm requirement 0 ≤ r < 5.
  right: Step one multiple lower to q = −4 so r = 3 lies in {0, 1, 2, 3, 4}.
tips:
- Think of moving to the left on the number line to the nearest multiple of b, then stepping right by r.
- 'Quick check for negative a: add multiples of b until the value first enters {0, 1, ..., b − 1}.'
visual:
  kind: walk
  params:
    lo: -21
    hi: -14
    start: -20
    moves:
    - 3
  caption: From multiple −20 = 5(−4), stepping right by remainder r = 3 lands on −17.
```

```quarry-refresh
id: discrete-mathematics/number-theory-and-modular-arithmetic/refresh/binary-decomposition-of-exponents
title: Binary decomposition of exponents
plain: 'Picture weighing an object on a balance scale using doubling weights of 1, 2, 4, 8, ... grams: every positive integer splits uniquely into a sum of distinct powers of 2 (its binary representation). Exponent rules then turn a^{n} into a product of repeated squares, cutting thousands of multiplications down to a handful.'
why: Computing 7^{1000} mod 55 by multiplying 7 a thousand times is slow, whereas repeated squaring needs at most 10 squarings.
steps:
- 'The problem: write 3^{13} as a product of power-of-2 powers of 3.'
- 'Write 13 as a sum of powers of 2 by subtracting the largest power of 2 that fits at each step: 13 − 8 = 5, 5 − 4 = 1, 1 − 1 = 0, giving 13 = 8 + 4 + 1 = 2³ + 2² + 2⁰ (binary 1101).'
- 'Apply the product rule for exponents: 3^{13} = 3⁸ · 3⁴ · 3¹.'
- 'Build the repeated squares: 3¹ = 3, 3² = 9, 3⁴ = 81, 3⁸ = 6,561.'
- 'Multiply only the powers matching binary 1-bits: 6,561 · 81 · 3 = 6,561 · 243 = 1,594,323. Check: 3⁶ = 729 gives 3^{13} = 3 · (3⁶)² = 3 · 531,441 = 1,594,323.'
tryit:
- id: discrete-mathematics/number-theory-and-modular-arithmetic/refresh/binary-decomposition-of-exponents/try/decompose-exponent-11
  q: Write a^{11} as a product of power-of-2 powers of a.
  a: Since 11 = 8 + 2 + 1, a^{11} = a⁸ · a² · a¹.
- id: discrete-mathematics/number-theory-and-modular-arithmetic/refresh/binary-decomposition-of-exponents/try/squarings-for-exponent-32
  q: How many squarings reach a^{32} starting from a¹?
  a: "5 squarings: a¹ → a² → a⁴ → a⁸ → a^{16} → a^{32}."
counter:
- wrong: To compute a^{13}, add a⁸ + a⁴ + a¹.
  why: Adding exponents corresponds to MULTIPLYING powers with the same base, not adding them.
  right: a^{8 + 4 + 1} = a⁸ · a⁴ · a¹.
tips:
- Reduce the base modulo m first, and then reduce modulo m after every squaring and multiplication so every product of two residues stays at most (m − 1)².
- Write the binary bits of the exponent from left to right to check off which powers you multiply.
visual:
  kind: bit_place_values
  params:
    bits: "1101"
  caption: Binary 1101 splits exponent 13 into 8 + 4 + 1, so a^{13} = a⁸ · a⁴ · a¹.
```

## Vocabulary

```quarry-vocab
- id: discrete-mathematics/number-theory-and-modular-arithmetic/term/divides
  term: divides
  pronunciation: dih-VYDZ
  plain: For integers a ≠ 0 and b, a divides b (written a ∣ b) when b = ak for some integer k with zero remainder.
  like: An exact tile length that covers a floor with zero trimming left over.
  example: "7 ∣ 42 because 42 = 7 · 6; 7 does not divide 45."
  visual:
    kind: grouped_marks
    params:
      groups: 4
      solid: 5
      open: 0
      loose: 0
      label: Groups
    caption: Zero loose marks remain when 20 splits into 4 equal groups of 5, showing 5 ∣ 20.
- id: discrete-mathematics/number-theory-and-modular-arithmetic/term/coprime
  term: coprime (relatively prime)
  pronunciation: KOH-prym
  plain: Two integers a and b whose greatest common divisor is 1, sharing no prime factor in common.
  like: Two gears with 8 and 15 teeth that share no factor above 1, so every tooth eventually meets every other tooth.
  example: "8 and 15 are coprime because gcd(8, 15) = 1 even though neither is prime."
  visual:
    kind: value_rows
    params:
      headings:
      - Pair
      - gcd(a, b)
      - Coprime?
      rows:
      - - (8, 15)
        - "1"
        - "Yes"
      - - (12, 18)
        - "6"
        - "No"
      - - (14, 25)
        - "1"
        - "Yes"
      focus:
      - 1
      - 3
    caption: Composite numbers like 8 and 15 are coprime whenever their prime factor sets do not overlap.
- id: discrete-mathematics/number-theory-and-modular-arithmetic/term/bezout-identity
  term: Bézout's identity
  pronunciation: bay-ZOOZ eye-DEN-tih-tee
  plain: The theorem that for any integers a and b not both zero, there exist integers s and t such that sa + tb = gcd(a, b).
  like: Combining jugs of size a and b (pouring in and out) to measure exactly gcd(a, b) liters.
  example: For 15 and 6, gcd(15, 6) = 3 = 1(15) + (−2)(6).
  visual:
    kind: balance
    params:
      left: "1(15) − 2(6)"
      right: "3 = gcd(15, 6)"
    caption: Bézout coefficients s = 1 and t = −2 combine 15 and 6 to hit gcd(15, 6) = 3 exactly.
- id: discrete-mathematics/number-theory-and-modular-arithmetic/term/congruence-modulo-m
  term: congruence modulo m
  pronunciation: KON-groo-uns MOD-yoo-loh em
  plain: The relation a ≡ b (mod m) meaning m divides (a − b), equivalently that a and b leave the same remainder when divided by m.
  like: Two hours on a clock that point to the exact same dial number.
  example: "29 ≡ 5 (mod 12) because 12 divides 29 − 5 = 24."
  visual:
    kind: fntable
    params:
      in: "n"
      out: n mod 5
      x:
      - -2
      - 3
      - 8
      - 13
      - 18
      "y":
      - 3
      - 3
      - 3
      - 3
      - 3
      eval:
      - 3
    caption: Every number spaced by 5 from 3 shares remainder 3 modulo 5.
- id: discrete-mathematics/number-theory-and-modular-arithmetic/term/modular-inverse
  term: modular inverse
  pronunciation: MOD-yoo-ler IN-vers
  plain: An integer x satisfying ax ≡ 1 (mod m), which exists iff gcd(a, m) = 1.
  like: The integer partner that resets a clock multiplier back to 1.
  example: The inverse of 3 modulo 7 is 5 because 3 · 5 = 15 ≡ 1 (mod 7).
  visual:
    kind: fntable
    params:
      in: x
      out: "3x mod 7"
      x:
      - 1
      - 2
      - 3
      - 4
      - 5
      - 6
      "y":
      - 3
      - 6
      - 2
      - 5
      - 1
      - 4
      solve: 1
    caption: Scanning 3x mod 7 lands on 1 at x = 5, confirming 3⁻¹ ≡ 5 (mod 7).
- id: discrete-mathematics/number-theory-and-modular-arithmetic/term/euler-totient
  term: Euler's totient φ(n)
  pronunciation: OY-lerz TOH-shunt
  plain: The count of positive integers from 1 to n that are coprime to n (gcd(k, n) = 1).
  like: Counting how many numbers on an n-hour clock have valid modular inverses.
  example: φ(10) = 4 because 1, 3, 7, and 9 are the four integers in 1..10 coprime to 10.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Euler totient phi(n) for n = 1..8
        data:
          values:
          - "n": "1"
            phi: 1
          - "n": "2"
            phi: 1
          - "n": "3"
            phi: 2
          - "n": "4"
            phi: 2
          - "n": "5"
            phi: 4
          - "n": "6"
            phi: 2
          - "n": "7"
            phi: 6
          - "n": "8"
            phi: 4
        mark: bar
        encoding:
          x:
            field: "n"
            type: nominal
            title: "n"
          "y":
            field: phi
            type: quantitative
            title: phi(n)
    caption: Primes hit the peak φ(p) = p − 1, whereas composites like 6 drop sharply due to shared factors.
```
