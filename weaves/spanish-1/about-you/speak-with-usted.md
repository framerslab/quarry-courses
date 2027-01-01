---
id: "229938d0-52af-5b22-8e7b-403308825dd7"
slug: speak-with-usted
title: Speak politely with usted
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: spanish-1/about-you/speak-with-usted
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
  - id: dle-senor
    publisher: Real Academia Española
    title: 'Diccionario de la lengua española: señor, señora'
    url: https://dle.rae.es/se%C3%B1or
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'señor, senses 4b, 5a and 5b: a word of courtesy, alone or before a surname'
    accessed: "2027-01-01"
  - id: dpd-usted
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Diccionario panhispánico de dudas, 2nd edition: usted'
    url: https://www.rae.es/dpd/usted
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'usted, points 1, 2 and 4: its abbreviation, its verb, formal treatment and the plural'
    accessed: "2027-01-01"
  - id: mhcc-ar-verbs
    publisher: Mt. Hood Community College
    title: 'First Year Spanish 1: AR ending verbs part 1'
    url: https://mhcc.pressbooks.pub/spa101/chapter/ar-ending-verbs-part-1/
    license: CC BY 4.0, Paul Eckhardt. Cited for facts, in our own words.
    section: the endings for I, tú and usted, verb forms that he, she and usted share, questions with no auxiliary, and negation
    accessed: "2027-01-01"
  - id: mhcc-estar
    publisher: Mt. Hood Community College
    title: 'First Year Spanish 1: The verb ESTAR: to be'
    url: https://mhcc.pressbooks.pub/spa101/chapter/the-verb-estar-to-be/
    license: CC BY 4.0, Paul Eckhardt. Cited for facts, in our own words.
    section: 'the forms of estar: one for tú, and one for he, she and usted'
    accessed: "2027-01-01"
  - id: mhcc-pronouns
    publisher: Mt. Hood Community College
    title: 'First Year Spanish 1: Subject Pronouns'
    url: https://mhcc.pressbooks.pub/spa101/chapter/subject-pronouns/
    license: CC BY 4.0, Paul Eckhardt. Cited for facts, in our own words.
    section: 'tú and usted: to whom each is said; vosotros and vosotras'
    accessed: "2027-01-01"
  - id: ngb-tu-usted
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Nueva gramática básica de la lengua española: tú y usted'
    url: https://www.rae.es/gram%C3%A1tica-b%C3%A1sica/el-pronombre-personal/las-formas-de-tratamiento-pronominal/t%C3%BA-y-usted
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: 'tú and usted: where the familiar form is spreading, and Spain beside the Americas'
    accessed: "2027-01-01"
  - id: ngle-tratamiento
    publisher: Real Academia Española and Asociación de Academias de la Lengua Española
    title: 'Nueva gramática de la lengua española: las formas de tratamiento (I)'
    url: https://www.rae.es/gram%C3%A1tica/sintaxis/las-formas-de-tratamiento-i-trato-de-confianza--y-trato-de-respeto
    license: © Real Academia Española. All rights reserved. Cited for facts, in our own words.
    section: "16.15c, h, i, j, r, t and v: usted to adults one does not know, tú between young people, usted said and left out, and usted inside the family"
    accessed: "2027-01-01"
---

# Speak politely with usted

## In plain words

To speak politely to one person, say *usted*, “you”, in place of *tú*. *¿Cómo está usted?* means “how are you?” As a rule, say it to an adult you do not know [src:ngle-tratamiento], and to an older person who is not family or a friend [src:mhcc-pronouns]. Young people often say *tú* to each other from the start [src:ngle-tratamiento].

The verb changes with it. *¿Cómo estás?* becomes *¿Cómo está usted?*, and *¿Cómo te llamas?* becomes *¿Cómo se llama usted?* To send a question back politely, say *¿Y usted?* [src:cervantes-functions].

You can also leave *usted* out and ask *¿Cómo está?* The form *está* goes with “he” and “she” as well [src:mhcc-estar], so the situation shows whom you mean: here, the person you are speaking to. In many countries of the Americas the short question sounds more natural than the full one. In Spain it is the other way around [src:ngle-tratamiento]. To be more polite still, call a man *señor* and a woman *señora*, alone or in front of a surname [src:dle-senor].

## The pattern

```quarry-pattern
slots:
- name: how
  say: ¿Cómo
  gloss: how
- name: are
  say: está
  gloss: are
- name: you
  say: usted?
  gloss: you, polite
note: '*Está* goes with *usted*, as *estás* goes with *tú*.'
sentence: spanish-1/about-you/speak-with-usted/say/como-esta-usted
```

