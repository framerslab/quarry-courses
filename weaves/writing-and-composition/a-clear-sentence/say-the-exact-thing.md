---
id: "0d289505-273c-59dc-b5f8-408ee2df3efd"
slug: say-the-exact-thing
title: Say the exact thing
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: writing-and-composition/a-clear-sentence/say-the-exact-thing
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: cambridge-about
    publisher: Cambridge Dictionary
    title: about
    url: https://dictionary.cambridge.org/us/dictionary/english/about
    accessed: "2026-12-31"
    license: © Cambridge University Press & Assessment. Cited for facts, in our own words.
    section: 'about, adverb: approximately'
  - id: gtw-clear
    publisher: Google for Developers, Technical Writing One
    title: Clear sentences
    url: https://developers.google.com/tech-writing/one/clear-sentences
    accessed: "2026-12-31"
  - id: strunk-elements
    publisher: Project Gutenberg
    title: The Elements of Style by William Strunk Jr. (the edition of 1920)
    url: https://www.gutenberg.org/files/37134/37134-h/37134-h.htm
    accessed: "2026-12-31"
    section: rule 12, on definite and specific words; rule 18, on the words at the end of a sentence
---

# Say the exact thing

## In plain words

An exact sentence gives the fact itself: the date, the number, the name [src:strunk-elements]. *Two boxes from order 88 arrived damaged on Monday.* The reader knows how many, which order and when.

A vague word leaves the reader to guess. *We had some issues with an order recently.* Which issues? Which order? When? A fact is something that is known and can be checked, and each vague word here hides a fact that the writer knows and has not written down.

To mend the sentence, ask of each vague word: what do I know here? Then write that, a number wherever you have one [src:gtw-clear]. The exact version may be shorter than the vague one or longer. Either way, it answers the reader's next question before it is asked.

## Sentences

```quarry-sentences
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/say/two-boxes
  say: Two boxes from order 88 arrived damaged on Monday.
  words:
  - w: Two boxes
    means: how many
  - w: from order 88
    means: which order
  - w: arrived damaged
    means: what happened
  - w: on Monday
    means: when
  means: How many, which order and which day. The reader does not have to guess.
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/say/before-issues
  say: We had some issues with an order recently.
  words:
  - w: We had some issues
    means: vague, which issues
  - w: with an order
    means: vague, which order
  - w: recently
    means: vague, when
  means: 'Before: three vague expressions, three guesses.'
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/say/before-soon
  say: I will send the report soon.
  words:
  - w: I will send the report
    means: the promise
  - w: soon
    means: vague, when
  means: 'Before: the reader cannot plan.'
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/say/after-soon
  say: I will send the report by 3 PM on Friday.
  words:
  - w: I will send the report
    means: the promise
  - w: by 3 PM on Friday
    means: the latest time, given exactly
  means: 'After: a time the reader can plan on.'
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/say/before-a-number
  say: A number of customers complained about the new door.
  words:
  - w: A number of customers
    means: vague, how many
  - w: complained about the new door
    means: what they did
  means: 'Before: two, or two hundred?'
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/say/after-a-number
  say: Nine customers complained about the new door.
  words:
  - w: Nine customers
    means: the exact number
  - w: complained about the new door
    means: what they did
  means: 'After: the number, in two fewer words.'
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/say/before-amount
  say: The repair will cost a fair amount.
  words:
  - w: The repair
    means: the thing
  - w: will cost a fair amount
    means: vague, how much
  means: 'Before: the reader cannot tell what to set aside.'
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/say/after-amount
  say: The repair will cost about 400 dollars.
  words:
  - w: The repair
    means: the thing
  - w: will cost about 400 dollars
    means: the amount, as near as the writer knows
  means: 'After: a figure. *About* is honest when the exact amount is not yet known.'
```

## Why it works

With *two boxes from order 88* somebody can look for the boxes. With *some issues with an order* nobody can. A handbook of style from 1920 puts it this way: prefer the specific to the general and the definite to the vague [src:strunk-elements]. A course for technical writers gives the same advice for figures: in place of a word such as *fast*, give the number [src:gtw-clear].

## The rule

Put the fact in the place of the vague word: the date for *soon*, the number for *some*, the name for *a person from the office* [src:strunk-elements]. When a figure is an estimate, the word *about* says so [src:cambridge-about]: *about 400 dollars*. If you do not know a fact yet, say so.

## Table

```quarry-table
caption: Vague words and facts that can stand in their place
head:
- Vague
- The fact
rows:
- - soon
  - by 3 PM on Friday
- - recently
  - on Monday
- - a number of customers
  - nine customers
- - some issues
  - two damaged boxes
- - a fair amount
  - about 400 dollars
- - a person from the office
  - Grace from the front desk
target:
- 0
- 1
```

## Worked example

```quarry-example
id: writing-and-composition/a-clear-sentence/say-the-exact-thing/example/make-a-vague-message-to-a-customer-exact
title: Make a vague message to a customer exact
q: 'You know these facts: the order has the number 88, and it will arrive on Friday. How would you mend this sentence? *Your order will be with you shortly.*'
steps:
- do: 'Find the vague words: *your order* and *shortly*.'
  because: The customer may have several orders, and *shortly* could mean an hour or a week.
- do: 'Ask what you know: the number is 88, and the day is Friday.'
  because: Each vague word hides a fact you have.
- do: 'Put each fact in its place: *Order 88 will be with you on Friday.*'
  because: The customer can now check the number and plan for the day.
- do: Put *will arrive* in the place of *will be with you*.
  because: The facts say that the order will arrive, and one verb tells the customer that.
- do: Read the sentence as the customer would, and ask what is still open.
  because: If the customer can check the order and plan for the day, the sentence is exact enough.
a: Order 88 will arrive on Friday.
a_words:
- w: Order 88
  means: which order
- w: will arrive
  means: what will happen
- w: on Friday
  means: the exact day
```

