---
id: ce00c317-da74-5353-98db-625cdcc2f55f
slug: name-a-thing-first-time
title: Name one thing for the first time
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: english-grammar/people-and-things/name-a-thing-first-time
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: bc-indefinite
    publisher: British Council
    title: 'The indefinite article: ‘a’ and ‘an’'
    url: https://learnenglish.britishcouncil.org/grammar/english-grammar-reference/indefinite-article
    accessed: "2027-01-01"
    license: © British Council. Cited for facts, in our own words.
    section: a and an by the sound
  - id: cambridge-articles
    publisher: Cambridge Dictionary
    title: A/an and the
    url: https://dictionary.cambridge.org/grammar/british-grammar/a-an-and-the
    accessed: "2027-01-01"
    license: © Cambridge University Press & Assessment. Cited for facts, in our own words.
    section: meaning; a or an; types of nouns; jobs; no article before determiners; places
  - id: cambridge-dict-herb
    publisher: Cambridge Dictionary
    title: Meaning of herb in English
    url: https://dictionary.cambridge.org/dictionary/english/herb
    accessed: "2027-01-01"
    license: © Cambridge University Press & Assessment. Cited for facts, in our own words.
    section: the two pronunciations, UK and US
  - id: ggw-determiners
    publisher: Capital Community College Foundation
    title: Articles, Determiners, and Quantifiers
    url: https://guidetogrammar.org/grammar/determiners/determiners.htm
    accessed: "2027-01-01"
    license: © Capital Community College Foundation. Cited for facts, in our own words.
    section: 'the definition: languages with no articles'
  - id: purdue-articles
    publisher: Purdue Online Writing Lab
    title: Using Articles
    url: https://owl.purdue.edu/owl/general_writing/grammar/using_articles.html
    accessed: "2027-01-01"
    license: © The Writing Lab and The OWL at Purdue and Purdue University. Cited for facts, in our own words.
    section: a and an by the sound; membership in a group; names of places; languages
---

# Name one thing for the first time

## In plain words

Put *a* or *an* before one countable thing when your reader does not know yet which one you mean [src:cambridge-articles]: *We hired a designer last week.* *A* and *an* are called articles, and they mean the same.

The next sound decides between them [src:bc-indefinite]. Use *an* before a vowel sound, the kind that opens *apple*, *egg*, *idea* and *old*: *an idea*. Use *a* before any other sound, which is called a consonant sound: *a designer*.

Go by the sound, not by the letter [src:bc-indefinite]. The *h* of *hour* is silent, so it is *an hour*. *University* starts with the sound of *you*, so it is *a university*.

## The pattern

```quarry-pattern
slots:
- name: subject
  say: We
  gloss: who hired?
- name: verb
  say: hired
  gloss: what we did
- name: article
  say: a
  gloss: one, without saying which
- name: noun
  say: designer
  gloss: the person
- name: when
  say: last week
  gloss: the time
note: '*Designer* starts with a consonant sound. *Artist* and *engineer* take *an*.'
sentence: english-grammar/people-and-things/name-a-thing-first-time/say/hired-designer
```

## Sentences

```quarry-sentences
- id: english-grammar/people-and-things/name-a-thing-first-time/say/hired-designer
  say: We hired a designer last week.
  words:
  - w: We
    means: the subject
  - w: hired
    means: the verb
  - w: a designer
    means: 'the object: one designer, without saying which'
  - w: last week
    means: when
  means: It tells what we did last week. It does not say which designer.
- id: english-grammar/people-and-things/name-a-thing-first-time/say/have-idea
  say: I have an idea.
  words:
  - w: I
    means: the subject
  - w: have
    means: the verb
  - w: an idea
    means: 'the object: one idea, without saying which'
  means: It says that I have thought of something.
  note: '*Idea* starts with a vowel sound.'
- id: english-grammar/people-and-things/name-a-thing-first-time/say/call-hour
  say: The call took an hour.
  words:
  - w: The call
    means: the subject
  - w: took
    means: the verb
  - w: an hour
    means: how long
  means: It tells how long the call was.
  note: The *h* is silent, so *hour* starts with a vowel sound.
- id: english-grammar/people-and-things/name-a-thing-first-time/say/lena-engineer
  say: Lena is an engineer.
  words:
  - w: Lena
    means: the subject
  - w: is
    means: the verb
  - w: an engineer
    means: what Lena is
  means: It says what Lena does for a living.
  note: The name of one person's job normally has *a* or *an* before it.
- id: english-grammar/people-and-things/name-a-thing-first-time/say/works-university
  say: He works at a university.
  words:
  - w: He
    means: the subject
  - w: works
    means: the verb
  - w: at a university
    means: where
  means: It says where he works, but it does not say which university.
  note: '*University* starts with the sound of *you*.'
- id: english-grammar/people-and-things/name-a-thing-first-time/say/urgent-message
  say: Tom sent an urgent message.
  words:
  - w: Tom
    means: the subject
  - w: sent
    means: the verb
  - w: an urgent message
    means: 'the object: one message, without saying which'
  means: It tells what Tom sent.
  note: The next word is *urgent*, so its sound decides.
```

