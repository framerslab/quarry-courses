---
id: "117a8aa4-c8d9-57ce-ae7f-d4cde8e62707"
slug: ask-a-name
title: Ask someone's name
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: spanish-1/first-meeting/ask-a-name
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: audaz-vos
    publisher: Audaz Revista
    title: 'Argentine Spanish: Why Vos Is Easier Than Tú'
    url: https://audazrevista.com/argentine-spanish-vos-voseo-guide/
    license: © Audaz Revista. Cited for facts, in our own words.
    section: the answer on using tú in Argentina
    accessed: "2026-12-31"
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
  - id: dpd-usted
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: usted'
    url: https://www.rae.es/dpd/usted
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'usted, point 4: formal treatment'
    accessed: "2026-12-31"
  - id: dpd-voseo
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: voseo'
    url: https://www.rae.es/dpd/voseo
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: "2.1.1 vos as subject; 2.3 where vos is used"
    accessed: "2026-12-31"
---

# Ask someone's name

## In plain words

To ask a person's name, say *¿Cómo te llamas?* It means “what is your name”, and word for word it says “how do you call yourself”. This is the informal form, for a friend or for a person your age in a relaxed place. The formal one, often used with an older stranger or in a formal meeting, opens the next unit [src:dpd-usted].

Once you have given your own name, two short words ask the other person for theirs [src:cervantes-functions]: *¿Y tú?* They mean “and you?” Here *y* is a word of its own, and it is said like the i of machine [src:cervantes-spelling].

A written question in Spanish has a mark at each end: ¿ opens it and ? closes it [src:cervantes-spelling]. The melody of a question is also its own, so copy the model voice when you say it [src:cervantes-pronunciation].

## The pattern

```quarry-pattern
slots:
- name: how
  say: ¿Cómo
  gloss: how
- name: yourself
  say: te
  gloss: yourself
- name: call
  say: llamas?
  gloss: you call
note: '*Llamo* is “I call” and *llamas* is “you call”. In names, *me* goes with *llamo* and *te* goes with *llamas*.'
sentence: spanish-1/first-meeting/ask-a-name/say/como-te-llamas
```

## Sentences

```quarry-sentences
- id: spanish-1/first-meeting/ask-a-name/say/como-te-llamas
  say: ¿Cómo te llamas?
  words:
  - w: Cómo
    means: how
  - w: te
    means: yourself
  - w: llamas
    means: you call
  means: What is your name?
- id: spanish-1/first-meeting/ask-a-name/say/me-llamo-lucia-y-tu
  say: Me llamo Lucía. ¿Y tú?
  words:
  - w: Me
    means: myself
  - w: llamo
    means: I call
  - w: Lucía
    means: Lucía
  - w: "Y"
    means: and
  - w: tú
    means: you
  means: My name is Lucía. And you?
- id: spanish-1/first-meeting/ask-a-name/say/y-tu
  say: ¿Y tú?
  words:
  - w: "Y"
    means: and
  - w: tú
    means: you
  means: And you?
- id: spanish-1/first-meeting/ask-a-name/say/hola-como-te-llamas
  say: Hola, ¿cómo te llamas?
  words:
  - w: Hola
    means: hello
  - w: cómo
    means: how
  - w: te
    means: yourself
  - w: llamas
    means: you call
  means: Hi, what is your name?
- id: spanish-1/first-meeting/ask-a-name/say/soy-marco-y-tu
  say: Soy Marco. ¿Y tú?
  words:
  - w: Soy
    means: I am
  - w: Marco
    means: Marco
  - w: "Y"
    means: and
  - w: tú
    means: you
  means: I am Marco. And you?
- id: spanish-1/first-meeting/ask-a-name/say/y-tu-como-te-llamas
  say: Y tú, ¿cómo te llamas?
  words:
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
  means: And you, what is your name?
  note: The marks stand around the question itself. After *Y tú*, the word *cómo* has a small letter.
```

## Why it works

