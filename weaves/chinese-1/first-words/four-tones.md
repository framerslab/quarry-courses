---
id: a55281ca-2e0d-5b9d-8313-580b03dffeff
slug: four-tones
title: Say four short words in four tones
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: chinese-1/first-words/four-tones
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: apw-four-tones
    publisher: AllSet Learning
    title: 'Chinese Pronunciation Wiki: Four tones'
    url: https://resources.allsetlearning.com/chinese/pronunciation/Four_tones
    accessed: "2026-12-31"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: First Tone to Fourth Tone, and Updated Tone Diagram
  - id: hacking-chinese-tones
    publisher: Hacking Chinese
    title: 'Olle Linge: Chinese tones explained, the four Mandarin tones'
    url: https://www.hackingchinese.com/the-hacking-chinese-guide-to-mandarin-tones/
    accessed: "2026-12-31"
    license: © Hacking Chinese. Cited for facts, in our own words.
    section: What are tones; Mixing up tones and intonation
  - id: wheatley-unit-1
    publisher: MIT OpenCourseWare
    title: 'Julian K. Wheatley: Learning Chinese, unit 1, sections 1.9 and 1.10'
    url: https://ocw.mit.edu/courses/res-21g-003-learning-chinese-a-foundation-course-in-mandarin-spring-2011/MITRES_21G_003S11_unit01.pdf
    accessed: "2026-12-31"
    license: Creative Commons BY-NC-SA. Cited for facts, in our own words.
    section: "1.9 greeting and taking leave; 1.10 tones"
---

# Say four short words in four tones

## In plain words

Four short words carry the four tones of Mandarin: *听*, *来*, *好* and *对*. *对。* means “Right”, and the voice falls on it.

The first tone is high and level: *tīng*. The second rises: *lái*. The third is low: *hǎo*. The fourth falls: *duì* [src:apw-four-tones]. The mark over the vowel draws the movement [src:hacking-chinese-tones].

Another tone can make another word. *买*, *mǎi*, is “to buy”, and *卖*, *mài*, is “to sell” [src:hacking-chinese-tones].

## The pattern

```quarry-pattern
slots:
- name: high
  say: 听
  read: tīng
  gloss: listen
- name: rising
  say: 来
  read: lái
  gloss: come
- name: low
  say: 好
  read: hǎo
  gloss: good, OK
- name: falling
  say: 对
  read: duì
  gloss: right
note: Four words, one for each tone.
```

## Sentences

```quarry-sentences
- id: chinese-1/first-words/four-tones/say/listen
  say: 听。
  words:
  - w: 听
    read: Tīng
    means: listen
  means: Listen.
- id: chinese-1/first-words/four-tones/say/come
  say: 来。
  words:
  - w: 来
    read: Lái
    means: come
  means: Come here.
  note: Said to a friend or a child.
- id: chinese-1/first-words/four-tones/say/ok
  say: 好。
  words:
  - w: 好
    read: Hǎo
    means: good
  means: OK.
- id: chinese-1/first-words/four-tones/say/right
  say: 对。
  words:
  - w: 对
    read: Duì
    means: right
  means: Right. That is so.
- id: chinese-1/first-words/four-tones/say/buy
  say: 买。
  words:
  - w: 买
    read: Mǎi
    means: buy
  means: Yes, I am buying it.
  note: The verb alone is an answer.
- id: chinese-1/first-words/four-tones/say/sell
  say: 卖。
  words:
  - w: 卖
    read: Mài
    means: sell
  means: Yes, I am selling it.
```

## Why it works

English moves the voice too, but mostly for the feeling of a whole sentence: often up for doubt and down for certainty. Chinese sentences have their melody as well, but first of all the voice says which word it is [src:hacking-chinese-tones]. That gives you a way in. For the second tone, start from the rise of a surprised “What?” For the fourth, start from the fall of a firm “No.” [src:hacking-chinese-tones]

## The rule

Say the first tone high and hold it level. Let the second tone rise. Keep the third tone low. Start the fourth tone high and let it fall low [src:apw-four-tones]. Said alone and with care, a third tone rises a little at its end. In a sentence it mostly stays low [src:apw-four-tones].

## Table

```quarry-table
caption: The four tones
head:
- Tone
- The voice
- In pinyin
- Word
- Meaning
rows:
- - first
  - high and level
  - '*tīng*'
  - 听
  - to listen
- - second
  - rises
  - '*lái*'
  - 来
  - to come
- - third
  - low
  - '*hǎo*'
  - 好
  - good, OK
- - fourth
  - falls
  - '*duì*'
  - 对
  - right
target:
- 3
```

## Worked example

```quarry-example
id: chinese-1/first-words/four-tones/example/agree-with-someone
title: Agree with someone
q: A friend says something true and looks at you. You want to say “Right.”
steps:
- do: 'Choose the word: “right” is *对*.'
  because: '*好* agrees to do something. *对* says that something is so.'
- do: 'Read the mark in *duì*: it goes down.'
  because: The mark draws what the voice does.
- do: 'Start high and let the voice fall to the bottom: *对。*'
  because: The fall goes the whole way, from high to low. There is no need to hurry.
a: 对。
a_words:
- w: 对
  read: Duì
  means: right
```

