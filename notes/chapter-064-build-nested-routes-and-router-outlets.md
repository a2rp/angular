# Chapter 064 - Build Nested Routes and Router Outlets

| [Course home](../README.md) | Previous: [Chapter 063 - Read Route Parameters, Query Parameters, and Route Data](./chapter-063-read-route-parameters-query-parameters-and-route-data.md) | Next: [Chapter 065 - Protect Routes with Functional Guards](./chapter-065-protect-routes-with-functional-guards.md) |

**Section:** Routing and navigation  
**Prerequisites:** Chapters 061 through 063.  
**Core idea:** Nested routes represent a hierarchy of views. A parent route renders its own component, and a child route renders into a `RouterOutlet` inside that parent.

## Route hierarchy

A user profile may have overview and activity sections:

```ts
export const routes: Routes = [{
  path: 'profile/:id',
  component: ProfileShellComponent,
  children: [
    { path: '', component: ProfileOverviewComponent, pathMatch: 'full' },
    { path: 'activity', component: ProfileActivityComponent },
  ],
}];
```

The parent route provides a layout that remains while the child view changes. Child routes are relative to the parent path.

## Add a child outlet

The shell component template must include an outlet for the child:

```ts
@Component({
  selector: 'app-profile-shell',
  standalone: true,
  imports: [RouterOutlet, RouterLink],
  template: `
    <h1>Profile</h1>
    <nav aria-label="Profile">
      <a routerLink=".">Overview</a>
      <a routerLink="activity">Activity</a>
    </nav>
    <router-outlet />
  `,
})
export class ProfileShellComponent {}
```

There is still a root outlet in the app shell. Each nested route level needs an outlet at the location where its child should appear.

## Relative and absolute links

An absolute link starts at the application root:

```html
<a [routerLink]="['/profile', profileId, 'activity']">Activity</a>
```

A relative link resolves from the current activated route:

```html
<a routerLink="activity">Activity</a>
```

Relative navigation is concise inside a feature shell. Absolute navigation is explicit and can be easier to understand from a shared navigation component. Choose based on location and intended behavior.

## Default child and redirects

An empty child path can select a default page. If redirecting, use a full path match to avoid the empty path matching every descendant:

```ts
{ path: '', redirectTo: 'overview', pathMatch: 'full' }
```

Avoid configuring both an empty component route and a redirect route for the same exact path unless route precedence is deliberate.

## Named outlets

Angular supports named outlets for advanced layouts with multiple independently routed regions. A named outlet needs a matching `name` attribute and route configuration. Use named outlets only when the user experience truly needs parallel routed views; for ordinary dialogs or tabs, component state may be simpler.

```html
<router-outlet name="sidebar" />
```

## Nested lazy routes

Feature route arrays can be lazy loaded under a parent path. This keeps route definitions close to feature code:

```ts
{
  path: 'profile/:id',
  loadComponent: () => import('./profile-shell').then(m => m.ProfileShellComponent),
  children: [
    { path: '', loadComponent: () => import('./overview').then(m => m.OverviewComponent) },
    { path: 'activity', loadComponent: () => import('./activity').then(m => m.ActivityComponent) },
  ],
}
```

## Common beginner mistakes

- Forgetting the child `RouterOutlet` in the parent shell.
- Defining a child path with a leading slash.
- Confusing parent route parameters and child route parameters.
- Using a relative link from the wrong activated route context.
- Creating an empty-path redirect without `pathMatch: 'full'`.
- Using named outlets for simple UI state that does not need URL routing.

## Quick questions with answers

1. **Where does a child route render?** In a `RouterOutlet` inside the parent route component.
2. **Should a child route path begin with `/`?** No. Child paths are relative segments.
3. **What does a parent shell provide?** Shared layout and navigation around its active child view.
4. **What does `pathMatch: 'full'` protect in an empty redirect?** It restricts the match to the exact empty path.
5. **When are named outlets useful?** For deliberately parallel routed regions, not ordinary simple conditional UI.

## Exercises with solutions

### Exercise 1: Add an activity child

The parent is `team/:teamId`. Add a child route at `/team/:teamId/members`.

**Solution:** Inside the parent's `children`, add `{ path: 'members', component: MembersComponent }`.

### Exercise 2: Child not visible

The URL matches a child route but only the parent shell appears. What should you inspect?

**Solution:** Confirm the parent component template includes `RouterOutlet` and imports it.

### Exercise 3: Default route redirect

A parent should redirect its empty child path to `overview`. What route config should be used?

**Solution:** `{ path: '', redirectTo: 'overview', pathMatch: 'full' }`.

## Coding challenge: Account area routes

Create an account shell route with overview and security children, plus links in the shell.

**Solution:**

```ts
export const routes: Routes = [{
  path: 'account',
  component: AccountShellComponent,
  children: [
    { path: '', component: AccountOverviewComponent, pathMatch: 'full' },
    { path: 'security', component: AccountSecurityComponent },
  ],
}];
```

```html
<nav aria-label="Account settings">
  <a routerLink=".">Overview</a>
  <a routerLink="security">Security</a>
</nav>
<router-outlet />
```

The shell and its navigation remain visible while Angular swaps the child view in the nested outlet.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
