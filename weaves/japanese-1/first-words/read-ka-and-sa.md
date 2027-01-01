---
id: e2525a23-d65a-5117-9732-c22408265afe
slug: read-ka-and-sa
title: 'Read ten more hiragana: ka to so'
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: japanese-1/first-words/read-ka-and-sa
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: guide-to-japanese-question
    publisher: Tae Kim's Guide to Learning Japanese
    title: The Question Marker
    url: https://guidetojapanese.org/learn/grammar/question
    accessed: "2026-12-31"
    license: © Tae Kim. Cited for facts, in our own words.
    section: The question marker in casual speech
  - id: imabi-hiragana
    publisher: IMABI
    title: Hiragana
    url: https://imabi.org/hiragana%e3%80%80%e3%81%b2%e3%82%89%e3%81%8c%e3%81%aa/
    accessed: "2026-12-31"
    license: © IMABI. Cited for facts, in our own words.
    section: General Handwriting Rules
  - id: irodori-l1
    publisher: The Japan Foundation
    title: 'Irodori: Japanese for Life in Japan, Starter, lesson 1'
    url: https://www.irodori.jpf.go.jp/assets/data/starter/pdf/X_L01.pdf
    accessed: "2026-12-31"
    license: © The Japan Foundation. Cited for facts, in our own words.
    section: the greetings, the goodbyes, the thanks; how to input Japanese characters; Greeting gestures; Sayoonara
  - id: tofugu-hiragana
    publisher: Tofugu
    title: 'Learn Hiragana: Tofugu''s Ultimate Guide'
    url: https://www.tofugu.com/japanese/learn-hiragana/
    accessed: "2026-12-31"
    license: © Tofugu LLC. Cited for facts, in our own words.
    section: the vowels; the K column and the S column, with notes on fonts; typing ん
  - id: tufs-devoicing
    publisher: Tokyo University of Foreign Studies
    title: 'TUFS Language Modules, Japanese pronunciation: 2.11.1 Vowel Devoicing'
    url: https://www.coelang.tufs.ac.jp/ja/en/pmod/practical/02-11-01.php
    accessed: "2026-12-31"
    license: © Tokyo University of Foreign Studies. Cited for facts, in our own words.
    section: i and u between voiceless consonants
  - id: wiktionary-oyster
    publisher: Wiktionary
    title: 牡蠣
    url: https://en.wiktionary.org/wiki/%E7%89%A1%E8%A0%A3
    accessed: "2026-12-31"
    license: CC BY-SA 4.0. Cited for facts, in our own words.
    section: Japanese, kaki, pronunciation (Tokyo)
  - id: wiktionary-persimmon
    publisher: Wiktionary
    title: 柿
    url: https://en.wiktionary.org/wiki/%E6%9F%BF
    accessed: "2026-12-31"
    license: CC BY-SA 4.0. Cited for facts, in our own words.
    section: Japanese, kaki, pronunciation (Tokyo)
---

# Read ten more hiragana: ka to so

## In plain words

Two new rows put a *k* and an *s* before the five vowels you know: *か* is *ka*, *さ* is *sa*, and so on. With them you can read *おいしい*, *oishii*, which means “It is delicious.”

The order stays *a*, *i*, *u*, *e*, *o*: *か き く け こ* and *さ し す せ そ*. One letter breaks the row: *し* is *shi* [src:tofugu-hiragana].

You now have fifteen letters, and every sentence of this lesson is written with them alone. To a friend, one word with a rising voice is a question [src:guide-to-japanese-question]: *おいしい？*

## The pattern

```quarry-pattern
slots:
- name: o
  say: お
  gloss: o
- name: i
  say: い
  gloss: i
- name: shi
  say: し
  gloss: shi
- name: i
  say: い
  gloss: i, held on
note: '*おいしい* read letter by letter: *o-i-shi-i*.'
sentence: japanese-1/first-words/read-ka-and-sa/say/delicious
```

## Sentences

```quarry-sentences
- id: japanese-1/first-words/read-ka-and-sa/say/delicious
  say: おいしい。
  words:
  - w: おいしい
    means: delicious
  means: It is delicious.
  note: 'Four beats: *o-i-shi-i*. Hold the last *i*.'
- id: japanese-1/first-words/read-ka-and-sa/say/delicious-question
  say: おいしい？
  words:
  - w: おいしい
    means: delicious
  means: Is it good?
  note: Say *oishii*. To a friend. The voice rises at the end, and nothing else changes.
- id: japanese-1/first-words/read-ka-and-sa/say/like-it
  say: すき。
  words:
  - w: すき
    means: liked
  means: I like it.
  note: 'To a friend. The *u* is hardly heard, and the word still has two beats: *su-ki*.'
- id: japanese-1/first-words/read-ka-and-sa/say/here
  say: ここ。
  words:
  - w: ここ
    means: here
  means: Here.
  note: 'Two beats: *ko-ko*.'
- id: japanese-1/first-words/read-ka-and-sa/say/over-there
  say: あそこ。
  words:
  - w: あそこ
    means: over there
  means: Over there.
  note: 'Three beats: *a-so-ko*. Far from you and from the other person.'
- id: japanese-1/first-words/read-ka-and-sa/say/big
  say: おおきい。
  words:
  - w: おおきい
    means: big
  means: It is big.
  note: 'Four beats, *o-o-ki-i*: a long *o*, and a long *i* that begins in *ki*.'
```

