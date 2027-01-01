---
id: "236f6aeb-d934-5468-be63-53994db67fe5"
slug: languages-you-speak
title: Say what languages you speak
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: spanish-1/about-you/languages-you-speak
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: dle-poco
    publisher: Real Academia Española
    title: 'Diccionario de la lengua española: poco'
    url: https://dle.rae.es/poco
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: poco, sense 3 and the expression un poco
    accessed: "2027-01-01"
  - id: dpd-espanol
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: español'
    url: https://www.rae.es/dpd/espa%C3%B1ol
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'español, point 1: español and castellano'
    accessed: "2027-01-01"
  - id: dpd-h
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: h'
    url: https://www.rae.es/dpd/h
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: the letter h, point 2
    accessed: "2027-01-01"
  - id: dpd-mayusculas
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: mayúsculas'
    url: https://www.rae.es/dpd/may%C3%BAsculas
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'mayúsculas, points 5.4.4 and 5.4.5: nationalities and languages take a small letter'
    accessed: "2027-01-01"
  - id: dpd-tilde
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: tilde'
    url: https://www.rae.es/dpd/tilde
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: "1.2 general rules; 3 the accent that tells words apart"
    accessed: "2027-01-01"
  - id: mhcc-ar-verbs
    publisher: Mt. Hood Community College
    title: 'First Year Spanish 1: AR ending verbs part 1'
    url: https://mhcc.pressbooks.pub/spa101/chapter/ar-ending-verbs-part-1/
    license: CC BY 4.0, Paul Eckhardt. Cited for facts, in our own words.
    section: the endings for I, tú and usted, verb forms that he, she and usted share, questions with no auxiliary, and negation
    accessed: "2027-01-01"
---

# Say what languages you speak

## In plain words

To say what languages you speak, say *Hablo* and the language. *Hablo inglés* means “I speak English”. If you speak only a little, put *un poco de*, “a little”, in front: *Hablo un poco de español* [src:dle-poco].

The end of the verb says who speaks. *Hablo* is “I speak”. *Hablas* goes with *tú*, and *habla* goes with *usted* [src:mhcc-ar-verbs]. So you ask a friend *¿Hablas español?* To ask politely, say *¿Habla usted español?* Both mean “do you speak Spanish?” Spanish uses no word for “do” here [src:mhcc-ar-verbs].

The h of *hablo* is silent, like the h of *hola* [src:dpd-h]. *Inglés*, *francés* and *portugués* are pressed on their last syllable and end in s, so they carry an accent [src:dpd-tilde]. Names of languages take a small letter [src:dpd-mayusculas].

## The pattern

```quarry-pattern
slots:
- name: I speak
  say: Hablo
  gloss: I speak
- name: how much
  say: un poco de
  gloss: a little
- name: language
  say: español
  gloss: Spanish
note: Leave out *un poco de* when you speak the language well.
sentence: spanish-1/about-you/languages-you-speak/say/hablo-un-poco-de-espanol
```

## Sentences

```quarry-sentences
- id: spanish-1/about-you/languages-you-speak/say/hablo-ingles
  say: Hablo inglés.
  words:
  - w: Hablo
    means: I speak
  - w: inglés
    means: English
  means: I speak English.
- id: spanish-1/about-you/languages-you-speak/say/hablo-un-poco-de-espanol
  say: Hablo un poco de español.
  words:
  - w: Hablo
    means: I speak
  - w: un
    means: a
  - w: poco
    means: little
  - w: de
    means: of
  - w: español
    means: Spanish
  means: I speak a little Spanish.
- id: spanish-1/about-you/languages-you-speak/say/hablas-espanol
  say: ¿Hablas español?
  words:
  - w: Hablas
    means: you speak
  - w: español
    means: Spanish
  means: Do you speak Spanish?
  note: To a friend, or to anyone you call *tú*.
- id: spanish-1/about-you/languages-you-speak/say/habla-usted-ingles
  say: ¿Habla usted inglés?
  words:
  - w: Habla
    means: speak
  - w: usted
    means: you
  - w: inglés
    means: English
  means: Do you speak English?
  note: To one person, politely.
- id: spanish-1/about-you/languages-you-speak/say/si-hablo-portugues
  say: Sí, hablo portugués.
  words:
  - w: Sí
    means: "yes"
  - w: hablo
    means: I speak
  - w: portugués
    means: Portuguese
  means: Yes, I speak Portuguese.
- id: spanish-1/about-you/languages-you-speak/say/soy-canadiense-hablo-ingles-y-frances
  say: Soy canadiense. Hablo inglés y francés.
  words:
  - w: Soy
    means: I am
  - w: canadiense
    means: Canadian
  - w: Hablo
    means: I speak
  - w: inglés
    means: English
  - w: "y"
    means: and
  - w: francés
    means: French
  means: I am Canadian. I speak English and French.
- id: spanish-1/about-you/languages-you-speak/say/hablo-espanol-y-un-poco-de-ingles
  say: Hablo español y un poco de inglés.
  words:
  - w: Hablo
    means: I speak
  - w: español
    means: Spanish
  - w: "y"
    means: and
  - w: un
    means: a
  - w: poco
    means: little
  - w: de
    means: of
  - w: inglés
    means: English
  means: I speak Spanish and a little English.
```

