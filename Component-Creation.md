# Storybook

Through **Storybook** you can visualize and navigate around the features of Raaghu. Snippets for the elements allow you to test and design your UI faster and efficiently. You can further customize and extend Storybook to suit your project's needs — the `.storybook` directory contains configuration files, where you can customize Storybook's appearance, add addons, and more.

In Storybook, components are organized into **stories** to showcase their different states, variations, and use cases. Storybook provides a way to visually document and test your components in isolation. Button is a common example for creating stories.

Every story file follows a few conventions (see `CONTRIBUTING.md`):

- Import from `@storybook/react-vite` — **not** `@storybook/react`.
- Include `tags: ['autodocs', 'stable']` (or `'beta'` for new/experimental components).
- Use the CSF3 object syntax (`Meta` / `StoryObj`) — the older `Template.bind({})` pattern is deprecated and won't type-check against this project's Storybook version.

Create a `rds-{component}.stories.tsx` file next to the component. Here's the current pattern, based on the actual `rds-button.stories.tsx`:

```tsx
import type { Meta, StoryObj } from '@storybook/react-vite';
import RdsButton from './rds-button';

const meta: Meta<typeof RdsButton> = {
  title: 'Elements/Button',
  component: RdsButton,
  tags: ['autodocs', 'stable'],
  argTypes: {
    text: {
      control: 'text',
      description: 'The text to display on the button',
    },
    style: {
      control: 'select',
      options: ['filled', 'outlined', 'transparent'],
      description: 'The style of the button',
    },
    color: {
      control: 'select',
      options: ['primary', 'secondary', 'error', 'warning', 'info', 'success'],
      description: 'The color of the button',
    },
    size: {
      control: 'select',
      options: ['small', 'medium', 'large'],
      description: 'The size of the button',
    },
    disabled: {
      control: 'boolean',
      description: 'Whether the button is disabled',
    },
  },
};

export default meta;
type Story = StoryObj<typeof meta>;
```

<img width="1872" height="985" alt="image" src="https://github.com/user-attachments/assets/009fe243-dc1d-466b-b4b7-9c7152f870e8" />

Create multiple stories as plain exported objects — no template/bind step needed:

```tsx
export const Default: Story = {
  args: {
    text: 'Default Button',
    style: 'filled',
    color: 'primary',
    size: 'medium',
    disabled: false,
  },
};

export const Disabled: Story = {
  args: {
    text: 'Disabled Button',
    disabled: true,
  },
};
```

`RdsButton`'s current props also include `isLoading`, `shape` (`pill` | `rectangle`), `textCase`, `state`, `layout` (`icon+text` | `icon-only` | `text-only`), `showLeftIcon`, `showRightIcon`, `changeLeftIcon`, and `changeRightIcon` — see `raaghu-elements/rds-button/rds-button.stories.tsx` for the full, current example with all of them in use.

Run Storybook (`npm run storybook`) and you'll see your component's stories in the sidebar.

<img width="1538" height="918" alt="Screenshot 2026-07-16 175057" src="https://github.com/user-attachments/assets/cd4b9bab-5e12-470b-9d98-30e3626253e9" />

### Control

Control lets you tweak a component's props in Storybook without touching the source code — for `RdsButton`, this means changing its text, style, color, size, shape, and other props live, useful for testing different configurations and states.

The Controls panel in the Storybook UI shows every control declared in `argTypes`. For the current `RdsButton`, that's 14 controls: `text`, `style`, `color`, `size`, `disabled`, `isLoading`, `shape`, `textCase`, `state`, `layout`, `showLeftIcon`, `showRightIcon`, `changeLeftIcon`, `changeRightIcon`.

<img width="1526" height="835" alt="Screenshot 2026-07-16 175211" src="https://github.com/user-attachments/assets/08f59cdb-73da-47af-be58-48cffbf65a34" />

### Docs

Documentation is generated automatically via `@storybook/addon-docs` when a story has `tags: ['autodocs', ...]` set (as shown above). It renders a live canvas, an auto-generated usage code snippet, and a props table — all derived directly from your `argTypes` and `Default` story args, so it's always in sync with the actual component as long as `argTypes` stays accurate.
