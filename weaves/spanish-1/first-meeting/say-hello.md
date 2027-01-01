---
id: c0244227-9f1a-5928-9835-1b47176f71d0
slug: say-hello
title: Say hello at any time of day
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: spanish-1/first-meeting/say-hello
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
  - id: dle-hola
    publisher: Real Academia Española
    title: 'Diccionario de la lengua española: hola'
    url: https://dle.rae.es/hola
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: hola, sense 1
    accessed: "2026-12-31"
  - id: dle-noche
    publisher: Real Academia Española
    title: 'Diccionario de la lengua española: noche'
    url: https://dle.rae.es/noche
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: noche, the expression buenas noches
    accessed: "2026-12-31"
  - id: dle-tarde
    publisher: Real Academia Española
    title: 'Diccionario de la lengua española: tarde'
    url: https://dle.rae.es/tarde
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: tarde, sense 1a and buenas tardes
    accessed: "2026-12-31"
  - id: dpd-dia
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: día'
    url: https://www.rae.es/dpd/d%C3%ADa
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'día, point 2: buen día or buenos días'
    accessed: "2026-12-31"
  - id: dpd-h
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: h'
    url: https://www.rae.es/dpd/h
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: the letter h, point 2
    accessed: "2026-12-31"
  - id: fundeu-midday
    publisher: FundéuRAE
    title: 'Buenos días, buenas tardes: answer to a reader, 17 June 2010'
    url: https://www.fundeu.es/consulta/buenos-dias-buenas-tardes-2146/
    license: © FundéuRAE. Cited for facts, in our own words.
    section: 'Buenos días, buenas tardes: the whole answer'
    accessed: "2026-12-31"
  - id: gtg-genero
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Glosario de términos gramaticales: género'
    url: https://www.rae.es/gtg/g%C3%A9nero
    accessed: "2026-12-31"
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'género: nouns are masculine or feminine, an adjective takes the gender of its noun, and día is masculine'
  - id: ncl-allophones
    publisher: Newcastle University
    title: 'The Linguistics of Spanish: The allophonic rules of Spanish'
    url: https://www.staff.ncl.ac.uk/i.e.mackenzie/allophonr.htm
    accessed: "2026-12-31"
    license: © Ian Mackenzie. Cited for facts, in our own words.
    section: 'section 6, the semivowels: u before a vowel, as in fuego'
  - id: uw-spanish-vowels
    publisher: University of Washington
    title: 'I''m All Ears: The Spanish Vowels'
    url: https://uw.pressbooks.pub/jorgestextbook/chapter/chapter-2-the-spanish-vowels/
    accessed: "2026-12-31"
    license: CC BY-NC-ND 4.0. Cited for facts, in our own words.
    section: the letters a, e, i, o and u, each beside an English word with a sound close to it
---

# Say hello at any time of day

## In plain words

To greet anyone at any hour, say *Hola* [src:dle-hola]. To match the time of day, say *Buenos días* in the morning [src:dpd-dia], *Buenas tardes* in the afternoon [src:dle-tarde] and *Buenas noches* after dark [src:dle-noche]: *Buenos días* means “good morning”.

Spanish has five vowel sounds, one for each vowel letter [src:cervantes-spelling]. Keep each one short and steady: a close to the a of father, e close to the e of met, i close to the i of machine, o close to the first part of the o of more, u close to the u of rule [src:uw-spanish-vowels]. In *buenos* and *buenas* the u runs into the e, like the w of went [src:ncl-allophones]. The h of *hola* is written and never said [src:dpd-h].

*Buenas noches* is also what you say when you leave at night [src:cervantes-functions] or go to bed [src:dle-noche]. In Latin America you will also hear *Buen día* for good morning, most of all in the area of the Río de la Plata, the river mouth between Argentina and Uruguay [src:dpd-dia].

## The pattern

```quarry-pattern
slots:
- name: good
  say: Buenos
  gloss: good
- name: part of the day
  say: días
  gloss: days
note: '*Buenos* goes with *días*. *Buenas* goes with *tardes* and with *noches*.'
sentence: spanish-1/first-meeting/say-hello/say/buenos-dias
```

