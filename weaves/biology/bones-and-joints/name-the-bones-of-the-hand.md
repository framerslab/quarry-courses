---
id: "48e92bc6-67d3-5a59-aad7-4d9736ee471f"
slug: name-the-bones-of-the-hand
title: Name the bones of the hand
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: biology/bones-and-joints/name-the-bones-of-the-hand
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ih-hands
    publisher: Institute for Quality and Efficiency in Health Care (IQWiG), InformedHealth.org
    title: 'In brief: How do hands work?'
    url: https://www.ncbi.nlm.nih.gov/books/NBK279362/
    accessed: "2026-12-12"
    license: Copyright IQWiG. Cited for facts in the course's own words.
    section: Bones and joints
  - id: seer-appendicular
    publisher: National Cancer Institute, SEER Training Modules
    title: 'SEER Training Modules: Appendicular Skeleton (126 bones)'
    url: https://training.seer.cancer.gov/anatomy/skeletal/divisions/appendicular.html
    accessed: "2026-12-12"
    license: A work of the U.S. federal government (National Institutes of Health), cited for facts in the course's own words.
    section: Pectoral girdles; Upper Extremity; Pelvic Girdle; Lower Extremity
  - id: seer-classification
    publisher: National Cancer Institute, SEER Training Modules
    title: 'SEER Training Modules: Classification of Bones'
    url: https://training.seer.cancer.gov/anatomy/skeletal/classification.html
    accessed: "2026-12-12"
    license: A work of the U.S. federal government (National Institutes of Health), cited for facts in the course's own words.
    section: Short Bones
---

# Name the bones of the hand

## In plain words

InformedHealth.org says each hand has 27 bones in three groups, connected by joints and ligaments. [src:ih-hands] The 8 **carpal bones** are the wrist bones, in two rows of four at the base of the hand. [src:ih-hands] The 5 **metacarpal bones** make up the middle part of the hand, and you can feel them on the back of your hand. [src:ih-hands] The 14 **phalanges** are the finger bones: three in each finger and two in the thumb. [src:ih-hands]

SEER's module lists these bones under the upper extremity of the appendicular skeleton and counts them for both upper limbs together: 16 carpals, 10 metacarpals and 28 phalanges, besides the humerus, radius and ulna of each arm. [src:seer-appendicular] It classes the wrist bones as short bones, roughly cube shaped, made mostly of spongy bone under a thin layer of compact bone. [src:seer-classification]

## Picture

```quarry-visual
caption: The three groups of hand bones, counted for one hand [src:ih-hands]
alt: A table in two columns, group and bones in each hand, with three rows.
text: 'A table of the hand''s three groups of bones: 8 carpal bones, 5 metacarpal bones and 14 phalanges in each hand. [src:ih-hands]'
drawing:
  kind: value_rows
  params:
    headings:
    - Group
    - Each hand
    rows:
    - - Carpals
      - "8"
    - - Metacarpals
      - "5"
    - - Phalanges
      - "14"
    focus: []
  alt: A table in two columns, group and bones in each hand, with three rows.
```

![A table in two columns, group and bones in each hand, with three rows.](./assets/diagrams/name-the-bones-of-the-hand-picture-1.svg)

## Why it works

The two sources agree: SEER's 16 carpals, 10 metacarpals and 28 phalanges for both upper limbs are twice InformedHealth's 8, 5 and 14 for one hand. [src:seer-appendicular] [src:ih-hands]

## The rule

Name a hand bone by where it is: carpals at the wrist, metacarpals in the middle part of the hand, and phalanges in the fingers and the thumb. [src:ih-hands]

## How to do it

1. Start from the long bones you can feel on the back of the hand. [src:ih-hands]
2. Find them in the three groups: they make up the middle part of the hand. [src:ih-hands]
3. Name them: the metacarpal bones. [src:ih-hands]

## The trap

The thumb is not built like the fingers. [src:ih-hands] InformedHealth says each finger has three bones and the thumb has two, so the 14 phalanges of one hand are 4 × 3 + 2. [src:ih-hands]

## Quick checks

```quarry-quick
- id: biology/bones-and-joints/name-the-bones-of-the-hand/phalanges-count
  q: How many phalanges does InformedHealth give for one hand?
  a: "14."
  why: 'It says the hand has 14 phalanges: three in each finger and two in the thumb.'
  cite: ih-hands
- id: biology/bones-and-joints/name-the-bones-of-the-hand/wrist-bones
  q: Which group of hand bones are the wrist bones?
  a: The carpal bones.
  why: It names the 8 carpal bones as the wrist bones.
  cite: ih-hands
```
