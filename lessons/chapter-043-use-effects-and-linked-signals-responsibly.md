# Chapter 043 - Use Effects and Linked Signals Responsibly

| [Course home](../README.md) | Previous: [Chapter 042 - Derive State with Computed Signals](./chapter-042-derive-state-with-computed-signals.md) | Next: [Chapter 044 - Use Signal-Based Inputs, Outputs, and Queries](./chapter-044-use-signal-based-inputs-outputs-and-queries.md) |

**Section:** Component composition and reactivity  
**Prerequisites:** Chapters 041 and 042.  
**Core idea:** Use `computed` for values derived from state. Use `effect` only when a reactive value must synchronize with an external system. Use `linkedSignal` when a writable value should reset or adjust in response to a source value.

## Effects are for external side effects

An effect tracks signals it reads and runs when those dependencies change. Effects are useful for synchronization with systems outside Angular's normal template binding, such as browser storage, logging, or an imperative third-party API.

```ts
import { Component, effect, signal } from '@angular/core';

@Component({
  selector: 'app-theme-setting',
  standalone: true,
  template: `
    <button type="button" (click)="darkMode.update(value => !value)">
      Toggle theme
    </button>
  `,
})
export class ThemeSettingComponent {
  darkMode = signal(false);

  constructor() {
    effect(() => {
      const theme = this.darkMode() ? 'dark' : 'light';
      document.documentElement.dataset['theme'] = theme;
    });
  }
}
```

This example is browser-only because it accesses `document`. In server-rendered code, guard browser-specific work or move it behind an appropriate platform abstraction. Prefer a class binding in the template when the UI effect can be expressed declaratively.

## Do not use effects to copy state

This pattern creates unnecessary synchronization:

```ts
source = signal(1);
copy = signal(0);

constructor() {
  effect(() => this.copy.set(this.source()));
}
```

If `copy` is always a function of `source`, use `computed`:

```ts
source = signal(1);
copy = computed(() => this.source());
```

Effects that write to state which triggers the same effect can create loops, obscure ownership, and make updates difficult to reason about. Effects are not a general-purpose replacement for `computed`, event handlers, or input handling.

## Cleanup inside an effect

An effect can register cleanup for work it starts. Cleanup runs before the effect reruns and when its owner is destroyed. This is useful for timers, event listeners, or cancelable tasks.

```ts
effect(onCleanup => {
  const query = this.searchTerm();
  const timer = setTimeout(() => this.logSearch(query), 300);

  onCleanup(() => clearTimeout(timer));
});
```

For actual HTTP search, use a stream or request abstraction that supports cancellation and error handling instead of casually starting fetch calls in an effect.

## Effects and injection context

An effect usually needs an Angular injection context, such as a component constructor or an injectable service. If creating it outside the normal context, provide the required injector explicitly. Keep the effect owner and lifetime clear.

## Use `linkedSignal` for dependent writable state

A computed signal is read-only. Sometimes a value should be writable by the user but reset when a related source changes. `linkedSignal` represents this relationship.

```ts
import { linkedSignal, signal } from '@angular/core';

availableColors = signal(['red', 'green', 'blue']);
selectedColor = linkedSignal(() => this.availableColors()[0] ?? '');
```

When the available colors change, the selected value can be recalculated from the source. It remains writable between those source changes:

```ts
choose(color: string): void {
  if (this.availableColors().includes(color)) {
    this.selectedColor.set(color);
  }
}
```

If a plain computed value is enough, do not use `linkedSignal`. If user selection must persist while an option list changes, define the update policy deliberately rather than resetting selection accidentally.

### Previous and current source values

The computation form can inspect the prior linked value and the new source value to preserve or adjust state according to application rules. For example, preserve the selection if it remains available, otherwise choose the first available item:

```ts
selectedColor = linkedSignal({
  source: this.availableColors,
  computation: (colors, previous) => {
    const oldSelection = previous?.value;
    return oldSelection && colors.includes(oldSelection)
      ? oldSelection
      : colors[0] ?? '';
  },
});
```

Choose the exact overload supported by the Angular version in the project. This pattern communicates a policy: preserve a still-valid choice, otherwise fall back.

## Pick the right reactive tool

| Need | Tool |
| --- | --- |
| Calculate a value from other values | `computed` |
| Synchronize a signal with an external imperative system | `effect` |
| Keep a writable selection associated with a changing source | `linkedSignal` |
| Respond to a click or submit action | Event handler |
| Process a sequence of async events with cancellation | Often an Observable or async service |

## Common beginner mistakes

- Using an effect to derive one signal from another.
- Updating a signal in an effect in a way that triggers the same effect repeatedly.
- Accessing `document` or `window` without considering server rendering.
- Starting a timer or listener inside an effect and not registering cleanup.
- Choosing `linkedSignal` when a read-only computed is sufficient.
- Using linked state without deciding what should happen when its source becomes empty.

## Quick questions with answers

1. **What is the main purpose of `effect`?** Synchronizing reactive state with an external side effect.
2. **Should an effect copy one signal into another derived signal?** Usually no; use `computed`.
3. **How does an effect clean up work before rerunning?** Register a callback using its `onCleanup` function.
4. **When is `linkedSignal` useful?** When a value is writable but should be recalculated or reconciled when a source changes.
5. **What should a browser-only effect consider?** Server rendering, test environments, and a clear cleanup or platform boundary.

## Exercises with solutions

### Exercise 1: Choose a tool

`fullName` always equals `firstName + lastName`. Choose an effect or computed.

**Solution:** Use `computed`, because the value is a pure derivation.

### Exercise 2: Cleanup a listener

An effect adds a `resize` listener to `window`. What must it do when it reruns or is destroyed?

**Solution:** Register cleanup with `onCleanup` to remove that exact listener. Also ensure the effect runs only in a browser context.

### Exercise 3: Preserve a valid selection

Available tabs change from `['home', 'settings']` to `['home', 'help']`. If current selection is `home`, what should a preserve-if-valid linked selection return?

**Solution:** Keep `home`, because it is still in the new list. If selection were `settings`, choose the documented fallback such as the first tab, `home`.

## Coding challenge: Persist a display preference

Use an effect to synchronize a signal to browser storage. Make the browser dependency explicit in a method and ensure the example's side effect is easy to isolate.

**Solution:**

```ts
import { effect, Injectable, signal } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class DisplayPreference {
  compact = signal(false);

  constructor() {
    effect(() => this.save(this.compact()));
  }

  private save(value: boolean): void {
    // Call this service only in a browser-enabled application context.
    globalThis.localStorage?.setItem('compact-view', String(value));
  }
}
```

For an application that uses server rendering, inject a platform-aware storage service rather than accessing browser storage directly. The effect remains focused on synchronizing a signal value with an external system.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
