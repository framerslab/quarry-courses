---
id: b9c377a5-60cc-5d18-93d8-07806ad66f41
slug: write-a-hello-message
title: Write a short hello message
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: chinese-1/first-words/write-a-hello-message
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: google-gboard-languages
    publisher: Google
    title: 'Gboard Help: Type in a different language'
    url: https://support.google.com/gboard/answer/7068494
    accessed: "2026-12-31"
    license: © Google. Cited for facts, in our own words.
    section: Add a language on Gboard; Add a language on Gboard through Android settings
  - id: microsoft-chinese-ime
    publisher: Microsoft
    title: Simplified Chinese IMEs
    url: https://learn.microsoft.com/en-us/globalization/input/simplified-chinese-ime
    accessed: "2026-12-31"
    license: © Microsoft. Cited for facts, in our own words.
    section: Add support for Simplified Chinese input; To type text in Simplified Chinese using the Microsoft Pinyin IME
  - id: wheatley-characters-1
    publisher: MIT OpenCourseWare
    title: 'Julian K. Wheatley: Learning Chinese, character lesson 1'
    url: https://ocw.mit.edu/courses/res-21g-003-learning-chinese-a-foundation-course-in-mandarin-spring-2011/MITRES_21G_003S11_char01.pdf
    accessed: "2026-12-31"
    license: Creative Commons BY-NC-SA. Cited for facts, in our own words.
    section: "1.1 spacing and punctuation; 1.2.2 simplified characters; 1.3 homophones and typing; 1.4 writing by hand and stroke order; 1.10 and 1.11 the parts of 你 and 好"
---

# Write a short hello message

## In plain words

To write Chinese on a phone or a computer, type the pinyin without tones and pick the characters [src:wheatley-characters-1]. A first message is *你好，我叫安娜*, “Hello, my name is Anna.” It begins with *nihao*: type that, and pick *你好*.

In your settings, turn on the keyboard for simplified Chinese with pinyin [src:google-gboard-languages] [src:microsoft-chinese-ime]. Two forms of writing are in use: *谢*, *xiè*, is simplified, and *謝*, *xiè*, is traditional. This course writes the simplified forms, the standard in mainland China [src:wheatley-characters-1].

By hand, each character is written in a fixed order of lines, called strokes [src:wheatley-characters-1]. Today you write four characters: *人*, *你*, *好* and *我*. *人* is “person”.

## The pattern

```quarry-pattern
slots:
- name: greeting
  say: 你好
  read: nǐ hǎo
  gloss: hello
- name: I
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
note: This message opens with a greeting and a comma, and a small circle closes it.
sentence: chinese-1/first-words/write-a-hello-message/say/message-anna
```

## Sentences

```quarry-sentences
- id: chinese-1/first-words/write-a-hello-message/say/message-anna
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
- id: chinese-1/first-words/write-a-hello-message/say/message-question
  say: 我叫大卫。你叫什么名字？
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
  - w: 叫
    read: jiào
    means: are called
  - w: 什么
    read: shénme
    means: what
  - w: 名字
    read: míngzi
    means: name
  means: My name is David. What is your name?
- id: chinese-1/first-words/write-a-hello-message/say/message-thanks
  say: 谢谢老师，明天见。
  words:
  - w: 谢谢
    read: Xièxie
    means: thank
  - w: 老师
    read: lǎoshī
    means: teacher
  - w: 明天
    read: míngtiān
    means: tomorrow
  - w: 见
    read: jiàn
    means: see
  means: Thank you, teacher. See you tomorrow.
- id: chinese-1/first-words/write-a-hello-message/say/message-all
  say: 你们好，我叫王明。
  words:
  - w: 你们
    read: Nǐmen
    means: you (several people)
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
  means: Hello, everyone. My name is Wang Ming.
```

## Why it works

Many characters share one sound, so the keyboard offers a list and you choose. Words share a sound far less often than single characters do, so type whole words: the list is usually short, and many keyboards put the common choices first [src:wheatley-characters-1]. Writing by hand is slower, and it makes you look at details, because some characters differ by one stroke [src:wheatley-characters-1]. The left side of *你* is a narrow, upright form of *人*, and its second stroke goes straight down [src:wheatley-characters-1]. The left side of *好* is a woman and the right side is a child [src:wheatley-characters-1].

