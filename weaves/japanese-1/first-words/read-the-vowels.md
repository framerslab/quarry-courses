---
id: "05b838de-db43-5e71-8526-300bdc9a2f13"
slug: read-the-vowels
title: Read your first five hiragana
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: japanese-1/first-words/read-the-vowels
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: imabi-hiragana
    publisher: IMABI
    title: Hiragana
    url: https://imabi.org/hiragana%e3%80%80%e3%81%b2%e3%82%89%e3%81%8c%e3%81%aa/
    accessed: "2026-12-31"
    license: © IMABI. Cited for facts, in our own words.
    section: General Handwriting Rules
  - id: japanese-professor
    publisher: Japanese Professor
    title: A Guide to Japanese Pronunciation
    url: https://www.japaneseprofessor.com/lessons/beginning/a-guide-to-japanese-pronunciation/
    accessed: "2026-12-31"
    license: © Kenneth Hanson. Cited for facts, in our own words.
    section: 'Basic Sounds: e and o beside the English vowels'
  - id: tofugu-i-adjective
    publisher: Tofugu
    title: い-Adjectives
    url: https://www.tofugu.com/japanese-grammar/i-adjective/
    accessed: "2026-12-31"
    license: © Tofugu LLC. Cited for facts, in our own words.
    section: 'At the End of a Sentence: an adjective as a whole sentence, its subject left out'
  - id: tofugu-pronunciation
    publisher: Tofugu
    title: Japanese Pronunciation Guide
    url: https://www.tofugu.com/japanese/japanese-pronunciation/
    accessed: "2026-12-31"
    license: © Tofugu LLC. Cited for facts, in our own words.
    section: the vowels; dropping す, ち and し
  - id: tufs-long-vowels
    publisher: Tokyo University of Foreign Studies
    title: 'TUFS Language Modules, Japanese pronunciation: 2.2.1 Long Vowels'
    url: https://www.coelang.tufs.ac.jp/ja/en/pmod/practical/02-02-01.php
    accessed: "2026-12-31"
    license: © Tokyo University of Foreign Studies. Cited for facts, in our own words.
    section: a long vowel keeps its quality for two beats; ou as one long o
  - id: tufs-vowels
    publisher: Tokyo University of Foreign Studies
    title: 'TUFS Language Modules, Japanese pronunciation: 1.7.1 Vowels'
    url: https://www.coelang.tufs.ac.jp/ja/en/pmod/practical/01-07-01.php
    accessed: "2026-12-31"
    license: © Tokyo University of Foreign Studies. Cited for facts, in our own words.
    section: how each vowel is made, and the lips for う
  - id: wikibooks-pronunciation
    publisher: Wikibooks
    title: 'Japanese: Pronunciation'
    url: https://en.wikibooks.org/wiki/Japanese/Pronunciation
    accessed: "2026-12-31"
    license: Creative Commons Attribution-ShareAlike. Cited for facts, in our own words.
    section: the opening paragraphs, on consonants and the vowel that follows; Mora; Long vowels; Devoicing
---

# Read your first five hiragana

## In plain words

Five hiragana spell the five vowels: *あ* is *a*, *い* is *i*, *う* is *u*, *え* is *e* and *お* is *o*. With them you can read *いいえ*, *iie*, which means “No.”

Each of these letters is one beat, and its sound is the same in nearly every word [src:tofugu-pronunciation]. So you read a word by saying its letters one after another. *う* has a second use: after an *o* sound it often makes the *o* long, as in *おはよう* [src:wikibooks-pronunciation].

*あおい* is *a-o-i*, “blue”. You have read a whole Japanese word.

## The pattern

```quarry-pattern
slots:
- name: a
  say: あ
  gloss: a, as in father
- name: i
  say: い
  gloss: i, as in machine
- name: u
  say: う
  gloss: u, as in rule, with the lips not pushed forward
- name: e
  say: え
  gloss: e, as in egg
- name: o
  say: お
  gloss: o, as in go, but steady
note: This is the fixed order of the vowels, and the later rows keep it.
```

## Sentences

