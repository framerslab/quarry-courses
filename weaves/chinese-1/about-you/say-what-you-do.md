---
id: "75b7535f-1aa7-535d-adde-60cf1ce8de19"
slug: say-what-you-do
title: Say what you do
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: chinese-1/about-you/say-what-you-do
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: acg-question-words
    publisher: AllSet Learning
    title: 'Chinese Grammar Wiki: Placement of question words'
    url: https://resources.allsetlearning.com/chinese/grammar/Placement_of_question_words
    accessed: "2027-01-01"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: Rules; Expressing What with 什么
  - id: acg-shi
    publisher: AllSet Learning
    title: 'Chinese Grammar Wiki: Connecting nouns with 是'
    url: https://resources.allsetlearning.com/chinese/grammar/Connecting_nouns_with_%22shi%22
    accessed: "2027-01-01"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: Basic Usage; Other Uses of 是
  - id: apw-four-tones
    publisher: AllSet Learning
    title: 'Chinese Pronunciation Wiki: Four tones'
    url: https://resources.allsetlearning.com/chinese/pronunciation/Four_tones
    accessed: "2027-01-01"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: First Tone to Fourth Tone, and Updated Tone Diagram
  - id: apw-zh-ch-sh
    publisher: AllSet Learning
    title: 'Chinese Pronunciation Wiki: The ch, sh and zh sounds'
    url: https://resources.allsetlearning.com/chinese/pronunciation/The_%22ch%22_%22sh%22_and_%22zh%22_sounds
    accessed: "2027-01-01"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: Pinyin's ch, sh, and zh Sounds
  - id: chingram-shi-errors
    publisher: ChinGram, Palacky University Olomouc and partner universities
    title: 'Teacher''s Guide: Verb 是'
    url: https://chingram.upol.cz/grammar/verb-shi-%e6%98%af-to-be/teachers-guide-%e6%98%af
    accessed: "2027-01-01"
    license: © ChinGram. Cited for facts, in our own words.
    section: Common errors, 1 omission, 2 addition, 3 wrong order; errors caused by native transfer
  - id: msu-family
    publisher: Michigan State University Libraries
    title: 'Wenying Zhou: Elementary Chinese I, Lesson 2 Dialogue 2: Talking About Family Members'
    url: https://openbooks.lib.msu.edu/chs101/chapter/lesson-3b-talking-about-a-family-photo/
    accessed: "2027-01-01"
    license: CC BY-NC 4.0, Wenying Zhou. Cited for facts, in our own words.
    section: Grammar Notes, 做什么工作
---

# Say what you do

## In plain words

To say what you do for a living, say *我是* and the word for your work. *我是医生。* means “I am a doctor.” The sentence needs no word for “a” [src:acg-shi].

To ask, say *你做什么工作？* *做* is “do” and *工作* is “work”, so the question is “you do what work” [src:msu-family].

The *sh* of *yīshēng* and the *ch* of *gōngchéngshī* are close to the English sounds. Hold the tongue a little further back [src:apw-zh-ch-sh]. Both syllables of *yīshēng* have the first tone, high and level [src:apw-four-tones].

## The pattern

```quarry-pattern
slots:
- name: who
  say: 你
  read: nǐ
  gloss: you
- name: do
  say: 做
  read: zuò
  gloss: do
- name: what
  say: 什么
  read: shénme
  gloss: what
- name: work
  say: 工作
  read: gōngzuò
  gloss: work
note: The question asks with *做*, “do”. The answers in this lesson have *是*.
sentence: chinese-1/about-you/say-what-you-do/say/what-work
```

## Sentences

```quarry-sentences
- id: chinese-1/about-you/say-what-you-do/say/i-am-a-doctor
  say: 我是医生。
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 是
    read: shì
    means: am
  - w: 医生
    read: yīshēng
    means: doctor
  means: I am a doctor.
- id: chinese-1/about-you/say-what-you-do/say/what-work
  say: 你做什么工作？
  words:
  - w: 你
    read: Nǐ
    means: you
  - w: 做
    read: zuò
    means: do
  - w: 什么
    read: shénme
    means: what
  - w: 工作
    read: gōngzuò
    means: work
  means: What work do you do?
- id: chinese-1/about-you/say-what-you-do/say/not-a-nurse
  say: 我不是护士，我是医生。
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 不
    read: bù
    means: not
  - w: 是
    read: shì
    means: am
  - w: 护士
    read: hùshi
    means: nurse
  - w: 我
    read: wǒ
    means: I
  - w: 是
    read: shì
    means: am
  - w: 医生
    read: yīshēng
    means: doctor
  means: I am not a nurse, I am a doctor.
- id: chinese-1/about-you/say-what-you-do/say/an-engineer-and-you
  say: 我是工程师。你呢？
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 是
    read: shì
    means: am
  - w: 工程师
    read: gōngchéngshī
    means: engineer
  - w: 你
    read: Nǐ
    means: you
  - w: 呢
    read: ne
    means: and what about
  means: I am an engineer. And you?
- id: chinese-1/about-you/say-what-you-do/say/wang-ming-is-a-driver
  say: 王明是司机。
  words:
  - w: 王
    read: Wáng
    means: Wang
  - w: 明
    read: Míng
    means: Ming
  - w: 是
    read: shì
    means: is
  - w: 司机
    read: sījī
    means: driver
  means: Wang Ming is a driver.
  note: A driver by trade, such as a bus driver.
- id: chinese-1/about-you/say-what-you-do/say/what-work-polite
  say: 您做什么工作？
  words:
  - w: 您
    read: Nín
    means: you (polite)
  - w: 做
    read: zuò
    means: do
  - w: 什么
    read: shénme
    means: what
  - w: 工作
    read: gōngzuò
    means: work
  means: What work do you do?
  note: To one person, with respect.
```

