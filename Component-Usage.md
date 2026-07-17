# Component Usage

This page covers the recommended way to consume Raaghu React components. For installation details, see [Using the Components Through Package](./Using-the-Components-Through-Package).

## Import the styles and theme provider

Import the package stylesheet once at the application entry point and wrap the application with `RaaghuThemeProvider`:

```tsx
import '@waiin/raaghu-react/styles.css';
import {
  RaaghuThemeProvider,
  RdsButton,
} from '@waiin/raaghu-react';

function App() {
  return (
    <RaaghuThemeProvider defaultMode="system">
      <RdsButton text="Save" />
    </RaaghuThemeProvider>
  );
}

export default App;
```

The provider synchronizes Raaghu CSS variables with the MUI theme and includes `CssBaseline`.

Supported theme modes are:

- `light`
- `dark`
- `system`

## Import components from the package root

Use named imports from `@waiin/raaghu-react`:

```tsx
import {
  RdsButton,
  RdsInput,
  RdsCard,
} from '@waiin/raaghu-react';
```

Do not import from internal source paths such as `raaghu-elements/...` or `raaghu-react-themes/src/...`. Internal paths are not part of the stable public API.

## Check the current API in Storybook

Use [Raaghu Storybook](https://react.raaghu.ai/) to review:

- Available components and stories
- Current prop names and accepted values
- Controls and default values
- Generated usage snippets
- Light and dark theme behavior
- Accessibility results

The exported TypeScript declarations and current Storybook stories are the source of truth. Avoid copying examples from old wiki revisions when their props differ from the installed package version.

## Pass typed props

Example using the current `RdsButton` API:

```tsx
<RdsButton
  text="Add item"
  style="filled"
  color="primary"
  size="medium"
  shape="rectangle"
  layout="icon+text"
  showLeftIcon
  changeLeftIcon="add"
  onClick={handleAdd}
/>
```

Example using `RdsInput`:

```tsx
const [name, setName] = React.useState('');

<RdsInput
  label="Name"
  value={name}
  onChange={(event) => setName(event.target.value)}
  isMandatory
/>;
```

Let TypeScript report unsupported or misspelled props rather than suppressing errors with `any`.

## Compose components

Prefer normal React composition:

```tsx
<RdsCard>
  <RdsInput label="Project name" />
  <RdsButton text="Create project" />
</RdsCard>
```

Use `children` and documented component slots rather than modifying internal DOM or querying for internal class names.

## Events

Use the component's documented React callbacks:

```tsx
<RdsButton
  text="Delete"
  onClick={(event) => {
    event.preventDefault();
    deleteItem();
  }}
/>
```

Do not attach native DOM listeners to component internals. If an application-level listener is necessary, add it in an effect and remove it during cleanup.

## Styling and customization

Prefer component variants and design-system props first. For focused overrides, use supported `className`, `style`, or MUI `sx` props:

```tsx
<RdsButton
  className="project-form__submit"
  sx={{ marginInlineStart: 2 }}
  text="Submit"
/>
```

Use logical CSS properties such as `marginInlineStart` to support both LTR and RTL layouts.

Do not depend on internal MUI or Raaghu class names unless the class is explicitly documented as public. Internal markup and classes may change.

## Theme controls

Use `useRaaghuTheme` inside the provider when the application needs a theme switcher:

```tsx
import { useRaaghuTheme } from '@waiin/raaghu-react';

function ThemeToggle() {
  const { mode, setMode, toggleMode, isDark } = useRaaghuTheme();

  return (
    <RdsButton
      text={isDark ? 'Use light theme' : 'Use dark theme'}
      onClick={toggleMode}
      aria-label={`Current theme: ${mode}`}
    />
  );
}
```

The provider also supports controlled `mode`, `defaultMode`, `onModeChange`, `initializeOnMount`, and `brandOverrides`.

## Accessibility

- Provide visible labels for form controls.
- Add `aria-label` to icon-only buttons.
- Do not nest interactive controls, such as a button inside another button.
- Test keyboard navigation and visible focus.
- Do not rely on color alone for status or validation.

See [Accessibility](./Accessibility) for the complete requirements.

## Root element overrides

Raaghu React does **not** currently provide a universal `as` prop or an exported `<Link />` component. Do not use examples such as:

```tsx
// Not a supported Raaghu API
<Link as={Route} />
```

Some underlying MUI components support a `component` prop, but many Raaghu wrappers intentionally omit it from their public types. Use it only when the specific exported component documents and types that capability.

For navigation, use the router's own link component and style or compose it as required:

```tsx
import { Link } from 'react-router-dom';

<Link to="/settings">Settings</Link>;
```

Always preserve correct semantics: links navigate and buttons perform actions.

## Version compatibility

This package declares React and React DOM as peer dependencies and supports React 19 only:

```text
react: ^19.0.0
react-dom: ^19.0.0
```

Consuming applications must be on React 19. React 18 is not supported on this release line; use the dedicated React 18 branch/release line if you need React 18.

When upgrading `@waiin/raaghu-react`, review the package changelog and test affected components in Storybook or the consuming application.
