---
id: "55ce94ff-a68b-5716-bac1-3793fe14e4cb"
slug: find-the-subject
title: Find who or what the verb belongs to
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: english-grammar/whole-sentences/find-the-subject
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: essentials-word-order
    publisher: eCampusOntario
    title: 'Essentials of Linguistics, 2nd edition: 6.2 Word order'
    url: https://ecampusontario.pressbooks.pub/essentialsoflinguistics2/chapter/a-starting-point-word-order/
    accessed: "2026-12-31"
    license: CC BY-NC-SA 4.0. Cited for facts, in our own words.
    section: fixed and flexible word order; subject and object
  - id: excelsior-structure
    publisher: Excelsior Online Writing Lab
    title: Basic Sentence Structure
    url: https://owl.excelsior.edu/academic-writing/editing-polishing/check-punctuation/esl-basic-sentence-structure/
    accessed: "2026-12-31"
  - id: ggw-subjects
    publisher: Capital Community College Foundation
    title: The Subject
    url: https://guidetogrammar.org/grammar/subjects.htm
    accessed: "2026-12-31"
  - id: grammarphobia-it
    publisher: Grammarphobia
    title: When the subject is a dummy
    url: https://grammarphobia.com/blog/2015/02/dummy.html
    accessed: "2026-12-31"
  - id: national-curriculum-glossary
    publisher: Department for Education, England
    title: 'The national curriculum in England: English glossary'
    url: https://assets.publishing.service.gov.uk/media/5a7c8e4ded915d48c24108e2/English_Glossary.pdf
    accessed: "2026-12-31"
    license: Open Government Licence v3.0. Cited for facts, in our own words.
    section: verb; subject; object
---

# Find who or what the verb belongs to

## In plain words

The verb of a sentence belongs to its subject, the part that normally names who or what does something or is something [src:national-curriculum-glossary]. In *Maria manages the budget*, the subject is *Maria*.

To find the subject, look for the verb first, then ask *who* or *what* with it [src:ggw-subjects]. *Who manages?* The answer is *Maria*. In *The new printer works*, ask *What works?* The answer is *the new printer*. All three words together are the subject.

In a statement, a sentence that tells something, the subject normally stands before the verb [src:national-curriculum-glossary]. In *It rained all night* the question finds no answer: no person or thing rained. There *it* stands before the verb and is the subject, although it names nothing [src:grammarphobia-it].

## The pattern

```quarry-pattern
slots:
- name: subject
  say: Maria
  gloss: who manages?
- name: verb
  say: manages
  gloss: what she does
- name: the rest
  say: the budget
  gloss: what she manages
note: In a statement the subject normally comes before the verb.
sentence: english-grammar/whole-sentences/find-the-subject/say/maria-manages
```

## Sentences

```quarry-sentences
- id: english-grammar/whole-sentences/find-the-subject/say/maria-manages
  say: Maria manages the budget.
  words:
  - w: Maria
    means: the subject
  - w: manages
    means: the verb
  - w: the budget
    means: what she manages
  means: It says what Maria does.
- id: english-grammar/whole-sentences/find-the-subject/say/printer-works
  say: The new printer works.
  words:
  - w: The new printer
    means: the subject, three words
  - w: works
    means: the verb
  means: It says that the printer does its job.
  note: Two parts, a subject and a verb, can be enough for a sentence.
- id: english-grammar/whole-sentences/find-the-subject/say/customers-called
  say: Two customers called this morning.
  words:
  - w: Two customers
    means: the subject
  - w: called
    means: the verb
  - w: this morning
    means: when
  means: It tells what two customers did.
- id: english-grammar/whole-sentences/find-the-subject/say/man-at-desk
  say: The man at the desk speaks Spanish.
  words:
  - w: The man at the desk
    means: the subject, five words
  - w: speaks
    means: the verb
  - w: Spanish
    means: what he speaks
  means: It says which language one man speaks, and *at the desk* says which man.
- id: english-grammar/whole-sentences/find-the-subject/say/yesterday-manager
  say: Yesterday the manager called.
  words:
  - w: Yesterday
    means: when
  - w: the manager
    means: the subject
  - w: called
    means: the verb
  means: It tells what the manager did. The first word only says when.
- id: english-grammar/whole-sentences/find-the-subject/say/it-rained
  say: It rained all night.
  words:
  - w: It
    means: the subject
  - w: rained
    means: the verb
  - w: all night
    means: how long
  means: It says what the weather did.
  note: '*It* names nothing here. English still wants a subject before the verb.'
```

## Why it works

In a sentence such as *Maria called Tom*, the place tells who does what. *Tom called Maria* holds the same three words and tells a different story. In some languages, such as Latin, words change places more freely [src:essentials-word-order]. In an English statement the subject has its usual place before the verb. Move it, and as a rule you change the meaning or break the sentence [src:essentials-word-order].

## The rule

Find the verb, and ask *who* or *what* with it: *Who manages? What works?* The whole answer is the subject [src:ggw-subjects]. In a statement the subject normally stands before the verb [src:national-curriculum-glossary]. In *It rained all night* the question has no answer. There *it* is the subject, and it names nothing [src:grammarphobia-it].

