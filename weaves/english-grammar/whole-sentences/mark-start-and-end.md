---
id: ffc58dbb-e6e8-5e80-b2e4-610b13724c41
slug: mark-start-and-end
title: Mark where a sentence starts and ends
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: english-grammar/whole-sentences/mark-start-and-end
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: excelsior-exclamation
    publisher: Excelsior Online Writing Lab
    title: Exclamation Marks
    url: https://owl.excelsior.edu/grammar-essentials/punctuation/exclamation-marks/
    accessed: "2026-12-31"
  - id: ggw-commas
    publisher: Capital Community College Foundation
    title: Rules for Comma Usage
    url: https://guidetogrammar.org/grammar/commas.htm
    accessed: "2026-12-31"
    license: © Capital Community College Foundation. Cited for facts, in our own words.
    section: introductory elements
  - id: ggw-period
    publisher: Capital Community College Foundation
    title: The Period
    url: https://guidetogrammar.org/grammar/marks/period.htm
    accessed: "2026-12-31"
    license: © Capital Community College Foundation. Cited for facts, in our own words.
    section: statements; commands; the space after
  - id: ggw-question-mark
    publisher: Capital Community College Foundation
    title: The Question Mark
    url: https://guidetogrammar.org/grammar/marks/question.htm
    accessed: "2026-12-31"
    license: © Capital Community College Foundation. Cited for facts, in our own words.
    section: direct questions
  - id: purdue-capitals
    publisher: Purdue Online Writing Lab
    title: A Little Help with Capitals
    url: https://owl.purdue.edu/owl/general_writing/mechanics/help_with_capitals.html
    accessed: "2026-12-31"
  - id: wikipedia-full-stop
    publisher: Wikipedia
    title: Full stop
    url: https://en.wikipedia.org/wiki/Full_stop
    accessed: "2026-12-31"
    license: CC BY-SA 4.0. Cited for facts, in our own words.
    section: the first paragraph
---

# Mark where a sentence starts and ends

## In plain words

Start each sentence with a capital letter [src:purdue-capitals], and end it with one mark. A period ends a statement [src:ggw-period]: *The order is ready.* A question mark ends a question [src:ggw-question-mark]: *Is the order ready?*

The word *I* has a capital wherever it stands. So do the names of people, places, languages, days and months [src:purdue-capitals]: *On Friday I leave for Boston.*

## The pattern

```quarry-pattern
slots:
- name: capital first
  say: The
  gloss: the capital letter opens the sentence
- name: mark last
  say: order is ready.
  gloss: the period closes it
note: One capital at the start, one mark at the end.
sentence: english-grammar/whole-sentences/mark-start-and-end/say/order-ready
```

## Sentences

```quarry-sentences
- id: english-grammar/whole-sentences/mark-start-and-end/say/order-ready
  say: The order is ready.
  words:
  - w: The order
    means: the subject, with a capital
  - w: is
    means: the verb
  - w: ready
    means: how the order is
  means: It tells something, so it ends with a period.
- id: english-grammar/whole-sentences/mark-start-and-end/say/is-order-ready
  say: Is the order ready?
  words:
  - w: Is
    means: the verb, first in this question
  - w: the order
    means: the subject
  - w: ready
    means: how the order is
  means: It asks something, so it ends with a question mark.
  note: Here *Is* comes before *the order*. Unit 3 shows more such questions.
- id: english-grammar/whole-sentences/mark-start-and-end/say/friday-boston
  say: On Friday, I left for Boston.
  words:
  - w: On Friday
    means: when, a day with a capital
  - w: I
    means: the subject, always with a capital
  - w: left
    means: the verb
  - w: for Boston
    means: where to, a city with a capital
  means: It says when I left, and for which city.
- id: english-grammar/whole-sentences/mark-start-and-end/say/closed-opens
  say: The shop is closed. It opens at nine.
  words:
  - w: The shop
    means: the subject
  - w: is
    means: the verb
  - w: closed
    means: how the shop is
  - w: It
    means: the subject of the second sentence
  - w: opens
    means: the verb of the second sentence
  - w: at nine
    means: when
  means: 'Two sentences: each has its own capital and its own period.'
  note: Read it aloud with a short stop at the first period.
- id: english-grammar/whole-sentences/mark-start-and-end/say/sister-canada
  say: My sister moved to Canada in June.
  words:
  - w: My sister
    means: the subject; here *sister* is not a name
  - w: moved
    means: the verb
  - w: to Canada
    means: where to, a country with a capital
  - w: in June
    means: when, a month with a capital
  means: It tells where my sister went, and in which month.
```

