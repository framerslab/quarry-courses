---
id: fcca8f1e-55c9-540b-b949-0c031d66527e
slug: split-a-message-into-numbered-pieces
title: Split a message into numbered pieces
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/networks/split-a-message-into-numbered-pieces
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

# Split a message into numbered pieces

## In plain words

A long freight train blocks a line for a whole day. Split into short trains, it shares the line with others, and the short trains can even take different routes. [src:fg-transport]

The internet sends data the same way: a message travels as a stream of chunks, each wrapped in a **packet** with data used for routing and reassembly, as the AP course description puts it. [src:ap-csp-ced] The Field Guide gives the reason: a large message sent whole can hold up other traffic on its route. [src:fg-transport]

In the card protocol, split the message into pieces of 4 characters, from the left, and number them from 1. The last piece holds whatever is left, from 1 to 4 characters. Every card carries the same total. The size of 4 is this protocol's choice; what matters is that each chunk travels with what is needed to put it back. [src:ap-csp-ced]

Remember one sentence: cut, number, and write the total on every piece. To look it up, see essential knowledge CSN-1.C.1 and CSN-1.C.2 in the AP Computer Science Principles Course and Exam Description. [src:ap-csp-ced]

## Picture

```quarry-visual
caption: The message MEET-AT-NOON in three cards of this unit's card protocol [src:ap-csp-ced]
alt: A table of the message MEET-AT-NOON split into three pieces of 4 characters. Piece 1 of 3 holds MEET, piece 2 of 3 holds -AT- and piece 3 of 3 holds NOON. The row for piece 2 is marked. [src:ap-csp-ced]
drawing:
  kind: value_rows
  params:
    headings:
    - Piece
    - Data
    - Characters
    rows:
    - - "1 of 3"
      - MEET
      - "4"
    - - "2 of 3"
      - -AT-
      - "4"
    - - "3 of 3"
      - NOON
      - "4"
    focus:
    - 2
  alt: A table of the message MEET-AT-NOON split into three pieces of 4 characters. Piece 1 of 3 holds MEET, piece 2 of 3 holds -AT- and piece 3 of 3 holds NOON. The row for piece 2 is marked. [src:ap-csp-ced]
```

![A table of the message MEET-AT-NOON split into three pieces of 4 characters. Piece 1 of 3 holds MEET, piece 2 of 3 holds -AT- and piece 3 of 3 holds NOON. The row for piece 2 is marked.](./assets/diagrams/split-a-message-into-numbered-pieces-picture-1.svg)

## Why it works

The number of pieces is the message length divided by 4, rounded up. `MEET-AT-NOON` has 12 characters, so it makes exactly 3 pieces; `MEET-AT-NOON.` has 13, so it makes 4, and the fourth holds only the period. [src:ap-csp-ced]

Each card is complete on its own. The To and From fields go on every card, because each card may travel separately, by its own path. [src:ap-csp-ced]

Small pieces are what let different messages share a busy route. [src:fg-transport]

## The rule

To send a message with the card protocol, cut it into pieces of 4 characters from the left, the last piece holding the 1 to 4 characters left over, and number the pieces from 1 to N, where N is the length divided by 4 and rounded up. Every card carries To, From, its number of N and its data. [src:ap-csp-ced]

## How to do it

1. Count the characters of the message, spaces and punctuation included. [src:ap-csp-ced]
2. Count the full groups of 4 characters, and add one more card if any characters are left over: that is N, the number of pieces. [src:ap-csp-ced]
3. Cut the message into pieces of 4 characters from the left; the last piece takes what is left. [src:ap-csp-ced]
4. Write one card for each piece, with To, From, its number of N and its data. [src:ap-csp-ced]
5. Check that joining the data of cards 1 to N in order gives back the message. [src:ap-csp-ced]

## Trace

```quarry-trace
caption: Split MEET-AT-NOON. into cards by this unit's 4-character rule [src:ap-csp-ced]
columns:
- Step
- Piece and data
- Characters left
rows:
- cells:
  - count
  - "13 characters, so N = 4"
  - "13"
  text: "13 divided by 4 is 3.25, rounded up to 4."
- cells:
  - card 1
  - "1 of 4: MEET"
  - "9"
  text: The first 4 characters. Every card also carries To Kai and From Ana.
- cells:
  - card 2
  - "2 of 4: -AT-"
  - "5"
  text: The next 4.
- cells:
  - card 3
  - "3 of 4: NOON"
  - "1"
  text: The next 4.
- cells:
  - card 4
  - "4 of 4: ."
  - "0"
  text: The last piece holds the one character left.
```

## The trap

Leaving spaces and punctuation out of the count can give the wrong number of pieces: `MEET-AT-NOON.` counted without its period has 12 characters and gets 3 cards instead of 4. Every character is part of the message. [src:ap-csp-ced]

Numbering from 0 on some cards and from 1 on others breaks the agreement. The card protocol numbers from 1 to N. [src:ap-csp-ced]

## Quick checks

```quarry-quick
- id: computer-science-foundations/networks/split-a-message-into-numbered-pieces/ten-characters
  q: The card protocol of this unit puts at most 4 characters on a card. A message has 10 characters. How many cards does it need, and how many characters does the last card hold?
  a: It needs 3 cards, and the last card holds 2 characters.
  why: By the protocol's 4-character rule, 10 divided by 4 is 2.5, rounded up to 3. The first two cards hold 4 characters each, which leaves 2.
  cite: ap-csp-ced
- id: computer-science-foundations/networks/split-a-message-into-numbered-pieces/why-split
  q: Why does the internet send a large file as many small packets instead of one big one?
  a: A message sent whole would hold up other traffic; small packets share the routes, and each can travel separately.
  why: The Field Guide compares a whole message to a long freight train that blocks a line; split up, the pieces share it and can take different routes.
  cite: fg-transport
```
