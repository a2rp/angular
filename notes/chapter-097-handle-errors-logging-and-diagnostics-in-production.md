# Chapter 097 - Handle Errors, Logging, and Diagnostics in Production

| [Course home](../README.md) | Previous: [Chapter 096 - Cache Data and Improve Runtime Performance](./chapter-096-cache-data-and-improve-runtime-performance.md) | Next: [Chapter 098 - Test Angular Applications from Unit to End-to-End](./chapter-098-test-angular-applications-from-unit-to-end-to-end.md) |

**Section:** Accessibility, performance, and quality  
**Prerequisites:** Chapters 046, 081, and 094.  
**Core idea:** Production applications need useful diagnostics without exposing secrets or confusing users. Handle expected errors near the operation, centralize unexpected error reporting, and provide a safe recovery path.

## Expected and unexpected errors

Expected errors include invalid form input, a missing record, or a temporary network failure. Handle them near the feature so the user receives a useful next step. Unexpected errors indicate a defect or unhandled condition; report them through a centralized diagnostic boundary.

```ts
try {
  await this.saveChanges();
} catch {
  this.message.set('Changes could not be saved. Try again.');
}
```

Do not show raw exception text to users. It may contain implementation details or sensitive values.

## Angular `ErrorHandler`

Angular provides a global error handling boundary. A custom handler can report unexpected errors to an approved monitoring service:

```ts
@Injectable()
export class AppErrorHandler implements ErrorHandler {
  private reporter = inject(ErrorReporter);

  handleError(error: unknown): void {
    this.reporter.capture(error);
    console.error('Unexpected application error');
  }
}
```

Register it with the `ErrorHandler` token. Preserve useful diagnostics in development, but avoid logging raw user data or tokens in production. A global handler does not replace local error handling for expected failures.

## Structured logging

Useful events can include operation name, route category, request correlation ID, and a safe error code. Do not log passwords, access tokens, full form contents, or private response bodies. Apply retention and access controls to monitoring data.

## Error boundaries in user experience

Provide:

- A clear message describing what failed.
- A retry action when retry is safe.
- A way to preserve user input when possible.
- A route back to a stable page if the current view cannot recover.
- A support or reference ID for serious failures.

## Source maps and production builds

Source maps can help map minified stack traces back to source. Decide whether to publish them publicly or upload them privately to monitoring. Avoid exposing source maps containing sensitive comments, secrets, or internal source if that is not intended.

## Diagnostics for rendering and hydration

Monitor server render failures, hydration mismatches, chunk load errors, and client exceptions. A lazy chunk deployment mismatch can strand users on an old page; provide a safe retry or refresh path and deploy build assets consistently.

## Common beginner mistakes

- Treating a global error handler as a replacement for feature-level error states.
- Displaying raw server exception messages.
- Logging form payloads or authorization headers.
- Swallowing errors without recording or informing the user.
- Publishing source maps without a release policy.
- Retrying destructive actions without checking whether repeat is safe.

## Quick questions with answers

1. **Where should expected API errors normally be handled?** Near the feature operation that can give context and a recovery action.
2. **What is `ErrorHandler` for?** A global boundary for uncaught application errors.
3. **What should never be logged casually?** Credentials, raw sensitive form values, and private response bodies.
4. **Why keep a reference ID in an error message?** It can help support correlate a user report with a protected diagnostic record.
5. **What can source maps reveal?** Original source structure and code, so control how they are published.

## Exercises with solutions

### Exercise 1: User-facing error

The server returns an HTML stack trace after save failure. Should the UI render it?

**Solution:** No. Log a sanitized diagnostic through a protected channel and show a concise, safe message with a retry option if appropriate.

### Exercise 2: Global versus local handling

Should a global handler decide that an invalid email is a system crash?

**Solution:** No. Form validation is an expected feature state and should be handled by the form itself.

### Exercise 3: Safe logs

An interceptor logs every request header. What should be changed?

**Solution:** Redact or omit sensitive headers such as authorization and cookies. Log only the metadata necessary for diagnosis.

## Coding challenge: Safe API error mapping

Map common HTTP errors to user messages while retaining a safe diagnostic category.

**Solution:**

```ts
function toUserMessage(error: HttpErrorResponse): string {
  if (error.status === 0) return 'Check your connection and try again.';
  if (error.status === 404) return 'The requested item was not found.';
  if (error.status >= 500) return 'The service is temporarily unavailable.';
  return 'The request could not be completed.';
}

load(): void {
  this.api.load().subscribe({
    next: data => this.data.set(data),
    error: error => {
      this.reporter.capture({ category: 'catalog-load', status: error.status });
      this.message.set(toUserMessage(error));
    },
  });
}
```

Do not send raw request bodies or credentials to the reporter. Include correlation metadata only when it is safe and useful.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
