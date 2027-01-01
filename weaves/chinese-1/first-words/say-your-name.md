---
id: ec136d35-f487-5852-a37e-8a5aa5fb2da7
slug: say-your-name
title: Say your name
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: chinese-1/first-words/say-your-name
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: acg-jiao
    publisher: AllSet Learning
    title: 'Chinese Grammar Wiki: Using the verb 叫'
    url: https://resources.allsetlearning.com/chinese/grammar/Using_the_verb_%22jiao%22
    accessed: "2026-12-31"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: The verb 叫, structure and examples
  - id: apw-four-tones
    publisher: AllSet Learning
    title: 'Chinese Pronunciation Wiki: Four tones'
    url: https://resources.allsetlearning.com/chinese/pronunciation/Four_tones
    accessed: "2026-12-31"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: First Tone to Fourth Tone, and Updated Tone Diagram
  - id: cli-names
    publisher: Chinese Language Institute
    title: How Do I Say My Name in Chinese?
    url: https://studycli.org/learn-chinese/my-name-in-chinese/
    accessed: "2026-12-31"
    license: © Chinese Language Institute. Cited for facts, in our own words.
    section: Chinese transliterations of English names, and the two tables of names
  - id: hacking-chinese-third-tone
    publisher: Hacking Chinese
    title: 'Olle Linge: Learning the third tone in Mandarin Chinese'
    url: https://www.hackingchinese.com/learning-the-third-tone-mandarin-chinese/
    accessed: "2026-12-31"
    license: © Hacking Chinese. Cited for facts, in our own words.
    section: Basic facts; The third tone is an essentially low tone; Does it matter?
  - id: wikibooks-lesson-1
    publisher: Wikibooks
    title: Chinese (Mandarin), Lesson 1
    url: https://en.wikibooks.org/wiki/Chinese_(Mandarin)/Lesson_1
    accessed: "2026-12-31"
    license: CC BY-SA 4.0. Cited for facts, in our own words.
    section: Grammar, Basic Sentences
---

# Say your name

## In plain words

To say your name, say *我叫* and then the name. *我叫安娜。* means “My name is Anna.”

*我* is “I”, and *叫* is a verb, “to be called”. The name follows it directly, with no word for “is” [src:acg-jiao].

You do not need a Chinese name: *我叫* works with the name you have [src:acg-jiao]. In this course Anna is written *安娜* and David is written *大卫*.

## The pattern

```quarry-pattern
slots:
- name: who
  say: 我
  read: wǒ
  gloss: I
- name: am called
  say: 叫
  read: jiào
  gloss: am called
- name: name
  say: 安娜
  read: Ānnà
  gloss: Anna
note: Three parts, always in this order.
sentence: chinese-1/first-words/say-your-name/say/i-am-anna
```

## Sentences

```quarry-sentences
- id: chinese-1/first-words/say-your-name/say/i-am-anna
  say: 我叫安娜。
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
  means: My name is Anna.
- id: chinese-1/first-words/say-your-name/say/i-am-david
  say: 我叫大卫。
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
  means: My name is David.
- id: chinese-1/first-words/say-your-name/say/hello-anna
  say: 你好，我叫安娜。
  words:
  - w: 你
    read: Nǐ
    means: you
  - w: 好
    read: hǎo
    means: good
  - w: 我
    read: wǒ
    means: I
  - w: 叫
    read: jiào
    means: am called
  - w: 安娜
    read: Ānnà
    means: Anna
  means: Hello, my name is Anna.
  note: Pause after *你好*. Then *好* stays low.
- id: chinese-1/first-words/say-your-name/say/hello-wang-ming
  say: 您好，我叫王明。
  words:
  - w: 您
    read: Nín
    means: you (polite)
  - w: 好
    read: hǎo
    means: good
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
  means: Hello, my name is Wang Ming.
- id: chinese-1/first-words/say-your-name/say/teacher-li-na
  say: 老师好，我叫李娜。
  words:
  - w: 老师
    read: Lǎoshī
    means: teacher
  - w: 好
    read: hǎo
    means: good
  - w: 我
    read: wǒ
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
  means: Hello, teacher. My name is Li Na.
```

## Why it works

Chinese has a verb for having a name [src:acg-jiao], where English uses the noun “name” and the word “is”. A foreign name is usually written with characters that sound like its syllables [src:cli-names]. So Anna becomes *Ānnà* and David becomes *Dàwèi*.

## The rule

Say *我*, then *叫*, then your name. A first name is enough, and a full name is right too [src:acg-jiao]. The verb never changes its form [src:wikibooks-lesson-1]. Before a high, a rising or a falling tone, a low tone stays low and does not rise at its end [src:apw-four-tones]. So *我* in *我叫* is low.

## Dialogue

