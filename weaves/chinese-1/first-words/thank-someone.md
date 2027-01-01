---
id: "31963161-922c-55c0-b240-c998eed93d7a"
slug: thank-someone
title: Say thank you and answer thanks
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: chinese-1/first-words/thank-someone
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: apw-bu
    publisher: AllSet Learning
    title: 'Chinese Pronunciation Wiki: Tone changes for bu'
    url: https://resources.allsetlearning.com/chinese/pronunciation/Tone_changes_for_%22bu%22
    accessed: "2026-12-31"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: Tone Change Rule for 不
  - id: apw-jqx
    publisher: AllSet Learning
    title: 'Chinese Pronunciation Wiki: The j, q and x sounds'
    url: https://resources.allsetlearning.com/chinese/pronunciation/The_%22j%22_%22q%22_and_%22x%22_sounds
    accessed: "2026-12-31"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: Pronouncing Pinyin's x Sound, q Sound and j Sound
  - id: apw-neutral-tone
    publisher: AllSet Learning
    title: 'Chinese Pronunciation Wiki: Neutral tone'
    url: https://resources.allsetlearning.com/chinese/pronunciation/Neutral_tone
    accessed: "2026-12-31"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: Neutral tone, the introduction and examples
  - id: bbc-real-chinese
    publisher: BBC
    title: 'Real Chinese: the ten topics and the language notes'
    url: https://www.bbc.co.uk/languages/chinese/real_chinese/languagenotes.shtml
    accessed: "2026-12-31"
    license: © BBC. Cited for facts, in our own words.
    section: the phrase bù kèqi
  - id: wheatley-unit-2
    publisher: MIT OpenCourseWare
    title: 'Julian K. Wheatley: Learning Chinese, unit 2'
    url: https://ocw.mit.edu/courses/res-21g-003-learning-chinese-a-foundation-course-in-mandarin-spring-2011/MITRES_21G_003S11_unit02.pdf
    accessed: "2026-12-31"
    license: Creative Commons BY-NC-SA. Cited for facts, in our own words.
    section: the dialogue at the airport and its notes on xièxie
---

# Say thank you and answer thanks

## In plain words

To thank someone, say *谢谢*. *谢谢。* means “Thank you”, and the answer to it is *不客气*, “You are welcome.” [src:bbc-real-chinese]

The first *谢* falls. The second is short and light, and it has no mark. A light syllable is called neutral: it has no tone of its own [src:apw-neutral-tone].

The *x* of *xièxie* is close to the *sh* of “she”. Put the tip of the tongue down behind the lower teeth and smile [src:apw-jqx].

## The pattern

```quarry-pattern
slots:
- name: thanks
  say: 谢谢
  read: xièxie
  gloss: thank
- name: who
  say: 你
  read: nǐ
  gloss: you
note: The person you thank comes after *谢谢*, or is left out.
sentence: chinese-1/first-words/thank-someone/say/thanks-you
```

## Sentences

```quarry-sentences
- id: chinese-1/first-words/thank-someone/say/thanks
  say: 谢谢。
  words:
  - w: 谢谢
    read: Xièxie
    means: thank
  means: Thank you.
- id: chinese-1/first-words/thank-someone/say/thanks-you
  say: 谢谢你。
  words:
  - w: 谢谢
    read: Xièxie
    means: thank
  - w: 你
    read: nǐ
    means: you
  means: Thank you.
- id: chinese-1/first-words/thank-someone/say/thanks-polite
  say: 谢谢您。
  words:
  - w: 谢谢
    read: Xièxie
    means: thank
  - w: 您
    read: nín
    means: you (polite)
  means: Thank you.
  note: To one person, with respect.
- id: chinese-1/first-words/thank-someone/say/thanks-teacher
  say: 谢谢老师。
  words:
  - w: 谢谢
    read: Xièxie
    means: thank
  - w: 老师
    read: lǎoshī
    means: teacher
  means: Thank you, teacher.
- id: chinese-1/first-words/thank-someone/say/welcome
  say: 不客气。
  words:
  - w: 不
    read: Bù
    means: not
  - w: 客气
    read: kèqi
    means: polite
  means: You are welcome.
  note: Said bú kèqi, with a rise on the first syllable.
```

## Why it works

*客气* is “polite”, so *不客气* tells the other person that there is no need to be so polite [src:bbc-real-chinese]. The answer makes the favor small. Light syllables turn up in many everyday words [src:apw-neutral-tone]. You have met one in *你们*, and *谢谢* and *客气* each end with one.

## The rule

Say *谢谢* alone, or put the person after it: *谢谢你。* [src:wheatley-unit-2] Answer with *不客气*. Say a syllable with no mark short and light [src:apw-neutral-tone]. Before a falling tone, *不* is said with a rise, *bú*. It is still written *bù* [src:apw-bu].

## Dialogue

