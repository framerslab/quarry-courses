---
id: "2411d3c0-da94-534c-af45-11f43a25e4e3"
slug: keep-clear-of-the-keywords
title: Keep clear of the keywords
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/readable-code/keep-clear-of-the-keywords
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-keywords
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 2.3.1 Keywords
    url: https://docs.python.org/3.13/reference/lexical_analysis.html#keywords
    accessed: "2026-12-06"
    license: Python Software Foundation License Version 2
  - id: psf-soft-keywords
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 2.3.2 Soft Keywords
    url: https://docs.python.org/3.13/reference/lexical_analysis.html#soft-keywords
    accessed: "2026-12-06"
    license: Python Software Foundation License Version 2
  - id: psf-keyword-module
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, keyword: Testing for Python keywords'
    url: https://docs.python.org/3.13/library/keyword.html
    accessed: "2026-12-06"
    license: Python Software Foundation License Version 2
  - id: think-python-variable-names
    publisher: Allen B. Downey
    title: Think Python, 3rd Edition, 2.3 Variable names
    url: https://allendowney.github.io/ThinkPython/chap02.html#variable-names
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
  - id: psf-print
    publisher: Python Software Foundation
    title: 'Python 3.13 Built-ins Reference, Built-in Functions: print'
    url: https://docs.python.org/3.13/builtins/functions.html#print
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: psf-modules
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 6. Modules
    url: https://docs.python.org/3.13/tutorial/modules.html
    accessed: "2026-12-06"
    license: Python Software Foundation License Version 2
  - id: psf-defining-functions
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 4.8 Defining Functions
    url: https://docs.python.org/3.13/tutorial/controlflow.html#defining-functions
    accessed: "2026-12-06"
    license: Python Software Foundation License Version 2
  - id: psf-len
    publisher: Python Software Foundation
    title: 'Python 3.13 Built-ins Reference, Built-in Functions: len'
    url: https://docs.python.org/3.13/builtins/functions.html#len
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: think-python-debugging
    publisher: Allen B. Downey
    title: Think Python, 3rd Edition, 2.9 Debugging
    url: https://allendowney.github.io/ThinkPython/chap02.html#debugging
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
  - id: w3docs-variable-names
    publisher: W3docs
    title: 'Python Variable Names: Rules and Best Practices, Shadowing Built-ins'
    url: https://www.w3docs.com/learn-python/variable-names#shadowing-built-ins
    accessed: "2026-12-25"
    license: All rights reserved
---

# Keep clear of the keywords

## In plain words

A printed form may already fill some of its boxes, and the rest are left for you.

Python reserves a list of **keywords**, such as `class`, `def`, `if`, `pass` and `True`, which cannot be used as ordinary names. [src:psf-keywords] The `keyword` module can check a word: `keyword.iskeyword("class")` is True, and `keyword.kwlist` lists every keyword. [src:psf-keyword-module] [src:psf-keywords] A few words, `match`, `case`, `type` and `_`, are **soft keywords**: they act as keywords only in certain statements and can still be used as names. [src:psf-soft-keywords]

Remember one sentence: a keyword is spelled exactly as listed and cannot be a name, while a soft keyword can. [src:psf-keywords] [src:psf-soft-keywords] To look it up, see sections 2.3.1 and 2.3.2 of the Python 3.13 language reference. [src:psf-keywords] [src:psf-soft-keywords]

## Picture

```quarry-visual
caption: Which of four words are keywords
alt: 'A table of four words. class is a keyword. Class, with a capital C, is not. match is a soft keyword. print is not a keyword: it is the name of a built-in function. The fourth row is marked. [src:psf-keywords] [src:psf-soft-keywords] [src:psf-print]'
drawing:
  kind: value_rows
  params:
    headings:
    - Word
    - Keyword?
    rows:
    - - class
      - "yes"
    - - Class
      - "no"
    - - match
      - soft
    - - print
      - "no"
    focus:
    - 4
  alt: 'A table of four words. class is a keyword. Class, with a capital C, is not. match is a soft keyword. print is not a keyword: it is the name of a built-in function. The fourth row is marked. [src:psf-keywords] [src:psf-soft-keywords] [src:psf-print]'
```

![A table of four words. class is a keyword. Class, with a capital C, is not. match is a soft keyword. print is not a keyword: it is the name of a built-in function. The fourth row is marked.](./assets/diagrams/keep-clear-of-the-keywords-picture-1.svg)

## Why it works

