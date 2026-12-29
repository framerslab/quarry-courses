---
id: "713b5795-6fa3-5901-8de7-fae6542df963"
slug: refs-and-dom-escape-hatches
title: Refs and DOM escape hatches
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: react/reducers-context-and-effects/refs-and-dom-escape-hatches
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: react-refs
    publisher: Meta / React Core Team
    title: 'React Docs: Referencing Values with Refs'
    url: https://react.dev/learn/referencing-values-with-refs
    accessed: "2026-12-09"
  - id: react-dom-refs
    publisher: Meta / React Core Team
    title: 'React Docs: Manipulating the DOM with Refs'
    url: https://react.dev/learn/manipulating-the-dom-with-refs
    accessed: "2026-12-09"
  - id: react-use-ref
    publisher: Meta / React Core Team
    title: 'React Reference: useRef'
    url: https://react.dev/reference/react/useRef
    accessed: "2026-12-09"
---

# Refs and DOM escape hatches

## In plain words

Sometimes a component must remember information between renders without re-rendering when that information changes, such as a `setInterval` timer ID, a previous scroll position, or an imperative handle to a browser DOM element. Calling `const ref = useRef(initialValue)` returns a persistent plain object `{ current: initialValue }` that survives every render and lets you mutate `ref.current` directly without scheduling a React render. [src:react-refs] [src:react-use-ref]

The most common escape hatch is attaching a ref to a host DOM element via `<input ref={inputRef} />`. After React commits the element to the browser DOM, it sets `inputRef.current` to the live `HTMLInputElement` (and sets it back to `null` when unmounted). Inside an event handler or effect, you can then call imperative browser APIs that React does not model declaratively: `inputRef.current?.focus()`, `node.scrollIntoView({ behavior: "smooth" })`, `video.play()`, or `node.getBoundingClientRect()`. [src:react-dom-refs]

Because rendering must stay pure (React can replay or discard renders, as in development `<StrictMode>`) and mutating `ref.current` does not trigger a re-render, avoid reading or writing `ref.current` or calling imperative DOM APIs during rendering itself, with one exception: predictable one-time lazy initialization such as `if (ref.current === null) ref.current = createExpensive()`. For component-owned values that change and must trigger a re-render, use `useState` (props and derived values render directly). For variable-length lists of DOM nodes, you cannot call `useRef()` inside a loop or `.map()` because Hooks must be called in the same number and order on every render; instead, hold a `Map` inside a single top-level `useRef` and pass a ref callback (`ref={(node) => ...}`): React invokes the callback with the mounted DOM node on commit (so you store it in the `Map`) and invokes it with `null` when the element unmounts or detaches (so you delete that ID from the `Map`). [src:react-use-ref] [src:react-dom-refs]

## Picture

```quarry-visual
caption: useRef persists mutable values and DOM handles across renders without scheduling a re-render (avoiding reads or writes during render except for predictable one-time initialization), whereas setting a different useState value schedules a re-render (React can skip when Object.is considers the new state equal). [src:react-use-ref]
alt: Three-column table comparing useState and useRef across Persists render (Yes vs Yes), Triggers render (When changed, since setting a different state schedules a re-render, vs No), Mutate directly (Never vs ref.current), and Read in render (Standard vs One-time init), highlighting Triggers render and Mutate directly. [src:react-use-ref]
drawing:
  kind: value_rows
  params:
    headings:
    - Feature
    - useState
    - useRef
    rows:
    - - Persists render
      - "Yes"
      - "Yes"
    - - Triggers render
      - When changed
      - "No"
    - - Mutate directly
      - Never
      - ref.current
    - - Read in render
      - Standard
      - One-time init
    focus:
    - 2
    - 3
  alt: Comparison table contrasting useState and useRef across render persistence, re-render scheduling (setting a different state schedules a re-render vs no re-render), direct mutability, and reading during render (one-time init exception). [src:react-use-ref]
```

![Comparison table contrasting useState and useRef across render persistence, re-render scheduling (setting a different state schedules a re-render vs no re-render), direct mutability, and reading during render (one-time init exception).](./assets/diagrams/refs-and-dom-escape-hatches-picture-1.svg)

## Why it works

Refs give you an escape hatch to imperative browser APIs (focus, media playback, canvas, measurement) and non-visual mutable bookkeeping (timer IDs) without mixing non-rendered handles into render state or conflicting with React's DOM management. [src:react-dom-refs]

## The rule

Ask whether changing a value must change the rendered output: if yes, store it in `useState` (or compute it from props and state); if no, store the mutable value or DOM handle in `useRef` and read or write `ref.current` inside event handlers, effects, or ref callbacks during commit (outside one-time lazy initialization during render). [src:react-refs] [src:react-use-ref]

## How to do it

1. Initialize DOM refs with `useRef(null)` and attach them to the JSX host element with `ref={inputRef}`. [src:react-dom-refs]
2. Access `inputRef.current` inside event handlers or `useEffect` callbacks, guarding with optional chaining (`inputRef.current?.focus()`). [src:react-dom-refs]
3. Store interval or timeout IDs in a ref (`timerRef.current = setInterval(...)`) so a Stop button or cleanup function can call `clearInterval(timerRef.current)`. [src:react-refs]
4. Avoid mutating DOM nodes managed by React (such as calling `node.remove()` or editing `innerHTML` on React-owned children), which can cause reconciliation errors. [src:react-dom-refs]

