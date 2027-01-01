---
id: "18698c66-b8d7-53c9-9903-d42a3567ed4a"
slug: read-ha-and-ma
title: 'Read ten more hiragana: ha to mo'
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: japanese-1/about-you/read-ha-and-ma
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: apple-roman-kana
    publisher: Apple
    title: 'Japanese Input Method User Guide: Roman characters and corresponding kana for Japanese on Mac'
    url: https://support.apple.com/guide/japanese-input-method/roman-characters-and-corresponding-kana-jpim10277/mac
    accessed: "2027-01-01"
    license: © Apple. Cited for facts, in our own words.
    section: the columns of た and は
  - id: guide-to-japanese-question
    publisher: Tae Kim's Guide to Learning Japanese
    title: The Question Marker
    url: https://guidetojapanese.org/learn/grammar/question
    accessed: "2027-01-01"
    license: © Tae Kim. Cited for facts, in our own words.
    section: The question marker in casual speech
  - id: irodori-l3
    publisher: The Japan Foundation
    title: 'Irodori: Japanese for Life in Japan, Starter, lesson 3'
    url: https://www.irodori.jpf.go.jp/assets/data/starter/pdf/X_L03.pdf
    accessed: "2027-01-01"
    license: © The Japan Foundation. Cited for facts, in our own words.
    section: 'the self-introductions; Grammar Notes 1 to 5: です and は, から来ました, the question with は？, か, さん and the word for you, も; Japanese characters'
  - id: kana-rules
    publisher: Agency for Cultural Affairs of Japan
    title: 'Modern kana usage (cabinet notice), part 2: the particles'
    url: https://www.bunka.go.jp/kokugo_nihongo/sisaku/joho/joho/kijun/naikaku/gendaikana/honbun_dai2.html
    accessed: "2027-01-01"
    license: Public notice of the Government of Japan. Cited for facts, in our own words.
    section: point 2, the particle は, with the two greetings among its examples
  - id: nihongobenkyo-goodbye
    publisher: Nihongo Benkyo
    title: How to say goodbye in Japanese
    url: https://nihongobenkyo.com/how-to-say-goodbye-in-japanese
    accessed: "2027-01-01"
    license: © Nihongo Benkyo. Cited for facts, in our own words.
    section: 'the short answer: which goodbye to use; Casual goodbyes'
  - id: pdx-lesson-1-1
    publisher: Portland State University
    title: 'Beginning Japanese for Professionals, Book 1: Lesson 1.1'
    url: https://pdx.pressbooks.pub/beginningjapanese1/chapter/lesson-1-new-to-the-office/
    accessed: "2027-01-01"
    license: © Emiko Konomi, CC BY-NC 4.0. Cited for facts, in our own words.
    section: "1-1-2, affirming and negating"
  - id: tofugu-hiragana
    publisher: Tofugu
    title: 'Learn Hiragana: Tofugu''s Ultimate Guide'
    url: https://www.tofugu.com/japanese/learn-hiragana/
    accessed: "2027-01-01"
    license: © Tofugu LLC. Cited for facts, in our own words.
    section: the columns of た, な, は and ま
  - id: tufs-ha-hi-fu
    publisher: Tokyo University of Foreign Studies
    title: 'TUFS Language Modules, Japanese pronunciation: 3.6.1 ha, hi, fu'
    url: https://www.coelang.tufs.ac.jp/ja/en/pmod/practical/03-06-01.php
    accessed: "2027-01-01"
    license: © Tokyo University of Foreign Studies. Cited for facts, in our own words.
    section: how は, ひ and ふ are made
  - id: wikibooks-pronunciation
    publisher: Wikibooks
    title: 'Japanese: Pronunciation'
    url: https://en.wikibooks.org/wiki/Japanese/Pronunciation
    accessed: "2027-01-01"
    license: Creative Commons Attribution-ShareAlike. Cited for facts, in our own words.
    section: Mora; Long vowels
---

# Read ten more hiragana: ha to mo

## In plain words

