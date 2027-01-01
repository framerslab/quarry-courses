---
id: "265c14b1-9994-5957-aed9-daf5a7ea4b53"
slug: state-your-point-in-one-sentence
title: State your point in one sentence
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: army-writing
    publisher: Headquarters, Department of the Army (a copy kept by ArmyWriter.com)
    title: 'Army Regulation 25-50, Preparing and Managing Correspondence (10 October 2020), paragraph 1-38: Standards for Army writing'
    url: https://www.armywriter.com/AR25-50.pdf
    accessed: "2026-12-31"
  - id: dg-organize
    publisher: Digital.gov, U.S. General Services Administration
    title: Organize the information
    url: https://digital.gov/guides/plain-language/principles/organize
    accessed: "2026-12-31"
  - id: eu-clear
    publisher: European Commission, Directorate-General for Translation
    title: How to write clearly
    url: https://publications.europa.eu/resource/cellar/725b7eb0-d92e-11e5-8fea-01aa75ed71a1.0004.03/DOC_1
    accessed: "2026-12-31"
    license: © European Union, 2015. It may be reproduced if the source is named.
    section: Hints 1 and 2, think and focus on the reader; hint 4, short and simple; hint 5, strong endings
  - id: gtw-docs
    publisher: Google for Developers, Technical Writing One
    title: Documents
    url: https://developers.google.com/tech-writing/one/documents
    accessed: "2026-12-31"
---

# State your point in one sentence

## In plain words

Your point is the one thing you want your reader to know or do. Say it in one sentence before you write the rest: *Please pay invoice 214 by Friday.* That sentence tells the reader what to do and by when.

To find your point, finish a sentence that begins *After reading this, my reader should*. Finish it with one thing to know or do. A course for technical writers asks its writers the same question: what should the reader know, or be ready to do, after reading [src:gtw-docs]? If you cannot finish the sentence, decide on your message before you write [src:eu-clear].

A point is more than a subject. *I am writing about the invoice* names a subject, and the reader still has to ask what you want. The United States government's guide to plain language tells its writers to begin with their main point [src:dg-organize].

## Sentences

```quarry-sentences
- id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence/say/pay-invoice
  say: Please pay invoice 214 by Friday.
  words:
  - w: Please pay
    means: what the reader should do
  - w: invoice 214
    means: which invoice
  - w: by Friday
    means: by when
  means: A point. The reader knows what to do and by when.
- id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence/say/before-invoice
  say: I am writing about the invoice.
  words:
  - w: I am writing
    means: what the writer is doing
  - w: about the invoice
    means: the subject
  means: 'Before: a subject only. The reader does not know what you want.'
- id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence/say/meeting-moves
  say: The meeting moves to Thursday at ten.
  words:
  - w: The meeting
    means: what it is about
  - w: moves to Thursday at ten
    means: the one thing to know
  means: A point that asks for nothing. It gives one thing to know.
- id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence/say/before-meeting
  say: I wanted to talk about the meeting.
  words:
  - w: I wanted to talk
    means: a soft opening that gives no news
  - w: about the meeting
    means: the subject
  means: 'Before: a subject only, behind a soft opening.'
- id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence/say/repair-heater
  say: Please send someone to repair my heater this week.
  words:
  - w: Please send someone
    means: what the reader should do
  - w: to repair my heater
    means: the job
  - w: this week
    means: when
  means: 'A point for a landlord: an action and a time.'
- id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence/say/friday-off
  say: May I take Friday the 9th off?
  words:
  - w: May I take
    means: the request
  - w: Friday the 9th
    means: which day
  - w: "off"
    means: away from work
  means: A point as a question. The reader can answer yes or no.
- id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence/say/order-tuesday
  say: Your order will arrive on Tuesday, two days late.
  words:
  - w: Your order
    means: what it is about
  - w: will arrive on Tuesday
    means: the one thing to know
  - w: two days late
    means: how late
  means: 'A point that gives news: one thing to know.'
```

## Why it works

Readers are often in a hurry [src:eu-clear], and they want to know what a message means for them. The United States Army holds its writers to a plain standard: a reader should understand the text in a single rapid reading, and the main point stands at the beginning [src:army-writing]. A writer who knows the point can meet that standard. A writer who does not know it yet makes the reader search for it.

## The rule

A point says what the reader should know or do, and by when if a time matters. A sentence that only names the subject is not yet a point. A practice that helps: say your point in one sentence before you write the message, and then put it at the beginning [src:dg-organize].

## Table

```quarry-table
caption: From a subject to a point
head:
- Subject only
- Point
rows:
- - I am writing about the invoice.
  - Please pay invoice 214 by Friday.
- - This is about the meeting.
  - The meeting moves to Thursday at ten.
- - I have a question about my heater.
  - Please send someone to repair my heater this week.
- - A note on your order.
  - Your order will arrive on Tuesday, two days late.
target:
- 0
- 1
```

## Worked example

