---
id: "4d570d11-0ea2-5f2a-a49b-853135e96eca"
slug: choose-the-form-for-people
title: Choose the right form for people
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: english-grammar/people-and-things/choose-the-form-for-people
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: cambridge-pronouns
    publisher: Cambridge Dictionary
    title: 'Pronouns: personal (I, me, you, him, it, they, etc.)'
    url: https://dictionary.cambridge.org/grammar/british-grammar/pronouns-personal-i-me-you-him-it-they-etc
    accessed: "2027-01-01"
    license: © Cambridge University Press & Assessment. Cited for facts, in our own words.
    section: subject and object pronouns; I, me; he, him; she, her
  - id: cambridge-reflexive
    publisher: Cambridge Dictionary
    title: 'Pronouns: reflexive (myself, themselves, etc.)'
    url: https://dictionary.cambridge.org/grammar/british-grammar/pronouns-reflexive-myself-themselves-etc
    accessed: "2027-01-01"
    license: © Cambridge University Press & Assessment. Cited for facts, in our own words.
    section: reflexive pronouns for politeness
  - id: chicago-eighteenth
    publisher: The Chicago Manual of Style, University of Chicago Press
    title: What’s New in the 18th Edition
    url: https://www.chicagomanualofstyle.org/help-tools/what-s-new.html
    accessed: "2027-01-01"
    license: © The University of Chicago. Cited for facts, in our own words.
    section: 'chapter 5: generic singular “they”'
  - id: chicago-singular-they
    publisher: The Chicago Manual of Style, University of Chicago Press
    title: Chicago Style for the Singular They
    url: https://cmosshoptalk.com/2017/04/03/chicago-style-for-the-singular-they/
    accessed: "2027-01-01"
    license: © The University of Chicago. Cited for facts, in our own words.
    section: they in place of the generic he; they for a specific person; the grammar of they
  - id: excelsior-i-me
    publisher: Excelsior Online Writing Lab
    title: 'Pronoun Error: I vs. Me'
    url: https://owl.excelsior.edu/grammar-essentials/common-errors/pronoun-error-i-vs-me/
    accessed: "2027-01-01"
    license: CC BY-NC 4.0. Cited for facts, in our own words.
    section: taking the other person out of the sentence
  - id: purdue-parts
    publisher: Purdue Online Writing Lab
    title: Parts of Speech Overview
    url: https://owl.purdue.edu/owl/general_writing/mechanics/parts_of_speech_overview.html
    accessed: "2027-01-01"
    license: © The Writing Lab and The OWL at Purdue and Purdue University. Cited for facts, in our own words.
    section: nouns; pronouns
  - id: purdue-reflexive
    publisher: Purdue Online Writing Lab
    title: Reflexive Pronouns
    url: https://owl.purdue.edu/owl/general_writing/grammar/pronouns/reflexive_pronouns.html
    accessed: "2027-01-01"
    license: © The Writing Lab and The OWL at Purdue and Purdue University. Cited for facts, in our own words.
    section: improper usage
  - id: purdue-they
    publisher: Purdue Online Writing Lab
    title: Gendered Pronouns & Singular “They”
    url: https://owl.purdue.edu/owl/general_writing/grammar/pronouns/gendered_pronouns_and_singular_they.html
    accessed: "2027-01-01"
    license: © The Writing Lab and The OWL at Purdue and Purdue University. Cited for facts, in our own words.
    section: the use of they for one person
---

# Choose the right form for people

## In plain words

A pronoun stands for a noun, so that you need not repeat it [src:purdue-parts]: *Maria called. She is late.* Five pronouns for people change their form with their work. *I*, *he*, *she*, *we* and *they* are subjects. *Me*, *him*, *her*, *us* and *them* are objects, and they also follow words such as *to*, *for* and *with* [src:cambridge-pronouns]. *You* and *it* keep one form. *They* and *them* stand for things too: *The keys are here. I found them* [src:cambridge-pronouns].

A second person in the sentence makes the choice hard. Take that person away, and choose again [src:excelsior-i-me]. *I wrote the report*, so write *Sam and I wrote the report*. *Send the file to me*, so write *Send the file to Sam and me*.

