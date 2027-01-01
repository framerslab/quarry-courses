---
id: aeb9573c-f549-5cef-a30d-e9219d100872
slug: how-are-you
title: Ask how someone is and answer
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: spanish-1/first-meeting/how-are-you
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
  - id: cervantes-pronunciation
    publisher: Instituto Cervantes
    title: 'Plan curricular del Instituto Cervantes: Pronunciación, inventario A1-A2'
    url: https://cvc.cervantes.es/ensenanza/biblioteca_ele/plan_curricular/niveles/03_pronunciacion_inventario_a1-a2.htm
    license: © Instituto Cervantes. All rights reserved. Cited for facts, in our own words.
    section: "2.3 the melody of questions; 2.4 the melody of greetings; 5.2 the consonants, with and without the th sound"
    accessed: "2026-12-31"
  - id: dpd-estar
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: estar'
    url: https://www.rae.es/dpd/estar
    accessed: "2026-12-31"
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'estar, points 2 and 3: when estar is used and when ser is'
  - id: dpd-seseo
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: seseo'
    url: https://www.rae.es/dpd/seseo
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: seseo, points 1 and 2
    accessed: "2026-12-31"
  - id: dpd-tilde
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: tilde'
    url: https://www.rae.es/dpd/tilde
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: "1.2 general rules; 2.1.3 where the accent goes in a diphthong; 2.3.2 two vowels in separate syllables, as in días; 3 the accent that tells words apart"
    accessed: "2026-12-31"
  - id: wiktionary-mas-o-menos
    publisher: Wiktionary
    title: más o menos
    url: https://en.wiktionary.org/wiki/m%C3%A1s_o_menos
    accessed: "2026-12-31"
    license: CC BY-SA 4.0. Cited for facts, in our own words.
    section: Spanish, adverb, sense 2
---

# Ask how someone is and answer

## In plain words

To ask a friend how they are, say *¿Cómo estás?* A usual answer is *Bien, gracias*, “fine, thanks” [src:cervantes-functions].

Then return the question with *¿Y tú?* A shorter way to ask is *¿Qué tal?*, which often follows *Hola* as part of the greeting [src:cervantes-functions].

Two more answers are *Muy bien*, “very well”, and *Más o menos*, “so-so”.

## The pattern

```quarry-pattern
slots:
- name: how
  say: ¿Cómo
  gloss: how
- name: you are
  say: estás?
  gloss: you are
note: '*Estás* ends in s, as *llamas* does. In both, the s goes with *tú*.'
sentence: spanish-1/first-meeting/how-are-you/say/como-estas
```

## Sentences

```quarry-sentences
- id: spanish-1/first-meeting/how-are-you/say/como-estas
  say: ¿Cómo estás?
  words:
  - w: Cómo
    means: how
  - w: estás
    means: you are
  means: How are you?
- id: spanish-1/first-meeting/how-are-you/say/bien-gracias
  say: Bien, gracias.
  words:
  - w: Bien
    means: well
  - w: gracias
    means: thanks
  means: Fine, thanks.
- id: spanish-1/first-meeting/how-are-you/say/bien-gracias-y-tu
  say: Bien, gracias. ¿Y tú?
  words:
  - w: Bien
    means: well
  - w: gracias
    means: thanks
  - w: "Y"
    means: and
  - w: tú
    means: you
  means: Fine, thanks. And you?
- id: spanish-1/first-meeting/how-are-you/say/muy-bien-gracias
  say: Muy bien, gracias.
  words:
  - w: Muy
    means: very
  - w: bien
    means: well
  - w: gracias
    means: thanks
  means: Very well, thanks.
- id: spanish-1/first-meeting/how-are-you/say/mas-o-menos
  say: Más o menos.
  words:
  - w: Más
    means: more
  - w: o
    means: or
  - w: menos
    means: less
  means: So-so.
- id: spanish-1/first-meeting/how-are-you/say/hola-que-tal
  say: Hola, ¿qué tal?
  words:
  - w: Hola
    means: hello
  - w: qué
    means: what
  - w: tal
    means: such; with *qué*, how is it going
  means: Hi, how is it going?
  note: '*Qué* is said ke, with a silent u. *Qué tal* is a fixed phrase that asks how things are, so learn it whole.'
- id: spanish-1/first-meeting/how-are-you/say/hola-ana-como-estas
  say: Hola, Ana. ¿Cómo estás?
  words:
  - w: Hola
    means: hello
  - w: Ana
    means: Ana
  - w: Cómo
    means: how
  - w: estás
    means: you are
  means: Hi, Ana. How are you?
```