Two more rows put an *h* and an *m* before the five vowels: *は* is *ha*, *ま* is *ma*, and so on. With them you can read *はい*, *hai*, the polite “yes”. *ええ*, which you know, is less formal [src:pdx-lesson-1-1].

The rows are *は ひ ふ へ ほ* and *ま み む め も*. One letter needs care: *ふ*, *fu*, is a soft sound between an *f* and an *h* [src:tofugu-hiragana].

You know thirty-five letters now. Eleven are left, and they come in the next unit. Each of these letters is one beat [src:wikibooks-pronunciation], and to a friend one word with a rising voice is a question again [src:guide-to-japanese-question].

## The pattern

```quarry-pattern
slots:
- name: sa
  say: さ
  gloss: sa
- name: mu
  say: む
  gloss: mu
- name: i
  say: い
  gloss: i
note: '*さむい*, “cold”, read letter by letter: *sa-mu-i*.'
sentence: japanese-1/about-you/read-ha-and-ma/say/cold
```

## Sentences

```quarry-sentences
- id: japanese-1/about-you/read-ha-and-ma/say/yes
  say: はい。
  words:
  - w: はい
    means: "yes"
  means: Yes.
  note: 'Two beats: *ha-i*. Polite, to anyone.'
- id: japanese-1/about-you/read-ha-and-ma/say/cold
  say: さむい。
  words:
  - w: さむい
    means: cold
  means: It is cold.
  note: 'To a friend, about the weather or a room. Three beats: *sa-mu-i*.'
- id: japanese-1/about-you/read-ha-and-ma/say/like-the-sea
  say: うみ、すき？
  words:
  - w: うみ
    means: sea
  - w: すき
    means: liked
  means: Do you like the sea?
  note: Say *umi, suki*. To a friend.
- id: japanese-1/about-you/read-ha-and-ma/say/free
  say: ひま？
  words:
  - w: ひま
    means: free, with nothing to do
  means: Are you free?
  note: 'To a friend: have you nothing to do? Two beats: *hi-ma*.'
- id: japanese-1/about-you/read-ha-and-ma/say/a-ship
  say: ふね。
  words:
  - w: ふね
    means: ship
  means: A ship.
  note: 'To a friend who asks what you see. Two beats: *fu-ne*.'
- id: japanese-1/about-you/read-ha-and-ma/say/see-you
  say: またね。
  words:
  - w: またね
    means: see you
  means: See you.
  note: 'To friends and family. Three beats: *ma-ta-ne*.'
```

## Why it works

*は* has two sounds, and its work tells you which one. In *はい* it is one letter of a word, and it is *ha*. In *お名前は？* it is a word of its own, the mark of the topic, and it is *wa* [src:irodori-l3]. The *は* at the end of *こんにちは* and *こんばんは* is that same mark [src:kana-rules], so there you say *wa* too.

*ひ* is made with the middle of the tongue close to the roof of the mouth [src:tufs-ha-hi-fu]. Some learners mix it up with *し* [src:tufs-ha-hi-fu]. *またね* is a goodbye for friends and family [src:nihongobenkyo-goodbye].

## The rule

For *ふ*, bring your lips close together and keep your teeth off them [src:tufs-ha-hi-fu]. On a romaji keyboard, *fu* and *hu* both give *ふ* [src:apple-roman-kana]. Count the bars to tell three letters apart. *は* has one bar on the right, and *ほ* has two. *ま* has two bars and no line on the left. *め* looks like *ぬ*, but it has no loop at the end.

## Table

```quarry-table
caption: Ten more letters
head:
- Vowel
- with h
- Said
- with m
- Said
rows:
- - '*a*'
  - は
  - '*ha*'
  - ま
  - '*ma*'
- - '*i*'
  - ひ
  - '*hi*'
  - み
  - '*mi*'
- - '*u*'
  - ふ
  - '*fu*'
  - む
  - '*mu*'
- - '*e*'
  - へ
  - '*he*'
  - め
  - '*me*'
- - '*o*'
  - ほ
  - '*ho*'
  - も
  - '*mo*'
target:
- 1
- 3
```

## Dialogue