## Why it works

The ending of *hablo* belongs to “I” alone, so it needs no word for “I”. *Habla* goes with “he” and “she” too, as *está* does, and the situation shows that you mean *usted* [src:mhcc-ar-verbs]. You have met these endings before. *Me llamo* ends in o for “I”. *Te llamas* and *estás* end in s with *tú*. *Se llama* and *está* end in a vowel with *usted*. Many verbs follow *hablo* [src:mhcc-ar-verbs], and a later unit works with more of them.

The language has two names. *Español* is the one the academies recommend, and you will also hear *castellano*. Both are right [src:dpd-espanol].

## The rule

Say *hablo* for yourself, *hablas* with *tú* and *habla* with *usted* [src:mhcc-ar-verbs]. Put the language after the verb. For a little of a language, say *un poco de* in front of it [src:dle-poco]. Write languages with a small letter [src:dpd-mayusculas].

## Table

```quarry-table
caption: Three verbs you know, person by person
head:
- Who
- To speak
- To be called
- To be
rows:
- - I
  - hablo
  - me llamo
  - soy
- - you, with *tú*
  - hablas
  - te llamas
  - eres
- - you, with *usted*
  - habla
  - se llama
  - es
target:
- 1
- 2
- 3
```

## Dialogue

```quarry-dialogue
title: A visitor at an information desk
lines:
- who: Sam
  say: Buenos días. ¿Habla usted inglés?
  words:
  - w: Buenos
    means: good
  - w: días
    means: days
  - w: Habla
    means: speak
  - w: usted
    means: you
  - w: inglés
    means: English
  means: Good morning. Do you speak English?
- who: Rosa
  say: Sí, un poco. ¿Habla usted español?
  words:
  - w: Sí
    means: "yes"
  - w: un
    means: a
  - w: poco
    means: little
  - w: Habla
    means: speak
  - w: usted
    means: you
  - w: español
    means: Spanish
  means: Yes, a little. Do you speak Spanish?
- who: Sam
  say: Sí, hablo un poco de español.
  words:
  - w: Sí
    means: "yes"
  - w: hablo
    means: I speak
  - w: un
    means: a
  - w: poco
    means: little
  - w: de
    means: of
  - w: español
    means: Spanish
  means: Yes, I speak a little Spanish.
- who: Rosa
  say: Muy bien. ¿De dónde es usted?
  words:
  - w: Muy
    means: very
  - w: bien
    means: well
  - w: De
    means: from
  - w: dónde
    means: where
  - w: es
    means: are
  - w: usted
    means: you
  means: Very good. Where are you from?
- who: Sam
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
```

## Worked example

```quarry-example
id: spanish-1/about-you/languages-you-speak/example/say-how-much-you-speak
title: Say how much Spanish you speak
q: 'A new neighbor asks you: *¿Hablas español?* You speak a little. Say yes, and say how much in a full sentence.'
steps:
- do: Open with *Sí* and a comma.
  because: The question wants yes or no.
- do: Change *hablas* to *hablo*.
  because: The neighbor says “you speak”. You speak about yourself.
- do: Add *un poco de* before the language.
  because: You speak a little, and *de* joins *un poco* to *español*.
- do: Write *español* with a small letter.
  because: Spanish gives no capital to a language.
a: '*Sí, hablo un poco de español*.'
```

## The trap

*¿Hablas inglés?* Wrong: *Sí, hablas inglés*. Right: *Sí, hablo inglés*. In English the verb stays the same, “do you speak” and “I speak”, so learners send back the verb they heard. In Spanish *hablas* speaks of the other person [src:mhcc-ar-verbs]. To notice it, check the last letter of the verb. Your own form is *hablo*, with an o.

## Reminders

```quarry-remind
- skill: Speak politely with usted
  text: 'In *estás* and *hablas* the s at the end goes with *tú*. Without it they are ready for *usted*: *está*, *habla*.'
- skill: Say your nationality
  text: '*Español* is a man''s nationality and also a language. Both have a small letter.'
```

## Practice

