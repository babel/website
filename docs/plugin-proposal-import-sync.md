---
id: babel-plugin-proposal-import-sync
title: "@babel/plugin-proposal-import-sync"
sidebar_label: import-sync
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Transforms `import.sync()` expressions to synchronous module loading in CommonJS, AMD, UMD and SystemJS.

`import.sync()` is part of the [Import Sync](https://github.com/tc39/proposal-import-sync) proposal. It works like `import()`, but returns the module namespace object directly instead of a promise, and throws if the module cannot be loaded synchronously.

:::caution
This plugin can only be used together with one of Babel's modules transforms: [`@babel/plugin-transform-modules-commonjs`](./plugin-transform-modules-commonjs.md), [`@babel/plugin-transform-modules-amd`](./plugin-transform-modules-amd.md), [`@babel/plugin-transform-modules-umd`](./plugin-transform-modules-umd.md) or [`@babel/plugin-transform-modules-systemjs`](./plugin-transform-modules-systemjs.md). Babel throws an error if none of them is enabled, or if the enabled one is too old to support `import.sync()`.

If you only want Babel to parse `import.sync()` and leave it as-is, don't use this plugin: enable the [`importSync`](./parser.md#ecmascript-proposals) parser plugin instead.
:::

## Example

```js title="input.js"
export const ns = import.sync("./foo.js");
```

will be transformed to

<Tabs>
<TabItem value="commonjs" label="CommonJS" default>

```js title="output.js"
"use strict";

Object.defineProperty(exports, "__esModule", {
  value: true
});
exports.ns = void 0;
const ns = exports.ns = babelHelpers.interopRequireWildcard(require("./foo.js"));
```

</TabItem>
<TabItem value="amd" label="AMD">

```js title="output.js"
define(["require", "exports"], function (_require, _exports) {
  "use strict";

  Object.defineProperty(_exports, "__esModule", {
    value: true
  });
  _exports.ns = void 0;
  const ns = _exports.ns = babelHelpers.interopRequireWildcard(_require("./foo.js"));
});
```

</TabItem>
<TabItem value="umd" label="UMD">

```js title="output.js"
(function (global, factory) {
  if (typeof define === "function" && define.amd) {
    define(["require", "exports"], factory);
  } else if (typeof exports !== "undefined") {
    factory(function (id) {
      return require(id);
    }, exports);
  } else {
    var mod = {
      exports: {}
    };
    factory(function (id) {
      var ns;
      switch (id) {
        case "./foo.js":
          ns = global.foo;
          break;
      }
      if (ns === undefined) {
        throw new Error('Cannot find module "' + id + '"');
      }
      return ns;
    }, mod.exports);
    global.input = mod.exports;
  }
})(typeof globalThis !== "undefined" ? globalThis : typeof self !== "undefined" ? self : this, function (_require, _exports) {
  "use strict";

  Object.defineProperty(_exports, "__esModule", {
    value: true
  });
  _exports.ns = void 0;
  const ns = _exports.ns = babelHelpers.interopRequireWildcard(_require("./foo.js"));
});
```

</TabItem>
<TabItem value="systemjs" label="SystemJS">

```js title="output.js"
System.register([], function (_export, _context) {
  "use strict";

  var ns;
  function _importSync(id) {
    var ns = System.get(System.resolve(id, _context.meta.url));
    if (ns == null) {
      throw new TypeError('Module "' + id + '" ' + (ns === null ? "failed to evaluate" : "is not available synchronously"));
    }
    return ns;
  }
  return {
    setters: [],
    execute: function () {
      _export("ns", ns = _importSync("./foo.js"));
    }
  };
});
```

</TabItem>
</Tabs>

When the specifier is not a string literal, it is converted to a string before loading the module, and the options argument is still evaluated:

```js title="input.js"
import.sync(getSpecifier(), getOptions());
```

```js title="output.js (CommonJS)"
(specifier => babelHelpers.interopRequireWildcard(require(`${specifier}`)))(getSpecifier(), getOptions());
```

The `importInterop`, `strictNamespace` and `mjsStrictNamespace` options of the modules transform apply to `import.sync()` in the same way as they apply to `import * as ns from "..."`.

## Installation

```shell npm2yarn
npm install --save-dev @babel/plugin-proposal-import-sync
```

## Usage

### With a configuration file (Recommended)

```json title="babel.config.json"
{
  "plugins": [
    "@babel/plugin-proposal-import-sync",
    "@babel/plugin-transform-modules-commonjs"
  ]
}
```

### Via CLI

```sh title="Shell"
babel --plugins=@babel/plugin-proposal-import-sync,@babel/plugin-transform-modules-commonjs script.js
```

### Via Node API

```js title="JavaScript"
require("@babel/core").transformSync("code", {
  plugins: [
    "@babel/plugin-proposal-import-sync",
    "@babel/plugin-transform-modules-commonjs"
  ],
});
```

## Caveats

- **AMD**: `import.sync()` is compiled to the local synchronous `require("id")` of the AMD loader, which throws if the module has not been loaded yet.
- **UMD**: `import.sync()` is only supported in ES modules, not in scripts. When no module loader is available and the code falls back to browser globals, only string literal specifiers can be resolved: they are mapped to globals in the same way as static imports, including the `globals` option of [`@babel/plugin-transform-modules-umd`](./plugin-transform-modules-umd.md). Any other specifier throws a `Cannot find module` error.
- **SystemJS**: the compiled code relies on the `System.get` registry API, which is included in the full `system.js` build but not in `s.js`. It only returns modules that have already been evaluated, and throws otherwise.
- In CommonJS, AMD and UMD, `import.sync()` of a module that is part of an import cycle may return a partially initialized namespace, as `require()` does. SystemJS throws instead.
- Import attributes passed in the options argument (such as `{ with: { type: "json" } }`) are evaluated, but they are neither validated nor passed to the module loader.
- The [`passPerPreset`](./options.md#passperpreset) option is not supported.

To filter the exports of the returned namespace with the `exports` option, use [`@babel/plugin-proposal-filtered-namespaces`](./plugin-proposal-filtered-namespaces.md#dynamic-imports).

## References

- [Proposal: Import Sync](https://github.com/tc39/proposal-import-sync)
