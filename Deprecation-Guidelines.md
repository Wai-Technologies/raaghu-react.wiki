# Deprecation Guidelines

Deprecation gives consumers time to migrate before a public API is removed. These guidelines apply to components, props, events, exported types, utilities, and documented behavior.

The repository's detailed source of truth is [`docs/COMPONENT_DEPRECATION_POLICY.md`](https://github.com/Wai-Technologies/raaghu-react/blob/development/docs/COMPONENT_DEPRECATION_POLICY.md).

## Lifecycle

```text
Active → Deprecated → Removed
          minimum one minor release;
          removal only in a major release
```

- **Active:** Fully supported.
- **Deprecated:** Still works, but TypeScript, Storybook, documentation, and optionally a development warning direct consumers to a replacement.
- **Removed:** Deleted only as part of a major version release.

Prefer keeping a deprecation available until the next major release. Do not deprecate an API unless a supported replacement or migration path exists.

## Deprecating a prop

### 1. Add the replacement first

Add and document the new prop before marking the old one deprecated.

```tsx
export interface RdsExampleProps {
  text?: string;

  /**
   * @deprecated Use `text` instead. Planned for removal in v2.0.0.
   */
  primaryText?: string;
}
```

`@deprecated` is recognized by TypeScript-aware editors and declaration files.

### 2. Support both names during the migration window

Normalize the old and new APIs in one place. The replacement should take precedence if both are supplied:

```tsx
const RdsExample = ({
  text,
  primaryText,
  ...props
}: RdsExampleProps) => {
  const resolvedText = text ?? primaryText;

  return <span {...props}>{resolvedText}</span>;
};
```

Do not mark a prop as retained for compatibility unless it still reproduces its documented behavior.

### 3. Add a development warning when useful

For high-impact deprecations, warn once during development:

```tsx
let hasWarnedAboutPrimaryText = false;

function warnAboutPrimaryText(): void {
  if (!hasWarnedAboutPrimaryText) {
    hasWarnedAboutPrimaryText = true;
    console.warn(
      '[raaghu-react] `primaryText` is deprecated. ' +
      'Use `text` instead; `primaryText` will be removed in v2.0.0.',
    );
  }
}
```

Call the warning only when the deprecated API is used. Avoid logging on every render, and do not emit deprecation warnings in production builds.

Raaghu does not provide Fluent UI's `warnDeprecations` or `setWarningCallback` utilities.

### 4. Test both paths

Use behavior-focused tests for:

- The replacement API
- The deprecated API during the compatibility window
- Precedence when old and new values are both provided
- The development warning, if one exists

```tsx
it('supports the deprecated primaryText prop', () => {
  render(<RdsExample primaryText="Legacy text" />);
  expect(screen.getByText('Legacy text')).toBeInTheDocument();
});

it('prefers text when both props are provided', () => {
  render(
    <RdsExample
      text="Current text"
      primaryText="Legacy text"
    />,
  );

  expect(screen.getByText('Current text')).toBeInTheDocument();
});
```

Snapshot tests are optional and should not be the only verification. This repository does not require `.deprecated.test.tsx` filenames; keep related compatibility tests with the component unless separation materially improves clarity.

### 5. Update documentation

Update all relevant locations:

- Storybook description and controls
- README and wiki examples
- `CHANGELOG.md`
- A migration guide under `docs/migrations/` for non-trivial changes
- The current-deprecations register in `docs/COMPONENT_DEPRECATION_POLICY.md`

The notice should state:

- What is deprecated
- The supported replacement
- The release in which it became deprecated
- The planned removal version
- Any behavioral differences

## Deprecating a component

Add `@deprecated` to both the props interface and component:

```tsx
/**
 * @deprecated Use `RdsNewButton` instead.
 * Planned for removal in v2.0.0.
 */
export interface RdsOldButtonProps {
  // ...
}

/**
 * @deprecated Use `RdsNewButton` instead.
 * Planned for removal in v2.0.0.
 */
const RdsOldButton = (props: RdsOldButtonProps) => {
  // ...
};
```

Keep the old export working throughout the deprecation window. Add a visible warning to its Storybook documentation and provide before/after migration examples.

## Removing deprecated APIs

Only remove a public deprecated API in a major release.

Before removal:

1. Confirm it has remained available for at least one released minor version.
2. Confirm the replacement and migration guide are available.
3. Search the repository for remaining usages.
4. Remove compatibility code, tests, stories, and barrel exports.
5. Regenerate and check type declarations.
6. Add the removal under `### Removed` in `CHANGELOG.md`.
7. Move the entry from Current Deprecations to Removed Components in `docs/COMPONENT_DEPRECATION_POLICY.md`.
8. Run:

```bash
npm run type-check
npm test
npm run build
```

## Semantic versioning

- Adding a deprecation without removing functionality is normally a minor change.
- Removing a public API or changing its behavior incompatibly is a major change.
- Fixing documentation or an incorrect warning without changing behavior is normally a patch.

When uncertain, treat exported TypeScript declarations and documented behavior as public API.

## Current maintenance note

The policy register currently says there are no active deprecations, but the source already contains deprecated public props, including:

- `RdsBreadcrumbItem.url` → use `href`
- `RdsBreadcrumbItem.routePath` → use `href`

The register and changelog should be updated so the documentation matches the exported declarations.
