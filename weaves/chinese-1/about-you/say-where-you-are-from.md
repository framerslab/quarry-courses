---
id: e87bf5a3-03ed-501d-82c8-48d2ec6df43e
slug: say-where-you-are-from
title: Say where you are from
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: chinese-1/about-you/say-where-you-are-from
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: acg-shi
    publisher: AllSet Learning
    title: 'Chinese Grammar Wiki: Connecting nouns with 是'
    url: https://resources.allsetlearning.com/chinese/grammar/Connecting_nouns_with_%22shi%22
    accessed: "2027-01-01"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: Basic Usage; Other Uses of 是
  - id: apw-spelling
    publisher: AllSet Learning
    title: 'Chinese Pronunciation Wiki: Pinyin spelling rules'
    url: https://resources.allsetlearning.com/chinese/pronunciation/Pinyin_spelling_rules
    accessed: "2027-01-01"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: Capitalize Proper Nouns in Pinyin
  - id: chingram-na
    publisher: ChinGram, Palacky University Olomouc and partner universities
    title: Interrogative pronoun 哪
    url: https://chingram.upol.cz/grammar/interrogative-pronoun-na-%e5%93%aa-which
    accessed: "2027-01-01"
    license: © ChinGram. Cited for facts, in our own words.
    section: Question; Function 2, asking about nationality
  - id: msu-where-from
    publisher: Michigan State University Libraries
    title: 'Wenying Zhou: Elementary Chinese I, Lesson 1 Dialogue 2: Where are you from?'
    url: https://openbooks.lib.msu.edu/chs101/chapter/lesson-2b-talk-about-professions/
    accessed: "2027-01-01"
    license: CC BY-NC 4.0, Wenying Zhou. Cited for facts, in our own words.
    section: Grammar Notes on 是 and 哪; Culture Notes on asking for origins and on the names of countries
  - id: wheatley-unit-3
    publisher: MIT OpenCourseWare
    title: 'Julian K. Wheatley: Learning Chinese, unit 3'
    url: https://ocw.mit.edu/courses/res-21g-003-learning-chinese-a-foundation-course-in-mandarin-spring-2011/MITRES_21G_003S11_unit03.pdf
    accessed: "2027-01-01"
    license: Creative Commons BY-NC-SA. Cited for facts, in our own words.
    section: "3.3 nationality; Appendix: countries and nationalities"
---

# Say where you are from

## In plain words

To say where you are from, say *我是*, then your country, then *人*. *我是美国人。* means “I am American”, and word by word it is “I am United States person”.

*是* is “am”, “are” and “is” in one word. It links two nouns, and its form never changes [src:acg-shi]. *人* turns the name of a country into a person from there [src:wheatley-unit-3]: *中国* is China, and *中国人* is a Chinese person.

To ask, say *你是哪国人？* *哪* is “which” and *国* is “country”, so the question is “you are which country person” [src:msu-where-from].

## The pattern

```quarry-pattern
slots:
- name: who
  say: 我
  read: wǒ
  gloss: I
- name: link
  say: 是
  read: shì
  gloss: am
- name: country
  say: 美国
  read: Měiguó
  gloss: the United States
- name: person
  say: 人
  read: rén
  gloss: person
note: The country and *人* together name a person from there.
sentence: chinese-1/about-you/say-where-you-are-from/say/i-am-american
```

## Sentences

```quarry-sentences
- id: chinese-1/about-you/say-where-you-are-from/say/i-am-american
  say: 我是美国人。
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 是
    read: shì
    means: am
  - w: 美国人
    read: Měiguórén
    means: American (person)
  means: I am American.
- id: chinese-1/about-you/say-where-you-are-from/say/which-country
  say: 你是哪国人？
  words:
  - w: 你
    read: Nǐ
    means: you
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
  note: '*哪* is low, and *国* rises.'
- id: chinese-1/about-you/say-where-you-are-from/say/i-am-chinese
  say: 我是中国人。
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 是
    read: shì
    means: am
  - w: 中国人
    read: Zhōngguórén
    means: Chinese (person)
  means: I am Chinese.
- id: chinese-1/about-you/say-where-you-are-from/say/i-am-british-and-you
  say: 我是英国人。你呢？
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 是
    read: shì
    means: am
  - w: 英国人
    read: Yīngguórén
    means: British (person)
  - w: 你
    read: Nǐ
    means: you
  - w: 呢
    read: ne
    means: and what about
  means: I am British. And you?
- id: chinese-1/about-you/say-where-you-are-from/say/anna-is-canadian
  say: 安娜是加拿大人。
  words:
  - w: 安娜
    read: Ānnà
    means: Anna
  - w: 是
    read: shì
    means: is
  - w: 加拿大人
    read: Jiānádàrén
    means: Canadian (person)
  means: Anna is Canadian.
  note: '*是* again, here for “is”.'
- id: chinese-1/about-you/say-where-you-are-from/say/which-country-polite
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
  note: To one person, with respect.
```

