---
id: e59a0e5c-7ba6-5a06-8314-3245dd5fb639
slug: overview
title: Reducers, context, and effects
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: react/reducers-context-and-effects
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - complex-state-with-usereducer
  - context-api-and-prop-drilling
  - refs-and-dom-escape-hatches
  - useeffect-deps-and-cleanup
---

# Reducers, context, and effects

## The story

Consolidate multi-action transitions into pure useReducer functions, share state across deep subtrees with Context, hold DOM handles in useRef, and synchronize external systems with useEffect setup and cleanup.

## Vocabulary

```quarry-vocab
- id: react/reducers-context-and-effects/vocab/reducer
  term: Reducer
  plain: A pure function (state, action) => nextState that computes the next state snapshot from the current state and an action object.
- id: react/reducers-context-and-effects/vocab/context
  term: Context
  plain: A React channel created with createContext that lets an ancestor Provider broadcast a value to any descendant calling useContext.
- id: react/reducers-context-and-effects/vocab/prop-drilling
  term: Prop drilling
  plain: Forwarding a prop manually through multiple intermediate components that do not use it to reach a deeply nested child.
- id: react/reducers-context-and-effects/vocab/ref
  term: Ref
  plain: A persistent plain object { current } returned by useRef whose value survives re-renders and can be mutated without scheduling a render.
- id: react/reducers-context-and-effects/vocab/effect-cleanup
  term: Effect cleanup
  plain: The optional teardown function returned from useEffect that cancels subscriptions, timers, or listeners before the next effect or unmount.
```
