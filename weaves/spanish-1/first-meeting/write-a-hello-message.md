---
id: fe68242f-656e-5e7f-b922-b26e7383df9e
slug: write-a-hello-message
title: Write a short hello message
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: spanish-1/first-meeting/write-a-hello-message
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: cervantes-pronunciation
    publisher: Instituto Cervantes
    title: 'Plan curricular del Instituto Cervantes: Pronunciación, inventario A1-A2'
    url: https://cvc.cervantes.es/ensenanza/biblioteca_ele/plan_curricular/niveles/03_pronunciacion_inventario_a1-a2.htm
    license: © Instituto Cervantes. All rights reserved. Cited for facts, in our own words.
    section: "2.3 the melody of questions; 2.4 the melody of greetings; 5.2 the consonants, with and without the th sound"
    accessed: "2026-12-31"
  - id: cervantes-spelling
    publisher: Instituto Cervantes
    title: 'Plan curricular del Instituto Cervantes: Ortografía, inventario A1-A2'
    url: https://cvc.cervantes.es/ensenanza/biblioteca_ele/plan_curricular/niveles/04_ortografia_inventario_a1-a2.htm
    license: © Instituto Cervantes. All rights reserved. Cited for facts, in our own words.
    section: "1.1 b and v, one sound; 1.2 vowels; 1.3.4 the letter h; 1.3.5 the letter y; 1.3.6 the letter ñ; 2.1 and 2.2 written accents; 3.2 comma; 3.6 question and exclamation marks"
    accessed: "2026-12-31"
  - id: dpd-tilde
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: tilde'
    url: https://www.rae.es/dpd/tilde
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: "1.2 general rules; 2.1.3 where the accent goes in a diphthong; 2.3.2 two vowels in separate syllables, as in días; 3 the accent that tells words apart"
    accessed: "2026-12-31"
  - id: rae-greeting-comma
    publisher: Real Academia Española
    title: ¿Debe escribirse coma en las fórmulas de saludo, como en «Buenos días Ana»?
    url: https://rae.es/leia/consultas/debe-escribirse-coma-en-las-formulas-de-saludo-como-en-buenos
    accessed: "2026-12-31"
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: the whole answer
---

# Write a short hello message

## In plain words

A short message can open with a greeting and the person's name, then ask a question, then give your own name: *¡Hola, Diego! ¿Cómo estás? Soy Ana.* It means “Hi, Diego! How are you? I am Ana.”

Two things differ from English. A question starts with ¿ and an exclamation starts with ¡, and each closes with the mark you know [src:cervantes-spelling]. Some words also carry a written accent, the small line over a vowel that Spanish calls a tilde [src:dpd-tilde].

In the words you know, the accent has two jobs. The first is to show how a word is said: *adiós* and *estás* are pressed on their last syllable, and the í and the a of *días* belong to two syllables, *dí* and *as* [src:dpd-tilde]. The second is to tell two words apart. In *cómo*, *qué*, *tú* and *más* it tells the word from another word that is spelled the same without it [src:dpd-tilde].

## The pattern

```quarry-pattern
slots:
- name: greeting
  say: ¡Hola,
  gloss: hello
- name: name
  say: Diego!
  gloss: Diego
- name: question
  say: ¿Cómo estás?
  gloss: how are you
note: A comma stands between the greeting and the name of the person you write to.
sentence: spanish-1/first-meeting/write-a-hello-message/say/hola-diego-como-estas
```

## Sentences

