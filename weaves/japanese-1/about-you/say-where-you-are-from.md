---
id: d74e1348-8a9f-577d-98b0-7716ca3bb7c7
slug: say-where-you-are-from
title: Say where you are from
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: japanese-1/about-you/say-where-you-are-from
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: imabi-geography
    publisher: IMABI
    title: World Geography
    url: https://imabi.org/countries-languages/
    accessed: "2027-01-01"
    license: © IMABI. Cited for facts, in our own words.
    section: country names in katakana; 人 after a country; the note on 日本
  - id: irodori-l3
    publisher: The Japan Foundation
    title: 'Irodori: Japanese for Life in Japan, Starter, lesson 3'
    url: https://www.irodori.jpf.go.jp/assets/data/starter/pdf/X_L03.pdf
    accessed: "2027-01-01"
    license: © The Japan Foundation. Cited for facts, in our own words.
    section: 'the self-introductions; Grammar Notes 1 to 5: です and は, から来ました, the question with は？, か, さん and the word for you, も; Japanese characters'
  - id: nhk-lesson-3
    publisher: NHK World-Japan
    title: 'Easy Japanese, lesson 3: I''m from Vietnam'
    url: https://www3.nhk.or.jp/nhkworld/lesson/en/lessons/03.html
    accessed: "2027-01-01"
    license: © NHK. Cited for facts, in our own words.
    section: Key Phrase, with the question どちらからですか; Bonus Phrase, そうですか
  - id: tofugu-ka
    publisher: Tofugu
    title: 'Particle か: A Marker of the Unknown'
    url: https://www.tofugu.com/japanese-grammar/particle-ka/
    accessed: "2027-01-01"
    license: © Tofugu LLC. Cited for facts, in our own words.
    section: か for Asking Questions
---

# Say where you are from

## In plain words

To say where you are from, name the place and add *から来ました*. *カナダから来ました*, *Kanada kara kimashita*, means “I am from Canada.” Word by word it is “Canada, from, came” [src:irodori-l3].

To ask politely, say *どちらから来ましたか*, *dochira kara kimashita ka*. *どちら* is “where”, and it is the polite word for it [src:nhk-lesson-3]. *か* at the end, with a rising voice, makes the sentence a question [src:tofugu-ka] [src:irodori-l3].

Most names of countries are written in katakana [src:imabi-geography], the letters you will learn later. The notes give their sound.

## The pattern

```quarry-pattern
slots:
- name: place
  say: カナダ
  gloss: Canada
- name: from
  say: から
  gloss: from
- name: came
  say: 来ました
  read: きました
  gloss: came
note: The place first, then *kara*, then *kimashita*.
sentence: japanese-1/about-you/say-where-you-are-from/say/from-canada
```

## Sentences

```quarry-sentences
- id: japanese-1/about-you/say-where-you-are-from/say/from-canada
  say: カナダから来ました。
  words:
  - w: カナダ
    means: Canada
  - w: から
    means: from
  - w: 来ました
    read: きました
    means: came
  means: I am from Canada.
  note: Say *Kanada kara kimashita*.
- id: japanese-1/about-you/say-where-you-are-from/say/where-from
  say: どちらから来ましたか。
  words:
  - w: どちら
    means: where (polite)
  - w: から
    means: from
  - w: 来ました
    read: きました
    means: came
  - w: か
    means: (makes a question)
  means: Where are you from?
  note: Say *dochira kara kimashita ka*. Polite, and the voice rises on *ka*.
- id: japanese-1/about-you/say-where-you-are-from/say/from-america
  say: アメリカから来ました。
  words:
  - w: アメリカ
    means: the United States
  - w: から
    means: from
  - w: 来ました
    read: きました
    means: came
  means: I am from the United States.
  note: Say *Amerika kara kimashita*.
- id: japanese-1/about-you/say-where-you-are-from/say/from-osaka
  say: 大阪から来ました。
  words:
  - w: 大阪
    read: おおさか
    means: Osaka
  - w: から
    means: from
  - w: 来ました
    read: きました
    means: came
  means: I am from Osaka.
  note: Say *Oosaka kara kimashita*. A city takes the place of the country.
- id: japanese-1/about-you/say-where-you-are-from/say/from-japan
  say: 日本から来ました。
  words:
  - w: 日本
    read: にほん
    means: Japan
  - w: から
    means: from
  - w: 来ました
    read: きました
    means: came
  means: I am from Japan.
  note: Say *Nihon kara kimashita*.
- id: japanese-1/about-you/say-where-you-are-from/say/and-you-ben
  say: ベンさんは？
  words:
  - w: ベン
    means: Ben
  - w: さん
    means: (polite, after a name)
  - w: は
    means: as for
  means: And you, Ben?
  note: Say *Ben-san wa*, with a rising voice. After *dochira kara kimashita ka* it asks Ben where he is from.
- id: japanese-1/about-you/say-where-you-are-from/say/anna-where-from
  say: アンナさんはどちらから来ましたか。
  words:
  - w: アンナ
    means: Anna
  - w: さん
    means: (polite, after a name)
  - w: は
    means: as for
  - w: どちら
    means: where (polite)
  - w: から
    means: from
  - w: 来ました
    read: きました
    means: came
  - w: か
    means: (makes a question)
  means: Where are you from, Anna?
  note: Say *Anna-san wa dochira kara kimashita ka*.
```

