---
id: a29fe4e0-58ba-5bd8-9aa9-f170292730d0
slug: write-a-profile
title: Write a short profile of yourself
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: chinese-1/about-you/write-a-profile
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: chingram-ye-errors
    publisher: ChinGram, Palacky University Olomouc and partner universities
    title: 'Teacher''s Guide: Adverb 也'
    url: https://chingram.upol.cz/grammar/uber%ef%bc%9aadverb-ye-%e4%b9%9f-also-too/teachers-guide-adverb-%e4%b9%9f
    accessed: "2027-01-01"
    license: © ChinGram. Cited for facts, in our own words.
    section: Common errors, incorrect position, 2
  - id: moe-strokes
    publisher: Ministry of Education of China
    title: The stroke order standard GF 0023-2020 comes into force, 1 March 2021 (in Chinese)
    url: https://www.moe.gov.cn/jyb_xwfb/gzdt_gzdt/s5987/202102/t20210226_515113.html
    accessed: "2027-01-01"
    license: © Ministry of Education of China. Cited for facts, in our own words.
    section: The paragraph on 通用规范汉字笔顺规范. The order of 是, 不, 中 and 国 was read in the standard's own table, pages 7, 74 and 134
  - id: msu-characters
    publisher: Michigan State University Libraries
    title: 'Wenying Zhou: Elementary Chinese I, Chinese Characters'
    url: https://openbooks.lib.msu.edu/chs101/chapter/chinese-characters/
    accessed: "2027-01-01"
    license: CC BY-NC 4.0, Wenying Zhou. Cited for facts, in our own words.
    section: Basic Expressions Used in Class, 大家好
  - id: wheatley-characters-1
    publisher: MIT OpenCourseWare
    title: 'Julian K. Wheatley: Learning Chinese, character lesson 1'
    url: https://ocw.mit.edu/courses/res-21g-003-learning-chinese-a-foundation-course-in-mandarin-spring-2011/MITRES_21G_003S11_char01.pdf
    accessed: "2027-01-01"
    license: Creative Commons BY-NC-SA. Cited for facts, in our own words.
    section: "1.1 punctuation; 1.4.2 the order of strokes, frames and what stands in them"
  - id: wheatley-unit-1
    publisher: MIT OpenCourseWare
    title: 'Julian K. Wheatley: Learning Chinese, unit 1'
    url: https://ocw.mit.edu/courses/res-21g-003-learning-chinese-a-foundation-course-in-mandarin-spring-2011/MITRES_21G_003S11_unit01.pdf
    accessed: "2027-01-01"
    license: Creative Commons BY-NC-SA. Cited for facts, in our own words.
    section: "1.4 yes and no questions with their answers, and pronouns left out"
---

# Write a short profile of yourself

## In plain words

To introduce yourself to a group in writing, open with *大家好*, “Hello, everyone” [src:msu-characters]. *大家* is “everyone”. Then give your name, your country and your work: *大家好，我叫安娜。我是加拿大人，是老师。*

When a later part is still about you, you can leave *我* out, because it is clear who is meant [src:wheatley-unit-1]. If you work and also study, join the two with *也是*: *我是护士，也是学生。* [src:chingram-ye-errors]

Today you also write four characters by hand: *是*, *不*, *中* and *国*. You have written *我* and *人* already, so you can write a whole sentence: *我是中国人。*

## The pattern

```quarry-pattern
slots:
- name: greeting
  say: 大家好
  read: dàjiā hǎo
  gloss: hello, everyone
- name: name
  say: 我叫大卫
  read: wǒ jiào Dàwèi
  gloss: my name is David
- name: country
  say: 是英国人
  read: shì Yīngguórén
  gloss: am British
note: One *我* serves the name and the country.
sentence: chinese-1/about-you/write-a-profile/say/profile-david
```

## Sentences

