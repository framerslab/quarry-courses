---
id: "95f9eeee-2e56-52af-90ad-e013948ca711"
slug: say-your-name
title: Say your name
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: spanish-1/first-meeting/say-your-name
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
  - id: cervantes-grammar
    publisher: Instituto Cervantes
    title: 'Plan curricular del Instituto Cervantes: Gramática, inventario A1-A2'
    url: https://cvc.cervantes.es/ensenanza/biblioteca_ele/plan_curricular/niveles/02_gramatica_inventario_a1-a2.htm
    license: © Instituto Cervantes. All rights reserved. Cited for facts, in our own words.
    section: "7.1.1 subject pronouns, presence and absence; 7.1.4 reflexive se; 13.3 questions"
    accessed: "2026-12-31"
  - id: dle-llamar
    publisher: Real Academia Española
    title: 'Diccionario de la lengua española: llamar'
    url: https://dle.rae.es/llamar
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'llamar, sense 2b: llamarse'
    accessed: "2026-12-31"
  - id: dpd-yeismo
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: yeísmo'
    url: https://www.rae.es/dpd/ye%C3%ADsmo
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: yeísmo, point 1
    accessed: "2026-12-31"
---

# Say your name

## In plain words

To give your name, say *Me llamo* and your name [src:cervantes-functions]: *Me llamo Ana* means “my name is Ana”. You can also say *Soy Ana*, “I am Ana” [src:cervantes-functions].

Neither sentence has a word for “I”. The form of the verb already shows who is speaking, so Spanish usually leaves that word out when the meaning is clear [src:cervantes-grammar].

The double l of *llamo* is one sound. Most speakers say it as they say the Spanish y. In many places that is close to the y of yes, and it varies from region to region [src:dpd-yeismo].

## The pattern

```quarry-pattern
slots:
- name: myself
  say: Me
  gloss: myself
- name: call
  say: llamo
  gloss: I call
- name: name
  say: Ana
  gloss: Ana
note: 'Word for word: “I call myself Ana”.'
sentence: spanish-1/first-meeting/say-your-name/say/me-llamo-ana
```

## Sentences

```quarry-sentences
- id: spanish-1/first-meeting/say-your-name/say/me-llamo-ana
  say: Me llamo Ana.
  words:
  - w: Me
    means: myself
  - w: llamo
    means: I call
  - w: Ana
    means: Ana
  means: My name is Ana.
- id: spanish-1/first-meeting/say-your-name/say/soy-marco
  say: Soy Marco.
  words:
  - w: Soy
    means: I am
  - w: Marco
    means: Marco
  means: I am Marco.
- id: spanish-1/first-meeting/say-your-name/say/hola-me-llamo-lucia
  say: Hola, me llamo Lucía.
  words:
  - w: Hola
    means: hello
  - w: me
    means: myself
  - w: llamo
    means: I call
  - w: Lucía
    means: Lucía
  means: Hi, my name is Lucía.
- id: spanish-1/first-meeting/say-your-name/say/hola-soy-diego
  say: Hola, soy Diego.
  words:
  - w: Hola
    means: hello
  - w: soy
    means: I am
  - w: Diego
    means: Diego
  means: Hi, I am Diego.
- id: spanish-1/first-meeting/say-your-name/say/buenos-dias-me-llamo-elena
  say: Buenos días, me llamo Elena.
  words:
  - w: Buenos
    means: good
  - w: días
    means: days
  - w: me
    means: myself
  - w: llamo
    means: I call
  - w: Elena
    means: Elena
  means: Good morning, my name is Elena.
- id: spanish-1/first-meeting/say-your-name/say/buenas-tardes-soy-carmen
  say: Buenas tardes, soy Carmen.
  words:
  - w: Buenas
    means: good
  - w: tardes
    means: afternoons
  - w: soy
    means: I am
  - w: Carmen
    means: Carmen
  means: Good afternoon, I am Carmen.
```

## Why it works

*Me llamo* is a form of *llamarse*, a verb that means to have the name that follows [src:dle-llamar], and the small word *me* belongs to that verb. Take “I call myself Ana” as a memory aid. It goes word by word, while the sentence itself describes no action and means “my name is Ana”. English builds the idea on a noun, “my name”. *Me llamo Ana* builds it on a verb, *llamo*, so there is no place for a second verb such as “is”.

## The rule

Say *Me llamo* and then your name, or *Soy* and then your name [src:cervantes-functions]. You need no word for “I” [src:cervantes-grammar]. After *llamo*, add no word for “is”.

## Worked example

```quarry-example
id: spanish-1/first-meeting/say-your-name/example/give-your-name-to-a-new-neighbor
title: Give your name to a new neighbor
q: You meet a new neighbor in the morning. Greet them and say that your name is Sam.
steps:
- do: 'Greet for the time of day: *Buenos días*.'
  because: It is morning, and you do not know the person yet.
- do: Start the name sentence with *Me llamo*.
  because: '*Me llamo* is the full way to give a name.'
- do: 'Add the name: *Me llamo Sam*.'
  because: Here the name comes right after *llamo*, as in *Me llamo Ana*.
- do: Leave it there. Add no word for “I” and no word for “is”.
  because: '*Me llamo* already says that the name is the speaker''s own.'
a: '*Buenos días, me llamo Sam*.'
```

