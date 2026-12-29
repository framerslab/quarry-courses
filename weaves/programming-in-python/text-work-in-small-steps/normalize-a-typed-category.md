---
id: a4180efa-a4e4-5430-8727-0de39072500a
slug: normalize-a-typed-category
title: Normalize a typed category
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/text-work-in-small-steps/normalize-a-typed-category
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-comparisons
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 6.10 Comparisons
    url: https://docs.python.org/3.13/reference/expressions.html#comparisons
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-str-strip
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Types: str.strip'
    url: https://docs.python.org/3.13/library/stdtypes.html#str.strip
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-str-lower
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Types: str.lower'
    url: https://docs.python.org/3.13/library/stdtypes.html#str.lower
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-str-casefold
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Types: str.casefold'
    url: https://docs.python.org/3.13/library/stdtypes.html#str.casefold
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-input
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Functions: input'
    url: https://docs.python.org/3.13/library/functions.html#input
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
---

# Normalize a typed category

## In plain words

A mail room files letters for "KALE", "Kale" and " kale" in the same box.

Two strings are equal only when they have the same characters in the same order, so `'Kale' == 'kale'` is False. [src:psf-comparisons] To compare typed categories, **normalize** each one the same way first: strip the ends, then lower the case. [src:psf-str-strip] [src:psf-str-lower] Calls can be chained, as in `typed.strip().lower()`, because each method returns a string for the next one to work on. [src:psf-str-strip] [src:psf-str-lower]

Remember one sentence: normalize both sides the same way before comparing. To look it up, see str.lower among the string methods in the Built-in Types page of the Python 3.13 library reference. [src:psf-str-lower]

## Picture

```quarry-visual
caption: Three typings of one category and the form strip() then lower() gives [src:psf-str-strip] [src:psf-str-lower]
alt: 'A table of three typings of kale: with a space before and a capital K, in capitals with a space after, and already plain. Each becomes kale in lower case with no spaces. The capitals row is marked. [src:psf-str-strip] [src:psf-str-lower]'
drawing:
  kind: value_rows
  params:
    headings:
    - Typed
    - Normalized
    rows:
    - - ''' Kale'''
      - '''kale'''
    - - '''KALE '''
      - '''kale'''
    - - '''kale'''
      - '''kale'''
    focus:
    - 2
  alt: 'A table of three typings of kale: with a space before and a capital K, in capitals with a space after, and already plain. Each becomes kale in lower case with no spaces. The capitals row is marked. [src:psf-str-strip] [src:psf-str-lower]'
```

![A table of three typings of kale: with a space before and a capital K, in capitals with a space after, and already plain. Each becomes kale in lower case with no spaces. The capitals row is marked.](./assets/diagrams/normalize-a-typed-category-picture-1.svg)

## Why it works

`lower()` converts the cased characters, letters such as K, to lower case and leaves digits and spaces as they are. [src:psf-str-lower] For words in other languages, `casefold()` goes further: it turns 'ß' into 'ss', which `lower()` leaves alone. [src:psf-str-casefold]

Normalizing once, as the text is read, means every later comparison works on the clean value, the same habit as converting a number once.

## The rule

Before comparing typed text, normalize each side the same way, such as with `s.strip().lower()`; `==` on strings is True only when both have the same characters in the same order, case and spaces included. [src:psf-str-strip] [src:psf-str-lower] [src:psf-comparisons]

## How to do it

1. Pick one normal form, such as trimmed and in lower case.
2. Apply it once as the text is read: `category = input().strip().lower()`. [src:psf-input] [src:psf-str-strip] [src:psf-str-lower]
3. Write the values you compare against in that same form, such as `"kale"`.
4. Compare with `==`. [src:psf-comparisons]

## Worked example

```quarry-example
- id: programming-in-python/text-work-in-small-steps/normalize-a-typed-category/same-crop-two-ways
  title: One crop typed two ways
  code: |
    a = " Kale"
    b = "KALE "
    print(a == b)
    print(a.strip().lower())
    print(b.strip().lower())
    print(a.strip().lower() == b.strip().lower())
  stdin: ""
  output: |
    False
    kale
    kale
    True
  text: Predict the four lines, then run the file. The raw values differ in case and spaces; once both are stripped and lowered, they are equal. [src:psf-comparisons] [src:psf-str-strip] [src:psf-str-lower]
- id: programming-in-python/text-work-in-small-steps/normalize-a-typed-category/normalize-as-read
  title: Normalize as the text is read
  code: |
    category = input().strip().lower()
    print(category)
    print(category == "kale")
  stdin: "  KaLe \n"
  output: |
    kale
    True
  text: Save the code as `category.py`, run the file and type two spaces, KaLe and a space. The value is stripped and lowered on the line that reads it, so the comparison with "kale" is True. [src:psf-input] [src:psf-str-strip] [src:psf-str-lower] [src:psf-comparisons]
- id: programming-in-python/text-work-in-small-steps/normalize-a-typed-category/lower-or-casefold
  title: lower or casefold
  code: |
    word = "Straße"
    print(word.lower())
    print(word.casefold())
  stdin: ""
  output: |
    straße
    strasse
  text: Run the file. `lower` keeps ß, which is already lower case; `casefold` turns it into ss. [src:psf-str-lower] [src:psf-str-casefold]
```

## Trace

```quarry-trace
caption: Trace the one crop typed two ways program [src:psf-str-lower]
columns:
- Expression
- Value
rows:
- cells:
  - '`a == b`'
  - "False"
  text: ''' Kale'' and ''KALE '' differ in case and in where the space is. [src:psf-comparisons]'
- cells:
  - '`a.strip()`'
  - '''Kale'''
  text: The space before the word goes. [src:psf-str-strip]
- cells:
  - '`a.strip().lower()`'
  - '''kale'''
  text: The capital K becomes k. [src:psf-str-lower]
- cells:
  - '`a.strip().lower() == b.strip().lower()`'
  - "True"
  text: Both sides are now 'kale', after strip and lower. [src:psf-str-strip] [src:psf-str-lower] [src:psf-comparisons]
```

## The trap

Normalizing only one side fails whenever the other side is not already in that form: `' Kale'.strip().lower() == 'Kale'` is False, because the right side keeps its capital. [src:psf-comparisons] [src:psf-str-lower]

Neither method touches the spaces between words: `'red  kale'` and `'red kale'` stay different after strip and lower. [src:psf-str-strip] [src:psf-str-lower]

## Quick checks

```quarry-quick
- id: programming-in-python/text-work-in-small-steps/normalize-a-typed-category/pea-pod
  q: What does `'PEA pod'.lower()` give?
  a: '`''pea pod''`.'
  why: lower turns the capitals to lower case and leaves the space between the words as it is.
  cite: psf-str-lower
- id: programming-in-python/text-work-in-small-steps/normalize-a-typed-category/case-counts
  q: Is `'Kale' == 'kale'` True or False?
  a: False.
  why: '`==` on strings compares the characters, and K and k are different characters.'
  cite: psf-comparisons
```
