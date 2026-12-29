---
id: "22052cce-15f5-5efd-8c2d-d6e5129c5655"
slug: store-a-password-as-a-salted-hash
title: Store a password as a salted hash
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/encryption-and-security/store-a-password-as-a-salted-hash
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: wp-password
    publisher: Wikipedia contributors
    title: 'Wikipedia: Password'
    url: https://en.wikipedia.org/wiki/Password
    accessed: "2026-12-06"
    license: CC BY-SA 4.0
  - id: wp-cryptographic-hash-function
    publisher: Wikipedia contributors
    title: 'Wikipedia: Cryptographic hash function'
    url: https://en.wikipedia.org/wiki/Cryptographic_hash_function
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
  - id: wp-salt
    publisher: Wikipedia contributors
    title: 'Wikipedia: Salt (cryptography)'
    url: https://en.wikipedia.org/wiki/Salt_(cryptography)
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
  - id: owasp-password-storage
    publisher: OWASP Foundation
    title: 'OWASP Cheat Sheet Series: Password Storage Cheat Sheet'
    url: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
  - id: wp-password-strength
    publisher: Wikipedia contributors
    title: 'Wikipedia: Password strength'
    url: https://en.wikipedia.org/wiki/Password_strength
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
---

# Store a password as a salted hash

## In plain words

A cloakroom ticket proves a coat is yours without the attendant writing down anything about you.

A **password** is secret data, usually a string of characters, used to confirm who someone is. [src:wp-password] A careful site does not store the passwords themselves. It puts each password through a **hashing algorithm**, which turns it into a string of characters called a **hash**, and stores the hash. [src:wp-cryptographic-hash-function] A hash is quick to compute from a password, but the password can be found from the hash only by brute force. [src:wp-cryptographic-hash-function] A **salt** is extra random data added to the password before it is hashed, so two people with the same password get different hashes. [src:wp-salt]

Remember one sentence: the site keeps the salt and the hash, never the password. To look it up, see Wikipedia's article Salt (cryptography). [src:wp-salt] [src:wp-password]

## Picture

```quarry-visual
caption: Two users with the password sunflower and different salts; each hash is SHA-256 of the password and salt
alt: A table of what a site stores for two users who both chose the password sunflower. Ana's salt is k3 and her stored SHA-256 hash begins a9bd1427. Ben's salt is 9w and his stored hash begins ae62d392. The hashes differ because the salts differ, and the password itself is not stored. The second row is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - User
    - Salt
    - Hash begins
    rows:
    - - ana
      - k3
      - a9bd1427
    - - ben
      - "9w"
      - ae62d392
    focus:
    - 2
  alt: A table of what a site stores for two users who both chose the password sunflower. Ana's salt is k3 and her stored SHA-256 hash begins a9bd1427. Ben's salt is 9w and his stored hash begins ae62d392. The hashes differ because the salts differ, and the password itself is not stored. The second row is marked.
```

![A table of what a site stores for two users who both chose the password sunflower. Ana's salt is k3 and her stored SHA-256 hash begins a9bd1427. Ben's salt is 9w and his stored hash begins ae62d392. The hashes differ because the salts differ, and the password itself is not stored. The second row is marked.](./assets/diagrams/store-a-password-as-a-salted-hash-picture-1.svg)

## Why it works

A database of passwords can be leaked, and the aim is that the passwords in it are then not in a usable form. [src:owasp-password-storage] When someone signs in, the site adds the stored salt to the password they type, hashes the result and compares it with the stored hash; the same input always gives the same hash. [src:wp-salt] Without salt, two users with the same password would have the same hash, and one guess checked against the whole database would find both. [src:wp-salt] SHA-256 is one hashing algorithm [src:wp-cryptographic-hash-function], and the table above hashes each password followed by its salt with it.

An attacker with a leaked database still tries common passwords and short ones, so a long, random password is far harder to guess, and a different password on each site keeps one leak from opening other accounts. [src:wp-password] [src:wp-password-strength] A passphrase, several words in a row, is a longer kind of password. [src:wp-password]

## The rule

At sign-up a site picks a random salt and stores the salt with the hash of the password and salt together; at sign-in it hashes the typed password with the same salt and lets the person in only if the hashes match. [src:wp-salt] [src:wp-password]

## How to do it

1. At sign-up, pick a long random salt for the account.
2. Add the salt to the password, hash the result, and store the salt and the hash.
3. At sign-in, add the stored salt to the typed password and hash it.
4. Let the person in only when the new hash equals the stored one.

## Trace

```quarry-trace
caption: Trace a sign-up and two sign-ins for ana, whose salt is k3
columns:
- Step
- The site hashes
- Result
rows:
- cells:
  - sign up with sunflower
  - sunflower + k3
  - stores k3 and a9bd1427…
  text: The site stores the salt and the hash, not the password. [src:wp-salt] [src:wp-password]
- cells:
  - sign in with sunflower
  - sunflower + k3
  - 'a9bd1427…, a match: let in'
  text: The same input gives the same hash, so the hashes match. [src:wp-salt]
- cells:
  - sign in with sunflowers
  - sunflowers + k3
  - 'a different hash: refused'
  text: A different password gives a different hash, so the person is refused. [src:wp-cryptographic-hash-function] [src:wp-salt]
```

## The trap

A hash is not encryption with a key: there is no key that turns a hash back into the password, and the site checks a sign-in by hashing again, not by decrypting. [src:owasp-password-storage] [src:wp-cryptographic-hash-function]

A password made by changing a common word, such as P@$$w0rd, follows the usual rules for length and mixed characters but is still guessed quickly, because attackers try such changes of dictionary words. [src:wp-password-strength] [src:wp-password]

## Quick checks

```quarry-quick
- id: computer-science-foundations/encryption-and-security/store-a-password-as-a-salted-hash/what-is-stored
  q: A site stores passwords the careful way. What does it keep for each account so it can check a sign-in?
  a: The salt and the hash of the password with that salt.
  why: At sign-in it hashes the typed password with the stored salt and compares the result with the stored hash.
  cite: wp-salt
- id: computer-science-foundations/encryption-and-security/store-a-password-as-a-salted-hash/same-password
  q: Two users choose the same password on a site that salts each password. Are their stored hashes the same?
  a: No.
  why: Each account has its own random salt, and a different salt makes a different hash even for the same password.
  cite: wp-salt
```
