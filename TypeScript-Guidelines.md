# General principles

## Single responsibility

Modules, functions, hooks, and components should have one clear purpose. Split large components when they combine unrelated state, rendering, data transformation, and side effects. Smaller units are easier to test, reuse, and maintain.

## Supported language level

Raaghu React does **not** support Internet Explorer 11. The library TypeScript configuration currently uses:

```json
{
  "target": "ES2022",
  "lib": ["ES2022", "DOM", "DOM.Iterable"],
  "module": "ESNext",
  "moduleResolution": "bundler",
  "jsx": "react-jsx",
  "strict": true
}
```

Modern JavaScript APIs and syntax are therefore allowed. Consumers needing older browser support must configure appropriate transpilation and polyfills in their own application, but IE11 compatibility is not a project requirement.

Run these checks before submitting a pull request:

```bash
npm run type-check
npm run lint
```

# JavaScript and TypeScript guidelines

## Prefer `const`, then `let`; never use `var`

Use `const` unless a variable must be reassigned. Use `let` when reassignment is required.

```ts
const items = getItems();
let selectedIndex = 0;
```

## Use function components and hooks

New React components should be function components. Prefer composition and hooks over classes and inheritance.

```tsx
interface GreetingProps {
  name: string;
}

const Greeting = ({ name }: GreetingProps) => <p>Hello, {name}</p>;
```

## Type component props explicitly

Element prop interfaces follow `RdsXxxProps`; component prop interfaces follow `RdsCompXxxProps`. Do not prefix interfaces with `I`.

```ts
export interface RdsButtonProps {
  text?: string;
  disabled?: boolean;
}
```

Prefer narrow unions over unrestricted strings when the valid values are known:

```ts
type ButtonSize = 'small' | 'medium' | 'large';
```

## Avoid `any`

Use a precise type, generic, or `unknown`. Narrow `unknown` before using it.

```ts
function getMessage(error: unknown): string {
  return error instanceof Error ? error.message : String(error);
}
```

ESLint currently reports explicit `any` as a warning in application code and permits it in tests and stories. Treat that relaxation as an escape hatch, not the default.

## Use `null` and `undefined` intentionally

- Use `undefined` for omitted optional props and parameters.
- Use `null` when an API explicitly expects it or when representing an intentionally empty value, such as `useRef<Element>(null)` or an unselected date.
- Do not convert between them without a reason.

## Prefer plain objects for data models

Use interfaces or type aliases to describe ordinary data. Use a class only when instances genuinely need encapsulated state or behavior.

```ts
interface Person {
  name: string;
  age: number;
}

const person: Person = { name: 'David', age: 70 };
```

## Use strict equality

Use `===` and `!==` instead of coercive equality.

```ts
if (value === 8) {
  // ...
}
```

Use `Number.isNaN(value)` when checking specifically for `NaN`:

```ts
if (typeof value === 'number' && !Number.isNaN(value)) {
  // value is a valid number, including 0
}
```

## Handle truthy and falsy values carefully

Boolean shortcuts are appropriate for actual booleans:

```ts
if (isValid) {
  // ...
}
```

Check strings and numbers explicitly when `''` or `0` is valid:

```ts
if (typeof text === 'string') {
  // includes an empty string
}

if (typeof value === 'number' && !Number.isNaN(value)) {
  // includes zero
}
```

Both `Boolean(value)` and `!!value` are valid. Prefer the form that is clearest in context.

## Use array methods or loops according to intent

- Use `map` for transformation.
- Use `filter` for selecting a subset.
- Use `reduce` when it clearly expresses an aggregation.
- Use `for...of` for early exits, sequential async work, or complex control flow.

Do not choose a loop solely because of a generic micro-benchmark. Profile real performance-sensitive code first.

Both `T[]` and `Array<T>` are valid TypeScript. Prefer `T[]` for simple element types and `Array<T>` when it improves readability for complex types.

## Prefer object spread for immutable updates

```ts
const combined = { ...first, ...second };
```

`Object.assign` is also supported by the project's ES2022 target; use it only when mutation or its exact semantics are intentional.

## Export conventions

Components in this repository commonly use a default export in their implementation file and are re-exported as named public exports from the relevant barrel:

```ts
// rds-button.tsx
export default RdsButton;

// raaghu-elements/index.ts
export { default as RdsButton } from './rds-button/rds-button';
export type { RdsButtonProps } from './rds-button/rds-button';
```

Use `export type` and `import type` for type-only symbols where practical.

## Avoid unnecessary type assertions

Prefer narrowing, discriminated unions, and typed helper functions over `as any` or repeated casts. Use an assertion only when TypeScript cannot infer a fact that the code has already validated.

## Keep public types stable

Changing an exported prop interface, union, callback signature, or return type can be a breaking API change. Update declarations, stories, tests, README examples, and the changelog when modifying public types.
