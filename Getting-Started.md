## Running the Solution

This page covers running the `raaghu-react` source repository itself — for using the published package in your own app instead, see [Using Package](./Using-the-Components-Through-Package).

### Prerequisites

See [Setup Your Development Environment](./Home#setup-your-development-environment) — Node.js 20.19+/22.12+ and npm 9+.

### Clone and install

```bash
git clone https://github.com/Wai-Technologies/raaghu-react.git
cd raaghu-react
npm install
```

This installs dependencies for the root package and the `raaghu-pages` workspace in one step (declared via `"workspaces": ["raaghu-pages"]` in `package.json`).

### Run the demo app (Vite dev server)

```bash
npm run dev
```

Starts the Vite dev server for the root package.

To run the `raaghu-pages` demo app specifically (a Vite app that showcases `RdsCompAppShell` and other layouts):

```bash
npm run pages:dev
```

### Run Storybook

```bash
npm run storybook
```

Starts Storybook on port `6006` — this is the primary way to browse and test individual elements/components in isolation.

```bash
npm run build-storybook
```

Generates a static production build of Storybook.

### Run tests

```bash
npm run test              # Jest unit tests
npm run test:watch        # Jest in watch mode
npm run test:coverage     # Jest with coverage report
npm run test:storybook    # Vitest-based Storybook interaction tests
```

### Build

```bash
npm run build          # builds the library (Vite build + type declarations)
npm run pages:build    # builds the raaghu-pages demo app
```

### Lint and type-check

```bash
npm run lint
npm run type-check
```

### Other useful scripts

| Script | Purpose |
|---|---|
| `npm run clean` | Removes `node_modules`, `dist`, `storybook-static`, `package-lock.json` |
| `npm run clean:install` | Runs `clean` then reinstalls |
| `npm run preview` | Previews the production build locally |

See `package.json` → `scripts` for the full, up-to-date list.

### Note on the Raaghu CLI

If you're building against a **commercial ABP/ASP.NET Zero backend**, a separate paid Raaghu CLI (`Waiin.Raaghu.Cli`, a .NET global tool) exists for scaffolding that integration — see [raaghu.ai/cli](https://raaghu.ai/cli) for details. It is unrelated to using this open-source `raaghu-react` repo or npm package, and is not required for anything on this page.
