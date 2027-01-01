---
id: "0f0ee82e-d9a5-5078-a0ae-13899d72bea7"
slug: add-the-object
title: Say what the verb acts on
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: english-grammar/whole-sentences/add-the-object
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: british-council-adverbials
    publisher: British Council
    title: Where adverbials go in a sentence
    url: https://learnenglish.britishcouncil.org/grammar/english-grammar-reference/where-adverbials-go-sentence
    accessed: "2026-12-31"
    license: © British Council. Cited for facts, in our own words.
    section: after the object or complement
  - id: british-council-verb-patterns
    publisher: British Council
    title: Clause structure and verb patterns
    url: https://learnenglish.britishcouncil.org/grammar/english-grammar-reference/clause-structure-verb-patterns
    accessed: "2026-12-31"
    license: © British Council. Cited for facts, in our own words.
    section: transitive and intransitive verbs
  - id: cambridge-objects
    publisher: Cambridge Dictionary
    title: Objects
    url: https://dictionary.cambridge.org/grammar/british-grammar/objects
    accessed: "2026-12-31"
    license: © Cambridge University Press & Assessment. Cited for facts, in our own words.
    section: direct objects; no objects with linking verbs
  - id: excelsior-action
    publisher: Excelsior Online Writing Lab
    title: Action Verbs
    url: https://owl.excelsior.edu/grammar-essentials/parts-of-speech/verbs/action-verbs/
    accessed: "2026-12-31"
  - id: germanna-objects
    publisher: Germanna Community College, Academic Center for Excellence
    title: Direct / Indirect Object
    url: https://www.germanna.edu/wp-content/uploads/tutoring/handouts/Direct-and-Indirect-Objects.pdf
    accessed: "2026-12-31"
    license: © Germanna Community College. Cited for facts, in our own words.
    section: I, the direct object and the question that finds it
  - id: ggw-objects
    publisher: Capital Community College Foundation
    title: Predicates, Objects, Complements
    url: https://guidetogrammar.org/grammar/objects.htm
    accessed: "2026-12-31"
  - id: languagelog-nonintervention
    publisher: Language Log
    title: Nonintervention
    url: https://languagelog.ldc.upenn.edu/nll/?p=114
    accessed: "2026-12-31"
    license: © the author. Cited for facts, in our own words.
    section: what may stand between a verb and its object
  - id: national-curriculum-glossary
    publisher: Department for Education, England
    title: 'The national curriculum in England: English glossary'
    url: https://assets.publishing.service.gov.uk/media/5a7c8e4ded915d48c24108e2/English_Glossary.pdf
    accessed: "2026-12-31"
    license: Open Government Licence v3.0. Cited for facts, in our own words.
    section: verb; subject; object
---

# Say what the verb acts on

## In plain words

What the verb acts on is the object, and it normally stands right after the verb [src:national-curriculum-glossary]. In *Lena signed the contract*, the object is *the contract*.

To find it, look at the verb first. A linking verb such as *is* has no object [src:cambridge-objects]: in *Omar is an accountant*, the last words say what Omar is. After any other verb, ask *who* or *what*, and the answer is normally the object [src:germanna-objects]. *Lena signed what?* *The contract.* The question also works when nobody touches anything. *We need what?* *More time.*

With some verbs the question has no answer, because they have no object [src:british-council-verb-patterns]. *The train arrived* is a whole sentence, and nobody can say *arrived what*.

## The pattern

```quarry-pattern
slots:
- name: subject
  say: Lena
  gloss: who signed?
- name: verb
  say: signed
  gloss: what she did
- name: object
  say: the contract
  gloss: signed what?
note: 'Subject, verb, object: keep this order.'
sentence: english-grammar/whole-sentences/add-the-object/say/lena-signed
```

## Sentences

