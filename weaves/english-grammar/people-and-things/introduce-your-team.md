---
id: "1503d40f-de23-5c66-b8f3-0f17eda49d30"
slug: introduce-your-team
title: Introduce your team in writing
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: english-grammar/people-and-things/introduce-your-team
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: bc-definite
    publisher: British Council
    title: 'The definite article: ‘the’'
    url: https://learnenglish.britishcouncil.org/grammar/english-grammar-reference/definite-article
    accessed: "2027-01-01"
    license: © British Council. Cited for facts, in our own words.
    section: when the reader knows which one; the definite article with names
  - id: ggw-capitals
    publisher: Capital Community College Foundation
    title: Capitalization
    url: https://guidetogrammar.org/grammar/capitals.htm
    accessed: "2027-01-01"
    license: © Capital Community College Foundation. Cited for facts, in our own words.
    section: people’s titles
  - id: microsoft-capitals
    publisher: Microsoft
    title: Capitalization, Microsoft Writing Style Guide
    url: https://learn.microsoft.com/en-us/style-guide/capitalization
    accessed: "2027-01-01"
    license: © Microsoft. Cited for facts, in our own words.
    section: 'title-style capitalization: titles of people'
  - id: purdue-articles
    publisher: Purdue Online Writing Lab
    title: Using Articles
    url: https://owl.purdue.edu/owl/general_writing/grammar/using_articles.html
    accessed: "2027-01-01"
    license: © The Writing Lab and The OWL at Purdue and Purdue University. Cited for facts, in our own words.
    section: a and an by the sound; membership in a group; names of places; languages
  - id: purdue-capitals
    publisher: Purdue Online Writing Lab
    title: A Little Help with Capitals
    url: https://owl.purdue.edu/owl/general_writing/mechanics/help_with_capitals.html
    accessed: "2027-01-01"
    license: © The Writing Lab and The OWL at Purdue and Purdue University. Cited for facts, in our own words.
    section: names; titles before and after a name; languages
  - id: purdue-clear-pronouns
    publisher: Purdue Online Writing Lab
    title: Using Pronouns Clearly
    url: https://owl.purdue.edu/owl/general_writing/grammar/pronouns/index.html
    accessed: "2027-01-01"
    license: © The Writing Lab and The OWL at Purdue and Purdue University. Cited for facts, in our own words.
    section: refer clearly to a specific noun
  - id: purdue-they
    publisher: Purdue Online Writing Lab
    title: Gendered Pronouns & Singular “They”
    url: https://owl.purdue.edu/owl/general_writing/grammar/pronouns/gendered_pronouns_and_singular_they.html
    accessed: "2027-01-01"
    license: © The Writing Lab and The OWL at Purdue and Purdue University. Cited for facts, in our own words.
    section: the use of they for one person
---

# Introduce your team in writing

## In plain words

To introduce somebody in writing, give the name, say what the person does, and add one fact that helps the reader. *Ana is a designer in our Lisbon office. She speaks Portuguese and English.*

The first sentence has the name and the job. To say what somebody's job is, write *a* or *an*: *a designer* [src:purdue-articles]. Write *the* when there is only one such person there: *the manager of our team* [src:bc-definite]. After that, a pronoun can take the place of the name.

Names of people, cities and languages have a capital [src:purdue-capitals]. The last exercise asks you for an introduction of your own. When it is written, ask three things of each noun. Does it need *a*, *an*, *the* or no article? Is it singular or plural? Does it need a capital?

## The pattern

```quarry-pattern
slots:
- name: name
  say: Ana
  gloss: who?
- name: verb
  say: is
  gloss: joins the two parts
- name: job
  say: a designer
  gloss: what Ana is
- name: where
  say: in our Lisbon office
  gloss: where Ana works
note: The name, the job, then what helps the reader.
sentence: english-grammar/people-and-things/introduce-your-team/say/ana-designer
```

## Sentences

