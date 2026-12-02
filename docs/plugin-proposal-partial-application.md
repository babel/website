---
id: babel-plugin-proposal-partial-application
title: "@babel/plugin-proposal-partial-application"
sidebar_label: partial-application
---

This plugin transforms the [partial application proposal](https://github.com/tc39/proposal-partial-application). Use the [`version`](#version-required) option to choose which version of the proposal to compile.

## Example

### `"2021-10"`

A partial application is marked with `~` before the arguments. `?` is a placeholder for an argument of the partially applied function, `?0`, `?1`, … refer to its arguments by position, and `...` passes the remaining arguments.

```js title="JavaScript"
function add(x, y) { return x + y; }

const addOne = add~(1, ?); // apply from the left
addOne(2); // 3

const addTen = add~(?, 10); // apply from the right
addTen(2); // 12

const sub = (x, y) => x - y;
const flip = sub~(?1, ?0); // ordinal placeholders
flip(1, 10); // 9

const log = console.log~("[app]", ...); // rest placeholder
log("started", 42); // prints "[app] started 42"

const makePoint = new Point~(?, 0); // partial application of `new`
makePoint(1); // new Point(1, 0)

const maybeAdd = maybeFn?.~(1, ?); // undefined when maybeFn is nullish
```

#### Valid Usage

```js title="JavaScript"
f~(x, ?)          // partial application from left
f~(?, x)          // partial application from right
f~(?1, ?0)        // ordinal placeholders
f~(x, ...)        // rest placeholder
o.f~(x, ?)        // the receiver `o` is the `this` of `f`
super.f~(?)       // partial application allowed for call on |SuperProperty|
new C~(?, x)      // partial application of a constructor
f?.~(?)           // optional partial application
a?.b~(?)          // in an optional chain
```

#### Evaluation

The callee, its receiver, and the arguments that are not placeholders are evaluated when the partial application is evaluated, not when the partially applied function is called. Spread arguments are iterated at the same time.

In

```js title="JavaScript"
getF()~(getX(), ?, ...getRest());
```

Out

```js title="JavaScript"
((_getF, _getX, _ref) => function (_argPlaceholder) {
  return _getF(_getX, _argPlaceholder, ..._ref);
})(getF(), getX(), [...getRest()]);
```

Constant bindings that are already initialized, such as `const` declarations and function declarations, are referenced directly instead:

In

```js title="JavaScript"
const add = (x, y) => x + y;
const addOne = add~(1, ?);
```

Out

```js title="JavaScript"
const add = (x, y) => x + y;
const addOne = function (_argPlaceholder) {
  return add(1, _argPlaceholder);
};
```

In `f?.~(…)`, the arguments are not evaluated when `f` is nullish, and the expression evaluates to `undefined`. A partial application inside an optional chain, such as `a?.b~(?)`, short-circuits like a call does.

### `"2018-07"`

(examples are from proposal)

```js title="JavaScript"
function add(x, y) { return x + y; }

const addOne = add(1, ?); // apply from the left
addOne(2); // 3

const addTen = add(?, 10); // apply from the right
addTen(2); // 12

let newScore = player.score
  |> add(7, ?)
  |> clamp(0, 100, ?); // shallow stack, the pipe to `clamp` is the same frame as the pipe to `add`.
```

#### Valid Usage

```js title="JavaScript"
f(x, ?)           // partial application from left
f(?, x)           // partial application from right
f(?, x, ?)        // partial application for any arg
o.f(x, ?)         // partial application from left
o.f(?, x)         // partial application from right
o.f(?, x, ?)      // partial application for any arg
super.f(?)        // partial application allowed for call on |SuperProperty|
```

#### Invalid Usage

```js title="JavaScript"
f(x + ?)          // `?` not in top-level Arguments of call
x + ?             // `?` not in top-level Arguments of call
?.f()             // `?` not in top-level Arguments of call
new f(?)          // `?` not supported in `new`
super(?)          // `?` not supported in |SuperCall|
```

## Installation

```shell npm2yarn
npm install --save-dev @babel/plugin-proposal-partial-application
```

## Usage

### With a configuration file (Recommended)

```json title="babel.config.json"
{
  "plugins": [
    ["@babel/plugin-proposal-partial-application", { "version": "2021-10" }]
  ]
}
```

### Via Node API

```js title="JavaScript"
require("@babel/core").transformSync("code", {
  plugins: [
    ["@babel/plugin-proposal-partial-application", { version: "2021-10" }]
  ],
});
```

## Options

<details>
  <summary>History</summary>

| Version | Changes |
| --- | --- |
| `v8.2.0` | Added support for `"2021-10"` |
| `v8.0.0` | Added the `version` option with support for `"2018-07"` |
</details>

### `version` (required)

`"2021-10" | "2018-07"`

- `"2021-10"` is the proposal version after the updates in October 2021, which mark a partial application with `~` and add ordinal placeholders (`?0`), the rest placeholder (`...`), and partial application of `new`. It implements the proposal as of commit [`91d5ad1`](https://github.com/tc39/proposal-partial-application/tree/91d5ad1f3217ba24ff197ac83d2271ff80c79e23).
- `"2018-07"` is the proposal version after the updates that was discussed in the July 2018 TC39 meeting. It implements the proposal as of commit [`f2a7a66`](https://github.com/tc39/proposal-partial-application/tree/f2a7a6608182f1c1bb51b96020103b366ec80ce1).

The two versions use different syntax: for example, `f(?, a)` is a syntax error when `version` is `"2021-10"`.

:::tip
You can read more about configuring plugin options [here](./plugins.md#plugin-options)
:::

## Assumptions

With `version: "2021-10"`, this plugin honors the [`noDocumentAll`](assumptions.md#nodocumentall) and [`pureGetters`](assumptions.md#puregetters) assumptions when it compiles `f?.~()` and the optional chains around a partial application, the same way as [`@babel/plugin-transform-optional-chaining`](plugin-transform-optional-chaining.md).

```json title="babel.config.json"
{
  "assumptions": {
    "noDocumentAll": true
  }
}
```

In

```js title="JavaScript"
f?.~(?);
```

Out (`noDocumentAll === true`)

```js title="JavaScript"
var _f;
(_f = f) == null ? void 0 : (_f2 => function (_argPlaceholder) {
  return _f2(_argPlaceholder);
})(_f);
```

Out (`noDocumentAll === false`)

```js title="JavaScript"
var _f;
(_f = f) === null || _f === void 0 ? void 0 : (_f2 => function (_argPlaceholder) {
  return _f2(_argPlaceholder);
})(_f);
```

When your [targets](options.md#targets) support optional chaining, only the `?.` that a partial application depends on is compiled, and the other `?.`s of the chain are kept. For example, in `a?.b?.c~(?)` only `?.c` is compiled, while `a?.b` is kept as it is. Otherwise, the whole chain is compiled.

## Caveats

With `version: "2021-10"`, the proposal specifies that a partial application creates a bound function, but this plugin creates a plain function. As a result:

- A callee that is not callable, or that is not a constructor in `new C~()`, throws only when the partially applied function is called, instead of when the partial application is evaluated.
- The `name` of the partially applied function is not `"bound " + f.name`, its prototype is always `Function.prototype`, and it has its own `prototype` property.
- Calling the result of `f~()` with `new` calls `f` without `new`, and does not forward `new.target`. Use `new f~()` to partially apply a constructor.
- Inside a `with` statement, `m~()` calls `m` with `undefined` as `this`.

A partially applied function can have at most 256 parameters, so ordinal placeholders are limited to `?0`…`?255`. Babel throws an error for partial applications with more placeholder parameters.

## References

- [Proposal: Partial Application](https://github.com/tc39/proposal-partial-application)
  - [`2021-10` version](https://github.com/tc39/proposal-partial-application/tree/91d5ad1f3217ba24ff197ac83d2271ff80c79e23)
  - [`2018-07` version](https://github.com/tc39/proposal-partial-application/tree/f2a7a6608182f1c1bb51b96020103b366ec80ce1)