```quarry-sentences
- id: japanese-1/first-words/read-the-vowels/say/no
  say: いいえ。
  words:
  - w: いいえ
    means: "no"
  means: No.
  note: 'Three beats: *i-i-e*.'
- id: japanese-1/first-words/read-the-vowels/say/yes
  say: ええ。
  words:
  - w: ええ
    means: "yes"
  means: Yes.
  note: 'Two beats, one long *e*: *e-e*. Another word for yes comes in the next unit.'
- id: japanese-1/first-words/read-the-vowels/say/good
  say: いい。
  words:
  - w: いい
    means: good
  means: It is good.
  note: 'To a friend. Two beats, one long *i*: *i-i*.'
- id: japanese-1/first-words/read-the-vowels/say/blue
  say: あおい。
  words:
  - w: あおい
    means: blue
  means: It is blue.
  note: 'To a friend. Three beats: *a-o-i*. *Aoi* is also a first name.'
- id: japanese-1/first-words/read-the-vowels/say/up
  say: うえ。
  words:
  - w: うえ
    means: up, on top
  means: Up there.
  note: 'An answer to a friend who asks where something is. Two beats: *u-e*.'
```

## Why it works

English has five vowel letters and many more vowel sounds: the *a* of “cat” is not the *a* of “care”. Japanese has five of each, so the letter tells you the sound [src:tofugu-pronunciation]. One word such as *いい*, “good”, can be a whole sentence that says “it is good” [src:tofugu-i-adjective]. Japanese needs no word for “it” when both people know what is meant [src:tofugu-i-adjective].

## The rule

Read each of these five letters as one beat. When the same vowel stands twice inside a word, you usually hold it for two beats [src:wikibooks-pronunciation]. For *う*, say the *u* of “rule” and do not push your lips forward [src:tufs-vowels]. Most letters are written from top to bottom and from left to right [src:imabi-hiragana].

## Table

```quarry-table
caption: The five vowels
head:
- Letter
- Sound
- As in
rows:
- - あ
  - '*a*'
  - father
- - い
  - '*i*'
  - machine
- - う
  - '*u*'
  - rule, lips not pushed forward
- - え
  - '*e*'
  - egg
- - お
  - '*o*'
  - go, but steady
target:
- 0
```

## Worked example

```quarry-example
id: japanese-1/first-words/read-the-vowels/example/read-a-word-you-have-never-seen
title: Read a word you have never seen
q: You see *いえ*. How do you read it?
steps:
- do: 'Take the first letter: *い* is *i*.'
  because: Each of these letters is one beat, so you never guess.
- do: 'Take the second: *え* is *e*.'
  because: It keeps the sound of “egg” at the end of a word too.
- do: 'Put them together with no pause: *ie*, in two beats.'
  because: It is the word for “house”. *いいえ*, “no”, has one beat more.
a: It is *ie*, “house”.
```

## The trap

Wrong: *ええ* said like the English letter A, where the mouth moves toward *i* at the end [src:japanese-professor]. Right: one steady *e*, held for two beats [src:tufs-long-vowels]. Keep *お* steady too, without the *w* that ends an English “oh” [src:japanese-professor]. To notice it, watch your lips in a mirror. They stay still until the vowel is over.

## Reminders

```quarry-remind
- skill: Say hello
  text: 'You counted *おはよう* in beats. Now you see them: each letter of *おはよう* is one beat.'
```

## Practice

