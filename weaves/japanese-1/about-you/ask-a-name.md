---
id: b7b163bd-45c8-5806-ba6d-cb46367e2b15
slug: ask-a-name
title: Ask someone's name
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: japanese-1/about-you/ask-a-name
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: irodori-l3
    publisher: The Japan Foundation
    title: 'Irodori: Japanese for Life in Japan, Starter, lesson 3'
    url: https://www.irodori.jpf.go.jp/assets/data/starter/pdf/X_L03.pdf
    accessed: "2027-01-01"
    license: © The Japan Foundation. Cited for facts, in our own words.
    section: 'the self-introductions; Grammar Notes 1 to 5: です and は, から来ました, the question with は？, か, さん and the word for you, も; Japanese characters'
  - id: tofugu-sumimasen
    publisher: Tofugu
    title: Sumimasen
    url: https://www.tofugu.com/japanese/sumimasen/
    accessed: "2027-01-01"
    license: © Tofugu LLC. Cited for facts, in our own words.
    section: How To Use Sumimasen, 1, 2 and 4
  - id: wikipedia-honorifics
    publisher: Wikipedia
    title: Japanese honorifics
    url: https://en.wikipedia.org/wiki/Japanese_honorifics
    accessed: "2027-01-01"
    license: Creative Commons Attribution-ShareAlike. Cited for facts, in our own words.
    section: San; O- and go- prefix
---

# Ask someone's name

## In plain words

To ask a person's name, say *お名前は？*, *onamae wa*. It means “What is your name?”, and word by word it is “as for your name?” The rest of the question stays unsaid, and a rising voice asks it [src:irodori-l3].

*お名前* is “your name”, with a polite *お* in front of *名前*, *namae*, “name” [src:irodori-l3]. *は* marks what you are talking about. It is written *ha* and said *wa* [src:irodori-l3].

When you know the name, say it with *さん* after it: *さきさん*, *Saki-san*. *さん* shows respect, and it fits women and men [src:irodori-l3].

## The pattern

```quarry-pattern
slots:
- name: what
  say: お名前
  read: おなまえ
  gloss: your name
- name: topic
  say: は
  gloss: as for
note: The voice rises on *wa*. In writing, a question mark shows it.
sentence: japanese-1/about-you/ask-a-name/say/your-name
```

## Sentences

```quarry-sentences
- id: japanese-1/about-you/ask-a-name/say/your-name
  say: お名前は？
  words:
  - w: お名前
    read: おなまえ
    means: your name
  - w: は
    means: as for
  means: What is your name?
  note: Say *onamae wa*, and let the voice rise at the end.
- id: japanese-1/about-you/ask-a-name/say/excuse-me-name
  say: すみません、お名前は？
  words:
  - w: すみません
    means: excuse me
  - w: お名前
    read: おなまえ
    means: your name
  - w: は
    means: as for
  means: Excuse me, what is your name?
  note: Say *sumimasen, onamae wa*. *すみません* gets the attention of a person you do not know.
- id: japanese-1/about-you/ask-a-name/say/i-am-saki
  say: さきです。
  words:
  - w: さき
    means: Saki
  - w: です
    means: am
  means: I am Saki.
  note: Say *Saki desu*. The answer about yourself has no *さん*.
- id: japanese-1/about-you/ask-a-name/say/good-morning-saki
  say: さきさん、おはようございます。
  words:
  - w: さき
    means: Saki
  - w: さん
    means: (polite, after a name)
  - w: おはよう
    means: good morning
  - w: ございます
    means: (makes it polite)
  means: Good morning, Saki.
  note: Say *Saki-san, ohayou gozaimasu*.
- id: japanese-1/about-you/ask-a-name/say/thank-you-anna
  say: アンナさん、ありがとうございます。
  words:
  - w: アンナ
    means: Anna
  - w: さん
    means: (polite, after a name)
  - w: ありがとう
    means: thanks
  - w: ございます
    means: (makes it polite)
  means: Thank you, Anna.
  note: Say *Anna-san, arigatou gozaimasu*.
- id: japanese-1/about-you/ask-a-name/say/good-evening-tanaka
  say: たなかさん、こんばんは。
  words:
  - w: たなか
    means: Tanaka
  - w: さん
    means: (polite, after a name)
  - w: こんばんは
    means: good evening
  means: Good evening, Ms. Tanaka.
  note: Say *Tanaka-san, konbanwa*. To a man it is the same, and the English is “Mr. Tanaka”.
```

