# Chapter 024 - Scope Component CSS with Encapsulation

| [Course home](../README.md) | Previous: [Chapter 023 - Defer Non-Critical Views with Lazy Template Loading](./chapter-023-defer-non-critical-views-with-lazy-template-loading.md) | Next: [Chapter 025 - Use Global Styles, CSS Variables, and Style Organization](./chapter-025-use-global-styles-css-variables-and-style-organization.md) |

**Section:** Components, templates, and styling  
**Prerequisites:** Chapters 013 and 014.  
**Core idea:** Angular component styles are scoped by default so their selectors do not unintentionally affect unrelated components. Encapsulation controls how component CSS applies to its template and host.

## Why scope styles

If every stylesheet had global reach, a selector such as `.title` could unexpectedly change the title in another feature. Component-scoped styles reduce these collisions and make a component easier to move or reuse.

```css
/* In BookCardComponent styles */
.title {
  color: #173b70;
}
```

By default, Angular uses emulated encapsulation. It adds generated attributes to component elements and styles so the browser can keep the rule scoped. The DOM may contain generated attributes, but application code should not depend on their exact names.

## Set the host style with `:host`

The host is the custom element where the component is placed. `:host` targets that element from the component's stylesheet:

```css
:host {
  display: block;
  max-width: 32rem;
}

.card {
  border: 1px solid #cbd5e1;
  padding: 1rem;
}
```

This is useful because custom elements are inline by default unless styled otherwise. Use the host selector to set layout, display, or a host-level CSS variable.

## Encapsulation modes

Angular exposes encapsulation options through `ViewEncapsulation`:

```ts
import { Component, ViewEncapsulation } from '@angular/core';

@Component({
  selector: 'app-isolated-card',
  template: '<article class="card">Card</article>',
  styles: '.card { padding: 1rem; }',
  encapsulation: ViewEncapsulation.Emulated,
})
export class IsolatedCardComponent {}
```

- **Emulated:** the default behavior in typical Angular components; styles are scoped using generated attributes.
- **ShadowDom:** uses the browser's native Shadow DOM and its style boundary.
- **None:** component styles are added globally and can affect other parts of the app.

Use the default unless you have a clear reason to change it. `None` can create global style collisions. Shadow DOM can affect style inheritance and integration with global styles, so test it carefully.

## Style a host based on component state

Use component host metadata or class bindings to express a stateful class rather than reaching into a child component's internals:

```ts
@Component({
  selector: 'app-status-card',
  host: { '[class.is-warning]': 'warning' },
  template: '<p>Check the current status.</p>',
  styles: `
    :host { display: block; padding: 1rem; }
    :host(.is-warning) { border-inline-start: 0.25rem solid #b45309; }
  `,
})
export class StatusCardComponent {
  warning = true;
}
```

Another option is to let the parent pass a class or custom property as an intentional public styling hook. The component should own its internal markup styles.

## CSS custom properties can cross style boundaries

CSS custom properties inherit through the DOM and are a useful theming mechanism:

```css
:host {
  --card-accent: #2457a7;
}

.card-title {
  color: var(--card-accent);
}
```

A parent can set a public variable on the component host without needing to target its internal title selector. Document the variables that consumers are expected to customize.

## Common beginner mistakes

- **Assuming a child component's internal selector is global:** encapsulation intentionally scopes it.
- **Using `ViewEncapsulation.None` to fix every style issue:** it expands CSS globally and can cause collisions.
- **Styling generated Angular attributes:** those names are implementation details.
- **Trying to pierce component boundaries with deprecated deep selectors:** prefer host classes, CSS variables, or explicit component APIs.
- **Changing to Shadow DOM without testing inherited styles:** global typography and CSS reset behavior may differ.

## Quick questions with answers

1. **What is the default component style encapsulation?** Emulated encapsulation in typical Angular component setups.
2. **What does `:host` target?** The custom element that hosts the component.
3. **What is risky about `ViewEncapsulation.None`?** Its styles become global and can affect unrelated content.
4. **How can a parent theme a child without selecting its internal nodes?** Use a documented CSS custom property or a component input/class API.
5. **What does Shadow DOM provide?** A browser-native boundary for component markup and styles.

## Exercises with solved answers

### Exercise 1: style the component host

Make a component host render as a block with one rem of padding.

**Solution:**

```css
:host {
  display: block;
  padding: 1rem;
}
```

### Exercise 2: choose an encapsulation mode

A normal application card needs styles scoped to its own markup. Which mode should you keep?

**Solution:** Keep the default emulated encapsulation. There is no reason to make those styles global or introduce Shadow DOM for this case.

### Exercise 3: fix a parent styling dependency

A parent stylesheet targets `.book-card h2` inside a child component and the rule does not apply. Give two better design options.

**Solution:** Put the heading style in the child component stylesheet, or expose an intentional styling hook such as a CSS custom property or host class.

## Coding challenge: theme a reusable card

Create a card with a host-level accent color that a parent can override through a CSS custom property. Keep the card's internal title scoped.

**Solved solution:**

```ts
@Component({
  selector: 'app-themed-card',
  template: '<article class="card"><h2 class="title">{{ title }}</h2></article>',
  styles: `
    :host {
      display: block;
      --card-accent: #2457a7;
    }
    .card {
      border: 1px solid var(--card-accent);
      padding: 1rem;
    }
    .title {
      color: var(--card-accent);
    }
  `,
})
export class ThemedCardComponent {
  title = 'Reading goals';
}
```

The parent can set `--card-accent` on `<app-themed-card>` when it needs a different theme. The title selector stays inside the component stylesheet.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
