---
id: "7c00021b-3fe5-5255-8b5d-97180d143e09"
slug: write-a-message
title: Write a short message
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: japanese-1/first-words/write-a-message
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: apple-japanese-setup
    publisher: Apple
    title: 'Japanese Input Method User Guide: Set up a Japanese input source on Mac'
    url: https://support.apple.com/guide/japanese-input-method/set-up-the-input-source-jpim10267/mac
    accessed: "2026-12-31"
    license: © Apple. Cited for facts, in our own words.
    section: the Romaji input source
  - id: apple-japanese-text
    publisher: Apple
    title: 'Japanese Input Method User Guide: Enter Japanese text using a Japanese input source on Mac'
    url: https://support.apple.com/guide/japanese-input-method/enter-japanese-text-jpim10265/mac
    accessed: "2026-12-31"
    license: © Apple. Cited for facts, in our own words.
    section: 'Use Live Conversion: kanji as you type, and the Return and Escape keys'
  - id: apple-roman-kana
    publisher: Apple
    title: 'Japanese Input Method User Guide: Roman characters and corresponding kana for Japanese on Mac'
    url: https://support.apple.com/guide/japanese-input-method/roman-characters-and-corresponding-kana-jpim10277/mac
    accessed: "2026-12-31"
    license: © Apple. Cited for facts, in our own words.
    section: the columns of あ, か and な; ん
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
  - id: microsoft-japanese-ime
    publisher: Microsoft
    title: Japanese IME
    url: https://learn.microsoft.com/en-us/globalization/input/japanese-ime
    accessed: "2026-12-31"
    license: © Microsoft. Cited for facts, in our own words.
    section: 'Type Japanese text: the candidates and the space bar; Example: the enter key'
  - id: ninjal-konnichiwa
    publisher: National Institute for Japanese Language and Linguistics
    title: 「こんにちは」
    url: https://kotoba.ninjal.ac.jp/qa/yokuaru/qa-18/
    accessed: "2026-12-31"
    license: © National Institute for Japanese Language and Linguistics. Cited for facts, in our own words.
    section: why the last letter is は, although it is said わ
  - id: tofugu-hiragana
    publisher: Tofugu
    title: 'Learn Hiragana: Tofugu''s Ultimate Guide'
    url: https://www.tofugu.com/japanese/learn-hiragana/
    accessed: "2026-12-31"
    license: © Tofugu LLC. Cited for facts, in our own words.
    section: the vowels; the K column and the S column, with notes on fonts; typing ん
  - id: wikipedia-punctuation
    publisher: Wikipedia
    title: Japanese punctuation
    url: https://en.wikipedia.org/wiki/Japanese_punctuation
    accessed: "2026-12-31"
    license: Creative Commons Attribution-ShareAlike. Cited for facts, in our own words.
    section: Full stop; Comma
---

# Write a short message

## In plain words

One way to write Japanese on a phone or a computer is to type the sounds in Latin letters and let the keyboard turn them into hiragana [src:irodori-l1]. Your first message is *おはようございます。アンナです*, “Good morning. This is Anna.”

In your settings, add the Japanese keyboard, and choose the one with Latin letters, called romaji [src:apple-japanese-setup]. Type *a* and you get *あ*. Type *ka* and you get *か*. The spellings in this lesson are for a romaji keyboard where *nn* gives *ん*, the *n* that has a beat of its own [src:apple-roman-kana]. So *アンナ* is typed *annna*: *nn*, then *na* for the last beat. Choose the katakana from the list that the keyboard offers [src:microsoft-japanese-ime]. Sometimes one *n* is enough for *ん* [src:tofugu-hiragana], and keyboards can differ in this. When you type *annna*, or the two greetings with *ん* in the table, look at the letters on the screen. Add or take out an *n* if they are not right.

By hand, you add one new letter today: *た*, *ta*. With it you can write *あした*, “tomorrow”.

## The pattern

```quarry-pattern
slots:
- name: greeting
  say: おはよう
  gloss: good morning
- name: polite
  say: ございます
  gloss: (makes it polite)
- name: name
  say: アンナ
  gloss: Anna
- name: am
  say: です
  gloss: am
note: A greeting and a circle, then the name and a circle.
sentence: japanese-1/first-words/write-a-message/say/morning-anna
```

## Sentences

