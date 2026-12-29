---
id: "97eb3401-0b7a-56ef-b7cc-fe430baeedd7"
slug: selectors-specificity-and-devtools
title: Selectors, cascade and DevTools
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: html-and-css/cascade-box-model-and-typography/selectors-specificity-and-devtools
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: w3c-selectors
    publisher: W3C
    title: 'Selectors Level 4: Calculating a selector''s specificity'
    url: https://www.w3.org/TR/selectors-4/
    accessed: "2026-12-09"
  - id: w3c-cascade
    publisher: W3C
    title: CSS Cascading and Inheritance Level 5
    url: https://www.w3.org/TR/css-cascade-5/
    accessed: "2026-12-09"
  - id: webdev-css
    publisher: Google Chrome Developers
    title: web.dev Learn CSS
    url: https://web.dev/learn/css
    accessed: "2026-12-09"
---

# Selectors, cascade and DevTools

## In plain words

CSS selectors target elements in the DOM by tag name, class, ID, attribute, or state, and the cascade resolves conflicts by origin and context, element-attached inline styles, @layer order, specificity, @scope proximity, and source order. Browser DevTools lists every matching rule, struck-through override, and computed style for the selected element. [src:w3c-selectors] [src:w3c-cascade]

CSS selectors match elements in the HTML document tree by tag name, class, id, attribute, or relationship. Combinators express structure: a space selects any descendant, > selects a direct child, and + selects the immediately following sibling. Pseudo-classes such as :hover, :focus-visible, and :nth-child(2n) match dynamic states or structural positions without extra markup. [src:w3c-selectors]

When two normal declarations set the same property on one element, the browser checks origin and encapsulation context first, then element-attached inline styles (style attributes), then @layer order (later declared layers and unlayered author styles beat earlier layers regardless of specificity), then selector specificity (a, b, c) for IDs, classes/attributes/pseudo-classes, and element types, then @scope proximity, and finally breaks remaining ties by last line in source order. DevTools distinguishes a syntax error (a dropped declaration with a warning icon) from a cascade override (a valid rule struck through by a higher-priority rule). [src:w3c-cascade] [src:webdev-css]

## Picture

```quarry-visual
caption: The browser resolves matching normal CSS declarations by origin and context, element-attached styles, @layer, specificity, @scope proximity, then source order. [src:w3c-cascade]
alt: 'Top-down flowchart showing cascade stages: Origin and context, Element-attached styles, @layer order, Specificity a,b,c, @scope proximity, and Source order, producing Cascaded value.'
text: Element-attached inline styles beat stylesheet rules of the same origin and importance; inside stylesheets, specificity breaks ties within the same cascade layer, and @scope proximity breaks ties before source order to select the cascaded value before computed-value processing. [src:w3c-cascade]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        O1[Origin + context] --> E[Element-attached styles]
        E --> L[@layer order]
        L --> S[Specificity a,b,c]
        S --> P[@scope proximity]
        P --> O2[Source order]
        O2 --> C[Cascaded value]
    title: CSS cascade resolution order
  alt: Flowchart from Origin plus context to Element-attached styles, @layer order, Specificity a,b,c, @scope proximity, Source order, and Cascaded value.
```

![Flowchart from Origin plus context to Element-attached styles, @layer order, Specificity a,b,c, @scope proximity, Source order, and Cascaded value.](./assets/diagrams/selectors-specificity-and-devtools-picture-1.svg)

## Why it works

Large stylesheets have overlapping rules: a base reset, component classes, and state modifiers often match the same button. The cascade algorithm determines which declaration wins, and the Styles and Computed panes in DevTools display both the winning declaration and every overridden rule. [src:w3c-cascade] [src:webdev-css]

## The rule

Compare conflicting normal declarations by origin and context, then element-attached styles, then @layer order, then specificity tuple (IDs, classes/attributes/pseudo-classes, types), then @scope proximity, and finally source order; keep selectors low-specificity using classes and @layer instead of inline styles, IDs, or !important. [src:w3c-selectors] [src:w3c-cascade]

