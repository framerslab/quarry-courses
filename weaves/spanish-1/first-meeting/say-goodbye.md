---
id: "3d1467a0-eb2b-543c-ae0f-7c215c8795b6"
slug: say-goodbye
title: Say goodbye
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: spanish-1/first-meeting/say-goodbye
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
    section: "5.1 to 5.5, 5.12, 5.13 and 5.21: greeting, answering a greeting, introducing, answering an introduction, thanking, taking leave"
    accessed: "2026-12-31"
  - id: cervantes-spelling
    publisher: Instituto Cervantes
    title: 'Plan curricular del Instituto Cervantes: Ortografía, inventario A1-A2'
    url: https://cvc.cervantes.es/ensenanza/biblioteca_ele/plan_curricular/niveles/04_ortografia_inventario_a1-a2.htm
    license: © Instituto Cervantes. All rights reserved. Cited for facts, in our own words.
    section: "1.1 b and v, one sound; 1.2 vowels; 1.3.4 the letter h; 1.3.5 the letter y; 1.3.6 the letter ñ; 2.1 and 2.2 written accents; 3.2 comma; 3.6 question and exclamation marks"
    accessed: "2026-12-31"
  - id: dle-chao
    publisher: Real Academia Española
    title: 'Diccionario de la lengua española: chao'
    url: https://dle.rae.es/chao
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: chao, sense 1 and its related words
    accessed: "2026-12-31"
  - id: dle-chau
    publisher: Real Academia Española
    title: 'Diccionario de la lengua española: chau'
    url: https://dle.rae.es/chau
    accessed: "2026-12-31"
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: chau, sense 1, with the countries where it is said
  - id: dle-luego
    publisher: Real Academia Española
    title: 'Diccionario de la lengua española: luego'
    url: https://dle.rae.es/luego
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: luego, the expression hasta luego
    accessed: "2026-12-31"
  - id: dle-ver
    publisher: Real Academia Española
    title: 'Diccionario de la lengua española: ver'
    url: https://dle.rae.es/ver
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: ver, the expression nos vemos
    accessed: "2026-12-31"
  - id: dpd-tilde
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: tilde'
    url: https://www.rae.es/dpd/tilde
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: "1.2 general rules; 2.1.3 where the accent goes in a diphthong; 2.3.2 two vowels in separate syllables, as in días; 3 the accent that tells words apart"
    accessed: "2026-12-31"
  - id: uw-b-and-v
    publisher: University of Washington
    title: 'I''m All Ears: Occlusive Consonants: B, D, G'
    url: https://uw.pressbooks.pub/jorgestextbook/chapter/3-2-more-occlusive-consonants/
    accessed: "2026-12-31"
    license: CC BY-NC-ND 4.0. Cited for facts, in our own words.
    section: 'part II, the letters b and v: where the sound is full and where it is soft, inside a phrase too'
  - id: uw-enye
    publisher: University of Washington
    title: 'I''m All Ears: The letters “N” and “Ñ”'
    url: https://uw.pressbooks.pub/jorgestextbook/chapter/the-letter-n/
    accessed: "2026-12-31"
    license: CC BY-NC-ND 4.0. Cited for facts, in our own words.
    section: the sound of ñ beside English words
---

# Say goodbye

## In plain words

To say goodbye, say *Adiós* [src:cervantes-functions]. When you expect to see the person again, say *Hasta luego*, “see you later” [src:dle-luego], or *Hasta mañana*, “see you tomorrow” [src:cervantes-functions].

*Chao* is an informal goodbye [src:dle-chao]. In Argentina, Uruguay, Peru and several other countries people also say and write *chau* [src:dle-chau]. *Nos vemos*, word for word “we see each other”, is the friendly “see you” [src:dle-ver].

The ñ of *mañana* is a letter of its own [src:cervantes-spelling], close to the ny of canyon [src:uw-enye]. V and b share one sound in Spanish [src:cervantes-spelling]. At the start of a sentence or after n or m, it is close to the b of boy [src:uw-b-and-v]. In most other places, as in *nos vemos*, it is softer, and the lips come close without quite meeting [src:uw-b-and-v].

## The pattern

```quarry-pattern
slots:
- name: until
  say: Hasta
  gloss: until
- name: when
  say: mañana
  gloss: tomorrow
note: '*Hasta* and a word for a later time make a goodbye: *hasta luego*, *hasta mañana*.'
sentence: spanish-1/first-meeting/say-goodbye/say/hasta-manana
```

## Sentences

