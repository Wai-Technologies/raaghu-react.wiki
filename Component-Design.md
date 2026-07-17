# Component Design

This page defines the expected design and API conventions for new Raaghu React elements and components.

## Build small components and compose them

Prefer focused building blocks over one component that owns unrelated rendering, state, and behavior. Complex components should compose elements, hooks, and small internal helpers.

- `raaghu-elements/` contains fundamental UI building blocks.
- `raaghu-components/` contains higher-level compositions.
- `raaghu-layouts/` contains page and application-shell compositions.

Extract a subcomponent when it has an independent responsibility, can be tested separately, or is reused. Do not split a simple render tree merely to reduce line count.

## Component file structure

Follow the existing colocated structure:

```text
rds-{component}/
├── rds-{component}.tsx
├── rds-{component}.scss
├── rds-{component}.stories.tsx
├── rds-{component}.test.tsx
└── rds-{component}.figma.tsx       # optional
```

Higher-level components use the `rds-comp-` prefix.

Keep the props interface beside the component by default:

```tsx
export interface RdsExampleProps {
  text?: string;
  disabled?: boolean;
}
```

Extract a `.types.ts` file only when the public contract is large or shared across multiple implementation files. Separate type files are not mandatory in this repository.

## Public props and native behavior

When wrapping an MUI or native element, extend its props and omit only genuine conflicts:

```tsx
import type { ButtonProps } from '@mui/material';

export interface RdsExampleButtonProps
  extends Omit<ButtonProps, 'variant' | 'component'> {
  text?: string;
  style?: 'filled' | 'outlined' | 'transparent';
}
```

Forward remaining supported props to the semantic root so consumers can provide:

- `id`
- `className`
- `style` and/or MUI `sx`
- `aria-*` and `data-*`
- native event handlers and other valid root attributes

Merge consumer values without losing internal behavior:

```tsx
const RdsExample = ({ className, onClick, ...props }: RdsExampleProps) => {
  const handleClick = (event: React.MouseEvent<HTMLButtonElement>) => {
    // Internal behavior first, when applicable.
    onClick?.(event);
  };

  return (
    <button
      {...props}
      className={clsx('rds-example', className)}
      onClick={handleClick}
    />
  );
};
```

Be deliberate about spread order. A late `{...props}` can accidentally replace an internal class, handler, role, or accessibility attribute.

> Raaghu does not provide Fluent UI's `getNativeProps` utility. Use typed MUI/native props and normal React prop forwarding.

## Accessibility and interaction

Use semantic HTML and MUI primitives wherever possible. Every interaction must work with keyboard, mouse, and touch.

- Add an accessible name to every control.
- Add `aria-label` to icon-only buttons.
- Do not create clickable `<div>` or `<span>` elements when a `<button>` or `<a>` is appropriate.
- Preserve visible focus.
- Expose disabled, expanded, selected, checked, invalid, and busy states correctly.
- Test keyboard behavior and run `jest-axe`.

See the [Accessibility](./Accessibility) page for the complete checklist.

## Prop naming

- Component names use PascalCase: `RdsButton`, `RdsCompKanbanBoard`.
- Props use camelCase.
- Element prop interfaces use `RdsXxxProps`.
- Component prop interfaces use `RdsCompXxxProps`.
- Event callbacks use `onX`, such as `onChange`, `onClose`, or `onItemSelect`.
- Boolean names should describe the `true` state clearly: `disabled`, `isLoading`, `showLeftIcon`, `open`.

Do not force every boolean into a negative name such as `hidden` or `unselected`. Choose the clearest API and document its default value.

Use narrow unions when valid options are known:

```ts
type ButtonSize = 'small' | 'medium' | 'large';
```

## Children, slots, and custom rendering

Prefer composition through `children` or explicitly named `ReactNode` slots:

```tsx
interface CardProps {
  children: React.ReactNode;
  header?: React.ReactNode;
  footer?: React.ReactNode;
}
```

Use a typed render callback only when the consumer needs runtime context:

```ts
interface Column<Row> {
  key: keyof Row;
  renderCell?: (row: Row) => React.ReactNode;
}
```

There is no shared `IRenderFunction` abstraction in Raaghu. Avoid untyped callbacks with multiple `any` parameters.

