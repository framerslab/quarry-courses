---
id: "879ba1c4-dbb7-5268-806c-73dc58b2b48f"
slug: events-bubbling-and-delegation
title: Events, bubbling, and delegation
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: javascript/dom-and-browser-events/events-bubbling-and-delegation
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: mdn-events
    publisher: Mozilla
    title: 'MDN Web Docs: Introduction to events'
    url: https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Events
    accessed: "2026-12-09"
  - id: whatwg-dom-events
    publisher: WHATWG
    title: 'DOM Living Standard: Events and dispatching'
    url: https://dom.spec.whatwg.org/#events
    accessed: "2026-12-09"
---

# Events, bubbling, and delegation

## In plain words

Browser events notify JavaScript when users click, type, or submit. Dispatch follows up to three phases: capture down to the target, target execution, and, for events that bubble, bubbling back up through ancestors (events such as `focus` and `blur` do not bubble). Event delegation attaches one listener to a shared ancestor for bubbling events, verifies that `event.target` is an `Element`, and matches targets with `event.target.closest(...)`, covering child elements present at setup and child elements added later. [src:mdn-events] [src:whatwg-dom-events]

Inside a listener, `event.target` is the deepest node where the event was dispatched (usually an element such as an icon inside a button, though it can also be a `Text` node or another `EventTarget`), whereas `event.currentTarget` is the node to which the running listener is attached. Checking `event.target instanceof Element` before calling `const btn = event.target.closest("button[data-action]")` finds the matching button even when the user clicks a nested span inside it. [src:mdn-events]

Register listeners with `el.addEventListener("click", handler)` so multiple independent handlers can coexist, and clean up temporary listeners with `removeEventListener` or an `AbortController` signal. Calling `event.stopPropagation()` halts further propagation to remaining targets along the event path (during capture or bubbling) without canceling the element's default browser action; canceling a default action requires calling `event.preventDefault()` from a non-passive listener on a cancelable event. [src:whatwg-dom-events]

## Picture

```quarry-visual
caption: A click event captures down from document through ul.list to button, then bubbles back up through ul.list (where a delegated listener can handle it) toward document unless stopPropagation() halts further bubbling. [src:mdn-events] [src:whatwg-dom-events]
alt: Sequence diagram with three lifelines labeled document, ul.list, and button, showing downward capture arrows from document through ul.list to button and upward dashed bubble arrows returning from button through ul.list to document.
drawing:
  kind: mermaid
  params:
    source: |-
      sequenceDiagram
        participant Doc as document
        participant List as ul.list
        participant Btn as button
        Doc->>List: capture click
        List->>Btn: target click
        Btn-->>List: bubble (delegated)
        List-->>Doc: bubble continues
    title: Capture, target, and bubbling
  alt: Sequence diagram connecting document, ul.list, and button lifelines with downward arrows to button and upward dashed arrows back through ul.list to document.
```

![Sequence diagram connecting document, ul.list, and button lifelines with downward arrows to button and upward dashed arrows back through ul.list to document.](./assets/diagrams/events-bubbling-and-delegation-picture-1.svg)

## Why it works

Attaching a separate listener to each list item requires registering another listener every time a new item is inserted into the DOM. A single delegated listener on a common ancestor receives bubbled events from existing children and from children inserted afterward. [src:mdn-events]

## The rule

