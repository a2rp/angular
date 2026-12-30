# Chapter 034 - Emit Typed Events with Component Outputs

| [Course home](../README.md) | Previous: [Chapter 033 - Validate, Alias, and Transform Component Inputs](./chapter-033-validate-alias-and-transform-component-inputs.md) | Next: [Chapter 035 - Create Two-Way Component APIs with Model Inputs](./chapter-035-create-two-way-component-apis-with-model-inputs.md) |

**Section:** Component composition and reactivity  
**Prerequisites:** Chapters 017 and 032.  
**Core idea:** An output communicates that something happened inside a child component. A typed payload gives the parent the information it needs to respond without the child owning the parent's data.

## Declare and emit an output

The `output<T>()` function creates a typed output:

```ts
import { Component, input, output } from '@angular/core';

interface BookSummary {
  id: number;
  title: string;
}

@Component({
  selector: 'app-book-row',
  template: `
    <span>{{ book().title }}</span>
    <button type="button" (click)="remove.emit(book().id)">Remove</button>
  `,
})
export class BookRowComponent {
  book = input.required<BookSummary>();
  remove = output<number>();
}
```

The component emits the book id. It does not directly change the parent's array or call a global store. This keeps its behavior easy to reuse.

## Handle the event in the parent

```html
<app-book-row [book]="book" (remove)="removeBook($event)" />
```

```ts
removeBook(id: number): void {
  this.books.update((items) => items.filter((book) => book.id !== id));
}
```

`$event` is the payload emitted by the child. TypeScript can check that `removeBook` receives the expected number.

## Design event names and payloads

Name outputs as events that describe what happened, such as `saved`, `selected`, or `removeRequested`. Avoid names that imply a property assignment when the output represents an event. Keep payloads small and typed.

```ts
saved = output<void>();
selected = output<BookSummary>();
pageChanged = output<number>();
```

Emit an object when multiple related values are needed:

```ts
interface PageChangeEvent {
  bookId: number;
  page: number;
}

pageChanged = output<PageChangeEvent>();
```

The payload should carry data the parent needs to handle the event. Avoid exposing internal implementation details such as a raw DOM node unless the component contract truly requires it.

## Outputs do not bubble

Angular component outputs are bound to a component instance. Unlike native DOM events, they do not bubble through parent elements. If a grandparent needs an event, the intermediate parent can handle it and emit its own output upward.

```text
BookRow emits remove -> BookList handles it -> LibraryPage updates collection
```

For deeply shared application state, a service or state store may be more appropriate than forwarding many outputs through every layer.

## Alias an output when needed

An output can have an alias for its public template name. Keep aliases rare and avoid names that collide with native DOM events:

```ts
removeBook = output<number>({ alias: 'remove' });
```

The parent binds using the alias:

```html
<app-book-row (remove)="removeBook($event)" />
```

Choose API names that make it obvious whether a binding is an Angular component event or a DOM event.

## Existing code may use `EventEmitter`

Older Angular components commonly declare `@Output() saved = new EventEmitter<void>()`. This is valid in existing projects. New code can use the modern `output()` function when supported by the project's Angular version. Do not convert unrelated outputs during a feature change unless a migration is planned.

## Common beginner mistakes

- **Mutating parent data from the child:** emit an event and let the owner decide.
- **Emitting an untyped object:** define an interface for meaningful payloads.
- **Expecting output bubbling:** explicitly forward an event or use shared state.
- **Emitting raw DOM events for app concepts:** prefer a domain payload such as an id or typed result.
- **Using output names that clash with standard events:** use descriptive names like `saveRequested` or `saved`.

## Quick questions with answers

1. **What does `output<number>()` create?** A component event that carries a number payload.
2. **How does a parent listen to an output?** Use parentheses around the output name and read its payload from `$event`.
3. **Do component outputs bubble?** No.
4. **Who should decide how to update a shared collection?** The component or service that owns that collection.
5. **When is an event object better than a primitive payload?** When the parent needs several related typed values.

## Exercises with solved answers

### Exercise 1: emit a no-payload event

Declare a `closed` output that carries no value.

**Solution:**

```ts
closed = output<void>();
```

### Exercise 2: choose the payload

A parent needs to remove a book from a list. Should the child emit the whole app state, the book id, or a DOM click event?

**Solution:** Emit the book id. It is the smallest useful domain value for the parent's operation.

### Exercise 3: handle a typed output

The component emits `selected` with a `BookSummary`. Bind it to `openBook`.

**Solution:**

```html
<app-book-card (selected)="openBook($event)" />
```

The `openBook` method should accept `BookSummary`.

## Coding challenge: report a page change

Create a child component with a required book id. A button emits the id and a page number. Show the parent binding and handler.

**Solved solution:**

```ts
import { Component, input, output } from '@angular/core';

interface PageChange {
  bookId: number;
  page: number;
}

@Component({
  selector: 'app-page-stepper',
  template: '<button type="button" (click)="advance()">Next page</button>',
})
export class PageStepperComponent {
  bookId = input.required<number>();
  page = input.required<number>();
  pageChanged = output<PageChange>();

  advance(): void {
    this.pageChanged.emit({ bookId: this.bookId(), page: this.page() + 1 });
  }
}
```

```html
<app-page-stepper
  [bookId]="book.id"
  [page]="book.pagesRead"
  (pageChanged)="updateProgress($event)" />
```

The parent receives one typed event object and can update the correct book without the child taking ownership of the collection.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