## Sentences

```quarry-sentences
- id: spanish-1/first-meeting/say-hello/say/hola
  say: Hola.
  words:
  - w: Hola
    means: hello
  means: Hello.
- id: spanish-1/first-meeting/say-hello/say/buenos-dias
  say: Buenos días.
  words:
  - w: Buenos
    means: good
  - w: días
    means: days
  means: Good morning.
- id: spanish-1/first-meeting/say-hello/say/buenas-tardes
  say: Buenas tardes.
  words:
  - w: Buenas
    means: good
  - w: tardes
    means: afternoons
  means: Good afternoon.
- id: spanish-1/first-meeting/say-hello/say/buenas-noches
  say: Buenas noches.
  words:
  - w: Buenas
    means: good
  - w: noches
    means: nights
  means: Good evening.
  note: Also good night, when you leave or go to bed.
- id: spanish-1/first-meeting/say-hello/say/hola-buenos-dias
  say: Hola, buenos días.
  words:
  - w: Hola
    means: hello
  - w: buenos
    means: good
  - w: días
    means: days
  means: Hello, good morning.
- id: spanish-1/first-meeting/say-hello/say/hola-buenas-tardes
  say: Hola, buenas tardes.
  words:
  - w: Hola
    means: hello
  - w: buenas
    means: good
  - w: tardes
    means: afternoons
  means: Hello, good afternoon.
```

## Why it works

Spanish wishes the other person good days, in the plural, where English wishes one good morning. *Hola* is the familiar greeting [src:dle-hola]. You can put it in front of the greeting for the time of day, as in *Hola, buenos días* [src:cervantes-spelling]. The greeting for the time of day is also a polite way to begin, for example before you ask a stranger a question [src:dle-tarde] [src:dle-noche]. *Días* takes *buenos*, and *tardes* and *noches* take *buenas*, because Spanish nouns come in two kinds, called masculine and feminine, and a word such as “good” takes the form that matches its noun [src:gtg-genero]. The unit on family explains the two kinds. For now, learn each greeting as one block.

## The rule

Say *hola* at any hour [src:dle-hola]. Say *buenos días* until about midday, *buenas tardes* from then until dark, and *buenas noches* after dark [src:dle-tarde]. The change at midday is not strict. It depends on the custom of the place and the person [src:fundeu-midday]. *Buenas noches* is a hello and also a goodbye [src:cervantes-functions].

## Worked example

```quarry-example
id: spanish-1/first-meeting/say-hello/example/greet-a-neighbor-at-three-in-the-afternoon
title: Greet a neighbor at three in the afternoon
q: It is 3:00 in the afternoon and you pass a neighbor on the stairs. What do you say?
steps:
- do: 'Find the part of the day: 3:00 is after midday and before dark.'
  because: The greeting follows the part of the day.
- do: Pick *tardes*.
  because: '*Buenas tardes* covers the hours from about midday until dark. At three it is the usual greeting.'
- do: 'Put *buenas* in front: *Buenas tardes*.'
  because: '*Tardes* takes *buenas*, as *noches* does. Of the three, *días* is the one with *buenos*.'
- do: 'Add *Hola* first, since you know the person: *Hola, buenas tardes*.'
  because: '*Hola* is friendly, and you can say the two greetings together.'
a: '*Hola, buenas tardes*.'
```

## The trap

Wrong: *Buenas días*. Right: *Buenos días*. English has one word, “good”, so learners carry *buenas* over from *tardes* and *noches*. *Días* is the odd one: it ends in as and still takes *buenos*, because *día*, “day”, is masculine [src:gtg-genero]. To notice it, say *buenos días* as one block until it sounds wrong any other way.

## Practice