```quarry-sentences
- id: spanish-1/first-meeting/write-a-hello-message/say/hola-diego-como-estas
  say: ¡Hola, Diego! ¿Cómo estás?
  words:
  - w: Hola
    means: hello
  - w: Diego
    means: Diego
  - w: Cómo
    means: how
  - w: estás
    means: you are
  means: Hi, Diego. How are you?
- id: spanish-1/first-meeting/write-a-hello-message/say/soy-ana-y-tu-como-te-llamas
  say: Soy Ana. Y tú, ¿cómo te llamas?
  words:
  - w: Soy
    means: I am
  - w: Ana
    means: Ana
  - w: "Y"
    means: and
  - w: tú
    means: you
  - w: cómo
    means: how
  - w: te
    means: yourself
  - w: llamas
    means: you call
  means: I am Ana. And you, what is your name?
  note: The marks go around the question only.
- id: spanish-1/first-meeting/write-a-hello-message/say/hasta-manana
  say: ¡Hasta mañana!
  words:
  - w: Hasta
    means: until
  - w: mañana
    means: tomorrow
  means: See you tomorrow.
- id: spanish-1/first-meeting/write-a-hello-message/say/buenos-dias-lucia
  say: ¡Buenos días, Lucía!
  words:
  - w: Buenos
    means: good
  - w: días
    means: days
  - w: Lucía
    means: Lucía
  means: Good morning, Lucía.
- id: spanish-1/first-meeting/write-a-hello-message/say/hola-marco-que-tal
  say: Hola, Marco. ¿Qué tal?
  words:
  - w: Hola
    means: hello
  - w: Marco
    means: Marco
  - w: Qué
    means: what
  - w: tal
    means: such; with *qué*, how is it going
  means: Hi, Marco. How is it going?
- id: spanish-1/first-meeting/write-a-hello-message/say/muy-bien-gracias-y-tu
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
- id: spanish-1/first-meeting/write-a-hello-message/say/mucho-gusto-elena
  say: ¡Mucho gusto, Elena!
  words:
  - w: Mucho
    means: much
  - w: gusto
    means: pleasure
  - w: Elena
    means: Elena
  means: Nice to meet you, Elena.
- id: spanish-1/first-meeting/write-a-hello-message/say/adios-carmen-nos-vemos
  say: Adiós, Carmen. ¡Nos vemos!
  words:
  - w: Adiós
    means: goodbye
  - w: Carmen
    means: Carmen
  - w: Nos
    means: each other
  - w: vemos
    means: we see
  means: Goodbye, Carmen. See you.
```

## Why it works

A Spanish question can have the same words in the same order as a statement, and only the melody differs [src:cervantes-pronunciation]. The opening mark tells the reader from the first word which of the two is coming. The accent marks are part of each word's spelling. *Como* with no accent is a different word from *cómo*, and *tu* is a different word from *tú* [src:cervantes-spelling].

## The rule

Open a question with ¿ and an exclamation with ¡, and close each with the mark you use in English. Put a comma between a greeting and the name of the person you address [src:rae-greeting-comma]. Write the accent on *cómo*, *qué*, *tú*, *más*, *estás*, *días* and *adiós*. Put no period after a closing question or exclamation mark [src:cervantes-spelling].

## Table

```quarry-table
caption: The marks and marked letters of this unit
head:
- Mark or letter
- Where you have met it
rows:
- - ¿ ?
  - 'around a question: *¿Cómo estás?*'
- - ¡ !
  - 'around an exclamation: *¡Hola!*'
- - ó
  - '*cómo*, *adiós*'
- - é
  - '*qué*'
- - á
  - '*estás*, *más*'
- - í
  - '*días*, *Lucía*'
- - ú
  - '*tú*'
- - ñ
  - '*mañana*'
target:
- 0
```

## Worked example

```quarry-example
id: spanish-1/first-meeting/write-a-hello-message/example/write-a-first-message-to-a-language-partner
title: Write a first message to a language partner
q: 'Write to Lucía, whom you have not met: greet her, say that you are Tom, and ask how she is.'
steps:
- do: 'Start with the greeting and her name, with a comma between them: *Hola, Lucía*'
  because: The name of the person you address is set off by a comma.
- do: 'Make it an exclamation with both marks: *¡Hola, Lucía!*'
  because: An exclamation needs ¡ at its start as well as the closing exclamation mark.
- do: 'Give your name: *Soy Tom*.'
  because: '*Soy* and the name is enough, with no word for “I”.'
- do: 'Ask how she is, with both question marks and both accents: *¿Cómo estás?*'
  because: The question opens with ¿. *Cómo* is a question word, and *estás* is stressed on its last syllable.
a: '*¡Hola, Lucía! Soy Tom. ¿Cómo estás?*'
```

## The trap

Wrong: *Hola Diego! Como estas?* Right: *¡Hola, Diego! ¿Cómo estás?* English has no opening marks and hardly any accents, and in quick messages its comma goes missing too. So five things get dropped: the ¡, the comma, the ¿ and two accents. To notice them, read your message once from the first character of each sentence, then check *cómo*, *qué*, *tú* and *estás*.

## Reminders

```quarry-remind
- skill: Ask someone's name
  text: You met ¿ there. Here you use it in a message, and ¡ does the same for exclamations.
- skill: Say goodbye
  text: '*Adiós* and *mañana* keep their marks in writing: the accent and the ñ.'
```

## Practice

