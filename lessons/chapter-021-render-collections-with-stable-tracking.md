# Chapter 021 - Render Collections with Stable Tracking

| [Course home](../README.md) | Previous: [Chapter 020 - Control Template Flow with if, for, and switch](./chapter-020-control-template-flow-with-if-for-and-switch.md) | Next: [Chapter 022 - Handle Empty, Loading, and Conditional Template States](./chapter-022-handle-empty-loading-and-conditional-template-states.md) |

**Section:** Components, templates, and styling  
**Prerequisites:** Chapter 020.  
**Core idea:** `@for` renders a collection. Its `track` expression identifies each item so Angular can reuse, move, or remove the correct DOM nodes when the collection changes.

## A list needs an identity

```ts
interface Book {
  id: number;
  title: string;
}

books = [
  { id: 101, title: 'North Wind' },
  { id: 102, title: 'Small Worlds' },
];
```

Render the list using a stable key:

```html
@for (book of books; track book.id) {
  <article>
    <h2>{{ book.title }}</h2>
  </article>
}
```

The `id` is the item's identity. If a title changes, Angular can keep the same card and update its text. If the books reorder, Angular can move the existing elements rather than confusing one row with another.

## Choose a stable track expression

Good track values are unique and stay associated with the same item:

```html
@for (book of books; track book.id) { ... }
@for (user of users; track user.email) { ... }
@for (tag of tags; track tag) { ... }
```

Tracking by `$index` can be suitable for a fixed list that never inserts, removes, or reorders elements. For editable lists, use a stable item key instead. If two items share a track key, Angular cannot reliably distinguish them.

## Use loop context values

`@for` exposes useful contextual values, including `$index`, `$count`, `$first`, `$last`, `$even`, and `$odd`:

```html
@for (book of books; track book.id; let position = $index, total = $count) {
  <p>{{ position + 1 }} of {{ total }}: {{ book.title }}</p>
}
```

You can also use the special values directly:

```html
@for (book of books; track book.id) {
  <article [class.first-card]="$first" [class.alternate]="$even">
    <span>{{ book.title }}</span>
    @if ($last) {
      <small>Last book</small>
    }
  </article>
}
```

Keep visual styling understandable. For complex row behavior, move the row into a child component.

## Update collections immutably

For signal state, create a new array when adding or removing an item:

```ts
books.update((current) => [
  ...current,
  { id: 103, title: 'Quiet Roads' },
]);

books.update((current) => current.filter((book) => book.id !== 102));
```

For plain arrays, reassign a new array or use an intentional mutation pattern that Angular can observe in the current change-detection context. Immutable updates make the change explicit and reduce accidental shared-state problems.

## Render a useful empty state

```html
@for (book of books; track book.id) {
  <p>{{ book.title }}</p>
} @empty {
  <p>Your shelf is empty. Add a book to begin.</p>
}
```

An empty state is different from loading or failure. A collection with zero items may be a successful result. Keep these states separate in the component model and template.

## Common beginner mistakes

- **Tracking by a mutable title:** title edits can look like removing one item and adding another.
- **Tracking editable rows only by `$index`:** inserting at the top changes each item's index and can associate DOM state with the wrong row.
- **Using duplicate IDs:** each item should have a unique stable key.
- **Rendering a blank view for an empty array:** provide an `@empty` message.
- **Putting a large interactive row inline:** extract a component when a row has meaningful behavior.

## Quick questions with answers

1. **Why is a `track` expression required?** It gives Angular a rule for associating rendered elements with collection items.
2. **What is a good track value for a book with a unique id?** `book.id`.
3. **When can `$index` be acceptable?** For a static list whose order and membership never change.
4. **What does `$last` indicate?** The current item is the final item in the collection.
5. **How does `@empty` help?** It renders a message or action when a collection contains no items.

## Exercises with solved answers

### Exercise 1: choose a tracking key

An editable list has objects with unique immutable `id` values. What should the `track` expression use?

**Solution:**

```html
@for (item of items; track item.id) { ... }
```

### Exercise 2: display a row number

Display a one-based row number and a total count for each item.

**Solution:**

```html
@for (item of items; track item.id; let i = $index, total = $count) {
  <p>{{ i + 1 }} of {{ total }}: {{ item.name }}</p>
}
```

### Exercise 3: identify a bad track value

Why is `track book.title` risky if users can rename books?

**Solution:** The title changes when the item is edited, so it is not a stable identity. Use an immutable unique id.

## Coding challenge: render a removable list

Create a small list with unique IDs, display each title, show an empty message, and remove a row when its button is activated.

**Solved solution:**

```ts
import { Component, signal } from '@angular/core';

interface ReadingItem {
  id: number;
  title: string;
}

@Component({
  selector: 'app-reading-items',
  template: `
    <ul>
      @for (item of items(); track item.id) {
        <li>
          {{ item.title }}
          <button type="button" (click)="remove(item.id)">Remove</button>
        </li>
      } @empty {
        <li>No items remain.</li>
      }
    </ul>
  `,
})
export class ReadingItemsComponent {
  items = signal<ReadingItem[]>([
    { id: 1, title: 'North Wind' },
    { id: 2, title: 'Small Worlds' },
  ]);

  remove(id: number): void {
    this.items.update((current) => current.filter((item) => item.id !== id));
  }
}
```

The stable `id` key identifies each row, and `filter` returns a new array without the selected item. When the last row is removed, the `@empty` message appears.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
