# Chapter 030 - Use Built-In Pipes for Display Formatting

| [Course home](../README.md) | Previous: [Chapter 029 - Build Structural Directives and Work with TemplateRef](./chapter-029-build-structural-directives-and-work-with-templateref.md) | Next: [Chapter 031 - Create and Test Custom Pipes](./chapter-031-create-and-test-custom-pipes.md) |

**Section:** Components, templates, and styling  
**Prerequisites:** Chapters 013 to 015.  
**Core idea:** A pipe transforms a value for display in a template. Pipes are useful for formatting dates, currency, numbers, percentages, and asynchronous values without changing the underlying data.

## Use the pipe operator

The pipe operator is a vertical bar:

```html
<p>{{ publishedAt | date }}</p>
<p>{{ price | currency }}</p>
<p>{{ completion | percent }}</p>
```

Pipes format the displayed value. The component should keep raw data in its appropriate type. For example, keep a price as a number and use `CurrencyPipe` in the view rather than storing a preformatted string such as `"$12.00"`.

## Format dates and numbers

```html
<p>Published: {{ publishedAt | date:'mediumDate' }}</p>
<p>Full date: {{ publishedAt | date:'fullDate' }}</p>
<p>Price: {{ price | currency:'USD':'symbol':'1.2-2' }}</p>
<p>Rating: {{ rating | number:'1.1-1' }}</p>
<p>Complete: {{ completionRatio | percent:'1.0-0' }}</p>
```

The formatting rules depend on locale configuration. Currency codes should be explicit when the application serves users in different regions. A ratio of `0.4` formats as `40%` because the percent pipe multiplies it for display.

## Import pipes in a standalone component

Standalone components import the pipes their templates use:

```ts
import { Component } from '@angular/core';
import { CurrencyPipe, DatePipe, PercentPipe } from '@angular/common';

@Component({
  selector: 'app-book-details',
  imports: [CurrencyPipe, DatePipe, PercentPipe],
  template: `
    <p>Added: {{ addedAt | date:'mediumDate' }}</p>
    <p>Price: {{ price | currency:'USD' }}</p>
    <p>Read: {{ readRatio | percent }}</p>
  `,
})
export class BookDetailsComponent {
  addedAt = new Date('2025-05-12T12:00:00Z');
  price = 12.5;
  readRatio = 0.4;
}
```

In an older module-based app, the owning module can import the relevant common module. Keep imports aligned with the project style.

## Chain pipes when it stays clear

One pipe's result can be passed into another:

```html
<p>{{ book.title | uppercase }}</p>
<p>{{ searchText | lowercase }}</p>
<p>{{ price | number:'1.2-2' }}</p>
```

Avoid chains that hide business rules. A template pipe is for presentation formatting, not for changing data that must be saved back to a server.

## Use `AsyncPipe` for an Observable or Promise

`AsyncPipe` subscribes to an Observable or Promise, displays its latest value, and cleans up when the view is destroyed:

```ts
import { AsyncPipe } from '@angular/common';

@Component({
  selector: 'app-book-results',
  imports: [AsyncPipe],
  template: `
    @if (books$ | async; as books) {
      @for (book of books; track book.id) {
        <p>{{ book.title }}</p>
      } @empty {
        <p>No books found.</p>
      }
    }
  `,
})
export class BookResultsComponent {
  books$ = this.bookService.getBooks();
  // Assume the service is injected in this component.
}
```

Using `as books` stores the emitted value for the block, avoiding repeated async-pipe reads. A complete UI should also represent loading and error states where the data source needs them.

## Pipes are usually pure

Angular pipes are pure by default. A pure pipe runs when its input value or input arguments change. If you mutate an object in place while keeping the same reference, a pure pipe may not run again. Prefer immutable updates for UI state. Impure pipes run frequently and can slow down a page, so avoid them unless the behavior truly requires one.

## Common beginner mistakes

- **Formatting data before storing it:** keep machine-friendly numbers and dates, then format for display.
- **Using a ratio as a whole percentage:** `0.4 | percent` displays 40%, while `40 | percent` displays 4,000%.
- **Forgetting to import a standalone pipe:** import it in the component that uses it.
- **Using an impure pipe for expensive work:** it may run often during change detection.
- **Treating `AsyncPipe` as error UI:** it subscribes and renders values; model loading and errors intentionally.

## Quick questions with answers

1. **What does a pipe do?** Transforms a value for presentation in a template.
2. **Which pipe formats a date?** `DatePipe`, used with `date`.
3. **What value does `percent` expect?** A ratio such as `0.25` to show 25%.
4. **What does `AsyncPipe` do?** Subscribes to an Observable or Promise, exposes its latest value, and cleans up with the view.
5. **Why should an impure pipe be used carefully?** It can run frequently and affect performance.

## Exercises with solved answers

### Exercise 1: format a price

Format `price = 49.5` as US dollars with two decimal places.

**Solution:**

```html
{{ price | currency:'USD':'symbol':'1.2-2' }}
```

### Exercise 2: correct the progress ratio

The app stores 35% completion. What numeric value should it pass to the percent pipe?

**Solution:** Store `0.35`, then render `{{ completion | percent }}`.

### Exercise 3: choose a pipe

Which pipe should display a timestamp as a readable calendar date?

**Solution:** Use `DatePipe`, with the `date` template pipe name.

## Coding challenge: make a book details summary

Create a standalone component that formats an added date, price, page count, and reading ratio.

**Solved solution:**

```ts
import { Component } from '@angular/core';
import { CurrencyPipe, DatePipe, DecimalPipe, PercentPipe } from '@angular/common';

@Component({
  selector: 'app-book-facts',
  imports: [CurrencyPipe, DatePipe, DecimalPipe, PercentPipe],
  template: `
    <dl>
      <dt>Added</dt><dd>{{ addedAt | date:'mediumDate' }}</dd>
      <dt>Price</dt><dd>{{ price | currency:'USD':'symbol':'1.2-2' }}</dd>
      <dt>Pages</dt><dd>{{ pages | number }}</dd>
      <dt>Read</dt><dd>{{ readRatio | percent:'1.0-0' }}</dd>
    </dl>
  `,
})
export class BookFactsComponent {
  addedAt = new Date('2025-05-12T12:00:00Z');
  price = 14.5;
  pages = 320;
  readRatio = 0.25;
}
```

The component stores typed values and applies display formatting in the template. Configure locale data intentionally when the app needs regional formats.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
