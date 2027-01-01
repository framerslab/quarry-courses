---
id: "8809c07f-0223-53e8-9757-4053bd40f9ff"
slug: say-goodbye
title: Say goodbye
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: japanese-1/first-words/say-goodbye
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: imabi-greetings
    publisher: IMABI
    title: Greeting phrases
    url: https://imabi.org/greeting-phrases/
    accessed: "2026-12-31"
    license: © IMABI. Cited for facts, in our own words.
    section: Good Morning; hello and good evening; leaving
  - id: irodori-l1
    publisher: The Japan Foundation
    title: 'Irodori: Japanese for Life in Japan, Starter, lesson 1'
    url: https://www.irodori.jpf.go.jp/assets/data/starter/pdf/X_L01.pdf
    accessed: "2026-12-31"
    license: © The Japan Foundation. Cited for facts, in our own words.
    section: the greetings, the goodbyes, the thanks; how to input Japanese characters; Greeting gestures; Sayoonara
  - id: nihongobenkyo-goodbye
    publisher: Nihongo Benkyo
    title: How to say goodbye in Japanese
    url: https://nihongobenkyo.com/how-to-say-goodbye-in-japanese
    accessed: "2026-12-31"
    license: © Nihongo Benkyo. Cited for facts, in our own words.
    section: Casual goodbyes; Polite goodbyes; good night
  - id: tofugu-pronunciation
    publisher: Tofugu
    title: Japanese Pronunciation Guide
    url: https://www.tofugu.com/japanese/japanese-pronunciation/
    accessed: "2026-12-31"
    license: © Tofugu LLC. Cited for facts, in our own words.
    section: the vowels; dropping す, ち and し
---

# Say goodbye

## In plain words

To say goodbye to a friend or a close colleague you will see the next day, say *またあした* [src:nihongobenkyo-goodbye]. *またあした*, *mata ashita*, means “See you tomorrow”, and word by word it is “again tomorrow”.

To a friend, *じゃあ、また*, *jaa, mata*, is enough: “well then, again” [src:irodori-l1].

With a client, a doctor or a person you do not know well, say *しつれいします*, *shitsurei shimasu*. It is the polite goodbye [src:nihongobenkyo-goodbye].

## The pattern

```quarry-pattern
slots:
- name: again
  say: また
  gloss: again
- name: when
  say: あした
  gloss: tomorrow
note: '*また* comes first, then the day.'
sentence: japanese-1/first-words/say-goodbye/say/see-you-tomorrow
```

## Sentences

```quarry-sentences
- id: japanese-1/first-words/say-goodbye/say/see-you-tomorrow
  say: またあした。
  words:
  - w: また
    means: again
  - w: あした
    means: tomorrow
  means: See you tomorrow.
  note: Say *mata ashita*. The *i* of *shi* is hardly heard.
- id: japanese-1/first-words/say-goodbye/say/see-you
  say: じゃあ、また。
  words:
  - w: じゃあ
    means: well then
  - w: また
    means: again
  means: See you.
  note: Say *jaa, mata*. To friends. *じゃ*, with its small *ゃ*, is one beat, and *あ* is the next.
- id: japanese-1/first-words/say-goodbye/say/goodbye-polite
  say: しつれいします。
  words:
  - w: しつれいします
    means: goodbye (polite)
  means: Goodbye.
  note: 'Say *shitsurei shimasu*: *rei* sounds like a long *re*. When you leave a room or a person, politely.'
- id: japanese-1/first-words/say-goodbye/say/good-night
  say: おやすみなさい。
  words:
  - w: おやすみなさい
    means: good night
  means: Good night.
  note: Say *oyasuminasai*. When someone is about to go to bed.
- id: japanese-1/first-words/say-goodbye/say/everyone-tomorrow
  say: みなさん、またあした。
  words:
  - w: みなさん
    means: everyone
  - w: また
    means: again
  - w: あした
    means: tomorrow
  means: See you tomorrow, everyone.
  note: Say *minasan, mata ashita*.
- id: japanese-1/first-words/say-goodbye/say/farewell
  say: さようなら。
  words:
  - w: さようなら
    means: farewell
  means: Farewell.
  note: Say *sayounara*. For a long parting, or from students to a teacher. You will need it rarely.
```

## Why it works

In a goodbye, *また* looks forward: you expect to meet again [src:nihongobenkyo-goodbye] [src:irodori-l1]. Taken literally, *しつれいします* says “I am being rude”: *しつれい* is rudeness, and *します* is “I do”. You excuse yourself for leaving [src:nihongobenkyo-goodbye]. The same phrase can close a phone call or a visit to an office [src:nihongobenkyo-goodbye].

## The rule

To friends, say *じゃあ、また* [src:irodori-l1]. To a friend or a close colleague you will meet the next day, say *またあした* [src:nihongobenkyo-goodbye]. The *i* of *ashita* is hardly heard [src:tofugu-pronunciation]. To someone you should show respect to, say *しつれいします* [src:imabi-greetings]. Say *おやすみなさい* when one of you is about to go to bed. It is not a goodbye for every evening [src:nihongobenkyo-goodbye].

## Dialogue

```quarry-dialogue
title: Four people leave a building
lines:
- who: Tanaka
  say: しつれいします。
  words:
  - w: しつれいします
    means: goodbye (polite)
  means: Goodbye.
- who: Anna
  say: しつれいします。
  words:
  - w: しつれいします
    means: goodbye (polite)
  means: Goodbye.
- who: Saki
  say: じゃあ、また。
  words:
  - w: じゃあ
    means: well then
  - w: また
    means: again
  means: See you.
- who: Aoi
  say: またあした。
  words:
  - w: また
    means: again
  - w: あした
    means: tomorrow
  means: See you tomorrow.
- who: Anna
  say: またあした。
  words:
  - w: また
    means: again
  - w: あした
    means: tomorrow
  means: See you tomorrow.
```

