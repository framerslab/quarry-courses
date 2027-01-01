---
id: "175c7a26-b28a-54e1-96c1-d8ef5703774f"
slug: meet-someone
title: Meet someone for the first time
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: chinese-1/first-words/meet-someone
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
  - id: chingram-pronoun-errors
    publisher: ChinGram, Palacky University Olomouc and partner universities
    title: 'Teacher''s Guide: Personal Pronouns'
    url: https://chingram.upol.cz/grammar/personal-pronouns/teachers-guide-personal-pronouns
    accessed: "2026-12-31"
    license: © ChinGram. Cited for facts, in our own words.
    section: 'Common errors, 5: pragmatic errors'
  - id: chingram-pronouns
    publisher: ChinGram, Palacky University Olomouc and partner universities
    title: Personal pronouns
    url: https://chingram.upol.cz/grammar/personal-pronouns
    accessed: "2026-12-31"
    license: © ChinGram. Cited for facts, in our own words.
    section: Structure, singular forms
  - id: wheatley-pinyin
    publisher: MIT OpenCourseWare
    title: 'Julian K. Wheatley: Learning Chinese, sounds and symbols, an overview of pinyin'
    url: https://ocw.mit.edu/courses/res-21g-003-learning-chinese-a-foundation-course-in-mandarin-spring-2011/MITRES_21G_003S11_pinyin.pdf
    accessed: "2026-12-31"
    license: Creative Commons BY-NC-SA. Cited for facts, in our own words.
    section: "1 the syllable; 2 tones; the order of names"
---

# Meet someone for the first time

## In plain words

To meet someone, greet them, give your name and send the question back: *你好，我叫大卫。你呢？* It means “Hello, my name is David. And you?”

Everything in this lesson is made of words you know. Read the exchange once, listen to it, then take one side and say it aloud.

In a Chinese name the family name comes first [src:wheatley-pinyin]. *李娜* is Ms. Li, and *娜* is her given name. *王明* is Mr. Wang.

## The pattern

```quarry-pattern
slots:
- name: greeting
  say: 你好
  read: nǐ hǎo
  gloss: hello
- name: name
  say: 我叫大卫
  read: wǒ jiào Dàwèi
  gloss: my name is David
- name: back
  say: 你呢
  read: nǐ ne
  gloss: and you
note: 'Hello, my name, your name: three steps of a first meeting.'
sentence: chinese-1/first-words/meet-someone/say/hello-david-and-you
```

## Sentences

```quarry-sentences
- id: chinese-1/first-words/meet-someone/say/hello-david-and-you
  say: 你好，我叫大卫。你呢？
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
  - w: 你
    read: Nǐ
    means: you
  - w: 呢
    read: ne
    means: and what about
  means: Hello, my name is David. And you?
- id: chinese-1/first-words/meet-someone/say/polite-li-na
  say: 您好，我叫李娜。您呢？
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
  means: Hello, my name is Li Na. And you?
  note: The polite version, to one person.
- id: chinese-1/first-words/meet-someone/say/li-na-tomorrow
  say: 李娜，明天见。
  words:
  - w: 李
    read: Lǐ
    means: Li
  - w: 娜
    read: Nà
    means: Na
  - w: 明天
    read: míngtiān
    means: tomorrow
  - w: 见
    read: jiàn
    means: see
  means: Li Na, see you tomorrow.
- id: chinese-1/first-words/meet-someone/say/thanks-goodbye
  say: 谢谢你，再见。
  words:
  - w: 谢谢
    read: Xièxie
    means: thank
  - w: 你
    read: nǐ
    means: you
  - w: 再见
    read: zàijiàn
    means: goodbye
  means: Thank you, goodbye.
- id: chinese-1/first-words/meet-someone/say/ok-this-evening
  say: 好，晚上见。
  words:
  - w: 好
    read: Hǎo
    means: OK
  - w: 晚上
    read: wǎnshang
    means: evening
  - w: 见
    read: jiàn
    means: see
  means: OK, see you this evening.
  note: 'Pause after *好*, and it stays low. Said together with *晚*, it rises: *háo*.'
```