## The trap

Wrong: *duí*, with a rise, because you are not sure of yourself. Right: *duì*, with a fall. In English a doubtful voice goes up, and beginners often doubt [src:wheatley-unit-1]. Say *对* as if you had never been so certain, and the fall comes by itself.

## Reminders

```quarry-remind
- skill: Say hello
  text: '*好* is the word you know from *你好*. Alone, it means “OK”.'
```

## Practice

```quarry-practice
- id: chinese-1/first-words/four-tones/practice/tone-of-ting
  kind: pick
  q: What does the voice do on *听*, *tīng*?
  options:
  - stays high and level
  - rises
  - stays low
  - falls
  a: stays high and level
  why: The flat line over the vowel is the mark of the first tone.
- id: chinese-1/first-words/four-tones/practice/buy-or-sell
  kind: pick
  q: Which one means “to buy”?
  options:
  - '*mǎi*, low'
  - '*mài*, falling'
  a: '*mǎi*, low'
  why: '*买* is low and *卖* falls. Only the tone is different.'
- id: chinese-1/first-words/four-tones/practice/listen-or-stop
  kind: pick
  q: '*tīng* is “to listen” and *tíng* is “to stop”. On which one does the voice rise?'
  options:
  - '*tīng*'
  - '*tíng*'
  a: '*tíng*'
  why: The mark that climbs from left to right is the mark of the rising tone.
- id: chinese-1/first-words/four-tones/practice/agree
  kind: pick
  q: 'A friend says: “You live on this street, don''t you?” You do. What do you answer?'
  options:
  - 听。
  - 来。
  - 对。
  a: 对。
  target: true
  why: '*对* says that what you heard is so.'
- id: chinese-1/first-words/four-tones/practice/ok-or-right
  kind: pick
  q: 'A friend says: “Let us meet at six.” You agree to do it. What do you answer?'
  options:
  - 好。
  - 听。
  - 卖。
  a: 好。
  target: true
  why: '*好* accepts a plan.'
- id: chinese-1/first-words/four-tones/practice/type-listen
  kind: type
  q: You want a friend to listen. Write “Listen.” with a one-character word of this lesson.
  a: 听。
  read: Tīng
  target: true
  why: '*听* is “listen”, and its tone is high and level.'
- id: chinese-1/first-words/four-tones/practice/hear-come
  kind: hear
  q: Write the word you hear. It is “listen”, “come”, “OK” or “right”. In pinyin, write the tone too.
  sentence: chinese-1/first-words/four-tones/say/come
  why: The voice rises, so it is *lái*, “to come”.
  strict: true
- id: chinese-1/first-words/four-tones/practice/hear-sell
  kind: hear
  q: Write the word you hear. It is “buy” or “sell”. In pinyin, write the tone too.
  sentence: chinese-1/first-words/four-tones/say/sell
  why: The voice falls, so it is *mài*, “to sell”. Low, it would be “to buy”.
  strict: true
- id: chinese-1/first-words/four-tones/practice/say-right
  kind: say
  q: 'Say it aloud with *对* alone: right, that is so.'
  sentence: chinese-1/first-words/four-tones/say/right
  why: Start high and let it fall.
- id: chinese-1/first-words/four-tones/practice/say-listen
  kind: say
  q: 'Say it aloud with *听* alone: listen.'
  sentence: chinese-1/first-words/four-tones/say/listen
  why: Hold one high note to the end.
```

## Flash cards

```quarry-flash
- id: chinese-1/first-words/four-tones/flash/listen
  q: to listen
  a: 听
  target: a
  read: tīng
- id: chinese-1/first-words/four-tones/flash/come
  q: to come
  a: 来
  target: a
  read: lái
- id: chinese-1/first-words/four-tones/flash/ok
  q: OK, as an answer
  a: 好
  target: a
  read: hǎo
- id: chinese-1/first-words/four-tones/flash/right
  q: 对
  a: right, that is so
  target: q
  read: duì
- id: chinese-1/first-words/four-tones/flash/buy
  q: 买
  a: to buy
  target: q
  read: mǎi
- id: chinese-1/first-words/four-tones/flash/sell
  q: 卖
  a: to sell
  target: q
  read: mài
```

## Quick checks

```quarry-quick
- id: chinese-1/first-words/four-tones/quick/third-tone
  q: 'What matters most in the third tone: that it is low, or that it rises at the end?'
  a: That it is low.
  why: In a sentence it mostly stays low and does not rise again.
  cite: apw-four-tones
- id: chinese-1/first-words/four-tones/quick/tone-changes-word
  q: What can happen when you say a word with another tone?
  a: It can become another word.
  why: '*买* and *卖* differ in the tone alone.'
  cite: hacking-chinese-tones
```