## Why it works

The question belongs to the greeting, as “how are you” does in English, and a short answer with thanks is usual [src:cervantes-functions]. *Estás* comes from *estar*, the verb Spanish uses for the state someone is in, and so for how they are doing [src:dpd-estar]. A later unit comes back to it. *Estás* has two syllables, is stressed on the last one and ends in a vowel and s, and words of that shape are written with an accent [src:dpd-tilde]. In Latin America the c of *gracias* is generally said like s [src:dpd-seseo]. In most of Spain it is said like the th of think [src:cervantes-pronunciation].

## The rule

Ask *¿Cómo estás?* or *¿Qué tal?* Answer *Bien*, *Muy bien* or *Más o menos* [src:wiktionary-mas-o-menos], and add *gracias* [src:cervantes-functions]. Return the question with *¿Y tú?* [src:cervantes-functions]

## Dialogue

```quarry-dialogue
title: Two friends meet in the street
lines:
- who: Lucía
  say: Hola, Marco.
  words:
  - w: Hola
    means: hello
  - w: Marco
    means: Marco
  means: Hi, Marco.
- who: Marco
  say: Hola, Lucía. ¿Cómo estás?
  words:
  - w: Hola
    means: hello
  - w: Lucía
    means: Lucía
  - w: Cómo
    means: how
  - w: estás
    means: you are
  means: Hi, Lucía. How are you?
- who: Lucía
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
- who: Marco
  say: Bien, gracias.
  words:
  - w: Bien
    means: well
  - w: gracias
    means: thanks
  means: Fine, thanks.
```

## Worked example

```quarry-example
id: spanish-1/first-meeting/how-are-you/example/answer-and-return-the-question
title: Answer and return the question
q: 'A coworker says: *Hola, ¿qué tal?* You feel fine. Answer and ask back.'
steps:
- do: 'Greet back: *Hola*.'
  because: A greeting is answered with a greeting.
- do: 'Give a short answer: *Bien*.'
  because: '*¿Qué tal?* asks the same thing as *¿Cómo estás?*, and one word answers both.'
- do: Add *gracias*.
  because: Thanking the person for asking is the polite habit.
- do: 'Return it: *¿Y tú?*'
  because: Two words send the same question back.
a: '*Hola. Bien, gracias. ¿Y tú?*'
```

## The trap

Wrong: *Soy bien*. Right: *Bien, gracias*. English says “I am fine”, and you know *soy* for “I am”, so *Soy bien* comes out. *Soy* tells who you are, and for how you are Spanish has another verb, *estar* [src:dpd-estar]. The one word *bien* is enough for now, and a later unit teaches the full sentence. To notice the mistake, ask yourself whether the sentence gives a name or a state.

## Reminders

```quarry-remind
- skill: Ask someone's name
  text: '*¿Y tú?* does the same work here: it returns the question.'
```

## Practice

