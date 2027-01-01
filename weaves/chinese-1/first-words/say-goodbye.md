---
id: "211831d1-298c-5441-b796-e6eef278beb3"
slug: say-goodbye
title: Say goodbye
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: chinese-1/first-words/say-goodbye
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: acg-time-words
    publisher: AllSet Learning
    title: 'Chinese Grammar Wiki: Time words and word order'
    url: https://resources.allsetlearning.com/chinese/grammar/Time_words_and_word_order
    accessed: "2026-12-31"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: Structure
  - id: cli-goodbye
    publisher: Chinese Language Institute
    title: 'Goodbye in Chinese: 再见, 拜拜 and 29 more ways'
    url: https://studycli.org/learn-chinese/goodbye-in-chinese/
    accessed: "2026-12-31"
    license: © Chinese Language Institute. Cited for facts, in our own words.
    section: 'Goodbye in Chinese: 再见 and 拜拜'
  - id: wheatley-unit-1
    publisher: MIT OpenCourseWare
    title: 'Julian K. Wheatley: Learning Chinese, unit 1, sections 1.9 and 1.10'
    url: https://ocw.mit.edu/courses/res-21g-003-learning-chinese-a-foundation-course-in-mandarin-spring-2011/MITRES_21G_003S11_unit01.pdf
    accessed: "2026-12-31"
    license: Creative Commons BY-NC-SA. Cited for facts, in our own words.
    section: "1.9 greeting and taking leave; 1.10 tones"
  - id: wiktionary-baibai
    publisher: Wiktionary
    title: 拜拜
    url: https://en.wiktionary.org/wiki/%E6%8B%9C%E6%8B%9C
    accessed: "2026-12-31"
    license: CC BY-SA 4.0. Cited for facts, in our own words.
    section: Chinese, Etymology 2 (from English bye-bye), pronunciation in Mandarin
---

# Say goodbye

## In plain words

To say goodbye to anyone, say *再见*. *再见。* means “Goodbye”, and word by word it is “again see” [src:cli-goodbye].

When you know the next meeting, name it and add *见*: *明天见。* is “See you tomorrow.” Among friends, people say *拜拜*, which comes from English “bye-bye” [src:cli-goodbye]. Its tones vary, and the standard in mainland China is *báibái* [src:wiktionary-baibai].

Say two syllables as one shape. *明天*, *míngtiān*, rises and then stays high. *再见*, *zàijiàn*, falls twice, and the first fall is the smaller one [src:wheatley-unit-1].

## The pattern

```quarry-pattern
slots:
- name: when
  say: 明天
  read: míngtiān
  gloss: tomorrow
- name: see
  say: 见
  read: jiàn
  gloss: see
note: The time comes first, then *见*.
sentence: chinese-1/first-words/say-goodbye/say/see-you-tomorrow
```

## Sentences

```quarry-sentences
- id: chinese-1/first-words/say-goodbye/say/goodbye
  say: 再见。
  words:
  - w: 再见
    read: Zàijiàn
    means: goodbye
  means: Goodbye.
- id: chinese-1/first-words/say-goodbye/say/see-you-tomorrow
  say: 明天见。
  words:
  - w: 明天
    read: Míngtiān
    means: tomorrow
  - w: 见
    read: jiàn
    means: see
  means: See you tomorrow.
- id: chinese-1/first-words/say-goodbye/say/see-you-this-evening
  say: 晚上见。
  words:
  - w: 晚上
    read: Wǎnshang
    means: evening
  - w: 见
    read: jiàn
    means: see
  means: See you this evening.
- id: chinese-1/first-words/say-goodbye/say/goodbye-teacher
  say: 老师再见。
  words:
  - w: 老师
    read: Lǎoshī
    means: teacher
  - w: 再见
    read: zàijiàn
    means: goodbye
  means: Goodbye, teacher.
- id: chinese-1/first-words/say-goodbye/say/bye
  say: 拜拜。
  words:
  - w: 拜拜
    read: Báibái
    means: bye
  means: Bye.
  note: Among friends. You may also hear *bāibāi*.
- id: chinese-1/first-words/say-goodbye/say/ok-see-you-tomorrow
  say: 好，明天见。
  words:
  - w: 好
    read: Hǎo
    means: OK
  - w: 明天
    read: míngtiān
    means: tomorrow
  - w: 见
    read: jiàn
    means: see
  means: OK, see you tomorrow.
```

