# Chapter 053 - Transform and Combine Streams with RxJS Operators

| [Course home](../README.md) | Previous: [Chapter 052 - Understand RxJS Observables and Subscriptions](./chapter-052-understand-rxjs-observables-and-subscriptions.md) | Next: [Chapter 054 - Handle RxJS Errors, Cancellation, and Cleanup](./chapter-054-handle-rxjs-errors-cancellation-and-cleanup.md) |

**Section:** Services and dependency injection  
**Prerequisites:** Chapter 052.  
**Core idea:** RxJS operators transform, filter, combine, and coordinate Observable values. `pipe` composes operators into a readable data flow without manually nesting subscriptions.

## Transform values with `map`

`map` converts each emitted value into another value:

```ts
import { map } from 'rxjs';

const names$ = users$.pipe(map(users => users.map(user => user.name)));
```

The source remains unchanged. The resulting Observable emits the transformed data.

## Filter values

`filter` keeps only values that satisfy a condition:

```ts
const activeUsers$ = users$.pipe(
  map(users => users.filter(user => user.active)),
);
```

For filtering a stream of individual values, use RxJS `filter`:

```ts
const positiveNumbers$ = numbers$.pipe(filter(value => value > 0));
```

Do not confuse the array method `Array.filter` inside a `map` with the RxJS stream operator `filter`.

## Ignore repeated values

`distinctUntilChanged` suppresses consecutive duplicate values:

```ts
query$.pipe(
  map(value => value.trim()),
  distinctUntilChanged(),
);
```

By default, objects are compared by identity. Provide a comparator when structural equality is required, but be mindful of its cost.

## Flatten asynchronous work

Flattening operators take an emitted value that starts another Observable and combine the inner results. Pick the operator according to the required behavior:

| Operator | Behavior | Typical use |
| --- | --- | --- |
| `switchMap` | Cancel previous inner subscription and use latest | Search suggestions |
| `concatMap` | Queue inner work in order | Ordered writes |
| `mergeMap` | Run inner work concurrently | Independent parallel requests |
| `exhaustMap` | Ignore new source values while current inner work runs | Prevent repeated form submissions |

Example latest search:

```ts
const results$ = query$.pipe(
  debounceTime(250),
  distinctUntilChanged(),
  switchMap(query => this.catalog.search(query)),
);
```

Example save requests in order:

```ts
const saves$ = saveClicks$.pipe(
  concatMap(formValue => this.api.save(formValue)),
);
```

## Combine sources

`combineLatest` emits after each source has emitted at least once, then emits whenever any source changes, using the latest value from each:

```ts
const viewModel$ = combineLatest({
  user: user$,
  preferences: preferences$,
}).pipe(
  map(({ user, preferences }) => ({
    displayName: preferences.showNickname ? user.nickname : user.name,
  })),
);
```

`forkJoin` waits for finite sources to complete and emits their final values together. It is suitable for a set of independent one-time requests, not for never-ending streams.

## Timing operators

- `debounceTime` waits for a quiet period before emitting the latest value.
- `throttleTime` limits how frequently values pass through.
- `auditTime` emits the latest value after a time window.

Choose based on the interaction. Search fields often need debounce. A resize event may need throttling or auditing. These operators change timing and should be explained in tests.

## Keep the pipeline readable

```ts
readonly suggestions$ = this.search.valueChanges.pipe(
  startWith(this.search.value),
  map(value => value.trim()),
  debounceTime(250),
  distinctUntilChanged(),
  filter(value => value.length >= 2),
  switchMap(value => this.catalog.search(value)),
  catchError(() => of([])),
);
```

Operators are applied from top to bottom. Name complex pipelines and factor repeated domain logic into a function or service.

## Common beginner mistakes

- Choosing `mergeMap` for search and allowing old results to arrive later.
- Choosing `switchMap` for writes that must all complete in order.
- Using `forkJoin` with a source that never completes.
- Forgetting that `combineLatest` waits for every source's first value.
- Putting a side effect in `map` instead of using a dedicated side-effect approach.
- Building a pipeline too dense to explain or test.

## Quick questions with answers

1. **Which operator changes each value?** `map`.
2. **Which flattening operator is common for latest-only searches?** `switchMap`.
3. **Which operator queues work in source order?** `concatMap`.
4. **When does `combineLatest` first emit?** After every input source has emitted at least once.
5. **What kind of source suits `forkJoin`?** Finite sources that complete, such as one-time requests.

## Exercises with solutions

### Exercise 1: Suppress duplicate terms

What operator suppresses consecutive repeated search text?

**Solution:** `distinctUntilChanged()`, usually after normalizing whitespace or case.

### Exercise 2: Protect submit from double clicks

A form submission should ignore extra clicks until the current request finishes. Which flattening operator fits?

**Solution:** `exhaustMap`, because it ignores new source values while the current inner Observable is active.

### Exercise 3: Load a page model

You need the latest user and theme whenever either changes. Which combining operator fits?

**Solution:** `combineLatest`, assuming both sources emit an initial value.

## Coding challenge: Search results pipeline

Build a pipeline that trims input, waits for 300 ms, ignores duplicates, skips empty queries, and cancels older searches.

**Solution:**

```ts
readonly results$ = this.query.valueChanges.pipe(
  map(query => query.trim()),
  debounceTime(300),
  distinctUntilChanged(),
  switchMap(query => query ? this.catalog.search(query) : of([])),
);
```

The pipeline performs text normalization before deduplication, waits for typing to pause, and uses `switchMap` so only the most recent search remains relevant. Add error recovery at the appropriate boundary for the application's desired behavior.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
