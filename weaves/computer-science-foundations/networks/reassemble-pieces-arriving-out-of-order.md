---
id: fd88be05-58e0-5a03-a486-09a65f917c83
slug: reassemble-pieces-arriving-out-of-order
title: Reassemble pieces arriving out of order
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/networks/reassemble-pieces-arriving-out-of-order
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ap-csp-ced
    publisher: College Board
    title: AP Computer Science Principles Course and Exam Description
    url: https://apcentral.collegeboard.org/media/pdf/ap-computer-science-principles-course-and-exam-description.pdf
    accessed: "2026-12-02"
    license: All rights reserved
  - id: fg-transport
    publisher: University of Canterbury Computer Science Education Research Group
    title: 'Computer Science Field Guide: Network Communication Protocols, 16.3 Transport layer protocols - TCP, UDP'
    url: https://www.csfieldguide.org.nz/en/chapters/network-communication-protocols/transport-layer-protocols/
    accessed: "2026-12-02"
    license: CC BY-SA 4.0
---

# Reassemble pieces arriving out of order

## In plain words

Printed pages that say Page 2 of 11 can be put back in order however the pile was dropped. [src:fg-transport]

Packets on the internet may arrive in order, out of order, or not at all. [src:ap-csp-ced] They can take different paths: **routing** is the process of finding a path from sender to receiver, and on the internet it is usually decided as the packets travel, not fixed in advance. [src:ap-csp-ced]

In the card protocol, the receiver lays out N empty slots, puts each usable card into the slot of its number when that slot is empty (a card for a filled slot is a duplicate, set aside as a later lesson shows), and reads the data of slots 1 to N in order once every slot is filled. A slot still empty means no usable card for that piece has arrived yet. [src:fg-transport]

Remember one sentence: place each piece by its number, not by when it came. To look it up, see essential knowledge CSN-1.C.2 and CSN-1.C.3 in the AP Computer Science Principles Course and Exam Description. [src:ap-csp-ced]

## Picture

```quarry-visual
caption: Three cards arriving in the order 3, 1, 2, placed by number [src:fg-transport]
alt: A table of three cards that arrive out of order. The first to arrive is piece 3 of 3, which fills slot 3. The second is piece 1 of 3, so slots 1 and 3 are filled. The third is piece 2 of 3, and all three slots are filled. The last row is marked. [src:ap-csp-ced]
drawing:
  kind: value_rows
  params:
    headings:
    - Arrived
    - Piece
    - Slots filled
    rows:
    - - "1st"
      - "3 of 3"
      - "3"
    - - "2nd"
      - "1 of 3"
      - "1, 3"
    - - "3rd"
      - "2 of 3"
      - "1, 2, 3"
    focus:
    - 3
  alt: A table of three cards that arrive out of order. The first to arrive is piece 3 of 3, which fills slot 3. The second is piece 1 of 3, so slots 1 and 3 are filled. The third is piece 2 of 3, and all three slots are filled. The last row is marked. [src:ap-csp-ced]
```

![A table of three cards that arrive out of order. The first to arrive is piece 3 of 3, which fills slot 3. The second is piece 1 of 3, so slots 1 and 3 are filled. The third is piece 2 of 3, and all three slots are filled. The last row is marked.](./assets/diagrams/reassemble-pieces-arriving-out-of-order-picture-1.svg)

## Why it works

The order of arrival depends on the paths the pieces took, and one path can be faster or shorter than another. [src:fg-transport] In this unit's runs every usable card keeps the number the sender wrote, so the slots put the data back in the order the sender cut it.

The total on each card tells the receiver how many slots to lay out, so a gap shows. With pieces 1 and 3 of 3 in their slots, slot 2 is empty, and the message is not ready. [src:fg-transport]

Joining the pieces in arrival order can mix up the message when they arrive out of order. The Field Guide describes TCP, the Transmission Control Protocol used on the internet, putting a sequence number on each packet for this reason; without one, a delayed piece can turn HELLO into HELOL. [src:fg-transport]

## The rule

The receiver places each usable card in the slot of its piece number when that slot is empty, whatever the order of arrival, and reads the data of slots 1 to N in order once all N slots are filled; an empty slot means no usable card for that piece has arrived yet. [src:ap-csp-ced] [src:fg-transport]

## How to do it

1. Check each arriving card against the protocol. Read the total on the first usable data card and lay out that many empty slots. [src:fg-transport]
2. Put each usable card into the slot of its piece number if that slot is empty; put a card that fails the check aside. [src:fg-transport]
3. After each card, list the slots still empty. [src:fg-transport]
4. When no slot is empty, read the data of the slots from 1 to N. [src:fg-transport]
5. If a slot stays empty, the message is not complete; do not guess its data. [src:fg-transport]

## Trace

```quarry-trace
caption: Reassemble cards that arrive in the order 3, 1, 2 [src:fg-transport]
columns:
- Card arrives
- Slots 1, 2, 3
- Empty slots
rows:
- cells:
  - "3 of 3: NOON"
  - _, _, NOON
  - "1, 2"
  text: The total says three slots; NOON goes in slot 3.
- cells:
  - "1 of 3: MEET"
  - MEET, _, NOON
  - "2"
  text: MEET goes in slot 1.
- cells:
  - "2 of 3: -AT-"
  - MEET, -AT-, NOON
  - none
  text: 'Every slot is filled: the message is MEET-AT-NOON.'
```

## The trap

Joining pieces in the order they arrive gives `NOONMEET-AT-` for the arrivals 3, 1, 2. Place by number. [src:fg-transport]

Reading the message while a slot is empty gives a message with a hole in it. Wait for every slot; the next lesson shows how the sender sends a missing piece again. [src:fg-transport]

## Quick checks

```quarry-quick
- id: computer-science-foundations/networks/reassemble-pieces-arriving-out-of-order/arrive-2-3-1
  q: Cards of a 3-piece message arrive in the order 2 of 3 (`-AT-`), 3 of 3 (`NOON`), 1 of 3 (`MEET`). What message does the receiver read, and after which arrival is it complete?
  a: It reads MEET-AT-NOON, complete after the third arrival.
  why: Each card goes into the slot of its number. Slot 1 stays empty until the last card, piece 1, arrives.
  cite: fg-transport
- id: computer-science-foundations/networks/reassemble-pieces-arriving-out-of-order/gap
  q: A receiver holds pieces 1, 2 and 4 of a 4-piece message. What does it know, and what can it not do yet?
  a: It knows piece 3 is missing, and it cannot read the whole message yet.
  why: The total says four slots. Slot 3 is empty, so a piece has not arrived, and packets can be lost on the way.
  cite: ap-csp-ced
```
