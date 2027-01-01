---
id: "204925b9-9547-51b2-940b-a5909a41b767"
slug: count-it-or-not
title: Tell what you can count from what you cannot
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: english-grammar/people-and-things/count-it-or-not
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: cambridge-countable
    publisher: Cambridge Dictionary
    title: 'Nouns: countable and uncountable'
    url: https://dictionary.cambridge.org/grammar/british-grammar/nouns-countable-and-uncountable
    accessed: "2027-01-01"
    license: © Cambridge University Press & Assessment. Cited for facts, in our own words.
    section: countable nouns; uncountable nouns; quantity expressions; nouns with two uses
  - id: cambridge-dict-advice
    publisher: Cambridge Dictionary
    title: Meaning of advice in English
    url: https://dictionary.cambridge.org/dictionary/english/advice
    accessed: "2027-01-01"
    license: © Cambridge University Press & Assessment. Cited for facts, in our own words.
    section: the mark U beside the noun, and the note
  - id: cambridge-dict-series
    publisher: Cambridge Dictionary
    title: Meaning of series in English
    url: https://dictionary.cambridge.org/dictionary/english/series
    accessed: "2027-01-01"
    license: © Cambridge University Press & Assessment. Cited for facts, in our own words.
    section: the plural
  - id: cambridge-much-many
    publisher: Cambridge Dictionary
    title: 'Much, many, a lot of, lots of: quantifiers'
    url: https://dictionary.cambridge.org/grammar/british-grammar/much-many-a-lot-of-lots-of-quantifiers
    accessed: "2027-01-01"
    license: © Cambridge University Press & Assessment. Cited for facts, in our own words.
    section: much and many with a noun; questions and negatives; affirmatives
  - id: purdue-count
    publisher: Purdue Online Writing Lab
    title: 'Count and Noncount Nouns: Basic Rules'
    url: https://owl.purdue.edu/owl/general_writing/grammar/count_and_noncount_nouns/index.html
    accessed: "2027-01-01"
    license: © The Writing Lab and The OWL at Purdue and Purdue University. Cited for facts, in our own words.
    section: some, any, much, many, a lot of
---

# Tell what you can count from what you cannot

## In plain words

You can count chairs: *one chair*, *two chairs*. A noun of this kind is countable. In English you do not count *information*, *advice* or *equipment*. They take no *a* and no number before them, and they have no plural [src:cambridge-countable]. They are uncountable.

Ask *how many* with a plural, and *how much* with an uncountable noun such as *equipment* [src:cambridge-much-many]: *How many chairs? How much equipment?*

When you need a number, put a countable word in front [src:cambridge-countable]: *a piece of advice*, *two pieces of advice*. Many nouns can be used both ways, with a change of meaning. *Coffee* is the drink, and *two coffees* are two cups of it [src:cambridge-countable].

## The pattern

```quarry-pattern
slots:
- name: subject
  say: I
  gloss: who?
- name: verb
  say: need
  gloss: must have
- name: amount
  say: some
  gloss: an amount, without saying how much
- name: uncountable noun
  say: information
  gloss: no *a*, no *s*
- name: the rest
  say: about the course fee
  gloss: which information
note: '*Some* goes with a plural too: *I need some chairs*.'
sentence: english-grammar/people-and-things/count-it-or-not/say/some-information
```

## Sentences

```quarry-sentences
- id: english-grammar/people-and-things/count-it-or-not/say/some-information
  say: I need some information about the course fee.
  words:
  - w: I
    means: the subject
  - w: need
    means: 'the verb: must have'
  - w: some information about the course fee
    means: the object; *information* is uncountable
  means: It says what I need.
  note: '*Information* has no *s*.'
- id: english-grammar/people-and-things/count-it-or-not/say/piece-of-advice
  say: She gave me a useful piece of advice.
  words:
  - w: She
    means: the subject
  - w: gave
    means: the verb
  - w: me
    means: the person who got it
  - w: a useful piece of advice
    means: the object, counted with *piece*
  means: It tells what she gave me.
  note: For two, write *two pieces of advice*.
- id: english-grammar/people-and-things/count-it-or-not/say/how-much-equipment
  say: How much equipment is in the room?
  words:
  - w: How much equipment
    means: the subject, uncountable
  - w: is
    means: the verb
  - w: in the room
    means: where
  means: It asks about an amount.
  note: '*Equipment* is uncountable, so the verb is *is*.'
- id: english-grammar/people-and-things/count-it-or-not/say/how-many-chairs
  say: How many chairs are in the room?
  words:
  - w: How many chairs
    means: the subject, in the plural
  - w: are
    means: the verb
  - w: in the room
    means: where
  means: It asks for a number.
- id: english-grammar/people-and-things/count-it-or-not/say/new-furniture
  say: The office has new furniture.
  words:
  - w: The office
    means: the subject
  - w: has
    means: the verb
  - w: new furniture
    means: the object, uncountable
  means: It says what the office has.
  note: It can be one chair or twenty. The word stays the same.
- id: english-grammar/people-and-things/count-it-or-not/say/lot-of-work
  say: We have a lot of work today.
  words:
  - w: We
    means: the subject
  - w: have
    means: the verb
  - w: a lot of work
    means: the object, uncountable
  - w: today
    means: when
  means: It says that there is much to do.
  note: '*A lot of* goes with a plural too: *a lot of files*.'
```