*Cómo* means “how”, so word for word the question asks how you call yourself, and *Me llamo* answers it in the same terms. The verb changes its ending with the person, *llamo* for “I” and *llamas* for “you”, and the small word changes with it, *me* for “myself” and *te* for “yourself” [src:cervantes-grammar]. *Cómo* carries a written accent because it is a question word, and *tú* carries one when it means “you” [src:cervantes-spelling]. In Argentina, Uruguay, Paraguay and much of Central America many people say *vos* to a friend, so there you will hear *¿Cómo te llamás?* and *¿Y vos?* [src:dpd-voseo]. If you say *tú* in Argentina, you will be understood [src:audaz-vos].

## The rule

Ask *¿Cómo te llamas?* Answer with *Me llamo* or *Soy* and your name [src:cervantes-functions]. Add *¿Y tú?* to ask for the other person's name [src:cervantes-functions]. In writing, open the question with ¿ and close it with ? [src:cervantes-spelling].

## Dialogue

```quarry-dialogue
title: Two guests at a neighbor's party
lines:
- who: Lucía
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
  say: Hola. ¿Cómo te llamas?
  words:
  - w: Hola
    means: hello
  - w: Cómo
    means: how
  - w: te
    means: yourself
  - w: llamas
    means: you call
  means: Hi. What is your name?
- who: Lucía
  say: Me llamo Lucía. ¿Y tú?
  words:
  - w: Me
    means: myself
  - w: llamo
    means: I call
  - w: Lucía
    means: Lucía
  - w: "Y"
    means: and
  - w: tú
    means: you
  means: My name is Lucía. And you?
- who: Marco
  say: Soy Marco.
  words:
  - w: Soy
    means: I am
  - w: Marco
    means: Marco
  means: I am Marco.
```

## Worked example

```quarry-example
id: spanish-1/first-meeting/ask-a-name/example/learn-the-name-of-another-guest-at-a-party
title: Learn the name of another guest at a party
q: At a party, a woman your age says *Hola*. Greet her, say that you are Kim, and find out her name.
steps:
- do: 'Answer the greeting: *Hola*.'
  because: A greeting is answered with a greeting.
- do: 'Give your name: *Soy Kim*.'
  because: '*Soy* and the name is the short way to say who you are.'
- do: Ask for hers with *¿Y tú?*
  because: You have said your name, so two words are enough.
- do: 'If you had not given your name first, ask the full question: *¿Cómo te llamas?*'
  because: '*¿Y tú?* asks for the same thing you have said, so something has to come before it.'
a: '*Hola. Soy Kim. ¿Y tú?*'
```

## The trap

Wrong: *Cómo te llamas?* Right: *¿Cómo te llamas?* English marks a question only at its end, so the opening ¿ is the mark learners forget. To notice it, look at the first character of every question you write. On a phone, hold the ? key to find ¿.

## Reminders

```quarry-remind
- skill: Say your name
  text: The answer to *¿Cómo te llamas?* is *Me llamo* or *Soy* and your name.
```

## Practice