## Why it works

You have met the same order before. *什么名字* is “what name”, and *什么工作* is “what work”. The question words stay where the thing they ask about belongs, so nothing moves to the front [src:acg-question-words].

*师* closes four of the words in the table: *老师*, *工程师*, *厨师* and *律师*. The others do without it, so learn each one as a whole word.

## The rule

Ask with *做*, “do”: *你做什么工作？* Answer with *是* and the word for the work [src:msu-family]. Put no word for “a” or “an” in between. *什么* stands right before the noun it asks about [src:acg-question-words].

## Table

```quarry-table
caption: Some kinds of work, and the word for a student
head:
- In English
- In Chinese
rows:
- - teacher
  - 老师
- - doctor
  - 医生
- - nurse
  - 护士
- - engineer
  - 工程师
- - driver
  - 司机
- - cook
  - 厨师
- - lawyer
  - 律师
- - student
  - 学生
target:
- 1
```

## Dialogue

```quarry-dialogue
title: Two people on the way to class
lines:
- who: Li Na
  say: 大卫，你做什么工作？
  words:
  - w: 大卫
    read: Dàwèi
    means: David
  - w: 你
    read: nǐ
    means: you
  - w: 做
    read: zuò
    means: do
  - w: 什么
    read: shénme
    means: what
  - w: 工作
    read: gōngzuò
    means: work
  means: David, what work do you do?
- who: David
  say: 我是工程师。你呢？
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 是
    read: shì
    means: am
  - w: 工程师
    read: gōngchéngshī
    means: engineer
  - w: 你
    read: Nǐ
    means: you
  - w: 呢
    read: ne
    means: and what about
  means: I am an engineer. And you?
- who: Li Na
  say: 我是医生。
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 是
    read: shì
    means: am
  - w: 医生
    read: yīshēng
    means: doctor
  means: I am a doctor.
- who: David
  say: 王明是医生吗？
  words:
  - w: 王
    read: Wáng
    means: Wang
  - w: 明
    read: Míng
    means: Ming
  - w: 是
    read: shì
    means: is
  - w: 医生
    read: yīshēng
    means: doctor
  - w: 吗
    read: ma
    means: (makes a question)
  means: Is Wang Ming a doctor?
- who: Li Na
  say: 不是，王明是司机。
  words:
  - w: 不
    read: Bù
    means: not
  - w: 是
    read: shì
    means: is
  - w: 王
    read: Wáng
    means: Wang
  - w: 明
    read: Míng
    means: Ming
  - w: 是
    read: shì
    means: is
  - w: 司机
    read: sījī
    means: driver
  means: No, Wang Ming is a driver.
- who: David
  say: 安娜呢？
  words:
  - w: 安娜
    read: Ānnà
    means: Anna
  - w: 呢
    read: ne
    means: and what about
  means: And Anna?
- who: Li Na
  say: 安娜是老师。
  words:
  - w: 安娜
    read: Ānnà
    means: Anna
  - w: 是
    read: shì
    means: is
  - w: 老师
    read: lǎoshī
    means: teacher
  means: Anna is a teacher.
```

## Worked example

```quarry-example
id: chinese-1/about-you/say-what-you-do/example/ask-an-older-neighbor
title: Ask an older neighbor about work
q: You talk with an older neighbor and call her *您*. How do you ask what work she does?
steps:
- do: Begin with *您*.
  because: It is the polite “you” for one person, and the question is about her.
- do: 'Add the verb: *做*, “do”.'
  because: The verb follows the person.
- do: 'Put *什么* before *工作*: *您做什么工作？*'
  because: '*什么* stands right before the noun it asks about.'
a: 您做什么工作？
a_words:
- w: 您
  read: Nín
  means: you (polite)
- w: 做
  read: zuò
  means: do
- w: 什么
  read: shénme
  means: what
- w: 工作
  read: gōngzuò
  means: work
```

## The trap

Wrong: *我医生。* Right: *我是医生。* In *我叫安娜* there is no word for “is”, so you may want to leave *是* out here as well. *叫* is a verb. *医生* is a noun, and *是* has to link it to *我* [src:chingram-shi-errors]. To notice it, look between *我* and the word for your work: *是* stands there.

## Reminders

