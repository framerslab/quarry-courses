---
id: e396038e-8f72-52f5-9fb8-c1212ef0d702
slug: write-a-profile
title: Write a short profile of yourself
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: japanese-1/about-you/write-a-profile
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
  - id: wikipedia-furigana
    publisher: Wikipedia
    title: Furigana
    url: https://en.wikipedia.org/wiki/Furigana
    accessed: "2027-01-01"
    license: Creative Commons Attribution-ShareAlike. Cited for facts, in our own words.
    section: the opening paragraph
  - id: wiktionary-nihon
    publisher: Wiktionary
    title: 日本
    url: https://en.wiktionary.org/wiki/%E6%97%A5%E6%9C%AC
    accessed: "2027-01-01"
    license: CC BY-SA 4.0. Cited for facts, in our own words.
    section: the two characters and their meanings; Japanese, etymology
---

# Write a short profile of yourself

## In plain words

A short profile can have five parts: *はじめまして*, your name, where you are from, what you do, and *よろしくお願いします* at the end. You know them all. *お願いします*, *onegaishimasu*, is the word you have read in hiragana, and here it has a kanji.

Kanji are characters that carry meaning [src:irodori-l3]. The small kana over a kanji give its sound [src:wikipedia-furigana].

You write your first three today. Each is a word by itself: *人*, *ひと*, is “person”, *日*, *ひ*, is “sun” or “day”, and *本*, *ほん*, is “book”. Together they make *日本人*, *nihonjin*, “a Japanese person”. You know its first part as a whole word, *日本*, *にほん*.

## The pattern

```quarry-pattern
slots:
- name: opening
  say: はじめまして
  gloss: how do you do
- name: name
  say: アンナです
  gloss: I am Anna
- name: place
  say: カナダから来ました
  read: カナダからきました
  gloss: I am from Canada
- name: work
  say: 看護師です
  read: かんごしです
  gloss: I am a nurse
- name: close
  say: よろしくお願いします
  read: よろしくおねがいします
  gloss: pleased to meet you
note: Five short sentences, and a circle after each.
```

## Sentences

```quarry-sentences
- id: japanese-1/about-you/write-a-profile/say/hello-anna
  say: はじめまして。アンナです。
  words:
  - w: はじめまして
    means: how do you do
  - w: アンナ
    means: Anna
  - w: です
    means: am
  means: How do you do? I am Anna.
  note: Say *hajimemashite. Anna desu.*
- id: japanese-1/about-you/write-a-profile/say/canada-nurse
  say: カナダから来ました。看護師です。
  words:
  - w: カナダ
    means: Canada
  - w: から
    means: from
  - w: 来ました
    read: きました
    means: came
  - w: 看護師
    read: かんごし
    means: nurse
  - w: です
    means: am
  means: I am from Canada. I am a nurse.
  note: Say *Kanada kara kimashita. Kangoshi desu.*
- id: japanese-1/about-you/write-a-profile/say/pleased
  say: よろしくお願いします。
  words:
  - w: よろしく
    means: well, kindly
  - w: お願いします
    read: おねがいします
    means: please, I ask
  means: Pleased to meet you.
  note: Say *yoroshiku onegaishimasu*. It closes the profile.
- id: japanese-1/about-you/write-a-profile/say/saki-japanese
  say: さきさんは日本人です。
  words:
  - w: さき
    means: Saki
  - w: さん
    means: (polite, after a name)
  - w: は
    means: as for
  - w: 日本人
    read: にほんじん
    means: Japanese person
  - w: です
    means: is
  means: Saki is Japanese.
  note: Say *Saki-san wa nihonjin desu*.
- id: japanese-1/about-you/write-a-profile/say/ben-profile
  say: はじめまして。ベンです。アメリカから来ました。会社員です。よろしくお願いします。
  words:
  - w: はじめまして
    means: how do you do
  - w: ベン
    means: Ben
  - w: です
    means: am
  - w: アメリカ
    means: the United States
  - w: から
    means: from
  - w: 来ました
    read: きました
    means: came
  - w: 会社員
    read: かいしゃいん
    means: company employee
  - w: です
    means: am
  - w: よろしく
    means: well, kindly
  - w: お願いします
    read: おねがいします
    means: please, I ask
  means: How do you do? I am Ben. I am from the United States. I am a company employee. Pleased to meet you.
  note: Say *hajimemashite. Ben desu. Amerika kara kimashita. Kaishain desu. Yoroshiku onegaishimasu.*
```

