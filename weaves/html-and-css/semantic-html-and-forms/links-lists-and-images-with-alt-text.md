---
id: f5d78811-e6e4-5bc0-9ada-f8a4459227f1
slug: links-lists-and-images-with-alt-text
title: Links, lists and image alt text
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: html-and-css/semantic-html-and-forms/links-lists-and-images-with-alt-text
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: whatwg-grouping
    publisher: WHATWG
    title: 'HTML Living Standard: Grouping content'
    url: https://html.spec.whatwg.org/multipage/grouping-content.html
    accessed: "2026-12-09"
  - id: whatwg-images
    publisher: WHATWG
    title: 'HTML Living Standard: Images and alt text requirements'
    url: https://html.spec.whatwg.org/multipage/images.html
    accessed: "2026-12-09"
  - id: w3c-wcag-22
    publisher: W3C WAI
    title: Web Content Accessibility Guidelines (WCAG) 2.2 Quick Reference
    url: https://www.w3.org/WAI/WCAG22/quickref/
    accessed: "2026-12-09"
---

# Links, lists and image alt text

## In plain words

Hyperlinks connect pages and in-page anchors, lists express ordered, unordered, or term-definition relationships, and image elements carry alternative text that stands in for visual information. Choosing descriptive link text, the right list type, and accurate alt attributes makes navigation and media understandable even when images fail to load or a screen reader reads the page aloud. [src:whatwg-grouping] [src:whatwg-images]

Navigation links belong inside the nav landmark as an unordered list (ul with li items) when item order is flexible, whereas sequential instructions belong in an ordered list (ol). Pairs of names and explanations, such as a glossary or metadata readout, fit a description list (dl containing dt terms and dd descriptions). Every hyperlink uses the a element with an href destination; a relative path such as /tides/ stays on the same site, an id fragment such as #summary jumps within the page, and external links opened in a new tab pair target _blank with rel noopener. [src:whatwg-grouping] [src:w3c-wcag-22]

Every img element carries a src address, explicit intrinsic width and height attributes to prevent layout shift while downloading, and an alt attribute. Write a concise description of the information the image conveys when the picture matters, or set alt to an empty string when the image is purely decorative so assistive technology skips it cleanly. [src:whatwg-images] [src:w3c-wcag-22]

## Picture

```quarry-visual
caption: Informative and functional images get descriptive alt text; purely decorative images get empty alt. [src:whatwg-images]
alt: Left-to-right flowchart starting at Image, branching at Conveys info or serves a function diamond to Yes -> Write alt for info or action and Available to assistive technology, or No -> Empty alt for decoration and Skipped by SR.
text: For an ordinary img element, nonempty alt supplies an accessible name and alt="" normally hides a decorative image from assistive technology, whereas omitting alt can expose an unnamed image or trigger a fallback announcement. [src:whatwg-images] [src:w3c-wcag-22]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        Img[Image] --> Q{Info or function?}
        Q -->|Yes| Desc[Write alt for info or action]
        Q -->|No| Empty[Empty alt for decoration]
        Desc --> SR[Available to assistive technology]
        Empty --> Skip[Skipped]
    title: Alt text decision flow
  alt: 'Flowchart from Image to Info or function decision: Yes leads to Write alt for info or action then Available to assistive technology; No leads to Empty alt for decoration then Skipped.'
```

![Flowchart from Image to Info or function decision: Yes leads to Write alt for info or action then Available to assistive technology; No leads to Empty alt for decoration then Skipped.](./assets/diagrams/links-lists-and-images-with-alt-text-picture-1.svg)

## Why it works

Screen reader users often browse a page by pulling up a list of all links or jumping between list items. Links labeled Read more or Click here lose all context out of their paragraph, while an img element missing its alt attribute causes many screen readers to announce a cryptic image filename instead of skipping decoration. Setting intrinsic width and height also lets the browser reserve the exact aspect ratio before pixels arrive, avoiding jarring page jumps. [src:whatwg-images] [src:w3c-wcag-22]

## The rule

Use ul for unordered groups, ol for ordered steps, and dl for term-description pairs; write link text that communicates the link's purpose; and reserve image space with accurate width and height attributes or an equivalent layout rule such as CSS aspect-ratio, plus alt text that conveys the image's information, describes the destination or action for a functional image (such as the sole content of a link), or is empty for decoration. [src:whatwg-grouping] [src:whatwg-images] [src:w3c-wcag-22]

