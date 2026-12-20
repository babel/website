---
id: babel-helper-module-imports
title: "@babel/helper-module-imports"
sidebar_label: helper-module-imports
---

```shell npm2yarn
npm install @babel/helper-module-imports --save
```

## Usage

### `import "source"`

```js title="JavaScript"
import { addSideEffect } from "@babel/helper-module-imports";
addSideEffect(path, 'source');
```

### `import { named as _named } from "source"`

```js title="JavaScript"
import { addNamed } from "@babel/helper-module-imports";
// By default, Babel uses the imported name to generate a local identifier.
addNamed(path, 'named', 'source');
```

### `import { named as _hintedName } from "source"`

```js title="JavaScript"
import { addNamed } from "@babel/helper-module-imports";
addNamed(path, 'named', 'source', { nameHint: "hintedName" });
```

### `import _default from "source"`

```js title="JavaScript"
import { addDefault } from "@babel/helper-module-imports";
addDefault(path, 'source');
```

### `import _hintedName from "source"`

```js title="JavaScript"
import { addDefault } from "@babel/helper-module-imports";
const local = addDefault(path, 'source', { nameHint: "hintedName" });
```

For both `addDefault` and `addNamed`, `nameHint` suggests a base name for the local binding.
In this example Babel generates `_hintedName` even if `hintedName` is already in scope.
If `_hintedName` is already in scope, Babel generates `_hintedName2`, then `_hintedName3`, and so on.
Use the identifier returned by the helper (`local` here) when referencing the import.

### `import * as _namespace from "source"`

```js title="JavaScript"
import { addNamespace } from "@babel/helper-module-imports";
addNamespace(path, 'source');
```

## Examples

### Adding a named import

```js title="JavaScript"
import { addNamed } from "@babel/helper-module-imports";

export default function({ types: t }) {
  return {
    visitor: {
      ReferencedIdentifier(path) {
        let importName = this.importName;
        if (importName) {
          importName = t.cloneDeep(importName);
        } else {
          // require('bluebird').coroutine
          importName = this.importName = addNamed(path, 'coroutine', 'bluebird');
        }

        path.replaceWith(importName);
      }
    },
  };
}
```

