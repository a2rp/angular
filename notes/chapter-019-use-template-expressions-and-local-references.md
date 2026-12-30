# Chapter 019 - Use Template Expressions and Local References

| [Course home](../README.md) | Previous: [Chapter 018 - Connect View and State with Two-Way Binding](./chapter-018-connect-view-and-state-with-two-way-binding.md) | Next: [Chapter 020 - Control Template Flow with if, for, and switch](./chapter-020-control-template-flow-with-if-for-and-switch.md) |

**Section:** Components, templates, and styling  
**Prerequisites:** Chapters 015 to 018.  
**Core idea:** Template expressions read component state and produce values for a view. A local template reference gives a template a short name for an element or directive instance.

## Keep template expressions simple

Expressions inside interpolation or property bindings read a value:

```html
<p>{{ book.title }}</p>
<p>{{ totalPages - pagesRead }} pages remaining</p>
<button [disabled]="saving || !hasChanges">Save</button>
```

Template expressions are intentionally limited compared with full TypeScript. Use them to select or format a value, not to implement a multi-step business process. Move complicated logic into a component method or a derived state value.

```ts
get remainingPages(): number {
  return Math.max(0, this.totalPages - this.pagesRead);
}
```

```html
<p>{{ remainingPages }} pages remaining</p>
```

For signal-based state, a computed signal is often a clearer derived value:

```ts
remainingPages = computed(() => Math.max(0, this.totalPages() - this.pagesRead()));
```

```html
<p>{{ remainingPages() }} pages remaining</p>
```

## Create a local template reference

Use `#name` on an element to refer to that element elsewhere in the same template:

```html
<label for="search">Search books</label>
<input #searchBox id="search" type="search">
<button type="button" (click)="search(searchBox.value)">Search</button>
```

The reference `searchBox` points to the input element, so the button can read its `value`. This can be convenient for a small one-off interaction. For larger forms, use Angular forms to manage values and validation.

## Use a reference with an event

You can read the input's value when the user types:

```ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-book-search',
  template: `
    <label for="query">Search</label>
    <input #queryBox id="query" (input)="query.set(queryBox.value)">
    <p>Searching for: {{ query() || 'all books' }}</p>
  `,
})
export class BookSearchComponent {
  query = signal('');
}
```

The local reference avoids reading `$event.target` and casting it. The event still tells Angular when the value changed.

## Reference a directive instance

Some directives expose an instance through an `exportAs` name. A template reference can ask for that exported instance:

```html
<!-- Example shape for a directive that exports the name "panel" -->
<section #panelRef="panel">Details</section>
```

The exact export name depends on the directive. Native elements do not need `="exportName"`; custom directive references do. If a reference error says a name is not exported, inspect the directive metadata or use the directive's documented selector and export name.

## Template reference scope

A local reference belongs to its template scope. It is not a component property and should not be used from arbitrary TypeScript code. To query child elements from component code, Angular provides view queries, which are covered in a later chapter.

```html
<input #titleInput>
<button type="button" (click)="titleInput.focus()">Focus title</button>
```

This example keeps the action in the template. For more complex focus management, use an Angular query and lifecycle-aware logic rather than spreading DOM behavior across template expressions.

## Common beginner mistakes

- **Putting assignments in interpolation:** use event bindings for changes and interpolation for reading values.
- **Using an undefined local reference:** declare `#name` on an element in scope before using it.
- **Trying to use a template reference inside the component class:** use a view query for component-code access.
- **Writing complex ternary chains:** compute a named result in the class.
- **Treating an input reference as a form model:** it gives access to an element; it does not provide form validation state.

## Quick questions with answers

1. **What does `#queryBox` create?** A local template reference to the element or exported directive instance.
2. **Can component TypeScript directly read a local reference?** No. Use an Angular view query when component code needs a child reference.
3. **Where should long calculations live?** In a component method or derived value.
4. **What does `#panelRef="panel"` request?** The directive instance exported under the name `panel`.
5. **Does reading an input reference add form validation?** No. Use Angular forms for form state and validation.

## Exercises with solved answers

### Exercise 1: read a search input

Add a local reference named `searchBox` to an input and call `searchFor` with its current value when a button is clicked.

**Solution:**

```html
<input #searchBox aria-label="Search books">
<button type="button" (click)="searchFor(searchBox.value)">Search</button>
```

### Exercise 2: fix the scope error

The component class refers to `titleInput.value`, but `titleInput` is declared only as `#titleInput` in the HTML template. How should the component access that element?

**Solution:** Use an Angular view query such as `viewChild` or `@ViewChild`, depending on the project's Angular API and version. A local template reference is visible within the template, not directly in the TypeScript class.

### Exercise 3: simplify a long template expression

The template repeats `total - read > 0 ? total - read : 0`. What is a clearer approach?

**Solution:** Define a `remainingPages` getter or computed signal in the component, then display that named value.

## Coding challenge: live character count

Use a local textarea reference and an input event to display the character count as the user types.

**Solved solution:**

```ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-note-editor',
  template: `
    <label for="note">Note</label>
    <textarea #noteBox id="note" (input)="characterCount.set(noteBox.value.length)"></textarea>
    <p aria-live="polite">Characters: {{ characterCount() }}</p>
  `,
})
export class NoteEditorComponent {
  characterCount = signal(0);
}
```

The template reference supplies the current textarea value. The signal stores the derived count so the status message updates. For a full editor, a form model may be a better fit.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