## Why it works

*来ました* is “came”. The sentence says that you came from there, so it suits a talk away from that place. Learn *から来ました* as one phrase [src:irodori-l3]. You will also hear it shorter: *カナダからです*, and as a question *どちらからですか* [src:nhk-lesson-3].

*日本*, Japan, has two readings, *にほん* and *にっぽん*, *Nippon*. Both are right, and in speech *にほん* is the more frequent one [src:imabi-geography].

## The rule

Say the place, then *から*, then *来ました*. The place can be a country or a city [src:irodori-l3]. *から* stands after the place [src:irodori-l3], where English puts “from” in front. To ask, put *どちら* where the place would be and end with *か*. The voice rises at the end [src:irodori-l3]. To ask the next person the same thing, say the name, *さん* and *は？* [src:irodori-l3].

## Table

```quarry-table
caption: Some countries
head:
- In English
- In Japanese
- Said
rows:
- - Canada
  - カナダ
  - '*Kanada*'
- - the United States
  - アメリカ
  - '*Amerika*'
- - Britain
  - イギリス
  - '*Igirisu*'
- - Ireland
  - アイルランド
  - '*Airurando*'
- - Australia
  - オーストラリア
  - '*Oosutoraria*'
- - New Zealand
  - ニュージーランド
  - '*Nyuujiirando*'
- - India
  - インド
  - '*Indo*'
- - the Philippines
  - フィリピン
  - '*Firipin*'
- - Japan
  - 日本
  - '*Nihon*'
target:
- 1
```

## Dialogue

```quarry-dialogue
title: Before a class in Tokyo
lines:
- who: Tanaka
  say: みなさん、こんばんは。
  words:
  - w: みなさん
    means: everyone
  - w: こんばんは
    means: good evening
  means: Good evening, everyone.
- who: Tanaka
  say: アンナさんはどちらから来ましたか。
  words:
  - w: アンナ
    means: Anna
  - w: さん
    means: (polite, after a name)
  - w: は
    means: as for
  - w: どちら
    means: where (polite)
  - w: から
    means: from
  - w: 来ました
    read: きました
    means: came
  - w: か
    means: (makes a question)
  means: Where are you from, Anna?
- who: Anna
  say: カナダから来ました。
  words:
  - w: カナダ
    means: Canada
  - w: から
    means: from
  - w: 来ました
    read: きました
    means: came
  means: I am from Canada.
- who: Tanaka
  say: ベンさんは？
  words:
  - w: ベン
    means: Ben
  - w: さん
    means: (polite, after a name)
  - w: は
    means: as for
  means: And you, Ben?
- who: Ben
  say: アメリカから来ました。たなかさんは？
  words:
  - w: アメリカ
    means: the United States
  - w: から
    means: from
  - w: 来ました
    read: きました
    means: came
  - w: たなか
    means: Tanaka
  - w: さん
    means: (polite, after a name)
  - w: は
    means: as for
  means: I am from the United States. And you, Ms. Tanaka?
- who: Tanaka
  say: 大阪から来ました。
  words:
  - w: 大阪
    read: おおさか
    means: Osaka
  - w: から
    means: from
  - w: 来ました
    read: きました
    means: came
  means: I am from Osaka.
```

## Worked example

```quarry-example
id: japanese-1/about-you/say-where-you-are-from/example/answer-with-your-country
title: Answer with your country
q: You are from Ireland, *アイルランド*, *Airurando*. At a class in Tokyo someone asks you *どちらから来ましたか。* What do you answer?
steps:
- do: 'Put your country where *どちら* stood: *アイルランド*.'
  because: The answer has the order of the question.
- do: Keep *から来ました*.
  because: The question and the answer share these words.
- do: Leave out *か*.
  because: '*か* belongs to the question, and you are telling.'
a: アイルランドから来ました。
a_words:
- w: アイルランド
  means: Ireland
- w: から
  means: from
- w: 来ました
  read: きました
  means: came
```

## The trap

Wrong: *からカナダ来ました。* Right: *カナダから来ました。* English says “from Canada”, so *から* wants to come first. In Japanese it follows the place [src:irodori-l3]. To notice it, begin with the name of the place. *から* belongs to the word in front of it.

## Reminders

```quarry-remind
- skill: Ask someone's name
  text: '*ベンさんは？* is built like *お名前は？*: a topic, *は* and a rising voice, with the rest unsaid.'
- skill: Say your name
  text: As in *アンナです*, no word for “I” is needed when it is clear who is meant.
```

## Practice

