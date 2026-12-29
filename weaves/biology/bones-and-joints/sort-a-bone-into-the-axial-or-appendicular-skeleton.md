---
id: "10f40834-8ef0-561d-9a7a-0c92806afb06"
slug: sort-a-bone-into-the-axial-or-appendicular-skeleton
title: Sort a bone into the axial or appendicular skeleton
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: biology/bones-and-joints/sort-a-bone-into-the-axial-or-appendicular-skeleton
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: seer-divisions
    publisher: National Cancer Institute, SEER Training Modules
    title: 'SEER Training Modules: Divisions of the Skeleton'
    url: https://training.seer.cancer.gov/anatomy/skeletal/divisions/
    accessed: "2026-12-12"
    license: A work of the U.S. federal government (National Institutes of Health), cited for facts in the course's own words.
    section: Divisions of the Skeleton
  - id: seer-axial
    publisher: National Cancer Institute, SEER Training Modules
    title: 'SEER Training Modules: Axial Skeleton (80 bones)'
    url: https://training.seer.cancer.gov/anatomy/skeletal/divisions/axial.html
    accessed: "2026-12-12"
    license: A work of the U.S. federal government (National Institutes of Health), cited for facts in the course's own words.
    section: Vertebral Column; Thoracic Cage
  - id: seer-appendicular
    publisher: National Cancer Institute, SEER Training Modules
    title: 'SEER Training Modules: Appendicular Skeleton (126 bones)'
    url: https://training.seer.cancer.gov/anatomy/skeletal/divisions/appendicular.html
    accessed: "2026-12-12"
    license: A work of the U.S. federal government (National Institutes of Health), cited for facts in the course's own words.
    section: Pectoral girdles; Upper Extremity; Pelvic Girdle; Lower Extremity
---

# Sort a bone into the axial or appendicular skeleton

## In plain words

SEER's module says the adult human skeleton usually has 206 named bones in two divisions. [src:seer-divisions] The 80 bones of the **axial skeleton** form the vertical axis of the body: the bones of the head, the vertebral column, the ribs and the sternum, or breastbone. [src:seer-divisions] The 126 bones of the **appendicular skeleton** are the upper and lower limbs and the girdles that attach them to the axial skeleton. [src:seer-divisions]

The module's lists put the clavicle and the scapula in the pectoral girdles and the hip bones in the pelvic girdle. [src:seer-appendicular] Its list for the vertebral column counts 7 cervical, 12 thoracic and 5 lumbar vertebrae, with the sacrum and the coccyx. [src:seer-axial]

## Picture

```quarry-visual
caption: Four bones sorted into the module's two divisions [src:seer-divisions]
alt: A table in two columns, bone and division, with four rows.
text: 'A table of four bones: the sternum and a vertebra are in the axial skeleton, and the scapula and the femur are in the appendicular skeleton. [src:seer-divisions] [src:seer-axial] [src:seer-appendicular]'
drawing:
  kind: value_rows
  params:
    headings:
    - Bone
    - Division
    rows:
    - - Sternum
      - Axial
    - - Vertebra
      - Axial
    - - Scapula
      - Appendicular
    - - Femur
      - Appendicular
    focus: []
  alt: A table in two columns, bone and division, with four rows.
```

![A table in two columns, bone and division, with four rows.](./assets/diagrams/sort-a-bone-into-the-axial-or-appendicular-skeleton-picture-1.svg)

## Why it works

The module defines the axial skeleton as the bones that form the body's vertical axis, and the appendicular skeleton as the limbs with the girdles that attach them, so a bone's place in the body decides its division. [src:seer-divisions]

## The rule

A bone of the head, the vertebral column, the ribs or the sternum is axial; a bone of a limb, or of the pectoral or pelvic girdle, is appendicular. [src:seer-divisions] [src:seer-appendicular]

## How to do it

1. Start from the scapula. [src:seer-appendicular]
2. Find it in the module's lists: it is a bone of the pectoral girdles. [src:seer-appendicular]
3. Name its division: the girdles belong to the appendicular skeleton, so the scapula is appendicular. [src:seer-divisions]

## The trap

A girdle is not part of the axial skeleton. [src:seer-divisions] The module puts the clavicle, the scapula and the hip bones, the girdles that attach the limbs, in the appendicular skeleton with the limbs. [src:seer-appendicular] [src:seer-divisions]

## Quick checks

```quarry-quick
- id: biology/bones-and-joints/sort-a-bone-into-the-axial-or-appendicular-skeleton/axial-count
  q: How many bones does the module give for the axial skeleton?
  a: "80."
  why: It says the 80 bones of the axial skeleton form the vertical axis of the body.
  cite: seer-divisions
- id: biology/bones-and-joints/sort-a-bone-into-the-axial-or-appendicular-skeleton/femur
  q: Is the femur in the axial or the appendicular skeleton?
  a: The appendicular skeleton.
  why: The module lists the femur among the bones of the lower extremity, in the appendicular skeleton.
  cite: seer-appendicular
```
