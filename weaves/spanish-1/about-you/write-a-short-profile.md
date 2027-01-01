---
id: dc10f3ae-7f9d-5250-85b9-98732a35c46c
slug: write-a-short-profile
title: Write a short profile of yourself
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: spanish-1/about-you/write-a-short-profile
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: cervantes-grammar
    publisher: Instituto Cervantes
    title: 'Plan curricular del Instituto Cervantes: Gramática, inventario A1-A2'
    url: https://cvc.cervantes.es/ensenanza/biblioteca_ele/plan_curricular/niveles/02_gramatica_inventario_a1-a2.htm
    license: © Instituto Cervantes. All rights reserved. Cited for facts, in our own words.
    section: "2.2 the gender of the adjective; 12.1 ser for origin, nationality and work; 13.3 questions, and statements with de; 14.1 and 14.3 y, e and pero"
    accessed: "2027-01-01"
  - id: dle-pero
    publisher: Real Academia Española
    title: 'Diccionario de la lengua española: pero'
    url: https://dle.rae.es/pero
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: pero, the conjunction, sense 1a
    accessed: "2027-01-01"
  - id: dpd-coma
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: coma'
    url: https://www.rae.es/dpd/coma
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'coma, points 2.4.3, 2.4.4e and 2.4.6: the comma with y and with pero; 2.7: a comma that changes what a sentence says'
    accessed: "2027-01-01"
  - id: dpd-mayusculas
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: mayúsculas'
    url: https://www.rae.es/dpd/may%C3%BAsculas
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'mayúsculas, points 5.4.4 and 5.4.5: nationalities and languages take a small letter'
    accessed: "2027-01-01"
  - id: dpd-y
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: y'
    url: https://www.rae.es/dpd/y
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'the conjunction y, point 1: when it becomes e'
    accessed: "2027-01-01"
---

# Write a short profile of yourself

## In plain words

Your name, your place, your work and your languages make a short profile. Three or four sentences are enough. The first can join two facts with *y* [src:cervantes-grammar]: *Me llamo Elena y soy de Perú*. It means “my name is Elena and I am from Peru”.

To set one fact against another, use *pero*, “but” [src:dle-pero]. *Hablo español, pero no hablo francés* means “I speak Spanish, but I do not speak French”. Here *pero* opens a part with a verb of its own, and a comma stands before it [src:dpd-coma].

Before a word that begins with the sound i, *y* changes to *e* [src:dpd-y]. So “Spanish and English” is *español e inglés*. Turn the two around and *y* stays: *inglés y español*.

## The pattern

```quarry-pattern
slots:
- name: one fact
  say: Hablo español,
  gloss: I speak Spanish
- name: but
  say: pero
  gloss: but
- name: its limit
  say: no hablo francés
  gloss: I do not speak French
note: For two short facts that go together, such as a name and a country, put *y* in the middle, with no comma.
sentence: spanish-1/about-you/write-a-short-profile/say/hablo-espanol-pero-no-hablo-frances
```

## Sentences

```quarry-sentences
- id: spanish-1/about-you/write-a-short-profile/say/me-llamo-elena-y-soy-de-peru
  say: Me llamo Elena y soy de Perú.
  words:
  - w: Me
    means: myself
  - w: llamo
    means: I call
  - w: Elena
    means: Elena
  - w: "y"
    means: and
  - w: soy
    means: I am
  - w: de
    means: from
  - w: Perú
    means: Peru
  means: My name is Elena and I am from Peru.
- id: spanish-1/about-you/write-a-short-profile/say/soy-ingeniera-y-hablo-espanol
  say: Soy ingeniera y hablo español.
  words:
  - w: Soy
    means: I am
  - w: ingeniera
    means: engineer
  - w: "y"
    means: and
  - w: hablo
    means: I speak
  - w: español
    means: Spanish
  means: I am an engineer and I speak Spanish.
  note: A woman is speaking.
- id: spanish-1/about-you/write-a-short-profile/say/hablo-espanol-pero-no-hablo-frances
  say: Hablo español, pero no hablo francés.
  words:
  - w: Hablo
    means: I speak
  - w: español
    means: Spanish
  - w: pero
    means: but
  - w: "no"
    means: not
  - w: hablo
    means: I speak
  - w: francés
    means: French
  means: I speak Spanish, but I do not speak French.
- id: spanish-1/about-you/write-a-short-profile/say/hablo-espanol-e-ingles
  say: Hablo español e inglés.
  words:
  - w: Hablo
    means: I speak
  - w: español
    means: Spanish
  - w: e
    means: and
  - w: inglés
    means: English
  means: I speak Spanish and English.
  note: '*Y* becomes *e* before the sound i.'
- id: spanish-1/about-you/write-a-short-profile/say/no-hablo-frances-pero-hablo-un-poco-de-portugues
  say: No hablo francés, pero hablo un poco de portugués.
  words:
  - w: "No"
    means: not
  - w: hablo
    means: I speak
  - w: francés
    means: French
  - w: pero
    means: but
  - w: hablo
    means: I speak
  - w: un
    means: a
  - w: poco
    means: little
  - w: de
    means: of
  - w: portugués
    means: Portuguese
  means: I do not speak French, but I speak a little Portuguese.
- id: spanish-1/about-you/write-a-short-profile/say/me-llamo-tom-y-soy-estudiante
  say: Me llamo Tom y soy estudiante.
  words:
  - w: Me
    means: myself
  - w: llamo
    means: I call
  - w: Tom
    means: Tom
  - w: "y"
    means: and
  - w: soy
    means: I am
  - w: estudiante
    means: student
  means: My name is Tom and I am a student.
- id: spanish-1/about-you/write-a-short-profile/say/hablo-ingles-y-un-poco-de-espanol
  say: Hablo inglés y un poco de español.
  words:
  - w: Hablo
    means: I speak
  - w: inglés
    means: English
  - w: "y"
    means: and
  - w: un
    means: a
  - w: poco
    means: little
  - w: de
    means: of
  - w: español
    means: Spanish
  means: I speak English and a little Spanish.
```

