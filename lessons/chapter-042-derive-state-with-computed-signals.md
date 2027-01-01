# Chapter 042 - Derive State with Computed Signals

| [Course home](../README.md) | Previous: [Chapter 041 - Understand Angular Signals and Reactive State](./chapter-041-understand-angular-signals-and-reactive-state.md) | Next: [Chapter 043 - Use Effects and Linked Signals Responsibly](./chapter-043-use-effects-and-linked-signals-responsibly.md) |

**Section:** Component composition and reactivity  
**Prerequisites:** Chapter 041.  
**Core idea:** A computed signal derives a value from other signals. Angular tracks the signals it reads, recalculates the result when needed, and caches it until a dependency changes.

## Avoid storing values you can calculate

Suppose an application stores both a list of products and a separate count. Every add and remove operation must remember to update both values. If one path forgets, the count becomes wrong. Derive it instead:

```ts
import { computed, signal } from '@angular/core';

products = signal(['Notebook', 'Pen', 'Bag']);
productCount = computed(() => this.products().length);
```

The list is the source of truth. `productCount` is calculated from it, so it cannot drift out of sync.

## Create a computed signal

`computed` accepts a function and returns a read-only signal. Read it by calling it like any other signal.

```ts
import { computed, signal } from '@angular/core';

firstName = signal('Sam');
lastName = signal('Lee');
fullName = computed(() => `${this.firstName()} ${this.lastName()}`);
```

Whenever either name changes, a future read of `fullName()` returns the updated result. The computation is lazy and memoized: it runs when needed and caches the result until a dependency changes.

## Filter a list from user input

```ts
items = signal(['Angular', 'TypeScript', 'Router', 'Forms']);
query = signal('');

filteredItems = computed(() => {
  const term = this.query().trim().toLowerCase();
  return this.items().filter(item => item.toLowerCase().includes(term));
});
```

Template:

```html
<input
  aria-label="Filter topics"
  [value]="query()"
  (input)="query.set($any($event.target).value)"
>
<ul>
  @for (item of filteredItems(); track item) {
    <li>{{ item }}</li>
  }
</ul>
```

In a strongly typed component, handle the input event with a method and narrow the target to `HTMLInputElement` instead of using `$any`:

```ts
onQueryInput(event: Event): void {
  const input = event.target;
  if (input instanceof HTMLInputElement) {
    this.query.set(input.value);
  }
}
```

## Computed dependencies are dynamic

Angular tracks signals read during the computed function. If a branch does not read a signal, that signal is not a dependency for that run.

```ts
showDetails = signal(false);
details = signal('Extra information');
summary = signal('Short information');

visibleText = computed(() =>
  this.showDetails() ? this.details() : this.summary(),
);
```

When `showDetails()` is false, `summary()` is read. When it becomes true, the computed begins depending on `details()` instead. This lets dependencies follow the active logic path.

## Computed values should be pure

A computed function should calculate and return a value. Do not use it to change other state, write to storage, send requests, or manipulate the DOM.

Good:

```ts
subtotal = computed(() => this.lines().reduce((sum, line) => sum + line.price, 0));
```

Bad idea:

```ts
total = computed(() => {
  localStorage.setItem('total', String(this.subtotal()));
  return this.subtotal();
});
```

The bad example mixes calculation with an external side effect. Keep computed values predictable. If an external side effect is truly required, use an effect deliberately and account for its lifecycle.

## Computed signals are read-only

You cannot call `.set()` on a computed signal. Update its source signals instead.

```ts
quantity = signal(2);
unitPrice = signal(15);
lineTotal = computed(() => this.quantity() * this.unitPrice());

increaseQuantity(): void {
  this.quantity.update(value => value + 1);
}
```

Call `lineTotal()` to observe the new total. Never store another writable `lineTotal` and manually synchronize it with both inputs.

## Performance and equality

Computed values are cached, so expensive derivations do not run on every read. They recalculate when a dependency changes and the result is requested. Keep the calculation understandable and avoid needless work in templates by deriving once with `computed` rather than repeating complex expressions.

If a computed returns objects or arrays, it normally creates a new reference when it recalculates. Consumers should rely on the meaning of the result, not assume the same object identity forever.

## Common beginner mistakes

- Making a computed signal writable. Update its source values instead.
- Duplicating derived state in a second signal and manually synchronizing it.
- Performing side effects inside the computed function.
- Forgetting to call the computed signal in a template: use `filteredItems()`.
- Reading and mutating a source array in place instead of replacing it immutably.
- Assuming a computed function runs immediately on every source update; it is lazy and cached.

## Quick questions with answers

1. **What does `computed` return?** A read-only signal whose value is derived from other signals.
2. **How do you read `fullName`?** Call it: `fullName()`.
3. **Should a computed function write to local storage?** No. Keep derivation pure and isolate effects separately.
4. **How do you change a computed total?** Change one of the source signals used to calculate it.
5. **Why derive a count instead of storing it separately?** It avoids synchronization bugs and preserves one source of truth.

## Exercises with solutions

### Exercise 1: Derive a full name

Given `first` and `last` as string signals, define `name` as their combined value.

**Solution:** `name = computed(() => `${this.first()} ${this.last()}`);`.

### Exercise 2: Derive a remaining count

Given `tasks` as an array signal where each task has `done: boolean`, calculate the number unfinished.

**Solution:** `remaining = computed(() => this.tasks().filter(task => !task.done).length);`.

### Exercise 3: Find the side effect

Why is `computed(() => { console.log('changed'); return this.value(); })` a poor place for logging that must happen exactly once per user action?

**Solution:** Computed functions are lazy and may be re-evaluated according to dependencies and reads. They model derivation, not a guaranteed event callback. Log from the event that represents the action, or use a deliberately scoped effect for a reactive side effect.

## Coding challenge: Cart totals

Create signals for cart lines and a tax rate, then derive subtotal, tax, and grand total. Do not store any derived total as writable state.

**Solution:**

```ts
import { computed, signal } from '@angular/core';

interface CartLine {
  name: string;
  quantity: number;
  unitPrice: number;
}

export class CartSummary {
  lines = signal<CartLine[]>([
    { name: 'Notebook', quantity: 2, unitPrice: 4.5 },
    { name: 'Pen', quantity: 3, unitPrice: 1.25 },
  ]);
  taxRate = signal(0.08);

  subtotal = computed(() => this.lines().reduce(
    (sum, line) => sum + line.quantity * line.unitPrice,
    0,
  ));
  tax = computed(() => this.subtotal() * this.taxRate());
  total = computed(() => this.subtotal() + this.tax());
}
```

Changing a line or tax rate updates the derived values automatically. For currency presentation, format the values in the template with Angular's currency pipe.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
