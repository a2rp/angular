# Chapter 047 - Understand Dependency Injection and `inject`

| [Course home](../README.md) | Previous: [Chapter 046 - Create Reusable Services](./chapter-046-create-reusable-services.md) | Next: [Chapter 048 - Configure Providers and Provider Lifetimes](./chapter-048-configure-providers-and-provider-lifetimes.md) |

**Section:** Services and dependency injection  
**Prerequisites:** Chapter 046 and TypeScript classes.  
**Core idea:** Dependency injection (DI) lets a class declare what it needs while Angular decides how to create and supply those dependencies. The `inject()` function reads a token from the active injection context.

## What problem does DI solve?

Without DI, a component might construct its own API client and every dependency beneath it:

```ts
// Tight coupling: the component decides how every dependency is made.
const client = new ApiClient(new FetchTransport());
```

With DI, the component states what it needs:

```ts
private api = inject(ApiClient);
```

Angular resolves the requested token using providers configured in the application, route, or component injector. This supports shared instances, alternate implementations, and isolated tests.

## Tokens and providers

A class can act as an injection token. A provider tells Angular how to supply a value for a token. `@Injectable({ providedIn: 'root' })` is a convenient way to register a service in the root injector.

```ts
@Injectable({ providedIn: 'root' })
export class LoggerService {
  info(message: string): void {
    console.info(message);
  }
}
```

Then another class requests it:

```ts
@Injectable({ providedIn: 'root' })
export class AccountService {
  private logger = inject(LoggerService);

  load(): void {
    this.logger.info('Loading account');
  }
}
```

Angular can recursively resolve the dependency tree, provided each token has a valid provider.

## Where `inject()` is allowed

`inject()` requires an injection context. Common valid locations include:

- A field initializer in an Angular-created component, directive, or service.
- A constructor body during Angular instantiation.
- A provider factory.
- A functional route guard or interceptor invoked by Angular.
- A function called within an explicitly established injection context.

Example field initializer:

```ts
export class ProfileComponent {
  private account = inject(AccountService);
}
```

This does not work in an arbitrary later method:

```ts
loadAgain(): void {
  // Usually invalid: this method runs outside the creation injection context.
  const account = inject(AccountService);
}
```

Inject once in a field or constructor, then use the stored reference in methods.

## Constructor injection is also valid

```ts
export class ProfileComponent {
  constructor(private account: AccountService) {}
}
```

Both styles use the injector. Constructor injection makes dependencies explicit in the constructor signature. `inject()` can be concise in field initializers and is required by many functional APIs. Follow the codebase's established style.

## Functional APIs can inject dependencies

```ts
export const signedInGuard: CanActivateFn = () => {
  const session = inject(SessionService);
  const router = inject(Router);
  return session.isSignedIn() || router.parseUrl('/sign-in');
};
```

Angular invokes a functional guard in an injection context, so it can request services. Keep guards focused on route access and avoid putting unrelated page behavior there.

## The injector hierarchy

Angular can have nested injectors. A component can receive a closer provider than the root-level provider. Angular generally searches from the requesting location outward through parent injectors until it finds a provider. This makes scope and instance identity important. Provider lifetimes are explored in the next chapter.

## Testing with DI

Tests can configure providers and replace real dependencies with fakes:

```ts
const loggerFake = { info: jasmine.createSpy('info') };

TestBed.configureTestingModule({
  providers: [
    AccountService,
    { provide: LoggerService, useValue: loggerFake },
  ],
});

const account = TestBed.inject(AccountService);
```

Now `AccountService` receives the fake logger. Tests can verify behavior without relying on console output or real external systems.

## Common beginner mistakes

- Calling `inject()` inside a normal method long after construction.
- Forgetting to register a provider for a token.
- Constructing Angular services manually with `new`.
- Creating circular dependencies where service A requires B and B requires A.
- Providing a service in multiple scopes and assuming every request gets the same instance.
- Using DI to make simple pure functions unnecessarily stateful.

## Quick questions with answers

1. **What does DI do?** Supplies declared dependencies from configured providers.
2. **What does `inject(Service)` return?** The instance or value registered for that token in the active injector context.
3. **Can `inject()` be called in any method?** No. It requires an injection context.
4. **Where can a functional guard inject a service?** In its function body because Angular invokes it in an injection context.
5. **How can a test replace a service?** Configure a provider override such as `{ provide: Token, useValue: fake }`.

## Exercises with solutions

### Exercise 1: Fix the injection context

```ts
refresh(): void {
  const http = inject(HttpClient);
  http.get('/api/items').subscribe();
}
```

**Solution:** Inject once in a field initializer, such as `private http = inject(HttpClient);`, then use `this.http` in `refresh()`.

### Exercise 2: Find the missing provider

A class requests `AuditService`, but Angular reports no provider. What must be checked?

**Solution:** Ensure `AuditService` is provided, commonly with `@Injectable({ providedIn: 'root' })`, or register it in the appropriate application, route, or component providers.

### Exercise 3: Replace a network dependency in a test

Why would a test configure a fake provider for `ApiService`?

**Solution:** It isolates the class under test from real network calls and lets the test control returned data or failures.

## Coding challenge: A guarded route

Write a functional guard that redirects unsigned users to `/login` and allows signed-in users through.

**Solution:**

```ts
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';

export const authenticationGuard: CanActivateFn = () => {
  const session = inject(SessionService);
  const router = inject(Router);

  return session.isSignedIn() || router.createUrlTree(['/login']);
};
```

The guard injects dependencies while Angular invokes it. A real application should make `isSignedIn()` reflect its trusted session state and should still enforce authorization on the server.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