```quarry-dialogue
title: At the door of a class
lines:
- who: David
  say: 你好，我叫大卫。
  words:
  - w: 你
    read: Nǐ
    means: you
  - w: 好
    read: hǎo
    means: good
  - w: 我
    read: wǒ
    means: I
  - w: 叫
    read: jiào
    means: am called
  - w: 大卫
    read: Dàwèi
    means: David
  means: Hello, my name is David.
- who: Anna
  say: 你好，大卫。我叫安娜。
  words:
  - w: 你
    read: Nǐ
    means: you
  - w: 好
    read: hǎo
    means: good
  - w: 大卫
    read: Dàwèi
    means: David
  - w: 我
    read: Wǒ
    means: I
  - w: 叫
    read: jiào
    means: am called
  - w: 安娜
    read: Ānnà
    means: Anna
  means: Hello, David. My name is Anna.
- who: David
  say: 安娜，明天见。
  words:
  - w: 安娜
    read: Ānnà
    means: Anna
  - w: 明天
    read: míngtiān
    means: tomorrow
  - w: 见
    read: jiàn
    means: see
  means: Anna, see you tomorrow.
- who: Anna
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
id: chinese-1/first-words/say-your-name/example/introduce-yourself-to-a-teacher
title: Introduce yourself to a teacher
q: Your name is David. You meet a new teacher. Say hello, then say your name.
steps:
- do: 'Greet with the title: *老师好*.'
  because: The title belongs in a greeting to a teacher.
- do: Start the next part with *我*.
  because: The sentence is about you.
- do: Add *叫*, with nothing for “is”.
  because: '*叫* already means “to be called”.'
- do: 'End with the name: *老师好，我叫大卫。*'
  because: The name closes the sentence.
a: 老师好，我叫大卫。
a_words:
- w: 老师
  read: Lǎoshī
  means: teacher
- w: 好
  read: hǎo
  means: good
- w: 我
  read: wǒ
  means: I
- w: 叫
  read: jiào
  means: am called
- w: 大卫
  read: Dàwèi
  means: David
```

## The trap

Wrong: *wó jiào*, with a rise on *我*. Right: *wǒ jiào*, low and then a fall. The mark in *wǒ* goes down and up, and many learners let the voice go up with it [src:hacking-chinese-third-tone]. In *你好* the first word does rise, because another low tone follows it. *叫* falls, so *我* stays low [src:hacking-chinese-third-tone]. To notice it, say *我叫* slowly and listen to the end of *我*: the voice stays low there. Then *叫* starts high and falls [src:apw-four-tones].

## Reminders

```quarry-remind
- skill: Say hello
  text: 'Greet first: *你好，我叫安娜。*'
- skill: Say four short words in four tones
  text: '*叫* falls like *对*.'
```

## Practice

```quarry-practice
- id: chinese-1/first-words/say-your-name/practice/which-says-name
  kind: pick
  q: Which sentence gives a name?
  options:
  - 明天见。
  - 我叫安娜。
  - 谢谢你。
  a: 我叫安娜。
  target: true
  why: '*我叫* opens the sentence that gives your name.'
- id: chinese-1/first-words/say-your-name/practice/am-called
  kind: pick
  q: Which word means “to be called”?
  options:
  - 我
  - 叫
  - 好
  a: 叫
  target: true
  why: '*我* is “I”, and *叫* is “to be called”.'
- id: chinese-1/first-words/say-your-name/practice/called-or-foot
  kind: pick
  q: '*jiào* is “to be called” and *jiǎo* is “foot”. What does the voice do on *jiào*?'
  options:
  - falls
  - stays low
  a: falls
  why: The mark drops from left to right, so the voice falls.
- id: chinese-1/first-words/say-your-name/practice/order-anna
  kind: order
  q: 'Put the words in order: My name is Anna.'
  tiles:
  - 叫
  - 安娜
  - 我
  a: 我叫安娜。
  why: First who, then *叫*, then the name.
- id: chinese-1/first-words/say-your-name/practice/order-hello-david
  kind: order
  q: 'Put the words in order: Hello, my name is David.'
  tiles:
  - 大卫
  - 你好
  - 叫
  - 我
  a: 你好，我叫大卫。
  why: The greeting opens. The rest keeps its order.
- id: chinese-1/first-words/say-your-name/practice/type-wang-ming
  kind: type
  q: Wang Ming, *王明*, introduces himself. Write “My name is Wang Ming” in four characters, with *叫*.
  a: 我叫王明。
  read: Wǒ jiào Wáng Míng
  target: true
  why: '*叫* stands between *我* and the name, with nothing for “is”.'
- id: chinese-1/first-words/say-your-name/practice/hear-david
  kind: hear
  q: Write what you hear.
  sentence: chinese-1/first-words/say-your-name/say/i-am-david
  why: Low, fall, fall, fall.
- id: chinese-1/first-words/say-your-name/practice/say-anna
  kind: say
  q: 'Say it aloud with *你好* and *我叫*: Hello, my name is Anna. Then say it again with your own name.'
  sentence: chinese-1/first-words/say-your-name/say/hello-anna
  why: Keep *我* low and let *叫* fall.
```

## Flash cards

```quarry-flash
- id: chinese-1/first-words/say-your-name/flash/i
  q: I, me
  a: 我
  target: a
  read: wǒ
- id: chinese-1/first-words/say-your-name/flash/called
  q: to be called
  a: 叫
  target: a
  read: jiào
- id: chinese-1/first-words/say-your-name/flash/my-name-is-anna
  q: 我叫安娜。
  a: My name is Anna.
  target: q
  read: Wǒ jiào Ānnà
- id: chinese-1/first-words/say-your-name/flash/my-name-is-david
  q: My name is David.
  a: 我叫大卫。
  target: a
  read: Wǒ jiào Dàwèi
```

## Quick checks

```quarry-quick
- id: chinese-1/first-words/say-your-name/quick/no-is
  q: Do you put a word for “is” between *叫* and the name?
  a: No.
  why: '*叫* is the verb, “to be called”, and the name follows it.'
  cite: acg-jiao
- id: chinese-1/first-words/say-your-name/quick/own-name
  q: Do you need a Chinese name to use *我叫*?
  a: No.
  why: The name you have works in the sentence.
  cite: acg-jiao
```
