---
id: a0a2f2bc-e2f7-5fb9-82e9-27a67cfd8099
slug: end-on-what-matters
title: End the sentence on what matters
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: writing-and-composition/a-clear-sentence/end-on-what-matters
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: duke-cohesion
    publisher: Duke University Graduate School, Scientific Writing Resource
    title: 'Lesson 2: Cohesion, Coherence, and Emphasis'
    url: https://sites.duke.edu/scientificwriting/lesson-2-cohesion-coherence-and-emphasis/
    accessed: "2026-12-31"
  - id: eu-clear
    publisher: European Commission, Directorate-General for Translation
    title: How to write clearly
    url: https://publications.europa.eu/resource/cellar/725b7eb0-d92e-11e5-8fea-01aa75ed71a1.0004.03/DOC_1
    accessed: "2026-12-31"
    license: © European Union, 2015. It may be reproduced if the source is named.
    section: Hints 1 and 2, think and focus on the reader; hint 4, short and simple; hint 5, strong endings
  - id: strunk-elements
    publisher: Project Gutenberg
    title: The Elements of Style by William Strunk Jr. (the edition of 1920)
    url: https://www.gutenberg.org/files/37134/37134-h/37134-h.htm
    accessed: "2026-12-31"
    section: rule 12, on definite and specific words; rule 18, on the words at the end of a sentence
---

# End the sentence on what matters

## In plain words

A reader usually gives the most weight to the last words of a sentence [src:duke-cohesion], so end on what matters most. *Starting Monday, the front door will be locked at 6 PM.* What the reader needs most is the hour, and the hour comes last.

This weight is called emphasis. You need no bold letters and no capitals to get it. You get it by the order of your words: begin with what the reader already knows, and end with what is new and matters [src:duke-cohesion].

Look at the last words of your sentence. If they are small words that tell the reader little, such as *as you may know* or *in my view*, the sentence ends on its least important part. Move those words to the front, or cut them if the reader loses nothing, and let the key fact stand last [src:eu-clear].

## Sentences

```quarry-sentences
- id: writing-and-composition/a-clear-sentence/end-on-what-matters/say/door-locked
  say: Starting Monday, the front door will be locked at 6 PM.
  words:
  - w: Starting Monday
    means: when the new rule begins, said first
  - w: the front door will be locked
    means: what it is about
  - w: at 6 PM
    means: the key fact, last
  means: The sentence ends on the hour, the thing the reader needs most.
- id: writing-and-composition/a-clear-sentence/end-on-what-matters/say/before-door
  say: The front door will be locked at 6 PM starting Monday, as some of you may know.
  words:
  - w: The front door will be locked
    means: what it is about
  - w: at 6 PM
    means: the new fact, in the middle
  - w: starting Monday
    means: when the new rule begins
  - w: as some of you may know
    means: small words, last
  means: 'Before: it ends on words that add nothing about when the door will be locked.'
- id: writing-and-composition/a-clear-sentence/end-on-what-matters/say/before-client
  say: We will lose the client if the report is late, in my view.
  words:
  - w: We will lose the client
    means: what matters most
  - w: if the report is late
    means: the condition
  - w: in my view
    means: small words, last
  means: 'Before: it ends on *in my view*.'
- id: writing-and-composition/a-clear-sentence/end-on-what-matters/say/after-client
  say: In my view, if the report is late, we will lose the client.
  words:
  - w: In my view
    means: small words, moved to the front
  - w: if the report is late
    means: the condition
  - w: we will lose the client
    means: what matters most, last
  means: 'After: it ends on the loss of the client.'
- id: writing-and-composition/a-clear-sentence/end-on-what-matters/say/before-gate
  say: Your flight leaves from gate 12, according to the new schedule.
  words:
  - w: Your flight leaves from gate 12
    means: the news
  - w: according to the new schedule
    means: where the news comes from, last
  means: 'Before: the news comes first and the sentence trails off.'
- id: writing-and-composition/a-clear-sentence/end-on-what-matters/say/after-gate
  say: According to the new schedule, your flight leaves from gate 12.
  words:
  - w: According to the new schedule
    means: where the news comes from, first
  - w: your flight leaves from gate 12
    means: the news, last
  means: 'After: the sentence ends on the gate.'
- id: writing-and-composition/a-clear-sentence/end-on-what-matters/say/before-arrive
  say: Your order left on Tuesday. Friday is the day it will arrive.
  words:
  - w: Your order left on Tuesday
    means: what happened
  - w: Friday
    means: the new fact, first
  - w: is the day it will arrive
    means: what the reader expects, last
  means: 'Before: the second sentence opens with the news and ends on nothing new.'
- id: writing-and-composition/a-clear-sentence/end-on-what-matters/say/after-arrive
  say: Your order left on Tuesday. It will arrive on Friday.
  words:
  - w: Your order left on Tuesday
    means: what happened
  - w: It
    means: the order, which the reader now knows
  - w: will arrive on Friday
    means: the new fact, last
  means: 'After: the second sentence starts from the known thing and ends on the news.'
```

