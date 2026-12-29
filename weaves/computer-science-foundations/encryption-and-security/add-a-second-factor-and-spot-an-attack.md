---
id: ebf85fb2-758e-56aa-b917-f12eefff66a3
slug: add-a-second-factor-and-spot-an-attack
title: Add a second factor and spot an attack
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/encryption-and-security/add-a-second-factor-and-spot-an-attack
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: wp-multi-factor-authentication
    publisher: Wikipedia contributors
    title: 'Wikipedia: Multi-factor authentication'
    url: https://en.wikipedia.org/wiki/Multi-factor_authentication
    accessed: "2026-12-06"
    license: CC BY-SA 4.0
  - id: wp-phishing
    publisher: Wikipedia contributors
    title: 'Wikipedia: Phishing'
    url: https://en.wikipedia.org/wiki/Phishing
    accessed: "2026-12-06"
    license: CC BY-SA 4.0
  - id: wp-malware
    publisher: Wikipedia contributors
    title: 'Wikipedia: Malware'
    url: https://en.wikipedia.org/wiki/Malware
    accessed: "2026-12-06"
    license: CC BY-SA 4.0
---

# Add a second factor and spot an attack

## In plain words

A bank machine asks for the card in your hand and the number in your head, so a stolen card alone is not enough.

**Multi-factor authentication** lets someone into a website or application only after they present two or more distinct types of evidence, called **factors**. [src:wp-multi-factor-authentication] The kinds are something the user knows, such as a password or PIN; something the user has, such as a bank card, a phone or a security token; and something the user is, such as a fingerprint or voice. [src:wp-multi-factor-authentication] **Phishing** is a scam that tricks people into giving away sensitive information or installing malware, and **malware** is software designed to cause harm or gain access without the user's knowledge. [src:wp-phishing] [src:wp-malware]

Remember one sentence: two factors means two different kinds of evidence, not two of the same kind. To look it up, see Wikipedia's article Multi-factor authentication. [src:wp-multi-factor-authentication]

## Picture

```quarry-visual
caption: The three kinds of authentication factor [src:wp-multi-factor-authentication]
alt: 'A table of the three kinds of authentication factor with an example of each. Something you know: a PIN. Something you have: a bank card. Something you are: a fingerprint. The second row is marked. [src:wp-multi-factor-authentication]'
drawing:
  kind: value_rows
  params:
    headings:
    - Something you
    - Example
    rows:
    - - know
      - a PIN
    - - have
      - a bank card
    - - are
      - a fingerprint
    focus:
    - 2
  alt: 'A table of the three kinds of authentication factor with an example of each. Something you know: a PIN. Something you have: a bank card. Something you are: a fingerprint. The second row is marked. [src:wp-multi-factor-authentication]'
```

![A table of the three kinds of authentication factor with an example of each. Something you know: a PIN. Something you have: a bank card. Something you are: a fingerprint. The second row is marked.](./assets/diagrams/add-a-second-factor-and-spot-an-attack-picture-1.svg)

## Why it works

Multi-factor authentication rests on the idea that an attacker is unlikely to hold every factor, so someone who has found a password alone is still kept out. [src:wp-multi-factor-authentication]

Phishing messages, often emails, may appear to come from a trusted source such as a bank and lead to a counterfeit login page that collects what is typed. [src:wp-phishing] Malware includes computer viruses, Trojan horses, ransomware, spyware and keyloggers. [src:wp-malware] A computer virus is usually hidden within another program and inserts copies of itself into other programs or files. [src:wp-malware] Wikipedia's article Malware lists defenses against it, among them antivirus software, firewalls, regular patches and backups. [src:wp-malware]

## The rule

Multi-factor authentication needs evidence of at least two different kinds among something you know, have or are. [src:wp-multi-factor-authentication] Phishing tricks a person into giving away information or installing malware, and malware is software meant to harm a system or gain access without the user's knowledge. [src:wp-phishing] [src:wp-malware]

## How to do it

1. Sort each piece of evidence a sign-in asks for into know, have or are.
2. Count the different kinds: two or more kinds make multi-factor authentication.
3. Before typing a password after following a link, check that the page is the real site's, or go to the site yourself.
4. Open an attachment or a link in an unexpected message only after checking who really sent it.

## Trace

```quarry-trace
caption: Trace whether three sign-ins use more than one kind of factor [src:wp-multi-factor-authentication]
columns:
- Sign-in asks for
- Kinds
- Multi-factor?
rows:
- cells:
  - bank card and PIN
  - have, know
  - "yes"
  text: 'A card is something you have and a PIN something you know: two kinds. [src:wp-multi-factor-authentication]'
- cells:
  - password and PIN
  - know, know
  - "no"
  text: Both are things you know, so there is only one kind. [src:wp-multi-factor-authentication]
- cells:
  - password and fingerprint
  - know, are
  - "yes"
  text: 'A password is something you know and a fingerprint something you are: two kinds. [src:wp-multi-factor-authentication]'
```

## The trap

Two pieces of evidence of the same kind are still one factor: a password and a PIN are both something you know, so someone who learned both gets in. [src:wp-multi-factor-authentication]

Multi-factor authentication can still be got round: phishing is one of the ways attackers bypass it, for example by relaying what a person types on a fake page to the real site. [src:wp-multi-factor-authentication] [src:wp-phishing]

## Quick checks

```quarry-quick
- id: computer-science-foundations/encryption-and-security/add-a-second-factor-and-spot-an-attack/password-and-question
  q: A sign-in asks for a password and the answer to a security question. Is that multi-factor authentication?
  a: No.
  why: A password and the answer to a question are both something you know, so they are one kind of factor.
  cite: wp-multi-factor-authentication
- id: computer-science-foundations/encryption-and-security/add-a-second-factor-and-spot-an-attack/spot-phishing
  q: An email that looks like it is from your bank says your account is locked and links to a page asking for your password. What kind of attack might it be?
  a: Phishing.
  why: Phishing messages appear to come from a trusted source and lead to a counterfeit login page that collects what is typed.
  cite: wp-phishing
```
