---
id: "1d8922f4-76ae-54ad-b2f6-d6c2c5c1aa2c"
slug: document-structure-metadata-and-landmarks
title: Document structure and landmarks
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: html-and-css/semantic-html-and-forms/document-structure-metadata-and-landmarks
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: whatwg-semantics
    publisher: WHATWG
    title: 'HTML Living Standard: Document metadata'
    url: https://html.spec.whatwg.org/multipage/semantics.html
    accessed: "2026-12-09"
  - id: whatwg-sections
    publisher: WHATWG
    title: 'HTML Living Standard: Sections'
    url: https://html.spec.whatwg.org/multipage/sections.html
    accessed: "2026-12-09"
  - id: whatwg-syntax
    publisher: WHATWG
    title: 'HTML Living Standard: The HTML syntax'
    url: https://html.spec.whatwg.org/multipage/syntax.html#the-doctype
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: The DOCTYPE
  - id: webdev-document-structure
    publisher: Google
    title: 'Learn HTML: Document structure'
    url: https://web.dev/learn/html/document-structure
    accessed: "2026-12-25"
    license: CC BY 4.0
  - id: webdev-metadata
    publisher: Google
    title: 'Learn HTML: Metadata'
    url: https://web.dev/learn/html/metadata
    accessed: "2026-12-25"
    license: CC BY 4.0
  - id: webdev-headings
    publisher: Google
    title: 'Learn HTML: Headings and sections'
    url: https://web.dev/learn/html/headings-and-sections
    accessed: "2026-12-25"
    license: CC BY 4.0
  - id: apg-landmarks
    publisher: W3C Web Accessibility Initiative (WAI)
    title: 'ARIA Authoring Practices Guide: Landmark Regions'
    url: https://www.w3.org/WAI/ARIA/apg/practices/landmark-regions/
    accessed: "2026-12-24"
    license: W3C Software and Document License
  - id: mdn-viewport
    publisher: Mozilla
    title: 'MDN Web Docs: <meta name="viewport"> HTML attribute value'
    url: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta/name/viewport
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: mdn-accessibility-tree
    publisher: Mozilla
    title: 'MDN Web Docs Glossary: Accessibility tree'
    url: https://developer.mozilla.org/en-US/docs/Glossary/Accessibility_tree
    accessed: "2026-12-25"
    license: CC BY-SA 2.5
  - id: mdn-headings
    publisher: Mozilla
    title: 'MDN Web Docs: <h1>–<h6> HTML section heading elements'
    url: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/Heading_Elements
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
---

# Document structure and landmarks

## In plain words

An HTML document is a tree of nested elements with a metadata head and a visible body divided into semantic landmarks. The head configures character encoding, viewport scaling, page title, search description, and social share previews, while landmarks such as header, nav, main, and footer let browsers and screen readers map the page outline. [src:webdev-document-structure] [src:webdev-headings] [src:mdn-accessibility-tree]

Open every page with the HTML5 doctype so the browser renders in standards mode, then the root html element with a lang attribute such as en. Inside the head, the charset declaration tells the browser to decode the file's bytes as UTF-8 characters. [src:webdev-document-structure] [src:whatwg-syntax] [src:whatwg-semantics] The viewport meta tag sets the layout width to the device width at initial scale 1, and meta description plus Open Graph tags such as og:title and og:description supply summaries for search results and shared links. [src:mdn-viewport] [src:webdev-metadata]

Inside the body, choose semantic landmark elements over generic div wrappers. Place site-wide branding in header, primary link groups in nav, the single unique body of the page in main, tangential notes in aside, and closing legal or contact links in footer. Inside them, use article for a self-contained entry and section for a thematic grouping with a heading; an article is no landmark, and a section becomes one only when it has an accessible name. [src:webdev-headings] [src:whatwg-sections] [src:apg-landmarks] When a page has more than one nav landmark, give each nav with its own set of links a concise, distinct aria-label such as Primary or Footer, without the word navigation, so screen readers list them apart; navs that repeat the same links share one label. [src:apg-landmarks] When a heading opens a subsection, go down one level at a time, such as from h2 to h3; when the subsection ends, the next heading may go straight back up. [src:whatwg-sections]

## Picture

```quarry-visual
caption: An HTML document branches into head metadata and body landmarks. [src:webdev-document-structure] [src:webdev-headings]
alt: Top-down tree diagram starting at document, branching to html, then splitting into head for meta and title and body, which holds header, main, and footer landmarks.
text: The parser turns nested markup into a DOM tree whose top-level landmarks inside body feed the browser accessibility tree. [src:mdn-accessibility-tree] [src:webdev-headings]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        Doc[document] --> Html[html lang en]
        Html --> Head[head: meta + title]
        Html --> Body[body]
        Body --> Hdr[header + nav]
        Body --> Main[main + h1]
        Body --> Ftr[footer]
    title: HTML document and landmark tree
  alt: Flowchart from document to html lang en, branching left to head with meta and title and right to body, which branches to header plus nav, main plus h1, and footer.
```

![Flowchart from document to html lang en, branching left to head with meta and title and right to body, which branches to header plus nav, main plus h1, and footer.](./assets/diagrams/document-structure-metadata-and-landmarks-picture-1.svg)

## Why it works

