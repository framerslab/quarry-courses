---
id: "582f10df-3bb6-5bd1-8fdb-4b8d26a56c02"
slug: what-you-do
title: Say what you do
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: spanish-1/about-you/what-you-do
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
    section: "1.2 and 1.3: asking for and giving information on origin, work and languages; 2.10 disagreeing; 5.2 answering a greeting; 5.3 addressing someone; 5.4 introducing oneself"
    accessed: "2027-01-01"
  - id: cervantes-grammar
    publisher: Instituto Cervantes
    title: 'Plan curricular del Instituto Cervantes: Gramática, inventario A1-A2'
    url: https://cvc.cervantes.es/ensenanza/biblioteca_ele/plan_curricular/niveles/02_gramatica_inventario_a1-a2.htm
    license: © Instituto Cervantes. All rights reserved. Cited for facts, in our own words.
    section: "2.2 the gender of the adjective; 12.1 ser for origin, nationality and work; 13.3 questions, and statements with de; 14.1 and 14.3 y, e and pero"
    accessed: "2027-01-01"
  - id: cervantes-tactics
    publisher: Instituto Cervantes
    title: 'Plan curricular del Instituto Cervantes: Tácticas y estrategias pragmáticas, inventario A1-A2'
    url: https://cvc.cervantes.es/ensenanza/biblioteca_ele/plan_curricular/niveles/06_tacticas_pragmaticas_inventario_a1-a2.htm
    license: © Instituto Cervantes. All rights reserved. Cited for facts, in our own words.
    section: "3.1.1 usted for respect or distance, with its question about work"
    accessed: "2027-01-01"
  - id: dle-dedicar
    publisher: Real Academia Española
    title: 'Diccionario de la lengua española: dedicar'
    url: https://dle.rae.es/dedicar
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'dedicar, sense 3: dedicarse, to have an activity as one''s work'
    accessed: "2027-01-01"
  - id: dle-doctor
    publisher: Real Academia Española
    title: 'Diccionario de la lengua española: doctor, doctora'
    url: https://dle.rae.es/doctor
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'doctor, sense 1 in the 24th edition: a physician'
    accessed: "2027-01-01"
  - id: dpd-estudiante
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: estudiante'
    url: https://www.rae.es/dpd/estudiante
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: estudiante, point 1
    accessed: "2027-01-01"
  - id: dpd-genero
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: género'
    url: https://www.rae.es/dpd/g%C3%A9nero
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'género, points 1 and 3a to 3c: how nouns for people form the feminine'
    accessed: "2027-01-01"
  - id: dpd-medico
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: médico, médica'
    url: https://www.rae.es/dpd/m%C3%A9dico
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: médico, point 1
    accessed: "2027-01-01"
  - id: dpd-un
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: un'
    url: https://www.rae.es/dpd/un
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'un, point 1.2: no article before the name of a profession'
    accessed: "2027-01-01"
  - id: mhcc-jobs
    publisher: Mt. Hood Community College
    title: 'First Year Spanish 1: Vocabulario: las profesiones'
    url: https://mhcc.pressbooks.pub/spa101/chapter/vocabulario-las-profesiones/
    license: CC BY 4.0, Paul Eckhardt. Cited for facts, in our own words.
    section: using ser with professions, with and without the article
    accessed: "2027-01-01"
---

# Say what you do

## In plain words

To say what you do for a living, say *Soy* and the name of your work [src:cervantes-grammar]. *Soy profesora* means “I am a teacher”, and a woman is speaking. English puts “a” before the job. Spanish puts nothing there [src:dpd-un].

To ask a friend, say *¿A qué te dedicas?* [src:cervantes-functions] To ask politely, say *¿A qué se dedica usted?* [src:cervantes-tactics] Both mean “what do you do for a living?” Word for word, the first says “to what do you dedicate yourself”.

The word for a job follows the person, as a nationality does. *Médico*, “doctor”, becomes *médica* for a woman, and *profesor* becomes *profesora* [src:dpd-genero]. *Estudiante*, “student”, is the same for both [src:dpd-estudiante].

## The pattern