```quarry-sentences
- id: chinese-1/about-you/write-a-profile/say/everyone-anna
  say: 大家好，我叫安娜。
  words:
  - w: 大家
    read: Dàjiā
    means: everyone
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
  means: Hello, everyone. My name is Anna.
- id: chinese-1/about-you/write-a-profile/say/canadian-and-teacher
  say: 我是加拿大人，是老师。
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 是
    read: shì
    means: am
  - w: 加拿大人
    read: Jiānádàrén
    means: Canadian (person)
  - w: 是
    read: shì
    means: am
  - w: 老师
    read: lǎoshī
    means: teacher
  means: I am Canadian, and I am a teacher.
- id: chinese-1/about-you/write-a-profile/say/nurse-and-student
  say: 我是护士，也是学生。
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 是
    read: shì
    means: am
  - w: 护士
    read: hùshi
    means: nurse
  - w: 也
    read: yě
    means: also
  - w: 是
    read: shì
    means: am
  - w: 学生
    read: xuésheng
    means: student
  means: I am a nurse, and I am also a student.
- id: chinese-1/about-you/write-a-profile/say/profile-david
  say: 大家好，我叫大卫，是英国人。
  words:
  - w: 大家
    read: Dàjiā
    means: everyone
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
  - w: 是
    read: shì
    means: am
  - w: 英国人
    read: Yīngguórén
    means: British (person)
  means: Hello, everyone. My name is David, and I am British.
- id: chinese-1/about-you/write-a-profile/say/zhang-a-nurse
  say: 我姓张，是护士。
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 姓
    read: xìng
    means: have the family name
  - w: 张
    read: Zhāng
    means: Zhang
  - w: 是
    read: shì
    means: am
  - w: 护士
    read: hùshi
    means: nurse
  means: My family name is Zhang, and I am a nurse.
- id: chinese-1/about-you/write-a-profile/say/engineer-not-teacher
  say: 我是工程师，不是老师。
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
  - w: 不
    read: bù
    means: not
  - w: 是
    read: shì
    means: am
  - w: 老师
    read: lǎoshī
    means: teacher
  means: I am an engineer, not a teacher.
```

## Why it works

In *我叫大卫，是英国人。* the second part has no word for “I”. *是英国人* can follow the comma alone, because nobody else has been named [src:wheatley-unit-1].

For writing by hand, a national standard of China shows the characters of the official list stroke by stroke [src:moe-strokes]. The order in the exercises below is the order of that standard. In *国*, a frame stands around the inside. You draw its left side, then its top and right side. Next comes the inside, and the bar at the bottom closes the frame last [src:wheatley-characters-1].

## The rule

Open with *大家好* when you write to a group. Then give one fact at a time. A later part about you can do without *我* [src:wheatley-unit-1]. Put *，* between the parts and *。* at the end [src:wheatley-characters-1]. To say that you are two things, such as a nurse and a student, put *也是* before the second noun [src:chingram-ye-errors].

## Table

```quarry-table
caption: Two profiles, part by part
head:
- Part
- Anna
- David
rows:
- - hello
  - 大家好
  - 大家好
- - name
  - 我叫安娜
  - 我叫大卫
- - country
  - 我是加拿大人
  - 我是英国人
- - work
  - 我是老师
  - 我是工程师
target:
- 1
- 2
```

## Dialogue

```quarry-dialogue
title: Messages in a new group chat
lines:
- who: Anna
  say: 大家好，我叫安娜。我是加拿大人，是老师。
  words:
  - w: 大家
    read: Dàjiā
    means: everyone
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
  - w: 我
    read: Wǒ
    means: I
  - w: 是
    read: shì
    means: am
  - w: 加拿大人
    read: Jiānádàrén
    means: Canadian (person)
  - w: 是
    read: shì
    means: am
  - w: 老师
    read: lǎoshī
    means: teacher
  means: Hello, everyone. My name is Anna. I am Canadian, and I am a teacher.
- who: Wang Ming
  say: 安娜，你好。我叫王明，是司机。
  words:
  - w: 安娜
    read: Ānnà
    means: Anna
  - w: 你
    read: nǐ
    means: you
  - w: 好
    read: hǎo
    means: good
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
  - w: 是
    read: shì
    means: am
  - w: 司机
    read: sījī
    means: driver
  means: Hello, Anna. My name is Wang Ming, and I am a driver.
- who: Li Na
  say: 大家好，我姓李，叫李娜。
  words:
  - w: 大家
    read: Dàjiā
    means: everyone
  - w: 好
    read: hǎo
    means: good
  - w: 我
    read: wǒ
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
  means: Hello, everyone. My family name is Li, and my whole name is Li Na.
- who: David
  say: 大家好，我叫大卫，是英国人。
  words:
  - w: 大家
    read: Dàjiā
    means: everyone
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
  - w: 是
    read: shì
    means: am
  - w: 英国人
    read: Yīngguórén
    means: British (person)
  means: Hello, everyone. My name is David, and I am British.
- who: Anna
  say: 大卫，你也是老师吗？
  words:
  - w: 大卫
    read: Dàwèi
    means: David
  - w: 你
    read: nǐ
    means: you
  - w: 也
    read: yě
    means: also
  - w: 是
    read: shì
    means: are
  - w: 老师
    read: lǎoshī
    means: teacher
  - w: 吗
    read: ma
    means: (makes a question)
  means: David, are you a teacher too?
- who: David
  say: 不是，我是工程师，也是学生。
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
  - w: 工程师
    read: gōngchéngshī
    means: engineer
  - w: 也
    read: yě
    means: also
  - w: 是
    read: shì
    means: am
  - w: 学生
    read: xuésheng
    means: student
  means: No, I am an engineer, and I am also a student.
```

