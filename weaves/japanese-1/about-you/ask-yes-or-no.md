---
id: "468637b8-d66a-51a7-8bd4-a36a633c28b9"
slug: ask-yes-or-no
title: Ask a yes or no question
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: japanese-1/about-you/ask-yes-or-no
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: due-grammar-3
    publisher: University of Duisburg-Essen
    title: 'Intensive Japanese I: Grammar Notes for Lesson 3'
    url: https://www.uni-due.de/imperia/md/content/japan/grammar_3.pdf
    accessed: "2027-01-01"
    license: © University of Duisburg-Essen. Cited for facts, in our own words.
    section: "1.2, the question with ですか and How to answer a nominal question"
  - id: irodori-l3
    publisher: The Japan Foundation
    title: 'Irodori: Japanese for Life in Japan, Starter, lesson 3'
    url: https://www.irodori.jpf.go.jp/assets/data/starter/pdf/X_L03.pdf
    accessed: "2027-01-01"
    license: © The Japan Foundation. Cited for facts, in our own words.
    section: 'the self-introductions; Grammar Notes 1 to 5: です and は, から来ました, the question with は？, か, さん and the word for you, も; Japanese characters'
  - id: tofugu-desu
    publisher: Tofugu
    title: 'です: the word for politeness'
    url: https://www.tofugu.com/japanese-grammar/desu/
    accessed: "2027-01-01"
    license: © Tofugu LLC. Cited for facts, in our own words.
    section: the opening paragraphs; です With Nouns and Adjectives
  - id: tofugu-ka
    publisher: Tofugu
    title: 'Particle か: A Marker of the Unknown'
    url: https://www.tofugu.com/japanese-grammar/particle-ka/
    accessed: "2027-01-01"
    license: © Tofugu LLC. Cited for facts, in our own words.
    section: か for Asking Questions
  - id: wiktionary-chigau
    publisher: Wiktionary
    title: 違う
    url: https://en.wiktionary.org/wiki/%E9%81%95%E3%81%86
    accessed: "2027-01-01"
    license: CC BY-SA 4.0. Cited for facts, in our own words.
    section: Japanese, chigau, the meanings of the verb
---

# Ask a yes or no question

## In plain words

To turn a polite statement into a question, add *か* at the end and let your voice rise. *学生です* is “I am a student.” *学生ですか*, *gakusei desu ka*, is “Are you a student?” The words keep their order [src:tofugu-ka] [src:irodori-l3].

For yes, say *はい、そうです*, *hai, sou desu*: “Yes, that is so.” For no, say *いいえ、ちがいます*, *iie, chigaimasu*: “No, that is not so” [src:due-grammar-3].

After a no, you can add the fact: *いいえ、ちがいます。会社員です。* It tells the other person what is so.

## The pattern

```quarry-pattern
slots:
- name: what
  say: 学生
  read: がくせい
  gloss: student
- name: are
  say: です
  gloss: are
- name: question
  say: か
  gloss: makes a question
note: The statement stays whole, and *か* closes it.
sentence: japanese-1/about-you/ask-yes-or-no/say/are-you-a-student
```

## Sentences

```quarry-sentences
- id: japanese-1/about-you/ask-yes-or-no/say/are-you-a-student
  say: 学生ですか。
  words:
  - w: 学生
    read: がくせい
    means: student
  - w: です
    means: are
  - w: か
    means: (makes a question)
  means: Are you a student?
  note: Say *gakusei desu ka*, and let the voice rise.
- id: japanese-1/about-you/ask-yes-or-no/say/yes-so
  say: はい、そうです。
  words:
  - w: はい
    means: "yes"
  - w: そう
    means: so
  - w: です
    means: is
  means: Yes, that is right.
  note: Say *hai, sou desu*.
- id: japanese-1/about-you/ask-yes-or-no/say/no-different
  say: いいえ、ちがいます。
  words:
  - w: いいえ
    means: "no"
  - w: ちがいます
    means: it is different
  means: No, that is not right.
  note: Say *iie, chigaimasu*.
- id: japanese-1/about-you/ask-yes-or-no/say/are-you-ben
  say: ベンさんですか。
  words:
  - w: ベン
    means: Ben
  - w: さん
    means: (polite, after a name)
  - w: です
    means: are
  - w: か
    means: (makes a question)
  means: Are you Ben?
  note: Say *Ben-san desu ka*.
- id: japanese-1/about-you/ask-yes-or-no/say/no-employee
  say: いいえ、会社員です。
  words:
  - w: いいえ
    means: "no"
  - w: 会社員
    read: かいしゃいん
    means: company employee
  - w: です
    means: am
  means: No, I am a company employee.
  note: Say *iie, kaishain desu*. The no and the fact in one sentence.
- id: japanese-1/about-you/ask-yes-or-no/say/tanaka-nurse
  say: たなかさんは看護師ですか。
  words:
  - w: たなか
    means: Tanaka
  - w: さん
    means: (polite, after a name)
  - w: は
    means: as for
  - w: 看護師
    read: かんごし
    means: nurse
  - w: です
    means: is
  - w: か
    means: (makes a question)
  means: Is Ms. Tanaka a nurse?
  note: Say *Tanaka-san wa kangoshi desu ka*. Said to Ms. Tanaka, it means “Are you a nurse?”
```

