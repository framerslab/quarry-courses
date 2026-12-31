---
id: "6f3b240e-ee84-5e5b-b603-1dc6c6c753ee"
slug: controlled-and-uncontrolled-forms
title: Controlled and uncontrolled forms
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: react/state-events-and-forms/controlled-and-uncontrolled-forms
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: react-input-ref
    publisher: React (a Series of LF Projects, LLC)
    title: 'React Reference: <input>'
    url: https://react.dev/reference/react-dom/components/input
    accessed: "2026-12-23"
    license: CC BY 4.0
  - id: react-state-input
    publisher: Meta / React Core Team
    title: 'React Docs: Reacting to Input with State'
    url: https://react.dev/learn/reacting-to-input-with-state
    accessed: "2026-12-09"
  - id: mdn-formdata
    publisher: Mozilla
    title: 'MDN Web Docs: FormData() constructor'
    url: https://developer.mozilla.org/en-US/docs/Web/API/FormData/FormData
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: react-uncontrolled
    publisher: Meta Platforms, Inc.
    title: 'React (legacy docs): Uncontrolled Components'
    url: https://legacy.reactjs.org/docs/uncontrolled-components.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: react-common
    publisher: React (a Series of LF Projects, LLC)
    title: 'React Reference: Common components (e.g. <div>)'
    url: https://react.dev/reference/react-dom/components/common#react-event-object
    accessed: "2026-12-23"
    license: CC BY 4.0
    section: React event object
  - id: react-select-ref
    publisher: React (a Series of LF Projects, LLC)
    title: 'React Reference: <select>'
    url: https://react.dev/reference/react-dom/components/select#props
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: Props
  - id: wai-form-feedback
    publisher: W3C Web Accessibility Initiative (WAI)
    title: 'Forms Tutorial: User Notification'
    url: https://www.w3.org/WAI/tutorials/forms/notifications/
    accessed: "2026-12-24"
    license: W3C Software and Document License
  - id: wai-aria21
    publisher: W3C Web Accessibility Initiative (WAI)
    title: 'Technique ARIA21: Using aria-invalid to Indicate An Error Field'
    url: https://www.w3.org/WAI/WCAG22/Techniques/aria/ARIA21
    accessed: "2026-12-24"
    license: W3C Software and Document License
  - id: mdn-submit-event
    publisher: Mozilla
    title: 'MDN Web Docs: HTMLFormElement: submit event'
    url: https://developer.mozilla.org/en-US/docs/Web/API/HTMLFormElement/submit_event
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: mdn-forms-js
    publisher: Mozilla
    title: 'MDN Web Docs: Sending forms through JavaScript'
    url: https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Sending_forms_through_JavaScript
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: mdn-sending-form-data
    publisher: Mozilla
    title: 'MDN Web Docs: Sending form data'
    url: https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Sending_and_retrieving_form_data
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: html-entry-list
    publisher: WHATWG
    title: 'HTML Standard: Form control infrastructure'
    url: https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#constructing-form-data-set
    accessed: "2026-12-28"
    license: CC BY 4.0
    section: Constructing the entry list
  - id: html-file-value
    publisher: WHATWG
    title: 'HTML Standard: The input element'
    url: https://html.spec.whatwg.org/multipage/input.html#dom-input-value-filename
    accessed: "2026-12-28"
    license: CC BY 4.0
    section: value attribute, mode filename
---

# Controlled and uncontrolled forms

## In plain words

React supports two clear patterns for HTML form controls (`<input>`, `<textarea>`, `<select>`). [src:react-uncontrolled] A controlled input keeps its value in React state: for text inputs you pass `value={email}` and update it in `onChange={(e) => setEmail(e.target.value)}`, while for checkboxes you pass `checked={agreed}` and update it from `e.target.checked`. Because state changes on every keystroke, controlled inputs suit a screen that must re-render on each edit, such as a live character counter, instant inline validation, or conditional submit button enabling. [src:react-input-ref] [src:react-state-input]

An uncontrolled input lets the browser DOM own the field value internally, initialized optionally with `defaultValue` or `defaultChecked`. [src:react-input-ref] [src:react-uncontrolled] When the user submits the `<form>`, your `onSubmit` handler calls `event.preventDefault()` and reads the form's values at once with `new FormData(event.currentTarget)`. A control that is disabled or has no `name` is left out, and so is an unchecked checkbox or radio button. [src:react-input-ref] [src:react-common] [src:mdn-formdata] [src:html-entry-list] Uncontrolled forms avoid the state update that a controlled input makes on every keystroke, and `<input type="file" />` is always uncontrolled, because code cannot set its `value` to a file name; read selected files through `FormData` or the input element's `files` property via a DOM ref. [src:react-input-ref] [src:react-uncontrolled] [src:mdn-formdata] [src:html-file-value]

