# Chapter 011 - Bootstrap a Standalone Angular Application

| [Course home](../README.md) | Previous: [Chapter 010 - Understand Angular Workspace Files and Configuration](./chapter-010-understand-angular-workspace-files-and-configuration.md) | Next: [Chapter 012 - Understand NgModules and Existing Module-Based Projects](./chapter-012-understand-ngmodules-and-existing-module-based-projects.md) |

**Section:** Components, templates, and styling  
**Prerequisites:** Chapters 008 to 010.  
**Core idea:** A standalone Angular application starts by bootstrapping a root component directly. The root component can import the components, directives, and pipes used in its template, while application-wide providers are configured separately.

## What bootstrapping means

Bootstrapping is the process of starting the Angular application. The browser document has a root host element. Angular creates the root component and renders its template into that element.

```html
<!-- In the browser document shell -->
<app-root></app-root>
```

The root component metadata uses a matching selector. The `main.ts` entry point calls `bootstrapApplication` to start it.

## A minimal root component

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  template: `
    <main>
      <h1>{{ title }}</h1>
      <p>{{ description }}</p>
    </main>
  `,
})
export class AppComponent {
  title = 'Reading List';
  description = 'Keep track of the books you want to read.';
}
```

`@Component` is a decorator that supplies metadata. The class contains state and behavior. The template describes the rendered view. For a larger component, put the HTML and CSS in separate files and reference them in the metadata.

## Start the root component

```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { AppComponent } from './app/app.component';

bootstrapApplication(AppComponent)
  .catch((error) => console.error(error));
```

`bootstrapApplication` receives the root component. The returned Promise can reject if application startup fails, so the catch makes the startup error visible during development. Generated Angular projects may use an app configuration object as a second argument.

## Configure application-wide providers

Providers make services and framework features available through dependency injection. A generated project can keep these in `app.config.ts`:

```ts
import { ApplicationConfig } from '@angular/core';

export const appConfig: ApplicationConfig = {
  providers: [],
};
```

Then pass the config when bootstrapping:

```ts
bootstrapApplication(AppComponent, appConfig)
  .catch((error) => console.error(error));
```

Later chapters add providers for features such as routing and HTTP. Component-level imports and application-level providers solve different problems. Imports make template dependencies available to a component. Providers configure injectable services or framework capabilities.

## Import a standalone child component

Standalone components can directly import other standalone components used by their templates:

```ts
import { Component } from '@angular/core';
import { WelcomePanelComponent } from './welcome-panel.component';

@Component({
  selector: 'app-root',
  imports: [WelcomePanelComponent],
  template: '<welcome-panel />',
})
export class AppComponent {}
```

The component selector in the child metadata must match the tag used by the parent template. If Angular reports that an element is unknown, check that the child is imported by the component that uses it and that the selector is spelled correctly.

## Standalone does not mean dependency-free

Standalone describes how Angular components and other declarables are made available. It does not mean that the application has no dependencies or providers. Components can use services, router features, forms, and HTTP support by importing the relevant Angular APIs or configuring providers.

## Common beginner mistakes

- **Selector mismatch:** the host element in the document should match the root selector.
- **Calling a component directly:** Angular creates the component through the framework; it is not a normal function call.
- **Putting providers in `imports`:** template dependencies and injectable providers are configured through different mechanisms.
- **Forgetting a child import:** a standalone component must import the child used in its template.
- **Replacing generated bootstrap code without checking it:** preserve project configuration such as routing and HTTP providers.

## Quick questions with answers

1. **What does `bootstrapApplication` do?** It starts a standalone Angular app with a root component and optional application configuration.
2. **What is the root component selector used for?** It identifies the host element where Angular renders the root component.
3. **What belongs in a component's `imports` array?** Standalone components, directives, or pipes used by that component's template.
4. **What belongs in application providers?** Services or framework providers that should be available through dependency injection.
5. **Does standalone mean the component cannot use services?** No. A standalone component can inject services normally.

## Exercises with solved answers

### Exercise 1: find a selector bug

The document contains `<app-root></app-root>`, but the root component selector is `app-main`. What needs to change?

**Solution:** Make the host tag and component selector agree. For example, set the selector to `app-root` or change the document host to `<app-main>`.

### Exercise 2: choose imports or providers

Where should a child component used in the current component's template go? Where should a router provider go?

**Solution:** Put the child component in the component's `imports`. Configure router support in application providers.

### Exercise 3: explain the startup chain

Put these in order: Angular creates the root component, browser loads the document shell, `main.ts` calls bootstrap.

**Solution:** The browser loads the document shell, `main.ts` calls bootstrap, and Angular creates the root component in the host element.

## Coding challenge: create a root and child panel

Create a standalone `WelcomePanelComponent` and render it from the root component.

**Solved solution:**

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'welcome-panel',
  template: '<p>Welcome to the reading list.</p>',
})
export class WelcomePanelComponent {}
```

```ts
import { Component } from '@angular/core';
import { WelcomePanelComponent } from './welcome-panel.component';

@Component({
  selector: 'app-root',
  imports: [WelcomePanelComponent],
  template: `
    <main>
      <h1>Reading List</h1>
      <welcome-panel />
    </main>
  `,
})
export class AppComponent {}
```

The root renders its own heading and imports the child component used by its template. A generated project may split these classes into separate files, as shown here.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
