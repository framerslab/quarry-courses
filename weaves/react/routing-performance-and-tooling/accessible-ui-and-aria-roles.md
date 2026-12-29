---
id: "034ac6b5-8f92-530c-a8ad-e6c7548ae10f"
slug: accessible-ui-and-aria-roles
title: Accessible UI and ARIA roles
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: react/routing-performance-and-tooling/accessible-ui-and-aria-roles
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: w3c-aria-rules
    publisher: W3C
    title: 'W3C ARIA Authoring Practices Guide (APG): Patterns and Rules of ARIA'
    url: https://www.w3.org/WAI/ARIA/apg/
    accessed: "2026-12-09"
  - id: mdn-aria
    publisher: Mozilla
    title: 'MDN Web Docs: WAI-ARIA basics and Live Regions'
    url: https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/WAI-ARIA_basics
    accessed: "2026-12-09"
  - id: react-use-id
    publisher: Meta / React Core Team
    title: 'React Reference: useId'
    url: https://react.dev/reference/react/useId
    accessed: "2026-12-09"
---

# Accessible UI and ARIA roles

## In plain words

Accessible React interfaces start with native semantic HTML elements (`<button>` for actions, `<a href>` for navigation, `<label htmlFor>` paired with inputs, `<nav>`, `<main>`, and `<dialog>`) because browsers wire keyboard activation (`Enter` and `Space` for buttons, `Enter` for links), tab order, and accessibility-tree roles into them automatically. The First Rule of ARIA is to use a native HTML element whenever one already provides the required semantics and behavior rather than rebuilding a control out of `<div onClick>`. [src:w3c-aria-rules] [src:mdn-aria]

React provides `useId()`, which generates unique IDs per mounted component instance so reusable `<Field>` components can link `<label htmlFor={id}>`, `<input id={id} aria-describedby={hintId}>`, and validation messages even when rendered multiple times on one page (duplicate DOM `id` attributes cause a `<label htmlFor>` click to target the first matching element in DOM order rather than later copies). Never use `useId()` to generate list keys (keys come from your data); use it for DOM accessibility attribute pairs like `htmlFor`, `aria-describedby`, and `aria-labelledby`. [src:react-use-id]

Because client-side React updates swap DOM subtrees without triggering a full page load, keyboard focus and screen-reader announcements need explicit care on dynamic widgets. When opening a modal dialog, move focus inside the dialog, cycle `Tab` and `Shift+Tab` within modal controls, close on `Escape`, and restore focus to the trigger button when the dialog closes. Announce asynchronous save confirmations or error messages politely through an already-mounted live region (`role="status"` or `aria-live="polite"`, and `role="alert"` for urgent errors). [src:w3c-aria-rules] [src:mdn-aria]

## Picture

```quarry-visual
caption: Native elements provide built-in semantics and keyboard behavior, and ARIA supplies additional accessible names, states, or relationships where needed. [src:w3c-aria-rules] [src:mdn-aria]
alt: 'Three-column table mapping UI Controls to Native HTML or ARIA Role and Keyboard or announcement behavior: Action uses button tag (Enter Space), Navigation uses a href tag (Enter), Modal uses dialog modal (Tab cycle and Esc), and Status update uses role=status (polite live announcements), highlighting Action and Modal. [src:w3c-aria-rules] [src:mdn-aria]'
drawing:
  kind: value_rows
  params:
    headings:
    - Control
    - Native / Role
    - Key / announce
    rows:
    - - Action
      - button tag
      - Enter Space
    - - Navigation
      - a href tag
      - Enter
    - - Modal
      - dialog modal
      - Tab cycle, Esc
    - - Status update
      - role status
      - Polite live
    focus:
    - 1
    - 3
  alt: Table showing semantic HTML tags and ARIA roles with expected keyboard or announcement behavior for Action buttons (Enter Space), Navigation links (Enter), Modal dialogs (Tab and Shift+Tab cycle, Esc closes), and Status updates using role=status (polite live announcements). [src:w3c-aria-rules] [src:mdn-aria]
```

![Table showing semantic HTML tags and ARIA roles with expected keyboard or announcement behavior for Action buttons (Enter Space), Navigation links (Enter), Modal dialogs (Tab and Shift+Tab cycle, Esc closes), and Status updates using role=status (polite live announcements).](./assets/diagrams/accessible-ui-and-aria-roles-picture-1.svg)

## Why it works

Keyboard-only users, screen-reader users, and automated tests read the browser's accessibility tree; native controls, `useId()`, modal focus restoration, and live regions expose roles, labels, focus targets, and status announcements in that tree. [src:w3c-aria-rules]

## The rule

Default to native HTML semantics first (adding ARIA only for accessible names, roles, states, properties, or relationships native HTML cannot supply) and treat `useId()` as a DOM-attribute linker rather than a list key; whenever a client-side update changes UI without a page reload, decide separately whether it requires moving keyboard focus (as when opening or closing a modal overlay) and whether it requires updating an already-mounted live region (as for async status or errors, whereas routine background updates may require neither). [src:w3c-aria-rules] [src:react-use-id] [src:mdn-aria]

## How to do it

