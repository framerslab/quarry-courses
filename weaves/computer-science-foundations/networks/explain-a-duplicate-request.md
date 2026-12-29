---
id: c1bf24fc-51a2-5f65-b94a-f46a09ed831b
slug: explain-a-duplicate-request
title: Explain a duplicate request
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/networks/explain-a-duplicate-request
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

# Explain a duplicate request

## In plain words

A reply can be lost on the way, as a request can. When a reply is lost and no other reply reaches the sender before its wait runs out, the sender repeats a message the receiver already has. [src:fg-transport]

If an acknowledgment is lost and no other acknowledgment for that piece arrives, the sender's wait runs out and it sends the piece again, and if that copy arrives, the receiver gets a **duplicate**. TCP recognizes duplicates and ignores them. [src:fg-transport]

The card protocol adds the receiver's last rule: a usable card whose slot is already filled is a duplicate. The receiver keeps the copy it has, puts the new one aside, and sends `ACK n` again, so the sender can cross the piece off. [src:fg-transport]

Remember one sentence: same number, same piece, so keep one and acknowledge again. To look it up, see section 16.3.1 of the Computer Science Field Guide's chapter on network communication protocols. [src:fg-transport]

## Picture

```quarry-visual
caption: A lost acknowledgment makes a duplicate [src:fg-transport]
alt: A table of piece 2 arriving twice. Piece 2 arrives and fills slot 2 with -AT-, and Kai sends ACK 2. ACK 2 is lost. Ana's time runs out and piece 2 arrives again; slot 2 keeps the -AT- it holds, and Kai sends ACK 2 again. The last row is marked. [src:fg-transport]
drawing:
  kind: value_rows
  params:
    headings:
    - Event
    - Kai's slot 2
    - Kai sends
    rows:
    - - piece 2 arrives
      - -AT-
      - ACK 2
    - - ACK 2 is lost
      - -AT-
      - —
    - - piece 2 again
      - -AT- (kept)
      - ACK 2
    focus:
    - 3
  alt: A table of piece 2 arriving twice. Piece 2 arrives and fills slot 2 with -AT-, and Kai sends ACK 2. ACK 2 is lost. Ana's time runs out and piece 2 arrives again; slot 2 keeps the -AT- it holds, and Kai sends ACK 2 again. The last row is marked. [src:fg-transport]
```

![A table of piece 2 arriving twice. Piece 2 arrives and fills slot 2 with -AT-, and Kai sends ACK 2. ACK 2 is lost. Ana's time runs out and piece 2 arrives again; slot 2 keeps the -AT- it holds, and Kai sends ACK 2 again. The last row is marked.](./assets/diagrams/explain-a-duplicate-request-picture-1.svg)

## Why it works

From the sender's side, a lost piece and a lost acknowledgment look the same: no answer. So the timeout sends the piece again in both cases, and some resends are duplicates. [src:fg-transport]

The piece number shows a duplicate: the slot of that number is already filled. Keeping the first copy and ignoring the second leaves the message unchanged. Acknowledging the duplicate again matters when the sender is still waiting for an answer to that piece, as it is when the first acknowledgment was lost. [src:fg-transport]

Resending is one way a network tolerates faults. Another is **redundancy**, such as more than one path between two devices, so that a failed path does not cut them off. [src:ap-csp-ced]

## The rule

When a lost acknowledgment leaves a piece on the sender's list as its wait runs out, the sender sends it again; if that copy arrives, the receiver gets a duplicate. In the card protocol the receiver recognizes a duplicate because the slot of its number is already filled, keeps the copy it has, and sends the acknowledgment again. [src:fg-transport]

## How to do it

1. When a card arrives, check it against the protocol; a card that breaks it is put aside without an acknowledgment. [src:fg-transport]
2. For a usable card, look at the slot of its number. [src:fg-transport]
3. If the slot is empty, place the card there and send `ACK n`. [src:fg-transport]
4. If the slot is filled, the card is a duplicate: leave the slot as it is and send `ACK n` again. [src:fg-transport]
5. On the sender's side, cross the piece off at the first `ACK n` and ignore any later one. [src:fg-transport]

## Trace

```quarry-trace
caption: Trace a lost acknowledgment for piece 2 [src:fg-transport]
columns:
- Event
- Ana's list
- Kai's slots
rows:
- cells:
  - Ana sends 1, 2, 3; all arrive
  - "1, 2, 3"
  - MEET, -AT-, NOON
  text: Kai fills all three slots and sends ACK 1, ACK 2, ACK 3.
- cells:
  - ACK 2 is lost; ACK 1 and ACK 3 reach Ana
  - "2"
  - MEET, -AT-, NOON
  text: Ana crosses off 1 and 3 only.
- cells:
  - 'timeout: Ana sends piece 2 again'
  - "2"
  - MEET, -AT-, NOON
  text: Ana cannot tell that piece 2 arrived.
- cells:
  - the duplicate arrives; the new ACK 2 reaches Ana
  - none
  - MEET, -AT-, NOON
  text: Slot 2 is filled, so the copy is ignored. The new ACK 2 empties Ana's list.
```

## The trap

Treating a duplicate as a new piece breaks the message. Appending the second `-AT-` would give `MEET-AT-NOON-AT-`. Place by number, and a filled slot stays as it is. [src:fg-transport]

Ignoring a duplicate without acknowledging it again can leave the sender waiting: if no acknowledgment reaches it, its time runs out again and it keeps resending. Answer every usable copy. [src:fg-transport]

## Quick checks

```quarry-quick
- id: computer-science-foundations/networks/explain-a-duplicate-request/duplicate-or-new
  q: Kai's slots for a 3-piece message hold MEET, -AT- and NOON. A card `To Kai, From Ana, Piece 3 of 3, Data NOON` arrives. What should Kai do?
  a: Keep the NOON already in slot 3, put the new card aside as a duplicate, and send ACK 3 again.
  why: 'The card follows the protocol, but slot 3 is already filled, so under the card protocol it is a duplicate: the same piece has arrived twice.'
  cite: fg-transport
- id: computer-science-foundations/networks/explain-a-duplicate-request/two-paths
  q: Two offices are joined by a single cable. Why does adding a second, separate path between them make the connection more fault-tolerant?
  a: If one path fails, data can still travel by the other, so the offices stay connected.
  why: Redundancy, extra components such as a second path, lets a system keep working when one component fails.
  cite: ap-csp-ced
```
