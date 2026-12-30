# Chapter 101 - Use Test Doubles, Harnesses, and Stable Test Patterns

| [Course home](../README.md) | Previous: [Chapter 100 - Test HTTP Interceptors and Router Features](./chapter-100-test-http-interceptors-and-router-features.md) | Next: [Chapter 102 - Debug Applications with Browser Tools and Angular DevTools](./chapter-102-debug-applications-with-browser-tools-and-angular-devtools.md) |

**Section:** Testing and developer tools  
**Prerequisites:** Chapters 098 through 100.  
**Core idea:** Test doubles replace dependencies so tests are predictable. Component harnesses let tests interact with reusable UI through a public API. Stable tests focus on user-visible behavior, controlled timing, and clear setup.

## Common test doubles

- **Stub:** Returns a controlled value.
- **Fake:** Provides a lightweight working implementation, such as an in-memory store.
- **Spy:** Records calls so a test can verify an interaction.
- **Mock:** A configured double with expected interactions, often checked by the test framework.

The names overlap across tools. Choose the simplest double that isolates the behavior and keeps the test readable.

## Provide a fake service

```ts
const catalogFake = {
  load: vi.fn(() => of([{ id: 'p1', name: 'Notebook' }])),
};

TestBed.configureTestingModule({
  providers: [{ provide: CatalogService, useValue: catalogFake }],
});
```

Reset spy state between tests. Avoid a fake that duplicates the production service's whole implementation, because it can reproduce the same bug.

## Component harnesses

Harnesses provide a stable test API for components with complex UI behavior. Instead of querying internal DOM structure, a harness can expose methods such as `getLabel()`, `open()`, or `selectOption()`.

```ts
const loader = TestbedHarnessEnvironment.loader(fixture);
const button = await loader.getHarness(MatButtonHarness.with({ text: 'Save' }));
await button.click();
```

Use harnesses when available for a component library. For your own reusable components, a focused harness can prevent every test from depending on private markup.

## Stable selectors

Prefer accessible roles and labels, then public test IDs where a role query is not meaningful. Avoid selectors tied to layout classes or deep DOM nesting.

```ts
const save = screen.getByRole('button', { name: /save profile/i });
```

This improves tests and surfaces accessibility gaps.

## Deterministic time and randomness

Inject a `Clock`, random ID generator, or scheduler when logic depends on time or randomness. Use fake timers only for behavior that genuinely depends on elapsed time, such as a debounce. Restore timers and mocks after each test.

## Keep setup explicit

Use helper functions for repeated setup, but keep test-specific values visible. Overly generic builders can hide what a case is actually testing.

```ts
function makeProduct(overrides: Partial<Product> = {}): Product {
  return { id: 'p1', name: 'Notebook', price: 5, ...overrides };
}
```

## Avoid brittle assertions

Assert meaningful results: visible state, emitted output, requested payload, route URL, or accessible feedback. Avoid exact call counts for incidental internal operations unless the count is a product requirement.

## Common beginner mistakes

- Building a fake that copies the full production implementation.
- Asserting private DOM structure or internal field names.
- Sharing mutable spy state across tests.
- Using real timeouts instead of controlled timers.
- Hiding test data in a generic helper so intent becomes unclear.
- Making assertions about incidental internal call order.

## Quick questions with answers

1. **What does a stub do?** Returns a controlled value for a dependency.
2. **What does a spy record?** Calls and arguments made to a function.
3. **What is a component harness useful for?** Testing a component through a stable public interaction API.
4. **Why prefer role and label queries?** They align tests with accessible behavior and user-visible controls.
5. **How can time-dependent logic be stabilized?** Inject a clock or use controlled fake timers for real time-based behavior.

## Exercises with solutions

### Exercise 1: Pick a double

A service should return a fixed product list in a component test. Which test double fits?

**Solution:** A simple stub or fake `CatalogService` returning that list.

### Exercise 2: Find brittle selector

The test selects `.blue-button > span:nth-child(1)`. What is a stronger locator?

**Solution:** Query a button by accessible role and name, such as `getByRole('button', { name: 'Save' })`.

### Exercise 3: Stable date logic

A service calculates subscription expiry from the current date. How can tests avoid calendar drift?

**Solution:** Inject a clock and provide a fixed date in the test.

## Coding challenge: Reusable test data and stable interaction

Write a test helper for a product record and use an accessible query to verify its card.

**Solution:**

```ts
function product(overrides: Partial<Product> = {}): Product {
  return { id: 'p-1', name: 'Notebook', price: 4.5, ...overrides };
}

it('shows a product name and price', () => {
  const fixture = TestBed.createComponent(ProductCardComponent);
  fixture.componentRef.setInput('product', product({ name: 'Sketchbook' }));
  fixture.detectChanges();

  expect(screen.getByRole('heading', { name: 'Sketchbook' })).toBeVisible();
  expect(screen.getByText('$4.50')).toBeVisible();
});
```

Use the project's currency locale and DOM testing library conventions. The helper makes overrides concise, while the assertions reflect what a user can see.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
