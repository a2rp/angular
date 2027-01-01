# Chapter 086 - Choose Client, Server, and Static Rendering Strategies

| [Course home](../README.md) | Previous: [Chapter 085 - Handle Authentication, Authorization, and CSRF Safely](./chapter-085-handle-authentication-authorization-and-csrf-safely.md) | Next: [Chapter 087 - Build Components That Run Safely During Server Rendering](./chapter-087-build-components-that-run-safely-during-server-rendering.md) |

**Section:** Rendering, hydration, and SEO  
**Prerequisites:** Chapters 061, 067, and basic HTTP concepts.  
**Core idea:** Angular can render a route in the browser, on the server for each request, or ahead of time during a build. Hybrid rendering lets different routes use different modes based on their content, freshness, and runtime needs.

## Client-side rendering (CSR)

The browser downloads JavaScript and renders the application. CSR is a simple fit for highly interactive, authenticated areas where search indexing and first-paint content are less important.

Advantages:

- Static hosting is straightforward.
- Browser-only libraries are easier to use.
- No per-request Angular rendering server is required.

Tradeoffs include waiting for JavaScript to load and run before meaningful content appears, especially on slow devices or networks.

## Server-side rendering (SSR)

The server renders HTML for each request, and the browser later hydrates it to become interactive. SSR can deliver meaningful content sooner and can help crawlers receive rendered content. It also requires server execution, adds hosting cost, and means application code must tolerate a server environment.

Personalized pages may need SSR when request-specific information affects initial HTML. Never place one user's private data in a shared cache response.

## Static prerendering (SSG)

The build generates HTML for selected routes ahead of time. Static output can be served from a CDN and is a strong fit for public pages whose content changes on a known build or content publishing schedule.

Parameterized pages need a defined list of paths to prerender or a fallback strategy. A page requiring per-request private data should not be baked into a public static artifact.

## Hybrid route rendering

Angular supports route-level rendering choices in server route configuration. A public about page can be prerendered, a personalized profile can use SSR, and a highly interactive tool can use CSR.

Conceptual configuration:

```ts
export const serverRoutes: ServerRoute[] = [
  { path: 'about', renderMode: RenderMode.Prerender },
  { path: 'account', renderMode: RenderMode.Server },
  { path: 'editor', renderMode: RenderMode.Client },
  { path: '**', renderMode: RenderMode.Server },
];
```

The exact setup depends on the Angular version and deployment adapter. Use the CLI's server-rendering setup and follow the generated configuration structure.

## How to choose per route

Ask:

1. Is the content public and stable enough to generate at build time?
2. Must the first HTML depend on the current request or user?
3. Does the route rely on browser-only APIs or a client-only library?
4. What are the server cost, cache, and data privacy requirements?
5. Will the route benefit from search previews and meaningful initial HTML?

Use the simplest mode that meets product needs. Rendering modes can differ by route rather than forcing one strategy on the whole app.

## Hydration relationship

SSR and prerendered pages often hydrate in the browser: Angular attaches behavior to existing HTML instead of replacing it. Hydration is covered later. Rendering different server and client markup can cause mismatch warnings or visual flicker.

## Operational considerations

- SSR requires a compatible server runtime or rendering platform.
- Static output needs a host configured for route fallback behavior.
- CDN caching must vary correctly for request-dependent content.
- Build-time prerender paths must be regenerated when content changes.
- Monitor server rendering errors and response times.

## Common beginner mistakes

- Choosing SSR solely for SEO without checking the route content.
- Prerendering private or frequently changing user-specific data.
- Assuming CSR pages are always invisible to crawlers.
- Using browser globals in code that executes on the server.
- Caching personalized SSR HTML publicly.
- Forgetting deployment fallback rules for static routes.

## Quick questions with answers

1. **When does CSR render the page?** In the browser after application JavaScript runs.
2. **When does SSR render the page?** On the server for a request.
3. **When does SSG render the page?** At build time into static HTML output.
4. **What is hybrid rendering?** Choosing among rendering modes for different routes.
5. **What is a critical SSR cache concern?** Never serve one user's private HTML to another user through a shared cache.

## Exercises with solutions

### Exercise 1: Public documentation page

A mostly static public guide benefits from fast first display and search previews. Which mode is a strong candidate?

**Solution:** Prerendering, if content can be generated at build time and updated through the publishing process.

### Exercise 2: Personalized account page

Initial markup depends on request-specific user data. What must be considered when choosing SSR?

**Solution:** SSR is a candidate, but caching must be private or correctly varied, and the server must authenticate and authorize the request.

### Exercise 3: Browser-only editor SDK

A page depends on a library that requires browser APIs during initialization. What approach can avoid executing that code during server rendering?

**Solution:** Use a client-rendered route or defer browser-only initialization until after rendering in the browser, depending on the requirement.

## Coding challenge: Assign rendering modes

Choose modes for a public home page, a public changelog, and a private dashboard.

**Solution:**

```ts
export const serverRoutes: ServerRoute[] = [
  { path: '', renderMode: RenderMode.Prerender },
  { path: 'changelog', renderMode: RenderMode.Prerender },
  { path: 'dashboard', renderMode: RenderMode.Server },
];
```

The public pages are generated ahead of time. The dashboard can render per request if it needs user-specific HTML, with private caching and server authorization. A CSR dashboard is also valid if its product requirements favor static hosting and browser-side loading.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