```quarry-dialogue
title: After a lesson
lines:
- who: Anna
  say: 谢谢老师。
  words:
  - w: 谢谢
    read: Xièxie
    means: thank
  - w: 老师
    read: lǎoshī
    means: teacher
  means: Thank you, teacher.
- who: Teacher
  say: 不客气。
  words:
  - w: 不
    read: Bù
    means: not
  - w: 客气
    read: kèqi
    means: polite
  means: You are welcome.
- who: David
  say: 老师，谢谢您。
  words:
  - w: 老师
    read: Lǎoshī
    means: teacher
  - w: 谢谢
    read: xièxie
    means: thank
  - w: 您
    read: nín
    means: you (polite)
  means: Thank you, teacher.
- who: Teacher
  say: 不客气，不客气。
  words:
  - w: 不
    read: Bù
    means: not
  - w: 客气
    read: kèqi
    means: polite
  - w: 不
    read: bù
    means: not
  - w: 客气
    read: kèqi
    means: polite
  means: You are welcome, you are welcome.
```

## Worked example

```quarry-example
id: chinese-1/first-words/thank-someone/example/thank-an-older-neighbor
title: Thank an older neighbor
q: An older neighbor holds the door for you. How do you thank them?
steps:
- do: Begin with *谢谢*.
  because: It is the common word for thanks.
- do: 'Add the person: *您*.'
  because: One older person, with respect, is *您*.
- do: 'Say the second *谢* lightly: *谢谢您。*'
  because: It has no mark, so it is short and has no tone of its own.
a: 谢谢您。
a_words:
- w: 谢谢
  read: Xièxie
  means: thank
- w: 您
  read: nín
  means: you (polite)
```

## The trap

Wrong: *xièxiè*, two strong falls. Right: *xièxie*, one fall and one light touch. This is the mainland pronunciation, the one this course teaches. In Taiwan light syllables are rarer [src:apw-neutral-tone], and there you may hear both syllables fall. You see the same character twice, so you want to give both syllables the same weight. Tap the table once for the word, on the first syllable only.

## Reminders

```quarry-remind
- skill: Say hello
  text: '*你* and *您* are the same two words for “you” as in *你好* and *您好*.'
- skill: Say four short words in four tones
  text: The first *谢* falls like *对*.
```

## Practice

```quarry-practice
- id: chinese-1/first-words/thank-someone/practice/answer-thanks
  kind: pick
  q: Someone says *谢谢* to you. What do you answer?
  options:
  - 你好。
  - 不客气。
  - 谢谢。
  a: 不客气。
  target: true
  why: '*不客气* answers thanks.'
- id: chinese-1/first-words/thank-someone/practice/second-syllable
  kind: pick
  q: How is the second syllable of *谢谢* said?
  options:
  - short and light
  - with a strong fall
  a: short and light
  why: It carries no mark, so it has no tone of its own.
- id: chinese-1/first-words/thank-someone/practice/shoe-or-thanks
  kind: pick
  q: '*xié* is “shoe”. *xiè* is the first syllable of “thank you”. What does the voice do on *xiè*?'
  options:
  - rises
  - falls
  a: falls
  why: The mark that drops from left to right is the mark of the falling tone.
- id: chinese-1/first-words/thank-someone/practice/order-thanks-teacher
  kind: order
  q: 'Put the words in order, the thanks first: Thank you, teacher.'
  tiles:
  - 老师
  - 谢谢
  a: 谢谢老师。
  why: 'The person comes after *谢谢*. You can also call the person first: *老师，谢谢。*'
- id: chinese-1/first-words/thank-someone/practice/type-thanks-polite
  kind: type
  q: Write “Thank you” to one person, with respect. Use *谢谢* and the polite “you”.
  a: 谢谢您。
  read: Xièxie nín
  target: true
  why: '*您* is the polite “you”, and it comes after *谢谢*.'
- id: chinese-1/first-words/thank-someone/practice/hear-welcome
  kind: hear
  q: Write what you hear.
  sentence: chinese-1/first-words/thank-someone/say/welcome
  why: 'Three syllables: a rise, a fall and a light one.'
- id: chinese-1/first-words/thank-someone/practice/say-thanks
  kind: say
  q: 'Say it aloud with *谢谢* and no other word: thank you.'
  sentence: chinese-1/first-words/thank-someone/say/thanks
  why: One fall, then a light syllable.
- id: chinese-1/first-words/thank-someone/practice/say-welcome
  kind: say
  q: 'Say it aloud in three syllables, with *不* and *客气*: you are welcome.'
  sentence: chinese-1/first-words/thank-someone/say/welcome
  why: '*不* rises here, because *客* falls.'
```

## Flash cards

```quarry-flash
- id: chinese-1/first-words/thank-someone/flash/thanks
  q: thank you
  a: 谢谢
  target: a
  read: xièxie
- id: chinese-1/first-words/thank-someone/flash/welcome
  q: you are welcome
  a: 不客气
  target: a
  read: bù kèqi
- id: chinese-1/first-words/thank-someone/flash/not
  q: 不
  a: not
  target: q
  read: bù
- id: chinese-1/first-words/thank-someone/flash/polite
  q: 客气
  a: polite
  target: q
  read: kèqi
```

## Quick checks

```quarry-quick
- id: chinese-1/first-words/thank-someone/quick/neutral
  q: Why does the second syllable of *xièxie* have no mark?
  a: 'It is neutral: light, with no tone of its own.'
  why: A neutral syllable is short and takes its pitch from the syllable before it.
  cite: apw-neutral-tone
- id: chinese-1/first-words/thank-someone/quick/bu-rises
  q: How is *不* said before a falling tone?
  a: With a rise, *bú*.
  why: The spelling stays *bù*.
  cite: apw-bu
```
