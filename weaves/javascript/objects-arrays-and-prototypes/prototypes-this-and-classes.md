---
id: d42e67af-4267-5b1f-bce0-deaa7b8343c5
slug: prototypes-this-and-classes
title: Prototypes, this, and classes
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: javascript/objects-arrays-and-prototypes/prototypes-this-and-classes
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: mdn-prototypes
    publisher: Mozilla
    title: 'MDN Web Docs: Inheritance and the prototype chain'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Inheritance_and_the_prototype_chain
    accessed: "2026-12-09"
  - id: mdn-classes
    publisher: Mozilla
    title: 'MDN Web Docs: Using classes'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_classes
    accessed: "2026-12-09"
  - id: mdn-this
    publisher: Mozilla
    title: 'MDN Web Docs: this'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this
    accessed: "2026-12-09"
---

# Prototypes, this, and classes

## In plain words

JavaScript shares methods between objects through prototype delegation: when a property is not found directly on an object, the engine walks its prototype chain until it finds the property or reaches `null`. ES `class` syntax declares constructors and shared prototype methods, while `this` binds by how a function is called. [src:mdn-prototypes] [src:mdn-classes]

Writing `class Counter { step() { ... } }` places `step` once on `Counter.prototype` rather than duplicating the function on every instance created by `new Counter(5)`. Subclasses declared with `extends` link their prototype to the parent class and call `super(...)` in the constructor before accessing `this`. [src:mdn-classes]

In a regular method call `c.step()`, `this` is the receiver `c` before the dot. If you detach the method (`const fn = c.step; fn()`), `this` becomes `undefined` in strict mode (and class bodies are always strict). Arrow functions do not bind their own `this`; they inherit `this` lexically from the enclosing scope. [src:mdn-this]

## Picture

```quarry-visual
caption: Property lookup walks from the instance to its class prototype, then Object.prototype, then null. [src:mdn-prototypes]
alt: 'Prototype chain flowchart: instance c with its own value property links to Counter.prototype holding step, which links to Object.prototype holding toString, which terminates at null.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        I[c: value=5] --> P[Counter.proto: step]
        P --> O[Object.proto]
        O --> N((null))
    title: Prototype delegation chain
  alt: Horizontal chain showing instance c with its own value property delegating to Counter.prototype with step, then Object.prototype, then null.
```

![Horizontal chain showing instance c with its own value property delegating to Counter.prototype with step, then Object.prototype, then null.](./assets/diagrams/prototypes-this-and-classes-picture-1.svg)

## Why it works

Detaching a class method from its receiver sets `this` to `undefined` in strict mode, throwing a `TypeError` when the method reads properties on `this`. Prototype links determine where shared methods live, while call-site and arrow-function rules determine what `this` references. [src:mdn-this] [src:mdn-prototypes]

## The rule

For a regular function, look at the call site to determine `this` (or fix it with `.bind(obj)` / an arrow wrapper); for an arrow function, read `this` from the surrounding lexical scope. [src:mdn-this]

## How to do it

1. Store per-instance data on `this` inside `constructor(...)` and put shared behavior in class methods on the prototype.
2. Inspect an object's prototype link with `Object.getPrototypeOf(obj)` and check own properties with `Object.hasOwn(obj, key)`.
3. When passing a method as a callback, preserve its receiver using `.bind(instance)` or an arrow wrapper `() => instance.method()`.
4. In a subclass constructor (`extends`), call `super(...)` before reading or writing `this`.

## Worked example

```quarry-example
- id: javascript/objects-arrays-and-prototypes/prototypes-this-and-classes/class-prototype-bind
  title: Verify prototype delegation and bind a detached method
  code: |
    class Counter {
      constructor(start) {
        this.value = start;
      }
      step() {
        this.value += 1;
        return this.value;
      }
    }
    const c = new Counter(5);
    const detached = c.step.bind(c);
    console.log(c.step(), detached());
    console.log(Object.getPrototypeOf(c) === Counter.prototype);
  stdin: ""
  output: "6 7\ntrue\n"
  text: '`new Counter(5)` stores `value` directly on `c` and links `c` to `Counter.prototype` where `step` lives. Calling `c.step()` binds `this` to `c` (`6`), and calling `detached()` updates `c` to `7` because `.bind(c)` locked the receiver. [src:mdn-classes] [src:mdn-this]'
```

## Trace

```quarry-trace
caption: Trace instance lookup and this binding across both calls
columns:
- Expression
- Where found
- this
- c.value after
rows:
- cells:
  - new Counter(5)
  - Counter constructor
  - new instance c
  - "5"
  text: Creates own property value = 5 on c and sets prototype to Counter.prototype. [src:mdn-classes]
- cells:
  - c.step()
  - Counter.prototype
  - c
  - "6"
  text: step is found on Counter.prototype and invoked with c as this. [src:mdn-prototypes] [src:mdn-this]
- cells:
  - detached()
  - bound wrapper
  - c (bound)
  - "7"
  text: Even with no receiver before a dot, bind(c) supplies c as this. [src:mdn-this]
```

## The trap

Passing `button.addEventListener("click", counter.step)` detaches `step` from `counter`, so `this` is not `counter` when clicked. Also avoid using an arrow function as an object literal method when `this` must refer to the object itself, because arrows inherit the outer `this`. [src:mdn-this]

## Quick checks

```quarry-quick
- id: javascript/objects-arrays-and-prototypes/prototypes-this-and-classes/qc-detached-this
  q: Inside a class method `step() { return this.value; }`, what happens if you run `const fn = c.step; fn();`?
  a: It throws a TypeError because this is undefined inside a detached strict-mode class method.
  why: Class bodies always execute in strict mode, so calling a detached method without a receiver sets this to undefined.
  cite: mdn-classes
- id: javascript/objects-arrays-and-prototypes/prototypes-this-and-classes/qc-own-vs-proto
  q: |-
    Given the class below, what does the `console.log` line print?

    ~~~javascript
    class Counter {
      constructor(start) { this.value = start; }
      step() { this.value += 1; return this.value; }
    }
    const c = new Counter(5);
    console.log(Object.hasOwn(c, "value"), Object.hasOwn(c, "step"));
    ~~~
  a: true false
  why: value is assigned on the instance c itself, whereas step lives on Counter.prototype and is reached by delegation.
  cite: mdn-prototypes
```