## The rule

End a statement with *。* and a question with *？*. Use the wide comma *，* inside a sentence [src:wheatley-characters-1]. Leave no space between words [src:wheatley-characters-1]. By hand, the left part usually comes before the right part, and the top before the bottom [src:wheatley-characters-1].

## Table

```quarry-table
caption: What you type and what you pick
head:
- Type
- Pick
- Meaning
rows:
- - '*nihao*'
  - 你好
  - hello
- - '*laoshi*'
  - 老师
  - teacher
- - '*xiexie*'
  - 谢谢
  - thank you
- - '*wojiao*'
  - 我叫
  - my name is
- - '*shenme*'
  - 什么
  - what
- - '*mingzi*'
  - 名字
  - name
- - '*mingtianjian*'
  - 明天见
  - see you tomorrow
target:
- 1
```

## Dialogue

```quarry-dialogue
title: Messages in a class chat
lines:
- who: David
  say: 老师好，我叫大卫。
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
  - w: 大卫
    read: Dàwèi
    means: David
  means: Hello, teacher. My name is David.
- who: Teacher
  say: 你好，大卫。明天见。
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
  - w: 明天
    read: Míngtiān
    means: tomorrow
  - w: 见
    read: jiàn
    means: see
  means: Hello, David. See you tomorrow.
- who: David
  say: 谢谢老师，明天见。
  words:
  - w: 谢谢
    read: Xièxie
    means: thank
  - w: 老师
    read: lǎoshī
    means: teacher
  - w: 明天
    read: míngtiān
    means: tomorrow
  - w: 见
    read: jiàn
    means: see
  means: Thank you, teacher. See you tomorrow.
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
```

## Worked example

```quarry-example
id: chinese-1/first-words/write-a-hello-message/example/write-to-a-new-contact
title: Write to a new contact
q: Your name is Anna. You have a new contact in a chat. Say hello, give your name and ask for theirs.
steps:
- do: Type *nihao* and pick *你好*, then a comma.
  because: The greeting opens the message, and the sentence goes on.
- do: Type *wojiao* and pick *我叫*. Type *anna*, pick *安娜*, and add the circle *。*
  because: The statement ends here.
- do: Type *nijiao*, then *shenme*, then *mingzi*, and pick each one.
  because: A whole word usually gives a shorter list than a single syllable.
- do: Close with *？*
  because: The last sentence is a question.
a: 你好，我叫安娜。你叫什么名字？
a_words:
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

Wrong: *你 好 我 叫 安 娜。* Right: *你好，我叫安娜。* English puts spaces between words, and learners put them between characters. A Chinese line sets its characters at even distances, whatever the words are [src:wheatley-characters-1]. To notice it, look for gaps: in a Chinese line the only air is around the marks.

## Reminders

```quarry-remind
- skill: Say your name
  text: '*我叫* and the name is the middle of the message.'
- skill: Ask someone's name
  text: '*你叫什么名字？* closes it.'
```

## Practice

```quarry-practice
- id: chinese-1/first-words/write-a-hello-message/practice/pick-xiexie
  kind: pick
  q: You typed *xiexie*. Which one do you pick?
  options:
  - 再见
  - 谢谢
  - 什么
  a: 谢谢
  target: true
  why: '*xiexie* is the pinyin of “thank you”.'
- id: chinese-1/first-words/write-a-hello-message/practice/closing-mark
  kind: pick
  q: Which mark closes *我叫安娜*?
  options:
  - a small circle, *。*
  - a question mark, *？*
  a: a small circle, *。*
  why: It is a statement, and a statement usually ends with the small circle.
- id: chinese-1/first-words/write-a-hello-message/practice/first-part
  kind: pick
  q: Which part of *你* do you write first?
  options:
  - the left part
  - the right part
  a: the left part
  why: The left part comes before the right part.