## Why it works

In Chinese, the time when something happens usually comes before the action [src:acg-time-words]. English says “see you tomorrow”, and Chinese says “tomorrow see”. You will meet this order again and again. There is no word for “you” in *明天见*. Chinese often leaves the person out when it is clear who is meant [src:wheatley-unit-1].

## The rule

Say *再见* to anyone. To name the next meeting, say the time and then *见* [src:cli-goodbye]. With a teacher or a person of higher rank, the title usually comes first: *老师再见。* [src:wheatley-unit-1]. Keep *拜拜* for people you know well and for relaxed places such as a small shop [src:cli-goodbye].

## Dialogue

```quarry-dialogue
title: Leaving the office
lines:
- who: Li Na
  say: 谢谢你。
  words:
  - w: 谢谢
    read: Xièxie
    means: thank
  - w: 你
    read: nǐ
    means: you
  means: Thank you.
- who: David
  say: 不客气。
  words:
  - w: 不
    read: Bù
    means: not
  - w: 客气
    read: kèqi
    means: polite
  means: You are welcome.
- who: Li Na
  say: 明天见。
  words:
  - w: 明天
    read: Míngtiān
    means: tomorrow
  - w: 见
    read: jiàn
    means: see
  means: See you tomorrow.
- who: David
  say: 好，明天见。
  words:
  - w: 好
    read: Hǎo
    means: OK
  - w: 明天
    read: míngtiān
    means: tomorrow
  - w: 见
    read: jiàn
    means: see
  means: OK, see you tomorrow.
- who: Li Na
  say: 拜拜。
  words:
  - w: 拜拜
    read: Báibái
    means: bye
  means: Bye.
```

## Worked example

```quarry-example
id: chinese-1/first-words/say-goodbye/example/leave-a-friend-you-will-see-this-evening
title: Leave a friend you will see this evening
q: You part from a friend at noon. You will eat together this evening. What do you say?
steps:
- do: 'Find the next meeting: this evening, *晚上*.'
  because: Naming the time shows that you remember the plan.
- do: 'Put *见* after it: *晚上见。*'
  because: The time comes first, and the action follows.
- do: Stay low on *晚* and keep *上* light.
  because: '*wǎnshang* has one mark, so only the first syllable has a tone of its own.'
a: 晚上见。
a_words:
- w: 晚上
  read: Wǎnshang
  means: evening
- w: 见
  read: jiàn
  means: see
```

## The trap

Wrong: *见明天。* Right: *明天见。* English puts the time last, “see you tomorrow”. In Chinese, a word that says when something happens usually sounds unnatural at the end [src:acg-time-words]. To notice it, ask yourself “when?” before you open your mouth, and say that answer first.

## Reminders

```quarry-remind
- skill: Say hello
  text: '*老师* stands in front in *老师好* and also in *老师再见*.'
- skill: Say four short words in four tones
  text: '*好* accepts, as in *好，明天见。*'
```

## Practice

