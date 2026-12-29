---
id: "7abf5969-c42c-510a-aa48-9d34cf6d6f14"
slug: dark-mode-transforms-transitions-and-keyframes
title: Dark mode, motion and keyframes
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: html-and-css/responsive-design-and-polish/dark-mode-transforms-transitions-and-keyframes
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: w3c-mediaqueries
    publisher: W3C
    title: Media Queries Level 5
    url: https://www.w3.org/TR/mediaqueries-5/
    accessed: "2026-12-09"
  - id: w3c-transforms
    publisher: W3C
    title: CSS Transforms Module Level 1
    url: https://www.w3.org/TR/css-transforms-1/
    accessed: "2026-12-09"
  - id: w3c-transitions
    publisher: W3C
    title: CSS Transitions
    url: https://www.w3.org/TR/css-transitions-1/
    accessed: "2026-12-09"
  - id: w3c-animations
    publisher: W3C
    title: CSS Animations Level 1
    url: https://www.w3.org/TR/css-animations-1/
    accessed: "2026-12-09"
  - id: w3c-wcag-22
    publisher: W3C WAI
    title: Web Content Accessibility Guidelines (WCAG) 2.2 Quick Reference
    url: https://www.w3.org/WAI/WCAG22/quickref/
    accessed: "2026-12-09"
---

# Dark mode, motion and keyframes

## In plain words

CSS media features expose operating system preferences for color scheme and reduced motion. Combine color-scheme and prefers-color-scheme with custom properties for dark mode, style :focus-visible outlines on interactive controls, animate transform and opacity with transition or @keyframes, and turn off motion under prefers-reduced-motion: reduce. [src:w3c-mediaqueries] [src:w3c-transitions] [src:w3c-animations]

User-preference media queries such as prefers-color-scheme and prefers-reduced-motion use the same @media block syntax as viewport breakpoints. Declare color-scheme: light dark on :root so native form inputs, scrollbars, and selection highlights follow the active scheme. Inside @media (prefers-color-scheme: dark), redefine the semantic custom properties on :root using foreground and background pairs that meet WCAG 2.2's 4.5:1 minimum contrast ratio for normal text. Style :focus-visible with a 2px solid outline and 2px outline-offset using a focus token chosen for both light and dark surfaces. [src:w3c-mediaqueries] [src:w3c-wcag-22]

For motion, animate transform (translate, scale, rotate) and opacity rather than layout properties such as width, top, or margin; browsers can update transform and opacity on the compositor thread without recalculating layout geometry. Use transition for two-state changes such as hover, use @keyframes with animation for multi-step sequences such as a loading pulse, and override transitions and animations inside @media (prefers-reduced-motion: reduce) to stop movement when the operating system requests reduced motion. [src:w3c-transforms] [src:w3c-transitions] [src:w3c-animations]

## Picture

```quarry-visual
caption: Honor user dark-mode and reduced-motion preferences directly in CSS. [src:w3c-mediaqueries]
alt: Left-to-right flowchart from User prefs branching to Dark mode? (Yes -> Swap tokens) and Reduce? (Yes -> Skip motion).
text: 'Both prefers-color-scheme: dark and prefers-reduced-motion: reduce are @media queries that test preferences exposed by the browser (from operating system or browser settings) without requiring JavaScript. [src:w3c-mediaqueries]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        P[User prefs] --> D{Dark mode?}
        P --> M{Reduce?}
        D -->|Yes| T[Swap tokens]
        M -->|Yes| S[Skip motion]
    title: Theme and reduced-motion queries
  alt: Flowchart from User prefs to Dark mode decision (Yes to Swap tokens) and Reduce decision (Yes to Skip motion).
```

![Flowchart from User prefs to Dark mode decision (Yes to Swap tokens) and Reduce decision (Yes to Skip motion).](./assets/diagrams/dark-mode-transforms-transitions-and-keyframes-picture-1.svg)

## Why it works

Animating layout properties such as left or height forces the browser to recalculate layout geometry and repaint on every frame. Removing :focus-visible outlines hides the keyboard focus indicator that WCAG 2.2 requires for keyboard navigation, and running transitions or keyframe loops unconditionally ignores the operating system's prefers-reduced-motion setting. Defining dark-mode tokens, :focus-visible outlines, transform and opacity animations, and prefers-reduced-motion overrides in the base stylesheet handles each of those states in CSS. [src:w3c-mediaqueries] [src:w3c-transforms] [src:w3c-wcag-22]

## The rule

Set color-scheme: light dark and override semantic tokens in prefers-color-scheme: dark, style visible :focus-visible outlines, animate transform and opacity via transition or @keyframes, and set transitions and animations to none under prefers-reduced-motion: reduce. [src:w3c-mediaqueries] [src:w3c-transforms] [src:w3c-transitions] [src:w3c-animations] [src:w3c-wcag-22]

## How to do it

1. Set color-scheme: light dark on :root and redefine --surface, --ink, --accent, and --focus inside @media (prefers-color-scheme: dark). [src:w3c-mediaqueries]
2. Style :focus-visible on links, buttons, and inputs with outline: 2px solid var(--focus); outline-offset: 2px; and never write outline: none without a visible replacement. [src:w3c-wcag-22]
3. Transition transform and opacity explicitly (such as transition: transform 150ms ease, opacity 150ms ease;) rather than transition: all. [src:w3c-transforms] [src:w3c-transitions]
4. Override transitions, hover transforms, and @keyframes animations inside @media (prefers-reduced-motion: reduce) so those rules evaluate to none when the operating system requests reduced motion. [src:w3c-mediaqueries] [src:w3c-animations]