## Why it works

The kind of noun decides three things [src:cambridge-countable] [src:cambridge-much-many]: whether it can have a plural, whether *a* can stand before it, and whether you ask *much* or *many*. The next three lessons rest on this.

The thing itself does not tell you the kind. You can count the chairs and tables in a room, but the word *furniture* is uncountable. Languages also differ here. The words for *advice* and *information* are countable in some of them [src:cambridge-countable].

So look the noun up. A good dictionary for learners tells you the kind [src:cambridge-countable]. The Cambridge Dictionary marks an uncountable noun U and a countable one C [src:cambridge-dict-advice] [src:cambridge-dict-series].

## The rule

A countable noun has a plural, and a number can stand before it. An uncountable noun takes no *a* and no number directly before it, and it usually has no plural form [src:cambridge-countable]. A small group, such as *scissors*, has only a plural form. You count these with *pair*: *two pairs of scissors* [src:cambridge-countable]. *Many* goes with a plural, and *much* with an uncountable noun in the singular, such as *advice* [src:cambridge-much-many]. *Many* and *much* are most common in questions and after *not*. In an everyday statement, *a lot of* is more usual than *much* [src:cambridge-much-many]. *A lot of* and *some* go with both kinds [src:purdue-count]. To count an uncountable noun, use *a piece of*, or a measure or container such as *a bag of* [src:cambridge-countable].

## Table

```quarry-table
caption: Countable nouns, and uncountable nouns near them in meaning
head:
- Countable
- Uncountable
rows:
- - a fact, two facts
  - information
- - a tip, two tips
  - advice
- - a machine, two machines
  - equipment
- - a chair, two chairs
  - furniture
- - a suitcase, two suitcases
  - luggage
- - a job, two jobs
  - work
target:
- 0
- 1
```

## Dialogue

```quarry-dialogue
title: Two colleagues prepare a training day
lines:
- who: Nina
  say: How many people are on the list?
  words:
  - w: How many people
    means: the subject, in the plural
  - w: are
    means: the verb
  - w: on the list
    means: where
  means: Nina asks how many people are on the list.
- who: Omar
  say: Twelve people are on the list.
  words:
  - w: Twelve people
    means: the subject, in the plural
  - w: are
    means: the verb
  - w: on the list
    means: where
  means: Omar gives the number.
- who: Nina
  say: How much time is left?
  words:
  - w: How much time
    means: the subject, uncountable
  - w: is
    means: the verb
  - w: left
    means: still there to use
  means: Nina asks how much time they still have.
- who: Omar
  say: We have two hours.
  words:
  - w: We
    means: the subject
  - w: have
    means: the verb
  - w: two hours
    means: the object, in the plural
  means: Omar says how much time they have, in hours.
- who: Nina
  say: I have some advice from the last course.
  words:
  - w: I
    means: the subject
  - w: have
    means: the verb
  - w: some advice
    means: the object, uncountable
  - w: from the last course
    means: where it comes from
  means: Nina says that she has some tips from the last course.
- who: Omar
  say: Please send me your tips.
  words:
  - w: Please
    means: makes the request polite
  - w: send
    means: the verb
  - w: me
    means: the person who gets them
  - w: your tips
    means: 'the object: your advice, with a noun you can count'
  means: Omar asks Nina to send him her tips.
```

## Worked example

```quarry-example
id: english-grammar/people-and-things/count-it-or-not/example/mend-two-informations
title: Count something that has no plural
q: 'A new colleague writes: *I need two informations about the fee.* Keep the number, and mend the sentence with *piece*.'
steps:
- do: 'Find the noun after the number: *informations*.'
  because: A number can stand before a countable noun only.
- do: 'Check the noun in a dictionary: *information* is marked U.'
  because: U means uncountable. It has no plural, so the *s* goes.
- do: 'Put a countable word after the number: *two pieces*.'
  because: '*Piece* can be counted, so it takes the plural.'
- do: 'Join them with *of*: *two pieces of information*.'
  because: The uncountable noun stays as it is.
a: I need two pieces of information about the fee.
a_words:
- w: I
  means: the subject
- w: need
  means: the verb
- w: two pieces of information about the fee
  means: the object, counted with *pieces*
```

