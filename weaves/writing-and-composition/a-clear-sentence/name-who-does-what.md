---
id: "6484c060-6877-566e-be7b-f6e427c24143"
slug: name-who-does-what
title: Name who does what
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: writing-and-composition/a-clear-sentence/name-who-does-what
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
  - id: dg-writing
    publisher: Digital.gov, U.S. General Services Administration
    title: Writing for understanding
    url: https://digital.gov/guides/plain-language/writing
    accessed: "2026-12-31"
  - id: ggw-subjects
    publisher: Capital Community College Foundation
    title: The Subject
    url: https://guidetogrammar.org/grammar/subjects.htm
    accessed: "2026-12-31"
  - id: gtw-active
    publisher: Google for Developers, Technical Writing One
    title: Active voice vs. passive voice
    url: https://developers.google.com/tech-writing/one/active-voice
    accessed: "2026-12-31"
  - id: unc-passive
    publisher: The Writing Center, University of North Carolina at Chapel Hill
    title: Passive Voice
    url: https://writingcenter.unc.edu/tips-and-tools/passive-voice/
    accessed: "2026-12-31"
---

# Name who does what

## In plain words

When somebody has to act, a clear sentence names who does what [src:dg-writing]. *You must sign the form by Friday.* The reader sees at once who acts, *you*, and what the action is, *sign the form*.

The person or thing that acts is the doer. *The form must be signed by Friday* leaves the doer out. Signed by whom? A sentence of this shape is called passive: it says what is done to somebody or something, and it can leave the doer out [src:dg-writing]. To mend it, ask who or what acts, put that doer at the front, and say right away what the doer does [src:unc-passive]. The action changes its form with it: *must be signed* becomes *must sign*, and *was written* becomes *wrote*.

The passive is no mistake. It is the right choice when you do not know the doer, or when the doer does not matter: *My bike was stolen last night.* If you do not know who took it, you have no doer to name [src:unc-passive].

## Sentences

```quarry-sentences
- id: writing-and-composition/a-clear-sentence/name-who-does-what/say/you-sign
  say: You must sign the form by Friday.
  words:
  - w: You
    means: the doer
  - w: must sign
    means: what the doer must do
  - w: the form
    means: the thing acted on
  - w: by Friday
    means: by when
  means: The doer comes first, so the reader knows who acts.
- id: writing-and-composition/a-clear-sentence/name-who-does-what/say/before-form
  say: The form must be signed by Friday.
  words:
  - w: The form
    means: the thing acted on
  - w: must be signed
    means: the action with no doer named
  - w: by Friday
    means: by when
  means: 'Before: nobody is named. Who signs?'
- id: writing-and-composition/a-clear-sentence/name-who-does-what/say/before-decided
  say: It was decided that the office will close at noon.
  words:
  - w: It was decided
    means: a decision with no doer named
  - w: that the office will close at noon
    means: what was decided
  means: 'Before: who decided?'
- id: writing-and-composition/a-clear-sentence/name-who-does-what/say/after-decided
  say: The manager decided that the office will close at noon.
  words:
  - w: The manager
    means: the doer
  - w: decided
    means: what the doer did
  - w: that the office will close at noon
    means: what was decided
  means: 'After: the reader knows whose decision it is.'
- id: writing-and-composition/a-clear-sentence/name-who-does-what/say/before-mistakes
  say: Two mistakes were made on your bill.
  words:
  - w: Two mistakes
    means: the thing
  - w: were made
    means: the action with no doer named
  - w: on your bill
    means: where
  means: 'Before: it sounds as if nobody is responsible.'
- id: writing-and-composition/a-clear-sentence/name-who-does-what/say/after-mistakes
  say: We made two mistakes on your bill.
  words:
  - w: We
    means: the doer
  - w: made
    means: what the doer did
  - w: two mistakes
    means: the thing
  - w: on your bill
    means: where
  means: 'After: the writer owns the action.'
- id: writing-and-composition/a-clear-sentence/name-who-does-what/say/before-report
  say: The report was written by Nina.
  words:
  - w: The report
    means: the thing acted on
  - w: was written
    means: the action
  - w: by Nina
    means: the doer, at the end
  means: 'Before: the doer is named, but last. Six words.'
- id: writing-and-composition/a-clear-sentence/name-who-does-what/say/after-report
  say: Nina wrote the report.
  words:
  - w: Nina
    means: the doer
  - w: wrote
    means: what she did
  - w: the report
    means: the thing acted on
  means: 'After: the doer first. Four words.'
- id: writing-and-composition/a-clear-sentence/name-who-does-what/say/bike-stolen
  say: My bike was stolen last night.
  words:
  - w: My bike
    means: the thing acted on
  - w: was stolen
    means: the action
  - w: last night
    means: when
  means: 'If you do not know who stole the bike, the passive works well: it puts the thing acted on first and leaves the doer out.'
```

