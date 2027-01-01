# Chapter 012 - Understand NgModules and Existing Module-Based Projects

| [Course home](../README.md) | Previous: [Chapter 011 - Bootstrap a Standalone Angular Application](./chapter-011-bootstrap-a-standalone-angular-application.md) | Next: [Chapter 013 - Build Your First Angular Component](./chapter-013-build-your-first-angular-component.md) |

**Section:** Components, templates, and styling  
**Prerequisites:** Chapters 010 and 011.  
**Core idea:** Modern Angular projects commonly use standalone components. Many existing applications use NgModules, which group declarations and imports. Knowing both patterns helps you read, maintain, and gradually update real projects.

## What an NgModule represents

An NgModule is a class decorated with `@NgModule`. Its metadata can declare components, directives, and pipes, import other modules, export declarations, and provide services. Before standalone components, NgModules were the standard way to organize Angular features.

```ts
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { AppComponent } from './app.component';

@NgModule({
  declarations: [AppComponent],
  imports: [BrowserModule],
  bootstrap: [AppComponent],
})
export class AppModule {}
```

In versions where standalone is the default, a component declared in an NgModule may need `standalone: false` in its component metadata. Check the project's Angular version and compiler behavior rather than assuming the default is the same in every old project.

## NgModule metadata at a glance

| Field | Purpose |
| --- | --- |
| `declarations` | Components, directives, and pipes owned by this module |
| `imports` | Other modules or standalone declarations this module uses |
| `exports` | Declarations made available to modules that import this module |
| `providers` | Services configured for a provider scope |
| `bootstrap` | Root component bootstrapped by a root module |

Do not place a standalone component in `declarations`. Standalone components are imported. A declaration belongs to one NgModule, while it can be imported where needed according to its metadata.

## A feature module example

```ts
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { BookListComponent } from './book-list.component';

@NgModule({
  declarations: [BookListComponent],
  imports: [CommonModule],
  exports: [BookListComponent],
})
export class BooksModule {}
```

`CommonModule` supplies common template features to an NgModule-based feature. The module exports `BookListComponent` so another module can use its selector. An app module can import `BooksModule`.

## Bootstrapping a module-based app

An older workspace may use a module bootstrap entry point:

```ts
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { AppModule } from './app/app.module';

platformBrowserDynamic()
  .bootstrapModule(AppModule)
  .catch((error) => console.error(error));
```

This is different from `bootstrapApplication(AppComponent)`. When maintaining an existing project, follow its established bootstrap style. Do not rewrite the whole startup path just to add one feature.

## Mixing standalone and NgModule code

Angular supports gradual interoperability. A standalone component can import an NgModule that exports declarations it needs. An NgModule can import standalone components, directives, or pipes. This allows teams to migrate one area at a time.

```ts
@Component({
  selector: 'app-books-page',
  imports: [BooksModule],
  template: '<app-book-list />',
})
export class BooksPageComponent {}
```

The exact import must match what the module exports. Keep the two organization styles clear within each feature and avoid duplicate declarations or providers during a migration.

## When you encounter NgModules

You may see NgModules in older products, third-party libraries, tutorials written for earlier Angular versions, or applications that have not migrated. Read the metadata and trace which module declares a component, which module imports its dependencies, and what is exported.

For new code, standalone components often reduce indirection. For existing systems, consistency and safe migration matter more than replacing every module immediately. A migration should preserve routing, providers, tests, and lazy loading.

## Common beginner mistakes

- **Declaring a standalone component in an NgModule:** import it instead.
- **Declaring one component in multiple modules:** each declared component belongs to one module.
- **Confusing `imports` and `exports`:** imports provide dependencies to this module; exports expose declarations outward.
- **Mixing bootstrap methods by accident:** use the entry point and architecture already present in the workspace.
- **Migrating everything at once:** convert a small feature, test it, and then continue.

## Quick questions with answers

1. **What does `declarations` contain?** Components, directives, and pipes owned by an NgModule.
2. **What does `exports` do?** It makes declarations available to other modules that import this module.
3. **How does a standalone component use a module?** Add the module to its `imports` when the module exports the needed declarations.
4. **Should a new learner rewrite an existing NgModule app immediately?** No. Understand its architecture first and migrate incrementally when there is a reason.
5. **What is the module bootstrap API commonly used by older projects?** `platformBrowserDynamic().bootstrapModule(AppModule)`.

## Exercises with solved answers

### Exercise 1: find the metadata mistake

`StandaloneCardComponent` is standalone, but an NgModule places it in `declarations`. What is the correction?

**Solution:** Move `StandaloneCardComponent` to the NgModule's `imports` array. Standalone declarations are imported, not declared.

### Exercise 2: expose a feature component

An NgModule declares `BookListComponent`. What metadata makes it usable from another module?

**Solution:** Add `BookListComponent` to the module's `exports` array, then import that module where the component is used.

### Exercise 3: choose a safe migration unit

An application has 40 modules. What is a safer first migration than rewriting every module at once?

**Solution:** Pick one isolated feature, convert its component or route, update its imports, and run its tests before choosing the next feature.

## Coding challenge: define a small legacy feature module

Create a non-standalone `BookBadgeComponent`, declare it in `BooksModule`, and export it for another module to use.

**Solved solution:**

```ts
import { Component, NgModule } from '@angular/core';

@Component({
  selector: 'app-book-badge',
  standalone: false,
  template: '<span>On my list</span>',
})
export class BookBadgeComponent {}

@NgModule({
  declarations: [BookBadgeComponent],
  exports: [BookBadgeComponent],
})
export class BooksModule {}
```

In a project version where a non-standalone declaration is already the default, the explicit `standalone: false` may be unnecessary. The key rule is that the declaring module owns the component and exports it for reuse.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
