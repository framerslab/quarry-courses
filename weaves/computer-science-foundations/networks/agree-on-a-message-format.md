---
id: "4e46be12-92ff-5f6d-89a0-b309d81c7ec6"
slug: agree-on-a-message-format
title: Agree on a message format
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/networks/agree-on-a-message-format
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

# Agree on a message format

## In plain words

Two friends pass notes across a room through other people's hands. Everyone involved agrees first on how a note is written, so that each person who picks one up knows who it is for. [src:ap-csp-ced]

A **protocol** is an agreed set of rules for how a system behaves. The internet runs on protocols that anyone may use, which lets new devices join it. [src:ap-csp-ced]

This unit uses an invented paper protocol, the **card protocol**. Every data card carries four fields in this order (acknowledgment cards, in a later lesson, have a short form of their own): To, the receiver's name; From, the sender's name; Piece, written as a number of a total, such as `2 of 3`; and Data, from 1 to 4 characters of the message. A card that lacks a field, or holds no data or more than 4 characters of it, breaks the protocol. The fields are this unit's own choice; real packets also carry their origin and destination. [src:fg-transport]

Remember one sentence: a protocol is the rules both sides agreed on before the first message. To look it up, see essential knowledge CSN-1.B.3 in the AP Computer Science Principles Course and Exam Description. [src:ap-csp-ced]

## Picture

```quarry-visual
caption: The four fields of a data card in this unit's card protocol [src:ap-csp-ced]
alt: A table of the four fields of one card. To is Kai, who receives it. From is Ana, who sent it. Piece is 2 of 3, its place in the message. Data is -AT-, the content. The Piece row is marked. [src:fg-transport]
drawing:
  kind: value_rows
  params:
    headings:
    - Field
    - Example
    - Tells reader
    rows:
    - - To
      - Kai
      - who receives it
    - - From
      - Ana
      - who sent it
    - - Piece
      - "2 of 3"
      - its place
    - - Data
      - -AT-
      - the content
    focus:
    - 3
  alt: A table of the four fields of one card. To is Kai, who receives it. From is Ana, who sent it. Piece is 2 of 3, its place in the message. Data is -AT-, the content. The Piece row is marked. [src:fg-transport]
```

![A table of the four fields of one card. To is Kai, who receives it. From is Ana, who sent it. Piece is 2 of 3, its place in the message. Data is -AT-, the content. The Piece row is marked.](./assets/diagrams/agree-on-a-message-format-picture-1.svg)

## Why it works

A receiver can act only on what the format promises. The To field lets a card be passed on toward the right person; the Piece field lets the pieces be put back in order and tells the receiver how many to expect. The AP course description says the same of internet packets: they carry data used for routing them and for putting the data back together. [src:ap-csp-ced]

Even a protocol that does not promise delivery has a formal structure: the Field Guide notes that UDP packets still carry their destination, their origin and their size. [src:fg-transport]

Both sides must hold the same rules. A sender who writes the piece number last, or a receiver who expects data of 5 characters, cannot rely on the other side reading the card as it was meant. [src:ap-csp-ced]

## The rule

A protocol is an agreed set of rules. In this unit's card protocol every data card holds, in order, To, From, Piece (a number of a total) and Data (from 1 to 4 characters); a card that breaks the format is not used. [src:ap-csp-ced] [src:fg-transport]

## How to do it

1. List the fields the protocol requires, in order. [src:ap-csp-ced]
2. For each data card, check that every field is there. [src:ap-csp-ced]
3. Check that the fields are in the agreed order: To, From, Piece, Data. [src:ap-csp-ced]
4. Check the Piece field: a number from 1 up to the total, written as a number of the total. [src:ap-csp-ced]
5. Check the Data field: at least 1 and no more than 4 characters. [src:ap-csp-ced]
6. Mark the card as following the protocol only when every check passes. [src:ap-csp-ced]

## Trace

```quarry-trace
caption: Check three data cards against this unit's card protocol [src:ap-csp-ced]
columns:
- Card
- Problem
- Follows the protocol?
rows:
- cells:
  - To Kai, From Ana, Piece 1 of 3, Data MEET
  - none
  - "yes"
  text: All four fields, a valid piece number and 4 characters of data.
- cells:
  - To Kai, From Ana, Data -AT-
  - no Piece field
  - "no"
  text: Without a piece number the receiver cannot place it.
- cells:
  - To Kai, From Ana, Piece 3 of 3, Data NOON.
  - "5 characters of data"
  - "no"
  text: The data field holds at most 4 characters.
```

## The trap

A card that leaves out the total, `Piece 2` instead of `Piece 2 of 3`, breaks the protocol, and the receiver cannot learn the total from that card. Keep both numbers. [src:ap-csp-ced]

A format that only one side knows is not a protocol. If Ana changes the data length to 5 characters without telling Kai, Kai's checks reject her cards. [src:ap-csp-ced]

## Quick checks

```quarry-quick
- id: computer-science-foundations/networks/agree-on-a-message-format/missing-total
  q: A card reads `To Kai, From Ana, Piece 2, Data NOON`. Which rule of the card protocol does it break, and what can Kai not tell from it?
  a: Its Piece field has no total, so Kai cannot tell how many pieces the message has.
  why: The protocol writes a piece as a number of a total, such as 2 of 3. Without the total, Kai cannot know when every piece has arrived.
  cite: fg-transport
- id: computer-science-foundations/networks/agree-on-a-message-format/what-is-a-protocol
  q: In one sentence, what is a protocol?
  a: An agreed set of rules that specifies how a system behaves.
  why: The AP course description defines a protocol that way; the card protocol is one, agreed by sender and receiver.
  cite: ap-csp-ced
```
