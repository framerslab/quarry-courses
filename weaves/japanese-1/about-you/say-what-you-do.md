---
id: "3d68bb5f-245e-5692-b6b5-99653ab4e3c7"
slug: say-what-you-do
title: Say what you do
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: japanese-1/about-you/say-what-you-do
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: imabi-ka
    publisher: IMABI
    title: 'The Particle か: Basic Questions'
    url: https://imabi.org/the-particle-ka-%E3%81%8B-i-basic-questions/
    accessed: "2027-01-01"
    license: © IMABI. Cited for facts, in our own words.
    section: the note on 何 before です
  - id: imabi-occupation
    publisher: IMABI
    title: Occupation
    url: https://imabi.org/occupation/
    accessed: "2027-01-01"
    license: © IMABI. Cited for facts, in our own words.
    section: how to ask about work; the tables of occupations
  - id: irodori-l3
    publisher: The Japan Foundation
    title: 'Irodori: Japanese for Life in Japan, Starter, lesson 3'
    url: https://www.irodori.jpf.go.jp/assets/data/starter/pdf/X_L03.pdf
    accessed: "2027-01-01"
    license: © The Japan Foundation. Cited for facts, in our own words.
    section: 'the self-introductions; Grammar Notes 1 to 5: です and は, から来ました, the question with は？, か, さん and the word for you, も; Japanese characters'
  - id: tofugu-sensei
    publisher: Tofugu
    title: Sensei
    url: https://www.tofugu.com/japanese/sensei/
    accessed: "2027-01-01"
    license: © Tofugu LLC. Cited for facts, in our own words.
    section: Formality of 先生
  - id: tofugu-wa
    publisher: Tofugu
    title: Particle は
    url: https://www.tofugu.com/japanese-grammar/particle-wa/
    accessed: "2027-01-01"
    license: © Tofugu LLC. Cited for facts, in our own words.
    section: は as a Topic Marker
  - id: wikipedia-grammar
    publisher: Wikipedia
    title: Japanese grammar
    url: https://en.wikipedia.org/wiki/Japanese_grammar
    accessed: "2027-01-01"
    license: Creative Commons Attribution-ShareAlike. Cited for facts, in our own words.
    section: 'Nouns: no articles'
  - id: wiktionary-sensei
    publisher: Wiktionary
    title: 先生
    url: https://en.wiktionary.org/wiki/%E5%85%88%E7%94%9F
    accessed: "2027-01-01"
    license: CC BY-SA 4.0. Cited for facts, in our own words.
    section: Japanese, usage notes
---

# Say what you do

## In plain words

To say what you do, name your work and add *です* [src:imabi-occupation]. *看護師です*, *kangoshi desu*, means “I am a nurse.” English needs its “a” here. Japanese has no such word [src:wikipedia-grammar].

To ask, say *お仕事は何ですか*, *oshigoto wa nan desu ka*. It means “What do you do?” *お仕事* is “your work”, and *何*, *なん*, is “what”. The short form is *お仕事は？* [src:imabi-occupation].

When it is not clear whom you mean, open with *私は*, *watashi wa*, “as for me”: *私は会社員です* is “I am a company employee” [src:irodori-l3].

## The pattern

```quarry-pattern
slots:
- name: topic
  say: 私
  read: わたし
  gloss: I
- name: mark
  say: は
  gloss: as for
- name: work
  say: 会社員
  read: かいしゃいん
  gloss: company employee
- name: am
  say: です
  gloss: am
note: '*は* is written *ha* and said *wa*. *です* closes the sentence.'
sentence: japanese-1/about-you/say-what-you-do/say/company-employee
```

## Sentences

```quarry-sentences
- id: japanese-1/about-you/say-what-you-do/say/nurse
  say: 看護師です。
  words:
  - w: 看護師
    read: かんごし
    means: nurse
  - w: です
    means: am
  means: I am a nurse.
  note: Say *kangoshi desu*.
- id: japanese-1/about-you/say-what-you-do/say/your-work
  say: お仕事は？
  words:
  - w: お仕事
    read: おしごと
    means: your work
  - w: は
    means: as for
  means: What do you do?
  note: Say *oshigoto wa*, and let the voice rise.
- id: japanese-1/about-you/say-what-you-do/say/your-work-what
  say: お仕事は何ですか。
  words:
  - w: お仕事
    read: おしごと
    means: your work
  - w: は
    means: as for
  - w: 何
    read: なん
    means: what
  - w: です
    means: is
  - w: か
    means: (makes a question)
  means: What do you do?
  note: Say *oshigoto wa nan desu ka*. The whole question, polite.
- id: japanese-1/about-you/say-what-you-do/say/company-employee
  say: 私は会社員です。
  words:
  - w: 私
    read: わたし
    means: I
  - w: は
    means: as for
  - w: 会社員
    read: かいしゃいん
    means: company employee
  - w: です
    means: am
  means: I am a company employee.
  note: Say *watashi wa kaishain desu*.
- id: japanese-1/about-you/say-what-you-do/say/student
  say: 学生です。
  words:
  - w: 学生
    read: がくせい
    means: student
  - w: です
    means: am
  means: I am a student.
  note: 'Say *gakusei desu*: *sei* sounds like a long *se*.'
- id: japanese-1/about-you/say-what-you-do/say/saki-student
  say: さきさんは学生です。
  words:
  - w: さき
    means: Saki
  - w: さん
    means: (polite, after a name)
  - w: は
    means: as for
  - w: 学生
    read: がくせい
    means: student
  - w: です
    means: is
  means: Saki is a student.
  note: Say *Saki-san wa gakusei desu*. The topic can be another person.
```

