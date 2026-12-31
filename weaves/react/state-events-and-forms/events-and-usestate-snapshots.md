---
id: cd7512ec-464b-5b45-bf8f-7974f9b7a0ba
slug: events-and-usestate-snapshots
title: Events and useState snapshots
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: react/state-events-and-forms/events-and-usestate-snapshots
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: react-events
    publisher: Meta / React Core Team
    title: 'React Docs: Responding to Events'
    url: https://react.dev/learn/responding-to-events
    accessed: "2026-12-09"
  - id: react-state-memory
    publisher: React (a Series of LF Projects, LLC)
    title: 'React Docs: State: A Component''s Memory'
    url: https://react.dev/learn/state-a-components-memory
    accessed: "2026-12-23"
    license: CC BY 4.0
  - id: react-render-commit
    publisher: Meta / React Core Team
    title: 'React Docs: Render and Commit'
    url: https://react.dev/learn/render-and-commit
    accessed: "2026-12-09"
  - id: react-state-snapshot
    publisher: Meta / React Core Team
    title: 'React Docs: State as a Snapshot'
    url: https://react.dev/learn/state-as-a-snapshot
    accessed: "2026-12-09"
  - id: react-dom-components
    publisher: React (a Series of LF Projects, LLC)
    title: 'React Reference: React DOM Components'
    url: https://react.dev/reference/react-dom/components#all-html-components
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: All HTML components
  - id: react-common
    publisher: React (a Series of LF Projects, LLC)
    title: 'React Reference: Common components (e.g. <div>)'
    url: https://react.dev/reference/react-dom/components/common#react-event-object
    accessed: "2026-12-23"
    license: CC BY 4.0
    section: React event object
  - id: react-usestate
    publisher: React (a Series of LF Projects, LLC)
    title: 'React Reference: useState'
    url: https://react.dev/reference/react/useState
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: react-input-ref
    publisher: React (a Series of LF Projects, LLC)
    title: 'React Reference: <input>'
    url: https://react.dev/reference/react-dom/components/input
    accessed: "2026-12-23"
    license: CC BY 4.0
---

# Events and useState snapshots

## In plain words

Components respond to user actions by passing function references to camelCase event props such as `onClick`, `onChange`, and `onSubmit`. [src:react-events] [src:react-dom-components] [src:react-input-ref] React delegates listeners at the root and delivers a normalized synthetic event object. Most events, such as clicks, bubble up the component tree, so `event.stopPropagation()` halts parent handlers and `event.preventDefault()` cancels default browser actions such as form reloads. [src:react-events] [src:react-common]

Local variables inside a component function reset on every render and never trigger updates. Calling `const [count, setCount] = useState(0)` asks React to store a state value between renders and gives you a setter function that requests a new render. A change of state moves through three stages: triggering the update, rendering the component function to compute the next JSX tree, and committing DOM changes to the browser before the browser paints. [src:react-state-memory] [src:react-render-commit]

Crucially, `count` behaves like a read-only snapshot for the render that created the event handler. Calling `setCount(count + 1)` does not mutate `count` inside the currently running handler; instead, it schedules the next render with `count + 1`. Any `console.log(count)` or timer callback created in that same render still reads the snapshot value captured when that render ran. [src:react-state-snapshot]

## Picture

```quarry-visual
caption: A state update requests a render, React changes the DOM during commit only if the rendered output requires it, and then the browser paints the screen. [src:react-render-commit]
alt: 'Horizontal lifecycle flowchart: User Event calls setState to Queue State, triggering Render Function to build a new JSX Snapshot, which goes to Commit DOM and then Browser Paint. [src:react-state-snapshot] [src:react-render-commit]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        E[User Event] -->|setState| Q[Queue State]
        Q --> R[Render Snapshot]
        R -->|Diff| C[Commit DOM]
        C --> P[Browser Paint]
    title: Render, commit, and paint cycle
  alt: Flowchart from left to right showing User Event calling setState to Queue State, then Render Snapshot, Diff into Commit DOM, and finally Browser Paint. [src:react-state-snapshot] [src:react-render-commit]
```

![Flowchart from left to right showing User Event calling setState to Queue State, then Render Snapshot, Diff into Commit DOM, and finally Browser Paint.](./assets/diagrams/events-and-usestate-snapshots-picture-1.svg)

## Why it works

When a user clicks Send on a message form and then switches the recipient before a 3-second confirmation alert fires, snapshot semantics ensure the alert still names the recipient chosen at click time rather than silently reading the newly selected recipient. [src:react-state-snapshot]

## The rule

Pass a function reference (`onClick={handleSave}` or `onClick={() => select(id)}`), never invoke it during render (`onClick={handleSave()}`), and treat every `useState` variable as a fixed snapshot for that render. [src:react-events] [src:react-state-snapshot]

## How to do it