```quarry-sentences
- id: english-grammar/people-and-things/introduce-your-team/say/ana-designer
  say: Ana is a designer in our Lisbon office.
  words:
  - w: Ana
    means: the subject
  - w: is
    means: the verb
  - w: a designer
    means: Ana's job
  - w: in our Lisbon office
    means: where Ana works
  means: It gives her name, her job and the place where she works.
- id: english-grammar/people-and-things/introduce-your-team/say/she-speaks
  say: She speaks Portuguese and English.
  words:
  - w: She
    means: 'the subject: Ana'
  - w: speaks
    means: the verb
  - w: Portuguese and English
    means: the object, two languages with capitals
  means: It adds one fact about Ana.
- id: english-grammar/people-and-things/introduce-your-team/say/her-assistant
  say: Her assistant is Tom.
  words:
  - w: Her
    means: of Ana
  - w: assistant
    means: the person who helps Ana
  - w: is
    means: the verb
  - w: Tom
    means: who it is
  means: It says who Ana's assistant is.
- id: english-grammar/people-and-things/introduce-your-team/say/omar-manager
  say: Omar is the manager of our team.
  words:
  - w: Omar
    means: the subject
  - w: is
    means: the verb
  - w: the manager of our team
    means: Omar's job; the team has one manager
  means: It says who leads the team.
  note: The team has one manager, so *the*.
- id: english-grammar/people-and-things/introduce-your-team/say/clients-questions
  say: He answers the clients' questions.
  words:
  - w: He
    means: 'the subject: Omar'
  - w: answers
    means: the verb
  - w: the clients' questions
    means: 'the object: what several clients ask'
  means: It says that Omar answers what the clients ask.
- id: english-grammar/people-and-things/introduce-your-team/say/work-mondays
  say: Ana and Tom work with us on Mondays.
  words:
  - w: Ana and Tom
    means: the subject, two people
  - w: work
    means: the verb
  - w: with us
    means: with the writer and the others on the team
  - w: on Mondays
    means: when
  means: It says on which day the two work with the team.
```

## Why it works

Your reader meets these people for the first time. *Ana* is the name, *a designer* says what her job is, and *she* shows that you are still speaking of Ana. With the name in every sentence, the text would read like a list. That is a matter of style, and the sentences would still be right.

A pronoun works only while your reader can tell who is meant [src:purdue-clear-pronouns]. *Ana works with Lena. She speaks Portuguese.* Which of the two speaks it? In a case like this, write the name again.

## The rule

Name a person first. After that, use a pronoun such as *he*, *she* or *they* in the place of the name. Where a pronoun could mean two people, use the name again [src:purdue-clear-pronouns]. Use the pronoun that the person uses [src:purdue-they]. Write *a* or *an* to say what somebody's job is, and *the* when only one person there has it [src:purdue-articles] [src:bc-definite].

A job title is the name of somebody's work, such as *sales manager*. A title that stands before a name, as part of it, has a capital: *Mayor Ortiz* [src:purdue-capitals]. After a name, guides to writing give a title small letters [src:purdue-capitals] [src:ggw-capitals]. A company can have a style of its own. Microsoft's guide asks for capitals in people's titles, such as *Vice President* [src:microsoft-capitals]. At work, follow your company's style.

## Table

```quarry-table
caption: Capital or small letter?
head:
- The word
- In a sentence
rows:
- - a name
  - Ana is here.
- - a city
  - Ana lives in Lisbon.
- - a language
  - She speaks Portuguese.
- - a title before a name
  - We met Mayor Ortiz.
- - a job after a name
  - Nina is a sales manager.
target:
- 1
```

## Dialogue

