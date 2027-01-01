---
id: f6e6dd7b-dabf-5e59-98a4-94cf10a0a1ac
slug: find-the-verb
title: Find the word that carries the action
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: english-grammar/whole-sentences/find-the-verb
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: british-council-irregular
    publisher: British Council
    title: Irregular verbs
    url: https://learnenglish.britishcouncil.org/grammar/english-grammar-reference/irregular-verbs
    accessed: "2026-12-31"
    license: © British Council. Cited for facts, in our own words.
    section: the table of irregular verbs
  - id: excelsior-structure
    publisher: Excelsior Online Writing Lab
    title: Basic Sentence Structure
    url: https://owl.excelsior.edu/academic-writing/editing-polishing/check-punctuation/esl-basic-sentence-structure/
    accessed: "2026-12-31"
  - id: ggw-verbs
    publisher: Capital Community College Foundation
    title: Verbs and Verbals
    url: https://guidetogrammar.org/grammar/verbs.htm
    accessed: "2026-12-31"
  - id: national-curriculum-glossary
    publisher: Department for Education, England
    title: 'The national curriculum in England: English glossary'
    url: https://assets.publishing.service.gov.uk/media/5a7c8e4ded915d48c24108e2/English_Glossary.pdf
    accessed: "2026-12-31"
    license: Open Government Licence v3.0. Cited for facts, in our own words.
    section: verb; subject; object
---

# Find the word that carries the action

## In plain words

The word that carries the action is the verb: it says what somebody does or what happens [src:excelsior-structure]. In *Sam works from home*, the verb is *works*. Some verbs carry no action and say how things are, as *need* does in *We need help* [src:national-curriculum-glossary].

When the verb is one word, a change of time usually shows it [src:national-curriculum-glossary]. Put *last year* in front: *Last year Sam worked from home.* Only *works* had to change, so *works* is the verb.

A whole sentence needs a verb [src:excelsior-structure]. So it is the first word to look for, in your own writing and in a long sentence you read.

## The pattern

```quarry-pattern
slots:
- name: who or what
  say: Sam
  gloss: the person who does it
- name: verb
  say: works
  gloss: what he does
- name: the rest
  say: from home
  gloss: where
note: 'Move this sentence to last year, and only the verb changes: *worked*.'
sentence: english-grammar/whole-sentences/find-the-verb/say/sam-works
```

## Sentences

```quarry-sentences
- id: english-grammar/whole-sentences/find-the-verb/say/sam-works
  say: Sam works from home.
  words:
  - w: Sam
    means: the person who does it
  - w: works
    means: 'the verb: what Sam does'
  - w: from home
    means: where
  means: It says what Sam does.
  note: Last year it was *worked*.
- id: english-grammar/whole-sentences/find-the-verb/say/meeting-starts
  say: The meeting starts at nine.
  words:
  - w: The meeting
    means: what starts
  - w: starts
    means: 'the verb: what happens'
  - w: at nine
    means: when
  means: It says what happens at nine.
- id: english-grammar/whole-sentences/find-the-verb/say/daniel-answered
  say: Daniel answered every email.
  words:
  - w: Daniel
    means: the person who did it
  - w: answered
    means: 'the verb: what he did'
  - w: every email
    means: what he answered
  means: It tells what Daniel did. It is over.
  note: To speak of the present, say *answers*.
- id: english-grammar/whole-sentences/find-the-verb/say/bus-stopped
  say: The bus stopped at the corner.
  words:
  - w: The bus
    means: what stopped
  - w: stopped
    means: 'the verb: what happened'
  - w: at the corner
    means: where
  means: It tells what happened at the corner.
- id: english-grammar/whole-sentences/find-the-verb/say/nina-writes
  say: Nina writes the weekly report.
  words:
  - w: Nina
    means: the person who does it
  - w: writes
    means: 'the verb: what Nina does'
  - w: the weekly report
    means: what she writes
  means: It says what Nina does each week.
  note: Last year it was *wrote*. The change can be inside the word.
- id: english-grammar/whole-sentences/find-the-verb/say/phone-rang
  say: My phone rang during lunch.
  words:
  - w: My phone
    means: what rang
  - w: rang
    means: 'the verb: what happened'
  - w: during lunch
    means: when
  means: It tells what happened during lunch.
```

## Why it works

English shows time on the verb: *works* tells about the present, *worked* about the past [src:ggw-verbs] [src:national-curriculum-glossary]. Names of people, places and things stay as they are. So when you move a sentence in time, the word that takes a new form points you to the verb.

## The rule

The verb says what somebody does or what happens [src:excelsior-structure]. Some verbs, such as *need* and *is*, say how things are [src:national-curriculum-glossary]. A short sentence such as *Sam works from home* has one verb, and that verb is one word. Move the sentence to last year, and the word that changes is the verb: *Sam worked from home.* In *Sam is working* the verb has two words, and only the first one changes: *Sam was working* [src:national-curriculum-glossary]. Unit 4 teaches such verbs. A few verbs, such as *put* and *cut*, look the same in the past [src:british-council-irregular]: *I cut* now, *I cut* last year. For those, ask what somebody does, what happens or how things are.

## Table

