# Chapter 062 - Navigate with RouterLink and Programmatic Navigation

| [Course home](../README.md) | Previous: [Chapter 061 - Configure Angular Router and Define Routes](./chapter-061-configure-angular-router-and-define-routes.md) | Next: [Chapter 063 - Read Route Parameters, Query Parameters, and Route Data](./chapter-063-read-route-parameters-query-parameters-and-route-data.md) |

**Section:** Routing and navigation  
**Prerequisites:** Chapter 061.  
**Core idea:** Use `RouterLink` for navigation initiated by a link in a template. Use the Router service when navigation is a consequence of application logic, such as after saving a form.

## Navigate with `RouterLink`

Import `RouterLink` into a standalone component that uses it:

```ts
@Component({
  selector: 'app-main-menu',
  standalone: true,
  imports: [RouterLink],
  template: `
    <nav aria-label="Main navigation">
      <a routerLink="/">Home</a>
      <a routerLink="/products">Products</a>
      <a routerLink="/help">Help</a>
    </nav>
  `,
})
export class MainMenuComponent {}
```

Use a real anchor for navigation. It preserves keyboard behavior, link semantics, context menu options, and accessible browser navigation patterns.

## Build a route with parameters

For a route `products/:id`, bind an array of path segments:

```html
<a [routerLink]="['/products', product.id]">View {{ product.name }}</a>
```

For a child route relative to the current route, use a relative link when that relationship is intentional:

```html
<a [routerLink]="['details']">Details</a>
```

A leading slash starts from the application root. Relative links resolve from the current activated route context.

## Add query parameters

```html
<a
  [routerLink]="['/products']"
  [queryParams]="{ category: 'books', sort: 'price' }"
>
  Affordable books
</a>
```

Query parameters are useful for shareable filters, search terms, and pagination. Avoid putting sensitive data in URLs because URLs can appear in history, logs, and copied links.

## Active link styling

`RouterLinkActive` applies a class when a link matches the current route:

```ts
imports: [RouterLink, RouterLinkActive]
```

```html
<a routerLink="/products" routerLinkActive="active" [routerLinkActiveOptions]="{ exact: true }">
  Products
</a>
```

Use exact matching when a parent link should not be active for every nested route. For accessible current-page indication, configure the appropriate `ariaCurrentWhenActive` option supported by the Angular version.

## Navigate from TypeScript

Inject `Router` and use `navigate` with path segments:

```ts
private router = inject(Router);

openProduct(id: string): void {
  this.router.navigate(['/products', id]);
}
```

After a successful save:

```ts
save(): void {
  this.api.save(this.form.getRawValue()).subscribe({
    next: result => this.router.navigate(['/orders', result.id]),
    error: () => this.error.set('Could not save the order.'),
  });
}
```

In production code, prefer a stream pattern that handles subscription lifetime and errors appropriately. Do not navigate before the save succeeds unless the flow explicitly intends to.

## Navigation options

`navigate` can accept query parameters, fragment, and navigation behavior options:

```ts
this.router.navigate(['/products'], {
  queryParams: { page: 2 },
  queryParamsHandling: 'merge',
  fragment: 'results',
});
```

Use `queryParamsHandling: 'merge'` when preserving existing parameters is intentional. Otherwise, stale parameters can survive unexpectedly.

## Common beginner mistakes

- Using a `<button>` for ordinary navigation when an anchor is appropriate.
- Forgetting to import `RouterLink` or `RouterLinkActive` in a standalone component.
- Passing a parameter by string concatenation and mishandling special characters.
- Forgetting the leading slash when root navigation is intended.
- Adding private information to query parameters.
- Navigating before an async save succeeds.

## Quick questions with answers

1. **Which directive is used for template navigation?** `RouterLink`.
2. **Which HTML element is usually best for navigation?** An anchor element with a router link.
3. **How do you include an ID path segment safely?** Use a routerLink array such as `['/products', id]`.
4. **What does `RouterLinkActive` do?** Applies a class or accessibility state when its route is active.
5. **When is programmatic navigation useful?** When application logic decides navigation, for example after a successful save.

## Exercises with solutions

### Exercise 1: Link to an item

Create a link to `/orders/42` using a route ID variable.

**Solution:** `<a [routerLink]="['/orders', order.id]">Open order</a>`.

### Exercise 2: Preserve filter state

The current page has a `category` query parameter. An action changes only `page`. How can navigation retain the category?

**Solution:** Use `queryParamsHandling: 'merge'` with `{ page: nextPage }`, if preserving other query values is intended.

### Exercise 3: Choose an element

A menu item takes the user to another route. Is a button or anchor a better default?

**Solution:** An anchor with `RouterLink`, because it represents navigation and supports native link behavior.

## Coding challenge: Product navigation menu

Build a small menu with home and product links, an active class, and a link to one product detail route.

**Solution:**

```ts
@Component({
  selector: 'app-product-navigation',
  standalone: true,
  imports: [RouterLink, RouterLinkActive],
  template: `
    <nav aria-label="Store">
      <a routerLink="/" routerLinkActive="active" [routerLinkActiveOptions]="{ exact: true }">Home</a>
      <a routerLink="/products" routerLinkActive="active">All products</a>
      <a [routerLink]="['/products', featuredId]">Featured product</a>
    </nav>
  `,
})
export class ProductNavigationComponent {
  featuredId = 'item-42';
}
```

The path is built from segments rather than concatenated into a URL string, and the current route receives an active class.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