```quarry-dialogue
title: Two friends by the sea in winter
lines:
- who: Aoi
  say: うみ、すき？
  words:
  - w: うみ
    means: sea
  - w: すき
    means: liked
  means: Do you like the sea?
- who: Saki
  say: すき。
  words:
  - w: すき
    means: liked
  means: Yes, I like it.
- who: Aoi
  say: さむい？
  words:
  - w: さむい
    means: cold
  means: Are you cold?
- who: Saki
  say: さむい。
  words:
  - w: さむい
    means: cold
  means: Yes, I am cold.
- who: Aoi
  say: あそこ。ふね。
  words:
  - w: あそこ
    means: over there
  - w: ふね
    means: ship
  means: Over there. A ship.
- who: Saki
  say: おおきい。
  words:
  - w: おおきい
    means: big
  means: It is big.
```

## Worked example

```quarry-example
id: japanese-1/about-you/read-ha-and-ma/example/read-a-word-on-a-map
title: Read a word on a map
q: On the map of a small town by the sea stands *みなと*. How do you read it?
steps:
- do: 'Take *み*: it is *mi*.'
  because: It is in the row of *ま*, with the vowel *i*.
- do: 'Take *な*: it is *na*.'
  because: You know it from the row of *な*.
- do: 'Take *と*, *to*, and put the three together: *mi-na-to*.'
  because: Here each kana takes one beat, so the word has three.
a: It is *minato*, “harbor”.
```

## The trap

Wrong: *ふ* with the upper teeth on the lower lip, like the *f* of “food”. Right: *ふ* with the lips alone, as when you blow out a candle [src:tufs-ha-hi-fu]. To notice it, say *ふね* in front of a mirror. Your teeth should not touch your lip.

## Reminders

```quarry-remind
- skill: Ask someone's name
  text: In *お名前は？* the letter *は* is said *wa*. In *はい* it is *ha*.
- skill: 'Read nine more hiragana: chi to no'
  text: '*ふね* ends in *ね*, with its straight line on the left.'
- skill: Say goodbye
  text: '*またね* begins with *また*, “again”, as *またあした* does.'
```

## Practice

```quarry-practice
- id: japanese-1/about-you/read-ha-and-ma/practice/which-is-ho
  kind: pick
  q: Which letter is *ho*?
  options:
  - は
  - ほ
  - ま
  a: ほ
  target: true
  why: '*ほ* has a line on the left and two bars on the right.'
- id: japanese-1/about-you/read-ha-and-ma/practice/which-is-sea
  kind: pick
  q: Which word is “sea”?
  options:
  - うみ
  - うえ
  - いぬ
  a: うみ
  target: true
  why: '*u-mi* is “sea”, *u-e* is “up”, and *i-nu* is “dog”.'
- id: japanese-1/about-you/read-ha-and-ma/practice/read-hito
  kind: type
  q: Read *ひと*, “person”, and write its sound in Latin letters.
  a: hito
  why: '*ひ* is *hi* and *と* is *to*.'
- id: japanese-1/about-you/read-ha-and-ma/practice/read-fune
  kind: type
  q: Read *ふね*, “ship”, and write its sound in Latin letters.
  a: fune
  why: '*ふ* is *fu*, and some keyboards write it *hu*.'
  accept:
  - hune
- id: japanese-1/about-you/read-ha-and-ma/practice/type-yes
  kind: type
  q: Someone asks politely whether you are Anna, and you are. Write “Yes” with the polite word of this lesson, in two hiragana.
  a: はい。
  target: true
  why: '*は* is *ha* here. It is typed *hai*.'
- id: japanese-1/about-you/read-ha-and-ma/practice/hear-free
  kind: hear
  q: Write what you hear, in hiragana or in Latin letters.
  sentence: japanese-1/about-you/read-ha-and-ma/say/free
  why: 'Two beats, and the voice rises: a question to a friend.'
- id: japanese-1/about-you/read-ha-and-ma/practice/write-ha-row
  kind: write
  q: 'Write by hand: *ha*, *hi*, *fu*, *he*. *は* has three strokes: a line down on the left, a bar on the right, and a line down through the bar that ends in a small loop. *ひ* is one stroke: a short bar, a deep bowl, and a tail down to the right. *ふ* has four short strokes: one on top, one below it in the middle, one on the left and one on the right. *へ* is one stroke, a low hill with a long right side.'
  chars:
  - c: は
    means: ha
  - c: ひ
    means: hi
  - c: ふ
    means: fu
  - c: へ
    means: he
  why: In *は* the left side comes first, as in *に*.
- id: japanese-1/about-you/read-ha-and-ma/practice/write-ho-ma-mi
  kind: write
  q: 'Write by hand: *ho*, *ma*, *mi*. *ほ* has four strokes: a line down on the left, two bars on the right, and a line down from the upper bar that ends in a small loop. *ま* has three: two bars, and a line down through both that ends in a small loop. *み* has two: a short bar that turns down to the left, makes a small loop and runs on to the right, and then a short line down across its end.'
  chars:
  - c: ほ
    means: ho
  - c: ま
    means: ma
  - c: み
    means: mi
  why: In *ま* the last line begins above the upper bar. In *ほ* it begins at the bar.
- id: japanese-1/about-you/read-ha-and-ma/practice/write-mu-me-mo
  kind: write
  q: 'Write by hand: *mu*, *me*, *mo*. *む* has three strokes: a bar, a line down through it that makes a small loop, runs along the bottom and turns up, and a short stroke at the upper right. *め* has two: a short slant, and a long line that crosses it and swings up and around. *も* has three: a line down that curves up to the right, and two short bars across it.'
  chars:
  - c: む
    means: mu
  - c: め
    means: me
  - c: も
    means: mo
  why: In *も* the long line comes first, and the two bars follow.
- id: japanese-1/about-you/read-ha-and-ma/practice/say-see-you
  kind: say
  q: 'Say it aloud to a friend: See you.'
  sentence: japanese-1/about-you/read-ha-and-ma/say/see-you
  why: 'Three even beats: *ma-ta-ne*.'
```

