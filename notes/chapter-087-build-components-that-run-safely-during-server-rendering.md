# Chapter 087 - Build Components That Run Safely During Server Rendering

| [Course home](../README.md) | Previous: [Chapter 086 - Choose Client, Server, and Static Rendering Strategies](./chapter-086-choose-client-server-and-static-rendering-strategies.md) | Next: [Chapter 088 - Hydrate Server-Rendered Pages in the Browser](./chapter-088-hydrate-server-rendered-pages-in-the-browser.md) |

**Section:** Rendering, hydration, and SEO  
**Prerequisites:** Chapters 038, 083, and 086.  
**Core idea:** Server rendering executes Angular code outside a browser. Components must avoid assuming `window`, `document`, local storage, or browser-only libraries exist during rendering. Keep server and browser output consistent so hydration can attach cleanly.

## Code can run in more than one environment

With SSR, a component may run once on the server to produce HTML and again in the browser to hydrate it. Constructors and initialization code must not assume a DOM exists.

Risky:

```ts
constructor() {
  window.scrollTo(0, 0);
}
```

Safer browser-only initialization:

```ts
constructor() {
  afterNextRender(() => {
    // Browser DOM work after Angular has rendered the view.
    window.scrollTo(0, 0);
  });
}
```

Use `afterNextRender` for DOM work that should happen after rendering. Choose the appropriate render callback phase for reads and writes when the API supports phases, and avoid unnecessary layout reads that cause reflow.

## Inject browser capabilities behind an abstraction

For storage, clipboard, media queries, or analytics, create a service that represents the capability and provide a server-safe implementation. This keeps browser checks and fallback behavior out of every component.

```ts
export abstract class PreferenceStorage {
  abstract get(key: string): string | null;
  abstract set(key: string, value: string): void;
}
```

Provide a browser implementation only in a browser environment and a harmless server implementation where needed. Avoid directly reading `localStorage` while module files are evaluated.

## Avoid top-level browser globals

This is risky in code that the server imports:

```ts
const savedTheme = localStorage.getItem('theme');
```

Module top-level code can run before Angular can apply platform-specific behavior. Move the operation behind an injected service and run it only in a browser context.

## Keep server and client markup consistent

Rendering completely different markup with an `isPlatformBrowser` condition in the template can cause hydration mismatches. Prefer rendering consistent structure, then initialize browser-only behavior after render. If the server and client must intentionally differ, use the framework's documented hydration mechanisms.

## Request-scoped data and server providers

Server processes can handle multiple users and requests. Do not place request-specific values in a mutable top-level singleton or shared `useValue` provider that could leak across requests. Use request-aware providers and ensure caches are partitioned or private when they contain personalized data.

## Third-party libraries

Some packages access `window` as soon as imported. Load them only in the browser, behind a dynamic import or browser-only adapter, or select an SSR-compatible alternative. Test both server build and browser behavior.

## Common beginner mistakes

- Using `window`, `document`, or local storage in a constructor.
- Accessing browser globals at module top level.
- Assuming a server `document` behaves exactly like a browser DOM.
- Rendering different template structure on server and client without hydration support.
- Sharing request-specific user data in a server singleton.
- Importing browser-only libraries eagerly into server-rendered code.

## Quick questions with answers

1. **Why can a browser global fail during SSR?** The server runtime may not define it.
2. **When can `afterNextRender` be useful?** For browser DOM interaction after Angular renders.
3. **Why avoid browser checks that produce different markup?** They can cause hydration mismatches and layout shifts.
4. **What is risky about mutable request-specific singleton data?** It can be shared across server requests and users.
5. **How can a browser-only package be isolated?** Load it only in a browser-aware adapter or defer its import until the browser phase.

## Exercises with solutions

### Exercise 1: Guard local storage

Where should code that reads local storage live in an SSR app?

**Solution:** In an injected browser-specific storage service or browser-only callback, not in module-level code or an unconditional constructor.

### Exercise 2: Hydration mismatch

The server renders a placeholder, but the browser immediately renders a completely different tree before hydration. What may happen?

**Solution:** Angular may report a hydration mismatch, replace DOM, or cause visual flicker. Keep markup consistent and defer browser behavior appropriately.

### Exercise 3: Multi-user SSR

Why should an app not store the current user's profile in a mutable global variable on the server?

**Solution:** The server process handles multiple requests; a global could leak one user's data into another user's response.

## Coding challenge: Browser-only theme preference

Design a component that applies a stored theme after rendering, without reading browser storage during server execution.

**Solution:**

```ts
@Component({
  selector: 'app-theme-root',
  standalone: true,
  template: '<ng-content />',
})
export class ThemeRootComponent {
  private storage = inject(PreferenceStorage);

  constructor() {
    afterNextRender(() => {
      const theme = this.storage.get('theme') ?? 'light';
      document.documentElement.dataset['theme'] = theme;
    });
  }
}
```

The injected storage provider must itself be safe for the current platform. A server implementation can return `null` and perform no writes; the browser implementation can access local storage.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
