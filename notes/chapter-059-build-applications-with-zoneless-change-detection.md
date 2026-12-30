# Chapter 059 - Build Applications with Zoneless Change Detection

| [Course home](../README.md) | Previous: [Chapter 058 - Understand Change Detection and OnPush Components](./chapter-058-understand-change-detection-and-onpush-components.md) | Next: [Chapter 060 - Organize Features and Keep Angular Code Maintainable](./chapter-060-organize-features-and-keep-angular-code-maintainable.md) |

**Section:** Services and dependency injection  
**Prerequisites:** Chapters 041, 045, and 058.  
**Core idea:** Zoneless Angular does not rely on Zone.js to discover every asynchronous browser task. Instead, applications should use explicit Angular notification mechanisms such as signals, template listeners, inputs, and framework APIs so Angular knows when a view needs checking.

## What does zoneless mean?

Zone.js can patch asynchronous browser APIs and notify Angular that work may have happened. Zoneless change detection removes that broad mechanism. Angular schedules updates in response to known notifications, which can reduce overhead and make update triggers more explicit.

Zoneless does not mean Angular stops updating views. It means application code should communicate state changes through supported Angular mechanisms.

## Configure zoneless change detection

In a standalone application, configure the provider during bootstrap:

```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { provideZonelessChangeDetection } from '@angular/core';

bootstrapApplication(AppComponent, {
  providers: [provideZonelessChangeDetection()],
});
```

Check the API and migration guidance for the Angular version used by the project. Existing applications can have assumptions about Zone.js in third-party libraries or tests, so migrate incrementally and verify integrations.

## Use signals for state updates

```ts
export class TimerComponent {
  seconds = signal(0);

  constructor() {
    setInterval(() => this.seconds.update(value => value + 1), 1000);
  }
}
```

The template reads `seconds()`. Updating the signal is an explicit notification that its consumers need refreshed. This timer example still needs cleanup; use `DestroyRef` as shown in lifecycle chapters.

## Use Angular template events

Template event listeners are known to Angular:

```html
<button type="button" (click)="save()">Save</button>
```

Updating a signal or component state in the event handler gives Angular a clear update path. Avoid direct DOM event listeners unless necessary.

## External callbacks and third-party APIs

When integrating a library that invokes callbacks outside Angular's normal mechanisms, update a signal or use the supported scheduling API for the Angular version. Prefer a small adapter service that converts external events into Angular state.

```ts
private status = signal('waiting');
readonly currentStatus = this.status.asReadonly();

onExternalStatus(value: string): void {
  this.status.set(value);
}
```

If the callback occurs outside the browser environment or after destruction, also handle platform and lifetime concerns.

## AsyncPipe and Observables

`AsyncPipe` and Angular's RxJS interop helpers provide update notifications when values arrive. Keep subscriptions bounded and errors handled. A manual Observable subscription that changes only a plain field may not provide the explicit scheduling expected in zoneless code; model template state with a signal or use AsyncPipe.

## Tests and libraries

Zoneless testing should use Angular's test utilities and wait for the relevant asynchronous work or fixture stability. Avoid tests that depend on Zone.js-specific fake timers unless the test environment explicitly supports them. Verify third-party components and testing tools before removing Zone.js from an existing application.

## Migration checklist

1. Update Angular dependencies and follow the supported migration path for the project version.
2. Enable zoneless change detection in a test or small feature first.
3. Replace plain asynchronous field mutations with signal updates, AsyncPipe, or another explicit Angular notification.
4. Test event handlers, HTTP, timers, forms, router navigation, and third-party widgets.
5. Remove Zone.js only when the app and its dependencies no longer require it.
6. Monitor UI behavior and production diagnostics after rollout.

## Common beginner mistakes

- Assuming zoneless means templates never refresh.
- Keeping asynchronous plain-field mutations and expecting hidden patching to notify Angular.
- Enabling zoneless without testing libraries that assume Zone.js.
- Forgetting timer and listener cleanup while converting update logic.
- Removing Zone.js before verifying tests and dependencies.
- Using manual change detection where signals or AsyncPipe offer a clearer state flow.

## Quick questions with answers

1. **Does zoneless Angular still update templates?** Yes, through explicit Angular notifications.
2. **Name common notification sources.** Signal updates, template listeners, input changes, and framework-managed async bindings.
3. **What is a good bridge for third-party callbacks?** Convert callback values into signal state in a small adapter.
4. **Should Zone.js be removed immediately from every existing app?** No. Verify version support, tests, and dependencies first.
5. **Does zoneless remove the need for cleanup?** No. Timers, listeners, and subscriptions still need correct lifetimes.

## Exercises with solutions

### Exercise 1: Update from a timer

An interval changes a signal read by the template. What makes the update visible?

**Solution:** The signal write is an explicit Angular notification. Still clear the interval when its owner is destroyed.

### Exercise 2: Plain field in a callback

A library callback assigns `this.message = result`. Why might a signal be clearer in zoneless code?

**Solution:** Writing a signal explicitly notifies the reactive view that depends on it, while a plain field assignment from an external callback may not schedule the expected update.

### Exercise 3: Migration verification

Name three areas to test when enabling zoneless in an existing app.

**Solution:** Examples include forms, router navigation, HTTP loading, timers, and third-party widgets. Select those used by the application and verify their update behavior.

## Coding challenge: Zoneless polling status

Create a component that updates a signal every second and reliably stops its timer when destroyed.

**Solution:**

```ts
import { Component, DestroyRef, inject, signal } from '@angular/core';

@Component({
  selector: 'app-poll-status',
  standalone: true,
  template: '<p>Elapsed seconds: {{ seconds() }}</p>',
})
export class PollStatusComponent {
  seconds = signal(0);
  private destroyRef = inject(DestroyRef);

  constructor() {
    const timer = setInterval(() => {
      this.seconds.update(value => value + 1);
    }, 1000);

    this.destroyRef.onDestroy(() => clearInterval(timer));
  }
}
```

The component uses a signal as the explicit update source and ties its timer lifetime to the component injector.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
