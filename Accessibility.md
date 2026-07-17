# Accessibility

Raaghu React components should meet **WCAG 2.1 Level AA** requirements. Accessibility must be considered during design, implementation, Storybook review, and automated testing.

Automated tools help find common problems, but they do not replace keyboard and screen-reader testing.

## Semantic HTML

Use the native element that matches the interaction:

- Use `<button>` for actions.
- Use `<a href="...">` for navigation.
- Use `<input type="checkbox">` with a `<label>` for checkboxes.
- Use headings, lists, tables, and landmarks according to their meaning.

Do not use a `<div>` or `<span>` as a button when a native `<button>` works. Native controls provide keyboard behavior, focus handling, roles, states, and high-contrast support automatically.

If an interactive non-native element is unavoidable, it must include the correct role, keyboard handling, and focus behavior:

```tsx
<div
  role="button"
  tabIndex={0}
  onClick={activate}
  onKeyDown={(event) => {
    if (event.key === 'Enter' || event.key === ' ') {
      event.preventDefault();
      activate();
    }
  }}
>
  Activate
</div>
```

Prefer replacing this pattern with a real `<button>` whenever possible.

## Color and contrast

- Normal text must have a contrast ratio of at least **4.5:1**.
- Large text must have a contrast ratio of at least **3:1**.
- UI controls, meaningful graphics, focus indicators, and component states must have sufficient non-text contrast.
- Color must not be the only way to communicate status, validation, selection, or errors.

Use Raaghu design tokens (`var(--rds-*)`) rather than hardcoded colors, and verify both light and dark themes.

> Current limitation: Storybook's `color-contrast` accessibility check is disabled in `.storybook/preview.ts`. Do not treat a clean Storybook Accessibility panel as proof that contrast is correct; verify contrast separately until that check is enabled.

## Forced-colors and high-contrast modes

Internet Explorer 11 and the obsolete `-ms-high-contrast` media query are not supported by this project. Use semantic elements first, then the modern forced-colors media query only when additional adjustments are necessary:

```scss
@media (forced-colors: active) {
  .rds-example:focus-visible {
    outline: 2px solid CanvasText;
  }
}
```

Use CSS system colors such as `Canvas`, `CanvasText`, `ButtonText`, `Highlight`, and `HighlightText` inside forced-colors rules.

- Do not remove visible focus outlines.
- Do not rely on background images for icons required to understand or operate a control.
- Ensure selected, invalid, disabled, and focused states remain distinguishable without color alone.

## Accessible names and descriptions

Every interactive control must have an accessible name.

- Prefer visible text or an associated `<label>`.
- Add `aria-label` to icon-only buttons.
- Use `aria-labelledby` when existing visible text should provide the name.
- Use `aria-describedby` for supporting instructions or error text.
- Decorative icons should use `aria-hidden="true"` when appropriate.

```tsx
<RdsIconButton aria-label="Delete item">
  <DeleteIcon aria-hidden="true" />
</RdsIconButton>
```

Use ARIA only when native HTML cannot express the required semantics. Do not add a redundant or conflicting role to a native element.

## Keyboard and focus

All functionality must be usable without a mouse:

- `Tab` and `Shift+Tab` move through controls in a logical order.
- `Enter` and/or `Space` activate controls according to their native behavior.
- Arrow keys, `Home`, `End`, and `Escape` follow the applicable ARIA Authoring Practices for composite widgets.
- Focus remains visible in light, dark, and forced-colors modes.
- Dialogs move focus inside when opened, contain focus while active, and restore focus to the trigger when closed.
- Disabled controls expose the correct disabled state and cannot be activated.
- Do not use a positive `tabIndex`.

Test focus order after dynamically adding, removing, opening, or closing content.

## Screen readers and dynamic content

Test meaningful workflows with current assistive technology, such as:

- NVDA with Firefox or Chrome on Windows.
- Narrator with Microsoft Edge on Windows.
- VoiceOver with Safari on macOS or iOS.

Use `aria-live="polite"` for non-urgent status updates and `role="alert"`/assertive announcements only for urgent information. Avoid announcing content that is already communicated through focus.

Visually hidden text may be used when an accessible name or instruction cannot be visible, but it should remain available to assistive technologies and must not be hidden with `display: none` or `visibility: hidden`.

## Automated testing

New component test files should include a `jest-axe` accessibility test:

```tsx
import { axe } from 'jest-axe';

describe('Accessibility', () => {
  it('has no automated accessibility violations', async () => {
    const { container } = render(<RdsButton text="Save" />);
    const results = await axe(container);
    expect(results).toHaveNoViolations();
  });
});
```

Run the Jest test suite:

```bash
npm test
```

Storybook includes `@storybook/addon-a11y`, so use the **Accessibility** panel while developing:

```bash
npm run storybook
```

> Current limitation: `.storybook/preview.ts` sets `a11y.test` to `off`, so Storybook accessibility checks do not currently fail CI. Jest/`jest-axe` tests are the active automated coverage, and manual testing is still required.

## Shared utilities

`utils/accessibility/index.ts` contains WCAG 2.1 AA reference utilities and constants, including:

- `FocusManager`
- `ScreenReaderUtils`
- `ColorContrastUtils`
- `AccessibilityValidator`
- ARIA roles, properties, and keyboard-key constants

These utilities are currently reference implementations and are not automatically applied to every component. Use native platform behavior first and reuse these helpers only when they fit the component's requirements.

## Review checklist

Before submitting a component:

- Verify semantic HTML and accessible names.
- Test all interactions using only the keyboard.
- Check visible focus and focus restoration.
- Test light, dark, and forced-colors modes.
- Check text zoom and responsive layouts.
- Run `jest-axe` and inspect Storybook's Accessibility panel.
- Test the primary workflow with at least one screen reader.
- Confirm errors and state changes are not communicated by color alone.