```quarry-practice
- id: spanish-1/about-you/languages-you-speak/practice/verb-with-usted
  kind: pick
  q: 'You ask a client: ... *usted español?* Which word opens the question?'
  options:
  - ¿Hablas
  - ¿Hablo
  - ¿Habla
  a: ¿Habla
  target: true
  why: '*Habla* goes with *usted*.'
- id: spanish-1/about-you/languages-you-speak/practice/answer-hablas-ingles
  kind: pick
  q: 'A friend asks: *¿Hablas inglés?* You do. What do you answer?'
  options:
  - Sí, hablo inglés.
  - Sí, hablas inglés.
  - Sí, habla inglés.
  a: Sí, hablo inglés.
  target: true
  why: You speak about yourself, so the verb ends in o. *Hablas* goes with *tú*, and *habla* goes with *usted*.
- id: spanish-1/about-you/languages-you-speak/practice/written-correctly
  kind: pick
  q: Which sentence is written correctly?
  options:
  - Hablo Francés.
  - Hablo francés.
  - Hablo frances.
  a: Hablo francés.
  target: true
  why: The language has a small letter, and *francés* has its accent.
- id: spanish-1/about-you/languages-you-speak/practice/h-of-hablo
  kind: pick
  q: With which sound does *hablo* begin?
  options:
  - The sound a.
  - The h of hat.
  a: The sound a.
  why: The h is written and not said.
- id: spanish-1/about-you/languages-you-speak/practice/order-hablo-un-poco-de-espanol
  kind: order
  q: 'Put the words in order: I speak a little Spanish.'
  tiles:
  - poco
  - español.
  - Hablo
  - de
  - un
  a: Hablo un poco de español.
  why: The verb, then how much, then the language.
- id: spanish-1/about-you/languages-you-speak/practice/type-hablas-espanol
  kind: type
  q: 'You say *tú* to Lucía. Ask her in two words: do you speak Spanish? Use the verb you know from *hablo*, and the word *español*.'
  a: ¿Hablas español?
  target: true
  why: '*Hablas* goes with *tú*. No word for “do” is needed.'
- id: spanish-1/about-you/languages-you-speak/practice/type-hablo-ingles-y-frances
  kind: type
  q: 'Write in four words: I speak English and French. Start with *Hablo*, and name English first.'
  a: Hablo inglés y francés.
  target: true
  why: One verb is enough for the two languages, and *y* joins them.
- id: spanish-1/about-you/languages-you-speak/practice/hear-si-hablo-portugues
  kind: hear
  q: Write what you hear. It answers a question about a language.
  sentence: spanish-1/about-you/languages-you-speak/say/si-hablo-portugues
  why: '*Sí* and *portugués* both carry an accent.'
- id: spanish-1/about-you/languages-you-speak/practice/say-habla-usted-ingles
  kind: say
  q: 'Say it aloud, politely, with the word *usted*: do you speak English?'
  sentence: spanish-1/about-you/languages-you-speak/say/habla-usted-ingles
  why: Start with the vowel a. The a of *habla* and the u of *usted* follow each other with no stop.
- id: spanish-1/about-you/languages-you-speak/practice/say-hablo-espanol-y-un-poco-de-ingles
  kind: say
  q: 'Say it aloud: I speak Spanish and a little English. Then say which languages you speak.'
  sentence: spanish-1/about-you/languages-you-speak/say/hablo-espanol-y-un-poco-de-ingles
  why: Press on the last syllable of *español* and of *inglés*.
```

## Flash cards

```quarry-flash
- id: spanish-1/about-you/languages-you-speak/flash/hablo
  q: hablo
  a: I speak
  target: q
- id: spanish-1/about-you/languages-you-speak/flash/do-you-speak-spanish
  q: Do you speak Spanish? Two words, with the *tú* form
  a: ¿Hablas español?
  target: a
- id: spanish-1/about-you/languages-you-speak/flash/do-you-speak-english-polite
  q: Do you speak English? Three words, polite
  a: ¿Habla usted inglés?
  target: a
- id: spanish-1/about-you/languages-you-speak/flash/un-poco-de
  q: un poco de
  a: a little, in front of a language
  target: q
- id: spanish-1/about-you/languages-you-speak/flash/english-french-portuguese
  q: English, French, Portuguese
  a: inglés, francés, portugués
  target: a
- id: spanish-1/about-you/languages-you-speak/flash/ending-with-tu
  q: the last letter of the verb in *¿Hablas español?* and the person it shows
  a: s, for *tú*
```

## Quick checks

```quarry-quick
- id: spanish-1/about-you/languages-you-speak/quick/who-speaks
  q: '*Hablo español*. Who speaks Spanish: I, or you?'
  a: I.
  why: The ending o belongs to “I”. [src:mhcc-ar-verbs]
  cite: mhcc-ar-verbs
- id: spanish-1/about-you/languages-you-speak/quick/no-do
  q: Which word stands for “do” in *¿Hablas español?*
  a: None.
  why: Spanish asks with the verb itself and adds no helping verb. [src:mhcc-ar-verbs]
  cite: mhcc-ar-verbs
- id: spanish-1/about-you/languages-you-speak/quick/castellano
  q: Someone says *Hablo castellano*. Which language is it?
  a: Spanish.
  why: '*Castellano* and *español* both name the language. [src:dpd-espanol]'
  cite: dpd-espanol
```
