# Chapter 068 - Configure Redirects, Wildcards, Titles, and Navigation Errors

| [Course home](../README.md) | Previous: [Chapter 067 - Lazy-Load Routes and Feature Areas](./chapter-067-lazy-load-routes-and-feature-areas.md) | Next: [Chapter 069 - Customize Route Reuse and Navigation Behavior](./chapter-069-customize-route-reuse-and-navigation-behavior.md) |

**Section:** Routing and navigation  
**Prerequisites:** Chapters 061 through 067.  
**Core idea:** Route configuration controls redirects, unmatched paths, page titles, metadata, and navigation failure behavior. Configure these deliberately so users receive predictable URLs and useful browser history.

## Redirect a legacy path

```ts
{ path: 'old-help', redirectTo: 'help', pathMatch: 'full' }
```

An empty path redirect should usually specify `pathMatch: 'full'`:

```ts
{ path: '', redirectTo: 'home', pathMatch: 'full' }
```

Without a full match, the empty path can match a prefix and cause unexpected redirect behavior. Avoid redirect loops by checking both source and destination routes.

## Not-found route

```ts
{ path: '**', component: NotFoundPageComponent }
```

Place the wildcard last. A not-found page should explain that the route could not be found and offer a useful way back. Do not redirect every unknown URL to the home page if that would hide broken links.

## Static titles

```ts
{
  path: 'help',
  component: HelpPageComponent,
  title: 'Help and support',
}
```

Angular's router title strategy updates the document title for active routes. Titles should be concise, unique enough to identify the page, and useful in browser tabs and assistive contexts.

## Dynamic titles

For a title based on route data or resolved data, implement a custom `TitleStrategy` when simple route titles are insufficient:

```ts
@Injectable()
export class AppTitleStrategy extends TitleStrategy {
  private title = inject(Title);

  override updateTitle(snapshot: RouterStateSnapshot): void {
    const pageTitle = this.buildTitle(snapshot);
    this.title.setTitle(pageTitle ? `${pageTitle} | Learning Hub` : 'Learning Hub');
  }
}
```

Register the strategy with the router providers. Keep the title readable and do not include raw untrusted data without appropriate formatting.

## Route metadata

`data` holds static metadata for a route:

```ts
{
  path: 'reports',
  component: ReportsPageComponent,
  data: { section: 'analytics', requiresWideLayout: true },
}
```

Use typed constants or route data interfaces in larger applications to avoid typo-prone string keys.

## Handle navigation errors

Navigation can fail because of a guard, resolver, lazy chunk, or other routing issue. Configure centralized navigation error handling where useful, and keep error messages safe and actionable.

```ts
provideRouter(routes, withNavigationErrorHandler(error => {
  inject(AppLogger).error('Navigation failed', error);
}));
```

Use the error handler API supported by the Angular version in the project. Do not suppress errors silently. Decide whether the user should remain on the previous page, see a not-found page, or retry.

## Browser history behavior

Router navigation generally updates the browser's history. Options can replace the current entry or control query parameter handling. Use `replaceUrl` for flows where an intermediate URL should not remain in the back button history, such as a deliberate canonicalization step.

## Common beginner mistakes

- Placing a wildcard route before known paths.
- Omitting `pathMatch: 'full'` on an empty redirect.
- Making every unknown route redirect to home and hiding route errors.
- Leaving every page title identical.
- Logging detailed internal errors directly to the user.
- Replacing history entries without considering the back button experience.

## Quick questions with answers

1. **Where does a wildcard route belong?** At the end of the route list.
2. **Why use `pathMatch: 'full'` for an empty redirect?** To match only the exact empty path.
3. **What does a route title improve?** Browser tab identification and page context.
4. **What may cause navigation errors?** Guard rejection, resolver failures, lazy chunk errors, or other navigation problems.
5. **Should internal stack traces be shown to users?** No. Log appropriately and show a safe useful message.

## Exercises with solutions

### Exercise 1: Fix a redirect loop

`/start` redirects to `/start`. What should be changed?

**Solution:** Change the redirect destination to a distinct valid route such as `/home`, or remove the redirect.

### Exercise 2: Unknown URL behavior

A user opens `/missing-page`. Which route should handle it?

**Solution:** A final wildcard route rendering a not-found page.

### Exercise 3: Page title

What should a help page title communicate?

**Solution:** A concise label such as `Help and support`, optionally combined with the application name by a title strategy.

## Coding challenge: Route map with titles and fallback

Define a titled home route, redirect a legacy path, and render a not-found route last.

**Solution:**

```ts
export const routes: Routes = [
  { path: '', component: HomePageComponent, title: 'Home', pathMatch: 'full' },
  { path: 'start', redirectTo: '', pathMatch: 'full' },
  { path: 'help', component: HelpPageComponent, title: 'Help' },
  { path: '**', component: NotFoundPageComponent, title: 'Page not found' },
];
```

The route order handles known destinations before the fallback, and the legacy path redirects to the canonical home URL.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