## Why it works

*A* tells your reader that you mean one of a kind and that there is no need to know which [src:cambridge-articles]. So nobody stops to look for a designer you never mentioned. Some languages have no articles, and people who grew up with one of those can find the choice hard [src:ggw-determiners]. When one countable thing is new to your reader, put *a* or *an* before it, even where your first language has nothing.

The ear decides because the choice is about sound. *Herb* is a good example. In American English its *h* is usually silent, so it is *an herb*. In British English the *h* is heard, so it is *a herb* [src:cambridge-dict-herb].

## The rule

Use *a* or *an* for one countable thing when your reader does not know yet which one you mean. Use neither with a plural or an uncountable noun [src:cambridge-articles]. Fixed phrases such as *a lot of* are learned whole. Listen to the word that comes next, even when it is not the noun: *an old desk*, *a useful idea* [src:purdue-articles]. Use *an* before a vowel sound and *a* before a consonant sound [src:bc-indefinite]. To say what somebody's job is, normally use *a* or *an* too: *Lena is an engineer* [src:cambridge-articles]. Before *historical*, *a* is more common, and some writers use *an* [src:purdue-articles].

## Table

```quarry-table
caption: The first sound decides, and the letter does not
head:
- The word
- Its first sound
- With its article
rows:
- - desk
  - a consonant sound
  - a desk
- - idea
  - a vowel sound
  - an idea
- - house
  - 'a consonant sound: the *h* is heard'
  - a house
- - hour
  - 'a vowel sound: the *h* is silent'
  - an hour
- - umbrella
  - a vowel sound
  - an umbrella
- - university
  - a consonant sound, as in *you*
  - a university
- - one-day course
  - a consonant sound, as in *won*
  - a one-day course
target:
- 0
- 2
```

## Worked example

```quarry-example
id: english-grammar/people-and-things/name-a-thing-first-time/example/an-honest-answer
title: Choose between a and an
q: '*A* or *an*? *Daniel gave … honest answer.*'
steps:
- do: 'Ask how many: one answer, and the reader hears of it for the first time.'
  because: One countable thing, new to the reader, takes *a* or *an*.
- do: 'Find the word right after the gap: *honest*.'
  because: The sound of the very next word decides, and here that word is not the noun.
- do: Say *honest* aloud.
  because: The *h* is silent. The word starts with a vowel sound, like *on*.
- do: Write *an*.
  because: '*An* stands before a vowel sound.'
a: Daniel gave an honest answer.
a_words:
- w: Daniel
  means: the subject
- w: gave
  means: the verb
- w: an honest answer
  means: the object, new to the reader
```

## The trap

Wrong: *I waited a hour.* Right: *I waited an hour.* Wrong: *She has an useful plan.* Right: *She has a useful plan.* The letters *h* and *u* can mislead you, because only the sound counts [src:bc-indefinite]. To notice the mistake, say the next word aloud by itself, and listen to how it starts.

## Reminders

```quarry-remind
- skill: Tell what you can count from what you cannot
  text: '*A* goes with a countable noun: *a chair*. *Furniture* is uncountable and takes no *a*.'
- skill: Write about one thing or many
  text: '*A* means one, so the noun after it is in the singular.'
```

## Practice