## How to do it

1. Declare cascade layers in priority order at the top of your stylesheet, such as @layer base, components, utilities;. [src:w3c-cascade]
2. Prefer single class selectors like .btn and state pseudo-classes like .btn:focus-visible over deeply nested or ID selectors. [src:w3c-selectors]
3. Compute specificity as (a, b, c): count ID selectors in a, classes/attributes/pseudo-classes in b, and element types/pseudo-elements in c; universal * and :where() add (0, 0, 0). [src:w3c-selectors]
4. Open browser DevTools Elements/Inspector, check the Styles pane for struck-through overrides or invalid syntax icons, and confirm the winning value in the Computed pane. [src:webdev-css]

## Worked example

```quarry-example
- id: html-and-css/cascade-box-model-and-typography/selectors-specificity-and-devtools/cascade-layers-specificity
  title: Cascade layers and specificity resolution on one button
  code: |-
    <style>
      @layer base, components;

      @layer base {
        #save-btn { background: #444444; }
      }

      @layer components {
        .btn { background: #164b35; color: #ffffff; }
        .btn[data-tone="alert"] { background: #8c2f1b; }
      }
    </style>

    <button id="save-btn" class="btn" data-tone="alert" type="button">
      Delete draft
    </button>
  stdin: ""
  output: |-
    Computed background: #8c2f1b (from @layer components: .btn[data-tone="alert"], specificity 0,2,0)
    Overridden: #save-btn (1,0,0 in earlier @layer base) and .btn (0,1,0 in @layer components)
  text: 'Even though #save-btn has specificity (1, 0, 0), it sits inside the earlier @layer base, so @layer components wins; inside components, .btn[data-tone="alert"] (0, 2, 0) beats .btn (0, 1, 0). [src:w3c-selectors] [src:w3c-cascade]'
```

## Trace

```quarry-trace
caption: Trace three competing background rules on the Delete draft button. [src:w3c-cascade]
columns:
- Selector
- Layer
- Specificity
- Result
rows:
- cells:
  - '#save-btn'
  - base (1st)
  - (1, 0, 0)
  - Loses on layer order
  text: Layer order runs before specificity for normal declarations. [src:w3c-cascade]
- cells:
  - ".btn"
  - components (2nd)
  - (0, 1, 0)
  - Loses on specificity
  text: In the same layer, one class loses to class plus attribute. [src:w3c-selectors]
- cells:
  - ".btn[data-tone=\"alert\"]"
  - components (2nd)
  - (0, 2, 0)
  - Wins (#8c2f1b)
  text: Highest specificity inside the highest-priority layer. [src:w3c-cascade]
```

## The trap

Specificity columns never carry over like base-10 arithmetic: eleven classes (0, 11, 0) still lose to one ID (1, 0, 0) within the same layer. Also watch out for :is() versus :where(): :is() takes the highest specificity of its arguments, whereas :where() always contributes (0, 0, 0). [src:w3c-selectors]

## Quick checks

```quarry-quick
- id: html-and-css/cascade-box-model-and-typography/selectors-specificity-and-devtools/qc-specificity-tuple
  q: 'In the same cascade layer, which selector has higher specificity: nav ul li a (four types) or .nav-link (one class)?'
  a: ".nav-link wins because (0, 1, 0) beats (0, 0, 4)."
  why: Specificity compares column a first, then column b, then column c; any count in the class column outweighs any number of element types in column c.
  cite: w3c-selectors
- id: html-and-css/cascade-box-model-and-typography/selectors-specificity-and-devtools/qc-layer-precedence
  q: 'With @layer reset, theme;, a normal rule in @layer reset uses #hero while a normal rule in @layer theme uses .hero. Which wins?'
  a: The rule in @layer theme (.hero) wins.
  why: For normal (non-!important) declarations, cascade layer order takes precedence over selector specificity, and later layers beat earlier layers.
  cite: w3c-cascade
```