```quarry-practice
- id: spanish-1/first-meeting/say-hello/practice/morning
  kind: pick
  q: It is 8:00 in the morning. Which greeting fits?
  options:
  - Buenos días.
  - Buenas tardes.
  - Buenas noches.
  a: Buenos días.
  target: true
  why: '*Buenos días* is the greeting for the morning.'
- id: spanish-1/first-meeting/say-hello/practice/night
  kind: pick
  q: It is 10:00 at night and you arrive at a friend's home. Which greeting fits?
  options:
  - Buenos días.
  - Buenas tardes.
  - Buenas noches.
  a: Buenas noches.
  target: true
  why: After dark the greeting is *buenas noches*.
- id: spanish-1/first-meeting/say-hello/practice/buenos-or-buenas
  kind: pick
  q: Which word goes in front of *días*?
  options:
  - Buenos
  - Buenas
  a: Buenos
  target: true
  why: '*Días* takes *buenos*. *Tardes* and *noches* take *buenas*.'
- id: spanish-1/first-meeting/say-hello/practice/silent-h
  kind: pick
  q: How is the h of *hola* said?
  options:
  - Like the h of hello.
  - It is not said.
  a: It is not said.
  why: The h is silent here, as in nearly all Spanish words. *Hola* starts with the sound o.
- id: spanish-1/first-meeting/say-hello/practice/order-hola-buenos-dias
  kind: order
  q: 'Put the words in order: hello, good morning.'
  tiles:
  - días.
  - Hola,
  - buenos
  a: Hola, buenos días.
  why: '*Hola* comes first, then the greeting for the time of day.'
- id: spanish-1/first-meeting/say-hello/practice/type-afternoon
  kind: type
  q: It is 4:00 in the afternoon. Write the two-word greeting of this lesson that names the time of day.
  a: Buenas tardes.
  target: true
  why: Four in the afternoon falls between midday and dark, so the greeting is *buenas tardes*.
- id: spanish-1/first-meeting/say-hello/practice/hear-buenas-noches
  kind: hear
  q: Write what you hear.
  sentence: spanish-1/first-meeting/say-hello/say/buenas-noches
  why: Two words. *Noches* ends in the letters es.
- id: spanish-1/first-meeting/say-hello/practice/say-hola-buenos-dias
  kind: say
  q: 'Say it aloud: hello, good morning.'
  sentence: spanish-1/first-meeting/say-hello/say/hola-buenos-dias
  why: Start *hola* with the vowel o, and press on the í of *días*.
- id: spanish-1/first-meeting/say-hello/practice/say-buenas-tardes
  kind: say
  q: 'Say it aloud: good afternoon.'
  sentence: spanish-1/first-meeting/say-hello/say/buenas-tardes
  why: Keep every a the same short, open sound.
```

## Flash cards

```quarry-flash
- id: spanish-1/first-meeting/say-hello/flash/hello
  q: hello
  a: hola
  target: a
- id: spanish-1/first-meeting/say-hello/flash/buenos-dias
  q: buenos días
  a: good morning
  target: q
- id: spanish-1/first-meeting/say-hello/flash/good-afternoon
  q: good afternoon
  a: buenas tardes
  target: a
- id: spanish-1/first-meeting/say-hello/flash/buenas-noches
  q: buenas noches
  a: good evening, and good night
  target: q
- id: spanish-1/first-meeting/say-hello/flash/silent-letter
  q: Which letter of *hola* has no sound?
  a: The h.
- id: spanish-1/first-meeting/say-hello/flash/buen-dia
  q: '*buen día*'
  a: good morning, heard in Latin America, most of all in the area of the Río de la Plata
```

## Quick checks

```quarry-quick
- id: spanish-1/first-meeting/say-hello/quick/any-hour
  q: Which greeting works at any hour?
  a: '*Hola*.'
  why: It is the general, familiar greeting and names no part of the day. [src:dle-hola]
  cite: dle-hola
- id: spanish-1/first-meeting/say-hello/quick/tardes-hours
  q: About when does *buenas tardes* begin and end?
  a: It begins about midday and ends about dark.
  why: '*Tarde* is the part of the day between midday and nightfall. [src:dle-tarde]'
  cite: dle-tarde
- id: spanish-1/first-meeting/say-hello/quick/noches-goodbye
  q: You leave a dinner at 11:00 at night. Can you say *buenas noches*?
  a: Yes.
  why: '*Buenas noches* is said to take leave at night as well as to greet. [src:cervantes-functions]'
  cite: cervantes-functions
```
