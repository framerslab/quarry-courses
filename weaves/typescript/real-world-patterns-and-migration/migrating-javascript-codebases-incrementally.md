---
id: edcbf890-b4a6-5cc6-9b25-6f9afe33c868
slug: migrating-javascript-codebases-incrementally
title: Migrating JavaScript codebases incrementally
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: typescript/real-world-patterns-and-migration/migrating-javascript-codebases-incrementally
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ts-migrate
    publisher: Microsoft
    title: 'TypeScript Handbook: Migrating from JavaScript'
    url: https://www.typescriptlang.org/docs/handbook/migrating-from-javascript.html
    accessed: "2026-12-10"
  - id: ts-checkjs
    publisher: Microsoft
    title: 'TypeScript Handbook: Type Checking JavaScript Files'
    url: https://www.typescriptlang.org/docs/handbook/type-checking-javascript-files.html
    accessed: "2026-12-10"
  - id: ts-jsdoc
    publisher: Microsoft
    title: 'TypeScript Handbook: JSDoc Reference'
    url: https://www.typescriptlang.org/docs/handbook/jsdoc-supported-types.html
    accessed: "2026-12-10"
  - id: ts-tsconfig
    publisher: Microsoft
    title: TypeScript TSConfig Reference
    url: https://www.typescriptlang.org/tsconfig/
    accessed: "2026-12-10"
---

# Migrating JavaScript codebases incrementally

## In plain words

Moving an existing JavaScript codebase to TypeScript works in small, reversible steps rather than renaming every `.js` file to `.ts` in one pull request. Begin by adding a `tsconfig.json` with `"allowJs": true` paired with either `"noEmit": true` (to type-check without emitting compiled output) or a separate `outDir` (to redirect compiled output into its own directory without overwriting source `.js` files) so the TypeScript compiler reads existing `.js` modules alongside new `.ts` files. [src:ts-migrate] [src:ts-tsconfig]

Before changing any file extensions, you can type-check plain JavaScript files in place by placing `// @ts-check` at the top of a file or enabling `"checkJs": true` project-wide. TypeScript reads JSDoc annotations (`@typedef`, `@param`, `@returns`, `@type`, `@readonly`) directly from `.js` comments to report type mismatches in checked `.js` files without modifying JavaScript syntax; nullability mismatches are reported once `strictNullChecks` is enabled later in the strictness stage. [src:ts-checkjs] [src:ts-jsdoc] [src:ts-tsconfig]

Once `tsc` passes in CI, convert files leaf-first (starting with utility modules that have no internal dependencies and working upward toward entry points), renaming `.js` to `.ts` one module at a time. Ratchet compiler strictness in stages (`noImplicitAny` to report implicit `any` parameters, then `strictNullChecks` to report nullability mismatches, then full `"strict": true` for the remaining strict checks), replace temporary `any` bridges with `unknown` or explicit interfaces, and use `// @ts-expect-error` with a short note instead of `// @ts-ignore` so the compiler reports an error once the suppressed diagnostic is fixed and the directive can be removed. [src:ts-migrate] [src:ts-tsconfig]

## Picture

```quarry-visual
caption: Incremental migration adds TypeScript in four reversible stages from allowJs through JSDoc checking, leaf-first .ts conversion, and strict flag ratcheting. [src:ts-migrate] [src:ts-checkjs]
alt: 'Four-stage left-to-right flowchart: Stage 1 adds tsconfig with allowJs; Stage 2 adds // @ts-check and JSDoc types in .js files; Stage 3 renames leaf modules from .js to .ts; Stage 4 ratchets compiler flags from noImplicitAny through strictNullChecks to full strict mode.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        S1[1. tsconfig + allowJs] --> S2[2. ts-check + JSDoc]
        S2 --> S3[3. Leaf-first .js to .ts]
        S3 --> S4[4. Ratchet strict flags]
    title: Four-stage JavaScript to TypeScript migration
  alt: Four-step pipeline moving from tsconfig with allowJs to ts-check with JSDoc, then leaf-first .js to .ts file conversion, and finally ratcheting strict compiler flags.
```

![Four-step pipeline moving from tsconfig with allowJs to ts-check with JSDoc, then leaf-first .js to .ts file conversion, and finally ratcheting strict compiler flags.](./assets/diagrams/migrating-javascript-codebases-incrementally-picture-1.svg)

## Why it works

Incremental adoption introduces `tsconfig.json`, JSDoc checking, leaf-first `.ts` conversions, and strict compiler flags in small steps while `.js` and `.ts` modules coexist in the same program. [src:ts-migrate] [src:ts-checkjs]

## The rule

Enable `allowJs` first, use `// @ts-check` and JSDoc to check legacy `.js` modules, convert files leaf-first from `.js` to `.ts`, tighten `noImplicitAny` -> `strictNullChecks` -> `strict` in stages, and use `// @ts-expect-error` instead of `// @ts-ignore` for temporary suppressions. [src:ts-migrate] [src:ts-checkjs]

## How to do it

