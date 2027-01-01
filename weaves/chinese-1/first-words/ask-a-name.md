---
id: "94a1ada6-980d-56dc-8516-37ec075f3b4f"
slug: ask-a-name
title: Ask someone's name
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: chinese-1/first-words/ask-a-name
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: acg-ne
    publisher: AllSet Learning
    title: 'Chinese Grammar Wiki: Questions with 呢'
    url: https://resources.allsetlearning.com/chinese/grammar/Questions_with_%22ne%22
    accessed: "2026-12-31"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: General Questions with 呢
  - id: acg-question-words
    publisher: AllSet Learning
    title: 'Chinese Grammar Wiki: Placement of question words'
    url: https://resources.allsetlearning.com/chinese/grammar/Placement_of_question_words
    accessed: "2026-12-31"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: Placement of question words, the whole page
  - id: acg-xing
    publisher: AllSet Learning
    title: 'Chinese Grammar Wiki: Using the verb 姓'
    url: https://resources.allsetlearning.com/chinese/grammar/Using_the_verb_%22xing%22
    accessed: "2026-12-31"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: Asking Someone's Surname
  - id: apw-neutral-tone
    publisher: AllSet Learning
    title: 'Chinese Pronunciation Wiki: Neutral tone'
    url: https://resources.allsetlearning.com/chinese/pronunciation/Neutral_tone
    accessed: "2026-12-31"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: Neutral tone, the introduction and examples
  - id: chingram-shenme
    publisher: ChinGram, Palacky University Olomouc and partner universities
    title: 'Teacher''s Guide: Interrogative pronoun 什么'
    url: https://chingram.upol.cz/grammar/interrogative-pronoun-shenme-%e4%bb%80%e4%b9%88-%e4%bb%80%e9%ba%bc-what-something-anything-any-every/teachers-guide-%e4%bb%80%e4%b9%88-%e4%bb%80%e9%ba%bc
    accessed: "2026-12-31"
    license: © ChinGram. Cited for facts, in our own words.
    section: Common errors, 1
  - id: hacking-chinese-tones
    publisher: Hacking Chinese
    title: 'Olle Linge: Chinese tones explained, the four Mandarin tones'
    url: https://www.hackingchinese.com/the-hacking-chinese-guide-to-mandarin-tones/
    accessed: "2026-12-31"
    license: © Hacking Chinese. Cited for facts, in our own words.
    section: What are tones; Mixing up tones and intonation
---

# Ask someone's name

## In plain words

To ask a name, say *你叫什么名字？* It means “What is your name?”, and word by word it is “you are called what name”.

*什么* is “what” and *名字* is “name”. They stand where the answer will stand [src:acg-question-words]: *你叫什么名字？* and *我叫安娜。* have the same order.

To send the question back, say *你呢？*, “And you?” [src:acg-ne] The word *呢* is short and light [src:apw-neutral-tone].

## The pattern

```quarry-pattern
slots:
- name: who
  say: 你
  read: nǐ
  gloss: you
- name: are called
  say: 叫
  read: jiào
  gloss: are called
- name: what
  say: 什么
  read: shénme
  gloss: what
- name: name
  say: 名字
  read: míngzi
  gloss: name
note: The question keeps the order of the answer.
sentence: chinese-1/first-words/ask-a-name/say/what-is-your-name
```

## Sentences

