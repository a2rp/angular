# Chapter 027 - Understand Angular Directives

| [Course home](../README.md) | Previous: [Chapter 026 - Configure Component Host Elements and Attributes](./chapter-026-configure-component-host-elements-and-attributes.md) | Next: [Chapter 028 - Create Attribute Directives for Reusable Behavior](./chapter-028-create-attribute-directives-for-reusable-behavior.md) |

**Section:** Components, templates, and styling  
**Prerequisites:** Chapters 013 to 026.  
**Core idea:** A directive adds behavior or presentation to an element. A component is a directive that also has a template. Attribute directives change an existing element; structural behavior changes what is rendered.

## Directive categories

- **Components:** add a template and behavior, such as a book card.
- **Attribute directives:** change behavior or appearance on an existing element, such as a tooltip or highlight.
- **Structural directives:** add or remove portions of a template. Modern Angular also has built-in control-flow blocks such as `@if` and `@for`.

You can use more than one directive on an element if their behavior does not conflict. Be careful with structural behavior and DOM assumptions because a conditional element may not exist at every moment.

## Built-in attribute directives

Angular provides directives for common tasks. For example, `NgClass` can apply several classes based on state:

```ts
import { Component } from '@angular/core';
import { NgClass } from '@angular/common';

@Component({
  selector: 'app-book-status',
  imports: [NgClass],
  template: `
    <p [ngClass]="{ finished: isFinished, overdue: isOverdue }">
      {{ isFinished ? 'Finished' : 'In progress' }}
    </p>
  `,
})
export class BookStatusComponent {
  isFinished = false;
  isOverdue = true;
}
```

The directive must be available to the template. In a standalone component, import the directive. An older module-based component gets it from an imported Angular module such as `CommonModule`.

## Choose a dedicated binding when possible

For one class, a class binding is concise:

```html
<p [class.finished]="isFinished">Finished status</p>
```

For multiple conditional classes, `NgClass` can be useful. Use CSS class binding for a simple single-state class rather than a more general directive.

## Built-in structural directives in older templates

Existing Angular applications may use structural directives such as `*ngIf` and `*ngFor`. The asterisk syntax is shorthand for an embedded template. Newer Angular templates can use built-in blocks such as `@if` and `@for`, introduced in Chapter 020. When reading an older project, understand its directive syntax before migrating it.

```html
<!-- Common in existing projects -->
<p *ngIf="book">{{ book.title }}</p>

<!-- Built-in control flow in modern templates -->
@if (book) {
  <p>{{ book.title }}</p>
}
```

Do not use both syntaxes for the same purpose in one small example. Follow the version and style of the application you are maintaining.

## Import only what a template uses

Standalone components make dependencies visible in their `imports` array. This is useful when reading the component because it shows which directives and pipes its template needs.

```ts
@Component({
  selector: 'app-status',
  imports: [NgClass],
  template: '<p [ngClass]="classes">Ready</p>',
})
export class StatusComponent {
  classes = { active: true };
}
```

If Angular reports that a binding is unknown, check whether the relevant directive is imported and whether its selector is spelled correctly.

## When to create a custom directive

Create a directive when the same element behavior appears across several components and it does not need its own template. A reusable focus behavior or a consistent interaction hook may be appropriate. If the UI part has a layout or content of its own, a component may be clearer.

## Common beginner mistakes

- **Confusing a component with a plain directive:** a component has its own template.
- **Forgetting to import a standalone directive:** add it to the component `imports` array.
- **Using a general directive for a simple binding:** use `[class.name]` for one conditional class.
- **Copying legacy structural syntax into every new example:** use the convention supported by the current project.
- **Creating a directive for content that deserves its own view:** use a component when markup and layout are part of the behavior.

## Quick questions with answers

1. **What does a directive do?** It adds behavior or presentation to an element or template.
2. **How is a component different from a plain directive?** A component has its own template.
3. **What does `NgClass` do?** It applies classes based on a value or expression.
4. **What should a standalone component do to use `NgClass`?** Import `NgClass` from Angular common APIs.
5. **When is a custom directive appropriate?** When reusable behavior belongs on an existing element and does not need its own template.

## Exercises with solved answers

### Exercise 1: classify a feature

A reusable book card has a heading, image, and button. Is it a component or an attribute directive?

**Solution:** A component, because it has its own template and represents a UI region.

### Exercise 2: bind one class

Apply the class `selected` when `active` is true.

**Solution:**

```html
<article [class.selected]="active">Book</article>
```

### Exercise 3: fix an unknown directive

A standalone component uses `[ngClass]` but reports that the property is unknown. What should you check?

**Solution:** Import `NgClass` into the component's `imports` array, or import the relevant Angular module in a module-based app.

## Coding challenge: display dynamic status classes

Create a standalone component that displays a reading status and applies `finished` or `in-progress` using `NgClass`.

**Solved solution:**

```ts
import { Component } from '@angular/core';
import { NgClass } from '@angular/common';

@Component({
  selector: 'app-reading-status',
  imports: [NgClass],
  template: `
    <p [ngClass]="{ finished: finished, 'in-progress': !finished }">
      {{ finished ? 'Finished' : 'In progress' }}
    </p>
  `,
  styles: `
    .finished { color: #166534; }
    .in-progress { color: #1d4ed8; }
  `,
})
export class ReadingStatusComponent {
  finished = false;
}
```

The directive toggles classes from component state. If there were only one class, `[class.finished]="finished"` would be even simpler.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
