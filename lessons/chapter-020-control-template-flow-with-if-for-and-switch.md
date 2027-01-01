# Chapter 020 - Control Template Flow with if, for, and switch

| [Course home](../README.md) | Previous: [Chapter 019 - Use Template Expressions and Local References](./chapter-019-use-template-expressions-and-local-references.md) | Next: [Chapter 021 - Render Collections with Stable Tracking](./chapter-021-render-collections-with-stable-tracking.md) |

**Section:** Components, templates, and styling  
**Prerequisites:** Chapters 015 to 019.  
**Core idea:** Angular's built-in template control-flow blocks decide whether content appears, repeat content for a collection, and choose one branch from several states.

## Show conditional content with `@if`

```ts
isSignedIn = true;
```

```html
@if (isSignedIn) {
  <p>Welcome back.</p>
} @else {
  <p>Please sign in.</p>
}
```

Only the branch whose condition matches is rendered. Additional branches can use `@else if`:

```html
@if (loadState === 'loading') {
  <p>Loading books...</p>
} @else if (loadState === 'error') {
  <p role="alert">Could not load books.</p>
} @else {
  <p>Books are ready.</p>
}
```

Keep the condition understandable. If it combines many operations, calculate a named boolean or state value in the component.

## Repeat content with `@for`

```ts
books = [
  { id: 1, title: 'North Wind' },
  { id: 2, title: 'Small Worlds' },
];
```

```html
<ul>
  @for (book of books; track book.id) {
    <li>{{ book.title }}</li>
  }
</ul>
```

The block creates one `<li>` for each book. `track book.id` tells Angular how to recognize each item when data changes. Stable identifiers are usually better than tracking by array position. The next chapter focuses on list tracking and the contextual variables available within a loop.

## Show a fallback with `@empty`

Use `@empty` inside a `@for` block to handle a collection with no items:

```html
@for (book of books; track book.id) {
  <p>{{ book.title }}</p>
} @empty {
  <p>Your reading list is empty.</p>
}
```

An empty state should tell the user what happened and, when useful, what action they can take next.

## Choose a branch with `@switch`

```ts
status: 'loading' | 'success' | 'error' = 'loading';
```

```html
@switch (status) {
  @case ('loading') {
    <p>Loading...</p>
  }
  @case ('success') {
    <p>Books loaded.</p>
  }
  @case ('error') {
    <p role="alert">Try again.</p>
  }
  @default {
    <p>Unknown state.</p>
  }
}
```

Each case is independent; there is no fallthrough from one case to the next. A discriminated union in TypeScript can make the possible states and their related data explicit.

## Compose loading, error, empty, and data states

A real list commonly distinguishes these states:

```html
@if (loading) {
  <p aria-live="polite">Loading books...</p>
} @else if (errorMessage) {
  <p role="alert">{{ errorMessage }}</p>
} @else if (books.length === 0) {
  <p>No books yet. Add the first one.</p>
} @else {
  <ul>
    @for (book of books; track book.id) {
      <li>{{ book.title }}</li>
    }
  </ul>
}
```

Each state gives the user clear feedback. Avoid showing a blank area when data is loading or unavailable.

## Common beginner mistakes

- **Using old structural directive syntax without importing its dependency:** built-in control-flow blocks do not require `CommonModule` for the blocks themselves.
- **Forgetting a `track` expression in `@for`:** supply a stable key that identifies each item.
- **Putting expensive work in the condition:** compute a clear state in the component.
- **Showing an error as normal content:** use an alert or another clear error presentation.
- **Treating an empty list as a loading state:** handle loading and empty data separately.

## Quick questions with answers

1. **Which block conditionally renders content?** `@if` with optional `@else if` and `@else` branches.
2. **Which block repeats a collection?** `@for`.
3. **Why use `track book.id`?** It gives Angular a stable identity for each rendered item.
4. **How do you handle an empty collection within a loop?** Add an `@empty` branch.
5. **Does `@switch` fall through to later cases?** No. Each case renders independently.

## Exercises with solved answers

### Exercise 1: show a saving message

Show `Saving...` while `saving` is true and `Saved` otherwise.

**Solution:**

```html
@if (saving) {
  <p>Saving...</p>
} @else {
  <p>Saved</p>
}
```

### Exercise 2: add a list fallback

Render one paragraph per `task`, tracked by `task.id`, and show `No tasks` when the collection is empty.

**Solution:**

```html
@for (task of tasks; track task.id) {
  <p>{{ task.title }}</p>
} @empty {
  <p>No tasks</p>
}
```

### Exercise 3: choose the correct block

Which block is clearer for exactly three named states such as `loading`, `success`, and `error`?

**Solution:** `@switch` expresses the mutually exclusive cases clearly. An `@if` chain is also valid when conditions are not simple equality checks.

## Coding challenge: display a complete list state

Create a template that displays a loading message, an error message, an empty state, or a list of book titles. Track books by id.

**Solved solution:**

```ts
import { Component, signal } from '@angular/core';

interface Book {
  id: number;
  title: string;
}

@Component({
  selector: 'app-book-results',
  template: `
    @if (loading()) {
      <p aria-live="polite">Loading books...</p>
    } @else if (error()) {
      <p role="alert">{{ error() }}</p>
    } @else {
      <ul>
        @for (book of books(); track book.id) {
          <li>{{ book.title }}</li>
        } @empty {
          <li>Your list is empty.</li>
        }
      </ul>
    }
  `,
})
export class BookResultsComponent {
  loading = signal(false);
  error = signal('');
  books = signal<Book[]>([
    { id: 1, title: 'North Wind' },
    { id: 2, title: 'Small Worlds' },
  ]);
}
```

The outer condition handles loading and error states. The loop renders results and its `@empty` branch handles a successful response with no books.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
