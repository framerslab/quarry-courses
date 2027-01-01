---
id: "343cb6d3-4058-5c15-9f4f-6079072e0313"
slug: speak-of-things-in-general
title: Speak of things in general
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: english-grammar/people-and-things/speak-of-things-in-general
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: bc-count
    publisher: British Council
    title: Count nouns
    url: https://learnenglish.britishcouncil.org/grammar/english-grammar-reference/count-nouns
    accessed: "2027-01-01"
    license: © British Council. Cited for facts, in our own words.
    section: singular count nouns; plural count nouns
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
  - id: purdue-articles
    publisher: Purdue Online Writing Lab
    title: Using Articles
    url: https://owl.purdue.edu/owl/general_writing/grammar/using_articles.html
    accessed: "2027-01-01"
    license: © The Writing Lab and The OWL at Purdue and Purdue University. Cited for facts, in our own words.
    section: a and an by the sound; membership in a group; names of places; languages
  - id: unc-articles
    publisher: The Writing Center, University of North Carolina at Chapel Hill
    title: Articles
    url: https://writingcenter.unc.edu/tips-and-tools/articles/
    accessed: "2027-01-01"
    license: CC BY-NC-ND 4.0. Cited for facts, in our own words.
    section: all of them everywhere; one of many; this one exactly
---

# Speak of things in general

## In plain words

To speak of things in general, write a plural or an uncountable noun with no article [src:unc-articles]: *Meetings take time. Coffee keeps me awake.* You mean meetings and coffee in general, not certain ones.

Put *the* in when you do mean certain ones [src:cambridge-articles]: *The meetings on Friday take an hour.*

Names of people, cities and most countries stand alone too [src:bc-definite] [src:purdue-articles]: *Maria*, *Boston*, *Canada*. A few names of countries have *the*, such as *the Netherlands* and *the United States* [src:bc-definite].

## The pattern

```quarry-pattern
slots:
- name: in general
  say: Meetings
  gloss: a plural with no article
- name: verb
  say: take
  gloss: what they do
- name: object
  say: time
  gloss: uncountable, with no article
note: Two nouns, and no article before either one.
sentence: english-grammar/people-and-things/speak-of-things-in-general/say/meetings-time
```

## Sentences

```quarry-sentences
- id: english-grammar/people-and-things/speak-of-things-in-general/say/meetings-time
  say: Meetings take time.
  words:
  - w: Meetings
    means: 'the subject: meetings in general'
  - w: take
    means: the verb
  - w: time
    means: the object, uncountable
  means: It speaks of meetings in general.
- id: english-grammar/people-and-things/speak-of-things-in-general/say/friday-meetings
  say: The meetings on Friday take an hour.
  words:
  - w: The meetings on Friday
    means: 'the subject: certain meetings'
  - w: take
    means: the verb
  - w: an hour
    means: how long
  means: It speaks of the meetings of one day.
  note: '*On Friday* says which meetings, so *the* comes in.'
- id: english-grammar/people-and-things/speak-of-things-in-general/say/coffee-awake
  say: Coffee keeps me awake.
  words:
  - w: Coffee
    means: 'the subject: coffee in general'
  - w: keeps
    means: the verb
  - w: me
    means: the object
  - w: awake
    means: how I am then
  means: It speaks of coffee in general.
- id: english-grammar/people-and-things/speak-of-things-in-general/say/coffee-cup
  say: The coffee in this cup is cold.
  words:
  - w: The coffee in this cup
    means: 'the subject: certain coffee'
  - w: is
    means: the verb
  - w: cold
    means: how it is
  means: It speaks of the coffee in one cup.
- id: english-grammar/people-and-things/speak-of-things-in-general/say/advice-rare
  say: Good advice is rare.
  words:
  - w: Good advice
    means: the subject, in general
  - w: is
    means: the verb
  - w: rare
    means: how it is
  means: It says that you do not often get good advice.
  note: '*Good* says what kind. It does not point to one piece of advice, so there is no *the*.'
- id: english-grammar/people-and-things/speak-of-things-in-general/say/netherlands
  say: Maria moved to the Netherlands.
  words:
  - w: Maria
    means: the subject, a name with no article
  - w: moved
    means: the verb
  - w: to the Netherlands
    means: where to, a name with *the*
  means: It tells which country Maria moved to.
```