```quarry-example
id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence/example/find-the-point-of-a-message-to-a-landlord
title: Find the point of a message to a landlord
q: Your kitchen faucet has dripped for a week, and you want to write to your landlord. What is your point?
steps:
- do: Ask who reads the message.
  because: The landlord is the reader, so the point must be something the landlord can know or do.
- do: 'Begin a sentence: *After reading this, the landlord should*.'
  because: To finish it, you have to decide what you want the landlord to know or do.
- do: 'Name the action: send a plumber to repair the kitchen faucet.'
  because: An action the reader can take is clearer than a complaint.
- do: 'Add the time: this week.'
  because: A time tells the reader how soon to act.
- do: Write it as one sentence and read that sentence alone.
  because: If the landlord could act on it with nothing around it, it is a point.
a: Please send a plumber to repair my kitchen faucet this week.
a_words:
- w: Please send a plumber
  means: what the reader should do
- w: to repair my kitchen faucet
  means: the job
- w: this week
  means: when
```

## The trap

Wrong: *I am writing about the heater.* This names a subject and stops. Right: *Please send someone to repair my heater this week.* To notice the difference, ask of your sentence: could the reader act on it, answer it or see what has changed, with nothing more? If the reader would have to ask *What do you want?*, you have a subject and not yet a point.

## Practice

```quarry-practice
- id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence/practice/subject-or-point
  kind: pick
  q: Which sentence is a point?
  options:
  - I am writing about the invoice.
  - Please pay invoice 214 by Friday.
  a: Please pay invoice 214 by Friday.
  target: true
  why: It says what the reader should do and by when. The other sentence names a subject.
- id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence/practice/one-thing-to-know
  kind: pick
  q: Which sentence tells the reader what has changed about the meeting?
  options:
  - This is about the meeting.
  - The meeting moves to Thursday at ten.
  - I wanted to talk about the meeting.
  a: The meeting moves to Thursday at ten.
  target: true
  why: After this sentence the reader knows the new day and hour. The other two say nothing about a change.
- id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence/practice/what-is-missing
  kind: pick
  q: 'A message says: *Please send the report.* What would make this point easier to act on?'
  options:
  - A time, such as by Friday
  - A longer greeting
  - The history of the report
  a: A time, such as by Friday
  why: A time tells the reader how soon to act.
- id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence/practice/point-in-a-message
  kind: pick
  q: 'A message reads: *Hi Sam. The printer on the second floor jammed again this morning. This is the fourth time this month. Could you call the repair service today? Thanks, Lena.* Which sentence is the point?'
  options:
  - The printer on the second floor jammed again this morning.
  - This is the fourth time this month.
  - Could you call the repair service today?
  a: Could you call the repair service today?
  target: true
  why: It is the one thing Lena wants Sam to do. The other two sentences back it up.
- id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence/practice/pay-invoice
  kind: order
  q: Put the tiles in order to make a point. Begin with *Please pay* and end with the time.
  tiles:
  - by Friday.
  - invoice 214
  - Please pay
  a: Please pay invoice 214 by Friday.
  why: The action, then the thing, then the time.
- id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence/practice/repair-heater
  kind: order
  q: Put the tiles in order to make a point for a landlord. Begin with *Please send* and end with the time.
  tiles:
  - this week.
  - to repair my heater
  - someone
  - Please send
  a: Please send someone to repair my heater this week.
  why: What the reader should do, then the job, then the time.
- id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence/practice/twelve-chairs
  kind: type
  q: Your 12 chairs have not arrived, and you want the shop to send them this week. Type your point in seven words. Begin with *Please send my 12 chairs* and end with *this week*.
  a: Please send my 12 chairs this week.
  accept:
  - Please send my twelve chairs this week.
  target: true
  why: The sentence names the action and the time, so the shop can act on it.
- id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence/practice/friday-off
  kind: type
  q: You want Friday off, and you write to your manager. Type your point as a question of five words. Begin with *May I take* and end with *off*.
  a: May I take Friday off?
  target: true
  why: A request in one sentence, which the manager can answer with yes or no.
  accept:
  - May I take Fri. off?
- id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence/practice/meeting-at-ten
  kind: type
  q: 'Turn the subject into a point. The subject: *I am writing about the meeting.* The news: it now starts at ten. Begin with *The meeting now starts*, and write six words in all.'
  a: The meeting now starts at ten.
  accept:
  - The meeting now starts at 10.
  - The meeting now starts at 10:00.
  target: true
  why: The reader learns the one thing that changed.
```

## Flash cards

```quarry-flash
- id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence/flash/point
  q: What is the point of a message?
  a: The one thing the reader should know or do.
- id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence/flash/line
  q: Which beginning of a sentence helps you find your point?
  a: After reading this, my reader should …
- id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence/flash/subject
  q: 'Subject or point: *I am writing about the invoice.*'
  a: A subject. It does not say what the writer wants.
- id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence/flash/three-parts
  q: Which three things can a point tell the reader?
  a: Who should act, what they should do, and by when.
- id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence/flash/alone
  q: How do you check that a sentence states your point?
  a: Ask whether it says clearly what you want the reader to know or do.
```

## Quick checks

```quarry-quick
- id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence/quick/what-is-a-point
  q: What is a point?
  a: The main thing you want your reader to know or do.
  why: Everything else in the message is there to support it.
  cite: dg-organize
- id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence/quick/where
  q: Where should you put your point in a message?
  a: At the start.
  why: A busy reader may read only the first lines, so they should answer the reader's main question.
  cite: gtw-docs
- id: writing-and-composition/a-clear-sentence/state-your-point-in-one-sentence/quick/subject-and-point
  q: How does a subject differ from a point?
  a: A subject says what the message is about. A point says what the reader should know or do.
  why: '*About the invoice* is a subject. *Please pay invoice 214 by Friday* is a point.'
  cite: army-writing
```
