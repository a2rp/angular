# Chapter 025 - Use Global Styles, CSS Variables, and Style Organization

| [Course home](../README.md) | Previous: [Chapter 024 - Scope Component CSS with Encapsulation](./chapter-024-scope-component-css-with-encapsulation.md) | Next: [Chapter 026 - Configure Component Host Elements and Attributes](./chapter-026-configure-component-host-elements-and-attributes.md) |

**Section:** Components, templates, and styling  
**Prerequisites:** Chapters 006, 014, and 024.  
**Core idea:** Put truly shared rules in the global stylesheet, keep component layout close to its component, and use CSS custom properties for reusable design values and themes.

## What belongs in global styles

Global styles affect the document and can establish base typography, page defaults, and shared design tokens:

```css
/* src/styles.css */
:root {
  color-scheme: light;
  font-family: system-ui, sans-serif;
  --color-text: #1f2937;
  --color-surface: #ffffff;
  --color-accent: #2457a7;
  --space-2: 0.5rem;
  --space-4: 1rem;
}

body {
  margin: 0;
  color: var(--color-text);
  background: #f8fafc;
}
```

Keep global selectors intentional. A broad selector such as `button { ... }` can influence every button, including components that need a different treatment.

## Define design values once

CSS custom properties store reusable values. They can be read from global and component styles:

```css
.primary-button {
  color: white;
  background: var(--color-accent);
  padding: var(--space-2) var(--space-4);
}
```

If a value changes in one place, every consumer uses the new value. Use names that describe intent, such as `--color-accent`, rather than names that describe one current component, such as `--blue-for-the-book-card`.

## Keep component-specific rules local

```css
/* book-card.component.css */
:host {
  display: block;
}

.card {
  display: grid;
  gap: var(--space-2, 0.5rem);
  background: var(--color-surface, white);
  border: 1px solid #cbd5e1;
  border-radius: 0.75rem;
  padding: var(--space-4, 1rem);
}
```

The fallback after a custom property helps if the global token is not present. Keep the component's structural and internal styles near the component rather than collecting unrelated selectors in the global file.

## Theme by setting variables on a host

CSS custom properties inherit. A parent can set an intentional theme value on a component host:

```html
<app-reading-card class="compact-theme" />
```

```css
.compact-theme {
  --color-accent: #7c2d12;
  --space-4: 0.75rem;
}
```

The child component can consume those values without exposing its internal selectors. Document any variables that are meant to be part of a component's styling API.

## Organize shared styles

For a small app, one global stylesheet can be sufficient. As the design system grows, split shared tokens, base rules, and reusable utility classes into clear files and configure them through the workspace. Angular projects may use CSS, Sass, or another supported stylesheet preprocessor. Use one consistent approach and do not mix several systems without a reason.

```text
styles/
  _tokens.css
  _base.css
  _utilities.css
src/styles.css
```

The exact file structure depends on the build configuration. Sass partial syntax and imports are separate tooling details; the Angular component style model still applies.

## Respect responsive and user preferences

Global or component styles can use media queries for narrower screens and reduced motion preferences:

```css
.book-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1rem;
}

@media (max-width: 48rem) {
  .book-grid {
    grid-template-columns: 1fr;
  }
}
```

Prefer semantic CSS and responsive layout rules over checking screen width in component logic when CSS can handle the presentation.

## Common beginner mistakes

- **Placing all selectors globally:** component-specific rules can collide with other pages.
- **Repeating the same spacing values:** use design tokens for shared values.
- **Using unclear token names:** name a variable by its design role.
- **Expecting a CSS custom property to be a secure value:** CSS values are presentation, not secrets.
- **Adding broad resets without testing:** verify forms, headings, and focus styles after changing shared defaults.

## Quick questions with answers

1. **What is a good global style?** A shared font, base body rule, or design token used across the app.
2. **Where should a component card's internal layout go?** In that component's stylesheet.
3. **What does `var(--color-accent)` do?** It reads the value of the custom property named `--color-accent`.
4. **Can a parent set a CSS variable used by a child component?** Yes, custom properties inherit through the host element.
5. **Should a global reset be added without checking the app?** No. It can change native control and focus behavior.

## Exercises with solved answers

### Exercise 1: create spacing tokens

Define small and large spacing tokens and use the large token in a card.

**Solution:**

```css
:root {
  --space-small: 0.5rem;
  --space-large: 1.5rem;
}

.card {
  padding: var(--space-large);
}
```

### Exercise 2: choose global or component scope

Where should the page-wide body font go, and where should a unique `.book-card` grid go?

**Solution:** Put the body font in global CSS. Put the card grid in the book card component stylesheet.

### Exercise 3: add a fallback token

Use `--card-gap` with a fallback of `0.75rem`.

**Solution:**

```css
.card {
  gap: var(--card-gap, 0.75rem);
}
```

## Coding challenge: build a reusable theme token set

Create global accent and spacing tokens, then use them inside a component style. Add a compact variant that a parent can set on the component host.

**Solved solution:**

```css
/* Global stylesheet */
:root {
  --brand-accent: #2457a7;
  --card-space: 1rem;
}
```

```css
/* reading-card.component.css */
:host {
  display: block;
}

.card {
  border-inline-start: 0.25rem solid var(--brand-accent, #2457a7);
  padding: var(--card-space, 1rem);
}
```

```css
/* A page or feature stylesheet can theme the host */
app-reading-card.compact {
  --card-space: 0.5rem;
}
```

The global token provides the default. A specific host can override the spacing value without reaching into the card's internal markup.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
