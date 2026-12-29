---
id: "963c498c-5ce3-59f7-9f86-8107eb849ca3"
slug: share-a-key-or-publish-one
title: Share a key or publish one
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/encryption-and-security/share-a-key-or-publish-one
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: wp-symmetric-key
    publisher: Wikipedia contributors
    title: 'Wikipedia: Symmetric-key algorithm'
    url: https://en.wikipedia.org/wiki/Symmetric-key_algorithm
    accessed: "2026-12-06"
    license: CC BY-SA 4.0
  - id: wp-public-key
    publisher: Wikipedia contributors
    title: 'Wikipedia: Public-key cryptography'
    url: https://en.wikipedia.org/wiki/Public-key_cryptography
    accessed: "2026-12-06"
    license: CC BY-SA 4.0
  - id: sa-wireless-networks
    publisher: Systems Approach LLC
    title: 'Computer Networks: A Systems Approach: 2.7 Wireless Networks'
    url: https://book.systemsapproach.org/direct/wireless.html
    accessed: "2026-12-25"
    license: CC BY 4.0
    section: Security of Wireless Links
  - id: wp-key-exchange
    publisher: Wikipedia contributors
    title: 'Wikipedia: Key exchange'
    url: https://en.wikipedia.org/wiki/Key_exchange
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
  - id: diffie-hellman-1976
    publisher: IEEE Transactions on Information Theory
    title: 'Whitfield Diffie and Martin E. Hellman: New Directions in Cryptography'
    url: https://ee.stanford.edu/~hellman/publications/24.pdf
    accessed: "2026-12-25"
    license: All rights reserved
---

# Share a key or publish one

## In plain words

A padlock anyone can snap shut, but only its owner can open, lets strangers send the owner a locked box.

**Symmetric key encryption** uses the same key to encrypt the plaintext and to decrypt the ciphertext, so the key is a secret that both sides must hold. [src:wp-symmetric-key] **Public key encryption** uses a pair of related keys: a **public key**, which can be given to anyone, and a **private key**, which its owner keeps secret. [src:wp-public-key] Anyone can encrypt a message with the receiver's public key, but only the holder of the matching private key can decrypt it. [src:wp-public-key]

Remember one sentence: encrypt with the receiver's public key, and only the receiver's private key opens it. To look it up, see the opening of Wikipedia's article Public-key cryptography. [src:wp-public-key]

## Picture

```quarry-visual
caption: Which key does what in symmetric and public key encryption
alt: A table comparing symmetric and public key encryption. Symmetric encryption encrypts and decrypts with one shared key, which both sides keep secret. Public key encryption encrypts with the receiver's public key and decrypts with the receiver's private key, and only the private key is kept secret, by the receiver. The last row, what is kept secret, is marked. [src:wp-public-key]
drawing:
  kind: value_rows
  params:
    headings:
    - Use
    - Symmetric
    - Public key
    rows:
    - - Encrypt with
      - shared key
      - public key
    - - Decrypt with
      - shared key
      - private key
    - - Kept secret
      - shared key
      - private key
    focus:
    - 3
  alt: A table comparing symmetric and public key encryption. Symmetric encryption encrypts and decrypts with one shared key, which both sides keep secret. Public key encryption encrypts with the receiver's public key and decrypts with the receiver's private key, and only the private key is kept secret, by the receiver. The last row, what is kept secret, is marked. [src:wp-public-key]
```

![A table comparing symmetric and public key encryption. Symmetric encryption encrypts and decrypts with one shared key, which both sides keep secret. Public key encryption encrypts with the receiver's public key and decrypts with the receiver's private key, and only the private key is kept secret, by the receiver. The last row, what is kept secret, is marked.](./assets/diagrams/share-a-key-or-publish-one-picture-1.svg)

## Why it works

Data sent over a wireless network can be picked up by any receiver in reach, so a shared key cannot be sent along with the message: anyone listening would get it and could decrypt everything sent with it. [src:sa-wireless-networks] [src:wp-key-exchange] That is the key distribution problem, and before public key encryption, keys were sent physically, at great cost. [src:diffie-hellman-1976] With public key encryption the public key can be published openly, and the security depends only on keeping the private key secret. [src:wp-public-key]

Public key systems are slower than symmetric ones, so a connection often uses public key encryption once to send a new symmetric key, and the faster symmetric encryption for the rest. [src:wp-public-key] Third parties called certificate authorities certify who owns a public key, so a sender can trust that a key really belongs to the receiver. [src:wp-public-key]

## The rule

In symmetric key encryption one key both encrypts and decrypts, and every side that holds it must keep it secret. [src:wp-symmetric-key] In public key encryption the sender encrypts with the receiver's public key and does not need the receiver's private key, which is the only key that decrypts. [src:wp-public-key]

## How to do it

1. Decide who will read the message: that person is the receiver.
2. For public key encryption, encrypt with the receiver's public key.
3. Send the ciphertext; it does not matter who else sees it or the public key.
4. The receiver decrypts with their own private key.

## Trace

```quarry-trace
caption: Trace a message Bob sends to Alice with public key encryption
columns:
- Who
- Does
- With
rows:
- cells:
  - Alice
  - publishes her public key
  - —
  text: A public key can be given out openly. [src:wp-public-key]
- cells:
  - Bob
  - encrypts his message
  - Alice's public key
  text: Anyone can encrypt with Alice's public key. [src:wp-public-key]
- cells:
  - Eve
  - copies the ciphertext
  - —
  text: Eve has the public key too, but it does not decrypt the message, so she cannot read it. [src:wp-public-key]
- cells:
  - Alice
  - decrypts the message
  - her private key
  text: Only the matching private key decrypts it. [src:wp-public-key]
```

## The trap

Bob encrypts with Alice's public key, not his own: a message encrypted with Bob's public key could be decrypted only with Bob's private key, which Alice does not have. [src:wp-public-key]

A public key is not a secret to protect, and publishing it is the point; the key that must never be sent or shown is the private key. [src:wp-public-key]

## Quick checks

```quarry-quick
- id: computer-science-foundations/encryption-and-security/share-a-key-or-publish-one/which-key
  q: Bob wants to send Alice a message that only Alice can read. Which key does he encrypt it with?
  a: Alice's public key.
  why: Anything encrypted with Alice's public key can be decrypted only with her private key, which only Alice holds.
  cite: wp-public-key
- id: computer-science-foundations/encryption-and-security/share-a-key-or-publish-one/why-both
  q: Why does a connection often send a symmetric key with public key encryption instead of using public key encryption for everything?
  a: Public key encryption is slower, so it is used once to send a symmetric key, and the faster symmetric encryption is used for the rest.
  why: The public key step solves the key distribution problem, and the symmetric key does the bulk of the work.
  cite: wp-public-key
```