1. Add `tsconfig.json` with `"allowJs": true` and `"noEmit": true` and run `tsc` in CI before renaming any files. [src:ts-migrate] [src:ts-tsconfig]
2. Add `// @ts-check` and JSDoc tags (`@typedef`, `@param`, `@returns`) to `.js` files so TypeScript checks their types in place. [src:ts-checkjs] [src:ts-jsdoc]
3. Rename leaf utility modules from `.js` to `.ts` first so TypeScript callers that import them use their native type declarations. [src:ts-migrate]
4. Turn on strictness flags one milestone at a time (`noImplicitAny`, `strictNullChecks`, then `"strict": true`) and remove any temporary `// @ts-expect-error` directives once the underlying errors are fixed. [src:ts-tsconfig] [src:ts-migrate]

## Worked example

```quarry-example
- id: typescript/real-world-patterns-and-migration/migrating-javascript-codebases-incrementally/migrated-cart-utility
  title: Convert a leaf pricing utility from JSDoc JavaScript to strict TypeScript
  code: |
    // Previously a .js leaf module typed with JSDoc @typedef and @param;
    // now converted to strict TypeScript with explicit optional handling.
    export interface LineItem {
      sku: string;
      priceCents: number;
      qty?: number;
    }

    export function subtotalCents(items: readonly LineItem[]): number {
      let sum = 0;
      for (const item of items) {
        const qty = item.qty ?? 1;
        sum += item.priceCents * qty;
      }
      return sum;
    }

    const cart: LineItem[] = [
      { sku: "BOOK-1", priceCents: 1800, qty: 2 },
      { sku: "PEN-4", priceCents: 350 }
    ];
    console.log(`items=${cart.length} total=${subtotalCents(cart)}`);
  stdin: ""
  output: |
    items=2 total=3950
  text: Converting this leaf module first replaces implicit optional `item.qty` math (which produces `NaN` in plain JavaScript when `qty` is omitted) with explicit `item.qty ?? 1` checked under `strictNullChecks`. TypeScript callers (and JavaScript callers with `checkJs` or `// @ts-check` enabled) that import `subtotalCents` are checked against `LineItem`. [src:ts-migrate] [src:ts-jsdoc]
```

## Trace

```quarry-trace
caption: Trace the four migration milestones and what each milestone changes
columns:
- Stage
- Key setting or syntax
- What changes
rows:
- cells:
  - "1. Baseline"
  - '"allowJs": true, "noEmit": true'
  - tsc includes .js files alongside .ts files without emitting output files
  text: Running tsc with noEmit adds a compiler check without emitting files; the check passes only if the compiler reports no errors. [src:ts-migrate] [src:ts-tsconfig]
- cells:
  - "2. In-place checks"
  - // @ts-check + JSDoc @param/@typedef
  - Reports type mismatches in checked plain .js files without renaming extensions
  text: Reports type mismatches in checked plain .js files before changing extensions or bundlers; nullability mismatches are reported once strictNullChecks is enabled in Stage 4. [src:ts-checkjs] [src:ts-tsconfig]
- cells:
  - "3. Leaf-first rename"
  - Rename utilities .js -> .ts
  - Renamed helpers expose TypeScript types inferred from their code or supplied through explicit annotations
  text: Renaming a leaf module from .js to .ts enables TypeScript type syntax directly in that file; exported types come from inference or explicit annotations (renaming alone does not create interfaces, and TypeScript can already infer types and read JSDoc from .js files before the rename). [src:ts-migrate]
- cells:
  - "4. Strictness ratchet"
  - noImplicitAny -> strictNullChecks -> strict
  - Reports implicit any parameters (noImplicitAny), nullability mismatches (strictNullChecks), and remaining strict checks
  text: 'Enables each strictness check in a separate milestone commit: noImplicitAny reports implicit any parameters, strictNullChecks reports nullability mismatches, and full strict turns on the remaining strict family flags. [src:ts-tsconfig]'
```

## The trap

Using `// @ts-ignore` during migration silences errors permanently even after the underlying type mismatch is fixed, hiding future diagnostics on that line. Use `// @ts-expect-error` instead: as soon as the error disappears, TypeScript flags the unused directive so you remove it. Avoid flipping `"strict": true` across a large untyped codebase in a single commit, which encourages sprinkling `any` casts everywhere to make the build pass. [src:ts-migrate] [src:ts-tsconfig]

## Quick checks

```quarry-quick
- id: typescript/real-world-patterns-and-migration/migrating-javascript-codebases-incrementally/qc-allowjs-vs-checkjs
  q: 'What is the difference between `"allowJs": true` and `"checkJs": true` in `tsconfig.json`?'
  a: allowJs lets TypeScript include and import .js files in the project; checkJs turns on type checking inside those .js files.
  why: With allowJs alone, .js files can coexist with .ts files without reporting type errors until checkJs or // @ts-check is enabled.
  cite: ts-checkjs
- id: typescript/real-world-patterns-and-migration/migrating-javascript-codebases-incrementally/qc-ts-expect-error
  q: Why is `// @ts-expect-error` preferred over `// @ts-ignore` when suppressing a temporary migration error?
  a: '@ts-expect-error produces a compiler error once the suppressed line compiles without an error, flagging stale suppressions for removal.'
  why: '@ts-ignore silently remains in place forever even after the original issue is fixed.'
  cite: ts-tsconfig
```
