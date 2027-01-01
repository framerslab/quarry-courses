---
id: "6ccb8ded-78f1-5279-a905-92c17765a837"
slug: meet-at-an-event
title: Get to know someone at an event
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: chinese-1/about-you/meet-at-an-event
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: acg-noun-adjective
    publisher: AllSet Learning
    title: 'Chinese Grammar Wiki: Simple noun and adjective sentences'
    url: https://resources.allsetlearning.com/chinese/grammar/Simple_%22noun_%2B_adjective%22_sentences
    accessed: "2027-01-01"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: Structure; What 很 Really Means
  - id: apw-third-tones
    publisher: AllSet Learning
    title: 'Chinese Pronunciation Wiki: Tone changes for third tones'
    url: https://resources.allsetlearning.com/chinese/pronunciation/Tone_changes_for_third_tones
    accessed: "2027-01-01"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: Tone Change Rule for Consecutive Third Tones
  - id: chingram-pronoun-errors
    publisher: ChinGram, Palacky University Olomouc and partner universities
    title: 'Teacher''s Guide: Personal Pronouns'
    url: https://chingram.upol.cz/grammar/personal-pronouns/teachers-guide-personal-pronouns
    accessed: "2027-01-01"
    license: © ChinGram. Cited for facts, in our own words.
    section: 'Common errors, 5: pragmatic errors'
  - id: chingram-shi-errors
    publisher: ChinGram, Palacky University Olomouc and partner universities
    title: 'Teacher''s Guide: Verb 是'
    url: https://chingram.upol.cz/grammar/verb-shi-%e6%98%af-to-be/teachers-guide-%e6%98%af
    accessed: "2027-01-01"
    license: © ChinGram. Cited for facts, in our own words.
    section: Common errors, 1 omission, 2 addition, 3 wrong order; errors caused by native transfer
  - id: msu-first-meeting
    publisher: Michigan State University Libraries
    title: 'Wenying Zhou: Elementary Chinese I, Lesson 1 Dialogue 1: Meeting People for the First Time'
    url: https://openbooks.lib.msu.edu/chs101/chapter/chapter-1/
    accessed: "2027-01-01"
    license: CC BY-NC 4.0, Wenying Zhou. Cited for facts, in our own words.
    section: Grammar Notes on 姓, 贵姓, 叫 and 很高兴认识你; Culture Notes on surnames and titles
  - id: wheatley-unit-1
    publisher: MIT OpenCourseWare
    title: 'Julian K. Wheatley: Learning Chinese, unit 1'
    url: https://ocw.mit.edu/courses/res-21g-003-learning-chinese-a-foundation-course-in-mandarin-spring-2011/MITRES_21G_003S11_unit01.pdf
    accessed: "2027-01-01"
    license: Creative Commons BY-NC-SA. Cited for facts, in our own words.
    section: "1.4 yes and no questions with their answers, and pronouns left out"
---

# Get to know someone at an event

## In plain words

At an event you can use everything this unit has taught: the family name, the country and the work. One sentence is new, and it has two parts.

*高兴* is “glad”, and *我很高兴。* is “I am glad.” *我* and *很* are both low, so say *wó hěn*, as you say *ní hǎo* [src:apw-third-tones]. *认识* is “to know a person” or “to get to know”, and *我认识王明。* is “I know Wang Ming.”

Now put them together. When you have told each other your names, say *很高兴认识你。* It means “Pleased to meet you”, and word by word it is “very glad know you” [src:msu-first-meeting]. To a person you call *您*, say *很高兴认识您。* The other person can answer with the same sentence [src:msu-first-meeting].

Read the exchange once, listen to it, then take one side and say it aloud. After that, take the other.

## The pattern

```quarry-pattern
slots:
- name: very
  say: 很
  read: hěn
  gloss: very
- name: glad
  say: 高兴
  read: gāoxìng
  gloss: glad
- name: know
  say: 认识
  read: rènshi
  gloss: get to know
- name: you
  say: 你
  read: nǐ
  gloss: you
note: 'Two parts: *很高兴*, then *认识你*. With *您* in place of *你* it shows respect.'
sentence: chinese-1/about-you/meet-at-an-event/say/pleased-to-meet-you
```

## Sentences

