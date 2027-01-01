---
id: b8204f2f-1e61-51a3-afa7-e466f27dfe59
slug: show-whose-it-is
title: Show whose it is
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: english-grammar/people-and-things/show-whose-it-is
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: cambridge-apostrophe
    publisher: Cambridge Dictionary
    title: Apostrophe (’)
    url: https://dictionary.cambridge.org/grammar/british-grammar/apostrophe
    accessed: "2027-01-01"
    license: © Cambridge University Press & Assessment. Cited for facts, in our own words.
    section: short forms; possession; the typical error
  - id: cambridge-possession
    publisher: Cambridge Dictionary
    title: Possession (John’s car, a friend of mine)
    url: https://dictionary.cambridge.org/grammar/british-grammar/possession-john-s-car-a-friend-of-mine
    accessed: "2027-01-01"
    license: © Cambridge University Press & Assessment. Cited for facts, in our own words.
    section: rules for the possessive; names in s; things; typical errors
  - id: cambridge-possessive-pronouns
    publisher: Cambridge Dictionary
    title: 'Pronouns: possessive (my, mine, your, yours, etc.)'
    url: https://dictionary.cambridge.org/grammar/british-grammar/pronouns-possessive-my-mine-your-yours-etc
    accessed: "2027-01-01"
    license: © Cambridge University Press & Assessment. Cited for facts, in our own words.
    section: the table; typical errors
  - id: purdue-apostrophe
    publisher: Purdue Online Writing Lab
    title: The Apostrophe
    url: https://owl.purdue.edu/owl/general_writing/punctuation/apostrophe_introduction.html
    accessed: "2027-01-01"
    license: © The Writing Lab and The OWL at Purdue and Purdue University. Cited for facts, in our own words.
    section: forming possessives of nouns; personal pronouns and plurals
---

# Show whose it is

## In plain words

The raised mark in *Maria's* is an apostrophe. Put an apostrophe and *s* after one owner [src:cambridge-possession]: *Maria's desk*, *the company's name*. A possessive is a form that shows whose something is. In this lesson the owner is anybody or anything that the thing belongs to or goes with, as in *the children's school*.

For several owners, write the plural first. If it ends in *s*, add the apostrophe alone: *the managers' room*. If it does not, add an apostrophe and *s*: *the children's school* [src:purdue-apostrophe].

*My*, *your*, *his*, *her*, *its*, *our* and *their* stand before the thing too, and they have no apostrophe. In the same order, they go with *I*, *you*, *he*, *she*, *it*, *we* and *they* [src:cambridge-possessive-pronouns]. *Its* shows an owner. *It's* is short for *it is* or *it has* [src:cambridge-apostrophe].

## The pattern

```quarry-pattern
slots:
- name: owner
  say: Maria's
  gloss: one owner, with an apostrophe and *s*
- name: thing
  say: desk
  gloss: what she has
- name: verb
  say: is
  gloss: joins the two parts
- name: where
  say: near the window
  gloss: the place
note: The owner stands right before the thing.
sentence: english-grammar/people-and-things/show-whose-it-is/say/maria-desk
```

## Sentences

