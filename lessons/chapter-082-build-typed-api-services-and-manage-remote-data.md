# Chapter 082 - Build Typed API Services and Manage Remote Data

| [Course home](../README.md) | Previous: [Chapter 081 - Handle HTTP Errors, Retries, Timeouts, and Cancellation](./chapter-081-handle-http-errors-retries-timeouts-and-cancellation.md) | Next: [Chapter 083 - Understand Angular Security Defaults and Trust Boundaries](./chapter-083-understand-angular-security-defaults-and-trust-boundaries.md) |

**Section:** HTTP and data access  
**Prerequisites:** Chapters 078 through 081 and services.  
**Core idea:** A data-access service defines a typed boundary between Angular UI and a server API. Model remote data states and map API DTOs deliberately so components do not duplicate request details or confuse loading, empty, and failed results.

## Define request and response types

```ts
export interface ProductDto {
  id: string;
  title: string;
  price_cents: number;
}

export interface Product {
  id: string;
  name: string;
  price: number;
}

export interface CreateProductRequest {
  title: string;
  price_cents: number;
}
```

Separate server naming and shape from the UI domain model when that makes changes easier to manage.

## Map transport data at the boundary

```ts
function toProduct(dto: ProductDto): Product {
  return {
    id: dto.id,
    name: dto.title,
    price: dto.price_cents / 100,
  };
}
```

Keep mapping in the data-access layer rather than repeating it in each component. Validate untrusted runtime shapes if the application requires stronger guarantees than TypeScript's compile-time type.

## A focused API service

```ts
@Injectable({ providedIn: 'root' })
export class ProductApi {
  private http = inject(HttpClient);

  list(): Observable<Product[]> {
    return this.http.get<ProductDto[]>('/api/products').pipe(
      map(rows => rows.map(toProduct)),
    );
  }

  create(input: CreateProductRequest): Observable<Product> {
    return this.http.post<ProductDto>('/api/products', input).pipe(map(toProduct));
  }
}
```

The API service owns paths, request options, response mapping, and transport details. It should not manipulate a component's DOM.

## Represent remote state

```ts
type RemoteData<T> =
  | { status: 'loading' }
  | { status: 'success'; value: T }
  | { status: 'error'; message: string };
```

This distinguishes an empty success such as `success` with `[]` from a failed request. A page can render each state explicitly:

```html
@switch (state().status) {
  @case ('loading') { <p>Loading products...</p> }
  @case ('error') { <p role="alert">{{ state().message }}</p> }
  @case ('success') { ... }
}
```

TypeScript may need a local narrowed variable or template control flow to narrow the union cleanly.

## Cache and refresh policy

Decide when data becomes stale, whether navigation should refetch, how mutations update cached values, and how logout clears user-specific data. A simple service can expose an explicit `refresh()` operation. Larger apps may benefit from a dedicated query/cache library.

Do not cache sensitive data without considering account boundaries, expiration, and logout cleanup.

## Avoid duplicate requests

Multiple subscriptions to a cold HTTP stream can issue multiple requests. Use one template subscription or intentionally share/cache a result. Be cautious with replay caches: define invalidation and error behavior so stale values do not persist forever.

## Common beginner mistakes

- Duplicating endpoint URLs and mapping across components.
- Assuming a generic HttpClient type validates JSON at runtime.
- Treating an empty response as proof the request succeeded.
- Caching indefinitely without a refresh or invalidation policy.
- Sharing user-specific cached data after sign-out.
- Exposing server DTO field names throughout the UI without an intentional boundary.

## Quick questions with answers

1. **Where should endpoint paths and response mapping live?** In a data-access service or API boundary.
2. **What is the purpose of a DTO?** It models data crossing the network boundary.
3. **Does a TypeScript interface validate JSON at runtime?** No.
4. **Why model remote state as a union?** It distinguishes loading, success, and failure explicitly.
5. **What must a cache define?** Freshness, invalidation, errors, and user/account boundaries.

## Exercises with solutions

### Exercise 1: Convert cents

The API returns `price_cents: 1250`. What price in major currency units should the mapper return?

**Solution:** `12.5`, calculated as `price_cents / 100`.

### Exercise 2: Duplicate requests

Two subscriptions to a cold `HttpClient.get` Observable can do what?

**Solution:** They can each issue a separate HTTP request. Share the stream intentionally or ensure only one consumer subscribes.

### Exercise 3: Cache cleanup

Why should a user-specific cache be cleared on logout?

**Solution:** To prevent data from the prior account being displayed to another session using the same application instance.

## Coding challenge: Typed product catalog state

Create a service method that loads products, maps DTOs, and exposes a loading/success/error state signal.

**Solution:**

```ts
@Injectable({ providedIn: 'root' })
export class ProductCatalogStore {
  private api = inject(ProductApi);
  private state = signal<RemoteData<Product[]>>({ status: 'loading' });
  readonly productsState = this.state.asReadonly();

  load(): void {
    this.state.set({ status: 'loading' });
    this.api.list().subscribe({
      next: value => this.state.set({ status: 'success', value }),
      error: () => this.state.set({
        status: 'error',
        message: 'Products could not be loaded.',
      }),
    });
  }
}
```

For a production store, coordinate cancellation and repeated `load()` calls using an Observable pipeline or request identity, and clear account-specific data at the appropriate session boundary.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
