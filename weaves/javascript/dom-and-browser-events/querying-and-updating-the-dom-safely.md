---
id: "1746a431-c973-5aff-a767-cf161499a5c5"
slug: querying-and-updating-the-dom-safely
title: Querying and updating the DOM
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: javascript/dom-and-browser-events/querying-and-updating-the-dom-safely
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: mdn-dom
    publisher: Mozilla
    title: 'MDN Web Docs: Introduction to the DOM'
    url: https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction
    accessed: "2026-12-09"
  - id: mdn-textcontent
    publisher: Mozilla
    title: 'MDN Web Docs: Node.textContent'
    url: https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent
    accessed: "2026-12-09"
  - id: mdn-script
    publisher: Mozilla
    title: 'MDN Web Docs: The Script element (defer and async)'
    url: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/script
    accessed: "2026-12-09"
---

# Querying and updating the DOM

## In plain words

The Document Object Model (DOM) represents an HTML page as a live tree of element and text nodes that JavaScript inspects and updates. Scripts locate nodes with `querySelector` and `querySelectorAll`, build elements with `document.createElement`, and assign untrusted strings to `textContent` rather than `innerHTML` because `textContent` inserts characters as literal text rather than parsing HTML markup or script tags (cross-site scripting, XSS). [src:mdn-dom] [src:mdn-textcontent]

`document.querySelector(selector)` returns the first matching `Element` or `null` when nothing matches, so check for `null` before reading properties. `document.querySelectorAll(selector)` returns a static `NodeList` that supports `for...of` and `forEach`, and `[...nodes]` turns it into a full array for `map` or `filter`. [src:mdn-dom]

Load external classic browser scripts with the `defer` attribute (module scripts defer by default, and `defer` has no effect on inline classic scripts) so the browser downloads the script while parsing HTML and runs it only after the DOM tree exists. By contrast, an `async` script executes as soon as it finishes downloading, in arbitrary order, which can race against DOM parsing. [src:mdn-script]

## Picture

```quarry-visual
caption: HTML elements form a parent-child DOM tree descending from document through html and body to page elements. [src:mdn-dom]
alt: 'Top-down tree diagram: document connects to html, then body, then main, which branches to h1 (Tasks) and ul.list, which branches to two li items (Read and Test).'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        D[document] --> R[html]
        R --> B[body]
        B --> M[main]
        M --> H[h1: Tasks]
        M --> U[ul.list]
        U --> L1[li: Read]
        U --> L2[li: Test]
    title: DOM parent-child tree
  alt: Tree diagram rooted at document, descending through html and body to main, then branching into h1 Tasks and ul.list with child nodes li Read and li Test.
```

![Tree diagram rooted at document, descending through html and body to main, then branching into h1 Tasks and ul.list with child nodes li Read and li Test.](./assets/diagrams/querying-and-updating-the-dom-safely-picture-1.svg)

## Why it works

Assigning user-supplied text to `innerHTML` invokes the browser's HTML parser, which turns angle brackets and inline attributes into live DOM nodes and script handlers. Assigning text to `textContent` creates a plain text node without running the HTML parser. [src:mdn-textcontent]

## The rule

Use `textContent` (never `innerHTML`) for any untrusted or dynamic string, build structure with `document.createElement` and `.append(...)`, and load external classic DOM scripts with `defer` (module scripts defer by default, and `defer` has no effect on inline classic scripts) so queried elements exist after HTML parsing. [src:mdn-textcontent] [src:mdn-script]

## How to do it

1. Load external classic page scripts with `defer` (module scripts defer by default, and `defer` has no effect on inline classic scripts) so DOM queries run after HTML parsing finishes. [src:mdn-script]
2. Locate elements with `document.querySelector(".list")` and guard against `null` when an element may be absent.
3. Create new elements via `const li = document.createElement("li")`, set `li.textContent = rawText`, and add classes via `li.classList.add("item")`.
4. Attach multiple nodes in one insertion with `parent.append(...)` or by grouping them into a `DocumentFragment` first. [src:mdn-dom]

## Worked example

```quarry-example
- id: javascript/dom-and-browser-events/querying-and-updating-the-dom-safely/safe-tree-update
  title: Query nodes by class and append untrusted text as a literal text node
  code: |
    const tree = {
      tag: "ul",
      children: [
        { tag: "li", cls: "item", text: "Read spec" },
        { tag: "li", cls: "item done", text: "Write test" }
      ]
    };
    function queryAllByClass(root, name) {
      return root.children.filter((el) => el.cls.split(" ").includes(name));
    }
    function appendTextNode(parent, rawText) {
      parent.children.push({ tag: "li", cls: "item", text: String(rawText) });
    }
    appendTextNode(tree, "<img src=x>");
    const items = queryAllByClass(tree, "item");
    console.log(items.length, items[2].text);
  stdin: ""
  output: "3 <img src=x>\n"
  text: 'Appending untrusted text as a text field mirrors `li.textContent = rawText`: the angle brackets stay inert text inside the third `li` node instead of being parsed into a new child element. `queryAllByClass` mirrors `querySelectorAll(".item")` by matching whole space-separated class tokens. [src:mdn-dom] [src:mdn-textcontent]'
```

## Trace

```quarry-trace
caption: Trace appending a plain li object with a literal text property and class-based querying
columns:
- Step
- tree.children.length
- Last child text
- Parsed as HTML?
rows:
- cells:
  - Initial tree
  - "2"
  - '"Write test"'
  - "No"
  text: Starts with two li nodes matching class item. [src:mdn-dom]
- cells:
  - appendTextNode(tree, "<img src=x>")
  - "3"
  - '"<img src=x>"'
  - "No"
  text: The helper pushes a new plain object with tag "li", cls "item", and its text property set to String(rawText) verbatim, mirroring li.textContent = rawText without parsing markup (appending a bare Text node in the real DOM would not increment Element.children.length). [src:mdn-dom] [src:mdn-textcontent]
- cells:
  - queryAllByClass(tree, "item")
  - "3"
  - '"<img src=x>"'
  - "No"
  text: Matches all three li nodes whose class list contains the token "item". [src:mdn-dom]
```

## The trap

Placing a classic script without `defer` or `async` in the document head pauses HTML parsing and runs before body elements exist, causing `document.querySelector(...)` to return `null` (and an `async` head script can also run before body elements exist if its download finishes early). Another common mistake is concatenating user input into `el.innerHTML = "<li>" + name + "</li>"`, which parses markup whenever `name` contains HTML tags. [src:mdn-textcontent] [src:mdn-script]

## Quick checks

```quarry-quick
- id: javascript/dom-and-browser-events/querying-and-updating-the-dom-safely/qc-textcontent-vs-innerhtml
  q: How does assigning user-provided text to `el.textContent` differ from assigning it to `el.innerHTML`?
  a: textContent inserts characters as a plain text node without running the HTML parser, whereas innerHTML parses the string as HTML markup.
  why: innerHTML invokes the HTML parser and creates live DOM nodes and event attributes from markup strings; textContent inserts literal characters without HTML parsing.
  cite: mdn-textcontent
- id: javascript/dom-and-browser-events/querying-and-updating-the-dom-safely/qc-defer-vs-async
  q: How does a `defer` script differ from an `async` script with respect to DOM parsing and execution order?
  a: defer waits until HTML parsing finishes and runs scripts in document order; async runs as soon as downloaded in any order.
  why: Both download in parallel with HTML, while defer executes after HTML parsing completes and preserves document order.
  cite: mdn-script
```