```quarry-dialogue
title: A new colleague asks who does what
lines:
- who: Lena
  say: Is Ana the manager?
  words:
  - w: Is
    means: the verb
  - w: Ana
    means: the subject
  - w: the manager
    means: the job Lena asks about; there is one manager
  means: Lena asks if Ana is the manager.
- who: Omar
  say: No. Ana is a designer.
  words:
  - w: "No"
    means: the answer
  - w: Ana
    means: the subject
  - w: is
    means: the verb
  - w: a designer
    means: Ana's job
  means: Omar says what Ana does.
- who: Lena
  say: Is Tom a designer too?
  words:
  - w: Is
    means: the verb
  - w: Tom
    means: the subject
  - w: a designer
    means: the job Lena asks about
  - w: too
    means: as well
  means: Lena asks if Tom is also a designer.
- who: Omar
  say: He is Ana's assistant.
  words:
  - w: He
    means: 'the subject: Tom'
  - w: is
    means: the verb
  - w: Ana's
    means: of Ana
  - w: assistant
    means: Tom's job
  means: Omar says what Tom does.
- who: Lena
  say: I have a question about an invoice.
  words:
  - w: I
    means: the subject
  - w: have
    means: the verb
  - w: a question about an invoice
    means: the object, new to Omar
  means: Lena says that she wants to ask something about an invoice.
- who: Omar
  say: Please ask Nina. Invoices are her job.
  words:
  - w: Please
    means: makes the request polite
  - w: ask
    means: the verb
  - w: Nina
    means: the object
  - w: Invoices
    means: 'the subject: invoices in general'
  - w: are
    means: the verb
  - w: her job
    means: the work that Nina does
  means: Omar names the person to ask and says why.
- who: Lena
  say: Is her desk on this floor?
  words:
  - w: Is
    means: the verb
  - w: her
    means: of Nina
  - w: desk
    means: the thing
  - w: on this floor
    means: where
  means: Lena asks if Nina's desk is on this floor.
- who: Omar
  say: It is near the printer.
  words:
  - w: It
    means: 'the subject: the desk'
  - w: is
    means: the verb
  - w: near the printer
    means: where; both know which printer
  means: Omar says where the desk is.
```

## Worked example

```quarry-example
id: english-grammar/people-and-things/introduce-your-team/example/introduce-daniel
title: Introduce one person in two sentences
q: Daniel works as a driver for your company, and he speaks French. Introduce him in two sentences. Begin the first with *Daniel is*, give his job, and end it with *for our company*. Begin the second with *he*.
steps:
- do: 'Start with the name and the job: *Daniel is a driver*.'
  because: To say what somebody's job is, use *a* or *an*.
- do: Add *for our company*.
  because: '*Our* shows whose company it is.'
- do: Start the second sentence with *He*.
  because: Only one person has been named, so the reader knows who *he* is.
- do: Write *French* with a capital, and no article.
  because: The name of a language has a capital, and here it stands alone.
a: Daniel is a driver for our company. He speaks French.
a_words:
- w: Daniel
  means: the subject
- w: is
  means: the verb
- w: a driver
  means: Daniel's job
- w: for our company
  means: who he works for
- w: He
  means: 'the subject: Daniel'
- w: speaks
  means: the verb
- w: French
  means: the object, a language
```

## The trap

Wrong: *Ana is designer. She speaks portuguese.* Right: *Ana is a designer. She speaks Portuguese.* When you read for the meaning, you can miss both mistakes. To notice them, go through your text twice. Look first only at the nouns, then only at the capitals.

## Reminders

```quarry-remind
- skill: Name one thing for the first time
  text: 'One person''s job normally takes *a* or *an*: *Lena is an engineer*.'
- skill: Name a thing your reader knows
  text: 'Write *the* for the only one: *the manager of our team*.'
- skill: Speak of things in general
  text: 'The name of a language or a city stands alone: *She speaks Portuguese.*'
- skill: Choose the right form for people
  text: '*She* and *he* are subjects. As the object, and after *to* or *with*, write *her* and *him*.'
- skill: Show whose it is
  text: '*Ana''s assistant* and *her assistant* say the same when the reader knows who *her* is.'
```

## Practice

