---
id: "28aba748-1e8d-5d87-a61e-85d2faa121a8"
slug: typed-async-promises-and-error-results
title: Typed async, Promises, and error results
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: typescript/real-world-patterns-and-migration/typed-async-promises-and-error-results
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ts-utility-types
    publisher: Microsoft
    title: 'TypeScript Handbook: Utility Types (Awaited)'
    url: https://www.typescriptlang.org/docs/handbook/utility-types.html
    accessed: "2026-12-10"
  - id: ts-everyday
    publisher: Microsoft
    title: 'TypeScript Handbook: Everyday Types'
    url: https://www.typescriptlang.org/docs/handbook/2/everyday-types.html
    accessed: "2026-12-10"
  - id: ts-tsconfig
    publisher: Microsoft
    title: TypeScript TSConfig Reference
    url: https://www.typescriptlang.org/tsconfig/
    accessed: "2026-12-10"
  - id: ts-narrowing
    publisher: Microsoft
    title: 'TypeScript Handbook: Narrowing'
    url: https://www.typescriptlang.org/docs/handbook/2/narrowing.html
    accessed: "2026-12-10"
---

# Typed async, Promises, and error results

## In plain words

Every `async` function returns a `Promise<T>`, where `T` is the resolved value type. To derive the unwrapped value type that `await` yields (even through nested promises or helper signatures), use the built-in utility type `Awaited<T>`, such as `type PortOutcome = Awaited<ReturnType<typeof loadPort>>`, instead of duplicating the inner type by hand. [src:ts-utility-types] [src:ts-everyday]

TypeScript's `Promise<T>` types only the fulfilled value and never the rejection reason, because any JavaScript code can throw arbitrary values such as strings or plain objects rather than `Error` instances. Under `"strict": true` (which enables `useUnknownInCatchVariables`), a `catch (err)` variable has type `unknown` rather than `any`, requiring narrowing such as `err instanceof Error` before reading `err.message`. [src:ts-tsconfig]

For expected domain failures such as invalid inputs, missing records, or quota limits, returning a discriminated union `type Result<T, E> = { ok: true; value: T } | { ok: false; error: E }` (or `Promise<Result<T, E>>` for async calls) encodes both outcomes in the type signature. Callers narrow on `if (res.ok)` to access `res.value` or `res.error`, leaving exceptions for unexpected bugs or unrecoverable faults. [src:ts-narrowing]

## Picture

```quarry-visual
caption: 'In an async function returning Promise<Result<T, E>>, await unwraps the promise at runtime and Awaited<Promise<Result<T, E>>> describes the resulting type, while unexpected throws enter catch (err: unknown). [src:ts-utility-types] [src:ts-narrowing]'
alt: 'Flowchart starting at async fn() returning Promise<Result<T, E>>: await unwraps the promise at runtime (with type Awaited<Promise<Result<T, E>>>) to a Result check where ok === true exposes value: T and ok === false exposes error: E; an unexpected throw enters catch (err: unknown) and narrows with instanceof Error.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        Fn[async fn -> Promise of Result] -->|await / Awaited| Res{res.ok?}
        Res -->|true| Val[res.value: T]
        Res -->|false| Err[res.error: E]
        Fn -.->|unexpected throw| Catch[catch err: unknown]
        Catch -->|instanceof Error| Msg[err.message]
    title: Typed async Result flow and unknown catch
  alt: 'Flowchart showing async function returning Promise of Result unwrapped by await at runtime (described by Awaited<Promise<Result<T, E>>>) into ok true (value: T) and ok false (error: E) branches, alongside a dashed unexpected-throw path entering catch (err: unknown) and narrowing with instanceof Error.'
```

![Flowchart showing async function returning Promise of Result unwrapped by await at runtime (described by Awaited<Promise<Result<T, E>>>) into ok true (value: T) and ok false (error: E) branches, alongside a dashed unexpected-throw path entering catch (err: unknown) and narrowing with instanceof Error.](./assets/diagrams/typed-async-promises-and-error-results-picture-1.svg)

## Why it works

Typing expected failures as a `Result<T, E>` discriminated union requires callers to narrow `result.ok` before accessing `value` or `error`, and typing `catch` variables as `unknown` causes the compiler to reject direct property reads like `err.message` until `err` is narrowed. [src:ts-tsconfig] [src:ts-narrowing]

## The rule

Use `Awaited<T>` to extract resolved promise types, narrow `catch (err)` from `unknown` with `err instanceof Error`, and return `Promise<Result<T, E>>` for expected failure cases that callers must handle explicitly. [src:ts-utility-types] [src:ts-tsconfig] [src:ts-narrowing]

## How to do it

1. Annotate public async functions with an explicit `Promise<...>` return type so returning `undefined` or an incompatible shape fails at the function boundary. [src:ts-everyday]
2. Derive unwrapped types with `Awaited<ReturnType<typeof fn>>` instead of re-declaring resolved shapes. [src:ts-utility-types]
3. Define `type Result<T, E> = { ok: true; value: T } | { ok: false; error: E }` for operations with expected domain errors, and branch with `if (result.ok)`. [src:ts-narrowing]
4. Inside `catch (err)`, narrow `err` with `err instanceof Error` before reading `err.name` or `err.message`, return `{ ok: false, error }` for expected boundary errors, and rethrow unexpected errors with `throw err`. [src:ts-tsconfig]

