---
id: "0d48bdd6-d855-50e7-8807-9ebbe67cfc1f"
slug: your-nationality
title: Say your nationality
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: spanish-1/about-you/your-nationality
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: cervantes-grammar
    publisher: Instituto Cervantes
    title: 'Plan curricular del Instituto Cervantes: Gramática, inventario A1-A2'
    url: https://cvc.cervantes.es/ensenanza/biblioteca_ele/plan_curricular/niveles/02_gramatica_inventario_a1-a2.htm
    license: © Instituto Cervantes. All rights reserved. Cited for facts, in our own words.
    section: "2.2 the gender of the adjective; 12.1 ser for origin, nationality and work; 13.3 questions, and statements with de; 14.1 and 14.3 y, e and pero"
    accessed: "2027-01-01"
  - id: dle-canadiense
    publisher: Real Academia Española
    title: 'Diccionario de la lengua española: canadiense'
    url: https://dle.rae.es/canadiense
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'canadiense: the entry gives one form, where mexicano has mexicano, mexicana'
    accessed: "2027-01-01"
  - id: dle-estadounidense
    publisher: Real Academia Española
    title: 'Diccionario de la lengua española: estadounidense'
    url: https://dle.rae.es/estadounidense
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'estadounidense, sense 1: one form for a man and a woman'
    accessed: "2027-01-01"
  - id: dpd-eeuu
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: Estados Unidos'
    url: https://www.rae.es/dpd/Estados%20Unidos
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'Estados Unidos, points 1, 3 and 4: the article and the words for the nationality'
    accessed: "2027-01-01"
  - id: dpd-mayusculas
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: mayúsculas'
    url: https://www.rae.es/dpd/may%C3%BAsculas
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'mayúsculas, points 5.4.4 and 5.4.5: nationalities and languages take a small letter'
    accessed: "2027-01-01"
  - id: dpd-si
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: sí'
    url: https://www.rae.es/dpd/s%C3%AD
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: sí, point 1
    accessed: "2027-01-01"
  - id: gtg-concordancia
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Glosario de términos gramaticales: concordancia'
    url: https://www.rae.es/gtg/concordancia
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'concordancia: an adjective agrees with its noun and with the subject it describes'
    accessed: "2027-01-01"
  - id: mhcc-questions
    publisher: Mt. Hood Community College
    title: 'First Year Spanish 1: Asking questions'
    url: https://mhcc.pressbooks.pub/spa101/chapter/asking-questions/
    license: CC BY 4.0, Paul Eckhardt. Cited for facts, in our own words.
    section: questions by the voice, no said twice in an answer, and the question words
    accessed: "2027-01-01"
  - id: uw-intonation
    publisher: University of Washington
    title: 'I''m All Ears: Intonation'
    url: https://uw.pressbooks.pub/jorgestextbook/chapter/5-3-intonation/
    license: CC BY-NC-ND 4.0. Cited for facts, in our own words.
    section: 'yes or no questions: the voice alone marks them'
    accessed: "2027-01-01"
---

# Say your nationality

## In plain words

To say your nationality, say *Soy* and the word for it [src:cervantes-grammar]. *Soy mexicana* means “I am Mexican”, and a woman is speaking. A man says *Soy mexicano*.

Three of the six in this lesson end in o for a man and in a for a woman: *mexicano*, *colombiano* and *peruano*. *Español* ends in l, and a woman adds an a: *española* [src:cervantes-grammar]. The other two end in e and stay the same for both: *estadounidense*, “from the United States” [src:dle-estadounidense], and *canadiense*, “Canadian” [src:dle-canadiense]. All of them have a small letter [src:dpd-mayusculas].

To ask a yes or no question, keep the words of the statement and change the voice [src:uw-intonation]. *Eres español* says “you are Spanish”. *¿Eres español?* asks it, and the voice often rises at the end [src:mhcc-questions]. To say yes, say *Sí* [src:dpd-si].

## The pattern

```quarry-pattern
slots:
- name: I am
  say: Soy
  gloss: I am
- name: nationality
  say: mexicana
  gloss: Mexican, of a woman
note: A woman says *mexicana*, a man *mexicano*.
sentence: spanish-1/about-you/your-nationality/say/soy-mexicana
```

