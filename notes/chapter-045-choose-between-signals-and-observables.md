# Chapter 045 - Choose Between Signals and Observables

| [Course home](../README.md) | Previous: [Chapter 044 - Use Signal-Based Inputs, Outputs, and Queries](./chapter-044-use-signal-based-inputs-outputs-and-queries.md) | Next: [Chapter 046 - Create Reusable Services](./chapter-046-create-reusable-services.md) |

**Section:** Component composition and reactivity  
**Prerequisites:** Chapters 041 through 044 and basic RxJS concepts.  
**Core idea:** Signals represent a current reactive value. Observables represent a stream of values over time. Angular applications often use both, choosing the tool that best describes each piece of work.

## Current value or sequence?

A signal answers, "What is the value now?" An Observable describes, "What values or events may arrive over time?"

```ts
const selectedTab = signal('overview');
```

This is a current selection. By contrast, user keystrokes are a stream:

```ts
const searchChanges$ = fromEvent(inputElement, 'input');
```

The dollar suffix is a common naming convention for an Observable, not a language requirement.

## Where signals fit well

Signals work naturally for synchronous state that templates read:

- selected item or tab
- open or closed state
- current local form display state
- values derived from other local state
- cached state exposed by a service

```ts
count = signal(0);
isEven = computed(() => this.count() % 2 === 0);
```

Angular tracks the reads in templates and computed functions. A signal does not itself represent an unbounded sequence of future events.

## Where Observables fit well

Observables are helpful for asynchronous sequences and transformations:

- keyboard events with debounce
- HTTP request streams and cancellation
- combining multiple event sources
- WebSocket messages
- retrying or switching between async work

```ts
readonly results$ = this.searchControl.valueChanges.pipe(
  debounceTime(250),
  distinctUntilChanged(),
  switchMap(term => this.catalog.search(term ?? '')),
);
```

`switchMap` cancels the prior inner subscription when a newer term arrives. This is useful for typeahead searches where older responses should not replace newer results.

## Bridge streams into templates

Angular's `AsyncPipe` subscribes to an Observable and disposes of the subscription when the view is destroyed.

```html
@if (results$ | async; as results) {
  @for (result of results; track result.id) {
    <p>{{ result.name }}</p>
  }
}
```

Use `toSignal` when imperative component code needs a current-value signal derived from an Observable:

```ts
import { toSignal } from '@angular/core/rxjs-interop';

readonly results = toSignal(this.results$, { initialValue: [] });
```

Create `toSignal` in an injection context, usually once during component or service setup. Avoid creating a new subscription on every method call.

## Bridge signals into streams

Use `toObservable` when an Observable pipeline should react to signal changes:

```ts
import { toObservable } from '@angular/core/rxjs-interop';

query = signal('');
query$ = toObservable(this.query);

results$ = this.query$.pipe(
  debounceTime(250),
  distinctUntilChanged(),
  switchMap(term => this.catalog.search(term)),
);
```

The signal represents the current query. The Observable pipeline applies time-based behavior and request switching.

## Subscription lifetime

Prefer `AsyncPipe`, `toSignal`, or lifecycle-aware interop instead of unmanaged subscriptions. If subscribing manually, define exactly how and when to unsubscribe.

```ts
private destroyRef = inject(DestroyRef);

constructor() {
  this.events$.pipe(takeUntilDestroyed(this.destroyRef)).subscribe(event => {
    this.handleEvent(event);
  });
}
```

Manual subscriptions are sometimes appropriate, but cleanup must be part of the design. A stream that completes on its own has a different lifetime from a long-lived event stream.

## A practical decision guide

1. If the code needs one current value for a template, start with a signal.
2. If the code needs a sequence, timing, cancellation, or stream operators, start with an Observable.
3. Use `computed` for pure state derivation.
4. Use `AsyncPipe` or interop helpers to connect the models.
5. Keep one clear source of truth. Avoid maintaining duplicate signal and Observable copies without a reason.

## Common beginner mistakes

- Treating a signal as an event stream.
- Converting every Observable to a signal and losing the value of stream operators.
- Creating `toSignal` repeatedly, which can create repeated subscriptions.
- Calling `.subscribe()` without an unsubscribe or completion strategy.
- Using effects as a replacement for `switchMap` request cancellation.
- Keeping synchronized copies in both a signal and a subject without clear ownership.

## Quick questions with answers

1. **Which model stores a current value?** A signal.
2. **Which model naturally represents many values arriving over time?** An Observable.
3. **What does `switchMap` help with in typeahead search?** It switches to the newest request and unsubscribes from the older one.
4. **How can a template safely render an Observable?** Use `AsyncPipe`.
5. **What must be considered for a manual subscription?** Its lifetime and cleanup.

## Exercises with solutions

### Exercise 1: Choose a model

The app stores whether a sidebar is open. Which is the simpler model?

**Solution:** A boolean signal, because the app needs the current state.

### Exercise 2: Debounced search

The app should wait 300 ms after typing, then request results and cancel older requests. Which model is a natural fit?

**Solution:** Use an Observable pipeline with `debounceTime` and `switchMap`, then render with `AsyncPipe` or convert once with `toSignal`.

### Exercise 3: Prevent a leak

An Observable never completes and code subscribes in a component constructor. What should be added?

**Solution:** Use `takeUntilDestroyed` with the component's destruction context, or use `AsyncPipe` if the stream is only for template rendering.

## Coding challenge: Reactive typeahead

Describe a safe typeahead pipeline that updates results as the user types and does not allow slow old requests to win.

**Solution:**

```ts
import { Component, inject } from '@angular/core';
import { FormControl, ReactiveFormsModule } from '@angular/forms';
import { toSignal } from '@angular/core/rxjs-interop';
import { debounceTime, distinctUntilChanged, startWith, switchMap } from 'rxjs';

@Component({
  selector: 'app-product-search',
  standalone: true,
  imports: [ReactiveFormsModule],
  template: `
    <input [formControl]="query" aria-label="Search products">
    @for (product of products(); track product.id) {
      <p>{{ product.name }}</p>
    }
  `,
})
export class ProductSearchComponent {
  private catalog = inject(CatalogService);
  query = new FormControl('', { nonNullable: true });
  products = toSignal(
    this.query.valueChanges.pipe(
      startWith(this.query.value),
      debounceTime(250),
      distinctUntilChanged(),
      switchMap(term => this.catalog.search(term)),
    ),
    { initialValue: [] },
  );
}
```

The stream handles event timing and cancellation; the template reads a current signal value. `CatalogService.search` should return a typed Observable and handle expected errors.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