```quarry-remind
- skill: Say where you are from
  text: '*我是医生* has the same *是* as *我是美国人*, and nothing for “a”.'
- skill: Say no
  text: '*不* stands before *是* here too: *我不是护士*.'
```

## Practice

```quarry-practice
- id: chinese-1/about-you/say-what-you-do/practice/which-is-engineer
  kind: pick
  q: Which word means “engineer”?
  options:
  - 医生
  - 工程师
  - 司机
  a: 工程师
  target: true
  why: '*医生* is a doctor, and *司机* is a driver.'
- id: chinese-1/about-you/say-what-you-do/practice/answer-about-work
  kind: pick
  q: 'Someone asks: *你做什么工作？* Which answer fits?'
  options:
  - 我叫李娜。
  - 我是中国人。
  - 我是护士。
  a: 我是护士。
  target: true
  why: The question asks for your work. The other two give a name and a country.
- id: chinese-1/about-you/say-what-you-do/practice/i-am-a-driver
  kind: pick
  q: Which sentence says “I am a driver”?
  options:
  - 我是司机。
  - 我司机。
  - 我叫司机。
  a: 我是司机。
  target: true
  why: '*是* links *我* and *司机*. With *叫* the sentence would say that you are calling a driver.'
- id: chinese-1/about-you/say-what-you-do/practice/tone-of-shi
  kind: pick
  q: '*老师* ends in *shī*, and *是* is *shì*. What does the voice do on *shī*?'
  options:
  - falls
  - stays high and level
  a: stays high and level
  why: The flat line over the vowel is the mark of the first tone.
- id: chinese-1/about-you/say-what-you-do/practice/order-what-work
  kind: order
  q: 'Put the words in order, *你* first: What work do you do?'
  tiles:
  - 工作
  - 你
  - 什么
  - 做
  a: 你做什么工作？
  why: The person, the verb, then *什么工作*.
- id: chinese-1/about-you/say-what-you-do/practice/type-i-am-a-doctor
  kind: type
  q: 'You are a doctor, and someone asks: *你做什么工作？* Answer in four characters, with *我是* and this lesson''s word for “doctor”.'
  a: 我是医生。
  read: Wǒ shì yīshēng
  target: true
  why: '*我是* and the work, with nothing for “a”.'
- id: chinese-1/about-you/say-what-you-do/practice/type-what-work-polite
  kind: type
  q: Ask one person, with respect, what work they do. Write six characters, with *做* for “do” and *什么* for “what”, and end with *工作*.
  a: 您做什么工作？
  read: Nín zuò shénme gōngzuò
  target: true
  why: '*您* is the polite “you”. The rest stays the same.'
- id: chinese-1/about-you/say-what-you-do/practice/hear-wang-ming
  kind: hear
  q: Write what you hear. It is about a man named *王明*.
  sentence: chinese-1/about-you/say-what-you-do/say/wang-ming-is-a-driver
  why: After the two rises of the name, *是* falls. *司机* is high and level twice.
- id: chinese-1/about-you/say-what-you-do/practice/say-what-work
  kind: say
  q: 'Say it aloud, beginning with *你*: What work do you do?'
  sentence: chinese-1/about-you/say-what-you-do/say/what-work
  why: '*做* falls. *么* is light.'
- id: chinese-1/about-you/say-what-you-do/practice/say-an-engineer
  kind: say
  q: 'Say it aloud, with *你呢*: I am an engineer. And you? Then say it again with your own work.'
  sentence: chinese-1/about-you/say-what-you-do/say/an-engineer-and-you
  why: In *工程师* the voice is high, rises, and is high again.
```

## Flash cards

```quarry-flash
- id: chinese-1/about-you/say-what-you-do/flash/work
  q: work, job
  a: 工作
  target: a
  read: gōngzuò
- id: chinese-1/about-you/say-what-you-do/flash/doctor
  q: 医生
  a: doctor
  target: q
  read: yīshēng
- id: chinese-1/about-you/say-what-you-do/flash/nurse
  q: 护士
  a: nurse
  target: q
  read: hùshi
- id: chinese-1/about-you/say-what-you-do/flash/engineer
  q: engineer
  a: 工程师
  target: a
  read: gōngchéngshī
- id: chinese-1/about-you/say-what-you-do/flash/driver
  q: 司机
  a: driver
  target: q
  read: sījī
- id: chinese-1/about-you/say-what-you-do/flash/what-work
  q: What work do you do? To one person, with *你*
  a: 你做什么工作？
  target: a
  read: Nǐ zuò shénme gōngzuò
```

## Quick checks

```quarry-quick
- id: chinese-1/about-you/say-what-you-do/quick/do-and-be
  q: '*你做什么工作？* asks with *做*. Which verb does the answer *我是医生* have?'
  a: '*是*.'
  why: 'You do work, and you are a doctor: Chinese uses the two verbs as English does here.'
  cite: msu-family
- id: chinese-1/about-you/say-what-you-do/quick/no-a
  q: '*我是学生* means “I am a student.” Which of its words means “a”?'
  a: None.
  why: The noun follows *是* directly.
  cite: acg-shi
```
