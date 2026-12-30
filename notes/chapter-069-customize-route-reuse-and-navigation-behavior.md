# Chapter 069 - Customize Route Reuse and Navigation Behavior

| [Course home](../README.md) | Previous: [Chapter 068 - Configure Redirects, Wildcards, Titles, and Navigation Errors](./chapter-068-configure-redirects-wildcards-titles-and-navigation-errors.md) | Next: [Chapter 070 - Test Angular Routing and Navigation](./chapter-070-test-angular-routing-and-navigation.md) |

**Section:** Routing and navigation  
**Prerequisites:** Chapters 061 through 068.  
**Core idea:** Angular Router exposes navigation options and route reuse behavior. Most applications should use the defaults; customize them only when there is a concrete user need and test the effect on state, browser history, and component lifetimes.

## Navigation extras

Programmatic navigation accepts extras that adjust the URL or history behavior:

```ts
this.router.navigate(['/search'], {
  queryParams: { term: this.query() },
  replaceUrl: true,
});
```

`replaceUrl` replaces the current history entry. Use it when a transient intermediate URL should not be revisited with Back. Do not use it for every navigation because users expect Back to return to prior pages.

## Query parameter handling

```ts
this.router.navigate([], {
  relativeTo: this.route,
  queryParams: { page: 3 },
  queryParamsHandling: 'merge',
});
```

Merge only when retaining existing filters is desired. `preserve` retains the current query parameters without applying new ones. The default behavior replaces them. Choose deliberately and test the resulting URL.

## Same URL navigation

By default, navigating to the current URL may be ignored. Router configuration can request that same-URL navigation be processed again, and route reuse/re-run options can control which guards and resolvers execute. This is not a substitute for a clear refresh or reload operation.

If a user action should refresh data, it is often clearer to call a data service method or update a route parameter than to force a full navigation cycle.

## Route reuse strategy

Angular normally reuses a route component when the route configuration is the same and only parameters change. This can preserve component state, but the component must react to changed parameters rather than reading only a one-time snapshot.

Custom `RouteReuseStrategy` implementations can detach and store routed component trees. This is advanced behavior. A custom strategy must manage memory, subscriptions, stale data, and restoration correctly. Prefer simple state services or route-driven reloads unless measurements show a need to cache whole component trees.

## Scroll behavior

Router scrolling options can restore scroll positions or scroll to anchors. Configure these at the router level when consistent navigation behavior is required:

```ts
provideRouter(routes, withInMemoryScrolling({
  scrollPositionRestoration: 'enabled',
  anchorScrolling: 'enabled',
}));
```

Verify behavior with nested outlets, sticky headers, and browser history. A fragment can identify a section, but the target must exist when scrolling occurs.

## Navigation state

Transient, non-shareable state can be passed through navigation extras `state`, but it should not replace route parameters for information that needs a durable or shareable URL. Navigation state is not a security mechanism and may not persist after reload.

## Common beginner mistakes

- Setting `replaceUrl` everywhere and breaking expected back navigation.
- Merging query parameters without realizing stale filters remain.
- Using custom route reuse to avoid designing state ownership.
- Expecting a reused component to rerun `ngOnInit` when route parameters change.
- Passing important shareable state only through transient navigation state.
- Enabling scroll restoration without testing anchors and nested layouts.

## Quick questions with answers

1. **What does `replaceUrl` do?** Replaces the current browser history entry.
2. **What should be used for durable, shareable filter state?** Route parameters or query parameters.
3. **Can a route component be reused when a parameter changes?** Yes, depending on route configuration and reuse behavior.
4. **Should custom route reuse be the default?** No. It adds lifecycle and memory complexity.
5. **What router option can restore scroll positions?** In-memory scrolling configuration with scroll restoration enabled.

## Exercises with solutions

### Exercise 1: Preserve back navigation

A normal link from home to help should usually replace the current history entry. True or false?

**Solution:** False. Normal navigation should usually add a history entry so Back returns to the previous page.

### Exercise 2: Stale snapshot

The route component remains active while `id` changes. Why does `ngOnInit` not update the loaded record?

**Solution:** `ngOnInit` runs once for that component instance. Observe parameter changes or use bound route inputs and react to their updates.

### Exercise 3: Merge query values

When should `queryParamsHandling: 'merge'` be used?

**Solution:** When current query parameters, such as existing filters, should remain while adding or changing another parameter.

## Coding challenge: Paginated search navigation

Update only the page query parameter relative to the current route, keep the current search term, and preserve normal browser history.

**Solution:**

```ts
goToPage(page: number): void {
  this.router.navigate([], {
    relativeTo: this.route,
    queryParams: { page },
    queryParamsHandling: 'merge',
  });
}
```

Validate `page` before calling this method. The current search query remains shareable in the URL, and normal history behavior remains intact because `replaceUrl` is not set.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
