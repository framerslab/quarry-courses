---
id: c36709f0-1623-5060-a325-186fcd4263f0
slug: use-is-and-are
title: Say what something is
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: english-grammar/whole-sentences/use-is-and-are
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: british-council-be
    publisher: British Council
    title: The verb ‘be’
    url: https://learnenglish.britishcouncil.org/grammar/english-grammar-reference/verb-be
    accessed: "2026-12-31"
    license: © British Council. Cited for facts, in our own words.
    section: the forms; be as a link verb
  - id: chicago-singular-they
    publisher: The Chicago Manual of Style, University of Chicago Press
    title: Chicago Style for the Singular They
    url: https://cmosshoptalk.com/2017/04/03/chicago-style-for-the-singular-they/
    accessed: "2026-12-31"
    license: © The University of Chicago. Cited for facts, in our own words.
    section: the grammar of they
  - id: excelsior-linking
    publisher: Excelsior Online Writing Lab
    title: Linking Verbs
    url: https://owl.excelsior.edu/grammar-essentials/parts-of-speech/verbs/linking-verbs/
    accessed: "2026-12-31"
  - id: wals-zero-copula
    publisher: The World Atlas of Language Structures Online
    title: Zero Copula for Predicate Nominals
    url: https://wals.info/chapter/120
    accessed: "2026-12-31"
    license: CC BY 4.0. Cited for facts, in our own words.
    section: "1, the values: English beside Russian"
---

# Say what something is

## In plain words

To say what something is, how it is or where it is, use *am*, *is* or *are* [src:british-council-be]: *The office is quiet.* These three are verbs too, although nobody does anything.

The time test shows it. *The office is quiet* today, and *last year the office was quiet* [src:british-council-be]. The word that had to change is *is*.

Use *am* after *I*, and *is* after *he*, *she*, *it* and a subject in the form for one, such as *the office*. Use *are* after *you*, *we*, *they* and a subject in the form for more than one, such as *the stairs* [src:british-council-be]. *You* and *they* take *are* for one person too [src:chicago-singular-they]. Some languages, such as Russian, can leave the verb out of a sentence like *Omar is an accountant*, and English cannot [src:wals-zero-copula].

## The pattern

```quarry-pattern
slots:
- name: subject
  say: The office
  gloss: what is quiet?
- name: linking verb
  say: is
  gloss: joins the two parts
- name: how it is
  say: quiet
  gloss: what you say about it
note: Take *is* away and the two parts come apart.
sentence: english-grammar/whole-sentences/use-is-and-are/say/office-quiet
```

## Sentences

```quarry-sentences
- id: english-grammar/whole-sentences/use-is-and-are/say/office-quiet
  say: The office is quiet.
  words:
  - w: The office
    means: the subject
  - w: is
    means: 'the verb: joins the two parts'
  - w: quiet
    means: how the office is
  means: It says how the office is.
- id: english-grammar/whole-sentences/use-is-and-are/say/new-manager
  say: I am the new manager.
  words:
  - w: I
    means: the subject
  - w: am
    means: 'the verb: joins the two parts'
  - w: the new manager
    means: what I am
  means: It says who I am.
- id: english-grammar/whole-sentences/use-is-and-are/say/keys-desk
  say: Your keys are on the desk.
  words:
  - w: Your keys
    means: the subject, more than one thing
  - w: are
    means: 'the verb: joins the two parts'
  - w: on the desk
    means: where the keys are
  means: It says where the keys are.
- id: english-grammar/whole-sentences/use-is-and-are/say/omar-accountant
  say: Omar is an accountant.
  words:
  - w: Omar
    means: the subject
  - w: is
    means: 'the verb: joins the two parts'
  - w: an accountant
    means: what Omar is
  means: It says what Omar does for a living.
- id: english-grammar/whole-sentences/use-is-and-are/say/we-late
  say: We are late.
  words:
  - w: We
    means: the subject
  - w: are
    means: 'the verb: joins the two parts'
  - w: late
    means: how we are
  means: It says that we are not on time.
- id: english-grammar/whole-sentences/use-is-and-are/say/files-ready
  say: The files were ready on Monday.
  words:
  - w: The files
    means: the subject
  - w: were
    means: the verb, for the past
  - w: ready
    means: how the files were
  - w: on Monday
    means: when
  means: It says how the files were on Monday.
```

## Why it works

*Is* links two parts, a little like the sign = in Omar = an accountant. It also shows the time, because *is* speaks of the present and *was* of the past [src:british-council-be]. Without it your reader has two pieces, no link between them and no time.

## The rule

A linking verb joins the subject to words that name or describe it [src:excelsior-linking]. *Be* also joins it to where it is [src:british-council-be]. The forms of *be* for the present are *am*, *is* and *are*, and for the past *was* and *were* [src:british-council-be]. *Seem* and *become* link too [src:excelsior-linking]: *The office seems quiet.*

## Table

```quarry-table
caption: The verb that goes with each subject
head:
- Subject
- Now
- In the past
rows:
- - '*I*'
  - am
  - was
- - '*he*, *she*, *it*, a subject in the form for one (*the office*)'
  - is
  - was
- - '*you* and *they* (one person or more), *we*, a subject in the form for more than one (*the stairs*)'
  - are
  - were
target:
- 1
- 2
```

## Dialogue

