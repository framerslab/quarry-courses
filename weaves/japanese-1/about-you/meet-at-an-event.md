---
id: d5c16e45-5e58-5e3e-8f3b-cb9e02d560a6
slug: meet-at-an-event
title: Get to know someone at an event
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: japanese-1/about-you/meet-at-an-event
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: imabi-mo
    publisher: IMABI
    title: 'The Particle も: Also, Too'
    url: https://imabi.org/the-particle-mo-%E3%82%82-i-also-too/
    accessed: "2027-01-01"
    license: © IMABI. Cited for facts, in our own words.
    section: 'the opening paragraph: nouns with も, and は left out'
  - id: irodori-l3
    publisher: The Japan Foundation
    title: 'Irodori: Japanese for Life in Japan, Starter, lesson 3'
    url: https://www.irodori.jpf.go.jp/assets/data/starter/pdf/X_L03.pdf
    accessed: "2027-01-01"
    license: © The Japan Foundation. Cited for facts, in our own words.
    section: 'the self-introductions; Grammar Notes 1 to 5: です and は, から来ました, the question with は？, か, さん and the word for you, も; Japanese characters'
  - id: nhk-lesson-3
    publisher: NHK World-Japan
    title: 'Easy Japanese, lesson 3: I''m from Vietnam'
    url: https://www3.nhk.or.jp/nhkworld/lesson/en/lessons/03.html
    accessed: "2027-01-01"
    license: © NHK. Cited for facts, in our own words.
    section: Key Phrase, with the question どちらからですか; Bonus Phrase, そうですか
  - id: tofugu-ka
    publisher: Tofugu
    title: 'Particle か: A Marker of the Unknown'
    url: https://www.tofugu.com/japanese-grammar/particle-ka/
    accessed: "2027-01-01"
    license: © Tofugu LLC. Cited for facts, in our own words.
    section: か for Asking Questions
  - id: tofugu-mo
    publisher: Tofugu
    title: 'Particle も: Addition Marker'
    url: https://www.tofugu.com/japanese-grammar/particle-mo/
    accessed: "2027-01-01"
    license: © Tofugu LLC. Cited for facts, in our own words.
    section: も As a Part of a Set
  - id: tofugu-second-person
    publisher: Tofugu
    title: 'Japanese Second-Person Pronouns: Ways of Saying You'
    url: https://www.tofugu.com/japanese-grammar/second-person-pronouns/
    accessed: "2027-01-01"
    license: © Tofugu LLC. Cited for facts, in our own words.
    section: あなた; Second-Person Pronouns and Politeness; Second-Person Pronouns Can Be Omitted
---

# Get to know someone at an event

## In plain words

Here you put the unit together, with one new word: *も*, *mo*, “too”. *私も会社員です*, *watashi mo kaishain desu*, means “I am a company employee too.” *も* stands where *は* would stand [src:imabi-mo].

For a first talk at an event you have three questions: *お名前は？*, *どちらから来ましたか* and *お仕事は？*

When someone has told you something, answer *そうですか*, *sou desu ka*, with a falling voice. It means “I see” [src:nhk-lesson-3].

## The pattern

```quarry-pattern
slots:
- name: who
  say: 私
  read: わたし
  gloss: I
- name: too
  say: も
  gloss: too
- name: work
  say: 会社員
  read: かいしゃいん
  gloss: company employee
- name: am
  say: です
  gloss: am
note: '*も* takes the place of *は*.'
sentence: japanese-1/about-you/meet-at-an-event/say/employee-too
```

## Sentences

