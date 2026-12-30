# Chapter 065 - Protect Routes with Functional Guards

| [Course home](../README.md) | Previous: [Chapter 064 - Build Nested Routes and Router Outlets](./chapter-064-build-nested-routes-and-router-outlets.md) | Next: [Chapter 066 - Load Route Data with Resolvers](./chapter-066-load-route-data-with-resolvers.md) |

**Section:** Routing and navigation  
**Prerequisites:** Chapters 047, 061, and 063.  
**Core idea:** A route guard lets the router ask whether navigation may proceed, should be redirected, or should be canceled. Guards improve client navigation, but they are not a security boundary; the server must enforce authorization too.

## Functional `CanActivate` guard

```ts
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';

export const signedInGuard: CanActivateFn = () => {
  const session = inject(SessionService);
  const router = inject(Router);

  return session.isSignedIn() || router.createUrlTree(['/login']);
};
```

The guard can return a boolean, a `UrlTree`, or an asynchronous value of those types. Returning a URL tree asks the router to redirect. Prefer returning the tree rather than navigating imperatively inside the guard.

## Protect a route

```ts
{
  path: 'account',
  canActivate: [signedInGuard],
  loadComponent: () => import('./account-page').then(m => m.AccountPage),
}
```

Guards run when the router evaluates navigation. The route configuration remains the central place to see which pages have access checks.

## Authorization based on roles

```ts
export const roleGuard: CanActivateFn = route => {
  const access = inject(AccessService);
  const router = inject(Router);
  const required = route.data['role'] as string | undefined;

  return !required || access.hasRole(required)
    ? true
    : router.createUrlTree(['/forbidden']);
};
```

Route configuration:

```ts
{
  path: 'admin',
  component: AdminPageComponent,
  canActivate: [roleGuard],
  data: { role: 'admin' },
}
```

Validate the role value and treat client checks as a user-experience feature only. The server must independently check every protected operation.

## Async guards

A guard can wait for an Observable or Promise, for example while loading session state:

```ts
export const readyGuard: CanActivateFn = () =>
  inject(SessionService).ready$.pipe(take(1));
```

Ensure the returned stream emits and completes appropriately. A guard that never resolves can leave navigation waiting indefinitely.

## Other guard types

- `CanActivate`: allow entry to a route.
- `CanActivateChild`: protect child routes under a parent.
- `CanDeactivate`: ask whether the user may leave, often for unsaved form changes.
- `CanMatch`: control whether a route configuration is considered for matching, often for feature selection or lazy loading.

Choose based on the navigation decision being made. A `CanDeactivate` guard is not a substitute for saving drafts safely.

## Return a redirect tree

```ts
return router.createUrlTree(['/login'], {
  queryParams: { returnUrl: state.url },
});
```

If you accept a return URL, validate it before redirecting after login. Only allow safe in-app destinations to prevent open redirects.

## Common beginner mistakes

- Treating a route guard as server-side security.
- Calling `router.navigate()` inside a guard instead of returning a URL tree.
- Returning an Observable that never emits or completes.
- Trusting role values from an unverified client-only source.
- Accepting an arbitrary external return URL from a query parameter.
- Duplicating guards inconsistently across routes that share the same policy.

## Quick questions with answers

1. **What can a guard return?** A boolean, redirect `UrlTree`, or asynchronous result of those.
2. **What does returning a `UrlTree` do?** Redirects navigation through the router.
3. **Can a client guard secure an API endpoint?** No. The server must enforce access checks.
4. **Which guard protects leaving a route?** `CanDeactivate`.
5. **Why must an async guard resolve?** The router waits for its decision before completing navigation.

## Exercises with solutions

### Exercise 1: Redirect if signed out

Should the guard return `false` or a login URL tree when signed-out users should go to login?

**Solution:** Return `router.createUrlTree(['/login'])` so navigation redirects to the login page.

### Exercise 2: Unsaved form

Which guard can ask whether a user may leave a dirty editor?

**Solution:** `CanDeactivate`, implemented with a functional guard and a route component contract or suitable form state service.

### Exercise 3: Security boundary

The admin button is hidden and the route has a guard. Is the admin API protected?

**Solution:** Not necessarily. The API server must authorize each request regardless of what the browser displays.

## Coding challenge: Unsaved changes guard

Create a functional guard that asks a component whether it can be deactivated.

**Solution:**

```ts
interface CanLeavePage {
  canLeave(): boolean;
}

export const unsavedChangesGuard: CanDeactivateFn<CanLeavePage> = component => {
  return component.canLeave();
};
```

```ts
{
  path: 'editor',
  component: EditorPageComponent,
  canDeactivate: [unsavedChangesGuard],
}
```

```ts
export class EditorPageComponent implements CanLeavePage {
  dirty = false;

  canLeave(): boolean {
    return !this.dirty || window.confirm('Discard unsaved changes?');
  }
}
```

For server rendering and accessible user experience, replace `window.confirm` with an application dialog service that is safe for the app's runtime and returns the user's decision asynchronously.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
