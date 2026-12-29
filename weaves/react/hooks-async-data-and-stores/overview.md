---
id: "49ce85ff-4015-5608-8c1c-08ec2185f8fe"
slug: overview
title: Hooks, async data, and stores
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: react/hooks-async-data-and-stores
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - rules-of-hooks-and-custom-hooks
  - async-fetching-and-cancellation
  - external-stores-and-server-caches
---

# Hooks, async data, and stores

## The story

Follow the Rules of Hooks to extract reusable custom hooks, cancel superseded async fetches with AbortController and ignore flags, and separate client stores from server-state caches.

## Vocabulary

```quarry-vocab
- id: react/hooks-async-data-and-stores/vocab/rules-of-hooks
  term: Rules of Hooks
  plain: The requirement to call ordinary React hooks only at the top level of React function components or custom hooks in the same order on every render (React's `use` API is the exception that may run conditionally or in loops).
- id: react/hooks-async-data-and-stores/vocab/custom-hook
  term: Custom hook
  plain: A function named with a leading use prefix that composes built-in hooks to share stateful logic without sharing the state itself.
- id: react/hooks-async-data-and-stores/vocab/race-condition
  term: Async race condition
  plain: A bug where an older slow network request resolves after a newer fast request and overwrites fresher UI state.
- id: react/hooks-async-data-and-stores/vocab/normalized-state
  term: Normalized state
  plain: Storing records in a flat map keyed by ID plus an ordered array of IDs so each entity exists in one canonical place.
- id: react/hooks-async-data-and-stores/vocab/server-state-cache
  term: Server-state cache
  plain: A client cache keyed by query parameters that deduplicates network fetches, tracks freshness, and invalidates stale remote data.
```
