---
id: "9abe6c9c-01d4-5865-9c84-1dbf98cd99c1"
slug: meet-someone
title: Meet someone for the first time
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: spanish-1/first-meeting/meet-someone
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
  - id: dle-gusto
    publisher: Real Academia Española
    title: 'Diccionario de la lengua española: gusto'
    url: https://dle.rae.es/gusto
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: gusto, the expression mucho gusto
    accessed: "2026-12-31"
  - id: dle-igualmente
    publisher: Real Academia Española
    title: 'Diccionario de la lengua española: igualmente'
    url: https://dle.rae.es/igualmente
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: igualmente, sense 1b
    accessed: "2026-12-31"
  - id: dle-tambien
    publisher: Real Academia Española
    title: 'Diccionario de la lengua española: también'
    url: https://dle.rae.es/tambi%C3%A9n
    accessed: "2026-12-31"
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: también, sense 1
---

# Meet someone for the first time

## In plain words

A first meeting can run in this order: greeting, names, a word of pleasure, how are you, goodbye [src:cervantes-functions]. It can start like this: *Hola, buenas tardes. Me llamo Sofía. ¿Y tú?* That is “hi, good afternoon, my name is Sofía, and you?”

Every line here is one you have learned. The work of this lesson is to choose the next line quickly and to answer what the other person said.

## The pattern

```quarry-pattern
slots:
- name: greeting
  say: Hola,
  gloss: hello
- name: name
  say: me llamo Sofía.
  gloss: my name is Sofía
- name: question back
  say: ¿Y tú?
  gloss: and you
note: Greeting, then your name, then the question to the other person.
```

## Sentences

```quarry-sentences
- id: spanish-1/first-meeting/meet-someone/say/hola-buenas-tardes-me-llamo-sofia-y-tu
  say: Hola, buenas tardes. Me llamo Sofía. ¿Y tú?
  words:
  - w: Hola
    means: hello
  - w: buenas
    means: good
  - w: tardes
    means: afternoons
  - w: Me
    means: myself
  - w: llamo
    means: I call
  - w: Sofía
    means: Sofía
  - w: "Y"
    means: and
  - w: tú
    means: you
  means: Hi, good afternoon. My name is Sofía. And you?
- id: spanish-1/first-meeting/meet-someone/say/soy-marco-mucho-gusto
  say: Soy Marco. Mucho gusto.
  words:
  - w: Soy
    means: I am
  - w: Marco
    means: Marco
  - w: Mucho
    means: much
  - w: gusto
    means: pleasure
  means: I am Marco. Nice to meet you.
- id: spanish-1/first-meeting/meet-someone/say/igualmente-como-estas
  say: Igualmente. ¿Cómo estás?
  words:
  - w: Igualmente
    means: likewise
  - w: Cómo
    means: how
  - w: estás
    means: you are
  means: Likewise. How are you?
- id: spanish-1/first-meeting/meet-someone/say/muy-bien-gracias-y-tu
  say: Muy bien, gracias. ¿Y tú?
  words:
  - w: Muy
    means: very
  - w: bien
    means: well
  - w: gracias
    means: thanks
  - w: "Y"
    means: and
  - w: tú
    means: you
  means: Very well, thanks. And you?
- id: spanish-1/first-meeting/meet-someone/say/bien-gracias
  say: Bien, gracias.
  words:
  - w: Bien
    means: well
  - w: gracias
    means: thanks
  means: Fine, thanks.
- id: spanish-1/first-meeting/meet-someone/say/hasta-luego-marco
  say: Hasta luego, Marco.
  words:
  - w: Hasta
    means: until
  - w: luego
    means: later
  - w: Marco
    means: Marco
  means: See you later, Marco.
- id: spanish-1/first-meeting/meet-someone/say/adios-sofia-nos-vemos
  say: Adiós, Sofía. Nos vemos.
  words:
  - w: Adiós
    means: goodbye
  - w: Sofía
    means: Sofía
  - w: Nos
    means: each other
  - w: vemos
    means: we see
  means: Goodbye, Sofía. See you.
```

## Why it works

Many lines come in pairs: a greeting answers a greeting, a name answers a name, a goodbye answers a goodbye [src:cervantes-functions]. *Igualmente* answers *mucho gusto*, because it sends back what the other person said [src:dle-igualmente]. When you know the pairs, you can often tell what kind of line comes next, even if you miss a word of what was said.

## The rule

Greet first, then give your name and ask for the other name [src:cervantes-functions]. Answer a name with *mucho gusto* [src:dle-gusto], and answer *mucho gusto* with *igualmente* [src:dle-igualmente]. Ask *¿Cómo estás?* and return it with *¿Y tú?*, then close with a goodbye [src:cervantes-functions].

## Dialogue