## Why it works

You give your own name first, because *你呢？* means “and what about you?” [src:acg-ne]. What the question is about comes from what was said before it, and here that is your name. *你* and *您* show how you see that person. *您* is the polite “you”, for an older person, a teacher or a person of higher rank [src:chingram-pronouns].

## The rule

Open with *你好*, or with *您好* to show respect [src:chingram-pronouns]. Give your name. Then ask *你呢？* [src:acg-ne] or *你叫什么名字？* If you opened with *您好*, ask with *您* as well, *您呢？*, and stay polite to the end [src:chingram-pronoun-errors]. Close with *再见*, or with a time and *见*, as in *明天见* [src:wheatley-pinyin].

## Dialogue

```quarry-dialogue
title: 'First day of a language course: Li Na holds the door'
lines:
- who: David
  say: 谢谢你。
  words:
  - w: 谢谢
    read: Xièxie
    means: thank
  - w: 你
    read: nǐ
    means: you
  means: Thank you.
- who: Li Na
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
  say: 你好，我叫大卫。你叫什么名字？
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
  means: Hello, my name is David. What is your name?
- who: Li Na
  say: 我叫李娜。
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
  means: My name is Li Na.
- who: David
  say: 李娜，明天见。
  words:
  - w: 李
    read: Lǐ
    means: Li
  - w: 娜
    read: Nà
    means: Na
  - w: 明天
    read: míngtiān
    means: tomorrow
  - w: 见
    read: jiàn
    means: see
  means: Li Na, see you tomorrow.
- who: Li Na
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
- who: David
  say: 拜拜。
  words:
  - w: 拜拜
    read: Báibái
    means: bye
  means: Bye.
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
id: chinese-1/first-words/meet-someone/example/meet-an-older-guest
title: Meet an older guest
q: Your name is Anna. An older guest whom you do not know stands beside you. Say hello, give your name and ask for theirs.
steps:
- do: Choose *您* for the whole exchange.
  because: The guest is older, and you have never met.
- do: 'Greet: *您好*.'
  because: The greeting comes first.
- do: 'Give your name: *我叫安娜。*'
  because: Your name shows what the question after it is about.
- do: 'Send the question back: *您呢？*'
  because: It keeps the same polite “you”.
a: 您好，我叫安娜。您呢？
a_words:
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
- w: 安娜
  read: Ānnà
  means: Anna
- w: 您
  read: Nín
  means: you (polite)
- w: 呢
  read: ne
  means: and what about
```

## The trap

You greet an older guest. Wrong: *您好，我叫安娜。你呢？* Right: *您好，我叫安娜。您呢？* English has one “you”, so learners say *你* to a person who should hear *您* [src:chingram-pronoun-errors]. The grammar is right, but the respect stops halfway. To notice it, pick one of the two words before you speak and stay with it.

## Reminders

```quarry-remind
- skill: Say hello
  text: '*你好* to most people, *您好* with respect.'
- skill: Say your name
  text: '*我叫*, then your name.'
- skill: Ask someone's name
  text: '*你呢？* returns the question you have answered yourself.'
- skill: Say goodbye
  text: The time comes before *见*.
```

## Practice