```quarry-practice
- id: english-grammar/people-and-things/name-a-thing-first-time/practice/appointment
  kind: pick
  q: Which article belongs in the gap? *I have … appointment at ten.*
  options:
  - a
  - an
  a: an
  target: true
  why: '*Appointment* starts with a vowel sound.'
- id: english-grammar/people-and-things/name-a-thing-first-time/practice/job
  kind: pick
  q: Somebody asks what Omar does for a living. Which answer is right?
  options:
  - Omar is accountant.
  - Omar is an accountant.
  - Omar is a accountant.
  a: Omar is an accountant.
  target: true
  why: One person's job takes an article here, and *accountant* starts with a vowel sound.
- id: english-grammar/people-and-things/name-a-thing-first-time/practice/hear-hour
  kind: hear
  q: Listen for the article. It runs into the word after it. Write the sentence, with all its words.
  sentence: english-grammar/people-and-things/name-a-thing-first-time/say/call-hour
  why: You hear *an* run into *hour*. The *h* makes no sound, and it is still written.
- id: english-grammar/people-and-things/name-a-thing-first-time/practice/say-university
  kind: say
  q: Say the sentence aloud. Start *university* with the sound of *you*.
  sentence: english-grammar/people-and-things/name-a-thing-first-time/say/works-university
  why: With that sound at the start, the article is *a*.
- id: english-grammar/people-and-things/name-a-thing-first-time/practice/umbrella
  kind: type
  q: 'Put the missing *a* or *an* before the last word, and type all of it: *We need umbrella.*'
  a: We need an umbrella.
  target: true
  why: One umbrella, no matter which one. The word starts with a vowel sound.
- id: english-grammar/people-and-things/name-a-thing-first-time/practice/useful-link
  kind: type
  q: 'Is *an* right here, or should it be *a*? Type the sentence with the right one of the two: *He sent me an useful link.*'
  a: He sent me a useful link.
  target: true
  why: '*Useful* starts with the sound of *you*, a consonant sound.'
- id: english-grammar/people-and-things/name-a-thing-first-time/practice/two-gaps
  kind: type
  q: 'Fill each gap with *a* or *an*, and type all of it: *Tom is … actor at … theater.*'
  a: Tom is an actor at a theater.
  target: true
  why: '*Actor* starts with a vowel sound, and *theater* with a consonant sound.'
  accept:
  - Tom is an actor at a theatre.
- id: english-grammar/people-and-things/name-a-thing-first-time/practice/hired
  kind: order
  q: Put the tiles in order. Begin with *We*, and put the time at the end.
  tiles:
  - a designer
  - last week.
  - hired
  - We
  a: We hired a designer last week.
  why: Here *a* stands right before *designer*. The time comes last.
```

## Flash cards

```quarry-flash
- id: english-grammar/people-and-things/name-a-thing-first-time/flash/what-decides
  q: What decides between *a* and *an*?
  a: The first sound of the next word.
- id: english-grammar/people-and-things/name-a-thing-first-time/flash/idea
  q: '*A* or *an*? *… idea*'
  a: an
  target: a
- id: english-grammar/people-and-things/name-a-thing-first-time/flash/university
  q: '*A* or *an*? *… university*'
  a: a
  target: a
- id: english-grammar/people-and-things/name-a-thing-first-time/flash/old-desk
  q: '*A* or *an*? *… old desk*'
  a: an
  target: a
- id: english-grammar/people-and-things/name-a-thing-first-time/flash/job
  q: Lena works as an engineer. Say what she is in four words, and begin with her name.
  a: Lena is an engineer.
  target: a
```

## Quick checks

```quarry-quick
- id: english-grammar/people-and-things/name-a-thing-first-time/quick/hour-house
  q: Why is it *an hour* and *a house*?
  a: The *h* of *hour* is silent, so the word starts with a vowel sound. The *h* of *house* is heard.
  why: The two words start with the same letter and with different sounds.
  cite: bc-indefinite
- id: english-grammar/people-and-things/name-a-thing-first-time/quick/no-a
  q: Why is there no *a* in *We need equipment*?
  a: '*Equipment* is uncountable, and *a* goes with one countable thing.'
  why: You can write *a machine* or *a piece of equipment*.
  cite: cambridge-articles
```
