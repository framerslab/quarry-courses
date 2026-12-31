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
  - id: whatwg-form-elements
    publisher: WHATWG
    title: 'HTML Living Standard: The form elements (button, fieldset, legend)'
    url: https://html.spec.whatwg.org/multipage/form-elements.html
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: whatwg-form-infrastructure
    publisher: WHATWG
    title: 'HTML Living Standard: Form control infrastructure'
    url: https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#constraint-validation
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: Constraint validation
  - id: webdev-forms
    publisher: Google
    title: 'Learn HTML: Forms'
    url: https://web.dev/learn/html/forms
    accessed: "2026-12-25"
    license: CC BY 4.0
  - id: mdn-label
    publisher: Mozilla
    title: 'MDN Web Docs: <label> HTML label element'
    url: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/label
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: mdn-a
    publisher: Mozilla
    title: 'MDN Web Docs: <a> HTML anchor element'
    url: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/a
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: mdn-accessible-html
    publisher: Mozilla
    title: 'MDN Learn web development: HTML: A good basis for accessibility'
    url: https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/HTML
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: mdn-button-role
    publisher: Mozilla
    title: 'MDN Web Docs: ARIA: button role'
    url: https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Roles/button_role
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: using-aria
    publisher: World Wide Web Consortium (W3C)
    title: Using ARIA
    url: https://www.w3.org/TR/using-aria/#firstrule
    accessed: "2026-12-24"
    license: W3C Software and Document License
    section: First Rule of ARIA Use
  - id: apg-radio
    publisher: W3C Web Accessibility Initiative (WAI)
    title: 'ARIA Authoring Practices Guide: Radio Group Pattern'
    url: https://www.w3.org/WAI/ARIA/apg/patterns/radio/
    accessed: "2026-12-24"
    license: W3C Software and Document License
  - id: wai-form-instructions
    publisher: W3C Web Accessibility Initiative (WAI)
    title: 'Forms Tutorial: Form Instructions'
    url: https://www.w3.org/WAI/tutorials/forms/instructions/
    accessed: "2026-12-24"
    license: W3C Software and Document License
---

# Accessible forms and controls

## In plain words

HTML forms gather structured user input using semantic controls bound to visible labels, grouped with fieldset and legend, and checked by native constraint validation. Pairing labelable data-entry inputs with visible labels exposes accessible names, specific input types enable native browser validation and touch-keyboard hints, and native button elements include built-in focus and Enter/Space activation in browsers. [src:webdev-forms] [src:mdn-accessible-html]

Connect each labelable data-entry control (such as text inputs, radios, checkboxes, select menus, and textareas) to a visible label by matching the label's for attribute to the control's unique id or by wrapping the control in the label element, which gives the control an accessible name and expands its clickable hit area. Buttons can get their accessible name from their own text content, and hidden inputs cannot have associated labels. [src:webdev-forms] [src:mdn-label] Group related choices such as radio buttons or checkboxes inside a fieldset with a legend naming the group, and give every radio button in one question the same non-empty name attribute so only one choice can stay selected at a time. [src:webdev-forms] [src:whatwg-input]

Pick specific input types such as email, tel, number, date, or search so mobile devices can show a fitting keyboard. Browsers check the format of an email address or a number, but they accept any text in tel and search, so a phone format needs a pattern. Add required to any of these types, min and max to number and date, and minlength and pattern to text types such as email, tel, and search. [src:webdev-forms] [src:whatwg-input] Use an a element with href to navigate to a URL, and use a button element (with type button or type submit) to run an action or submit a form; native buttons can take keyboard focus and respond to both Enter and Space without extra ARIA. [src:mdn-a] [src:whatwg-form-elements] [src:mdn-accessible-html]

## Picture

