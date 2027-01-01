---
id: "47a32b05-d082-5b01-9aea-131164defda7"
slug: where-you-are-from
title: Say where you are from
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: spanish-1/about-you/where-you-are-from
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: cervantes-functions
    publisher: Instituto Cervantes
    title: 'Plan curricular del Instituto Cervantes: Funciones, inventario A1-A2'
    url: https://cvc.cervantes.es/ensenanza/biblioteca_ele/plan_curricular/niveles/05_funciones_inventario_a1-a2.htm
    license: © Instituto Cervantes. All rights reserved. Cited for facts, in our own words.
    section: "1.2 and 1.3: asking for and giving information on origin, work and languages; 2.10 disagreeing; 5.2 answering a greeting; 5.3 addressing someone; 5.4 introducing oneself"
    accessed: "2027-01-01"
  - id: cervantes-grammar
    publisher: Instituto Cervantes
    title: 'Plan curricular del Instituto Cervantes: Gramática, inventario A1-A2'
    url: https://cvc.cervantes.es/ensenanza/biblioteca_ele/plan_curricular/niveles/02_gramatica_inventario_a1-a2.htm
    license: © Instituto Cervantes. All rights reserved. Cited for facts, in our own words.
    section: "2.2 the gender of the adjective; 12.1 ser for origin, nationality and work; 13.3 questions, and statements with de; 14.1 and 14.3 y, e and pero"
    accessed: "2027-01-01"
  - id: cervantes-spelling
    publisher: Instituto Cervantes
    title: 'Plan curricular del Instituto Cervantes: Ortografía, inventario A1-A2'
    url: https://cvc.cervantes.es/ensenanza/biblioteca_ele/plan_curricular/niveles/04_ortografia_inventario_a1-a2.htm
    license: © Instituto Cervantes. All rights reserved. Cited for facts, in our own words.
    section: "1.3.9 the letter x in México; 1.5 small letters; 2.1 the accent of question words"
    accessed: "2027-01-01"
  - id: dpd-el
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: el'
    url: https://www.rae.es/dpd/el
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'el, point 6: names of countries with and without the article'
    accessed: "2027-01-01"
  - id: dpd-j
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: j'
    url: https://www.rae.es/dpd/j
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'the letter j, point 2: where the sound is rough and where it is a breath'
    accessed: "2027-01-01"
  - id: dpd-mexico
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: México'
    url: https://www.rae.es/dpd/M%C3%A9xico
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'México, point 1: the spelling and the sound'
    accessed: "2027-01-01"
  - id: mhcc-alphabet
    publisher: Mt. Hood Community College
    title: 'First Year Spanish 1: El alfabeto'
    url: https://mhcc.pressbooks.pub/spa101/chapter/el-alfabeto/
    license: CC BY 4.0, Paul Eckhardt. Cited for facts, in our own words.
    section: 'consonants: the letters j and x beside the English h'
    accessed: "2027-01-01"
  - id: mhcc-questions
    publisher: Mt. Hood Community College
    title: 'First Year Spanish 1: Asking questions'
    url: https://mhcc.pressbooks.pub/spa101/chapter/asking-questions/
    license: CC BY 4.0, Paul Eckhardt. Cited for facts, in our own words.
    section: questions by the voice, no said twice in an answer, and the question words
    accessed: "2027-01-01"
  - id: mhcc-ser
    publisher: Mt. Hood Community College
    title: 'First Year Spanish 1: The verb SER: to be'
    url: https://mhcc.pressbooks.pub/spa101/chapter/the-verb-ser-to-be/
    license: CC BY 4.0, Paul Eckhardt. Cited for facts, in our own words.
    section: the forms of ser, and examples of origin
    accessed: "2027-01-01"
---

# Say where you are from

## In plain words

To say where you are from, say *Soy de* and the place [src:cervantes-grammar]. *Soy de Colombia* means “I am from Colombia”. *De* is “from”.

To ask a friend, say *¿De dónde eres?* [src:cervantes-functions] To ask politely, say *¿De dónde es usted?* Both mean “where are you from?” and both begin, word for word, with “from where”. *Eres* goes with *tú*, and *es* goes with *usted* [src:mhcc-ser].