## Why it works

*Y* is itself the sound i. In front of *inglés* the two would run into one, and Spanish has the form *e* for that place [src:dpd-y]. The sound decides, not the letter. *Y* stays in front of *hielo*, “ice”, because there the i glides into the next vowel [src:dpd-y].

*Y* and *pero* tell your reader different things. *Y* puts two facts side by side: *Hablo inglés y un poco de español*. *Pero* sets the second fact against the first [src:dle-pero]: *Hablo inglés, pero no hablo español*.

## The rule

Join two facts with *y* [src:cervantes-grammar], with no comma in sentences as short as these [src:dpd-coma]. Set one fact against another with *pero* [src:dle-pero], and write a comma before it when a new verb follows [src:dpd-coma]. Write *e* for *y* before a word such as *inglés*, which begins with the vowel sound i [src:dpd-y]. Names and countries have a capital. Nationalities and languages have a small letter [src:dpd-mayusculas].

## Table

```quarry-table
caption: Capital or small letter in a profile
head:
- What it is
- First letter
- An example
rows:
- - a name
  - capital
  - Elena
- - a country
  - capital
  - Perú
- - a nationality
  - small
  - peruana
- - a language
  - small
  - español
- - a job
  - small
  - ingeniera
target:
- 2
```

## Worked example

```quarry-example
id: spanish-1/about-you/write-a-short-profile/example/write-toms-profile
title: Write a profile for a language exchange site
q: 'Tom is a student from Canada. He speaks English and a little Spanish. He does not speak French. Write his profile in three sentences: name and country, work, languages.'
steps:
- do: 'Join the name and the country with *y*: *Me llamo Tom y soy de Canadá*.'
  because: Two facts that go together make one sentence.
- do: 'Give his work with no word for “a”: *Soy estudiante*.'
  because: '*Estudiante* is the same for a man and a woman.'
- do: 'Name what he speaks: *Hablo inglés y un poco de español*.'
  because: '*Y* stays, because *un* does not begin with the sound i.'
- do: 'Add the limit: a comma, *pero*, and *no* before the verb.'
  because: He speaks two languages, and French is not one of them.
- do: 'Check the capitals: *Tom* and *Canadá* have one inside the sentence.'
  because: '*Inglés*, *español* and *francés* are languages, and they take a small letter.'
a: '*Me llamo Tom y soy de Canadá. Soy estudiante. Hablo inglés y un poco de español, pero no hablo francés*.'
```

## The trap

Wrong: *Hablo español y inglés*. Right: *Hablo español e inglés*. English “and” never changes, so learners write *y* everywhere. To notice it, read the word after *y* aloud. If it begins with the vowel sound i, as *inglés* does, write *e* [src:dpd-y].

## Reminders

```quarry-remind
- skill: Say no and correct a mistake
  text: '*No* keeps its place after *pero*: *pero no hablo francés*.'
- skill: Say what languages you speak
  text: '*Hablo inglés y francés*: one verb for two languages, each with a small letter.'
- skill: Say what you do
  text: '*Soy ingeniera*, *soy estudiante*: the work, with no word for “a”.'
```

## Practice

