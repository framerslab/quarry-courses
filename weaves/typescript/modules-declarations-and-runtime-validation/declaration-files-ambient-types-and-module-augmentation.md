---
id: d7b2ef06-0961-545c-889d-1e8485cde668
slug: declaration-files-ambient-types-and-module-augmentation
title: Declaration files, ambient types, and module augmentation
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: typescript/modules-declarations-and-runtime-validation/declaration-files-ambient-types-and-module-augmentation
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ts-dts-intro
    publisher: Microsoft
    title: 'TypeScript Documentation: Declaration Files - Introduction'
    url: https://www.typescriptlang.org/docs/handbook/declaration-files/introduction.html
    accessed: "2026-12-10"
  - id: ts-dts-consume
    publisher: Microsoft
    title: 'TypeScript Documentation: Declaration Files - Consumption'
    url: https://www.typescriptlang.org/docs/handbook/declaration-files/consumption.html
    accessed: "2026-12-10"
  - id: ts-decl-merging
    publisher: Microsoft
    title: 'TypeScript Handbook: Declaration Merging'
    url: https://www.typescriptlang.org/docs/handbook/declaration-merging.html
    accessed: "2026-12-10"
---

# Declaration files, ambient types, and module augmentation

## In plain words

A declaration file (`.d.ts`) describes the types of compiled JavaScript modules or runtime globals without containing executable code. Libraries written in TypeScript generate `.d.ts` files automatically when `"declaration": true` is enabled, while untyped JavaScript libraries commonly get community-maintained definitions from DefinitelyTyped under the `@types/*` npm scope (such as `@types/node` or `@types/lodash`), which TypeScript discovers automatically inside `node_modules/@types`. [src:ts-dts-intro] [src:ts-dts-consume]

Inside a `.d.ts` file, the `declare` keyword introduces ambient types for bindings that already exist at runtime. When you import an untyped JavaScript library or a non-JavaScript bundler asset such as CSS or SVG, an ambient module declaration (`declare module "legacy-slug" { export function slugify(s: string): string; }` or wildcard `declare module "*.svg" { ... }`) tells the compiler what exports the import provides. [src:ts-dts-intro]

When middleware or a plugin adds new properties to an existing library's types, extend those types through module augmentation rather than editing files inside `node_modules`. Include at least one top-level `import` or `export` in the `.d.ts` file so TypeScript treats it as a module, then write `declare module "target-pkg" { ... }` so TypeScript merges your added interface members with the library's original declarations. [src:ts-decl-merging]

## Picture

```quarry-visual
caption: An exact-name ambient module declaration can take precedence over package resolution; otherwise disk resolution checks for a module (TypeScript module, bundled .d.ts, @types package, or in-program JS module). A resolved TypeScript script that is not a module reports TS2306 for a named import; when resolution yields no source file for the checker to inspect, a matching wildcard ambient module declaration can supply types; an out-of-program JS file without declarations may report TS7016 under noImplicitAny; if neither disk resolution nor ambient lookup succeeds, TypeScript reports an unresolved module, while module augmentations merge additional members onto existing interfaces. [src:ts-dts-intro] [src:ts-dts-consume] [src:ts-decl-merging]
alt: 'Flowchart showing declaration and module lookup for an imported module: an exact-name ambient declare module declaration in scope can take precedence over package resolution; otherwise TypeScript resolves the module on disk. If it finds a TypeScript module, bundled .d.ts, @types/<pkg>, or an in-program JavaScript module, that supplies base module types. If it resolves a TypeScript script that is not a module, a named import reports TS2306. If resolution yields no source file for the checker to inspect, TypeScript checks for a matching wildcard ambient module declaration; if none matches and only an out-of-program JavaScript file resolved, TypeScript may report TS7016 under noImplicitAny; otherwise TypeScript reports an unresolved module. Module augmentations merge additional members onto existing base module interfaces.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        Imp[import from pkg] --> AmbMatch{Exact-name ambient declare module?}
        AmbMatch -->|Yes| Base[Base module types]
        AmbMatch -->|No| Disk[Resolve module on disk]
        Disk --> Mod{TS module, .d.ts, @types/pkg, or in-program JS module?}
        Mod -->|Yes| Base
        Mod -->|No| Script{Resolved TS script not a module?}
        Script -->|Yes| NotMod((Not a module TS2306))
        Script -->|No| Wild{No source file found; matching wildcard ambient module?}
        Wild -->|Yes| Base
        Wild -->|No| ExtJS{Resolved JS file outside program?}
        ExtJS -->|Yes| NoDecl((Missing declarations TS7016 under noImplicitAny))
        ExtJS -->|No| Unres((Unresolved module))
        Aug[Module augmentation .d.ts] -->|Interface merging| Base
    title: Declaration lookup and module augmentation
  alt: Decision flowchart showing exact-name ambient module lookup, disk resolution for TypeScript modules, bundled .d.ts files, @types packages, or in-program JS modules, TS2306 when a resolved TypeScript script is not a module, wildcard ambient module fallback when resolution yields no source file for the checker, TS7016 under noImplicitAny for an out-of-program JS file without declarations, unresolved module error when both fail, and module augmentation merging members into base module interfaces.
```