## Why it works

English usually asks a whole question: “What is your name?” Japanese can name the topic with *は* and stop there, because the other person knows what you want to hear. You need not say what the situation makes clear [src:irodori-l3].

*すみません* has several uses. Here it is “excuse me”, a polite way to get the attention of a stranger [src:tofugu-sumimasen]. It also says “I am sorry”, and sometimes it thanks a person who has taken trouble for you [src:tofugu-sumimasen].

## The rule

Ask *お名前は？* with a rising voice. Answer with your name and *です*. Put *さん* after another person's name, and never after your own [src:irodori-l3]. *お* shows respect for the owner of the name, so leave it off when you speak of your own [src:wikipedia-honorifics]. You can now greet and thank the person by name.

## Dialogue

```quarry-dialogue
title: Name tags at a cooking class
lines:
- who: Tanaka
  say: こんにちは。お名前は？
  words:
  - w: こんにちは
    means: hello
  - w: お名前
    read: おなまえ
    means: your name
  - w: は
    means: as for
  means: Hello. What is your name?
- who: Anna
  say: アンナです。
  words:
  - w: アンナ
    means: Anna
  - w: です
    means: am
  means: I am Anna.
- who: Tanaka
  say: アンナさん、どうぞ。
  words:
  - w: アンナ
    means: Anna
  - w: さん
    means: (polite, after a name)
  - w: どうぞ
    means: here you are
  means: Here you are, Anna.
- who: Anna
  say: ありがとうございます。すみません、お名前は？
  words:
  - w: ありがとう
    means: thanks
  - w: ございます
    means: (makes it polite)
  - w: すみません
    means: excuse me
  - w: お名前
    read: おなまえ
    means: your name
  - w: は
    means: as for
  means: Thank you. Excuse me, what is your name?
- who: Tanaka
  say: たなかです。
  words:
  - w: たなか
    means: Tanaka
  - w: です
    means: am
  means: I am Tanaka.
- who: Anna
  say: たなかさん、ありがとうございます。
  words:
  - w: たなか
    means: Tanaka
  - w: さん
    means: (polite, after a name)
  - w: ありがとう
    means: thanks
  - w: ございます
    means: (makes it polite)
  means: Thank you, Ms. Tanaka.
```

## Worked example

```quarry-example
id: japanese-1/about-you/ask-a-name/example/ask-the-person-beside-you
title: Ask the person beside you
q: You sit down at a language evening beside a person you have never met. You would like to know the name. What do you say?
steps:
- do: Open with *すみません*.
  because: It is a polite “excuse me” to a person you do not know.
- do: 'Say what you are asking about: *お名前*.'
  because: The name belongs to the other person, so it takes the polite *お*.
- do: Add *は* and let your voice rise.
  because: The rising voice makes it a question, and the rest stays unsaid.
a: すみません、お名前は？
a_words:
- w: すみません
  means: excuse me
- w: お名前
  read: おなまえ
  means: your name
- w: は
  means: as for
```

## The trap

Wrong: *お名前はさきです。* about yourself. Right: *さきです。* You have heard *お名前* in the question, so it is tempting to hand it back. But *お* shows respect for the owner of the name [src:wikipedia-honorifics], and here the owner is you. To notice it, ask whose name you are talking about. If it is yours, the name and *です* are enough.

## Reminders

```quarry-remind
- skill: Say your name
  text: 'The answer to *お名前は？* is the sentence you know: your name and *です*.'
- skill: Say hello
  text: '*おはようございます* or *こんばんは* can follow a name with *さん*.'
```

## Practice