## Why it works

A sentence that names its doer makes clear who should do what, and a sentence that hides the doer can leave that open [src:dg-writing]. Readers of notices, bills and rules need to know exactly that. A sentence with its doer in front is often shorter as well. The United States Army's writing standard gives this pair: *The test was passed by SGT Jones*, seven words, and *SGT Jones passed the test*, five words [src:army-writing].

## The rule

Start the sentence with the doer, and say right away what the doer does [src:dg-writing]. To find a hidden doer, ask *by whom?* or *by what?* after the action. If the answer matters to the reader, put it at the front [src:unc-passive]. A request such as *Please remove your bicycles* leaves out *you*, since it speaks to the person who acts [src:ggw-subjects]. A passive sentence usually puts the person or thing acted on first, as in *The bicycles were removed*. Keep it when the doer is unknown or does not matter. Keep it too when the reader cares more about the thing acted on [src:unc-passive].

## Table

```quarry-table
caption: One sentence with its doer hidden or last, and with its doer in front
head:
- Doer hidden or last
- Doer in front
rows:
- - The form must be signed by Friday.
  - You must sign the form by Friday.
- - It was decided that the office will close at noon.
  - The manager decided that the office will close at noon.
- - Two mistakes were made on your bill.
  - We made two mistakes on your bill.
- - The report was written by Nina.
  - Nina wrote the report.
target:
- 0
- 1
```

## Worked example

```quarry-example
id: writing-and-composition/a-clear-sentence/name-who-does-what/example/put-the-doers-in-front-in-a-notice-to-tenants
title: Put the doers in front in a notice to tenants
q: A cleaning company will clean the stairs on Tuesday, and the tenants must take their bicycles away before then. How would you make this notice clearer? *The stairs will be cleaned on Tuesday, and all bicycles must be removed.*
steps:
- do: 'Find the two actions: *will be cleaned* and *must be removed*.'
  because: Each action needs somebody who does it.
- do: Ask *by whom?* after the first action. The cleaning company cleans the stairs.
  because: The tenants should know who is coming.
- do: Ask *by whom?* after the second action. The tenants remove the bicycles.
  because: This is the part the readers must act on, so they must see that it means them.
- do: 'Put the first doer in front: *The cleaning company will clean the stairs on Tuesday.*'
  because: With the doer in front, nobody has to guess.
- do: 'Speak to the second doer directly, and say by when: *Please remove your bicycles before then.*'
  because: '*Please remove* speaks to its reader, so it leaves out *you*, and the doer is plain all the same.'
- do: Give each action a sentence of its own.
  because: The cleaning and the request to the tenants are easier to follow in two sentences.
a: '*The cleaning company will clean the stairs on Tuesday. Please remove your bicycles before then.*'
```

## The trap

Wrong: to change every sentence with *was* in it. *The room was cold* hides no doer. It says how the room was, and the word *was* alone does not make a sentence passive [src:unc-passive]. Right: look for an action, and ask who or what did it [src:unc-passive]. *By whom?* finds a person, and *by what?* finds a thing: in *The roof was damaged*, the answer may be a storm. If the question has an answer and the sentence leaves it out, a doer is hidden. If you do not know the answer, as in *My bike was stolen*, leave the sentence as it is [src:unc-passive].

## Reminders

```quarry-remind
- skill: Give each sentence one idea
  text: 'When two doers do two different things, each can have a sentence of its own, as in the notice about the stairs: one doer and one action make one idea.'
```

## Practice

