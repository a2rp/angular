# Chapter 052 - Understand RxJS Observables and Subscriptions

| [Course home](../README.md) | Previous: [Chapter 051 - Test Services and Dependency Injection](./chapter-051-test-services-and-dependency-injection.md) | Next: [Chapter 053 - Transform and Combine Streams with RxJS Operators](./chapter-053-transform-and-combine-streams-with-rxjs-operators.md) |

**Section:** Services and dependency injection  
**Prerequisites:** Chapters 045 and 051, plus basic TypeScript.  
**Core idea:** An Observable represents a sequence of values that may arrive over time. A subscription starts observing that sequence. Operators describe transformations and coordination before values reach a subscriber.

## Observable, observer, subscription

An Observable is a producer description. An observer receives `next` values, errors, and completion. Subscribing connects the observer to the producer and returns a `Subscription` that can be canceled.

```ts
import { Observable } from 'rxjs';

const numbers$ = new Observable<number>(subscriber => {
  subscriber.next(1);
  subscriber.next(2);
  subscriber.complete();
});

numbers$.subscribe({
  next: value => console.log(value),
  error: error => console.error(error),
  complete: () => console.log('done'),
});
```

The values are delivered in order, followed by completion. Most application code consumes existing Observables from HTTP, form controls, or event sources rather than constructing them manually.

## Cold and hot sources

A cold Observable commonly starts its work separately for each subscription. An HTTP request Observable is typically cold: two subscriptions can create two requests. A hot source, such as a shared event stream, may publish values regardless of a particular subscriber.

Know whether multiple subscriptions repeat work. In a template, prefer one `AsyncPipe` binding or share the stream intentionally when the source is expensive.

## Subscribe only when necessary

For template data, Angular's `AsyncPipe` handles subscription and teardown:

```html
@if (profile$ | async; as profile) {
  <h2>{{ profile.name }}</h2>
}
```

For imperative work, subscribe with explicit lifecycle handling:

```ts
private destroyRef = inject(DestroyRef);

constructor() {
  this.notifications.events$
    .pipe(takeUntilDestroyed(this.destroyRef))
    .subscribe(event => this.show(event));
}
```

Some Observables complete naturally, such as a single HTTP response. Long-lived streams, including UI event sources, should have a cleanup strategy.

## Error and completion channels

An Observable can emit values, then either complete or error. An error terminates that subscription unless an operator handles it.

```ts
request$.subscribe({
  next: data => this.data.set(data),
  error: error => this.errorMessage.set('Could not load data'),
  complete: () => this.loading.set(false),
});
```

Prefer handling recoverable errors in the stream with `catchError` when it keeps the stream's behavior clear. Avoid exposing sensitive server error details directly to users.

## Cancellation

Unsubscribing stops observation and may cancel the underlying operation if the producer supports cancellation. Angular HTTP Observables support cancellation when unsubscribed. For search, `switchMap` commonly ensures a newer request replaces the previous one.

Unsubscription does not guarantee rollback of work already performed by a server. Treat cancellation as a client-side lifecycle and resource behavior.

## Subscription composition

If you manually manage several subscriptions, a `Subscription` can group them:

```ts
const group = new Subscription();
group.add(streamA$.subscribe(value => this.useA(value)));
group.add(streamB$.subscribe(value => this.useB(value)));

// Later, release both.
group.unsubscribe();
```

In Angular components, `takeUntilDestroyed` or `AsyncPipe` is usually clearer than maintaining a custom subscription group.

## Avoid nested subscriptions

Nested subscriptions make sequencing and cleanup difficult:

```ts
// Avoid nesting one subscription inside another.
userId$.subscribe(id => {
  this.userService.load(id).subscribe(user => this.user.set(user));
});
```

Use a flattening operator such as `switchMap`, `concatMap`, or `mergeMap` depending on the required concurrency behavior. The next chapter compares common operators.

## Common beginner mistakes

- Thinking an Observable does work before anyone subscribes, even when it is cold.
- Subscribing repeatedly and unintentionally repeating a request.
- Forgetting teardown for long-lived subscriptions.
- Using nested subscriptions instead of stream composition.
- Assuming cancellation undoes a server-side action.
- Treating completion and error as ordinary values.

## Quick questions with answers

1. **What does `subscribe` return?** A `Subscription` that can be unsubscribed.
2. **What are the three observer notifications?** `next`, `error`, and `complete`.
3. **What does subscribing to a cold Observable often do?** Starts a separate execution for that subscriber.
4. **How should template-only Observable data normally be rendered?** With `AsyncPipe`.
5. **What makes nested subscriptions hard to maintain?** They obscure sequencing, errors, concurrency, and cleanup.

## Exercises with solutions

### Exercise 1: Identify terminal notifications

Can a subscription receive values after it receives `complete`?

**Solution:** No. Completion terminates that subscription.

### Exercise 2: Prevent duplicate HTTP calls

The same cold HTTP Observable is bound twice with two separate subscriptions. What may happen?

**Solution:** It may send two requests. Share the result intentionally or restructure the template to use one subscription.

### Exercise 3: Release a long-lived stream

What approach is suitable for a component that listens to an app-wide event Observable?

**Solution:** Use `takeUntilDestroyed` in an imperative subscription, or expose it to the template through `AsyncPipe` if only rendering is needed.

## Coding challenge: Safe notification listener

Subscribe to an application event stream in a component and stop listening when the component is destroyed.

**Solution:**

```ts
import { Component, DestroyRef, inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

@Component({
  selector: 'app-alert-listener',
  standalone: true,
  template: '<p>Notifications are active.</p>',
})
export class AlertListenerComponent {
  private destroyRef = inject(DestroyRef);
  private bus = inject(NotificationBus);

  constructor() {
    this.bus.events$
      .pipe(takeUntilDestroyed(this.destroyRef))
      .subscribe(event => this.handle(event));
  }

  private handle(event: NotificationEvent): void {
    console.log('Received event type:', event.type);
  }
}
```

The subscription is tied to the component's lifetime. A real app would update a visible notification state instead of only logging.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
