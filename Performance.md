# Performance

This page describes practical performance guidance for Raaghu React. If you identify a reproducible performance problem, report it through a [GitHub issue](https://github.com/Wai-Technologies/raaghu-react/issues) with a minimal example, browser details, and profiling evidence.

## Measure before optimizing

Avoid adding memoization based only on assumptions. Use the React DevTools Profiler or browser performance tools to identify expensive renders, large bundles, long tasks, or memory leaks first.

Optimize when measurements show a meaningful problem; unnecessary memoization adds complexity and can itself have a cost.

## Stable object and callback props

Creating an object or function during rendering is normally valid. It becomes relevant when:

- The value is passed to a memoized child whose render should be skipped.
- The value appears in a hook dependency array.
- A styling library performs expensive work based on reference identity.

For static values, declare them outside the component:

```tsx
const buttonSx = { backgroundColor: 'var(--rds-primary-main)' };

const App = () => <RdsButton sx={buttonSx} text="Save" />;
```

For values derived from component state, `useMemo` and `useCallback` are appropriate when profiling shows that stable references matter:

```tsx
const App = () => {
  const [color, setColor] = React.useState('red');

  const buttonSx = React.useMemo(
    () => ({ backgroundColor: color }),
    [color],
  );

  const toggleColor = React.useCallback(() => {
    setColor((current) => (current === 'red' ? 'blue' : 'red'));
  }, []);

  return (
    <>
      <RdsButton onClick={toggleColor} sx={buttonSx} text="Toggle color" />
    </>
  );
};
```

Do not prohibit `useMemo` merely because its cache is scoped to a component instance. Preventing unnecessary work during that instance's rerenders is its intended purpose.

> Raaghu does not export `memoizeFunction` from `@raaghu/react/lib/Utilities`. That import belongs to an older Fluent UI pattern and must not be used here.

## Prefer design tokens and component stylesheets

For reusable component styling, prefer the component SCSS file and `var(--rds-*)` design tokens over recreating large inline style objects:

```scss
.rds-example {
  color: var(--rds-text-primary);
  padding: var(--rds-spacing-sm);
}
```

Use MUI's `sx` prop for focused consumer overrides. Memoize an `sx` object only when reference stability has a measured benefit.

## Avoid unnecessary renders

- Keep state as close as possible to the component that owns it.
- Do not copy props into state unless synchronization is intentionally required.
- Use functional state updates when the next value depends on the previous value.
- Use `React.memo` only for components that rerender frequently with unchanged props and have meaningful render cost.
- Avoid effects that immediately update state when the value can be calculated during rendering.

## Lists and large datasets

- Use stable, data-derived keys rather than array indexes when list items can be reordered.
- Paginate or virtualize large tables and lists.
- Avoid sorting, filtering, or mapping large datasets repeatedly during rendering; memoize measured expensive transformations.
- Do not mutate arrays received through props.

## Clean up resources

Effects that register timers, observers, subscriptions, or event listeners must return cleanup functions:

```tsx
React.useEffect(() => {
  const observer = new ResizeObserver(handleResize);
  observer.observe(element);

  return () => observer.disconnect();
}, [element]);
```

This prevents duplicate work and resource leaks after rerenders or unmounts.

## Bundle-size checks

The repository uses `size-limit`. Run:

```bash
npm run size
```

Current budgets from `package.json` are:

| Entry | Limit |
|---|---:|
| Elements (all) | 500 kB |
| Components (all) | 500 kB |
| Themes | 50 kB |

The `Bundle Size` GitHub Actions workflow runs this command for relevant pull requests and posts a size report.

To keep bundles smaller:

- Import only the components and utilities you use.
- Avoid adding a dependency when a small existing utility is sufficient.
- Keep React and React DOM as peer dependencies.
- Confirm that new dependencies are tree-shakeable and justified.

## Runtime monitoring utilities

The package exports utilities from `utils/performance/index.ts`:

- `PerformanceMonitor` records durations and identifies slow measurements.
- `PerformanceTimingUtils` wraps `performance.now()` timing.
- `MemoryLeakDetector` tracks registered observers, listener cleanup callbacks, and timers.
- `BundleSizeAnalyzer` currently returns mock values and is a placeholder; do not use it for production bundle reporting. Use `npm run size` instead.

Example:

```ts
import {
  PerformanceMonitor,
  PerformanceTimingUtils,
} from '@waiin/raaghu-react';

PerformanceTimingUtils.startTimer('expensive-operation');
runExpensiveOperation();
PerformanceTimingUtils.endTimer('expensive-operation');

console.log(PerformanceMonitor.getMetrics());
```

Disable or clear measurements when they are no longer needed:

```ts
PerformanceMonitor.clearMetrics();
PerformanceMonitor.disable();
```
