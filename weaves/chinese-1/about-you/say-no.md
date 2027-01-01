---
id: dcde4aac-6049-5414-b015-bbb258277a11
slug: say-no
title: Say no
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: chinese-1/about-you/say-no
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: acg-ma
    publisher: AllSet Learning
    title: 'Chinese Grammar Wiki: Yes-no questions with 吗'
    url: https://resources.allsetlearning.com/chinese/grammar/Yes-no_questions_with_%22ma%22
    accessed: "2027-01-01"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: Basic Usage; How to Answer
  - id: apw-bu
    publisher: AllSet Learning
    title: 'Chinese Pronunciation Wiki: Tone changes for bu'
    url: https://resources.allsetlearning.com/chinese/pronunciation/Tone_changes_for_%22bu%22
    accessed: "2027-01-01"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: Tone Change Rule for 不; Why Tone Changes Are Not Written
  - id: chingram-bu
    publisher: ChinGram, Palacky University Olomouc and partner universities
    title: Negation adverb 不
    url: https://chingram.upol.cz/grammar/the-negation-adverb-bu-%e4%b8%8d-not
    accessed: "2027-01-01"
    license: © ChinGram. Cited for facts, in our own words.
    section: Structure, and Functions 1 and 4; the two pronunciations of 不
  - id: chingram-shi-errors
    publisher: ChinGram, Palacky University Olomouc and partner universities
    title: 'Teacher''s Guide: Verb 是'
    url: https://chingram.upol.cz/grammar/verb-shi-%e6%98%af-to-be/teachers-guide-%e6%98%af
    accessed: "2027-01-01"
    license: © ChinGram. Cited for facts, in our own words.
    section: Common errors, 1 omission, 2 addition, 3 wrong order; errors caused by native transfer
  - id: wheatley-unit-1
    publisher: MIT OpenCourseWare
    title: 'Julian K. Wheatley: Learning Chinese, unit 1'
    url: https://ocw.mit.edu/courses/res-21g-003-learning-chinese-a-foundation-course-in-mandarin-spring-2011/MITRES_21G_003S11_unit01.pdf
    accessed: "2027-01-01"
    license: Creative Commons BY-NC-SA. Cited for facts, in our own words.
    section: "1.4 yes and no questions with their answers, and pronouns left out"
---

# Say no

## In plain words

To say that something is not so, put *不* right before the verb [src:chingram-bu]. *我是老师。* is “I am a teacher.” *我不是老师。* is “I am not a teacher.”

The short answer no is the verb with *不* in front of it [src:acg-ma]. To a question with *是*, it is *不是*. Go on with what is so: *不是，我是学生。* is “No, I am a student.”

You know *不* from *不客气*, and its tone changes here in the same way. *是* falls, so *不是* is written *bù shì* and said *bú shì*, with a rise first [src:apw-bu].

## The pattern

```quarry-pattern
slots:
- name: who
  say: 我
  read: wǒ
  gloss: I
- name: not
  say: 不
  read: bù
  gloss: not
- name: link
  say: 是
  read: shì
  gloss: am
- name: what
  say: 老师
  read: lǎoshī
  gloss: teacher
note: '*不* stands right before the verb.'
sentence: chinese-1/about-you/say-no/say/not-a-teacher
```

## Sentences

```quarry-sentences
- id: chinese-1/about-you/say-no/say/not-a-teacher
  say: 我不是老师。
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
  - w: 老师
    read: lǎoshī
    means: teacher
  means: I am not a teacher.
  note: Say bú shì, with a rise and then a fall.
- id: chinese-1/about-you/say-no/say/no-a-student
  say: 不是，我是学生。
  words:
  - w: 不
    read: Bù
    means: not
  - w: 是
    read: shì
    means: am
  - w: 我
    read: wǒ
    means: I
  - w: 是
    read: shì
    means: am
  - w: 学生
    read: xuésheng
    means: student
  means: No, I am a student.
- id: chinese-1/about-you/say-no/say/not-american-british
  say: 我不是美国人，我是英国人。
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
  - w: 美国人
    read: Měiguórén
    means: American (person)
  - w: 我
    read: wǒ
    means: I
  - w: 是
    read: shì
    means: am
  - w: 英国人
    read: Yīngguórén
    means: British (person)
  means: I am not American, I am British.
- id: chinese-1/about-you/say-no/say/not-david-wang-ming
  say: 我不叫大卫，我叫王明。
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 不
    read: bù
    means: not
  - w: 叫
    read: jiào
    means: am called
  - w: 大卫
    read: Dàwèi
    means: David
  - w: 我
    read: wǒ
    means: I
  - w: 叫
    read: jiào
    means: am called
  - w: 王
    read: Wáng
    means: Wang
  - w: 明
    read: Míng
    means: Ming
  means: My name is not David, it is Wang Ming.
  note: '*叫* falls too, so say bú jiào.'
- id: chinese-1/about-you/say-no/say/not-coming-tomorrow
  say: 我明天不来。
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 明天
    read: míngtiān
    means: tomorrow
  - w: 不
    read: bù
    means: not
  - w: 来
    read: lái
    means: come
  means: I am not coming tomorrow.
  note: '*来* rises, so *不* keeps its fall: bù lái.'
- id: chinese-1/about-you/say-no/say/not-right
  say: 不对。
  words:
  - w: 不
    read: Bù
    means: not
  - w: 对
    read: duì
    means: right
  means: That is not right.
  note: Said bú duì.
```