## Worked example

```quarry-example
id: chinese-1/about-you/write-a-profile/example/write-to-a-group-chat
title: Write to a group chat
q: You are Wang Ming, *王明*, and you drive for a living. Greet a new group chat, give your name and say what you do.
steps:
- do: 'Greet the group: *大家好*, then a comma.'
  because: '*大家* is “everyone”, and the sentence goes on.'
- do: 'Give the name: *我叫王明*, then a comma.'
  because: '*叫* takes the whole name.'
- do: 'Add the work without a second *我*: *是司机*.'
  because: The sentence is still about you.
- do: Close with *。*
  because: The statement ends here.
a: 大家好，我叫王明，是司机。
a_words:
- w: 大家
  read: Dàjiā
  means: everyone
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
- w: 是
  read: shì
  means: am
- w: 司机
  read: sījī
  means: driver
```

## The trap

Wrong: *我是护士，也学生。* Right: *我是护士，也是学生。* English goes from “also” straight to the noun, as in “a nurse and also a student”. *也* does not stand right before a noun [src:chingram-ye-errors]. *是* links you to *学生*, so it comes back after *也*. To notice it, look at the word right after *也*: here it is *是*.

## Reminders

```quarry-remind
- skill: Say where you are from
  text: After the greeting and the name comes your country, with *人*.
- skill: Say what you do
  text: '*是* and the work, with nothing for “a”: *是老师*, *是司机*.'
- skill: Say me too and you too
  text: '*也* stands before the verb here too: *也是学生*.'
- skill: Write a short hello message
  text: 'By hand, the top usually comes before the bottom: in *是* the flat box comes first.'
```

## Practice