*They* can also stand for one person, when you do not know if that person is a man or a woman, or when the person uses *they* [src:purdue-they].

## The pattern

```quarry-pattern
slots:
- name: subject
  say: She
  gloss: who called?
- name: verb
  say: called
  gloss: what she did
- name: object
  say: me
  gloss: the person she called
- name: when
  say: on Monday
  gloss: the time
note: 'Turn it round, and both words change: *I called her on Monday*.'
sentence: english-grammar/people-and-things/choose-the-form-for-people/say/she-called
```

## Sentences

```quarry-sentences
- id: english-grammar/people-and-things/choose-the-form-for-people/say/she-called
  say: She called me on Monday.
  words:
  - w: She
    means: the subject
  - w: called
    means: the verb
  - w: me
    means: the object
  - w: on Monday
    means: when
  means: It tells who made the call and who got it.
- id: english-grammar/people-and-things/choose-the-form-for-people/say/sam-and-i
  say: Sam and I wrote the report.
  words:
  - w: Sam and I
    means: the subject, two people
  - w: wrote
    means: the verb
  - w: the report
    means: the object
  means: It tells who wrote the report.
  note: 'Take Sam away: *I wrote the report*.'
- id: english-grammar/people-and-things/choose-the-form-for-people/say/sam-and-me
  say: Please send the file to Sam and me.
  words:
  - w: Please
    means: makes the request polite
  - w: send
    means: the verb
  - w: the file
    means: the object
  - w: to Sam and me
    means: who gets it
  means: It asks somebody to send the file to the two of us.
  note: 'Take Sam away: *send the file to me*.'
- id: english-grammar/people-and-things/choose-the-form-for-people/say/met-them
  say: We met them at the station.
  words:
  - w: We
    means: the subject
  - w: met
    means: the verb
  - w: them
    means: the object
  - w: at the station
    means: where
  means: It tells who met whom.
- id: english-grammar/people-and-things/choose-the-form-for-people/say/works-with-her
  say: Daniel works with her.
  words:
  - w: Daniel
    means: the subject
  - w: works
    means: the verb
  - w: with her
    means: together with one woman
  means: It says who works with Daniel.
  note: '*With* is followed by *her*, not by *she*.'
- id: english-grammar/people-and-things/choose-the-form-for-people/say/they-one
  say: A client called. They want a new price.
  words:
  - w: A client
    means: the subject, one person
  - w: called
    means: the verb
  - w: They
    means: the same client; the word does not say if the client is a man or a woman
  - w: want
    means: the verb
  - w: a new price
    means: the object
  means: It tells what one client wants.
  note: '*They* takes the verb form it has for several people: *they want*.'
```

## Why it works

A name keeps one form: *Tom called Ana. Ana called Tom.* The place of each name shows who did what. Most pronouns for people show it twice, by their place and by their form [src:cambridge-pronouns]. So *me called her* sounds wrong to most readers at once.

In informal talk you will hear *Me and Sam wrote it* [src:cambridge-pronouns]. At work, and in anything formal, write *Sam and I wrote it*. In everyday English the object form also follows *be*: *It's me.* *It is I* is very formal [src:cambridge-pronouns].

*They* for one person has a long history [src:purdue-they]. In 2017 the Chicago Manual of Style, a guide for editors, still advised against it in formal writing for a person whose gender is not known [src:chicago-singular-they]. Its eighteenth edition accepts it there [src:chicago-eighteenth]. If a person tells you which pronoun they use, use that one [src:purdue-they].

## The rule

In *We met them*, the subject *we* says who did the meeting, and the object *them* says who was met. For the subject, use *I*, *he*, *she*, *we* and *they*. For the object, use *me*, *him*, *her*, *us* and *them*. In *Send me the file*, *me* is an object form too. Use the same five after words such as *to*, *for* and *with* [src:cambridge-pronouns] [src:excelsior-i-me].

