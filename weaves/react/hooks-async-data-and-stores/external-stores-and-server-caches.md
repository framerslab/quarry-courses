---
id: "195b5f41-9376-558f-ba5d-88f0afcc88cd"
slug: external-stores-and-server-caches
title: External stores and query caches
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: react/hooks-async-data-and-stores/external-stores-and-server-caches
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: tanstack-overview
    publisher: TanStack
    title: 'TanStack Query Docs: Overview'
    url: https://tanstack.com/query/latest/docs/framework/react/overview
    accessed: "2026-12-09"
  - id: tanstack-keys
    publisher: TanStack
    title: 'TanStack Query Docs: Query Keys'
    url: https://tanstack.com/query/latest/docs/framework/react/guides/query-keys
    accessed: "2026-12-09"
  - id: rtk-essentials
    publisher: Redux Team
    title: 'Redux Toolkit Docs: Redux Essentials Overview'
    url: https://redux.js.org/tutorials/essentials/part-1-overview-concepts
    accessed: "2026-12-09"
  - id: rtk-normalizing
    publisher: Redux Team
    title: 'Redux Toolkit Docs: Normalizing State Shape'
    url: https://redux.js.org/usage/structuring-reducers/normalizing-state-shape
    accessed: "2026-12-09"
  - id: mdn-history
    publisher: Mozilla
    title: 'MDN Web Docs: History API (pushState and popstate)'
    url: https://developer.mozilla.org/en-US/docs/Web/API/History_API
    accessed: "2026-12-09"
---

# External stores and query caches

## In plain words

Once an application grows beyond a few local views, state naturally splits into two very different categories: synchronous client UI state owned by the browser (active sidebar tab, multi-step wizard draft, selected filter IDs, undo stack) and asynchronous server state owned remotely by an API (user profiles, orders, notifications). Mixing both into hand-written `useEffect` calls duplicates network requests across sibling components and forces you to rebuild caching, retries, and stale-data invalidation. [src:tanstack-overview] [src:rtk-essentials]

