---
id: e77f2d13-11e6-532d-896d-675511ab0415
slug: name-a-thing-you-both-know
title: Name a thing your reader knows
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: english-grammar/people-and-things/name-a-thing-you-both-know
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: bc-definite
    publisher: British Council
    title: 'The definite article: ‘the’'
    url: https://learnenglish.britishcouncil.org/grammar/english-grammar-reference/definite-article
    accessed: "2027-01-01"
    license: © British Council. Cited for facts, in our own words.
    section: when the reader knows which one; the definite article with names
  - id: cambridge-articles
    publisher: Cambridge Dictionary
    title: A/an and the
    url: https://dictionary.cambridge.org/grammar/british-grammar/a-an-and-the
    accessed: "2027-01-01"
    license: © Cambridge University Press & Assessment. Cited for facts, in our own words.
    section: meaning; a or an; types of nouns; jobs; no article before determiners; places
  - id: unc-articles
    publisher: The Writing Center, University of North Carolina at Chapel Hill
    title: Articles
    url: https://writingcenter.unc.edu/tips-and-tools/articles/
    accessed: "2027-01-01"
    license: CC BY-NC-ND 4.0. Cited for facts, in our own words.
    section: all of them everywhere; one of many; this one exactly
---

# Name a thing your reader knows

## In plain words

Write *the* when your reader can tell which one you mean [src:cambridge-articles]. *The* is an article too. It can stand before one thing, before several, and before an uncountable noun [src:cambridge-articles]: *the door*, *the doors*, *the equipment*.

Your reader can know for different reasons [src:bc-definite] [src:unc-articles]. You named the thing before: *We hired a designer. The designer starts on Monday.* There is only one of it where you are: *Please close the door.* Or the next words say which one: *the price of the ticket*.

So a thing that is new to your reader often starts with *a* and goes on with *the*.

## The pattern

```quarry-pattern
slots:
- name: what we did
  say: We hired
  gloss: the news
- name: first time
  say: a designer.
  gloss: new to the reader
- name: second time
  say: The designer
  gloss: the same person, now known
- name: what comes next
  say: starts on Monday.
  gloss: what you add
note: First *a*, then *the*, for the same person.
sentence: english-grammar/people-and-things/name-a-thing-you-both-know/say/designer-starts
```

## Sentences

```quarry-sentences
- id: english-grammar/people-and-things/name-a-thing-you-both-know/say/designer-starts
  say: We hired a designer. The designer starts on Monday.
  words:
  - w: We
    means: 'the subject: who did it'
  - w: hired
    means: 'the verb: what we did'
  - w: a designer
    means: 'the object: who we hired, new to the reader'
  - w: The designer
    means: the subject, known by now
  - w: starts
    means: the verb
  - w: on Monday
    means: when
  means: It says that we hired somebody, and when that person starts.
- id: english-grammar/people-and-things/name-a-thing-you-both-know/say/close-door
  say: Please close the door.
  words:
  - w: Please
    means: makes the request polite
  - w: close
    means: the verb
  - w: the door
    means: the object, known to both
  means: It asks somebody to close one door.
  note: There is one open door, and both people see it.
- id: english-grammar/people-and-things/name-a-thing-you-both-know/say/price-ticket
  say: The price of the ticket is high.
  words:
  - w: The price of the ticket
    means: the subject; *of the ticket* says which price
  - w: is
    means: the verb
  - w: high
    means: 'how the price is: a lot of money'
  means: It says that the ticket costs a lot.
- id: english-grammar/people-and-things/name-a-thing-you-both-know/say/elevator
  say: The elevator is out of order.
  words:
  - w: The elevator
    means: the subject, known to both
  - w: is
    means: the verb
  - w: out of order
    means: how it is
  means: It says that the elevator does not work.
  note: The building has one. In Britain it is *the lift*.
- id: english-grammar/people-and-things/name-a-thing-you-both-know/say/car-engine
  say: I bought a car last month. The engine is noisy.
  words:
  - w: I
    means: the subject
  - w: bought
    means: the verb
  - w: a car
    means: the object, new to the reader
  - w: last month
    means: when
  - w: The engine
    means: the subject; it belongs to that car
  - w: is
    means: the verb
  - w: noisy
    means: how it is
  means: It tells what I bought last month, and that its engine makes a lot of noise.
  note: The engine was not named before. A car has one, so the reader knows which.
```

