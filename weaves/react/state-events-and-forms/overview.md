---
id: b52aad85-da3d-5987-bfc7-a59603efba45
slug: overview
title: State, events, and forms
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: react/state-events-and-forms
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - events-and-usestate-snapshots
  - batching-and-immutable-updates
  - controlled-and-uncontrolled-forms
  - lifting-state-and-derived-values
---

# State, events, and forms

## The story

Handle synthetic browser events, trace useState snapshots across render and commit, update objects and arrays immutably with updater functions, validate controlled and uncontrolled forms, and lift shared state up.

## Vocabulary

```quarry-vocab
- id: react/state-events-and-forms/vocab/synthetic-event
  term: Synthetic event
  plain: React's cross-browser wrapper around a native DOM event that normalizes properties, bubbling, and preventDefault across browsers.
- id: react/state-events-and-forms/vocab/state-snapshot
  term: State snapshot
  plain: The fixed state value captured for one render pass; calling a state setter queues the next render without changing the current render's variable.
- id: react/state-events-and-forms/vocab/updater-function
  term: Updater function
  plain: A pure function passed to a setter, such as `(n) => n + 1` in `setCount((n) => n + 1)`, that computes the next state from the latest queued value instead of the current render's snapshot.
- id: react/state-events-and-forms/vocab/controlled-input
  term: Controlled input
  plain: A form control whose displayed value is driven by React state via value or checked and updated through an onChange handler.
- id: react/state-events-and-forms/vocab/derived-state
  term: Derived state
  plain: A value computed directly from existing props or state during render rather than stored redundantly in a separate useState hook.
```
