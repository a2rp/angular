# Chapter 014 - Organize Component Templates and Styles

| [Course home](../README.md) | Previous: [Chapter 013 - Build Your First Angular Component](./chapter-013-build-your-first-angular-component.md) | Next: [Chapter 015 - Display Values with Interpolation](./chapter-015-display-values-with-interpolation.md) |

**Section:** Components, templates, and styling  
**Prerequisites:** Chapter 013.  
**Core idea:** Small components can keep markup and CSS inline. As a view grows, external HTML and CSS files make the component easier to scan, edit, and review.

## Inline and external component files

The component decorator can contain a `template` string and `styles`, or point to files with `templateUrl` and `styleUrl`:

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-book-card',
  templateUrl: './book-card.component.html',
  styleUrl: './book-card.component.css',
})
export class BookCardComponent {
  title = 'North Wind';
}
```

The relative paths are resolved from the component TypeScript file. Some Angular versions or project styles use `styleUrls` with an array instead of the singular `styleUrl`. Follow the syntax supported by the project's Angular version and generator.

## Write the external template

`book-card.component.html`:

```html
<article class="book-card">
  <h2>{{ title }}</h2>
  <p>A short description of this book.</p>
</article>
```

The template can span many lines without making the TypeScript file difficult to navigate. Angular template syntax still works in this file, including interpolation, bindings, control flow, and child component selectors.

## Write the component stylesheet

`book-card.component.css`:

```css
.book-card {
  display: grid;
  gap: 0.5rem;
  border: 1px solid #cbd5e1;
  border-radius: 0.75rem;
  padding: 1rem;
}

.book-card h2 {
  margin: 0;
}
```

By default, Angular scopes component styles so the component's selectors do not normally style unrelated components. Global styles are configured separately and are useful for shared tokens and document defaults.

## Keep related files together

Put a component's class, template, styles, and tests in a nearby folder or with a consistent file prefix. This makes it easier to find all parts of a feature. The Angular CLI can generate this structure for you.

```text
book-card/
  book-card.component.ts
  book-card.component.html
  book-card.component.css
  book-card.component.spec.ts
```

For a tiny component whose template is one short line, inline markup can be clearer. For a long template, external files usually make diffs and formatting easier. Choose based on readability, not a rule that every component must have a particular number of files.

## Global stylesheet versus component stylesheet

Use the global stylesheet for page-wide defaults such as font family, base background, and design tokens. Use component styles for selectors that describe the component's own layout and appearance.

```css
/* Global stylesheet */
:root {
  --brand-color: #2457a7;
  --content-gap: 1rem;
}

/* Component stylesheet */
.book-card {
  border-color: var(--brand-color);
  gap: var(--content-gap);
}
```

Do not rely on a global rule to reach deep into another component's internal markup. Expose intentional styling through inputs, host classes, CSS custom properties, or a shared design system.

## Common beginner mistakes

- **Using the wrong relative path:** file URLs are relative to the component TypeScript file.
- **Using syntax unsupported by the project version:** check generated metadata style such as `styleUrl` or `styleUrls`.
- **Putting all app CSS in a single global file:** component-specific styles belong near their component.
- **Duplicating global resets in every component:** shared defaults should be centralized.
- **Assuming component CSS can style every child component internals:** encapsulation intentionally limits selector reach.

## Quick questions with answers

1. **What does `templateUrl` point to?** An external HTML template for the component.
2. **What does `styleUrl` point to?** An external stylesheet for the component in projects that support this metadata form.
3. **When are inline templates useful?** For very small templates that are easier to read beside the component class.
4. **Where should a shared font rule go?** In a global stylesheet.
5. **Where should card-specific layout go?** In the card component's stylesheet.

## Exercises with solved answers

### Exercise 1: split a large inline template

The template is 90 lines long and crowds the component logic. What is a maintainable change?

**Solution:** Move the markup into an HTML file and reference it with `templateUrl`. Keep component-only styles in a nearby CSS file.

### Exercise 2: choose stylesheet location

Where should a one-off `.book-card` rule go: global CSS or the book card component stylesheet?

**Solution:** The component stylesheet, because it describes the book card's own presentation.

### Exercise 3: explain a missing style

The selector path is `./book-card.css`, but the file is actually named `book-card.component.css`. What is wrong?

**Solution:** The `styleUrl` does not match the actual file name. Correct the relative path or rename the file consistently.

## Coding challenge: split a card into three files

Create a component class, template file, and stylesheet for a reading card that displays its title and status.

**Solved solution:**

`reading-card.component.ts`:

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-reading-card',
  templateUrl: './reading-card.component.html',
  styleUrl: './reading-card.component.css',
})
export class ReadingCardComponent {
  title = 'North Wind';
  status = 'In progress';
}
```

`reading-card.component.html`:

```html
<article class="reading-card">
  <h2>{{ title }}</h2>
  <p>Status: {{ status }}</p>
</article>
```

`reading-card.component.css`:

```css
.reading-card {
  border: 1px solid #94a3b8;
  border-radius: 0.5rem;
  padding: 1rem;
}
```

The component metadata connects the three files. Keep the extension and file path consistent with the actual generated workspace.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