```quarry-sentences
- id: english-grammar/whole-sentences/add-the-object/say/lena-signed
  say: Lena signed the contract.
  words:
  - w: Lena
    means: the subject
  - w: signed
    means: the verb
  - w: the contract
    means: 'the object: signed what?'
  means: It tells what Lena signed.
- id: english-grammar/whole-sentences/add-the-object/say/more-time
  say: We need more time.
  words:
  - w: We
    means: the subject
  - w: need
    means: the verb
  - w: more time
    means: 'the object: need what?'
  means: It says what we need.
- id: english-grammar/whole-sentences/add-the-object/say/train-arrived
  say: The train arrived.
  words:
  - w: The train
    means: the subject
  - w: arrived
    means: the verb, with no object
  means: It tells what happened. Nothing is missing.
- id: english-grammar/whole-sentences/add-the-object/say/company-cars
  say: The company sells used cars.
  words:
  - w: The company
    means: the subject
  - w: sells
    means: the verb
  - w: used cars
    means: 'the object: sells what?'
  means: It says what the company sells.
- id: english-grammar/whole-sentences/add-the-object/say/omar-client
  say: Omar called the client.
  words:
  - w: Omar
    means: the subject
  - w: called
    means: the verb
  - w: the client
    means: 'the object: the person he called'
  means: It tells which person Omar called.
  note: 'Turn it around and the client makes the call: *The client called Omar.*'
- id: english-grammar/whole-sentences/add-the-object/say/baby-slept
  say: The baby slept.
  words:
  - w: The baby
    means: the subject
  - w: slept
    means: the verb, with no object
  means: It tells what the baby did.
```

## Why it works

The words *the client* look the same in *The client called Omar* and in *Omar called the client* [src:ggw-objects]. So the place has to tell the two apart: the one who calls stands before the verb, and the one who is called stands after it [src:national-curriculum-glossary]. English also keeps a short object next to its verb [src:languagelog-nonintervention], so your reader finds *the contract* right after *signed*.

## The rule

Look at the verb first. A linking verb takes no object: the words after it tell more about the subject [src:cambridge-objects]. After any other verb, ask *who* or *what*: *Lena signed what?* The answer is normally the direct object [src:germanna-objects]. It usually comes straight after the verb [src:national-curriculum-glossary], and a place or a time usually comes after it [src:british-council-adverbials]. In *Lena gave Tom a book*, ask what Lena gave: *a book*. School grammar calls it the direct object, and *Tom*, who gets it, the indirect object [src:ggw-objects]. Some verbs, such as *arrive*, take no object [src:british-council-verb-patterns].

## Dialogue

```quarry-dialogue
title: A contract comes back
lines:
- who: Omar
  say: The contract arrived.
  words:
  - w: The contract
    means: the subject
  - w: arrived
    means: the verb, with no object
  means: Omar tells what happened.
- who: Lena
  say: I signed both copies.
  words:
  - w: I
    means: the subject
  - w: signed
    means: the verb
  - w: both copies
    means: the object
  means: Lena tells what she did.
- who: Omar
  say: The client needs one copy.
  words:
  - w: The client
    means: the subject
  - w: needs
    means: the verb
  - w: one copy
    means: the object
  means: Omar says what the client needs.
- who: Lena
  say: I have an envelope.
  words:
  - w: I
    means: the subject
  - w: have
    means: the verb
  - w: an envelope
    means: the object
  means: Lena says what she has.
```

## Worked example

```quarry-example
id: english-grammar/whole-sentences/add-the-object/example/put-three-facts-into-one-sentence
title: Put three facts into one sentence
q: 'Who: the customer. What this person did: returned. What: the shoes. Write one sentence.'
steps:
- do: 'Start with the subject: *the customer*.'
  because: The customer is the one who acts.
- do: 'Add the verb: *returned*.'
  because: The verb follows its subject.
- do: 'Ask *Returned what?* and put the answer next: *the shoes*.'
  because: The object stands right after the verb.
a: The customer returned the shoes.
a_words:
- w: The customer
  means: the subject
- w: returned
  means: the verb
- w: the shoes
  means: the object
```

## The trap

Wrong: *Lena signed yesterday the contract.* Right: *Lena signed the contract yesterday.* To notice it, ask *signed what?* A short answer such as *the contract* normally comes right after the verb, and the time follows it. A long object often waits until after the time [src:languagelog-nonintervention]: *She announced yesterday that the office closes in June.*

## Reminders