## Why it works

*は* comes close to “as for” [src:tofugu-wa]. It names the topic, and the rest of the sentence says something about it. So *私は会社員です* is “as for me, company employee”, and *さきさんは学生です* is “as for Saki, student”.

*会社員* says that a person works for a company. It does not say which work they do there. The table has more words. *教師*, *きょうし*, is the word for “teacher” that suits you when you speak of yourself [src:wiktionary-sensei].

## The rule

Name the work and close with *です*. Put *私は* in front when the talk turns to you. Leave it out when it is clear that you mean yourself [src:irodori-l3]. For another person, say the name with *さん*, then *は*, the work and *です* [src:irodori-l3]. Before *です*, read *何*, *なん*, and not *なに* [src:imabi-ka].

## Table

```quarry-table
caption: What people do
head:
- In English
- In Japanese
- Said
rows:
- - company employee
  - 会社員
  - '*kaishain*'
- - student
  - 学生
  - '*gakusei*'
- - nurse
  - 看護師
  - '*kangoshi*'
- - teacher, of yourself
  - 教師
  - '*kyoushi*'
- - doctor
  - 医師
  - '*ishi*'
- - cook
  - 料理人
  - '*ryourinin*'
- - shop assistant
  - 店員
  - '*ten''in*'
- - engineer
  - エンジニア
  - '*enjinia*'
target:
- 1
```

## Dialogue

```quarry-dialogue
title: On the train after class
lines:
- who: Saki
  say: ベンさん、お仕事は？
  words:
  - w: ベン
    means: Ben
  - w: さん
    means: (polite, after a name)
  - w: お仕事
    read: おしごと
    means: your work
  - w: は
    means: as for
  means: Ben, what do you do?
- who: Ben
  say: 会社員です。さきさんは？
  words:
  - w: 会社員
    read: かいしゃいん
    means: company employee
  - w: です
    means: am
  - w: さき
    means: Saki
  - w: さん
    means: (polite, after a name)
  - w: は
    means: as for
  means: I am a company employee. And you, Saki?
- who: Saki
  say: 学生です。
  words:
  - w: 学生
    read: がくせい
    means: student
  - w: です
    means: am
  means: I am a student.
- who: Ben
  say: たなかさんは？
  words:
  - w: たなか
    means: Tanaka
  - w: さん
    means: (polite, after a name)
  - w: は
    means: as for
  means: And Ms. Tanaka?
- who: Saki
  say: たなかさんは看護師です。
  words:
  - w: たなか
    means: Tanaka
  - w: さん
    means: (polite, after a name)
  - w: は
    means: as for
  - w: 看護師
    read: かんごし
    means: nurse
  - w: です
    means: is
  means: Ms. Tanaka is a nurse.
```

## Worked example

```quarry-example
id: japanese-1/about-you/say-what-you-do/example/say-your-work
title: Say your work
q: You are a cook, *料理人*, *ryourinin*. At a party someone asks you *お仕事は何ですか。* What do you answer?
steps:
- do: 'Put your work where *何*, *なん*, stood, and keep *です*: *料理人です*.'
  because: The answer takes its order from the question.
- do: Leave out *お仕事は* and *か*.
  because: It is clear that the talk is about your work, and *か* belongs to the question.
- do: Put no *私は* in front.
  because: The question is about you, so it is clear whom you mean.
a: 料理人です。
a_words:
- w: 料理人
  read: りょうりにん
  means: cook
- w: です
  means: am
```

## The trap

Too high: *先生です。* when you give your work to other adults. Better: *教師です。* *先生*, *せんせい*, *sensei*, is “teacher” as well, and it is a word of respect for others [src:wiktionary-sensei]. In a relaxed talk, teachers do say it of themselves, for example to children [src:tofugu-sensei]. *教師*, *きょうし*, names the profession, so you can also use it for the work of another person [src:tofugu-sensei]. To notice the mistake, ask whose work you are naming. For your own, *教師* is the safer word.

## Reminders

```quarry-remind
- skill: Ask someone's name
  text: '*お仕事は？* is built like *お名前は？*: the polite *お*, the thing you ask about, and *は*.'
- skill: 'Read nine more hiragana: chi to no'
  text: You read *なに*, “what”, in hiragana. Before *です* the same word is said *なん*.
```

## Practice

