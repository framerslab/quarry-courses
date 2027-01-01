---
id: "373a80b7-3422-53b7-b1ac-bdba69c82bc8"
slug: say-your-name
title: Say your name
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: japanese-1/first-words/say-your-name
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
  - id: irodori-l3
    publisher: The Japan Foundation
    title: 'Irodori: Japanese for Life in Japan, Starter, lesson 3'
    url: https://www.irodori.jpf.go.jp/assets/data/starter/pdf/X_L03.pdf
    accessed: "2026-12-31"
    license: © The Japan Foundation. Cited for facts, in our own words.
    section: 'the self-introductions; です, and leaving out “I”; a first meeting that opens with こんにちは; How to call someone; Japanese characters: kanji from China, katakana for foreign names'
  - id: tofugu-desu
    publisher: Tofugu
    title: 'です: the word for politeness'
    url: https://www.tofugu.com/japanese-grammar/desu/
    accessed: "2026-12-31"
    license: © Tofugu LLC. Cited for facts, in our own words.
    section: です as a politeness marker; です with nouns
  - id: tofugu-first-person
    publisher: Tofugu
    title: First-person pronouns
    url: https://www.tofugu.com/japanese-grammar/first-person-pronouns/
    accessed: "2026-12-31"
    license: © Tofugu LLC. Cited for facts, in our own words.
    section: First-person pronouns can be omitted
  - id: tofugu-pronunciation
    publisher: Tofugu
    title: Japanese Pronunciation Guide
    url: https://www.tofugu.com/japanese/japanese-pronunciation/
    accessed: "2026-12-31"
    license: © Tofugu LLC. Cited for facts, in our own words.
    section: the vowels; dropping す, ち and し
  - id: wikibooks-pronunciation
    publisher: Wikibooks
    title: 'Japanese: Pronunciation'
    url: https://en.wikibooks.org/wiki/Japanese/Pronunciation
    accessed: "2026-12-31"
    license: Creative Commons Attribution-ShareAlike. Cited for facts, in our own words.
    section: the opening paragraphs, on consonants and the vowel that follows; Mora; Long vowels; Devoicing
  - id: wikipedia-honorifics
    publisher: Wikipedia
    title: Japanese honorifics
    url: https://en.wikipedia.org/wiki/Japanese_honorifics
    accessed: "2026-12-31"
    license: Creative Commons Attribution-ShareAlike. Cited for facts, in our own words.
    section: the use of the suffixes
---

# Say your name

## In plain words

To give your name, say it and add *です* [src:irodori-l3]. *アンナです*, *Anna desu*, means “I am Anna.”

At a first meeting, open with *はじめまして*, *hajimemashite*, “How do you do?” Then comes your name [src:irodori-l3].

You need no word for “I” here, because everyone can see whose name it is [src:irodori-l3]. *アンナ* is written in katakana, the second set of letters, which is often used for names from abroad [src:irodori-l3]. You will read it in a later unit.

## The pattern

```quarry-pattern
slots:
- name: name
  say: アンナ
  gloss: Anna
- name: am
  say: です
  gloss: am
note: Your name first, then *です*. It closes the sentence.
sentence: japanese-1/first-words/say-your-name/say/i-am-anna
```

## Sentences

