---
id: d04578ba-a471-5533-bb37-ebba4737b0e1
slug: write-a-short-message
title: Write a short message at work
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: english-grammar/whole-sentences/write-a-short-message
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ggw-subjects
    publisher: Capital Community College Foundation
    title: The Subject
    url: https://guidetogrammar.org/grammar/subjects.htm
    accessed: "2026-12-31"
  - id: grammarbook-hello
    publisher: The Blue Book of Grammar and Punctuation
    title: Should You Use a Comma After Hello?
    url: https://www.grammarbook.com/blog/commas/comma-after-hello/
    accessed: "2026-12-31"
  - id: unc-email
    publisher: The Writing Center, University of North Carolina at Chapel Hill
    title: Effective Email Communication
    url: https://writingcenter.unc.edu/tips-and-tools/effective-e-mail-communication/
    accessed: "2026-12-31"
  - id: unc-fragments
    publisher: The Writing Center, University of North Carolina at Chapel Hill
    title: Fragments and Run-ons
    url: https://writingcenter.unc.edu/tips-and-tools/fragments-and-run-ons/
    accessed: "2026-12-31"
---

# Write a short message at work

## In plain words

Open a first message to a colleague with a greeting, and give the news in one or two whole sentences [src:unc-email]. *Hi Nina, the meeting is in room four today.* In an email, add your name at the end [src:unc-email]. The two people in the dialogue below greet once, in the first message, and their answers have no greeting.

Say first what the reader needs to know or do [src:unc-email]. Then add what helps: a place, a time, a question. If you answer, answer with a whole sentence too.

The last exercise asks for a message of your own. When it is written, ask four things of each sentence. Where is the verb? Where is its subject? Does it start with a capital? Does it end with a mark?

## The pattern

```quarry-pattern
slots:
- name: greeting
  say: Hi Nina,
  gloss: opens the message
- name: subject
  say: the meeting
  gloss: what the news is about
- name: verb
  say: is
  gloss: joins the two parts
- name: where
  say: in room four
  gloss: the place
- name: when
  say: today
  gloss: the time
note: The greeting, then the news.
sentence: english-grammar/whole-sentences/write-a-short-message/say/room-four
```

## Sentences

```quarry-sentences
- id: english-grammar/whole-sentences/write-a-short-message/say/room-four
  say: Hi Nina, the meeting is in room four today.
  words:
  - w: Hi Nina
    means: the greeting
  - w: the meeting
    means: the subject
  - w: is
    means: the verb
  - w: in room four
    means: where
  - w: today
    means: when
  means: It greets Nina and tells her the place.
  note: In an email the greeting usually has a line of its own. In a chat it can share the line.
- id: english-grammar/whole-sentences/write-a-short-message/say/have-slides
  say: I have the slides.
  words:
  - w: I
    means: the subject
  - w: have
    means: the verb
  - w: the slides
    means: the object
  means: It says who has what.
- id: english-grammar/whole-sentences/write-a-short-message/say/room-free
  say: Is the room free at ten?
  words:
  - w: Is
    means: the verb
  - w: the room
    means: the subject
  - w: free
    means: 'how the room is: open for use'
  - w: at ten
    means: when
  means: It asks something the reader can answer in one line.
- id: english-grammar/whole-sentences/write-a-short-message/say/free-until-noon
  say: The room is free until noon.
  words:
  - w: The room
    means: the subject
  - w: is
    means: the verb
  - w: free
    means: how the room is
  - w: until noon
    means: for how long
  means: It answers the question with a whole sentence.
- id: english-grammar/whole-sentences/write-a-short-message/say/send-slides
  say: Please send the slides before ten.
  words:
  - w: Please
    means: makes the request polite
  - w: send
    means: the verb
  - w: the slides
    means: the object
  - w: before ten
    means: when
  means: It asks for one thing and gives the time.
- id: english-grammar/whole-sentences/write-a-short-message/say/train-late
  say: My train is late.
  words:
  - w: My train
    means: the subject
  - w: is
    means: the verb
  - w: late
    means: how the train is
  means: It gives the news in four words.
```

## Why it works

An unclear message can cost you a second one to set it right [src:unc-email]. With the news in the first sentence, your reader knows at once why you write. Whole sentences can stand alone, so they leave less to ask.

## The rule