## Why it works

Where a reader expects *the* and finds nothing, that says something too. *Dogs need exercise* speaks of dogs everywhere [src:unc-articles]. *The dogs need exercise* speaks of certain dogs, and your reader has to know which ones [src:cambridge-articles].

*Netherlands* is plural in form, and *United States* holds the word *states*. Names of countries like these two take *the* [src:bc-definite]. Names that are a single word, such as *Canada* and *Spain*, normally have none.

## The rule

For things in general, use a plural or an uncountable noun with no article [src:unc-articles]. For certain ones, use *the* [src:cambridge-articles]. A countable noun in the singular normally cannot stand alone [src:bc-count]: write *a meeting*, *the meeting* or *meetings*. Some fixed phrases differ, such as *at school* [src:cambridge-articles]. One thing with *a* can also speak for all: *A good manager listens* [src:unc-articles]. A plural with no article can also mean some that are new to the reader: *We need chairs* [src:unc-articles].

Most names have no article. Names of countries take *the* when the name is plural in form, as in *the Netherlands*. They also take it with a word such as *kingdom*, *states* or *republic* [src:bc-definite]. *The* also stands before the names of rivers, seas and oceans [src:purdue-articles].

## Table

```quarry-table
caption: Names with *the* and without
head:
- What it names
- With no article
- With *the*
rows:
- - countries
  - Spain, Canada
  - '*the Netherlands*, *the United States*'
- - cities and towns
  - Boston, Lisbon
  - none as a rule
- - people
  - Maria, Omar
  - 'a whole family: *the Jacksons*'
- - water
  - Lake Erie
  - '*the Nile*, *the Pacific*'
- - languages
  - Spanish, Portuguese
  - none as a rule
target:
- 1
```

## Worked example

```quarry-example
id: english-grammar/people-and-things/speak-of-things-in-general/example/computers-in-general
title: Put one article where it belongs
q: 'You write to a colleague who knows the office well. You speak first of computers in general, then of those in room two. One *the* is missing: *Computers save time. Computers in room two are slow.*'
steps:
- do: 'Ask of the first sentence: which computers?'
  because: Computers in general. A plural with no article says that.
- do: 'Ask of the second sentence: which computers?'
  because: Certain ones, those in room two, and your colleague knows them.
- do: Put *the* before the second *computers*.
  because: '*In room two* says which ones, so the reader can tell.'
a: Computers save time. The computers in room two are slow.
a_words:
- w: Computers
  means: the subject, in general
- w: save
  means: the verb
- w: time
  means: the object, uncountable
- w: The computers in room two
  means: 'the subject: certain computers'
- w: are
  means: the verb
- w: slow
  means: how they are
```

## The trap

You speak of patience in general. Wrong: *The patience is important in this job.* Right: *Patience is important in this job.* This is a typical error [src:cambridge-articles]. To notice the mistake, ask “which one?” If your answer is “all of it, anywhere”, take *the* out.

## Reminders

```quarry-remind
- skill: Name a thing your reader knows
  text: '*The* means that your reader can tell which ones: *the meetings on Friday*.'
- skill: Tell what you can count from what you cannot
  text: 'Uncountable nouns such as *advice* have no plural. To speak in general, write them alone: *advice*, *water*, *work*.'
- skill: Write about one thing or many
  text: 'A countable noun needs its plural to stand alone: *meetings take time*.'
```

## Practice

