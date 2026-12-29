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
    publisher: Meta / React Core Team
    title: 'React Reference: <input> (Controlled vs Uncontrolled)'
    url: https://react.dev/reference/react-dom/components/input
    accessed: "2026-12-09"
  - id: react-state-input
    publisher: Meta / React Core Team
    title: 'React Docs: Reacting to Input with State'
    url: https://react.dev/learn/reacting-to-input-with-state
    accessed: "2026-12-09"
  - id: mdn-formdata
    publisher: Mozilla
    title: 'MDN Web Docs: FormData'
    url: https://developer.mozilla.org/en-US/docs/Web/API/FormData
    accessed: "2026-12-09"
---

# Controlled and uncontrolled forms

## In plain words

React supports two clear patterns for HTML form controls (`<input>`, `<textarea>`, `<select>`). A controlled input keeps its value in React state: for text inputs you pass `value={email}` and update it in `onChange={(e) => setEmail(e.target.value)}`, while for checkboxes you pass `checked={agreed}` and update it from `e.target.checked`. Because React drives every keystroke, controlled inputs support live character counters, instant inline validation, input formatting, and conditional submit button enabling. [src:react-input-ref] [src:react-state-input]

An uncontrolled input lets the browser DOM own the field value internally, initialized optionally with `defaultValue` or `defaultChecked`. When the user submits the `<form>`, your `onSubmit` handler calls `event.preventDefault()` and reads every enabled named control inside the form at once with `new FormData(event.currentTarget)` (disabled controls and inputs outside the form are omitted). Uncontrolled forms skip re-rendering on every keystroke, and `<input type="file" />` is always uncontrolled because browser security makes file input values read-only; read selected files through `FormData` or the input element's `files` property via a DOM ref. [src:react-input-ref] [src:mdn-formdata]

Good form UX pairs clear state modeling (`status: "idle" | "submitting" | "error" | "success"`) with semantic HTML labels (`<label htmlFor="...">`) and validation feedback linked via `aria-invalid` and `aria-describedby`. Never switch an input between uncontrolled (`value={undefined}`) and controlled (`value="text"`) during its lifetime; initialize controlled text state to a defined string such as `""` or an initial value, never `undefined`. [src:react-input-ref] [src:react-state-input]

## Picture

```quarry-visual
caption: A controlled input displays the value supplied by React and `onChange` updates the backing state when the input value changes; an uncontrolled input lets the DOM hold the value. Both can validate on input, blur, or submit, while file inputs are uncontrolled and read through FormData or the input element's files property. [src:react-input-ref] [src:mdn-formdata]
alt: 'Top-down comparison diagram contrasting Controlled Input (Value owner: React state; Props: value with onChange for text inputs and checked with onChange for checkboxes and radios; Validation: input, blur, or submit; File inputs: unsupported) with Uncontrolled Input (Value owner: DOM node; Props: defaultValue for text inputs and defaultChecked for checkboxes and radios; Validation: input, blur, or submit; File inputs: ref .files or FormData). [src:react-input-ref] [src:mdn-formdata]'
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
  alt: Flowchart comparing Controlled Input (React state owner, value with onChange for text inputs and checked with onChange for checkboxes and radios, validation on input, blur, or submit, file inputs unsupported) against Uncontrolled Input (DOM node owner, defaultValue and defaultChecked initial-value props, validation on input, blur, or submit, file inputs read via ref .files or FormData). [src:react-input-ref] [src:mdn-formdata]
```

![Flowchart comparing Controlled Input (React state owner, value with onChange for text inputs and checked with onChange for checkboxes and radios, validation on input, blur, or submit, file inputs unsupported) against Uncontrolled Input (DOM node owner, defaultValue and defaultChecked initial-value props, validation on input, blur, or submit, file inputs read via ref .files or FormData).](./assets/diagrams/controlled-and-uncontrolled-forms-picture-1.svg)

## Why it works

Choose controlled inputs when sibling UI reads the draft on every change (such as formatting input text, updating a character counter, or gating Submit as the user types), and choose uncontrolled inputs with `FormData` when the form reads all enabled named field values only at submit time rather than synchronizing each field into React state on every change. [src:react-input-ref] [src:mdn-formdata]

## The rule

