# Chapter 063 - Read Route Parameters, Query Parameters, and Route Data

| [Course home](../README.md) | Previous: [Chapter 062 - Navigate with RouterLink and Programmatic Navigation](./chapter-062-navigate-with-routerlink-and-programmatic-navigation.md) | Next: [Chapter 064 - Build Nested Routes and Router Outlets](./chapter-064-build-nested-routes-and-router-outlets.md) |

**Section:** Routing and navigation  
**Prerequisites:** Chapters 061 and 062.  
**Core idea:** Route parameters identify a path resource, query parameters describe optional view state, and route data carries static configuration. Read them through `ActivatedRoute` or bind route values to component inputs when the router is configured for that behavior.

## Route parameters identify a resource

Given this route:

```ts
{ path: 'products/:id', component: ProductPageComponent }
```

The `id` segment identifies the product. Inject `ActivatedRoute` to read it:

```ts
private route = inject(ActivatedRoute);

ngOnInit(): void {
  const id = this.route.snapshot.paramMap.get('id');
}
```

The snapshot is a one-time read. If the same component instance can remain active while parameters change, subscribe to `paramMap` or use the router's component input binding feature so the component reacts to updates.

## React to parameter changes

```ts
readonly productId$ = this.route.paramMap.pipe(
  map(params => params.get('id')),
  filter((id): id is string => id !== null),
  distinctUntilChanged(),
);
```

Then use the ID to load a product with a flattening operator:

```ts
readonly product$ = this.productId$.pipe(
  switchMap(id => this.products.load(id)),
);
```

The latest route ID wins, which is usually the desired behavior for a detail page.

## Query parameters describe view options

For `/products?category=books&page=2`, `category` and `page` are query parameters:

```ts
readonly page$ = this.route.queryParamMap.pipe(
  map(params => Number(params.get('page') ?? 1)),
  map(page => Number.isInteger(page) && page > 0 ? page : 1),
);
```

Validate query strings. They are user-controlled input and may be missing, malformed, or outside expected ranges.

## Static route data

Route `data` holds static configuration:

```ts
{
  path: 'help',
  component: HelpPageComponent,
  data: { section: 'support', showSidebar: true },
}
```

Read it using `route.data` or `route.snapshot.data`. Route data can also include values provided by resolvers; that is covered in a later chapter.

## Bind route values to component inputs

Angular Router can bind route parameters, query parameters, and static route data to component inputs when component input binding is enabled:

```ts
bootstrapApplication(AppComponent, {
  providers: [provideRouter(routes, withComponentInputBinding())],
});
```

Then declare matching component inputs, often with signal inputs:

```ts
export class ProductPageComponent {
  id = input<string>();
  page = input<string>();
}
```

Check the exact mapping and precedence behavior for your router configuration. If an input is required, ensure every route path that renders the component supplies it.

## Snapshot or observable?

Use a snapshot for a value read once when you know the component will be recreated on relevant navigation. Use `paramMap` or `queryParamMap` streams when the same route component may remain active while parameters change. Component input binding is another declarative approach.

## Keep secrets out of URLs

Path and query values may appear in browser history, server logs, analytics, copied links, and referrer metadata. Do not place passwords, access tokens, or private personal data in the URL.

## Common beginner mistakes

- Reading a snapshot once and missing later parameter changes.
- Treating a route parameter as a trusted number without validation.
- Using query parameters for secret values.
- Confusing a route ID with optional list filters.
- Forgetting that route values arrive as strings.
- Assuming route data is the same as resolved server data.

## Quick questions with answers

1. **What is a route parameter commonly used for?** Identifying a resource such as a product ID.
2. **What is a query parameter commonly used for?** Optional view state such as filters, search, or pagination.
3. **What type does `ParamMap.get()` return?** A string or `null`.
4. **When is a snapshot insufficient?** When the active route component can be reused while its parameter values change.
5. **Should secrets be placed in a query string?** No. URLs are widely recorded and shared.

## Exercises with solutions

### Exercise 1: Parse a page number

The query parameter is `page=0`. What should a page component do?

**Solution:** Validate it and fall back to a safe page such as 1 because page numbers must be positive integers.

### Exercise 2: Observe a product ID

The route is `products/:id`, and navigation can change the ID without recreating the page. What should the component observe?

**Solution:** `ActivatedRoute.paramMap` or a route-bound component input, rather than only `snapshot.paramMap`.

### Exercise 3: Classify values

Classify `orders/abc123?tab=history`: `abc123` and `history`.

**Solution:** `abc123` is a path parameter identifying the order. `history` is a query parameter selecting a view.

## Coding challenge: Validated order page parameters

Read an order ID and a page query value, reject missing IDs, and fall back to page 1 for invalid values.

**Solution:**

```ts
readonly routeState$ = combineLatest([
  this.route.paramMap,
  this.route.queryParamMap,
]).pipe(
  map(([params, query]) => {
    const id = params.get('id');
    const rawPage = Number(query.get('page') ?? 1);
    const page = Number.isInteger(rawPage) && rawPage > 0 ? rawPage : 1;
    return { id, page };
  }),
  filter((state): state is { id: string; page: number } => state.id !== null),
);
```

Use the result to load data with `switchMap`, and provide an explicit not-found or invalid-route state when the ID does not resolve.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
