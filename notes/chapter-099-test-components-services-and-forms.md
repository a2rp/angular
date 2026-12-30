# Chapter 099 - Test Components, Services, and Forms

| [Course home](../README.md) | Previous: [Chapter 098 - Test Angular Applications from Unit to End-to-End](./chapter-098-test-angular-applications-from-unit-to-end.md) | Next: [Chapter 100 - Test HTTP Interceptors and Router Features](./chapter-100-test-http-interceptors-and-router-features.md) |

**Section:** Testing and developer tools  
**Prerequisites:** Chapters 051, 073, 074, and 098.  
**Core idea:** Test a service's public logic independently, a component's rendered behavior through Angular's fixture, and a form's validation and submission states with controlled dependencies.

## Test a service with TestBed

```ts
describe('PriceService', () => {
  it('applies the discount policy', () => {
    TestBed.configureTestingModule({
      providers: [
        PriceService,
        { provide: DISCOUNT_POLICY, useValue: { rate: () => 0.1 } },
      ],
    });

    const service = TestBed.inject(PriceService);
    expect(service.finalPrice(100)).toBe(90);
  });
});
```

The test injector supplies a fake dependency. Each test should start with independent state unless sharing state is an explicit part of the scenario.

## Test a component's rendered behavior

```ts
describe('CounterComponent', () => {
  it('increments when the button is clicked', async () => {
    const fixture = TestBed.createComponent(CounterComponent);
    fixture.detectChanges();

    const button = fixture.nativeElement.querySelector('button');
    button.click();
    fixture.detectChanges();

    expect(fixture.nativeElement.textContent).toContain('1');
  });
});
```

Where the test environment supports DOM testing utilities, query by accessible role and name rather than CSS classes. This verifies the user-facing interface and its accessibility semantics.

## Set component inputs

Use the component fixture's input-setting API when available, then run change detection and assert the rendered result. Avoid mutating private component fields when the behavior should be tested through public inputs and events.

## Test reactive form validation

```ts
it('requires a valid email before submit', () => {
  const fixture = TestBed.createComponent(SignupComponent);
  fixture.detectChanges();
  const component = fixture.componentInstance;

  expect(component.form.invalid).toBe(true);
  component.form.controls.email.setValue('learner@example.test');
  expect(component.form.controls.email.valid).toBe(true);
});
```

Also test the template: error text should appear at the expected interaction state and be associated with the input.

## Test submit behavior

```ts
const accountFake = { create: vi.fn().mockReturnValue(of({ id: 'u-1' })) };
```

Provide the fake under the service token, submit valid data, and assert the expected request payload. For a failed save, assert the user-facing error state and that entered values are preserved if the UX promises that.

The mock library syntax depends on the configured runner. Angular's newer default runner may use Vitest; legacy projects may use Jasmine spies. Follow the workspace's test framework consistently.

## Test signals and outputs

Set a signal through public component behavior, trigger the event, and assert the rendered state or emitted output. Avoid asserting implementation internals such as private signal names unless that state is itself part of a documented API.

## Async testing

Await promises, observable emissions, or fixture stability using the test framework's supported utilities. Prefer controlled observables over arbitrary timeouts. Use fake timers only when the specific behavior is about time.

## Common beginner mistakes

- Testing private fields instead of rendered behavior.
- Failing to call change detection or await async updates.
- Leaving a real API dependency in a unit test.
- Testing only the valid form state.
- Using brittle selectors that break on harmless style changes.
- Mixing Vitest and Jasmine spy syntax in one suite.

## Quick questions with answers

1. **How do you retrieve a DI service in a test?** Configure TestBed and call `TestBed.inject(Token)`.
2. **What is a component fixture?** A test wrapper around the component instance and its rendered view.
3. **What should form tests cover?** Invalid state, valid state, error display, submit behavior, and server failure as relevant.
4. **Why use a fake API service?** It makes tests deterministic and avoids real network calls.
5. **Should tests use arbitrary sleeps?** No; await relevant asynchronous behavior or use controlled timers.

## Exercises with solutions

### Exercise 1: Test a validator

Where should a pure postal-code validator be tested?

**Solution:** Directly in a unit test with valid, invalid, and boundary inputs.

### Exercise 2: Test a click

A button should emit `saved`. What should a component test assert?

**Solution:** Trigger the button through the rendered view and assert the output event carries the expected value or that the expected public effect occurs.

### Exercise 3: API call

Should a form component unit test call a real account API?

**Solution:** No. Provide a fake service for unit tests. Test the HTTP integration separately with Angular's HTTP testing backend.

## Coding challenge: Test form submission

Write a test that fills a valid name, clicks submit, and verifies the service receives the value.

**Solution:**

```ts
it('submits a valid display name', async () => {
  const account = { updateName: vi.fn().mockReturnValue(of(void 0)) };
  TestBed.configureTestingModule({
    imports: [ProfileFormComponent],
    providers: [{ provide: AccountService, useValue: account }],
  });

  const fixture = TestBed.createComponent(ProfileFormComponent);
  fixture.detectChanges();
  const input = fixture.nativeElement.querySelector('#display-name') as HTMLInputElement;
  input.value = 'Riya';
  input.dispatchEvent(new Event('input'));
  fixture.detectChanges();

  fixture.nativeElement.querySelector('button[type="submit"]').click();
  fixture.detectChanges();

  expect(account.updateName).toHaveBeenCalledWith('Riya');
});
```

Use the test runner's matching mock and assertion APIs. A DOM-testing library can make the test more accessible by locating the field by label.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