```quarry-remind
- skill: Find who or what the verb belongs to
  text: The subject answers *Who signed?* The object answers *Signed what?*
- skill: Say what something is
  text: Where *am*, *is*, *are*, *was* or *were* is the whole verb, it is a linking verb. So are *seem* and *become* in *The office seems quiet* and *Lena became a nurse*. No object follows them there.
```

## Practice

```quarry-practice
- id: english-grammar/whole-sentences/add-the-object/practice/cars
  kind: pick
  q: What is the object of *The company sells used cars*?
  options:
  - The company
  - sells
  - used cars
  a: used cars
  target: true
  why: The company sells what? *Used cars*.
- id: english-grammar/whole-sentences/add-the-object/practice/no-object
  kind: pick
  q: Which sentence has no object?
  options:
  - The plane landed.
  - The pilot opened the door.
  - We need a taxi.
  a: The plane landed.
  target: true
  why: '*Landed* has no object here. The sentence is whole without one.'
- id: english-grammar/whole-sentences/add-the-object/practice/right-order
  kind: pick
  q: Which sentence has the usual English order?
  options:
  - She sent on Friday the invoice.
  - She sent the invoice on Friday.
  a: She sent the invoice on Friday.
  target: true
  why: The object *the invoice* comes straight after *sent*, and the day comes after the object.
- id: english-grammar/whole-sentences/add-the-object/practice/watches
  kind: type
  q: 'Type the whole object, two words: *Our shop repairs old watches.*'
  a: old watches
  target: true
  why: Our shop repairs what? *Old watches*. Both words are the answer.
- id: english-grammar/whole-sentences/add-the-object/practice/contract
  kind: order
  q: Lena had the pen. Put the tiles in order.
  tiles:
  - the contract.
  - Lena
  - signed
  a: Lena signed the contract.
  why: Subject, verb, object.
- id: english-grammar/whole-sentences/add-the-object/practice/driver
  kind: type
  q: 'Make a sentence. Who: *the driver*. Did what: *lost*. What: *the key*.'
  a: The driver lost the key.
  target: true
  why: The one who acts, the verb, then what was lost.
- id: english-grammar/whole-sentences/add-the-object/practice/mend-invoice
  kind: type
  q: 'Correct the word order, and keep *yesterday* at the end: *Tom paid yesterday the invoice.*'
  a: Tom paid the invoice yesterday.
  target: true
  why: 'The time goes after the object: *paid*, then *the invoice*, then *yesterday*.'
- id: english-grammar/whole-sentences/add-the-object/practice/client-calls
  kind: type
  q: Omar's phone rang, and it was the client. Who called whom? Answer in four words, with *Omar*, *called* and *the client*.
  a: The client called Omar.
  target: true
  why: The one who acts comes first. *Omar* is the object, so his name follows the verb.
```

## Flash cards

```quarry-flash
- id: english-grammar/whole-sentences/add-the-object/flash/object
  q: What does the object of a verb show?
  a: Who or what the verb acts on, or what somebody has or needs.
- id: english-grammar/whole-sentences/add-the-object/flash/place
  q: Where does the object normally stand?
  a: Right after the verb.
- id: english-grammar/whole-sentences/add-the-object/flash/contract
  q: The object of *Lena signed the contract.*
  a: the contract
  target: a
- id: english-grammar/whole-sentences/add-the-object/flash/client
  q: The object of *Omar called the client.*
  a: the client
  target: a
- id: english-grammar/whole-sentences/add-the-object/flash/none
  q: The object of *The baby slept.*
  a: There is none.
```

## Quick checks

```quarry-quick
- id: english-grammar/whole-sentences/add-the-object/quick/find
  q: In *Lena signed the contract*, which question finds the object?
  a: '*Lena signed what?*'
  why: The answer is *the contract*. It shows what the verb *signed* acts on.
  cite: ggw-objects
- id: english-grammar/whole-sentences/add-the-object/quick/without
  q: Can a sentence be whole with no object?
  a: Yes. *The train arrived* is whole.
  why: You cannot ask *Arrived what?* Verbs such as *arrive* take no object.
  cite: excelsior-action
```
