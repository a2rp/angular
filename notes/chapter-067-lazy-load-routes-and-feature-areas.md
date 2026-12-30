# Chapter 067 - Lazy-Load Routes and Feature Areas

| [Course home](../README.md) | Previous: [Chapter 066 - Load Route Data with Resolvers](./chapter-066-load-route-data-with-resolvers.md) | Next: [Chapter 068 - Configure Redirects, Wildcards, Titles, and Navigation Errors](./chapter-068-configure-redirects-wildcards-titles-and-navigation-errors.md) |

**Section:** Routing and navigation  
**Prerequisites:** Chapters 060 and 061.  
**Core idea:** Lazy loading lets the router load feature code when a user visits its route instead of including every feature in the initial application bundle. It can improve startup cost when used at sensible feature boundaries.

## Lazy-load a standalone component

```ts
{
  path: 'reports',
  loadComponent: () => import('./features/reports/reports-page')
    .then(module => module.ReportsPageComponent),
}
```

The dynamic import returns a Promise. Angular loads the component when the route is needed. Use the CLI-generated file path and exported class name from your project.

## Lazy-load a route tree

```ts
{
  path: 'admin',
  loadChildren: () => import('./features/admin/admin.routes')
    .then(module => module.ADMIN_ROUTES),
}
```

Feature file:

```ts
export const ADMIN_ROUTES: Routes = [
  { path: '', component: AdminHomeComponent },
  { path: 'users', component: AdminUsersComponent },
];
```

The child route paths are relative to `/admin`. Grouping routes with their feature keeps the application's main route table readable.

## Eager versus lazy loading

Eagerly loaded components are available in the initial bundle. Lazy routes split code into chunks requested later. Lazy loading is helpful for large, infrequently visited features, but too many tiny chunks can create extra network requests and complexity.

Use build analysis and real performance measurements. Do not lazy-load every component mechanically.

## Preloading

Preloading can fetch lazy route chunks after the initial app is usable. Angular supports preloading strategies, including preloading all eligible routes. Use it when the tradeoff makes sense for bandwidth and navigation latency.

```ts
provideRouter(routes, withPreloading(PreloadAllModules))
```

Evaluate the effect on mobile data and bundle transfer. Preloading improves future navigation at the cost of background download.

## Lazy loading and guards

Guards can influence whether a route matches or activates, but downloading a client-side chunk is not a security boundary. Do not place secrets in lazy code. Protect APIs on the server.

## Loading feedback

A lazy chunk may take time to download. Provide a responsive loading experience where appropriate and handle chunk-load failures with a clear recovery path, such as retrying the navigation or refreshing safely.

## Common beginner mistakes

- Using the wrong export name in a dynamic import.
- Defining child paths with leading slashes.
- Splitting tiny components into chunks without measuring overhead.
- Assuming lazy code is private or inaccessible.
- Enabling aggressive preloading without considering data usage.
- Forgetting that deployment must publish all generated chunks consistently.

## Quick questions with answers

1. **What does `loadComponent` lazy-load?** A standalone route component.
2. **What does `loadChildren` commonly load?** A route configuration for a feature area.
3. **What is a benefit of lazy loading?** It can reduce the code downloaded for initial startup.
4. **What is a cost of too many chunks?** Extra requests and increased loading complexity.
5. **Does lazy loading secure admin code?** No. Browser-delivered code is not a security boundary.

## Exercises with solutions

### Exercise 1: Rare admin area

An admin section is large and rarely visited. Which route option can load its route tree on demand?

**Solution:** Use `loadChildren` with a dynamic import of the admin route configuration.

### Exercise 2: Every component lazy?

Should a tiny footer component used on every page always be lazy-loaded?

**Solution:** No. It is small and commonly used. Measure bundle and navigation behavior before adding a separate chunk.

### Exercise 3: Missing deployed chunk

A deployment publishes the entry bundle but omits a lazy chunk. What may happen?

**Solution:** Navigating to that feature can fail with a chunk load error. Deploy the complete build output atomically and provide an appropriate recovery experience.

## Coding challenge: Lazy-load a learning feature

Configure `/courses` to lazy-load its route array with a list route and a detail route.

**Solution:**

```ts
export const appRoutes: Routes = [{
  path: 'courses',
  loadChildren: () => import('./features/courses/courses.routes')
    .then(module => module.COURSE_ROUTES),
}];
```

```ts
export const COURSE_ROUTES: Routes = [
  { path: '', component: CourseListPageComponent },
  { path: ':id', component: CourseDetailPageComponent },
];
```

The list and detail routes are resolved under `/courses`, and the feature route definition stays beside its feature code.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
