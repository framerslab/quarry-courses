---
id: "88b4d542-b53c-58bb-b513-03970bc9313c"
slug: thank-someone
title: Say thank you and answer thanks
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: japanese-1/first-words/thank-someone
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: imabi-gratitude
    publisher: IMABI
    title: Expressions of gratitude
    url: https://imabi.org/expressions-of-gratitude/
    accessed: "2026-12-31"
    license: © IMABI. Cited for facts, in our own words.
    section: ありがとう, and who says it to whom; You're Welcome
  - id: irodori-l1
    publisher: The Japan Foundation
    title: 'Irodori: Japanese for Life in Japan, Starter, lesson 1'
    url: https://www.irodori.jpf.go.jp/assets/data/starter/pdf/X_L01.pdf
    accessed: "2026-12-31"
    license: © The Japan Foundation. Cited for facts, in our own words.
    section: the greetings, the goodbyes, the thanks; how to input Japanese characters; Greeting gestures; Sayoonara
  - id: pdx-greetings
    publisher: Portland State University
    title: 'Beginning Japanese for Professionals, Book 1: Greetings and Ritual Expressions'
    url: https://pdx.pressbooks.pub/beginningjapanese1/chapter/greetings-and-ritual-expressions/
    accessed: "2026-12-31"
    license: © Emiko Konomi, CC BY-NC 4.0. Cited for facts, in our own words.
    section: Greetings; Offering and Accepting, Thanking; Requesting
  - id: tufs-r
    publisher: Tokyo University of Foreign Studies
    title: 'TUFS Language Modules, Japanese pronunciation: 1.2.1 The ra column'
    url: https://www.coelang.tufs.ac.jp/ja/en/pmod/practical/01-02-01.php
    accessed: "2026-12-31"
    license: © Tokyo University of Foreign Studies. Cited for facts, in our own words.
    section: where the tongue touches, how briefly, and the mix-up with da
---

# Say thank you and answer thanks

## In plain words

To thank someone, say *ありがとうございます*. *ありがとうございます*, *arigatou gozaimasu*, means “Thank you.” It is polite, and you can say it to anyone [src:irodori-l1].

To friends and family, *ありがとう* is enough [src:imabi-gratitude].

When someone thanks you, you can answer *いいえ* [src:irodori-l1]. You know how to read it: it is the word for “no”, and here it means “You are welcome.”

## The pattern

```quarry-pattern
slots:
- name: thanks
  say: ありがとう
  gloss: thanks
- name: polite
  say: ございます
  gloss: (makes it polite)
note: Leave out the second part with friends and family.
sentence: japanese-1/first-words/thank-someone/say/thank-you
```

## Sentences

```quarry-sentences
- id: japanese-1/first-words/thank-someone/say/thank-you
  say: ありがとうございます。
  words:
  - w: ありがとう
    means: thanks
  - w: ございます
    means: (makes it polite)
  means: Thank you.
  note: Say *arigatou gozaimasu*. Polite, to anyone.
- id: japanese-1/first-words/thank-someone/say/thanks-friend
  say: ありがとう。
  words:
  - w: ありがとう
    means: thanks
  means: Thanks.
  note: Say *arigatou*. To friends and family.
- id: japanese-1/first-words/thank-someone/say/welcome
  say: いいえ。
  words:
  - w: いいえ
    means: "no"
  means: You are welcome.
  note: 'Say *iie*. As an answer to thanks: no, it was nothing.'
- id: japanese-1/first-words/thank-someone/say/welcome-full
  say: どういたしまして。
  words:
  - w: どういたしまして
    means: you are welcome
  means: You are welcome.
  note: Say *dou itashimashite*. A fixed polite reply. The reasons below say why some people avoid it.
- id: japanese-1/first-words/thank-someone/say/here-you-are
  say: どうぞ。
  words:
  - w: どうぞ
    means: here you are
  means: Here you are.
  note: Say *douzo*. When you hand something over.
- id: japanese-1/first-words/thank-someone/say/thank-you-everyone
  say: みなさん、ありがとうございます。
  words:
  - w: みなさん
    means: everyone
  - w: ありがとう
    means: thanks
  - w: ございます
    means: (makes it polite)
  means: Thank you, everyone.
  note: Say *minasan, arigatou gozaimasu*.
```

## Why it works

*いいえ* makes the favor small: no, it was no trouble. *どういたしまして* is also made to be humble. Still, some people hear it as the voice of a person of higher rank, and so many speakers choose other words [src:imabi-gratitude]. The short *いいえ* avoids that, and you will often hear a shorter form said twice: *いえいえ* [src:imabi-gratitude].

## The rule

Say *ありがとうございます* to anyone. Say *ありがとう* to friends and family. Answer thanks with *いいえ* [src:irodori-l1]. Say *どうぞ* when you offer something [src:irodori-l1].

## Dialogue

```quarry-dialogue
title: Tea for three
lines:
- who: Saki
  say: みなさん、どうぞ。
  words:
  - w: みなさん
    means: everyone
  - w: どうぞ
    means: here you are
  means: Here you are, everyone.
- who: Anna
  say: ありがとうございます。
  words:
  - w: ありがとう
    means: thanks
  - w: ございます
    means: (makes it polite)
  means: Thank you.
- who: Saki
  say: いいえ。
  words:
  - w: いいえ
    means: "no"
  means: You are welcome.
- who: Aoi
  say: ありがとう。
  words:
  - w: ありがとう
    means: thanks
  means: Thanks.
```

## Worked example

