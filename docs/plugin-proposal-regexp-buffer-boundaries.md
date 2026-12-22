---
id: babel-plugin-proposal-regexp-buffer-boundaries
title: "@babel/plugin-proposal-regexp-buffer-boundaries"
sidebar_label: regexp-buffer-boundaries
---

Transforms the `\A`, `\z` and `\Z` buffer boundary assertions in regular expressions with the `u` or `v` flag.

## Example

### `\A` and `\z`

`\A` matches the start of the input and `\z` matches its end. Unlike `^` and `$`, they are not affected by the `m` flag.

```js title="input.js"
// matches "foo", but not "foo\n"
const regex = /\Afoo\z/u;

// matches "foo", but not "bar\nfoo" or "foo\nbar"
const multiline = /\Afoo\z/um;
```

will be transformed to

```js title="output.js"
const regex = /^foo$/u;

const multiline = /(?<![^])foo(?![^])/um;
```

### `\Z`

`\Z` matches the end of the input, or the position before a line terminator at the end of the input.

```js title="input.js"
// matches "foo", "foo\n" and "foo\r\n", but not "foo\nbar"
const regex = /foo\Z/u;
```

will be transformed to

```js title="output.js"
const regex = /foo(?=(?:\r\n|[\n\r\u2028\u2029])?$)/u;
```

### Regular expressions without the `u` or `v` flag

Without the `u` or `v` flag, `\A`, `\z` and `\Z` match the letters `A`, `z` and `Z`, so this plugin leaves those regular expressions unchanged.

:::note
When `\A` appears where the `m` flag applies, it is transformed to the lookbehind assertion `(?<![^])`. Lookbehind assertions were introduced in ES2018, and Babel cannot compile them for older engines.
:::

## Installation

```shell npm2yarn
npm install --save-dev @babel/plugin-proposal-regexp-buffer-boundaries
```

## Usage

### With a configuration file (Recommended)

```json title="babel.config.json"
{
  "plugins": ["@babel/plugin-proposal-regexp-buffer-boundaries"]
}
```

### Via CLI

```sh title="Shell"
babel --plugins @babel/plugin-proposal-regexp-buffer-boundaries script.js
```

### Via Node.js API

```js title="JavaScript"
require("@babel/core").transformSync(code, {
  plugins: ["@babel/plugin-proposal-regexp-buffer-boundaries"],
});
```

## References

- [Proposal: RegExp Buffer Boundaries](https://github.com/tc39/proposal-regexp-buffer-boundaries)