## Sentences

```quarry-sentences
- id: spanish-1/about-you/speak-with-usted/say/como-esta-usted
  say: ¿Cómo está usted?
  words:
  - w: Cómo
    means: how
  - w: está
    means: are
  - w: usted
    means: you
  means: How are you?
  note: To one person, politely.
- id: spanish-1/about-you/speak-with-usted/say/como-se-llama-usted
  say: ¿Cómo se llama usted?
  words:
  - w: Cómo
    means: how
  - w: se
    means: yourself
  - w: llama
    means: call
  - w: usted
    means: you
  means: What is your name?
  note: To one person, politely.
- id: spanish-1/about-you/speak-with-usted/say/y-usted
  say: ¿Y usted?
  words:
  - w: "Y"
    means: and
  - w: usted
    means: you
  means: And you?
- id: spanish-1/about-you/speak-with-usted/say/buenos-dias-senora-como-esta
  say: Buenos días, señora. ¿Cómo está?
  words:
  - w: Buenos
    means: good
  - w: días
    means: days
  - w: señora
    means: ma'am
  - w: Cómo
    means: how
  - w: está
    means: you are
  means: Good morning, ma'am. How are you?
  note: '*Usted* is left out. The speaker turns to the woman and says *señora*, so *está* means “you are”.'
- id: spanish-1/about-you/speak-with-usted/say/muy-bien-gracias-y-usted
  say: Muy bien, gracias. ¿Y usted?
  words:
  - w: Muy
    means: very
  - w: bien
    means: well
  - w: gracias
    means: thanks
  - w: "Y"
    means: and
  - w: usted
    means: you
  means: Very well, thank you. And you?
- id: spanish-1/about-you/speak-with-usted/say/buenas-tardes-senor-ruiz
  say: Buenas tardes, señor Ruiz.
  words:
  - w: Buenas
    means: good
  - w: tardes
    means: afternoons
  - w: señor
    means: Mr.
  - w: Ruiz
    means: Ruiz
  means: Good afternoon, Mr. Ruiz.
- id: spanish-1/about-you/speak-with-usted/say/me-llamo-carmen-vega-y-usted
  say: Me llamo Carmen Vega. ¿Y usted?
  words:
  - w: Me
    means: myself
  - w: llamo
    means: I call
  - w: Carmen
    means: Carmen
  - w: Vega
    means: Vega
  - w: "Y"
    means: and
  - w: usted
    means: you
  means: My name is Carmen Vega. And you?
```

## Why it works

*Usted* grew out of *vuestra merced*, “your grace”. It means “you”, and it takes the verb form that goes with he or she [src:dpd-usted]. That is why *está* and *se llama* have no s at the end. In a message you will often see *usted* shortened to *Ud.* [src:dpd-usted]

Custom differs by country. *Tú* is more widespread in Spain than in the Americas [src:ngb-tu-usted]. In Costa Rica, and in parts of Colombia and Venezuela, *usted* is said even between some brothers and sisters [src:ngle-tratamiento]. When you are not sure, begin with *usted*. To some adults who do not know you, *tú* can sound rude [src:ngle-tratamiento].

All of this is for one person. To more than one, everybody in the Americas says *ustedes*, to friends too. In most of Spain *ustedes* is the polite word, and *vosotros* is the one for friends [src:dpd-usted]. When all the friends are women, it is *vosotras* [src:mhcc-pronouns].

## The rule

As a rule, say *usted* to an adult you do not know [src:ngle-tratamiento], and to an older person who is not family or a friend [src:mhcc-pronouns]. With *usted*, say *está* and *se llama*. With *tú*, say *estás* and *te llamas*. You may leave *usted* out when it is clear whom you mean [src:mhcc-ar-verbs]. Put *señor* or *señora* in front of a surname [src:dle-senor].

## Table

```quarry-table
caption: The same questions with *tú* and with *usted*
head:
- In English
- With *tú*
- With *usted*
rows:
- - How are you?
  - ¿Cómo estás?
  - ¿Cómo está usted?
- - What is your name?
  - ¿Cómo te llamas?
  - ¿Cómo se llama usted?
- - And you?
  - ¿Y tú?
  - ¿Y usted?
target:
- 1
- 2
```

## Dialogue