```quarry-practice
- id: japanese-1/about-you/say-where-you-are-from/practice/place-of-kara
  kind: pick
  q: Which sentence says “I am from the United States”?
  options:
  - からアメリカ来ました。
  - アメリカから来ました。
  a: アメリカから来ました。
  target: true
  why: '*から* follows the place.'
- id: japanese-1/about-you/say-where-you-are-from/practice/answer-where
  kind: pick
  q: Someone asks *どちらから来ましたか。* Which answer tells them?
  options:
  - たなかです。
  - どちらから来ましたか。
  - 大阪から来ました。
  a: 大阪から来ました。
  target: true
  why: The question asks for a place, and *大阪* is one.
- id: japanese-1/about-you/say-where-you-are-from/practice/pass-it-on
  kind: pick
  q: Anna has told the class where she is from. You know Ben's name. Which words pass the question on to him?
  options:
  - ベンさんは？
  - ベンさん、こんばんは。
  - ベンです。
  a: ベンさんは？
  target: true
  why: 'The name, *さん* and *は* with a rising voice: “And you, Ben?”'
- id: japanese-1/about-you/say-where-you-are-from/practice/order-where-from
  kind: order
  q: Ask politely where someone is from, and begin with the word for “where”. The tiles are *dochira*, *ka*, *kara* and *kimashita*.
  tiles:
  - か
  - 来ました
  - どちら
  - から
  a: どちらから来ましたか。
  why: “Where” stands in the place of the country, and *か* comes last.
- id: japanese-1/about-you/say-where-you-are-from/practice/order-anna
  kind: order
  q: Ask Anna where she is from, and begin with her name. The tiles are *Anna*, *dochira*, *ka*, *kara*, *kimashita*, *san* and *wa*.
  tiles:
  - から
  - は
  - どちら
  - アンナ
  - か
  - さん
  - 来ました
  a: アンナさんはどちらから来ましたか。
  why: The name with *さん* and *は* opens, and the question follows as you know it.
- id: japanese-1/about-you/say-where-you-are-from/practice/type-from-canada
  kind: type
  q: You are from Canada, *カナダ*, *Kanada*. Write “I am from Canada” in the order of this lesson's pattern, with *kara* and *kimashita* and no word for “I”.
  a: カナダから来ました。
  read: カナダ から きました
  target: true
  why: The place, *から*, *来ました*. Hiragana and Latin letters are fine for the name.
- id: japanese-1/about-you/say-where-you-are-from/practice/hear-where-from
  kind: hear
  q: Write what you hear, in hiragana or in Latin letters.
  sentence: japanese-1/about-you/say-where-you-are-from/say/where-from
  why: '*どちら* opens the question, and *か* closes it.'
- id: japanese-1/about-you/say-where-you-are-from/practice/hear-from-america
  kind: hear
  q: Write what you hear. The country is written in katakana. Hiragana and Latin letters are fine too.
  sentence: japanese-1/about-you/say-where-you-are-from/say/from-america
  why: The country comes first, and *から来ました* follows.
- id: japanese-1/about-you/say-where-you-are-from/practice/say-from-canada
  kind: say
  q: Say it aloud. Then say it again with your own country or city.
  sentence: japanese-1/about-you/say-where-you-are-from/say/from-canada
  why: 'One breath: the place, then *kara kimashita*.'
- id: japanese-1/about-you/say-where-you-are-from/practice/say-where-from
  kind: say
  q: 'Say it aloud, politely: Where are you from?'
  sentence: japanese-1/about-you/say-where-you-are-from/say/where-from
  why: The *i* of *shi* is hardly heard, and the voice rises on *ka*.
```

## Flash cards

```quarry-flash
- id: japanese-1/about-you/say-where-you-are-from/flash/from
  q: from, after the place
  a: から
  target: a
- id: japanese-1/about-you/say-where-you-are-from/flash/where
  q: どちら
  a: where, polite
  target: q
- id: japanese-1/about-you/say-where-you-are-from/flash/i-am-from-canada
  q: I am from Canada.
  a: カナダから来ました。
  target: a
  read: カナダ から きました
- id: japanese-1/about-you/say-where-you-are-from/flash/where-are-you-from
  q: どちらから来ましたか。
  a: Where are you from?
  target: q
  read: どちら から きました か
- id: japanese-1/about-you/say-where-you-are-from/flash/japan
  q: 日本
  a: Japan
  target: q
  read: にほん
- id: japanese-1/about-you/say-where-you-are-from/flash/came
  q: 来ました
  a: came
  target: q
  read: きました
```

## Quick checks

```quarry-quick
- id: japanese-1/about-you/say-where-you-are-from/quick/after-the-place
  q: Does *から* stand before or after the name of the place?
  a: After it.
  why: '*カナダから* is “from Canada”.'
  cite: irodori-l3
- id: japanese-1/about-you/say-where-you-are-from/quick/polite-where
  q: Why does this lesson ask with *どちら*?
  a: It is a polite word for “where”.
  why: It suits a person you have met for the first time.
  cite: nhk-lesson-3
- id: japanese-1/about-you/say-where-you-are-from/quick/two-readings
  q: You hear *Nippon* in place of *Nihon*. Is it another country?
  a: No, it is Japan too.
  why: '*日本* has two readings. In speech *にほん* is the more frequent one.'
  cite: imabi-geography
```
