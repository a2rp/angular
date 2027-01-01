# Chapter 061 - Configure Angular Router and Define Routes

| [Course home](../README.md) | Previous: [Chapter 060 - Organize Features and Keep Angular Code Maintainable](./chapter-060-organize-features-and-keep-angular-code-maintainable.md) | Next: [Chapter 062 - Navigate with RouterLink and Programmatic Navigation](./chapter-062-navigate-with-routerlink-and-programmatic-navigation.md) |

**Section:** Routing and navigation  
**Prerequisites:** Chapters 009, 013, and 047.  
**Core idea:** Angular Router maps URL paths to views. Configure routes, provide the router, and place a `RouterOutlet` where the active route component should render.

## Define route records

```ts
import { Routes } from '@angular/router';

export const routes: Routes = [
  { path: '', component: HomePageComponent },
  { path: 'about', component: AboutPageComponent },
  { path: 'products', component: ProductListPageComponent },
];
```

Each route associates a path with a component or loading strategy. The empty path represents the base URL. Keep route order in mind when adding parameterized and wildcard routes.

## Provide the router and render an outlet

```ts
bootstrapApplication(AppComponent, {
  providers: [provideRouter(routes)],
});
```

The root template needs an outlet:

```html
<app-site-header />
<main>
  <router-outlet />
</main>
```

Import `RouterOutlet` into a standalone component's imports. The matched page renders at the outlet location; the header remains around it.

## Route matching

Angular checks routes according to their configured order. Put specific routes before broad parameter routes and put a wildcard last:

```ts
export const routes: Routes = [
  { path: 'products/new', component: NewProductPageComponent },
  { path: 'products/:id', component: ProductDetailPageComponent },
  { path: '**', component: NotFoundPageComponent },
];
```

The `pathMatch` option controls how a route's path is matched. Empty-path redirects commonly use `pathMatch: 'full'` to avoid matching every URL prefix.

## Redirects and wildcard routes

```ts
{ path: 'start', redirectTo: '', pathMatch: 'full' },
{ path: '**', component: NotFoundPageComponent },
```

A wildcard route catches unmatched paths. Keep it after the routes it should not intercept. A redirect should be deliberate and should not create a loop.

## Lazy-load a route component

```ts
{
  path: 'settings',
  loadComponent: () => import('./settings-page.component')
    .then(module => module.SettingsPageComponent),
}
```

Lazy loading lets the router load a component only when its route is visited. This can reduce the initial application bundle for larger features.

## Route titles and metadata

Route definitions can include static title and data values:

```ts
{
  path: 'about',
  component: AboutPageComponent,
  title: 'About the application',
  data: { section: 'company' },
}
```

Dynamic titles and route data handling are expanded in later routing chapters.

## Common beginner mistakes

- Forgetting `provideRouter(routes)` during application bootstrap.
- Forgetting to render `RouterOutlet` or import it in a standalone component.
- Placing `**` before real routes.
- Using a broad parameter route before a more specific static route.
- Creating redirect loops.
- Assuming a route's component is rendered without an outlet.

## Quick questions with answers

1. **What does a route define?** How a URL path maps to a component, redirect, or loading strategy.
2. **Where does the active route view render?** At a `RouterOutlet`.
3. **Where should the wildcard route go?** After routes it should not intercept.
4. **What does `loadComponent` do?** Lazily imports a component for a route.
5. **What should an empty-path redirect commonly use?** `pathMatch: 'full'` when it should match only the exact base path.

## Exercises with solutions

### Exercise 1: Fix the not-found route

The wildcard route appears first and every URL shows Not Found. What is wrong?

**Solution:** Move `{ path: '**', ... }` to the end so specific routes are checked first.

### Exercise 2: Add an outlet

Routes are configured but content never appears. What should the root shell contain?

**Solution:** A `<router-outlet />` with `RouterOutlet` imported in the standalone component.

### Exercise 3: Lazy route

An admin page is rarely visited. Which route property can lazy-load its component?

**Solution:** `loadComponent` with a dynamic import.

## Coding challenge: Basic application routes

Configure home, help, product detail, and not-found routes with a router outlet.

**Solution:**

```ts
export const routes: Routes = [
  { path: '', component: HomePageComponent, pathMatch: 'full' },
  { path: 'help', component: HelpPageComponent },
  { path: 'products/:id', component: ProductDetailPageComponent },
  { path: '**', component: NotFoundPageComponent },
];
```

```ts
bootstrapApplication(AppComponent, {
  providers: [provideRouter(routes)],
});
```

```ts
@Component({
  selector: 'app-root',
  standalone: true,
  imports: [RouterOutlet],
  template: '<app-header /><router-outlet />',
})
export class AppComponent {}
```

Specific routes appear before the wildcard, and routed page content has a place to render.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
