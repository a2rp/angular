# Chapter 098 - Test Angular Applications from Unit to End-to-End

| [Course home](../README.md) | Previous: [Chapter 097 - Handle Errors, Logging, and Diagnostics in Production](./chapter-097-handle-errors-logging-and-diagnostics-in-production.md) | Next: [Chapter 099 - Test Components, Services, and Forms](./chapter-099-test-components-services-and-forms.md) |

**Section:** Testing and developer tools  
**Prerequisites:** Chapters 046, 051, 070, 077, and 094.  
**Core idea:** A balanced test suite checks logic, component behavior, feature integration, and critical user journeys. Keep unit tests fast and focused, then use a smaller number of browser end-to-end tests to verify that the deployed application works as users experience it.

## Testing levels

- **Unit test:** One function, service, validator, or component behavior with controlled dependencies.
- **Integration test:** Several Angular pieces working together, such as a form with a service or a route with a resolver.
- **End-to-end test:** A real browser follows a user journey through the running application.

Each level catches different problems. Unit tests are fast but cannot prove browser deployment works. End-to-end tests cover real workflows but are slower and can be more brittle.

## Run the project test suite

New Angular CLI projects currently use Vitest as the default unit runner; existing projects may use Karma and Jasmine or another configured tool. Use the repository's actual scripts and test target:

```sh
ng test
```

The command commonly starts tests in watch mode locally. For CI, configure a single run using the options supported by the project's runner. Do not copy runner configuration from a different Angular version without checking the workspace.

## Unit tests for pure logic

Pure functions are easy to test without Angular's testing environment:

```ts
describe('formatLabel', () => {
  it('trims extra spaces', () => {
    expect(formatLabel('  Angular  ')).toBe('Angular');
  });
});
```

Test ordinary, boundary, and invalid inputs. Keep tests focused on meaningful behavior rather than reproducing each line of implementation.

## Angular TestBed

`TestBed` configures an Angular testing injector and component environment. It is useful for testing DI, templates, providers, and component interactions. Use fakes for network and external services so tests are deterministic.

## Browser and end-to-end tests

End-to-end tests should cover a small number of critical journeys, for example:

1. Open the app and sign in with a test account.
2. Search for an item.
3. Add it to a cart.
4. Submit the order with test data.
5. Verify a confirmation and expected URL.

Use isolated test data and cleanup. Never use real payment credentials or production user data. Prefer locators based on roles and labels so tests reflect accessible UI.

## CI test strategy

Run formatting or lint checks, type checking, unit tests, production build, and selected browser tests in CI. Keep failures actionable and avoid flaky timing sleeps. Separate tests that need external infrastructure and use controlled test services.

## Coverage is not quality by itself

Code coverage indicates which lines or branches ran. It does not prove that assertions detect incorrect behavior. Prioritize critical user-visible behavior, boundary conditions, permissions, and error states over a high percentage alone.

## Common beginner mistakes

- Writing only a component creation test and no behavior assertions.
- Using real services and network access in unit tests.
- Making every test end-to-end and waiting for a slow suite.
- Relying on line coverage as proof of correctness.
- Using arbitrary sleeps in browser tests.
- Running browser tests with real production data.

## Quick questions with answers

1. **What does a unit test isolate?** A small behavior with controlled inputs and dependencies.
2. **What does an end-to-end test verify?** A user journey through a running app in a browser.
3. **What is the default test runner in new Angular CLI workspaces currently?** Vitest, while existing workspaces may use other supported configurations.
4. **Does high code coverage guarantee quality?** No; assertions must detect meaningful regressions.
5. **What should browser tests avoid?** Production user data, real credentials, and fixed sleeps.

## Exercises with solutions

### Exercise 1: Test level

You want to verify a custom email validator with several invalid strings. Which test level fits?

**Solution:** A unit test of the validator function.

### Exercise 2: Verify a critical path

You want confidence that a user can complete checkout after deployment. Which test level is suitable?

**Solution:** An end-to-end browser test using isolated test accounts and test payment infrastructure.

### Exercise 3: Coverage interpretation

A test executes a line but has no assertion. Does that prove the behavior is correct?

**Solution:** No. The test needs an assertion that would fail if the behavior were wrong.

## Coding challenge: Plan tests for a profile feature

Create a compact test plan spanning pure logic, Angular integration, and a browser journey.

**Solution:**

1. Unit test the username normalization function for trimming, empty values, and mixed case.
2. Test the profile service with a fake HTTP backend for success, validation failure, and server error.
3. Test the form component for labels, required errors, valid submission, and accessible feedback.
4. Test the route parameter behavior for valid and unknown profile IDs.
5. Add one browser journey that opens a profile, edits the display name, saves, reloads, and confirms persistence.
6. Run unit tests and build on every CI change; run the browser journey in a controlled CI environment.

This mix gives fast feedback on logic and confidence in the full user workflow without making every test depend on a browser.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