## Worked example

```quarry-example
- id: html-and-css/responsive-design-and-polish/dark-mode-transforms-transitions-and-keyframes/theme-focus-motion
  title: Dark mode tokens, focus-visible ring, transition, keyframes, and reduced motion
  code: |-
    <style>
      :root {
        color-scheme: light dark;
        --surface: #faf8f6;
        --ink: #14171c;
        --accent: #164b35;
        --focus: #164b35;
      }
      @media (prefers-color-scheme: dark) {
        :root {
          --surface: #101210;
          --ink: #f4f6f4;
          --accent: #a8d3b8;
          --focus: #a8d3b8;
        }
      }
      .action-btn {
        background: var(--accent);
        color: var(--surface);
        border: 0;
        padding: 0.75rem 1.25rem;
        border-radius: 8px;
        transition: transform 150ms ease;
      }
      .action-btn:hover { transform: translateY(-2px); }
      .action-btn:focus-visible {
        outline: 2px solid var(--focus);
        outline-offset: 2px;
      }
      @keyframes pulse {
        0%, 100% { opacity: 1; }
        50% { opacity: 0.55; }
      }
      .live-dot { animation: pulse 2s ease-in-out infinite; }
      @media (prefers-reduced-motion: reduce) {
        .action-btn { transition: none; }
        .action-btn:hover { transform: none; }
        .live-dot { animation: none; }
      }
    </style>

    <button class="action-btn" type="button">
      <span class="live-dot">Live</span> tide updates
    </button>
  stdin: ""
  output: |-
    Light mode: #164b35 button with #faf8f6 text (contrast 9.5:1); 2px solid focus outline with 2px offset on Tab
    Dark mode: #a8d3b8 button with #101210 text (contrast 11.4:1); native controls switch to dark scheme
    Reduced motion: hover transform, transition, and pulse animation are set to none while colors and focus outlines remain [src:w3c-mediaqueries] [src:w3c-wcag-22]
  text: 'The stylesheet redefines four custom properties in dark mode, animates transform and opacity, draws a :focus-visible outline with a 2px offset, and sets transition, transform, and animation to none under prefers-reduced-motion: reduce. [src:w3c-mediaqueries] [src:w3c-transforms] [src:w3c-transitions] [src:w3c-animations]'
```

## Trace

```quarry-trace
caption: Trace computed styles under four combinations of user preference and interaction. [src:w3c-mediaqueries] [src:w3c-transitions]
columns:
- State / OS preference
- Matching rule
- Computed visual result
rows:
- cells:
  - OS prefers light
  - :root defaults
  - 'Surface #faf8f6, ink #14171c, accent #164b35'
  text: Light theme tokens apply by default. [src:w3c-mediaqueries]
- cells:
  - OS prefers dark
  - '@media (prefers-color-scheme: dark)'
  - 'Surface #101210, ink #f4f6f4, accent #a8d3b8'
  text: 'Components inherit the dark-mode custom properties (#101210 surface, #f4f6f4 ink at 17.3:1, #a8d3b8 accent with #101210 text at 11.4:1). [src:w3c-mediaqueries] [src:w3c-wcag-22]'
- cells:
  - Keyboard Tab onto button
  - ".action-btn:focus-visible"
  - "2px solid outline offset 2px outside border"
  text: Tab focus shows the 2px outline at a 2px offset; whether the outline also appears after a pointer click depends on the browser's :focus-visible heuristics and user preferences. [src:w3c-wcag-22]
- cells:
  - OS prefers reduced motion
  - '@media (prefers-reduced-motion: reduce)'
  - 'transition: none; transform: none; animation: none'
  text: 'Sets transition, hover transform, and keyframe animation to none when prefers-reduced-motion: reduce matches. [src:w3c-mediaqueries] [src:w3c-animations]'
```

## The trap

Writing transition: all 300ms animates every changed property, including switching dark mode tokens, resizing columns, or applying a focus ring, and includes layout properties that trigger reflow. List exact properties such as transition: transform 150ms ease, opacity 150ms ease; and do not write :focus { outline: none; } without a visible focus indicator. [src:w3c-transitions] [src:w3c-wcag-22]

## Quick checks

```quarry-quick
- id: html-and-css/responsive-design-and-polish/dark-mode-transforms-transitions-and-keyframes/qc-compositor-props
  q: 'Why should hover lift effects animate transform: translateY(-2px) instead of animating top or margin-top?'
  a: translateY() moves the element visually without changing its layout position and can run on the compositor, whereas animating top or margin-top can require layout work on each frame.
  why: CSS transforms modify the visual coordinate space without changing layout geometry, allowing the browser to run the animation on the compositor (the browser decides whether to composite it), whereas changing top or margin-top can require per-frame layout work.
  cite: w3c-transforms
- id: html-and-css/responsive-design-and-polish/dark-mode-transforms-transitions-and-keyframes/qc-reduced-motion
  q: Which CSS media feature detects that a visitor has enabled Reduce Motion in their operating system settings?
  a: '@media (prefers-reduced-motion: reduce)'
  why: 'Media Queries Level 5 defines prefers-reduced-motion: reduce to match when the operating system requests reduced motion, where a stylesheet disables or shortens transitions and @keyframes animations.'
  cite: w3c-mediaqueries
```