```quarry-pattern
slots:
- name: I am
  say: Soy
  gloss: I am
- name: work
  say: profesora
  gloss: teacher, of a woman
note: No word for “a” stands between the two.
sentence: spanish-1/about-you/what-you-do/say/soy-profesora
```

## Sentences

```quarry-sentences
- id: spanish-1/about-you/what-you-do/say/soy-profesora
  say: Soy profesora.
  words:
  - w: Soy
    means: I am
  - w: profesora
    means: teacher
  means: I am a teacher.
  note: A woman is speaking.
- id: spanish-1/about-you/what-you-do/say/a-que-te-dedicas
  say: ¿A qué te dedicas?
  words:
  - w: A
    means: to
  - w: qué
    means: what
  - w: te
    means: yourself
  - w: dedicas
    means: you dedicate
  means: What do you do for a living?
  note: To a friend, or to anyone you call *tú*.
- id: spanish-1/about-you/what-you-do/say/soy-estudiante-y-tu
  say: Soy estudiante. ¿Y tú?
  words:
  - w: Soy
    means: I am
  - w: estudiante
    means: student
  - w: "Y"
    means: and
  - w: tú
    means: you
  means: I am a student. And you?
- id: spanish-1/about-you/what-you-do/say/soy-medico
  say: Soy médico.
  words:
  - w: Soy
    means: I am
  - w: médico
    means: doctor
  means: I am a doctor.
  note: A man is speaking.
- id: spanish-1/about-you/what-you-do/say/me-llamo-elena-soy-ingeniera
  say: Me llamo Elena. Soy ingeniera.
  words:
  - w: Me
    means: myself
  - w: llamo
    means: I call
  - w: Elena
    means: Elena
  - w: Soy
    means: I am
  - w: ingeniera
    means: engineer
  means: My name is Elena. I am an engineer.
- id: spanish-1/about-you/what-you-do/say/a-que-se-dedica-usted
  say: ¿A qué se dedica usted?
  words:
  - w: A
    means: to
  - w: qué
    means: what
  - w: se
    means: yourself
  - w: dedica
    means: dedicate
  - w: usted
    means: you
  means: What do you do for a living?
  note: To one person, politely.
- id: spanish-1/about-you/what-you-do/say/eres-enfermero
  say: ¿Eres enfermero?
  words:
  - w: Eres
    means: you are
  - w: enfermero
    means: nurse
  means: Are you a nurse?
  note: To a man.
- id: spanish-1/about-you/what-you-do/say/si-soy-cocinera
  say: Sí, soy cocinera.
  words:
  - w: Sí
    means: "yes"
  - w: soy
    means: I am
  - w: cocinera
    means: cook
  means: Yes, I am a cook.
  note: A woman is speaking.
```

## Why it works

After *soy*, the name of a job says which group you belong to, as a nationality does [src:cervantes-grammar]. *Soy médico* is built like *Soy mexicano*. The words for “a”, *un* and *una*, come back when you add what you think of the person, as in “she is an interesting teacher” [src:mhcc-jobs]. A later unit teaches words for that.

*Te dedicas* comes from *dedicarse*, a verb for having something as your work [src:dle-dedicar]. For a doctor you will also hear *doctor* and *doctora* [src:dle-doctor]. Some people say *médico* of a woman, and the academies of Spanish ask for *médica* [src:dpd-medico].

## The rule

Say *Soy* and the job, with no word for “a” [src:dpd-un]. Jobs in o usually change to a for a woman [src:dpd-genero]. *Profesor* adds an a [src:dpd-genero]. *Estudiante* does not change [src:dpd-estudiante]. Jobs in *ista*, such as *dentista*, “dentist”, usually have one form for both too [src:dpd-genero].

## Table

```quarry-table
caption: Six kinds of work
head:
- In English
- A man says
- A woman says
rows:
- - teacher
  - Soy profesor.
  - Soy profesora.
- - doctor
  - Soy médico.
  - Soy médica.
- - engineer
  - Soy ingeniero.
  - Soy ingeniera.
- - nurse
  - Soy enfermero.
  - Soy enfermera.
- - cook
  - Soy cocinero.
  - Soy cocinera.
- - student
  - Soy estudiante.
  - Soy estudiante.
target:
- 1
- 2
```