## Why it works

Readers naturally stress what stands at the end of a sentence [src:duke-cohesion]. Writers have long used this. A handbook of 1920 makes it a rule: the words that should stand out most usually belong at the end [src:strunk-elements].

## The rule

Put the new and important thing at the end of the sentence. Begin with what the reader knows [src:duke-cohesion]: the time, the place or the thing you named before. Move small words such as *in my view* to the front, or cut them if the reader loses nothing [src:eu-clear]. Do not twist a sentence so far that it sounds forced.

## Worked example

```quarry-example
id: writing-and-composition/a-clear-sentence/end-on-what-matters/example/move-the-news-to-the-end-of-a-letter-to-a-tenant
title: Move the news to the end of a letter to a tenant
q: Where should the news go? *Your monthly rent starting July 1 will be 950 dollars, following the review.*
steps:
- do: 'Read the last words of the sentence: *following the review*.'
  because: The sentence ends there, in the place where a reader looks for what matters.
- do: 'Ask what the reader already knows: there was a review.'
  because: What is known usually makes a better beginning than ending.
- do: 'Ask what is new and matters most: the rent of 950 dollars.'
  because: The tenant reads the letter to find this figure.
- do: Move *following the review* to the front, and let the figure stand last.
  because: The sentence now runs from the known to the new.
a: Following the review, your monthly rent starting July 1 will be 950 dollars.
a_words:
- w: Following the review
  means: what the reader knows, first
- w: your monthly rent starting July 1
  means: what it is about
- w: will be 950 dollars
  means: the new fact, last
```

## The trap

Weak: *We will lose the client if the report is late, in my view.* What matters most comes first, and the sentence trails off into small words. Strong: *In my view, if the report is late, we will lose the client.* It ends on the loss, and the end is the part that readers usually remember [src:eu-clear]. To notice the trap, read the last few words of your sentence alone. If the reader could lose them and miss nothing, the sentence ends on the wrong part.

## Reminders

```quarry-remind
- skill: State your point in one sentence
  text: 'A message begins with its point, and a sentence ends on its news. The two fit together: *Please pay invoice 214 by Friday* stands first in the message, and it ends on the day.'
- skill: Name who does what
  text: Nobody needs to know who locks the door, so the sentence about the front door is passive. A passive sentence can be the right choice when the doer does not matter and the news can stand at the end.
- skill: Say the exact thing
  text: The fact you put in the place of a vague word is often the news of the sentence. Let it stand last.
```

## Practice