```quarry-sentences
- id: english-grammar/people-and-things/show-whose-it-is/say/maria-desk
  say: Maria's desk is near the window.
  words:
  - w: Maria's
    means: one person, Maria
  - w: desk
    means: the thing
  - w: is
    means: the verb
  - w: near the window
    means: where
  means: It says where one person's desk is.
- id: english-grammar/people-and-things/show-whose-it-is/say/managers-room
  say: The managers' room is on this floor.
  words:
  - w: The managers'
    means: for several managers; the apostrophe follows the plural *s*
  - w: room
    means: the thing
  - w: is
    means: the verb
  - w: on this floor
    means: where
  means: It says where the room for several managers is.
  note: With one manager it would be *the manager's room*.
- id: english-grammar/people-and-things/show-whose-it-is/say/childrens-school
  say: The children's school is closed today.
  words:
  - w: The children's
    means: the children who go there; the plural has no *s*
  - w: school
    means: the place
  - w: is
    means: the verb
  - w: closed
    means: how it is
  - w: today
    means: when
  means: It says that the children's school is closed today.
- id: english-grammar/people-and-things/show-whose-it-is/say/its-name
  say: The company changed its name.
  words:
  - w: The company
    means: the subject
  - w: changed
    means: the verb
  - w: its name
    means: the object; *its* means “of the company”
  means: It says that the company has a new name.
  note: '*Its* has no apostrophe, like *his*.'
- id: english-grammar/people-and-things/show-whose-it-is/say/our-clients
  say: Our clients like your work.
  words:
  - w: Our
    means: of us, or connected with us
  - w: clients
    means: the people
  - w: like
    means: the verb
  - w: your work
    means: the object; *your* means “of you, or connected with you”
  means: It says what the clients think of the work that you do.
- id: english-grammar/people-and-things/show-whose-it-is/say/james-office
  say: James's office is on the second floor.
  words:
  - w: James's
    means: one person, a name in *s*
  - w: office
    means: the thing
  - w: is
    means: the verb
  - w: on the second floor
    means: where
  means: It says where his office is.
  note: '*James'' office* is accepted too.'
```

## Why it works

*The managers*, *the manager's* and *the managers'* sound the same [src:cambridge-possession]. On paper, only the mark tells your reader whether you mean several managers, something of one manager, or something of several.

The form says more than who owns a thing. It also shows how people belong together, and it goes with time [src:cambridge-possession]: *Maria's manager*, *yesterday's meeting*. With things, English often puts two nouns side by side or uses *of* [src:cambridge-possession]: *the office door*, *the price of the ticket*.

## The rule

One owner takes an apostrophe and *s*. A plural in *s* takes the apostrophe alone. A plural with no *s* at its end takes an apostrophe and *s* [src:purdue-apostrophe]. For a name in *s*, such as *James*, guides differ: *James's* and *James'* are both accepted [src:cambridge-possession] [src:purdue-apostrophe]. Choose one way and keep to it. *My*, *your*, *his*, *her*, *its*, *our* and *their* take no apostrophe. Neither do *yours*, *hers*, *ours* and *theirs* [src:cambridge-possessive-pronouns].

## Table

```quarry-table
caption: Where the mark goes
head:
- Whose?
- Write
rows:
- - one manager
  - the manager's room
- - several managers
  - the managers' room
- - one child
  - the child's room
- - several children
  - the children's room
- - James
  - James's room, or James' room
- - the company, as *it*
  - its name
target:
- 1
```

## Worked example

```quarry-example
id: english-grammar/people-and-things/show-whose-it-is/example/the-nurses-office
title: Put the owners first
q: Several nurses share an office. Say *the office of the nurses* in three words, with the owners first.
steps:
- do: 'Find the owners: *the nurses*.'
  because: They come first in the new form.
- do: 'Ask how many: several.'
  because: So the plural *nurses* has to stand there before you add any mark.
- do: 'Look at the end of *nurses*: an *s*.'
  because: A plural in *s* takes the apostrophe alone.
- do: 'Add the thing: *the nurses'' office*.'
  because: '*The nurse''s office* would belong to one nurse.'
a: '*the nurses'' office*'
```

## The trap

Wrong: *The company changed it's name.* Right: *The company changed its name.* A noun takes an apostrophe to show an owner, so *it's* looks right here. To notice the mistake, put *it is* there, and then *it has*. *The company changed it is name* makes no sense, and *the company changed it has name* makes none either. When neither one fits, write *its* [src:cambridge-apostrophe].

## Reminders

```quarry-remind
- skill: Write about one thing or many
  text: 'First settle if you mean one or more: *manager* or *managers*. Then add the mark.'
- skill: Choose the right form for people
  text: '*He*, *him* and *his* are one person in three forms. *His* shows the owner.'
```

## Practice