```quarry-sentences
- id: chinese-1/about-you/meet-at-an-event/say/i-am-glad
  say: 我很高兴。
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 很
    read: hěn
    means: very
  - w: 高兴
    read: gāoxìng
    means: glad
  means: I am glad.
  note: Say wó hěn. English has no word here for *很*.
- id: chinese-1/about-you/meet-at-an-event/say/i-know-wang-ming
  say: 我认识王明。
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 认识
    read: rènshi
    means: know
  - w: 王
    read: Wáng
    means: Wang
  - w: 明
    read: Míng
    means: Ming
  means: I know Wang Ming.
  note: The second half of *认识* is light.
- id: chinese-1/about-you/meet-at-an-event/say/pleased-to-meet-you
  say: 很高兴认识你。
  words:
  - w: 很
    read: Hěn
    means: very
  - w: 高兴
    read: gāoxìng
    means: glad
  - w: 认识
    read: rènshi
    means: get to know
  - w: 你
    read: nǐ
    means: you
  means: Pleased to meet you.
- id: chinese-1/about-you/meet-at-an-event/say/pleased-polite
  say: 很高兴认识您。
  words:
  - w: 很
    read: Hěn
    means: very
  - w: 高兴
    read: gāoxìng
    means: glad
  - w: 认识
    read: rènshi
    means: get to know
  - w: 您
    read: nín
    means: you (polite)
  means: Pleased to meet you.
  note: To one person, with respect.
- id: chinese-1/about-you/meet-at-an-event/say/my-name-is-li-yours
  say: 您好，我姓李。您贵姓？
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
  - w: 姓
    read: xìng
    means: have the family name
  - w: 李
    read: Lǐ
    means: Li
  - w: 您
    read: Nín
    means: you (polite)
  - w: 贵姓
    read: guìxìng
    means: family name (polite)
  means: Hello, my family name is Li. May I ask yours?
- id: chinese-1/about-you/meet-at-an-event/say/ms-zhang-what-work
  say: 张女士，您做什么工作？
  words:
  - w: 张
    read: Zhāng
    means: Zhang
  - w: 女士
    read: nǚshì
    means: Ms.
  - w: 您
    read: nín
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
  means: Ms. Zhang, what work do you do?
- id: chinese-1/about-you/meet-at-an-event/say/an-engineer-too
  say: 你也是工程师吗？
  words:
  - w: 你
    read: Nǐ
    means: you
  - w: 也
    read: yě
    means: also
  - w: 是
    read: shì
    means: are
  - w: 工程师
    read: gōngchéngshī
    means: engineer
  - w: 吗
    read: ma
    means: (makes a question)
  means: Are you an engineer too?
- id: chinese-1/about-you/meet-at-an-event/say/a-doctor-too-pleased
  say: 我也是医生。很高兴认识你。
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 也
    read: yě
    means: also
  - w: 是
    read: shì
    means: am
  - w: 医生
    read: yīshēng
    means: doctor
  - w: 很
    read: Hěn
    means: very
  - w: 高兴
    read: gāoxìng
    means: glad
  - w: 认识
    read: rènshi
    means: get to know
  - w: 你
    read: nǐ
    means: you
  means: I am a doctor too. Pleased to meet you.
```

## Why it works

*高兴*, “glad”, is a describing word, and *是* links nouns. So *很高兴* has no *是* in it. In such a sentence *很* often does no more than link the person to the describing word, and “very” is too strong for it [src:acg-noun-adjective].

The sentence does not say who is glad. It is clear that you speak of yourself, so *我* is left out [src:wheatley-unit-1].

## The rule

Use *您* where respect is called for, and *你* where the talk is relaxed [src:chingram-pronoun-errors]. Ask *您贵姓？*, then call the person by family name and title [src:msu-first-meeting]. When you have both given your names, say *很高兴认识您。* The words can also stand in the order *认识您很高兴。* [src:msu-first-meeting]

## Dialogue

