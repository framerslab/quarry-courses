---
id: "36bf8a65-3df8-54a7-abe1-0d45bb524732"
slug: overview
title: DOM and browser events
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: javascript/dom-and-browser-events
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - querying-and-updating-the-dom-safely
  - events-bubbling-and-delegation
  - forms-timers-urls-and-browser-storage
---

# DOM and browser events

## The story

Query and update the DOM tree with element APIs and textContent, trace event capture, bubbling, and delegation, and work with forms, timers, URLs, and browser storage.

## Vocabulary

```quarry-vocab
- id: javascript/dom-and-browser-events/vocab/dom
  term: Document Object Model (DOM)
  plain: The live tree of element, attribute, and text objects a browser builds from HTML so scripts can inspect and update a page.
- id: javascript/dom-and-browser-events/vocab/event-bubbling
  term: Event bubbling
  plain: The phase in which an event dispatched on a target element propagates upward through each ancestor element toward document.
- id: javascript/dom-and-browser-events/vocab/event-delegation
  term: Event delegation
  plain: Attaching a single event listener to a common ancestor and matching event.target.closest(...) instead of registering one listener per child.
- id: javascript/dom-and-browser-events/vocab/xss
  term: Cross-site scripting (XSS)
  plain: A security vulnerability where untrusted text is parsed as executable HTML or script inside a page.
- id: javascript/dom-and-browser-events/vocab/defer
  term: defer script attribute
  plain: An HTML script attribute for external classic scripts that downloads the script in parallel with HTML parsing and runs it in document order once the DOM is built.
```