```quarry-dialogue
title: A visitor at the front desk of an office
lines:
- who: Julio
  say: Buenas tardes, señora. ¿Cómo está?
  words:
  - w: Buenas
    means: good
  - w: tardes
    means: afternoons
  - w: señora
    means: ma'am
  - w: Cómo
    means: how
  - w: está
    means: you are
  means: Good afternoon, ma'am. How are you?
- who: Carmen
  say: Muy bien, gracias. ¿Y usted?
  words:
  - w: Muy
    means: very
  - w: bien
    means: well
  - w: gracias
    means: thanks
  - w: "Y"
    means: and
  - w: usted
    means: you
  means: Very well, thank you. And you?
- who: Julio
  say: Bien, gracias. ¿Cómo se llama usted?
  words:
  - w: Bien
    means: well
  - w: gracias
    means: thanks
  - w: Cómo
    means: how
  - w: se
    means: yourself
  - w: llama
    means: call
  - w: usted
    means: you
  means: Fine, thank you. What is your name?
- who: Carmen
  say: Me llamo Carmen Vega.
  words:
  - w: Me
    means: myself
  - w: llamo
    means: I call
  - w: Carmen
    means: Carmen
  - w: Vega
    means: Vega
  means: My name is Carmen Vega.
- who: Julio
  say: Mucho gusto, señora Vega.
  words:
  - w: Mucho
    means: much
  - w: gusto
    means: pleasure
  - w: señora
    means: Ms.
  - w: Vega
    means: Vega
  means: Nice to meet you, Ms. Vega.
```

## Worked example

```quarry-example
id: spanish-1/about-you/speak-with-usted/example/greet-an-older-neighbor
title: Greet an older neighbor
q: In the morning you meet Mr. Ruiz, a neighbor much older than you. Greet him by his surname and ask how he is.
steps:
- do: 'Choose between *tú* and *usted*: *usted*.'
  because: He is much older than you, and you call him by his surname.
- do: 'Greet him for the time of day: *Buenos días*.'
  because: It is morning.
- do: 'Add *señor* and his surname: *Buenos días, señor Ruiz*.'
  because: '*Señor* in front of a surname is the polite way to address a man.'
- do: 'Ask with the form for *usted*: *¿Cómo está usted?*'
  because: '*Está* goes with *usted*. You can also stop at *¿Cómo está?*'
a: '*Buenos días, señor Ruiz. ¿Cómo está usted?*'
```

## The trap

Wrong: *¿Cómo estás usted?* Right: *¿Cómo está usted?* English “you are” is the same for a friend and for a stranger, so learners keep the verb they know and add *usted* to it. The s at the end of *estás* and *llamas* belongs to *tú* [src:mhcc-estar] [src:mhcc-ar-verbs]. To notice the mistake, listen to the verb in the two questions of this lesson. In front of *usted* it is *está* or *llama*, with no s at its end.

## Reminders

```quarry-remind
- skill: Ask how someone is and answer
  text: '*¿Cómo estás?* is the question for a friend. Take the s away and it is ready for *usted*.'
- skill: Ask someone's name
  text: '*¿Cómo te llamas?* changes in two places for *usted*: *te* becomes *se*, and *llamas* becomes *llama*.'
```

## Practice