## Worked example

```quarry-example
- id: typescript/real-world-patterns-and-migration/typed-async-promises-and-error-results/async-result-and-awaited
  title: Return Promise<Result<T, E>>, unwrap with Awaited, and narrow unknown catch
  code: |
    type Result<T, E> =
      | { ok: true; value: T }
      | { ok: false; error: E };

    function fetchRawPort(source: string): Promise<string> {
      if (source === "offline") {
        const err = new Error("store offline");
        err.name = "StoreOfflineError";
        return Promise.reject(err);
      }
      return Promise.resolve(source);
    }

    async function loadPort(source: string): Promise<Result<number, string>> {
      try {
        const raw = await fetchRawPort(source);
        if (!/^\d+$/.test(raw)) {
          return { ok: false, error: "non-digit input" };
        }
        const port = Number(raw);
        if (port < 1 || port > 65535) {
          return { ok: false, error: "out of range" };
        }
        return { ok: true, value: port };
      } catch (err: unknown) {
        if (err instanceof Error && err.name === "StoreOfflineError") {
          return { ok: false, error: err.message };
        }
        throw err;
      }
    }

    type PortOutcome = Awaited<ReturnType<typeof loadPort>>;

    async function main(): Promise<void> {
      const outcomes: PortOutcome[] = await Promise.all([
        loadPort("8080"),
        loadPort("70000"),
        loadPort("offline")
      ]);
      for (const outcome of outcomes) {
        console.log(outcome.ok ? `PORT ${outcome.value}` : `ERR ${outcome.error}`);
      }
    }

    void main();
  stdin: ""
  output: |
    PORT 8080
    ERR out of range
    ERR store offline
  text: '`PortOutcome` uses `Awaited<ReturnType<typeof loadPort>>` to derive `Result<number, string>` directly from `loadPort`. All three inputs settle through `Promise.all`: `"8080"` returns `{ ok: true, value: 8080 }`, `"70000"` returns an expected domain failure `{ ok: false, error: "out of range" }`, and `"offline"` simulates an expected `StoreOfflineError` rejection from `fetchRawPort` that `loadPort` catches at the boundary, narrows from `err: unknown` with `err instanceof Error`, checks `err.name === "StoreOfflineError"`, and converts into `{ ok: false, error: "store offline" }`, while rethrowing any other thrown value with `throw err` so unexpected or unrecoverable faults propagate as exceptions. [src:ts-utility-types] [src:ts-tsconfig] [src:ts-narrowing]'
```

## Trace

```quarry-trace
caption: Trace each loadPort call through Promise resolution, catch narrowing, and Result branching
columns:
- Input
- Execution path
- Resolved Result<number, string>
rows:
- cells:
  - '"8080"'
  - fetchRawPort resolves "8080"; digit and range checks pass
  - '{ ok: true, value: 8080 }'
  text: Caller narrows outcome.ok to true and prints PORT 8080. [src:ts-narrowing]
- cells:
  - '"70000"'
  - fetchRawPort resolves "70000"; port exceeds 65535
  - '{ ok: false, error: "out of range" }'
  text: Expected validation failure returns a typed Result without throwing. [src:ts-narrowing]
- cells:
  - '"offline"'
  - 'fetchRawPort rejects with Error; catch narrows err: unknown'
  - '{ ok: false, error: "store offline" }'
  text: instanceof Error narrows err to Error before reading err.message from the unknown catch variable. [src:ts-tsconfig]
```

## The trap

Annotating `catch (err: Error)` is a compile error in TypeScript because any value (including a string or `null`) can be thrown at runtime; only `any` or `unknown` is allowed on a catch clause. Likewise, forgetting that `Promise<T>` does not encode thrown error types can mislead callers into omitting error handling unless expected failures are returned as a `Result<T, E>` union. [src:ts-tsconfig] [src:ts-narrowing]

## Quick checks

```quarry-quick
- id: typescript/real-world-patterns-and-migration/typed-async-promises-and-error-results/qc-awaited-type
  q: What type does `Awaited<Promise<Promise<string>>>` evaluate to?
  a: string
  why: Awaited recursively unwraps nested Promise-like types, matching the runtime behavior of await.
  cite: ts-utility-types
- id: typescript/real-world-patterns-and-migration/typed-async-promises-and-error-results/qc-unknown-catch
  q: 'With `"strict": true` enabled, what is the default type of `err` in `try { ... } catch (err) { ... }`, and how do you narrow `err` before reading `err.message`?'
  a: unknown; narrow it first with `if (err instanceof Error)` before reading `err.message`.
  why: strict enables useUnknownInCatchVariables because JavaScript allows throwing non-Error values.
  cite: ts-tsconfig
```