```quarry-example
id: japanese-1/first-words/thank-someone/example/thank-a-stranger
title: Thank a stranger
q: A stranger picks up your glove and gives it to you. What do you say?
steps:
- do: Begin with *ありがとう*.
  because: It is the word for thanks, whoever it is for.
- do: 'Look at the person: a stranger, so add *ございます*.'
  because: The short form is for people close to you.
- do: 'Say it in even beats: *a-ri-ga-to-o go-za-i-ma-su*.'
  because: The *r* of *ri* is one light tap. The tip of your tongue touches the ridge behind your upper teeth and leaves it at once [src:tufs-r]. It is close to a *d*, and learners often mix the two up [src:tufs-r].
a: ありがとうございます。
a_words:
- w: ありがとう
  means: thanks
- w: ございます
  means: (makes it polite)
```

## The trap

Wrong: *どうぞ* to ask a friend for the salt, because a phrase book gives it as “please”. Right: *どうぞ* when you pass the salt. By itself, it offers something or tells the other person to go ahead [src:pdx-greetings]. To notice it, ask who gives. If it is you, say *どうぞ*. Asking takes another word [src:pdx-greetings], and you learn it at the end of this unit.

## Reminders

```quarry-remind
- skill: Say hello
  text: '*ございます* is the polite ending you know from *おはようございます*.'
- skill: Read your first five hiragana
  text: '*いいえ* has three beats, *i-i-e*, in this meaning too.'
```

## Practice

```quarry-practice
- id: japanese-1/first-words/thank-someone/practice/thank-the-clerk
  kind: pick
  q: The clerk at a hotel desk gives you your key. What is the polite thing to say?
  options:
  - '*arigatou*'
  - '*arigatou gozaimasu*'
  a: '*arigatou gozaimasu*'
  why: The clerk is not a friend, so the polite form is right.
- id: japanese-1/first-words/thank-someone/practice/answer-thanks
  kind: pick
  q: Someone thanks you. What do you answer?
  options:
  - いいえ。
  - ええ。
  a: いいえ。
  target: true
  why: '*いいえ* makes the favor small. *ええ* would be “yes”.'
- id: japanese-1/first-words/thank-someone/practice/offer-a-seat
  kind: pick
  q: You stand up and offer your seat to an older person. What do you say?
  options:
  - '*douzo*'
  - '*iie*'
  - '*arigatou*'
  a: '*douzo*'
  why: '*どうぞ* offers: go ahead, it is for you.'
- id: japanese-1/first-words/thank-someone/practice/beats
  kind: pick
  q: How many beats does *arigatou* have?
  options:
  - four
  - five
  a: five
  why: '*a-ri-ga-to-o*: the long *o* takes two beats.'
- id: japanese-1/first-words/thank-someone/practice/order-thank-you
  kind: order
  q: Thank a stranger. The tiles are *arigatou* and *gozaimasu*.
  tiles:
  - ございます
  - ありがとう
  a: ありがとうございます。
  why: The thanks come first, and the polite ending follows.
- id: japanese-1/first-words/thank-someone/practice/type-thanks-friend
  kind: type
  q: A close friend passes you the salt. Write the short form of *arigatou gozaimasu*, all five letters of it.
  a: ありがとう。
  target: true
  why: 'The short form is enough: *arigatou*.'
- id: japanese-1/first-words/thank-someone/practice/type-here-you-are
  kind: type
  q: You hand a guest a cup of tea. Write the word of three letters that offers it.
  a: どうぞ。
  target: true
  why: 'Type *douzo*: this long *o* is spelled *ou*.'
- id: japanese-1/first-words/thank-someone/practice/hear-thank-you
  kind: hear
  q: Write what you hear, in hiragana or in Latin letters.
  sentence: japanese-1/first-words/thank-someone/say/thank-you
  why: Five beats of thanks, then the polite ending.
- id: japanese-1/first-words/thank-someone/practice/say-thank-you
  kind: say
  q: 'Say it aloud: thank you, politely.'
  sentence: japanese-1/first-words/thank-someone/say/thank-you
  why: Tap the *r* once, and hold the *o* of *tou* for two beats.
- id: japanese-1/first-words/thank-someone/practice/say-welcome
  kind: say
  q: A guest thanks you for the tea. Answer aloud with *いいえ*.
  sentence: japanese-1/first-words/thank-someone/say/welcome
  why: Hold the *i* for two beats.
```

## Flash cards

```quarry-flash
- id: japanese-1/first-words/thank-someone/flash/thank-you
  q: thank you, polite
  a: ありがとうございます
  target: a
- id: japanese-1/first-words/thank-someone/flash/thanks
  q: ありがとう
  a: thanks, to friends and family
  target: q
- id: japanese-1/first-words/thank-someone/flash/welcome-full
  q: you are welcome, the full phrase
  a: どういたしまして
  target: a
- id: japanese-1/first-words/thank-someone/flash/here-you-are
  q: どうぞ
  a: here you are, go ahead
  target: q
```

## Quick checks

```quarry-quick
- id: japanese-1/first-words/thank-someone/quick/no-for-welcome
  q: Why can the word for “no” answer thanks?
  a: It says that the favor was no trouble.
  why: '*いいえ* is an everyday answer when someone thanks you.'
  cite: irodori-l1
- id: japanese-1/first-words/thank-someone/quick/why-avoid
  q: Why do some speakers avoid *どういたしまして*?
  a: It can sound as if the speaker stood higher than the other person.
  why: It is meant to be humble, and it is not always heard so.
  cite: imabi-gratitude
```