## Sentences

```quarry-sentences
- id: spanish-1/about-you/your-nationality/say/soy-mexicana
  say: Soy mexicana.
  words:
  - w: Soy
    means: I am
  - w: mexicana
    means: Mexican
  means: I am Mexican.
  note: A woman is speaking.
- id: spanish-1/about-you/your-nationality/say/soy-mexicano
  say: Soy mexicano.
  words:
  - w: Soy
    means: I am
  - w: mexicano
    means: Mexican
  means: I am Mexican.
  note: A man is speaking.
- id: spanish-1/about-you/your-nationality/say/eres-espanol
  say: ¿Eres español?
  words:
  - w: Eres
    means: you are
  - w: español
    means: Spanish
  means: Are you Spanish?
  note: To a man.
- id: spanish-1/about-you/your-nationality/say/si-soy-estadounidense
  say: Sí, soy estadounidense.
  words:
  - w: Sí
    means: "yes"
  - w: soy
    means: I am
  - w: estadounidense
    means: from the United States
  means: Yes, I am American.
  note: A man or a woman is speaking.
- id: spanish-1/about-you/your-nationality/say/es-usted-colombiano
  say: ¿Es usted colombiano?
  words:
  - w: Es
    means: are
  - w: usted
    means: you
  - w: colombiano
    means: Colombian
  means: Are you Colombian?
  note: To a man, politely.
- id: spanish-1/about-you/your-nationality/say/soy-espanola-y-tu
  say: Soy española. ¿Y tú?
  words:
  - w: Soy
    means: I am
  - w: española
    means: Spanish
  - w: "Y"
    means: and
  - w: tú
    means: you
  means: I am Spanish. And you?
  note: A woman is speaking.
- id: spanish-1/about-you/your-nationality/say/hola-kim-eres-canadiense
  say: Hola, Kim. ¿Eres canadiense?
  words:
  - w: Hola
    means: hello
  - w: Kim
    means: Kim
  - w: Eres
    means: you are
  - w: canadiense
    means: Canadian
  means: Hi, Kim. Are you Canadian?
- id: spanish-1/about-you/your-nationality/say/me-llamo-elena-soy-peruana
  say: Me llamo Elena. Soy peruana.
  words:
  - w: Me
    means: myself
  - w: llamo
    means: I call
  - w: Elena
    means: Elena
  - w: Soy
    means: I am
  - w: peruana
    means: Peruvian
  means: My name is Elena. I am Peruvian.
```

## Why it works

A nationality is a describing word, and a describing word takes the gender of the person it describes [src:gtg-concordancia]. *Encantado* and *encantada* work the same way. In *¿Eres español?* the person described is the listener, so the ending is for the listener.

The country has a capital, *México*, and the nationality a small letter, *mexicano* [src:dpd-mayusculas]. For a person from the United States the academies of Spanish recommend *estadounidense*. They accept *norteamericano*, “North American”, as well. They advise against keeping *americano* for the United States alone, because *América* is the whole continent [src:dpd-eeuu]. In Mexico many people say *estadunidense*, without the o [src:dpd-eeuu].

## The rule

Say *Soy* and the nationality [src:cervantes-grammar]. A man says *mexicano*, *colombiano*, *peruano* or *español*. A woman says *mexicana*, *colombiana*, *peruana* or *española* [src:cervantes-grammar]. *Canadiense* [src:dle-canadiense] and *estadounidense* [src:dle-estadounidense] do not change. Write a nationality with a small letter [src:dpd-mayusculas]. Put ¿ and ? around a yes or no question [src:mhcc-questions].

## Table

```quarry-table
caption: Six countries and their nationalities
head:
- Country
- A man says
- A woman says
rows:
- - México
  - Soy mexicano.
  - Soy mexicana.
- - Colombia
  - Soy colombiano.
  - Soy colombiana.
- - Perú
  - Soy peruano.
  - Soy peruana.
- - España
  - Soy español.
  - Soy española.
- - Estados Unidos
  - Soy estadounidense.
  - Soy estadounidense.
- - Canadá
  - Soy canadiense.
  - Soy canadiense.
target:
- 0
- 1
- 2
```

