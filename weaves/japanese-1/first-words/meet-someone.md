---
id: c20536fe-0887-5ba6-8fe5-09beb365b16e
slug: meet-someone
title: Meet someone for the first time
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: japanese-1/first-words/meet-someone
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: imabi-greetings-2
    publisher: IMABI
    title: 'Greetings II: first encounters'
    url: https://imabi.org/greetings/
    accessed: "2026-12-31"
    license: © IMABI. Cited for facts, in our own words.
    section: 'Aisatsu for First Encounters: はじめまして; よろしくお願いします, with どうぞ and いたします; the answer こちらこそ'
  - id: irodori-l1
    publisher: The Japan Foundation
    title: 'Irodori: Japanese for Life in Japan, Starter, lesson 1'
    url: https://www.irodori.jpf.go.jp/assets/data/starter/pdf/X_L01.pdf
    accessed: "2026-12-31"
    license: © The Japan Foundation. Cited for facts, in our own words.
    section: the greetings, the goodbyes, the thanks; how to input Japanese characters; Greeting gestures; Sayoonara
  - id: irodori-l3
    publisher: The Japan Foundation
    title: 'Irodori: Japanese for Life in Japan, Starter, lesson 3'
    url: https://www.irodori.jpf.go.jp/assets/data/starter/pdf/X_L03.pdf
    accessed: "2026-12-31"
    license: © The Japan Foundation. Cited for facts, in our own words.
    section: 'the self-introductions; です, and leaving out “I”; a first meeting that opens with こんにちは; How to call someone; Japanese characters: kanji from China, katakana for foreign names'
  - id: nhk-yoroshiku
    publisher: NHK World Radio Japan
    title: 'Easy Japanese, Vocabulary List: Lesson 1'
    url: https://www3.nhk.or.jp/nhkworld/lesson/english/vocabulary/list/1_03.html
    accessed: "2026-12-31"
    license: © NHK. Cited for facts, in our own words.
    section: YOROSHIKU ONEGAI SHIMASU, and the answer KOCHIRAKOSO
---

# Meet someone for the first time

## In plain words

A common polite introduction has three parts: *はじめまして*, your name, and *よろしくおねがいします* [src:irodori-l3]. *よろしくおねがいします*, *yoroshiku onegaishimasu*, means “Pleased to meet you”, and it comes at the end.

It asks the other person to be kind to you from now on [src:imabi-greetings-2]. The answer can be the same phrase with *こちらこそ*, *kochira koso*, in front [src:imabi-greetings-2]: “the pleasure is mine”.

Everything else in this lesson you know. Now you put it together.

## The pattern

```quarry-pattern
slots:
- name: kindly
  say: よろしく
  gloss: well, kindly
- name: please
  say: おねがいします
  gloss: please, I ask
note: Here the two words are said as one phrase.
sentence: japanese-1/first-words/meet-someone/say/pleased
```

## Sentences

```quarry-sentences
- id: japanese-1/first-words/meet-someone/say/pleased
  say: よろしくおねがいします。
  words:
  - w: よろしく
    means: well, kindly
  - w: おねがいします
    means: please, I ask
  means: Pleased to meet you.
  note: Say *yoroshiku onegaishimasu*. After your name.
- id: japanese-1/first-words/meet-someone/say/anna-pleased
  say: アンナです。よろしくおねがいします。
  words:
  - w: アンナ
    means: Anna
  - w: です
    means: am
  - w: よろしく
    means: well, kindly
  - w: おねがいします
    means: please, I ask
  means: I am Anna. Pleased to meet you.
  note: Say *Anna desu. Yoroshiku onegaishimasu.*
- id: japanese-1/first-words/meet-someone/say/likewise
  say: こちらこそ、よろしくおねがいします。
  words:
  - w: こちらこそ
    means: I am the one, likewise
  - w: よろしく
    means: well, kindly
  - w: おねがいします
    means: please, I ask
  means: The pleasure is mine.
  note: Say *kochira koso, yoroshiku onegaishimasu*. The answer to the phrase.
- id: japanese-1/first-words/meet-someone/say/whole-introduction
  say: はじめまして。さきです。よろしくおねがいします。
  words:
  - w: はじめまして
    means: how do you do
  - w: さき
    means: Saki
  - w: です
    means: am
  - w: よろしく
    means: well, kindly
  - w: おねがいします
    means: please, I ask
  means: How do you do? I am Saki. Pleased to meet you.
  note: Say *hajimemashite. Saki desu. Yoroshiku onegaishimasu.*
- id: japanese-1/first-words/meet-someone/say/leave
  say: またあした。しつれいします。
  words:
  - w: また
    means: again
  - w: あした
    means: tomorrow
  - w: しつれいします
    means: goodbye (polite)
  means: See you tomorrow. Goodbye.
  note: Say *mata ashita. Shitsurei shimasu.*
```