## Why it works

English changes the order: “you are” becomes “are you”. Japanese keeps it, and *か* does the work. That is why a written question traditionally ends with the circle, *。* In messages and other informal writing you often see *？* in its place [src:tofugu-ka].

*ちがいます* comes from a verb that means “to be different” [src:wiktionary-chigau]. The two short answers belong first of all to questions with a noun [src:due-grammar-3]. When a question ends in a verb, a safe yes says the verb again [src:due-grammar-3]. To *カナダから来ましたか* it is *はい、カナダから来ました*.

## The rule

Say the statement, then *か*, with a rising voice [src:irodori-l3]. You can answer a question that ends in a noun and *ですか* with *はい、そうです* or *いいえ、ちがいます* [src:due-grammar-3]. You can also say yes with the noun, *はい、学生です*, or no with the fact, *いいえ、会社員です* [src:due-grammar-3].

## Dialogue

```quarry-dialogue
title: Two people who have only written to each other meet at a station
lines:
- who: Maria
  say: すみません、ベンさんですか。
  words:
  - w: すみません
    means: excuse me
  - w: ベン
    means: Ben
  - w: さん
    means: (polite, after a name)
  - w: です
    means: are
  - w: か
    means: (makes a question)
  means: Excuse me, are you Ben?
- who: Ben
  say: はい、そうです。マリアさんですか。
  words:
  - w: はい
    means: "yes"
  - w: そう
    means: so
  - w: です
    means: is
  - w: マリア
    means: Maria
  - w: さん
    means: (polite, after a name)
  - w: です
    means: are
  - w: か
    means: (makes a question)
  means: Yes, that is right. Are you Maria?
- who: Maria
  say: はい、マリアです。はじめまして。
  words:
  - w: はい
    means: "yes"
  - w: マリア
    means: Maria
  - w: です
    means: am
  - w: はじめまして
    means: how do you do
  means: Yes, I am Maria. How do you do?
- who: Ben
  say: はじめまして。マリアさんは学生ですか。
  words:
  - w: はじめまして
    means: how do you do
  - w: マリア
    means: Maria
  - w: さん
    means: (polite, after a name)
  - w: は
    means: as for
  - w: 学生
    read: がくせい
    means: student
  - w: です
    means: are
  - w: か
    means: (makes a question)
  means: How do you do? Are you a student, Maria?
- who: Maria
  say: いいえ、ちがいます。教師です。ベンさんは？
  words:
  - w: いいえ
    means: "no"
  - w: ちがいます
    means: it is different
  - w: 教師
    read: きょうし
    means: teacher
  - w: です
    means: am
  - w: ベン
    means: Ben
  - w: さん
    means: (polite, after a name)
  - w: は
    means: as for
  means: No, I am not. I am a teacher. And you, Ben?
- who: Ben
  say: 会社員です。
  words:
  - w: 会社員
    read: かいしゃいん
    means: company employee
  - w: です
    means: am
  means: I am a company employee.
```

## Worked example

```quarry-example
id: japanese-1/about-you/ask-yes-or-no/example/answer-a-wrong-guess
title: Answer a wrong guess
q: You are a cook, *料理人*, *ryourinin*. Someone at a party asks you *学生ですか。* How do you say that the guess is wrong, and what is so?
steps:
- do: Say *いいえ*.
  because: It is the polite “no”.
- do: Add *ちがいます*.
  because: It says that the guess is not right.
- do: 'Give the fact in a sentence of its own: *料理人です。*'
  because: The work and *です*, with no word for “I”.
a: いいえ、ちがいます。料理人です。
a_words:
- w: いいえ
  means: "no"
- w: ちがいます
  means: it is different
- w: 料理人
  read: りょうりにん
  means: cook
- w: です
  means: am
```

## The trap

Wrong: *はい、です。* Right: *はい、そうです。* English can stop at “Yes, I am”, so you want to stop at *です*. But *です* is added to a word [src:tofugu-desu], and in the wrong answer that word is missing. To notice it, listen between *はい* and *です*. *そう*, “so”, belongs there, or the noun of the question.

## Reminders

```quarry-remind
- skill: Say what you do
  text: '*学生です* and *学生ですか* are one letter apart.'
- skill: 'Read ten more hiragana: ha to mo'
  text: '*はい*, the polite “yes”, opens the answer when a guess is right.'
- skill: Read your first five hiragana
  text: '*いいえ*, “no”, opens the answer when a guess is wrong.'
```

## Practice

