# Chapter 081 - Handle HTTP Errors, Retries, Timeouts, and Cancellation

| [Course home](../README.md) | Previous: [Chapter 080 - Add Authentication and Shared Behavior with HTTP Interceptors](./chapter-080-add-authentication-and-shared-behavior-with-http-interceptors.md) | Next: [Chapter 082 - Build Typed API Services and Manage Remote Data](./chapter-082-build-typed-api-services-and-manage-remote-data.md) |

**Section:** HTTP and data access  
**Prerequisites:** Chapters 078 through 080 and RxJS basics.  
**Core idea:** Network requests can fail, take too long, or become irrelevant before they finish. Handle expected errors, use bounded retry policies only when safe, and cancel stale work through Observable teardown.

## Understand `HttpErrorResponse`

`HttpClient` reports unsuccessful responses through the error channel as `HttpErrorResponse`. Inspect status codes and response shape carefully, but do not expose raw server details directly to users.

```ts
catchError((error: HttpErrorResponse) => {
  if (error.status === 0) {
    return throwError(() => new Error('Network unavailable'));
  }
  if (error.status === 404) {
    return throwError(() => new Error('Record not found'));
  }
  return throwError(() => new Error('Request failed'));
})
```

Status `0` commonly indicates a network-level issue, CORS problem, or client-side failure. It does not identify the exact cause by itself.

## Recover with `catchError`

```ts
loadItems(): Observable<Item[]> {
  return this.http.get<Item[]>('/api/items').pipe(
    catchError(error => {
      this.logger.warn('Could not load items', error);
      return of([]);
    }),
  );
}
```

Use a fallback only if it preserves the meaning of the UI. An empty list can conceal failure, so an explicit `{status: 'error'}` state may be better.

## Retry with limits

```ts
request$.pipe(
  retry({ count: 2, delay: 500 }),
);
```

Retry is appropriate only for likely transient failures and operations safe to repeat. Avoid automatically retrying a payment or other non-idempotent write unless the API supports idempotency keys and the policy is designed for it.

Exponential backoff with jitter is commonly used for distributed services to avoid synchronized retry storms. Bound the number of attempts and offer a user recovery path.

## Add a timeout

An RxJS timeout can bound how long the client waits for a value:

```ts
request$.pipe(
  timeout({ first: 8000 }),
  catchError(error => {
    if (error instanceof TimeoutError) {
      return throwError(() => new Error('The request took too long'));
    }
    return throwError(() => error);
  }),
);
```

Angular versions may also expose HTTP request timeout options. Know whether that option measures the backend request or an entire interceptor chain. Choose a single clear timeout policy and test it.

## Cancel obsolete requests

For changing search input, use `switchMap`:

```ts
results$ = query$.pipe(
  debounceTime(250),
  distinctUntilChanged(),
  switchMap(query => this.http.get<Item[]>('/api/items', {
    params: { q: query },
  })),
);
```

When a newer query arrives, the previous inner subscription is canceled. This avoids stale results and can abort the client-side request. It does not guarantee the server did not already process it.

## Manage loading and errors

Model requests with states such as loading, success, and error. Reset loading in `finalize`, but account for multiple concurrent requests. For one request at a time:

```ts
this.loading.set(true);
this.http.get<Item[]>('/api/items').pipe(
  finalize(() => this.loading.set(false)),
).subscribe({
  next: items => this.items.set(items),
  error: () => this.error.set('Items could not be loaded.'),
});
```

## Common beginner mistakes

- Retrying indefinitely.
- Retrying a write that could duplicate a server-side action.
- Showing raw error payloads to users.
- Treating status `0` as proof of a specific network cause.
- Forgetting cancellation for stale typeahead requests.
- Using one loading boolean for overlapping concurrent requests.

## Quick questions with answers

1. **What does status 0 commonly indicate?** A network-level or client-side failure such as connectivity or CORS, but it is not diagnostic by itself.
2. **When is retry safe?** When the failure may be transient and repeating the operation is safe or made idempotent.
3. **Which operator cancels stale inner HTTP work?** `switchMap`.
4. **What does timeout do?** Errors or otherwise terminates a stream when its expected value does not arrive in time.
5. **Can cancellation undo server processing?** No guarantee; it primarily cancels client-side observation or transport work.

## Exercises with solutions

### Exercise 1: Payment retry

A payment request times out after the server may have accepted it. Should the client blindly retry?

**Solution:** No. Use an idempotency mechanism or reconcile the payment state before retrying.

### Exercise 2: Search cancellation

The user types `cat`, then `catalog`. Which operator ensures the older search no longer determines the result stream?

**Solution:** `switchMap`.

### Exercise 3: Safe user message

Should a UI display `error.error.stack` from a server response?

**Solution:** No. Log appropriate diagnostics securely and show a safe message with a retry or support action.

## Coding challenge: Bounded and cancelable search

Build a search pipeline that debounces input, cancels older requests, applies a timeout, and returns an explicit error state.

**Solution:**

```ts
type SearchState<T> =
  | { status: 'success'; value: T[] }
  | { status: 'error'; message: string };

readonly searchState$ = this.query$.pipe(
  map(value => value.trim()),
  debounceTime(250),
  distinctUntilChanged(),
  switchMap(query => this.http.get<Item[]>('/api/items', { params: { q: query } }).pipe(
    timeout({ first: 8000 }),
    map(value => ({ status: 'success', value }) as SearchState<Item>),
    catchError(() => of({
      status: 'error',
      message: 'Search could not be completed. Try again.',
    } as SearchState<Item>)),
  )),
);
```

The per-request error handler keeps future searches alive, and `switchMap` ensures a new term replaces the old request.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
