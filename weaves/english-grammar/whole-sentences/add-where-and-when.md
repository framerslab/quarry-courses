---
id: "3d5ee5aa-1518-54e0-bb0c-196eaa55fd16"
slug: add-where-and-when
title: Add where and when
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: english-grammar/whole-sentences/add-where-and-when
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: british-council-adverbials
    publisher: British Council
    title: Where adverbials go in a sentence
    url: https://learnenglish.britishcouncil.org/grammar/english-grammar-reference/where-adverbials-go-sentence
    accessed: "2026-12-31"
    license: © British Council. Cited for facts, in our own words.
    section: after the object or complement
  - id: cambridge-adverb-positions
    publisher: Cambridge Dictionary
    title: 'Adverbs and adverb phrases: position'
    url: https://dictionary.cambridge.org/grammar/british-grammar/adverbs-and-adverb-phrases-position
    accessed: "2026-12-31"
    license: © Cambridge University Press & Assessment. Cited for facts, in our own words.
    section: 'types of adverbs and their positions: time'
  - id: excelsior-adverb-order
    publisher: Excelsior Online Writing Lab
    title: Order of Adverbs
    url: https://owl.excelsior.edu/grammar-essentials/parts-of-speech/adverbs/order-of-adverbs/
    accessed: "2026-12-31"
  - id: ggw-adverbs
    publisher: Capital Community College Foundation
    title: Adverbs
    url: https://guidetogrammar.org/grammar/adverbs.htm
    accessed: "2026-12-31"
---

# Add where and when

## In plain words

Words that say where and when usually go at the end, where before when [src:cambridge-adverb-positions]: *I met Daniel at the station yesterday.* The subject, the verb and the object come first, and they stay together [src:british-council-adverbials].

To start from the time, move it to the front: *Yesterday I met Daniel at the station.* The facts are the same, and the day can get more weight [src:cambridge-adverb-positions].

Here the place and the time are extra parts. Take them away, and *I met Daniel* is still a sentence.

## The pattern

```quarry-pattern
slots:
- name: subject
  say: I
  gloss: who?
- name: verb
  say: met
  gloss: did what?
- name: object
  say: Daniel
  gloss: the person I met
- name: where
  say: at the station
  gloss: the place
- name: when
  say: yesterday
  gloss: the time
note: Where before when, and both after the object.
sentence: english-grammar/whole-sentences/add-where-and-when/say/met-daniel
```

## Sentences

```quarry-sentences
- id: english-grammar/whole-sentences/add-where-and-when/say/met-daniel
  say: I met Daniel at the station yesterday.
  words:
  - w: I
    means: the subject
  - w: met
    means: the verb
  - w: Daniel
    means: the object
  - w: at the station
    means: where
  - w: yesterday
    means: when
  means: It tells who I met, then where, then when.
- id: english-grammar/whole-sentences/add-where-and-when/say/yesterday-met
  say: Yesterday I met Daniel at the station.
  words:
  - w: Yesterday
    means: when, put first
  - w: I
    means: the subject
  - w: met
    means: the verb
  - w: Daniel
    means: the object
  - w: at the station
    means: where
  means: It gives the same facts and starts from the day.
  note: 'A comma after a short time word in front is optional: *Yesterday, I met Daniel* is right too.'
- id: english-grammar/whole-sentences/add-where-and-when/say/warehouse-mondays
  say: She works in the warehouse on Mondays.
  words:
  - w: She
    means: the subject
  - w: works
    means: the verb
  - w: in the warehouse
    means: where
  - w: on Mondays
    means: when
  means: It says where she works, and on which day.
- id: english-grammar/whole-sentences/add-where-and-when/say/bus-square
  say: The bus leaves from the square at six.
  words:
  - w: The bus
    means: the subject
  - w: leaves
    means: the verb
  - w: from the square
    means: where
  - w: at six
    means: when
  means: It says where the bus leaves, and when.
- id: english-grammar/whole-sentences/add-where-and-when/say/keys-home
  say: He left his keys at home this morning.
  words:
  - w: He
    means: the subject
  - w: left
    means: the verb
  - w: his keys
    means: the object
  - w: at home
    means: where
  - w: this morning
    means: when
  means: It tells what he left, then where, then when.
- id: english-grammar/whole-sentences/add-where-and-when/say/today-closed
  say: Today the office is closed.
  words:
  - w: Today
    means: when, put first
  - w: the office
    means: the subject
  - w: is
    means: the verb
  - w: closed
    means: how the office is
  means: It starts from the day, so the reader sees that this is about today.
```

