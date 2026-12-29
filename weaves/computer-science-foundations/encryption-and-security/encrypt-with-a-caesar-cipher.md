---
id: "02c1a65d-ec51-5c7f-a262-421fdded8563"
slug: encrypt-with-a-caesar-cipher
title: Encrypt with a Caesar cipher
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/encryption-and-security/encrypt-with-a-caesar-cipher
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: fg-encryption-big-picture
    publisher: University of Canterbury Computer Science Education Research Group
    title: 'Computer Science Field Guide: Coding - Encryption, What''s the big picture?'
    url: https://www.csfieldguide.org.nz/en/chapters/coding-encryption/whats-the-big-picture/
    accessed: "2026-12-06"
    license: CC BY-SA 4.0
  - id: wp-caesar-cipher
    publisher: Wikipedia contributors
    title: 'Wikipedia: Caesar cipher'
    url: https://en.wikipedia.org/wiki/Caesar_cipher
    accessed: "2026-12-06"
    license: CC BY-SA 4.0
  - id: fg-substitution-ciphers
    publisher: University of Canterbury Computer Science Education Research Group
    title: 'Computer Science Field Guide: Coding - Encryption, Substitution ciphers'
    url: https://www.csfieldguide.org.nz/en/chapters/coding-encryption/substitution-ciphers/
    accessed: "2026-12-06"
    license: CC BY-SA 4.0
---

# Encrypt with a Caesar cipher

## In plain words

A note passed across a classroom can be read by everyone it passes, unless it is written in a code only the reader knows.

An encryption system turns readable data, the **plaintext**, into a form that looks like nonsense, the **ciphertext**, and a second step, **decryption**, turns the ciphertext back into the plaintext. [src:fg-encryption-big-picture] The **key** is the secret value or setting that unlocks an encrypted message. [src:fg-encryption-big-picture] A **Caesar cipher** replaces each letter of the plaintext with the letter a fixed number of places along the alphabet, and that number is its key. [src:wp-caesar-cipher] [src:fg-substitution-ciphers]

Remember one sentence: encrypt by counting the key forward from each letter, and decrypt by counting it back. To look it up, see the Field Guide's section Substitution ciphers. [src:fg-substitution-ciphers]

## Picture

```quarry-visual
caption: Letters encrypted by a Caesar cipher with key 3 [src:wp-caesar-cipher]
alt: A table of four plaintext letters and their ciphertext letters with key 3. C becomes F, A becomes D, T becomes W, and Y becomes B, because counting 3 on from Y runs past Z and goes back to A. The fourth row is marked. [src:wp-caesar-cipher]
drawing:
  kind: value_rows
  params:
    headings:
    - Plaintext
    - Key 3
    rows:
    - - C
      - F
    - - A
      - D
    - - T
      - W
    - - "Y"
      - B
    focus:
    - 4
  alt: A table of four plaintext letters and their ciphertext letters with key 3. C becomes F, A becomes D, T becomes W, and Y becomes B, because counting 3 on from Y runs past Z and goes back to A. The fourth row is marked. [src:wp-caesar-cipher]
```

![A table of four plaintext letters and their ciphertext letters with key 3. C becomes F, A becomes D, T becomes W, and Y becomes B, because counting 3 on from Y runs past Z and goes back to A. The fourth row is marked.](./assets/diagrams/encrypt-with-a-caesar-cipher-picture-1.svg)

## Why it works

Numbering the letters A as 0 up to Z as 25, encryption with key n adds n to a letter's number and keeps the remainder after dividing by 26; decryption subtracts n and adds 26 when the result falls below 0, so B, which is 1, minus 3 gives Y, which is 24. [src:wp-caesar-cipher] That remainder is why counting on from Y with key 3 gives B: the count runs past Z and starts again at A. [src:wp-caesar-cipher]

The same replacement is used for the whole message, so a Caesar cipher is a substitution cipher: every A in the plaintext becomes the same ciphertext letter. [src:wp-caesar-cipher] [src:fg-substitution-ciphers]

## The rule

With key k, a Caesar cipher encrypts each letter as the letter k places later in the alphabet, going from Z back to A, and decrypts each letter as the letter k places earlier. [src:wp-caesar-cipher]

## How to do it

1. Write the plaintext in capital letters and leave spaces as they are.
2. For each letter, count forward through the alphabet as many places as the key, going from Z to A.
3. Write down the letter where the count stops.
4. To decrypt, count back the same number of places from each ciphertext letter, going from A back to Z.

## Trace

```quarry-trace
caption: Trace the encryption of ZOO with key 3 [src:wp-caesar-cipher]
columns:
- Letter
- Count 3 on
- Ciphertext
rows:
- cells:
  - Z
  - A, B, C
  - C
  text: Counting on from Z goes back to A, so Z becomes C. [src:wp-caesar-cipher]
- cells:
  - O
  - P, Q, R
  - R
  text: Three places on from O is R. [src:wp-caesar-cipher]
- cells:
  - O
  - P, Q, R
  - R
  text: The same letter always becomes the same ciphertext letter, R again. [src:wp-caesar-cipher]
- cells:
  - ZOO
  - —
  - CRR
  text: The ciphertext is CRR. [src:wp-caesar-cipher]
```

## The trap

Decrypting counts back, not forward: with key 3, the ciphertext letter D decrypts to A, while counting 3 on would give G. [src:wp-caesar-cipher]

A key of 26 counts all the way round the alphabet and leaves every letter as it was, so it hides nothing. [src:fg-substitution-ciphers] Key 13 is the one key that is its own reverse: counting 13 on twice is 26, so the same step encrypts and decrypts, as ROT13 does. [src:fg-substitution-ciphers]

## Quick checks

```quarry-quick
- id: computer-science-foundations/encryption-and-security/encrypt-with-a-caesar-cipher/decrypt-khoor
  q: A message was encrypted with a Caesar cipher with key 3 and reads KHOOR. What is the plaintext?
  a: HELLO.
  why: Counting 3 back from each letter gives K to H, H to E, O to L, O to L and R to O.
  cite: wp-caesar-cipher
- id: computer-science-foundations/encryption-and-security/encrypt-with-a-caesar-cipher/key-thirteen
  q: With key 13, what does N encrypt to, and what does A encrypt to?
  a: N encrypts to A, and A encrypts to N.
  why: Thirteen places on from N runs past Z to A, and thirteen on from A is N, so key 13 swaps the two halves of the alphabet.
  cite: fg-substitution-ciphers
```