```quarry-sentences
- id: japanese-1/first-words/say-your-name/say/i-am-anna
  say: アンナです。
  words:
  - w: アンナ
    means: Anna
  - w: です
    means: am
  means: I am Anna.
  note: Say *Anna desu*. *Anna* has three beats, *a-n-na*, and *desu* sounds like *des*.
- id: japanese-1/first-words/say-your-name/say/i-am-aoi
  say: あおいです。
  words:
  - w: あおい
    means: Aoi
  - w: です
    means: am
  means: I am Aoi.
  note: Say *Aoi desu*. This name is written with letters you know.
- id: japanese-1/first-words/say-your-name/say/how-do-you-do
  say: はじめまして。
  words:
  - w: はじめまして
    means: how do you do
  means: How do you do?
  note: Say *hajimemashite*. It belongs to a first meeting.
- id: japanese-1/first-words/say-your-name/say/first-meeting-saki
  say: はじめまして。さきです。
  words:
  - w: はじめまして
    means: how do you do
  - w: さき
    means: Saki
  - w: です
    means: am
  means: How do you do? I am Saki.
  note: Say *hajimemashite. Saki desu.*
- id: japanese-1/first-words/say-your-name/say/first-meeting-tanaka
  say: はじめまして。たなかです。
  words:
  - w: はじめまして
    means: how do you do
  - w: たなか
    means: Tanaka
  - w: です
    means: am
  means: How do you do? I am Tanaka.
  note: Say *hajimemashite. Tanaka desu.* Tanaka is a family name.
- id: japanese-1/first-words/say-your-name/say/anna-brown
  say: アンナ・ブラウンです。
  words:
  - w: アンナ
    means: Anna
  - w: ブラウン
    means: Brown
  - w: です
    means: am
  means: I am Anna Brown.
  note: Say *Anna Buraun desu*. A dot stands between the parts of a foreign name.
```

## Why it works

Japanese often leaves out what both people know [src:irodori-l3]. English puts “I am” in front, and Japanese is content with the name and a polite close. A foreign name takes on Japanese sounds. In Japanese a vowel comes after nearly every consonant [src:wikibooks-pronunciation], so Brown gets a *u* between *b* and *r* and becomes *Buraun*. People in Japan mostly use the family name, and a foreigner is usually called by the name they choose [src:irodori-l3]. So give the name you want to hear.

## The rule

Say your name and then *です*. *です* makes the sentence polite [src:tofugu-desu]. In standard Japanese its *u* is often hardly heard at the end of a sentence [src:tofugu-pronunciation] [src:wikibooks-pronunciation]. In some regions, around Osaka for example, you may hear it clearly [src:wikibooks-pronunciation]. Leave out “I” when it is clear that you mean yourself [src:tofugu-first-person]. Say *はじめまして* before your name when you meet a person for the first time [src:imabi-greetings-2].

## Dialogue

```quarry-dialogue
title: A new neighbor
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
- who: Tanaka
  say: どうぞ。
  words:
  - w: どうぞ
    means: here you are
  means: This is for you.
- who: Anna
  say: ありがとうございます。
  words:
  - w: ありがとう
    means: thanks
  - w: ございます
    means: (makes it polite)
  means: Thank you.
```

## Worked example

```quarry-example
id: japanese-1/first-words/say-your-name/example/introduce-yourself-at-a-cooking-club
title: Introduce yourself at a cooking club
q: It is your first evening at a cooking club, and your name is Saki. A member you have never met looks at you. What do you say?
steps:
- do: Open with *はじめまして。*
  because: It is the phrase for a first meeting.
- do: 'Say your name: *さき*. No word for “I” comes before it.'
  because: It is clear who is meant.
- do: Close with *です。*
  because: It makes the sentence polite, which suits people who have never met.
a: はじめまして。さきです。
a_words:
- w: はじめまして
  means: how do you do
- w: さき
  means: Saki
- w: です
  means: am
```

## The trap

Wrong: *アンナさんです。* about yourself. Right: *アンナです。* You will hear people call you *アンナさん*, *Anna-san*. *さん* shows respect to another person, and you do not add it to your own name [src:wikipedia-honorifics]. To notice it, ask whose name you are saying. If it is yours, stop before *さん*.

## Reminders

```quarry-remind
- skill: Read your first five hiragana
  text: '*あおい*, the word for “blue”, is also a first name.'
- skill: 'Read ten more hiragana: ka to so'
  text: '*さき* has one bar in *さ* and two in *き*.'
```

## Practice