```quarry-practice
- id: spanish-1/first-meeting/write-a-hello-message/practice/written-correctly
  kind: pick
  q: Which message is written correctly?
  options:
  - ¡Hola, Ana! ¿Cómo estás?
  - Hola Ana! Como estas?
  - ¡Hola, Ana! Cómo estás?
  a: ¡Hola, Ana! ¿Cómo estás?
  why: Both opening marks, the comma and both accents are there.
  target: true
- id: spanish-1/first-meeting/write-a-hello-message/practice/tu-with-accent
  kind: pick
  q: Which spelling means “you”?
  options:
  - tú
  - tu
  a: tú
  why: '*Tú* with an accent means “you”. *Tu* with no accent is another word, which a later unit teaches.'
  target: true
- id: spanish-1/first-meeting/write-a-hello-message/practice/goodbye-spelled
  kind: pick
  q: Which goodbye is written correctly?
  options:
  - ¡Hasta mañana!
  - ¡Hasta manana!
  - Hasta mañana!
  a: ¡Hasta mañana!
  why: It needs the opening ¡ and the ñ.
  target: true
- id: spanish-1/first-meeting/write-a-hello-message/practice/order-hola-diego
  kind: order
  q: 'Put the pieces in order: Hi, Diego! How are you?'
  tiles:
  - ¿Cómo
  - Diego!
  - estás?
  - ¡Hola,
  a: ¡Hola, Diego! ¿Cómo estás?
  why: Greeting and name first, then the question.
- id: spanish-1/first-meeting/write-a-hello-message/practice/fix-hola-marco
  kind: type
  q: 'Add what is missing to this message, and take nothing away: *Hola Marco! Que tal?*'
  a: ¡Hola, Marco! ¿Qué tal?
  target: true
  why: Add ¡, the comma, ¿ and the accent on *qué*.
  strict: true
- id: spanish-1/first-meeting/write-a-hello-message/practice/type-to-elena
  kind: type
  q: 'Write a message: Hi, Elena! I am Sam. Greet her with *Hola*, and start the second sentence with *Soy*.'
  a: ¡Hola, Elena! Soy Sam.
  why: The exclamation holds the greeting and her name.
  target: true
  strict: true
- id: spanish-1/first-meeting/write-a-hello-message/practice/add-accents
  kind: type
  q: 'Add what is missing: *Adios, hasta manana.*'
  a: Adiós, hasta mañana.
  target: true
  why: An accent on the o of *adiós* and ñ in *mañana*.
  strict: true
- id: spanish-1/first-meeting/write-a-hello-message/practice/hear-muy-bien
  kind: hear
  q: 'Write what you hear, with every mark. It means: Very well, thanks. And you? The comma and the period stand where the English has them, and the question marks go around the whole question.'
  sentence: spanish-1/first-meeting/write-a-hello-message/say/muy-bien-gracias-y-tu
  why: The comma comes after *bien* and the period after *gracias*. The question has its two marks, and *tú* has its accent.
  strict: true
- id: spanish-1/first-meeting/write-a-hello-message/practice/say-hola-diego
  kind: say
  q: 'Say the message aloud: Hi, Diego! How are you? Start the question with *Cómo*.'
  sentence: spanish-1/first-meeting/write-a-hello-message/say/hola-diego-como-estas
  why: Let the greeting sound warm, then copy the question melody of the model voice.
```

## Flash cards

```quarry-flash
- id: spanish-1/first-meeting/write-a-hello-message/flash/opening-exclamation
  q: the mark that opens an exclamation
  a: ¡
- id: spanish-1/first-meeting/write-a-hello-message/flash/tilde
  q: tilde
  a: the written accent, a small line over a vowel
- id: spanish-1/first-meeting/write-a-hello-message/flash/comma-after-greeting
  q: What stands between a greeting and a name?
  a: 'A comma: *Hola, Ana*.'
- id: spanish-1/first-meeting/write-a-hello-message/flash/hi-diego
  q: Hi, Diego! Written in Spanish.
  a: ¡Hola, Diego!
  target: a
- id: spanish-1/first-meeting/write-a-hello-message/flash/accented-words
  q: Seven small words of a first message to check for their accent
  a: cómo, qué, tú, más, estás, días, adiós
  target: a
```

## Quick checks

```quarry-quick
- id: spanish-1/first-meeting/write-a-hello-message/quick/opens-exclamation
  q: Which mark opens an exclamation?
  a: ¡
  why: Spanish requires the opening mark as well as the closing one. [src:cervantes-spelling]
  cite: cervantes-spelling
- id: spanish-1/first-meeting/write-a-hello-message/quick/no-period
  q: Do you put a period after *¿Cómo estás?*
  a: No.
  why: A closing question or exclamation mark is not followed by a period. [src:cervantes-spelling]
  cite: cervantes-spelling
- id: spanish-1/first-meeting/write-a-hello-message/quick/two-jobs
  q: The accent of *adiós* and the accent of *cómo* do different jobs. What are they?
  a: In *adiós* it marks the stressed syllable by rule. In *cómo* it tells the question word from *como* with no accent.
  why: The second kind marks a word to tell it from its twin, not to follow the stress rule. [src:dpd-tilde]
  cite: dpd-tilde
```