## Why it works

A period says that one statement is over [src:ggw-period], and a capital after it says that a new sentence begins [src:purdue-capitals]. Without them your reader has to go back and find the border alone.

## The rule

Begin a sentence with a capital letter [src:purdue-capitals]. End a statement with a period [src:ggw-period] and a question that you ask directly with a question mark [src:ggw-question-mark]. In Britain a period is called a full stop [src:wikipedia-full-stop]. Put no space before the mark, and one space before the next sentence [src:ggw-period]. Write *I* and names with a capital [src:purdue-capitals]. An exclamation mark shows strong feeling. It is informal, so use few in formal writing [src:excelsior-exclamation].

## Table

```quarry-table
caption: The three marks that end a sentence
head:
- Mark
- Name
- Work
rows:
- - "."
  - period, in Britain full stop
  - ends a statement
- - '?'
  - question mark
  - ends a question
- - '!'
  - exclamation mark, or exclamation point
  - shows strong feeling
target:
- 0
```

## Dialogue

```quarry-dialogue
title: At the counter of a shop
lines:
- who: Customer
  say: Is the order ready?
  words:
  - w: Is
    means: the verb
  - w: the order
    means: the subject
  - w: ready
    means: how it is
  means: The customer asks, so the line ends with a question mark.
- who: Clerk
  say: It is on the shelf.
  words:
  - w: It
    means: the subject
  - w: is
    means: the verb
  - w: on the shelf
    means: where
  means: The clerk says where the order is.
- who: Customer
  say: Is the bag free?
  words:
  - w: Is
    means: the verb
  - w: the bag
    means: the subject
  - w: free
    means: 'how it is: it costs nothing'
  means: The customer asks if the bag costs nothing.
- who: Clerk
  say: The bag costs one dollar.
  words:
  - w: The bag
    means: the subject
  - w: costs
    means: the verb
  - w: one dollar
    means: how much
  means: The clerk gives the price.
- who: Customer
  say: Are you open on Sunday?
  words:
  - w: Are
    means: the verb
  - w: you
    means: the subject
  - w: open
    means: how it is
  - w: on Sunday
    means: when, a day with a capital
  means: The customer asks about one day.
- who: Clerk
  say: We open again on Monday.
  words:
  - w: We
    means: the subject
  - w: open
    means: the verb
  - w: again
    means: one more time
  - w: on Monday
    means: when, a day with a capital
  means: The clerk names the next day.
```

## Worked example

```quarry-example
id: english-grammar/whole-sentences/mark-start-and-end/example/mark-a-message-that-has-no-marks
title: Mark a message that has no marks
q: A message reads *the bus is late it is full*. Where do the capitals and the periods go?
steps:
- do: 'Find the verbs: *is* and *is*.'
  because: Here each *is* links a subject to its description.
- do: 'Find a subject for each: *the bus* and *it*.'
  because: Both parts make a complete statement, so each can stand alone.
- do: Put a period after *late*, before the second subject.
  because: The first thought is whole there.
- do: Give *the* and *it* a capital, and close with a period after *full*.
  because: Each sentence has its own capital and its own mark.
a: The bus is late. It is full.
a_words:
- w: The bus
  means: the subject
- w: is
  means: the verb
- w: late
  means: how the bus is
- w: It
  means: the subject of the second sentence
- w: is
  means: the verb of the second sentence
- w: full
  means: how the bus is
```

## The trap

Wrong: *The order is ready it is on the shelf.* Right: *The order is ready. It is on the shelf.* Two whole sentences have run together. To notice it, find each verb and its subject: *the order* goes with the first *is*, and *it* goes with the second. Where a new subject starts with its own verb, ask if a new sentence starts there.

## Reminders

```quarry-remind
- skill: Find the word that carries the action
  text: Count the verbs, and you see how many sentences there may be.
- skill: Find who or what the verb belongs to
  text: A new subject with its own verb often opens a new sentence.
```

