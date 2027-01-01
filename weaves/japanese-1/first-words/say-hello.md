---
id: "418534a6-8b5a-5127-be59-f0c26964402e"
slug: say-hello
title: Say hello
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: japanese-1/first-words/say-hello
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
  - id: kana-rules
    publisher: Agency for Cultural Affairs of Japan
    title: 'Modern kana usage (cabinet notice), part 2: the particles'
    url: https://www.bunka.go.jp/kokugo_nihongo/sisaku/joho/joho/kijun/naikaku/gendaikana/honbun_dai2.html
    accessed: "2026-12-31"
    license: Public notice of the Government of Japan. Cited for facts, in our own words.
    section: point 2, the letter は
  - id: ninjal-konnichiwa
    publisher: National Institute for Japanese Language and Linguistics
    title: 「こんにちは」
    url: https://kotoba.ninjal.ac.jp/qa/yokuaru/qa-18/
    accessed: "2026-12-31"
    license: © National Institute for Japanese Language and Linguistics. Cited for facts, in our own words.
    section: why the last letter is は, although it is said わ
  - id: pdx-greetings
    publisher: Portland State University
    title: 'Beginning Japanese for Professionals, Book 1: Greetings and Ritual Expressions'
    url: https://pdx.pressbooks.pub/beginningjapanese1/chapter/greetings-and-ritual-expressions/
    accessed: "2026-12-31"
    license: © Emiko Konomi, CC BY-NC 4.0. Cited for facts, in our own words.
    section: Greetings; Offering and Accepting, Thanking; Requesting
  - id: tufs-long-vowels
    publisher: Tokyo University of Foreign Studies
    title: 'TUFS Language Modules, Japanese pronunciation: 2.2.1 Long Vowels'
    url: https://www.coelang.tufs.ac.jp/ja/en/pmod/practical/02-02-01.php
    accessed: "2026-12-31"
    license: © Tokyo University of Foreign Studies. Cited for facts, in our own words.
    section: a long vowel keeps its quality for two beats; ou as one long o
  - id: wikibooks-pronunciation
    publisher: Wikibooks
    title: 'Japanese: Pronunciation'
    url: https://en.wikibooks.org/wiki/Japanese/Pronunciation
    accessed: "2026-12-31"
    license: Creative Commons Attribution-ShareAlike. Cited for facts, in our own words.
    section: the opening paragraphs, on consonants and the vowel that follows; Mora; Long vowels; Devoicing
---

# Say hello

## In plain words

To greet someone in Japanese, choose the greeting for the time of day. *こんにちは。* means “Hello”, and it belongs to the daytime [src:irodori-l1].

In the morning, say *おはようございます*, *ohayou gozaimasu*. In the evening, say *こんばんは*, *konbanwa* [src:irodori-l1].

The letters are hiragana, and this unit teaches the first sixteen of them. The note under each sentence gives its sound in Latin letters. In them, *ou* in *ohayou* is one long *o* [src:tufs-long-vowels]. You may write your answers in Latin letters too.

## The pattern

```quarry-pattern
slots:
- name: morning
  say: おはよう
  gloss: good morning
- name: day
  say: こんにちは
  gloss: hello
- name: evening
  say: こんばんは
  gloss: good evening
note: 'Three times of day, three greetings: *ohayou*, *konnichiwa*, *konbanwa*.'
```

## Sentences

```quarry-sentences
- id: japanese-1/first-words/say-hello/say/good-morning
  say: おはようございます。
  words:
  - w: おはよう
    means: good morning
  - w: ございます
    means: (makes it polite)
  means: Good morning.
  note: 'Say *ohayou gozaimasu*. Polite: to a neighbor, a colleague or a stranger.'
- id: japanese-1/first-words/say-hello/say/morning-friend
  say: おはよう。
  words:
  - w: おはよう
    means: good morning
  means: Good morning.
  note: Say *ohayou*. To friends and family.
- id: japanese-1/first-words/say-hello/say/hello
  say: こんにちは。
  words:
  - w: こんにちは
    means: hello
  means: Hello.
  note: 'Say *konnichiwa*, five beats: *ko-n-ni-chi-wa*.'
- id: japanese-1/first-words/say-hello/say/good-evening
  say: こんばんは。
  words:
  - w: こんばんは
    means: good evening
  means: Good evening.
  note: 'Say *konbanwa*, five beats: *ko-n-ba-n-wa*.'
- id: japanese-1/first-words/say-hello/say/hello-everyone
  say: みなさん、こんにちは。
  words:
  - w: みなさん
    means: everyone
  - w: こんにちは
    means: hello
  means: Hello, everyone.
  note: Say *minasan, konnichiwa*.
```

## Why it works

*ございます* makes the greeting polite and leaves its meaning as it is: the short form and the long form are both “good morning” [src:pdx-greetings]. The person you meet decides which one fits. The last letter of *こんにちは* and *こんばんは* is *は*. It is written *ha* and said *wa* in these two words [src:kana-rules] [src:ninjal-konnichiwa]. When you type them, type *ha* at the end.

## The rule

Say *おはようございます* in the morning. Say *こんにちは* by day, most of all in the afternoon, and *こんばんは* after dark [src:imabi-greetings]. To friends and family, the short *おはよう* is enough [src:pdx-greetings]. Give every beat about the same length [src:wikibooks-pronunciation]. *おはよう* has four: *o-ha-yo-o*. It is typed *ohayou*.

## Worked example