```quarry-dialogue
title: At an international event, during the break
lines:
- who: Li Na
  say: 您好，我姓李。您贵姓？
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
  - w: 姓
    read: xìng
    means: have the family name
  - w: 李
    read: Lǐ
    means: Li
  - w: 您
    read: Nín
    means: you (polite)
  - w: 贵姓
    read: guìxìng
    means: family name (polite)
  means: Hello, my family name is Li. May I ask yours?
- who: Zhang Hua
  say: 我姓张，叫张华。李女士，您好。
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
  - w: 叫
    read: jiào
    means: am called
  - w: 张
    read: Zhāng
    means: Zhang
  - w: 华
    read: Huá
    means: Hua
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
  means: My family name is Zhang, and my whole name is Zhang Hua. Hello, Ms. Li.
- who: Li Na
  say: 张先生，很高兴认识您。
  words:
  - w: 张
    read: Zhāng
    means: Zhang
  - w: 先生
    read: xiānsheng
    means: Mr.
  - w: 很
    read: hěn
    means: very
  - w: 高兴
    read: gāoxìng
    means: glad
  - w: 认识
    read: rènshi
    means: get to know
  - w: 您
    read: nín
    means: you (polite)
  means: Mr. Zhang, pleased to meet you.
- who: Zhang Hua
  say: 很高兴认识您。您做什么工作？
  words:
  - w: 很
    read: Hěn
    means: very
  - w: 高兴
    read: gāoxìng
    means: glad
  - w: 认识
    read: rènshi
    means: get to know
  - w: 您
    read: nín
    means: you (polite)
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
  means: Pleased to meet you. What work do you do?
- who: Li Na
  say: 我是医生。您也是医生吗？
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
  - w: 您
    read: Nín
    means: you (polite)
  - w: 也
    read: yě
    means: also
  - w: 是
    read: shì
    means: are
  - w: 医生
    read: yīshēng
    means: doctor
  - w: 吗
    read: ma
    means: (makes a question)
  means: I am a doctor. Are you a doctor too?
- who: Zhang Hua
  say: 不是，我是工程师。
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
  means: No, I am an engineer.
- who: Li Na
  say: 您是哪国人？
  words:
  - w: 您
    read: Nín
    means: you (polite)
  - w: 是
    read: shì
    means: are
  - w: 哪
    read: nǎ
    means: which
  - w: 国
    read: guó
    means: country
  - w: 人
    read: rén
    means: person
  means: What country are you from?
- who: Zhang Hua
  say: 我是加拿大人。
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
  means: I am Canadian.
```

## Worked example

```quarry-example
id: chinese-1/about-you/meet-at-an-event/example/answer-a-polite-stranger
title: Answer a polite stranger
q: 'You are Wang Ming, *王明*. A woman at an event says: *您好，我姓李。您贵姓？* Give your family name and your whole name. Then call her by name and title, and say that you are pleased to meet her.'
steps:
- do: 'Give your family name, then the whole name: *我姓王，叫王明。*'
  because: '*您贵姓？* asks for the family name, and the whole name can follow it.'
- do: Call her *李女士*.
  because: Her family name is *李*, and the title stands after it.
- do: Add *很高兴认识您。*
  because: She said *您* to you, and *您* shows the same respect to her.
a: 我姓王，叫王明。李女士，很高兴认识您。
a_words:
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
- w: 李
  read: Lǐ
  means: Li
- w: 女士
  read: nǚshì
  means: Ms.
- w: 很
  read: hěn
  means: very
- w: 高兴
  read: gāoxìng
  means: glad
- w: 认识
  read: rènshi
  means: get to know
- w: 您
  read: nín
  means: you (polite)
```

## The trap

Wrong: *我是高兴认识你。* Right: *很高兴认识你。* “I am glad” has “am” in it, so *是* comes to mind. *是* links nouns, and *高兴* is a describing word [src:chingram-shi-errors]. To notice it, ask what follows: a country or a kind of work takes *是*, and a feeling such as “glad” usually has *很* in front of it.

## Reminders

```quarry-remind
- skill: Give your family name and use a title
  text: '*您贵姓？* opens the talk, and the answer gives you the name for *先生* or *女士*.'
- skill: Say where you are from
  text: '*您是哪国人？* asks for the country, and the answer ends in *人*.'
- skill: Say what you do
  text: '*您做什么工作？* asks for the work. You can answer with *我是* and the word for yours.'
- skill: Say me too and you too
  text: '*也* finds what you share: *您也是医生吗？*'
- skill: Say no
  text: '*不是* puts a guess right, and then you say what is so.'
```

## Practice

