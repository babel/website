---
id: babel-helper-optional-chaining
title: "@babel/helper-optional-chaining"
sidebar_label: helper-optional-chaining
---

`@babel/helper-optional-chaining` transforms optional chains (`a?.b`, `a?.()`) into nullish checks. It is used by [`@babel/plugin-transform-optional-chaining`](plugin-transform-optional-chaining.md) and [`@babel/plugin-proposal-partial-application`](plugin-proposal-partial-application.md), and other plugins that need to remove an optional chain before compiling something inside it (for example, a private member in `a?.#b`) can use it too.

```shell npm2yarn
npm install @babel/helper-optional-chaining --save
```

```js title="JavaScript"
import {
  transformOptionalChain,
  findOptionalChainRoot,
  findOutermostTransparentParent,
  willPathCastToBoolean,
} from "@babel/helper-optional-chaining";
```

## transformOptionalChain

```ts
function transformOptionalChain(
  path: NodePath<t.OptionalMemberExpression | t.OptionalCallExpression>,
  assumptions: {
    noDocumentAll: boolean;
    pureGetters: boolean;
  },
  options?: {
    replacementPath?: NodePath<t.Expression>;
    ifNullish?: t.Expression;
    wrapLast?: (value: t.Expression) => t.Expression;
    onlyNearestOptional?: boolean;
  },
): boolean;
```

Transforms the whole optional chain that `path` belongs to. `path` can be any link of the chain: the helper finds the outermost link itself. The nodes of the chain are converted to `MemberExpression` and `CallExpression` in place.

It returns `true` when the optional chain has been transformed, otherwise `false` when the chain contains no `?.`, which indicates a malformed AST.

For example, this plugin transforms every optional chain:

```js title="transform-optional-chaining.js"
import { transformOptionalChain } from "@babel/helper-optional-chaining";

export default function myPlugin(api) {
  const assumptions = {
    noDocumentAll: api.assumption("noDocumentAll") ?? false,
    pureGetters: api.assumption("pureGetters") ?? false,
  };

  return {
    visitor: {
      "OptionalMemberExpression|OptionalCallExpression"(path) {
        transformOptionalChain(path, assumptions);
      },
    },
  };
}
```

```js title="input.js"
foo(a?.b.c);
```

```js title="output.js"
var _a;
foo((_a = a) === null || _a === void 0 ? void 0 : _a.b.c);
```

### Assumptions