```quarry-example
id: japanese-1/first-words/say-hello/example/greet-a-neighbor-at-eight-in-the-morning
title: Greet a neighbor at eight in the morning
q: It is eight in the morning, and a neighbor you hardly know comes down the stairs. What do you say?
steps:
- do: 'Look at the hour: it is morning, so the greeting begins with *おはよう*.'
  because: '*こんにちは* belongs to the day and *こんばんは* to the evening.'
- do: 'Look at the person: a neighbor you hardly know gets the polite form, with *ございます*.'
  because: The short form is for friends and family.
- do: 'Say it with even beats: *o-ha-yo-o go-za-i-ma-su*.'
  because: The last *u* of *gozaimasu* is hardly heard.
a: おはようございます。
a_words:
- w: おはよう
  means: good morning
- w: ございます
  means: (makes it polite)
```

## The trap

Wrong: *ohaio*, like the state of Ohio. Right: *ohayou*, with *yo* in the middle and a long *o* at the end [src:imabi-greetings]. To notice it, clap four times: *o*, *ha*, *yo*, and once more while the *o* goes on. The third clap falls on *yo*.

## Practice

```quarry-practice
- id: japanese-1/first-words/say-hello/practice/morning-neighbor
  kind: pick
  q: It is seven in the morning, and you meet a neighbor at the door. What do you say?
  options:
  - '*ohayou gozaimasu*'
  - '*konnichiwa*'
  - '*konbanwa*'
  a: '*ohayou gozaimasu*'
  why: It is the polite greeting of the morning.
- id: japanese-1/first-words/say-hello/practice/morning-sister
  kind: pick
  q: Your sister comes to breakfast. Which greeting is usual in a family?
  options:
  - '*ohayou*'
  - '*ohayou gozaimasu*'
  a: '*ohayou*'
  why: The short form is for family and friends.
- id: japanese-1/first-words/say-hello/practice/three-oclock
  kind: pick
  q: It is three in the afternoon. Which greeting fits?
  options:
  - '*ohayou gozaimasu*'
  - '*konnichiwa*'
  - '*konbanwa*'
  a: '*konnichiwa*'
  why: The afternoon belongs to *こんにちは*.
- id: japanese-1/first-words/say-hello/practice/beats
  kind: pick
  q: How many beats does *ohayou* have?
  options:
  - two
  - three
  - four
  a: four
  why: '*o-ha-yo-o*: the long *o* at the end takes two of them.'
- id: japanese-1/first-words/say-hello/practice/type-good-evening
  kind: type
  q: It is nine in the evening. Write the greeting. Its last letter, *は*, is typed *ha*.
  a: こんばんは。
  target: true
  why: '*こんばんは* is said *konbanwa* and ends with *は*.'
- id: japanese-1/first-words/say-hello/practice/type-good-morning
  kind: type
  q: Write “Good morning” to a colleague, politely.
  a: おはようございます。
  target: true
  why: 'Type it as it is spelled in this lesson: *ohayou gozaimasu*.'
- id: japanese-1/first-words/say-hello/practice/hear-hello
  kind: hear
  q: Write what you hear, in hiragana or in Latin letters.
  sentence: japanese-1/first-words/say-hello/say/hello
  why: Five beats, and the last one is said *wa*.
- id: japanese-1/first-words/say-hello/practice/hear-morning-friend
  kind: hear
  q: Write what you hear, in hiragana or in Latin letters.
  sentence: japanese-1/first-words/say-hello/say/morning-friend
  why: Four beats, with no *ございます*, so it is the form for friends and family.
- id: japanese-1/first-words/say-hello/practice/say-good-morning
  kind: say
  q: 'Say it aloud, politely: good morning.'
  sentence: japanese-1/first-words/say-hello/say/good-morning
  why: Nine even beats, and the last *u* is hardly heard.
- id: japanese-1/first-words/say-hello/practice/say-hello-everyone
  kind: say
  q: 'Say it aloud to a group: hello, everyone.'
  sentence: japanese-1/first-words/say-hello/say/hello-everyone
  why: Take a short breath at the comma.
```

## Flash cards

```quarry-flash
- id: japanese-1/first-words/say-hello/flash/good-morning
  q: good morning, polite
  a: おはようございます
  target: a
- id: japanese-1/first-words/say-hello/flash/morning-friend
  q: おはよう
  a: good morning, to friends and family
  target: q
- id: japanese-1/first-words/say-hello/flash/hello
  q: hello, by day
  a: こんにちは
  target: a
- id: japanese-1/first-words/say-hello/flash/good-evening
  q: こんばんは
  a: good evening
  target: q
- id: japanese-1/first-words/say-hello/flash/everyone
  q: everyone
  a: みなさん
  target: a
```

## Quick checks

```quarry-quick
- id: japanese-1/first-words/say-hello/quick/last-letter
  q: How is the last letter of *こんにちは* said?
  a: '*wa*'
  why: It is the letter *は*, which is said *wa* here and written as *ha*.
  cite: kana-rules
- id: japanese-1/first-words/say-hello/quick/evening
  q: When do you change from *こんにちは* to *こんばんは*?
  a: In the evening, about when it gets dark.
  why: '*こんばんは* is the greeting of the evening.'
  cite: imabi-greetings
- id: japanese-1/first-words/say-hello/quick/equal-beats
  q: Is one beat of a Japanese word much longer than the others?
  a: No. Each takes about the same time.
  why: A long vowel is two beats, so it lasts about twice as long as a short one.
  cite: wikibooks-pronunciation
```
