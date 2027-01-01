---
id: a0f0006b-9e0f-5938-b76f-fbb6ec54d991
slug: say-your-family-name
title: Give your family name and use a title
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: chinese-1/about-you/say-your-family-name
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: acg-xing
    publisher: AllSet Learning
    title: 'Chinese Grammar Wiki: Using the verb 姓'
    url: https://resources.allsetlearning.com/chinese/grammar/Using_the_verb_%22xing%22
    accessed: "2027-01-01"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: Giving One's Surname; Asking Someone's Surname
  - id: apw-umlaut
    publisher: AllSet Learning
    title: 'Chinese Pronunciation Wiki: The ü vowel'
    url: https://resources.allsetlearning.com/chinese/pronunciation/The_%22%C3%BC%22_vowel
    accessed: "2027-01-01"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: Pinyin's ü Vowel Sound
  - id: msu-first-meeting
    publisher: Michigan State University Libraries
    title: 'Wenying Zhou: Elementary Chinese I, Lesson 1 Dialogue 1: Meeting People for the First Time'
    url: https://openbooks.lib.msu.edu/chs101/chapter/chapter-1/
    accessed: "2027-01-01"
    license: CC BY-NC 4.0, Wenying Zhou. Cited for facts, in our own words.
    section: Grammar Notes on 姓, 贵姓, 叫 and 很高兴认识你; Culture Notes on surnames and titles
  - id: wheatley-unit-2
    publisher: MIT OpenCourseWare
    title: 'Julian K. Wheatley: Learning Chinese, unit 2'
    url: https://ocw.mit.edu/courses/res-21g-003-learning-chinese-a-foundation-course-in-mandarin-spring-2011/MITRES_21G_003S11_unit02.pdf
    accessed: "2027-01-01"
    license: Creative Commons BY-NC-SA. Cited for facts, in our own words.
    section: "2.6 names and titles"
  - id: wiktionary-nushi
    publisher: Wiktionary
    title: 女士
    url: https://en.wiktionary.org/wiki/%E5%A5%B3%E5%A3%AB
    accessed: "2027-01-01"
    license: CC BY-SA 4.0. Cited for facts, in our own words.
    section: Chinese, Noun, sense 2
  - id: wiktionary-xiaojie
    publisher: Wiktionary
    title: 小姐
    url: https://en.wiktionary.org/wiki/%E5%B0%8F%E5%A7%90
    accessed: "2027-01-01"
    license: CC BY-SA 4.0. Cited for facts, in our own words.
    section: Chinese, Pronunciation; Noun, senses 1 and 4; Usage notes
---

# Give your family name and use a title

## In plain words

To give your family name, say *我姓* and the name. *我姓王。* means “My family name is Wang.” *姓* is a verb, “to have the family name”, so the sentence has no *是* [src:acg-xing].

To ask politely, say *您贵姓？* *贵* is “honorable”, and it honors the other person's name [src:msu-first-meeting]. A good answer gives the family name and then the whole name: *我姓王，叫王明。* [src:wheatley-unit-2] One *我* serves both parts here too.

A title follows the family name [src:msu-first-meeting]. *王先生* is Mr. Wang. *李女士* is Ms. Li [src:wiktionary-nushi]. *张老师* is a teacher whose family name is Zhang.

## The pattern

```quarry-pattern
slots:
- name: who
  say: 我
  read: wǒ
  gloss: I
- name: have the family name
  say: 姓
  read: xìng
  gloss: have the family name
- name: family name
  say: 王
  read: Wáng
  gloss: Wang
note: The family name follows *姓* directly.
sentence: chinese-1/about-you/say-your-family-name/say/my-family-name
```

## Sentences