*México* is written with an x, and the x has the sound of the Spanish j [src:dpd-mexico]. That sound is close to the h of hat [src:mhcc-alphabet]. In much of Latin America it is a soft breath. In the center and north of Spain, and in some regions of the Americas, it is rougher and made at the back of the mouth [src:dpd-j].

## The pattern

```quarry-pattern
slots:
- name: I am
  say: Soy
  gloss: I am
- name: from
  say: de
  gloss: from
- name: place
  say: Colombia
  gloss: Colombia
note: In the third place goes a country, a city or a town.
sentence: spanish-1/about-you/where-you-are-from/say/soy-de-colombia
```

## Sentences

```quarry-sentences
- id: spanish-1/about-you/where-you-are-from/say/soy-de-colombia
  say: Soy de Colombia.
  words:
  - w: Soy
    means: I am
  - w: de
    means: from
  - w: Colombia
    means: Colombia
  means: I am from Colombia.
- id: spanish-1/about-you/where-you-are-from/say/de-donde-eres
  say: ¿De dónde eres?
  words:
  - w: De
    means: from
  - w: dónde
    means: where
  - w: eres
    means: you are
  means: Where are you from?
  note: To a friend, or to anyone you call *tú*.
- id: spanish-1/about-you/where-you-are-from/say/soy-de-mexico-y-tu
  say: Soy de México. ¿Y tú?
  words:
  - w: Soy
    means: I am
  - w: de
    means: from
  - w: México
    means: Mexico
  - w: "Y"
    means: and
  - w: tú
    means: you
  means: I am from Mexico. And you?
- id: spanish-1/about-you/where-you-are-from/say/de-donde-es-usted
  say: ¿De dónde es usted?
  words:
  - w: De
    means: from
  - w: dónde
    means: where
  - w: es
    means: are
  - w: usted
    means: you
  means: Where are you from?
  note: To one person, politely.
- id: spanish-1/about-you/where-you-are-from/say/soy-de-peru-y-usted
  say: Soy de Perú. ¿Y usted?
  words:
  - w: Soy
    means: I am
  - w: de
    means: from
  - w: Perú
    means: Peru
  - w: "Y"
    means: and
  - w: usted
    means: you
  means: I am from Peru. And you?
- id: spanish-1/about-you/where-you-are-from/say/soy-de-estados-unidos
  say: Soy de Estados Unidos.
  words:
  - w: Soy
    means: I am
  - w: de
    means: from
  - w: Estados
    means: States
  - w: Unidos
    means: United
  means: I am from the United States.
- id: spanish-1/about-you/where-you-are-from/say/me-llamo-sara-soy-de-canada
  say: Me llamo Sara. Soy de Canadá.
  words:
  - w: Me
    means: myself
  - w: llamo
    means: I call
  - w: Sara
    means: Sara
  - w: Soy
    means: I am
  - w: de
    means: from
  - w: Canadá
    means: Canada
  means: My name is Sara. I am from Canada.
- id: spanish-1/about-you/where-you-are-from/say/hola-soy-carmen-soy-de-espana
  say: Hola, soy Carmen. Soy de España.
  words:
  - w: Hola
    means: hello
  - w: soy
    means: I am
  - w: Carmen
    means: Carmen
  - w: Soy
    means: I am
  - w: de
    means: from
  - w: España
    means: Spain
  means: Hi, I am Carmen. I am from Spain.
```

## Why it works

*Soy*, *eres* and *es* are three forms of one verb, *ser*, “to be” [src:mhcc-ser]. Spanish uses *ser* to say who you are and where you come from, and also for your nationality and your work [src:cervantes-grammar]. English sends its “from” to the end of the question. Spanish keeps *de* beside the word it belongs to, *dónde*, “where”, so the two stay together. *Es* ends in s and still goes with *usted*, so learn *eres* and *es* as a pair.

With some countries you will also hear a word for “the”, as in *los Estados Unidos* or *el Perú*. Both ways are right, and today the word is left out more and more [src:dpd-el].

## The rule

Say *Soy de* and the place [src:cervantes-grammar]. Ask *¿De dónde eres?* with *tú* and *¿De dónde es usted?* with *usted* [src:mhcc-ser]. Put *de* right in front of *dónde* [src:mhcc-questions]. Write *dónde* with its accent when it asks [src:cervantes-spelling].

## Table

