# Chapter 054 - Handle RxJS Errors, Cancellation, and Cleanup

| [Course home](../README.md) | Previous: [Chapter 053 - Transform and Combine Streams with RxJS Operators](./chapter-053-transform-and-combine-streams-with-rxjs-operators.md) | Next: [Chapter 055 - Connect RxJS Streams with Angular Signals](./chapter-055-connect-rxjs-streams-with-angular-signals.md) |

**Section:** Services and dependency injection  
**Prerequisites:** Chapters 052 and 053.  
**Core idea:** An Observable error terminates its execution. Handle expected failures at the right point, cancel work that is no longer needed, and tie long-lived subscriptions to a clear owner lifetime.

## Handle an error with `catchError`

`catchError` receives an error and returns a replacement Observable. Returning a fallback allows the surrounding stream to continue according to the chosen design.

```ts
readonly products$ = this.api.loadProducts().pipe(
  catchError(error => {
    this.logger.warn('Product request failed', error);
    return of([]);
  }),
);
```

Choose a fallback that makes sense. An empty list can be valid for a catalog, but it may hide a failure if the UI needs to distinguish empty from unavailable. Model loading, success, and error states when users need that information.

## Error boundary placement matters

For a long-lived search stream, place `catchError` inside `switchMap` when one request failure should not kill future searches:

```ts
readonly results$ = this.query$.pipe(
  switchMap(query => this.api.search(query).pipe(
    catchError(error => {
      this.logger.warn('Search failed', error);
      return of([]);
    }),
  )),
);
```

If `catchError` is only outside the entire pipeline, a failure may replace and complete the outer stream, preventing later query values from triggering new requests. Choose the boundary based on whether the stream should continue.

## Retry carefully

`retry` resubscribes after an error. Retrying can help with transient failures, but every retry may repeat a request or action. Avoid blind retries for non-idempotent writes unless the server supports safe request identifiers or idempotency handling.

```ts
request$.pipe(
  retry({ count: 2, delay: 500 }),
  catchError(() => of(fallbackValue)),
);
```

For production systems, consider bounded exponential backoff, cancellation, and whether the operation is safe to repeat. A retry is not a substitute for user-facing error handling.

## Cancel stale work

`switchMap` unsubscribes from the prior inner Observable when a newer source value arrives. Angular's HTTP client cancels an in-flight client request when its subscription is canceled. This is useful for typeahead, route changes, and rapidly changing filters.

Other flattening operators have different behavior:

- `concatMap` queues work and preserves order.
- `mergeMap` allows concurrent work.
- `exhaustMap` ignores new values while a request is active.

Cancellation usually stops the client from waiting for a response, but it cannot guarantee a server has undone an action already received.

## Tie subscriptions to a lifetime

For a component subscription, `takeUntilDestroyed` ties cleanup to Angular's destruction lifecycle:

```ts
private destroyRef = inject(DestroyRef);

constructor() {
  this.events$.pipe(
    takeUntilDestroyed(this.destroyRef),
  ).subscribe(event => this.handle(event));
}
```

For template display, `AsyncPipe` handles subscription and teardown. For a stream converted with `toSignal`, Angular manages the subscription according to its injection context unless configured otherwise.

## Finalization for loading state

`finalize` runs when a source completes, errors, or is unsubscribed:

```ts
this.loading.set(true);
this.api.load().pipe(
  finalize(() => this.loading.set(false)),
).subscribe({
  next: data => this.data.set(data),
  error: () => this.error.set('Unable to load data'),
});
```

Be aware that canceling a prior request also runs `finalize`. With overlapping requests, a simple boolean can become inaccurate. Use a request identity or a state model when concurrency is allowed.

## Model request state explicitly

```ts
type LoadState<T> =
  | { status: 'loading' }
  | { status: 'success'; value: T }
  | { status: 'error'; message: string };
```

An explicit state avoids conflating a successful empty result with a failure. Keep implementation details and sensitive error data out of user-facing messages.

## Common beginner mistakes

- Catching an error with an empty fallback that makes failure look like success.
- Placing `catchError` outside a long-lived stream and accidentally terminating future interactions.
- Retrying writes that are not safe to repeat.
- Assuming unsubscription reverses server-side work.
- Forgetting `takeUntilDestroyed` for a manual long-lived subscription.
- Using one boolean loading flag with concurrent requests and showing the wrong state.

## Quick questions with answers

1. **What does `catchError` return?** A replacement Observable for the failed source.
2. **Where should request-specific recovery often go in a search pipeline?** Inside the `switchMap` inner stream if later searches must continue.
3. **What does `finalize` handle?** Completion, error, and unsubscription cleanup.
4. **Does retry guarantee a request is safe?** No. Check whether repeating the operation can cause duplicate effects.
5. **What is a common Angular cleanup tool for subscriptions?** `takeUntilDestroyed` or `AsyncPipe` for template data.

## Exercises with solutions

### Exercise 1: Keep the search alive

An API error causes the search box to stop responding to future terms. Where should recovery be added?

**Solution:** Put `catchError` inside the `switchMap` request Observable so each failed request is replaced while the outer query stream remains active.

### Exercise 2: Retry a payment write

Should a payment request be retried automatically without a server-side idempotency mechanism?

**Solution:** No. Retrying can charge twice if the first request succeeded but its response was lost. Use a safe idempotency design and a bounded retry policy.

### Exercise 3: Loading cleanup

Which operator can reset loading whether a request succeeds, fails, or is canceled?

**Solution:** `finalize`, while accounting for concurrent requests if more than one can be active.

## Coding challenge: Resilient search stream

Create a search Observable that cancels stale requests, catches per-request failures, and emits a user-safe state.

**Solution:**

```ts
type SearchState<T> =
  | { status: 'success'; items: T[] }
  | { status: 'error'; message: string };

readonly state$ = this.query$.pipe(
  map(query => query.trim()),
  debounceTime(250),
  distinctUntilChanged(),
  switchMap(query => this.api.search(query).pipe(
    map(items => ({ status: 'success', items }) as SearchState<Item>),
    catchError(() => of({
      status: 'error',
      message: 'Search is temporarily unavailable.',
    } as SearchState<Item>)),
  )),
);
```

The error message does not reveal internal details, the inner recovery leaves the query stream active, and `switchMap` makes the latest query authoritative.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