## Worked example

```quarry-example
- id: react/reducers-context-and-effects/refs-and-dom-escape-hatches/timer-and-dom-ref
  title: Model storing and clearing a real interval handle in a { current } ref object
  code: |
    function createTimerModel() {
      const timerIdRef = { current: null }; // Models useRef(null)
      let renderCount = 0;

      function start() {
        if (timerIdRef.current !== null) return "already-running";
        timerIdRef.current = setInterval(() => {}, 1000);
        return `started:${timerIdRef.current !== null}`;
      }

      function stop() {
        const hadTimer = timerIdRef.current !== null;
        clearInterval(timerIdRef.current);
        timerIdRef.current = null;
        return `stopped:${hadTimer}:renders=${renderCount}`;
      }

      return { start, stop };
    }

    const timer = createTimerModel();
    console.log(timer.start(), timer.start(), timer.stop());
  stdin: ""
  output: |
    started:true already-running stopped:true:renders=0
  text: This standalone JavaScript model uses a persistent `{ current }` object like the one `useRef(null)` returns. Writing the real `setInterval` handle to `timerIdRef.current`, guarding against a second start, and passing it to `clearInterval` on stop keep the handle across calls without calling a state setter or incrementing `renderCount`. [src:react-refs]
```

## Trace

```quarry-trace
caption: Trace a DOM ref lifecycle across mount, event focus, and unmount [src:react-dom-refs]
columns:
- Lifecycle step
- inputRef.current
- DOM node attached?
rows:
- cells:
  - During initial render
  - "null"
  - No (not committed yet)
  text: The JSX has not been committed to the DOM yet, so current is still null. [src:react-dom-refs]
- cells:
  - After mount commit
  - HTMLInputElement
  - Yes (committed in DOM)
  text: React assigns the live DOM node to inputRef.current during commit before effects run. [src:react-dom-refs]
- cells:
  - User clicks Focus button
  - HTMLInputElement
  - Yes (available in handler)
  text: inputRef.current?.focus() moves browser keyboard focus imperatively. [src:react-dom-refs]
- cells:
  - Component unmounts
  - "null"
  - No (detached)
  text: React clears inputRef.current back to null when the DOM node unmounts. [src:react-dom-refs]
```

## The trap

Storing rendered UI data in `countRef.current += 1` and displaying `<span>{countRef.current}</span>` leaves the screen stale because mutating `ref.current` never schedules a React re-render; values that must update JSX belong in `useState` instead. [src:react-refs]

## Quick checks

```quarry-quick
- id: react/reducers-context-and-effects/refs-and-dom-escape-hatches/qc-ref-no-rerender
  q: 'A stopwatch tracks two values: `intervalId` (used only by a Stop button to call `clearInterval`) and `elapsedMs` (rendered inside `<p>{elapsedMs} ms</p>`). Which belongs in `useRef` and which belongs in `useState`, and why?'
  a: Store intervalId in useRef and elapsedMs in useState because mutating ref.current does not schedule a re-render, whereas elapsedMs must re-render the displayed text when it changes.
  why: Putting `intervalId` in `useState` would trigger an unnecessary re-render whenever a timer starts even though the UI never displays the ID, whereas storing `elapsedMs` in `useRef` would increment `.current` silently while `<p>{elapsedMs} ms</p>` stayed frozen on screen.
  cite: react-refs
- id: react/reducers-context-and-effects/refs-and-dom-escape-hatches/qc-dom-ref-timing
  q: A media component declares `const videoRef = useRef(null)`, attaches `<video ref={videoRef} src={url} />`, and calls `videoRef.current.play()` directly inside the component render body instead of inside a click handler or `useEffect`. Name two problems with calling it during render.
  a: On the initial render `videoRef.current` is still `null` (throwing a runtime error because the DOM node has not committed yet), and calling imperative DOM APIs during render breaks render purity when React replays or discards renders.
  why: React attaches DOM refs only at commit time and expects render bodies to stay pure; run imperative DOM methods like `.play()` or `.focus()` in event handlers or `useEffect` callbacks.
  cite: react-dom-refs
- id: react/reducers-context-and-effects/refs-and-dom-escape-hatches/qc-ref-callback-list
  q: A chat thread holds a `Map` inside `const nodesRef = useRef(new Map())` and attaches `ref={(node) => { if (node) nodesRef.current.set(msg.id, node); else nodesRef.current.delete(msg.id); }}` to each message `<li>`. What value does React pass to `node` when a message mounts versus when it unmounts, and why cannot each mapped `<li>` call `useRef(null)` directly instead?
  a: React passes the mounted `<li>` DOM node on mount and `null` when that message unmounts (removing the stale entry from the `Map`), whereas calling `useRef(null)` inside `.map()` would vary the number of Hook calls as messages are added or removed.
  why: Hooks must run in the same number and order on every render; a single top-level `Map` ref updated by a ref callback tracks dynamic list nodes on mount and clears them on unmount without calling Hooks in a loop.
  cite: react-dom-refs
```
