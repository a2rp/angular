# Chapter 066 - Load Route Data with Resolvers

| [Course home](../README.md) | Previous: [Chapter 065 - Protect Routes with Functional Guards](./chapter-065-protect-routes-with-functional-guards.md) | Next: [Chapter 067 - Lazy-Load Routes and Feature Areas](./chapter-067-lazy-load-routes-and-feature-areas.md) |

**Section:** Routing and navigation  
**Prerequisites:** Chapters 047, 061, and 063.  
**Core idea:** A route resolver loads required data before the router activates a route. This can ensure a page receives the data it needs, while keeping loading and failure behavior deliberate.

## Define a functional resolver

```ts
import { inject } from '@angular/core';
import { ResolveFn } from '@angular/router';

export const productResolver: ResolveFn<Product> = route => {
  const products = inject(ProductService);
  const id = route.paramMap.get('id');
  if (!id) throw new Error('Product ID is required');
  return products.load(id);
};
```

A resolver can return a synchronous value, Promise, or Observable. The router waits for its result before activation. Prefer a typed resolver that makes route requirements explicit.

## Attach resolver to a route

```ts
{
  path: 'products/:id',
  component: ProductPageComponent,
  resolve: { product: productResolver },
}
```

The resolved value is available under the key `product` in route data. The page can read `ActivatedRoute.data` or use router component input binding.

```ts
export class ProductPageComponent {
  private route = inject(ActivatedRoute);
  readonly product$ = this.route.data.pipe(map(data => data['product'] as Product));
}
```

Use `withComponentInputBinding()` when the app is configured for it, then declare an input named for the resolved data key:

```ts
product = input.required<Product>();
```

## Resolver error behavior

If a resolver errors, navigation does not activate the route normally. Decide whether the correct behavior is a not-found redirect, an error route, a retry option, or a global navigation error handler.

```ts
export const productResolver: ResolveFn<Product | RedirectCommand> = route => {
  const service = inject(ProductService);
  const router = inject(Router);
  const id = route.paramMap.get('id');
  if (!id) return new RedirectCommand(router.parseUrl('/not-found'));
  return service.load(id).pipe(
    catchError(() => of(new RedirectCommand(router.parseUrl('/unavailable')))),
  );
};
```

Use the router APIs supported by your Angular version. Do not redirect silently from the resolver with unrelated side effects.

## Resolver versus component loading state

Resolvers are useful when the page should not activate until essential data is available. They are not ideal for every request. If the page can render a shell and show its own loading indicator, loading in the component or a data service may produce a better experience.

Consider:

- Is the data required to render this route at all?
- Should the user see a loading page or the previous view while it loads?
- What happens if the request is slow or fails?
- Does the resolver rerun when route parameters change?

## Avoid overloading resolvers

Keep resolvers focused on route-critical data. Avoid using them to load unrelated dashboard sections serially, perform analytics, or mutate global state. Multiple resolvers may run together, so do not assume one has completed before another unless the route design explicitly coordinates them.

## Common beginner mistakes

- Forgetting to read the resolved value using its configured key.
- Making all page data route-blocking even when progressive rendering is better.
- Ignoring resolver errors and leaving navigation failures confusing.
- Using a resolver for side effects unrelated to route readiness.
- Assuming a resolver is an authorization boundary.
- Returning a never-ending Observable so navigation never completes.

## Quick questions with answers

1. **When does a resolver run relative to route activation?** Before the route activates.
2. **Where is the resolved value stored?** In route data under the configured key.
3. **What kinds of values can a resolver return?** A value, Promise, Observable, or supported redirect result.
4. **When is a resolver a good fit?** When the route cannot meaningfully activate without the data.
5. **Does a resolver protect server data?** No. Server-side authorization remains required.

## Exercises with solutions

### Exercise 1: Choose a resolver

A product detail page must have its product before the page can render. Where can the request go?

**Solution:** In a route resolver attached to the product detail route, with an explicit error/not-found policy.

### Exercise 2: Non-critical recommendation list

The page can render fully without recommendations. Should navigation wait for their request?

**Solution:** Usually no. Load them after activation and show a local loading state so the main page is not blocked.

### Exercise 3: Resolver never completes

A resolver returns a WebSocket stream. What is the problem?

**Solution:** The router waits for a result and a never-ending stream may block navigation. Return a finite result, such as the first value, or use another loading design.

## Coding challenge: Resolve an order

Create a resolver for `/orders/:id`, load an order, and make the resolved value available to the route component.

**Solution:**

```ts
export const orderResolver: ResolveFn<Order> = route => {
  const id = route.paramMap.get('id');
  if (!id) throw new Error('Order ID is missing');
  return inject(OrderService).load(id);
};

export const routes: Routes = [{
  path: 'orders/:id',
  component: OrderPageComponent,
  resolve: { order: orderResolver },
}];
```

With router component input binding enabled:

```ts
export class OrderPageComponent {
  order = input.required<Order>();
}
```

Define a global or route-specific error policy so a failed lookup results in a clear not-found or unavailable experience.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