## Dialogue

```quarry-dialogue
title: In the hall of a language school
lines:
- who: Lucía
  say: Hola. Me llamo Lucía. ¿Y tú?
  words:
  - w: Hola
    means: hello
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
  means: Hi. My name is Lucía. And you?
- who: Marco
  say: Soy Marco. Mucho gusto. ¿Eres española?
  words:
  - w: Soy
    means: I am
  - w: Marco
    means: Marco
  - w: Mucho
    means: much
  - w: gusto
    means: pleasure
  - w: Eres
    means: you are
  - w: española
    means: Spanish
  means: I am Marco. Nice to meet you. Are you Spanish?
- who: Lucía
  say: Sí, soy española. ¿Y tú? ¿De dónde eres?
  words:
  - w: Sí
    means: "yes"
  - w: soy
    means: I am
  - w: española
    means: Spanish
  - w: "Y"
    means: and
  - w: tú
    means: you
  - w: De
    means: from
  - w: dónde
    means: where
  - w: eres
    means: you are
  means: Yes, I am Spanish. And you? Where are you from?
- who: Marco
  say: Soy estadounidense.
  words:
  - w: Soy
    means: I am
  - w: estadounidense
    means: from the United States
  means: I am American.
```

## Worked example

```quarry-example
id: spanish-1/about-you/your-nationality/example/say-yes-to-a-nationality
title: Say yes to a question about nationality
q: 'Elena is a Peruvian woman. Someone asks her: *¿Eres peruana?* Write her answer: yes, and one full sentence.'
steps:
- do: Open with *Sí* and a comma.
  because: The question wants yes or no, and here the answer is yes.
- do: Change *eres* to *soy*.
  because: The question says “you are”. Elena says “I am”.
- do: 'Keep the ending in a: *peruana*.'
  because: Elena is a woman, and the word describes her.
- do: Write *peruana* with a small letter.
  because: The country, *Perú*, has the capital. The nationality does not.
a: '*Sí, soy peruana*.'
```

## The trap

Wrong: *Soy Mexicana*. Right: *Soy mexicana*. English gives every nationality a capital letter, so the capital comes along into Spanish, where the word takes a small one [src:dpd-mayusculas]. To notice it, look for capitals inside your sentence. A name or a country keeps its capital. A nationality loses it.

## Reminders

```quarry-remind
- skill: Say where you are from
  text: '*Soy de México* names the country you come from. *Soy mexicana* names your nationality, and it takes no *de*.'
- skill: Answer when you meet someone
  text: '*Encantado* or *encantada*: you know this choice of o and a already.'
```

## Practice