## Why it works

You learn ten letters and only three new sounds, *k*, *s* and *sh*, because the vowels repeat. Japanese also has a melody. In the Tokyo standard, *かき* with a fall after the first beat is “oyster”, and *かき* with no fall is “persimmon” [src:wiktionary-oyster] [src:wiktionary-persimmon]. The rest of the sentence usually tells which one is meant, so do not worry about it now.

## The rule

Read each row in the order *a*, *i*, *u*, *e*, *o*. Read *し* as *shi*, and type *shi* or *si* [src:irodori-l1]. The sounds *k*, *s*, *sh* and *t* are voiceless: your throat does not hum [src:tufs-devoicing]. Between two of them, the *u* of *す* and the *i* of *し* are often hardly heard [src:tufs-devoicing]. In careful handwriting, the last stroke of *き* and of *さ* stands apart from the rest [src:imabi-hiragana]. You may also see it joined, in print or by hand, and the letter is the same [src:tofugu-hiragana] [src:imabi-hiragana].

## Table

```quarry-table
caption: Fifteen letters
head:
- Vowel
- alone
- with k
- with s
rows:
- - '*a*'
  - あ
  - か
  - さ
- - '*i*'
  - い
  - き
  - し
- - '*u*'
  - う
  - く
  - す
- - '*e*'
  - え
  - け
  - せ
- - '*o*'
  - お
  - こ
  - そ
target:
- 1
- 2
- 3
```

## Dialogue

```quarry-dialogue
title: Two friends share a snack
lines:
- who: Saki
  say: おいしい？
  words:
  - w: おいしい
    means: delicious
  means: Is it good?
- who: Aoi
  say: おいしい。
  words:
  - w: おいしい
    means: delicious
  means: Yes, it is delicious.
- who: Saki
  say: すき？
  words:
  - w: すき
    means: liked
  means: Do you like it?
- who: Aoi
  say: すき。
  words:
  - w: すき
    means: liked
  means: Yes, I like it.
```

## Worked example

```quarry-example
id: japanese-1/first-words/read-ka-and-sa/example/read-a-word-in-a-picture-book
title: Read a word in a picture book
q: Under a picture of trains stands the word *えき*. How do you read it, and what is it?
steps:
- do: 'Take *え*: it is *e*.'
  because: You know it from the first row.
- do: 'Take *き*: two bars, so it is *ki* and not *sa*.'
  because: '*さ* has one bar.'
- do: 'Put them together: *eki*.'
  because: It is the word for “station”.
a: It is *eki*, “station”.
```

## The trap

Wrong: *さ* read as *ki*. Right: *さ* is *sa*, with one bar, and *き* is *ki*, with two. The rest of the two letters is the same, so count the bars first. Some printed fonts join the last stroke to the rest and others do not [src:tofugu-hiragana]. The bars tell the two letters apart in every font.

## Reminders

```quarry-remind
- skill: Read your first five hiragana
  text: A long vowel is two beats, as in *しい* and *おお*.
```

## Practice