```quarry-sentences
- id: chinese-1/first-words/ask-a-name/say/what-are-you-called
  say: 你叫什么？
  words:
  - w: 你
    read: Nǐ
    means: you
  - w: 叫
    read: jiào
    means: are called
  - w: 什么
    read: shénme
    means: what
  means: What are you called?
  note: The short form of the whole question.
- id: chinese-1/first-words/ask-a-name/say/what-is-your-name
  say: 你叫什么名字？
  words:
  - w: 你
    read: Nǐ
    means: you
  - w: 叫
    read: jiào
    means: are called
  - w: 什么
    read: shénme
    means: what
  - w: 名字
    read: míngzi
    means: name
  means: What is your name?
- id: chinese-1/first-words/ask-a-name/say/and-you
  say: 我叫大卫。你呢？
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 叫
    read: jiào
    means: am called
  - w: 大卫
    read: Dàwèi
    means: David
  - w: 你
    read: Nǐ
    means: you
  - w: 呢
    read: ne
    means: and what about
  means: My name is David. And you?
- id: chinese-1/first-words/ask-a-name/say/and-you-polite
  say: 我叫李娜。您呢？
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 叫
    read: jiào
    means: am called
  - w: 李
    read: Lǐ
    means: Li
  - w: 娜
    read: Nà
    means: Na
  - w: 您
    read: Nín
    means: you (polite)
  - w: 呢
    read: ne
    means: and what about
  means: My name is Li Na. And you?
  note: To one person, with respect.
- id: chinese-1/first-words/ask-a-name/say/hello-what-is-your-name
  say: 你好，你叫什么名字？
  words:
  - w: 你
    read: Nǐ
    means: you
  - w: 好
    read: hǎo
    means: good
  - w: 你
    read: nǐ
    means: you
  - w: 叫
    read: jiào
    means: are called
  - w: 什么
    read: shénme
    means: what
  - w: 名字
    read: míngzi
    means: name
  means: Hello, what is your name?
  note: Pause after *你好*. Then *好* stays low.
```

## Why it works

English puts “what” first and moves “is” in front of “your name”. Chinese leaves the sentence as it is and puts a question word in the gap [src:acg-question-words]. So when you can answer a question, you can also ask it. When you need to be polite, a set question asks for the family name [src:acg-xing], and unit 2 teaches it.

## The rule

Put the question words, *什么名字*, where the name will stand [src:acg-question-words]. The other words keep their places. To return a question, say the person and *呢* [src:acg-ne]. Keep the tone of each word when you ask: another tone can make another word [src:hacking-chinese-tones].

## Dialogue

```quarry-dialogue
title: Before the lesson begins
lines:
- who: Anna
  say: 你好。
  words:
  - w: 你
    read: Nǐ
    means: you
  - w: 好
    read: hǎo
    means: good
  means: Hello.
- who: Wang Ming
  say: 你好，你叫什么名字？
  words:
  - w: 你
    read: Nǐ
    means: you
  - w: 好
    read: hǎo
    means: good
  - w: 你
    read: nǐ
    means: you
  - w: 叫
    read: jiào
    means: are called
  - w: 什么
    read: shénme
    means: what
  - w: 名字
    read: míngzi
    means: name
  means: Hello, what is your name?
- who: Anna
  say: 我叫安娜。你呢？
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 叫
    read: jiào
    means: am called
  - w: 安娜
    read: Ānnà
    means: Anna
  - w: 你
    read: Nǐ
    means: you
  - w: 呢
    read: ne
    means: and what about
  means: My name is Anna. And you?
- who: Wang Ming
  say: 我叫王明。
  words:
  - w: 我
    read: Wǒ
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
  means: My name is Wang Ming.
- who: Teacher
  say: 你们好。
  words:
  - w: 你们
    read: Nǐmen
    means: you (several people)
  - w: 好
    read: hǎo
    means: good
  means: Hello, everyone.
- who: Anna
  say: 老师好。
  words:
  - w: 老师
    read: Lǎoshī
    means: teacher
  - w: 好
    read: hǎo
    means: good
  means: Hello, teacher.
```

## Worked example

```quarry-example
id: chinese-1/first-words/ask-a-name/example/turn-an-answer-into-a-question
title: Turn an answer into a question
q: You know how to say *我叫安娜。* How do you ask another person's name?
steps:
- do: Change *我* to *你*.
  because: The question is about the other person.
- do: Keep *叫* where it is.
  because: The verb does not move and does not change.
- do: Take the name out and put *什么名字* in its place.
  because: The question words fill the gap where the answer will be.
- do: 'Close with the question mark: *你叫什么名字？*'
  because: In writing, a question ends with *？*.
a: 你叫什么名字？
a_words:
- w: 你
  read: Nǐ
  means: you
- w: 叫
  read: jiào
  means: are called
- w: 什么
  read: shénme
  means: what
- w: 名字
  read: míngzi
  means: name
```

## The trap

Wrong: *什么名字你叫？* Right: *你叫什么名字？* English starts with “what”, and learners carry that order over [src:chingram-shenme]. To notice it, look at the first word: this question starts with the person, *你*.

## Reminders