```quarry-dialogue
title: Two people look for the same room
lines:
- who: Lena
  say: I am in room four.
  words:
  - w: I
    means: the subject
  - w: am
    means: the verb
  - w: in room four
    means: where
  means: Lena says where she is.
- who: Omar
  say: Room four is empty.
  words:
  - w: Room four
    means: the subject
  - w: is
    means: the verb
  - w: empty
    means: how the room is
  means: Omar says how the room is.
- who: Lena
  say: The lights are on.
  words:
  - w: The lights
    means: the subject, more than one
  - w: are
    means: the verb
  - w: "on"
    means: how the lights are
  means: Lena says that the lights in her room are on.
- who: Omar
  say: I am on the second floor.
  words:
  - w: I
    means: the subject
  - w: am
    means: the verb
  - w: on the second floor
    means: where
  means: Omar says where he is.
- who: Lena
  say: This room is on the first floor.
  words:
  - w: This room
    means: the subject
  - w: is
    means: the verb
  - w: on the first floor
    means: where
  means: Lena says that her room is on the first floor.
```

## Worked example

```quarry-example
id: english-grammar/whole-sentences/use-is-and-are/example/tell-a-colleague-about-the-printer
title: Tell a colleague about the printer
q: 'You have two pieces: *the printer* and *broken*. Make a sentence that is true now.'
steps:
- do: 'Choose the subject: *the printer*.'
  because: The printer is the thing you describe, so it is the subject and stands first.
- do: 'Look for something the printer does. There is nothing: *broken* says how it is.'
  because: '*Broken* describes the printer, so a linking verb joins the two parts.'
- do: Choose *is*.
  because: It is one thing, and it is about now.
- do: Put *broken* after *is*.
  because: What you say about the subject follows the linking verb.
a: The printer is broken.
a_words:
- w: The printer
  means: the subject
- w: is
  means: 'the verb: joins the two parts'
- w: broken
  means: how the printer is
```

## The trap

Wrong: *The office quiet.* Right: *The office is quiet.* To notice it, look for the verb with the time test. Here no word can move to the past, because the verb is missing.

## Reminders

```quarry-remind
- skill: Find the word that carries the action
  text: Put *last year* in front of a sentence. When its verb is one word, that word usually changes.
- skill: Find who or what the verb belongs to
  text: '*Am*, *is* or *are* depends on the subject, so find the subject first.'
```

## Practice

```quarry-practice
- id: english-grammar/whole-sentences/use-is-and-are/practice/stairs
  kind: pick
  q: Which word is missing? *The stairs … wet.*
  options:
  - am
  - is
  - are
  a: are
  target: true
  why: '*Stairs* is the form for more than one.'
- id: english-grammar/whole-sentences/use-is-and-are/practice/coffee
  kind: pick
  q: Which word is missing? *The coffee … cold.*
  options:
  - am
  - is
  - are
  a: is
  target: true
  why: '*The coffee* is one thing.'
- id: english-grammar/whole-sentences/use-is-and-are/practice/whole
  kind: pick
  q: Which of these is a whole sentence?
  options:
  - The new price too high.
  - The new price is too high.
  a: The new price is too high.
  target: true
  why: The first one has no verb. Nothing in it can move to the past.
- id: english-grammar/whole-sentences/use-is-and-are/practice/ready
  kind: type
  q: 'Type the missing word, *am*, *is* or *are*: *I … ready now.*'
  a: am
  target: true
  why: After *I* the verb is *am*.
- id: english-grammar/whole-sentences/use-is-and-are/practice/keys
  kind: order
  q: Put the tiles in order. Begin with the subject.
  tiles:
  - on the desk.
  - are
  - Your keys
  a: Your keys are on the desk.
  why: The verb *are* stands between the subject and the words that say where the keys are.
- id: english-grammar/whole-sentences/use-is-and-are/practice/door-open
  kind: type
  q: 'Make a sentence of four words that is true now. Use a form of *be*, written in full, and these two pieces, with no other word: *the door*, *open*.'
  a: The door is open.
  target: true
  why: 'One thing, now: *is*. It joins the door to how it is.'
- id: english-grammar/whole-sentences/use-is-and-are/practice/tom-nurse
  kind: type
  q: 'Make a sentence of four words that is true now. Use a form of *be*, written in full, and these two pieces, with no other word: *Tom*, *a nurse*.'
  a: Tom is a nurse.
  target: true
  why: 'One person, now: *is*. It joins Tom to what he is.'
- id: english-grammar/whole-sentences/use-is-and-are/practice/quiet-past
  kind: type
  q: 'Move this sentence to the past. Type all of it, and begin with *last week*: *The office is quiet.*'
  a: Last week the office was quiet.
  target: true
  why: '*Is* becomes *was*. That shows it is the verb.'
```

## Flash cards

```quarry-flash
- id: english-grammar/whole-sentences/use-is-and-are/flash/linking
  q: What is a linking verb?
  a: A verb that joins the subject to what it is, how it is or where it is.
- id: english-grammar/whole-sentences/use-is-and-are/flash/i
  q: 'Which word follows *I*: *am*, *is* or *are*?'
  a: am
  target: a
- id: english-grammar/whole-sentences/use-is-and-are/flash/keys
  q: The verb of *Your keys are on the desk.*
  a: are
  target: a
- id: english-grammar/whole-sentences/use-is-and-are/flash/is-past
  q: The past of *is*
  a: was
  target: a
- id: english-grammar/whole-sentences/use-is-and-are/flash/are-past
  q: The past of *are*
  a: were
  target: a
```

## Quick checks

```quarry-quick
- id: english-grammar/whole-sentences/use-is-and-are/quick/job
  q: What does a linking verb do?
  a: It joins the subject to what it is, how it is or where it is.
  why: In *Omar is an accountant*, *is* joins *Omar* to what he is. In *Your keys are on the desk*, *are* joins the keys to where they are.
  cite: british-council-be
- id: english-grammar/whole-sentences/use-is-and-are/quick/no-action
  q: Nobody acts in *We are late.* Is there a verb?
  a: Yes. The verb is *are*.
  why: A verb can also say how things are. Here *are* joins *we* to *late*.
  cite: british-council-be
```