Open a first message with a greeting and the reader's name, and put a comma after them. *Hi Nina,* is accepted in everyday messages, and *Hi, Nina,* with two commas follows the strict rule [src:grammarbook-hello]. Put the news in the first sentence [src:unc-email]. Use whole sentences. A request such as *Please call me* leaves out its subject, *you* [src:ggw-subjects]. Close an email with your name [src:unc-email]. A greeting such as *Hi Nina,* stands before the message and a closing such as *Thank you,* after it [src:unc-email]. Neither has to be a complete sentence.

## Dialogue

```quarry-dialogue
title: Before the meeting
lines:
- who: Omar
  say: Hi Nina, the meeting is in room four today.
  words:
  - w: Hi Nina
    means: the greeting
  - w: the meeting
    means: the subject
  - w: is
    means: the verb
  - w: in room four
    means: where
  - w: today
    means: when
  means: Omar greets her and gives the news.
- who: Nina
  say: Thank you. I have the slides.
  words:
  - w: Thank you
    means: fixed words of thanks
  - w: I
    means: the subject
  - w: have
    means: the verb
  - w: the slides
    means: the object
  means: Nina thanks him and says what she has.
- who: Nina
  say: Is the room free at ten?
  words:
  - w: Is
    means: the verb
  - w: the room
    means: the subject
  - w: free
    means: how the room is
  - w: at ten
    means: when
  means: Nina asks if the room is free at ten.
- who: Omar
  say: The room is free until noon.
  words:
  - w: The room
    means: the subject
  - w: is
    means: the verb
  - w: free
    means: how the room is
  - w: until noon
    means: for how long
  means: Omar answers with a whole sentence.
- who: Omar
  say: Please send the slides before ten.
  words:
  - w: Please
    means: makes the request polite
  - w: send
    means: the verb
  - w: the slides
    means: the object
  - w: before ten
    means: when
  means: Omar asks for one thing.
- who: Nina
  say: They are in your email now.
  words:
  - w: They
    means: the subject
  - w: are
    means: the verb
  - w: in your email
    means: where
  - w: now
    means: when
  means: Nina says that it is done.
```

## Worked example

```quarry-example
id: english-grammar/whole-sentences/write-a-short-message/example/tell-a-colleague-that-you-are-late
title: Tell a colleague that you are late
q: Your train is late. Nina is waiting for you, and the meeting starts at nine. You want her to start it. What do you write?
steps:
- do: 'Open with a greeting and her name: *Hi Nina,*'
  because: She sees at once that the message is for her.
- do: 'Give the news: *my train is late.*'
  because: This is the reason for the message. It has a subject, *my train*, and a verb, *is*.
- do: 'Say what she can do: *Please start the meeting at nine.*'
  because: A request like this needs no written subject, and *please* keeps it polite.
- do: 'Check the marks: a comma after the name, a period after each sentence, a capital on *please*.'
  because: Each sentence has its own capital and its own mark.
a: Hi Nina, my train is late. Please start the meeting at nine.
a_words:
- w: Hi Nina
  means: the greeting
- w: my train
  means: the subject
- w: is
  means: the verb
- w: late
  means: how the train is
- w: Please
  means: makes the request polite
- w: start
  means: the verb
- w: the meeting
  means: the object
- w: at nine
  means: when
```

## The trap

Wrong: *Hi Nina, room four. Today.* Right: *Hi Nina, the meeting is in room four today.* To you the pieces are clear, because you know what they are about. To notice it, read your message as if you knew nothing about the matter.

## Reminders

```quarry-remind
- skill: Add where and when
  text: Close with where, then when.
- skill: Mark where a sentence starts and ends
  text: One capital to open each sentence, one mark to close it.
- skill: Turn half a sentence into a whole one
  text: A line with no subject or no verb is a piece. A request such as *Call me* is whole, because its subject, *you*, is understood. A greeting or a closing such as *Thank you* does not have to be a complete sentence.
```

## Practice