```quarry-dialogue
title: Two neighbors meet at the mailboxes
lines:
- who: Sofía
  say: Hola, buenas tardes.
  words:
  - w: Hola
    means: hello
  - w: buenas
    means: good
  - w: tardes
    means: afternoons
  means: Hi, good afternoon.
- who: Marco
  say: Buenas tardes.
  words:
  - w: Buenas
    means: good
  - w: tardes
    means: afternoons
  means: Good afternoon.
- who: Sofía
  say: Me llamo Sofía. ¿Y tú?
  words:
  - w: Me
    means: myself
  - w: llamo
    means: I call
  - w: Sofía
    means: Sofía
  - w: "Y"
    means: and
  - w: tú
    means: you
  means: My name is Sofía. And you?
- who: Marco
  say: Soy Marco. Mucho gusto.
  words:
  - w: Soy
    means: I am
  - w: Marco
    means: Marco
  - w: Mucho
    means: much
  - w: gusto
    means: pleasure
  means: I am Marco. Nice to meet you.
- who: Sofía
  say: Igualmente. ¿Cómo estás?
  words:
  - w: Igualmente
    means: likewise
  - w: Cómo
    means: how
  - w: estás
    means: you are
  means: Likewise. How are you?
- who: Marco
  say: Muy bien, gracias. ¿Y tú?
  words:
  - w: Muy
    means: very
  - w: bien
    means: well
  - w: gracias
    means: thanks
  - w: "Y"
    means: and
  - w: tú
    means: you
  means: Very well, thanks. And you?
- who: Sofía
  say: Bien, gracias. Hasta luego, Marco.
  words:
  - w: Bien
    means: well
  - w: gracias
    means: thanks
  - w: Hasta
    means: until
  - w: luego
    means: later
  - w: Marco
    means: Marco
  means: Fine, thanks. See you later, Marco.
- who: Marco
  say: Adiós, Sofía. Nos vemos.
  words:
  - w: Adiós
    means: goodbye
  - w: Sofía
    means: Sofía
  - w: Nos
    means: each other
  - w: vemos
    means: we see
  means: Goodbye, Sofía. See you.
```

## Worked example

```quarry-example
id: spanish-1/first-meeting/meet-someone/example/your-turn-when-someone-gives-a-name
title: Your turn when someone gives a name
q: 'A man says: *Buenas tardes*. *Soy Luis*. *¿Y tú?* You are Kim. Answer everything he said.'
steps:
- do: 'Answer his greeting: *Buenas tardes*.'
  because: A greeting is answered with a greeting.
- do: 'Give your name: *Soy Kim*.'
  because: He gave his name, and *¿Y tú?* asks for yours.
- do: Add *Mucho gusto*.
  because: You have learned his name, and this is the moment for the phrase.
- do: Listen for *Igualmente*. Then you can ask *¿Cómo estás?*
  because: He returns the pleasure, and the talk can go on.
a: '*Buenas tardes. Soy Kim. Mucho gusto*.'
```

## The trap

Wrong: answering *Mucho gusto* with *Tú también*. Right: answering it with *Igualmente*. English answers “nice to meet you” with “you too”, and *tú también* is those two words put into Spanish one by one: *tú*, “you”, and *también*, “also”. *También* adds someone or something to what was mentioned before [src:dle-tambien]. *Mucho gusto* says “much pleasure” and mentions no person, so *tú* has nobody to be added to, and the answer does not fit. *Igualmente* sends the same courtesy back [src:dle-igualmente]. To avoid the mistake, learn the two lines as a pair: *Mucho gusto*, *Igualmente*.

## Reminders

```quarry-remind
- skill: Say hello at any time of day
  text: Choose the greeting by the hour.
- skill: Say your name
  text: '*Me llamo* or *Soy*, and your name.'
- skill: Ask someone's name
  text: '*¿Cómo te llamas?* or, after your own name, *¿Y tú?*'
- skill: Answer when you meet someone
  text: '*Mucho gusto*, and *Igualmente* in return.'
- skill: Ask how someone is and answer
  text: '*¿Cómo estás?* *Bien, gracias. ¿Y tú?*'
- skill: Say goodbye
  text: '*Hasta luego*, or *hasta mañana* when you will meet tomorrow.'
```

## Practice

