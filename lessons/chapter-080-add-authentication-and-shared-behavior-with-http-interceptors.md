# Chapter 080 - Add Authentication and Shared Behavior with HTTP Interceptors

| [Course home](../README.md) | Previous: [Chapter 079 - Send Query Parameters, Headers, and Request Bodies](./chapter-079-send-query-parameters-headers-and-request-bodies.md) | Next: [Chapter 081 - Handle HTTP Errors, Retries, Timeouts, and Cancellation](./chapter-081-handle-http-errors-retries-timeouts-and-cancellation.md) |

**Section:** HTTP and data access  
**Prerequisites:** Chapters 078 and 079, plus dependency injection.  
**Core idea:** An HTTP interceptor applies cross-cutting request or response behavior in one place. Functional interceptors can add approved headers, log safe metadata, or handle common errors without duplicating logic in every service.

## Configure a functional interceptor

```ts
bootstrapApplication(AppComponent, {
  providers: [
    provideHttpClient(withInterceptors([requestIdInterceptor])),
  ],
});
```

Interceptors run in the configured order for outgoing requests and unwind for responses. Keep the chain short and each interceptor focused.

## Add a request ID

```ts
export const requestIdInterceptor: HttpInterceptorFn = (request, next) => {
  const requestId = crypto.randomUUID();
  const updated = request.clone({
    setHeaders: { 'X-Request-Id': requestId },
  });
  return next(updated);
};
```

Requests are immutable, so clone to change headers or URL. Avoid adding identifying or sensitive values without a clear server contract.

## Add authorization only to trusted API destinations

```ts
export const authInterceptor: HttpInterceptorFn = (request, next) => {
  const token = inject(SessionTokenService).accessToken();
  const isTrustedApi = request.url.startsWith('/api/');

  if (!token || !isTrustedApi) return next(request);

  return next(request.clone({
    setHeaders: { Authorization: `Bearer ${token}` },
  }));
};
```

Never attach a bearer token to arbitrary external URLs. For absolute API URLs, compare parsed origins against an explicit allowlist instead of using a loose string prefix. The server must validate tokens and permissions.

## Intercept errors

```ts
export const apiErrorInterceptor: HttpInterceptorFn = (request, next) =>
  next(request).pipe(
    catchError((error: HttpErrorResponse) => {
      if (error.status === 401) {
        inject(SessionService).handleExpiredSession();
      }
      return throwError(() => error);
    }),
  );
```

Do not swallow errors globally unless every caller should receive a fallback. A shared interceptor can log or trigger a global session flow, while feature services decide how to present expected failures.

## Loading indicators

An interceptor can track in-flight request counts for a global loading indicator. Ensure every request decrements in `finalize`, including errors and cancellation. Exclude background or polling requests when appropriate, and avoid making a global spinner flash for tiny operations.

## Request context

Angular request context tokens can pass metadata such as "skip global loader" without adding a server header. Use context for client-side interceptor configuration, not as a security signal.

## Common beginner mistakes

- Attaching credentials to all requests, including third-party origins.
- Modifying a request without cloning it.
- Swallowing all errors so callers cannot react.
- Logging authorization headers or full sensitive request bodies.
- Using one interceptor for unrelated application responsibilities.
- Failing to decrement a global loading counter on error or cancellation.

## Quick questions with answers

1. **Why clone an HTTP request?** Requests are immutable.
2. **Where should a cross-cutting request ID be added?** A focused interceptor.
3. **Should a bearer token be sent to every URL?** No, only to explicitly trusted API destinations.
4. **What should an error interceptor usually do after global handling?** Re-throw when callers still need to handle the error.
5. **What must loading counters handle?** Success, error, and cancellation paths.

## Exercises with solutions

### Exercise 1: Add a common header

How can an interceptor add `X-App-Version` without mutating the original request?

**Solution:** Clone it with `request.clone({ setHeaders: { 'X-App-Version': version } })` and pass the clone to `next`.

### Exercise 2: Protect an external URL

Why is `request.url.startsWith('https://api.example')` a weak origin check?

**Solution:** A crafted hostname such as `https://api.example.attacker.test` shares the prefix. Parse the URL and compare its exact origin against an allowlist.

### Exercise 3: Preserve feature handling

An interceptor reports a 401 globally. Should it always return `of(null)`?

**Solution:** No. Swallowing the error hides it from the caller. Re-throw unless the interceptor's contract explicitly replaces the response.

## Coding challenge: Safe API token interceptor

Write a functional interceptor that attaches a token only to same-origin `/api/` requests and otherwise leaves requests unchanged.

**Solution:**

```ts
export const apiTokenInterceptor: HttpInterceptorFn = (request, next) => {
  const token = inject(SessionTokenService).accessToken();
  const url = new URL(request.url, globalThis.location?.origin ?? 'http://localhost');
  const sameOrigin = !globalThis.location || url.origin === globalThis.location.origin;
  const apiPath = url.pathname.startsWith('/api/');

  if (!token || !sameOrigin || !apiPath) return next(request);

  return next(request.clone({
    setHeaders: { Authorization: `Bearer ${token}` },
  }));
};
```

For server rendering, inject a platform-aware origin/configuration service instead of relying on `location`. The exact allowed API origin should be explicit in the application environment.

## References

- [Angular documentation](https://angular.dev/overview); [Angular HTTP interceptors](https://angular.dev/guide/http/interceptors)