```quarry-practice
- id: spanish-1/first-meeting/how-are-you/practice/answer-fits
  kind: pick
  q: 'A friend says: *¿Cómo estás?* Which answer fits?'
  options:
  - Bien, gracias.
  - Me llamo Ana.
  - Igualmente.
  a: Bien, gracias.
  target: true
  why: The question asks how you are, and *bien* answers it.
- id: spanish-1/first-meeting/how-are-you/practice/looser-way
  kind: pick
  q: You meet a friend and speak first. After *Hola*, which short question asks how things are?
  options:
  - ¿Qué tal?
  - ¿Y tú?
  - ¿Cómo te llamas?
  a: ¿Qué tal?
  target: true
  why: '*¿Qué tal?* often follows *Hola* and can open the talk. *¿Y tú?* needs something said before it.'
- id: spanish-1/first-meeting/how-are-you/practice/so-so
  kind: pick
  q: You feel so-so. Which answer fits?
  options:
  - Más o menos.
  - Muy bien.
  - Mucho gusto.
  a: Más o menos.
  target: true
  why: 'Word for word: “more or less”.'
- id: spanish-1/first-meeting/how-are-you/practice/not-soy-bien
  kind: pick
  q: Three people answer *¿Cómo estás?* One answer has a mistake. Which one?
  options:
  - Muy bien.
  - Soy bien.
  - Más o menos.
  a: Soy bien.
  target: true
  why: '*Soy* gives a name or says who you are. It does not say how you are.'
- id: spanish-1/first-meeting/how-are-you/practice/order-bien-gracias-y-tu
  kind: order
  q: 'Put the words in order: fine, thanks. And you?'
  tiles:
  - gracias.
  - ¿Y
  - Bien,
  - tú?
  a: Bien, gracias. ¿Y tú?
  why: The answer, the thanks, then the question back.
- id: spanish-1/first-meeting/how-are-you/practice/type-como-estas
  kind: type
  q: 'Write the two-word question to a friend: How are you? Use *cómo* and *estás*.'
  a: ¿Cómo estás?
  target: true
  why: 'Two marks and two accents: on *cómo* and on *estás*.'
- id: spanish-1/first-meeting/how-are-you/practice/type-muy-bien-gracias
  kind: type
  q: 'Write it in three words: Very well, thanks.'
  a: Muy bien, gracias.
  target: true
  why: '*Muy* goes in front of *bien*.'
  accept:
  - Gracias, muy bien.
- id: spanish-1/first-meeting/how-are-you/practice/hear-hola-que-tal
  kind: hear
  q: Write what you hear.
  sentence: spanish-1/first-meeting/how-are-you/say/hola-que-tal
  why: '*Qué* is said ke: the u is silent. It has an accent because it is a question word.'
- id: spanish-1/first-meeting/how-are-you/practice/say-como-estas
  kind: say
  q: 'Say it aloud, starting with *Cómo*, and copy the melody of the model voice: how are you?'
  sentence: spanish-1/first-meeting/how-are-you/say/como-estas
  why: Press on the last syllable of *estás*.
- id: spanish-1/first-meeting/how-are-you/practice/say-bien-gracias-y-tu
  kind: say
  q: 'Say it aloud: fine, thanks. And you?'
  sentence: spanish-1/first-meeting/how-are-you/say/bien-gracias-y-tu
  why: '*Gracias* has two syllables: *gra* and *cias*.'
```

## Flash cards

```quarry-flash
- id: spanish-1/first-meeting/how-are-you/flash/how-are-you
  q: How are you? To a friend.
  a: ¿Cómo estás?
  target: a
- id: spanish-1/first-meeting/how-are-you/flash/que-tal
  q: ¿Qué tal?
  a: How is it going?
  target: q
- id: spanish-1/first-meeting/how-are-you/flash/fine-thanks
  q: fine, thanks
  a: bien, gracias
  target: a
- id: spanish-1/first-meeting/how-are-you/flash/muy-bien
  q: muy bien
  a: very well
  target: q
- id: spanish-1/first-meeting/how-are-you/flash/so-so
  q: so-so
  a: más o menos
  target: a
- id: spanish-1/first-meeting/how-are-you/flash/gracias
  q: gracias
  a: thanks, thank you
  target: q
```

## Quick checks

```quarry-quick
- id: spanish-1/first-meeting/how-are-you/quick/two-ways-to-ask
  q: Name two ways to ask a friend how they are.
  a: '*¿Cómo estás?* and *¿Qué tal?*'
  why: Both follow *hola* as part of a greeting. [src:cervantes-functions]
  cite: cervantes-functions
- id: spanish-1/first-meeting/how-are-you/quick/add-gracias
  q: What do you add after *Bien* to be polite?
  a: '*Gracias*.'
  why: The usual reply to the greeting question is *bien* or *muy bien*, and then *gracias*. [src:cervantes-functions]
  cite: cervantes-functions
- id: spanish-1/first-meeting/how-are-you/quick/accent-on-estas
  q: Why is *estás* written with an accent?
  a: Its stress falls on the last syllable and it ends in s.
  why: A word of two or more syllables with the stress on the last one takes a written accent when it ends in a vowel, or in n or s after a vowel. [src:dpd-tilde]
  cite: dpd-tilde
```
