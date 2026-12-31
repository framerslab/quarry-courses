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
    publisher: World Wide Web Consortium (W3C)
    title: Web Content Accessibility Guidelines (WCAG) 2.2
    url: https://www.w3.org/TR/WCAG22/#contrast-minimum
    accessed: "2026-12-25"
    license: W3C Document License
    section: Success Criterion 1.4.3 Contrast (Minimum)
  - id: w3c-color-adjust
    publisher: World Wide Web Consortium (W3C)
    title: CSS Color Adjustment Module Level 1
    url: https://www.w3.org/TR/css-color-adjust-1/#color-scheme-prop
    accessed: "2026-12-25"
    license: W3C Software and Document License
    section: 'Opting Into a Preferred Color Scheme: the color-scheme property'
  - id: w3c-selectors
    publisher: World Wide Web Consortium (W3C)
    title: Selectors Level 4
    url: https://www.w3.org/TR/selectors-4/#the-focus-visible-pseudo
    accessed: "2026-12-23"
    license: W3C Software and Document License
    section: 'The Focus-Indicated Pseudo-class: :focus-visible'
  - id: webdev-theming
    publisher: Google
    title: 'Learn Responsive Design: Theming'
    url: https://web.dev/learn/design/theming
    accessed: "2026-12-25"
    license: CC BY 4.0
  - id: webdev-focus
    publisher: Google
    title: 'Learn CSS: Focus'
    url: https://web.dev/learn/css/focus
    accessed: "2026-12-25"
    license: CC BY 4.0
  - id: webdev-transitions
    publisher: Google
    title: 'Learn CSS: Transitions'
    url: https://web.dev/learn/css/transitions
    accessed: "2026-12-25"
    license: CC BY 4.0
  - id: webdev-animations-guide
    publisher: Google
    title: How to create high-performance CSS animations
    url: https://web.dev/articles/animations-guide
    accessed: "2026-12-25"
    license: CC BY 4.0
  - id: mdn-animation-performance
    publisher: Mozilla
    title: 'MDN Web Docs: Animation performance and frame rate'
    url: https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/Animation_performance_and_frame_rate
    accessed: "2026-12-25"
    license: CC BY-SA 2.5
  - id: wcag-f78
    publisher: W3C Web Accessibility Initiative (WAI)
    title: 'WCAG 2.2 Technique F78: Failure of Success Criteria 1.4.11, 2.4.7, and 2.4.13 due to styling element outlines and borders in a way that removes or renders non-visible the visual focus indicator'
    url: https://www.w3.org/WAI/WCAG22/Techniques/failures/F78
    accessed: "2026-12-25"
    license: W3C Software and Document License
---

# Dark mode, motion and keyframes

## In plain words

CSS media features expose operating system preferences for color scheme and reduced motion. [src:w3c-mediaqueries] Combine color-scheme and prefers-color-scheme with custom properties for dark mode, [src:webdev-theming] style :focus-visible outlines on interactive controls, [src:w3c-selectors] animate transform and opacity with transition or @keyframes, and turn off motion under prefers-reduced-motion: reduce. [src:webdev-transitions] [src:webdev-animations-guide]

User-preference media queries such as prefers-color-scheme and prefers-reduced-motion use the same @media block syntax as viewport breakpoints. [src:w3c-mediaqueries] Declare color-scheme: light dark on :root so native form inputs, scrollbars, and other browser-drawn parts follow the active scheme. [src:w3c-color-adjust] Inside @media (prefers-color-scheme: dark), redefine the semantic custom properties on :root using foreground and background pairs that meet WCAG 2.2's 4.5:1 minimum contrast ratio for normal text. [src:webdev-theming] [src:w3c-wcag-22] Style :focus-visible with a 2px solid outline and 2px outline-offset using a focus token chosen for both light and dark surfaces.

For motion, animate transform (translate, scale, rotate) and opacity rather than layout properties such as width, top, or margin; [src:webdev-transitions] [src:webdev-animations-guide] [src:mdn-animation-performance] browsers can update transform and opacity on the compositor thread without recalculating layout geometry. [src:w3c-transitions] Use transition for two-state changes such as hover, use @keyframes with animation for multi-step sequences such as a loading pulse, and override transitions and animations inside @media (prefers-reduced-motion: reduce) to stop movement when the operating system requests reduced motion. [src:webdev-transitions] [src:w3c-animations] [src:w3c-mediaqueries]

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

Animating layout properties such as left or height can make the browser recalculate layout geometry and repaint on each frame. [src:mdn-animation-performance] [src:webdev-transitions] Removing :focus-visible outlines hides the keyboard focus indicator that WCAG 2.2 requires for keyboard navigation, and running transitions or keyframe loops unconditionally ignores the operating system's prefers-reduced-motion setting. [src:wcag-f78] [src:w3c-mediaqueries]

## The rule