## Why it works

The subject, the verb and the object say who did what. Where and when add to that, so they can follow. At the front, the time can get more weight [src:ggw-adverbs], and the reader knows the day before anything happens. When you tell several things in a row, each sentence can open with its day: *On Monday I called the bank. On Tuesday I paid the bill.*

## The rule

Normally, put the place and the time after the object [src:british-council-adverbials]. The place usually comes before the time [src:excelsior-adverb-order]. The time may also open the sentence, and that can give it more weight [src:ggw-adverbs]. So keep the verb and a short object together. Give a day or an hour its usual place, at the end or at the front [src:cambridge-adverb-positions].

## Dialogue

```quarry-dialogue
title: A bag left in the building
lines:
- who: Nina
  say: I left my bag in the office last night.
  words:
  - w: I
    means: the subject
  - w: left
    means: the verb
  - w: my bag
    means: the object
  - w: in the office
    means: where
  - w: last night
    means: when
  means: Nina tells what she left, where and when.
- who: Guard
  say: The cleaner found a bag in the lobby this morning.
  words:
  - w: The cleaner
    means: the subject
  - w: found
    means: the verb
  - w: a bag
    means: the object
  - w: in the lobby
    means: where
  - w: this morning
    means: when
  means: The guard tells who found one, where and when.
- who: Nina
  say: My bag is green.
  words:
  - w: My bag
    means: the subject
  - w: is
    means: the verb
  - w: green
    means: how the bag is
  means: Nina says how her bag looks.
- who: Guard
  say: The green bag is at the front desk now.
  words:
  - w: The green bag
    means: the subject
  - w: is
    means: the verb
  - w: at the front desk
    means: where
  - w: now
    means: when
  means: The guard says where it is.
- who: Nina
  say: I finish work at five.
  words:
  - w: I
    means: the subject
  - w: finish
    means: the verb
  - w: work
    means: the object
  - w: at five
    means: when
  means: Nina says when she finishes work.
- who: Guard
  say: The desk closes at six.
  words:
  - w: The desk
    means: the subject
  - w: closes
    means: the verb
  - w: at six
    means: when
  means: The guard says when the desk closes.
```

## Worked example

```quarry-example
id: english-grammar/whole-sentences/add-where-and-when/example/put-five-facts-in-order
title: Put five facts in order
q: 'When: on Tuesday. What: the report. Who: Omar. Where: in Berlin. Did what: presented. Write one sentence.'
steps:
- do: 'Take who and did what: *Omar presented*.'
  because: The subject and the verb are the base of the sentence.
- do: 'Add what: *the report*.'
  because: The object stands right after the verb.
- do: 'Add where: *in Berlin*.'
  because: The place comes before the time.
- do: 'Add when: *on Tuesday*.'
  because: The time closes the sentence.
a: Omar presented the report in Berlin on Tuesday.
a_words:
- w: Omar
  means: the subject
- w: presented
  means: the verb
- w: the report
  means: the object
- w: in Berlin
  means: where
- w: on Tuesday
  means: when
```

## The trap

Wrong: *I met at the station Daniel.* Right: *I met Daniel at the station.* The place has pushed the object away from its verb. To notice it, ask who I met. A short object such as *Daniel* comes right after its verb [src:cambridge-adverb-positions], so move the place or the time after it.

