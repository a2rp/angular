# Chapter 049 - Use Injection Tokens and Environment Providers

| [Course home](../README.md) | Previous: [Chapter 048 - Configure Providers and Provider Lifetimes](./chapter-048-configure-providers-and-provider-lifetimes.md) | Next: [Chapter 050 - Understand Hierarchical Injectors and Injection Context](./chapter-050-understand-hierarchical-injectors-and-injection-context.md) |

**Section:** Services and dependency injection  
**Prerequisites:** Chapters 047 and 048.  
**Core idea:** An injection token gives Angular DI a unique key for values that are not classes, such as configuration objects, interfaces, or callback functions. Environment providers configure dependencies at an application or route environment boundary.

## Why use an injection token?

TypeScript interfaces disappear at runtime. Angular cannot inject an interface directly because there is no runtime value to identify it. `InjectionToken<T>` provides that runtime key and associates it with a useful TypeScript type.

```ts
import { InjectionToken } from '@angular/core';

export interface AppConfig {
  apiBaseUrl: string;
  pageSize: number;
}

export const APP_CONFIG = new InjectionToken<AppConfig>('application config');
```

The string description helps identify the token in diagnostics. It is not the token's identity; the exported token object is.

## Provide and inject a value

```ts
bootstrapApplication(AppComponent, {
  providers: [{
    provide: APP_CONFIG,
    useValue: {
      apiBaseUrl: '/api',
      pageSize: 20,
    },
  }],
});
```

Consume it with `inject`:

```ts
export class CatalogService {
  private config = inject(APP_CONFIG);

  endpoint(): string {
    return `${this.config.apiBaseUrl}/catalog`;
  }
}
```

The consumer receives the typed object. Keep public client configuration free of secrets; all values bundled into browser code can be inspected by users.

## Optional default factory

An injection token can define a factory that supplies a default value when no provider overrides it:

```ts
export const FEATURE_FLAGS = new InjectionToken<Readonly<Record<string, boolean>>>(
  'feature flags',
  { providedIn: 'root', factory: () => ({}) },
);
```

This is useful for safe defaults. If configuration must be supplied by the app, avoid a silent default that hides a missing configuration error.

## Function and interface tokens

Tokens can represent abstractions that have multiple implementations:

```ts
export interface Clock {
  now(): Date;
}

export const CLOCK = new InjectionToken<Clock>('clock');

export class SystemClock implements Clock {
  now(): Date {
    return new Date();
  }
}
```

Provider:

```ts
{ provide: CLOCK, useClass: SystemClock }
```

Tests can supply a deterministic clock:

```ts
{ provide: CLOCK, useValue: { now: () => new Date('2025-01-01T00:00:00Z') } }
```

The same abstraction gives production and tests different behavior without changing the dependent service.

## Environment providers

Environment providers register providers at an environment injector boundary, such as application bootstrap or a route. Angular feature functions commonly return `EnvironmentProviders` so their internal providers are added in the correct environment scope.

```ts
bootstrapApplication(AppComponent, {
  providers: [
    provideRouter(routes),
    provideHttpClient(),
  ],
});
```

For a route feature:

```ts
export const routes: Routes = [{
  path: 'admin',
  providers: [provideAdminTools()],
  loadComponent: () => import('./admin-page').then(m => m.AdminPage),
}];
```

Use documented `provide...` functions for framework features instead of manually recreating internal providers. They preserve feature configuration and compatibility.

## Build a provider helper

A library can expose a function that accepts options and returns providers:

```ts
export interface AuditOptions {
  enabled: boolean;
}

export const AUDIT_OPTIONS = new InjectionToken<AuditOptions>('audit options');

export function provideAudit(options: AuditOptions): EnvironmentProviders {
  return makeEnvironmentProviders([
    { provide: AUDIT_OPTIONS, useValue: options },
    AuditService,
  ]);
}
```

Application setup:

```ts
providers: [provideAudit({ enabled: true })]
```

Environment provider functions make setup readable and keep a library's provider details in one place.

## Common beginner mistakes

- Trying to inject an interface directly without a runtime token.
- Creating multiple `InjectionToken` objects with the same description and expecting them to match.
- Forgetting to provide a token that has no default factory.
- Putting secret keys in client-visible configuration.
- Registering environment providers in a component `providers` array that expects ordinary providers.
- Recreating framework providers manually instead of using the feature's `provide...` API.

## Quick questions with answers

1. **Why can't Angular inject a TypeScript interface by itself?** Interfaces have no runtime identity after compilation.
2. **What does `InjectionToken<T>` provide?** A runtime DI key with an associated compile-time type.
3. **Does the token description string determine identity?** No. The token object identity does.
4. **Where are environment providers commonly registered?** At app bootstrap or route environment boundaries.
5. **Can browser configuration safely contain a server secret?** No. Client configuration is accessible to users.

## Exercises with solutions

### Exercise 1: Token for an interface

You have `interface PaymentGateway`. What must you create to inject its implementation?

**Solution:** Create `new InjectionToken<PaymentGateway>('payment gateway')`, then provide a class or value for that token.

### Exercise 2: Same token or not?

Two files each execute `new InjectionToken<string>('region')`. Will these tokens resolve interchangeably?

**Solution:** No. They are distinct token objects even though their descriptions match. Export and import one shared token object.

### Exercise 3: Choose provider location

Where should `provideRouter(routes)` normally be configured in a standalone app?

**Solution:** In the application's bootstrap providers, or an appropriate environment route scope for a deliberately nested router configuration.

## Coding challenge: Injectable API configuration

Create a typed token for a public API base path, provide it at bootstrap, and inject it into a service that builds a resource URL.

**Solution:**

```ts
import { InjectionToken, inject } from '@angular/core';

export const API_BASE_PATH = new InjectionToken<string>('API base path');

export const appProviders = [
  { provide: API_BASE_PATH, useValue: '/api/v1' },
];

export class ResourceUrlService {
  private basePath = inject(API_BASE_PATH);

  forResource(resource: string): string {
    const safeSegment = encodeURIComponent(resource);
    return `${this.basePath}/resources/${safeSegment}`;
  }
}
```

Use `appProviders` in the standalone bootstrap configuration. The token makes the configuration testable and avoids hard-coding the base path in every data service.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
