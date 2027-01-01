# Chapter 046 - Create Reusable Services

| [Course home](../README.md) | Previous: [Chapter 045 - Choose Between Signals and Observables](./chapter-045-choose-between-signals-and-observables.md) | Next: [Chapter 047 - Understand Dependency Injection and `inject`](./chapter-047-understand-dependency-injection-and-inject.md) |

**Section:** Services and dependency injection  
**Prerequisites:** Chapters 041 and 045, plus basic TypeScript classes.  
**Core idea:** A service is a class that holds reusable application logic or state outside a view component. Angular's dependency injection system creates and supplies service instances to the components and services that need them.

## Why move logic into a service?

Components should primarily coordinate a view: accept input, respond to user actions, and display state. Repeated logic, shared state, and communication with data sources often belong in services.

```ts
import { Injectable } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class GreetingService {
  createGreeting(name: string): string {
    const cleanName = name.trim();
    return cleanName ? `Hello, ${cleanName}!` : 'Hello!';
  }
}
```

`@Injectable` marks the class for Angular dependency injection. `providedIn: 'root'` makes it available application-wide and allows build tooling to remove it if unused.

## Inject a service into a component

Angular supports the `inject()` function in an injection context, including a component field initializer:

```ts
import { Component, inject } from '@angular/core';

@Component({
  selector: 'app-greeting-card',
  standalone: true,
  template: '<p>{{ message }}</p>',
})
export class GreetingCardComponent {
  private greeting = inject(GreetingService);
  message = this.greeting.createGreeting('Riya');
}
```

Constructor injection is another familiar option:

```ts
export class GreetingCardComponent {
  constructor(private greeting: GreetingService) {}
}
```

Use a consistent style. Constructor injection is convenient for explicit dependencies and testing; `inject()` is useful in field initializers and functional APIs such as guards and interceptors.

## Keep a service focused

A service should have a clear responsibility. Examples include an API client, shopping cart store, date formatting helper, or notification coordinator. Avoid one giant service that knows about every feature.

```ts
@Injectable({ providedIn: 'root' })
export class CartService {
  private itemsState = signal<CartItem[]>([]);
  readonly items = this.itemsState.asReadonly();

  add(item: CartItem): void {
    this.itemsState.update(items => [...items, item]);
  }

  clear(): void {
    this.itemsState.set([]);
  }
}
```

The component uses the public methods and read-only state. It does not directly mutate the service's internal signal.

## A service can depend on another service

Angular resolves nested dependencies too:

```ts
@Injectable({ providedIn: 'root' })
export class OrderService {
  private http = inject(HttpClient);
  private logger = inject(AppLogger);

  loadOrder(id: string) {
    return this.http.get<Order>(`/api/orders/${encodeURIComponent(id)}`);
  }
}
```

Dependencies should be declared rather than manually constructed. `new AppLogger()` bypasses Angular's provider configuration and can create a different instance from the one the app expects.

## Service lifetime and state

A root-provided service is generally shared by the application injector. A service provided at a component or route level can have a narrower lifetime and separate instance. Provider placement affects state sharing, which is covered in the next chapters.

Be explicit about what state belongs in a service. Use a service for shared state that multiple parts of the application need, not just because a value exists. Keep local presentation-only state in the component when it has no other owner.

## Testing becomes easier

Separating logic into a service allows it to be tested without rendering a full component. Dependencies can be replaced with fakes in tests.

```ts
describe('GreetingService', () => {
  it('trims the provided name', () => {
    const service = new GreetingService();
    expect(service.createGreeting('  Riya  ')).toBe('Hello, Riya!');
  });
});
```

For services that depend on Angular tokens or other services, use Angular's testing utilities to configure a test injector.

## Common beginner mistakes

- Putting all application logic in components and duplicating it across screens.
- Creating a service but manually constructing it with `new` in application code.
- Making one service responsible for unrelated features.
- Exposing a writable state signal when consumers should use controlled methods.
- Assuming every service must be root-scoped.
- Injecting a service into another service that creates a circular dependency.

## Quick questions with answers

1. **What is a service commonly used for?** Reusable business logic, shared state, and access to data sources.
2. **What does `providedIn: 'root'` mean?** The service is available from the application root injector and generally shared there.
3. **How can a component receive a service?** Use constructor injection or `inject()` in an injection context.
4. **Why avoid `new Service()` for Angular services?** It bypasses dependency injection and configured provider instances.
5. **Should all component state move into services?** No. Keep view-local state local unless it needs shared ownership.

## Exercises with solutions

### Exercise 1: Find duplicated responsibility

Two components each implement the same address normalization code. Where could the common logic go?

**Solution:** A focused address utility service or a pure shared function, depending on whether it needs injected dependencies or state.

### Exercise 2: Root or component provider?

A cart must be shared across header and checkout screens for the whole app. Where is a sensible provider scope?

**Solution:** Root scope is appropriate for app-wide cart state. Avoid adding the service to individual components, which could create isolated cart instances.

### Exercise 3: Spot the bypass

```ts
const api = new ApiService();
```

Why is this often wrong for an Angular service?

**Solution:** The service may need injected dependencies and configured providers. Request it from Angular's injector using `inject(ApiService)` or constructor injection.

## Coding challenge: Reusable task service

Create an app-wide service that stores tasks privately, exposes read-only tasks, and supports adding and completing a task.

**Solution:**

```ts
import { Injectable, signal } from '@angular/core';

export interface Task {
  id: number;
  title: string;
  completed: boolean;
}

@Injectable({ providedIn: 'root' })
export class TaskService {
  private state = signal<Task[]>([]);
  readonly tasks = this.state.asReadonly();

  add(title: string): void {
    const cleanTitle = title.trim();
    if (!cleanTitle) return;

    this.state.update(tasks => [
      ...tasks,
      { id: Date.now(), title: cleanTitle, completed: false },
    ]);
  }

  complete(id: number): void {
    this.state.update(tasks => tasks.map(task =>
      task.id === id ? { ...task, completed: true } : task,
    ));
  }
}
```

Components can inject this service, render `tasks()`, and call `add` or `complete`. In a larger production application, use a collision-resistant ID strategy rather than relying on the current time alone.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