## Why it works

English says how the meeting feels: “pleased to meet you”. *よろしくおねがいします* looks ahead and asks for good relations [src:imabi-greetings-2]. That is why people also end a talk with it after they have asked for a favor [src:nhk-yoroshiku]. You will also hear *どうぞ* in front of it, or *おねがいいたします*, *onegai itashimasu*, in place of *おねがいします*. Both make it more formal [src:imabi-greetings-2]. A first meeting usually comes with a small bow. Handshakes are not common [src:irodori-l1].

## The rule

At a first meeting, say *はじめまして*, then your name with *です*, and close with *よろしくおねがいします* [src:imabi-greetings-2]. You can answer the last phrase with *こちらこそ、よろしくおねがいします* [src:imabi-greetings-2]. When you part, use the goodbyes you know.

## Dialogue

```quarry-dialogue
title: The first day
lines:
- who: Tanaka
  say: はじめまして。たなかです。
  words:
  - w: はじめまして
    means: how do you do
  - w: たなか
    means: Tanaka
  - w: です
    means: am
  means: How do you do? I am Tanaka.
- who: Anna
  say: はじめまして。アンナです。
  words:
  - w: はじめまして
    means: how do you do
  - w: アンナ
    means: Anna
  - w: です
    means: am
  means: How do you do? I am Anna.
- who: Anna
  say: よろしくおねがいします。
  words:
  - w: よろしく
    means: well, kindly
  - w: おねがいします
    means: please, I ask
  means: Pleased to meet you.
- who: Tanaka
  say: こちらこそ、よろしくおねがいします。
  words:
  - w: こちらこそ
    means: I am the one, likewise
  - w: よろしく
    means: well, kindly
  - w: おねがいします
    means: please, I ask
  means: The pleasure is mine.
- who: Tanaka
  say: どうぞ。
  words:
  - w: どうぞ
    means: here you are
  means: Here you are.
- who: Anna
  say: ありがとうございます。
  words:
  - w: ありがとう
    means: thanks
  - w: ございます
    means: (makes it polite)
  means: Thank you.
- who: Tanaka
  say: またあした。しつれいします。
  words:
  - w: また
    means: again
  - w: あした
    means: tomorrow
  - w: しつれいします
    means: goodbye (polite)
  means: See you tomorrow. Goodbye.
- who: Anna
  say: しつれいします。
  words:
  - w: しつれいします
    means: goodbye (polite)
  means: Goodbye.
```

## Worked example

```quarry-example
id: japanese-1/first-words/meet-someone/example/answer-an-introduction
title: Answer an introduction
q: 'Someone says: *はじめまして。たなかです。よろしくおねがいします。* Your name is Aoi. What do you answer?'
steps:
- do: 'Return the first phrase: *はじめまして。*'
  because: For you, too, it is the first meeting.
- do: 'Give your name: *あおいです。*'
  because: The other person has given theirs.
- do: Close with *よろしくおねがいします。*
  because: The same phrase comes back. *こちらこそ* may stand in front of it.
a: はじめまして。あおいです。よろしくおねがいします。
a_words:
- w: はじめまして
  means: how do you do
- w: あおい
  means: Aoi
- w: です
  means: am
- w: よろしく
  means: well, kindly
- w: おねがいします
  means: please, I ask
```

## The trap

Too early: *よろしくおねがいします。* before your own name, because it is translated as “Pleased to meet you”. Right: in this three-part introduction, *はじめまして* opens and *よろしくおねがいします* closes [src:irodori-l3]. Some people say *こんにちは* first [src:irodori-l3]. *はじめまして* is enough by itself. To notice it, think of a frame: one phrase on each side, and your name in the middle. With someone who knows your name already, *よろしくおねがいします* can stand without the other two parts [src:imabi-greetings-2].

## Reminders

```quarry-remind
- skill: Say your name
  text: '*はじめまして* and the name with *です* are the first two parts.'
- skill: Say thank you and answer thanks
  text: With *どうぞ* you offer something. With *おねがいします* you ask.
- skill: Say goodbye
  text: '*しつれいします* is right with someone you have only met today.'
```

## Practice