## Practice

```quarry-practice
- id: english-grammar/whole-sentences/mark-start-and-end/practice/mark-question
  kind: pick
  q: Which mark ends this line? *Is the printer on*
  options:
  - a period
  - a question mark
  a: a question mark
  why: The line asks something. *The printer is on* would tell something.
- id: english-grammar/whole-sentences/mark-start-and-end/practice/capital-names
  kind: pick
  q: Which sentence has all its capitals right?
  options:
  - My brother works in paris.
  - My brother works in Paris.
  - My Brother works in Paris.
  a: My brother works in Paris.
  target: true
  why: '*Paris* is a name. *Brother* is not a name here.'
- id: english-grammar/whole-sentences/mark-start-and-end/practice/office
  kind: type
  q: 'Write this statement with its capital and its mark: *the office is quiet*'
  a: The office is quiet.
  target: true
  strict: true
  why: A capital at the start, a period at the end.
- id: english-grammar/whole-sentences/mark-start-and-end/practice/room-free
  kind: type
  q: 'Write this question with its capital and its mark: *is the room free*'
  a: Is the room free?
  target: true
  strict: true
  why: It asks something, so it ends with a question mark.
- id: english-grammar/whole-sentences/mark-start-and-end/practice/monday-anna
  kind: type
  q: 'Write this statement with its capitals and its mark: *on monday i call anna*'
  a: On Monday, I call Anna.
  accept:
  - On Monday I call Anna.
  target: true
  strict: true
  why: The first word, the day, *I* and the name have capitals. A comma after the opening day is always right, and a short opening like this one can do without it [src:ggw-commas].
- id: english-grammar/whole-sentences/mark-start-and-end/practice/two-sentences
  kind: type
  q: 'These are two sentences. Write them with their capitals and periods: *the door is open it is cold*'
  a: The door is open. It is cold.
  target: true
  strict: true
  why: '*It* is a new subject with its own verb, so a period stands before it.'
- id: english-grammar/whole-sentences/mark-start-and-end/practice/hear-question
  kind: hear
  q: Listen, and write the sentence with its capital and its mark.
  sentence: english-grammar/whole-sentences/mark-start-and-end/say/is-order-ready
  strict: true
  why: The verb comes first and the line asks something, so it ends with a question mark.
- id: english-grammar/whole-sentences/mark-start-and-end/practice/say-two
  kind: say
  q: Say these two sentences aloud, with a short stop at the period between them.
  sentence: english-grammar/whole-sentences/mark-start-and-end/say/closed-opens
  why: The period after *closed* ends the first sentence. *It* opens the next one, with a capital, a subject and a verb of its own.
```

## Flash cards

```quarry-flash
- id: english-grammar/whole-sentences/mark-start-and-end/flash/statement-end
  q: Which mark ends a statement?
  a: A period.
- id: english-grammar/whole-sentences/mark-start-and-end/flash/question-end
  q: Which mark ends a question?
  a: A question mark.
- id: english-grammar/whole-sentences/mark-start-and-end/flash/full-stop
  q: What do British writers call a period?
  a: A full stop.
- id: english-grammar/whole-sentences/mark-start-and-end/flash/always-capital
  q: Which one-letter word for yourself has a capital even in the middle of a sentence?
  a: I
  target: a
- id: english-grammar/whole-sentences/mark-start-and-end/flash/days
  q: Do days and months have a capital?
  a: Yes. They are names.
```

## Quick checks

```quarry-quick
- id: english-grammar/whole-sentences/mark-start-and-end/quick/start
  q: How is the first word of a sentence written?
  a: With a capital letter.
  why: It shows the reader that a new sentence begins.
  cite: purdue-capitals
- id: english-grammar/whole-sentences/mark-start-and-end/quick/end
  q: Which mark ends a statement, and which a question?
  a: A period ends a statement, and a question mark ends a question.
  why: The mark tells the reader how to take the sentence.
  cite: ggw-period
- id: english-grammar/whole-sentences/mark-start-and-end/quick/rare
  q: When does an exclamation mark fit?
  a: When you show strong feeling in informal writing.
  why: Readers take it as informal, so formal writing uses few.
  cite: excelsior-exclamation
```