```quarry-practice
- id: spanish-1/about-you/write-a-short-profile/practice/which-word-is-but
  kind: pick
  q: '*Hablo francés,* ... *no hablo inglés*. Which word means “but”?'
  options:
  - e
  - de
  - pero
  a: pero
  target: true
  why: '*Pero* sets the second fact against the first. *E* is “and” before the sound i, and *de* is “of” or “from”.'
- id: spanish-1/about-you/write-a-short-profile/practice/before-ingles
  kind: pick
  q: '*Hablo francés* ... *inglés*. Which word joins the two languages?'
  options:
  - e
  - "y"
  a: e
  target: true
  why: '*Inglés* begins with the sound i, so *y* becomes *e*.'
- id: spanish-1/about-you/write-a-short-profile/practice/before-espanol
  kind: pick
  q: '*Hablo inglés* ... *español*. Which word joins the two languages?'
  options:
  - e
  - "y"
  a: "y"
  target: true
  why: '*Español* begins with the sound e, and there *y* stays as it is.'
- id: spanish-1/about-you/write-a-short-profile/practice/profile-written-correctly
  kind: pick
  q: Which profile is written correctly?
  options:
  - Me llamo Ana y soy Colombiana. Hablo Español.
  - Me llamo ana y soy colombiana. Hablo español.
  - Me llamo Ana y soy colombiana. Hablo español.
  a: Me llamo Ana y soy colombiana. Hablo español.
  target: true
  why: The name has its capital. The nationality and the language have a small letter.
- id: spanish-1/about-you/write-a-short-profile/practice/order-hablo-frances-pero
  kind: order
  q: 'Put the pieces in order: I speak French, but I do not speak Portuguese.'
  tiles:
  - "no"
  - portugués.
  - pero
  - Hablo francés,
  - hablo
  a: Hablo francés, pero no hablo portugués.
  why: The comma stands before *pero*, and *no* stands right before the second verb.
- id: spanish-1/about-you/write-a-short-profile/practice/join-with-y
  kind: type
  q: 'Make one sentence of these two with *y*. Keep their order, and change no other word: *Me llamo Luis. Soy de Perú.*'
  a: Me llamo Luis y soy de Perú.
  target: true
  why: '*Soy* loses its capital, because it no longer opens a sentence.'
- id: spanish-1/about-you/write-a-short-profile/practice/type-espanol-e-ingles
  kind: type
  q: 'Write in four words: I speak Spanish and English. Start with *Hablo*, and name Spanish first, with the word *español*.'
  a: Hablo español e inglés.
  target: true
  why: Before *inglés* the word for “and” is *e*.
- id: spanish-1/about-you/write-a-short-profile/practice/mend-the-capitals
  kind: type
  q: 'Two words have a capital they should not have. Write the sentence correctly: *Soy Peruana y hablo Español.*'
  a: Soy peruana y hablo español.
  target: true
  why: Nationalities and languages take a small letter. *Soy* keeps its capital, because it opens the sentence.
  strict: true
- id: spanish-1/about-you/write-a-short-profile/practice/hear-me-llamo-elena-y-soy-de-peru
  kind: hear
  q: Write what you hear. It is one sentence, and the name in it is spelled *Elena*.
  sentence: spanish-1/about-you/write-a-short-profile/say/me-llamo-elena-y-soy-de-peru
  why: '*Y* joins the name and the country. Both have a capital.'
- id: spanish-1/about-you/write-a-short-profile/practice/say-hablo-espanol-pero
  kind: say
  q: 'Say it aloud: I speak Spanish, but I do not speak French. Then write a profile of your own in three or four sentences, and read it aloud.'
  sentence: spanish-1/about-you/write-a-short-profile/say/hablo-espanol-pero-no-hablo-frances
  why: Pause at the comma, then go on with *pero no hablo* in one breath.
```

## Flash cards

```quarry-flash
- id: spanish-1/about-you/write-a-short-profile/flash/but
  q: but
  a: pero
  target: a
- id: spanish-1/about-you/write-a-short-profile/flash/spanish-and-english
  q: Spanish and English, in this order
  a: español e inglés
  target: a
- id: spanish-1/about-you/write-a-short-profile/flash/english-and-spanish
  q: English and Spanish, in this order
  a: inglés y español
  target: a
- id: spanish-1/about-you/write-a-short-profile/flash/me-llamo-ana-y-soy-de-colombia
  q: Me llamo Ana y soy de Colombia
  a: My name is Ana and I am from Colombia
  target: q
- id: spanish-1/about-you/write-a-short-profile/flash/four-facts
  q: the four facts of a short profile
  a: name, place, work, languages
```

## Quick checks

```quarry-quick
- id: spanish-1/about-you/write-a-short-profile/quick/when-y-becomes-e
  q: Why does Spanish say *español e inglés*, with *e*, and not with *y*?
  a: Because *inglés* begins with the sound i.
  why: Between two words, *y* takes the form *e* before the vowel sound i. In front of *hielo*, “ice”, the i glides into the next vowel, and *y* stays. [src:dpd-y]
  cite: dpd-y
- id: spanish-1/about-you/write-a-short-profile/quick/comma-with-pero
  q: 'One comma is missing here: *Hablo español pero no hablo francés*. Where does it go?'
  a: Before *pero*.
  why: '*Pero* opens a second part with a verb of its own, and a comma is written in front of it. [src:dpd-coma]'
  cite: dpd-coma
- id: spanish-1/about-you/write-a-short-profile/quick/capitals-in-a-profile
  q: '*Perú*, *peruana*, *español*: which one has a capital inside a sentence?'
  a: '*Perú*.'
  why: The country has a capital. Words for nationalities and languages do not. [src:dpd-mayusculas]
  cite: dpd-mayusculas
```
