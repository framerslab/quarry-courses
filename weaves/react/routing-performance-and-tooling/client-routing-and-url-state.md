---
id: "6369ff71-7b54-5b77-903c-1c3ede6490c9"
slug: client-routing-and-url-state
title: Client routing and URL state
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: react/routing-performance-and-tooling/client-routing-and-url-state
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: rr-routing
    publisher: Remix Software
    title: 'React Router Docs: Routing and Nested Outlets'
    url: https://reactrouter.com/start/declarative/routing
    accessed: "2026-12-09"
  - id: rr-navigation
    publisher: Remix Software
    title: 'React Router Docs: Navigating (Link, NavLink, useNavigate)'
    url: https://reactrouter.com/start/declarative/navigating
    accessed: "2026-12-09"
  - id: mdn-history
    publisher: Mozilla
    title: 'MDN Web Docs: History API (pushState and popstate)'
    url: https://developer.mozilla.org/en-US/docs/Web/API/History_API
    accessed: "2026-12-09"
---

# Client routing and URL state

## In plain words

Single-page React applications map URL paths and query strings directly to component trees using a client-side router (such as React Router) built on the browser History API (`window.history.pushState` and `popstate`). Instead of plain `<a href="/orders">` anchors that trigger full HTML document reloads and wipe memory state, router `<Link to="/orders">` and `<NavLink>` components intercept left-clicks, push a new URL entry, and swap only the matched child route inside a shared layout's `<Outlet />`. [src:rr-routing] [src:mdn-history]

Dynamic route segments (`/courses/:courseId/lessons/:lessonId`) read parameters via `useParams()`, while shareable filter, sort, and pagination state belongs in URL query strings via `useSearchParams()` rather than hidden local `useState`. Storing filters in the URL places them in the address bar so links can be bookmarked or shared, reloads read the same URL parameters when the host serves the SPA entry point, and browser Back and Forward restore prior filter values whenever updates push history entries. [src:rr-routing] [src:rr-navigation]

Use `<Link>` for user-clickable navigation handled by the client router so right-click, open-in-new-tab, and screen readers work as standard links, and use programmatic `useNavigate()` for imperative navigation such as post-action redirects (for example redirecting to `/orders/${id}` after a form submission succeeds, or passing `{ replace: true }` after login so Back skips that login history entry). You can define a client wildcard route (`path="*"`) when your app renders an in-app 404 screen, and configure the static host to serve `index.html` on deep-linked SPA paths. [src:rr-navigation]

## Picture

```quarry-visual
caption: Client-side routing updates the History URL and swaps matched Outlet views without a page reload. [src:rr-routing] [src:mdn-history]
alt: 'Horizontal SPA routing pipeline: Link Click intercepts navigation, calls History pushState, Route Matcher selects the target view, and Shared Layout swaps the Outlet content without reloading the page. [src:rr-routing] [src:mdn-history]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        L[Link Click] -->|Intercept| H[History pushState]
        H --> M[Route Matcher]
        M -->|Keep shell| O[Swap Outlet View]
    title: Client-side SPA routing flow
  alt: Flowchart showing Link Click intercepted to update History pushState, feeding Route Matcher which swaps the Outlet View while keeping the shared page shell mounted. [src:rr-routing] [src:mdn-history]
```

![Flowchart showing Link Click intercepted to update History pushState, feeding Route Matcher which swaps the Outlet View while keeping the shared page shell mounted.](./assets/diagrams/client-routing-and-url-state-picture-1.svg)

## Why it works

Standard `<a href>` navigations request a fresh HTML document from the server, tearing down the running JavaScript runtime and discarding in-memory client state on every click; a client-side router built on the History API keeps the application shell mounted and swaps only the matched child subtree inside `<Outlet />` while keeping URL paths and query parameters synchronized with the address bar. [src:rr-routing] [src:mdn-history]

## The rule

Choose the navigation API by how the transition is triggered: render `<Link>` or `<NavLink>` for ordinary clickable links so browser link features work natively, call the function returned by `useNavigate()` for imperative navigation (including post-action redirects with `{ replace: true }` and history traversal such as `navigate(-1)`), and promote shareable filter or view state out of `useState` into `useSearchParams()` or route params. [src:rr-routing] [src:rr-navigation]

## How to do it

