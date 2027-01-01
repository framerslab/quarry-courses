---
id: "04be8cb2-d13d-57f4-ba05-e4ca9fb4cf0d"
slug: read-ta-and-na
title: 'Read nine more hiragana: chi to no'
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: japanese-1/about-you/read-ta-and-na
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
  - id: tofugu-hiragana
    publisher: Tofugu
    title: 'Learn Hiragana: Tofugu''s Ultimate Guide'
    url: https://www.tofugu.com/japanese/learn-hiragana/
    accessed: "2027-01-01"
    license: © Tofugu LLC. Cited for facts, in our own words.
    section: the columns of た, な, は and ま
  - id: tufs-t-and-d
    publisher: Tokyo University of Foreign Studies
    title: 'TUFS Language Modules, Japanese pronunciation: 1.5.1 t and d'
    url: https://www.coelang.tufs.ac.jp/ja/en/pmod/practical/01-05-01.php
    accessed: "2027-01-01"
    license: © Tokyo University of Foreign Studies. Cited for facts, in our own words.
    section: the throat still for t
  - id: tufs-tsu
    publisher: Tokyo University of Foreign Studies
    title: 'TUFS Language Modules, Japanese pronunciation: 1.1.1 tsu'
    url: https://www.coelang.tufs.ac.jp/ja/en/pmod/practical/01-01-01.php
    accessed: "2027-01-01"
    license: © Tokyo University of Foreign Studies. Cited for facts, in our own words.
    section: how つ is made, and what learners say in its place
  - id: wikibooks-pronunciation
    publisher: Wikibooks
    title: 'Japanese: Pronunciation'
    url: https://en.wikibooks.org/wiki/Japanese/Pronunciation
    accessed: "2027-01-01"
    license: Creative Commons Attribution-ShareAlike. Cited for facts, in our own words.
    section: Mora; Long vowels
---

# Read nine more hiragana: chi to no

## In plain words

Two rows put a *t* and an *n* before the five vowels: *た* is *ta*, *な* is *na*, and so on. You wrote *た* in the first unit, and the other nine letters are new. With them you can read *なに*, *nani*, which means “What?”

The order stays *a*, *i*, *u*, *e*, *o*: *た ち つ て と* and *な に ぬ ね の*. Two letters break the first row: *ち* is *chi*, and *つ* is *tsu* [src:tofugu-hiragana]. The row of *な* has no exception.

You know twenty-five letters now, and every sentence of this lesson is written with them alone. Each of them is one beat, and a long vowel takes two [src:wikibooks-pronunciation]. The short sentences are for friends: one word with a rising voice is a question there [src:guide-to-japanese-question].

## The pattern

```quarry-pattern
slots:
- name: chi
  say: ち
  gloss: chi
- name: i
  say: い
  gloss: i
- name: sa
  say: さ
  gloss: sa
- name: i
  say: い
  gloss: i
note: '*ちいさい*, “small”, read letter by letter: *chi-i-sa-i*.'
sentence: japanese-1/about-you/read-ta-and-na/say/small
```

## Sentences

```quarry-sentences
- id: japanese-1/about-you/read-ta-and-na/say/what
  say: なに？
  words:
  - w: なに
    means: what
  means: What?
  note: To a friend. Two beats, *na-ni*, and the voice rises.
- id: japanese-1/about-you/read-ta-and-na/say/how-many
  say: いくつ？
  words:
  - w: いくつ
    means: how many
  means: How many?
  note: 'To a friend. Three beats: *i-ku-tsu*.'
- id: japanese-1/about-you/read-ta-and-na/say/small
  say: ちいさい。
  words:
  - w: ちいさい
    means: small
  means: It is small.
  note: 'To a friend. Four beats, *chi-i-sa-i*: *ち* and *い* make one long *i*.'
- id: japanese-1/about-you/read-ta-and-na/say/a-cat
  say: ねこ。
  words:
  - w: ねこ
    means: cat
  means: A cat.
  note: 'To a friend who asks what you see. Two beats: *ne-ko*.'
- id: japanese-1/about-you/read-ta-and-na/say/like-dogs
  say: いぬ、すき？
  words:
  - w: いぬ
    means: dog
  - w: すき
    means: liked
  means: Do you like dogs?
  note: Say *inu, suki*. To a friend.
- id: japanese-1/about-you/read-ta-and-na/say/expensive
  say: たかい？
  words:
  - w: たかい
    means: expensive, high
  means: Is it expensive?
  note: 'To a friend. Three beats: *ta-ka-i*.'
- id: japanese-1/about-you/read-ta-and-na/say/inside
  say: なか。
  words:
  - w: なか
    means: inside
  means: Inside.
  note: 'To a friend who asks where something is. Two beats: *na-ka*.'
```

## Why it works

