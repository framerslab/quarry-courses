---
id: "72fcca42-8b4f-5c87-a1c1-ce82f28574ba"
slug: say-hello
title: Say hello
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: chinese-1/first-words/say-hello
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: apw-third-tones
    publisher: AllSet Learning
    title: 'Chinese Pronunciation Wiki: Tone changes for third tones'
    url: https://resources.allsetlearning.com/chinese/pronunciation/Tone_changes_for_third_tones
    accessed: "2026-12-31"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: Tone Change Rule for Consecutive Third Tones
  - id: wheatley-pinyin
    publisher: MIT OpenCourseWare
    title: 'Julian K. Wheatley: Learning Chinese, sounds and symbols, an overview of pinyin'
    url: https://ocw.mit.edu/courses/res-21g-003-learning-chinese-a-foundation-course-in-mandarin-spring-2011/MITRES_21G_003S11_pinyin.pdf
    accessed: "2026-12-31"
    license: Creative Commons BY-NC-SA. Cited for facts, in our own words.
    section: "1 the syllable; 2 tones; the order of names"
  - id: wheatley-unit-1
    publisher: MIT OpenCourseWare
    title: 'Julian K. Wheatley: Learning Chinese, unit 1, sections 1.9 and 1.10'
    url: https://ocw.mit.edu/courses/res-21g-003-learning-chinese-a-foundation-course-in-mandarin-spring-2011/MITRES_21G_003S11_unit01.pdf
    accessed: "2026-12-31"
    license: Creative Commons BY-NC-SA. Cited for facts, in our own words.
    section: "1.9 greeting and taking leave; 1.10 tones"
---

# Say hello

## In plain words

To say hello to one person, say *你好*. *你好。* means “hello”, and word by word it is “you good”.

The letters over the characters are pinyin, the spelling of the sounds [src:wheatley-pinyin]. The mark over a vowel shows how the voice moves. In *hǎo* the voice goes low, and in *nín*, a polite “you”, it rises. This movement is called a tone, and it is part of the word [src:wheatley-pinyin]. Until a later lesson sets up a Chinese keyboard, you may write your answers in pinyin. Give each tone as a mark, *nǐ hǎo*, or as a number after the syllable, *ni3 hao3*. The low tone is number 3 [src:wheatley-pinyin], and the next lesson teaches all four. If you leave the tones out, the answer counts and the page shows them, except where an exercise asks for the tone.

When two low tones are said together, the first one rises. So *你好* is written *nǐ hǎo* and said *ní hǎo* [src:apw-third-tones].

## The pattern

```quarry-pattern
slots:
- name: who
  say: 你
  read: nǐ
  gloss: you
- name: wish
  say: 好
  read: hǎo
  gloss: good, well
note: The person comes first, then *好*.
sentence: chinese-1/first-words/say-hello/say/hello
```

## Sentences

```quarry-sentences
- id: chinese-1/first-words/say-hello/say/hello
  say: 你好。
  words:
  - w: 你
    read: Nǐ
    means: you
  - w: 好
    read: hǎo
    means: good
  means: Hello.
  note: To one person. Say ní hǎo, with a rise and then a low tone.
- id: chinese-1/first-words/say-hello/say/hello-polite
  say: 您好。
  words:
  - w: 您
    read: Nín
    means: you (polite)
  - w: 好
    read: hǎo
    means: good
  means: Hello.
  note: To one person, with respect.
- id: chinese-1/first-words/say-hello/say/hello-all
  say: 你们好。
  words:
  - w: 你们
    read: Nǐmen
    means: you (several people)
  - w: 好
    read: hǎo
    means: good
  means: 'Hello, both of you. Also: hello, all of you.'
  note: '*们* has no mark. Say it short and light.'
- id: chinese-1/first-words/say-hello/say/hello-teacher
  say: 老师好。
  words:
  - w: 老师
    read: Lǎoshī
    means: teacher
  - w: 好
    read: hǎo
    means: good
  means: Hello, teacher.
- id: chinese-1/first-words/say-hello/say/teacher-hello
  say: 老师，您好。
  words:
  - w: 老师
    read: Lǎoshī
    means: teacher
  - w: 您
    read: nín
    means: you (polite)
  - w: 好
    read: hǎo
    means: good
  means: Hello, teacher.
  note: The title first, then the greeting.
```

## Why it works

The greeting wishes the other person well, at any hour, so one pattern serves all day. Chinese speakers use such greetings more sparingly than English speakers use “hello” [src:wheatley-unit-1]. With a teacher or a person of higher rank, the title usually goes into the greeting [src:wheatley-unit-1]. Say *老师好。* or *老师，您好。*

## The rule

Say a word for the person, a “you” or a title, and then *好*. Say *你好* to one person and *你们好* to two or more. To show respect to one person, say *您好* [src:wheatley-unit-1]. When two low tones are said together, say the first one with a rise [src:apw-third-tones]. A pause between them stops the change, and the spelling keeps the low mark [src:apw-third-tones].

## Worked example

