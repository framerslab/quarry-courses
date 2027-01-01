---
id: c9b72e7c-5edb-547b-94db-45068403ad7e
slug: say-you-too
title: Say me too and you too
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: chinese-1/about-you/say-you-too
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: acg-ye
    publisher: AllSet Learning
    title: 'Chinese Grammar Wiki: The also adverb 也'
    url: https://resources.allsetlearning.com/chinese/grammar/The_%22also%22_adverb_%22ye%22
    accessed: "2027-01-01"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: 也 with Verb Phrases; Expressing Me Too with 也
  - id: apw-four-tones
    publisher: AllSet Learning
    title: 'Chinese Pronunciation Wiki: Four tones'
    url: https://resources.allsetlearning.com/chinese/pronunciation/Four_tones
    accessed: "2027-01-01"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: First Tone to Fourth Tone, and Updated Tone Diagram
  - id: apw-third-tones
    publisher: AllSet Learning
    title: 'Chinese Pronunciation Wiki: Tone changes for third tones'
    url: https://resources.allsetlearning.com/chinese/pronunciation/Tone_changes_for_third_tones
    accessed: "2027-01-01"
    license: Creative Commons, non-commercial, with attribution. Cited for facts, in our own words.
    section: Tone Change Rule for Consecutive Third Tones
  - id: chingram-ye
    publisher: ChinGram, Palacky University Olomouc and partner universities
    title: Adverb 也
    url: https://chingram.upol.cz/grammar/uber%ef%bc%9aadverb-ye-%e4%b9%9f-also-too
    accessed: "2027-01-01"
    license: © ChinGram. Cited for facts, in our own words.
    section: Structure; Functions, the fixed answer 我也是
---

# Say me too and you too

## In plain words

To say that the same is so for you, put *也*, “also”, between the person and the verb [src:chingram-ye]. *我是学生。* is “I am a student.” *我也是学生。* is “I am a student too.”

The short reply is *我也是*, “Me too” [src:chingram-ye].

In a sentence with two parts about the same person, you can leave that person out of the second part: *我不是英国人，也不是美国人。* [src:chingram-ye] The one *我* serves both parts.

*我* and *也* are both low, so *我* rises: *wó yě* [src:apw-third-tones]. The same happens in *你也*, said *ní yě*. *也* itself stays low before *是*, because *是* falls [src:apw-four-tones].

## The pattern

```quarry-pattern
slots:
- name: who
  say: 我
  read: wǒ
  gloss: I
- name: also
  say: 也
  read: yě
  gloss: also
- name: link
  say: 是
  read: shì
  gloss: am
- name: what
  say: 学生
  read: xuésheng
  gloss: student
note: '*也* stands after the person and before the verb.'
sentence: chinese-1/about-you/say-you-too/say/a-student-too
```

## Sentences

```quarry-sentences
- id: chinese-1/about-you/say-you-too/say/a-student-too
  say: 我也是学生。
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
  - w: 学生
    read: xuésheng
    means: student
  means: I am a student too.
  note: Say wó yě, with a rise and then a low tone.
- id: chinese-1/about-you/say-you-too/say/me-too
  say: 我也是。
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
  means: Me too.
- id: chinese-1/about-you/say-you-too/say/are-you-american-too
  say: 你也是美国人吗？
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
  - w: 美国人
    read: Měiguórén
    means: American (person)
  - w: 吗
    read: ma
    means: (makes a question)
  means: Are you American too?
  note: Say ní yě.
- id: chinese-1/about-you/say-you-too/say/david-too
  say: 我是英国人，大卫也是英国人。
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
  - w: 大卫
    read: Dàwèi
    means: David
  - w: 也
    read: yě
    means: also
  - w: 是
    read: shì
    means: is
  - w: 英国人
    read: Yīngguórén
    means: British (person)
  means: I am British, and David is British too.
- id: chinese-1/about-you/say-you-too/say/not-a-teacher-either
  say: 我也不是老师。
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 也
    read: yě
    means: also
  - w: 不
    read: bù
    means: not
  - w: 是
    read: shì
    means: am
  - w: 老师
    read: lǎoshī
    means: teacher
  means: I am not a teacher either.
- id: chinese-1/about-you/say-you-too/say/coming-too
  say: 我明天也来。
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 明天
    read: míngtiān
    means: tomorrow
  - w: 也
    read: yě
    means: also
  - w: 来
    read: lái
    means: come
  means: I am coming tomorrow too.
  note: Keep *也* low, then let *来* rise.
- id: chinese-1/about-you/say-you-too/say/neither
  say: 我不是英国人，也不是美国人。
  words:
  - w: 我
    read: Wǒ
    means: I
  - w: 不
    read: bù
    means: not
  - w: 是
    read: shì
    means: am
  - w: 英国人
    read: Yīngguórén
    means: British (person)
  - w: 也
    read: yě
    means: also
  - w: 不
    read: bù
    means: not
  - w: 是
    read: shì
    means: am
  - w: 美国人
    read: Měiguórén
    means: American (person)
  means: I am not British, and I am not American either.
  note: The second part is still about *我*, so *我* is not said again.
```