```quarry-remind
- skill: Say your name
  text: 'The answer is the sentence you know: *我叫* and the name.'
- skill: Say thank you and answer thanks
  text: '*呢* has no mark and is light, like the end of *谢谢*.'
```

## Practice

```quarry-practice
- id: chinese-1/first-words/ask-a-name/practice/answer-the-question
  kind: pick
  q: 'Someone asks you: *你叫什么名字？* Which answer fits?'
  options:
  - 不客气。
  - 我叫安娜。
  - 明天见。
  a: 我叫安娜。
  target: true
  why: The question asks for a name.
- id: chinese-1/first-words/ask-a-name/practice/send-it-back
  kind: pick
  q: You have said your name. How do you ask for the other person's in two characters?
  options:
  - 你好。
  - 你呢？
  - 再见。
  a: 你呢？
  target: true
  why: '*呢* sends the same question to the person you name.'
- id: chinese-1/first-words/ask-a-name/practice/name-or-life
  kind: pick
  q: '*míng* is in the word for “name”, and *mìng* is “life”. What does the voice do on *míng*?'
  options:
  - rises
  - falls
  a: rises
  why: The mark climbs from left to right.
- id: chinese-1/first-words/ask-a-name/practice/order-question
  kind: order
  q: 'Put the words in order, *你* first and *名字* last: What is your name?'
  tiles:
  - 名字
  - 你
  - 什么
  - 叫
  a: 你叫什么名字？
  why: 'The order is the order of the answer: who, *叫*, name.'
- id: chinese-1/first-words/ask-a-name/practice/order-and-you
  kind: order
  q: 'Put the words in order: My name is David. And you?'
  tiles:
  - 呢
  - 大卫
  - 你
  - 叫
  - 我
  a: 我叫大卫。你呢？
  why: First your answer, then the person and *呢*.
- id: chinese-1/first-words/ask-a-name/practice/type-question
  kind: type
  q: Write “What is your name?” in six characters. Begin with *你* or *您*, use *叫* and *什么*, and end with *名字*.
  a: 你叫什么名字？
  read: Nǐ jiào shénme míngzi
  target: true
  accept:
  - a: 您叫什么名字？
    read: Nín jiào shénme míngzi
  why: '*什么名字* stands where the name will stand.'
- id: chinese-1/first-words/ask-a-name/practice/hear-and-you
  kind: hear
  q: Write what you hear.
  sentence: chinese-1/first-words/ask-a-name/say/and-you
  why: Two sentences. The last word is light.
- id: chinese-1/first-words/ask-a-name/practice/say-question
  kind: say
  q: 'Say it aloud, beginning with *你* and ending with *名字*: What is your name?'
  sentence: chinese-1/first-words/ask-a-name/say/what-is-your-name
  why: Keep each tone as it is. *么* and *字* are light.
- id: chinese-1/first-words/ask-a-name/practice/say-and-you-polite
  kind: say
  q: 'Say it aloud with *我叫* and *您*: My name is Li Na. And you?'
  sentence: chinese-1/first-words/ask-a-name/say/and-you-polite
  why: '*您* rises, and *呢* is a light touch after it.'
```

## Flash cards

```quarry-flash
- id: chinese-1/first-words/ask-a-name/flash/what
  q: what
  a: 什么
  target: a
  read: shénme
- id: chinese-1/first-words/ask-a-name/flash/name
  q: name
  a: 名字
  target: a
  read: míngzi
- id: chinese-1/first-words/ask-a-name/flash/what-is-your-name
  q: What is your name?
  a: 你叫什么名字？
  target: a
  read: Nǐ jiào shénme míngzi
- id: chinese-1/first-words/ask-a-name/flash/and-you
  q: 你呢？
  a: And you?
  target: q
  read: Nǐ ne
```

## Quick checks

```quarry-quick
- id: chinese-1/first-words/ask-a-name/quick/where-what
  q: Where do the question words, *什么名字*, stand?
  a: Where the answer will stand.
  why: In a question like this one, the question words keep the place of the answer.
  cite: acg-question-words
- id: chinese-1/first-words/ask-a-name/quick/ne
  q: What does *你呢？* do?
  a: It sends the question back.
  why: The person and *呢* ask “and what about you?”.
  cite: acg-ne
```