## Why it works

English has the one word “no” for every question, and in Chinese *不* goes with the verb [src:wheatley-unit-1]. *不* can also open an answer alone. Then the rest of the answer follows it: *不，我是学生。* [src:chingram-bu]

The other word, for *有* and for things that did not happen, comes in a later unit [src:chingram-bu]. With *是*, *叫* and the other verbs of this unit, *不* is the word you need.

## The rule

Put *不* right before the verb to deny what is so now, a habit or a plan [src:chingram-bu]. The verb *有*, *yǒu*, “to have”, takes another word, and so does something that did not happen [src:chingram-bu]. To answer no to *是* or *来*, say *不是* or *不来* [src:acg-ma]. Before a falling tone, say *不* with a rise, *bú* [src:apw-bu]. Before the other three tones it keeps its fall, *bù* [src:chingram-bu]. Pinyin normally writes *bù* in both cases [src:apw-bu].

## Table

```quarry-table
caption: How *不* is said before each tone
head:
- The next word
- Example
- Written
- Said
- Meaning
rows:
- - high
  - 不听
  - '*bù tīng*'
  - '*bù tīng*'
  - not listen
- - rising
  - 不来
  - '*bù lái*'
  - '*bù lái*'
  - not come
- - low
  - 不好
  - '*bù hǎo*'
  - '*bù hǎo*'
  - not good
- - falling
  - 不是
  - '*bù shì*'
  - '*bú shì*'
  - not be
target:
- 1
```

## Dialogue

```quarry-dialogue
title: At the front desk of a language school
lines:
- who: Front desk
  say: 您好，您是李娜吗？
  words:
  - w: 您
    read: Nín
    means: you (polite)
  - w: 好
    read: hǎo
    means: good
  - w: 您
    read: nín
    means: you (polite)
  - w: 是
    read: shì
    means: are
  - w: 李
    read: Lǐ
    means: Li
  - w: 娜
    read: Nà
    means: Na
  - w: 吗
    read: ma
    means: (makes a question)
  means: Hello, are you Li Na?
- who: Anna
  say: 不是，我叫安娜。
  words:
  - w: 不
    read: Bù
    means: not
  - w: 是
    read: shì
    means: am
  - w: 我
    read: wǒ
    means: I
  - w: 叫
    read: jiào
    means: am called
  - w: 安娜
    read: Ānnà
    means: Anna
  means: No, my name is Anna.
- who: Front desk
  say: 安娜，您好。您是学生吗？
  words:
  - w: 安娜
    read: Ānnà
    means: Anna
  - w: 您
    read: nín
    means: you (polite)
  - w: 好
    read: hǎo
    means: good
  - w: 您
    read: Nín
    means: you (polite)
  - w: 是
    read: shì
    means: are
  - w: 学生
    read: xuésheng
    means: student
  - w: 吗
    read: ma
    means: (makes a question)
  means: Hello, Anna. Are you a student?
- who: Anna
  say: 不是，我是老师。
  words:
  - w: 不
    read: Bù
    means: not
  - w: 是
    read: shì
    means: am
  - w: 我
    read: wǒ
    means: I
  - w: 是
    read: shì
    means: am
  - w: 老师
    read: lǎoshī
    means: teacher
  means: No, I am a teacher.
- who: Front desk
  say: 谢谢您，老师。
  words:
  - w: 谢谢
    read: Xièxie
    means: thank
  - w: 您
    read: nín
    means: you (polite)
  - w: 老师
    read: lǎoshī
    means: teacher
  means: Thank you, teacher.
- who: Anna
  say: 不客气。
  words:
  - w: 不
    read: Bù
    means: not
  - w: 客气
    read: kèqi
    means: polite
  means: You are welcome.
```

## Worked example

```quarry-example
id: chinese-1/about-you/say-no/example/put-a-mistake-right
title: Put a mistake right
q: 'At a front desk a man asks David: *您是美国人吗？* David is British. What does he answer?'
steps:
- do: 'Say no with the verb of the question: *不是*.'
  because: The question has *是*, so the no has it too.
- do: Say it *bú shì*, a rise and then a fall.
  because: '*是* falls, so *不* rises before it.'
- do: 'Go on with what is so: *不是，我是英国人。*'
  because: Now the man knows what is right as well.
a: 不是，我是英国人。
a_words:
- w: 不
  read: Bù
  means: not
- w: 是
  read: shì
  means: am
- w: 我
  read: wǒ
  means: I
- w: 是
  read: shì
  means: am
- w: 英国人
  read: Yīngguórén
  means: British (person)
```

## The trap

