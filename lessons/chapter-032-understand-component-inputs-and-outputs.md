# Chapter 032 - Understand Component Inputs and Outputs

| [Course home](../README.md) | Previous: [Chapter 031 - Create and Test Custom Pipes](./chapter-031-create-and-test-custom-pipes.md) | Next: [Chapter 033 - Validate, Alias, and Transform Component Inputs](./chapter-033-validate-alias-and-transform-component-inputs.md) |

**Section:** Component composition and reactivity  
**Prerequisites:** Chapters 013 and 017.  
**Core idea:** Inputs pass data from a parent component to a child. Outputs notify the parent that an event occurred. This explicit data flow lets components be reused without reaching into each other's internals.

## Pass a value down with an input

The child declares an input. A signal input is read by calling it:

```ts
import { Component, input } from '@angular/core';

@Component({
  selector: 'app-book-card',
  template: '<h2>{{ title() }}</h2>',
})
export class BookCardComponent {
  title = input.required<string>();
}
```

The parent supplies the value with property binding:

```html
<app-book-card [title]="selectedBook.title" />
```

The input is owned by the parent. A child should not mutate its input to communicate a change back upward. Instead, the child emits an output event.

## Notify the parent with an output

```ts
import { Component, input, output } from '@angular/core';

@Component({
  selector: 'app-book-card',
  template: `
    <h2>{{ title() }}</h2>
    <button type="button" (click)="requestRemoval()">Remove</button>
  `,
})
export class BookCardComponent {
  id = input.required<number>();
  title = input.required<string>();
  remove = output<number>();

  requestRemoval(): void {
    this.remove.emit(this.id());
  }
}
```

The parent listens to the output and decides what removal means:

```html
<app-book-card
  [id]="book.id"
  [title]="book.title"
  (remove)="removeBook($event)" />
```

Angular outputs are component events. They do not bubble through the DOM like browser click events. The parent that directly uses the component listens for the output.

## Keep the API small and typed

Use input names that describe the value and output names that describe the event. Include a payload when the parent needs data to handle the event. If the parent only needs to know that an action happened, a `void` output can be enough.

```ts
saved = output<void>();
selected = output<Book>();
```

Avoid passing a large service or application object through many layers just so the child can call a method. Send the smallest event payload and let the parent or a service own the operation.

## Example with a parent and child

```ts
@Component({
  selector: 'app-library',
  imports: [BookCardComponent],
  template: `
    @for (book of books(); track book.id) {
      <app-book-card
        [id]="book.id"
        [title]="book.title"
        (remove)="removeBook($event)" />
    }
  `,
})
export class LibraryComponent {
  books = signal<Book[]>([
    { id: 1, title: 'North Wind' },
    { id: 2, title: 'Small Worlds' },
  ]);

  removeBook(id: number): void {
    this.books.update((current) => current.filter((book) => book.id !== id));
  }
}
```

The parent owns the collection and removes an item. The child only reports which id the user requested to remove. This ownership boundary keeps the card reusable.

## Legacy decorator syntax

Existing code may use `@Input()` and `@Output()` with `EventEmitter`. These patterns are still common in older projects. Newer signal-based `input()` and `output()` functions provide a modern API. Follow the style and Angular version of the project you are working in, and avoid mixing patterns without a reason.

## Common beginner mistakes

- **Mutating a child input:** inputs are parent-owned values; emit an event instead.
- **Using an untyped event payload:** type the payload so parent handlers receive useful checking.
- **Assuming an output bubbles:** bind the output on the component that emits it.
- **Giving a child responsibility for shared collection state:** keep collection ownership in the parent or a service.
- **Passing every app service through child inputs:** use dependency injection or a focused event API.

## Quick questions with answers

1. **Which direction does an input flow?** From parent to child.
2. **Which direction does an output flow?** From child to its parent listener.
3. **How do you read a signal input?** Call it, for example `title()`.
4. **Do Angular component outputs bubble through the DOM?** No.
5. **Who should own a list displayed by child cards?** Usually the parent page or a data service, not each card.

## Exercises with solved answers

### Exercise 1: create a required input

Declare a required string input named `author`.

**Solution:**

```ts
author = input.required<string>();
```

### Exercise 2: emit a saved event

Declare a no-payload output named `saved` and emit it after a successful save.

**Solution:**

```ts
saved = output<void>();

onSaveComplete(): void {
  this.saved.emit();
}
```

### Exercise 3: connect a parent listener

The child emits a `selected` output containing a number. Bind it to `openBook`.

**Solution:**

```html
<app-book-card (selected)="openBook($event)" />
```

## Coding challenge: build a reusable favorite button

Create a child component with a required book title input and a typed output that emits the title when the user favorites the book. Show the parent binding.

**Solved solution:**

```ts
import { Component, input, output } from '@angular/core';

@Component({
  selector: 'app-favorite-button',
  template: '<button type="button" (click)="favorite.emit(title())">Favorite {{ title() }}</button>',
})
export class FavoriteButtonComponent {
  title = input.required<string>();
  favorite = output<string>();
}
```

```html
<app-favorite-button [title]="book.title" (favorite)="saveFavorite($event)" />
```

The child describes an event and payload. The parent decides how and where the favorite is stored.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