Delegate bubbling events on the nearest stable ancestor: check that `event.target` is an `Element` (`event.target instanceof Element`) before calling `event.target.closest(selector)` (an event target can be a `Text` node, which has no `closest` method), verify that the match is within `event.currentTarget`, and keep `preventDefault()` (canceling a cancelable event's default action from a non-passive listener) and `stopPropagation()` (stopping further propagation along the event path) distinct. [src:mdn-events] [src:whatwg-dom-events]

## How to do it

1. Attach one `addEventListener("click", onListClick)` handler to the stable container element rather than each child.
2. Inside `onListClick(event)`, verify `event.target instanceof Element` before calling `const btn = event.target.closest("button[data-id]")`, and return early if `!btn` or `!event.currentTarget.contains(btn)`. [src:mdn-events]
3. Read item metadata from `btn.dataset.id` and run the requested action.
4. Call `event.preventDefault()` from a non-passive listener only when suppressing a cancelable event's native browser behavior (like link navigation), and avoid `stopPropagation()` unless other listeners along the event path truly must not observe the event. [src:whatwg-dom-events]

## Worked example

```quarry-example
- id: javascript/dom-and-browser-events/events-bubbling-and-delegation/propagation-phases
  title: Trace capture, target, bubbling, and stopPropagation along a DOM path
  code: |
    const path = ["document", "ul", "li", "button"];
    const log = [];
    function dispatch(stopAt) {
      for (const node of path.slice(0, -1)) log.push(`capture:${node}`);
      log.push(`target:${path[path.length - 1]}`);
      for (const node of path.slice(0, -1).reverse()) {
        log.push(`bubble:${node}`);
        if (node === stopAt) break;
      }
    }
    dispatch("ul");
    console.log(log.join(" -> "));
  stdin: ""
  output: |
    capture:document -> capture:ul -> capture:li -> target:button -> bubble:li -> bubble:ul
  text: The event travels top-down through `document`, `ul`, and `li` during capture, runs at `target:button`, then bubbles back through `li` and `ul`. Calling `stopPropagation()` at `ul` stops the bubble phase before `document` receives it. [src:whatwg-dom-events]
```

## Trace

```quarry-trace
caption: Trace each browser propagation phase for a click on button inside a typical page, stopped at ul. [src:whatwg-dom-events]
columns:
- Phase
- Node visited
- Continues?
rows:
- cells:
  - Capture
  - Window -> document -> html -> body -> ul -> li
  - "Yes"
  text: Descends from Window through document and intervening ancestors (html, body, ul, li) toward the target. [src:whatwg-dom-events]
- cells:
  - Target
  - button
  - "Yes"
  text: Executes listeners attached directly to the clicked button.
- cells:
  - Bubble
  - li
  - "Yes"
  text: Ascends from target to its immediate parent.
- cells:
  - Bubble
  - ul
  - No (stopPropagation)
  text: Delegated handler runs on ul and calls stopPropagation() to stop further bubbling, so outer ancestors (body, html, document, and Window) are skipped. [src:whatwg-dom-events]
```

## The trap

Checking `if (event.target.tagName === "BUTTON")` fails whenever the button contains a nested icon or text span, because `event.target` is the inner span rather than the button. Instead, check `event.target instanceof Element` before calling `event.target.closest("button")` (and confirm the match sits inside `event.currentTarget`). Remember that `focus` and `blur` do not bubble (`focusin` and `focusout` do). [src:mdn-events]

## Quick checks

```quarry-quick
- id: javascript/dom-and-browser-events/events-bubbling-and-delegation/qc-target-vs-currenttarget
  q: A delegated click listener is attached to a `ul`, and the user clicks a `span` inside a `button` inside that `ul`. What are `event.target` and `event.currentTarget`?
  a: event.target is the span; event.currentTarget is the ul.
  why: event.target is the deepest node where the event originated (here the clicked span, though an event target can also be a Text node or another EventTarget), while event.currentTarget is the node whose listener is executing (the ul).
  cite: mdn-events
- id: javascript/dom-and-browser-events/events-bubbling-and-delegation/qc-prevent-vs-stop
  q: Does `event.stopPropagation()` stop a clicked link from navigating to its `href`?
  a: No. stopPropagation() stops further propagation; calling event.preventDefault() from a non-passive listener cancels a cancelable click's default navigation.
  why: stopPropagation() stops further propagation to other targets in the event path without canceling default browser behavior; preventDefault() from a non-passive listener cancels a cancelable event's default action.
  cite: whatwg-dom-events
```
