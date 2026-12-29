---
id: "46870f9d-2de0-59a7-89f0-6ab86da336ed"
slug: accessible-forms-labels-and-controls
title: Accessible forms and controls
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: html-and-css/semantic-html-and-forms/accessible-forms-labels-and-controls
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: whatwg-forms
    publisher: WHATWG
    title: 'HTML Living Standard: Forms'
    url: https://html.spec.whatwg.org/multipage/forms.html
    accessed: "2026-12-09"
  - id: whatwg-input
    publisher: WHATWG
    title: 'HTML Living Standard: The input element'
    url: https://html.spec.whatwg.org/multipage/input.html
    accessed: "2026-12-09"
  - id: w3c-wcag-22
    publisher: W3C WAI
    title: Web Content Accessibility Guidelines (WCAG) 2.2 Quick Reference
    url: https://www.w3.org/WAI/WCAG22/quickref/
    accessed: "2026-12-09"
---

# Accessible forms and controls

## In plain words

HTML forms gather structured user input using semantic controls bound to visible labels, grouped with fieldset and legend, and checked by native constraint validation. Pairing labelable data-entry inputs with visible labels exposes accessible names, specific input types enable native browser validation and touch-keyboard hints, and native button elements include built-in focus and Enter/Space activation in browsers. [src:whatwg-forms] [src:whatwg-input]

Connect each labelable data-entry control (such as text inputs, radios, checkboxes, select menus, and textareas) to a visible label by matching the label's for attribute to the control's unique id or by wrapping the control in the label element, which gives the control an accessible name and expands its clickable hit area. Buttons can get their accessible name from their own text content, and hidden inputs cannot have associated labels. Group related choices such as radio buttons or checkboxes inside a fieldset with a legend naming the group, and give every radio button in one question the same non-empty name attribute so only one choice can stay selected at a time. [src:whatwg-forms] [src:w3c-wcag-22]

Pick specific input types such as email, tel, number, date, or search so mobile devices open the right keyboard and browsers enforce native validation rules like required, minlength, and pattern. Use an a element with href to navigate to a URL, and use a button element (with type button or type submit) to run an action or submit a form; native buttons already receive keyboard Tab focus and respond to both Enter and Space without extra ARIA overrides. [src:whatwg-input] [src:w3c-wcag-22]

## Picture

```quarry-visual
caption: Forms group related inputs in fieldset, bind labels by id, and run native validation before submit by default unless novalidate on the form or formnovalidate on the submitter bypasses it. [src:whatwg-forms]
alt: Top-down flowchart from form to fieldset plus legend, to label for id, to a Valid input? diamond branching Yes to Submit form and No to Show error.
text: When a user submits a form with native validation enabled, the browser evaluates HTML constraints on every submittable control not barred from validation before sending the request (unless bypassed by novalidate or formnovalidate). [src:whatwg-forms] [src:whatwg-input]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        Frm[form] --> Fst[fieldset + legend]
        Fst --> Lbl[label for id]
        Lbl --> Val{Valid input?}
        Val -->|Yes| Sub[Submit form]
        Val -->|No| Err[Show error]
    title: Form labeling and validation
  alt: 'Flowchart from form to fieldset plus legend, then label for id, then Valid input decision: Yes goes to Submit form; No goes to Show error.'
```

![Flowchart from form to fieldset plus legend, then label for id, then Valid input decision: Yes goes to Submit form; No goes to Show error.](./assets/diagrams/accessible-forms-labels-and-controls-picture-1.svg)

## Why it works

Native HTML controls carry decades of built-in browser behavior: keyboard Tab order, Enter and Space activation, screen reader role and state announcements, touch keyboard hints, and constraint validation. Rebuilding a button from a div loses keyboard focus and Space activation unless you manually re-implement tabindex, roles, and key handlers, which ARIA rules explicitly advise against whenever a native HTML element exists. [src:whatwg-forms] [src:w3c-wcag-22]

## The rule

Give labelable data-entry controls visible labels through matching for/id attributes or label wrapping (buttons can use their own text, and hidden inputs cannot have associated labels), group related radios or checkboxes with fieldset and legend, use native input types and validation attributes, and reserve a for navigation and button for actions. [src:whatwg-forms] [src:whatwg-input] [src:w3c-wcag-22]

## How to do it

