---
id: babel-plugin-syntax-partial-application
title: "@babel/plugin-syntax-partial-application"
sidebar_label: syntax-partial-application
---

:::note
#### Syntax only

It's unlikely you want to use this plugin directly as it only enables Babel to parse this syntax. Instead, use [plugin-proposal-partial-application](plugin-proposal-partial-application.md) to _both_ parse and transform this syntax.
:::

## Installation

```shell npm2yarn
npm install --save-dev @babel/plugin-syntax-partial-application
```

## Usage

### With a configuration file (Recommended)

```json title="babel.config.json"
{
  "plugins": [
    ["@babel/plugin-syntax-partial-application", { "version": "2021-10" }]
  ]
}
```

### Via Node API

```js title="JavaScript"
require("@babel/core").transformSync("code", {
  plugins: [
    ["@babel/plugin-syntax-partial-application", { version: "2021-10" }]
  ]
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

- `"2021-10"` is the proposal version after the updates in October 2021, which mark a partial application with `~` and add ordinal placeholders (`?0`), the rest placeholder (`...`), partial application of `new`, and optional partial application. It implements the proposal as of commit [`91d5ad1`](https://github.com/tc39/proposal-partial-application/tree/91d5ad1f3217ba24ff197ac83d2271ff80c79e23).
  ```js
  const addOne = add~(1, ?);
  const flip = f~(?1, ?0);
  const log = console.log~("[app]", ...);
  const makePoint = new Point~(?, 0);
  const maybeAdd = maybeFn?.~(1, ?);
  ```
- `"2018-07"` is the proposal version after the updates that was discussed in the July 2018 TC39 meeting. It implements the proposal as of commit [`f2a7a66`](https://github.com/tc39/proposal-partial-application/tree/f2a7a6608182f1c1bb51b96020103b366ec80ce1).
  ```js
  const addOne = add(1, ?);
  ```

The two versions use different syntax: for example, `f(?, a)` is a syntax error when `version` is `"2021-10"`.