## Why it works

*A* and *the* give your reader different messages [src:cambridge-articles]. *I met a client* does not say which client. *I met the client* speaks of a client you and your reader both know. The wrong article can distract your reader, even if your meaning is still clear [src:unc-articles].

Choose by what your reader knows [src:cambridge-articles]. You may know your new designer well. In the first message about her, she is still *a designer*.

## The rule

Use *the* when you and your reader both know which one you mean [src:cambridge-articles]. Your reader can know because you named it before, because there is only one there, or because the next words say which [src:bc-definite] [src:unc-articles]. Words after a noun do not always settle it. *I read a book about Spain* is right when the reader does not know the book. Do not put an article, *a*, *an* or *the*, together with *my*, *your*, *this* or *that* before the same noun [src:cambridge-articles]. Write *my desk* or *the desk*.

## Table

```quarry-table
caption: How the reader knows which one
head:
- In the sentence
- The reader knows because
rows:
- - I found a bag. The bag is green.
  - you named the bag before
- - Please close the door.
  - one open door is in sight
- - The sun is bright today.
  - we all know one sun
- - The price of the ticket is high.
  - the next words say which price
target:
- 0
```

## Dialogue

```quarry-dialogue
title: A package at the front desk
lines:
- who: Guard
  say: A package came for you this morning.
  words:
  - w: A package
    means: the subject, new to Nina
  - w: came
    means: the verb
  - w: for you
    means: who gets it
  - w: this morning
    means: when
  means: The guard tells Nina that something came for her.
- who: Nina
  say: Is the package big?
  words:
  - w: Is
    means: the verb
  - w: the package
    means: the subject, known by now
  - w: big
    means: how it is
  means: Nina asks if the package is big.
- who: Guard
  say: It is a small box.
  words:
  - w: It
    means: the subject
  - w: is
    means: the verb
  - w: a small box
    means: what it is
  means: The guard says that it is a box, and not a big one.
- who: Nina
  say: Is the box here?
  words:
  - w: Is
    means: the verb
  - w: the box
    means: the subject, known by now
  - w: here
    means: where
  means: Nina asks if the box is here.
- who: Guard
  say: It is in the room behind you.
  words:
  - w: It
    means: the subject
  - w: is
    means: the verb
  - w: in the room behind you
    means: where; *behind you* says which room
  means: The guard says where it is.
- who: Nina
  say: The door is locked.
  words:
  - w: The door
    means: the subject; the door of that room
  - w: is
    means: the verb
  - w: locked
    means: how it is
  means: Nina says that the door of the room is locked.
- who: Guard
  say: I have the key.
  words:
  - w: I
    means: the subject
  - w: have
    means: the verb
  - w: the key
    means: the object; the key to that door
  means: The guard says who has the key to that door.
```

## Worked example

```quarry-example
id: english-grammar/people-and-things/name-a-thing-you-both-know/example/a-wallet-in-the-lobby
title: Choose the articles of a short text
q: 'You write to a colleague who knows nothing of this yet. Fill the gaps with *a* or *the*: *Omar found … wallet in the lobby. … wallet is black.*'
steps:
- do: 'Ask of the first gap: does your colleague know which wallet?'
  because: No. It is the first time you name it, so write *a*.
- do: 'Ask of the second gap: does your colleague know now?'
  because: Yes. It is the one Omar found, so write *the*.
- do: Look at *the lobby*.
  because: You both know the building, and it has one lobby.
a: Omar found a wallet in the lobby. The wallet is black.
a_words:
- w: Omar
  means: the subject
- w: found
  means: the verb
- w: a wallet
  means: the object, new to the reader
- w: in the lobby
  means: where, known to both
- w: The wallet
  means: the subject, known by now
- w: is
  means: the verb
- w: black
  means: how it is
```

## The trap

You write to a friend who knows nothing about it. Wrong: *I bought the car last week.* Right: *I bought a car last week.* You see the car in front of you, so *the* feels right. To notice the mistake, read the line as your friend. If the first thing to ask is “which car?”, write *a* [src:cambridge-articles].

## Reminders

```quarry-remind
- skill: Name one thing for the first time
  text: One countable thing that is new to your reader takes *a* or *an*.
- skill: Tell what you can count from what you cannot
  text: '*The* goes with both kinds of noun: *the chair*, *the furniture*.'
```