For a *t*, your throat stays still until the vowel begins. If you feel it hum before that, while the tongue still closes the mouth, the sound has turned into a *d*, and the word may become another one [src:tufs-t-and-d]. *ち* sounds like the beginning of “cheese” [src:tofugu-hiragana].

For *つ*, put your tongue where you say a *t*, and go at once into *su* [src:tufs-tsu]. The two sounds stand together at the end of “cats” too. In Japanese they can open a beat, and speakers of English often need practice with that [src:tufs-tsu].

## The rule

Read *ち* as *chi* and *つ* as *tsu* [src:tofugu-hiragana]. On a romaji keyboard, *chi* and *ti* both give *ち*, and *tsu* and *tu* both give *つ* [src:apple-roman-kana]. To tell *ね* from *ぬ*, look at the left side: *ね* has a straight line down. To tell *ち* from *さ*, look at the curve: in *ち* it opens to the left, in *さ* to the right.

## Table

```quarry-table
caption: Ten letters, nine of them new
head:
- Vowel
- with t
- Said
- with n
- Said
rows:
- - '*a*'
  - た
  - '*ta*'
  - な
  - '*na*'
- - '*i*'
  - ち
  - '*chi*'
  - に
  - '*ni*'
- - '*u*'
  - つ
  - '*tsu*'
  - ぬ
  - '*nu*'
- - '*e*'
  - て
  - '*te*'
  - ね
  - '*ne*'
- - '*o*'
  - と
  - '*to*'
  - の
  - '*no*'
target:
- 1
- 3
```

## Dialogue

```quarry-dialogue
title: Two friends at a market stall
lines:
- who: Aoi
  say: ここ。
  words:
  - w: ここ
    means: here
  means: Here.
- who: Saki
  say: なに？
  words:
  - w: なに
    means: what
  means: What is it?
- who: Aoi
  say: ねこ。
  words:
  - w: ねこ
    means: cat
  means: A cat.
- who: Saki
  say: ちいさい。
  words:
  - w: ちいさい
    means: small
  means: It is small.
- who: Aoi
  say: すき？
  words:
  - w: すき
    means: liked
  means: Do you like it?
- who: Saki
  say: すき。たかい？
  words:
  - w: すき
    means: liked
  - w: たかい
    means: expensive, high
  means: I like it. Is it expensive?
```

## Worked example

```quarry-example
id: japanese-1/about-you/read-ta-and-na/example/find-the-cat
title: Find the cat
q: Two boxes in a toy shop say *いぬ* and *ねこ*. Which box has the cats?
steps:
- do: 'Read *いぬ*: *い* is *i*. The second letter has no straight line on the left, so it is *nu*.'
  because: '*inu* is “dog”.'
- do: 'Read *ねこ*: the first letter has a straight line down on the left, so it is *ne*.'
  because: That line is the mark of *ね*.
- do: 'Add *こ*, *ko*: *neko*.'
  because: It is the word for “cat”.
a: The box with *ねこ*, *neko*.
```

## The trap

Wrong: *ikusu* for *いくつ*. Right: *ikutsu*, with the *t* heard. Learners often say a plain *su* for *つ* [src:tufs-tsu], and then the word is lost. To notice it, stop before the last beat: the tip of your tongue should be up, as for a *t*, before the *s* begins.

## Reminders

```quarry-remind
- skill: 'Read ten more hiragana: ka to so'
  text: '*ち* is close to a mirror image of *さ*, which you know.'
- skill: Say your name
  text: '*たなか*, the family name from your first introductions, is three letters you can read now: *ta-na-ka*.'
```

## Practice