Dedicated server-state caches such as TanStack Query (or Redux Toolkit's RTK Query) organize remote data by deterministic array query keys like `["project", projectId]`. If four mounted widgets call `useQuery({ queryKey: ["user", id], queryFn })` at the same time, the cache issues a single HTTP request, shares the result across all four widgets, serves fresh cached entries without refetching on revisit, and refreshes stale entries in the background or when a mutation calls `queryClient.invalidateQueries({ queryKey: ["user", id] })`. [src:tanstack-overview] [src:tanstack-keys]

For shared client UI state that spans many distant components and updates frequently (where plain Context would re-render too wide a subtree), external stores such as Redux Toolkit (`configureStore`, `createSlice`, and `useSelector((s) => s.filters.status)`) or lightweight stores like Zustand let each component subscribe to one narrow slice; inside `createSlice` reducers, Immer's built-in draft proxy turns direct-looking assignments into immutable state copies, and by default, `useSelector` compares the selector's return value with strict equality (`===`) and re-renders the component from store updates only when that selected value changes (a selector that returns a freshly allocated object literal such as `(s) => ({ count: s.cart.count })` produces a new reference on every store update, so `===` always treats it as changed even when `count` is unchanged). When storing large collections in a client store, normalize records into `{ ids: [...], entities: { [id]: record } }` so each record lives in one canonical location with O(1) direct lookup by ID and other records can reference that ID without duplicating nested objects (note that copying a plain JS `entities` map with object spread still copies all keys in O(n) time). [src:rtk-essentials] [src:rtk-normalizing]

## Picture

```quarry-visual
caption: 'Illustrative 4-widget example: a shared server-state cache deduplicates simultaneous requests into 1 fetch and serves fresh cached entries with 0 fetches on revisit (stale entries trigger a background refresh). [src:tanstack-overview]'
alt: 'Illustrative bar chart comparing HTTP fetches when four sibling widgets request the same resource: Raw useEffect sends 4 fetches, Query cache deduplicates them into 1 fetch, and a Fresh cache revisit sends 0 fetches while the entry stays fresh. [src:tanstack-overview]'
drawing:
  kind: vega_lite
  params:
    spec:
      title: Illustrative fetches for 4 sibling widgets
      data:
        values:
        - strategy: Raw useEffect
          fetches: 4
        - strategy: Query cache
          fetches: 1
        - strategy: Fresh cache revisit
          fetches: 0
      mark: bar
      encoding:
        x:
          field: strategy
          type: nominal
          sort: null
          title: Strategy
        "y":
          field: fetches
          type: quantitative
          title: HTTP fetches
  alt: 'Illustrative bar chart of HTTP fetches for four sibling widgets: Raw useEffect makes 4 requests, Query cache makes 1 deduplicated request, and Fresh cache revisit makes 0 requests while cached data remains fresh. [src:tanstack-overview]'
```

![Illustrative bar chart of HTTP fetches for four sibling widgets: Raw useEffect makes 4 requests, Query cache makes 1 deduplicated request, and Fresh cache revisit makes 0 requests while cached data remains fresh.](./assets/diagrams/external-stores-and-server-caches-picture-1.svg)

## Why it works

Remote server data changes outside the browser and requires asynchronous fetching, caching by query key, and invalidation after mutations, whereas shared client UI state updates synchronously in memory inside the browser; keeping remote data in a server-state cache and synchronous UI state in a client store matches each tool's update mechanism to how that data changes, rather than copying fetched responses into client state where background refetches stop updating the rendered view. [src:tanstack-overview] [src:rtk-essentials]

## The rule

Manage remote API data with a keyed server-state cache (such as TanStack Query or RTK Query, invalidating query keys after mutations), use external client stores (such as Redux Toolkit slices or Zustand) for shared synchronous UI state, and optionally normalize large collections by ID when multiple views reference the same records. [src:tanstack-keys] [src:rtk-normalizing]

## How to do it

1. Classify each piece of state first: local component state (`useState`), URL state (router params), server cache (TanStack Query), or shared client store (Redux Toolkit / Zustand). [src:tanstack-overview] [src:rtk-essentials]
2. Include every parameter used by `queryFn` inside `queryKey` (for example `["issues", { status, page }]`) so distinct filters never collide in cache. [src:tanstack-keys]
3. Call `invalidateQueries` on the affected query key prefix after a `POST`, `PATCH`, or `DELETE` mutation so subscribed views refetch updated server data. [src:tanstack-keys]
4. Subscribe with narrow selectors (`(state) => state.cart.count`), and when storing large collections referenced by multiple views, normalize records as `{ ids, entities }` so each record lives in one canonical place. [src:rtk-essentials] [src:rtk-normalizing]

## Worked example

```quarry-example
- id: react/hooks-async-data-and-stores/external-stores-and-server-caches/normalize-entities
  title: Normalize a list of records into { ids, entities } by ID
  code: |
    function normalizeById(records) {
      const ids = [];
      const entities = {};
      for (const rec of records) {
        ids.push(rec.id);
        entities[rec.id] = rec;
      }
      return { ids, entities };
    }

    const store = normalizeById([
      { id: "u1", name: "Ada", role: "admin" },
      { id: "u2", name: "Lin", role: "editor" },
    ]);

    // Direct lookup by ID is O(1); spreading entities copies all n entries in O(n):
    const next = {
      ...store,
      entities: { ...store.entities, u2: { ...store.entities.u2, role: "admin" } },
    };
    console.log(next.ids, next.entities.u2.role, store.entities.u2.role);
  stdin: ""
  output: |
    [ 'u1', 'u2' ] admin editor
  text: '[src:rtk-normalizing]'
```

## Trace

```quarry-trace
caption: Choose the right state tool for four common application requirements [src:tanstack-overview] [src:rtk-essentials]
columns:
- State need
- Best fit
- Why it fits
rows:
- cells:
  - Open/closed dropdown menu
  - Local useState
  - Only one component owns and reads this flag
  text: Keep strictly local UI state right inside the component.
- cells:
  - Paginated product API list
  - Server cache (TanStack Query)
  - Deduplicates fetches, caches pages, handles refetch
  text: TanStack Query fetches remote data asynchronously and caches the results by query key. [src:tanstack-overview] [src:tanstack-keys]
- cells:
  - Multi-pane canvas editor + undo
  - Client store (RTK / Zustand)
  - Narrow selectors limit store-triggered re-renders [src:rtk-essentials]
  text: Redux Toolkit pairs `createSlice` Immer-backed immutable updates with normalized `{ ids, entities }` records so multiple editor panes read one canonical copy of each item. [src:rtk-essentials] [src:rtk-normalizing]
- cells:
  - Shareable search query + sort
  - URL search params
  - Survives reload, back button, and copy-paste links [src:mdn-history]
  text: Navigation and filter state belongs in the URL whenever shareable. [src:mdn-history]
```

## The trap

Omitting a filter parameter from a query key (writing `queryKey: ["todos"]` while fetching `/api/todos?status=${status}`) causes every filter tab to read from and overwrite the same cache entry; include every parameter read by `queryFn` in the key array (such as `["todos", status]`). [src:tanstack-keys]

## Quick checks

```quarry-quick
- id: react/hooks-async-data-and-stores/external-stores-and-server-caches/qc-query-key-collision
  q: 'A workspace caches a list under `queryKey: ["projects", { archived: false }]`, a badge count under `["projects", "count"]`, and a profile under `["user", id]`. After a `POST /api/projects` mutation succeeds, what `queryClient.invalidateQueries` call refreshes both project queries without refetching the user profile?'
  a: 'Call `queryClient.invalidateQueries({ queryKey: ["projects"] })` so TanStack Query invalidates subscribed queries matching the `["projects"]` key prefix while leaving `["user", id]` untouched.'
  why: Invalidating by query key prefix marks matching cached queries stale and triggers refetches for active subscribers without affecting unrelated keys.
  cite: tanstack-keys
- id: react/hooks-async-data-and-stores/external-stores-and-server-caches/qc-normalized-benefit
  q: 'A feed stores 50 posts that each embed a full copy of their author object, so editing an author''s display name leaves older posts stale. How does normalizing authors into `{ ids, entities }` and storing `authorId` on each post prevent stale copies, and how do the time costs compare when reading `entities[authorId]` versus creating `{ ...entities, [authorId]: updated }`?'
  a: 'Each post references `authorId` and reads from the single record in `entities[authorId]`, so one update changes the name everywhere; reading `entities[authorId]` takes O(1) time, while spreading `{ ...entities, [authorId]: updated }` copies all entries in O(n) time.'
  why: In a nested array of 50 posts, updating an author's name requires locating and rewriting every post that embedded a copy of that author; replacing embedded objects with `authorId` references decouples post order from author records so a single entity write stays consistent across all 50 posts.
  cite: rtk-normalizing
- id: react/hooks-async-data-and-stores/external-stores-and-server-caches/qc-selector-rerender
  q: In a Redux Toolkit store, why is `useSelector((s) => s.user.name)` preferable to `useSelector((s) => s)`?
  a: Selecting s.user.name limits store-triggered re-renders to changes in the selected name under the default equality check, whereas selecting the whole store also re-renders when unrelated updates change the root state reference.
  why: useSelector compares the selector's return value with strict equality to skip store-triggered re-renders when the selected slice is unchanged (changes to props, local state, or context can still re-render the component).
  cite: rtk-essentials
```
