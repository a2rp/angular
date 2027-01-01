# Chapter 100 - Test HTTP Interceptors and Router Features

| [Course home](../README.md) | Previous: [Chapter 099 - Test Components, Services, and Forms](./chapter-099-test-components-services-and-forms.md) | Next: [Chapter 101 - Use Test Doubles, Harnesses, and Stable Test Patterns](./chapter-101-use-test-doubles-harnesses-and-stable-test-patterns.md) |

**Section:** Testing and developer tools  
**Prerequisites:** Chapters 065, 070, 080, 081, and 098.  
**Core idea:** Test interceptors with a controlled HTTP backend and test router behavior by performing navigation. Verify observable outcomes such as request headers, final URLs, guards, redirects, and resolved data.

## Test an HTTP service or interceptor

Configure `HttpClient` with the interceptor and the testing backend:

```ts
TestBed.configureTestingModule({
  providers: [
    provideHttpClient(withInterceptors([requestIdInterceptor])),
    provideHttpClientTesting(),
  ],
});
```

Order matters: configure the client first and the testing backend after it. Retrieve `HttpTestingController`, trigger the request, inspect it, flush a response, and verify no unexpected requests remain.

```ts
const controller = TestBed.inject(HttpTestingController);
service.load().subscribe();

const request = controller.expectOne('/api/items');
expect(request.request.headers.has('X-Request-Id')).toBe(true);
request.flush([]);
controller.verify();
```

## Test auth interceptor boundaries

Provide a fake token service. Verify that a trusted API request gets the expected authorization header and an external URL does not receive the credential. Test the negative case, because preventing token leakage is as important as adding the header.

## Test error interceptor behavior

Flush an error response and assert both global behavior and the caller's expected outcome. If the interceptor rethrows, assert the subscriber receives an error. If it maps the error, assert the documented replacement.

## Test a functional guard

Provide a fake session service and navigate to the protected path. Assert the final router URL and whether the protected component activates.

```ts
const sessionFake = { isSignedIn: () => false };
```

Test both signed-in and signed-out cases. For asynchronous guards, control the Promise or Observable so the result is deterministic.

## Test a resolver

Use a fake data service that returns a known value, navigate to its route, and assert the activated component receives that value. Test missing and failed data separately.

## Test route parameters and redirects

Navigate through the router with a real test URL, such as `/products/item-7?tab=reviews`. Assert the public component state or rendered output. Check redirects and wildcard routing through actual navigation, not only array inspection.

## Stability and cleanup

Await navigation and flush every expected request. Avoid arbitrary sleeps. Call `HttpTestingController.verify()` and reset providers between tests. Tests should not depend on internet access.

## Common beginner mistakes

- Registering HTTP testing providers in the wrong order.
- Forgetting to flush or verify requests.
- Testing only the positive auth-interceptor path.
- Calling the guard directly instead of testing router navigation behavior.
- Using real authentication state or real APIs in route tests.
- Not awaiting asynchronous navigation.

## Quick questions with answers

1. **What can `HttpTestingController` inspect?** Requests sent through the Angular HTTP test backend.
2. **Why test an interceptor's negative case?** To ensure credentials or headers are not applied to untrusted requests.
3. **How should a guard test verify a redirect?** Navigate to a protected route and assert the router's resulting URL.
4. **Why flush test requests?** The HTTP Observable needs a controlled response to complete its behavior.
5. **What should `verify()` detect?** Unexpected or outstanding unhandled requests.

## Exercises with solutions

### Exercise 1: Missing request

The test calls `expectOne('/api/items')` but no request exists. What should you inspect?

**Solution:** Confirm the service method was called and subscribed to, the URL is exact, `HttpClient` uses the testing backend, and providers are configured in the correct order.

### Exercise 2: Token leak

What two cases should an auth interceptor test include?

**Solution:** A trusted API URL receives the token, and an untrusted external URL does not.

### Exercise 3: Guard denial

The fake session is signed out. What assertion proves the guard behavior?

**Solution:** The final URL is the login route and the protected page was not activated.

## Coding challenge: Test an API request with an interceptor

Write a test that verifies an interceptor adds a request ID header and the service receives the flushed response.

**Solution:**

```ts
it('adds a request ID to a catalog call', () => {
  TestBed.configureTestingModule({
    providers: [
      CatalogService,
      provideHttpClient(withInterceptors([requestIdInterceptor])),
      provideHttpClientTesting(),
    ],
  });

  const service = TestBed.inject(CatalogService);
  const controller = TestBed.inject(HttpTestingController);
  let received: Product[] | undefined;

  service.load().subscribe(value => received = value);
  const request = controller.expectOne('/api/products');
  expect(request.request.headers.get('X-Request-Id')).toBeTruthy();
  request.flush([{ id: 'p-1', name: 'Notebook' }]);

  expect(received?.length).toBe(1);
  controller.verify();
});
```

Keep the request ID generator deterministic in a unit test if the exact value matters. This test checks only that the interceptor supplies the required header.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