```quarry-practice
- id: writing-and-composition/a-clear-sentence/name-who-does-what/practice/find-the-doer
  kind: pick
  q: Who is the doer in *Nina wrote the report*?
  options:
  - Nina
  - the report
  a: Nina
  target: true
  why: Nina is the one who acts. The report is the thing acted on.
- id: writing-and-composition/a-clear-sentence/name-who-does-what/practice/names-its-doer
  kind: pick
  q: Which sentence names its doer?
  options:
  - The door must be locked at night.
  - The last person to leave must lock the door.
  - The door is to be locked at night.
  a: The last person to leave must lock the door.
  target: true
  why: Only this sentence says who locks the door.
- id: writing-and-composition/a-clear-sentence/name-who-does-what/practice/hidden-doer
  kind: pick
  q: In which sentence is a doer hidden?
  options:
  - The kitchen was cold.
  - The kitchen was cleaned.
  - The kitchen is small.
  a: The kitchen was cleaned.
  target: true
  why: Somebody cleaned it, and the sentence does not say who. The other two say how the kitchen is.
- id: writing-and-composition/a-clear-sentence/name-who-does-what/practice/leave-as-it-is
  kind: pick
  q: Which sentence is best left as it is if the writer does not know who did it?
  options:
  - My wallet was stolen on the bus.
  - The invoice was sent by me on Monday.
  - The door was left open by Tom last night.
  a: My wallet was stolen on the bus.
  target: true
  why: With no known thief, there is no doer to put in front. In the other two the doer is named after the action and can go in front.
- id: writing-and-composition/a-clear-sentence/name-who-does-what/practice/you-must-sign
  kind: order
  q: Put the tiles in order. Begin with the doer, and end with the time.
  tiles:
  - by Friday.
  - the form
  - must sign
  - You
  a: You must sign the form by Friday.
  why: The doer, what the doer does, the thing acted on, and the time.
- id: writing-and-composition/a-clear-sentence/name-who-does-what/practice/nina-wrote
  kind: type
  q: Put the doer in front and change the action to fit. Keep the other words as they are. *The report was written by Nina.*
  a: Nina wrote the report.
  target: true
  why: Nina acts, so Nina comes first. The sentence loses two words.
- id: writing-and-composition/a-clear-sentence/name-who-does-what/practice/manager-decided
  kind: type
  q: Put the doer in front and change the action to fit. The doer is *the manager*. Keep the other words as they are. *It was decided that the office will close at noon.*
  a: The manager decided that the office will close at noon.
  target: true
  why: The reader now knows whose decision it is.
- id: writing-and-composition/a-clear-sentence/name-who-does-what/practice/we-shipped
  kind: type
  q: Put the doer in front and change the action to fit. The doer is *we*. Keep the other words as they are. *Your order was shipped on Monday.*
  a: We shipped your order on Monday.
  target: true
  why: The writer owns the action.
- id: writing-and-composition/a-clear-sentence/name-who-does-what/practice/tenants-bins
  kind: type
  q: Put the doer in front and change the action to fit. The doer is *tenants*. Keep the other words as they are. *The bins must be moved to the street on Thursday.*
  a: Tenants must move the bins to the street on Thursday.
  target: true
  why: The readers see that the action is theirs.
```

## Flash cards

```quarry-flash
- id: writing-and-composition/a-clear-sentence/name-who-does-what/flash/doer
  q: What is a doer?
  a: The person or thing that acts.
- id: writing-and-composition/a-clear-sentence/name-who-does-what/flash/passive
  q: What is a passive sentence?
  a: One that says what is done to somebody or something and can leave the doer out.
- id: writing-and-composition/a-clear-sentence/name-who-does-what/flash/by-whom
  q: Which question finds a hidden doer?
  a: By whom? If the doer may be a thing, by what?
- id: writing-and-composition/a-clear-sentence/name-who-does-what/flash/stairs
  q: 'Put the doer in front: *The stairs were cleaned by the company.*'
  a: The company cleaned the stairs.
  target: a
- id: writing-and-composition/a-clear-sentence/name-who-does-what/flash/may-stay-out
  q: When may the doer stay out of a sentence?
  a: When it is unknown or does not matter, and in a request such as *Please sign the form*, where it is *you*.
- id: writing-and-composition/a-clear-sentence/name-who-does-what/flash/room-cold
  q: 'Doer hidden or not: *The room was cold.*'
  a: Not hidden. The sentence says how the room was.
```

## Quick checks

```quarry-quick
- id: writing-and-composition/a-clear-sentence/name-who-does-what/quick/what-is-a-doer
  q: What is a doer?
  a: The person or thing that acts in a sentence.
  why: In *Nina wrote the report*, Nina is the doer.
  cite: gtw-active
- id: writing-and-composition/a-clear-sentence/name-who-does-what/quick/find-hidden
  q: How do you find a hidden doer?
  a: Ask *by whom?* or *by what?* after the action.
  why: '*The form must be signed.* By whom? The answer is the doer the sentence left out.'
  cite: unc-passive
- id: writing-and-composition/a-clear-sentence/name-who-does-what/quick/when-passive
  q: When is the passive the right choice?
  a: When the doer is unknown or does not matter, or when the thing acted on matters more to the reader.
  why: '*My bike was stolen last night* cannot name a doer that the writer does not know.'
  cite: unc-passive
```