Good form UX pairs clear state modeling (`status: "idle" | "submitting" | "error" | "success"`) with semantic HTML labels and linked validation feedback: `<label htmlFor="email">` names the `id` of its input, `aria-invalid` marks a field with an error, and `aria-describedby` names the `id` of the message. [src:react-state-input] [src:react-input-ref] [src:wai-aria21] Never switch an input between uncontrolled (`value={undefined}`) and controlled (`value="text"`) during its lifetime; initialize controlled text state to a defined string such as `""` or an initial value, never `undefined`. [src:react-input-ref]

## Picture

```quarry-visual
caption: A controlled input displays the value supplied by React and `onChange` updates the backing state when the input value changes; an uncontrolled input lets the DOM hold the value. [src:react-input-ref] [src:react-uncontrolled] Validation can run on input, blur, or submit, while file inputs are uncontrolled and read through FormData or the input element's files property. [src:wai-form-feedback] [src:react-uncontrolled] [src:mdn-formdata]
alt: 'Top-down comparison diagram contrasting Controlled Input (Value owner: React state; Props: value with onChange for text inputs and checked with onChange for checkboxes and radios; Validation: input, blur, or submit; File inputs: unsupported) with Uncontrolled Input (Value owner: DOM node; Props: defaultValue for text inputs and defaultChecked for checkboxes and radios; Validation: input, blur, or submit; File inputs: ref .files or FormData).'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        R[Form Control Pattern] --> C[Controlled Input]
        R --> U[Uncontrolled Input]
        C --> C1[Value owner: React state]
        C --> C2[Props: value or checked + onChange]
        C --> C3[Validation: input, blur, or submit]
        C --> C4[File inputs: unsupported]
        U --> U1[Value owner: DOM node]
        U --> U2[Props: defaultValue or defaultChecked]
        U --> U3[Validation: input, blur, or submit]
        U --> U4[File inputs: ref .files or FormData]
    title: Controlled vs uncontrolled form inputs
  alt: Flowchart comparing Controlled Input (React state owner, value with onChange for text inputs and checked with onChange for checkboxes and radios, validation on input, blur, or submit, file inputs unsupported) against Uncontrolled Input (DOM node owner, defaultValue and defaultChecked initial-value props, validation on input, blur, or submit, file inputs read via ref .files or FormData).
```

![Flowchart comparing Controlled Input (React state owner, value with onChange for text inputs and checked with onChange for checkboxes and radios, validation on input, blur, or submit, file inputs unsupported) against Uncontrolled Input (DOM node owner, defaultValue and defaultChecked initial-value props, validation on input, blur, or submit, file inputs read via ref .files or FormData).](./assets/diagrams/controlled-and-uncontrolled-forms-picture-1.svg)

## Why it works

Choose controlled inputs when sibling UI reads the draft on every change (such as updating a character counter or gating Submit as the user types), and choose uncontrolled inputs with `FormData` when the form needs its field values only at submit time rather than in React state on every change. [src:react-input-ref] [src:react-state-input] [src:mdn-formdata]

## The rule

Keep each form input in one control mode for its entire lifetime (driving controlled inputs through React state plus `onChange`, or leaving uncontrolled inputs to the DOM), call `event.preventDefault()` in `<form onSubmit>` when canceling the browser's default form submission, and read uncontrolled values via `new FormData(event.currentTarget)` from enabled named controls or via a DOM ref. [src:react-input-ref] [src:react-common] [src:mdn-formdata]

## How to do it

1. Initialize controlled field state with a string (`useState("")` or `useState(initialEmail)`) for text inputs and single-choice selects and a boolean (`useState(false)`) for checkboxes (`checked` + `e.target.checked`). [src:react-input-ref] [src:react-select-ref]
2. Attach submission logic to `<form onSubmit={handleSubmit}>` rather than a button's `onClick` so pressing Enter in a single-line text field inside a form with an enabled submit button also submits the form. The browser first checks constraints such as `required` and `type="email"`, and `onSubmit` does not run while one of them fails. [src:mdn-submit-event]
3. In a controlled form, compute the error map from the current values of every field during render, and derive submit readiness from it (`Object.keys(errors).length === 0`) rather than storing a duplicate `isValid` boolean in state. In an uncontrolled form, run the same check on the `FormData` values at submit. Choose when to show the messages: on input for live guidance, on blur after the user leaves a field, or on submit for one-pass checks. [src:react-state-input] [src:wai-form-feedback]
4. For a form read only at submit, give every field a `name`, set starting text with `defaultValue`, and read one field with `new FormData(e.currentTarget).get("email")`. [src:react-input-ref] [src:mdn-formdata]