```quarry-sentences
- id: japanese-1/first-words/write-a-message/say/morning-anna
  say: おはようございます。アンナです。
  words:
  - w: おはよう
    means: good morning
  - w: ございます
    means: (makes it polite)
  - w: アンナ
    means: Anna
  - w: です
    means: am
  means: Good morning. This is Anna.
  note: Say *ohayou gozaimasu. Anna desu.* Type *ohayougozaimasu* and a period. Type *annna*, choose *アンナ*, then type *desu* and a period.
- id: japanese-1/first-words/write-a-message/say/thanks-tomorrow
  say: ありがとうございます。またあした。
  words:
  - w: ありがとう
    means: thanks
  - w: ございます
    means: (makes it polite)
  - w: また
    means: again
  - w: あした
    means: tomorrow
  means: Thank you. See you tomorrow.
  note: Say *arigatou gozaimasu. Mata ashita.* Type *arigatougozaimasu*, then *mataashita*.
- id: japanese-1/first-words/write-a-message/say/everyone-aoi
  say: みなさん、こんにちは。あおいです。
  words:
  - w: みなさん
    means: everyone
  - w: こんにちは
    means: hello
  - w: あおい
    means: Aoi
  - w: です
    means: am
  means: Hello, everyone. This is Aoi.
  note: Say *minasan, konnichiwa. Aoi desu.* The *は* of *こんにちは* is typed *ha*.
- id: japanese-1/first-words/write-a-message/say/friend-tomorrow
  say: ありがとう。じゃあ、またあした。
  words:
  - w: ありがとう
    means: thanks
  - w: じゃあ
    means: well then
  - w: また
    means: again
  - w: あした
    means: tomorrow
  means: Thanks. See you tomorrow, then.
  note: Say *arigatou. Jaa, mata ashita.* To a friend.
```

## Why it works

The keyboard follows the spelling and not the sound [src:irodori-l1]. That is why this course spells *arigatou* with *ou*: what you read here is nearly what you type. Two things differ: the *wa* that ends *konnichiwa* and *konbanwa* is typed *ha*, and *ん* is often typed *nn*. The keyboard also offers kanji [src:microsoft-japanese-ime], the characters that came from China [src:irodori-l3]. For *あした* it may show *明日*, *あした*: the same word with the same sound. When the list shows both, take the hiragana for now. On a computer, the enter key keeps what the screen shows, so look at the letters first [src:apple-japanese-text]. On some computers you see hiragana until you press the space bar [src:microsoft-japanese-ime]. On others the words can turn into kanji as you type, and the escape key brings the hiragana back [src:apple-japanese-text].

## The rule

End a statement with a small circle, *。* A comma, *、*, marks a pause inside it. Put no space after either mark [src:wikipedia-punctuation], and none between words. Type *は* as *ha*, even where you say *wa*. Type *n* twice for *ん* [src:irodori-l1]. Before a consonant other than *n* or *y*, one is often enough [src:tofugu-hiragana].

## Table

```quarry-table
caption: What you type and what you get
head:
- You type
- You get
- Meaning
rows:
- - '*ohayou*'
  - おはよう
  - good morning
- - '*arigatou*'
  - ありがとう
  - thanks
- - '*mataashita*'
  - またあした
  - see you tomorrow
- - '*konnnichiha*'
  - こんにちは
  - hello
- - '*konnbannha*'
  - こんばんは
  - good evening
- - '*desu*'
  - です
  - am, is, are
target:
- 1
```

## Dialogue

```quarry-dialogue
title: 'A work chat: a morning, a file, an evening'
lines:
- who: Anna
  say: おはようございます。アンナです。
  words:
  - w: おはよう
    means: good morning
  - w: ございます
    means: (makes it polite)
  - w: アンナ
    means: Anna
  - w: です
    means: am
  means: Good morning. This is Anna.
- who: Tanaka
  say: おはようございます。
  words:
  - w: おはよう
    means: good morning
  - w: ございます
    means: (makes it polite)
  means: Good morning.
- who: Tanaka
  say: どうぞ。
  words:
  - w: どうぞ
    means: here you are
  means: Here you are.
- who: Anna
  say: ありがとうございます。またあした。
  words:
  - w: ありがとう
    means: thanks
  - w: ございます
    means: (makes it polite)
  - w: また
    means: again
  - w: あした
    means: tomorrow
  means: Thank you. See you tomorrow.
- who: Tanaka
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
id: japanese-1/first-words/write-a-message/example/thank-a-colleague-at-the-end-of-the-day
title: Thank a colleague at the end of the day
q: A colleague has sent you a file. You will see them tomorrow. What do you write?
steps:
- do: Begin with the thanks. Type *arigatougozaimasu*.
  because: A colleague gets the polite form. You get *ありがとうございます*.
- do: End the sentence with the small circle, *。*
  because: It shows where the thanks stop and the next sentence begins.
- do: Type *mataashita*, and end with the circle again.
  because: '*また* comes first, and the day follows.'
a: ありがとうございます。またあした。
a_words:
- w: ありがとう
  means: thanks
- w: ございます
  means: (makes it polite)
- w: また
  means: again
- w: あした
  means: tomorrow
```

## The trap