## Reminders

```quarry-remind
- skill: Say what the verb acts on
  text: The object normally stands right after the verb, with no day and no hour between them.
```

## Practice

```quarry-practice
- id: english-grammar/whole-sentences/add-where-and-when/practice/where-words
  kind: pick
  q: Which words say where? *The bus leaves from the square at six.*
  options:
  - The bus
  - from the square
  - at six
  a: from the square
  target: true
  why: Leaves from where? *From the square*. *At six* says when.
- id: english-grammar/whole-sentences/add-where-and-when/practice/order-two
  kind: pick
  q: Which sentence has the usual English order?
  options:
  - We last week moved to a new office.
  - We moved to a new office last week.
  a: We moved to a new office last week.
  target: true
  why: '*Last week* says when, so its usual place is the end or the front.'
- id: english-grammar/whole-sentences/add-where-and-when/practice/daniel
  kind: order
  q: Put the tiles in order. Begin with *I*, and say where before when.
  tiles:
  - yesterday.
  - Daniel
  - I
  - at the station
  - met
  a: I met Daniel at the station yesterday.
  why: Subject, verb, object, where, when.
- id: english-grammar/whole-sentences/add-where-and-when/practice/lunch
  kind: order
  q: Put the tiles in order. Begin with the day.
  tiles:
  - in the park.
  - lunch
  - had
  - On Friday
  - we
  a: On Friday we had lunch in the park.
  why: 'The day opens the sentence. The other words keep their order: subject, verb, object, place.'
- id: english-grammar/whole-sentences/add-where-and-when/practice/front
  kind: type
  q: 'Move the time to the front and type all of it: *She called the bank this morning.*'
  a: This morning she called the bank.
  target: true
  why: The other words keep their order.
- id: english-grammar/whole-sentences/add-where-and-when/practice/end
  kind: type
  q: 'Move the time to the end and type all of it: *Yesterday he left his keys at home.*'
  a: He left his keys at home yesterday.
  target: true
  why: The time follows the place.
- id: english-grammar/whole-sentences/add-where-and-when/practice/anna-sold
  kind: type
  q: 'Make a sentence and put the time last. Who: *Anna*. Did what: *sold*. What: *her car*. When: *in May*.'
  a: Anna sold her car in May.
  target: true
  why: There is no place here, so the time follows the object.
- id: english-grammar/whole-sentences/add-where-and-when/practice/mend-tom
  kind: type
  q: 'Give this sentence the usual order, with *on Monday* at the end: *Tom on Monday opened the shop.*'
  a: Tom opened the shop on Monday.
  target: true
  why: In this sentence the usual place for *on Monday* is the end, after *the shop*.
```

## Flash cards

```quarry-flash
- id: english-grammar/whole-sentences/add-where-and-when/flash/order
  q: 'Where and when at the end of a sentence: which order?'
  a: Where, then when.
- id: english-grammar/whole-sentences/add-where-and-when/flash/where
  q: The words that say where in *I met Daniel at the station yesterday.*
  a: at the station
  target: a
- id: english-grammar/whole-sentences/add-where-and-when/flash/when
  q: The words that say when in *She works in the warehouse on Mondays.*
  a: on Mondays
  target: a
- id: english-grammar/whole-sentences/add-where-and-when/flash/second-place
  q: The time does not close the sentence. Where else may it stand?
  a: At the very front, before the subject.
```

## Quick checks

```quarry-quick
- id: english-grammar/whole-sentences/add-where-and-when/quick/order
  q: A sentence ends with a place and a time. Which one usually comes first?
  a: The place.
  why: '*At the station yesterday*: where, then when.'
  cite: excelsior-adverb-order
- id: english-grammar/whole-sentences/add-where-and-when/quick/front
  q: What changes when the time moves to the front?
  a: The reader starts from the time, and it can get more weight. The facts stay the same.
  why: The first words of a sentence set the scene.
  cite: ggw-adverbs
```
