# Chapter 060 - Organize Features and Keep Angular Code Maintainable

| [Course home](../README.md) | Previous: [Chapter 059 - Build Applications with Zoneless Change Detection](./chapter-059-build-applications-with-zoneless-change-detection.md) | Next: [Chapter 061 - Configure Angular Router and Define Routes](./chapter-061-configure-angular-router-and-define-routes.md) |

**Section:** Application architecture  
**Prerequisites:** Chapters 009, 010, 046, and 056.  
**Core idea:** Organize an Angular workspace around features and clear ownership. A good structure makes it easy to find a route, component, data service, model, and test without scattering one feature across unrelated folders.

## Organize around user-facing features

Instead of placing every component in one global folder, group code by the feature it serves:

```text
src/app/
  app.routes.ts
  core/
    auth/
    logging/
  shared/
    button/
    empty-state/
  features/
    catalog/
      catalog.routes.ts
      pages/
      components/
      data-access/
      models/
    orders/
      pages/
      components/
      data-access/
      models/
```

The exact folder names are flexible. The goal is to keep related code near one another and make feature boundaries visible.

## Distinguish core, shared, and feature code

- **Core** often contains app-wide infrastructure such as authentication or logging.
- **Shared** contains reusable UI or utilities that do not belong to one feature.
- **Feature** contains pages, components, data access, and models specific to a domain area.

Do not move every small helper into `shared`. If a helper is only used by catalog, keep it with catalog. Promote it when a real reuse need appears.

## Keep components focused

A page component coordinates a route and its feature. A presentational component renders a focused piece of UI and exposes clear inputs and outputs. A data-access service owns API calls or feature state.

```text
catalog-page.component.ts
  reads route state
  calls CatalogService
  presents loading/error/result state

product-card.component.ts
  receives one Product
  emits a selected event
```

Avoid components that contain unrelated forms, API logic, sorting algorithms, and modal management all at once. Extract a focused boundary when it clarifies behavior.

## Use consistent file naming

Choose a naming convention and use it across the project. Common names include:

```text
catalog-page.component.ts
catalog.service.ts
product.model.ts
product-card.component.ts
catalog-page.component.spec.ts
```

Follow the workspace's Angular CLI conventions. Consistent names make searches and code review easier.

## Keep dependencies flowing in one direction

Feature UI can depend on feature services and shared UI. Shared UI should not import a specific feature page. Core infrastructure should not depend on leaf feature components.

```text
feature page -> feature service -> HTTP client
feature page -> shared button
shared button -X-> catalog page
```

This prevents circular dependencies and keeps reusable pieces independent.

## Lazy load feature routes

Feature route files and lazy loading can help keep code grouped and reduce initial bundle size:

```ts
export const routes: Routes = [
  {
    path: 'catalog',
    loadChildren: () => import('./features/catalog/catalog.routes')
      .then(module => module.CATALOG_ROUTES),
  },
];
```

Route organization is covered in detail in the next chapters. Avoid premature splitting when an application is tiny, but group features so lazy loading can be added without a broad rewrite.

## Write maintainable modules

Prefer explicit exports from feature entry points when other areas need a public API. Avoid importing arbitrary deep implementation paths from another feature. A stable boundary makes later refactoring safer.

## Common beginner mistakes

- Creating a folder per file type across the whole app and scattering each feature.
- Putting feature-specific code in `shared` after using it once.
- Making one component handle unrelated responsibilities.
- Letting shared components import feature pages.
- Creating broad barrel files that hide circular dependencies.
- Renaming structure repeatedly without clarifying ownership or behavior.

## Quick questions with answers

1. **What is a feature-first structure?** Related code is grouped by the user-facing or domain feature it supports.
2. **When should code go in `shared`?** When multiple features truly reuse it and it has no dependency on one feature.
3. **What does a presentational component generally do?** Render focused UI from inputs and report user actions through outputs.
4. **Which dependency direction helps prevent cycles?** Feature code may use shared infrastructure, while shared code should not depend on a feature.
5. **Why keep a feature's route and data access nearby?** It improves discoverability and makes boundaries easier to understand.

## Exercises with solutions

### Exercise 1: Place a component

A product card is used only inside the catalog feature. Where should it live?

**Solution:** Inside catalog's feature component area. Move it to shared only when it becomes genuinely reusable and independent.

### Exercise 2: Find the dependency problem

`shared/button` imports `CatalogPageComponent` to call its method. What is wrong?

**Solution:** Shared UI now depends on a feature page, creating coupling and possibly a cycle. The button should emit an event; the feature page handles it.

### Exercise 3: Split responsibilities

A page component directly builds complex API URLs and maps response records. Which boundary can own this work?

**Solution:** Put API communication and data mapping in a feature data-access service, leaving the page to coordinate view state.

## Coding challenge: Sketch a feature boundary

Design a folder layout for a small orders area with a list page, detail page, reusable order card, API service, and model.

**Solution:**

```text
src/app/features/orders/
  orders.routes.ts
  pages/
    order-list-page.component.ts
    order-detail-page.component.ts
  components/
    order-card.component.ts
  data-access/
    orders.service.ts
  models/
    order.model.ts
```

The route file owns feature navigation, pages coordinate the screens, the card renders one order, the service owns data access, and the model defines the domain shape. Add tests next to files according to the workspace convention.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
