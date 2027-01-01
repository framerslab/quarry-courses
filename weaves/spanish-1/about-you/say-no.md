---
id: c4228fa1-0f76-5c6f-b06e-3d98ef08d7b6
slug: say-no
title: Say no and correct a mistake
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: spanish-1/about-you/say-no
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
  - id: dpd-coma
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: coma'
    url: https://www.rae.es/dpd/coma
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'coma, points 2.4.3, 2.4.4e and 2.4.6: the comma with y and with pero; 2.7: a comma that changes what a sentence says'
    accessed: "2027-01-01"
  - id: dpd-no
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: no'
    url: https://www.rae.es/dpd/no
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: no, point 1
    accessed: "2027-01-01"
  - id: mhcc-ar-verbs
    publisher: Mt. Hood Community College
    title: 'First Year Spanish 1: AR ending verbs part 1'
    url: https://mhcc.pressbooks.pub/spa101/chapter/ar-ending-verbs-part-1/
    license: CC BY 4.0, Paul Eckhardt. Cited for facts, in our own words.
    section: the endings for I, tú and usted, verb forms that he, she and usted share, questions with no auxiliary, and negation
    accessed: "2027-01-01"
  - id: mhcc-questions
    publisher: Mt. Hood Community College
    title: 'First Year Spanish 1: Asking questions'
    url: https://mhcc.pressbooks.pub/spa101/chapter/asking-questions/
    license: CC BY 4.0, Paul Eckhardt. Cited for facts, in our own words.
    section: questions by the voice, no said twice in an answer, and the question words
    accessed: "2027-01-01"
---

# Say no and correct a mistake

## In plain words

To say that something is not so, put *no* before the verb [src:dpd-no]. *No hablo francés* means “I do not speak French”. English needs “do not”. Spanish needs the one word *no* [src:mhcc-ar-verbs]. A small word such as *me* stays beside its verb, and *no* goes in front of both: *No me llamo Luis*, “my name is not Luis” [src:cervantes-grammar].

To answer a question with a full sentence, you often say *no* twice: *No, no soy de España*. It means “no, I am not from Spain”. The first *no* answers the question. The second one is the “not” of the sentence [src:mhcc-questions].

Then give the right fact: *Soy de México*. You can also go straight to it, with one *no* and a comma: *No, soy de México* [src:dpd-no].

## The pattern

```quarry-pattern
slots:
- name: the answer
  say: No,
  gloss: "no"
- name: not so
  say: no soy
  gloss: I am not
- name: the mistake
  say: de España
  gloss: from Spain
note: The first *no* answers. The second one belongs to the verb.
sentence: spanish-1/about-you/say-no/say/no-no-soy-de-espana
```

## Sentences

```quarry-sentences
- id: spanish-1/about-you/say-no/say/no-hablo-frances
  say: No hablo francés.
  words:
  - w: "No"
    means: not
  - w: hablo
    means: I speak
  - w: francés
    means: French
  means: I do not speak French.
- id: spanish-1/about-you/say-no/say/no-no-soy-de-espana
  say: No, no soy de España.
  words:
  - w: "No"
    means: "no"
  - w: "no"
    means: not
  - w: soy
    means: I am
  - w: de
    means: from
  - w: España
    means: Spain
  means: No, I am not from Spain.
- id: spanish-1/about-you/say-no/say/no-soy-profesor-soy-estudiante
  say: No soy profesor. Soy estudiante.
  words:
  - w: "No"
    means: not
  - w: soy
    means: I am
  - w: profesor
    means: teacher
  - w: Soy
    means: I am
  - w: estudiante
    means: student
  means: I am not a teacher. I am a student.
  note: A man is speaking.
- id: spanish-1/about-you/say-no/say/no-soy-mexicana
  say: No, soy mexicana.
  words:
  - w: "No"
    means: "no"
  - w: soy
    means: I am
  - w: mexicana
    means: Mexican
  means: No, I am Mexican.
  note: A woman is speaking. The one *no* answers, and the sentence after the comma is true.
- id: spanish-1/about-you/say-no/say/no-no-hablo-portugues
  say: No, no hablo portugués.
  words:
  - w: "No"
    means: "no"
  - w: "no"
    means: not
  - w: hablo
    means: I speak
  - w: portugués
    means: Portuguese
  means: No, I do not speak Portuguese.
- id: spanish-1/about-you/say-no/say/no-me-llamo-luis
  say: No me llamo Luis. Me llamo Diego.
  words:
  - w: "No"
    means: not
  - w: me
    means: myself
  - w: llamo
    means: I call
  - w: Luis
    means: Luis
  - w: Me
    means: myself
  - w: llamo
    means: I call
  - w: Diego
    means: Diego
  means: My name is not Luis. My name is Diego.
- id: spanish-1/about-you/say-no/say/no-soy-de-canada
  say: No soy de Canadá. Soy de Estados Unidos.
  words:
  - w: "No"
    means: not
  - w: soy
    means: I am
  - w: de
    means: from
  - w: Canadá
    means: Canada
  - w: Soy
    means: I am
  - w: de
    means: from
  - w: Estados
    means: States
  - w: Unidos
    means: United
  means: I am not from Canada. I am from the United States.
```