```quarry-practice
- id: japanese-1/about-you/say-what-you-do/practice/i-am-a-nurse
  kind: pick
  q: You are a nurse, and someone asks about your work. What do you answer?
  options:
  - お仕事です。
  - 看護師さんです。
  - 看護師です。
  a: 看護師です。
  target: true
  why: The work and *です*. Leave off *さん* when you name your own work.
- id: japanese-1/about-you/say-what-you-do/practice/nan-or-nani
  kind: pick
  q: In the whole question for someone's work, “what” stands before *desu ka*. How is it said there?
  options:
  - '*nan*'
  - '*nani*'
  a: '*nan*'
  why: Before *です* it is *nan*. By itself it is *nani*.
- id: japanese-1/about-you/say-what-you-do/practice/about-saki
  kind: pick
  q: Which sentence says “Saki is a student”?
  options:
  - 私は学生です。
  - さきさんは学生です。
  a: さきさんは学生です。
  target: true
  why: The topic stands in front of *は*. Here it is Saki.
- id: japanese-1/about-you/say-what-you-do/practice/order-what-do-you-do
  kind: order
  q: Ask the whole question, “What do you do?”, and begin with the word for “your work”. The tiles are *desu*, *ka*, *nan*, *oshigoto* and *wa*.
  tiles:
  - 何
  - か
  - お仕事
  - です
  - は
  a: お仕事は何ですか。
  why: The topic with *は* opens. “What” stands where the answer will stand.
- id: japanese-1/about-you/say-what-you-do/practice/type-short-question
  kind: type
  q: 'Write the short question “What do you do?”: the word *oshigoto* and the letter that is said *wa*, and nothing more.'
  a: お仕事は？
  read: おしごと は
  target: true
  why: It is built like *お名前は？*
- id: japanese-1/about-you/say-what-you-do/practice/type-company-employee
  kind: type
  q: The talk has turned to you, and you work for a company. Write “I am a company employee”. Begin with *watashi* and the mark of the topic, and use *kaishain* and *desu*.
  a: 私は会社員です。
  read: わたし は かいしゃいん です
  target: true
  why: '*私* and *は* set the topic. No word for “a” follows.'
- id: japanese-1/about-you/say-what-you-do/practice/hear-your-work
  kind: hear
  q: Write what you hear, in hiragana or in Latin letters.
  sentence: japanese-1/about-you/say-what-you-do/say/your-work-what
  why: '*お仕事* with *は*, then “what” said *nan*, and *ですか*.'
- id: japanese-1/about-you/say-what-you-do/practice/hear-student
  kind: hear
  q: Write what you hear, in hiragana or in Latin letters.
  sentence: japanese-1/about-you/say-what-you-do/say/student
  why: '*がくせい* and *です*, with no word for “I” and none for “a”.'
- id: japanese-1/about-you/say-what-you-do/practice/say-nurse
  kind: say
  q: Say it aloud. Then say it again with your own work, if it stands in the table.
  sentence: japanese-1/about-you/say-what-you-do/say/nurse
  why: Four beats, *ka-n-go-shi*, and then *des*.
- id: japanese-1/about-you/say-what-you-do/practice/say-saki-student
  kind: say
  q: 'Say it aloud: Saki is a student.'
  sentence: japanese-1/about-you/say-what-you-do/say/saki-student
  why: A short rest after *wa* is fine.
```

## Flash cards

```quarry-flash
- id: japanese-1/about-you/say-what-you-do/flash/i
  q: I
  a: 私
  target: a
  read: わたし
- id: japanese-1/about-you/say-what-you-do/flash/your-work
  q: What do you do? The short question
  a: お仕事は？
  target: a
  read: おしごと は
- id: japanese-1/about-you/say-what-you-do/flash/company-employee
  q: 会社員
  a: company employee
  target: q
  read: かいしゃいん
- id: japanese-1/about-you/say-what-you-do/flash/student
  q: 学生
  a: student
  target: q
  read: がくせい
- id: japanese-1/about-you/say-what-you-do/flash/nurse
  q: 看護師
  a: nurse
  target: q
  read: かんごし
- id: japanese-1/about-you/say-what-you-do/flash/teacher
  q: teacher, when you speak of yourself
  a: 教師
  target: a
  read: きょうし
- id: japanese-1/about-you/say-what-you-do/flash/i-am-employee
  q: 私は会社員です。
  a: I am a company employee.
  target: q
  read: わたし は かいしゃいん です
```

## Quick checks

```quarry-quick
- id: japanese-1/about-you/say-what-you-do/quick/leave-out-watashi
  q: Someone asks about your work. Does your answer need *私は*?
  a: No.
  why: It is clear that you mean yourself.
  cite: irodori-l3
- id: japanese-1/about-you/say-what-you-do/quick/of-yourself
  q: You teach at a school. Which word do you choose for yourself at a formal meeting, *先生* or *教師*?
  a: '*教師*, *きょうし*.'
  why: '*先生* shows respect, and that is for others.'
  cite: wiktionary-sensei
- id: japanese-1/about-you/say-what-you-do/quick/as-for
  q: Which English words come close to *は* in *さきさんは学生です。*?
  a: “As for.”
  why: It names Saki as the topic, and the rest is about her.
  cite: tofugu-wa
```