```quarry-practice
- id: chinese-1/first-words/say-goodbye/practice/to-a-teacher
  kind: pick
  q: The lesson is over, and you will not see your teacher tomorrow. What do you say?
  options:
  - 老师好。
  - 老师再见。
  - 明天见。
  a: 老师再见。
  target: true
  why: The title first, then *再见*. *明天见* says you expect to see them tomorrow.
- id: chinese-1/first-words/say-goodbye/practice/tomorrow-shape
  kind: pick
  q: What do the two syllables of *明天*, *míngtiān*, do?
  options:
  - rise, then stay high
  - fall, then fall
  - stay low, then rise
  a: rise, then stay high
  why: The second tone rises and the first tone is high and level.
- id: chinese-1/first-words/say-goodbye/practice/sky-or-sweet
  kind: pick
  q: '*tiān* is “day” and *tián* is “sweet”. Which one is in *明天*?'
  options:
  - '*tiān*, high and level'
  - '*tián*, rising'
  a: '*tiān*, high and level'
  why: '*明天* is written *míngtiān*.'
- id: chinese-1/first-words/say-goodbye/practice/order-ok-tomorrow
  kind: order
  q: 'Put the words in order: OK, see you tomorrow.'
  tiles:
  - 见
  - 好
  - 明天
  a: 好，明天见。
  why: '*好* answers first. Then comes the time, and *见* closes.'
- id: chinese-1/first-words/say-goodbye/practice/type-evening
  kind: type
  q: Write “See you this evening” in three characters. Use *晚上*.
  a: 晚上见。
  read: Wǎnshang jiàn
  target: true
  why: The time comes before *见*.
- id: chinese-1/first-words/say-goodbye/practice/hear-tomorrow
  kind: hear
  q: Write what you hear.
  sentence: chinese-1/first-words/say-goodbye/say/see-you-tomorrow
  why: A rise, a high tone and a fall.
- id: chinese-1/first-words/say-goodbye/practice/hear-goodbye-teacher
  kind: hear
  q: Write what you hear.
  sentence: chinese-1/first-words/say-goodbye/say/goodbye-teacher
  why: Low, high, fall, fall.
- id: chinese-1/first-words/say-goodbye/practice/say-goodbye
  kind: say
  q: 'Say it aloud with the word that fits anyone: goodbye.'
  sentence: chinese-1/first-words/say-goodbye/say/goodbye
  why: Two falls. The second goes all the way down.
- id: chinese-1/first-words/say-goodbye/practice/say-tomorrow
  kind: say
  q: 'Say it aloud in three syllables, with *明天*: see you tomorrow.'
  sentence: chinese-1/first-words/say-goodbye/say/see-you-tomorrow
  why: 'Join *míng* and *tiān*: the rise ends where the high tone begins.'
```

## Flash cards

```quarry-flash
- id: chinese-1/first-words/say-goodbye/flash/goodbye
  q: goodbye, to anyone
  a: 再见
  target: a
  read: zàijiàn
- id: chinese-1/first-words/say-goodbye/flash/tomorrow
  q: tomorrow
  a: 明天
  target: a
  read: míngtiān
- id: chinese-1/first-words/say-goodbye/flash/see-you-tomorrow
  q: 明天见
  a: see you tomorrow
  target: q
  read: míngtiān jiàn
- id: chinese-1/first-words/say-goodbye/flash/evening
  q: 晚上
  a: evening
  target: q
  read: wǎnshang
- id: chinese-1/first-words/say-goodbye/flash/bye
  q: bye, among friends
  a: 拜拜
  target: a
  read: báibái
- id: chinese-1/first-words/say-goodbye/flash/see
  q: 见
  a: to see, to meet
  target: q
  read: jiàn
```

## Quick checks

```quarry-quick
- id: chinese-1/first-words/say-goodbye/quick/literal
  q: What do the two parts of *再见* mean?
  a: “Again” and “see”.
  why: The word for goodbye is made of these two.
  cite: cli-goodbye
- id: chinese-1/first-words/say-goodbye/quick/two-falls
  q: In *zàijiàn*, which fall is smaller?
  a: The first.
  why: The first of two falling tones does not drop so far.
  cite: wheatley-unit-1
- id: chinese-1/first-words/say-goodbye/quick/bye-with-whom
  q: With whom do people say *拜拜*?
  a: With friends, and in relaxed places.
  why: It is the casual goodbye, and *再见* works with anyone.
  cite: cli-goodbye
```