- id: chinese-1/first-words/write-a-hello-message/practice/order-message
  kind: order
  q: 'Put the words in order: Thank you, teacher. See you tomorrow.'
  tiles:
  - 见
  - 老师
  - 明天
  - 谢谢
  a: 谢谢老师，明天见。
  accept:
  - 老师，谢谢，明天见。
  - 谢谢，明天见，老师。
  why: First the thanks and the person, then the time and *见*.
- id: chinese-1/first-words/write-a-hello-message/practice/type-message
  kind: type
  q: 'Your name is David, *大卫*. Write to one person: Hello, my name is David. Begin with *你好* or *您好*, and use *我叫*.'
  a: 你好，我叫大卫。
  read: Nǐ hǎo, wǒ jiào Dàwèi
  target: true
  accept:
  - a: 您好，我叫大卫。
    read: Nín hǎo, wǒ jiào Dàwèi
  why: The greeting, a comma, *我叫*, the name and the circle.
- id: chinese-1/first-words/write-a-hello-message/practice/hear-message
  kind: hear
  q: Write what you hear, with *什么* for “what”.
  sentence: chinese-1/first-words/write-a-hello-message/say/message-question
  why: 'Two sentences: a statement with *。* and a question with *？*.'
- id: chinese-1/first-words/write-a-hello-message/practice/write-ren-ni
  kind: write
  q: 'Write by hand: person, you. *人* is a slant to the left, then a slant to the right. *你* has seven strokes: a short slant and a line straight down, then a short slant, a bar with a hook, a line down with a hook, a short slant on its left and a dot on its right.'
  chars:
  - c: 人
    read: rén
    means: person
  - c: 你
    read: nǐ
    means: you
  why: '*人* has two strokes. In *你* a narrow form of it stands on the left, and it is written first.'
- id: chinese-1/first-words/write-a-hello-message/practice/write-hao-wo
  kind: write
  q: 'Write by hand: good, I. *好* has six strokes. The woman: a slant that turns down to the right, a slant to the left, a bar that climbs a little. The child: a bar that turns down to the left, a curved line with a hook, a bar. *我* has seven: a short slant, a long bar, a line down with a hook, a stroke that climbs, a long slanting hook, a slant across it, and a dot.'
  chars:
  - c: 好
    read: hǎo
    means: good
  - c: 我
    read: wǒ
    means: I
  why: In *好* the whole left part comes before the right part. *我* is one piece, and its dot comes last.
- id: chinese-1/first-words/write-a-hello-message/practice/say-message
  kind: say
  q: 'Read the message aloud, with *你们好* and *我叫*: Hello, everyone. My name is Wang Ming.'
  sentence: chinese-1/first-words/write-a-hello-message/say/message-all
  why: The comma is a short breath.
```

## Flash cards

```quarry-flash
- id: chinese-1/first-words/write-a-hello-message/flash/person
  q: person
  a: 人
  target: a
  read: rén
- id: chinese-1/first-words/write-a-hello-message/flash/message
  q: 你好，我叫安娜。
  a: Hello, my name is Anna.
  target: q
  read: Nǐ hǎo, wǒ jiào Ānnà
- id: chinese-1/first-words/write-a-hello-message/flash/closing
  q: What closes a Chinese statement?
  a: a small circle
- id: chinese-1/first-words/write-a-hello-message/flash/thank-you-tomorrow
  q: Thank you, teacher. See you tomorrow.
  a: 谢谢老师，明天见。
  target: a
  read: Xièxie lǎoshī, míngtiān jiàn
```

## Quick checks

```quarry-quick
- id: chinese-1/first-words/write-a-hello-message/quick/tones-in-typing
  q: Do you type the tones?
  a: No, in most keyboards you type the letters alone.
  why: The keyboard finds the characters from the letters, and you pick.
  cite: wheatley-characters-1
- id: chinese-1/first-words/write-a-hello-message/quick/no-gaps
  q: Does a line of Chinese show where one word ends and the next begins?
  a: No.
  why: Characters stand at equal distances, whatever the words are.
  cite: wheatley-characters-1
```