## The trap

Wrong: *Me llamo es Ana*. Right: *Me llamo Ana*. English says “my name is”, so learners add *es*, a Spanish word for “is”. *Llamo* is already the verb of the sentence. To notice the mistake, count the verbs: one is enough. If you want the word “am”, use the other sentence, *Soy Ana*.

## Reminders

```quarry-remind
- skill: Say hello at any time of day
  text: Open with *Hola* or the greeting for the hour, then give your name.
```

## Practice

```quarry-practice
- id: spanish-1/first-meeting/say-your-name/practice/which-gives-name
  kind: pick
  q: Which sentence gives your name?
  options:
  - Me llamo Ana.
  - Buenas noches.
  - Hola.
  a: Me llamo Ana.
  target: true
  why: '*Me llamo* and a name says what you are called.'
- id: spanish-1/first-meeting/say-your-name/practice/correct-form
  kind: pick
  q: Choose the correct sentence.
  options:
  - Me llamo Marco.
  - Me llamo es Marco.
  - Llamo Marco.
  a: Me llamo Marco.
  why: '*Me llamo es Marco* adds a second verb. *Llamo Marco* has lost its *me*.'
  target: true
- id: spanish-1/first-meeting/say-your-name/practice/sound-of-ll
  kind: pick
  q: How is the ll of *llamo* said in many places?
  options:
  - Close to the l of lamp.
  - Close to the y of yes.
  a: Close to the y of yes.
  why: The two letters ll are one sound, and most speakers say it as they say the Spanish y.
- id: spanish-1/first-meeting/say-your-name/practice/order-me-llamo-lucia
  kind: order
  q: 'Put the words in order: my name is Lucía.'
  tiles:
  - llamo
  - Me
  - Lucía.
  a: Me llamo Lucía.
  why: '*Me*, then *llamo*, then the name.'
- id: spanish-1/first-meeting/say-your-name/practice/order-hola-soy-diego
  kind: order
  q: 'Put the words in order: hi, I am Diego.'
  tiles:
  - soy
  - Hola,
  - Diego.
  a: Hola, soy Diego.
  why: The greeting first, then *soy* and the name.
- id: spanish-1/first-meeting/say-your-name/practice/type-soy-elena
  kind: type
  q: 'Write: I am Elena. Start with *Soy*.'
  a: Soy Elena.
  target: true
  why: '*Soy* means “I am”. It needs no word for “I”.'
- id: spanish-1/first-meeting/say-your-name/practice/type-me-llamo-carmen
  kind: type
  q: 'Write: My name is Carmen. Start with *Me*.'
  a: Me llamo Carmen.
  target: true
  why: '*Me llamo*, then the name, with no word for “is”.'
- id: spanish-1/first-meeting/say-your-name/practice/hear-hola-me-llamo-lucia
  kind: hear
  q: Write what you hear.
  sentence: spanish-1/first-meeting/say-your-name/say/hola-me-llamo-lucia
  why: Lucía has an accent on its í.
- id: spanish-1/first-meeting/say-your-name/practice/say-me-llamo
  kind: say
  q: 'Say it aloud: my name is Ana. Then say it once more with your own name.'
  sentence: spanish-1/first-meeting/say-your-name/say/me-llamo-ana
  why: Say ll close to the y of yes, and keep the a of *llamo* open.
```

## Flash cards

```quarry-flash
- id: spanish-1/first-meeting/say-your-name/flash/my-name-is
  q: my name is ...
  a: me llamo ...
  target: a
- id: spanish-1/first-meeting/say-your-name/flash/soy
  q: soy
  a: I am
  target: q
- id: spanish-1/first-meeting/say-your-name/flash/me
  q: '*me*, in *me llamo*, word for word'
  a: myself
- id: spanish-1/first-meeting/say-your-name/flash/ll
  q: the sound of ll in many places
  a: close to the y of yes
- id: spanish-1/first-meeting/say-your-name/flash/i-am-marco
  q: I am Marco
  a: Soy Marco
  target: a
```

## Quick checks

```quarry-quick
- id: spanish-1/first-meeting/say-your-name/quick/no-word-for-i
  q: Why is there no word for “I” in *Me llamo Ana*?
  a: The verb form *llamo* already shows that the speaker is “I”.
  why: Spanish usually leaves the subject word out when it is not needed. [src:cervantes-grammar]
  cite: cervantes-grammar
- id: spanish-1/first-meeting/say-your-name/quick/word-for-word
  q: What does *Me llamo Ana* say word for word?
  a: I call myself Ana.
  why: '*Llamarse* means to have the name that follows. [src:dle-llamar]'
  cite: dle-llamar
- id: spanish-1/first-meeting/say-your-name/quick/two-ways
  q: 'True or false: *Soy Ana* and *Me llamo Ana* can both introduce you.'
  a: True.
  why: Both forms are used to introduce oneself. [src:cervantes-functions]
  cite: cervantes-functions
```