```quarry-practice
- id: japanese-1/first-words/read-ka-and-sa/practice/one-bar
  kind: pick
  q: Which letter is *sa*?
  options:
  - き
  - さ
  a: さ
  target: true
  why: One bar is *sa*, and two bars are *ki*.
- id: japanese-1/first-words/read-ka-and-sa/practice/find-me
  kind: pick
  q: A friend looks for you in a crowd. You wave. What do you call?
  options:
  - ここ。
  - あそこ。
  a: ここ。
  target: true
  why: '*ここ* is where you are. *あそこ* is far from you both.'
- id: japanese-1/first-words/read-ka-and-sa/practice/read-sushi
  kind: type
  q: Read *すし* and write its sound in Latin letters.
  a: sushi
  accept:
  - susi
  why: '*す* is *su* and *し* is *shi*. You know this word from English.'
- id: japanese-1/first-words/read-ka-and-sa/practice/read-asoko
  kind: type
  q: Read *あそこ* and write its sound in Latin letters.
  a: asoko
  why: '*あ*, *そ*, *こ*: “over there”.'
- id: japanese-1/first-words/read-ka-and-sa/practice/type-delicious
  kind: type
  q: 'A friend asks how the soup is. Answer with one word: the word for “delicious” from this lesson.'
  a: おいしい。
  target: true
  why: Type *oishii*, with two *i* at the end.
- id: japanese-1/first-words/read-ka-and-sa/practice/hear-over-there
  kind: hear
  q: Write what you hear, in hiragana or in Latin letters.
  sentence: japanese-1/first-words/read-ka-and-sa/say/over-there
  why: Three beats, and all three letters are in this lesson or the one on vowels.
- id: japanese-1/first-words/read-ka-and-sa/practice/write-ka-row
  kind: write
  q: 'Write by hand: *ka*, *ki*, *ku*, *ke*. *か* has three strokes: a bar that turns down with a hook, a slant across it, and a short stroke at the right. *き* has four: two bars, a slant through both, and a curve below. *く* is one stroke, an open angle. *け* has three: a line down on the left, a bar, and a line down through the bar.'
  chars:
  - c: か
    means: ka
  - c: き
    means: ki
  - c: く
    means: ku
  - c: け
    means: ke
  why: In *き* the bars come before the slant, and the curve comes last.
- id: japanese-1/first-words/read-ka-and-sa/practice/write-ko-sa-shi
  kind: write
  q: 'Write by hand: *ko*, *sa*, *shi*. *こ* has two strokes, one above and one below. *さ* has three: a bar, a slant through it, and a curve below. *し* is one stroke: down, then up to the right.'
  chars:
  - c: こ
    means: ko
  - c: さ
    means: sa
  - c: し
    means: shi
  why: The two strokes of *こ* do not touch.
- id: japanese-1/first-words/read-ka-and-sa/practice/write-su-se-so
  kind: write
  q: 'Write by hand: *su*, *se*, *so*. *す* has two strokes: a long bar, and a line down through it with a small loop. *せ* has three: a long bar, a short line down on the right, and a line down on the left that turns right. *そ* is one stroke: a short bar, a slant back, a bar and a curve.'
  chars:
  - c: す
    means: su
  - c: せ
    means: se
  - c: そ
    means: so
  why: '*そ* is one line from beginning to end here. Some people write it in two strokes.'
- id: japanese-1/first-words/read-ka-and-sa/practice/say-big
  kind: say
  q: Read it aloud and say what it means.
  sentence: japanese-1/first-words/read-ka-and-sa/say/big
  why: Four beats, *o-o-ki-i*, and it means “It is big.”
```

## Flash cards

```quarry-flash
- id: japanese-1/first-words/read-ka-and-sa/flash/letter-ki
  q: き
  a: '*ki*'
  target: q
- id: japanese-1/first-words/read-ka-and-sa/flash/letter-sa
  q: さ
  a: '*sa*'
  target: q
- id: japanese-1/first-words/read-ka-and-sa/flash/letter-shi
  q: し
  a: '*shi*'
  target: q
- id: japanese-1/first-words/read-ka-and-sa/flash/letter-ke
  q: け
  a: '*ke*'
  target: q
- id: japanese-1/first-words/read-ka-and-sa/flash/letter-so
  q: そ
  a: '*so*'
  target: q
- id: japanese-1/first-words/read-ka-and-sa/flash/delicious
  q: delicious
  a: おいしい
  target: a
- id: japanese-1/first-words/read-ka-and-sa/flash/like-it
  q: I like it, to a friend
  a: すき
  target: a
- id: japanese-1/first-words/read-ka-and-sa/flash/here
  q: ここ
  a: here
  target: q
- id: japanese-1/first-words/read-ka-and-sa/flash/over-there
  q: over there
  a: あそこ
  target: a
- id: japanese-1/first-words/read-ka-and-sa/flash/big
  q: おおきい
  a: big
  target: q
```

## Quick checks

```quarry-quick
- id: japanese-1/first-words/read-ka-and-sa/quick/irregular
  q: Which letter of the two rows does not follow the pattern?
  a: '*し*: it is said *shi*.'
  why: The other nine put *k* or *s* before the vowel.
  cite: tofugu-hiragana
- id: japanese-1/first-words/read-ka-and-sa/quick/oyster
  q: In Tokyo, on which *かき* does the voice fall after the first beat?
  a: On “oyster”.
  why: “Persimmon” has no fall [src:wiktionary-persimmon].
  cite: wiktionary-oyster
- id: japanese-1/first-words/read-ka-and-sa/quick/apart
  q: In careful handwriting, is the last stroke of *き* joined to the others?
  a: No, it stands apart.
  why: The same is true of *さ*. A joined stroke does not change the letter.
  cite: imabi-hiragana
```