```quarry-sentences
- id: chinese-1/about-you/say-your-family-name/say/my-family-name
  say: 我姓王。
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 姓
    read: xìng
    means: have the family name
  - w: 王
    read: Wáng
    means: Wang
  means: My family name is Wang.
- id: chinese-1/about-you/say-your-family-name/say/family-and-whole-name
  say: 我姓王，叫王明。
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 姓
    read: xìng
    means: have the family name
  - w: 王
    read: Wáng
    means: Wang
  - w: 叫
    read: jiào
    means: am called
  - w: 王
    read: Wáng
    means: Wang
  - w: 明
    read: Míng
    means: Ming
  means: My family name is Wang, and my whole name is Wang Ming.
- id: chinese-1/about-you/say-your-family-name/say/your-family-name
  say: 您贵姓？
  words:
  - w: 您
    read: Nín
    means: you (polite)
  - w: 贵姓
    read: guìxìng
    means: family name (polite)
  means: May I ask your family name?
  note: To one person, with respect.
- id: chinese-1/about-you/say-your-family-name/say/hello-mr-wang
  say: 王先生，您好。
  words:
  - w: 王
    read: Wáng
    means: Wang
  - w: 先生
    read: xiānsheng
    means: Mr.
  - w: 您
    read: nín
    means: you (polite)
  - w: 好
    read: hǎo
    means: good
  means: Hello, Mr. Wang.
  note: The second half of *先生* is light.
- id: chinese-1/about-you/say-your-family-name/say/hello-ms-li
  say: 李女士，您好。
  words:
  - w: 李
    read: Lǐ
    means: Li
  - w: 女士
    read: nǚshì
    means: Ms.
  - w: 您
    read: nín
    means: you (polite)
  - w: 好
    read: hǎo
    means: good
  means: Hello, Ms. Li.
  note: '*李* and *女* are both low, so say Lí nǚshì.'
- id: chinese-1/about-you/say-your-family-name/say/are-you-teacher-zhang
  say: 您是张老师吗？
  words:
  - w: 您
    read: Nín
    means: you (polite)
  - w: 是
    read: shì
    means: are
  - w: 张
    read: Zhāng
    means: Zhang
  - w: 老师
    read: lǎoshī
    means: teacher
  - w: 吗
    read: ma
    means: (makes a question)
  means: Are you Teacher Zhang?
  note: '*老师* is a title for a man and for a woman.'
- id: chinese-1/about-you/say-your-family-name/say/not-wang-but-zhang
  say: 我不姓王，我姓张。
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 不
    read: bù
    means: not
  - w: 姓
    read: xìng
    means: have the family name
  - w: 王
    read: Wáng
    means: Wang
  - w: 我
    read: wǒ
    means: I
  - w: 姓
    read: xìng
    means: have the family name
  - w: 张
    read: Zhāng
    means: Zhang
  means: My family name is not Wang, it is Zhang.
  note: '*姓* falls, so say bú xìng.'
```

## Why it works

*您贵姓？* belongs to business and other formal talk [src:msu-first-meeting]. *你姓什么？*, “What is your family name?”, asks the same thing directly [src:acg-xing]. An answer may open with *免贵*, which tells the other person that there is no need for the “honorable” [src:msu-first-meeting].

You may also hear *小姐*, *xiǎojie*, “Miss”, after a family name: *王小姐* [src:wheatley-unit-2]. That is a polite title. On the mainland, do not use *小姐* alone to call a woman you do not know. There the word alone is also slang for a prostitute, and she may be offended [src:wiktionary-xiaojie].

For most speakers of English the *ü* of *nǚshì* is a new sound. Say a long “ee”, keep the tongue where it is, and round your lips [src:apw-umlaut].

## The rule

Use *姓* with the family name alone. Use *叫* with the whole name. A given name of two syllables can also follow it alone [src:msu-first-meeting]. Do not say *贵姓* of your own name: answer *您贵姓？* with *我姓* and the name [src:msu-first-meeting]. A more formal answer is *免贵，姓王。* In it *免贵*, *miǎnguì*, declines the “honorable” [src:msu-first-meeting]. Put the title after the family name [src:msu-first-meeting].

## Dialogue

