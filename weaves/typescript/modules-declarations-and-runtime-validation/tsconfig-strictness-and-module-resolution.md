---
id: "484ed125-1a95-5a8a-ac18-6cc3aab478c4"
slug: tsconfig-strictness-and-module-resolution
title: TSConfig strictness and module resolution
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: typescript/modules-declarations-and-runtime-validation/tsconfig-strictness-and-module-resolution
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ts-tsconfig
    publisher: Microsoft
    title: TypeScript TSConfig Reference
    url: https://www.typescriptlang.org/tsconfig/
    accessed: "2026-12-10"
  - id: ts-modules-theory
    publisher: Microsoft
    title: 'TypeScript Handbook: Modules - Theory'
    url: https://www.typescriptlang.org/docs/handbook/modules/theory.html
    accessed: "2026-12-10"
  - id: ts-modules-ref
    publisher: Microsoft
    title: 'TypeScript Handbook: Modules - Reference'
    url: https://www.typescriptlang.org/docs/handbook/modules/reference.html
    accessed: "2026-12-10"
---

# TSConfig strictness and module resolution

## In plain words

A `tsconfig.json` file controls TypeScript's type-checking strictness, module resolution, and JavaScript emit (by default TypeScript can emit JavaScript despite type errors unless `noEmitOnError` is enabled). Enabling `"strict": true` turns on the core strictness family (`strictNullChecks`, `noImplicitAny`, `strictFunctionTypes`, `strictBindCallApply`, `strictPropertyInitialization`, `useUnknownInCatchVariables`, and `noImplicitThis`). Two additional strictness flags tighten indexed and optional checks: `noUncheckedIndexedAccess` adds `undefined` to every array index (`items[0]`) and index-signature lookup (`record[key]`), and `exactOptionalPropertyTypes` separates an omitted optional property from one explicitly assigned `undefined` (for example, `prefix?: string` allows omission and rejects `prefix: undefined` unless `undefined` is explicitly included in the property type). [src:ts-tsconfig]

The `module` and `moduleResolution` options tell the compiler how import paths map to files on disk and what module format to emit. Choose `"module": "nodenext"` with `"moduleResolution": "nodenext"` for Node.js packages so TypeScript enforces `package.json` `exports` rules and explicit `.js` extensions on relative imports (TypeScript leaves import specifiers unchanged on emit so Node.js ESM resolves the emitted `.js` file), or pair `"module": "esnext"` with `"moduleResolution": "bundler"` when a bundler such as Vite or esbuild resolves modules. [src:ts-modules-theory] [src:ts-modules-ref]

When importing a type-only export (such as an `interface` or `type` alias), write `import type { User } from "./user.js"` (or inline `import { loadUser, type User } from "./user.js"`). Enabling `"verbatimModuleSyntax": true` (when the source module syntax matches the target runtime or bundler, because the flag stops TypeScript from rewriting ES imports to CommonJS `require` calls) preserves non-`type` imports verbatim in emitted JavaScript, erases imports marked with `type`, and requires the `type` modifier on imports of type-only exports. [src:ts-tsconfig] [src:ts-modules-ref]

## Picture