## Why it works

*美国*, *英国* and *中国* all end in *国*, “country”. *加拿大* copies the sound of “Canada” and does without *国* [src:msu-where-from]. The table has four more countries. If yours is not there, look up its Chinese name and add *人*.

In pinyin the name of a country opens with a capital, *Měiguó*, as a person's name does [src:apw-spelling]. You may also hear the question with *něi*. It is another way to say *哪*, common in talk [src:chingram-na], and this course writes *nǎ*.

## The rule

Say the person, then *是*, then the country with *人* [src:msu-where-from]. *是* stays the same after *我*, after *你* and after a name [src:acg-shi]. It links nouns. A describing word such as *好*, “good”, does not usually follow it [src:acg-shi]. To ask, put *哪国* where the country will stand in the answer [src:chingram-na].

## Table

```quarry-table
caption: Countries and the people from there
head:
- In English
- The country
- A person from there
rows:
- - the United States
  - 美国
  - 美国人
- - China
  - 中国
  - 中国人
- - Britain
  - 英国
  - 英国人
- - Canada
  - 加拿大
  - 加拿大人
- - Australia
  - 澳大利亚
  - 澳大利亚人
- - Ireland
  - 爱尔兰
  - 爱尔兰人
- - India
  - 印度
  - 印度人
- - South Africa
  - 南非
  - 南非人
target:
- 1
- 2
```

## Dialogue

```quarry-dialogue
title: A break between two lessons
lines:
- who: Li Na
  say: 你好，我叫李娜。你叫什么名字？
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
  - w: 李
    read: Lǐ
    means: Li
  - w: 娜
    read: Nà
    means: Na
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
  means: Hello, my name is Li Na. What is your name?
- who: Anna
  say: 我叫安娜。你是哪国人？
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
  means: My name is Anna. What country are you from?
- who: Li Na
  say: 我是中国人。你呢？
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 是
    read: shì
    means: am
  - w: 中国人
    read: Zhōngguórén
    means: Chinese (person)
  - w: 你
    read: Nǐ
    means: you
  - w: 呢
    read: ne
    means: and what about
  means: I am Chinese. And you?
- who: Anna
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
- who: Li Na
  say: 大卫呢？
  words:
  - w: 大卫
    read: Dàwèi
    means: David
  - w: 呢
    read: ne
    means: and what about
  means: And David?
- who: Anna
  say: 大卫是英国人。
  words:
  - w: 大卫
    read: Dàwèi
    means: David
  - w: 是
    read: shì
    means: is
  - w: 英国人
    read: Yīngguórén
    means: British (person)
  means: David is British.
```

## Worked example

```quarry-example
id: chinese-1/about-you/say-where-you-are-from/example/answer-with-your-country
title: Answer with your country
q: David is from Britain. Someone asks him *你是哪国人？* What does he answer?
steps:
- do: Begin with *我是*.
  because: The question is about him, and *是* keeps its form.
- do: 'Put his country where *哪国* stood: *英国*.'
  because: The answer has the order of the question.
- do: 'Keep *人* at the end: *我是英国人。*'
  because: '*英国* is the country, and *英国人* is a person from there.'
a: 我是英国人。
a_words:
- w: 我
  read: Wǒ
  means: I
- w: 是
  read: shì
  means: am
- w: 英国人
  read: Yīngguórén
  means: British (person)
```

## The trap

Wrong: *我是美国。* Right: *我是美国人。* English has one word, “American”, so it is tempting to stop when the country is named. *是* says that the first noun is the second one, so without *人* you say that you are a country [src:msu-where-from]. To notice it, listen to the end: the last word is *人*.

## Reminders

```quarry-remind
- skill: Say your name
  text: '*我是美国人* has the order of *我叫安娜*: the person, the verb, and the rest.'
- skill: Ask someone's name
  text: '*哪* stands where the answer will stand, as *什么* does in *你叫什么名字？*'
```

## Practice