```quarry-table
caption: The same verb at two times, after *he*, *she*, *it* or a name such as *Sam*
head:
- Now
- Last year
rows:
- - works
  - worked
- - starts
  - started
- - answers
  - answered
- - calls
  - called
- - writes
  - wrote
- - sends
  - sent
target:
- 0
- 1
```

## Worked example

```quarry-example
id: english-grammar/whole-sentences/find-the-verb/example/find-the-verb-in-a-sentence-about-a-printer
title: Find the verb in a sentence about a printer
q: Which word is the verb in *The printer makes a loud noise*?
steps:
- do: Put *last year* in front of the sentence.
  because: In a short sentence such as this one, the verb changes with the time.
- do: 'Say it again: *Last year the printer made a loud noise.*'
  because: You hear at once which word no longer fits as it was.
- do: Compare the two sentences. *Makes* became *made*, and all the other words stayed.
  because: Only the verb changes its form for the past here. *The printer* and *a loud noise* name things, and those names stay as they are.
- do: Check the meaning. What does the printer do? It *makes* a noise.
  because: A verb says what somebody does, what happens or how things are.
a: '*makes*'
```

## The trap

Wrong: the verb of *The meeting starts at nine* is *meeting*, because people meet. Right: the verb is *starts*. Here *meeting* is the name of a thing. To notice it, move the sentence to last year: *The meeting started at nine.* The meeting is still called *the meeting*.

## Practice

```quarry-practice
- id: english-grammar/whole-sentences/find-the-verb/practice/report
  kind: pick
  q: Which word is the verb in *Nina writes the weekly report*?
  options:
  - Nina
  - writes
  - weekly
  - report
  a: writes
  target: true
  why: Last year *Nina wrote the weekly report*. Only *writes* changes.
- id: english-grammar/whole-sentences/find-the-verb/practice/call
  kind: pick
  q: Which word is the verb in *The call ended at noon*?
  options:
  - call
  - ended
  - noon
  a: ended
  target: true
  why: '*Ended* says what happened. *Call* is the name of the thing here.'
- id: english-grammar/whole-sentences/find-the-verb/practice/work-as-verb
  kind: pick
  q: In which sentence is *work* or *works* the verb?
  options:
  - Lena works at night.
  - The work takes two days.
  a: Lena works at night.
  target: true
  why: Last year *Lena worked at night*. In the other sentence *the work* is a thing, and the verb is *takes*.
- id: english-grammar/whole-sentences/find-the-verb/practice/shop
  kind: type
  q: 'Type the verb of this sentence: *The shop opens on Monday.*'
  a: opens
  target: true
  why: Last year it was *opened*.
- id: english-grammar/whole-sentences/find-the-verb/practice/two-people
  kind: type
  q: 'Type the verb of this sentence: *Two people waited outside.*'
  a: waited
  target: true
  why: It says what the two people did.
- id: english-grammar/whole-sentences/find-the-verb/practice/meeting
  kind: order
  q: Put the tiles in order. Begin with *the meeting*.
  tiles:
  - at nine.
  - starts
  - The meeting
  a: The meeting starts at nine.
  why: First what starts, then the verb, then the rest.
- id: english-grammar/whole-sentences/find-the-verb/practice/sam-last-year
  kind: type
  q: 'Put *last year* in front of this sentence and change one word. Type all of it: *Sam works from home.*'
  a: Last year Sam worked from home.
  target: true
  why: The verb carries the time, so *works* becomes *worked*.
- id: english-grammar/whole-sentences/find-the-verb/practice/daniel-now
  kind: type
  q: 'Change one word and move this sentence to now. Type all of it: *Daniel answered every email.*'
  a: Daniel answers every email.
  target: true
  why: '*Answered* becomes *answers*. No other word of the sentence changes.'
```

## Flash cards

```quarry-flash
- id: english-grammar/whole-sentences/find-the-verb/flash/verb
  q: What is a verb?
  a: The word that says what somebody does, what happens or how things are.
- id: english-grammar/whole-sentences/find-the-verb/flash/works
  q: Now it is *works*. What is it for last year?
  a: worked
  target: a
- id: english-grammar/whole-sentences/find-the-verb/flash/writes
  q: Now it is *writes*. What is it for last year?
  a: wrote
  target: a
- id: english-grammar/whole-sentences/find-the-verb/flash/starts
  q: The verb of *The meeting starts at nine.*
  a: starts
  target: a
- id: english-grammar/whole-sentences/find-the-verb/flash/rang
  q: The verb of *My phone rang during lunch.*
  a: rang
  target: a
```

## Quick checks

```quarry-quick
- id: english-grammar/whole-sentences/find-the-verb/quick/test
  q: How can you find the verb of a short sentence such as *Sam works from home*?
  a: Move the sentence to another time and see which word changes.
  why: '*Last year Sam worked from home.* Only *works* changed, so *works* is the verb.'
  cite: ggw-verbs
- id: english-grammar/whole-sentences/find-the-verb/quick/what-it-says
  q: What does a verb say?
  a: What somebody does, what happens or how things are.
  why: In *The bus stopped at the corner*, *stopped* says what happened. In *We need help*, *need* says how things are.
  cite: excelsior-structure
```