## Why it works

In *日本* the first character stands for “sun” and the second for “origin”: the place where the sun comes from [src:wiktionary-nihon]. One kanji can have several sounds [src:irodori-l3]. *人*, *ひと*, is the word “person” by itself, and after the name of a country the same character is *人*, *じん* [src:imabi-geography].

*日本から来ました* and *日本人です* say two things. The first names the place a person comes from [src:irodori-l3], and the second the nationality [src:imabi-geography]. One does not always follow from the other.

## The rule

Open with *はじめまして* and close with *よろしくお願いします* [src:irodori-l3]. Give your name, your place and your work in between, each in a short sentence with its circle. Leave out *私は*: a profile is about its writer, so it is clear [src:irodori-l3]. Add *人*, *じん*, to the name of a country, and for most countries you have the nationality [src:imabi-geography].

## Table

```quarry-table
caption: Three kanji
reads:
  人: ひと
head:
- Kanji
- Said by itself
- Meaning by itself
- In a word
rows:
- - 人
  - '*hito*'
  - person
  - 日本人
- - 日
  - '*hi*'
  - sun, day
  - 日本
- - 本
  - '*hon*'
  - book
  - 日本
target:
- 0
- 3
```

## Dialogue

```quarry-dialogue
title: A new group chat for a class
lines:
- who: Anna
  say: はじめまして。アンナです。カナダから来ました。看護師です。よろしくお願いします。
  words:
  - w: はじめまして
    means: how do you do
  - w: アンナ
    means: Anna
  - w: です
    means: am
  - w: カナダ
    means: Canada
  - w: から
    means: from
  - w: 来ました
    read: きました
    means: came
  - w: 看護師
    read: かんごし
    means: nurse
  - w: です
    means: am
  - w: よろしく
    means: well, kindly
  - w: お願いします
    read: おねがいします
    means: please, I ask
  means: How do you do? I am Anna. I am from Canada. I am a nurse. Pleased to meet you.
- who: Maria
  say: はじめまして。マリアです。フィリピンから来ました。教師です。よろしくお願いします。
  words:
  - w: はじめまして
    means: how do you do
  - w: マリア
    means: Maria
  - w: です
    means: am
  - w: フィリピン
    means: the Philippines
  - w: から
    means: from
  - w: 来ました
    read: きました
    means: came
  - w: 教師
    read: きょうし
    means: teacher
  - w: です
    means: am
  - w: よろしく
    means: well, kindly
  - w: お願いします
    read: おねがいします
    means: please, I ask
  means: How do you do? I am Maria. I am from the Philippines. I am a teacher. Pleased to meet you.
- who: Aoi
  say: アンナさん、マリアさん、はじめまして。あおいです。よろしくお願いします。
  words:
  - w: アンナ
    means: Anna
  - w: さん
    means: (polite, after a name)
  - w: マリア
    means: Maria
  - w: さん
    means: (polite, after a name)
  - w: はじめまして
    means: how do you do
  - w: あおい
    means: Aoi
  - w: です
    means: am
  - w: よろしく
    means: well, kindly
  - w: お願いします
    read: おねがいします
    means: please, I ask
  means: How do you do, Anna and Maria? I am Aoi. Pleased to meet you.
- who: Maria
  say: あおいさん、こちらこそ、よろしくお願いします。
  words:
  - w: あおい
    means: Aoi
  - w: さん
    means: (polite, after a name)
  - w: こちらこそ
    means: I am the one, likewise
  - w: よろしく
    means: well, kindly
  - w: お願いします
    read: おねがいします
    means: please, I ask
  means: The pleasure is mine, Aoi.
```

