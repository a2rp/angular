# Chapter 051 - Test Services and Dependency Injection

| [Course home](../README.md) | Previous: [Chapter 050 - Understand Hierarchical Injectors and Injection Context](./chapter-050-understand-hierarchical-injectors-and-injection-context.md) | Next: [Chapter 052 - Understand RxJS Observables and Subscriptions](./chapter-052-understand-rxjs-observables-and-subscriptions.md) |

**Section:** Services and dependency injection  
**Prerequisites:** Chapters 046 through 050 and basic unit testing.  
**Core idea:** Angular's `TestBed` creates a test injector so services can be resolved with realistic dependencies. Replace external dependencies with controlled fakes to test behavior without relying on a network, clock, or browser service.

## Test a service without a component

A service with no Angular dependencies can be constructed directly. If it uses DI, configure `TestBed` and request the service from the testing injector.

```ts
describe('InventoryService', () => {
  let service: InventoryService;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [InventoryService],
    });
    service = TestBed.inject(InventoryService);
  });

  it('starts with no items', () => {
    expect(service.items()).toEqual([]);
  });
});
```

`TestBed` isolates the setup for each test. Configure the providers needed by the service, then retrieve its resolved instance.

## Replace a dependency with a fake

Suppose `ReceiptService` depends on `TaxRateService`. You can provide a controlled fake rate:

```ts
const taxRateFake = { currentRate: () => 0.1 };

TestBed.configureTestingModule({
  providers: [
    ReceiptService,
    { provide: TaxRateService, useValue: taxRateFake },
  ],
});
```

Now the test can verify a predictable total without depending on a changing environment. Fakes should implement only the behavior needed by the unit under test.

## Use spies for interactions

```ts
const logger = jasmine.createSpyObj('LoggerService', ['info', 'error']);

TestBed.configureTestingModule({
  providers: [
    SaveService,
    { provide: LoggerService, useValue: logger },
  ],
});

const service = TestBed.inject(SaveService);
service.save();
expect(logger.info).toHaveBeenCalledWith('Saved');
```

Verify meaningful behavior rather than implementation trivia. A test should fail when the user-visible or important service behavior breaks.

## Test an injection token

Provide a value for an `InjectionToken` just as you would for a class:

```ts
TestBed.configureTestingModule({
  providers: [
    ReportService,
    { provide: REPORT_OPTIONS, useValue: { maxRows: 10 } },
  ],
});
```

This allows configuration-dependent logic to run with controlled settings.

## Test HTTP services

For services using `HttpClient`, use Angular's HTTP testing utilities instead of a real server. Configure the HTTP client and testing backend, invoke the service, inspect the request, and flush a response.

```ts
TestBed.configureTestingModule({
  providers: [
    CatalogService,
    provideHttpClient(),
    provideHttpClientTesting(),
  ],
});

const service = TestBed.inject(CatalogService);
const http = TestBed.inject(HttpTestingController);

service.load().subscribe(items => expect(items.length).toBe(1));
const request = http.expectOne('/api/catalog');
expect(request.request.method).toBe('GET');
request.flush([{ id: 1, name: 'Notebook' }]);
http.verify();
```

The exact setup can vary with the Angular version. Always verify that no unexpected requests remain after each test.

## Provider overrides

Configure a test-specific provider before injecting the service. Angular test configuration is typically finalized when the test injector is first used. If changing providers between tests, reset or configure the test module in each setup rather than trying to replace already-instantiated dependencies midway through a test.

## Test teardown and isolation

Keep each test independent. Avoid sharing mutable fake state between tests unless it is reset in setup. TestBed commonly performs teardown after a test, but explicit cleanup for custom resources remains the test author's responsibility.

## Common beginner mistakes

- Making a real network request in a service unit test.
- Providing a fake under the wrong token, so the real service is injected.
- Forgetting to flush or verify a mocked HTTP request.
- Reusing a mutable fake across tests without resetting it.
- Testing private implementation details instead of public outcomes.
- Injecting the service before its test providers are configured.

## Quick questions with answers

1. **What does `TestBed.inject(Service)` return?** The service instance resolved from the configured test injector.
2. **Why use a fake dependency?** To control inputs and isolate the unit from external systems.
3. **Should a service test call a production API?** No. Use the HTTP testing backend or a fake.
4. **Why call `http.verify()`?** It detects unexpected requests that the test did not handle.
5. **What should a unit test assert?** Important public behavior and observable outcomes.

## Exercises with solutions

### Exercise 1: Deterministic clock

A service calculates whether an event is overdue based on the current time. How can its test avoid depending on today's date?

**Solution:** Inject a `Clock` token and provide a fake clock returning a fixed `Date` for the test.

### Exercise 2: Unexpected request

An HTTP test passes its main assertion but leaves a request pending. What should the test do?

**Solution:** Flush or cancel the expected request and call `HttpTestingController.verify()` to ensure no outstanding unexpected requests remain.

### Exercise 3: Wrong provider

A service still calls the real logger even though a fake was created. What should you inspect?

**Solution:** Confirm the provider uses the exact injection token the service requests and that the service is injected after test configuration.

## Coding challenge: Test a calculation service

Create a service that calculates a discounted price using an injected discount policy, then write a test that supplies a fake policy.

**Solution:**

```ts
export interface DiscountPolicy {
  rate(): number;
}

export const DISCOUNT_POLICY = new InjectionToken<DiscountPolicy>('discount policy');

@Injectable()
export class PriceService {
  private policy = inject(DISCOUNT_POLICY);

  finalPrice(price: number): number {
    return price * (1 - this.policy.rate());
  }
}
```

```ts
describe('PriceService', () => {
  it('applies the configured discount rate', () => {
    TestBed.configureTestingModule({
      providers: [
        PriceService,
        { provide: DISCOUNT_POLICY, useValue: { rate: () => 0.2 } },
      ],
    });

    const service = TestBed.inject(PriceService);
    expect(service.finalPrice(100)).toBe(80);
  });
});
```

The test controls the policy and verifies the public calculation without any external dependency.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