```quarry-sentences
- id: spanish-1/first-meeting/say-goodbye/say/adios
  say: Adiós.
  words:
  - w: Adiós
    means: goodbye
  means: Goodbye.
- id: spanish-1/first-meeting/say-goodbye/say/hasta-luego
  say: Hasta luego.
  words:
  - w: Hasta
    means: until
  - w: luego
    means: later
  means: See you later.
- id: spanish-1/first-meeting/say-goodbye/say/hasta-manana
  say: Hasta mañana.
  words:
  - w: Hasta
    means: until
  - w: mañana
    means: tomorrow
  means: See you tomorrow.
- id: spanish-1/first-meeting/say-goodbye/say/chao
  say: Chao.
  words:
  - w: Chao
    means: bye
  means: Bye.
- id: spanish-1/first-meeting/say-goodbye/say/nos-vemos
  say: Nos vemos.
  words:
  - w: Nos
    means: each other
  - w: vemos
    means: we see
  means: See you.
- id: spanish-1/first-meeting/say-goodbye/say/hasta-manana-ana
  say: Hasta mañana, Ana.
  words:
  - w: Hasta
    means: until
  - w: mañana
    means: tomorrow
  - w: Ana
    means: Ana
  means: See you tomorrow, Ana.
- id: spanish-1/first-meeting/say-goodbye/say/adios-buenas-noches
  say: Adiós, buenas noches.
  words:
  - w: Adiós
    means: goodbye
  - w: buenas
    means: good
  - w: noches
    means: nights
  means: Goodbye, good night.
- id: spanish-1/first-meeting/say-goodbye/say/chao-nos-vemos
  say: Chao, nos vemos.
  words:
  - w: Chao
    means: bye
  - w: nos
    means: each other
  - w: vemos
    means: we see
  means: Bye, see you.
- id: spanish-1/first-meeting/say-goodbye/say/gracias-hasta-luego
  say: Gracias. Hasta luego.
  words:
  - w: Gracias
    means: thanks
  - w: Hasta
    means: until
  - w: luego
    means: later
  means: Thanks. See you later.
```

## Why it works

*Hasta* means “until”, so *hasta mañana* is “until tomorrow”: the goodbye names the next meeting. *Hasta luego* is also a plain way to take leave [src:dle-luego], so people say it even when no later meeting is set. *Adiós* is stressed on its last syllable and ends in s, so it is written with an accent, and the accent sits on the o [src:dpd-tilde].

## The rule

Say *adiós* to end a meeting [src:cervantes-functions]. Say *hasta luego* for “see you later”, or as a plain goodbye [src:dle-luego]. Say *hasta mañana* when you will meet tomorrow [src:cervantes-functions]. *Chao* is informal [src:dle-chao]. *Nos vemos* means “see you” [src:dle-ver]. At night, *buenas noches* also says goodbye [src:cervantes-functions].

## Dialogue

```quarry-dialogue
title: Leaving the office in the evening
lines:
- who: Elena
  say: Adiós, Diego. Hasta mañana.
  words:
  - w: Adiós
    means: goodbye
  - w: Diego
    means: Diego
  - w: Hasta
    means: until
  - w: mañana
    means: tomorrow
  means: Goodbye, Diego. See you tomorrow.
- who: Diego
  say: Hasta mañana, Elena. Buenas noches.
  words:
  - w: Hasta
    means: until
  - w: mañana
    means: tomorrow
  - w: Elena
    means: Elena
  - w: Buenas
    means: good
  - w: noches
    means: nights
  means: See you tomorrow, Elena. Good night.
- who: Elena
  say: Chao, Marco.
  words:
  - w: Chao
    means: bye
  - w: Marco
    means: Marco
  means: Bye, Marco.
- who: Marco
  say: Chao, nos vemos.
  words:
  - w: Chao
    means: bye
  - w: nos
    means: each other
  - w: vemos
    means: we see
  means: Bye, see you.
```

## Worked example

```quarry-example
id: spanish-1/first-meeting/say-goodbye/example/choose-a-goodbye-for-a-friday-evening
title: Choose a goodbye for a Friday evening
q: It is Friday evening. You leave a friend, and you will not see them tomorrow. What do you say?
steps:
- do: Rule out *hasta mañana*.
  because: It names tomorrow, and tomorrow you will not meet.
- do: Rule out a bare *adiós* if it feels too final for a friend.
  because: '*Adiós* closes the meeting and names no next one.'
- do: Pick *hasta luego*.
  because: It is a plain goodbye that leaves the next meeting open.
- do: With a close friend, *chao* or *nos vemos* fits as well.
  because: Both are common ways to say goodbye to a friend.
a: '*Hasta luego*.'
```

## The trap

Wrong: *Hasta manana*. Right: *Hasta mañana*. An English keyboard has no ñ, so the mark gets dropped. N and ñ are two different letters [src:cervantes-spelling], and a Spanish reader sees a spelling mistake. To notice it, check every word where you hear the ny sound. On a phone, hold the n key to find ñ.

## Reminders

```quarry-remind
- skill: Say hello at any time of day
  text: '*Buenas noches*, the greeting after dark, is also a goodbye at night.'
```

## Practice

