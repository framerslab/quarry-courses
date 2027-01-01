---
id: "129fcdb3-8f23-590d-b3b5-11d9e49b4005"
slug: ask-yes-or-no
title: Ask a yes or no question
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: chinese-1/about-you/ask-yes-or-no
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
  - id: apw-neutral-tone
    publisher: AllSet Learning
    title: 'Chinese Pronunciation Wiki: Neutral tone'
    url: https://resources.allsetlearning.com/chinese/pronunciation/Neutral_tone
    accessed: "2027-01-01"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: Neutral tone, the particles at the end of a sentence
  - id: chingram-ma
    publisher: ChinGram, Palacky University Olomouc and partner universities
    title: Final particle 吗
    url: https://chingram.upol.cz/grammar/final-particle-ma-%e5%90%97
    accessed: "2027-01-01"
    license: © ChinGram. Cited for facts, in our own words.
    section: Structure; Reply
  - id: chingram-ma-errors
    publisher: ChinGram, Palacky University Olomouc and partner universities
    title: 'Teacher''s Guide: Final particle 吗'
    url: https://chingram.upol.cz/grammar/final-particle-ma-%e5%90%97/teachers-guidelines-final-particle-%e5%90%97-%e5%97%8e
    accessed: "2027-01-01"
    license: © ChinGram. Cited for facts, in our own words.
    section: 'Common errors, 1.1: questions with a question word'
  - id: chingram-na-errors
    publisher: ChinGram, Palacky University Olomouc and partner universities
    title: 'Teacher''s Guide: Interrogative pronoun 哪'
    url: https://chingram.upol.cz/grammar/interrogative-pronoun-na-%e5%93%aa-which/teachers-guide-%e5%93%aa
    accessed: "2027-01-01"
    license: © ChinGram. Cited for facts, in our own words.
    section: Common errors, syntactic errors
  - id: wheatley-unit-1
    publisher: MIT OpenCourseWare
    title: 'Julian K. Wheatley: Learning Chinese, unit 1'
    url: https://ocw.mit.edu/courses/res-21g-003-learning-chinese-a-foundation-course-in-mandarin-spring-2011/MITRES_21G_003S11_unit01.pdf
    accessed: "2027-01-01"
    license: Creative Commons BY-NC-SA. Cited for facts, in our own words.
    section: "1.4 yes and no questions with their answers, and pronouns left out"
---

# Ask a yes or no question

## In plain words

To ask a question that takes yes or no, add *吗* to the end of a statement. *你是老师。* is “You are a teacher.” *你是老师吗？* is “Are you a teacher?” No other word moves [src:chingram-ma].

To say yes to a question like this one, repeat its verb [src:acg-ma]. Here the verb is *是*, so the answer is *是。* You can also say more. To *你是学生吗？*, “Are you a student?”, a full answer is *是，我是学生。*, “Yes, I am a student.”

*吗* is short and light, like *呢* [src:apw-neutral-tone].

## The pattern

```quarry-pattern
slots:
- name: statement
  say: 你是老师
  read: nǐ shì lǎoshī
  gloss: you are a teacher
- name: question
  say: 吗
  read: ma
  gloss: makes it a question
note: The statement stays whole, and *吗* closes it.
sentence: chinese-1/about-you/ask-yes-or-no/say/are-you-a-teacher
```

## Sentences

```quarry-sentences
- id: chinese-1/about-you/ask-yes-or-no/say/are-you-a-teacher
  say: 你是老师吗？
  words:
  - w: 你
    read: Nǐ
    means: you
  - w: 是
    read: shì
    means: are
  - w: 老师
    read: lǎoshī
    means: teacher
  - w: 吗
    read: ma
    means: (makes a question)
  means: Are you a teacher?
- id: chinese-1/about-you/ask-yes-or-no/say/yes-i-am
  say: 是。
  words:
  - w: 是
    read: Shì
    means: am
  means: Yes, I am.
  note: The verb alone is the answer.
- id: chinese-1/about-you/ask-yes-or-no/say/are-you-a-student
  say: 你是学生吗？
  words:
  - w: 你
    read: Nǐ
    means: you
  - w: 是
    read: shì
    means: are
  - w: 学生
    read: xuésheng
    means: student
  - w: 吗
    read: ma
    means: (makes a question)
  means: Are you a student?
  note: The second half of *学生* is light.
- id: chinese-1/about-you/ask-yes-or-no/say/yes-a-student
  say: 是，我是学生。
  words:
  - w: 是
    read: Shì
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
  means: Yes, I am a student.
  note: The first *是* is the yes.
- id: chinese-1/about-you/ask-yes-or-no/say/are-you-coming
  say: 你明天来吗？
  words:
  - w: 你
    read: Nǐ
    means: you
  - w: 明天
    read: míngtiān
    means: tomorrow
  - w: 来
    read: lái
    means: come
  - w: 吗
    read: ma
    means: (makes a question)
  means: Are you coming tomorrow?
  note: The time stands before the verb.
- id: chinese-1/about-you/ask-yes-or-no/say/yes-i-am-coming
  say: 来。
  words:
  - w: 来
    read: Lái
    means: come
  means: Yes, I am coming.
  note: The verb of this question is *来*, so *来* is the yes.
- id: chinese-1/about-you/ask-yes-or-no/say/right-a-teacher
  say: 对，我是老师。
  words:
  - w: 对
    read: Duì
    means: right
  - w: 我
    read: wǒ
    means: I
  - w: 是
    read: shì
    means: am
  - w: 老师
    read: lǎoshī
    means: teacher
  means: That is right, I am a teacher.
```

