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
  - id: webdev-links
    publisher: Google
    title: 'Learn HTML: Links'
    url: https://web.dev/learn/html/links
    accessed: "2026-12-25"
    license: CC BY 4.0
  - id: webdev-images
    publisher: Google
    title: 'Learn HTML: Images'
    url: https://web.dev/learn/html/images
    accessed: "2026-12-25"
    license: CC BY 4.0
  - id: webdev-cls
    publisher: Google
    title: Optimize Cumulative Layout Shift
    url: https://web.dev/articles/optimize-cls
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: mdn-a
    publisher: Mozilla
    title: 'MDN Web Docs: <a> HTML anchor element'
    url: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/a
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: mdn-nav
    publisher: Mozilla
    title: 'MDN Web Docs: <nav> HTML navigation section element'
    url: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/nav
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: mdn-img
    publisher: Mozilla
    title: 'MDN Web Docs: <img> HTML image embed element'
    url: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/img
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: webaim-links
    publisher: WebAIM
    title: 'Links and Hypertext: Introduction to Links and Hypertext'
    url: https://webaim.org/techniques/hypertext/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: wai-image-tips
    publisher: W3C Web Accessibility Initiative (WAI)
    title: 'Images Tutorial: Tips and Tricks'
    url: https://www.w3.org/WAI/tutorials/images/tips/
    accessed: "2026-12-24"
    license: W3C Software and Document License
  - id: wcag-f65
    publisher: W3C Web Accessibility Initiative (WAI)
    title: 'WCAG 2.2 Technique F65: Failure of Success Criterion 1.1.1 due to omitting the alt attribute or text alternative on img elements, area elements, and input elements of type "image"'
    url: https://www.w3.org/WAI/WCAG22/Techniques/failures/F65
    accessed: "2026-12-24"
    license: W3C Software and Document License
---

# Links, lists and image alt text

## In plain words

Hyperlinks connect pages and in-page anchors, lists express ordered, unordered, or term-definition relationships, and image elements carry alternative text that stands in for visual information. [src:webdev-links] [src:whatwg-grouping] [src:mdn-img] Choosing descriptive link text and accurate alt attributes makes navigation and media understandable even when images fail to load or a screen reader reads the page aloud. [src:mdn-a] [src:mdn-img]

Links in a nav landmark can stand on their own when there are only one or two; a longer set whose order is flexible reads better as an unordered list (ul with li items). Sequential instructions belong in an ordered list (ol). Pairs of names and explanations, such as a glossary or metadata readout, fit a description list (dl containing dt terms and dd descriptions). [src:mdn-nav] [src:whatwg-grouping] An a element with an href destination makes a hyperlink; a relative path such as /tides/ stays on the same site, an id fragment such as #summary jumps within the page, and external links opened in a new tab pair target _blank with rel noopener. [src:webdev-links] [src:mdn-a]

Give each img element a src address, an alt attribute, and width and height attributes with its natural size so the browser can hold its place while it downloads. Write a concise description of the information the image conveys when the picture matters, or set alt to an empty string when the image is purely decorative so assistive technology skips it cleanly. [src:mdn-img] [src:wai-image-tips]

## Picture

```quarry-visual
caption: Informative and functional images get descriptive alt text; purely decorative images get empty alt. [src:whatwg-images]
alt: Left-to-right flowchart starting at Image, branching at Conveys info or serves a function diamond to Yes -> Write alt for info or action and Available to assistive technology, or No -> Empty alt for decoration and Skipped by SR.
text: For an ordinary img element, nonempty alt supplies an accessible name and alt="" normally hides a decorative image from assistive technology, whereas omitting alt can expose an unnamed image or trigger a fallback announcement. [src:webdev-images] [src:wai-image-tips] [src:wcag-f65]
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

Screen reader users often browse a page by jumping from link to link or by pulling up a list of all links. Links labeled Read more or Click here lose all context out of their paragraph, while an img element missing its alt attribute causes some screen readers to announce a cryptic image filename instead of skipping decoration. Setting intrinsic width and height also lets the browser reserve the exact aspect ratio before pixels arrive, avoiding jarring page jumps. [src:webaim-links] [src:mdn-img]

## The rule

Use ul for unordered groups, ol for ordered steps, and dl for term-description pairs; [src:whatwg-grouping] write link text that communicates the link's purpose; [src:webdev-links] and reserve image space with accurate width and height attributes, plus alt text that conveys the image's information, describes the destination or action for a functional image (such as the sole content of a link), or is empty for decoration. [src:webdev-cls] [src:whatwg-images]

## How to do it

1. Ask whether changing the order would change the meaning: use ol if it would and ul if it would not. In a recipe, for example, the steps go in an ol and the ingredients in a ul. [src:whatwg-grouping]
2. Write descriptive anchor text inside each a element so the destination makes sense even when read on its own. [src:mdn-a]
3. Put the image file's pixel size in width and height, and let CSS such as max-width: 100% with height: auto shrink the image on a narrow screen. [src:webdev-cls]
4. Test an alt text by reading the page aloud without the picture: when a fact or the purpose of a link goes missing, put it in alt; when nothing does, set alt to an empty string. [src:wai-image-tips]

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
  text: The navigation list uses ul, the steps use ol, the definition uses dl, the informative tide chart states its key data in alt, and the decorative divider uses empty alt.
```

## Trace

```quarry-trace
caption: Compare how browsers and screen readers handle four link and image patterns.
columns:
- Element setup
- Visual render
- Typical screen reader announcement
rows:
- cells:
  - img with descriptive alt
  - Shows photo; can show alt if broken
  - The alt text, often with the word graphic or image
  text: The alt text stands in for the picture, so it has to carry the fact the picture shows. [src:whatwg-images]
- cells:
  - img with empty alt
  - Shows the image
  - Skipped silently
  text: Right for a decorative picture. On a picture that carries a fact, an empty alt would hide that fact from listeners. [src:whatwg-images]
- cells:
  - img with alt omitted
  - Shows image
  - May read raw filename
  text: Generally nonconforming HTML (aside from limited spec exceptions) and may cause assistive technology to announce raw filenames like img-4821.jpg. [src:whatwg-images] [src:wcag-f65]
- cells:
  - a with an href, reading Tide forecast
  - Underlined link
  - 'Link: Tide forecast'
  text: The words make sense in a list of links, where the sentence around them is missing. [src:mdn-a]
```

## The trap

Omitting the alt attribute is NOT the same as setting alt to an empty string. When alt is missing, some screen readers announce the image's file name instead. [src:mdn-img] Also avoid starting alt text with Image of or Picture of, because assistive technology already announces the graphic role. [src:wai-image-tips]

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