```quarry-sentences
- id: japanese-1/about-you/meet-at-an-event/say/employee-too
  say: 私も会社員です。
  words:
  - w: 私
    read: わたし
    means: I
  - w: も
    means: too
  - w: 会社員
    read: かいしゃいん
    means: company employee
  - w: です
    means: am
  means: I am a company employee too.
  note: Say *watashi mo kaishain desu*.
- id: japanese-1/about-you/meet-at-an-event/say/canada-too
  say: 私もカナダから来ました。
  words:
  - w: 私
    read: わたし
    means: I
  - w: も
    means: too
  - w: カナダ
    means: Canada
  - w: から
    means: from
  - w: 来ました
    read: きました
    means: came
  means: I am from Canada too.
  note: Say *watashi mo Kanada kara kimashita*.
- id: japanese-1/about-you/meet-at-an-event/say/me-too
  say: 私もです。
  words:
  - w: 私
    read: わたし
    means: I
  - w: も
    means: too
  - w: です
    means: am
  means: Me too.
  note: Say *watashi mo desu*. The short answer, still polite.
- id: japanese-1/about-you/meet-at-an-event/say/is-anna-a-student
  say: アンナさんは学生ですか。
  words:
  - w: アンナ
    means: Anna
  - w: さん
    means: (polite, after a name)
  - w: は
    means: as for
  - w: 学生
    read: がくせい
    means: student
  - w: です
    means: are
  - w: か
    means: (makes a question)
  means: Are you a student, Anna?
  note: Say *Anna-san wa gakusei desu ka*. Said to Anna, the name does the work of “you”.
- id: japanese-1/about-you/meet-at-an-event/say/is-saki-too
  say: さきさんも学生ですか。
  words:
  - w: さき
    means: Saki
  - w: さん
    means: (polite, after a name)
  - w: も
    means: too
  - w: 学生
    read: がくせい
    means: student
  - w: です
    means: are
  - w: か
    means: (makes a question)
  means: Are you a student too, Saki?
  note: Say *Saki-san mo gakusei desu ka*.
- id: japanese-1/about-you/meet-at-an-event/say/i-see
  say: そうですか。
  words:
  - w: そう
    means: so
  - w: です
    means: is
  - w: か
    means: (takes in what was said)
  means: I see.
  note: Say *sou desu ka*, and let the voice fall.
```

## Why it works

*も* belongs to the word in front of it, so *私も* says that you join the others. The English “too” can stand far from the word it means [src:tofugu-mo].

With a rising voice, *そうですか* is a question, “Is that so?” [src:tofugu-ka]. With a falling voice, it tells the other person that you have understood [src:nhk-lesson-3]. It keeps a talk going while you think of your next question.

## The rule

Use *も* when something has been said of one person and is true of another as well [src:tofugu-mo]. Put it right after the word for that other person, and leave out *は* [src:imabi-mo]. *私もです* is the short “me too” [src:irodori-l3]. Speak to a person by name, with *さん*. When it is clear whom you mean, leave out the “you” [src:irodori-l3].

## Dialogue

```quarry-dialogue
title: At an international evening
lines:
- who: Ben
  say: はじめまして。ベンです。お名前は？
  words:
  - w: はじめまして
    means: how do you do
  - w: ベン
    means: Ben
  - w: です
    means: am
  - w: お名前
    read: おなまえ
    means: your name
  - w: は
    means: as for
  means: How do you do? I am Ben. What is your name?
- who: Aoi
  say: あおいです。ベンさんはどちらから来ましたか。
  words:
  - w: あおい
    means: Aoi
  - w: です
    means: am
  - w: ベン
    means: Ben
  - w: さん
    means: (polite, after a name)
  - w: は
    means: as for
  - w: どちら
    means: where (polite)
  - w: から
    means: from
  - w: 来ました
    read: きました
    means: came
  - w: か
    means: (makes a question)
  means: I am Aoi. Where are you from, Ben?
- who: Ben
  say: アメリカから来ました。あおいさんは学生ですか。
  words:
  - w: アメリカ
    means: the United States
  - w: から
    means: from
  - w: 来ました
    read: きました
    means: came
  - w: あおい
    means: Aoi
  - w: さん
    means: (polite, after a name)
  - w: は
    means: as for
  - w: 学生
    read: がくせい
    means: student
  - w: です
    means: are
  - w: か
    means: (makes a question)
  means: I am from the United States. Are you a student, Aoi?
- who: Aoi
  say: いいえ、ちがいます。会社員です。
  words:
  - w: いいえ
    means: "no"
  - w: ちがいます
    means: it is different
  - w: 会社員
    read: かいしゃいん
    means: company employee
  - w: です
    means: am
  means: No, I am not. I am a company employee.
- who: Ben
  say: そうですか。私も会社員です。
  words:
  - w: そう
    means: so
  - w: です
    means: is
  - w: か
    means: (takes in what was said)
  - w: 私
    read: わたし
    means: I
  - w: も
    means: too
  - w: 会社員
    read: かいしゃいん
    means: company employee
  - w: です
    means: am
  means: I see. I am a company employee too.
- who: Aoi
  say: アンナさんも会社員ですか。
  words:
  - w: アンナ
    means: Anna
  - w: さん
    means: (polite, after a name)
  - w: も
    means: too
  - w: 会社員
    read: かいしゃいん
    means: company employee
  - w: です
    means: are
  - w: か
    means: (makes a question)
  means: Are you a company employee too, Anna?
- who: Anna
  say: いいえ、私は看護師です。よろしくお願いします。
  words:
  - w: いいえ
    means: "no"
  - w: 私
    read: わたし
    means: I
  - w: は
    means: as for
  - w: 看護師
    read: かんごし
    means: nurse
  - w: です
    means: am
  - w: よろしく
    means: well, kindly
  - w: お願いします
    read: おねがいします
    means: please, I ask
  means: No, I am a nurse. Pleased to meet you.
- who: Aoi
  say: こちらこそ、よろしくお願いします。
  words:
  - w: こちらこそ
    means: I am the one, likewise
  - w: よろしく
    means: well, kindly
  - w: お願いします
    read: おねがいします
    means: please, I ask
  means: The pleasure is mine.
```