```quarry-practice
- id: writing-and-composition/a-clear-sentence/end-on-what-matters/practice/ends-on
  kind: pick
  q: On which words does this sentence end? *We will lose the client if the report is late, in my view.*
  options:
  - We will lose
  - the report is late
  - in my view
  a: in my view
  target: true
  why: They are the last words, the place where a reader looks for what matters, and they carry the least.
- id: writing-and-composition/a-clear-sentence/end-on-what-matters/practice/door
  kind: pick
  q: Which sentence ends on the news?
  options:
  - The front door will be locked at 6 PM starting Monday, as some of you may know.
  - Starting Monday, the front door will be locked at 6 PM.
  a: Starting Monday, the front door will be locked at 6 PM.
  target: true
  why: The hour is the news, and it stands last.
- id: writing-and-composition/a-clear-sentence/end-on-what-matters/practice/new-part
  kind: pick
  q: 'A customer reads: *Your order left on Tuesday. It will arrive on Friday.* Which words of the second sentence are new to the customer?'
  options:
  - It
  - will arrive on Friday
  a: will arrive on Friday
  target: true
  why: '*It* points back to the order. The day of arrival is the news, and it stands last.'
- id: writing-and-composition/a-clear-sentence/end-on-what-matters/practice/second-sentence
  kind: pick
  q: The first sentence is *Your order left on Tuesday.* Which second sentence starts from what the reader knows?
  options:
  - Friday is the day it will arrive.
  - It will arrive on Friday.
  a: It will arrive on Friday.
  target: true
  why: It begins with the order, which the reader has met, and ends on the new day.
- id: writing-and-composition/a-clear-sentence/end-on-what-matters/practice/lose-the-client
  kind: order
  q: Put the tiles in order. Begin with the small words that tell the reader least, and end on what matters most.
  tiles:
  - we will lose the client.
  - if the report is late,
  - In my view,
  a: In my view, if the report is late, we will lose the client.
  why: The small words first, then the condition, then the loss.
- id: writing-and-composition/a-clear-sentence/end-on-what-matters/practice/front-door
  kind: order
  q: Put the tiles in order. Begin with the day, and end on the hour.
  tiles:
  - at 6 PM.
  - the front door will be locked
  - Starting Monday,
  a: Starting Monday, the front door will be locked at 6 PM.
  why: The starting day first, the new hour last.
- id: writing-and-composition/a-clear-sentence/end-on-what-matters/practice/gate
  kind: type
  q: Move *according to the new schedule* to the front. *Your flight leaves from gate 12, according to the new schedule.*
  a: According to the new schedule, your flight leaves from gate 12.
  target: true
  why: 'The sentence now ends on the news: the gate.'
- id: writing-and-composition/a-clear-sentence/end-on-what-matters/practice/following-the-review
  kind: type
  q: The tenant knows about the review and does not know the new rent. Move the words about what the tenant knows to the front. *Your rent will be 950 dollars a month, following the review.*
  a: Following the review, your rent will be 950 dollars a month.
  target: true
  why: The figure is the news, and now it stands last.
- id: writing-and-composition/a-clear-sentence/end-on-what-matters/practice/cut-the-tail
  kind: type
  q: Cut the small words at the end. *The office will close at noon on Friday, as you may know.*
  a: The office will close at noon on Friday.
  target: true
  why: 'With the small words gone, the sentence ends on the news: noon on Friday.'
```

## Flash cards

```quarry-flash
- id: writing-and-composition/a-clear-sentence/end-on-what-matters/flash/emphasis
  q: What is emphasis?
  a: The extra weight a reader gives to one part of a sentence.
- id: writing-and-composition/a-clear-sentence/end-on-what-matters/flash/where
  q: Where does the emphasis of a sentence usually fall?
  a: On its last words.
- id: writing-and-composition/a-clear-sentence/end-on-what-matters/flash/beginning
  q: What makes a good beginning for a sentence?
  a: Something the reader already knows.
- id: writing-and-composition/a-clear-sentence/end-on-what-matters/flash/pool
  q: 'End on the hour: *The pool opens at noon, starting in June.*'
  a: Starting in June, the pool opens at noon.
  target: a
- id: writing-and-composition/a-clear-sentence/end-on-what-matters/flash/last-words
  q: How do you check the end of a sentence?
  a: Read the last few words and ask whether they say what you most want the reader to notice.
```

## Quick checks

```quarry-quick
- id: writing-and-composition/a-clear-sentence/end-on-what-matters/quick/most-weight
  q: Which part of a sentence usually gets the most weight from a reader?
  a: The end.
  why: Readers naturally stress what stands last.
  cite: duke-cohesion
- id: writing-and-composition/a-clear-sentence/end-on-what-matters/quick/belongs-last
  q: What belongs at the end of a sentence?
  a: What is new and matters most.
  why: What the reader already knows makes a better beginning.
  cite: duke-cohesion
- id: writing-and-composition/a-clear-sentence/end-on-what-matters/quick/small-words
  q: What do you do with small words such as *in my view* at the end of a sentence?
  a: Move them to the front, or cut them if the reader loses nothing.
  why: Left at the end, they take the place of the key fact.
  cite: eu-clear
```
