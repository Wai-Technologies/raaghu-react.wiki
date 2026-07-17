# How to Contribute to Raaghu React

Thank you for contributing to the Raaghu Design System. Contributions may include bug fixes, components, tests, accessibility improvements, documentation, design-token work, and issue reports.

The repository is public. You do **not** need to complete an access form or wait for repository access to contribute. External contributors can fork the repository and open a pull request.

## 1. Read the project guidelines

Before starting:

- Read [`CONTRIBUTING.md`](https://github.com/Wai-Technologies/raaghu-react/blob/development/CONTRIBUTING.md).
- Read the [`CODE_OF_CONDUCT.md`](https://github.com/Wai-Technologies/raaghu-react/blob/development/CODE_OF_CONDUCT.md).
- Search [existing issues](https://github.com/Wai-Technologies/raaghu-react/issues) and pull requests.
- Discuss substantial changes through an issue before implementing them.

This project does not currently require a separate Contribution License Agreement.

## 2. Fork and clone the repository

External contributors should select **Fork** on GitHub, then clone their fork:

```bash
git clone https://github.com/<your-github-username>/raaghu-react.git
cd raaghu-react
git remote add upstream https://github.com/Wai-Technologies/raaghu-react.git
```

Repository collaborators with write access may clone the main repository directly:

```bash
git clone https://github.com/Wai-Technologies/raaghu-react.git
cd raaghu-react
```

## 3. Install dependencies

Raaghu React requires Node.js 20.19+ or 22.12+ and uses npm:

```bash
npm install
```

Useful development commands:

```bash
npm run storybook  # Storybook on port 6006
npm run dev        # Vite development server
npm test           # Jest unit tests
```

## 4. Create a branch from `development`

Update your local `development` branch:

```bash
git fetch upstream
git switch development
git pull upstream development
```

Create a focused feature or fix branch using the repository convention:

```bash
git switch -c user/<name>/<task>
```

Examples:

```text
user/sagar/add-sidebar-loading-state
user/sagar/fix-modal-focus
```

Use `user/`, not `users/`. Keep the task description lowercase and separate words with hyphens.

## 5. Make the change

Follow the project conventions:

- Elements use the `rds-` folder/class prefix.
- Higher-level components use `rds-comp-`.
- Use typed props and set the component `displayName`.
- Use `var(--rds-*)` design tokens instead of hardcoded colors and spacing.
- Add or update Storybook stories.
- Add Jest/Testing Library coverage, including `jest-axe`.
- Ensure interactive behavior works with a keyboard.
- Update documentation for public API changes.

See these wiki pages for details:

- [Component Creation](./Component-Creation)
- [Component Design](./Component-Design)
- [Coding Style](./Coding-Style)
- [Accessibility](./Accessibility)

## 6. Verify locally

Run checks relevant to your change:

```bash
npm run lint
npm run type-check
npm test
npm run build
```

For component or visual changes, also run:

```bash
npm run storybook
npm run test:storybook
npm run size
```

Fix new errors and warnings before opening the pull request.

## 7. Commit and push

Use a clear commit message:

```bash
git add .
git commit -m "feat(button): add loading state"
git push -u origin user/<name>/<task>
```

Do not commit generated build output, local configuration, secrets, or unrelated changes.

## 8. Open a pull request

Open the pull request against the main repository's **`development`** branch.

PR titles follow:

```text
type(scope): description
```

Examples:

```text
feat(button): add loading state
fix(modal): restore focus after closing
docs(wiki): update accessibility guidance
test(datepicker): add keyboard coverage
```

Use the repository's pull request template and include:

- A concise summary and motivation
- `Fixes #<issue-number>` or a related issue link
- The type of change
- Testing performed and reproduction instructions
- Screenshots or recordings for visible UI changes
- Documentation and migration details for public API changes

Complete the checklist in `.github/pull_request_template.md`.

## 9. Respond to review and CI

Maintainers may request changes. Push follow-up commits to the same branch; the pull request updates automatically.

Every PR may run:

- Unit and type checks
- Style governance
- Bundle-size checks
- Storybook tests
- Chromatic visual regression checks

Do not merge until required checks pass and the required reviewers approve the change.

## After merging

Once your pull request is merged, GitHub recognizes your contribution automatically. Thank you for helping improve Raaghu React.
