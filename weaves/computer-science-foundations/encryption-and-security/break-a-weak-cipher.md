---
id: "22812dba-de49-5bfa-978f-b6622d03ca69"
slug: break-a-weak-cipher
title: Break a weak cipher
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/encryption-and-security/break-a-weak-cipher
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: wp-brute-force-attack
    publisher: Wikipedia contributors
    title: 'Wikipedia: Brute-force attack'
    url: https://en.wikipedia.org/wiki/Brute-force_attack
    accessed: "2026-12-06"
    license: CC BY-SA 4.0
  - id: wp-caesar-cipher
    publisher: Wikipedia contributors
    title: 'Wikipedia: Caesar cipher'
    url: https://en.wikipedia.org/wiki/Caesar_cipher
    accessed: "2026-12-06"
    license: CC BY-SA 4.0
  - id: sweigart-caesar-cipher
    publisher: Al Sweigart
    title: 'Invent Your Own Computer Games with Python, 4th Edition, Chapter 14: Caesar Cipher'
    url: https://inventwithpython.com/invent4thed/chapter14.html
    accessed: "2026-12-25"
    license: Creative Commons
  - id: sa-cryptographic-building-blocks
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 8.2 Cryptographic Building Blocks'
    url: https://book.systemsapproach.org/security/crypto.html
    accessed: "2026-12-25"
    license: CC BY 4.0
  - id: wp-frequency-analysis
    publisher: Wikipedia contributors
    title: 'Wikipedia: Frequency analysis'
    url: https://en.wikipedia.org/wiki/Frequency_analysis
    accessed: "2026-12-06"
    license: CC BY-SA 4.0
  - id: wp-key-cryptography
    publisher: Wikipedia contributors
    title: 'Wikipedia: Key (cryptography)'
    url: https://en.wikipedia.org/wiki/Key_(cryptography)
    accessed: "2026-12-06"
    license: CC BY-SA 4.0
---

# Break a weak cipher

## In plain words

A bicycle lock with one dial of ten digits opens after ten tries at most, so the number of possible combinations is what protects it.

A **brute-force attack** submits many possible keys in the hope of guessing the right one. [src:wp-brute-force-attack] A Caesar cipher has only 25 keys that change the message, so an attacker can decrypt it with each one and keep the result that makes sense. [src:wp-caesar-cipher] A computer can quickly try all 25. [src:sweigart-caesar-cipher] **Frequency analysis** is a second attack: it counts how often each letter appears in the ciphertext and matches the most common ones with the most common letters of the language. [src:wp-frequency-analysis]

Remember one sentence: a cipher is only as strong as the number of keys an attacker must try. To look it up, see Wikipedia's article Key (cryptography), section Key sizes. [src:wp-key-cryptography]

## Picture

```quarry-visual
caption: A brute-force attack on the ciphertext KHOOR
alt: A table of four keys tried on the ciphertext KHOOR. Key 1 gives JGNNQ, key 2 gives IFMMP, key 3 gives HELLO, and key 4 gives GDKKN. Only key 3 gives an English word, and that row is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Key tried
    - KHOOR becomes
    rows:
    - - "1"
      - JGNNQ
    - - "2"
      - IFMMP
    - - "3"
      - HELLO
    - - "4"
      - GDKKN
    focus:
    - 3
  alt: A table of four keys tried on the ciphertext KHOOR. Key 1 gives JGNNQ, key 2 gives IFMMP, key 3 gives HELLO, and key 4 gives GDKKN. Only key 3 gives an English word, and that row is marked.
```

![A table of four keys tried on the ciphertext KHOOR. Key 1 gives JGNNQ, key 2 gives IFMMP, key 3 gives HELLO, and key 4 gives GDKKN. Only key 3 gives an English word, and that row is marked.](./assets/diagrams/break-a-weak-cipher-picture-1.svg)

## Why it works

In English text, E, T, A and O are the most common letters, while Z, Q, X and J are rare. [src:wp-frequency-analysis] A Caesar cipher moves every letter by the same amount, so the ciphertext keeps that pattern, only moved along the alphabet, and the most common ciphertext letter is a good guess for E. [src:wp-caesar-cipher] [src:wp-frequency-analysis]

Real encryption systems have an enormous number of possible keys, and preferably keys hundreds or thousands of binary digits long. [src:wp-brute-force-attack] [src:wp-key-cryptography] The work of a brute-force attack grows exponentially with the key size [src:wp-brute-force-attack]: as the unit Information in bits showed, n bits have 2 to the power n patterns, so each extra bit doubles the keys to try.

## The rule

Brute force tries every key; frequency analysis matches the commonest ciphertext letters with the commonest letters of the language. [src:wp-brute-force-attack] [src:wp-frequency-analysis] A key of n bits has 2 to the power n possible values, and the larger the key size, the longer a brute-force attack takes. [src:sa-cryptographic-building-blocks] [src:wp-key-cryptography]

## How to do it

1. To brute-force a Caesar cipher, decrypt the ciphertext with each key from 1 to 25.
2. Keep the key whose result reads as words of the language.
3. To use frequency analysis, count each letter of the ciphertext.
4. Guess that the commonest letter stands for E, count forward from E to it, going from Z to A if needed, and decrypt with that count as the key.

## Trace

```quarry-trace
caption: Trace a frequency analysis of WKH WUHH LV JUHHQ
columns:
- Step
- Finding
- Result
rows:
- cells:
  - Count the letters
  - H 5, W 2, U 2, the others 1
  - H is the commonest
  text: H appears five times, more than any other letter.
- cells:
  - Guess H stands for E
  - E to H is 3 places on
  - key 3
  text: E is among the commonest letters of English text [src:wp-frequency-analysis], and counting E, F, G, H is 3 places.
- cells:
  - Decrypt with key 3
  - count 3 back from each letter
  - THE TREE IS GREEN
  text: The result reads as English, so the guess was right. [src:wp-caesar-cipher]
```

## The trap

Encrypting twice adds no security: a Caesar cipher with key 3 and then key 5 gives the same ciphertext as one with key 8, so an attacker still has only 25 keys to try. [src:wp-caesar-cipher]

Frequency analysis is a guess, not a proof: in a short message the commonest letter need not be E, so the next guess is T or A, and the right key is the one whose result reads as words. [src:wp-frequency-analysis] [src:wp-caesar-cipher]

## Quick checks

```quarry-quick
- id: computer-science-foundations/encryption-and-security/break-a-weak-cipher/how-many-keys
  q: How many keys does a brute-force attack need to try to be sure of breaking a Caesar cipher on English text?
  a: "25."
  why: Keys 1 to 25 each move the letters a different amount, and key 26 moves them all the way round to where they started.
  cite: wp-caesar-cipher
- id: computer-science-foundations/encryption-and-security/break-a-weak-cipher/one-more-bit
  q: A key of 10 bits has 1024 possible values. How many does a key of 11 bits have?
  a: "2048."
  why: "11 bits have 2 to the power 11 patterns, which is twice the 1024 of 10 bits."
  cite: wp-brute-force-attack
```
