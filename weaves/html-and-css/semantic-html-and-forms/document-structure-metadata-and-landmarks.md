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
  - id: w3c-wcag-22
    publisher: W3C WAI
    title: Web Content Accessibility Guidelines (WCAG) 2.2 Quick Reference
    url: https://www.w3.org/WAI/WCAG22/quickref/
    accessed: "2026-12-09"
---

# Document structure and landmarks

## In plain words

An HTML document is a tree of nested elements with a metadata head and a visible body divided into semantic landmarks. The head configures character encoding, viewport scaling, page title, search description, and social share previews, while landmarks such as header, nav, main, and footer let browsers and screen readers map the page outline reliably. [src:whatwg-semantics] [src:whatwg-sections]

Every valid page opens with the HTML5 doctype so the browser renders in standards mode, followed by the root html element carrying a lang attribute such as en. Inside the head, the charset declaration tells the browser to decode the file's bytes as UTF-8 characters. The viewport meta tag sets the layout width to the device width at initial scale 1, and meta description plus Open Graph tags such as og:title and og:description supply summaries for search results and shared links. [src:whatwg-semantics]

Inside the body, choose semantic landmark elements over generic div wrappers. Place site-wide branding in header, primary link groups in nav, the single unique body of the page in main, self-contained entries in article, thematic groupings with headings in section, tangential notes in aside, and closing legal or contact links in footer. When a page has more than one nav landmark, give each nav a concise, distinct aria-label such as Primary or Footer so screen readers list them apart without repeating the word navigation. Keep heading levels h1 through h6 in sequential order so the document outline has no skipped ranks. [src:whatwg-sections] [src:w3c-wcag-22]

## Picture

```quarry-visual
caption: An HTML document branches into head metadata and body landmarks. [src:whatwg-sections]
alt: Top-down tree diagram starting at document, branching to html, then splitting into head for meta and title and body, which holds header, main, and footer landmarks.
text: The parser turns nested markup into a DOM tree whose top-level landmarks inside body feed the browser accessibility tree. [src:whatwg-sections]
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

Browsers, search crawlers, and screen readers cannot infer visual layout from unlabeled generic boxes. Declaring UTF-8 encoding, a viewport meta tag with content="width=device-width, initial-scale=1", a document language, and explicit landmark roles exposes jump targets like main and nav to assistive technology and requests a device-width layout viewport on mobile instead of a zoomed-out desktop layout. [src:whatwg-semantics] [src:w3c-wcag-22]

## The rule

Start every page with the HTML5 doctype, set lang on html, declare charset UTF-8, title, viewport, and description in head, wrap primary content in one main landmark, and order headings h1 to h6 without skipping levels. [src:whatwg-semantics] [src:whatwg-sections] [src:w3c-wcag-22]

## How to do it

1. Write the HTML5 doctype on line 1 and open the root html element with a valid lang attribute such as en. [src:whatwg-semantics]
2. Put meta charset utf-8 as the first element inside head, followed by meta viewport, a unique title, meta description, and Open Graph meta tags for sharing. [src:whatwg-semantics]
3. Structure body using header, nav (with a distinct aria-label when more than one nav appears), one main landmark, optional aside, and footer rather than unlabeled div containers. [src:whatwg-sections] [src:w3c-wcag-22]
4. Give the page one top-level h1 inside main, then nest h2 and h3 headings by outline level rather than font size. [src:w3c-wcag-22]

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
  text: The head sets UTF-8 decoding, mobile viewport width, tab title, search description, and Open Graph fields, while the body exposes four distinct landmarks and a two-level heading outline. [src:whatwg-semantics] [src:whatwg-sections]
```

## Trace

```quarry-trace
caption: Trace how the browser reads each part of the document shell. [src:whatwg-semantics]
columns:
- Markup part
- Browser role
- User impact
rows:
- cells:
  - doctype html
  - Selects standards mode
  - Prevents legacy quirks layout bugs
  text: A valid HTML doctype before the document element selects standards mode; blank lines and comments may precede it. [src:whatwg-semantics]
- cells:
  - meta charset utf-8
  - Sets byte decoder
  - Renders international characters cleanly
  text: Declares UTF-8 within the first 1024 bytes of the file. [src:whatwg-semantics]
- cells:
  - meta name="viewport" content="width=device-width, initial-scale=1"
  - Requests device-width layout viewport
  - Avoids desktop-width zoom-out scaling on mobile
  text: Specifies content="width=device-width, initial-scale=1" to request a layout viewport as wide as the device screen in CSS pixels at initial scale 1. [src:whatwg-semantics]
- cells:
  - main landmark
  - Marks primary region
  - Screen-reader users can use landmark navigation to jump directly to main
  text: Exposes the main role in the accessibility tree so screen-reader users can use landmark navigation to jump directly to the main region. [src:whatwg-sections] [src:w3c-wcag-22]
```

## The trap

Choosing heading levels for their default browser font size (such as jumping from h1 straight to h4 because h4 looks smaller) breaks the document outline for assistive technology. Keep heading ranks sequential and control visual size with CSS instead. Likewise, omit the lang attribute and screen readers may pronounce the page in the wrong spoken language. [src:w3c-wcag-22]

## Quick checks

```quarry-quick
- id: html-and-css/semantic-html-and-forms/document-structure-metadata-and-landmarks/qc-charset-order
  q: Why should the meta charset utf-8 declaration appear at the top of head before title and other tags?
  a: The parser scans for the character encoding within the first 1024 bytes so it decodes title and body text as UTF-8 from the start.
  why: The HTML standard requires the charset metadata element to sit inside the first 1024 bytes of the document so all following text is decoded consistently.
  cite: whatwg-semantics
- id: html-and-css/semantic-html-and-forms/document-structure-metadata-and-landmarks/qc-multiple-nav
  q: A page has both a top navigation bar and a footer link list wrapped in nav elements. How should you distinguish them for screen reader users?
  a: Give each nav a concise, distinct aria-label such as Primary and Footer.
  why: When multiple landmarks share the same role, giving each a unique accessible name lets assistive technology list them clearly without repeating the word navigation.
  cite: w3c-wcag-22
```