1. Use `<button type="button">` for non-submit actions inside forms because a `<button>` inside a `<form>` defaults to `type="submit"`, so omitting `type="button"` submits the form on click. [src:w3c-aria-rules]
2. Generate unique per-instance IDs inside reusable form components with `useId()`, matching `<label htmlFor>` to the input's `id` and pointing `aria-describedby` to a separate hint or error element's `id`. [src:react-use-id]
3. Expose toggle state with `aria-expanded={open}` and `aria-controls={panelId}` on disclosure triggers, and keep `aria-label` on icon-only buttons. [src:w3c-aria-rules] [src:mdn-aria]
4. Keep a `<div role="status" aria-live="polite">` mounted in the DOM and update its text when async actions finish so screen readers announce the change. [src:mdn-aria]

## Worked example

```quarry-example
- id: react/routing-performance-and-tooling/accessible-ui-and-aria-roles/field-aria-wiring
  title: Wire matching IDs and ARIA validation attributes on a reusable field
  code: |
    function buildFieldProps(id, errorMessage) {
      const errorId = `${id}-error`;
      return {
        labelProps: { htmlFor: id },
        inputProps: {
          id,
          "aria-invalid": Boolean(errorMessage),
          "aria-describedby": errorMessage ? errorId : undefined,
        },
        errorProps: errorMessage ? { id: errorId, role: "alert" } : null,
      };
    }

    console.log(buildFieldProps(":r1:", "Password must be 8+ chars"));
    console.log(buildFieldProps(":r2:", ""));
  stdin: ""
  output: |
    {
      labelProps: { htmlFor: ':r1:' },
      inputProps: {
        id: ':r1:',
        'aria-invalid': true,
        'aria-describedby': ':r1:-error'
      },
      errorProps: { id: ':r1:-error', role: 'alert' }
    }
    {
      labelProps: { htmlFor: ':r2:' },
      inputProps: { id: ':r2:', 'aria-invalid': false, 'aria-describedby': undefined },
      errorProps: null
    }
  text: The first call links the label and input with `:r1:`, sets `aria-invalid` to `true`, and points `aria-describedby` to the `:r1:-error` alert; the second links `:r2:`, sets `aria-invalid` to `false`, leaves `aria-describedby` `undefined`, and sets `errorProps` to `null`. Passing an ID from `useId()` gives each mounted instance a distinct prefix (the helper itself accepts whatever ID the caller passes). [src:react-use-id] [src:mdn-aria]
```

## Trace

```quarry-trace
caption: Trace keyboard and focus transitions across opening and closing a modal dialog [src:w3c-aria-rules] [src:mdn-aria]
columns:
- Step
- Focused element
- Accessibility state
rows:
- cells:
  - User activates "Delete" button
  - Delete trigger button
  - aria-haspopup="dialog"
  text: Trigger ref remembers which element opened the dialog. [src:w3c-aria-rules]
- cells:
  - Dialog opens
  - First focusable control inside dialog
  - role="dialog" aria-modal="true"
  text: Focus moves inside the dialog so Tab and Shift+Tab cycle within modal controls while role="dialog" and aria-modal="true" expose the modal state. [src:w3c-aria-rules] [src:mdn-aria]
- cells:
  - User presses Escape
  - Delete trigger button
  - Dialog unmounted
  text: Escape closes the dialog and restores focus to the saved trigger button. [src:w3c-aria-rules]
```

## The trap

Clickable `<div onClick={save}>Save</div>` elements cannot be reached by Tab, ignore Enter and Space, and vanish from screen-reader button lists unless you manually reimplement `role`, `tabIndex`, and keyboard handlers; use `<button type="button">` instead. Also avoid mounting a new `<div role="status">Saved</div>` on the exact render you show text; many screen readers announce changes only inside an already-mounted live region. [src:w3c-aria-rules] [src:mdn-aria]

## Quick checks

```quarry-quick
- id: react/routing-performance-and-tooling/accessible-ui-and-aria-roles/qc-div-vs-button
  q: Name two built-in accessibility or keyboard behaviors that `<button type="button" onClick={onSave}>Save</button>` provides that `<div onClick={onSave}>Save</div>` lacks.
  a: A native button is automatically keyboard-focusable (Tab), activates on Enter and Space, and exposes the button role to screen readers.
  why: A plain div lacks tab focus, keyboard activation, and semantic role unless rebuilt manually with ARIA and keydown handlers.
  cite: w3c-aria-rules
- id: react/routing-performance-and-tooling/accessible-ui-and-aria-roles/qc-useid-not-keys
  q: When should you use React's `useId()` hook, and what must you NOT use it for?
  a: Use useId() to link accessibility attributes such as htmlFor and aria-describedby; never use it to generate list key props.
  why: List keys must come stably from the underlying data records so reconciliation tracks moved items accurately.
  cite: react-use-id
- id: react/routing-performance-and-tooling/accessible-ui-and-aria-roles/qc-live-region
  q: A checkout page renders a billing `<AddressField />` first and a shipping `<AddressField />` second in DOM order, and both hardcode `<label htmlFor="zip">` and `<input id="zip" />`. What breaks when a user clicks the shipping label, and how does `useId()` fix it?
  a: Because both inputs share the duplicate DOM `id="zip"`, clicking the shipping label targets the first matching input in DOM order (billing); generate a unique base ID per mounted instance with `const id = useId()` and wire `htmlFor={id}` and `id={id}` from it.
  why: DOM `id` attributes must be unique across the document; `useId()` generates a distinct ID per mounted component instance so multiple copies of a reusable field link their own labels and hint elements without colliding.
  cite: react-use-id
```