1. Group shared navigation chrome inside a parent layout route that renders `<Outlet />` for nested child screens. [src:rr-routing]
2. Configure the production server or host to rewrite unknown SPA paths to `index.html` so direct visits and browser reloads on `/orders/42` load the SPA entry point. [src:mdn-history]

## Worked example

```quarry-example
- id: react/routing-performance-and-tooling/client-routing-and-url-state/parse-url-state
  title: Read route params and apply fallback defaults to URL search params
  code: |
    function parseCatalogUrl(urlString) {
      const url = new URL(urlString, "https://app.example");
      const match = url.pathname.match(/^\/courses\/([^/]+)$/);
      const courseId = match ? decodeURIComponent(match[1]) : null;
      const sort = url.searchParams.get("sort") ?? "popular";
      const page = Math.max(1, Number(url.searchParams.get("page") ?? 1));
      return { courseId, sort, page };
    }

    console.log(parseCatalogUrl("/courses/react?sort=newest&page=2"));
    console.log(parseCatalogUrl("/courses/react"));
  stdin: ""
  output: |
    { courseId: 'react', sort: 'newest', page: 2 }
    { courseId: 'react', sort: 'popular', page: 1 }
  text: 'For the two shown URLs, parsing path segments and `URLSearchParams` supplies fallback values (`sort: "popular"`, `page: 1`) when query parameters are omitted; production parsers should also handle non-numeric inputs such as `?page=abc` (which produces `NaN`) and catch malformed percent escapes around `decodeURIComponent`. [src:rr-routing] [src:mdn-history]'
```

## Trace

```quarry-trace
caption: Compare navigation tools in a client-routed React application [src:rr-navigation] [src:mdn-history]
columns:
- Navigation pattern
- Full reload?
- Right-click / new tab?
- Best use
rows:
- cells:
  - <a href="/docs">
  - "Yes"
  - "Yes"
  - External links or full document loads
  text: Reloads the whole document and resets in-memory React state. [src:mdn-history]
- cells:
  - <Link to="/docs">
  - "No"
  - "Yes"
  - Internal links handled by the client router
  text: Renders an anchor tag while intercepting plain left-clicks via the History API; internal links that need a full document load can use a plain anchor or Link with reloadDocument. [src:rr-navigation] [src:mdn-history]
- cells:
  - 'navigate("/done", { replace: true })'
  - "No"
  - n/a (imperative)
  - Redirects after form submit or login
  text: Replaces the current browser history entry so clicking Back skips that intermediate redirect entry. [src:rr-navigation] [src:mdn-history]
```

## The trap

Replacing `<Link to="/settings">` with `<button onClick={() => navigate("/settings")}>` or `<div onClick={...}>` breaks open-in-new-tab, link URL previews, and screen-reader link announcements. [src:rr-navigation]

## Quick checks

```quarry-quick
- id: react/routing-performance-and-tooling/client-routing-and-url-state/qc-replace-login
  q: 'After a user signs in on `/login`, why should the redirect call `navigate("/dashboard", { replace: true })` instead of `navigate("/dashboard")`?'
  a: The redirect replaces the current /login history entry with /dashboard, so pressing Back skips that login entry.
  why: 'Without replace: true, /login remains directly behind /dashboard on the browser history stack.'
  cite: rr-navigation
- id: react/routing-performance-and-tooling/client-routing-and-url-state/qc-url-vs-state
  q: Why should a catalog's active `?category=books&page=3` filters live in URL search params instead of only in `useState`?
  a: URL filters survive reloads and can be bookmarked or shared, and Back and Forward restore prior filter values when changes create history entries.
  why: In-memory useState disappears on reload and cannot be represented in a shared link.
  cite: rr-routing
- id: react/routing-performance-and-tooling/client-routing-and-url-state/qc-deep-link-404
  q: Clicking `<Link to="/orders/9">` works in production, yet pressing Reload on `/orders/9` shows the web server's 404 page. Why?
  a: A link click is handled by the running client router, whereas reloading sends /orders/9 to the server, which returns a 404 because it fails to serve the SPA entry point (index.html) for that route.
  why: Client-side routes exist only after React boots; direct browser requests hit the server first and require a host rewrite to index.html (a client wildcard route cannot fix a server 404).
  cite: mdn-history
```