## Why it works

English splits the work between “no” and “not”. Spanish uses *no* for both [src:mhcc-questions], so the word often comes twice in a row. In writing a comma parts the two.

The comma matters. *No, soy de México* says “no, I am from Mexico”. *No soy de México*, with no comma, says “I am not from Mexico”. The words are the same, and the comma tells your reader which of the two you mean [src:dpd-coma].

## The rule

Put *no* before the verb [src:dpd-no]. When a small word such as *me*, *te* or *se* stands beside the verb, put *no* before that word: *No me llamo Luis* [src:cervantes-grammar]. To answer and deny, say *no* twice, with a comma after the first [src:mhcc-questions]. Then say what is so.

## Dialogue

```quarry-dialogue
title: A wrong name at a party
lines:
- who: Rosa
  say: Hola. ¿Eres Marco?
  words:
  - w: Hola
    means: hello
  - w: Eres
    means: you are
  - w: Marco
    means: Marco
  means: Hi. Are you Marco?
- who: Diego
  say: No, no soy Marco. Me llamo Diego.
  words:
  - w: "No"
    means: "no"
  - w: "no"
    means: not
  - w: soy
    means: I am
  - w: Marco
    means: Marco
  - w: Me
    means: myself
  - w: llamo
    means: I call
  - w: Diego
    means: Diego
  means: No, I am not Marco. My name is Diego.
- who: Rosa
  say: Mucho gusto, Diego. ¿Eres peruano?
  words:
  - w: Mucho
    means: much
  - w: gusto
    means: pleasure
  - w: Diego
    means: Diego
  - w: Eres
    means: you are
  - w: peruano
    means: Peruvian
  means: Nice to meet you, Diego. Are you Peruvian?
- who: Diego
  say: No, soy colombiano. ¿Y tú?
  words:
  - w: "No"
    means: "no"
  - w: soy
    means: I am
  - w: colombiano
    means: Colombian
  - w: "Y"
    means: and
  - w: tú
    means: you
  means: No, I am Colombian. And you?
- who: Rosa
  say: Soy de Perú.
  words:
  - w: Soy
    means: I am
  - w: de
    means: from
  - w: Perú
    means: Peru
  means: I am from Peru.
```

## Worked example

```quarry-example
id: spanish-1/about-you/say-no/example/correct-a-wrong-country
title: Correct a wrong nationality
q: 'Someone asks Kim: *¿Eres canadiense?* Kim is American, not Canadian. Write Kim''s answer in two sentences. Say *no* twice in the first, and give the right nationality in the second.'
steps:
- do: 'Answer the question: *No* and a comma.'
  because: Kim is not Canadian.
- do: 'Change *eres* to *soy* and put *no* before it: *no soy canadiense*.'
  because: The second *no* does the work of “not”.
- do: 'Add what is so: *Soy estadounidense*.'
  because: The other person learns the right fact and does not have to ask again.
a: '*No, no soy canadiense. Soy estadounidense*.'
```

## The trap

You are not from Spain, and someone asks *¿Eres de España?* Wrong: *No, soy de España*. Right: *No, no soy de España* [src:mhcc-questions]. English denies with a second word, “not”, which does not sound like “no”. So learners who have said *no* once do not think of saying it again. But *No, soy de España* says that you are from Spain. To notice it, look at the word in front of *soy*. The sentence denies something only when that word is *no*, with no comma between them.

## Reminders

```quarry-remind
- skill: Say what languages you speak
  text: '*Hablo* becomes *no hablo*. The ending still says who speaks.'
- skill: Say where you are from
  text: First *No, no soy de España*. Then the sentence you know, *Soy de México*.
- skill: Say what you do
  text: '*No soy profesor*: no word for “a” here either.'
```

## Practice