## Why it works

English has one “yes” for every question. Chinese has no word that matches it, so the verb does the work [src:wheatley-unit-1]. That is why the yes to *你明天来吗？* is *来*, “come”.

You will also hear *对*, “right”. It says that the other person has it right [src:acg-ma], so it can answer *你是老师吗？*: *对，我是老师。*

## The rule

Say the statement, then *吗* [src:chingram-ma]. The person stays in front of the verb. For a clear yes to questions like those in this lesson, repeat the verb: *是* after *你是学生吗？*, and *来* after *你明天来吗？* [src:acg-ma] Add no *吗* to a question that asks with *什么* or *哪* [src:chingram-ma-errors].

## Dialogue

```quarry-dialogue
title: After the first lesson
lines:
- who: David
  say: 您好，您是老师吗？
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
  - w: 老师
    read: lǎoshī
    means: teacher
  - w: 吗
    read: ma
    means: (makes a question)
  means: Hello, are you the teacher?
- who: Teacher
  say: 是。你是学生吗？
  words:
  - w: 是
    read: Shì
    means: am
  - w: 你
    read: Nǐ
    means: you
  - w: 是
    read: shì
    means: are
  - w: 学生
    read: xuésheng
    means: student
  - w: 吗
    read: ma
    means: (makes a question)
  means: Yes, I am. Are you a student?
- who: David
  say: 是，我叫大卫。
  words:
  - w: 是
    read: Shì
    means: am
  - w: 我
    read: wǒ
    means: I
  - w: 叫
    read: jiào
    means: am called
  - w: 大卫
    read: Dàwèi
    means: David
  means: Yes, my name is David.
- who: Teacher
  say: 大卫，你明天来吗？
  words:
  - w: 大卫
    read: Dàwèi
    means: David
  - w: 你
    read: nǐ
    means: you
  - w: 明天
    read: míngtiān
    means: tomorrow
  - w: 来
    read: lái
    means: come
  - w: 吗
    read: ma
    means: (makes a question)
  means: David, are you coming tomorrow?
- who: David
  say: 来。
  words:
  - w: 来
    read: Lái
    means: come
  means: Yes, I am coming.
- who: Teacher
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

## Worked example

```quarry-example
id: chinese-1/about-you/ask-yes-or-no/example/say-yes-with-the-verb
title: Say yes with the verb
q: 'Your teacher asks: *你明天来吗？* You are coming. How do you say yes in one character?'
steps:
- do: 'Find the verb of the question: *来*, “come”.'
  because: '*明天* says when, and *吗* makes the question.'
- do: Leave *是* aside.
  because: '*是* is the yes to a question that has *是* as its verb, and this one has *来*.'
- do: 'Say the verb back: *来。*'
  because: The repeated verb says that it is so.
a: 来。
a_words:
- w: 来
  read: Lái
  means: come
```

## The trap

Wrong: *你是哪国人吗？* Right: *你是哪国人？* You have learned that *吗* makes a question, so you want to add it to every one. Here *哪* asks already, and *吗* has nothing left to do [src:chingram-na-errors]. To notice it, look for *什么* or *哪* before you add *吗*.

## Reminders

```quarry-remind
- skill: Say where you are from
  text: '*你是美国人。* and *你是美国人吗？* have the same words in the same order, and *吗* is added.'
- skill: Say four short words in four tones
  text: '*对* says that something is so, and here it answers a question.'
```

## Practice

```quarry-practice
- id: chinese-1/about-you/ask-yes-or-no/practice/make-the-question
  kind: pick
  q: '*你是学生。* is “You are a student.” Which line asks “Are you a student?”'
  options:
  - 你是学生吗？
  - 吗你是学生？
  - 是你学生吗？
  a: 你是学生吗？
  target: true
  why: The statement keeps its order, and *吗* comes last.