With two people joined by *and*, take the other one away and see which form is left [src:excelsior-i-me]. *Between* needs both people, so you cannot take one away. Write *between you and me* [src:excelsior-i-me]. *They* for one person takes *are* and *want*, as it does for several [src:chicago-singular-they].

## Table

```quarry-table
caption: Subject and object forms of the personal pronouns
head:
- Subject
- Object, and after *to*, *for*, *with*
rows:
- - I
  - me
- - you
  - you
- - he
  - him
- - she
  - her
- - it
  - it
- - we
  - us
- - they
  - them
target:
- 0
- 1
```

## Dialogue

```quarry-dialogue
title: Guests arrive at the office
lines:
- who: Omar
  say: The guests from Madrid are here.
  words:
  - w: The guests from Madrid
    means: the subject, several people
  - w: are
    means: the verb
  - w: here
    means: where
  means: Omar says that the guests have arrived.
- who: Lena
  say: I met them in the lobby.
  words:
  - w: I
    means: the subject
  - w: met
    means: the verb
  - w: them
    means: 'the object: the guests'
  - w: in the lobby
    means: where
  means: Lena says where she met the guests.
- who: Omar
  say: Is Sam with them?
  words:
  - w: Is
    means: the verb
  - w: Sam
    means: the subject
  - w: with them
    means: together with the guests
  means: Omar asks if Sam is with the guests.
- who: Lena
  say: Yes. He has the key to room two.
  words:
  - w: "Yes"
    means: the answer
  - w: He
    means: 'the subject: Sam'
  - w: has
    means: the verb
  - w: the key to room two
    means: the object
  means: Lena says that Sam has the key.
- who: Omar
  say: Maria and I are free at noon.
  words:
  - w: Maria and I
    means: the subject, two people
  - w: are
    means: the verb
  - w: free
    means: how they are
  - w: at noon
    means: when
  means: Omar says when he and Maria are free.
- who: Lena
  say: Please have lunch with us.
  words:
  - w: Please
    means: makes the request polite
  - w: have
    means: the verb
  - w: lunch
    means: the object
  - w: with us
    means: together with Lena and the guests
  means: Lena asks Omar and Maria to lunch.
```

## Worked example

```quarry-example
id: english-grammar/people-and-things/choose-the-form-for-people/example/nina-and-me
title: Choose between I and me
q: '*I* or *me*? *The client thanked Nina and …*'
steps:
- do: 'Take Nina away: *The client thanked …*'
  because: With one person left, it is easier to hear which form is right.
- do: 'Try both forms: *thanked I*, *thanked me*.'
  because: '*Thanked me* is the one people say.'
- do: Check the work of the word.
  because: The client does the thanking. *Nina and me* is the object, the people who are thanked.
- do: Put Nina back.
  because: A second person does not change the form.
a: The client thanked Nina and me.
a_words:
- w: The client
  means: the subject
- w: thanked
  means: the verb
- w: Nina and me
  means: the object, two people
```

## The trap

For careful writing. Wrong: *Please send the file to Sam and I.* Right: *Please send the file to Sam and me.* Some writers take *I* to be the right form everywhere [src:excelsior-i-me]. To notice the mistake, take Sam away: nobody writes *to I*. *Myself* does not mend the sentence. Some people write *to Sam or myself* to be polite [src:cambridge-reflexive], and guides to good writing call that a mistake [src:purdue-reflexive].

## Reminders

```quarry-remind
- skill: Find who or what the verb belongs to
  text: The subject normally stands before the verb. There you write *I*, *he*, *she*, *we* or *they*.
- skill: Say what the verb acts on
  text: The object normally stands right after the verb. There you write *me*, *him*, *her*, *us* or *them*.
```

## Practice