```quarry-visual
caption: Forms group related inputs in fieldset, bind labels by id, and run native validation before submit by default unless novalidate on the form or formnovalidate on the submitter bypasses it. [src:webdev-forms]
alt: Top-down flowchart from form to fieldset plus legend, to label for id, to a Valid input? diamond branching Yes to Submit form and No to Show error.
text: When a user submits a form with native validation enabled, the browser evaluates HTML constraints on every submittable control not barred from validation before sending the request (unless bypassed by novalidate or formnovalidate). [src:whatwg-form-infrastructure]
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

Native HTML controls come with built-in browser behavior: keyboard focus, Enter and Space activation, semantics for assistive technology, touch keyboard hints, and constraint validation. [src:mdn-accessible-html] [src:webdev-forms] [src:using-aria] Rebuilding a button from a div loses keyboard focus and activation by Enter and Space unless you manually re-implement tabindex, roles, and key handlers, which ARIA rules explicitly advise against whenever a native HTML element exists. [src:mdn-button-role] [src:using-aria]

## The rule

Give labelable data-entry controls visible labels through matching for/id attributes or label wrapping (buttons can use their own text, and hidden inputs cannot have associated labels), group related radios or checkboxes with fieldset and legend, use native input types and validation attributes, and reserve a for navigation and button for actions. [src:webdev-forms] [src:mdn-label] [src:mdn-a]

## How to do it

1. Pair each labelable data-entry control (input, select, or textarea, excluding hidden inputs) with a visible label using matching for and id attributes or label wrapping, and give it a name attribute, because a control without one is left out of the submitted data. Name buttons with clear text content. [src:mdn-label] [src:webdev-forms] [src:whatwg-form-infrastructure]
2. Wrap mutually exclusive radio buttons or related checkboxes inside a fieldset whose first child is a legend stating the question. [src:webdev-forms] [src:whatwg-form-elements]
3. Choose semantic input types (email, number, date) and add constraints such as required. An autocomplete token such as email checks nothing; it helps the browser fill in a saved value. [src:webdev-forms]
4. Go through the buttons in the form and write a type on each: submit on the one that sends the data, and button on the others, such as one that shows the password. [src:whatwg-form-elements]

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
    Controls: textbox "Email address" (required, hint linked via aria-describedby), group "Alert frequency" with two radio buttons (Daily digest checked, Storm warnings only)
    Actions: submit button "Subscribe" (Enter/Space), link "Cancel" (navigates to /alerts/)
  text: Visible label elements name the email input and each radio option, aria-describedby attaches the helper note to the email input, the radio pair shares name frequency inside one fieldset, Subscribe is a native button named by its text content, and Cancel uses an a link because it navigates to a URL.
```

## Trace

```quarry-trace
caption: Trace keyboard and validation behavior across four form interactions.
columns:
- User action
- Browser check
- Outcome
rows:
- cells:
  - Click Email address label
  - Matches for to id
  - Typically focuses user-email input
  text: Clicking the associated label typically focuses the email input, though exact behavior depends on the browser and platform. [src:whatwg-forms] [src:mdn-label]
- cells:
  - Submit with not-an-email
  - type email validation
  - Blocks submit; browser may focus invalid field
  text: The browser checks only how the address is written, so a mistyped address that has the right form gets through. [src:webdev-forms]
- cells:
  - Press ArrowDown in radios
  - Shared name frequency
  - Typically moves focus and selection to the next radio
  text: Browsers treat radios with the same non-empty name, form owner, and tree as one keyboard group; ArrowDown typically moves focus and selection to the next radio in the group (selecting Storm warnings when it is next). [src:whatwg-input] [src:apg-radio]
- cells:
  - Press Space on button vs a
  - Native control semantics
  - Triggers the button; does not open the link
  text: Buttons activate on Enter and Space; links activate on Enter only. [src:mdn-button-role]
```

## The trap

Using placeholder text as a substitute for a visible label fails usability and accessibility: the hint disappears the instant the user starts typing, often lacks contrast, and is not a reliable accessible name. [src:wai-form-instructions] Also remember that a button inside a form normally submits it when it has no type attribute; set type button explicitly on any button that should not submit the form. [src:whatwg-form-elements]

## Quick checks

```quarry-quick
- id: html-and-css/semantic-html-and-forms/accessible-forms-labels-and-controls/qc-button-vs-link
  q: A toolbar has one control that opens /settings/ and another that toggles dark mode on the current page. Which HTML element belongs on each?
  a: Use an a element with href="/settings/" for navigation, and a button element with type="button" for the dark mode toggle.
  why: Links navigate to URLs and activate on Enter, while buttons trigger in-page actions or state changes and activate on both Enter and Space.
  cite: mdn-button-role
- id: html-and-css/semantic-html-and-forms/accessible-forms-labels-and-controls/qc-radio-group
  q: Two radio inputs in the same form and fieldset can both stay checked at the same time. What attribute mistake causes this?
  a: Their name attributes differ or are missing or empty, so the radios do not form one mutually exclusive group.
  why: Browsers enforce mutual exclusion only among radio inputs that share the same form owner and tree and the exact same non-empty name value.
  cite: whatwg-input
```