```quarry-practice
- id: spanish-1/first-meeting/meet-someone/practice/next-after-name
  kind: pick
  q: 'Sofía says: *Me llamo Sofía. ¿Y tú?* What comes next?'
  options:
  - Soy Marco. Mucho gusto.
  - Bien, gracias.
  - Hasta luego.
  a: Soy Marco. Mucho gusto.
  target: true
  why: She asked for a name, so a name comes next.
- id: spanish-1/first-meeting/meet-someone/practice/next-after-gusto
  kind: pick
  q: 'Marco says: *Encantado*, Sofía. What can Sofía answer?'
  options:
  - Igualmente.
  - Bien, gracias.
  - Adiós.
  a: Igualmente.
  target: true
  why: '*Encantado* is returned with *igualmente*, as *mucho gusto* is.'
- id: spanish-1/first-meeting/meet-someone/practice/ends-the-meeting
  kind: pick
  q: Which line ends the meeting?
  options:
  - Hasta luego, Marco.
  - ¿Cómo estás?
  - Me llamo Sofía.
  a: Hasta luego, Marco.
  target: true
  why: It is the goodbye.
- id: spanish-1/first-meeting/meet-someone/practice/after-the-names
  kind: pick
  q: Sofía and Marco know each other's names, and Sofía wants to go on talking. Which line fits?
  options:
  - ¿Cómo estás?
  - ¿Cómo te llamas?
  - Hasta luego, Marco.
  a: ¿Cómo estás?
  target: true
  why: The names are known, so *¿Cómo te llamas?* has its answer already. *¿Cómo estás?* is the next step, and *Hasta luego* ends the talk.
- id: spanish-1/first-meeting/meet-someone/practice/order-muy-bien
  kind: order
  q: 'Put the words in order: very well, thanks. And you?'
  tiles:
  - gracias.
  - bien,
  - ¿Y
  - Muy
  - tú?
  a: Muy bien, gracias. ¿Y tú?
  why: '*Muy* before *bien*, then the thanks, then the question back.'
- id: spanish-1/first-meeting/meet-someone/practice/order-adios-sofia
  kind: order
  q: 'Put the words in order: goodbye, Sofía. See you.'
  tiles:
  - Sofía.
  - vemos.
  - Adiós,
  - Nos
  a: Adiós, Sofía. Nos vemos.
  why: The goodbye and the name, then *nos vemos*.
- id: spanish-1/first-meeting/meet-someone/practice/type-igualmente
  kind: type
  q: 'A woman says: *Soy Elena*. *Mucho gusto*. You have given your name. Write the four-syllable word that means “likewise”.'
  a: Igualmente.
  target: true
  why: '*Igualmente* answers *mucho gusto*.'
- id: spanish-1/first-meeting/meet-someone/practice/type-first-line
  kind: type
  q: 'Write a first line of two sentences: Good afternoon. My name is Sam. Start the first one with *Buenas* or *Hola*, and the second one with *Me*.'
  a: Buenas tardes. Me llamo Sam.
  accept:
  - Hola, buenas tardes. Me llamo Sam.
  - Hola, buenas tardes. Me llamo Sam
  - ¡Hola, buenas tardes! Me llamo Sam.
  why: A greeting for the hour, then your name.
  target: true
- id: spanish-1/first-meeting/meet-someone/practice/hear-igualmente
  kind: hear
  q: Write what you hear.
  sentence: spanish-1/first-meeting/meet-someone/say/igualmente-como-estas
  why: One word, then a question with both marks and both accents.
- id: spanish-1/first-meeting/meet-someone/practice/say-first-line
  kind: say
  q: 'Say it aloud: hi, good afternoon. My name is Sofía. And you? Then say it once more with your own name.'
  sentence: spanish-1/first-meeting/meet-someone/say/hola-buenas-tardes-me-llamo-sofia-y-tu
  why: Three short sentences. Pause after each period.
```

## Flash cards

```quarry-flash
- id: spanish-1/first-meeting/meet-someone/flash/answers-a-greeting
  q: What answers a greeting?
  a: A greeting.
- id: spanish-1/first-meeting/meet-someone/flash/answer-me-llamo
  q: 'Answer to: *Me llamo Sofía. ¿Y tú?*'
  a: '*Soy* or *Me llamo*, your name, then *Mucho gusto*.'
- id: spanish-1/first-meeting/meet-someone/flash/answer-encantada
  q: 'Answer to: *Encantada*, Marco.'
  a: Igualmente.
  target: a
- id: spanish-1/first-meeting/meet-someone/flash/answer-como-estas
  q: 'Answer to: *¿Cómo estás?*'
  a: Bien, gracias. ¿Y tú?
  target: a
- id: spanish-1/first-meeting/meet-someone/flash/open-goodbye
  q: a goodbye that leaves the next meeting open
  a: hasta luego
  target: a
```

## Quick checks

```quarry-quick
- id: spanish-1/first-meeting/meet-someone/quick/order-of-a-meeting
  q: 'In the talk at the mailboxes, in which order do these come: goodbye, names, greeting, how are you?'
  a: Greeting, names, how are you, goodbye.
  why: A greeting opens the exchange and a goodbye closes it. [src:cervantes-functions]
  cite: cervantes-functions
- id: spanish-1/first-meeting/meet-someone/quick/answer-to-a-name
  q: A new neighbor tells you their name. Which two words answer it, whoever you are?
  a: '*Mucho gusto*.'
  why: '*Mucho gusto* is a fixed phrase of courtesy for answering an introduction. [src:dle-gusto]'
  cite: dle-gusto
```