## Dialogue

```quarry-dialogue
title: Two neighbors talk on the stairs
lines:
- who: Marco
  say: Hola, Elena. ¿Qué tal?
  words:
  - w: Hola
    means: hello
  - w: Elena
    means: Elena
  - w: Qué
    means: what
  - w: tal
    means: such; with *qué*, how is it going
  means: Hi, Elena. How is it going?
- who: Elena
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
  say: Bien. ¿A qué te dedicas, Elena?
  words:
  - w: Bien
    means: well
  - w: A
    means: to
  - w: qué
    means: what
  - w: te
    means: yourself
  - w: dedicas
    means: you dedicate
  - w: Elena
    means: Elena
  means: Fine. What do you do for a living, Elena?
- who: Elena
  say: Soy ingeniera. ¿Y tú?
  words:
  - w: Soy
    means: I am
  - w: ingeniera
    means: engineer
  - w: "Y"
    means: and
  - w: tú
    means: you
  means: I am an engineer. And you?
- who: Marco
  say: Soy cocinero.
  words:
  - w: Soy
    means: I am
  - w: cocinero
    means: cook
  means: I am a cook.
```

## Worked example

```quarry-example
id: spanish-1/about-you/what-you-do/example/answer-a-polite-question-about-work
title: Answer a polite question about work
q: 'Rosa is a nurse. A man she does not know asks her: *¿A qué se dedica usted?* Write her answer, and ask the same politely.'
steps:
- do: Start with *Soy*.
  because: The question is about her work, and she answers about herself.
- do: 'Pick the word for a woman: *enfermera*.'
  because: '*Enfermero* is for a man. The o becomes a.'
- do: 'Put nothing between the two: *Soy enfermera*.'
  because: English says “a nurse”. Spanish leaves the “a” out.
- do: Ask back with *¿Y usted?*
  because: He asked with *usted*, and two words send the question back.
a: '*Soy enfermera. ¿Y usted?*'
```

## The trap

Wrong: *Soy un médico*. Right: *Soy médico*. English cannot leave out the “a” of “I am a doctor”, so learners put *un*, “a”, in its place. The academies of Spanish name this very mistake, and its origin in English [src:dpd-un]. To notice it, count the words: *Soy* and the job make two.

## Reminders

```quarry-remind
- skill: Say your nationality
  text: 'The ending follows the person here too: *mexicano* and *mexicana*, *cocinero* and *cocinera*.'
- skill: Speak politely with usted
  text: '*Te dedicas* becomes *se dedica* with *usted*, as *te llamas* becomes *se llama*.'
```

## Practice

