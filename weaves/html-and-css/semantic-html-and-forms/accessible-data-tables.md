---
id: e5eee965-b217-5d57-be60-b5b347a11f3b
slug: accessible-data-tables
title: Accessible HTML data tables
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: html-and-css/semantic-html-and-forms/accessible-data-tables
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: whatwg-tables
    publisher: WHATWG
    title: 'HTML Living Standard: Tabular data'
    url: https://html.spec.whatwg.org/multipage/tables.html
    accessed: "2026-12-09"
  - id: w3c-wai-tables
    publisher: W3C WAI
    title: 'Web Accessibility Tutorials: Tables Concepts'
    url: https://www.w3.org/WAI/tutorials/tables/
    accessed: "2026-12-09"
  - id: wai-two-headers
    publisher: W3C Web Accessibility Initiative (WAI)
    title: 'Tables Tutorial: Tables with Two Headers'
    url: https://www.w3.org/WAI/tutorials/tables/two-headers/
    accessed: "2026-12-24"
    license: W3C Software and Document License
  - id: wai-table-tips
    publisher: W3C Web Accessibility Initiative (WAI)
    title: 'Tables Tutorial: Tips and Tricks'
    url: https://www.w3.org/WAI/tutorials/tables/tips/
    accessed: "2026-12-24"
    license: W3C Software and Document License
  - id: webdev-tables
    publisher: Google
    title: 'Learn HTML: Tables'
    url: https://web.dev/learn/html/tables
    accessed: "2026-12-25"
    license: CC BY 4.0
  - id: mdn-caption
    publisher: Mozilla
    title: 'MDN Web Docs: <caption> HTML table caption element'
    url: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/caption
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: mdn-table-accessibility
    publisher: Mozilla
    title: 'MDN Learn web development: HTML table accessibility'
    url: https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Table_accessibility
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: mdn-overflow
    publisher: Mozilla
    title: 'MDN Web Docs: overflow CSS property'
    url: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overflow#accessibility
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
    section: Accessibility
  - id: wcag-h51
    publisher: W3C Web Accessibility Initiative (WAI)
    title: 'WCAG 2.2 Technique H51: Using table markup to present tabular information'
    url: https://www.w3.org/WAI/WCAG22/Techniques/html/H51
    accessed: "2026-12-24"
    license: W3C Software and Document License
---

# Accessible HTML data tables

## In plain words

An HTML data table organizes two-dimensional records into rows and columns so browsers and screen readers can pair every value with its headers. [src:whatwg-tables] [src:w3c-wai-tables] Marking headers as th elements with explicit scope attributes connects each td cell to its column and row titles, while a scrollable wrapper keeps wide tables usable on small screens. [src:wai-two-headers] [src:wai-table-tips]

Reach for a list when items vary along one dimension, and reach for a table only when readers need to cross-reference rows against columns. [src:webdev-tables] [src:whatwg-tables] Put a concise caption as the first child of table to act as the table's accessible name. Group column header rows inside thead and data rows inside tbody, with an optional tfoot for summary totals. [src:mdn-caption] [src:whatwg-tables]

Mark every column header cell with th and scope col, and mark the row identifier in the first cell of each body row with th and scope row. [src:wai-two-headers] On narrow mobile viewports, wrap the table in a container styled with horizontal overflow and tabindex 0 plus role region and aria-labelledby pointing to the caption so keyboard users can scroll wide columns without forcing the whole page to overflow sideways. [src:wai-table-tips] [src:mdn-overflow]

## Picture

```quarry-visual
caption: A semantic table groups caption, thead column headers, and tbody row headers. [src:whatwg-tables]
alt: 'Top-down diagram from table to three children: caption, thead containing tr and th scope col, and tbody containing tr with th scope row and td cells.'
text: Scoped th headers let a screen reader announce both the column and the row a data cell belongs to, while caption names the table and thead and tbody group its rows. [src:w3c-wai-tables] [src:wai-two-headers] [src:whatwg-tables]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        Tbl[table] --> Cap[caption]
        Tbl --> Thd[thead]
        Tbl --> Tbd[tbody]
        Thd --> Htr[tr]
        Htr --> Col[th scope col]
        Tbd --> Btr[tr]
        Btr --> Row[th scope row + td]
    title: Semantic table hierarchy
  alt: Tree from table to caption, thead, and tbody; thead points to tr then th scope col, and tbody points to tr then th scope row plus td.
```

![Tree from table to caption, thead, and tbody; thead points to tr then th scope col, and tbody points to tr then th scope row plus td.](./assets/diagrams/accessible-data-tables-picture-1.svg)

## Why it works