```quarry-table
caption: Three forms of *ser*, “to be”
head:
- Who
- The verb
- An example
rows:
- - I
  - soy
  - Soy de Perú.
- - you, with *tú*
  - eres
  - ¿De dónde eres?
- - you, with *usted*
  - es
  - ¿De dónde es usted?
target:
- 1
- 2
```

## Dialogue

```quarry-dialogue
title: Two people at a language exchange
lines:
- who: Diego
  say: Hola, soy Diego. ¿Cómo te llamas?
  words:
  - w: Hola
    means: hello
  - w: soy
    means: I am
  - w: Diego
    means: Diego
  - w: Cómo
    means: how
  - w: te
    means: yourself
  - w: llamas
    means: you call
  means: Hi, I am Diego. What is your name?
- who: Sara
  say: Me llamo Sara. Mucho gusto.
  words:
  - w: Me
    means: myself
  - w: llamo
    means: I call
  - w: Sara
    means: Sara
  - w: Mucho
    means: much
  - w: gusto
    means: pleasure
  means: My name is Sara. Nice to meet you.
- who: Diego
  say: Igualmente. ¿De dónde eres, Sara?
  words:
  - w: Igualmente
    means: likewise
  - w: De
    means: from
  - w: dónde
    means: where
  - w: eres
    means: you are
  - w: Sara
    means: Sara
  means: Likewise. Where are you from, Sara?
- who: Sara
  say: Soy de Canadá. ¿Y tú?
  words:
  - w: Soy
    means: I am
  - w: de
    means: from
  - w: Canadá
    means: Canada
  - w: "Y"
    means: and
  - w: tú
    means: you
  means: I am from Canada. And you?
- who: Diego
  say: Soy de Colombia.
  words:
  - w: Soy
    means: I am
  - w: de
    means: from
  - w: Colombia
    means: Colombia
  means: I am from Colombia.
```

## Worked example

```quarry-example
id: spanish-1/about-you/where-you-are-from/example/answer-an-older-guest
title: Answer an older guest
q: 'An older guest asks you: *¿De dónde es usted?* You are from Canada. Answer, and ask the same politely.'
steps:
- do: 'Hear the verb: *es*, with *usted*.'
  because: The guest speaks to you politely.
- do: Answer about yourself with *Soy*.
  because: The question has *es*, “you are”. The answer needs “I am”.
- do: 'Add *de* and the country: *Soy de Canadá*.'
  because: '*De* says “from”, in the answer as in the question.'
- do: Ask back with *¿Y usted?*
  because: The guest chose the polite form, so you return it.
a: '*Soy de Canadá. ¿Y usted?*'
```

## The trap

Wrong: *¿Dónde eres de?* Right: *¿De dónde eres?* English ends its question with “from”, so learners leave *de* for the end. In Spanish *de* never closes this question. It stands right in front of *dónde* [src:mhcc-questions], also when other words come first, as in *Y tú, ¿de dónde eres?* To notice the mistake, look at the word before *dónde*: it has to be *de*.

## Reminders

```quarry-remind
- skill: Say your name
  text: 'You know *Soy* with a name: *Soy Ana*. Here *Soy* takes *de* and a place.'
- skill: Speak politely with usted
  text: '*Eres* goes with *tú* and *es* goes with *usted*, as *estás* and *está* do.'
```

## Practice