## Flash cards

```quarry-flash
- id: japanese-1/about-you/read-ha-and-ma/flash/letter-hi
  q: ひ
  a: '*hi*'
  target: q
- id: japanese-1/about-you/read-ha-and-ma/flash/letter-fu
  q: ふ
  a: '*fu*'
  target: q
- id: japanese-1/about-you/read-ha-and-ma/flash/letter-ho
  q: ほ
  a: '*ho*'
  target: q
- id: japanese-1/about-you/read-ha-and-ma/flash/letter-mu
  q: む
  a: '*mu*'
  target: q
- id: japanese-1/about-you/read-ha-and-ma/flash/letter-me
  q: め
  a: '*me*'
  target: q
- id: japanese-1/about-you/read-ha-and-ma/flash/yes
  q: yes, polite, in two hiragana
  a: はい
  target: a
- id: japanese-1/about-you/read-ha-and-ma/flash/cold
  q: さむい
  a: cold, of the weather or a room
  target: q
- id: japanese-1/about-you/read-ha-and-ma/flash/sea
  q: sea
  a: うみ
  target: a
- id: japanese-1/about-you/read-ha-and-ma/flash/free
  q: ひま
  a: free, with nothing to do
  target: q
- id: japanese-1/about-you/read-ha-and-ma/flash/see-you
  q: またね
  a: see you, to friends and family
  target: q
```

## Quick checks

```quarry-quick
- id: japanese-1/about-you/read-ha-and-ma/quick/teeth
  q: Do your teeth touch your lip when you say *ふ*?
  a: No.
  why: The two lips come close together, and the air passes between them.
  cite: tufs-ha-hi-fu
- id: japanese-1/about-you/read-ha-and-ma/quick/ha-or-wa
  q: '*は* stands in *はい* and in *お名前は？* In which of the two is it said *wa*?'
  a: In *お名前は？*
  why: There it marks the topic.
  cite: irodori-l3
- id: japanese-1/about-you/read-ha-and-ma/quick/less-formal
  q: Which “yes” is less formal, *はい* or *ええ*?
  a: '*ええ*.'
  why: '*はい* is the more formal of the two.'
  cite: pdx-lesson-1-1
```