## Worked example

```quarry-example
id: japanese-1/about-you/meet-at-an-event/example/say-that-it-is-so-for-you-too
title: Say that it is so for you too
q: At an event Ben tells you *アメリカから来ました。* You are from the United States as well. What do you say, with the word for “I”?
steps:
- do: Begin with *私*.
  because: You are the other person for whom it is true.
- do: Put *も* after it, and no *は*.
  because: '*も* takes the place of *は*.'
- do: 'Repeat what Ben said: *アメリカから来ました。*'
  because: The fact stays the same, and the person changes.
a: 私もアメリカから来ました。
a_words:
- w: 私
  read: わたし
  means: I
- w: も
  means: too
- w: アメリカ
  means: the United States
- w: から
  means: from
- w: 来ました
  read: きました
  means: came
```

## The trap

Cold: *あなたは学生ですか。* to Anna. Right: *アンナさんは学生ですか。* A dictionary gives *あなた*, *anata*, for “you”, but in conversation you hardly use it to a person whose name you know [src:irodori-l3]. It can sound as if you spoke from above [src:tofugu-second-person]. To notice it, listen for a “you” in your English sentence. In Japanese, say the name with *さん* there, or nothing.

## Reminders

```quarry-remind
- skill: Ask someone's name
  text: '*お名前は？* opens the talk, and from then on the name with *さん* stands for “you”.'
- skill: Say where you are from
  text: '*どちらから来ましたか* is the second question, and the answer is the place with *から来ました*.'
- skill: Say what you do
  text: '*私は会社員です* becomes *私も会社員です* when the other person is one as well.'
- skill: Ask a yes or no question
  text: '*いいえ、ちがいます* answers a wrong guess, and the fact follows.'
- skill: Write a short profile of yourself
  text: '*よろしくお願いします* closes the talk as it closes a profile.'
```

## Practice