Wrong: *こんにちわ*, written as it sounds. Right: *こんにちは*, with *は* at the end, as standard spelling has it [src:ninjal-konnichiwa]. The two are said alike [src:ninjal-konnichiwa], so your ear does not help. To notice it, look at the last letter before you send.

## Reminders

```quarry-remind
- skill: Say hello
  text: The last letter of *こんにちは* and *こんばんは* is *は*, said *wa*.
- skill: Say your name
  text: In a message, *アンナです* is “This is Anna.”
```

## Practice

```quarry-practice
- id: japanese-1/first-words/write-a-message/practice/spelling-of-hello
  kind: pick
  q: Which spelling of “hello” is right?
  options:
  - '*こんにちわ*'
  - '*こんにちは*'
  a: '*こんにちは*'
  why: The last letter is *は*, although it is said *wa*.
- id: japanese-1/first-words/write-a-message/practice/closing-mark
  kind: pick
  q: Which mark ends a written statement in Japanese?
  options:
  - a dot
  - a small circle
  a: a small circle
  why: The mark is *。*, and no space follows it.
- id: japanese-1/first-words/write-a-message/practice/long-o
  kind: pick
  q: How do you type the long *o* of *ありがとう*?
  options:
  - '*arigato*'
  - '*arigatou*'
  a: '*arigatou*'
  why: The last letter is *う*, so you type *u*.
- id: japanese-1/first-words/write-a-message/practice/order-message
  kind: order
  q: Your name is Anna. Greet first, then give your name. The tiles are *Anna*, *desu* and *ohayou gozaimasu*.
  tiles:
  - アンナ
  - おはようございます
  - です
  a: おはようございます。アンナです。
  why: The greeting is a sentence of its own, and the name and *です* make the second.
- id: japanese-1/first-words/write-a-message/practice/type-to-everyone
  kind: type
  q: 'Your name is Aoi, written in hiragana. Write to a group in the afternoon, begin with *minasan*, and give your name with *desu* and no word for “I”: Hello, everyone. This is Aoi.'
  a: みなさん、こんにちは。あおいです。
  target: true
  why: '*みなさん* opens, *こんにちは* greets, and the name closes.'
- id: japanese-1/first-words/write-a-message/practice/type-morning-saki
  kind: type
  q: 'Your name is Saki, written in hiragana. Write a polite morning message, with *desu* after your name and no word for “I”: Good morning. This is Saki.'
  a: おはようございます。さきです。
  target: true
  why: 'Two sentences, two circles: the greeting, then the name with *です*.'
- id: japanese-1/first-words/write-a-message/practice/hear-friend
  kind: hear
  q: Write what you hear, in hiragana or in Latin letters.
  sentence: japanese-1/first-words/write-a-message/say/friend-tomorrow
  why: Thanks to a friend, then *じゃあ* and *またあした*.
- id: japanese-1/first-words/write-a-message/practice/write-ashita
  kind: write
  q: 'Write by hand the three letters of *ashita*, “tomorrow”: *a*, *shi*, *ta*. The new letter *た* has four strokes: a bar, a long slant down through it to the left, a short stroke at the right, and a small curve under that stroke.'
  chars:
  - c: あ
    means: a
  - c: し
    means: shi
  - c: た
    means: ta
  why: In *た* the left part comes first, and then the two short strokes on the right, top and bottom.
- id: japanese-1/first-words/write-a-message/practice/say-morning-anna
  kind: say
  q: 'Read the message aloud: Good morning. This is Anna.'
  sentence: japanese-1/first-words/write-a-message/say/morning-anna
  why: One breath at the first circle.
```

## Flash cards

```quarry-flash
- id: japanese-1/first-words/write-a-message/flash/letter-ta
  q: た
  a: '*ta*'
  target: q
- id: japanese-1/first-words/write-a-message/flash/message-anna
  q: Good morning. This is Anna.
  a: おはようございます。アンナです。
  target: a
- id: japanese-1/first-words/write-a-message/flash/comma
  q: Which mark is a pause inside a Japanese sentence, and which one ends it?
  a: a small slanted stroke, and a small circle
- id: japanese-1/first-words/write-a-message/flash/thanks-tomorrow
  q: ありがとうございます。またあした。
  a: Thank you. See you tomorrow.
  target: q
```

## Quick checks

```quarry-quick
- id: japanese-1/first-words/write-a-message/quick/type-n
  q: Which keys give *ん*?
  a: '*n* twice.'
  why: One *n* waits for a vowel, because it could be the beginning of another letter.
  cite: irodori-l1
- id: japanese-1/first-words/write-a-message/quick/after-circle
  q: 'What comes after the circle inside a message: a space, or the next sentence?'
  a: The next sentence, with no space.
  why: The mark takes the room of a whole letter, so the air is there already.
  cite: wikipedia-punctuation
```
