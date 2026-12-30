# Chapter 022 - Handle Empty, Loading, and Conditional Template States

| [Course home](../README.md) | Previous: [Chapter 021 - Render Collections with Stable Tracking](./chapter-021-render-collections-with-stable-tracking.md) | Next: [Chapter 023 - Defer Non-Critical Views with Lazy Template Loading](./chapter-023-defer-non-critical-views-with-lazy-template-loading.md) |

**Section:** Components, templates, and styling  
**Prerequisites:** Chapters 020 and 021.  
**Core idea:** A real interface has more than a success state. Model loading, empty data, errors, and ready data explicitly so users understand what the application is doing.

## Why explicit states matter

An empty list might mean the user has not added anything, a request is still running, or the request failed. These cases need different messages and actions. If the template treats them all as an empty array, the interface can be confusing.

```text
idle -> loading -> success with data
                 -> success with no data
                 -> error
```

For a small local page, booleans may be enough. For async data, a discriminated union makes mutually exclusive states easier to represent.

## Define a page state

```ts
interface Book {
  id: number;
  title: string;
}

type BookPageState =
  | { kind: 'loading' }
  | { kind: 'ready'; books: Book[] }
  | { kind: 'error'; message: string };
```

The ready state can contain an empty `books` array. That means the request succeeded but there are no books. A network failure uses the error state and message instead.

## Render each state clearly

```ts
state = signal<BookPageState>({ kind: 'loading' });
```

```html
@let current = state();
@switch (current.kind) {
  @case ('loading') {
    <p aria-live="polite">Loading your books...</p>
  }
  @case ('error') {
    <p role="alert">{{ current.message }}</p>
    <button type="button" (click)="reload()">Try again</button>
  }
  @case ('ready') {
    @if (current.books.length === 0) {
      <p>Your list is empty. Add your first book.</p>
    } @else {
      <ul>
        @for (book of current.books; track book.id) {
          <li>{{ book.title }}</li>
        }
      </ul>
    }
  }
}
```

`@let` reads the signal once into a local template variable. The `@switch` branches then use the same discriminated union value, which helps keep the state narrowing clear.

## Loading feedback should be useful

For a short delay, a simple text indicator is often enough. For a large page, a skeleton can show the approximate layout. Avoid announcing every tiny change too frequently. A polite live region can announce an important status update without interrupting the user.

```html
<p aria-live="polite">{{ loading() ? 'Refreshing books...' : 'Books updated.' }}</p>
```

Disable only controls that cannot safely be used while loading. Preserve information that remains valid rather than clearing the whole screen on every refresh.

## Distinguish empty from missing

An empty collection can be a successful response. A `null` value may indicate that an optional selection does not exist. A `404` response may indicate that a particular resource was not found. Choose a message that matches the real case.

```html
@if (book() === null) {
  <p>No book was selected.</p>
} @else {
  <h1>{{ book()!.title }}</h1>
}
```

When the template's non-null assertion is needed repeatedly, prefer a better narrowed state or a local template reference so unsafe assumptions do not spread.

## Retry and recovery

An error state should tell the user what they can do next. A retry button can invoke a method that resets state to loading and starts the request again. Do not automatically retry every failure forever. Use a bounded policy and provide a manual retry for recoverable failures.

```ts
reload(): void {
  this.state.set({ kind: 'loading' });
  this.bookService.loadBooks().subscribe({
    next: (books) => this.state.set({ kind: 'ready', books }),
    error: () => this.state.set({ kind: 'error', message: 'Books could not be loaded.' }),
  });
}
```

Subscription cleanup is important for long-lived streams and component lifetimes. Later RxJS and HTTP chapters explain safer request patterns and lifecycle-aware cleanup.

## Common beginner mistakes

- **Treating an empty list as a failed request:** model request success and item count separately.
- **Showing no feedback while waiting:** display a concise loading message or skeleton.
- **Displaying raw technical errors to users:** log useful diagnostics and show a clear, safe message.
- **Clearing valid data during every refresh:** consider preserving existing content with a refresh indicator.
- **Retrying forever:** bound automatic retries and offer a clear recovery action.

## Quick questions with answers

1. **What does an empty array usually mean?** A successful result with zero items, unless the app has a different explicit state.
2. **Why use a discriminated union?** It represents mutually exclusive states with only the data relevant to each state.
3. **What should an error screen provide?** A clear explanation and a useful next action when recovery is possible.
4. **Should every loading state clear the current page?** No. Sometimes existing data can remain visible while refreshing.
5. **What does `aria-live="polite"` help with?** It allows assistive technology to announce an important dynamic status without an abrupt interruption.

## Exercises with solved answers

### Exercise 1: separate an empty success from an error

The server successfully returns `[]`. What should the page state be?

**Solution:** It should be a ready or success state containing an empty collection. The template can show an empty-state message.

### Exercise 2: plan a retry action

What should the retry button do after the page enters an error state?

**Solution:** Call a method that sets the state to loading, makes a new request, and then stores either the returned data or a new error state.

### Exercise 3: improve a vague message

Replace `Error` with a user-facing message for a failed book request.

**Solution:** `We could not load your books. Check your connection and try again.` The exact message can depend on what the application knows.

## Coding challenge: build a resilient result panel

Create a component that can show loading, error with retry, an empty collection, or a list of books.

**Solved solution:**

```ts
import { Component, signal } from '@angular/core';

interface Book {
  id: number;
  title: string;
}

type ResultState =
  | { kind: 'loading' }
  | { kind: 'error'; message: string }
  | { kind: 'ready'; books: Book[] };

@Component({
  selector: 'app-book-panel',
  template: `
    @switch (state().kind) {
      @case ('loading') {
        <p aria-live="polite">Loading books...</p>
      }
      @case ('error') {
        <p role="alert">{{ errorMessage() }}</p>
        <button type="button" (click)="retry()">Try again</button>
      }
      @case ('ready') {
        @if (books().length === 0) {
          <p>No books yet.</p>
        } @else {
          @for (book of books(); track book.id) {
            <p>{{ book.title }}</p>
          }
        }
      }
    }
  `,
})
export class BookPanelComponent {
  state = signal<'loading' | 'error' | 'ready'>('ready');
  books = signal<Book[]>([]);
  errorMessage = signal('Books could not be loaded.');

  retry(): void {
    this.state.set('loading');
    // Replace this line with a service request in the HTTP lessons.
    this.state.set('ready');
  }
}
```

This compact example keeps state, data, and error text in signals to demonstrate the view. In a production component, prefer one discriminated state object or a request abstraction so incompatible combinations cannot occur.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
