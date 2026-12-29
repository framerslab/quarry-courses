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
  - id: w3c-wcag-22
    publisher: W3C WAI
    title: Web Content Accessibility Guidelines (WCAG) 2.2 Quick Reference
    url: https://www.w3.org/WAI/WCAG22/quickref/
    accessed: "2026-12-09"
---

# Accessible HTML data tables

## In plain words

An HTML data table organizes two-dimensional records into rows and columns so browsers and screen readers can pair every value with its headers. Combining table, caption, thead, tbody, and th elements carrying explicit scope attributes connects each td cell to its column and row titles, while a scrollable wrapper keeps wide tables usable on small screens. [src:whatwg-tables] [src:w3c-wai-tables]

Reach for a list when items vary along one dimension, and reach for a table only when readers need to cross-reference rows against columns. Put a concise caption as the first child of table to act as the table's accessible name. Group column header rows inside thead and data rows inside tbody, with an optional tfoot for summary totals. [src:whatwg-tables]

Mark every column header cell with th and scope col, and mark the row identifier in the first cell of each body row with th and scope row. On narrow mobile viewports, wrap the table in a container styled with horizontal overflow and tabindex 0 plus role region and aria-labelledby pointing to the caption so keyboard users can scroll wide columns without forcing the whole page to overflow sideways. [src:w3c-wai-tables] [src:w3c-wcag-22]

## Picture

```quarry-visual
caption: A semantic table groups caption, thead column headers, and tbody row headers. [src:whatwg-tables]
alt: 'Top-down diagram from table to three children: caption, thead containing tr and th scope col, and tbody containing tr with th scope row and td cells.'
text: The explicit separation of caption, thead, tbody, and scoped th headers lets assistive technology announce both column and row context for any data cell. [src:whatwg-tables] [src:w3c-wai-tables]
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

Sighted readers scan up a column and left along a row in a glance to understand what a number means. Without explicit th elements and scope attributes, a screen reader navigating cell by cell announces bare values like 18 or 240 with no indication of which metric or row they belong to. Proper table semantics expose the exact column and row header for every cell automatically. [src:w3c-wai-tables] [src:w3c-wcag-22]

## The rule

Give every data table a caption, split header and data rows with thead and tbody, mark headers in simple tables with th plus scope="col" or scope="row" (complex tables may need explicit headers and id associations), and wrap wide tables in a focusable horizontally scrolling container. [src:whatwg-tables] [src:w3c-wai-tables] [src:w3c-wcag-22]

## How to do it

1. Confirm the data is genuinely two-dimensional before choosing table instead of a list. [src:whatwg-tables]
2. Add a caption element as the very first child inside table to name what the table compares. [src:whatwg-tables]
3. Place column headers in thead using th scope col, and place data rows in tbody with th scope row on each row's leading label cell. [src:w3c-wai-tables]
4. Wrap wide tables in a container with overflow-x auto, tabindex 0, role region, and aria-labelledby linked to the caption id so keyboard users can scroll horizontally. [src:w3c-wcag-22]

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
    Cell (row 2, col 3): value 0.6 associated with row header "Afternoon low" and column header "Height (m)"
  text: The 0.6 cell is associated with the row header Afternoon low and the column header Height (m) (the cell itself is outside the tab order, and exact screen reader wording during table navigation varies), while the named wrapper is focusable and can scroll horizontally when its content overflows. [src:whatwg-tables] [src:w3c-wai-tables]
```

## Trace

```quarry-trace
caption: Trace example screen reader announcements at cell (row 2, col 3) under three table markups (exact wording varies by screen reader and navigation mode). [src:w3c-wai-tables]
columns:
- Table markup
- Header link
- Announced cell text
rows:
- cells:
  - caption + th scope col and row
  - Bound to col 3 and row 2
  - Afternoon low, Height (m), 0.6
  text: Associated row and column headers can be announced; whether both are spoken on every cell entry depends on the screen reader, settings, and navigation. [src:w3c-wai-tables]
- cells:
  - th scope col only (td in col 1)
  - Column bound; row missing
  - Height (m), 0.6
  text: The period is unavailable as an associated row header, though the reader can navigate to column 1 to hear it. [src:w3c-wai-tables]
- cells:
  - All td styled bold with CSS
  - No header association
  - "0.6"
  text: Visual bold styling creates zero semantic header bindings. [src:w3c-wcag-22]
```

## The trap

Using bold td cells for the top row looks like a table header visually, yet screen readers treat every cell as plain unlabeled data. Never use HTML tables to arrange page columns either; CSS Flexbox and Grid handle layout without tricking assistive technology into reading a sidebar as row 1, column 1. [src:whatwg-tables] [src:w3c-wai-tables]

## Quick checks

```quarry-quick
- id: html-and-css/semantic-html-and-forms/accessible-data-tables/qc-scope-row
  q: In a table where each body row begins with a city name followed by temperature columns, which element and attribute belong on each city cell?
  a: A th element with scope="row".
  why: Marking the leading city cell as th with scope row associates every temperature td cell in that row with its city label.
  cite: w3c-wai-tables
- id: html-and-css/semantic-html-and-forms/accessible-data-tables/qc-caption-place
  q: Where inside a table element must the caption element appear to be valid HTML?
  a: As the first child of the table element.
  why: The HTML table content model requires caption, when present, to be the very first child inside table before colgroup, thead, or tbody.
  cite: whatwg-tables
```