```quarry-dialogue
title: Signing in at a conference
lines:
- who: Front desk
  say: 您好，您贵姓？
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
  - w: 贵姓
    read: guìxìng
    means: family name (polite)
  means: Hello, may I ask your family name?
- who: Li Na
  say: 我姓李，叫李娜。
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 姓
    read: xìng
    means: have the family name
  - w: 李
    read: Lǐ
    means: Li
  - w: 叫
    read: jiào
    means: am called
  - w: 李
    read: Lǐ
    means: Li
  - w: 娜
    read: Nà
    means: Na
  means: My family name is Li, and my whole name is Li Na.
- who: Front desk
  say: 李女士，您好。您是老师吗？
  words:
  - w: 李
    read: Lǐ
    means: Li
  - w: 女士
    read: nǚshì
    means: Ms.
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
  - w: 老师
    read: lǎoshī
    means: teacher
  - w: 吗
    read: ma
    means: (makes a question)
  means: Hello, Ms. Li. Are you a teacher?
- who: Li Na
  say: 不是，我是医生。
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
  - w: 医生
    read: yīshēng
    means: doctor
  means: No, I am a doctor.
- who: Front desk
  say: 谢谢您，李女士。
  words:
  - w: 谢谢
    read: Xièxie
    means: thank
  - w: 您
    read: nín
    means: you (polite)
  - w: 李
    read: Lǐ
    means: Li
  - w: 女士
    read: nǚshì
    means: Ms.
  means: Thank you, Ms. Li.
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
```

## Worked example

```quarry-example
id: chinese-1/about-you/say-your-family-name/example/greet-a-guest-by-name
title: Greet a guest by name and title
q: You ask a man *您贵姓？* and he answers *我姓张。* Greet him with his family name and the word for “Mr.”
steps:
- do: 'Take the family name from his answer: *张*.'
  because: The name follows *姓*.
- do: 'Put the title after it: *张先生*.'
  because: The family name comes first and the title second.
- do: 'Add the polite hello: *张先生，您好。*'
  because: You asked him with *您*, so you stay with *您*.
a: 张先生，您好。
a_words:
- w: 张
  read: Zhāng
  means: Zhang
- w: 先生
  read: xiānsheng
  means: Mr.
- w: 您
  read: nín
  means: you (polite)
- w: 好
  read: hǎo
  means: good
```

## The trap

Wrong: *先生王*. Right: *王先生*. English puts “Mr.” in front of the name, and Chinese puts the title after the family name [src:msu-first-meeting]. To notice it, listen for the name: it comes first, as *王* comes first in *王明*.

## Reminders

```quarry-remind
- skill: Say your name
  text: '*姓* works as *叫* does: the name follows the verb, with no word for “is”.'
- skill: Say hello
  text: '*您* shows respect, in *您好* and in *您贵姓？*'
- skill: Say no
  text: '*不* stands before *姓* as well, and it rises there: *bú xìng*.'
```

## Practice

