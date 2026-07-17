## Favor composition over inheritance

Even with the `class` keyword available in JavaScript, stay away from inheritance as a model for extending functionality. Inheritance forces a single linear path within which to extend functionality — functionality from different aspects or domains gets added at arbitrary points along that path, and eventually the subclass's responsibilities get muddied. A composition model lets each composed unit focus on its own purpose without compromising flexibility, and each unit is easier to test in isolation than a subclass mixed with multiple responsibilities.

Inheritance also doesn't compose well with hooks-based function components.

In this codebase, every component in `raaghu-elements/` and `raaghu-components/` is a function component — there are no class components (`extends React.Component`) anywhere in the library.

## Prefer function components

React hooks (state, effects, refs, etc.) let you use most React features without writing a class, with better reusability and composability of behavior. All new components should be function components using hooks — this is not just a recommendation here, it's the current 100%-consistent convention across the codebase.

## Ref usage

React's `ref` prop behaves differently depending on the target:

- For intrinsic/native elements such as `<div>` or `<a>`, it returns the underlying DOM element.
- For class components, it exposes the class instance and its public API (not used in this codebase).
- For function components (pre-React 19), `ref` returns nothing by default unless the component uses `React.forwardRef` to expose a reference to its root DOM element or an imperative handle.

This project's `peerDependencies` require React `^19.0.0` (React 19 only). On React 19, function components can accept `ref` as a plain prop without wrapping in `forwardRef`. Many existing components in this codebase still use `React.forwardRef`, which remains fully supported in React 19, so that usage is retained; new components may accept `ref` as a plain prop instead. See `rds-comp-date-and-time-picker.tsx` for a real `forwardRef` example:

```tsx
const CustomDateRangeLayout = React.forwardRef<
  HTMLDivElement,
  {
    children: React.ReactNode;
    selectedPreset: string;
    onPresetSelect: (preset: DateRangePreset) => void;
  }
>((props, ref) => {
  // ...
});
```

## Exposing an imperative API

There are limited legitimate cases where a component needs to expose more than just its root DOM node via ref — e.g. exposing a `focus()` method, or reading the current value of an uncontrolled input.

This codebase does **not** use a custom `componentRef`/`IRefObject`/`initializeComponentRef` abstraction (that pattern belongs to Fluent UI, not `raaghu-react` — there is no such utility exported from this package). Instead, use plain React APIs directly:

```tsx
interface FooHandle {
  focus(): void;
  otherMethod(): number;
  readonly someValue: string;
}

interface FooProps extends React.RefAttributes<FooHandle> {
  // component props here
}

const Foo = React.forwardRef<FooHandle, FooProps>((props, ref) => {
  React.useImperativeHandle(ref, () => ({
    focus: () => {
      /* do stuff to focus */
    },
    otherMethod: () => {
      /* do stuff */
      return 0;
    },
    get someValue() {
      /* return value here */
      return '';
    },
  }));

  return <div>...</div>;
});
```

Consuming code creates a ref with `React.useRef` and passes it directly as `ref` — there's no separate `componentRef` prop convention to remember:

```tsx
const Example: React.FunctionComponent = () => {
  const fooRef = React.useRef<FooHandle>(null);

  React.useEffect(() => {
    fooRef.current?.focus();
    console.log(fooRef.current?.someValue);
  }, []);

  return <Foo ref={fooRef} />;
};
```