```quarry-practice
- id: japanese-1/first-words/meet-someone/practice/what-comes-last
  kind: pick
  q: You have said *hajimemashite* and your name. Which phrase closes the introduction?
  options:
  - '*yoroshiku onegaishimasu*'
  - '*douzo*'
  - '*mata ashita*'
  a: '*yoroshiku onegaishimasu*'
  why: It comes last, after your name. *どうぞ* offers something, and *またあした* says goodbye.
- id: japanese-1/first-words/meet-someone/practice/answer-pleased
  kind: pick
  q: Someone closes an introduction with *よろしくおねがいします*. What do you answer?
  options:
  - '*kochira koso, yoroshiku onegaishimasu*'
  - '*iie*'
  - '*oyasuminasai*'
  a: '*kochira koso, yoroshiku onegaishimasu*'
  why: You return the phrase, with “I am the one” in front.
- id: japanese-1/first-words/meet-someone/practice/same-evening
  kind: pick
  q: The meeting is over, and you will work together tomorrow. Which goodbye says so?
  options:
  - '*sayounara*'
  - '*mata ashita, shitsurei shimasu*'
  a: '*mata ashita, shitsurei shimasu*'
  why: The next meeting, and then a polite goodbye.
- id: japanese-1/first-words/meet-someone/practice/order-introduction
  kind: order
  q: 'Your name is Anna. Put the whole introduction in the order of this lesson: the phrase for a first meeting, your name, the close. The tiles are *Anna*, *desu*, *hajimemashite*, *onegaishimasu* and *yoroshiku*.'
  tiles:
  - おねがいします
  - アンナ
  - はじめまして
  - よろしく
  - です
  a: はじめまして。アンナです。よろしくおねがいします。
  why: The opening, the name, the close.
- id: japanese-1/first-words/meet-someone/practice/type-pleased
  kind: type
  q: 'Your name is Aoi, written in hiragana. Write the end of your introduction. Use *desu* and no word for “I”, then the two words of this lesson''s pattern and no others: I am Aoi. Pleased to meet you.'
  a: あおいです。よろしくおねがいします。
  target: true
  why: Type *Aoi desu*, then *yoroshiku onegaishimasu*.
- id: japanese-1/first-words/meet-someone/practice/type-whole
  kind: type
  q: 'Your name is Saki, written in hiragana. Write the whole introduction: the phrase for a first meeting, your name with *desu* and no word for “I”, then the two words of this lesson''s pattern and no others.'
  a: はじめまして。さきです。よろしくおねがいします。
  target: true
  why: '*はじめまして* opens, and *よろしくおねがいします* closes.'
- id: japanese-1/first-words/meet-someone/practice/hear-likewise
  kind: hear
  q: Write what you hear, in hiragana or in Latin letters.
  sentence: japanese-1/first-words/meet-someone/say/likewise
  why: '*こちらこそ* first, then the phrase you have heard.'
- id: japanese-1/first-words/meet-someone/practice/say-introduction
  kind: say
  q: You are Saki, new at a cooking club. Say it aloud. Then say it with your own name.
  sentence: japanese-1/first-words/meet-someone/say/whole-introduction
  why: Three sentences and two short pauses.
- id: japanese-1/first-words/meet-someone/practice/say-likewise
  kind: say
  q: A new colleague says *yoroshiku onegaishimasu* to you. Say the same phrase back, with *kochira koso* in front.
  sentence: japanese-1/first-words/meet-someone/say/likewise
  why: 'Lean a little on *koso*: I am the one who asks.'
```

## Flash cards

```quarry-flash
- id: japanese-1/first-words/meet-someone/flash/pleased
  q: pleased to meet you, at the end of an introduction
  a: よろしくおねがいします
  target: a
- id: japanese-1/first-words/meet-someone/flash/likewise
  q: こちらこそ
  a: I am the one, likewise
  target: q
- id: japanese-1/first-words/meet-someone/flash/introduction
  q: How do you do? I am Saki. Pleased to meet you.
  a: はじめまして。さきです。よろしくおねがいします。
  target: a
- id: japanese-1/first-words/meet-someone/flash/leave
  q: またあした。しつれいします。
  a: See you tomorrow. Goodbye.
  target: q
```

## Quick checks

```quarry-quick
- id: japanese-1/first-words/meet-someone/quick/what-it-asks
  q: What does *よろしくおねがいします* ask for?
  a: Good relations from now on.
  why: It asks the listener kindly to think well of the speaker.
  cite: imabi-greetings-2
- id: japanese-1/first-words/meet-someone/quick/bow-or-hand
  q: 'What goes with a greeting in Japan more often: a bow or a handshake?'
  a: A bow.
  why: People shake hands at times in business, and it is not very common.
  cite: irodori-l1
```