```quarry-practice
- id: spanish-1/about-you/what-you-do/practice/sara-is-a-cook
  kind: pick
  q: Sara, a woman, is a cook. What does she say?
  options:
  - Soy cocinero.
  - Soy cocinera.
  - Soy enfermera.
  a: Soy cocinera.
  target: true
  why: '*Cocinera* is a cook, said of a woman. *Enfermera* is a nurse.'
- id: spanish-1/about-you/what-you-do/practice/no-word-for-a
  kind: pick
  q: Luis says what he does for a living. Which sentence is right?
  options:
  - Soy un profesor.
  - Soy profesora.
  - Soy profesor.
  a: Soy profesor.
  target: true
  why: No word for “a” stands before the job, and the form with no a at its end is for a man.
- id: spanish-1/about-you/what-you-do/practice/what-it-asks
  kind: pick
  q: What does *¿A qué te dedicas?* ask?
  options:
  - What do you do for a living?
  - Where are you from?
  - What is your name?
  a: What do you do for a living?
  why: It asks about your work. *¿De dónde eres?* asks for the place, and *¿Cómo te llamas?* asks for the name.
- id: spanish-1/about-you/what-you-do/practice/one-form-only
  kind: pick
  q: Which of these words has the same form for a man and a woman?
  options:
  - ingeniero
  - médica
  - estudiante
  a: estudiante
  target: true
  why: '*Estudiante* has one form for both. *Ingeniero* has *ingeniera*, and *médica* has *médico*.'
- id: spanish-1/about-you/what-you-do/practice/order-a-que-te-dedicas
  kind: order
  q: 'Put the words in order: what do you do for a living?'
  tiles:
  - te
  - ¿A
  - dedicas?
  - qué
  a: ¿A qué te dedicas?
  why: '*A qué* opens the question, and *te* stands before the verb.'
- id: spanish-1/about-you/what-you-do/practice/fix-soy-un-ingeniero
  kind: type
  q: 'This sentence has one word too many. Write it correctly: *Soy un ingeniero.*'
  a: Soy ingeniero.
  target: true
  why: Spanish leaves out *un* before the job.
- id: spanish-1/about-you/what-you-do/practice/ana-is-a-doctor
  kind: type
  q: Ana, a woman, is a doctor. Write her two words about her work. Use *Soy* and the form of *médico* that the academies of Spanish recommend for a woman.
  a: Soy médica.
  target: true
  why: For a woman, the o of *médico* becomes a.
- id: spanish-1/about-you/what-you-do/practice/hear-eres-enfermero
  kind: hear
  q: Write what you hear. Someone asks a man about his work.
  sentence: spanish-1/about-you/what-you-do/say/eres-enfermero
  why: '*Eres* goes with *tú*, and *enfermero* ends in o.'
- id: spanish-1/about-you/what-you-do/practice/say-a-que-se-dedica-usted
  kind: say
  q: 'Say it aloud, politely, in five words: what do you do for a living?'
  sentence: spanish-1/about-you/what-you-do/say/a-que-se-dedica-usted
  why: Say *a qué se dedica* without a pause. The u of *qué* is silent.
- id: spanish-1/about-you/what-you-do/practice/say-soy-estudiante
  kind: say
  q: 'Say it aloud: I am a student. And you? Then say it once more with your own work.'
  sentence: spanish-1/about-you/what-you-do/say/soy-estudiante-y-tu
  why: '*Estudiante* has four syllables: *es*, *tu*, *dian*, *te*. Press on *dian*.'
```

## Flash cards

```quarry-flash
- id: spanish-1/about-you/what-you-do/flash/what-do-you-do
  q: What do you do for a living? To a friend, four words
  a: ¿A qué te dedicas?
  target: a
- id: spanish-1/about-you/what-you-do/flash/i-am-a-teacher-woman
  q: I am a teacher, said by a woman
  a: Soy profesora
  target: a
- id: spanish-1/about-you/what-you-do/flash/estudiante
  q: estudiante
  a: student, man or woman
  target: q
- id: spanish-1/about-you/what-you-do/flash/doctor-two-forms
  q: doctor, of a man and of a woman; the words that begin with m
  a: médico, médica
  target: a
- id: spanish-1/about-you/what-you-do/flash/enfermera
  q: enfermera
  a: nurse, of a woman
  target: q
- id: spanish-1/about-you/what-you-do/flash/cook-two-forms
  q: cook, of a man and of a woman
  a: cocinero, cocinera
  target: a
```

## Quick checks

```quarry-quick
- id: spanish-1/about-you/what-you-do/quick/a-before-a-job
  q: What stands between *Soy* and the name of a job?
  a: Nothing.
  why: The dictionary of the academies calls *Soy un actor*, as an answer about work, a mistake taken from English. [src:dpd-un]
  cite: dpd-un
- id: spanish-1/about-you/what-you-do/quick/estudiante-woman
  q: 'Which word do men and women both usually say for “student”: *estudiante* or *estudianta*?'
  a: '*Estudiante*.'
  why: It has one form for a man and a woman. The academies do not count *estudianta* as educated usage. [src:dpd-estudiante]
  cite: dpd-estudiante
- id: spanish-1/about-you/what-you-do/quick/polite-question
  q: How do you ask a client, politely, what he does for a living?
  a: '*¿A qué se dedica usted?*'
  why: With *usted* the verb is *dedica*, and *te* becomes *se*. [src:cervantes-tactics]
  cite: cervantes-tactics
```
