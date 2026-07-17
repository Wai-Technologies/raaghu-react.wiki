# Linting

This project uses **ESLint** (not Prettier) to keep code consistent — there is no Prettier dependency, no `.prettierrc`, and no pre-commit formatting hook in this repo. Run it manually or let your editor's ESLint integration flag issues as you type:

```bash
npm run lint        # eslint .
npm run type-check  # tsc --noEmit
```

`eslint.config.js` wires up:

- `@eslint/js` recommended rules
- `typescript-eslint` recommended rules
- `eslint-plugin-react-hooks` (`exhaustive-deps` as a warning)
- `eslint-plugin-react-refresh` (relaxed for library files, since they intentionally export both components and utilities from the same file)
- `eslint-plugin-storybook` recommended rules for `.stories.tsx` files

Rules are relaxed for `*.test.{ts,tsx}`, `*.stories.{ts,tsx}`, and files under `tests/` (`no-console` and `no-explicit-any` are turned off there).

> If you want consistent formatting (quotes, indentation, brace style) in your editor, that's currently down to your own editor settings / EditorConfig — it is **not** automated by this repo's tooling. If you're proposing to add Prettier + a pre-commit hook, raise it as its own PR rather than assuming it's already there.

# Other guidelines

## JSDoc

Use JSDoc comments for functions, interfaces, enums, and classes. Include comments describing the item's functionality.

In TS files, don't include annotations in your doc comments that TS can already infer from context. These include:

- Type annotations (example: `{string}` in `@param {string} foo`)
- Class-related tags: `@class`, `@member`, `@abstract`, `@extends`, `@constructor`, `@implements`, `@memberof`, `@static`, `@protected`
- `@export`, `@exports`, `@async`, `@constant`, `@enum`, `@function`, `@interface`, `@readonly`, `@typedef`
- `@private` (`@internal` is fine to indicate something exported from its file isn't meant as a public API; not necessary on private class members)
- `@this`: outside a class, include `this: SomeType` as the first parameter in the function signature instead (it won't be included at runtime but tells TS the type of `this`)

(Exception: if the file is plain JS, do use the extra type annotations to help with maintainability — this mostly applies to build scripts, e.g. `scripts/emit-declarations.js`.)

## Use camelCase for objects, functions, and instances

Applies regardless of whether the function is internal or exported.

**Good**

```ts
const thisIsMyObject = {};
function thisIsMyFunction() {}
```

For utility files exporting a single function, the filename should match the function's name (casing and all).

## Use PascalCase for classes / components / interfaces

**Good**

```tsx
class User {
  constructor(options) {
    this.name = options.name;
  }
}

// React component
const MyComponent = (props) => <div>{props.name}</div>;

interface SampleInterface {
  name: string;
}
```

**Bad**

```tsx
class user {
  constructor(options) {
    this.name = options.name;
  }
}

// React component
const myComponent = (props) => <div>{props.name}</div>;

interface sampleInterface {
  name: string;
}
```

## No `I` prefix on interfaces

This codebase does **not** prefix interfaces with `I` (e.g. `IPerson`) — that convention has been fully retired. Every interface in the current codebase follows `RdsXxxProps` / `RdsCompXxxProps` (see `CONTRIBUTING.md`'s naming conventions table), for example:

```34:34:raaghu-elements/rds-button/rds-button.tsx
export interface RdsButtonProps extends Omit<ButtonProps, 'variant' | 'style' | 'component'> {
```

Use prefixed underscores to identify private consts, methods, and functions:

```ts
const _privateConst = 1;

class Foo {
  private _member = 1;
}

function _privateFunction() {
  // ...
}
```

## Avoid generic words like Core, Utility, Common, or Helper in names

These words don't convey meaning on their own — use more descriptive names instead.
