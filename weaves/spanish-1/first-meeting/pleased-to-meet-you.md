---
id: "38241a19-d407-54b4-95ef-55cf6f396863"
slug: pleased-to-meet-you
title: Answer when you meet someone
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: spanish-1/first-meeting/pleased-to-meet-you
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: dle-encantado
    publisher: Real Academia Española
    title: 'Diccionario de la lengua española: encantado, encantada'
    url: https://dle.rae.es/encantado
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: encantado, sense 1b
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
  - id: espanol-avanzado-gusto
    publisher: Español Avanzado
    title: Mucho gusto o encantado
    url: https://espanolavanzado.com/mucho-gusto-o-encantado/
    license: © Español Avanzado. Cited for facts, in our own words.
    section: Mucho gusto o encantado, first paragraph
    accessed: "2026-12-31"
  - id: gtg-concordancia
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Glosario de términos gramaticales: concordancia'
    url: https://www.rae.es/gtg/concordancia
    accessed: "2026-12-31"
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'concordancia: an adjective agrees with its noun and with the subject it describes'
---

# Answer when you meet someone

## In plain words

When someone tells you their name, answer *Mucho gusto* [src:dle-gusto]. It means “nice to meet you”, and word for word it says “much pleasure”.

A second answer is *Encantado* if you are a man and *Encantada* if you are a woman. The ending follows the person who speaks, not the person spoken to [src:dle-encantado].

You will hear *mucho gusto* more in Latin America. In Spain it is rarer in everyday talk, above all among young people, and it can sound formal [src:espanol-avanzado-gusto]. Whichever answer you give, the other person can say *Igualmente*, “likewise” [src:dle-igualmente].

## The pattern

```quarry-pattern
slots:
- name: how much
  say: Mucho
  gloss: much
- name: what
  say: gusto
  gloss: pleasure
note: A fixed phrase. It stays the same for every speaker.
sentence: spanish-1/first-meeting/pleased-to-meet-you/say/mucho-gusto
```

## Sentences

```quarry-sentences
- id: spanish-1/first-meeting/pleased-to-meet-you/say/mucho-gusto
  say: Mucho gusto.
  words:
  - w: Mucho
    means: much
  - w: gusto
    means: pleasure
  means: Nice to meet you.
- id: spanish-1/first-meeting/pleased-to-meet-you/say/encantado
  say: Encantado.
  words:
  - w: Encantado
    means: delighted
  means: Pleased to meet you.
  note: A man is speaking.
- id: spanish-1/first-meeting/pleased-to-meet-you/say/encantada
  say: Encantada.
  words:
  - w: Encantada
    means: delighted
  means: Pleased to meet you.
  note: A woman is speaking.
- id: spanish-1/first-meeting/pleased-to-meet-you/say/igualmente
  say: Igualmente.
  words:
  - w: Igualmente
    means: likewise
  means: Likewise.
- id: spanish-1/first-meeting/pleased-to-meet-you/say/soy-marco-mucho-gusto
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
- id: spanish-1/first-meeting/pleased-to-meet-you/say/mucho-gusto-ana
  say: Mucho gusto, Ana.
  words:
  - w: Mucho
    means: much
  - w: gusto
    means: pleasure
  - w: Ana
    means: Ana
  means: Nice to meet you, Ana.
- id: spanish-1/first-meeting/pleased-to-meet-you/say/encantada-diego
  say: Encantada, Diego.
  words:
  - w: Encantada
    means: delighted
  - w: Diego
    means: Diego
  means: Pleased to meet you, Diego.
  note: A woman is speaking to a man.
```

## Why it works

*Encantado* is a describing word: the speaker says that he or she is delighted. Many describing words in Spanish change with the gender of the person they describe [src:gtg-concordancia]. Here that person is the speaker, so a man ends the word in *o* and a woman in *a*. *Mucho gusto* names a thing, “much pleasure”, so nothing in it changes [src:dle-gusto]. This is the first Spanish ending you choose by who you are, and many more words work the same way.

## The rule

After a name is given, answer *Mucho gusto* [src:dle-gusto]. A man may answer *Encantado* and a woman *Encantada* [src:dle-encantado]. Answer either one with *Igualmente* [src:dle-igualmente].

## Dialogue

```quarry-dialogue
title: At a neighbor's door in the morning
lines:
- who: Ana
  say: Hola, buenos días.
  words:
  - w: Hola
    means: hello
  - w: buenos
    means: good
  - w: días
    means: days
  means: Hi, good morning.
- who: Diego
  say: Buenos días. Soy Diego. ¿Y tú?
  words:
  - w: Buenos
    means: good
  - w: días
    means: days
  - w: Soy
    means: I am
  - w: Diego
    means: Diego
  - w: "Y"
    means: and
  - w: tú
    means: you
  means: Good morning. I am Diego. And you?
- who: Ana
  say: Me llamo Ana. Mucho gusto.
  words:
  - w: Me
    means: myself
  - w: llamo
    means: I call
  - w: Ana
    means: Ana
  - w: Mucho
    means: much
  - w: gusto
    means: pleasure
  means: My name is Ana. Nice to meet you.
- who: Diego
  say: Encantado, Ana.
  words:
  - w: Encantado
    means: delighted
  - w: Ana
    means: Ana
  means: Pleased to meet you, Ana.
```

## Worked example

```quarry-example
id: spanish-1/first-meeting/pleased-to-meet-you/example/answer-an-introduction
title: Answer an introduction
q: 'You are a woman named Sara. A man says: *Hola*, *me llamo Luis*. *Mucho gusto*. Answer him and give your name.'
steps:
- do: Answer his *Mucho gusto* with *Igualmente*.
  because: '*Igualmente* returns what the other person said, and it fits any speaker.'
- do: Or answer with *Encantada*, ending in a.
  because: You are a woman, and the ending follows the speaker. Luis being a man changes nothing.
- do: 'Give your name: *Soy Sara*.'
  because: He gave his name and does not know yours.
a: '*Igualmente. Soy Sara*.'
```

