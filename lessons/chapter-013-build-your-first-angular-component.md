# Chapter 013 - Build Your First Angular Component

| [Course home](../README.md) | Previous: [Chapter 012 - Understand NgModules and Existing Module-Based Projects](./chapter-012-understand-ngmodules-and-existing-module-based-projects.md) | Next: [Chapter 014 - Organize Component Templates and Styles](./chapter-014-organize-component-templates-and-styles.md) |

**Section:** Components, templates, and styling  
**Prerequisites:** Chapters 011 and 012.  
**Core idea:** A component is a reusable UI unit. Angular component metadata describes its selector, template, styles, and template dependencies; its TypeScript class holds the state and behavior for that view.

## The parts of a component

A component usually has these parts:

1. A TypeScript class for the component's state and methods.
2. A selector that names the custom host element.
3. A template that describes the rendered HTML.
4. Optional styles that belong to the component.

For a small example, the template and styles can be inline:

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-book-card',
  template: `
    <article class="card">
      <h2>{{ title }}</h2>
      <p>{{ pageCount }} pages</p>
    </article>
  `,
  styles: `
    .card {
      border: 1px solid #cbd5e1;
      border-radius: 0.5rem;
      padding: 1rem;
    }
  `,
})
export class BookCardComponent {
  title = 'Small Worlds';
  pageCount = 280;
}
```

The selector `app-book-card` is used as a tag in another template. The template reads `title` and `pageCount` from the class. The style rule applies to the card's own markup.

## Use a component inside another component

In a standalone project, import the child component into the parent component metadata:

```ts
import { Component } from '@angular/core';
import { BookCardComponent } from './book-card.component';

@Component({
  selector: 'app-book-page',
  imports: [BookCardComponent],
  template: `
    <main>
      <h1>My books</h1>
      <app-book-card />
    </main>
  `,
})
export class BookPageComponent {}
```

The parent's `imports` list tells Angular which components its template can use. A frequent error is adding an import statement at the top of the TypeScript file but forgetting to include the component in the `imports` metadata array.

## Keep component responsibilities small

A good component has a clear view responsibility, such as showing a book card or editing a profile. It can own presentation state, such as whether a small details panel is open. Shared data access and behavior used by several screens often belongs in a service.

```text
BookPageComponent
  owns: page layout and selected filter
  uses: BookCardComponent for each book
  later uses: BookCatalogService to load data
```

Do not create a separate component for every HTML element. Create a component when it represents a meaningful UI part, has behavior of its own, or is reused.

## Naming and file organization

Use descriptive class names ending in `Component`, and selectors that clearly identify their purpose. The CLI can generate common files and tests. A typical component may include a TypeScript file, a template, a stylesheet, and a test file. Smaller components can keep templates or styles inline when that is clearer.

```text
book-card.component.ts
book-card.component.html
book-card.component.css
book-card.component.spec.ts
```

Generated names differ across project configuration. Consistency inside one project matters more than a particular suffix convention.

## Templates are not ordinary strings

The `template` field accepts an Angular template string, not arbitrary HTML that should be manually inserted into the page. Angular compiles the template and tracks its bindings. Keep template expressions simple and move multi-step work into class methods or derived state.

## Common beginner mistakes

- **Using the wrong selector:** parent template tag and selector must match.
- **Forgetting the standalone import:** include the child in the parent's `imports` metadata.
- **Putting server secrets in a component:** all browser code can be inspected.
- **Making one giant component:** split distinct sections with their own responsibility.
- **Changing the DOM manually:** use Angular state and template bindings for normal rendering.

## Quick questions with answers

1. **What does a component selector do?** It identifies the host element used to place the component in a template.
2. **Where should display state live?** Usually in the component class or a service, depending on who owns and shares it.
3. **How does a standalone parent use a child component?** Import it in the parent component metadata and use its selector in the template.
4. **Can component styles be inline?** Yes. They can also be stored in a separate stylesheet.
5. **When should you split a component?** When a part has a clear independent responsibility, behavior, or reuse opportunity.

## Exercises with solved answers

### Exercise 1: fix the missing import

`BookPageComponent` uses `<app-book-card />` but Angular reports an unknown element. What should you check?

**Solution:** Check that the `BookCardComponent` class is imported from the correct file and included in the parent's `imports` array. Also verify that its selector is `app-book-card`.

### Exercise 2: choose a component boundary

A list page repeats the same card markup for many books. What should become a component?

**Solution:** Extract the repeated card into a `BookCardComponent`, then render one card for each book. Later, pass each book into the card using an input.

### Exercise 3: choose inline or external files

Would a large multi-section page template be easier to maintain inline or in a separate template file?

**Solution:** A separate template file is usually easier to read and edit for a larger view. A short one-line template can remain inline.

## Coding challenge: build a reusable reading status card

Create a component that displays a book title, author, and current reading status. Add a style that gives the card spacing and a border.

**Solved solution:**

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-reading-card',
  template: `
    <article class="reading-card">
      <h2>{{ title }}</h2>
      <p>By {{ author }}</p>
      <p>Status: {{ status }}</p>
    </article>
  `,
  styles: `
    .reading-card {
      border: 1px solid #94a3b8;
      border-radius: 0.5rem;
      margin-block: 1rem;
      padding: 1rem;
    }
  `,
})
export class ReadingCardComponent {
  title = 'North Wind';
  author = 'Mira Stone';
  status = 'In progress';
}
```

The component is reusable as a unit. The next chapter moves its template and style into separate files, a common shape for larger components.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