## The trap

Wrong: to trade one vague word for another. *I will send it shortly* is no better than *I will send it soon*. Right: *I will send it by noon on Friday.* To notice the trap, ask whether the reader could put the sentence in a calendar, count what it names or call the person it names. If not, a fact may still be missing.

## Reminders

```quarry-remind
- skill: State your point in one sentence
  text: 'A point often needs a time: by when. An exact time makes the point one the reader can act on.'
```

## Practice

```quarry-practice
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/practice/which-is-vague
  kind: pick
  q: Which word in this sentence is vague? *The shop will reopen soon.*
  options:
  - shop
  - reopen
  - soon
  a: soon
  target: true
  why: '*Soon* names no day. The reader cannot plan a visit.'
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/practice/which-is-exact
  kind: pick
  q: Which sentence is exact?
  options:
  - Several chairs were damaged in transit recently.
  - Four chairs arrived damaged on May 2.
  - A few chairs had problems not long ago.
  a: Four chairs arrived damaged on May 2.
  target: true
  why: It gives a number and a date. The other two leave both open.
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/practice/in-place-of
  kind: pick
  q: Which words put an exact day in the place of *recently*?
  options:
  - a while ago
  - on Monday
  - not long ago
  a: on Monday
  target: true
  why: '*A while ago* and *not long ago* still leave the reader to guess.'
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/practice/honest-figure
  kind: pick
  q: The plumber's guess is 400 dollars, and you do not know the exact price yet. Which sentence is honest and still useful?
  options:
  - The repair will cost a fair amount.
  - The repair will cost about 400 dollars.
  - The repair will cost 400 dollars.
  a: The repair will cost about 400 dollars.
  target: true
  why: '*About* gives the nearest figure you know and promises no more.'
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/practice/two-boxes
  kind: order
  q: Put the tiles in order. Begin with the number, keep the order beside the boxes that came from it, and end with the day.
  tiles:
  - on Monday.
  - arrived damaged
  - from order 88
  - Two boxes
  a: Two boxes from order 88 arrived damaged on Monday.
  why: How many, which order, what happened, and when.
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/practice/by-three
  kind: type
  q: 'Put the fact in the place of the vague word: *by 3 PM on Friday*. *I will send the report soon.*'
  a: I will send the report by 3 PM on Friday.
  target: true
  why: '*Soon* has become a time the reader can plan on.'
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/practice/nine-customers
  kind: type
  q: 'Nine customers complained. Put that number in the place of the vague words, and begin your sentence with it: *A number of customers complained about the new door.*'
  a: Nine customers complained about the new door.
  accept:
  - "9 customers complained about the new door."
  target: true
  why: The number takes the place of *a number of*.
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/practice/grace-will-call
  kind: type
  q: Put the fact in the place of the vague word. The person is Grace. *Someone will call you tomorrow.*
  a: Grace will call you tomorrow.
  target: true
  why: A name tells the reader whose call to expect.
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/practice/boxes-on-monday
  kind: type
  q: 'Two boxes were damaged, and they came on Monday. Put the number in the place of *Some*, and *on Monday* in the place of *recently*: *Some boxes arrived damaged recently.*'
  a: Two boxes arrived damaged on Monday.
  accept:
  - "2 boxes arrived damaged on Monday."
  target: true
  why: A number for *some*, a day for *recently*.
```

## Flash cards

```quarry-flash
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/flash/vague-word
  q: What is a vague word?
  a: A word that leaves the reader to guess.
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/flash/fact
  q: What is a fact?
  a: Something that is known and can be checked, such as a date, a number or a name.
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/flash/soon
  q: 'Vague or exact: *soon*'
  a: Vague. It names no time.
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/flash/by-three
  q: 'Vague or exact: *by 3 PM on Friday*'
  a: Exact. The reader can plan on it.
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/flash/three-kinds
  q: Which three kinds of fact does this lesson look for behind a vague word?
  a: A date, a number and a name.
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/flash/about
  q: Which word shows that a figure is not exact?
  a: About.
```

## Quick checks

```quarry-quick
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/quick/what-is-vague
  q: What is a vague word?
  a: A word that leaves the reader to guess, such as *soon* or *some*.
  why: It can leave an important detail unclear. *Soon* does not say exactly when, and *some* does not say how many or how much.
  cite: strunk-elements
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/quick/in-its-place
  q: What goes in the place of a vague word?
  a: 'The fact behind it: the date, the number or the name.'
  why: The reader can then plan, count or check.
  cite: gtw-clear
- id: writing-and-composition/a-clear-sentence/say-the-exact-thing/quick/not-known
  q: What does *about* tell the reader in *about 400 dollars*?
  a: That the figure is an estimate.
  why: The real cost may be a little more than 400 dollars or a little less.
  cite: cambridge-about
```