`noDocumentAll` and `pureGetters` correspond to the [`noDocumentAll`](assumptions.md#nodocumentall) and [`pureGetters`](assumptions.md#puregetters) compiler assumptions.

- With `noDocumentAll`, the nullish check is `x == null` instead of `x === null || x === void 0`.
- With `pureGetters`, simple member expressions are read again instead of being stored in a temporary variable.

```js title="input.js"
foo(a.b?.());
```

```js title="output.js (no assumptions)"
var _a$b, _a;
foo((_a$b = (_a = a).b) === null || _a$b === void 0 ? void 0 : _a$b.call(_a));
```

```js title="output.js (noDocumentAll and pureGetters)"
// a is read from globalThis
foo(a.b == null ? void 0 : a.b());
```

### Outputs

Unless `replacementPath` is passed, the helper looks at the parent of the chain to decide what to replace and what the expression evaluates to when the chain short-circuits:

| Input | Output |
| --- | --- |
| `delete a?.b` | `(_a = a) === null \|\| _a === void 0 \|\| delete _a.b` (`true` when `a` is nullish) |
| `if (a?.b) {}` | `if ((_a = a) !== null && _a !== void 0 && _a.b) {}` (`false` when the value is cast to boolean) |
| `a?.b;` | `(_a = a) === null \|\| _a === void 0 \|\| _a.b;` (when the value is not used) |
| `(a?.b)()` | `((_a = a) === null \|\| _a === void 0 ? void 0 : _a.b.bind(_a))()` (the member keeps `a` as its `this`; tagged templates too) |
| `a?.b = c` | assigns only when `a` is not nullish ([optional chaining assignment](plugin-proposal-optional-chaining-assign.md)) |
| `(a?.b) = c` | evaluates `c`, then throws a `TypeError` when `a` is nullish |

TypeScript and Flow wrappers such as `(a?.b as any)` and `a?.b!` are treated like parentheses.

When the chain is in a parameter default and needs a temporary variable, the expression is wrapped in an arrow function, which is transformed again when it is visited, so that the temporary variable is declared in it:

```js title="input.js"
function f(a, x = a.b?.c) {}
```

```js title="output.js"
function f(a, x = (_a$b => (_a$b = a.b) === null || _a$b === void 0 ? void 0 : _a$b.c)()) {}
```

### Options

#### `replacementPath`

`NodePath<t.Expression>`, defaults to the outermost link of the chain, or to its parent for `delete` and assignments.

The path that is replaced with the transformed chain. The nullish check is placed around it, so that `replacementPath` is skipped when the chain short-circuits. When it is passed, the helper does not look for `delete`, assignments or parenthesized calls around the chain, and `wrapLast` is only used when it is passed in `options`. When `ifNullish` isn't passed, it is still `false` if the value of `replacementPath` is cast to boolean.

```js title="JavaScript"
// replace `foo(a?.b.c)` instead of `a?.b.c`
transformOptionalChain(path, assumptions, {
  replacementPath: path.parentPath,
});
```

```js title="output.js"
var _a;
(_a = a) === null || _a === void 0 ? void 0 : foo(_a.b.c);
```

#### `ifNullish`

`t.Expression`, defaults to `void 0`, or `true`/`false`/a `TypeError` depending on [how the chain is used](#outputs).

The value of the expression when the chain short-circuits.

```js title="JavaScript"
transformOptionalChain(path, assumptions, {
  ifNullish: t.nullLiteral(),
});
```

```js title="output.js"
var _a;
foo((_a = a) === null || _a === void 0 ? null : _a.b);
```

#### `wrapLast`

`(value: t.Expression) => t.Expression`

Transforms the fully evaluated chain, i.e. the value of the expression when it does not short-circuit. By default, it is used to `.bind` the member of `(a?.b)()`.

```js title="JavaScript"
transformOptionalChain(path, assumptions, {
  wrapLast: value => t.callExpression(t.identifier("wrap"), [value]),
});
```

```js title="output.js"
var _a;
foo((_a = a) === null || _a === void 0 ? void 0 : wrap(_a.b));
```

#### `onlyNearestOptional`

`boolean`, defaults to `false`.

Only transform the `?.` that `path` depends on, i.e. the nearest one in `path` or below it, and keep the other `?.`s of the chain. This is useful when `path` must be compiled but optional chaining is supported by the targets: [`@babel/helper-member-expression-to-functions`](helper-member-expression-to-functions.md) uses it for private members.

```js title="JavaScript"
// `path` is the `.c` link of `a?.b?.c.d?.e`
transformOptionalChain(path, assumptions, {
  onlyNearestOptional: true,
});
```

```js title="output.js"
var _a$b;
(_a$b = a?.b) === null || _a$b === void 0 ? void 0 : _a$b.c.d?.e;
```

When the nearest `?.` is the call of a member without `?.`, as in `a?.b.c?.()`, the `?.` below it is transformed too, since `c` must be called with `a.b` as its `this` and `a.b` must not be read when `a` is nullish.

## findOptionalChainRoot

```typescript
function findOptionalChainRoot(
  path: NodePath<t.OptionalMemberExpression | t.OptionalCallExpression>,
): NodePath<t.OptionalMemberExpression | t.OptionalCallExpression>;
```

Returns the outermost link of the optional chain that `path` belongs to, i.e. the expression that short-circuits when any `?.` in the chain finds a nullish value. Transparent expression wrappers such as TypeScript's `as` are skipped.

```js title="JavaScript"
// `path` is `a?.b` in `a?.b.c`: returns the path of `a?.b.c`
findOptionalChainRoot(path);
```

## findOutermostTransparentParent

```typescript
function findOutermostTransparentParent(path: NodePath): NodePath;
```

Returns the outermost [transparent expression wrapper](helper-skip-transparent-expression-wrappers.md) around `path` (such as parentheses, `as` or `!`), or `path` itself when it is not wrapped.

```js title="JavaScript"
// `path` is `a.b` in `(a.b as any)`: returns the path of `a.b as any`
findOutermostTransparentParent(path);
```

## willPathCastToBoolean

```typescript
function willPathCastToBoolean(path: NodePath): boolean;
```

Returns whether the value of `path` is only used as a boolean: the test of an `if`, a loop or a conditional expression, or the argument of `!`. This includes values that reach one of these through `&&`, `||`, the right side of `??` or the last expression of a sequence. An expression that is not the last one of a sequence also returns `true`, since its value is not used.

```js title="JavaScript"
// `path` is `a.b` in `if (a.b) {}`: returns true
willPathCastToBoolean(path);
```