## Refs and imperative APIs

Function components and hooks are the project convention. Use `useRef` for local references. On React 19 a function component can accept `ref` as a plain prop; `forwardRef` also remains supported and is still used by existing components to expose their root element:

```tsx
const RdsExampleInput = React.forwardRef<HTMLInputElement, RdsExampleInputProps>(
  (props, ref) => <input ref={ref} {...props} />,
);
```

Use `useImperativeHandle` only when a component has a justified imperative API such as `focus()` or grid actions. Type that handle explicitly and keep it minimal.

Do not use string refs, class-component ref patterns, or a custom `componentRef` abstraction.

## Lists and keys

Use a stable identifier from the data:

```tsx
{items.map((item) => (
  <Item key={item.id} item={item} />
))}
```

Avoid array indexes when items can be inserted, removed, filtered, or reordered. Index keys are acceptable only for truly static lists with no item state.

Inline mapping is valid. Extract an item component when it has meaningful behavior, state, rendering cost, or reuse—not merely because it appears inside `map`.

## Root-element overrides

Raaghu does not have a project-wide `as` or `component` prop convention. Do not advertise polymorphism unless the wrapper preserves:

- Correct prop inference for the selected root
- The corresponding ref type
- Semantic and accessible behavior
- MUI's polymorphic typing where applicable

Prefer a predictable semantic root unless multiple root elements are a real product requirement.

## Events and effects

Prefer React event props. Use native listeners only for window/document-level behavior that React cannot express conveniently.

Always clean up listeners, observers, timers, subscriptions, and requests:

```tsx
React.useEffect(() => {
  window.addEventListener('resize', handleResize);

  return () => {
    window.removeEventListener('resize', handleResize);
  };
}, []);
```

Raaghu does not provide Fluent UI's `EventGroup` class.

## State management

- Keep state close to the component that owns it.
- Use props for controlled state and callbacks for changes.
- Support controlled and uncontrolled modes only when the use case requires both.
- Use `useState`/`useReducer` for values that affect rendering.
- Use `useRef` for mutable values that must persist but should not trigger rendering.
- Do not call `forceUpdate`.
- Avoid mutable global or singleton component state.
- Cancel requests and release resources when their owning component unmounts.

Static constants may live at module scope:

```ts
const DEFAULT_DELAY = 300;
```

## Styling and class names

Root and internal class names use the Raaghu BEM convention:

```scss
.rds-example { }
.rds-example__icon { }
.rds-example--disabled { }

.rds-comp-example { }
.rds-comp-example__header { }
```

- Merge a consumer-provided `className` with the internal root class.
- Keep component styles scoped to that component.
- Use `var(--rds-*)` design tokens rather than hardcoded colors or spacing.
- Do not use Fluent/Fabric `ms-*` classes or Fabric SCSS mixins.
- Keep SCSS nesting shallow.

## RTL design

RTL support is a design requirement, but it is not yet consistently implemented across the existing library. New and modified components should:

- Prefer logical properties such as `margin-inline-start`, `padding-inline`, `inset-inline-end`, and `border-start-start-radius`.
- Avoid hardcoded left/right positioning when the meaning is start/end.
- Mirror directional icons where appropriate.
- Verify the component under `dir="rtl"`.

Do not use old Fabric RTL macros; they are not part of this project.

## Public API and semantic versioning

Treat exported props, callbacks, unions, slots, ref handles, and behavior as the public contract.

- Removing or changing an existing public contract may require a major release.
- Adding an optional backward-compatible capability is normally minor.
- An internal fix with no API change is normally patch-level.

When changing a public API, update:

- The implementation and barrel exports
- Type declarations
- Storybook stories and controls
- Unit and accessibility tests
- README/wiki examples
- `CHANGELOG.md`

## Definition of done

A new component should include:

- Typed props and `displayName`
- Scoped SCSS using Raaghu tokens
- A typed Storybook file with `autodocs` and status tags
- Representative stories and interaction coverage
- Jest/Testing Library tests
- A `jest-axe` accessibility test
- Keyboard behavior tests where applicable
- Export from the appropriate barrel
- Verification in light and dark themes