## How to do it

1. Choose ul for navigation and item groups, ol for numbered sequences, and dl with dt and dd for key-value descriptions. [src:whatwg-grouping]
2. Write descriptive anchor text inside each a element so the destination makes sense even when read on its own. [src:w3c-wcag-22]
3. Add width and height attributes matching the image's natural pixels to reserve layout space before download finishes. [src:whatwg-images]
4. Write concise alt text stating what an informative image communicates, or set alt to an empty string for purely decorative flourishes. [src:whatwg-images]

## Worked example

```quarry-example
- id: html-and-css/semantic-html-and-forms/links-lists-and-images-with-alt-text/nav-glossary-images
  title: Semantic link list, description list, and informative vs decorative images
  code: |-
    <nav aria-label="Guide sections">
      <ul>
        <li><a href="#steps">Setup steps</a></li>
        <li><a href="#terms">Key terms</a></li>
      </ul>
    </nav>

    <ol id="steps">
      <li>Create an index.html file.</li>
      <li>Open it in your browser.</li>
    </ol>

    <dl id="terms">
      <dt>Fragment link</dt>
      <dd>An href starting with # that scrolls to a matching id.</dd>
    </dl>

    <img src="/images/harbor-chart.png" width="640" height="360"
         alt="Tide curve peaking at 2.4 meters at 07:15 UTC">
    <img src="/images/wave-divider.svg" width="120" height="12" alt="">
  stdin: ""
  output: |-
    Links: "Setup steps" (#steps), "Key terms" (#terms)
    Lists: unordered (2 items), ordered (2 steps), description (1 pair)
    Images: graphic named "Tide curve peaking at 2.4 meters at 07:15 UTC"; wave-divider ignored by assistive tech
  text: The navigation list uses ul, the steps use ol, the definition uses dl, the informative tide chart states its key data in alt, and the decorative divider uses empty alt. [src:whatwg-grouping] [src:whatwg-images]
```

## Trace

```quarry-trace
caption: Compare how browsers and screen readers handle four link and image patterns. [src:whatwg-images]
columns:
- Element setup
- Visual render
- Screen reader announcement
rows:
- cells:
  - img with descriptive alt
  - Shows photo; alt if broken
  - Announces graphic and alt text
  text: Conveys the meaning of an informative diagram or photograph. [src:whatwg-images]
- cells:
  - img with empty alt
  - Shows decorative graphic
  - Skipped silently
  text: Marks the graphic as presentational with no information loss. [src:whatwg-images]
- cells:
  - img with alt omitted
  - Shows image
  - May read raw filename
  text: Generally nonconforming HTML (aside from limited spec exceptions) and may cause assistive technology to announce raw filenames like img-4821.jpg. [src:whatwg-images]
- cells:
  - a reading Tide forecast
  - Underlined link
  - 'Link: Tide forecast'
  text: Identifies the destination clearly without surrounding text. [src:w3c-wcag-22]
```

## The trap

Omitting the alt attribute is NOT the same as setting alt to an empty string. When alt is missing, screen readers assume the image might matter and often read the file URL aloud. Also avoid starting alt text with Image of or Picture of, because assistive technology already announces the graphic role. [src:whatwg-images] [src:w3c-wcag-22]

## Quick checks

```quarry-quick
- id: html-and-css/semantic-html-and-forms/links-lists-and-images-with-alt-text/qc-decorative-alt
  q: A decorative horizontal divider image adds no information to an article. What should its alt attribute be?
  a: An empty string (alt="").
  why: Setting alt to an empty string marks the image as purely decorative so screen readers skip it, whereas omitting alt is generally nonconforming and can expose the filename.
  cite: whatwg-images
- id: html-and-css/semantic-html-and-forms/links-lists-and-images-with-alt-text/qc-list-choice
  q: You are marking up a glossary of HTML terms paired with their definitions. Which list elements fit this structure?
  a: A dl description list with dt for each term and dd for each definition.
  why: The HTML standard defines dl, dt, and dd specifically for name-value groups such as glossaries and metadata lists.
  cite: whatwg-grouping
```
