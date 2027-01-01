# Chapter 050 - Understand Hierarchical Injectors and Injection Context

| [Course home](../README.md) | Previous: [Chapter 049 - Use Injection Tokens and Environment Providers](./chapter-049-use-injection-tokens-and-environment-providers.md) | Next: [Chapter 051 - Test Services and Dependency Injection](./chapter-051-test-services-and-dependency-injection.md) |

**Section:** Services and dependency injection  
**Prerequisites:** Chapters 047 through 049.  
**Core idea:** Angular organizes dependency providers in a hierarchy. A request is resolved from the requesting injector and then through parent injectors. Injection context is the execution context in which Angular knows which injector should answer an `inject()` call.

## Two related injector trees

Angular applications use environment injectors for application and route configuration, and element injectors associated with components and directives. In practical terms, providers can be registered at application, route, or component level. A closer provider can shadow a provider with the same token higher in the hierarchy.

Imagine:

```text
Application injector: Logger -> SharedLogger
  Reports route injector: ReportState -> ReportsState
    Report page element injector: Logger -> ReportLogger
```

The report page receives `ReportLogger`; other components that resolve `Logger` from the application receive `SharedLogger`. `ReportState` is available in the route subtree.

## Provider lookup

Angular starts lookup near the requesting component and searches outward through parent scopes. If it finds a matching provider, it uses that provider. If no provider exists, Angular throws a no-provider error.

This means adding a provider to a component can create a new instance for that component subtree instead of reusing the root instance. When debugging unexpected duplicated state, inspect every level where the token is provided.

## Control lookup with decorators

Constructor injection supports decorators such as `@Optional`, `@Self`, `@SkipSelf`, and `@Host` to refine lookup in specific cases.

```ts
constructor(@Optional() private analytics: AnalyticsService | null) {}
```

The optional dependency becomes `null` when no provider is found instead of failing. `@Self` limits lookup to the current injector. `@SkipSelf` begins at a parent. `@Host` constrains lookup to the host boundary. Use these controls only when the component architecture requires them; most code should use the default lookup.

For `inject()` options, use its supported options object:

```ts
private optionalAnalytics = inject(AnalyticsService, { optional: true });
```

## What is an injection context?

Angular establishes an injection context when it creates framework-managed classes or invokes certain framework functions. Inside that context, `inject(Token)` knows which injector should resolve the token.

Valid example:

```ts
export class SearchPage {
  private router = inject(Router);
}
```

Invalid ordinary callback example:

```ts
later(): void {
  setTimeout(() => {
    // This callback does not automatically keep the creation injection context.
    const router = inject(Router);
  });
}
```

Capture the dependency before scheduling work:

```ts
private router = inject(Router);

later(): void {
  setTimeout(() => this.router.navigate(['/home']));
}
```

## Establish a context intentionally

Advanced code can use `runInInjectionContext` with an injector when a function must execute in a known context:

```ts
const injector = inject(Injector);

runInInjectionContext(injector, () => {
  const config = inject(APP_CONFIG);
  console.log(config.apiBaseUrl);
});
```

Do not use this to hide poor dependency design. Passing an explicit service or value is often clearer than performing late dynamic injection.

## Destruction and scoped instances

Component- and route-scoped providers have lifetimes associated with their owning injector. Services can use `DestroyRef` to clean up resources when their injector is destroyed. Root services generally live for the application's lifetime, so their resources may also be long-lived.

## Debugging provider scope

When two components unexpectedly see different values:

1. Search the project for every provider registration of the token.
2. Check whether a component or route shadows the root provider.
3. Confirm that both consumers are in the same injector subtree.
4. Decide whether the state should be shared or isolated, then choose one deliberate scope.

## Common beginner mistakes

- Providing the same state service at root and on each page.
- Expecting a component provider to be shared with unrelated component branches.
- Calling `inject()` inside a callback after the injection context has ended.
- Using optional injection and then forgetting the result may be `null`.
- Applying `@SkipSelf` or `@Host` without understanding the lookup boundary.
- Using `runInInjectionContext` where constructor injection would be simpler.

## Quick questions with answers

1. **How is a provider found?** Angular searches from the requesting injector through relevant parent injectors.
2. **What does a closer provider do when a token is also provided above it?** It shadows the ancestor provider for its subtree.
3. **What does optional injection do?** It returns `null` when the token is unavailable instead of throwing.
4. **Does a timeout callback retain the original injection context?** Do not assume so; inject before scheduling and capture the dependency.
5. **What controls a component-scoped service's lifetime?** The component injector that owns the provider.

## Exercises with solutions

### Exercise 1: Explain two instances

`CartStore` is provided in root and again in `CheckoutComponent`. Why might the header and checkout show different carts?

**Solution:** The checkout's component injector provides a closer `CartStore`, creating a separate instance. Remove the component provider if the cart must be shared.

### Exercise 2: Optional dependency

An analytics integration is optional. What should happen if the provider is absent?

**Solution:** Use optional injection and handle the `null` result, or provide a no-op implementation so consumers can call it without branching.

### Exercise 3: Fix late injection

A callback calls `inject(Router)` after a promise resolves. How should it be changed?

**Solution:** Inject `Router` in the class's constructor or field initializer, then capture and use that stored reference after the promise resolves.

## Coding challenge: Component-specific logger

Provide a logger at app scope, override it for one diagnostic panel, and demonstrate how the panel receives the nearer provider.

**Solution:**

```ts
export const appConfig: ApplicationConfig = {
  providers: [{ provide: LoggerService, useClass: ConsoleLogger }],
};

@Component({
  selector: 'app-diagnostic-panel',
  standalone: true,
  providers: [{ provide: LoggerService, useClass: PanelLogger }],
  template: '<button type="button" (click)="log()">Log panel event</button>',
})
export class DiagnosticPanelComponent {
  private logger = inject(LoggerService);

  log(): void {
    this.logger.info('Panel event');
  }
}
```

The panel receives `PanelLogger`; components outside its subtree receive the app-level `ConsoleLogger`. Both implementations must satisfy the same service API.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
