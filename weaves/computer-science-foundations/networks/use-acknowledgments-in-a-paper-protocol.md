---
id: "85fc88d0-4dc8-5d25-96d7-4fe2d644c8e9"
slug: use-acknowledgments-in-a-paper-protocol
title: Use acknowledgments in a paper protocol
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/networks/use-acknowledgments-in-a-paper-protocol
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: fg-transport
    publisher: University of Canterbury Computer Science Education Research Group
    title: 'Computer Science Field Guide: Network Communication Protocols, 16.3 Transport layer protocols - TCP, UDP'
    url: https://www.csfieldguide.org.nz/en/chapters/network-communication-protocols/transport-layer-protocols/
    accessed: "2026-12-02"
    license: CC BY-SA 4.0
---

# Use acknowledgments in a paper protocol

## In plain words

A teacher who gets no answer says a name again. TCP does the same with a packet that got no answer. [src:fg-transport]

In the Field Guide's description, TCP uses **acknowledgments**: messages sent back to tell the sender that a packet arrived and is usable. If no answer comes back within a set time, a **timeout**, the sender sends the packet again. [src:fg-transport] The card protocol uses only acknowledgments, so a piece with no ACK in time is sent again. Its `ACK n` for each piece is a simplified rule of this unit's own.

The card protocol adds one rule for each side. The receiver answers every usable card with an acknowledgment card, `ACK n`, for its piece number. The sender keeps a list of the pieces not yet acknowledged and sends each of them again when its time runs out. Two people send one message at a time, so every ACK card belongs to the message being sent. [src:fg-transport]

Remember one sentence: no acknowledgment in time means send it again. To look it up, see section 16.3.1 of the Computer Science Field Guide's chapter on network communication protocols. [src:fg-transport]

## Picture

```quarry-visual
caption: Piece 2 is lost and sent again [src:fg-transport]
alt: A table of Ana sending three pieces to Kai. Ana sends pieces 1, 2 and 3, and her list of pieces not yet acknowledged holds all three. Piece 2 is lost; ACK 1 and ACK 3 come back, leaving 2 on her list while Kai holds 1 and 3. Her time runs out and she sends piece 2 again. ACK 2 comes back, her list is empty and Kai holds all three. The timeout row is marked. [src:fg-transport]
drawing:
  kind: value_rows
  params:
    headings:
    - Event
    - Ana's list
    - Kai holds
    rows:
    - - sends 1, 2, 3
      - "1, 2, 3"
      - —
    - - ACK 1 and ACK 3
      - "2"
      - "1, 3"
    - - resend 2
      - "2"
      - "1, 3"
    - - ACK 2
      - none
      - "1, 2, 3"
    focus:
    - 3
  alt: A table of Ana sending three pieces to Kai. Ana sends pieces 1, 2 and 3, and her list of pieces not yet acknowledged holds all three. Piece 2 is lost; ACK 1 and ACK 3 come back, leaving 2 on her list while Kai holds 1 and 3. Her time runs out and she sends piece 2 again. ACK 2 comes back, her list is empty and Kai holds all three. The timeout row is marked. [src:fg-transport]
```

![A table of Ana sending three pieces to Kai. Ana sends pieces 1, 2 and 3, and her list of pieces not yet acknowledged holds all three. Piece 2 is lost; ACK 1 and ACK 3 come back, leaving 2 on her list while Kai holds 1 and 3. Her time runs out and she sends piece 2 again. ACK 2 comes back, her list is empty and Kai holds all three. The timeout row is marked.](./assets/diagrams/use-acknowledgments-in-a-paper-protocol-picture-1.svg)

## Why it works

The sender cannot see the far end. In the card protocol an acknowledgment is the only news that a piece arrived usable, so a piece without one is treated as lost. [src:fg-transport]

Acknowledgments travel in the opposite direction from the data, which gives the receiver a way to report back. [src:fg-transport] The sender's list shrinks with the first acknowledgment of each piece; a later ACK for a piece already crossed off changes nothing. Once every piece has been sent, the list is empty only when every piece is known to have arrived.

The timeout is the last defense: it covers a lost piece and a lost acknowledgment alike, because in both cases the sender hears nothing. [src:fg-transport]

## The rule

In the card protocol, which carries one message at a time, the receiver sends `ACK n` for each usable piece n, and the sender keeps a list of pieces not yet acknowledged, removes a piece when its acknowledgment arrives, and sends a piece again when its time runs out. The sender knows every piece has arrived when every piece has been sent and its list is empty; the receiver may hold them all sooner. [src:fg-transport]

## How to do it

1. Write each piece on the sender's list of pieces sent and not yet acknowledged, then send it and start its wait. [src:fg-transport]
2. On the receiver's side, check each card against the protocol, place it in its slot as in the last lesson (a slot already filled keeps its first card, as the next lesson shows), and send `ACK n` for each usable card. [src:fg-transport]
3. For each acknowledgment that reaches the sender, cross its piece off the list. [src:fg-transport]
4. When a piece's wait runs out and the piece is still on the list, send it again and start its wait again. [src:fg-transport]
5. Stop when every piece has been sent and the sender's list is empty. [src:fg-transport]

## Trace

```quarry-trace
caption: Trace Ana sending MEET-AT-NOON to Kai when piece 2 is lost [src:fg-transport]
columns:
- Event
- Ana's list
- Kai's slots
rows:
- cells:
  - Ana sends pieces 1, 2, 3
  - "1, 2, 3"
  - _, _, _
  text: Every piece starts on the list.
- cells:
  - piece 2 is lost
  - "1, 2, 3"
  - _, _, _
  text: Nothing tells Ana yet.
- cells:
  - pieces 1 and 3 arrive; ACK 1 and ACK 3 reach Ana
  - "2"
  - MEET, _, NOON
  text: Kai sends ACK 1 and ACK 3, and Ana crosses off 1 and 3 as they arrive.
- cells:
  - 'timeout for piece 2: Ana sends it again'
  - "2"
  - MEET, _, NOON
  text: Piece 2 is still on the list when its time runs out.
- cells:
  - piece 2 arrives; ACK 2 reaches Ana
  - none
  - MEET, -AT-, NOON
  text: The list is empty and the message is complete.
```

## The trap

Waiting forever for an answer stalls the whole message. Without a timeout, a lost piece is never sent again. [src:fg-transport]

Acknowledging a card before checking it defeats the purpose. An acknowledgment says the piece arrived and is usable; a card that fails the format checks is not acknowledged. The checks cannot catch every change: NOON turned into SOON on the way still passes them. [src:fg-transport]

## Quick checks

```quarry-quick
- id: computer-science-foundations/networks/use-acknowledgments-in-a-paper-protocol/which-to-resend
  q: Ana sends pieces 1 to 4. She receives ACK 1, ACK 2 and ACK 4. Which piece does she send again when its time runs out?
  a: Piece 3.
  why: Pieces 1, 2 and 4 are crossed off her list. Only piece 3 is still waiting for an acknowledgment.
  cite: fg-transport
- id: computer-science-foundations/networks/use-acknowledgments-in-a-paper-protocol/count-cards
  q: Ana sends a 3-piece message and piece 2 is lost once, as in the trace. How many data cards does she send in all, and how many acknowledgment cards does Kai send?
  a: Ana sends 4 data cards, and Kai sends 3 acknowledgment cards.
  why: Pieces 1, 2 and 3 plus the second copy of piece 2 make 4. Kai acknowledges each of the 3 pieces once, when it arrives.
  cite: fg-transport
```