```quarry-practice
- id: japanese-1/about-you/ask-a-name/practice/ask-the-name
  kind: pick
  q: You want to know the name of the person beside you. What do you say?
  options:
  - '*hajimemashite*'
  - '*onamae wa*'
  - '*douzo*'
  a: '*onamae wa*'
  why: '*お名前は？* asks for the name. *はじめまして* opens a first meeting, and *どうぞ* offers something.'
- id: japanese-1/about-you/ask-a-name/practice/own-answer
  kind: pick
  q: Someone asks *お名前は？* Your name is Aoi. What do you answer?
  options:
  - お名前はあおいです。
  - あおいさんです。
  - あおいです。
  a: あおいです。
  target: true
  why: '*お* and *さん* are for other people. Your name and *です* are the answer.'
- id: japanese-1/about-you/ask-a-name/practice/thank-ben
  kind: pick
  q: A new colleague, Ben, holds the door for you. How do you thank him politely, by name?
  options:
  - ベンさん、ありがとうございます。
  - ベン、ありがとう。
  - ベンさん、どうぞ。
  a: ベンさん、ありがとうございます。
  target: true
  why: His name takes *さん*, and the polite thanks follow. *ベン、ありがとう* is for a close friend.
- id: japanese-1/about-you/ask-a-name/practice/order-excuse-me
  kind: order
  q: Get the attention of a stranger first, and then ask the name. The tiles are *onamae*, *sumimasen* and *wa*.
  tiles:
  - は
  - すみません
  - お名前
  a: すみません、お名前は？
  why: '*すみません* comes first. *は* follows the word it marks.'
- id: japanese-1/about-you/ask-a-name/practice/type-the-question
  kind: type
  q: 'Write the short question of this lesson, “What is your name?”: the polite word for “your name” and the letter that is said *wa*, and nothing more.'
  a: お名前は？
  read: おなまえ は
  target: true
  why: Type *onamae*, then *ha* for the letter *は*.
- id: japanese-1/about-you/ask-a-name/practice/type-tanaka-morning
  kind: type
  q: It is eight in the morning, and your neighbor Tanaka comes down the stairs. Write the name in hiragana with *san*, and then the polite greeting of the morning.
  a: たなかさん、おはようございます。
  target: true
  why: The name with *さん*, a comma, and the greeting.
- id: japanese-1/about-you/ask-a-name/practice/hear-excuse-me-name
  kind: hear
  q: Write what you hear, in hiragana or in Latin letters.
  sentence: japanese-1/about-you/ask-a-name/say/excuse-me-name
  why: '*すみません*, and then the question with *お名前*.'
- id: japanese-1/about-you/ask-a-name/practice/hear-thank-you-anna
  kind: hear
  q: Write what you hear. The name comes from abroad, so it is written in katakana. Hiragana and Latin letters are fine too.
  sentence: japanese-1/about-you/ask-a-name/say/thank-you-anna
  why: A name, *さん*, and the polite thanks.
- id: japanese-1/about-you/ask-a-name/practice/say-your-name
  kind: say
  q: 'Say it aloud: What is your name?'
  sentence: japanese-1/about-you/ask-a-name/say/your-name
  why: Five beats, four in *o-na-ma-e* and one in *wa*, and the voice rises on *wa*.
- id: japanese-1/about-you/ask-a-name/practice/say-good-morning-saki
  kind: say
  q: 'Say it aloud, politely: Good morning, Saki.'
  sentence: japanese-1/about-you/ask-a-name/say/good-morning-saki
  why: '*さん* has two beats, *sa-n*.'
```

## Flash cards

```quarry-flash
- id: japanese-1/about-you/ask-a-name/flash/your-name
  q: What is your name?
  a: お名前は？
  target: a
  read: おなまえ は
- id: japanese-1/about-you/ask-a-name/flash/san
  q: さん
  a: a polite word after another person's name
  target: q
- id: japanese-1/about-you/ask-a-name/flash/excuse-me
  q: excuse me, to a person you do not know
  a: すみません
  target: a
- id: japanese-1/about-you/ask-a-name/flash/wa
  q: は
  a: the mark of the topic, said *wa*
  target: q
- id: japanese-1/about-you/ask-a-name/flash/own-name
  q: name, when it is your own
  a: 名前
  target: a
  read: なまえ
```

## Quick checks

```quarry-quick
- id: japanese-1/about-you/ask-a-name/quick/how-a-question
  q: '*お名前は？* has no word for “what”. How does the other person hear that it is a question?'
  a: The voice rises at the end.
  why: You name the topic and leave the rest unsaid.
  cite: irodori-l3
- id: japanese-1/about-you/ask-a-name/quick/man-or-woman
  q: You have two neighbors called Tanaka, a woman and a man. Does *たなかさん* change?
  a: No.
  why: '*さん* serves for both, where English has “Ms.” and “Mr.”'
  cite: irodori-l3
- id: japanese-1/about-you/ask-a-name/quick/whose-name
  q: Why does *お* stand in front of *名前* when you ask, and not when you answer?
  a: It shows respect for the owner of the name, and you do not show that to yourself.
  why: The name you ask about belongs to the other person.
  cite: wikipedia-honorifics
```