```quarry-practice
- id: spanish-1/about-you/speak-with-usted/practice/ask-a-stranger
  kind: pick
  q: A woman of about seventy, whom you do not know, sits down beside you. Which question asks politely how she is?
  options:
  - ¿Cómo está usted?
  - ¿Cómo estás?
  - ¿Cómo se llama usted?
  a: ¿Cómo está usted?
  target: true
  why: You do not know her and she is older, so *usted* fits. *¿Cómo se llama usted?* asks for her name.
- id: spanish-1/about-you/speak-with-usted/practice/ask-a-friend
  kind: pick
  q: Your friend Diego comes in. Which question goes with *tú*?
  options:
  - ¿Cómo está usted?
  - ¿Cómo está?
  - ¿Cómo estás?
  a: ¿Cómo estás?
  target: true
  why: The s at the end of *estás* goes with *tú*.
- id: spanish-1/about-you/speak-with-usted/practice/verb-with-usted
  kind: pick
  q: 'You ask a client for his name: *¿Cómo se* ... *usted?* Which verb form is missing?'
  options:
  - llamas
  - llama
  - llamo
  a: llama
  target: true
  why: '*Llama* goes with *usted*. *Llamas* goes with *tú*, and *llamo* is “I call”.'
- id: spanish-1/about-you/speak-with-usted/practice/ask-back
  kind: pick
  q: 'An older man asks you: *¿Cómo está usted?* You say *Bien, gracias*. How do you ask the same of him, politely?'
  options:
  - ¿Y usted?
  - ¿Y tú?
  - ¿Cómo se llama?
  a: ¿Y usted?
  target: true
  why: '*¿Y usted?* sends the question back in the polite form.'
- id: spanish-1/about-you/speak-with-usted/practice/order-como-se-llama-usted
  kind: order
  q: 'Put the words in order. Ask politely: what is your name?'
  tiles:
  - llama
  - ¿Cómo
  - usted?
  - se
  a: ¿Cómo se llama usted?
  why: '*Se* stands right before *llama*, and *usted* comes last.'
- id: spanish-1/about-you/speak-with-usted/practice/change-to-usted
  kind: type
  q: 'Change this question from *tú* to *usted*, and end it with the word *usted*: *¿Cómo estás?*'
  a: ¿Cómo está usted?
  target: true
  why: '*Estás* loses its s, and *usted* follows the verb.'
- id: spanish-1/about-you/speak-with-usted/practice/type-senor-ruiz
  kind: type
  q: 'Write a greeting of four words: Good afternoon, Mr. Ruiz. Start with *Buenas*, and use the word *señor*.'
  a: Buenas tardes, señor Ruiz.
  target: true
  why: '*Señor* has a small letter, and the surname has a capital.'
- id: spanish-1/about-you/speak-with-usted/practice/hear-muy-bien-gracias-y-usted
  kind: hear
  q: Write what you hear, with every word in full and nothing abbreviated. It is an answer and a polite question.
  sentence: spanish-1/about-you/speak-with-usted/say/muy-bien-gracias-y-usted
  why: An answer with thanks, then the question back. *Usted* has no written accent.
- id: spanish-1/about-you/speak-with-usted/practice/say-como-esta-usted
  kind: say
  q: 'Say it aloud, politely, with the word *usted*: how are you?'
  sentence: spanish-1/about-you/speak-with-usted/say/como-esta-usted
  why: Press on the last syllable of *está* and on the last syllable of *usted*.
- id: spanish-1/about-you/speak-with-usted/practice/say-me-llamo-carmen-vega
  kind: say
  q: 'Say it aloud: my name is Carmen Vega. And you? Ask politely. Then say it once more with your own name.'
  sentence: spanish-1/about-you/speak-with-usted/say/me-llamo-carmen-vega-y-usted
  why: Pause after the name, then let *¿Y usted?* sound like a question.
```

## Flash cards

```quarry-flash
- id: spanish-1/about-you/speak-with-usted/flash/usted
  q: usted
  a: you, polite, to one person
  target: q
- id: spanish-1/about-you/speak-with-usted/flash/how-are-you-polite
  q: How are you? Three words, polite
  a: ¿Cómo está usted?
  target: a
- id: spanish-1/about-you/speak-with-usted/flash/what-is-your-name-polite
  q: What is your name? Four words, polite
  a: ¿Cómo se llama usted?
  target: a
- id: spanish-1/about-you/speak-with-usted/flash/and-you-polite
  q: And you? Polite
  a: ¿Y usted?
  target: a
- id: spanish-1/about-you/speak-with-usted/flash/senora
  q: señora
  a: ma'am, or Mrs. or Ms. in front of a surname
  target: q
- id: spanish-1/about-you/speak-with-usted/flash/the-s-of-tu
  q: Which letter does *estás* lose when you change from *tú* to *usted*?
  a: 'The s at its end: *está*.'
```

## Quick checks

```quarry-quick
- id: spanish-1/about-you/speak-with-usted/quick/who-gets-usted
  q: A man of sixty, whom you have never met, stands at your door. Do you begin with *tú* or with *usted*?
  a: With *usted*.
  why: '*Usted* is still the usual form for adults one does not know, with few exceptions. [src:ngle-tratamiento]'
  cite: ngle-tratamiento
- id: spanish-1/about-you/speak-with-usted/quick/leave-usted-out
  q: You ask a client *¿Cómo está?*, with no word for “you”. Is the question still polite?
  a: Yes.
  why: '*Está* is the form that goes with *usted*, and in many countries of the Americas this short question is the more natural one. [src:ngle-tratamiento]'
  cite: ngle-tratamiento
- id: spanish-1/about-you/speak-with-usted/quick/senora-alone
  q: You do not know a woman's name. Which one word can you call her by, politely?
  a: '*Señora*.'
  why: '*Señora* is a word of courtesy for a woman whose name you do not know. [src:dle-senor]'
  cite: dle-senor
```
