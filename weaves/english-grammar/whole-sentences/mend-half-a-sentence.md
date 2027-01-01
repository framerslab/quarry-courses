---
id: "1881ae91-3d77-56a6-b3e7-78a2e3f67ec5"
slug: mend-half-a-sentence
title: Turn half a sentence into a whole one
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: english-grammar/whole-sentences/mend-half-a-sentence
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: cambridge-ellipsis
    publisher: Cambridge Dictionary
    title: Ellipsis
    url: https://dictionary.cambridge.org/grammar/british-grammar/ellipsis
    accessed: "2026-12-31"
    license: © Cambridge University Press & Assessment. Cited for facts, in our own words.
    section: 'situational ellipsis: subjects and auxiliary verbs'
  - id: ggw-period
    publisher: Capital Community College Foundation
    title: The Period
    url: https://guidetogrammar.org/grammar/marks/period.htm
    accessed: "2026-12-31"
    license: © Capital Community College Foundation. Cited for facts, in our own words.
    section: statements; commands; the space after
  - id: ggw-subjects
    publisher: Capital Community College Foundation
    title: The Subject
    url: https://guidetogrammar.org/grammar/subjects.htm
    accessed: "2026-12-31"
  - id: unc-fragments
    publisher: The Writing Center, University of North Carolina at Chapel Hill
    title: Fragments and Run-ons
    url: https://writingcenter.unc.edu/tips-and-tools/fragments-and-run-ons/
    accessed: "2026-12-31"
---

# Turn half a sentence into a whole one

## In plain words

To make half a sentence whole, find the part that is missing and add it. *On your desk.* has no subject and no verb. *The report is on your desk* has both.

Such a piece, marked as if it were whole, is called a fragment [src:unc-fragments]. Ask two questions of every line you write. Where is the verb? Where is its subject? If one of them is missing, the line is a fragment [src:unc-fragments].

One kind of line is whole although you see no subject. In a request such as *Call me tomorrow*, the subject is *you*, and it is usually left out [src:ggw-subjects].

## The pattern

```quarry-pattern
slots:
- name: subject, added
  say: The report
  gloss: what is on your desk?
- name: verb, added
  say: is
  gloss: joins the two parts
- name: the old piece
  say: on your desk
  gloss: where
note: Both missing parts go in front of the piece.
sentence: english-grammar/whole-sentences/mend-half-a-sentence/say/report-desk
```

## Sentences

```quarry-sentences
- id: english-grammar/whole-sentences/mend-half-a-sentence/say/report-desk
  say: The report is on your desk.
  words:
  - w: The report
    means: the subject
  - w: is
    means: the verb
  - w: on your desk
    means: where
  means: It says where the report is.
  note: The piece was *On your desk.*
- id: english-grammar/whole-sentences/mend-half-a-sentence/say/omar-invoice
  say: Omar called about the invoice.
  words:
  - w: Omar
    means: the subject
  - w: called
    means: the verb
  - w: about the invoice
    means: what the call was about
  means: It tells who called, and about what.
  note: The piece was *Called about the invoice.*
- id: english-grammar/whole-sentences/mend-half-a-sentence/say/woman-door
  say: The woman at the door is my neighbor.
  words:
  - w: The woman at the door
    means: the subject
  - w: is
    means: the verb
  - w: my neighbor
    means: who she is
  means: It says who the woman is.
  note: The piece was *The woman at the door.*
- id: english-grammar/whole-sentences/mend-half-a-sentence/say/question-price
  say: I have a question about the price.
  words:
  - w: I
    means: the subject
  - w: have
    means: the verb
  - w: a question about the price
    means: the object, five words
  means: It says that I want to ask something.
  note: The piece was *A question about the price.*
- id: english-grammar/whole-sentences/mend-half-a-sentence/say/call-me
  say: Call me tomorrow.
  words:
  - w: Call
    means: the verb
  - w: me
    means: the object
  - w: tomorrow
    means: when
  means: It asks you to do something.
  note: The subject is *you*, and it stays unwritten.
- id: english-grammar/whole-sentences/mend-half-a-sentence/say/send-file
  say: Please send the file to Lena.
  words:
  - w: Please
    means: makes the request polite
  - w: send
    means: the verb
  - w: the file
    means: the object
  - w: to Lena
    means: who gets it
  means: It asks you to do something, politely.
  note: The subject is *you* again.
```