## Why it works

English often puts “too” at the end, and after “not” the word changes to “either”. Chinese has the one word *也* for both, in the one place [src:acg-ye].

*我也是* also answers a sentence that has another verb [src:chingram-ye]. A friend says *我明天来。*, and you can say *我也是。* You can also repeat the verb: *我也来。*

## The rule

Put *也* after the person and before the verb [src:chingram-ye]. To say “not either”, put *也* in front of *不*: *我也不是老师。* [src:chingram-ye] *也* never closes a sentence. So *我也* alone is not complete, and *我也是* is [src:acg-ye].

## Dialogue

```quarry-dialogue
title: Two people wait for the same class
lines:
- who: Wang Ming
  say: 你好，你是学生吗？
  words:
  - w: 你
    read: Nǐ
    means: you
  - w: 好
    read: hǎo
    means: good
  - w: 你
    read: nǐ
    means: you
  - w: 是
    read: shì
    means: are
  - w: 学生
    read: xuésheng
    means: student
  - w: 吗
    read: ma
    means: (makes a question)
  means: Hello, are you a student?
- who: David
  say: 是，我叫大卫。你也是学生吗？
  words:
  - w: 是
    read: Shì
    means: am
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
  - w: 也
    read: yě
    means: also
  - w: 是
    read: shì
    means: are
  - w: 学生
    read: xuésheng
    means: student
  - w: 吗
    read: ma
    means: (makes a question)
  means: Yes, my name is David. Are you a student too?
- who: Wang Ming
  say: 是，我也是学生。我叫王明。
  words:
  - w: 是
    read: Shì
    means: am
  - w: 我
    read: wǒ
    means: I
  - w: 也
    read: yě
    means: also
  - w: 是
    read: shì
    means: am
  - w: 学生
    read: xuésheng
    means: student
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
  means: Yes, I am a student too. My name is Wang Ming.
- who: David
  say: 你是中国人吗？
  words:
  - w: 你
    read: Nǐ
    means: you
  - w: 是
    read: shì
    means: are
  - w: 中国人
    read: Zhōngguórén
    means: Chinese (person)
  - w: 吗
    read: ma
    means: (makes a question)
  means: Are you Chinese?
- who: Wang Ming
  say: 是，我是中国人。你是美国人吗？
  words:
  - w: 是
    read: Shì
    means: am
  - w: 我
    read: wǒ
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
  - w: 是
    read: shì
    means: are
  - w: 美国人
    read: Měiguórén
    means: American (person)
  - w: 吗
    read: ma
    means: (makes a question)
  means: Yes, I am Chinese. Are you American?
- who: David
  say: 不是，我是英国人。你明天也来吗？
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
  - w: 英国人
    read: Yīngguórén
    means: British (person)
  - w: 你
    read: Nǐ
    means: you
  - w: 明天
    read: míngtiān
    means: tomorrow
  - w: 也
    read: yě
    means: also
  - w: 来
    read: lái
    means: come
  - w: 吗
    read: ma
    means: (makes a question)
  means: No, I am British. Are you coming tomorrow too?
- who: Wang Ming
  say: 来，明天见。
  words:
  - w: 来
    read: Lái
    means: come
  - w: 明天
    read: míngtiān
    means: tomorrow
  - w: 见
    read: jiàn
    means: see
  means: Yes, I am. See you tomorrow.
```

## Worked example

```quarry-example
id: chinese-1/about-you/say-you-too/example/agree-with-a-no
title: Agree with a sentence that says no
q: 'Li Na says: *我不是老师。* You are not a teacher either. Say the same of yourself.'
steps:
- do: Begin with *我也*, and say it *wó yě*.
  because: '*也* follows the person. Two low tones stand side by side, so the first one rises.'
- do: 'Keep *不是* together after it: *我也不是*.'
  because: '*也* stands before *不*.'
- do: 'Close with the noun: *我也不是老师。*'
  because: The rest is Li Na's own sentence.
a: 我也不是老师。
a_words:
- w: 我
  read: Wǒ
  means: I
- w: 也
  read: yě
  means: also
- w: 不
  read: bù
  means: not
- w: 是
  read: shì
  means: am
- w: 老师
  read: lǎoshī
  means: teacher
```

## The trap

Wrong: *我是学生也。* Right: *我也是学生。* English can say “I am a student too”, with “too” at the end, and *也* does not follow it there [src:acg-ye]. To notice it, listen to the last word of your sentence. If it is *也*, the sentence is not finished.

## Reminders

