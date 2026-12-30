# Chapter 096 - Cache Data and Improve Runtime Performance

| [Course home](../README.md) | Previous: [Chapter 095 - Reduce Initial Bundle Cost with Lazy Loading and Deferrable Views](./chapter-095-reduce-initial-bundle-cost-with-lazy-loading-and-deferrable-views.md) | Next: [Chapter 097 - Handle Errors, Logging, and Diagnostics in Production](./chapter-097-handle-errors-logging-and-diagnostics-in-production.md) |

**Section:** Accessibility, performance, and quality  
**Prerequisites:** Chapters 056, 058, and 094.  
**Core idea:** Caching avoids repeated work, while runtime optimizations reduce unnecessary rendering and computation. Every optimization needs a freshness, invalidation, privacy, and measurement plan.

## Cache only when reuse is useful

Possible cache layers include browser HTTP cache, a CDN, server cache, service worker cache, and in-memory application state. Each has different ownership and invalidation behavior. Do not add multiple caches without understanding which one serves stale data.

Use HTTP response headers for server-controlled caching. The client should follow the server contract rather than inventing cache rules that can expose private data.

## In-memory application cache

A service can retain a value while the app is open:

```ts
@Injectable({ providedIn: 'root' })
export class CategoryStore {
  private cached = signal<Category[] | null>(null);
  readonly categories = this.cached.asReadonly();

  load(): Observable<Category[]> {
    const current = this.cached();
    return current
      ? of(current)
      : this.http.get<Category[]>('/api/categories').pipe(
          tap(value => this.cached.set(value)),
        );
  }

  invalidate(): void {
    this.cached.set(null);
  }
}
```

This simple example needs an in-flight request strategy if multiple callers can load simultaneously, plus an explicit invalidation rule after mutations.

## Cache invalidation

Decide:

- When does data become stale?
- Which mutations invalidate which entries?
- What happens on logout or account switching?
- Can stale data be shown while refreshing?
- How are failed refreshes represented?

User-specific caches must be cleared or partitioned correctly. Never let one account see another account's cached content.

## Reduce repeated calculations

Use `computed` for values derived from signals:

```ts
visibleItems = computed(() => this.items().filter(item => item.active));
```

This avoids recomputing the same derivation on every template read until dependencies change. Keep the calculation pure and profile expensive operations.

## Stable list identity

Use a stable key in `@for` so Angular can reuse DOM nodes:

```html
@for (item of items(); track item.id) {
  <app-item-row [item]="item" />
}
```

Avoid tracking by index when items can be inserted, removed, or reordered, because it may associate DOM state with the wrong record.

## Large lists and virtualization

Rendering thousands of rows can create a large DOM and slow layout. Virtual scrolling renders only the visible window, using a supported CDK viewport or equivalent. Provide an accessible way to navigate and understand the full collection, and test keyboard and screen-reader behavior.

## Optimize images and assets

Use appropriately sized images, responsive sources, lazy loading for below-the-fold content, and modern compression. Reserve dimensions to reduce layout shift. Avoid loading large assets eagerly when they are not visible or needed.

## Common beginner mistakes

- Caching private data in a shared browser cache.
- Never invalidating cached values after writes.
- Keeping multiple independent copies of the same data.
- Tracking dynamic lists by index.
- Rendering huge lists instead of virtualizing when measurement justifies it.
- Optimizing without comparing real measurements.

## Quick questions with answers

1. **What must every cache define?** Freshness and invalidation behavior.
2. **What should happen to user-specific cache data on logout?** Clear or safely partition it.
3. **What does `computed` help avoid?** Repeated derivation work when inputs have not changed.
4. **What is a stable track key for?** Preserving the correct DOM identity for list items.
5. **When can virtual scrolling help?** Very large lists where rendering all rows creates measurable performance cost.

## Exercises with solutions

### Exercise 1: Cache after mutation

An item is edited successfully, but the list still shows old data from a service cache. What needs to happen?

**Solution:** Update the cached item or invalidate and reload the relevant cache entry after the mutation succeeds.

### Exercise 2: Track a reordered list

Which is safer for draggable products, `track $index` or `track product.id`?

**Solution:** `track product.id`, because identity remains associated with the product as its position changes.

### Exercise 3: Virtualize or not?

A page renders 12 short items with no noticeable delay. Should it immediately add virtualization?

**Solution:** No. Measure first; virtualization adds complexity and may be unnecessary for a small list.

## Coding challenge: Cache a public lookup with invalidation

Create a service that caches a list of categories in memory, returns the cached list after the first load, and supports invalidation.

**Solution:**

```ts
@Injectable({ providedIn: 'root' })
export class CategoryLookupService {
  private http = inject(HttpClient);
  private value: Category[] | null = null;
  private pending?: Observable<Category[]>;

  load(): Observable<Category[]> {
    if (this.value) return of(this.value);
    if (this.pending) return this.pending;

    this.pending = this.http.get<Category[]>('/api/categories').pipe(
      tap(items => this.value = items),
      finalize(() => this.pending = undefined),
      shareReplay({ bufferSize: 1, refCount: false }),
    );
    return this.pending;
  }

  invalidate(): void {
    this.value = null;
    this.pending = undefined;
  }
}
```

For production use, define error retry behavior, cache expiration, concurrent invalidation semantics, and whether any values vary by account. This challenge uses public lookup data only.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