![Decision flowchart showing exact-name ambient module lookup, disk resolution for TypeScript modules, bundled .d.ts files, @types packages, or in-program JS modules, TS2306 when a resolved TypeScript script is not a module, wildcard ambient module fallback when resolution yields no source file for the checker, TS7016 under noImplicitAny for an out-of-program JS file without declarations, unresolved module error when both fail, and module augmentation merging members into base module interfaces.](./assets/diagrams/declaration-files-ambient-types-and-module-augmentation-picture-1.svg)

## Why it works

Declaration files supply static type signatures for JavaScript packages, bundler assets, and framework plugins so the compiler checks calls against them without modifying third-party source files. [src:ts-dts-intro] [src:ts-dts-consume]

## The rule

Install `@types/<pkg>` when a suitable package exists and the library lacks usable types, write minimal local ambient `declare module` shims for untyped libraries or assets, and make any declaration file used for module augmentation a module (for example with a top-level `import` or `export {}`). [src:ts-dts-consume] [src:ts-decl-merging]

## How to do it

1. Check whether the dependency already bundles `.d.ts` files (via `types` in its `package.json`) before installing `@types/<pkg>`. [src:ts-dts-consume]
2. If no usable bundled types exist and a matching package is published on DefinitelyTyped, install `@types/<pkg>` as a dev dependency. [src:ts-dts-consume]
3. For an untyped internal library or asset extension (such as `*.css`), add a `.d.ts` file included by `tsconfig.json` with a `declare module` block. [src:ts-dts-intro]
4. To add custom fields to an existing library interface, create a `.d.ts` file that is a module (for example with `export {};` or a top-level `import`) followed by `declare module "<pkg>"` containing the interface additions. [src:ts-decl-merging]

## Worked example

```quarry-example
- id: typescript/modules-declarations-and-runtime-validation/declaration-files-ambient-types-and-module-augmentation/interface-merging-augmentation
  title: Extend a request context shape through interface declaration merging
  code: |
    interface RequestContext {
      path: string;
    }

    // Declaration merging extends RequestContext with extra fields,
    // the same mechanism used inside `declare module "..."` augmentations.
    interface RequestContext {
      requestId?: string;
      role?: "guest" | "admin";
    }

    function attachAudit(ctx: RequestContext, id: string): RequestContext {
      return { ...ctx, requestId: id, role: ctx.role ?? "guest" };
    }

    const base: RequestContext = { path: "/orders" };
    const audited = attachAudit(base, "req-42");
    console.log(`${audited.path} ${audited.requestId} ${audited.role}`);
  stdin: ""
  output: |
    /orders req-42 guest
  text: 'Both `interface RequestContext` blocks merge into one combined type containing `path`, `requestId`, and `role`. In a multi-file project, placing the second declaration inside `export {}; declare module "some-http-lib" { interface RequestContext { requestId?: string; } }` merges the new property directly into the third-party library''s exported interface without modifying `node_modules`. [src:ts-decl-merging]'
```

## Trace

```quarry-trace
caption: Compare the four declaration-file patterns and when to use each
columns:
- Situation
- Pattern
- Compiler effect
rows:
- cells:
  - TS library publishing to npm
  - '"declaration": true in tsconfig.json'
  - Emits matching .d.ts files beside .js output
  text: Emits .d.ts files alongside .js output so TypeScript consumers load declarations directly from the package. [src:ts-dts-intro]
- cells:
  - Popular untyped JS package
  - Install @types/<pkg> from DefinitelyTyped
  - Auto-loaded from node_modules/@types
  text: Provides maintained types without hand-writing shims. [src:ts-dts-consume]
- cells:
  - Bundler asset import ("./icon.svg")
  - Ambient wildcard declare module "*.svg"
  - Types every matching asset import across the project
  text: No top-level import/export needed for a global ambient declaration. [src:ts-dts-intro]
- cells:
  - Middleware adds field to library type
  - Top-level import/export + declare module "lib"
  - Merges new fields into existing exported interfaces
  text: Augments rather than replacing the module's original declarations. [src:ts-decl-merging]
```

## The trap

Writing `declare module "some-lib" { ... }` in a `.d.ts` file without a top-level `import` or `export` turns the file into a global ambient script: instead of augmenting `some-lib`, TypeScript treats your block as a brand-new ambient declaration that shadows and wipes out all of the library's real exports. Adding `import "some-lib";` or `export {};` at the top fixes it so declarations merge. [src:ts-decl-merging]

## Quick checks

```quarry-quick
- id: typescript/modules-declarations-and-runtime-validation/declaration-files-ambient-types-and-module-augmentation/qc-augmentation-import
  q: What happens if a `.d.ts` file meant to augment `"fast-http"` contains `declare module "fast-http" { ... }` with no top-level `import` or `export`?
  a: TypeScript treats it as an ambient module declaration that replaces the library's types instead of merging into them.
  why: A file is only treated as a module augmentation when it contains at least one top-level import or export statement.
  cite: ts-decl-merging
- id: typescript/modules-declarations-and-runtime-validation/declaration-files-ambient-types-and-module-augmentation/qc-definitely-typed
  q: Where do community-maintained `.d.ts` definitions for untyped npm packages live, and under what npm scope are they installed?
  a: They live in DefinitelyTyped and are installed under the @types/ scope (for example @types/lodash).
  why: TypeScript automatically discovers installed packages under node_modules/@types.
  cite: ts-dts-consume
```