- id: chinese-1/about-you/ask-yes-or-no/practice/you-are-a-teacher
  kind: pick
  q: 'Someone asks: *你是老师吗？* You are a teacher. What do you answer?'
  options:
  - 是，我是学生。
  - 我叫老师。
  - 是，我是老师。
  a: 是，我是老师。
  target: true
  why: '*是* repeats the verb of the question, and the rest says what is so.'
- id: chinese-1/about-you/ask-yes-or-no/practice/yes-with-the-verb
  kind: pick
  q: 'Your teacher asks: *你明天来吗？* Which answer repeats the verb of the question?'
  options:
  - 是。
  - 来。
  - 对。
  a: 来。
  target: true
  why: The verb is *来*, “come”.
- id: chinese-1/about-you/ask-yes-or-no/practice/which-line-needs-ma
  kind: pick
  q: 'You want to ask three things: what country, what name, and whether the other person is American. Which line takes *吗* at its end, as this lesson teaches?'
  options:
  - 你是哪国人
  - 你是美国人
  - 你叫什么名字
  a: 你是美国人
  target: true
  why: '*哪* and *什么* ask by themselves. *你是美国人* has no question word, so it takes *吗*.'
- id: chinese-1/about-you/ask-yes-or-no/practice/order-are-you-american
  kind: order
  q: 'Put the words in order: Are you American?'
  tiles:
  - 吗
  - 美国人
  - 你
  - 是
  a: 你是美国人吗？
  why: First the statement, *你是美国人*, then *吗*.
- id: chinese-1/about-you/ask-yes-or-no/practice/type-the-question
  kind: type
  q: 'Turn this statement into a question with *吗*: *你是中国人。*'
  a: 你是中国人吗？
  read: Nǐ shì Zhōngguórén ma
  target: true
  why: Nothing moves. *吗* and the question mark are added.
- id: chinese-1/about-you/ask-yes-or-no/practice/type-yes-a-student
  kind: type
  q: 'Someone asks: *你是学生吗？* You are one. Write “Yes, I am a student” in five characters. Use *是* alone for the yes, and begin the rest with *我*.'
  a: 是，我是学生。
  read: Shì, wǒ shì xuésheng
  target: true
  why: The first *是* answers. The second stands in the sentence *我是学生*.
- id: chinese-1/about-you/ask-yes-or-no/practice/hear-are-you-coming
  kind: hear
  q: Write what you hear. It is a question about tomorrow.
  sentence: chinese-1/about-you/ask-yes-or-no/say/are-you-coming
  why: '*吗* is light and closes the question.'
- id: chinese-1/about-you/ask-yes-or-no/practice/say-are-you-a-teacher
  kind: say
  q: 'Say it aloud, beginning with *你*: Are you a teacher?'
  sentence: chinese-1/about-you/ask-yes-or-no/say/are-you-a-teacher
  why: Keep the tone of each word. *吗* is a light touch at the end.
- id: chinese-1/about-you/ask-yes-or-no/practice/say-yes-a-student
  kind: say
  q: 'Say it aloud, with *是* for the yes: Yes, I am a student.'
  sentence: chinese-1/about-you/ask-yes-or-no/say/yes-a-student
  why: '*是* falls both times. Pause after the first one.'
```

## Flash cards

```quarry-flash
- id: chinese-1/about-you/ask-yes-or-no/flash/question-word
  q: 吗
  a: makes a yes or no question
  target: q
  read: ma
- id: chinese-1/about-you/ask-yes-or-no/flash/student
  q: student
  a: 学生
  target: a
  read: xuésheng
- id: chinese-1/about-you/ask-yes-or-no/flash/are-you-a-teacher
  q: Are you a teacher? To one person, with *你*
  a: 你是老师吗？
  target: a
  read: Nǐ shì lǎoshī ma
- id: chinese-1/about-you/ask-yes-or-no/flash/yes-a-student
  q: 是，我是学生。
  a: Yes, I am a student.
  target: q
  read: Shì, wǒ shì xuésheng
- id: chinese-1/about-you/ask-yes-or-no/flash/are-you-coming
  q: 你明天来吗？
  a: Are you coming tomorrow?
  target: q
  read: Nǐ míngtiān lái ma
```

## Quick checks

```quarry-quick
- id: chinese-1/about-you/ask-yes-or-no/quick/place-of-ma
  q: Where does *吗* stand in a question?
  a: At the end.
  why: The statement keeps its order, and *吗* follows it.
  cite: chingram-ma
- id: chinese-1/about-you/ask-yes-or-no/quick/the-clear-yes
  q: Someone asks *你来吗？* or *你是学生吗？* How do you give a clear yes?
  a: Repeat the verb of the question.
  why: '*来* answers the first question, and *是* answers the second.'
  cite: acg-ma
```