```quarry-practice
- id: english-grammar/whole-sentences/write-a-short-message/practice/best-news
  kind: pick
  q: Tom has to know that the office closes at three today. Which message is best?
  options:
  - Hi Tom, three today.
  - Hi Tom, the office closes at three today.
  - Hi Tom, about the office today.
  a: Hi Tom, the office closes at three today.
  target: true
  why: It has a subject, a verb and the time. The other two make Tom ask.
- id: english-grammar/whole-sentences/write-a-short-message/practice/message
  kind: order
  q: Put the message in order, and keep the time at the end.
  tiles:
  - the meeting is in
  - room four
  - Hi Nina,
  - today.
  a: Hi Nina, the meeting is in room four today.
  why: The greeting, the subject, the verb, where, when.
- id: english-grammar/whole-sentences/write-a-short-message/practice/ask-room
  kind: type
  q: Ask in six words if the room is free then. Begin with *is*, and use *the room*, *free* and *at ten*.
  a: Is the room free at ten?
  accept:
  - Is the room free at 10?
  - Is the room free at 10:00?
  target: true
  why: The verb comes first, and a question mark closes the line.
- id: english-grammar/whole-sentences/write-a-short-message/practice/answer-room
  kind: type
  q: 'Somebody asks: *Is the room free at ten?* Your answer is *until noon*. Make it a whole sentence of six words. Begin with *the room*, use *is* and *free*, and end with your answer.'
  a: The room is free until noon.
  target: true
  why: The answer has a subject and a verb and says a whole thought, so it can stand alone.
- id: english-grammar/whole-sentences/write-a-short-message/practice/mend-printer
  kind: type
  q: 'This message tells Omar some news. Add the missing word, *am*, *is* or *are*, and type all of it: *Hi Omar, the printer broken.*'
  a: Hi Omar, the printer is broken.
  target: true
  why: The subject was there and the verb was missing.
  accept:
  - Hi Omar, the printer's broken.
- id: english-grammar/whole-sentences/write-a-short-message/practice/strict-marks
  kind: type
  q: 'This message has a greeting and two sentences. Write it on one line. Keep the comma after the greeting, and add the capitals and the periods: *hi lena, the client is here he has a question*'
  a: Hi Lena, the client is here. He has a question.
  accept:
  - Hi, Lena, the client is here. He has a question.
  target: true
  strict: true
  why: '*He* is a new subject with its own verb, so it opens a second sentence.'
- id: english-grammar/whole-sentences/write-a-short-message/practice/request-key
  kind: type
  q: Ask politely for the key. Use *please*, *leave*, *the key* and *at the front desk*, in this order, and add nothing.
  a: Please leave the key at the front desk.
  target: true
  why: The verb, the object, then where. The subject *you* is left out.
- id: english-grammar/whole-sentences/write-a-short-message/practice/greet-tell
  kind: type
  q: 'Write one line to Maria. Open with *Hi* and her name. Then give the news in four words: *the files*, then *are ready*. Add nothing.'
  a: Hi Maria, the files are ready.
  target: true
  why: A greeting, a comma, and a whole sentence with the news.
- id: english-grammar/whole-sentences/write-a-short-message/practice/own-message
  kind: say
  q: On paper or in a note, write a message of your own. Greet a colleague, give your own news in one or two whole sentences, and ask for one thing if you like. Then say your message and this one aloud.
  sentence: english-grammar/whole-sentences/write-a-short-message/say/room-four
  why: 'You chose the news and the words, so no one answer is the right one. Check each of your sentences for four things: a verb, its subject, a capital at the start and a mark at the end. A request may leave out its subject, *you*.'
```

## Flash cards

```quarry-flash
- id: english-grammar/whole-sentences/write-a-short-message/flash/parts
  q: What three parts can you put in the body of a short work email?
  a: A greeting, your message and your name at the end.
- id: english-grammar/whole-sentences/write-a-short-message/flash/comma
  q: Which mark follows the greeting *Hi Nina*?
  a: A comma.
- id: english-grammar/whole-sentences/write-a-short-message/flash/first
  q: What goes in the first sentence of a message?
  a: 'The news: what the reader needs to know or do.'
- id: english-grammar/whole-sentences/write-a-short-message/flash/ask
  q: Ask if the room is free at ten.
  a: Is the room free at ten?
  target: a
- id: english-grammar/whole-sentences/write-a-short-message/flash/late
  q: Tell a colleague that your train is late.
  a: My train is late.
  target: a
```

## Quick checks

```quarry-quick
- id: english-grammar/whole-sentences/write-a-short-message/quick/open-close
  q: What do you put before the news and after it in an email?
  a: A greeting before it and your name after it.
  why: A greeting with the reader's name shows who the message is for. Your name shows who wrote it.
  cite: unc-email
- id: english-grammar/whole-sentences/write-a-short-message/quick/whole
  q: Why do you answer a work question with a whole sentence?
  a: It can stand alone, so it is easier to understand later.
  why: '*Until noon* alone does not say what is free until then.'
  cite: unc-fragments
```
