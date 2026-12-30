# Chapter 090 - Configure Server Routes and Transfer Data Safely

| [Course home](../README.md) | Previous: [Chapter 089 - Use Incremental Hydration and Event Replay](./chapter-089-use-incremental-hydration-and-event-replay.md) | Next: [Chapter 091 - Improve Search Previews with Titles, Metadata, and SEO](./chapter-091-improve-search-previews-with-titles-metadata-and-seo.md) |

**Section:** Rendering, hydration, and SEO  
**Prerequisites:** Chapters 086 through 089 and basic HTTP caching.  
**Core idea:** Server routes decide how each URL renders. Server-side data transfer and caching can avoid duplicate work, but request-specific information must never leak between users or into public HTML.

## Configure server route modes

Angular server route configuration assigns a render mode per path:

```ts
import { RenderMode, ServerRoute } from '@angular/ssr';

export const serverRoutes: ServerRoute[] = [
  { path: 'about', renderMode: RenderMode.Prerender },
  { path: 'account', renderMode: RenderMode.Server },
  { path: 'editor', renderMode: RenderMode.Client },
  { path: '**', renderMode: RenderMode.Server },
];
```

Register server routes through the SSR setup created for the app. Keep public static, request-specific, and browser-only routes separate when their needs differ.

## Prerender parameterized routes

For a route such as `articles/:slug`, build-time prerendering needs the set of paths to generate. Use the supported prerender parameter function to return the slugs available at build time. If a path is not generated, configure an appropriate fallback: server render, client render, or no fallback.

Do not prerender user-specific pages or content that must be private per request.

## Route response headers and status

Server routes can configure response headers and status codes where supported. Use correct cache controls for each content type. Personalized HTML should be private or non-cacheable in shared caches unless the cache key safely accounts for identity.

## HTTP transfer cache

During SSR and hydration, Angular can transfer eligible HTTP responses so the browser can reuse server-fetched data instead of immediately repeating the request. Configure transfer cache options deliberately:

- Exclude sensitive or user-specific endpoints when required.
- Ensure public caching cannot expose private responses.
- Limit transferred response size and data fields.
- Verify the client and server use compatible request URLs.

Transfer cache is an optimization, not a durable application cache. Define when fresh data should be fetched after hydration.

## Avoid cross-request state leaks

Server processes may serve many users. Never store request-specific identity or response data in mutable module-level variables or singleton state shared across requests. Use the framework's request-scoped APIs and verify provider lifetimes for the server runtime.

## Secure server-side outbound requests

If SSR fetches external data based on route parameters, validate the destination and input to avoid server-side request forgery. Do not accept an arbitrary URL from a query parameter and fetch it on the server. Use allowlisted service hosts and encode validated resource identifiers.

## Common beginner mistakes

- Prerendering personalized data into static public output.
- Caching SSR HTML for all users under the same URL.
- Including private API responses in transfer state.
- Keeping user identity in a mutable server singleton.
- Fetching arbitrary user-provided URLs during SSR.
- Assuming transfer cache replaces refresh and invalidation behavior.

## Quick questions with answers

1. **What does a server route's render mode control?** Whether that path uses client rendering, per-request server rendering, or build-time prerendering.
2. **What is transfer cache for?** Reusing eligible server-fetched HTTP responses during client hydration.
3. **Why exclude sensitive responses from public transfer state?** They can become part of HTML or be reused in an unsafe context.
4. **What is dangerous about user-controlled SSR fetch URLs?** They can cause the server to access internal or unintended destinations.
5. **Can a mutable server singleton safely hold the current user's data?** No, it may be shared across requests.

## Exercises with solutions

### Exercise 1: Public article pages

An article has a known slug list at build time and is public. Which rendering mode is suitable?

**Solution:** Prerendering, with a rebuild or publishing process when content changes.

### Exercise 2: Private account HTML

SSR returns private account details. What cache rule is required?

**Solution:** Ensure shared caches do not serve the response to another user. Use private/no-store behavior or a correctly partitioned cache strategy approved for the application.

### Exercise 3: SSR fetch target

A query parameter supplies `url=https://...`, and the server fetches it directly. What is the risk?

**Solution:** Server-side request forgery. Use a fixed allowlist of destinations and accept validated resource identifiers instead of arbitrary URLs.

## Coding challenge: Decide route and cache policy

Assign rendering to a public feature page, private invoices page, and interactive code editor. State the data-transfer rule for invoices.

**Solution:**

```ts
export const serverRoutes: ServerRoute[] = [
  { path: 'features', renderMode: RenderMode.Prerender },
  { path: 'invoices', renderMode: RenderMode.Server },
  { path: 'playground', renderMode: RenderMode.Client },
];
```

The public features page can be generated at build time. The invoices route may render per request only after server authentication and authorization, with private caching and sensitive invoice responses excluded from public transfer caching. The editor can use CSR if it depends on browser-only APIs.

## References

- [Angular documentation](https://angular.dev/overview); [Angular routing](https://angular.dev/guide/routing)
