# Chapter 105 - Make an Angular App Work Well as a Progressive Web App

A progressive web app, or PWA, is a web application that can provide an app-like experience in a browser. Depending on browser support and how the app is configured, people may be able to install it, launch it from their device, and use some parts while offline. A service worker is a script managed by the browser that can intercept requests for its site and apply caching rules.

This chapter introduces the pieces of an Angular PWA, how to enable them, how to test them, and how to avoid common cache and offline surprises. A service worker runs separately from the visible page. It does not have access to the page's DOM, and it may be started or stopped by the browser when needed.

## What makes an app progressive?

A PWA combines ordinary web technologies with a few capabilities that improve reliability and installation:

- A secure context, usually HTTPS in production. Local development on `localhost` is treated specially by browsers.
- A web app manifest that describes the app name, icons, start page, and display preferences.
- A service worker that can cache selected application files and handle eligible network requests.
- A responsive interface that works at different screen sizes.
- Accessible, meaningful behavior when connectivity is unavailable.

These pieces do not automatically make every feature available on every device. Browser support and device settings differ. Treat installation and offline behavior as enhancements, and make the regular online experience work first.

## Enable Angular service-worker support

In an Angular CLI project, the service-worker package and configuration can be added with the CLI:

```bash
ng add @angular/pwa
```

The schematic can add service-worker support, a manifest, icons, and configuration to the project. Review the generated changes instead of assuming every default suits the app. In a project that already has the needed packages and configuration, the setup can be performed manually, but the CLI command is the simplest starting point.

The generated `ngsw-config.json` describes which files are part of the app shell and which data requests may be cached. The build configuration must also enable the Angular service worker for the intended production build. Confirm this in the project's configuration after installing the feature.

Build and serve the production output when testing service-worker behavior:

```bash
ng build --configuration production
```

A development server may not register the production service worker in the same way. Use a local static server that serves the production build, then open the browser developer tools and inspect the Application or Storage panel for the manifest, cache storage, and service-worker registration.

## The web app manifest

The manifest gives the browser metadata used when presenting an installable app. A simplified example looks like this:

```json
{
  "name": "Study Planner",
  "short_name": "Planner",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#2457a7",
  "icons": [
    {
      "src": "assets/icons/icon-192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "assets/icons/icon-512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
}
```

The values must match the app's actual deployment path and files. If the app is hosted below a subpath, verify that `start_url`, asset paths, base URL, and server fallback behavior all work there. A manifest can describe an app, but it cannot compensate for missing icons or broken routes.

## What the Angular service worker caches

Angular's service worker uses a configuration file to describe asset and data groups. Asset groups commonly cover files produced by the application build, such as scripts, styles, and images. Data groups can describe selected HTTP requests, such as a public list endpoint, and specify how a cache should be refreshed or how long entries should remain.

A small illustrative configuration might include:

```json
{
  "assetGroups": [
    {
      "name": "app-shell",
      "installMode": "prefetch",
      "resources": {
        "files": [
          "/index.html",
          "/*.css",
          "/*.js",
          "/assets/**"
        ]
      }
    }
  ],
  "dataGroups": [
    {
      "name": "public-catalog",
      "urls": ["/api/catalog"],
      "cacheConfig": {
        "strategy": "freshness",
        "maxSize": 40,
        "maxAge": "6h",
        "timeout": "3s"
      }
    }
  ]
}
```

Treat this as a teaching example, not a copy-and-paste production policy. Check the configuration schema supported by the Angular version in the project. In particular, select only requests that are safe and useful to cache. Do not cache private account responses or secrets just to make an offline demo look complete.

`installMode: "prefetch"` requests matching resources while installing a new app version. A lazy install mode downloads resources when first needed. A freshness strategy tries the network first and can fall back to cached data according to its configuration. A performance strategy prefers a cache entry and may refresh it in the background. Choose behavior based on how stale the data may safely be.

## Handle an unavailable network in the UI

Caching does not make every operation available offline. A user may be able to open cached pages but still be unable to submit a form to a server. Tell the user what happened and preserve work where appropriate.

```ts
async function saveDraft(): Promise<void> {
  try {
    await sendDraftToServer();
    this.message = 'Draft saved.';
  } catch {
    this.message = 'You appear to be offline. Your draft is still on this device.';
    await storeDraftLocally(this.draft);
  }
}
```

This pseudocode assumes a local draft store and a retry flow that you implement. Avoid silently claiming a server save succeeded when only local storage succeeded. When connectivity returns, sync deliberately and resolve possible conflicts.

The browser's `navigator.onLine` value can help adjust the interface, but it is only a hint. A device can report that it is online while a particular API is unreachable. The request itself still needs error handling.

## Detect an available update

When a new build is deployed, an existing tab may continue running the previously loaded version until the browser activates the update. Angular provides service-worker update APIs for applications that need to notify users or coordinate a reload.