## Worked example

```quarry-example
id: japanese-1/about-you/write-a-profile/example/write-a-profile-for-a-club
title: Write a profile for a club
q: Your name is Maria. You are from Ireland, *アイルランド*, *Airurando*, and you are a student. What do you write to the members of your new club?
steps:
- do: Open with *はじめまして。* and your name with *です。*
  because: The members do not know you yet. Your own name has no *さん*.
- do: Add your country with *から来ました。*
  because: '*から* stands after the country.'
- do: Add your work with *です。*
  because: A student is *学生*, with no word for “a”.
- do: Close with *よろしくお願いします。*
  because: It is the usual end of a first introduction.
a: はじめまして。マリアです。アイルランドから来ました。学生です。よろしくお願いします。
a_words:
- w: はじめまして
  means: how do you do
- w: マリア
  means: Maria
- w: です
  means: am
- w: アイルランド
  means: Ireland
- w: から
  means: from
- w: 来ました
  read: きました
  means: came
- w: 学生
  read: がくせい
  means: student
- w: です
  means: am
- w: よろしく
  means: well, kindly
- w: お願いします
  read: おねがいします
  means: please, I ask
```

## The trap

Too heavy: *私はベンです。私はアメリカから来ました。私は会社員です。* Better: *ベンです。アメリカから来ました。会社員です。* In English, three short sentences like these would each begin with “I”. In Japanese you need not say what is clear already, and it is more natural to leave it out [src:irodori-l3]. To notice it, count your *私は*. A short profile needs none.

## Reminders

```quarry-remind
- skill: Meet someone for the first time
  text: '*はじめまして* and *よろしくお願いします* stand at the two ends, as in your first introduction.'
- skill: Write a short message
  text: Each part ends with the small circle, and no space follows it.
- skill: Say where you are from
  text: The place comes first, and *から来ました* follows.
- skill: Say what you do
  text: Your work and *です* make a whole sentence.
```

## Practice