```quarry-practice
- id: japanese-1/about-you/ask-yes-or-no/practice/make-the-question
  kind: pick
  q: '*会社員です。* is “I am a company employee.” Which line asks “Are you a company employee?”'
  options:
  - 会社員ですか。
  - か会社員です。
  - です会社員か。
  a: 会社員ですか。
  target: true
  why: The statement keeps its order, and *か* comes last.
- id: japanese-1/about-you/ask-yes-or-no/practice/you-are-ben
  kind: pick
  q: Someone asks *ベンさんですか。* You are Ben. What do you answer?
  options:
  - いいえ、ちがいます。
  - はい、です。
  - はい、そうです。
  a: はい、そうです。
  target: true
  why: '*です* needs *そう* or your name in front of it.'
- id: japanese-1/about-you/ask-yes-or-no/practice/you-are-a-student
  kind: pick
  q: Someone asks *看護師ですか。* You are a student and not a nurse. What do you answer?
  options:
  - はい、そうです。
  - いいえ、学生です。
  - はい、学生です。
  a: いいえ、学生です。
  target: true
  why: The guess is wrong, so the answer opens with *いいえ*, and the fact follows.
- id: japanese-1/about-you/ask-yes-or-no/practice/order-are-you-ben
  kind: order
  q: Ask a stranger whether he is Ben. The tiles are *Ben*, *desu*, *ka* and *san*.
  tiles:
  - か
  - さん
  - です
  - ベン
  a: ベンさんですか。
  why: The name with *さん*, then *です*, and *か* closes the question.
- id: japanese-1/about-you/ask-yes-or-no/practice/type-add-ka
  kind: type
  q: '*学生です。* is “I am a student.” Add one letter at the end and write “Are you a student?”'
  a: 学生ですか。
  read: がくせい です か
  target: true
  why: '*か* makes the question. The circle or a question mark may follow.'
- id: japanese-1/about-you/ask-yes-or-no/practice/type-yes-so
  kind: type
  q: 'Someone asks *マリアさんですか。*, and you are Maria. Write “Yes, that is right” without the name: *hai*, the word for “so”, and *desu*.'
  a: はい、そうです。
  target: true
  why: Type *hai, sou desu*.
- id: japanese-1/about-you/ask-yes-or-no/practice/type-no-employee
  kind: type
  q: 'Someone asks *学生ですか。* You are a company employee. Write one short sentence with no word for “I”: *iie*, your work with *kaishain*, and *desu*.'
  a: いいえ、会社員です。
  read: いいえ かいしゃいん です
  target: true
  why: The no first, a comma, and then the fact.
- id: japanese-1/about-you/ask-yes-or-no/practice/hear-no-different
  kind: hear
  q: Write what you hear, in hiragana or in Latin letters.
  sentence: japanese-1/about-you/ask-yes-or-no/say/no-different
  why: '*いいえ* has three beats, and *ちがいます* has five.'
- id: japanese-1/about-you/ask-yes-or-no/practice/hear-are-you-a-student
  kind: hear
  q: Write what you hear, in hiragana or in Latin letters.
  sentence: japanese-1/about-you/ask-yes-or-no/say/are-you-a-student
  why: The voice rises on *か*.
- id: japanese-1/about-you/ask-yes-or-no/practice/say-yes-so
  kind: say
  q: 'Someone asks whether you are Ben, and you are. Say it aloud: Yes, that is right.'
  sentence: japanese-1/about-you/ask-yes-or-no/say/yes-so
  why: '*そう* is one long *so*, two beats.'
```

## Flash cards

```quarry-flash
- id: japanese-1/about-you/ask-yes-or-no/flash/question-letter
  q: the letter that makes a polite statement a question, with a rising voice
  a: か
  target: a
- id: japanese-1/about-you/ask-yes-or-no/flash/yes-so
  q: Yes, that is right. To a question with a noun
  a: はい、そうです。
  target: a
- id: japanese-1/about-you/ask-yes-or-no/flash/no-different
  q: いいえ、ちがいます。
  a: No, that is not right.
  target: q
- id: japanese-1/about-you/ask-yes-or-no/flash/so
  q: そう
  a: so, that way
  target: q
- id: japanese-1/about-you/ask-yes-or-no/flash/are-you-a-student
  q: Are you a student?
  a: 学生ですか。
  target: a
  read: がくせい です か
```

## Quick checks

```quarry-quick
- id: japanese-1/about-you/ask-yes-or-no/quick/what-moves
  q: English turns “you are” into “are you”. What does Japanese change in a polite statement to make a question?
  a: It adds *か* at the end, and the voice rises.
  why: The order of the words stays.
  cite: tofugu-ka
- id: japanese-1/about-you/ask-yes-or-no/quick/verb-question
  q: Someone asks *カナダから来ましたか。* You say yes and repeat the sentence after *はい*. What do you leave out?
  a: '*か*.'
  why: The answer is *はい、カナダから来ました。* The verb comes back, and *か* belongs to the question.
  cite: due-grammar-3
- id: japanese-1/about-you/ask-yes-or-no/quick/circle-or-mark
  q: A formal letter asks a question with *か*. Which mark traditionally ends it?
  a: The small circle.
  why: '*か* shows already that it is a question.'
  cite: tofugu-ka
```
