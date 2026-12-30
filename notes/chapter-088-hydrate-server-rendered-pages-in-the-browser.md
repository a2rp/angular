# Chapter 088 - Hydrate Server-Rendered Pages in the Browser

| [Course home](../README.md) | Previous: [Chapter 087 - Build Components That Run Safely During Server Rendering](./chapter-087-build-components-that-run-safely-during-server-rendering.md) | Next: [Chapter 089 - Use Incremental Hydration and Event Replay](./chapter-089-use-incremental-hydration-and-event-replay.md) |

**Section:** Rendering, hydration, and SEO  
**Prerequisites:** Chapters 086 and 087.  
**Core idea:** Hydration reuses HTML rendered on the server and attaches Angular behavior in the browser. It can make server-rendered pages interactive without discarding and rebuilding the existing DOM.

## SSR first, then hydrate

Hydration requires server-rendered HTML. A typical standalone app configures client hydration in its application providers:

```ts
bootstrapApplication(AppComponent, {
  providers: [provideClientHydration()],
});
```

Use the Angular CLI's SSR setup for the project version, because it wires server and browser configuration. The server and browser must use compatible route and provider setup.

## What happens during hydration?

1. The server renders the route and sends HTML.
2. The browser displays the HTML while downloading application code.
3. Angular starts in the browser and matches the rendered DOM to its templates.
4. Angular attaches listeners and reuses the DOM where it can.

The user can often see useful content before the JavaScript bundle finishes loading, then the page becomes interactive.

## Keep server and browser DOM consistent

Hydration expects server output and the initial browser render to have compatible structure. Common causes of mismatch include:

- Random values or current-time output generated independently in each environment.
- Browser-only conditions that change template structure.
- Direct DOM mutation before Angular hydrates.
- Invalid or browser-corrected HTML nesting.
- Different data used for the server and browser's initial render.

Use deterministic values, valid semantic markup, and Angular bindings. Do not use `innerHTML` or third-party DOM libraries to rewrite Angular-owned markup before hydration.

## Reuse server data

If both server and browser fetch the same data during initial rendering, the app may do duplicate work. Angular's HTTP transfer cache can reuse eligible server responses during hydration. Configure it according to the app's privacy and cache needs, and avoid transferring sensitive responses into public HTML.

## Hydration diagnostics

Angular reports hydration mismatches in development. Treat them as clues about inconsistent rendering or DOM mutation. Fix the root cause rather than suppressing diagnostics or disabling hydration broadly.

## Direct DOM access

Some integrations must read or write the DOM. Delay those operations until after rendering and make them idempotent. If a library must own a region, isolate that region and ensure it does not mutate DOM Angular expects to hydrate.

## Common beginner mistakes

- Enabling hydration without enabling SSR or prerendering.
- Rendering time-dependent values differently on server and browser.
- Mutating DOM before hydration starts.
- Ignoring invalid HTML that the browser silently rearranges.
- Transferring private API responses into publicly cacheable HTML.
- Hiding all hydration warnings instead of fixing mismatches.

## Quick questions with answers

1. **What does hydration do?** Attaches Angular behavior to existing server-rendered HTML.
2. **What must be true about initial rendering?** The server and browser output should have compatible structure and data.
3. **Why avoid direct DOM mutation before hydration?** It can make the DOM differ from Angular's expected template structure.
4. **What can reduce duplicate initial HTTP requests?** Appropriate HTTP transfer caching.
5. **Should private response data be included in public cached HTML?** No.

## Exercises with solutions

### Exercise 1: Random value mismatch

A template renders `Math.random()` separately on server and browser. Why can hydration fail?

**Solution:** The initial text differs between server and client, so Angular cannot match the DOM as expected. Generate a stable value and transfer or deterministically recreate it.

### Exercise 2: DOM library mutation

A carousel library rearranges Angular-rendered child elements before hydration. What is the risk?

**Solution:** The DOM structure no longer matches the template, causing hydration mismatch or replacement. Initialize it after render in an isolated region.

### Exercise 3: Duplicate request

The server and browser both fetch public category data during initial rendering. What feature may help reuse the response?

**Solution:** Angular HTTP transfer caching, configured with suitable privacy and cache rules.

## Coding challenge: Hydration-ready deterministic greeting

Create a server-renderable greeting based on stable input data and configure hydration.

**Solution:**

```ts
@Component({
  selector: 'app-greeting',
  standalone: true,
  template: '<h1>Welcome, {{ name() }}</h1>',
})
export class GreetingComponent {
  name = input.required<string>();
}
```

```ts
bootstrapApplication(AppComponent, {
  providers: [provideClientHydration()],
});
```

Supply the same name to the server render and initial browser render. Avoid computing random or environment-specific text inside the template.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