```quarry-practice
- id: chinese-1/about-you/write-a-profile/practice/greet-the-group
  kind: pick
  q: You write your first message to a group of twenty people. Which greeting speaks to everyone?
  options:
  - 您好。
  - 大家好。
  - 老师好。
  a: 大家好。
  target: true
  why: '*大家* is “everyone”. *您* speaks to one person.'
- id: chinese-1/about-you/write-a-profile/practice/mend-the-profile
  kind: pick
  q: 'Anna is from Canada. She writes: *大家好，我叫安娜。我是加拿大。* What does the second sentence lack?'
  options:
  - '*吗* at its end'
  - '*不* before *是*'
  - '*人* at its end'
  a: '*人* at its end'
  why: '*加拿大* is the country. A person from there is *加拿大人*.'
- id: chinese-1/about-you/write-a-profile/practice/two-facts
  kind: pick
  q: Which line says “I am a doctor, and I am also a student”?
  options:
  - 我是医生，也是学生。
  - 我是医生，也学生。
  - 我是医生，是学生也。
  a: 我是医生，也是学生。
  target: true
  why: '*是* links you to *学生*, and *也* stands before *是*.'
- id: chinese-1/about-you/write-a-profile/practice/order-profile-david
  kind: order
  q: 'Put the words in order: the greeting, then the name, then the country. Hello, everyone. My name is David, and I am British.'
  tiles:
  - 是
  - 大卫
  - 大家好
  - 英国人
  - 叫
  - 我
  a: 大家好，我叫大卫，是英国人。
  why: '*我叫* opens the facts, and *是英国人* follows without a second *我*.'
- id: chinese-1/about-you/write-a-profile/practice/type-everyone-david
  kind: type
  q: Your name is David, *大卫*. Write “Hello, everyone. My name is David” in seven characters, with *大家* and *叫*.
  a: 大家好，我叫大卫。
  read: Dàjiā hǎo, wǒ jiào Dàwèi
  target: true
  why: The greeting, a comma, *我叫* and the name.
- id: chinese-1/about-you/write-a-profile/practice/type-also-a-student
  kind: type
  q: David has written *我是工程师，* and he is also a student. Write the rest of his sentence in four characters, with *也*, *是* and *学生*.
  a: 也是学生。
  read: Yě shì xuésheng
  target: true
  why: '*也*, the verb *是*, and the noun.'
- id: chinese-1/about-you/write-a-profile/practice/hear-engineer
  kind: hear
  q: Write what you hear. Somebody says what his work is and what it is not.
  sentence: chinese-1/about-you/write-a-profile/say/engineer-not-teacher
  why: The second half begins with *不是*, said *bú shì*.
- id: chinese-1/about-you/write-a-profile/practice/write-shi-bu
  kind: write
  q: 'Write by hand: am, not. *是* has nine strokes. The top is a flat box: a line down, a bar that turns down, a bar inside and a bar that closes it. Below it come a long bar, a line down, a short bar to its right, a slant to the left and a long slant to the right. *不* has four: a bar, a slant to the left, a line down and a short slant on the right.'
  chars:
  - c: 是
    read: shì
    means: am, are, is
  - c: 不
    read: bù
    means: not
  why: Both go from top to bottom. In *是* the long slant to the right comes last.
- id: chinese-1/about-you/write-a-profile/practice/write-zhong-guo
  kind: write
  q: 'Write by hand: China. *中* has four strokes: a short line down, a bar that turns down, a bar that closes the box, and a long line down through the middle. *国* has eight: the left side, then a bar that turns down for the top and the right side. Inside come a bar, a bar, a line down, a bar and a dot. The bar at the bottom closes the frame.'
  chars:
  - c: 中
    read: zhōng
    means: middle
  - c: 国
    read: guó
    means: country
  why: In *中* the long line comes last. In *国* the frame is closed last.
- id: chinese-1/about-you/write-a-profile/practice/say-canadian-and-teacher
  kind: say
  q: 'Say it aloud, with *我* once and *是* twice: I am Canadian, and I am a teacher. Then write a profile of your own on paper, with Anna''s first message as your model: *大家好*, your name, your country and your work. Read it aloud.'
  sentence: chinese-1/about-you/write-a-profile/say/canadian-and-teacher
  why: '*是* falls both times. Pause at the comma.'
```

## Flash cards

```quarry-flash
- id: chinese-1/about-you/write-a-profile/flash/everyone
  q: everyone
  a: 大家
  target: a
  read: dàjiā
- id: chinese-1/about-you/write-a-profile/flash/hello-everyone
  q: 大家好
  a: hello, everyone
  target: q
  read: dàjiā hǎo
- id: chinese-1/about-you/write-a-profile/flash/name-and-country
  q: 我叫大卫，是英国人。
  a: My name is David, and I am British.
  target: q
  read: Wǒ jiào Dàwèi, shì Yīngguórén
- id: chinese-1/about-you/write-a-profile/flash/two-facts
  q: 我是护士，也是学生。
  a: I am a nurse, and I am also a student.
  target: q
  read: Wǒ shì hùshi, yě shì xuésheng
- id: chinese-1/about-you/write-a-profile/flash/i-am-chinese
  q: I am Chinese. Five characters you can write by hand
  a: 我是中国人。
  target: a
  read: Wǒ shì Zhōngguórén
```

## Quick checks

```quarry-quick
- id: chinese-1/about-you/write-a-profile/quick/second-wo
  q: '*我叫大卫，是英国人。* Does the second part need *我*?'
  a: No.
  why: It is clear from the first part who is meant.
  cite: wheatley-unit-1
- id: chinese-1/about-you/write-a-profile/quick/last-stroke
  q: You write *国* by hand. Which stroke comes last?
  a: The bar at the bottom.
  why: The inside is written before the frame is closed.
  cite: wheatley-characters-1
```
