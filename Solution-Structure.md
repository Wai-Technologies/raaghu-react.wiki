# Default Structure

```
@waiin/raaghu-react/                  ← root package (npm: @waiin/raaghu-react)
├── raaghu-elements/                  ← atoms: button, input, card, sidebar, appbar …
├── raaghu-components/                ← molecules: charts, kanban, details-pane, chat …
├── raaghu-layouts/                   ← app-shell, layout compositions (RdsCompAppShell, RdsCompLayout)
├── raaghu-react-themes/              ← design tokens, MUI light/dark themes, RaaghuThemeProvider
├── raaghu-pages/                     ← Vite demo app (client showcase, npm workspace)
├── utils/                            ← shared infra helpers (performance, accessibility, i18n, quality, test setup)
├── scripts/                         ← build/lint scripts (type declarations, SCSS governance checks)
├── stories/                          ← root-level Storybook intro/docs pages
├── tests/                            ← Jest setup and shared mocks
├── types/                            ← shared TypeScript declarations
└── .storybook/                       ← Storybook configuration (primary component documentation)
```

- **`raaghu-elements/`**: Fundamental, reusable UI elements — buttons, alerts, banners, cards, and more — customized for a cohesive, visually consistent interface. Each component follows the pattern `rds-{component}/rds-{component}.tsx` + `.scss` + `.stories.tsx` + `.test.tsx`.

- **`raaghu-components/`**: Higher-level, composite UI components built from elements — e.g. kanban boards, details panes, chat, chart components — intended for consistent, reusable front-end development across an application.

- **`raaghu-layouts/`**: App-shell and layout compositions (`RdsCompAppShell`, `RdsCompLayout`) that combine elements and components into full page structures.

- **`raaghu-react-themes/`**: The single source of truth for design tokens (`tokens/design-tokens.ts`), which get converted into CSS custom properties (`--rds-*`) and mirrored into MUI light/dark themes. Also hosts `RaaghuThemeProvider`, the one provider a consuming app needs to wrap around its root.

- **`raaghu-pages/`**: A Vite + React demo app (declared as an npm workspace) that imports components via `@raaghu/*` path aliases to showcase real page compositions, e.g. `DashboardPage.tsx` using `RdsCompAppShell`.

- **`utils/`**: Shared, non-component infrastructure helpers — `performance` (render-time monitoring, bundle size checks), `accessibility` (WCAG 2.1 AA helpers), `i18n` (8-locale i18next integration), `quality` (component quality validators), and `test` (Jest environment mocks). See `utils/README.md` for the full module list.

For the full theme pipeline, provider API, and component hierarchy diagrams, see [`docs/ARCHITECTURE_OVERVIEW.md`](https://github.com/Wai-Technologies/raaghu-react/blob/development/docs/ARCHITECTURE_OVERVIEW.md) in the repo — that file is kept in sync with the codebase and is the best source of truth if this page ever drifts again.