Generic div boxes, even ones with a class or an id, carry no meaning for screen readers and almost none for search engines. [src:webdev-headings] Explicit landmark elements expose jump targets like main and nav to assistive technology, and a viewport meta tag with content="width=device-width, initial-scale=1" requests a device-width layout viewport on mobile instead of a zoomed-out desktop layout. [src:apg-landmarks] [src:mdn-viewport]

## The rule

Start every page with the HTML5 doctype, set lang on html, declare charset UTF-8, title, viewport, and description in head, wrap primary content in one main landmark, and go down one heading level at a time. [src:webdev-document-structure] [src:webdev-headings]

## How to do it

1. Write the HTML5 doctype on line 1, then set lang on the root html element to the language of the page's text, such as en, or fr for a page in French. [src:webdev-document-structure]
2. Put meta charset utf-8 as the first element inside head, followed by meta viewport, a unique title, meta description, and Open Graph meta tags for sharing. [src:webdev-document-structure] [src:webdev-metadata]
3. Replace each div that wraps a whole page region with the landmark element that names it, and label each nav when the page has several sets of links. [src:webdev-headings] [src:apg-landmarks]
4. Give the page one top-level h1 inside main, then nest h2 and h3 headings by outline level rather than font size. [src:webdev-headings] [src:mdn-headings]

## Worked example

```quarry-example
- id: html-and-css/semantic-html-and-forms/document-structure-metadata-and-landmarks/semantic-page-shell
  title: Minimal semantic HTML5 page with metadata and landmarks
  code: |-
    <!DOCTYPE html>
    <html lang="en">
    <head>
      <meta charset="utf-8">
      <meta name="viewport" content="width=device-width, initial-scale=1">
      <title>Field Notes | Harbor Weather</title>
      <meta name="description" content="Daily tide heights and wind observations for North Harbor.">
      <meta property="og:title" content="Harbor Weather Field Notes">
      <meta property="og:description" content="Daily tide heights and wind observations.">
    </head>
    <body>
      <header>
        <nav aria-label="Primary">
          <a href="/">Home</a>
          <a href="/tides/">Tides</a>
        </nav>
      </header>
      <main>
        <article>
          <h1>North Harbor observations</h1>
          <section>
            <h2>Morning tide</h2>
            <p>High tide reached 2.4 meters at 07:15 UTC.</p>
          </section>
        </article>
      </main>
      <footer>
        <p>Published by Harbor Weather Station.</p>
      </footer>
    </body>
    </html>
  stdin: ""
  output: |-
    Mode: Standards (HTML5)
    Language: en | Encoding: UTF-8
    Landmarks: banner (header), navigation (Primary), main, contentinfo (footer)
    Outline: h1 North Harbor observations -> h2 Morning tide
  text: The head sets UTF-8 decoding, mobile viewport width, tab title, search description, and Open Graph fields, while the body exposes four distinct landmarks and a two-level heading outline.
```

## Trace

```quarry-trace
caption: Trace how the browser reads each part of the document shell.
columns:
- Markup part
- Browser role
- User impact
rows:
- cells:
  - doctype html
  - Selects standards mode
  - Prevents legacy quirks layout bugs
  text: A valid HTML doctype before the document element selects standards mode; blank lines and comments may precede it. [src:webdev-document-structure] [src:whatwg-syntax]
- cells:
  - meta charset utf-8
  - Sets byte decoder
  - Renders international characters cleanly
  text: Declares UTF-8 within the first 1024 bytes of the file. [src:whatwg-semantics]
- cells:
  - meta name="viewport" content="width=device-width, initial-scale=1"
  - Requests device-width layout viewport
  - Avoids desktop-width zoom-out scaling on mobile
  text: Specifies content="width=device-width, initial-scale=1" to request a layout viewport as wide as the device screen in CSS pixels at initial scale 1. [src:mdn-viewport]
- cells:
  - main landmark
  - Marks primary region
  - Screen-reader users can use landmark navigation to jump directly to main
  text: Exposes the main role in the accessibility tree so screen-reader users can use landmark navigation to jump directly to the main region. [src:apg-landmarks] [src:webdev-headings]
```

## The trap

Choosing heading levels for their default browser font size (such as jumping from h1 straight to h4 because h4 looks smaller) hides how the sections nest from people who move through a page by its headings. Go down one rank at a time and control visual size with CSS instead. [src:mdn-headings] [src:whatwg-sections] Likewise, omit the lang attribute and screen readers may pronounce the page in the wrong spoken language. [src:whatwg-semantics]

## Quick checks

```quarry-quick
- id: html-and-css/semantic-html-and-forms/document-structure-metadata-and-landmarks/qc-charset-order
  q: Why should the meta charset utf-8 declaration appear at the top of head before title and other tags?
  a: The parser scans for the character encoding within the first 1024 bytes so it decodes title and body text as UTF-8 from the start.
  why: The HTML standard requires the whole element to sit inside those 1024 bytes. Long tags placed before it can push it past the limit, and the browser may then guess another encoding.
  cite: whatwg-semantics
- id: html-and-css/semantic-html-and-forms/document-structure-metadata-and-landmarks/qc-multiple-nav
  q: A page has a top navigation bar and a footer list with different links, each wrapped in a nav element. How should you distinguish them for screen reader users?
  a: Give each nav a concise, distinct aria-label such as Primary and Footer.
  why: When multiple landmarks share the same role, giving each a unique accessible name lets assistive technology list them clearly without repeating the word navigation.
  cite: apg-landmarks
```