## Practice

```quarry-practice
- id: english-grammar/people-and-things/name-a-thing-you-both-know/practice/one-door
  kind: pick
  q: The room has one door, and it is open. Tom sits beside it. Which sentence asks him to close it?
  options:
  - Please close a door.
  - Please close the door.
  a: Please close the door.
  target: true
  why: There is one door, and Tom knows which one you mean.
- id: english-grammar/people-and-things/name-a-thing-you-both-know/practice/apartment-news
  kind: pick
  q: Your friend does not know that you were looking for a home, and has never heard of this one. Which line opens your message?
  options:
  - I found an apartment.
  - I found the apartment.
  a: I found an apartment.
  target: true
  why: Your friend has not heard of it and cannot know which one.
- id: english-grammar/people-and-things/name-a-thing-you-both-know/practice/which-door
  kind: pick
  q: 'This is the first line of a note: *The door of the second office is open.* What tells the reader which door?'
  options:
  - an earlier line
  - the words after *door*
  - nothing tells the reader
  a: the words after *door*
  why: '*Of the second office* says which door, so *the* is right the first time.'
- id: english-grammar/people-and-things/name-a-thing-you-both-know/practice/report-long
  kind: type
  q: 'Your reader knows nothing of this yet. Fill the gaps with *a* or *the*, and type both sentences: *Lena wrote … report. … report is long.*'
  a: Lena wrote a report. The report is long.
  target: true
  why: The report is new in the first sentence and known in the second.
- id: english-grammar/people-and-things/name-a-thing-you-both-know/practice/new-client
  kind: type
  q: 'The second sentence speaks of the same client. Change its *a* to the right article, and type both sentences: *We have a new client. A client is from Boston.*'
  a: We have a new client. The client is from Boston.
  target: true
  why: The client was named in the first sentence, so the reader knows which one.
- id: english-grammar/people-and-things/name-a-thing-you-both-know/practice/my-bag
  kind: type
  q: 'Two words that cannot stand together stand before *bag*. Take out the article there, and type all of it: *I left the my bag on the train.*'
  a: I left my bag on the train.
  target: true
  why: '*My* already says which bag. An article does not stand beside it.'
- id: english-grammar/people-and-things/name-a-thing-you-both-know/practice/price-phone
  kind: type
  q: 'Put in the one missing *the*, and type all of it: *Price of this phone is high.*'
  a: The price of this phone is high.
  target: true
  why: '*Of this phone* says which price. *This phone* takes no article, because *this* stands there.'
- id: english-grammar/people-and-things/name-a-thing-you-both-know/practice/price-of-ticket
  kind: order
  q: Put the tiles in order. Begin with the price.
  tiles:
  - is high.
  - of the ticket
  - The price
  a: The price of the ticket is high.
  why: The words that say which price stand right after *price*.
```

## Flash cards

```quarry-flash
- id: english-grammar/people-and-things/name-a-thing-you-both-know/flash/second-time
  q: 'First time: *a report*. Second time, for the same one: *… report*'
  a: the
  target: a
- id: english-grammar/people-and-things/name-a-thing-you-both-know/flash/reasons
  q: Name three ways a reader can know which one you mean.
  a: You named it before, there is only one there, or the next words say which.
- id: english-grammar/people-and-things/name-a-thing-you-both-know/flash/desk
  q: Which one is right, *the my desk* or *my desk*?
  a: my desk
  target: a
- id: english-grammar/people-and-things/name-a-thing-you-both-know/flash/kinds
  q: Can *the* stand before a plural and before an uncountable noun?
  a: 'Yes: *the doors*, *the equipment*.'
```

## Quick checks

```quarry-quick
- id: english-grammar/people-and-things/name-a-thing-you-both-know/quick/when-the
  q: When do you write *the* before a noun?
  a: When your reader can tell which one you mean.
  why: You named it, there is only one there, or the next words say which.
  cite: cambridge-articles
- id: english-grammar/people-and-things/name-a-thing-you-both-know/quick/met-client
  q: '*I met a client.* *I met the client.* What does *the* add?'
  a: It says that you and your reader both know which client.
  why: '*A client* does not say which one.'
  cite: cambridge-articles
```