```quarry-practice
- id: english-grammar/people-and-things/choose-the-form-for-people/practice/nina-and
  kind: pick
  q: An email to a client has this line. Which word belongs in the gap in careful writing? *Nina and … opened your account.*
  options:
  - I
  - me
  a: I
  target: true
  why: 'Take Nina away: *I opened your account.*'
- id: english-grammar/people-and-things/choose-the-form-for-people/practice/tom-and
  kind: pick
  q: Which sentence is right in careful writing?
  options:
  - The manager thanked Tom and I.
  - The manager thanked Tom and me.
  a: The manager thanked Tom and me.
  target: true
  why: 'Take Tom away: *The manager thanked me.*'
- id: english-grammar/people-and-things/choose-the-form-for-people/practice/one-unknown
  kind: pick
  q: Somebody left a message, and you do not know if it was a man or a woman. Which word can stand for that one person? *… want an answer today.*
  options:
  - We
  - Them
  - They
  a: They
  target: true
  why: '*They* can stand for one person. *Them* is the object form, and *we* would count you in.'
- id: english-grammar/people-and-things/choose-the-form-for-people/practice/met-maria
  kind: type
  q: 'Put *she* or *her* in the place of *Maria*, and type all of it: *We met Maria at the station.*'
  a: We met her at the station.
  target: true
  why: Maria is the object here, so the form is *her*.
- id: english-grammar/people-and-things/choose-the-form-for-people/practice/driver-key
  kind: type
  q: 'Put *he* or *him* in the place of *the driver*, and type all of it: *The driver has the key.*'
  a: He has the key.
  target: true
  why: The driver is the subject here, so the form is *he*.
- id: english-grammar/people-and-things/choose-the-form-for-people/practice/boxes
  kind: type
  q: 'Put *they* or *them* in the place of *the boxes*, and type all of it: *Tom carried the boxes.*'
  a: Tom carried them.
  target: true
  why: The boxes are the object. *They* and *them* serve for things too.
- id: english-grammar/people-and-things/choose-the-form-for-people/practice/lena-and
  kind: type
  q: 'Should the last word be *I* or *me* in careful writing? Type the sentence with the right one of the two: *Please send the slides to Lena and I.*'
  a: Please send the slides to Lena and me.
  target: true
  why: 'Take Lena away: *Please send the slides to me.*'
- id: english-grammar/people-and-things/choose-the-form-for-people/practice/send-to-me
  kind: type
  q: 'Take *me* out of its place, and say the same with *to me* at the end. Type all of it: *Please send me the file.*'
  a: Please send the file to me.
  target: true
  why: 'The person who gets the file takes the object form in both places: *send me*, *to me*.'
- id: english-grammar/people-and-things/choose-the-form-for-people/practice/lunch
  kind: order
  q: Put the tiles in order, with *we* first.
  tiles:
  - with them.
  - had lunch
  - We
  a: We had lunch with them.
  why: '*We* is the subject. *With* is followed by *them*.'
```

## Flash cards

```quarry-flash
- id: english-grammar/people-and-things/choose-the-form-for-people/flash/pronoun
  q: What is a pronoun?
  a: A word that stands for a noun and the words that go with it, such as *she* or *them*.
- id: english-grammar/people-and-things/choose-the-form-for-people/flash/we
  q: The object form of *we*
  a: us
  target: a
- id: english-grammar/people-and-things/choose-the-form-for-people/flash/him
  q: The subject form of *him*
  a: he
  target: a
- id: english-grammar/people-and-things/choose-the-form-for-people/flash/with
  q: '*I* or *me*? *Daniel works with Ana and …*'
  a: me
  target: a
- id: english-grammar/people-and-things/choose-the-form-for-people/flash/they-one
  q: Can *they* stand for one person?
  a: Yes, for somebody whose gender you do not know, or who uses *they*.
```

## Quick checks

```quarry-quick
- id: english-grammar/people-and-things/choose-the-form-for-people/quick/take-away
  q: '*The client wrote to Tom and …* How can you find out if *I* or *me* belongs there?'
  a: Take Tom away. *The client wrote to me* is right, so it is *me*.
  why: A second person does not change the form of the pronoun.
  cite: excelsior-i-me
- id: english-grammar/people-and-things/choose-the-form-for-people/quick/one-form
  q: Which two of these have one form for subject and object? *I*, *you*, *he*, *it*, *they*
  a: '*You* and *it*.'
  why: '*You called. I called you.* The other three change: *me*, *him*, *them*.'
  cite: cambridge-pronouns
```
