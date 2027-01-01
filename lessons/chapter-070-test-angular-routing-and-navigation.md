# Chapter 070 - Test Angular Routing and Navigation

| [Course home](../README.md) | Previous: [Chapter 069 - Customize Route Reuse and Navigation Behavior](./chapter-069-customize-route-reuse-and-navigation-behavior.md) | Next: [Chapter 071 - Choose the Right Angular Forms Approach](./chapter-071-choose-the-right-angular-forms-approach.md) |

**Section:** Routing and navigation  
**Prerequisites:** Chapters 061 through 069 and basic Angular testing.  
**Core idea:** Router tests should verify user-visible navigation behavior, route parameters, redirects, guards, and rendered components. Use a real router in a test environment rather than testing only route configuration objects.

## Configure router testing

Angular provides router testing utilities that configure routes and allow navigation in a test. The current recommended setup uses `provideRouter` with the test environment's router support; API names can vary by Angular release, so follow the installed version's testing conventions.

```ts
beforeEach(() => {
  TestBed.configureTestingModule({
    providers: [
      provideRouter([
        { path: 'home', component: HomePageComponent },
        { path: 'help', component: HelpPageComponent },
      ]),
    ],
  });
});
```

Create a host component containing `RouterOutlet` when the test needs to assert which routed component renders.

## Test navigation

```ts
const router = TestBed.inject(Router);
await router.navigateByUrl('/help');
expect(router.url).toBe('/help');
```

For route rendering, use a router testing harness if available in the project's Angular version. A harness simplifies navigation to a URL and retrieving the activated component.

```ts
const harness = await RouterTestingHarness.create();
const component = await harness.navigateByUrl('/help', HelpPageComponent);
expect(component).toBeInstanceOf(HelpPageComponent);
```

## Test parameters and query strings

Navigate to a URL with parameters and assert the component receives the expected value:

```ts
const component = await harness.navigateByUrl('/products/item-7?tab=reviews', ProductPageComponent);
expect(component.id()).toBe('item-7');
```

Prefer assertions about the component's public behavior or rendered output rather than internal router implementation details.

## Test redirects and not-found routes

Navigate to a legacy path, then assert the resulting URL or destination component. Navigate to an unknown route and verify the not-found page appears. This catches route ordering mistakes.

## Test guards

Provide a fake session service with signed-in and signed-out states. Test both allowed and redirected navigation.

```ts
const sessionFake = { isSignedIn: () => false };
```

Assert the final URL and ensure the protected component is not activated when access is denied. Remember that guard tests do not prove server authorization.

## Test resolver behavior

Use a fake data service that returns a controlled Observable. Assert the route displays resolved data, and test the error or not-found path separately.

## Async timing and stability

Router navigation can be asynchronous because of guards, resolvers, and lazy imports. Await navigation or harness methods. Avoid fixed sleeps; they make tests slow and flaky. Use deterministic observables and the test framework's stability tools.

## Common beginner mistakes

- Testing only that a route object exists and not navigating to it.
- Forgetting to await navigation in async tests.
- Using real authentication or API services in route tests.
- Not testing redirect and wildcard order.
- Adding arbitrary timeouts instead of awaiting router stability.
- Treating a client-side guard test as proof of backend security.

## Quick questions with answers

1. **What should a router test verify?** Navigation outcome and relevant rendered behavior.
2. **Why await a navigation test?** Guards, resolvers, and lazy loading may make it asynchronous.
3. **How can guard behavior be tested deterministically?** Supply a fake service for each access state.
4. **What catches wildcard ordering problems?** Navigate to a known path and an unknown path, then assert their destinations.
5. **Should tests use fixed sleeps for router navigation?** Usually no; await router operations or harness stability.

## Exercises with solutions

### Exercise 1: Navigation assertion

After navigating to `/help`, what is a basic assertion?

**Solution:** `expect(router.url).toBe('/help')`, and for a rendering test also assert that the help component is activated or rendered.

### Exercise 2: Signed-out guard test

What should be asserted when a fake session reports signed out and a protected URL is requested?

**Solution:** The router ends at the configured login URL and the protected component is not activated.

### Exercise 3: Remove flakiness

A test waits `setTimeout(..., 1000)` for lazy navigation. What is better?

**Solution:** Await the router navigation or use a router testing harness so the test completes when navigation is stable.

## Coding challenge: Test a route redirect

Set up a legacy route redirecting to `/home`, navigate to it, and assert the final URL.

**Solution:**

```ts
describe('route redirects', () => {
  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [provideRouter([
        { path: 'home', component: HomePageComponent },
        { path: 'start', redirectTo: 'home', pathMatch: 'full' },
      ])],
    });
  });

  it('redirects the old path to home', async () => {
    const router = TestBed.inject(Router);
    await router.navigateByUrl('/start');
    expect(router.url).toBe('/home');
  });
});
```

This checks actual route processing rather than merely inspecting the route record.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