```quarry-practice
- id: spanish-1/about-you/say-no/practice/place-of-no
  kind: pick
  q: Which sentence says “I do not speak English”?
  options:
  - Hablo no inglés.
  - No hablo inglés.
  - No, hablo inglés.
  a: No hablo inglés.
  target: true
  why: '*No* stands right before the verb. With a comma, *No, hablo inglés* says “no, I speak English”.'
- id: spanish-1/about-you/say-no/practice/answer-eres-de-peru
  kind: pick
  q: 'Someone asks: *¿Eres de Perú?* You are not. Which answer fits?'
  options:
  - No, no soy de Perú.
  - No, soy de Perú.
  - Sí, soy de Perú.
  a: No, no soy de Perú.
  target: true
  why: The second *no* is the “not” of the sentence. The other two both say that you are from Peru.
- id: spanish-1/about-you/say-no/practice/what-the-comma-says
  kind: pick
  q: 'Diego says: *No, soy de Canadá*. Is he from Canada?'
  options:
  - Yes, he is.
  - No, he is not.
  a: Yes, he is.
  why: 'The *no* before the comma answers a question. After it comes the fact: *soy de Canadá*.'
- id: spanish-1/about-you/say-no/practice/order-no-no-soy-marco
  kind: order
  q: 'Put the words in order: no, I am not Marco.'
  tiles:
  - soy
  - No,
  - Marco.
  - "no"
  a: No, no soy Marco.
  why: The answer with its comma, then *no* right before *soy*.
- id: spanish-1/about-you/say-no/practice/mend-no-soy-medico
  kind: type
  q: 'Someone asks a man: *¿Es usted médico?* He is not a doctor, but his answer lacks one word: *No, soy médico.* Write the answer he means.'
  a: No, no soy médico.
  target: true
  why: The first *no* answers the question. The second one makes the sentence say “I am not a doctor”.
- id: spanish-1/about-you/say-no/practice/deny-te-llamas-tom
  kind: type
  q: 'Someone asks Sam: *¿Te llamas Tom?* Write his answer in five words, with *me llamo*: no, my name is not Tom. Say *no* twice. Write every mark: a comma after the first *no* and a period at the end.'
  a: No, no me llamo Tom.
  target: true
  why: The second *no* goes before *me*, because *me* stays beside *llamo*.
  strict: true
- id: spanish-1/about-you/say-no/practice/answer-hablas-frances
  kind: type
  q: 'Someone asks Sofía: *¿Hablas francés?* She does not. Write her answer in four words, with *hablo*. Say *no* twice, and end with the language. Write every mark: a comma after the first *no* and a period at the end.'
  a: No, no hablo francés.
  target: true
  why: '*Hablas* becomes *hablo*, and the second *no* stands right before it.'
  strict: true
- id: spanish-1/about-you/say-no/practice/hear-no-no-soy-de-espana
  kind: hear
  q: Write what you hear. Someone answers a question about a country.
  sentence: spanish-1/about-you/say-no/say/no-no-soy-de-espana
  why: '*No* comes twice. The first one answers, and the second one denies what follows. *España* is written with ñ.'
- id: spanish-1/about-you/say-no/practice/say-no-me-llamo-luis
  kind: say
  q: 'Say it aloud: my name is not Luis. My name is Diego. Use *me llamo* in both sentences.'
  sentence: spanish-1/about-you/say-no/say/no-me-llamo-luis
  why: Say *no me llamo* in one breath.
- id: spanish-1/about-you/say-no/practice/say-no-no-hablo-portugues
  kind: say
  q: 'Say it aloud, with *no* twice: no, I do not speak Portuguese.'
  sentence: spanish-1/about-you/say-no/say/no-no-hablo-portugues
  why: Let the first *no* stand apart. The second one runs on into *hablo*.
```

## Flash cards

```quarry-flash
- id: spanish-1/about-you/say-no/flash/i-do-not-speak-french
  q: I do not speak French
  a: No hablo francés
  target: a
- id: spanish-1/about-you/say-no/flash/no-no-soy-de-espana
  q: No, no soy de España
  a: No, I am not from Spain
  target: q
- id: spanish-1/about-you/say-no/flash/my-name-is-not-luis
  q: My name is not Luis. Start with *No*
  a: No me llamo Luis
  target: a
- id: spanish-1/about-you/say-no/flash/no-i-am-from-mexico
  q: No, I am from Mexico
  a: No, soy de México
  target: a
- id: spanish-1/about-you/say-no/flash/i-am-not-a-student
  q: I am not a student
  a: No soy estudiante
  target: a
```

## Quick checks

```quarry-quick
- id: spanish-1/about-you/say-no/quick/where-no-goes
  q: Where does *no* stand in a sentence that says something is not so?
  a: Before the verb.
  why: '*No* is put in front of the verb to make a sentence negative. *Me* can stand between the two. [src:dpd-no]'
  cite: dpd-no
- id: spanish-1/about-you/say-no/quick/two-jobs-of-no
  q: In *No, no hablo francés*, what does each *no* do?
  a: The first answers the question. The second is “not”.
  why: Spanish has one word for “no” and “not”. [src:mhcc-questions]
  cite: mhcc-questions
- id: spanish-1/about-you/say-no/quick/no-word-for-do
  q: How many Spanish words say “do not” in “I do not speak French”?
  a: 'One: *no*.'
  why: Spanish puts *no* before the verb and adds no word for “do”. [src:mhcc-ar-verbs]
  cite: mhcc-ar-verbs
```