```quarry-practice
- id: chinese-1/about-you/say-where-you-are-from/practice/i-am-chinese
  kind: pick
  q: Which sentence says “I am Chinese”?
  options:
  - 我是中国。
  - 我是中国人。
  - 我叫中国人。
  a: 我是中国人。
  target: true
  why: '*中国* is the country, and *中国人* is a person from there. *我叫* gives a name.'
- id: chinese-1/about-you/say-where-you-are-from/practice/ask-the-country
  kind: pick
  q: You want to know what country someone is from. What do you ask?
  options:
  - 你叫什么名字？
  - 你好。
  - 你是哪国人？
  a: 你是哪国人？
  target: true
  why: '*哪国* is “which country”.'
- id: chinese-1/about-you/say-where-you-are-from/practice/am-or-ten
  kind: pick
  q: '*shì* is “am, are, is”, and *shí* is “ten”. What does the voice do on *shì*?'
  options:
  - falls
  - rises
  a: falls
  why: The mark drops from left to right, so the voice falls.
- id: chinese-1/about-you/say-where-you-are-from/practice/order-which-country
  kind: order
  q: 'Put the words in order, *你* first: What country are you from?'
  tiles:
  - 国
  - 是
  - 人
  - 哪
  - 你
  a: 你是哪国人？
  why: The person, *是*, then *哪国* in the place of the country, and *人*.
- id: chinese-1/about-you/say-where-you-are-from/practice/order-anna
  kind: order
  q: 'Put the words in order, the name first: Anna is Canadian.'
  tiles:
  - 加拿大人
  - 安娜
  - 是
  a: 安娜是加拿大人。
  why: '*是* stands between the two nouns and links them.'
- id: chinese-1/about-you/say-where-you-are-from/practice/type-canadian
  kind: type
  q: '*加拿大* is Canada. Write the word for a person from Canada, in four characters.'
  a: 加拿大人
  read: Jiānádàrén
  target: true
  why: The name of the country, then *人*.
- id: chinese-1/about-you/say-where-you-are-from/practice/type-i-am-british
  kind: type
  q: David is from Britain, *英国*. Write what he says, “I am British”, in five characters, with *是*.
  a: 我是英国人。
  read: Wǒ shì Yīngguórén
  target: true
  why: '*我是*, the country, and *人* at the end.'
- id: chinese-1/about-you/say-where-you-are-from/practice/hear-which-country
  kind: hear
  q: Write what you hear. It is a question to one person, with respect.
  sentence: chinese-1/about-you/say-where-you-are-from/say/which-country-polite
  why: '*您* rises, *是* falls and *哪* is low. *国* and *人* both rise.'
- id: chinese-1/about-you/say-where-you-are-from/practice/say-i-am-american
  kind: say
  q: 'Say it aloud, with *我是*: I am American. Then say it again with your own country.'
  sentence: chinese-1/about-you/say-where-you-are-from/say/i-am-american
  why: '*是* falls. *人* rises and closes the sentence.'
- id: chinese-1/about-you/say-where-you-are-from/practice/say-which-country
  kind: say
  q: 'Say it aloud, beginning with *你*: What country are you from?'
  sentence: chinese-1/about-you/say-where-you-are-from/say/which-country
  why: Stay low on *哪*, then let *国* and *人* rise.
```

## Flash cards

```quarry-flash
- id: chinese-1/about-you/say-where-you-are-from/flash/am-are-is
  q: am, are, is
  a: 是
  target: a
  read: shì
- id: chinese-1/about-you/say-where-you-are-from/flash/which
  q: 哪
  a: which
  target: q
  read: nǎ
- id: chinese-1/about-you/say-where-you-are-from/flash/country
  q: 国
  a: country
  target: q
  read: guó
- id: chinese-1/about-you/say-where-you-are-from/flash/i-am-american
  q: I am American.
  a: 我是美国人。
  target: a
  read: Wǒ shì Měiguórén
- id: chinese-1/about-you/say-where-you-are-from/flash/a-chinese-person
  q: 中国人
  a: a Chinese person
  target: q
  read: Zhōngguórén
- id: chinese-1/about-you/say-where-you-are-from/flash/what-country
  q: What country are you from? To one person, with *你*
  a: 你是哪国人？
  target: a
  read: Nǐ shì nǎ guó rén
```

## Quick checks

```quarry-quick
- id: chinese-1/about-you/say-where-you-are-from/quick/same-form
  q: '*是* can follow *我*, *你* and a name. Does its form change?'
  a: No.
  why: One form serves every person, where English has “am”, “are” and “is”.
  cite: acg-shi
- id: chinese-1/about-you/say-where-you-are-from/quick/country-to-person
  q: You know the Chinese name of a country. What do you add for a person from there?
  a: '*人*, “person”.'
  why: '*中国* becomes *中国人*, and the others go the same way.'
  cite: wheatley-unit-3
```