Sighted readers scan up a column and left along a row in a glance to understand what a number means. Without th header cells, the markup ties no value to a header, so a screen reader has to guess or announces bare values like 18 or 240. Header cells with a scope let it say which column and row a value belongs to. [src:mdn-table-accessibility] [src:w3c-wai-tables]

## The rule

Give every data table a caption, split header and data rows with thead and tbody, mark headers in simple tables with th plus scope="col" or scope="row" (complex tables may need explicit headers and id associations), and wrap wide tables in a focusable horizontally scrolling container. [src:w3c-wai-tables] [src:webdev-tables] [src:mdn-overflow]

## How to do it

1. Pick one value and ask what a reader needs to understand it: when the answer is both a row and a column, use a table; when it is one label, use a list. [src:whatwg-tables]
2. Write a caption that says what the table compares, and give it an id so that a scrollable wrapper can take its name from it. [src:whatwg-tables] [src:mdn-overflow]
3. Check one td: the header above it needs scope col, and the header at the start of its row needs scope row. Repeat for each column and row. [src:mdn-table-accessibility]
4. Test the scrolling wrapper: narrow the window until the table does not fit, press Tab until the wrapper has focus, then press the right arrow key. The table should move while the page stays in place. [src:mdn-overflow]

## Worked example

```quarry-example
- id: html-and-css/semantic-html-and-forms/accessible-data-tables/tide-schedule-table
  title: Accessible tide schedule table with responsive scroll wrapper
  code: |-
    <div role="region" aria-labelledby="tide-cap" tabindex="0" style="overflow-x: auto;">
      <table>
        <caption id="tide-cap">North Harbor tide heights</caption>
        <thead>
          <tr>
            <th scope="col">Period</th>
            <th scope="col">Time (UTC)</th>
            <th scope="col">Height (m)</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th scope="row">Morning high</th>
            <td>07:15</td>
            <td>2.4</td>
          </tr>
          <tr>
            <th scope="row">Afternoon low</th>
            <td>13:40</td>
            <td>0.6</td>
          </tr>
        </tbody>
      </table>
    </div>
  stdin: ""
  output: |-
    Region: "North Harbor tide heights" (focusable wrapper; scrolls horizontally when content overflows)
    Cell (second body row, column 3): value 0.6 associated with row header "Afternoon low" and column header "Height (m)"
  text: The 0.6 cell is associated with the row header Afternoon low and the column header Height (m) (the cell itself is outside the tab order, and exact screen reader wording during table navigation varies), while the named wrapper is focusable and can scroll horizontally when its content overflows.
```

## Trace

```quarry-trace
caption: Trace example screen reader announcements at the 0.6 cell (second body row, column 3) under three table markups (exact wording varies by screen reader and navigation mode).
columns:
- Table markup
- Header link
- Announced cell text
rows:
- cells:
  - caption + th scope col and row
  - Bound to column 3 and its own row
  - Afternoon low, Height (m), 0.6
  text: Associated row and column headers can be announced; which of them is spoken changes as the reader moves along a row or down a column. [src:w3c-wai-tables] [src:wcag-h51]
- cells:
  - th scope col only (td in col 1)
  - Column bound; row missing
  - Height (m), 0.6
  text: The period is unavailable as an associated row header, though the reader can navigate to column 1 to hear it.
- cells:
  - All td styled bold with CSS
  - No header association
  - "0.6"
  text: CSS changes only how a cell looks, so a listener has to go back to the top row and the first column to learn what 0.6 means. [src:wai-table-tips] [src:w3c-wai-tables]
```

## The trap

Using bold td cells for the top row looks like a table header visually, yet the markup ties no cell to a header, so a screen reader has to guess or reads plain values. [src:wai-table-tips] [src:w3c-wai-tables] Never use HTML tables to arrange page columns either; CSS Flexbox and Grid handle layout without tricking assistive technology into reading a sidebar as row 1, column 1. [src:whatwg-tables]

## Quick checks

```quarry-quick
- id: html-and-css/semantic-html-and-forms/accessible-data-tables/qc-scope-row
  q: In a table where each body row begins with a city name followed by temperature columns, which element and attribute belong on each city cell?
  a: A th element with scope="row".
  why: The row scope ties each temperature in the row to its city, so a screen reader can say the city as the reader moves down a column.
  cite: w3c-wai-tables
- id: html-and-css/semantic-html-and-forms/accessible-data-tables/qc-caption-place
  q: Where inside a table element does the caption element belong?
  a: First, before any colgroup, thead, or tbody.
  why: The HTML content model for table puts an optional caption ahead of the column groups and rows, and browsers take the table's accessible name from it.
  cite: whatwg-tables
```