```ts
import { ApplicationRef, inject } from '@angular/core';
import { SwUpdate } from '@angular/service-worker';
import { concat, filter, first, interval } from 'rxjs';

export class UpdateNoticeService {
  private readonly updates = inject(SwUpdate);
  private readonly appRef = inject(ApplicationRef);

  startChecking(): void {
    if (!this.updates.isEnabled) return;

    const appStable = this.appRef.isStable.pipe(first(Boolean));
    const checkPeriodically = interval(6 * 60 * 60 * 1000);

    concat(appStable, checkPeriodically).subscribe(() => {
      void this.updates.checkForUpdate();
    });

    this.updates.versionUpdates
      .pipe(filter(event => event.type === 'VERSION_READY'))
      .subscribe(() => {
        this.message = 'An update is ready. Reload when your work is saved.';
      });
  }

  message = '';
}
```

This example demonstrates the update event flow. Wire the service into the app intentionally, unsubscribe or use an appropriate lifecycle strategy when necessary, and provide a user action to reload. Do not reload in the middle of unsaved work without warning.

## Test the PWA behavior

Test a production build in a browser that supports service workers. Check each of these cases:

1. Open the app online and confirm the manifest and service worker are registered.
2. Reload, then inspect the cache entries created by the service worker.
3. Switch the developer tools network setting to offline and reload a route expected to be cached.
4. Try an uncached API request and confirm the interface shows a useful error.
5. Deploy a new build and verify that the app notices the update.
6. Test a deep route directly, such as `/courses/intro`, with the production server.
7. Clear site storage and repeat first-install testing.
8. Test on a small screen and with keyboard navigation.

Offline tests should distinguish the app shell from dynamic data. A cached HTML shell may render successfully while data requests fail. Show an honest empty, stale, or offline state instead of leaving an endless spinner.

## Common mistakes

- Testing only with the development server and assuming it represents the production service worker.
- Caching every API response without checking privacy, freshness, or size.
- Expecting a service worker to work on an insecure production origin.
- Forgetting deployment subpaths when setting manifest and asset URLs.
- Automatically reloading as soon as an update appears, losing a user's in-progress work.
- Treating `navigator.onLine` as proof that the backend is reachable.
- Not testing a deep route or a clean first installation.

## Quick review

1. What role does a service worker play in a PWA?
2. Which files describe installation metadata?
3. Why should API caching be selective?
4. What should the UI do when a cached page loads but a save request fails?
5. Why might an app continue to show its previous version after deployment?

### Answers

1. It runs under browser control outside the page and can handle eligible requests, including applying configured caching behavior.
2. The web app manifest describes details such as the app name, icons, start URL, and display mode.
3. Responses may contain private data, become stale, or consume too much storage. Cache only what is safe and useful.
4. Explain that the server save failed, preserve the draft locally if the app supports it, and offer a deliberate retry or sync path.
5. An open tab can continue using its current application version until the service worker update is installed and activated, and the app may need to coordinate a reload.

## Exercises with solutions

### Exercise 1: Pick safe cache candidates

An app requests a public list of course categories, a user's account profile, and a payment submission. Which is the best candidate for a shared offline cache?

**Solution:** The public category list is the strongest candidate, if its staleness is acceptable. The profile is user-specific and needs careful private-data handling. A payment submission is an action that must reach the server and should not be represented as complete merely because it was queued locally.

### Exercise 2: Write an offline message

Write a status message for a note that is saved locally while the network is unavailable.

**Solution:** `Saved on this device. It will sync when a connection is available.` This is accurate only if the app actually stores the note and has a sync mechanism.

### Exercise 3: Find the deployment issue

The application works at `/` but its icon and cached scripts fail when hosted at `/learn/angular/`. Name two things to inspect.

**Solution:** Check the app's base URL and the manifest's `start_url` and icon paths. Also confirm the service-worker configuration and server route fallback account for the deployment subpath.

## Coding challenge with solution

### Challenge: Show a truthful offline state

Create a small component state model for loading a public catalog. Show cached or fetched data when available, show an offline message if loading fails, and never label a failed save as successful.

### Solution

```ts
type CatalogState =
  | { status: 'loading' }
  | { status: 'ready'; items: string[]; stale: boolean }
  | { status: 'offline'; items: string[] };

async function loadCatalog(): Promise<CatalogState> {
  try {
    const response = await fetch('/api/catalog');
    if (!response.ok) throw new Error('Catalog request failed');
    const items = (await response.json()) as string[];
    return { status: 'ready', items, stale: false };
  } catch {
    const cached = await readCatalogFromLocalStorage();
    if (cached.length > 0) return { status: 'offline', items: cached };
    return { status: 'offline', items: [] };
  }
}

async function saveCatalogItem(item: string): Promise<string> {
  const response = await fetch('/api/catalog', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ item })
  });

  if (!response.ok) {
    throw new Error('The server did not save this item');
  }

  return 'Saved on the server.';
}
```

`readCatalogFromLocalStorage` is an application-specific helper to implement. In a real app, prefer a deliberate storage abstraction and validate response data. The important behavior is that a failed request never returns a success message.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