```quarry-practice
- id: spanish-1/about-you/your-nationality/practice/ana-from-colombia
  kind: pick
  q: Ana is a Colombian woman. What does she say?
  options:
  - Soy colombiano.
  - Soy colombiana.
  - Soy Colombia.
  a: Soy colombiana.
  target: true
  why: The ending a is for a woman. *Colombia* is the country, and it would need *de*.
- id: spanish-1/about-you/your-nationality/practice/same-for-both
  kind: pick
  q: Which of these words can a man and a woman both say of themselves?
  options:
  - canadiense
  - peruano
  - española
  a: canadiense
  target: true
  why: '*Canadiense* has one form. *Peruano* is for a man, and *española* is for a woman.'
- id: spanish-1/about-you/your-nationality/practice/ask-diego
  kind: pick
  q: You want to know whether Diego is Mexican. Which one asks him?
  options:
  - Eres mexicano.
  - ¿De dónde eres?
  - ¿Eres mexicano?
  a: ¿Eres mexicano?
  target: true
  why: The marks turn the statement into a question. *¿De dónde eres?* asks for a place, not for yes or no.
- id: spanish-1/about-you/your-nationality/practice/small-letter
  kind: pick
  q: Which sentence is written correctly?
  options:
  - Soy Española.
  - soy española.
  - Soy española.
  a: Soy española.
  target: true
  why: The sentence opens with a capital, and the nationality has a small letter.
- id: spanish-1/about-you/your-nationality/practice/order-es-usted-colombiano
  kind: order
  q: 'Put the words in order. Ask a man politely: are you Colombian?'
  tiles:
  - colombiano?
  - ¿Es
  - usted
  a: ¿Es usted colombiano?
  why: The verb, then *usted*, then the nationality.
- id: spanish-1/about-you/your-nationality/practice/luis-from-peru
  kind: type
  q: Luis is a man, and his nationality is Peruvian. Write how he gives his nationality in two words. Start with *Soy*.
  a: Soy peruano.
  target: true
  why: 'The country is *Perú*. For a man the nationality ends in o: *peruano*.'
- id: spanish-1/about-you/your-nationality/practice/sofia-from-the-us
  kind: type
  q: 'Sofía is an American woman. Someone asks: *¿Eres estadounidense?* Write her answer in three words: yes, I am American. Start with *Sí*, and use the nationality word of the question.'
  a: Sí, soy estadounidense.
  target: true
  why: '*Sí* answers, and *estadounidense* is the same for a man and a woman.'
- id: spanish-1/about-you/your-nationality/practice/hear-eres-espanol
  kind: hear
  q: Write what you hear. It is a question to a man.
  sentence: spanish-1/about-you/your-nationality/say/eres-espanol
  why: Two words. The voice and the two marks make the question.
- id: spanish-1/about-you/your-nationality/practice/say-me-llamo-elena-soy-peruana
  kind: say
  q: 'Say it aloud: my name is Elena. I am Peruvian. Then say it once more with your own name and nationality.'
  sentence: spanish-1/about-you/your-nationality/say/me-llamo-elena-soy-peruana
  why: Two sentences. *Peruana* has three syllables, *pe*, *rua* and *na*. Press on *rua*.
- id: spanish-1/about-you/your-nationality/practice/say-hola-kim-eres-canadiense
  kind: say
  q: 'Say it aloud, and copy the melody of the model voice: hi, Kim. Are you Canadian?'
  sentence: spanish-1/about-you/your-nationality/say/hola-kim-eres-canadiense
  why: The words alone could be a statement. Your voice makes them a question.
```

## Flash cards

```quarry-flash
- id: spanish-1/about-you/your-nationality/flash/i-am-mexican-woman
  q: I am Mexican, said by a woman
  a: Soy mexicana
  target: a
- id: spanish-1/about-you/your-nationality/flash/estadounidense
  q: estadounidense
  a: American, from the United States
  target: q
- id: spanish-1/about-you/your-nationality/flash/canadian
  q: Canadian
  a: canadiense
  target: a
- id: spanish-1/about-you/your-nationality/flash/spanish-man-woman
  q: Spanish, of a man and of a woman
  a: español, española
  target: a
- id: spanish-1/about-you/your-nationality/flash/si
  q: sí
  a: "yes"
  target: q
- id: spanish-1/about-you/your-nationality/flash/are-you-peruvian
  q: Are you Peruvian? To a woman, with the *tú* form
  a: ¿Eres peruana?
  target: a
```

## Quick checks

```quarry-quick
- id: spanish-1/about-you/your-nationality/quick/capital-or-small
  q: Does *mexicano* take a capital letter inside a sentence?
  a: No.
  why: Words for a nationality are written with a small letter. [src:dpd-mayusculas]
  cite: dpd-mayusculas
- id: spanish-1/about-you/your-nationality/quick/what-makes-a-question
  q: '*Eres español* and *¿Eres español?* have the same words. What tells them apart when you speak?'
  a: The voice, its melody.
  why: In Spanish the voice alone can make a yes or no question out of a statement. [src:uw-intonation]
  cite: uw-intonation
- id: spanish-1/about-you/your-nationality/quick/americano
  q: Why do the academies of Spanish advise against keeping the word *americano* for people from the United States alone?
  a: Because *América* is the name of the whole continent.
  why: In its wide sense *americano* can be said of people from any part of the Americas. [src:dpd-eeuu]
  cite: dpd-eeuu
```