Wrong: *我是不老师。* Right: *我不是老师。* In English “not” comes after “am”, and that order puts *不* in the wrong place. To say what you are not, the order is *不是* [src:chingram-shi-errors]. To notice it, say *不是* as one block, *bú shì*.

## Reminders

```quarry-remind
- skill: Ask a yes or no question
  text: The yes repeats the verb, *是*. The no puts *不* in front of it, *不是*.
- skill: Say thank you and answer thanks
  text: '*不* rises before a falling tone, as in *不客气*.'
```

## Practice

```quarry-practice
- id: chinese-1/about-you/say-no/practice/not-a-student
  kind: pick
  q: Which sentence says “I am not a student”?
  options:
  - 我是不学生。
  - 不我是学生。
  - 我不是学生。
  a: 我不是学生。
  target: true
  why: '*不* stands right before the verb *是*.'
- id: chinese-1/about-you/say-no/practice/you-are-british
  kind: pick
  q: 'Someone asks: *你是美国人吗？* You are British. What do you answer?'
  options:
  - 不是，我是英国人。
  - 是，我是英国人。
  - 不来。
  a: 不是，我是英国人。
  target: true
  why: '*不是* says no to a question with *是*, and the rest puts the mistake right.'
- id: chinese-1/about-you/say-no/practice/how-bu-is-said
  kind: pick
  q: How is *不* said in *不是*?
  options:
  - with a fall, *bù*
  - with a rise, *bú*
  a: with a rise, *bú*
  why: '*是* falls, so *不* rises before it. The spelling stays *bù*.'
- id: chinese-1/about-you/say-no/practice/bu-keeps-its-fall
  kind: pick
  q: In which of these does *不* keep its own falling tone?
  options:
  - 不是
  - 不来
  - 不对
  a: 不来
  target: true
  why: '*来* rises. *是* and *对* fall, and *不* rises before them.'
- id: chinese-1/about-you/say-no/practice/order-not-american
  kind: order
  q: 'Put the words in order: I am not American.'
  tiles:
  - 美国人
  - 是
  - 我
  - 不
  a: 我不是美国人。
  why: The person, *不*, the verb, and the rest.
- id: chinese-1/about-you/say-no/practice/type-not-a-teacher
  kind: type
  q: 'Add *不* to this sentence, and change nothing else, so that it says the opposite: *我是老师。*'
  a: 我不是老师。
  read: Wǒ bù shì lǎoshī
  target: true
  why: '*不* goes between *我* and *是*.'
- id: chinese-1/about-you/say-no/practice/type-not-coming
  kind: type
  q: 'Your teacher asks: *你明天来吗？* You are not coming. Write the short no in two characters, *不* and the verb of the question.'
  a: 不来。
  read: Bù lái
  target: true
  why: The verb is *来*, so the no is *不来*.
- id: chinese-1/about-you/say-no/practice/hear-not-american
  kind: hear
  q: Write what you hear. It is one sentence with a comma.
  sentence: chinese-1/about-you/say-no/say/not-american-british
  why: '*不* rises before *是*, and it is the same word *不*.'
- id: chinese-1/about-you/say-no/practice/say-not-a-teacher
  kind: say
  q: 'Say it aloud, beginning with *我*: I am not a teacher.'
  sentence: chinese-1/about-you/say-no/say/not-a-teacher
  why: Say *bú shì*, a rise and then a fall.
- id: chinese-1/about-you/say-no/practice/say-no-a-student
  kind: say
  q: 'Say it aloud, with *不是* for the no: No, I am a student.'
  sentence: chinese-1/about-you/say-no/say/no-a-student
  why: Pause after *不是*, then give the fact.
```

## Flash cards

```quarry-flash
- id: chinese-1/about-you/say-no/flash/not
  q: not
  a: 不
  target: a
  read: bù
- id: chinese-1/about-you/say-no/flash/not-a-teacher
  q: I am not a teacher.
  a: 我不是老师。
  target: a
  read: Wǒ bù shì lǎoshī
- id: chinese-1/about-you/say-no/flash/no-a-student
  q: 不是，我是学生。
  a: No, I am a student.
  target: q
  read: Bù shì, wǒ shì xuésheng
- id: chinese-1/about-you/say-no/flash/not-right
  q: 不对。
  a: That is not right.
  target: q
  read: Bù duì
- id: chinese-1/about-you/say-no/flash/not-coming
  q: 我明天不来。
  a: I am not coming tomorrow.
  target: q
  read: Wǒ míngtiān bù lái
```

## Quick checks

```quarry-quick
- id: chinese-1/about-you/say-no/quick/bu-in-writing
  q: '*不是* is said with a rise first. Does pinyin normally show that change?'
  a: No, it keeps *bù shì*.
  why: The writing keeps the word's own tone, and the speaker makes the change.
  cite: apw-bu
- id: chinese-1/about-you/say-no/quick/where-bu-stands
  q: Which word does *不* stand right before in *我不是老师*?
  a: The verb, *是*.
  why: '*不* goes in front of the word it denies.'
  cite: chingram-bu
```