## Why it works

In talk, the other person sees what you see and can ask. So *On your desk.* is enough across a table. Informal talk often leaves out *I am* when the meaning is clear: *On my way.* [src:cambridge-ellipsis] An email is read later, in another place. There the reader has only your words, and a missing subject or verb can leave a question open.

## The rule

A whole sentence has a subject and a verb, and it can stand alone [src:unc-fragments]. If one is missing, add it, or join the piece to the sentence beside it. In a request such as *Call me tomorrow*, the subject is *you*, and it is usually left out [src:ggw-subjects]. Put a period after such a request too [src:ggw-period]. Some pieces have a subject and a verb and are fragments all the same. *Because the train was late* is one: it cannot stand alone [src:unc-fragments]. Unit 6 teaches how to mend those.

## Table

```quarry-table
caption: Four fragments made whole
head:
- Fragment
- Added
- Whole sentence
rows:
- - On your desk.
  - subject and verb
  - The report is on your desk.
- - Called about the invoice.
  - subject
  - Omar called about the invoice.
- - The woman at the door.
  - verb, and who she is
  - The woman at the door is my neighbor.
- - A question about the price.
  - subject and verb
  - I have a question about the price.
target:
- 0
- 2
```

## Dialogue

```quarry-dialogue
title: An invoice and a phone number
lines:
- who: Tom
  say: Omar called about the invoice.
  words:
  - w: Omar
    means: the subject
  - w: called
    means: the verb
  - w: about the invoice
    means: what the call was about
  means: Tom tells who called, and about what.
- who: Lena
  say: I have the invoice here.
  words:
  - w: I
    means: the subject
  - w: have
    means: the verb
  - w: the invoice
    means: the object
  - w: here
    means: where
  means: Lena says what she has.
- who: Tom
  say: Please call him before noon.
  words:
  - w: Please
    means: makes the request polite
  - w: call
    means: the verb
  - w: him
    means: the object
  - w: before noon
    means: when
  means: Tom asks Lena to do something. The subject is *you*.
- who: Lena
  say: His number is not in my phone.
  words:
  - w: His number
    means: the subject
  - w: is
    means: the verb
  - w: not
    means: says that it is not so
  - w: in my phone
    means: where
  means: Lena says what is missing.
- who: Tom
  say: It is on the invoice.
  words:
  - w: It
    means: the subject
  - w: is
    means: the verb
  - w: on the invoice
    means: where
  means: Tom says where the number is.
```

## Worked example

```quarry-example
id: english-grammar/whole-sentences/mend-half-a-sentence/example/complete-a-note-about-a-meeting
title: Complete a note about a meeting
q: A note says *The meeting with the new client.* The writer wants to say that it is at ten. Make the note whole.
steps:
- do: Look for the verb. No word can move to last year.
  because: With no verb, the line is a fragment.
- do: 'Look for the subject: *the meeting with the new client*.'
  because: The missing verb will belong to this thing, so the subject is there already.
- do: Add the verb *is* after it.
  because: The meeting is one thing, and the note is not about an action.
- do: 'Add the time: *at ten*.'
  because: This is what the writer wants to say about the subject.
a: The meeting with the new client is at ten.
a_words:
- w: The meeting with the new client
  means: the subject
- w: is
  means: the verb
- w: at ten
  means: when
```

## The trap

Wrong: *The man with the blue folder at the front desk.* Right: *The man with the blue folder is at the front desk.* The wrong line is long, so it looks whole. To notice it, do not count the words. Look for the verb.

## Reminders

```quarry-remind
- skill: Find the word that carries the action
  text: Look for the verb first. If there is none, add one.
- skill: Say what something is
  text: When nobody acts, *am*, *is* or *are* is often the missing verb.
- skill: Mark where a sentence starts and ends
  text: A period does not make a sentence. It only marks where one ends.
```