```quarry-practice
- id: spanish-1/first-meeting/say-goodbye/practice/see-tomorrow
  kind: pick
  q: You will see a coworker tomorrow. Which goodbye names that?
  options:
  - Hasta mañana.
  - Adiós.
  - Hola.
  a: Hasta mañana.
  target: true
  why: '*Mañana* is “tomorrow”, and *hasta* is “until”.'
- id: spanish-1/first-meeting/say-goodbye/practice/informal
  kind: pick
  q: Which goodbye is informal, for friends?
  options:
  - Chao.
  - Buenos días.
  - Mucho gusto.
  a: Chao.
  target: true
  why: '*Chao* is colloquial.'
- id: spanish-1/first-meeting/say-goodbye/practice/spelled-right
  kind: pick
  q: Which is spelled correctly?
  options:
  - Hasta mañana.
  - Hasta manana.
  a: Hasta mañana.
  why: '*Mañana* is written with ñ.'
  target: true
- id: spanish-1/first-meeting/say-goodbye/practice/goodbye-at-night
  kind: pick
  q: You leave a friend late on Friday night, and you will meet again on Monday. Which goodbye fits?
  options:
  - Buenas noches.
  - Hasta mañana.
  - Buenos días.
  a: Buenas noches.
  target: true
  why: '*Buenas noches* says goodbye at night. *Hasta mañana* says that you will meet tomorrow.'
- id: spanish-1/first-meeting/say-goodbye/practice/order-hasta-manana-ana
  kind: order
  q: 'Put the words in order: see you tomorrow, Ana.'
  tiles:
  - mañana,
  - Hasta
  - Ana.
  a: Hasta mañana, Ana.
  why: '*Hasta*, then the time word, then the name.'
- id: spanish-1/first-meeting/say-goodbye/practice/order-chao-nos-vemos
  kind: order
  q: 'Put the words in order: bye, see you.'
  tiles:
  - vemos.
  - Chao,
  - nos
  a: Chao, nos vemos.
  why: '*Nos* comes before *vemos*.'
- id: spanish-1/first-meeting/say-goodbye/practice/type-hasta-luego
  kind: type
  q: 'Write the two-word goodbye: See you later. Use *hasta* and the word for “later” of this lesson.'
  a: Hasta luego.
  target: true
  why: '*Hasta* and *luego*, “later”.'
- id: spanish-1/first-meeting/say-goodbye/practice/type-adios
  kind: type
  q: 'Write: Goodbye. One word, with its accent.'
  a: Adiós.
  target: true
  why: The accent sits on the o.
- id: spanish-1/first-meeting/say-goodbye/practice/hear-adios-buenas-noches
  kind: hear
  q: Write what you hear.
  sentence: spanish-1/first-meeting/say-goodbye/say/adios-buenas-noches
  why: Three words and one accent.
- id: spanish-1/first-meeting/say-goodbye/practice/say-hasta-luego
  kind: say
  q: 'Say it aloud, with the word *luego*: see you later.'
  sentence: spanish-1/first-meeting/say-goodbye/say/hasta-luego
  why: 'The h of *hasta* is silent. *Luego* has two syllables: *lue* and *go*.'
```

## Flash cards

```quarry-flash
- id: spanish-1/first-meeting/say-goodbye/flash/goodbye
  q: goodbye
  a: adiós
  target: a
- id: spanish-1/first-meeting/say-goodbye/flash/hasta-luego
  q: hasta luego
  a: see you later
  target: q
- id: spanish-1/first-meeting/say-goodbye/flash/see-you-tomorrow
  q: see you tomorrow
  a: hasta mañana
  target: a
- id: spanish-1/first-meeting/say-goodbye/flash/chao
  q: chao
  a: bye, informal
  target: q
- id: spanish-1/first-meeting/say-goodbye/flash/see-you
  q: see you, among friends
  a: nos vemos
  target: a
- id: spanish-1/first-meeting/say-goodbye/flash/hasta
  q: hasta
  a: until
  target: q
- id: spanish-1/first-meeting/say-goodbye/flash/tomorrow
  q: tomorrow
  a: mañana
  target: a
```

## Quick checks

```quarry-quick
- id: spanish-1/first-meeting/say-goodbye/quick/hasta
  q: What does *hasta* do in a goodbye?
  a: 'It means “until”, and a time word follows it: *luego* or *mañana*.'
  why: 'Some goodbyes are built with *hasta* and a time: *hasta mañana*, *hasta luego*. [src:cervantes-functions]'
  cite: cervantes-functions
- id: spanish-1/first-meeting/say-goodbye/quick/chao-register
  q: Is *chao* formal or informal?
  a: Informal.
  why: The dictionary marks it as colloquial. [src:dle-chao]
  cite: dle-chao
- id: spanish-1/first-meeting/say-goodbye/quick/accent-adios
  q: Where does the accent of *adiós* go, and why is it written?
  a: On the o. The word is stressed on its last syllable and ends in s.
  why: A word of two syllables or more that is stressed on the last one takes a written accent when it ends in a vowel, or in n or s after a vowel. Where io is one syllable, as here, the accent goes on the o. [src:dpd-tilde]
  cite: dpd-tilde
```