```quarry-practice
- id: english-grammar/people-and-things/introduce-your-team/practice/nina-engineer
  kind: pick
  q: Four people in the company are engineers, and Nina is one of them. Your reader has not heard of any of them. Which sentence introduces her?
  options:
  - Nina is engineer.
  - Nina is the engineer.
  - Nina is an engineer.
  a: Nina is an engineer.
  target: true
  why: '*An* says what her job is. *The engineer* is for readers who can already tell which engineer you mean.'
- id: english-grammar/people-and-things/introduce-your-team/practice/who-is-she
  kind: pick
  q: '*Ana works with Lena. … speaks Spanish.* You mean Lena. Which word leaves your reader in no doubt?'
  options:
  - She
  - Lena
  - Her
  a: Lena
  target: true
  why: '*She* could be Ana or Lena. The name settles it.'
- id: english-grammar/people-and-things/introduce-your-team/practice/capitals
  kind: type
  q: 'The capitals and the mark count here. Write this statement with both: *ana speaks portuguese and english*'
  a: Ana speaks Portuguese and English.
  target: true
  why: The first word is a name, and both languages are names too.
  strict: true
- id: english-grammar/people-and-things/introduce-your-team/practice/anas-assistant
  kind: type
  q: 'The place of the mark counts here. Say the same in four words. Begin with *Tom*, put Ana''s name before *assistant*, and end with a period: *Tom is the assistant of Ana.*'
  a: Tom is Ana's assistant.
  target: true
  why: One owner takes an apostrophe and *s*. *The* and *of* go.
  strict: true
- id: english-grammar/people-and-things/introduce-your-team/practice/lena-she
  kind: type
  q: 'Lena uses *she*. Put a pronoun in the place of the second *Lena*, and type both sentences: *Lena is a nurse. Lena works at night.*'
  a: Lena is a nurse. She works at night.
  target: true
  why: The second *Lena* is a subject, so the form is *she*.
- id: english-grammar/people-and-things/introduce-your-team/practice/daniel-gaps
  kind: type
  q: 'Fill the three gaps, and type all of it. Use *a* for the job, *his* for the van and *him* in the last one: *Daniel is … driver. … van is white. The clients know … well.*'
  a: Daniel is a driver. His van is white. The clients know him well.
  target: true
  why: '*A* goes with his job, *his* ties the van to Daniel, and *him* is the object of *know*.'
- id: english-grammar/people-and-things/introduce-your-team/practice/nina-office
  kind: type
  q: 'Two articles are missing. Put in *a* once and *an* once, and type both sentences: *Nina is nurse. She has office on this floor.*'
  a: Nina is a nurse. She has an office on this floor.
  target: true
  why: '*Nurse* starts with a consonant sound, and *office* with a vowel sound.'
- id: english-grammar/people-and-things/introduce-your-team/practice/ana-order
  kind: order
  q: Put the tiles in order. Begin with *Ana is*.
  tiles:
  - in our Lisbon office.
  - a designer
  - Ana
  - is
  a: Ana is a designer in our Lisbon office.
  why: The name, the verb, the job, then where.
- id: english-grammar/people-and-things/introduce-your-team/practice/own-team
  kind: say
  q: On paper or in a note, introduce two people you work or live with, in four short sentences. Give each one a name, a job and one more fact. Then say your text and this sentence aloud.
  sentence: english-grammar/people-and-things/introduce-your-team/say/ana-designer
  why: 'You chose the people and the facts, so no one answer is the right one. Check each sentence for three things: the article before a job, the form of each pronoun, and the capitals.'
```

## Flash cards

```quarry-flash
- id: english-grammar/people-and-things/introduce-your-team/flash/anas-job
  q: Ana works as a designer. Say in four words what her job is.
  a: Ana is a designer.
  target: a
- id: english-grammar/people-and-things/introduce-your-team/flash/only-one
  q: The team has one manager, and it is Omar. Say so, and end with *of our team*.
  a: Omar is the manager of our team.
  target: a
- id: english-grammar/people-and-things/introduce-your-team/flash/language
  q: Does the name of a language have a capital?
  a: 'Yes: *Portuguese*, *English*.'
- id: english-grammar/people-and-things/introduce-your-team/flash/toms-job
  q: Tom is the assistant of Ana. Say it in four words, with *Ana's*.
  a: Tom is Ana's assistant.
  target: a
- id: english-grammar/people-and-things/introduce-your-team/flash/again-name
  q: When do you write the name again and not *he* or *she*?
  a: When the pronoun could mean two people.
```

## Quick checks

```quarry-quick
- id: english-grammar/people-and-things/introduce-your-team/quick/why-the
  q: Your reader has never heard of Omar. Why is *the* still right in *Omar is the manager of our team*?
  a: The team has one manager, and *of our team* says which team.
  why: With several managers it would be *a manager*.
  cite: bc-definite
- id: english-grammar/people-and-things/introduce-your-team/quick/title
  q: '*Nina is a sales manager.* Is it a mistake to write *sales manager* with small letters here?'
  a: No. After a name, guides to writing give a job title small letters.
  why: A company can have a style of its own with capitals there. At work, follow it.
  cite: ggw-capitals
```