```quarry-practice
- id: spanish-1/about-you/where-you-are-from/practice/answer-de-donde
  kind: pick
  q: 'Someone asks: *¿De dónde eres?* Which answer fits?'
  options:
  - Me llamo Ana.
  - Soy de Perú.
  - Muy bien, gracias.
  a: Soy de Perú.
  target: true
  why: The question asks for a place, and *de* brings one.
- id: spanish-1/about-you/where-you-are-from/practice/es-with-usted
  kind: pick
  q: '*¿De dónde* ... *usted?* Which word is missing?'
  options:
  - es
  - eres
  - soy
  a: es
  target: true
  why: '*Es* goes with *usted*. *Eres* goes with *tú*, and *soy* is “I am”.'
- id: spanish-1/about-you/where-you-are-from/practice/ask-lucia
  kind: pick
  q: You say *tú* to Lucía. Which question asks where she is from?
  options:
  - ¿De dónde es usted?
  - ¿Cómo estás?
  - ¿De dónde eres?
  a: ¿De dónde eres?
  target: true
  why: '*De dónde* asks for the place, and *eres* goes with *tú*.'
- id: spanish-1/about-you/where-you-are-from/practice/sound-of-x
  kind: pick
  q: How is the x of *México* said?
  options:
  - Like the x of taxi.
  - Close to the h of hat.
  a: Close to the h of hat.
  why: In *México* the x has the sound of the Spanish j.
- id: spanish-1/about-you/where-you-are-from/practice/order-de-donde-eres
  kind: order
  q: 'Put the words in order: where are you from?'
  tiles:
  - eres?
  - ¿De
  - dónde
  a: ¿De dónde eres?
  why: '*De* comes first, then *dónde*, then the verb.'
- id: spanish-1/about-you/where-you-are-from/practice/order-soy-de-mexico-y-tu
  kind: order
  q: 'Put the words in order: I am from Mexico. And you?'
  tiles:
  - tú?
  - de
  - ¿Y
  - Soy
  - México.
  a: Soy de México. ¿Y tú?
  why: The answer first, then the question back.
- id: spanish-1/about-you/where-you-are-from/practice/type-soy-de-espana
  kind: type
  q: 'Write in three words: I am from Spain. Start with *Soy*.'
  a: Soy de España.
  target: true
  why: '*Soy*, then *de*, then the country. *España* is written with ñ.'
- id: spanish-1/about-you/where-you-are-from/practice/type-de-donde-es-usted
  kind: type
  q: Ask a client where he is from, in four words. Use a form of *ser*, start with *De* and end with *usted*.
  a: ¿De dónde es usted?
  target: true
  why: '*Es* goes with *usted*, and *dónde* has its accent.'
- id: spanish-1/about-you/where-you-are-from/practice/hear-me-llamo-sara
  kind: hear
  q: Write what you hear. It is two sentences, and the name in them is spelled *Sara*.
  sentence: spanish-1/about-you/where-you-are-from/say/me-llamo-sara-soy-de-canada
  why: A name, then a country. *Canadá* is pressed on its last a, and that a has the accent.
- id: spanish-1/about-you/where-you-are-from/practice/say-soy-de-colombia
  kind: say
  q: 'Say it aloud: I am from Colombia. Then say it once more with your own country.'
  sentence: spanish-1/about-you/where-you-are-from/say/soy-de-colombia
  why: Keep *soy de* together, as if it were one word.
```

## Flash cards

```quarry-flash
- id: spanish-1/about-you/where-you-are-from/flash/i-am-from-peru
  q: I am from Peru
  a: Soy de Perú
  target: a
- id: spanish-1/about-you/where-you-are-from/flash/de-donde-eres
  q: ¿De dónde eres?
  a: Where are you from? To a friend
  target: q
- id: spanish-1/about-you/where-you-are-from/flash/where-from-polite
  q: Where are you from? Four words, polite
  a: ¿De dónde es usted?
  target: a
- id: spanish-1/about-you/where-you-are-from/flash/donde
  q: dónde
  a: where, in a question
  target: q
- id: spanish-1/about-you/where-you-are-from/flash/united-states
  q: the United States, two words
  a: Estados Unidos
  target: a
- id: spanish-1/about-you/where-you-are-from/flash/x-of-mexico
  q: the sound of the x in *México*
  a: the Spanish j, close to the h of hat
```

## Quick checks

```quarry-quick
- id: spanish-1/about-you/where-you-are-from/quick/de-in-front
  q: Where does *de* stand in the question “where are you from?”
  a: Right in front of *dónde*.
  why: “Where from?” is *¿De dónde?* in Spanish. [src:mhcc-questions]
  cite: mhcc-questions
- id: spanish-1/about-you/where-you-are-from/quick/los-estados-unidos
  q: You hear someone say *Soy de los Estados Unidos*. Is that right too?
  a: Yes.
  why: The name of the country can stand with or without the word for “the”. [src:dpd-el]
  cite: dpd-el
- id: spanish-1/about-you/where-you-are-from/quick/one-verb
  q: '*Soy*, *eres* and *es* belong to one verb. What does that verb mean?'
  a: To be.
  why: They are the forms of *ser* for I, for *tú* and for *usted*. [src:mhcc-ser]
  cite: mhcc-ser
```