```quarry-practice
- id: japanese-1/first-words/read-the-vowels/practice/which-is-u
  kind: pick
  q: Which letter is *u*?
  options:
  - あ
  - う
  - お
  a: う
  target: true
  why: 'A short stroke on top and a curve under it: *う*.'
- id: japanese-1/first-words/read-the-vowels/practice/a-or-o
  kind: pick
  q: One of these two has a short stroke that stands apart at the upper right. Which one?
  options:
  - あ
  - お
  a: お
  target: true
  why: That stroke tells *お*, *o*, from *あ*, *a*.
- id: japanese-1/first-words/read-the-vowels/practice/three-beats
  kind: pick
  q: Which word has three beats?
  options:
  - いえ
  - いいえ
  a: いいえ
  target: true
  why: '*i-i-e* is “no”. *i-e*, with two beats, is “house”.'
- id: japanese-1/first-words/read-the-vowels/practice/read-aoi
  kind: type
  q: Read *あおい* and write its sound in Latin letters.
  a: aoi
  why: '*あ*, *お*, *い*: three letters, three beats.'
- id: japanese-1/first-words/read-the-vowels/practice/read-ue
  kind: type
  q: Read *うえ* and write its sound in Latin letters.
  a: ue
  why: '*う* and *え* make “up”.'
- id: japanese-1/first-words/read-the-vowels/practice/type-no
  kind: type
  q: Write “No”, the word with three beats that this lesson teaches.
  a: いいえ。
  target: true
  why: The *i* is long, so *い* stands twice.
- id: japanese-1/first-words/read-the-vowels/practice/hear-no
  kind: hear
  q: Write what you hear, in hiragana or in Latin letters.
  sentence: japanese-1/first-words/read-the-vowels/say/no
  why: 'Three beats: two for the long *i* and one for *e*.'
- id: japanese-1/first-words/read-the-vowels/practice/write-a-i
  kind: write
  q: 'Write by hand: *a*, *i*. *あ* has three strokes: a bar, a line down through it, and a large loop that starts at the upper right and crosses that line. *い* has two: a long line down on the left with a small flick, and a short one on the right.'
  chars:
  - c: あ
    means: a
  - c: い
    means: i
  why: The strokes of *い* do not touch.
- id: japanese-1/first-words/read-the-vowels/practice/write-u-e-o
  kind: write
  q: 'Write by hand: *u*, *e*, *o*. *う* has two strokes: a short one on top and a curve that bends down to the left. *え* has two: a short one on top, then a bar, a slant down to the left and a wave to the right in one line. *お* has three: a bar, a line down that turns into a loop, and a short stroke at the upper right.'
  chars:
  - c: う
    means: u
  - c: え
    means: e
  - c: お
    means: o
  why: The short stroke of *う* and of *え* comes first, because it is on top. In *お* it comes last.
- id: japanese-1/first-words/read-the-vowels/practice/say-blue
  kind: say
  q: Read it aloud and say what it means.
  sentence: japanese-1/first-words/read-the-vowels/say/blue
  why: Three even beats, and it is “It is blue.”
```

## Flash cards

```quarry-flash
- id: japanese-1/first-words/read-the-vowels/flash/letter-a
  q: あ
  a: '*a*'
  target: q
- id: japanese-1/first-words/read-the-vowels/flash/letter-i
  q: い
  a: '*i*'
  target: q
- id: japanese-1/first-words/read-the-vowels/flash/letter-u
  q: う
  a: '*u*'
  target: q
- id: japanese-1/first-words/read-the-vowels/flash/letter-e
  q: え
  a: '*e*'
  target: q
- id: japanese-1/first-words/read-the-vowels/flash/letter-o
  q: お
  a: '*o*'
  target: q
- id: japanese-1/first-words/read-the-vowels/flash/no
  q: "no"
  a: いいえ
  target: a
- id: japanese-1/first-words/read-the-vowels/flash/yes
  q: yes, in conversation, with two beats
  a: ええ
  target: a
- id: japanese-1/first-words/read-the-vowels/flash/blue
  q: あおい
  a: blue
  target: q
- id: japanese-1/first-words/read-the-vowels/flash/good
  q: good
  a: いい
  target: a
- id: japanese-1/first-words/read-the-vowels/flash/up
  q: うえ
  a: up, on top
  target: q
```

## Quick checks

```quarry-quick
- id: japanese-1/first-words/read-the-vowels/quick/same-sound
  q: English has one *a* in “cat” and another in “care”. Does *あ* change like that?
  a: No.
  why: '*あ* keeps its sound from word to word.'
  cite: tofugu-pronunciation
- id: japanese-1/first-words/read-the-vowels/quick/long-o
  q: What does the *う* at the end of *おはよう* do?
  a: It makes the *o* one beat longer.
  why: Here *う* has no sound of its own. It holds the *o*, and a long vowel is two beats.
  cite: wikibooks-pronunciation
```