## The trap

Wrong: *He gave me some good advices.* Right: *He gave me some good advice.* You may have three tips in mind, so an *s* looks right. To notice the mistake, look at every plural you write and ask if the noun can have one. *Informations*, *equipments* and *furnitures* are wrong for the same reason [src:cambridge-countable].

## Reminders

```quarry-remind
- skill: Write about one thing or many
  text: 'Only a countable noun has both a singular and a plural: *one file*, *two files*.'
```

## Practice

```quarry-practice
- id: english-grammar/people-and-things/count-it-or-not/practice/which-uncountable
  kind: pick
  q: Which of these nouns is uncountable?
  options:
  - machine
  - equipment
  - tool
  a: equipment
  target: true
  why: You can write *two machines* and *two tools*. *Equipment* has no plural.
- id: english-grammar/people-and-things/count-it-or-not/practice/many-chairs
  kind: pick
  q: Which word belongs in the gap? *How … chairs are at the table?*
  options:
  - much
  - many
  a: many
  target: true
  why: '*Chairs* is a plural, and *many* goes with a plural.'
- id: english-grammar/people-and-things/count-it-or-not/practice/some-advice
  kind: pick
  q: Which sentence is right?
  options:
  - She gave me an advice.
  - She gave me some advices.
  - She gave me some advice.
  a: She gave me some advice.
  target: true
  why: '*Advice* is uncountable: no *an*, no *s*.'
- id: english-grammar/people-and-things/count-it-or-not/practice/much-luggage
  kind: type
  q: 'Type the missing word, *much* or *many*: *How … luggage is in the car?*'
  a: much
  target: true
  why: '*Luggage* is uncountable. With *suitcases* the word would be *many*.'
- id: english-grammar/people-and-things/count-it-or-not/practice/equipments
  kind: type
  q: 'One noun in this sentence has an *s* that does not belong. Take it out and type all of it: *We need new equipments.*'
  a: We need new equipment.
  target: true
  why: '*Equipment* is uncountable, so it has no plural.'
- id: english-grammar/people-and-things/count-it-or-not/practice/two-pieces
  kind: type
  q: 'Type the right form of *piece* for the gap: *Omar gave me two … of advice.*'
  a: pieces
  target: true
  why: '*Two* asks for a plural. *Piece* takes it, and *advice* stays as it is.'
- id: english-grammar/people-and-things/count-it-or-not/practice/furniture
  kind: type
  q: 'Put *furniture* in the place of *chairs*, and change nothing else. Type all of it: *The office has new chairs.*'
  a: The office has new furniture.
  target: true
  why: '*Chairs* is a plural. *Furniture* is uncountable, so it takes no *s*.'
- id: english-grammar/people-and-things/count-it-or-not/practice/some-information
  kind: order
  q: Put the tiles in order. Begin with *I*.
  tiles:
  - about the fee.
  - some information
  - I
  - need
  a: I need some information about the fee.
  why: 'First who needs it, then *need*, then what is needed: *some information about the fee*.'
```

## Flash cards

```quarry-flash
- id: english-grammar/people-and-things/count-it-or-not/flash/uncountable
  q: What is an uncountable noun?
  a: A noun that takes no *a* and no number directly before it and usually has no plural form, such as *information*.
- id: english-grammar/people-and-things/count-it-or-not/flash/how-chairs
  q: '*Much* or *many*? *How … chairs*'
  a: many
  target: a
- id: english-grammar/people-and-things/count-it-or-not/flash/how-time
  q: '*Much* or *many*? *How … time*'
  a: much
  target: a
- id: english-grammar/people-and-things/count-it-or-not/flash/one-advice
  q: 'Count it once, with *piece*: *advice*'
  a: a piece of advice
  target: a
- id: english-grammar/people-and-things/count-it-or-not/flash/suitcase
  q: Countable or uncountable? *luggage*, *suitcase*
  a: '*Luggage* is uncountable. *Suitcase* is countable: *two suitcases*.'
```

## Quick checks

```quarry-quick
- id: english-grammar/people-and-things/count-it-or-not/quick/how-much
  q: You want to ask about *traffic*, which is uncountable. Do you begin with *how much* or *how many*?
  a: With *how much*.
  why: '*How many* goes with a plural, such as *cars*. *Traffic* has none.'
  cite: cambridge-much-many
- id: english-grammar/people-and-things/count-it-or-not/quick/mark-u
  q: The Cambridge Dictionary marks *advice* U. What does that tell you?
  a: '*Advice* is uncountable. It has no plural, and no *a* stands before it.'
  why: To count it, put *a piece of* in front.
  cite: cambridge-dict-advice
```