```quarry-practice
- id: japanese-1/about-you/meet-at-an-event/practice/which-says-too
  kind: pick
  q: Aoi is a company employee, and so are you. Which sentence says “I am a company employee too”?
  options:
  - 私は会社員です。
  - 私も会社員です。
  - 私はも会社員です。
  a: 私も会社員です。
  target: true
  why: '*も* stands in the place of *は*. The two do not stand together.'
- id: japanese-1/about-you/meet-at-an-event/practice/ask-ben
  kind: pick
  q: You know that the man beside you is called Ben. What is the usual polite way to ask him whether he is a student?
  options:
  - ベンさんは学生ですか。
  - あなたは学生ですか。
  - 私は学生ですか。
  a: ベンさんは学生ですか。
  target: true
  why: The name with *さん* does the work of “you”.
- id: japanese-1/about-you/meet-at-an-event/practice/show-you-understand
  kind: pick
  q: Saki tells you about her work. Which words say “I see”, with a falling voice?
  options:
  - '*chigaimasu*'
  - '*onamae wa*'
  - '*sou desu ka*'
  a: '*sou desu ka*'
  why: '*そうですか* shows that you have understood. *ちがいます* would say that she is wrong.'
- id: japanese-1/about-you/meet-at-an-event/practice/order-canada-too
  kind: order
  q: Someone has told you that he is from Canada. Say “I am from Canada too”, begin with the word for “I” and end with *kimashita*. The tiles are *Kanada*, *kara*, *kimashita*, *mo* and *watashi*.
  tiles:
  - から
  - も
  - 来ました
  - カナダ
  - 私
  a: 私もカナダから来ました。
  why: '*私も* opens, and the rest is the sentence you know.'
- id: japanese-1/about-you/meet-at-an-event/practice/type-me-too
  kind: type
  q: 'Someone says *学生です。*, and you are a student as well. Write the short answer “Me too” in three words: *watashi*, the word for “too”, and *desu*.'
  a: 私もです。
  read: わたし も です
  target: true
  why: Type *watashi mo desu*.
- id: japanese-1/about-you/meet-at-an-event/practice/type-is-saki-too
  kind: type
  q: Anna is a student. Now ask Saki “Are you a student too, Saki?” Begin with her name in hiragana and *san*, and use *gakusei desu ka*.
  a: さきさんも学生ですか。
  read: さき さん も がくせい です か
  target: true
  why: '*も* follows *さん*, and no word for “you” is needed.'
- id: japanese-1/about-you/meet-at-an-event/practice/type-name-and-question
  kind: type
  q: 'Your name is Aoi, written in hiragana. At an event someone asks for your name. Write two short sentences: your name with *desu* and no word for “I”, and then the question *onamae wa*.'
  a: あおいです。お名前は？
  read: あおい です おなまえ は
  target: true
  why: You answer, and you ask the same thing back.
- id: japanese-1/about-you/meet-at-an-event/practice/hear-employee-too
  kind: hear
  q: Write what you hear, in hiragana or in Latin letters.
  sentence: japanese-1/about-you/meet-at-an-event/say/employee-too
  why: After *わたし* you hear *mo*, and not *wa*.
- id: japanese-1/about-you/meet-at-an-event/practice/hear-i-see
  kind: hear
  q: Write what you hear, in hiragana or in Latin letters.
  sentence: japanese-1/about-you/meet-at-an-event/say/i-see
  why: The voice falls, so it says “I see”.
- id: japanese-1/about-you/meet-at-an-event/practice/say-is-anna
  kind: say
  q: 'You talk to Anna. Ask her aloud, with her name: Are you a student, Anna?'
  sentence: japanese-1/about-you/meet-at-an-event/say/is-anna-a-student
  why: The name and *wa* in one breath, and the voice rises on *ka*.
```

## Flash cards

```quarry-flash
- id: japanese-1/about-you/meet-at-an-event/flash/too
  q: too, in the place of *は*
  a: も
  target: a
- id: japanese-1/about-you/meet-at-an-event/flash/me-too
  q: Me too.
  a: 私もです。
  target: a
  read: わたし も です
- id: japanese-1/about-you/meet-at-an-event/flash/i-see
  q: I see. With a falling voice
  a: そうですか。
  target: a
- id: japanese-1/about-you/meet-at-an-event/flash/employee-too
  q: 私も会社員です。
  a: I am a company employee too.
  target: q
  read: わたし も かいしゃいん です
- id: japanese-1/about-you/meet-at-an-event/flash/is-anna-a-student
  q: アンナさんは学生ですか。
  a: 'Are you a student, Anna? Or about her: Is Anna a student?'
  target: q
  read: アンナ さん は がくせい です か
```

## Quick checks

```quarry-quick
- id: japanese-1/about-you/meet-at-an-event/quick/mo-or-wa
  q: '*も* and *は*: do both stand after *私* in “I am a student too”?'
  a: No, *も* alone.
  why: '*は* drops out when *も* comes.'
  cite: imabi-mo
- id: japanese-1/about-you/meet-at-an-event/quick/instead-of-you
  q: You talk to Saki. What do you say in place of “you”?
  a: '*さきさん*, or nothing at all.'
  why: The name is usual, and where it is clear whom you mean, you can leave it out.
  cite: irodori-l3
- id: japanese-1/about-you/meet-at-an-event/quick/falling-voice
  q: '*そうですか* with a falling voice: does it ask for an answer?'
  a: No.
  why: It says that you have understood.
  cite: nhk-lesson-3
```
