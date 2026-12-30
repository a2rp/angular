# Chapter 055 - Connect RxJS Streams with Angular Signals

| [Course home](../README.md) | Previous: [Chapter 054 - Handle RxJS Errors, Cancellation, and Cleanup](./chapter-054-handle-rxjs-errors-cancellation-and-cleanup.md) | Next: [Chapter 056 - Choose a State Management Pattern for an Angular App](./chapter-056-choose-a-state-management-pattern-for-an-angular-app.md) |

**Section:** Services and dependency injection  
**Prerequisites:** Chapters 041 through 045 and 052 through 054.  
**Core idea:** Angular's RxJS interop helpers bridge stream-oriented workflows and signal-oriented state. Use `toSignal` to read an Observable as a current value and `toObservable` to turn signal changes into a stream.

## Convert an Observable with `toSignal`

`toSignal` subscribes to an Observable and exposes its latest value as a signal. Create it once in a component or service injection context.

```ts
import { toSignal } from '@angular/core/rxjs-interop';

readonly profile = toSignal(this.profileService.load(), {
  initialValue: null,
});
```

Template:

```html
@if (profile(); as current) {
  <h2>{{ current.name }}</h2>
} @else {
  <p>Loading profile...</p>
}
```

The `initialValue` determines what the signal returns before the first emission. Alternatively, some streams guarantee a synchronous first value, which can be expressed with the corresponding option, but only use that when it is truly guaranteed.

## Error and completion behavior

If the source errors, reading the signal can surface that error. Handle expected failures in the Observable pipeline before converting, or model an explicit loading/success/error value.

```ts
type ResultState<T> =
  | { status: 'loading' }
  | { status: 'success'; value: T }
  | { status: 'error'; message: string };
```

This makes template states explicit and avoids confusing `null` with a successful empty value.

## Convert a signal with `toObservable`

`toObservable` creates an Observable that emits when a signal changes. Use it when RxJS operators are useful for the changing values.

```ts
import { toObservable } from '@angular/core/rxjs-interop';

query = signal('');
query$ = toObservable(this.query);

results$ = this.query$.pipe(
  debounceTime(300),
  distinctUntilChanged(),
  switchMap(term => this.catalog.search(term)),
);
```

The signal remains the source for the current query. The Observable provides time-based and cancellation behavior.

## Keep one source of truth

Avoid maintaining both a writable signal and a subject with manually copied values. Choose which object owns the value, then adapt at the boundary.

```ts
private queryState = signal('');
readonly query = this.queryState.asReadonly();
readonly query$ = toObservable(this.queryState);

setQuery(value: string): void {
  this.queryState.set(value);
}
```

Now the signal is the source of truth and the Observable is an adapter.

## Subscription ownership

`toSignal` normally cleans up its subscription with the current injection context. It can be configured not to auto-clean up in specific advanced cases, but then the caller must own teardown. Do not put `toSignal` inside a method that runs repeatedly because that can create repeated subscriptions.

`toObservable` also relies on an injection context by default. Create it during setup and reuse the resulting stream.

## Signals and stream operators together

A common design is:

1. Signal holds immediate local state.
2. `toObservable` exposes changes to RxJS.
3. RxJS performs debounce, cancellation, and async work.
4. `toSignal` exposes the resulting current state to the template.

```ts
query = signal('');
resultState = toSignal(
  toObservable(this.query).pipe(
    debounceTime(250),
    switchMap(term => this.searchService.search(term).pipe(
      map(items => ({ status: 'success', items } as const)),
      startWith({ status: 'loading' } as const),
      catchError(() => of({ status: 'error' } as const)),
    )),
  ),
  { initialValue: { status: 'loading' } as const },
);
```

Keep inferred union types understandable. Naming a `SearchState` type is often clearer in production code.

## Common beginner mistakes

- Creating `toSignal()` repeatedly in event handlers or getters.
- Omitting an initial value when the stream does not synchronously emit.
- Assuming a failed source automatically becomes a friendly UI state.
- Maintaining duplicate signal and Subject values without a synchronization design.
- Creating `toObservable()` outside an injection context without supplying one.
- Using RxJS for simple local state that a signal handles more clearly.

## Quick questions with answers

1. **What does `toSignal` provide?** The latest Observable value as a signal.
2. **Why provide an initial value?** The stream may not emit immediately, but the template still needs a defined state.
3. **What does `toObservable` enable?** Applying Observable operators to changes in a signal.
4. **Where should interop helpers be created?** Usually once in component or service setup with an injection context.
5. **Why avoid a signal plus a copied Subject?** Two writable sources can drift out of sync.

## Exercises with solutions

### Exercise 1: Stream with no immediate value

An HTTP Observable emits after a network delay. What should `toSignal` receive?

**Solution:** A meaningful `initialValue`, such as `null` or an explicit loading state.

### Exercise 2: Debounce state

A signal contains search text. Which adapter lets you debounce changes with RxJS?

**Solution:** Use `toObservable(searchSignal).pipe(debounceTime(...))`.

### Exercise 3: Repeated conversion

Why should a component not call `toSignal(source$)` on every button click?

**Solution:** Each conversion can create another subscription and lifecycle owner. Create the signal once and update the source or state instead.

## Coding challenge: Search state adapter

Create a query signal, debounce its values, switch to a search request, and expose the latest results as a signal with an empty initial list.

**Solution:**

```ts
import { Component, signal } from '@angular/core';
import { toObservable, toSignal } from '@angular/core/rxjs-interop';
import { debounceTime, distinctUntilChanged, startWith, switchMap } from 'rxjs';

@Component({
  selector: 'app-search-results',
  standalone: true,
  template: `
    <input [value]="query()" (input)="readQuery($event)" aria-label="Search">
    @for (item of results(); track item.id) {
      <p>{{ item.name }}</p>
    }
  `,
})
export class SearchResultsComponent {
  private searchService = inject(SearchService);
  query = signal('');
  results = toSignal(
    toObservable(this.query).pipe(
      startWith(this.query()),
      debounceTime(250),
      distinctUntilChanged(),
      switchMap(term => this.searchService.search(term)),
    ),
    { initialValue: [] as SearchItem[] },
  );

  readQuery(event: Event): void {
    if (event.target instanceof HTMLInputElement) {
      this.query.set(event.target.value);
    }
  }
}
```

The component keeps the current query as a signal, applies stream-specific behavior at the boundary, and renders the latest result list as a signal.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