1. Declare component event handlers with descriptive `handle*` names and prop callbacks with `on*` names (`onSelect`). [src:react-events]
2. Pass the handler function itself (`onClick={handleClick}`), and wrap it in an arrow function when you need to supply extra arguments or run inline event logic such as `e.stopPropagation()` before calling the handler. [src:react-events]
3. Store values that change over time and affect rendered output in `useState`, passing an initial value or a lazy initializer function `useState(() => readInitial())` when setup is expensive so React calls it only during initialization. [src:react-state-memory] [src:react-usestate]
4. Read the next value from a local constant (`const next = count + 1; setCount(next);`) if you need to log or pass the updated value inside the same event handler. [src:react-usestate]

## Worked example

```quarry-example
- id: react/state-events-and-forms/events-and-usestate-snapshots/snapshot-model
  title: Trace how a state snapshot stays fixed inside one event handler
  code: |
    function simulateRender(count) {
      let queued = count;
      const setCount = (next) => { queued = next; };

      function handleClick() {
        setCount(count + 1);
        // count is still the snapshot from this render:
        console.log("inside handler:", count, "queued:", queued);
      }

      handleClick();
      return queued;
    }

    const nextCount = simulateRender(0);
    console.log("next render snapshot:", nextCount);
  stdin: ""
  output: |
    inside handler: 0 queued: 1
    next render snapshot: 1
  text: Inside `handleClick`, `count` remains `0` even after `setCount(count + 1)` queues `1`. Only the next render receives the new snapshot `1`. [src:react-state-snapshot]
```

## Trace

```quarry-trace
caption: Trace one click through trigger, render, commit, and paint [src:react-render-commit] [src:react-state-snapshot]
columns:
- Phase
- count snapshot
- Queued state
- DOM button text
rows:
- cells:
  - Initial render and commit
  - "0"
  - None
  - '"Count: 0"'
  text: Component renders with initial state 0 (no update queued) and commits the button to the DOM. [src:react-render-commit]
- cells:
  - Click handler runs
  - "0"
  - "1"
  - '"Count: 0"'
  text: setCount(count + 1) queues 1, while count in this handler stays 0. [src:react-state-snapshot]
- cells:
  - Re-render
  - "1"
  - Consumed (1)
  - '"Count: 0"'
  text: React consumes the queued update, invokes the component function with snapshot 1, and computes new JSX. [src:react-state-snapshot]
- cells:
  - Commit and paint
  - "1"
  - None
  - '"Count: 1"'
  text: React updates only the changed text node in the DOM, and the browser repaints. [src:react-render-commit]
```

## The trap

Writing `onClick={handleDelete(item.id)}` calls `handleDelete` immediately during render instead of waiting for a click; if that unconditional call invokes a state setter (such as `onClick={setOpen(true)}`), every render schedules another render, a loop that React stops with the error "Too many re-renders". Wrap parameterized calls in an arrow function: `onClick={() => handleDelete(item.id)}`. Passing `useState(computeHeavy())` also executes `computeHeavy()` on every re-render; pass the function reference `useState(computeHeavy)` so React calls it only during initialization. [src:react-events] [src:react-usestate]

## Quick checks

```quarry-quick
- id: react/state-events-and-forms/events-and-usestate-snapshots/qc-immediate-invoke
  q: A clickable `<article onClick={openDetails}>` contains a `<button>` that must call `onArchive(post.id)` without also triggering `openDetails`. How should the button's `onClick` prop be written?
  a: 'Pass an arrow function that stops propagation and invokes `onArchive`: `onClick={(e) => { e.stopPropagation(); onArchive(post.id); }}`.'
  why: React synthetic events bubble up to parent handlers unless `e.stopPropagation()` is called, and wrapping `onArchive(post.id)` in an arrow function passes a function reference instead of invoking it during render.
  cite: react-events
- id: react/state-events-and-forms/events-and-usestate-snapshots/qc-snapshot-log
  q: A counter starts at `count = 0`. A button handler calls `setCount(count + 1)` and schedules `setTimeout(() => log(count), 3000)`. The user clicks once at `t = 0` and twice more at `t = 1s` so the screen shows `3` before the first timer fires at `t = 3s`. What value does that first timer log?
  a: "0"
  why: The timer callback created during the `count = 0` render closes over that render's fixed snapshot (`0`), so later re-renders updating the screen to `3` do not change the `count` binding captured by that earlier timer.
  cite: react-state-snapshot
- id: react/state-events-and-forms/events-and-usestate-snapshots/qc-lazy-init
  q: A handler currently reads `score = 10`, updates it with `setScore(score + 5)`, and immediately needs to send the new value `15` to `onSave(nextScore)` in the same click handler. Why does calling `onSave(score)` after `setScore(score + 5)` send `10`, and how should the handler pass `15` instead?
  a: Calling `setScore(score + 5)` leaves the current render's `score` snapshot at `10`, so compute `const nextScore = score + 5;`, then pass `nextScore` to both `setScore(nextScore)` and `onSave(nextScore)`.
  why: '`setScore` only queues a value for the next render. It neither changes this render''s `score` nor returns the new one.'
  cite: react-state-snapshot
```