```quarry-practice
- id: spanish-1/first-meeting/ask-a-name/practice/answer-to-question
  kind: pick
  q: 'Someone asks: *¿Cómo te llamas?* Which answer fits?'
  options:
  - Me llamo Ana.
  - Buenas tardes.
  - ¿Y tú?
  a: Me llamo Ana.
  target: true
  why: The question asks for a name, and *Me llamo* gives one.
- id: spanish-1/first-meeting/ask-a-name/practice/written-correctly
  kind: pick
  q: Which question is written correctly?
  options:
  - ¿Cómo te llamas?
  - Cómo te llamas?
  - ¿Como te llamas?
  a: ¿Cómo te llamas?
  why: It needs both marks, and *cómo* needs its accent.
  target: true
- id: spanish-1/first-meeting/ask-a-name/practice/two-words-back
  kind: pick
  q: You said your name. Which two words ask the other person for theirs?
  options:
  - ¿Y tú?
  - Me llamo.
  - Hola.
  a: ¿Y tú?
  target: true
  why: '*Y* is “and”, *tú* is “you”: “and you?”'
- id: spanish-1/first-meeting/ask-a-name/practice/te-with-llamas
  kind: pick
  q: 'You ask a person for their name: *¿Cómo* ... *llamas?* Which small word is missing?'
  options:
  - me
  - te
  a: te
  target: true
  why: '*Te* goes with *llamas*, as *me* goes with *llamo*.'
- id: spanish-1/first-meeting/ask-a-name/practice/order-como-te-llamas
  kind: order
  q: 'Put the words in order: what is your name?'
  tiles:
  - te
  - ¿Cómo
  - llamas?
  a: ¿Cómo te llamas?
  why: '*Cómo* opens the question, *te* comes before the verb.'
- id: spanish-1/first-meeting/ask-a-name/practice/order-me-llamo-lucia-y-tu
  kind: order
  q: 'Put the words in order: my name is Lucía. And you?'
  tiles:
  - ¿Y
  - Lucía.
  - llamo
  - tú?
  - Me
  a: Me llamo Lucía. ¿Y tú?
  why: First the name, then the question to the other person.
- id: spanish-1/first-meeting/ask-a-name/practice/type-question
  kind: type
  q: 'Write the three-word question you ask a friend of a friend, with the *tú* form: What is your name? Start with *Cómo*.'
  a: ¿Cómo te llamas?
  target: true
  why: Open with ¿, write the accent on *cómo*, close with ?.
- id: spanish-1/first-meeting/ask-a-name/practice/hear-hola-como-te-llamas
  kind: hear
  q: Write what you hear.
  sentence: spanish-1/first-meeting/ask-a-name/say/hola-como-te-llamas
  why: After *Hola* and a comma, the question starts with a small c.
- id: spanish-1/first-meeting/ask-a-name/practice/say-como-te-llamas
  kind: say
  q: 'Say it aloud to a friend of a friend, and copy the melody of the model voice: what is your name?'
  sentence: spanish-1/first-meeting/ask-a-name/say/como-te-llamas
  why: The press of the voice is on the first syllable of *cómo* and on the first a of *llamas*.
- id: spanish-1/first-meeting/ask-a-name/practice/say-soy-marco-y-tu
  kind: say
  q: 'Say it aloud: I am Marco. And you? Then say it once more with your own name.'
  sentence: spanish-1/first-meeting/ask-a-name/say/soy-marco-y-tu
  why: Two short sentences. Let the second one sound like a question.
```

## Flash cards

```quarry-flash
- id: spanish-1/first-meeting/ask-a-name/flash/what-is-your-name
  q: What is your name?
  a: ¿Cómo te llamas?
  target: a
- id: spanish-1/first-meeting/ask-a-name/flash/y-tu
  q: ¿Y tú?
  a: And you?
  target: q
- id: spanish-1/first-meeting/ask-a-name/flash/y
  q: "y"
  a: and
  target: q
- id: spanish-1/first-meeting/ask-a-name/flash/you
  q: 'you, as in: And you?'
  a: tú
  target: a
- id: spanish-1/first-meeting/ask-a-name/flash/opening-mark
  q: the mark that opens a question
  a: ¿
- id: spanish-1/first-meeting/ask-a-name/flash/como
  q: cómo
  a: how
  target: q
```

## Quick checks

```quarry-quick
- id: spanish-1/first-meeting/ask-a-name/quick/two-marks
  q: Which two marks does a written Spanish question need?
  a: ¿ at the start and ? at the end.
  why: Both the opening and the closing mark are required. [src:cervantes-spelling]
  cite: cervantes-spelling
- id: spanish-1/first-meeting/ask-a-name/quick/y-tu
  q: What does *¿Y tú?* do in a conversation?
  a: It asks the other person for the same thing you have said about yourself.
  why: It can follow your own name or your answer to a question. [src:cervantes-functions]
  cite: cervantes-functions
- id: spanish-1/first-meeting/ask-a-name/quick/accent-on-como
  q: Why does *cómo* have an accent mark in *¿Cómo te llamas?*
  a: Because it is a question word.
  why: '*Cómo* is written with an accent when it asks a question. [src:cervantes-spelling]'
  cite: cervantes-spelling
```