```quarry-remind
- skill: Say where you are from
  text: '*也* goes into the sentence you know: *我是美国人* becomes *我也是美国人*.'
- skill: Say no
  text: '*不是* stays one block, and *也* stands in front of it.'
- skill: Say hello
  text: '*我也* rises and then stays low, as *你好* does.'
```

## Practice

```quarry-practice
- id: chinese-1/about-you/say-you-too/practice/a-student-too
  kind: pick
  q: Which sentence says “I am a student too”?
  options:
  - 我是也学生。
  - 我是学生也。
  - 我也是学生。
  a: 我也是学生。
  target: true
  why: '*也* stands before the verb *是*.'
- id: chinese-1/about-you/say-you-too/practice/short-reply
  kind: pick
  q: 'Wang Ming says: *我是中国人。* You are Chinese too. Which short reply is complete?'
  options:
  - 我也是。
  - 我也。
  - 不是。
  a: 我也是。
  target: true
  why: '*也* cannot close the sentence, so *是* follows it. *不是* would say that it is not so.'
- id: chinese-1/about-you/say-you-too/practice/not-either
  kind: pick
  q: 'Anna says: *我不是医生。* You are not a doctor either. Which sentence says so?'
  options:
  - 我不也是医生。
  - 我也不是医生。
  - 我也是医生。
  a: 我也不是医生。
  target: true
  why: '*也* comes before *不*.'
- id: chinese-1/about-you/say-you-too/practice/how-wo-is-said
  kind: pick
  q: How is *我也* said?
  options:
  - with a rise first, *wó yě*
  - low and low, *wǒ yě*
  a: with a rise first, *wó yě*
  why: '*也* is low as well, so the first of the two low tones rises.'
- id: chinese-1/about-you/say-you-too/practice/order-american-too
  kind: order
  q: 'Put the words in order: Are you American too?'
  tiles:
  - 美国人
  - 吗
  - 也
  - 你
  - 是
  a: 你也是美国人吗？
  why: The person, *也*, the verb, and *吗* at the end.
- id: chinese-1/about-you/say-you-too/practice/type-an-engineer-too
  kind: type
  q: 'Add *也* to this sentence: *我是工程师。*'
  a: 我也是工程师。
  read: Wǒ yě shì gōngchéngshī
  target: true
  why: '*也* goes between *我* and *是*.'
- id: chinese-1/about-you/say-you-too/practice/type-not-american-either
  kind: type
  q: 'Anna says: *我不是美国人。* You are not American either. Write it in seven characters, with *也* and *不*.'
  a: 我也不是美国人。
  read: Wǒ yě bù shì Měiguórén
  target: true
  why: '*也* first, then *不是*.'
- id: chinese-1/about-you/say-you-too/practice/hear-american-too
  kind: hear
  q: Write what you hear. It is a question.
  sentence: chinese-1/about-you/say-you-too/say/are-you-american-too
  why: '*你* rises before the low *也*. *是* falls.'
- id: chinese-1/about-you/say-you-too/practice/say-a-student-too
  kind: say
  q: 'Say it aloud, beginning with *我*: I am a student too.'
  sentence: chinese-1/about-you/say-you-too/say/a-student-too
  why: Say *wó yě*, then let *是* fall.
- id: chinese-1/about-you/say-you-too/practice/say-not-a-teacher-either
  kind: say
  q: 'Say it aloud, with *也* and *不*: I am not a teacher either.'
  sentence: chinese-1/about-you/say-you-too/say/not-a-teacher-either
  why: '*我* rises, *也* is low, *不* rises and *是* falls.'
```

## Flash cards

```quarry-flash
- id: chinese-1/about-you/say-you-too/flash/also
  q: also, too
  a: 也
  target: a
  read: yě
- id: chinese-1/about-you/say-you-too/flash/me-too
  q: me too
  a: 我也是
  target: a
  read: wǒ yě shì
- id: chinese-1/about-you/say-you-too/flash/a-student-too
  q: 我也是学生。
  a: I am a student too.
  target: q
  read: Wǒ yě shì xuésheng
- id: chinese-1/about-you/say-you-too/flash/not-a-teacher-either
  q: 我也不是老师。
  a: I am not a teacher either.
  target: q
  read: Wǒ yě bù shì lǎoshī
- id: chinese-1/about-you/say-you-too/flash/american-too
  q: Are you American too? To one person, with *你*
  a: 你也是美国人吗？
  target: a
  read: Nǐ yě shì Měiguórén ma
```

## Quick checks

```quarry-quick
- id: chinese-1/about-you/say-you-too/quick/me-too
  q: Is *我也* alone a complete way to say “me too”?
  a: No. Say *我也是*.
  why: '*也* always needs something after it.'
  cite: acg-ye
- id: chinese-1/about-you/say-you-too/quick/ye-and-bu
  q: You want to say “not either” with *也* and *不*. Which one comes first?
  a: '*也*.'
  why: '*不* stays next to the verb, and *也* stands in front of both.'
  cite: chingram-ye
```