```quarry-practice
- id: japanese-1/about-you/read-ta-and-na/practice/which-is-chi
  kind: pick
  q: Which letter is *chi*?
  options:
  - さ
  - ち
  a: ち
  target: true
  why: The curve of *ち* opens to the left. *さ* is *sa*.
- id: japanese-1/about-you/read-ta-and-na/practice/which-is-dog
  kind: pick
  q: Which word is “dog”?
  options:
  - いぬ
  - ねこ
  - なか
  a: いぬ
  target: true
  why: '*i-nu* is “dog”, *ne-ko* is “cat”, and *na-ka* is “inside”.'
- id: japanese-1/about-you/read-ta-and-na/practice/read-ikutsu
  kind: type
  q: Read *いくつ* and write its sound in Latin letters.
  a: ikutsu
  why: '*い*, *く*, *つ*: three beats, and it means “how many”.'
  accept:
  - ikutu
- id: japanese-1/about-you/read-ta-and-na/practice/read-tanaka
  kind: type
  q: Read the family name *たなか* and write its sound in Latin letters.
  a: Tanaka
  why: '*た*, *な*, *か*: three letters, three beats.'
- id: japanese-1/about-you/read-ta-and-na/practice/type-what
  kind: type
  q: A friend hides something behind her back. Write “What?”, said *nani*, in two hiragana.
  a: なに？
  target: true
  why: '*な* is *na*, and *に* is *ni*.'
- id: japanese-1/about-you/read-ta-and-na/practice/hear-small
  kind: hear
  q: Write what you hear, in hiragana or in Latin letters.
  sentence: japanese-1/about-you/read-ta-and-na/say/small
  why: '*ち* and *い* make one long sound of two beats.'
- id: japanese-1/about-you/read-ta-and-na/practice/write-ta-row
  kind: write
  q: 'Write by hand: *chi*, *tsu*, *te*, *to*. *ち* has two strokes: a bar, and a line that goes down through it and turns into a curve to the right. *つ* is one stroke, a wide curve that turns back to the left. *て* is one stroke: a bar to the right, then back and down in a curve. *と* has two: a short slant, and a curve that starts at the upper right, touches the slant and ends at the lower right.'
  chars:
  - c: ち
    means: chi
  - c: つ
    means: tsu
  - c: て
    means: te
  - c: と
    means: to
  why: You wrote *た* in the first unit, so the row is complete now.
- id: japanese-1/about-you/read-ta-and-na/practice/write-na-ni-no
  kind: write
  q: 'Write by hand: *na*, *ni*, *no*. *な* has four strokes: a short bar, a slant down through it, a short stroke at the upper right, and a line down that ends in a small loop. *に* has three: a line down on the left, and two short bars on the right. *の* is one stroke: a slant down to the left from the middle, then up and around in a circle.'
  chars:
  - c: な
    means: na
  - c: に
    means: ni
  - c: の
    means: "no"
  why: In *に* the left side comes first.
- id: japanese-1/about-you/read-ta-and-na/practice/write-nu-ne
  kind: write
  q: 'Write by hand: *nu*, *ne*. *ぬ* has two strokes: a short slant, and a long line that crosses it, swings up and around, and ends in a small loop. *ね* has two: a straight line down on the left, and a line that crosses it, goes back down to the left, swings up and around, and ends in a small loop.'
  chars:
  - c: ぬ
    means: nu
  - c: ね
    means: ne
  why: 'Both end in a loop. The first stroke tells them apart: a slant in *ぬ*, a straight line in *ね*.'
- id: japanese-1/about-you/read-ta-and-na/practice/say-like-dogs
  kind: say
  q: 'Say it aloud to a friend: Do you like dogs?'
  sentence: japanese-1/about-you/read-ta-and-na/say/like-dogs
  why: A short breath at the comma, and the voice rises on *ki*.
```

## Flash cards

```quarry-flash
- id: japanese-1/about-you/read-ta-and-na/flash/letter-chi
  q: ち
  a: '*chi*'
  target: q
- id: japanese-1/about-you/read-ta-and-na/flash/letter-tsu
  q: つ
  a: '*tsu*'
  target: q
- id: japanese-1/about-you/read-ta-and-na/flash/letter-to
  q: と
  a: '*to*'
  target: q
- id: japanese-1/about-you/read-ta-and-na/flash/letter-nu
  q: ぬ
  a: '*nu*'
  target: q
- id: japanese-1/about-you/read-ta-and-na/flash/letter-ne
  q: ね
  a: '*ne*'
  target: q
- id: japanese-1/about-you/read-ta-and-na/flash/what
  q: what, said *nani*, in two hiragana
  a: なに
  target: a
- id: japanese-1/about-you/read-ta-and-na/flash/how-many
  q: いくつ
  a: how many
  target: q
- id: japanese-1/about-you/read-ta-and-na/flash/cat
  q: cat
  a: ねこ
  target: a
- id: japanese-1/about-you/read-ta-and-na/flash/dog
  q: いぬ
  a: dog
  target: q
- id: japanese-1/about-you/read-ta-and-na/flash/small
  q: ちいさい
  a: small
  target: q
```

## Quick checks

```quarry-quick
- id: japanese-1/about-you/read-ta-and-na/quick/exceptions
  q: Which two letters of the row of *た* do not begin with a plain *t*?
  a: '*ち* and *つ*: *chi* and *tsu*.'
  why: The other three are *ta*, *te* and *to*.
  cite: tofugu-hiragana
- id: japanese-1/about-you/read-ta-and-na/quick/type-ti
  q: You type *ti* on a romaji keyboard. Which letter do you get?
  a: '*ち*.'
  why: '*chi* gives the same letter.'
  cite: apple-roman-kana
- id: japanese-1/about-you/read-ta-and-na/quick/tongue-for-tsu
  q: Where is your tongue at the beginning of *つ*?
  a: In the place for a *t*.
  why: From there it goes at once into *su*.
  cite: tufs-tsu
```