```quarry-practice
- id: japanese-1/first-words/say-your-name/practice/own-name
  kind: pick
  q: Your name is Saki. What do you say?
  options:
  - '*さきです。*'
  - '*さきさんです。*'
  a: '*さきです。*'
  why: '*さん* is for other people''s names.'
- id: japanese-1/first-words/say-your-name/practice/first-time
  kind: pick
  q: To whom do you say *はじめまして*?
  options:
  - to a person you meet for the first time
  - to a colleague you see every day
  a: to a person you meet for the first time
  why: It opens an introduction when two people first meet.
- id: japanese-1/first-words/say-your-name/practice/sound-of-desu
  kind: pick
  q: How is *です* mostly said?
  options:
  - '*des*'
  - '*de-su*, with a strong *u*'
  a: '*des*'
  why: In standard Japanese the *u* is often hardly heard at the end of a sentence.
- id: japanese-1/first-words/say-your-name/practice/order-anna
  kind: order
  q: Your name is Anna. Open with the phrase for a first meeting, then give your name. The tiles are *Anna*, *desu* and *hajimemashite*.
  tiles:
  - です
  - アンナ
  - はじめまして
  a: はじめまして。アンナです。
  why: The phrase for a first meeting, the name, and the polite close.
- id: japanese-1/first-words/say-your-name/practice/type-i-am-aoi
  kind: type
  q: Your name is Aoi, written in hiragana. Write “I am Aoi.” with *desu*, and leave out the “I”.
  a: あおいです。
  target: true
  why: The name and *です*, with no word for “I”.
- id: japanese-1/first-words/say-your-name/practice/type-first-meeting
  kind: type
  q: Your name is Saki, written in hiragana, and you meet someone for the first time. Write “How do you do? I am Saki.” with *desu*, and leave out the “I”.
  a: はじめまして。さきです。
  target: true
  why: Type *hajimemashite*, then *Saki desu*.
- id: japanese-1/first-words/say-your-name/practice/hear-anna
  kind: hear
  q: Write what you hear. The speaker's name comes from abroad, so it is written in katakana. Hiragana and Latin letters are fine too.
  sentence: japanese-1/first-words/say-your-name/say/i-am-anna
  why: The name, and then *です*, said *des*.
- id: japanese-1/first-words/say-your-name/practice/hear-tanaka
  kind: hear
  q: Write what you hear, in hiragana or in Latin letters.
  sentence: japanese-1/first-words/say-your-name/say/first-meeting-tanaka
  why: 'A first meeting, and then a family name: *Tanaka*.'
  accept:
  - a: はじめまして。田中です。
    read: はじめまして たなか です
- id: japanese-1/first-words/say-your-name/practice/say-anna
  kind: say
  q: Say it aloud. Then say it again with your own name in the place of Anna.
  sentence: japanese-1/first-words/say-your-name/say/i-am-anna
  why: Your name, then *des*.
- id: japanese-1/first-words/say-your-name/practice/say-saki
  kind: say
  q: You are Saki, at a first meeting. Say it aloud.
  sentence: japanese-1/first-words/say-your-name/say/first-meeting-saki
  why: Pause at the circle between the two sentences.
```

## Flash cards

```quarry-flash
- id: japanese-1/first-words/say-your-name/flash/how-do-you-do
  q: how do you do, at a first meeting
  a: はじめまして
  target: a
- id: japanese-1/first-words/say-your-name/flash/desu
  q: です
  a: am, is or are, polite
  target: q
- id: japanese-1/first-words/say-your-name/flash/i-am-anna
  q: I am Anna.
  a: アンナです。
  target: a
- id: japanese-1/first-words/say-your-name/flash/i-am-aoi
  q: あおいです。
  a: I am Aoi, when you give your name
  target: q
```

## Quick checks

```quarry-quick
- id: japanese-1/first-words/say-your-name/quick/no-i
  q: Why does *アンナです。* have no word for “I”?
  a: Because it is clear who is meant.
  why: Japanese often leaves out the person when both speakers know.
  cite: tofugu-first-person
- id: japanese-1/first-words/say-your-name/quick/what-desu-does
  q: What does *です* add to a sentence?
  a: Politeness.
  why: It closes the sentence and marks it as polite.
  cite: tofugu-desu
- id: japanese-1/first-words/say-your-name/quick/own-san
  q: A new neighbor is called Saki. What do you call this neighbor politely?
  a: '*さきさん*, *Saki-san*.'
  why: '*さん* shows respect to another person. Do not add it to your own name.'
  cite: wikipedia-honorifics
```