```quarry-visual
caption: tsconfig.json configures module resolution, strict type checks (which use resolved modules), and JavaScript emit (erasing type-only imports; by default TypeScript can emit JavaScript despite type errors, while noEmitOnError blocks emit when type diagnostics report errors). [src:ts-tsconfig] [src:ts-modules-theory]
alt: Flowchart showing tsconfig.json configuring module resolution (nodenext or bundler), strict type checks (strict, noUncheckedIndexedAccess, exactOptionalPropertyTypes), the noEmitOnError check, and JavaScript emit. Resolved modules feed into strict type checks, which produce type diagnostics. When type errors occur and noEmitOnError is enabled, the path stops at Emit blocked before JavaScript emit; otherwise the pipeline proceeds to JavaScript emit, which erases import type specifiers and can emit JavaScript despite type errors (whether that emitted JavaScript runs successfully depends on its runtime behavior).
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        Cfg[tsconfig.json] -->|configures| Mod[Module resolution]
        Cfg -->|configures| Check[Strict type checks]
        Cfg -->|configures| Gate{Errors and noEmitOnError?}
        Cfg -->|configures| Emit[JS emit pipeline]
        Mod --> Res[nodenext or bundler]
        Res --> Check
        Check --> Diag[Type diagnostics]
        Diag --> Gate
        Gate -->|Yes| Stop[Emit blocked]
        Gate -->|No| Emit
        Emit --> Erase[Erase import type and emit JS]
    title: TSConfig strictness and module pipeline
  alt: Flowchart showing tsconfig.json configuring module resolution (nodenext or bundler), strict type checks (using resolved modules to produce type diagnostics), a decision checking whether type errors occurred with noEmitOnError enabled (stopping at Emit blocked when yes), and JavaScript emit (erasing import type and emitting JS when no; TypeScript can emit JavaScript despite type errors, and whether that JavaScript runs successfully depends on its runtime behavior).
```

![Flowchart showing tsconfig.json configuring module resolution (nodenext or bundler), strict type checks (using resolved modules to produce type diagnostics), a decision checking whether type errors occurred with noEmitOnError enabled (stopping at Emit blocked when yes), and JavaScript emit (erasing import type and emitting JS when no; TypeScript can emit JavaScript despite type errors, and whether that JavaScript runs successfully depends on its runtime behavior).](./assets/diagrams/tsconfig-strictness-and-module-resolution-picture-1.svg)

## Why it works

Enabling `strict` alongside `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes` makes the compiler report unguarded indexed reads and explicit `undefined` assignments to optional properties, while matching `moduleResolution` to the runtime or bundler makes compiler path resolution follow the same rules as the loader. [src:ts-tsconfig] [src:ts-modules-theory]

## The rule

Start TypeScript projects with `"strict": true`, add `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes`, match `moduleResolution` to your execution environment (`nodenext` for Node.js, `bundler` for bundlers), enable `verbatimModuleSyntax` when your source module syntax matches your runtime or bundler setup (it keeps ES imports from being rewritten to CommonJS `require` calls), and mark type-only imports with `import type`. [src:ts-tsconfig] [src:ts-modules-ref]

## How to do it

1. Set `"strict": true`, `"noUncheckedIndexedAccess": true`, and `"exactOptionalPropertyTypes": true` in `tsconfig.json` `compilerOptions`. [src:ts-tsconfig]
2. Pick `"module": "nodenext"` and `"moduleResolution": "nodenext"` for Node.js code, or `"module": "esnext"` and `"moduleResolution": "bundler"` for bundled apps. [src:ts-modules-theory] [src:ts-modules-ref]
3. Enable `"verbatimModuleSyntax": true` when source module syntax matches your runtime or bundler, and mark imports of type-only exports with `import type` or inline `type` specifiers. [src:ts-tsconfig] [src:ts-modules-ref]
4. Handle `undefined` on indexed array or dictionary reads (with narrowing, optional chaining, or a default value) and omit optional keys rather than assigning explicit `undefined`. [src:ts-tsconfig]

## Worked example

```quarry-example
- id: typescript/modules-declarations-and-runtime-validation/tsconfig-strictness-and-module-resolution/strict-index-and-optional-merge
  title: Guard indexed reads and preserve exact optional properties
  code: |
    interface CacheConfig {
      ttlMs: number;
      prefix?: string;
    }

    function firstTag(tags: readonly string[]): string {
      const first: string | undefined = tags[0];
      return first !== undefined ? first.toUpperCase() : "NONE";
    }

    function mergeConfig(base: CacheConfig, patch: Partial<CacheConfig>): CacheConfig {
      const next: CacheConfig = { ...base };
      if (patch.ttlMs !== undefined) next.ttlMs = patch.ttlMs;
      if (patch.prefix !== undefined) next.prefix = patch.prefix;
      return next;
    }

    const defaults: CacheConfig = { ttlMs: 3000, prefix: "app" };
    const merged = mergeConfig(defaults, { ttlMs: 5000 });
    console.log(firstTag(["ts", "esm"]), firstTag([]));
    console.log(`${merged.ttlMs}:${merged.prefix ?? "unset"}`);
  stdin: ""
  output: |
    TS NONE
    5000:app
  text: '`firstTag` treats `tags[0]` as `string | undefined`, matching `noUncheckedIndexedAccess`, so reading from an empty array returns `"NONE"` instead of crashing on `undefined.toUpperCase()`. `mergeConfig` copies only defined patch fields so an omitted `prefix` never overwrites `"app"` with `undefined`, matching `exactOptionalPropertyTypes`. [src:ts-tsconfig]'
```

