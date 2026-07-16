# Using Package

> **Pre-Requirements:**
> - [Node.js 20.19+ or 22.12+](https://nodejs.org/en) should be installed — required by Vite 7, which this project builds with. Node 18 reached end-of-life in April 2025 and is no longer supported.
> - npm 9+ (already included with Node 20+). This project uses **npm only** — Yarn is not required or supported.
> - Works with any bundler (Vite, Webpack, Next.js, CRA, etc.) — your project does **not** need to be set up with Vite specifically.

## Install NPM Package

```bash
npm install @waiin/raaghu-react
```

- For more information about the package, visit [@waiin/raaghu-react](https://www.npmjs.com/package/@waiin/raaghu-react)

> **Note:** Do not install the separate `@waiin/raaghu-react-themes` package. That package is legacy and frozen at v1.0.6 (last published March 2025) — all theming (design tokens, MUI light/dark themes, `RaaghuThemeProvider`) now ships bundled inside `@waiin/raaghu-react` itself.

## Import Styles and Add the Theme Provider

> Once the package is installed, import the styles and wrap your app with `RaaghuThemeProvider`:

```tsx
import '@waiin/raaghu-react/styles.css';
import { RaaghuThemeProvider, RdsButton } from '@waiin/raaghu-react';

function App() {
  return (
    <RaaghuThemeProvider defaultMode="light">
      <RdsButton label="Click me" />
    </RaaghuThemeProvider>
  );
}

export default App;
```

`RaaghuThemeProvider` wraps your app root once — it wires up the MUI theme, injects the `--rds-*` CSS custom properties, and handles light/dark mode. It initializes the mode from `localStorage` (key: `raaghu-theme`), falls back to the browser's `prefers-color-scheme`, then to the `defaultMode` prop. Supported modes are `'light'` and `'dark'`.

## How to Use?

- 1. Import the Component:

For example:

```tsx
import { RdsButton } from "@waiin/raaghu-react";
```

![image](https://github.com/user-attachments/assets/6bee40e4-6ebf-4d43-850e-491dbea2f882)

  - First, import the component inside your file before using it.

- 2. Using it Inside the Component:

![image](https://github.com/user-attachments/assets/56440ec6-3250-448d-9b95-90a83898ea7c)

  - The image above shows how to use the component. Make sure your app is wrapped in `RaaghuThemeProvider` (see above) so the component renders with the correct theme.

### Summary of Importing and Using

![image](https://github.com/user-attachments/assets/a74176d4-2f74-48ec-8041-18a5b8a600c1)

> If this screenshot still references `@waiin/raaghu-react-themes/build/styles/default.css`, ignore that line — use `import '@waiin/raaghu-react/styles.css'` and `RaaghuThemeProvider` as shown above instead.

### Where to go next

- [Getting Started](./Getting-Started) — running the source solution locally if you want to contribute or customize components directly.
- [Component usage](./Component-Usage) — usage patterns and best practices per component category.