## Practice

```quarry-practice
- id: english-grammar/whole-sentences/mend-half-a-sentence/practice/whole-one
  kind: pick
  q: Which of these is a whole sentence?
  options:
  - In the kitchen since Monday.
  - The new coffee machine in the kitchen.
  - The machine works.
  a: The machine works.
  target: true
  why: It is the shortest, and the only one with a subject and a verb.
- id: english-grammar/whole-sentences/mend-half-a-sentence/practice/missing-verb
  kind: pick
  q: What is missing? *The keys to the second office.*
  options:
  - the subject
  - the verb
  - nothing
  a: the verb
  why: It names a thing and says nothing about it.
- id: english-grammar/whole-sentences/mend-half-a-sentence/practice/missing-nothing
  kind: pick
  q: What do you have to add to make this whole? *Close the window.*
  options:
  - the subject
  - the verb
  - nothing
  a: nothing
  why: It is a request. The subject is *you*, and it is left out.
- id: english-grammar/whole-sentences/mend-half-a-sentence/practice/nina-forms
  kind: type
  q: 'Nina did this. Put her name in front and make the piece whole: *Sent the forms on Monday.*'
  a: Nina sent the forms on Monday.
  target: true
  why: The piece had a verb and no subject.
- id: english-grammar/whole-sentences/mend-half-a-sentence/practice/elevator
  kind: type
  q: 'Add one word, *am*, *is* or *are*, and make the piece a whole statement: *The elevator out of order.*'
  a: The elevator is out of order.
  target: true
  why: The subject was there and the verb was missing.
- id: english-grammar/whole-sentences/mend-half-a-sentence/practice/join-lobby
  kind: type
  q: 'Join the piece to its sentence and type one sentence: *We met the client. In the lobby.*'
  a: We met the client in the lobby.
  accept:
  - In the lobby we met the client.
  target: true
  why: '*In the lobby* says where, so it belongs to the first sentence.'
- id: english-grammar/whole-sentences/mend-half-a-sentence/practice/request
  kind: order
  q: Ask somebody to do this. Put the tiles in order, and begin with *please*.
  tiles:
  - the file
  - Please
  - to Lena.
  - send
  a: Please send the file to Lena.
  why: A request like this starts with the verb, or with *please* before it.
- id: english-grammar/whole-sentences/mend-half-a-sentence/practice/question
  kind: type
  q: 'You want to ask about the price. Put *I have* in front and add nothing else: *A question about the price.*'
  a: I have a question about the price.
  target: true
  why: Now the line has a subject, a verb and an object.
```

## Flash cards

```quarry-flash
- id: english-grammar/whole-sentences/mend-half-a-sentence/flash/fragment
  q: What is a fragment?
  a: A piece of a sentence, written as if it were a whole one.
- id: english-grammar/whole-sentences/mend-half-a-sentence/flash/request
  q: The unwritten subject of a request such as *Call me tomorrow.*
  a: you
  target: a
- id: english-grammar/whole-sentences/mend-half-a-sentence/flash/missing-1
  q: 'Say what is missing: *Called about the invoice.*'
  a: The subject.
- id: english-grammar/whole-sentences/mend-half-a-sentence/flash/missing-2
  q: 'Say what is missing: *The woman at the door.*'
  a: The verb.
- id: english-grammar/whole-sentences/mend-half-a-sentence/flash/chat
  q: When is a piece such as *On my way.* enough?
  a: In informal talk, when the meaning is clear.
```

## Quick checks

```quarry-quick
- id: english-grammar/whole-sentences/mend-half-a-sentence/quick/two-checks
  q: What is missing here, the subject, the verb or both? *In the top drawer of my desk.*
  a: Both.
  why: The line says where and nothing more. It has no verb, and no subject for a verb to belong to.
  cite: unc-fragments
- id: english-grammar/whole-sentences/mend-half-a-sentence/quick/request-subject
  q: What is the subject of *Call me tomorrow*?
  a: '*You*. It is left out.'
  why: A request speaks to the reader, so nobody has to name the reader.
  cite: ggw-subjects
```
