# Chapter 056 - Choose a State Management Pattern for an Angular App

| [Course home](../README.md) | Previous: [Chapter 055 - Connect RxJS Streams with Angular Signals](./chapter-055-connect-rxjs-streams-with-angular-signals.md) | Next: [Chapter 057 - Use Local and Shared State Across Components](./chapter-057-use-local-and-shared-state-across-components.md) |

**Section:** Services and dependency injection  
**Prerequisites:** Chapters 041 through 055.  
**Core idea:** State management is the design of where application data lives, who can change it, and how updates reach consumers. Start with the smallest pattern that keeps ownership and data flow understandable.

## What counts as state?

State is information that affects what an application displays or does. Examples include:

- Local: whether one menu is open.
- Shared client state: a cart used by the header and checkout.
- Server state: products returned by an API.
- URL state: selected filter or current page encoded in query parameters.
- Form state: entered values, validity, and touched status.

These categories have different lifetimes and owners. Putting all of them into one global store usually makes the design harder.

## Start with component-local state

If only one component needs a value, keep it there:

```ts
export class AccordionComponent {
  expanded = signal(false);
}
```

This makes ownership obvious and limits coupling. A global store is unnecessary for a single component's temporary display state.

## Share state through a service

When several distant components need the same client state, a service can own it:

```ts
@Injectable({ providedIn: 'root' })
export class CartStore {
  private state = signal<CartItem[]>([]);
  readonly items = this.state.asReadonly();

  add(item: CartItem): void {
    this.state.update(items => [...items, item]);
  }
}
```

The service becomes the owner. Components read the public state and call intentional methods instead of directly modifying it.

## Keep server state distinct

Data fetched from a server has loading, error, freshness, caching, and mutation concerns. Do not treat a network cache as identical to a small local signal. Use a deliberate API service or data-access layer and model request state clearly.

For example, distinguish:

```ts
type ResourceState<T> =
  | { status: 'loading' }
  | { status: 'success'; value: T; fetchedAt: number }
  | { status: 'error'; message: string };
```

This prevents `undefined`, an empty array, and a failed request from being confused with one another.

## URL state can be shareable state

Filters, sort order, and page number often belong in route query parameters because users may bookmark or share them. Keep ephemeral UI details, such as whether a tooltip is visible, out of the URL.

## Avoid duplicated sources of truth

If a component copies a service value into a local signal and also updates both independently, the values can disagree. Prefer deriving from the owner or sending events back to it.

```ts
readonly total = computed(() => this.cart.items().reduce(
  (sum, item) => sum + item.price * item.quantity,
  0,
));
```

## When a larger store helps

A structured store pattern can help when an application has many shared transitions, complex workflows, auditing needs, or multiple teams. It adds conventions and tooling, so use it when those benefits outweigh the extra concepts.

Before adopting a global state library, answer:

1. Which state is truly shared?
2. Who owns each update?
3. How is server data refreshed and invalidated?
4. Which transitions need to be auditable or replayable?
5. How will tests isolate the state?

## Common beginner mistakes

- Moving every boolean and input value into a global store.
- Treating server data, URL state, form state, and local UI state as the same thing.
- Allowing multiple writable copies of one fact.
- Building a generic store before understanding the feature's transitions.
- Using a state library to compensate for unclear component boundaries.
- Forgetting reset and lifetime behavior for shared state.

## Quick questions with answers

1. **Where should state used by only one component live?** Usually in that component.
2. **What can own shared client state?** A service or a structured store, depending on complexity.
3. **Where can a bookmarkable filter belong?** In route query parameters.
4. **Why model server request status explicitly?** To distinguish loading, success, empty data, and error.
5. **Should every Angular app use a global store?** No. Use one when shared state complexity justifies it.

## Exercises with solutions

### Exercise 1: Find the owner

A cart count appears in a header and checkout. Where should the cart data live?

**Solution:** In one shared service or store that owns updates. Both components read from the same instance.

### Exercise 2: Local or shared?

A tooltip opens only inside one button component. Where should its open state live?

**Solution:** Locally in that component, unless another feature has a real need to coordinate it.

### Exercise 3: URL or local state?

A user wants to share a link that opens a product category with a particular sort order. Where should category and sort state go?

**Solution:** In route parameters or query parameters so the URL captures the view. A transient open-menu state can remain local.

## Coding challenge: Design a small catalog state boundary

Define an interface separating a catalog component from data retrieval, and explain which state remains local.

**Solution:**

```ts
@Injectable({ providedIn: 'root' })
export class CatalogService {
  private http = inject(HttpClient);

  loadCategory(categoryId: string) {
    return this.http.get<Product[]>(`/api/categories/${encodeURIComponent(categoryId)}/products`);
  }
}

export class CatalogPageComponent {
  categoryId = input.required<string>();
  query = signal('');
  sort = signal<'name' | 'price'>('name');
  menuOpen = signal(false);
}
```

The service owns the API boundary. Query, sort, and menu state are local in this sketch; if category and sort must be bookmarkable, synchronize those values with the router instead. Add an explicit request-state model for loading and failures in the complete page.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