## Worked example

```quarry-example
id: japanese-1/first-words/say-goodbye/example/leave-an-office
title: Leave an office
q: You have had a meeting at a client's office, and the next one is in a month. How do you say goodbye?
steps:
- do: 'Look at the person: a client, so the goodbye is polite.'
  because: '*じゃあ、また* is for friends.'
- do: Ask whether you will meet tomorrow. You will not, so *またあした* does not fit.
  because: '*あした* is the very next day.'
- do: Say *しつれいします。*
  because: It excuses you for leaving, and it is polite enough for a client.
a: しつれいします。
a_words:
- w: しつれいします
  means: goodbye (polite)
```

## The trap

Too heavy: *さようなら。* to a colleague you will see tomorrow. Right: *またあした。* The word is famous outside Japan, and in daily life it is rarely used. It suits a parting for good, and students say it to their teachers [src:irodori-l1]. Before you say it, ask yourself: will I see this person again soon? If so, *また* fits, or *しつれいします* where you must be polite.

## Reminders

```quarry-remind
- skill: Say hello
  text: '*みなさん*, “everyone”, opens a goodbye to a group as it opens a hello.'
```

## Practice

```quarry-practice
- id: japanese-1/first-words/say-goodbye/practice/friend
  kind: pick
  q: You leave a café and say goodbye to a friend. What do you say?
  options:
  - '*jaa, mata*'
  - '*shitsurei shimasu*'
  - '*sayounara*'
  a: '*jaa, mata*'
  why: 'It is short and warm: well then, again.'
- id: japanese-1/first-words/say-goodbye/practice/doctor
  kind: pick
  q: You leave the doctor's room. What do you say?
  options:
  - '*jaa, mata*'
  - '*shitsurei shimasu*'
  - '*oyasuminasai*'
  a: '*shitsurei shimasu*'
  why: It is the polite way to leave a room.
- id: japanese-1/first-words/say-goodbye/practice/bedtime
  kind: pick
  q: Your host switches off the light in the hall and goes to bed. What do you say?
  options:
  - '*konbanwa*'
  - '*oyasuminasai*'
  a: '*oyasuminasai*'
  why: '*こんばんは* greets, and *おやすみなさい* closes the day.'
- id: japanese-1/first-words/say-goodbye/practice/order-tomorrow
  kind: order
  q: Say goodbye until tomorrow, “again” first. The tiles are *ashita* and *mata*.
  tiles:
  - あした
  - また
  a: またあした。
  why: '*また* comes first, and the day follows.'
- id: japanese-1/first-words/say-goodbye/practice/type-tomorrow
  kind: type
  q: You leave a colleague you will see the next day. Write “See you tomorrow.” with this lesson's two words for “again” and “tomorrow”.
  a: またあした。
  target: true
  why: Type *mata ashita*.
  accept:
  - あした、また。
- id: japanese-1/first-words/say-goodbye/practice/type-polite
  kind: type
  q: You leave a client's office. Write the polite goodbye of this lesson, all seven letters of it.
  a: しつれいします。
  target: true
  why: Type *shitsurei shimasu*.
- id: japanese-1/first-words/say-goodbye/practice/hear-see-you
  kind: hear
  q: Write what you hear, in hiragana or in Latin letters.
  sentence: japanese-1/first-words/say-goodbye/say/see-you
  why: 'Two parts with a breath between them: *jaa*, *mata*.'
- id: japanese-1/first-words/say-goodbye/practice/hear-tomorrow
  kind: hear
  q: Write what you hear, in hiragana or in Latin letters.
  sentence: japanese-1/first-words/say-goodbye/say/see-you-tomorrow
  why: '*mata*, then *ashita*: the *i* is hardly heard, and *shi* still takes its beat.'
- id: japanese-1/first-words/say-goodbye/practice/say-polite
  kind: say
  q: 'Say it aloud as you leave a room: goodbye, politely.'
  sentence: japanese-1/first-words/say-goodbye/say/goodbye-polite
  why: The last *u* is hardly heard.
- id: japanese-1/first-words/say-goodbye/practice/say-everyone
  kind: say
  q: 'Say it aloud to a group: see you tomorrow, everyone.'
  sentence: japanese-1/first-words/say-goodbye/say/everyone-tomorrow
  why: A short breath at the comma, then *mata ashita* in one go.
```

## Flash cards

```quarry-flash
- id: japanese-1/first-words/say-goodbye/flash/see-you
  q: see you, to a friend
  a: じゃあ、また
  target: a
- id: japanese-1/first-words/say-goodbye/flash/tomorrow
  q: あした
  a: tomorrow
  target: q
- id: japanese-1/first-words/say-goodbye/flash/again
  q: また
  a: again
  target: q
- id: japanese-1/first-words/say-goodbye/flash/polite
  q: goodbye, polite
  a: しつれいします
  target: a
- id: japanese-1/first-words/say-goodbye/flash/good-night
  q: おやすみなさい
  a: good night
  target: q
- id: japanese-1/first-words/say-goodbye/flash/farewell
  q: さようなら
  a: farewell, for a long parting
  target: q
```

## Quick checks

```quarry-quick
- id: japanese-1/first-words/say-goodbye/quick/sayounara
  q: Do friends or colleagues say *さようなら* to each other every day?
  a: No, rarely.
  why: Between people who meet often, *じゃあ、また* or *しつれいします* is usual.
  cite: irodori-l1
- id: japanese-1/first-words/say-goodbye/quick/literal
  q: What does *しつれいします* say, taken literally?
  a: “I am being rude.”
  why: You excuse yourself for leaving.
  cite: nihongobenkyo-goodbye
```