```quarry-practice
- id: english-grammar/people-and-things/speak-of-things-in-general/practice/dogs
  kind: pick
  q: You mean dogs everywhere. Which sentence says that?
  options:
  - The dogs need exercise.
  - Dogs need exercise.
  a: Dogs need exercise.
  target: true
  why: With no article, the plural speaks of dogs in general. *The dogs* are certain dogs.
- id: english-grammar/people-and-things/speak-of-things-in-general/practice/certain-emails
  kind: pick
  q: Which sentence speaks of certain emails that the reader knows?
  options:
  - Emails take time.
  - The emails from the bank are in this folder.
  - I like short emails.
  a: The emails from the bank are in this folder.
  target: true
  why: '*The* and *from the bank* point to certain emails. The other two speak of emails in general.'
- id: english-grammar/people-and-things/speak-of-things-in-general/practice/canada
  kind: pick
  q: Which sentence is right?
  options:
  - Canada is a large country.
  - The Canada is a large country.
  a: Canada is a large country.
  target: true
  why: Most names of countries stand alone.
- id: english-grammar/people-and-things/speak-of-things-in-general/practice/sugar
  kind: type
  q: 'You mean sugar in general. Take out one word, and type all of it: *The sugar is bad for teeth.*'
  a: Sugar is bad for teeth.
  target: true
  why: An uncountable noun in general stands with no article. So does the plural *teeth*.
- id: english-grammar/people-and-things/speak-of-things-in-general/practice/coffee-two
  kind: type
  q: 'You like coffee in general, and the second sentence is about one cup. Put in the one missing *the*, and type both sentences: *I like coffee. Coffee in my cup is cold.*'
  a: I like coffee. The coffee in my cup is cold.
  target: true
  why: The first sentence speaks of coffee in general, and the second of certain coffee.
- id: english-grammar/people-and-things/speak-of-things-in-general/practice/united-states
  kind: type
  q: 'Put in the one missing *the*, and type all of it: *Nina flew to United States in May.*'
  a: Nina flew to the United States in May.
  target: true
  why: Most names of countries stand alone. A name of a country with the word *states* takes *the*.
- id: english-grammar/people-and-things/speak-of-things-in-general/practice/meeting-alone
  kind: type
  q: 'Change *report* to its plural and *takes* to *take*, and type all of it: *Report takes time.*'
  a: Reports take time.
  target: true
  why: '*Report* is countable, and in the singular it cannot stand alone here. Its plural can.'
- id: english-grammar/people-and-things/speak-of-things-in-general/practice/advice
  kind: order
  q: Put the tiles in order. Make a statement that begins with *Good advice*.
  tiles:
  - is
  - rare.
  - Good advice
  a: Good advice is rare.
  why: 'No article: it speaks of good advice in general.'
```

## Flash cards

```quarry-flash
- id: english-grammar/people-and-things/speak-of-things-in-general/flash/in-general
  q: You mean something in general, and the noun is a plural or uncountable. Which article do you write?
  a: None.
- id: english-grammar/people-and-things/speak-of-things-in-general/flash/water
  q: Say in three words, with *take* and *time*, what is true of meetings in general.
  a: Meetings take time.
  target: a
- id: english-grammar/people-and-things/speak-of-things-in-general/flash/states
  q: 'Put the article in: *… United States*'
  a: the United States
  target: a
- id: english-grammar/people-and-things/speak-of-things-in-general/flash/one-alone
  q: Can a countable noun in the singular normally stand alone, as in *Manager needs time*?
  a: Normally it cannot. Write *a manager*, *the manager* or *managers*.
```

## Quick checks

```quarry-quick
- id: english-grammar/people-and-things/speak-of-things-in-general/quick/meetings
  q: Why is there no article in *Meetings take time*?
  a: It speaks of meetings in general, and *meetings* is a plural.
  why: For certain meetings, write *the meetings*.
  cite: cambridge-articles
- id: english-grammar/people-and-things/speak-of-things-in-general/quick/countries
  q: Why does *the Netherlands* have *the* when *Spain* has none?
  a: '*Netherlands* is plural in form, and names of countries like that take *the*.'
  why: '*The Philippines* is another one.'
  cite: bc-definite
```