```quarry-practice
- id: japanese-1/about-you/write-a-profile/practice/kanji-for-person
  kind: pick
  q: Which kanji means “person”?
  options:
  - 日
  - 人
  - 本
  a: 人
  target: true
  why: '*人*, *ひと*, has two strokes that lean on each other.'
  reads:
    人: ひと
- id: japanese-1/about-you/write-a-profile/practice/lighter-profile
  kind: pick
  q: Two lines from a profile say the same. Which one reads more naturally?
  options:
  - 私はベンです。私は会社員です。
  - ベンです。会社員です。
  a: ベンです。会社員です。
  target: true
  why: The profile is Ben's, so nobody needs *私は* twice.
- id: japanese-1/about-you/write-a-profile/practice/order-profile
  kind: order
  q: 'Put Anna''s profile in the order of this lesson''s pattern: the opening, the name, the place, the work, the close.'
  tiles:
  - 看護師です
  - よろしくお願いします
  - アンナです
  - はじめまして
  - カナダから来ました
  a: はじめまして。アンナです。カナダから来ました。看護師です。よろしくお願いします。
  why: Who you are comes before where you are from and what you do.
- id: japanese-1/about-you/write-a-profile/practice/type-whole-profile
  kind: type
  q: Your name is Aoi, written in hiragana. You are from Canada, *カナダ*, and you are a student, *gakusei*. Write your whole profile in the order of this lesson's pattern. Use the same opening and the same close, *kara* and *kimashita* for the country, and no word for “I”.
  a: はじめまして。あおいです。カナダから来ました。学生です。よろしくお願いします。
  read: はじめまして あおい です カナダ から きました がくせい です よろしく おねがいします
  target: true
  why: Five short sentences, five circles.
- id: japanese-1/about-you/write-a-profile/practice/type-nihonjin
  kind: type
  q: '*日本* is Japan, *Nihon*. Add the kanji for “person” and write “a Japanese person”, said *nihonjin*.'
  a: 日本人
  read: にほんじん
  target: true
  why: The country, and then *人*, *じん*.
- id: japanese-1/about-you/write-a-profile/practice/hear-pleased
  kind: hear
  q: Write what you hear, in hiragana or in Latin letters.
  sentence: japanese-1/about-you/write-a-profile/say/pleased
  why: The phrase that closes an introduction.
- id: japanese-1/about-you/write-a-profile/practice/hear-hello-anna
  kind: hear
  q: Write what you hear. The name comes from abroad, so it is written in katakana. Hiragana and Latin letters are fine too.
  sentence: japanese-1/about-you/write-a-profile/say/hello-anna
  why: The opening of a first meeting, and then a name.
- id: japanese-1/about-you/write-a-profile/practice/write-hito-hi-hon
  kind: write
  q: 'Write by hand the three characters of “a Japanese person”: *日*, *本*, *人*. *日* has four strokes: a line down on the left, a line across the top and down the right side, a bar in the middle, and a bar that closes the bottom. *本* has five: a bar, a line down through it, a slant to the lower left, a slant to the lower right, and a short bar across the foot. *人* has two: a long slant to the lower left, and a slant to the lower right that begins on it.'
  chars:
  - c: 日
    read: ひ
    means: sun, day
  - c: 本
    read: ほん
    means: book
  - c: 人
    read: ひと
    means: person
  why: The box of *日* is closed last. In *本* the long line comes before the two slants.
- id: japanese-1/about-you/write-a-profile/practice/say-ben-profile
  kind: say
  q: Read Ben's profile aloud. Then say your own, with your name, your place and your work.
  sentence: japanese-1/about-you/write-a-profile/say/ben-profile
  why: A short rest at each circle.
- id: japanese-1/about-you/write-a-profile/practice/say-saki-japanese
  kind: say
  q: 'Say it aloud: Saki is Japanese.'
  sentence: japanese-1/about-you/write-a-profile/say/saki-japanese
  why: 'Five beats: *ni-ho-n-ji-n*.'
```

## Flash cards

```quarry-flash
- id: japanese-1/about-you/write-a-profile/flash/pleased
  q: pleased to meet you, at the end of a profile
  a: よろしくお願いします。
  target: a
  read: よろしく おねがいします
- id: japanese-1/about-you/write-a-profile/flash/japanese-person
  q: 日本人
  a: a Japanese person
  target: q
  read: にほんじん
- id: japanese-1/about-you/write-a-profile/flash/hello-anna
  q: How do you do? I am Anna.
  a: はじめまして。アンナです。
  target: a
- id: japanese-1/about-you/write-a-profile/flash/sun
  q: 日
  a: sun, day, by itself
  target: q
  read: ひ
- id: japanese-1/about-you/write-a-profile/flash/book
  q: 本
  a: book, by itself
  target: q
  read: ほん
```

## Quick checks

```quarry-quick
- id: japanese-1/about-you/write-a-profile/quick/several-sounds
  q: '*人* is *hito* by itself and *jin* in *nihonjin*. Is that unusual for a kanji?'
  a: No.
  why: One kanji often has more than one sound. The word tells you which one.
  cite: irodori-l3
- id: japanese-1/about-you/write-a-profile/quick/add-jin
  q: You know the name of a country. What do you add to name the nationality?
  a: '*人*, *じん*.'
  why: '*日本* becomes *日本人*.'
  cite: imabi-geography
- id: japanese-1/about-you/write-a-profile/quick/sun-and-origin
  q: What do the two characters of *日本* stand for?
  a: “Sun” and “origin”.
  why: The name says where the sun comes from.
  cite: wiktionary-nihon
```