```quarry-practice
- id: chinese-1/first-words/meet-someone/practice/next-line
  kind: pick
  q: 'Someone says: *你好，我叫大卫。你呢？* What do you answer?'
  options:
  - 我叫李娜。
  - 不客气。
  - 晚上见。
  a: 我叫李娜。
  target: true
  why: '*你呢？* asks for your name.'
- id: chinese-1/first-words/meet-someone/practice/same-you
  kind: pick
  q: You have said *您好，我叫安娜。* How do you ask for the other person's name in two characters, equally politely?
  options:
  - 你呢？
  - 您呢？
  a: 您呢？
  target: true
  why: '*您* is the polite “you”, so the question stays as polite as the greeting.'
- id: chinese-1/first-words/meet-someone/practice/family-name
  kind: pick
  q: Which part of *王明*, *Wáng Míng*, is the family name?
  options:
  - '*王*'
  - '*明*'
  a: '*王*'
  why: The family name comes first.
- id: chinese-1/first-words/meet-someone/practice/order-first-meeting
  kind: order
  q: 'Put the words in order: Hello, my name is David. And you?'
  tiles:
  - 呢
  - 我
  - 你好
  - 大卫
  - 你
  - 叫
  a: 你好，我叫大卫。你呢？
  why: Greeting, name, question.
- id: chinese-1/first-words/meet-someone/practice/type-polite
  kind: type
  q: 'Your name is Li Na, *李娜*. Write to one person, with respect: Hello, my name is Li Na. And you? Use *我叫* and *呢*.'
  a: 您好，我叫李娜。您呢？
  read: Nín hǎo, wǒ jiào Lǐ Nà. Nín ne
  target: true
  why: '*您* stands in both places.'
- id: chinese-1/first-words/meet-someone/practice/type-tomorrow
  kind: type
  q: Write “Li Na, see you tomorrow” to *李娜* in five characters. Use *明天* and *见*.
  a: 李娜，明天见。
  read: Lǐ Nà, míngtiān jiàn
  target: true
  accept:
  - a: 明天见，李娜。
    read: Míngtiān jiàn, Lǐ Nà
  why: The name calls the person. Then come the time and *见*.
- id: chinese-1/first-words/meet-someone/practice/hear-thanks-goodbye
  kind: hear
  q: Write what you hear.
  sentence: chinese-1/first-words/meet-someone/say/thanks-goodbye
  why: Thanks first, then the goodbye with its two falls.
- id: chinese-1/first-words/meet-someone/practice/say-first-meeting
  kind: say
  q: 'You are David, at a first meeting. Say it aloud with *你好*, *我叫* and *你呢*: Hello, my name is David. And you?'
  sentence: chinese-1/first-words/meet-someone/say/hello-david-and-you
  why: One breath at the comma and one at the circle.
- id: chinese-1/first-words/meet-someone/practice/say-polite
  kind: say
  q: 'You are Li Na, and you meet an older guest. Say it aloud with *您好*, *我叫* and *您呢*: Hello, my name is Li Na. And you?'
  sentence: chinese-1/first-words/meet-someone/say/polite-li-na
  why: '*您* rises both times.'
```

## Flash cards

```quarry-flash
- id: chinese-1/first-words/meet-someone/flash/hello-and-you
  q: Hello, my name is David. And you?
  a: 你好，我叫大卫。你呢？
  target: a
  read: Nǐ hǎo, wǒ jiào Dàwèi. Nǐ ne
- id: chinese-1/first-words/meet-someone/flash/and-you-polite
  q: And you? With respect.
  a: 您呢？
  target: a
  read: Nín ne
- id: chinese-1/first-words/meet-someone/flash/thanks-goodbye
  q: 谢谢你，再见。
  a: Thank you, goodbye.
  target: q
  read: Xièxie nǐ, zàijiàn
- id: chinese-1/first-words/meet-someone/flash/see-you-this-evening
  q: 晚上见
  a: see you this evening
  target: q
  read: wǎnshang jiàn
```

## Quick checks

```quarry-quick
- id: chinese-1/first-words/meet-someone/quick/name-order
  q: 'Which comes first in a Chinese name: the family name or the given name?'
  a: The family name.
  why: '*李娜* is *李*, the family name, and *娜*, the given name.'
  cite: wheatley-pinyin
- id: chinese-1/first-words/meet-someone/quick/what-they-want
  q: Someone says *我叫王明。您呢？* What do they want to know?
  a: Your name.
  why: '*您呢？* asks you, with respect, for what the speaker has told you.'
  cite: acg-ne
```