The keywords must be spelled exactly as listed, so `Class` with a capital is an ordinary name, while `class` is reserved. [src:psf-keywords] Using a keyword as a name, as in `pass = 3`, is a SyntaxError. [src:psf-keywords] [src:think-python-variable-names]

Soft keywords are reserved only where their statement needs them, so older code that already used `match` as a name keeps working. [src:psf-soft-keywords] `print` is not a keyword at all but a built-in function's name. [src:psf-print] [src:psf-keywords]

## The rule

A keyword, such as `class` or `pass`, cannot be used as an ordinary name; `keyword.iskeyword(word)` reports whether a word is one, and the soft keywords `match`, `case`, `type` and `_` can still be names. [src:psf-keywords] [src:psf-keyword-module] [src:psf-soft-keywords]

## How to do it

1. When a name stops the file with a SyntaxError, check it against the keyword list.
2. Write `import keyword` to make the keyword module's names available as `keyword.` and a name [src:psf-modules], then test a word with `keyword.iskeyword("word")`. [src:psf-keyword-module]
3. Choose another name, such as `class_name` or `passed`, when the one you wanted is a keyword.

## Worked example

```quarry-example
- id: programming-in-python/readable-code/keep-clear-of-the-keywords/is-it-a-keyword
  title: Ask the keyword module
  code: |
    import keyword

    print(keyword.iskeyword("class"))
    print(keyword.iskeyword("Class"))
  stdin: ""
  output: |
    True
    False
  text: Predict both lines, then run the file. `class` is a keyword; `Class`, with a capital, is not. [src:psf-keywords]
- id: programming-in-python/readable-code/keep-clear-of-the-keywords/count-the-keywords
  title: Count the keywords
  code: |
    import keyword

    print(len(keyword.kwlist))
    print(keyword.softkwlist)
  stdin: ""
  output: "35\n['_', 'case', 'match', 'type']\n"
  text: 'Run the file. `len(keyword.kwlist)` gives the number of items in the keyword list [src:psf-len]: Python 3.13 has 35 keywords, and its soft keyword list holds four words. [src:psf-keywords] [src:psf-soft-keywords]'
- id: programming-in-python/readable-code/keep-clear-of-the-keywords/a-keyword-as-a-name
  title: A keyword used as a name
  code: |
    pass = 3
    print(pass)
  stdin: ""
  output: ""
  exception: SyntaxError
  text: Run the file. `pass` is a keyword, so `pass = 3` is not valid Python and the file stops with a SyntaxError before any line runs. [src:psf-keywords] [src:think-python-debugging]
- id: programming-in-python/readable-code/keep-clear-of-the-keywords/a-soft-keyword-as-a-name
  title: A soft keyword used as a name
  code: |
    match = "kale"
    print(match)
  stdin: ""
  output: |
    kale
  text: Run the file. `match` is a soft keyword, so it can still be a name [src:psf-soft-keywords], and print writes the string it names. [src:psf-print]
```

## Trace

```quarry-trace
caption: Trace the ask the keyword module program
columns:
- Line
- What Python works out
- Output
rows:
- cells:
  - '`import keyword`'
  - keyword names the module
  - —
  text: The import makes the keyword module available. [src:psf-modules]
- cells:
  - '`print(keyword.iskeyword("class"))`'
  - iskeyword("class") is True
  - "True"
  text: class is in the keyword list. [src:psf-keywords]
- cells:
  - '`print(keyword.iskeyword("Class"))`'
  - iskeyword("Class") is False
  - "False"
  text: Keywords are spelled exactly, so Class is not one. [src:psf-keywords]
```

## The trap

`print` and `int` are not keywords, so Python lets you assign to them [src:psf-keywords] [src:w3docs-variable-names], but your name then hides the built-in function wherever your name is visible, because Python looks a name up in the current function, then among the names bound at the top level of the file, and only then among the built-in names. [src:psf-defining-functions] [src:w3docs-variable-names]

`True`, `False` and `None` are keywords, with capitals: `true` is an ordinary name. [src:psf-keywords]

## Quick checks

```quarry-quick
- id: programming-in-python/readable-code/keep-clear-of-the-keywords/which-keyword
  q: 'Which of these is a keyword in Python 3.13: `If`, `if`, `iff`?'
  a: if.
  why: Keywords are spelled exactly as listed, so only the lowercase if is one.
  cite: psf-keywords
- id: programming-in-python/readable-code/keep-clear-of-the-keywords/soft-name
  q: Can `type = "seed"` run in Python 3.13, or is it a SyntaxError?
  a: It can run.
  why: type is a soft keyword, which can still be used as a name.
  cite: psf-soft-keywords
```
