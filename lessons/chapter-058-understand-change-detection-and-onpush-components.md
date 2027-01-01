# Chapter 058 - Understand Change Detection and OnPush Components

| [Course home](../README.md) | Previous: [Chapter 057 - Use Local and Shared State Across Components](./chapter-057-use-local-and-shared-state-across-components.md) | Next: [Chapter 059 - Build Applications with Zoneless Change Detection](./chapter-059-build-applications-with-zoneless-change-detection.md) |

**Section:** Services and dependency injection  
**Prerequisites:** Chapters 041 and 057.  
**Core idea:** Change detection is Angular's process for checking whether template values changed and updating the rendered view. `OnPush` gives Angular a more targeted strategy for checking a component subtree when inputs, events, or tracked reactive values indicate that work is needed.

## From state to pixels

When application state changes, the browser DOM may need to change too. Angular checks template bindings and updates the parts that no longer match. Change detection is the framework process that connects application state to the rendered view.

Prefer Angular-known state updates such as signals, inputs, and template event handlers. Directly mutating a field from an unrelated callback can make update scheduling unclear, especially with optimized or zoneless configurations.

## What `OnPush` means

```ts
import { ChangeDetectionStrategy, Component } from '@angular/core';

@Component({
  selector: 'app-user-card',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: '<h2>{{ user().name }}</h2>',
})
export class UserCardComponent {
  user = input.required<User>();
}
```

An OnPush component can be checked when, for example, a bound input changes, an event occurs in its view, or a signal read by its template changes. AsyncPipe also marks the view when a new value arrives. Exact defaults and scheduling evolve across Angular versions, so use current project conventions and avoid relying on incidental checks.

## Immutable input updates

If a parent mutates an object in place, its identity may remain unchanged:

```ts
// Risky with identity-based input checking:
this.user.name = 'New name';
```

Prefer a new object:

```ts
this.user.update(current => ({ ...current, name: 'New name' }));
```

Then pass the new value to the child. Immutable updates make changes explicit and work well with OnPush boundaries.

## Signals work with OnPush

When an OnPush template reads a signal, Angular tracks that dependency. Updating the signal marks the relevant view for refresh:

```ts
export class LikeButtonComponent {
  likes = signal(0);

  addLike(): void {
    this.likes.update(value => value + 1);
  }
}
```

```html
<button type="button" (click)="addLike()">Likes: {{ likes() }}</button>
```

Use template event bindings and signals rather than reaching around Angular to mutate state from untracked sources.

## Observable values with AsyncPipe

`AsyncPipe` subscribes to a stream, displays its latest value, marks the view when it changes, and unsubscribes when the view is destroyed.

```html
@if (account$ | async; as account) {
  <p>{{ account.name }}</p>
}
```

This is generally simpler and safer than manually subscribing just to assign a component field.

## `markForCheck` and `detectChanges`

`ChangeDetectorRef.markForCheck()` asks Angular to check a view in a future pass. `detectChanges()` performs an immediate local check. These APIs are useful in specific integrations, but should not be the first fix for every stale display.

Before calling them, check whether the state is updated through an Angular-aware mechanism, whether the component is detached, and whether a signal or AsyncPipe can express the update more directly.

## Keep templates cheap

Avoid expensive methods called repeatedly from templates. Derive values with `computed`, use pure pipes, or precompute an appropriate view model.

```ts
fullName = computed(() => `${this.firstName()} ${this.lastName()}`);
```

A pure calculation in a computed signal is cached until its dependencies change. Profile before optimizing, but make straightforward derived data clear.

## Common beginner mistakes

- Mutating an object in place and expecting an identity-based input change.
- Assuming every external callback automatically triggers the desired view refresh.
- Adding `detectChanges()` everywhere instead of fixing state flow.
- Manually subscribing to template data and forgetting teardown.
- Performing expensive work in template-called methods.
- Treating OnPush as "never check this component" rather than a targeted strategy.

## Quick questions with answers

1. **What does change detection do?** It checks template bindings and updates the rendered view when needed.
2. **Name common ways an OnPush view becomes eligible for checking.** Input changes, events in its view, tracked signal updates, or AsyncPipe emissions.
3. **Why create a new object when updating input data?** It makes the changed value's identity visible and avoids mutation-related stale views.
4. **What does AsyncPipe handle?** Subscription, emitted template values, view marking, and teardown.
5. **Should `detectChanges()` be the default repair for stale UI?** No. First make state updates and ownership Angular-aware.

## Exercises with solutions

### Exercise 1: Update a child input

A parent passes `{ name: 'Ari' }`. It mutates `user.name = 'Bea'`. What is a safer update?

**Solution:** Replace the object, for example `user.update(current => ({ ...current, name: 'Bea' }))`, then pass the new value.

### Exercise 2: Render an Observable

An OnPush component displays a service Observable. What is the concise template option?

**Solution:** Use `AsyncPipe`, which also handles subscription lifetime and view updates.

### Exercise 3: Remove repeated calculation

A template calls `calculateTotal()` repeatedly. The result depends only on signals `items` and `taxRate`. What could replace it?

**Solution:** A `computed` signal such as `total = computed(() => calculate(items(), taxRate()))`, read as `total()`.

## Coding challenge: OnPush product card

Create an OnPush card that receives a product input and tracks a local favorite state with a signal.

**Solution:**

```ts
@Component({
  selector: 'app-product-card',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <article>
      <h2>{{ product().name }}</h2>
      <p>{{ product().price | currency }}</p>
      <button type="button" (click)="favorite.update(value => !value)">
        {{ favorite() ? 'Remove favorite' : 'Add favorite' }}
      </button>
    </article>
  `,
})
export class ProductCardComponent {
  product = input.required<Product>();
  favorite = signal(false);
}
```

The input is read-only, the local interaction is signal state, and the component does not need manual change-detection calls for its own button event.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