Keep each form input in one control mode for its entire lifetime (driving controlled inputs through React state plus `onChange`, or leaving uncontrolled inputs to the DOM), call `event.preventDefault()` in `<form onSubmit>` when canceling the browser's default form submission, and read uncontrolled values via `new FormData(event.currentTarget)` from enabled named controls or via a DOM ref. [src:react-input-ref] [src:mdn-formdata]

## How to do it

1. Initialize controlled field state with a string (`useState("")` or `useState(initialEmail)`) for text/select inputs and a boolean (`useState(false)`) for checkboxes (`checked` + `e.target.checked`). [src:react-input-ref]
2. Attach submission logic to `<form onSubmit={handleSubmit}>` rather than a button's `onClick` so pressing Enter in a single-line text field inside a form with a submit control submits the form through HTML form submission. [src:react-state-input]
3. Derive submit readiness (`Object.keys(errors).length === 0`) from the error map during render rather than storing a duplicate `isValid` boolean in state, and choose on-input validation for live guidance, on-blur validation after leaving a field, or on-submit validation for one-pass checks. [src:react-state-input]
4. Use `defaultValue` and `new FormData(e.currentTarget)` when fields do not need per-keystroke React state. [src:react-input-ref] [src:mdn-formdata]

## Worked example

```quarry-example
- id: react/state-events-and-forms/controlled-and-uncontrolled-forms/validate-controlled-form
  title: Validate controlled fields and compute submit readiness
  code: |
    function validateSignup({ email, password }) {
      const errors = {};
      if (!email.trim().includes("@")) {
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
  text: The pure validator derives `errors` directly from the current `draft` fields, and `canSubmit` is computed from `Object.keys(errors).length === 0` rather than stored in a separate `isValid` state variable. [src:react-state-input]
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
  text: 'onSubmit runs: event.preventDefault() cancels the browser''s default form submission (which can otherwise navigate to the form''s action URL), and the handler sends the validated payload separately. [src:react-state-input]'
```

## The trap

Passing `value={text}` without an `onChange` handler locks the `<input>` so typing appears frozen. Likewise, initializing `const [name, setName] = useState()` (which is `undefined`) and later calling `setName("Ada")` switches an input from uncontrolled to controlled and triggers a React warning. [src:react-input-ref]

## Quick checks

```quarry-quick
- id: react/state-events-and-forms/controlled-and-uncontrolled-forms/qc-locked-input
  q: A settings form wants an uncontrolled `<input name="displayName" />` pre-filled with `"Ada"` that lets the user edit freely without per-keystroke React state and reads the final text via `new FormData(event.currentTarget)` on submit. Why should it pass `defaultValue="Ada"` instead of `value="Ada"`?
  a: Passing `defaultValue="Ada"` sets the initial DOM value while keeping the input uncontrolled so the user can edit it freely, whereas passing `value="Ada"` without `onChange` makes it controlled by React and locks the displayed value at `"Ada"`.
  why: Uncontrolled inputs own their value in the DOM and accept `defaultValue` for initial text; passing a defined `value` prop hands control to React and requires `onChange` to update it.
  cite: react-input-ref
- id: react/state-events-and-forms/controlled-and-uncontrolled-forms/qc-checkbox-prop
  q: A terms-of-service form renders `<input type="checkbox" value={accepted} onChange={(e) => setAccepted(e.target.value)} />`, where `accepted` starts as `false`. Why does clicking the checkbox fail to track its boolean toggle state, and which prop and event property fix it?
  a: Checkboxes store their boolean toggle state in `checked` rather than the string `value` attribute, so replace `value={accepted}` with `checked={accepted}` and update state from `e.target.checked`.
  why: In HTML and React, a checkbox's `value` is its form submission string (defaulting to `"on"`), whereas `checked` and `event.target.checked` hold the boolean selection state.
  cite: react-input-ref
- id: react/state-events-and-forms/controlled-and-uncontrolled-forms/qc-uncontrolled-formdata
  q: An uncontrolled `<form onSubmit={handleSubmit}>` contains `<input id="email" type="email" />` (enabled, inside the form). The user types an address and submits, yet `new FormData(event.currentTarget).get("email")` returns `null`. Why?
  a: The input has id="email" instead of a name="email" attribute, so FormData omits it.
  why: FormData collects enabled form controls by their HTML name attribute, not by id or placeholder (disabled controls and inputs outside the form are also omitted).
  cite: mdn-formdata
```