```quarry-example
id: chinese-1/first-words/say-hello/example/greet-an-older-customer
title: Greet an older customer
q: A customer much older than you comes to your desk. How do you say hello?
steps:
- do: 'Choose the word for “you”: one person, with respect, is *您*.'
  because: '*你* is right for most people, and *您* shows respect.'
- do: 'Add *好* after it: *您好。*'
  because: The person comes first and the wish comes second.
- do: Say *nín* with a rise and *hǎo* low.
  because: '*您* has its own rising tone, so nothing changes here.'
a: 您好。
a_words:
- w: 您
  read: Nín
  means: you (polite)
- w: 好
  read: hǎo
  means: good
```

## The trap

Wrong: *nǐ hǎo* with two low syllables, each one dipping. Right: *ní hǎo*, up and then low [src:apw-third-tones]. The written marks lead you to the mistake, because they show both tones as low. Listen to your own *你*: the voice should end higher than it began.

## Practice

```quarry-practice
- id: chinese-1/first-words/say-hello/practice/two-people
  kind: pick
  q: You meet two neighbors on the stairs. Which greeting fits both of them?
  options:
  - 你好。
  - 您好。
  - 你们好。
  a: 你们好。
  target: true
  why: '*你们* is “you” for two people or more.'
- id: chinese-1/first-words/say-hello/practice/respect
  kind: pick
  q: Which greeting shows respect to one person?
  options:
  - 你好。
  - 您好。
  - 你们好。
  a: 您好。
  target: true
  why: '*您* is the polite “you”.'
- id: chinese-1/first-words/say-hello/practice/first-tone
  kind: pick
  q: How is the first syllable of *你好* said?
  options:
  - with a rise, *ní*
  - low, *nǐ*
  a: with a rise, *ní*
  why: Two low tones stand side by side, so the first one rises.
- id: chinese-1/first-words/say-hello/practice/low-mark
  kind: pick
  q: '*hǎo* is “good” and *hào* is “number”. Which one has the low tone?'
  options:
  - '*hǎo*'
  - '*hào*'
  a: '*hǎo*'
  why: The mark that goes down and up, as in *ǎ*, is the mark of the low tone.
- id: chinese-1/first-words/say-hello/practice/order-teacher
  kind: order
  q: 'Put the words in order: teacher, hello. Be polite.'
  tiles:
  - 好
  - 老师
  - 您
  a: 老师，您好。
  accept:
  - 您好，老师。
  why: The title comes first here, then *您好*.
- id: chinese-1/first-words/say-hello/practice/type-hello-teacher
  kind: type
  q: 'Write “Hello, teacher”: three characters, or their pinyin.'
  a: 老师好。
  read: Lǎoshī hǎo
  target: true
  why: The person comes first, then *好*.
- id: chinese-1/first-words/say-hello/practice/hear-polite
  kind: hear
  q: Write what you hear.
  sentence: chinese-1/first-words/say-hello/say/hello-polite
  why: The first syllable rises, *nín*, and the second is low.
- id: chinese-1/first-words/say-hello/practice/say-hello
  kind: say
  q: 'Say it aloud with *你*: hello, to one person.'
  sentence: chinese-1/first-words/say-hello/say/hello
  why: Let the voice rise on *你* and stay low on *好*.
- id: chinese-1/first-words/say-hello/practice/say-hello-all
  kind: say
  q: 'Say it aloud with *你们*: hello, to a group.'
  sentence: chinese-1/first-words/say-hello/say/hello-all
  why: '*们* is short and light.'
```

## Flash cards

```quarry-flash
- id: chinese-1/first-words/say-hello/flash/hello
  q: hello, to one person
  a: 你好
  target: a
  read: nǐ hǎo
- id: chinese-1/first-words/say-hello/flash/you-polite
  q: you, with respect
  a: 您
  target: a
  read: nín
- id: chinese-1/first-words/say-hello/flash/you-several
  q: 你们
  a: you, several people
  target: q
  read: nǐmen
- id: chinese-1/first-words/say-hello/flash/good
  q: 好
  a: good, well
  target: q
  read: hǎo
- id: chinese-1/first-words/say-hello/flash/teacher
  q: teacher
  a: 老师
  target: a
  read: lǎoshī
```

## Quick checks

```quarry-quick
- id: chinese-1/first-words/say-hello/quick/spelling-stays
  q: The first syllable of *你好* is said with a rise. Does its spelling change?
  a: No, it stays *nǐ*.
  why: Pinyin keeps the word's own tone, and the speaker makes the change.
  cite: apw-third-tones
- id: chinese-1/first-words/say-hello/quick/which-you
  q: 'You greet a neighbor much older than you. Which “you” do you choose: *你* or *您*?'
  a: '*您*'
  why: '*您* is the polite word for one person.'
  cite: wheatley-unit-1
- id: chinese-1/first-words/say-hello/quick/to-a-teacher
  q: Which part of *老师好* names the person you greet?
  a: '*老师*, “teacher”.'
  why: The person comes first, and *好* follows.
  cite: wheatley-unit-1
```