```quarry-practice
- id: english-grammar/people-and-things/show-whose-it-is/practice/one-client
  kind: pick
  q: You have one client, with one address. Which is right?
  options:
  - the client's address
  - the clients' address
  - the clients address
  a: the client's address
  target: true
  why: One owner takes an apostrophe and *s*. *The clients' address* belongs to several clients.
- id: english-grammar/people-and-things/show-whose-it-is/practice/hotel-pool
  kind: pick
  q: Which word belongs in the gap? *The hotel closed … pool.*
  options:
  - it's
  - its
  a: its
  target: true
  why: '*Its* shows that the pool belongs to the hotel. Neither *it is* nor *it has* fits in the gap.'
- id: english-grammar/people-and-things/show-whose-it-is/practice/no-mark
  kind: pick
  q: All three lines are typed without an apostrophe. Which one is right as it stands?
  options:
  - Toms phone is on the table.
  - Two nurses work at night.
  - My sisters car is red.
  a: Two nurses work at night.
  target: true
  why: '*Nurses* is a plural and owns nothing here. The other two need the mark: *Tom''s phone*, and *my sister''s car* or *my sisters'' car*.'
- id: english-grammar/people-and-things/show-whose-it-is/practice/one-manager
  kind: type
  q: 'There is one manager, with one desk. The place of the mark counts here. Put the missing apostrophe in, and type all of it: *The managers desk is new.*'
  a: The manager's desk is new.
  target: true
  why: 'One manager: the apostrophe stands before the *s*.'
  strict: true
- id: english-grammar/people-and-things/show-whose-it-is/practice/director
  kind: type
  q: 'The place of the mark counts here. There is one director. Turn this round so that the owner stands in the middle, and type three words in small letters, with no period: *the office of the director*'
  a: the director's office
  target: true
  why: One owner takes an apostrophe and *s*, and *of* goes.
  strict: true
- id: english-grammar/people-and-things/show-whose-it-is/practice/guests-bus
  kind: type
  q: 'The place of the mark counts here. There are forty guests, and one bus for all of them. Turn this round so that the owners stand in the middle, and type three words in small letters, with no period: *the bus of the guests*'
  a: the guests' bus
  target: true
  why: The plural *guests* ends in *s*, so it takes the apostrophe alone.
  strict: true
- id: english-grammar/people-and-things/show-whose-it-is/practice/childrens-coats
  kind: type
  q: 'The place of the mark counts here. Put the missing apostrophe in, and type all of it: *The childrens coats are wet.*'
  a: The children's coats are wet.
  target: true
  why: '*Children* is a plural with no *s*, so the apostrophe stands before the *s* that you add.'
  strict: true
- id: english-grammar/people-and-things/show-whose-it-is/practice/our-address
  kind: type
  q: 'Type the missing word, the one that goes with *we*: *We moved last week. … new address is on the door.*'
  a: Our
  target: true
  why: '*Our* shows that the address belongs to *us*. It has no apostrophe.'
```

## Flash cards

```quarry-flash
- id: english-grammar/people-and-things/show-whose-it-is/flash/one-owner
  q: The desk of Maria, with the owner first
  a: Maria's desk
  target: a
- id: english-grammar/people-and-things/show-whose-it-is/flash/several-owners
  q: The room of several managers, with the owners first
  a: the managers' room
  target: a
- id: english-grammar/people-and-things/show-whose-it-is/flash/children
  q: The school of the children, with the owners first
  a: the children's school
  target: a
- id: english-grammar/people-and-things/show-whose-it-is/flash/its
  q: '*Its* or *it''s*? *The company changed … name.*'
  a: its
  target: a
- id: english-grammar/people-and-things/show-whose-it-is/flash/they
  q: Which word goes with *they* and shows the owner, before a noun?
  a: their
  target: a
```

## Quick checks

```quarry-quick
- id: english-grammar/people-and-things/show-whose-it-is/quick/several
  q: '*The managers'' room*: does it belong to one manager or to several?'
  a: To several.
  why: The apostrophe follows the *s* of the plural *managers*.
  cite: cambridge-possession
- id: english-grammar/people-and-things/show-whose-it-is/quick/its-its
  q: When is *it's* right, with the apostrophe?
  a: When it stands for *it is* or *it has*.
  why: '*It''s late* is *it is late*. To show an owner, write *its*.'
  cite: cambridge-apostrophe
```
