# Chapter 041 - Understand Angular Signals and Reactive State

| [Course home](../README.md) | Previous: [Chapter 040 - Use Host Directives and Reusable Component Behaviors](./chapter-040-use-host-directives-and-reusable-component-behaviors.md) | Next: [Chapter 042 - Derive State with Computed Signals](./chapter-042-derive-state-with-computed-signals.md) |

**Section:** Component composition and reactivity  
**Prerequisites:** Chapters 013, 017, and basic TypeScript.  
**Core idea:** A signal is a reactive value container. Read it by calling it, update it with `set` or `update`, and let Angular refresh places that depend on it.

## Why reactive state matters

A regular variable stores a value, but Angular does not always know that changing it should refresh every consumer. A signal tracks reads and notifies Angular when its value changes.

```ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-click-counter',
  standalone: true,
  template: `
    <p>Clicks: {{ count() }}</p>
    <button type="button" (click)="count.update(value => value + 1)">
      Add one
    </button>
  `,
})
export class ClickCounterComponent {
  count = signal(0);
}
```

`count` is a signal object. `count()` reads its current value. `count.set(5)` replaces the value. `count.update(current => current + 1)` calculates a new value from the old one.

## Read, set, and update

```ts
const score = signal(10);

console.log(score());              // read: 10
score.set(25);                     // replace with 25
score.update(value => value + 5);  // now 30
```

Prefer `update` when the next value depends on the current one. This makes the dependency explicit and avoids calculating from a stale copy.

### Signals with objects and arrays

Signals compare assigned values to decide whether to notify consumers. For object and array state, create a new reference when changing data.

```ts
interface Task {
  id: number;
  title: string;
  done: boolean;
}

tasks = signal<Task[]>([]);

addTask(title: string): void {
  this.tasks.update(items => [
    ...items,
    { id: Date.now(), title, done: false },
  ]);
}

markDone(id: number): void {
  this.tasks.update(items => items.map(task =>
    task.id === id ? { ...task, done: true } : task,
  ));
}
```

Avoid mutating the array in place and then setting the same reference. Immutable updates make the changed state clear and predictable.

## Read-only signals

Expose a read-only view when other code may observe a value but only one service or component should change it.

```ts
import { Injectable, signal } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class CartStore {
  private itemsState = signal<string[]>([]);
  readonly items = this.itemsState.asReadonly();

  add(item: string): void {
    this.itemsState.update(items => [...items, item]);
  }
}
```

Consumers can call `cart.items()` to read, but cannot call `.set()` on the read-only signal. The store owns the update methods.

## Signals in templates

Read a signal by invoking it in the template:

```html
<h2>{{ title() }}</h2>
<p [class.muted]="isArchived()">{{ description() }}</p>
```

Angular tracks signal reads made while rendering. When a signal changes, the relevant view can be scheduled for an update. Do not write `{{ title }}` when `title` is a signal, because that refers to the signal object rather than its value.

## Signals are not all state

Signals are well suited for synchronous state such as selected tabs, form display state, counters, and derived local data. Asynchronous streams, event sequences, and cancellation workflows may be better represented with Observables. Angular can bridge these models when needed.

Use a signal for a current value, such as `selectedPage()`. Use an Observable when the sequence of values and operators matter, such as typing events with debounce and cancellation. Avoid choosing based only on fashion; choose the model that makes lifecycle and data flow clear.

## Keep state ownership clear

Give a state value one clear owner. A child component should usually receive data through an input and notify the parent through an output instead of independently copying and mutating the parent's state. Shared state can live in an appropriately provided service.

```ts
export class TodoListComponent {
  readonly todos = signal<Todo[]>([]);

  remove(id: number): void {
    this.todos.update(items => items.filter(todo => todo.id !== id));
  }
}
```

Avoid creating duplicate signals for the same fact in several components. Duplicate state can drift out of sync.

## Common beginner mistakes

- Reading a signal without calling it, such as `{{ count }}` instead of `{{ count() }}`.
- Mutating an array or object in place and expecting a reliable reactive update.
- Using `set` with a value derived from a possibly stale read instead of `update`.
- Making every value a writable signal even when it can be derived.
- Exposing writable state when consumers should only read it.
- Replacing an Observable workflow with a signal even when stream operators and cancellation are central.

## Quick questions with answers

1. **How do you read a signal named `count`?** Call it: `count()`.
2. **How do you change a signal from 2 to 3 based on its current value?** `count.update(value => value + 1)`.
3. **How should an array signal be updated?** Usually create and return a new array reference.
4. **How can a service prevent consumers from writing to its state?** Keep the writable signal private and expose `asReadonly()`.
5. **Are signals a replacement for every Observable?** No. Each model fits different forms of state and asynchronous work.

## Exercises with solutions

### Exercise 1: Read the value

Given `const volume = signal(4)`, what expression displays the number in a template?

**Solution:** `{{ volume() }}`.

### Exercise 2: Update without stale state

Write one line to subtract one from a signal called `lives`.

**Solution:** `lives.update(value => value - 1);`.

### Exercise 3: Immutable item update

Given a signal `names = signal(['Asha', 'Dev'])`, append `Kim` without mutating the current array.

**Solution:** `names.update(current => [...current, 'Kim']);`.

## Coding challenge: A small score store

Create a service with a private score signal, a read-only public score, and methods to add points or reset the score.

**Solution:**

```ts
import { Injectable, signal } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class ScoreStore {
  private scoreState = signal(0);
  readonly score = this.scoreState.asReadonly();

  add(points: number): void {
    this.scoreState.update(current => current + points);
  }

  reset(): void {
    this.scoreState.set(0);
  }
}
```

A component can display `store.score()` and call `store.add(5)`, while the service remains the only owner allowed to replace the score directly.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
