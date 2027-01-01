# Chapter 095 - Reduce Initial Bundle Cost with Lazy Loading and Deferrable Views

| [Course home](../README.md) | Previous: [Chapter 094 - Profile Angular Applications and Find Performance Bottlenecks](./chapter-094-profile-angular-applications-and-find-performance-bottlenecks.md) | Next: [Chapter 096 - Cache Data and Improve Runtime Performance](./chapter-096-cache-data-and-improve-runtime-performance.md) |

**Section:** Accessibility, performance, and quality  
**Prerequisites:** Chapters 023, 067, and 094.  
**Core idea:** Lazy routes defer whole feature areas until navigation. Deferrable views use `@defer` to defer components, directives, and pipes within a template. Both can reduce initial JavaScript when the deferred code is not needed immediately.

## Lazy-load routes

```ts
{
  path: 'reports',
  loadComponent: () => import('./reports-page').then(m => m.ReportsPageComponent),
}
```

Use lazy routes for distinct feature areas. A user who never opens Reports does not need to download its route component code during the initial page load.

## Defer a heavy section in a page

```html
@defer {
  <app-interactive-chart [data]="chartData()" />
} @placeholder {
  <div class="chart-placeholder" aria-label="Chart loading area"></div>
} @loading (minimum 200ms) {
  <p role="status">Loading chart...</p>
} @error {
  <p role="alert">Chart could not be loaded.</p>
}
```

The default trigger is browser idle. Explicit triggers include `idle`, `viewport`, `interaction`, `hover`, `immediate`, `timer`, and a `when` condition. Multiple triggers can be combined with semicolons and act as alternatives.

## Choose a trigger

```html
@defer (on viewport) { <app-recommendations /> } @placeholder { <div class="recommendations-space"></div> }
```

Use viewport for content below the fold, interaction for user-requested content, and a condition when the app state controls readiness. Avoid delaying primary navigation or important above-the-fold content without measuring the user impact.

## Prefetch before display

Prefetching can download a deferred chunk before its display trigger fires:

```html
@defer (on interaction; prefetch on idle) {
  <app-help-panel />
} @placeholder {
  <button type="button">Open help</button>
}
```

The user sees the section only after the interaction, while idle time can be used to fetch its code. Prefetch still consumes bandwidth, so use it selectively.

## What can actually be deferred?

Dependencies directly used in a defer block generally need to be standalone and must not also be referenced eagerly outside the block in the same file. If a component is referenced in a `ViewChild` query or elsewhere in the template, it may be included eagerly. Check the build output to confirm the split happened.

Use direct imports from a component file when a barrel file unexpectedly keeps unrelated exports in the same eager chunk.

## Keep placeholders accessible and stable

Reserve enough space to reduce layout shift. Give loading states useful text, and ensure controls are keyboard accessible. Screen readers may not announce content replacement automatically; add an appropriate live region only when the update needs announcement.

## Measure the result

Compare initial and deferred bundle sizes, route loading, network requests, and Core Web Vitals. Development HMR may load defer chunks eagerly, so verify behavior in a production-like build.

## Common beginner mistakes

- Deferring content visible immediately and causing layout shift.
- Assuming `@defer` always creates a separate chunk even when dependencies are also referenced eagerly.
- Using interaction triggers without a focusable placeholder or target.
- Prefetching every chunk and increasing mobile data usage.
- Ignoring loading and error states.
- Optimizing bundle size without measuring route performance.

## Quick questions with answers

1. **What does lazy route loading defer?** A whole route component or route tree until navigation.
2. **What does `@defer` defer?** Eligible dependencies used within a template block.
3. **Name two `@defer` triggers.** `viewport` and `interaction`, among others.
4. **Why reserve placeholder space?** To reduce layout shifts when content loads.
5. **Why check production output?** Dev HMR can eagerly fetch deferred chunks and distort behavior.

## Exercises with solutions

### Exercise 1: Rare reporting feature

Should a large reports feature be split by route or an in-page `@defer` block?

**Solution:** Use a lazy route when it is a distinct navigable feature. Use `@defer` for heavy sections inside a route. Both can be combined if measurement supports it.

### Exercise 2: Eager dependency

A chart component appears inside `@defer`, but also in an eager `@if` block in the same template. What may happen?

**Solution:** The component may be included in the eager bundle because it is referenced outside the defer block.

### Exercise 3: Prefetch decision

A help panel is often opened shortly after the page loads. What can prefetch code at idle while still displaying only after a click?

**Solution:** `@defer (on interaction; prefetch on idle)` with an accessible placeholder.

## Coding challenge: Defer a below-the-fold map

Defer an interactive map until it approaches the viewport, reserve space, and show loading and error feedback.

**Solution:**

```html
@defer (on viewport) {
  <app-store-map [locations]="locations()" />
} @placeholder {
  <div class="map-placeholder" aria-label="Store map area"></div>
} @loading {
  <p role="status">Loading map...</p>
} @error {
  <p role="alert">Map unavailable. Use the location list below.</p>
}
```

```css
.map-placeholder,
app-store-map {
  display: block;
  min-height: 24rem;
}
```

Provide an equivalent location list so the map is not the only way to access location information.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