```quarry-practice
- id: chinese-1/about-you/meet-at-an-event/practice/answer-pleased
  kind: pick
  q: 'You have both given your names, and the other person says: *很高兴认识你。* What can you answer?'
  options:
  - 不对。
  - 很高兴认识你。
  - 您贵姓？
  a: 很高兴认识你。
  target: true
  why: You can say the same sentence back. The names are known already, so *您贵姓？* does not fit.
- id: chinese-1/about-you/meet-at-an-event/practice/greet-by-her-work
  kind: pick
  q: You meet your new teacher, a woman named *王华*, *Wáng Huá*. Which greeting uses her work as the title?
  options:
  - 老师王，您好。
  - 王女士，您好。
  - 王老师，您好。
  a: 王老师，您好。
  target: true
  why: '*老师* stands after the family name, as *先生* and *女士* do. *王女士* is polite too, but it does not name her work.'
- id: chinese-1/about-you/meet-at-an-event/practice/what-did-you-ask
  kind: pick
  q: 'Mr. Zhang answers: *我是加拿大人。* What did you ask him?'
  options:
  - 您贵姓？
  - 您做什么工作？
  - 您是哪国人？
  a: 您是哪国人？
  target: true
  why: The answer names a country with *人*.
- id: chinese-1/about-you/meet-at-an-event/practice/order-pleased
  kind: order
  q: 'Put the words in order: Pleased to meet you.'
  tiles:
  - 认识
  - 你
  - 高兴
  - 很
  a: 很高兴认识你。
  accept:
  - 认识你很高兴。
  why: '*很高兴* first, then whom you have got to know. The two halves can also change places: *认识你很高兴。*'
- id: chinese-1/about-you/meet-at-an-event/practice/order-li-yours
  kind: order
  q: 'Put the words in order: first the greeting, then your family name, then the question. Hello, my family name is Li. May I ask yours?'
  tiles:
  - 贵姓
  - 我
  - 您好
  - 李
  - 您
  - 姓
  a: 您好，我姓李。您贵姓？
  why: You give your own family name before you ask for the other.
- id: chinese-1/about-you/meet-at-an-event/practice/type-pleased-polite
  kind: type
  q: Write “Pleased to meet you” to one person, with respect. Write six characters. Begin with *很高兴*, and use *认识*.
  a: 很高兴认识您。
  read: Hěn gāoxìng rènshi nín
  target: true
  why: '*您* takes the place of *你*.'
- id: chinese-1/about-you/meet-at-an-event/practice/type-is-she-a-doctor
  kind: type
  q: 'Ask Ms. Zhang, *张女士*, whether she is a doctor. Write eight characters: her name and title first, then *您*, *是*, this unit''s word for “doctor”, and *吗*.'
  a: 张女士，您是医生吗？
  read: Zhāng nǚshì, nín shì yīshēng ma
  target: true
  why: The name and title call the person. Then come the statement and *吗*.
- id: chinese-1/about-you/meet-at-an-event/practice/hear-engineer-too
  kind: hear
  q: Write what you hear. It is a question about someone's work.
  sentence: chinese-1/about-you/meet-at-an-event/say/an-engineer-too
  why: '*你* rises before the low *也*, and *吗* closes the question.'
- id: chinese-1/about-you/meet-at-an-event/practice/say-li-yours
  kind: say
  q: 'You are Ms. Li. Say it aloud, with *我姓* and *您贵姓*: Hello, my family name is Li. May I ask yours?'
  sentence: chinese-1/about-you/meet-at-an-event/say/my-name-is-li-yours
  why: '*姓* falls and *李* is low. Then *您* rises, and *贵姓* falls twice.'
- id: chinese-1/about-you/meet-at-an-event/practice/say-pleased
  kind: say
  q: 'Say it aloud, with *你* at the end: Pleased to meet you.'
  sentence: chinese-1/about-you/meet-at-an-event/say/pleased-to-meet-you
  why: '*很* is low and *高* is high. *认* falls, and *识* is light.'
```

## Flash cards

```quarry-flash
- id: chinese-1/about-you/meet-at-an-event/flash/glad
  q: 高兴
  a: glad
  target: q
  read: gāoxìng
- id: chinese-1/about-you/meet-at-an-event/flash/get-to-know
  q: 认识
  a: to know a person, to get to know
  target: q
  read: rènshi
- id: chinese-1/about-you/meet-at-an-event/flash/pleased
  q: Pleased to meet you. To one person, with *你*
  a: 很高兴认识你。
  target: a
  read: Hěn gāoxìng rènshi nǐ
- id: chinese-1/about-you/meet-at-an-event/flash/pleased-polite
  q: Pleased to meet you. With respect
  a: 很高兴认识您。
  target: a
  read: Hěn gāoxìng rènshi nín
- id: chinese-1/about-you/meet-at-an-event/flash/li-and-yours
  q: 您好，我姓李。您贵姓？
  a: Hello, my family name is Li. May I ask yours?
  target: q
  read: Nín hǎo, wǒ xìng Lǐ. Nín guìxìng
```

## Quick checks

```quarry-quick
- id: chinese-1/about-you/meet-at-an-event/quick/say-it-back
  q: Someone you met a moment ago says *很高兴认识您。* Can you answer with the same sentence?
  a: Yes.
  why: Saying it back is a usual reply.
  cite: msu-first-meeting
- id: chinese-1/about-you/meet-at-an-event/quick/no-shi
  q: Why is there no *是* in front of *高兴*?
  a: '*高兴* is a describing word, and *是* links nouns.'
  why: A describing word usually takes a word such as *很* in front of it.
  cite: acg-noun-adjective
```
