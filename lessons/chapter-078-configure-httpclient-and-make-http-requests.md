# Chapter 078 - Configure `HttpClient` and Make HTTP Requests

| [Course home](../README.md) | Previous: [Chapter 077 - Make Forms Accessible and Testable](./chapter-077-make-forms-accessible-and-testable.md) | Next: [Chapter 079 - Send Query Parameters, Headers, and Request Bodies](./chapter-079-send-query-parameters-headers-and-request-bodies.md) |

**Section:** HTTP and data access  
**Prerequisites:** Chapters 046, 047, and basic HTTP concepts.  
**Core idea:** Angular `HttpClient` sends HTTP requests and returns Observables of responses. Configure the client at application bootstrap, inject it into a data service, and keep network concerns out of UI templates.

## Configure HttpClient

For a standalone application:

```ts
bootstrapApplication(AppComponent, {
  providers: [provideHttpClient()],
});
```

If using interceptors, enable the relevant feature in this provider configuration. Do not configure separate clients randomly in multiple components.

## Inject it into a service

```ts
@Injectable({ providedIn: 'root' })
export class CatalogService {
  private http = inject(HttpClient);

  loadProducts(): Observable<Product[]> {
    return this.http.get<Product[]>('/api/products');
  }
}
```

The generic type describes the expected response to TypeScript. It does not validate the server's JSON at runtime. Validate data at the boundary when the API is untrusted or the schema is critical.

## GET request

```ts
this.http.get<Product[]>('/api/products');
```

An HTTP Observable is usually cold: each subscription may send another request. Subscribe once through `AsyncPipe`, `toSignal`, or a deliberate imperative workflow.

## POST request

```ts
createProduct(input: CreateProduct): Observable<Product> {
  return this.http.post<Product>('/api/products', input);
}
```

The body is serialized as JSON by default for ordinary objects. The server validates the payload and decides whether the user may create the resource.

## PUT, PATCH, DELETE

```ts
updateProduct(id: string, patch: Partial<Product>): Observable<Product> {
  return this.http.patch<Product>(`/api/products/${encodeURIComponent(id)}`, patch);
}

deleteProduct(id: string): Observable<void> {
  return this.http.delete<void>(`/api/products/${encodeURIComponent(id)}`);
}
```

The meaning of PUT and PATCH depends on API design. Follow the server contract. Encode dynamic URL path segments rather than concatenating raw user input.

## Response types and full responses

By default, `HttpClient` emits the response body. To read headers and status, request the full response:

```ts
this.http.get<Product[]>('/api/products', { observe: 'response' });
```

When assigning an options object to a variable, preserve literal types with `as const` where required by TypeScript overloads.

## Display request state

Represent loading, success, and error explicitly rather than relying on an empty array to mean every possible state.

```ts
type LoadState<T> =
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; message: string };
```

The next chapters add headers, interceptors, retries, and API data patterns.

## Common beginner mistakes

- Forgetting `provideHttpClient()` or the applicable module configuration.
- Making HTTP requests directly from templates or many unrelated components.
- Subscribing multiple times and accidentally sending duplicate requests.
- Believing the generic response type validates JSON at runtime.
- Concatenating untrusted IDs into URLs without encoding or validation.
- Treating every empty response as a successful empty result.

## Quick questions with answers

1. **What does `HttpClient.get<T>()` return?** An Observable with a TypeScript response type `T`.
2. **Does `T` validate the JSON at runtime?** No. It is a compile-time expectation.
3. **Where should API request methods usually live?** In a data-access service.
4. **What might two subscriptions to one HTTP Observable do?** Send two separate requests.
5. **Why encode a dynamic URL segment?** To avoid malformed paths when values contain reserved characters.

## Exercises with solutions

### Exercise 1: Configure the client

What standalone provider enables dependency injection of `HttpClient`?

**Solution:** Add `provideHttpClient()` to the application providers.

### Exercise 2: Type a list request

What is a suitable return type for a GET that returns products?

**Solution:** `Observable<Product[]>`, with `this.http.get<Product[]>('/api/products')`.

### Exercise 3: Runtime validation

The server claims to return `Product[]`. Is `http.get<Product[]>()` enough to guarantee every item is valid?

**Solution:** No. The generic is a compile-time type assertion. Validate or decode the response at runtime if correctness requires it.

## Coding challenge: Product API service

Create a service with list, detail, and create methods.

**Solution:**

```ts
@Injectable({ providedIn: 'root' })
export class ProductApiService {
  private http = inject(HttpClient);
  private readonly base = '/api/products';

  list(): Observable<Product[]> {
    return this.http.get<Product[]>(this.base);
  }

  get(id: string): Observable<Product> {
    return this.http.get<Product>(`${this.base}/${encodeURIComponent(id)}`);
  }

  create(input: CreateProduct): Observable<Product> {
    return this.http.post<Product>(this.base, input);
  }
}
```

The service centralizes the endpoint and typed request methods. The server remains responsible for validation and authorization.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