## Worked example

```quarry-example
id: english-grammar/whole-sentences/find-the-subject/example/find-the-whole-subject-of-a-longer-sentence
title: Find the whole subject of a longer sentence
q: What is the subject of *The woman with the red bag lives upstairs*?
steps:
- do: 'Find the verb with the time test: *Last year the woman with the red bag lived upstairs.*'
  because: '*Lives* became *lived*, so *lives* is the verb. A verb can usually be put in the past [src:national-curriculum-glossary].'
- do: 'Ask *who* with the verb: *Who lives upstairs?*'
  because: The answer to *who* or *what* is the subject [src:ggw-subjects].
- do: 'Answer with all the words: *the woman with the red bag*.'
  because: '*With the red bag* says which woman, so it is part of the answer.'
- do: 'Check the words before the verb: *The woman with the red bag* stands before *lives*, and no word of it is left out.'
  because: In a statement the subject normally stands directly before the verb [src:national-curriculum-glossary].
a: '*The woman with the red bag*'
```

## The trap

Wrong: the subject of *Yesterday the manager called* is *yesterday*, because it comes first. Right: the subject is *the manager*. To notice it, ask *Who called?* A day cannot call anybody.

## Reminders

```quarry-remind
- skill: Find the word that carries the action
  text: Move the sentence to last year. When the verb is one word, it is usually the word that changes.
```

## Practice

```quarry-practice
- id: english-grammar/whole-sentences/find-the-subject/practice/customers
  kind: pick
  q: What is the whole subject of *Two customers called this morning*?
  options:
  - Two customers
  - customers
  - this morning
  a: Two customers
  target: true
  why: Who called? *Two customers*. Both words belong to the answer.
- id: english-grammar/whole-sentences/find-the-subject/practice/elevator
  kind: pick
  q: What is the subject of *Last night the elevator stopped*?
  options:
  - Last night
  - the elevator
  - stopped
  a: the elevator
  target: true
  why: What *stopped*? *The elevator*. *Last night* says when.
- id: english-grammar/whole-sentences/find-the-subject/practice/who-called
  kind: pick
  q: Maria's phone rang, and it was Tom. Which sentence is true?
  options:
  - Maria called Tom.
  - Tom called Maria.
  a: Tom called Maria.
  target: true
  why: Here the person who makes the call stands before the verb.
- id: english-grammar/whole-sentences/find-the-subject/practice/box
  kind: type
  q: 'Type the whole subject: *The box on the table arrived today.*'
  a: The box on the table
  target: true
  why: What *arrived* today? *The box on the table*. All five words are the answer.
- id: english-grammar/whole-sentences/find-the-subject/practice/weather
  kind: type
  q: 'Type the missing word: *… snowed in March.*'
  a: It
  target: true
  why: With *snowed*, *rained* and the like, English uses *it* as the subject.
- id: english-grammar/whole-sentences/find-the-subject/practice/manager-left
  kind: order
  q: Put the tiles in order. Begin with the person.
  tiles:
  - left
  - at five.
  - My manager
  a: My manager left at five.
  why: The subject comes first, then its verb.
- id: english-grammar/whole-sentences/find-the-subject/practice/lena-bills
  kind: type
  q: 'Put *Lena* in the place of *who* and type the answer as a whole sentence: *Who pays the bills?*'
  a: Lena pays the bills.
  target: true
  why: '*Lena* is the subject, so her name stands before *pays*.'
- id: english-grammar/whole-sentences/find-the-subject/practice/new-customer
  kind: type
  q: 'Give this sentence another subject, *the new customer*, and type all of it: *Maria called yesterday.*'
  a: The new customer called yesterday.
  target: true
  why: The whole subject, three words, takes the place of *Maria*.
```

## Flash cards

```quarry-flash
- id: english-grammar/whole-sentences/find-the-subject/flash/subject
  q: What is the subject of a sentence?
  a: The part the verb belongs to. It normally names who or what does something or is something.
- id: english-grammar/whole-sentences/find-the-subject/flash/place
  q: Where does the subject normally stand in a statement?
  a: Before the verb.
- id: english-grammar/whole-sentences/find-the-subject/flash/printer
  q: The subject of *The new printer works.*
  a: The new printer
  target: a
- id: english-grammar/whole-sentences/find-the-subject/flash/manager
  q: The subject of *Yesterday the manager called.*
  a: the manager
  target: a
- id: english-grammar/whole-sentences/find-the-subject/flash/weather
  q: The subject of *It rained all night.*
  a: it
  target: a
```

## Quick checks

```quarry-quick
- id: english-grammar/whole-sentences/find-the-subject/quick/question
  q: Which question finds the subject of *The new printer works*?
  a: '*What works?* The answer is *the new printer*.'
  why: Ask *who* or *what* with the verb. In *It rained all night* no person or thing answers, and the subject is *it*.
  cite: ggw-subjects
- id: english-grammar/whole-sentences/find-the-subject/quick/two-parts
  q: Which two parts does a whole sentence need?
  a: A subject and a verb.
  why: '*The new printer works* has these two and nothing else.'
  cite: excelsior-structure
```