```quarry-practice
- id: chinese-1/about-you/say-your-family-name/practice/family-name-alone
  kind: pick
  q: Wang Ming gives his family name and nothing more. Which sentence is right?
  options:
  - 我叫王。
  - 我姓王明。
  - 我姓王。
  a: 我姓王。
  target: true
  why: '*姓* takes the family name alone, with no given name after it. *叫* does not go with a family name alone.'
- id: chinese-1/about-you/say-your-family-name/practice/answer-guixing
  kind: pick
  q: 'You are Li Na, and someone asks: *您贵姓？* What do you answer?'
  options:
  - 我姓李。
  - 我贵姓李。
  - 我姓娜。
  a: 我姓李。
  target: true
  why: '*贵姓* honors the other person''s name, so you do not say it of your own. *李* is the family name.'
- id: chinese-1/about-you/say-your-family-name/practice/ask-a-customer
  kind: pick
  q: At work you ask a customer for the family name. Which question is the formal, polite one?
  options:
  - 你姓什么？
  - 您贵姓？
  - 你叫什么？
  a: 您贵姓？
  target: true
  why: '*贵* and *您* both show respect.'
- id: chinese-1/about-you/say-your-family-name/practice/mr-zhang
  kind: pick
  q: You greet Mr. Zhang. Which greeting is right?
  options:
  - 先生张，您好。
  - 张女士，您好。
  - 张先生，您好。
  a: 张先生，您好。
  target: true
  why: The title follows the family name, and *先生* is “Mr.”
- id: chinese-1/about-you/say-your-family-name/practice/order-wang-ming
  kind: order
  q: 'Put the words in order, *我* first and the family name before the whole name: My family name is Wang, and my whole name is Wang Ming.'
  tiles:
  - 叫
  - 王明
  - 姓
  - 我
  - 王
  a: 我姓王，叫王明。
  why: '*姓* takes *王*, and *叫* takes *王明*. One *我* serves both halves.'
- id: chinese-1/about-you/say-your-family-name/practice/type-my-name-is-zhang
  kind: type
  q: 'Your family name is Zhang, *张*. Someone asks: *您贵姓？* Answer in three characters, beginning with *我*.'
  a: 我姓张。
  read: Wǒ xìng Zhāng
  target: true
  why: The answer has *姓*. *贵姓* belongs in the polite question.
- id: chinese-1/about-you/say-your-family-name/practice/type-hello-ms-li
  kind: type
  q: 'Greet Ms. Li, *李*, politely. Write her family name and *女士* first, then the polite hello: five characters.'
  a: 李女士，您好。
  read: Lǐ nǚshì, nín hǎo
  target: true
  why: The family name, the title, and *您好*.
- id: chinese-1/about-you/say-your-family-name/practice/hear-your-family-name
  kind: hear
  q: Write what you hear. It is a polite question in three characters.
  sentence: chinese-1/about-you/say-your-family-name/say/your-family-name
  why: '*您* rises, then *贵* and *姓* fall.'
- id: chinese-1/about-you/say-your-family-name/practice/say-family-and-whole-name
  kind: say
  q: 'You are Wang Ming. Say it aloud, with *姓* and *叫*: My family name is Wang, and my whole name is Wang Ming.'
  sentence: chinese-1/about-you/say-your-family-name/say/family-and-whole-name
  why: '*姓* falls and *王* rises. Take a short breath at the comma.'
- id: chinese-1/about-you/say-your-family-name/practice/say-hello-ms-li
  kind: say
  q: 'Say it aloud, the name and title first, with *您好*: Hello, Ms. Li.'
  sentence: chinese-1/about-you/say-your-family-name/say/hello-ms-li
  why: Say *Lí nǚshì*, and round your lips for *nǚ*.
```

## Flash cards

```quarry-flash
- id: chinese-1/about-you/say-your-family-name/flash/have-the-family-name
  q: 姓
  a: to have the family name
  target: q
  read: xìng
- id: chinese-1/about-you/say-your-family-name/flash/ask-politely
  q: May I ask your family name?
  a: 您贵姓？
  target: a
  read: Nín guìxìng
- id: chinese-1/about-you/say-your-family-name/flash/mr
  q: Mr., after the family name
  a: 先生
  target: a
  read: xiānsheng
- id: chinese-1/about-you/say-your-family-name/flash/ms
  q: Ms., after the family name
  a: 女士
  target: a
  read: nǚshì
- id: chinese-1/about-you/say-your-family-name/flash/my-family-name
  q: 我姓王。
  a: My family name is Wang.
  target: q
  read: Wǒ xìng Wáng
- id: chinese-1/about-you/say-your-family-name/flash/ms-li
  q: 李女士，您好。
  a: Hello, Ms. Li.
  target: q
  read: Lǐ nǚshì, nín hǎo
```

## Quick checks

```quarry-quick
- id: chinese-1/about-you/say-your-family-name/quick/gui-for-yourself
  q: Do you say *贵姓* of your own family name?
  a: No.
  why: '*贵姓* honors the other person''s name. For your own, say *我姓* and the name.'
  cite: msu-first-meeting
- id: chinese-1/about-you/say-your-family-name/quick/title-place
  q: Where does a title such as *先生* stand?
  a: After the family name.
  why: '*王先生* is Mr. Wang: first the name, then the title.'
  cite: msu-first-meeting
```