1. Pair each labelable data-entry control (input, select, or textarea, excluding hidden inputs) with a visible label using matching for and id attributes or label wrapping, and name buttons with clear text content. [src:whatwg-forms]
2. Wrap mutually exclusive radio buttons or related checkboxes inside a fieldset whose first child is a legend stating the question. [src:whatwg-forms]
3. Choose semantic input types (email, number, date) and add native constraints such as required and autocomplete tokens. [src:whatwg-input]
4. Use button type submit inside forms, button type button for non-submitting controls, and a href only when navigating to another address. [src:whatwg-forms] [src:w3c-wcag-22]

## Worked example

```quarry-example
- id: html-and-css/semantic-html-and-forms/accessible-forms-labels-and-controls/tide-alert-form
  title: Accessible alert signup form with labels, fieldset, validation, and actions
  code: |-
    <form action="/alerts/subscribe" method="post">
      <div>
        <label for="user-email">Email address</label>
        <input id="user-email" name="email" type="email"
               autocomplete="email" required aria-describedby="email-hint">
        <p id="email-hint">Used only for storm tide notices.</p>
      </div>

      <fieldset>
        <legend>Alert frequency</legend>
        <label for="freq-daily">
          <input id="freq-daily" type="radio" name="frequency" value="daily" checked>
          Daily digest
        </label>
        <label for="freq-storm">
          <input id="freq-storm" type="radio" name="frequency" value="storm">
          Storm warnings only
        </label>
      </fieldset>

      <div>
        <button type="submit">Subscribe</button>
        <a href="/alerts/">Cancel</a>
      </div>
    </form>
  stdin: ""
  output: |-
    Controls: textbox "Email address" (required, hint linked via aria-describedby), radio group "Alert frequency" (Daily digest checked, Storm warnings only)
    Actions: submit button "Subscribe" (Enter/Space), link "Cancel" (navigates to /alerts/)
  text: Visible label elements name the email input and each radio option, aria-describedby attaches the helper note to the email input, the radio pair shares name frequency inside one fieldset, Subscribe is a native button named by its text content, and Cancel uses an a link because it navigates to a URL. [src:whatwg-forms] [src:whatwg-input] [src:w3c-wcag-22]
```

## Trace

```quarry-trace
caption: Trace keyboard and validation behavior across four form interactions. [src:whatwg-forms] [src:whatwg-input]
columns:
- User action
- Browser check
- Outcome
rows:
- cells:
  - Click Email address label
  - Matches for to id
  - Typically focuses user-email input
  text: Clicking the associated label typically focuses the email input, though exact behavior depends on the browser and platform. [src:whatwg-forms]
- cells:
  - Submit with not-an-email
  - type email validation
  - Blocks submit; browser may focus invalid field
  text: Native constraint validation blocks submission for malformed email syntax, and the browser may focus the invalid field. [src:whatwg-input]
- cells:
  - Press ArrowDown in radios
  - Shared name frequency
  - Typically moves focus and selection to next enabled radio
  text: Browsers treat radios with the same non-empty name, form owner, and tree as one keyboard group; ArrowDown typically moves focus and selection to the next enabled radio in the group (selecting Storm warnings when it is next). [src:whatwg-input]
- cells:
  - Press Space on button vs a
  - Native control semantics
  - Triggers button; scrolls page on a
  text: Buttons activate on Enter and Space; links activate on Enter only. [src:w3c-wcag-22]
```

## The trap

Using placeholder text as a substitute for a visible label fails usability and accessibility: the hint disappears the instant the user starts typing, often lacks contrast, and is not a reliable accessible name. Also remember that a button inside a form defaults to type submit; set type button explicitly on any button that should not submit the form. [src:whatwg-forms] [src:w3c-wcag-22]

## Quick checks

```quarry-quick
- id: html-and-css/semantic-html-and-forms/accessible-forms-labels-and-controls/qc-button-vs-link
  q: A toolbar has one control that opens /settings/ and another that toggles dark mode on the current page. Which HTML element belongs on each?
  a: Use an a element with href="/settings/" for navigation, and a button element with type="button" for the dark mode toggle.
  why: Links navigate to URLs and activate on Enter, while buttons trigger in-page actions or state changes and activate on both Enter and Space.
  cite: whatwg-forms
- id: html-and-css/semantic-html-and-forms/accessible-forms-labels-and-controls/qc-radio-group
  q: Two radio inputs inside a fieldset can both stay checked at the same time. What attribute mistake causes this?
  a: Their name attributes differ or are missing or empty, so the radios do not form one mutually exclusive group.
  why: Browsers enforce mutual exclusion only among radio inputs that share the same form owner and tree and the exact same non-empty name value.
  cite: whatwg-input
```
