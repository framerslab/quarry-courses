---
id: "12a2b9a6-a69a-5cdb-96c6-9bdd4b5ec8ec"
slug: classes-interfaces-and-variance
title: Classes, interfaces, and variance
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: typescript/real-world-patterns-and-migration/classes-interfaces-and-variance
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ts-classes
    publisher: Microsoft
    title: 'TypeScript Handbook: Classes'
    url: https://www.typescriptlang.org/docs/handbook/2/classes.html
    accessed: "2026-12-10"
  - id: ts-ts47-variance
    publisher: Microsoft
    title: 'TypeScript 4.7 Release Notes: Optional Variance Annotations'
    url: https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-7.html
    accessed: "2026-12-10"
  - id: ts-tsconfig
    publisher: Microsoft
    title: TypeScript TSConfig Reference
    url: https://www.typescriptlang.org/tsconfig/
    accessed: "2026-12-10"
---

# Classes, interfaces, and variance

## In plain words

TypeScript classes pair runtime JavaScript constructors and prototypes with compile-time contracts. The `implements` clause verifies that a class matches one or more interfaces without altering parameter inference on its methods, while access modifiers (`public`, `protected`, `private`, `readonly`) and parameter properties (`constructor(public readonly name: string) {}`) enforce encapsulation at compile time. For runtime-enforced privacy that cannot be read by plain JavaScript callers, use ECMAScript `#private` fields. [src:ts-classes]

Classes in TypeScript are structurally compatible based on their public members unless a class declares a `private` or `protected` member, which ties compatibility to that class hierarchy. When a generic type wraps subtypes (such as `Dog extends Animal`), **variance** governs assignability: read-only output positions are **covariant** (`Producer<Dog>` is assignable to `Producer<Animal>`), function parameter input positions are **contravariant** (`Consumer<Animal>` is assignable to `Consumer<Dog>`), and mutable read-write containers explicitly made invariant (with `in out T` or contravariant function-property writers, such as `Box<in out T>`) are **invariant** (`Box<Dog>` and `Box<Animal>` are assignable in neither direction). Ordinary mutable arrays (`Array<T>` / `T[]`) are an intentional exception in TypeScript: because their mutating methods use bivariant method shorthand, `Dog[]` is assignable to `Animal[]`, which allows an `Animal[]` alias to mutate a `Dog[]` with a non-`Dog` value. [src:ts-classes] [src:ts-ts47-variance]

With `strictFunctionTypes` enabled (part of `strict`), function-property syntax (`accept: (v: T) => void`) is checked contravariantly, whereas method shorthand (`accept(v: T): void`) stays bivariant for compatibility with built-in types such as `Array<T>`. Generic interfaces and classes can declare explicit variance annotations (`out T` for covariant, `in T` for contravariant, `in out T` for invariant) so the compiler verifies that `T` appears only in matching positions. [src:ts-tsconfig] [src:ts-ts47-variance]

## Picture

```quarry-visual
caption: For Dog extending Animal, covariant outputs (out T) preserve subtyping direction, contravariant inputs (in T) reverse it, and invariant containers allow neither. [src:ts-ts47-variance]
alt: 'Diagram showing Dog extends Animal and three variance cases: Covariant out T lets Producer<Dog> assign to Producer<Animal>; Contravariant in T lets Consumer<Animal> assign to Consumer<Dog>; Invariant in out T blocks assigning Box<Dog> and Box<Animal> in either direction.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        Sub[Dog extends Animal] --> Cov[Covariant out T: Producer Dog -> Producer Animal]
        Sub --> Contra[Contravariant in T: Consumer Animal -> Consumer Dog]
        Sub --> Inv[Invariant in out T: Box Dog and Box Animal incompatible]
    title: Variance directions for Dog extends Animal
  alt: Flowchart branching from Dog extends Animal into covariant output assignability (Producer Dog to Producer Animal), contravariant input assignability (Consumer Animal to Consumer Dog), and invariant incompatibility for mutable Box.
```

![Flowchart branching from Dog extends Animal into covariant output assignability (Producer Dog to Producer Animal), contravariant input assignability (Consumer Animal to Consumer Dog), and invariant incompatibility for mutable Box.](./assets/diagrams/classes-interfaces-and-variance-picture-1.svg)

## Why it works

Covariance, contravariance, and method-versus-function-property checking explain why read-only producers accept narrower subtypes, why callbacks accept broader supertypes, and why mutating a `Dog[]` through an `Animal[]` alias can write a non-`Dog` value into the array. [src:ts-tsconfig] [src:ts-ts47-variance]

## The rule

Use `implements` to check class contracts, use `#private` when runtime privacy is needed, use function-property syntax (`fn: (x: T) => R`) for contravariant callback parameter checking when `strictFunctionTypes` is enabled, and annotate generic interfaces with `out T` or `in T` when you want variance verified explicitly. [src:ts-classes] [src:ts-ts47-variance] [src:ts-tsconfig]

## How to do it