## The trap

Wrong: a woman says *Encantado* because she is speaking to a man. Right: a woman says *Encantada* to anyone. English “pleased” has one form, so learners match the ending to the listener. The ending is about you. *Mucho gusto* never changes, so it is the safe answer while the endings are new.

## Reminders

```quarry-remind
- skill: Ask someone's name
  text: 'Names come first: *¿Cómo te llamas?* *Me llamo Ana*. The answer of this lesson comes right after.'
```

## Practice

```quarry-practice
- id: spanish-1/first-meeting/pleased-to-meet-you/practice/after-a-name
  kind: pick
  q: 'Marco hears: *Me llamo Ana*. How does he say that he is pleased to meet her?'
  options:
  - Mucho gusto.
  - ¿Y tú?
  - Buenas noches.
  a: Mucho gusto.
  target: true
  why: '*Mucho gusto* answers an introduction.'
- id: spanish-1/first-meeting/pleased-to-meet-you/practice/woman-speaks
  kind: pick
  q: Lucía is a woman. Which form does she say?
  options:
  - Encantada.
  - Encantado.
  a: Encantada.
  target: true
  why: 'The ending follows the speaker: a for a woman.'
- id: spanish-1/first-meeting/pleased-to-meet-you/practice/man-to-woman
  kind: pick
  q: Diego is a man. He meets Elena, a woman. Which form does Diego say?
  options:
  - Encantado.
  - Encantada.
  a: Encantado.
  target: true
  why: 'Diego speaks, so the ending is his: o. Elena does not change it.'
- id: spanish-1/first-meeting/pleased-to-meet-you/practice/return-it
  kind: pick
  q: Someone says *Mucho gusto* to you. Which answer returns it?
  options:
  - Igualmente.
  - Hola.
  - Me llamo.
  a: Igualmente.
  target: true
  why: '*Igualmente* means “likewise”.'
- id: spanish-1/first-meeting/pleased-to-meet-you/practice/order-soy-marco-mucho-gusto
  kind: order
  q: 'Put the words in order: I am Marco. Nice to meet you.'
  tiles:
  - gusto.
  - Marco.
  - Mucho
  - Soy
  a: Soy Marco. Mucho gusto.
  why: The name first, then the phrase of pleasure.
- id: spanish-1/first-meeting/pleased-to-meet-you/practice/type-mucho-gusto
  kind: type
  q: 'Write the two-word phrase that starts with *Mucho*: Nice to meet you.'
  a: Mucho gusto.
  target: true
  why: '*Mucho gusto* is the same for a man and a woman.'
- id: spanish-1/first-meeting/pleased-to-meet-you/practice/hear-encantada-diego
  kind: hear
  q: Write what you hear.
  sentence: spanish-1/first-meeting/pleased-to-meet-you/say/encantada-diego
  why: 'Listen to the last vowel of the first word: a. The comma stands before the name of the person she speaks to.'
- id: spanish-1/first-meeting/pleased-to-meet-you/practice/say-mucho-gusto
  kind: say
  q: 'Say it aloud, starting with *Mucho*: nice to meet you.'
  sentence: spanish-1/first-meeting/pleased-to-meet-you/say/mucho-gusto
  why: Both u sounds are like the u of rule, and the ch is the ch of church.
- id: spanish-1/first-meeting/pleased-to-meet-you/practice/say-igualmente
  kind: say
  q: 'Say the four-syllable word aloud: likewise.'
  sentence: spanish-1/first-meeting/pleased-to-meet-you/say/igualmente
  why: 'Four syllables: *i*, *gual*, *men*, *te*. Press on *gual* and on *men*.'
```

## Flash cards

```quarry-flash
- id: spanish-1/first-meeting/pleased-to-meet-you/flash/nice-to-meet-you
  q: nice to meet you
  a: mucho gusto
  target: a
- id: spanish-1/first-meeting/pleased-to-meet-you/flash/encantada
  q: encantada
  a: pleased to meet you, said by a woman
  target: q
- id: spanish-1/first-meeting/pleased-to-meet-you/flash/said-by-a-man
  q: one word for pleased to meet you, said by a man
  a: encantado
  target: a
- id: spanish-1/first-meeting/pleased-to-meet-you/flash/igualmente
  q: igualmente
  a: likewise
  target: q
- id: spanish-1/first-meeting/pleased-to-meet-you/flash/word-for-word
  q: '*Mucho gusto*, word for word'
  a: much pleasure
```

## Quick checks

```quarry-quick
- id: spanish-1/first-meeting/pleased-to-meet-you/quick/who-decides
  q: 'Who decides between *encantado* and *encantada*: the speaker or the listener?'
  a: The speaker.
  why: The word describes the person who is pleased, in the masculine or the feminine. [src:dle-encantado]
  cite: dle-encantado
- id: spanish-1/first-meeting/pleased-to-meet-you/quick/gusto-fixed
  q: Does *mucho gusto* change for a man or a woman?
  a: No.
  why: It is a fixed phrase of courtesy for answering an introduction. [src:dle-gusto]
  cite: dle-gusto
- id: spanish-1/first-meeting/pleased-to-meet-you/quick/igualmente
  q: What does *igualmente* do?
  a: It returns what the other person has said to you.
  why: It is often used to answer someone with the same thing they said. [src:dle-igualmente]
  cite: dle-igualmente
```
