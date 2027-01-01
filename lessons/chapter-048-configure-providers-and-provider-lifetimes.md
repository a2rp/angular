# Chapter 048 - Configure Providers and Provider Lifetimes

| [Course home](../README.md) | Previous: [Chapter 047 - Understand Dependency Injection and `inject`](./chapter-047-understand-dependency-injection-and-inject.md) | Next: [Chapter 049 - Use Injection Tokens and Environment Providers](./chapter-049-use-injection-tokens-and-environment-providers.md) |

**Section:** Services and dependency injection  
**Prerequisites:** Chapters 046 and 047.  
**Core idea:** A provider connects an injection token to a value or construction recipe. Where the provider is registered determines which injector owns the instance and how broadly it is shared.

## Register a service in the root injector

The common application-wide provider is:

```ts
@Injectable({ providedIn: 'root' })
export class PreferencesService {}
```

Angular can create one instance in the root injector for the app. Components that resolve this token from that injector share the same instance.

You can also register providers when bootstrapping a standalone application:

```ts
bootstrapApplication(AppComponent, {
  providers: [PreferencesService],
});
```

Use one clear registration approach. Adding duplicate or conflicting providers at different levels can change which instance is injected.

## Component-scoped providers

```ts
@Component({
  selector: 'app-editor',
  standalone: true,
  providers: [DraftService],
  template: '<textarea></textarea>',
})
export class EditorComponent {}
```

The component's injector owns a `DraftService` instance for that component subtree. Another editor instance can receive a different draft service. When that component instance is destroyed, its injector and scoped services are eligible for cleanup.

Use a component provider for state that should be isolated per component instance. Do not provide a shared cart or authentication state at each page component if those values must be shared across the app.

## Route-scoped providers

Route configuration can provide services for a feature area:

```ts
export const routes: Routes = [{
  path: 'reports',
  providers: [ReportWorkspaceService],
  loadComponent: () => import('./reports-page').then(m => m.ReportsPage),
}];
```

This can scope feature state and dependencies to a route area. Confirm lifetime expectations when routes are reused or lazy loaded; do not assume navigation always creates a fresh service instance.

## Provider recipes

### `useClass`

```ts
{ provide: Logger, useClass: ConsoleLogger }
```

Angular creates the specified class when the token is requested.

### `useValue`

```ts
{ provide: APP_LABEL, useValue: 'Customer Portal' }
```

Angular returns the supplied value. This is useful for constants and test fakes.

### `useFactory`

```ts
{
  provide: API_BASE_URL,
  useFactory: () => inject(RuntimeConfig).apiBaseUrl,
}
```

A factory computes a value. Dependencies can be injected inside the factory's injection context.

### `useExisting`

```ts
{ provide: Logger, useExisting: ConsoleLogger }
```

This aliases a token to an existing provider instance. It avoids creating a second class instance for the same underlying service.

## Multi providers

Some tokens collect multiple providers into an array. Use `multi: true` only with a token designed for that purpose, for example a plugin registry. Do not mark an arbitrary single-value token as multi without defining how consumers interpret the list.

## Choosing a scope

| Scope | Typical use | Instance behavior |
| --- | --- | --- |
| Root | App-wide state or shared infrastructure | Shared from root injector |
| Route | Feature area state and route-specific helpers | Shared within that route injector according to its lifetime |
| Component | Per-widget or per-editor isolated state | A new instance per component injector |

Pick scope according to state ownership, not just convenience. If two components need the exact same in-memory state, they should resolve the same provider instance.

## Common beginner mistakes

- Providing a state service on every component and expecting one global instance.
- Registering the same token at root and component scope without understanding shadowing.
- Using `useExisting` when `useClass` was intended, or creating duplicate instances accidentally.
- Putting environment-specific secrets in client-side provider values.
- Assuming route navigation always destroys route-scoped services.
- Providing values globally when feature-local scope is enough.

## Quick questions with answers

1. **What controls how broadly a service instance is shared?** The injector where its provider is registered.
2. **When is a component provider useful?** When each component instance needs isolated service state.
3. **What is `useValue` useful for?** Supplying a constant object or a test fake.
4. **How does `useExisting` differ from `useClass`?** It aliases another provider token instead of constructing a separate class instance.
5. **Should an API secret be placed in a browser provider?** No. Browser code is visible to users; keep server secrets on the server.

## Exercises with solutions

### Exercise 1: Isolated editor state

Two open editor widgets must hold independent drafts. Where should `DraftService` be provided?

**Solution:** In the editor component's `providers` array so each editor component injector gets its own instance.

### Exercise 2: Shared session state

Header and account page must read the same session state. What scope is a likely fit?

**Solution:** Root scope, unless the app has a deliberately different authentication boundary. Both consumers then resolve the shared root service.

### Exercise 3: Alias a logger

You want the `Logger` token to resolve to the already configured `ConsoleLogger` instance. Which provider recipe fits?

**Solution:** `{ provide: Logger, useExisting: ConsoleLogger }`.

## Coding challenge: Feature configuration provider

Define an injection token for a support email and provide a value only within a help route.

**Solution:**

```ts
import { InjectionToken } from '@angular/core';
import { Routes } from '@angular/router';

export const SUPPORT_EMAIL = new InjectionToken<string>('support email');

export const routes: Routes = [{
  path: 'help',
  providers: [{ provide: SUPPORT_EMAIL, useValue: 'help@example.test' }],
  loadComponent: () => import('./help-page').then(m => m.HelpPage),
}];
```

The help feature can inject `SUPPORT_EMAIL`, while the value is scoped to its route provider configuration. Replace the example address with the application's public support contact.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