1. Use parameter properties (`constructor(public readonly name: string) {}`) to declare and initialize simple class fields in one step while marking them `readonly`. [src:ts-classes]
2. Explicitly annotate method parameters on a class that `implements` an interface because `implements` checks compatibility without contextually typing parameters. [src:ts-classes]
3. Use `out T` on read-only generic producers and `in T` on write-only generic consumers (with function-property syntax `accept: (v: T) => ...` under `strictFunctionTypes`) so the compiler checks variance. [src:ts-ts47-variance] [src:ts-tsconfig]
4. Keep custom mutable containers invariant with `in out T` (or expose a `readonly` view such as `readonly Animal[]` when callers only need to read) so callers cannot write a supertype through a mutable alias into a subtype collection. [src:ts-ts47-variance]

## Worked example

```quarry-example
- id: typescript/real-world-patterns-and-migration/classes-interfaces-and-variance/classes-and-explicit-variance
  title: Combine implements, parameter properties, and in/out variance annotations
  code: |
    interface Named {
      readonly name: string;
    }

    class Animal implements Named {
      constructor(public readonly name: string) {}
    }

    class Dog extends Animal {
      constructor(name: string, public readonly breed: string) {
        super(name);
      }
    }

    interface Producer<out T> {
      get(): T;
    }

    interface Consumer<in T> {
      accept: (value: T) => string;
    }

    const dogProducer: Producer<Dog> = { get: () => new Dog("Rex", "Collie") };
    const animalProducer: Producer<Animal> = dogProducer;

    const animalConsumer: Consumer<Animal> = { accept: (a) => `animal:${a.name}` };
    const dogConsumer: Consumer<Dog> = animalConsumer;

    const pet = new Dog("Ada", "Beagle");
    console.log(animalProducer.get().name);
    console.log(dogConsumer.accept(pet));
  stdin: ""
  output: |
    Rex
    animal:Ada
  text: '`Animal` implements `Named` using a `public readonly` parameter property. Because `Producer<out T>` uses `T` only in an output position, `dogProducer` is assignable to `Producer<Animal>`. Because `Consumer<in T>` uses `T` only in a contravariant function-property parameter, `animalConsumer` is assignable to `Consumer<Dog>` and accepts `pet`. [src:ts-classes] [src:ts-ts47-variance]'
```

## Trace

```quarry-trace
caption: Trace class contracts and variance assignability across Animal and Dog
columns:
- Assignment or declaration
- Variance / rule
- Allowed?
rows:
- cells:
  - class Animal implements Named
  - Structural contract check
  - 'Yes: public readonly name satisfies Named'
  text: Parameter property declares and initializes name in one step. [src:ts-classes]
- cells:
  - Producer<Dog> -> Producer<Animal>
  - Covariant (out T)
  - 'Yes: every Dog returned is an Animal'
  text: Output positions preserve subtyping direction. [src:ts-ts47-variance]
- cells:
  - Consumer<Animal> -> Consumer<Dog>
  - Contravariant (in T)
  - 'Yes: a handler for any Animal handles any Dog'
  text: Function-property parameter positions reverse subtyping direction. [src:ts-ts47-variance]
- cells:
  - Consumer<Dog> -> Consumer<Animal>
  - Contravariant (in T)
  - 'No: a Dog-only handler may read .breed on a non-Dog Animal'
  text: strictFunctionTypes rejects assigning a Dog-only callback where an Animal callback is expected. [src:ts-tsconfig]
```

## The trap

Expecting `class Checker implements Validator { check(x) { ... } }` to infer `x` from `Validator` fails under `noImplicitAny`: an `implements` clause only checks that the class matches the interface and does not type unannotated method parameters. Also note that TypeScript `private` is erased at runtime (only `#field` enforces privacy at runtime), and method shorthand (`accept(v: T): void`) disables contravariant checking even under `strictFunctionTypes`. [src:ts-classes] [src:ts-tsconfig]

## Quick checks

```quarry-quick
- id: typescript/real-world-patterns-and-migration/classes-interfaces-and-variance/qc-covariance-vs-contravariance
  q: 'Given `class Animal { name = ""; }` and `class Dog extends Animal { breed = ""; }` (so `Animal` is not assignable to `Dog`), why is `(a: Animal) => void` assignable to `(d: Dog) => void`, while `(d: Dog) => void` is not assignable to `(a: Animal) => void` under `strictFunctionTypes`?'
  a: 'Function parameters are contravariant: an Animal handler can accept any Dog, whereas assigning a Dog handler to an Animal handler fails when Animal is not assignable to Dog because the handler may read Dog-only properties such as breed.'
  why: Input parameter positions reverse the subtyping direction under strictFunctionTypes so a callback expecting a stricter subtype cannot be called with a broader supertype.
  cite: ts-tsconfig
- id: typescript/real-world-patterns-and-migration/classes-interfaces-and-variance/qc-private-vs-hash
  q: 'How does a TypeScript `private token: string` class field differ from an ECMAScript `#token: string` field at runtime?'
  a: TypeScript `private` is enforced only at compile time and becomes a normal public property in emitted JavaScript, whereas `#token` is enforced as private at runtime by JavaScript.
  why: TypeScript access modifiers are erased during compilation, while ECMAScript private identifiers stay private in the emitted JS.
  cite: ts-classes
```