## Worked example

```quarry-example
- id: react/state-events-and-forms/controlled-and-uncontrolled-forms/validate-controlled-form
  title: Validate controlled fields and compute submit readiness
  code: |
    function validateSignup({ email, password }) {
      const errors = {};
      if (!/^[^\s@]+@[^\s@]+$/.test(email.trim())) {
        errors.email = "Enter a valid email address.";
      }
      if (password.length < 8) {
        errors.password = "Use at least 8 characters.";
      }
      return errors;
    }

    const draft = { email: "ada@example.com", password: "short" };
    const errors = validateSignup(draft);
    const canSubmit = Object.keys(errors).length === 0;
    console.log({ canSubmit, errors });
  stdin: ""
  output: |
    {
      canSubmit: false,
      errors: { password: 'Use at least 8 characters.' }
    }
  text: The email pattern is a quick check for one `@` with text on both sides. The pure validator derives `errors` directly from the current `draft` fields, and `canSubmit` is computed from `Object.keys(errors).length === 0` rather than stored in a separate `isValid` state variable. [src:react-state-input]
```

## Trace

```quarry-trace
caption: Trace a controlled email input across typing and form submission [src:react-input-ref] [src:react-state-input]
columns:
- User action
- email state
- Input DOM value
- Validation state
rows:
- cells:
  - Initial mount
  - '""'
  - '""'
  - Untouched
  text: State starts as a string so the input is controlled from render 1. [src:react-input-ref]
- cells:
  - Types "ada"
  - '"ada"'
  - '"ada"'
  - Missing @ error
  text: onChange updates state to "ada"; React re-renders with updated value. [src:react-input-ref]
- cells:
  - Completes "ada@io.dev"
  - '"ada@io.dev"'
  - '"ada@io.dev"'
  - Valid
  text: Derived error clears immediately without a separate setValid call. [src:react-state-input]
- cells:
  - Presses Enter in form
  - '"ada@io.dev"'
  - '"ada@io.dev"'
  - Valid
  text: 'onSubmit runs: event.preventDefault() cancels the browser''s default form submission (which can otherwise navigate to the form''s action URL), and the handler sends the validated payload separately. [src:mdn-forms-js] [src:mdn-sending-form-data]'
```

## The trap

Passing `value={text}` without an `onChange` handler locks the `<input>` so typing appears frozen. Likewise, initializing `const [name, setName] = useState()` (which is `undefined`) and later calling `setName("Ada")` switches an input from uncontrolled to controlled and triggers a React warning in development. [src:react-input-ref]

## Quick checks

```quarry-quick
- id: react/state-events-and-forms/controlled-and-uncontrolled-forms/qc-locked-input
  q: A settings form wants an uncontrolled `<input name="displayName" />` pre-filled with `"Ada"` that lets the user edit freely without per-keystroke React state and reads the final text via `new FormData(event.currentTarget)` on submit. Why should it pass `defaultValue="Ada"` instead of `value="Ada"`?
  a: Passing `defaultValue="Ada"` sets the initial DOM value while keeping the input uncontrolled so the user can edit it freely, whereas passing `value="Ada"` without `onChange` makes it controlled by React and locks the displayed value at `"Ada"`.
  why: React uses `defaultValue` only as the starting text when it creates the field, so later renders do not overwrite what the user has typed.
  cite: react-input-ref
- id: react/state-events-and-forms/controlled-and-uncontrolled-forms/qc-checkbox-prop
  q: A terms-of-service form renders `<input type="checkbox" value={accepted} onChange={(e) => setAccepted(e.target.value)} />`, where `accepted` starts as `false`. Why does clicking the checkbox fail to track its boolean toggle state, and which prop and event property fix it?
  a: Checkboxes store their boolean toggle state in `checked` rather than the string `value` attribute, so replace `value={accepted}` with `checked={accepted}` and update state from `e.target.checked`.
  why: In HTML and React, a checkbox's `value` is its form submission string (defaulting to `"on"`), whereas `checked` and `event.target.checked` hold the boolean selection state.
  cite: react-input-ref
- id: react/state-events-and-forms/controlled-and-uncontrolled-forms/qc-uncontrolled-formdata
  q: An uncontrolled `<form onSubmit={handleSubmit}>` contains `<input id="email" type="email" />` (enabled, inside the form). The user types an address and submits, yet `new FormData(event.currentTarget).get("email")` returns `null`. Why?
  a: The input has id="email" instead of a name="email" attribute, so FormData omits it.
  why: FormData collects enabled form controls by their HTML name attribute, not by id or placeholder (a disabled control is left out as well).
  cite: mdn-formdata
```