Set color-scheme: light dark and override semantic tokens in prefers-color-scheme: dark, [src:webdev-theming] style visible :focus-visible outlines, [src:w3c-selectors] animate transform and opacity via transition or @keyframes, and set transitions and animations to none under prefers-reduced-motion: reduce. [src:webdev-transitions] [src:webdev-animations-guide] [src:w3c-animations]

## How to do it

1. Set color-scheme: light dark on :root and redefine --surface, --ink, --accent, and --focus inside @media (prefers-color-scheme: dark). [src:w3c-color-adjust] [src:webdev-theming]
2. Style :focus-visible on links, buttons, and inputs with outline: 2px solid var(--focus); outline-offset: 2px; and never write outline: none without a visible replacement. [src:webdev-focus] [src:wcag-f78]
3. Transition transform and opacity explicitly (such as transition: transform 150ms ease, opacity 150ms ease;) rather than transition: all. [src:webdev-transitions]
4. Override transitions, hover transforms, and @keyframes animations inside @media (prefers-reduced-motion: reduce) so those rules evaluate to none when the operating system requests reduced motion. [src:w3c-mediaqueries] [src:webdev-transitions] [src:w3c-animations]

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
      .live-dot {
        display: inline-block;
        width: 0.5rem;
        height: 0.5rem;
        border-radius: 50%;
        background: currentColor;
        animation: pulse 2s ease-in-out infinite;
      }
      @media (prefers-reduced-motion: reduce) {
        .action-btn { transition: none; }
        .action-btn:hover { transform: none; }
        .live-dot { animation: none; }
      }
    </style>

    <button class="action-btn" type="button">
      <span class="live-dot" aria-hidden="true"></span> Live tide updates
    </button>
  stdin: ""
  output: |-
    Light mode: #164b35 button with #faf8f6 text (contrast 9.5:1); 2px solid focus outline with 2px offset on Tab
    Dark mode: #a8d3b8 button with #101210 text (contrast 11.4:1); native controls switch to dark scheme
    Reduced motion: hover transform, transition, and pulse animation are set to none while colors and focus outlines remain
  text: 'The stylesheet redefines four custom properties in dark mode, moves the button with transform and pulses a small decorative dot with opacity (so the text keeps its full contrast), draws a :focus-visible outline with a 2px offset, and sets transition, transform, and animation to none under prefers-reduced-motion: reduce.'
```

## Trace

```quarry-trace
caption: Trace computed styles under four combinations of user preference and interaction.
columns:
- State / OS preference
- Matching rule
- Computed visual result
rows:
- cells:
  - OS prefers light
  - :root defaults
  - 'Surface #faf8f6, ink #14171c, accent #164b35'
  text: Light theme tokens apply by default.
- cells:
  - OS prefers dark
  - '@media (prefers-color-scheme: dark)'
  - 'Surface #101210, ink #f4f6f4, accent #a8d3b8'
  text: 'Components inherit the dark-mode custom properties (#101210 surface, #f4f6f4 ink at 17.3:1, #a8d3b8 accent with #101210 text at 11.4:1).'
- cells:
  - Keyboard Tab onto button
  - ".action-btn:focus-visible"
  - "2px solid outline offset 2px outside border"
  text: Tab focus shows the 2px outline at a 2px offset; whether the outline also appears after a pointer click depends on the browser's :focus-visible heuristics and user preferences. [src:w3c-selectors]
- cells:
  - OS prefers reduced motion
  - '@media (prefers-reduced-motion: reduce)'
  - 'transition: none; transform: none; animation: none'
  text: 'Sets transition, hover transform, and keyframe animation to none when prefers-reduced-motion: reduce matches.'
```

## The trap

Writing transition: all 300ms applies to every property that can transition, so a theme switch, a resized box, or a new focus ring can animate too, including layout properties that trigger reflow. [src:webdev-transitions] [src:w3c-transitions] List exact properties such as transition: transform 150ms ease, opacity 150ms ease; and do not write :focus { outline: none; } without a visible focus indicator. [src:webdev-transitions] [src:wcag-f78]

## Quick checks

```quarry-quick
- id: html-and-css/responsive-design-and-polish/dark-mode-transforms-transitions-and-keyframes/qc-compositor-props
  q: 'Why should hover lift effects animate transform: translateY(-2px) instead of animating top or margin-top?'
  a: translateY() moves the element visually without changing its layout position and can run on the compositor, whereas animating top or margin-top can require layout work on each frame.
  why: The element's original space in the page stays as it was, so its neighbors need no new positions, and the browser can often run the movement on the compositor.
  cite: w3c-transforms
- id: html-and-css/responsive-design-and-polish/dark-mode-transforms-transitions-and-keyframes/qc-reduced-motion
  q: Which CSS media feature detects that a visitor has enabled Reduce Motion in their operating system settings?
  a: '@media (prefers-reduced-motion: reduce)'
  why: 'Media Queries Level 5 defines prefers-reduced-motion: reduce to match when the operating system requests reduced motion, where a stylesheet disables or shortens transitions and @keyframes animations.'
  cite: w3c-mediaqueries
```
