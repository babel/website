---
id: babel-plugin-proposal-structs
title: "@babel/plugin-proposal-structs"
sidebar_label: structs
---

Transforms non-shared [structs](https://github.com/tc39/proposal-structs) to classes.

A struct is a class whose instances have a fixed layout: every instance is sealed before any user code runs, so properties can't be added or removed later. Struct methods throw when they are called on anything that isn't an instance of the struct.

:::caution
This plugin only supports non-shared structs. Shared structs (`shared struct`) are not supported.
:::

## Example

```js title="input.js"
struct Point {
  x = 0;
  y = 0;
  constructor(x, y) {
    this.x = x;
    this.y = y;
  }
  l2norm() {
    return Math.hypot(this.x, this.y);
  }
}

const p = new Point(3, 4);
p.l2norm(); // 5
p.z = 1; // TypeError in strict mode: p is sealed
Point.prototype.l2norm.call({}); // TypeError: not a Point instance
```

will be transformed to

```js title="output.js"
class Point extends _structHeritage() {
  static {
    _defineStruct(
      Point,
      true,
      (o) => o.#fields,
      (o) => o.#init,
      ["l2norm"]
    );
  }
  constructor() {
    return _constructStruct(Point, new.target, arguments) || super();
  }
  x;
  y;
  l2norm() {
    return Math.hypot(this.x, this.y);
  }
  #fields() {
    this.x = 0;
    this.y = 0;
  }
  #init(x, y) {
    this.x = x;
    this.y = y;
  }
}
```

The field declarations stay in the class body, so that every instance has the same own properties. The field initializers are moved to a private `#fields` method, and the struct constructor is moved to a private `#init` method. When you construct a struct, the `constructStruct` helper:

1. creates the instance and defines the fields of every struct in the inheritance chain,
2. seals the instance,
3. runs the field initializers, from the base struct to the derived one,
4. runs the struct constructor.

The `defineStruct` helper seals the struct prototype and wraps the listed instance methods with a brand check.

### Inheritance

A struct can only extend another struct or `null`:

```js title="input.js"
struct Point3D extends Point {
  z = 0;
  constructor(x, y, z) {
    super(x, y);
    this.z = z;
  }
}

struct Root extends null {}
```

Extending anything else throws a `TypeError` when the struct is defined. Since the struct instance is created before the struct constructor runs, `super(...)` in a struct constructor only calls the parent struct constructor: it does not create a new object.

Babel registers structs under `Symbol.for("babel.structs@1")` on the global object. This means that a struct can extend another struct compiled with a different copy of the Babel helpers, even one coming from another realm.

## Installation

```shell npm2yarn
npm install --save-dev @babel/plugin-proposal-structs
```

## Usage

### With a configuration file (Recommended)

```json title="babel.config.json"
{
  "plugins": ["@babel/plugin-proposal-structs"]
}
```

The output uses class fields, private methods and class static blocks. If your [`targets`](options.md#targets) don't support them, use this plugin together with [`@babel/preset-env`](preset-env.md):

```json title="babel.config.json"
{
  "presets": ["@babel/preset-env"],
  "plugins": ["@babel/plugin-proposal-structs"]
}
```

### Via CLI

```sh title="Shell"
babel --plugins @babel/plugin-proposal-structs script.js
```

### Via Node API

```js title="JavaScript"
import { transformSync } from "@babel/core";

transformSync("code", {
  plugins: ["@babel/plugin-proposal-structs"],
});
```

## Options

This plugin has no options.

## Caveats

### Differences from the proposal

The output is close to the proposal, but it differs in a few places:

- Structs without an `extends` clause inherit from a frozen base function shared by all structs, instead of from `Function.prototype`.
- The arguments of `new` are passed to the struct constructor. The current proposal text doesn't pass them.
- Static methods are not brand-checked. Async methods, generator methods and accessors are not brand-checked either.

### TypeScript

When compiling TypeScript code, these features in a struct throw an error, since all the struct fields must be declared in the struct body and exist at runtime:

- fields with the `declare` modifier, for example `declare x: number;`
- parameter properties in the constructor, for example `constructor(public x: number) {}`

## References

- [Proposal: JavaScript Structs](https://github.com/tc39/proposal-structs)