## Trace

```quarry-trace
caption: Trace how strict TSConfig flags type-check indexed access and optional properties
columns:
- Expression
- Flag involved
- Inferred or checked result
rows:
- cells:
  - tags[0] on readonly string[]
  - noUncheckedIndexedAccess
  - string | undefined (direct .toUpperCase() requires handling undefined)
  text: With noUncheckedIndexedAccess, tags[0] has type string | undefined, so a direct .toUpperCase() call requires narrowing or another way to handle undefined, such as optional chaining or a default value. [src:ts-tsconfig]
- cells:
  - 'mergeConfig(defaults, { ttlMs: 5000 })'
  - exactOptionalPropertyTypes
  - Compiles because prefix is omitted; defaults.prefix ("app") is unchanged
  text: 'exactOptionalPropertyTypes checks assignments at compile time, allowing an omitted prefix while rejecting explicit prefix: undefined. In a spread-based merge, an omitted prefix leaves defaults.prefix unchanged, whereas a present property whose value is undefined overwrites the default (mergeConfig also checks !== undefined before copying). [src:ts-tsconfig]'
- cells:
  - 'const config: CacheConfig = { ttlMs: 5000, prefix: undefined }'
  - exactOptionalPropertyTypes
  - 'Compile error: undefined is not assignable to optional property prefix: string'
  text: 'With exactOptionalPropertyTypes enabled, a checked assignment rejects explicit undefined for prefix?: string, which allows omission rather than explicit undefined. [src:ts-tsconfig]'
- cells:
  - import type { CacheConfig } from "./config.js"
  - verbatimModuleSyntax
  - Erased completely from emitted JavaScript
  text: Erases this import type statement completely from emitted JavaScript. [src:ts-modules-ref]
```

## The trap

Assuming `"strict": true` enables `noUncheckedIndexedAccess` or `exactOptionalPropertyTypes` leaves both checks turned off because neither is part of the `strict` umbrella flag. Another frequent mistake under `"moduleResolution": "nodenext"` is omitting the `.js` extension in relative imports (`./user` instead of `./user.js`): TypeScript requires the emitted JavaScript extension so Node.js ESM can resolve the file. [src:ts-tsconfig] [src:ts-modules-ref]

## Quick checks

```quarry-quick
- id: typescript/modules-declarations-and-runtime-validation/tsconfig-strictness-and-module-resolution/qc-unchecked-index
  q: With `noUncheckedIndexedAccess` enabled, what type does TypeScript give `const first = items[0]` when `items` has type `string[]`?
  a: string | undefined
  why: Array indexing may read past the end of the array, so noUncheckedIndexedAccess adds undefined to every indexed lookup.
  cite: ts-tsconfig
- id: typescript/modules-declarations-and-runtime-validation/tsconfig-strictness-and-module-resolution/qc-import-type
  q: With `verbatimModuleSyntax` enabled, why must a type-only export such as `interface User` be imported with `import type { User }` or `import { type User }` from `"./user.js"`?
  a: Because verbatimModuleSyntax keeps unmarked imports in emitted JavaScript and erases only imports marked with type; importing a type-only export without type fails to compile (whereas a runtime export may use an ordinary import even when used only in annotations).
  why: Explicit type modifiers tell single-file transpilers which imports or specifiers to erase without cross-file type analysis, while leaving unmarked value imports in the emitted output.
  cite: ts-modules-ref
```
