# Chapter 106 - Package Shared Features as Angular Libraries

An Angular library is reusable code packaged so that one or more applications can consume it. A library can contain components, directives, pipes, services, or plain TypeScript utilities. It helps when a feature has a clear purpose and stable public interface. A library is not automatically better than a folder inside an app: extracting too early can add build, versioning, and maintenance work.

## When a library helps

Consider a library when a feature:

- Is reused by multiple applications or teams.
- Has a well-defined responsibility, such as date formatting or shared form controls.
- Can be documented and tested independently.
- Should have a controlled public API and release lifecycle.

For a feature used in one application and likely to change together with it, a normal application feature folder may be simpler.

## Generate a library in a workspace

Angular CLI workspaces can contain applications and libraries. In a workspace configured for library generation, create one with:

```bash
ng generate library ui-kit
```

The generated library source is typically under `projects/ui-kit/`. Build it before consuming or publishing it:

```bash
ng build ui-kit
```

The build produces a distributable package under the workspace's `dist/` directory. Application imports should use the library's package entry point, not deep paths into its implementation files.

## Export a component through the public API

Suppose a library contains a reusable status badge. The library's public API file should export the component:

```ts
// projects/ui-kit/src/lib/status-badge/status-badge.component.ts
import { Component, input } from '@angular/core';

@Component({
  selector: 'ui-status-badge',
  standalone: true,
  template: `<span class="badge">{{ label() }}</span>`,
  styles: [`.badge { border-radius: 1rem; padding: .2rem .6rem; }`]
})
export class StatusBadgeComponent {
  label = input('Ready');
}
```

```ts
// projects/ui-kit/src/public-api.ts
export * from './lib/status-badge/status-badge.component';
```

An application can then import from the package entry point:

```ts
import { StatusBadgeComponent } from 'ui-kit';

@Component({
  selector: 'app-dashboard',
  standalone: true,
  imports: [StatusBadgeComponent],
  template: `<ui-status-badge label="Sync complete" />`
})
export class DashboardComponent {}
```

The exact generated paths and package import name depend on the workspace configuration. Use the public API as the supported boundary. If consumers import internal file paths, refactoring the library becomes harder.

## Keep dependencies and APIs intentional

Libraries should declare the dependencies they need. Avoid relying on an application to happen to provide a package that the library uses. Keep the public API small, document inputs and outputs, and avoid exposing implementation details that consumers do not need.

For services, decide whether the library provides a default singleton or whether applications configure it. A small configurable service can use an injection token:

```ts
import { InjectionToken, Injectable, inject } from '@angular/core';

export interface UiKitConfig {
  defaultPageSize: number;
}

export const UI_KIT_CONFIG = new InjectionToken<UiKitConfig>('UI_KIT_CONFIG', {
  providedIn: 'root',
  factory: () => ({ defaultPageSize: 20 })
});

@Injectable({ providedIn: 'root' })
export class PageSizeService {
  private readonly config = inject(UI_KIT_CONFIG);
  get defaultPageSize(): number {
    return this.config.defaultPageSize;
  }
}
```

An application can provide an override at an appropriate injector when it needs different behavior. Configuration should have safe defaults and clear validation.

## Test and document the library

Test components and services from the library itself. Useful checks include:

- A build that catches TypeScript and packaging errors.
- Unit tests for public behavior.
- An application integration test that imports the library through its package name.
- Accessibility checks for interactive components.
- Documentation that shows setup, imports, supported inputs, and examples.

Before releasing, verify the generated package contains its JavaScript, type declarations, metadata, styles, and assets required by consumers. Do not publish build output accidentally from a different package or environment.

## Version and publish a library

If a library is shared across repositories, treat it as a package with versions. Use semantic versioning as a communication convention: patch for compatible fixes, minor for compatible additions, and major for changes that require consumers to adapt. Update the changelog and test a release candidate in a sample application before publishing.

A workspace-local library can be consumed directly by apps in that workspace. A separately published library needs package metadata, a buildable package, and a release process. Keep credentials out of source control and use the organization's approved package registry.

## Common mistakes

- Creating a library for code that is only used once and changes with one app.
- Forgetting to export a public symbol from `public-api.ts`.
- Importing library internals through deep paths.
- Shipping undocumented breaking changes.
- Testing only source files and never testing the built package.
- Making a component generic before its real use cases are understood.

## Quick review

1. What problem does an Angular library solve?
2. Why should consumers import from a public entry point?
3. What is the difference between a workspace-local library and a published package?
4. Name two checks to run before releasing a shared UI library.

### Answers

1. It packages code with a clear responsibility and supported API so applications can reuse it.
2. It keeps consumers independent from internal file layout and gives maintainers room to refactor implementation.
3. A workspace-local library is built and consumed inside one workspace. A published package is distributed through a package registry and needs package metadata, versioning, and release management.
4. Build the package and test it through an application import. Also test public behavior and review the documentation and accessibility of interactive components.

## Exercises with solutions

### Exercise 1: Decide whether to extract

Two applications use the same date formatting helper, and both teams want identical behavior. Should it be a shared library?

**Solution:** It is a reasonable library candidate because it has multiple consumers and a clear responsibility. Define its supported inputs, timezone behavior, invalid-date behavior, tests, and versioning before extraction.

### Exercise 2: Fix a missing export

`import { StatusBadgeComponent } from 'ui-kit'` fails even though the component file exists. What should you inspect?

**Solution:** Confirm the symbol is exported from `projects/ui-kit/src/public-api.ts`, then rebuild the library and check the package entry point and import name.

### Exercise 3: Choose a release version

A released function gains an optional parameter with a safe default and existing calls continue to work. Which version increment is normally appropriate?

**Solution:** A minor version is normally appropriate for a backward-compatible feature addition. Confirm that the new behavior truly preserves existing use cases.

## Coding challenge with solution

### Challenge: Create a reusable label component

Design a standalone library component with a `text` input and an optional `tone` input that can be `neutral`, `success`, or `warning`. Export it from the library public API and show one application usage.

### Solution

```ts
import { Component, input } from '@angular/core';

export type LabelTone = 'neutral' | 'success' | 'warning';

@Component({
  selector: 'ui-label',
  standalone: true,
  template: `<span class="label" [class]="'label label--' + tone()">{{ text() }}</span>`,
  styles: [`
    .label { display: inline-block; padding: .25rem .55rem; border-radius: .4rem; }
    .label--neutral { background: #e8edf2; color: #203040; }
    .label--success { background: #d9f5e2; color: #155b2e; }
    .label--warning { background: #fff0c2; color: #684500; }
  `]
})
export class LabelComponent {
  text = input.required<string>();
  tone = input<LabelTone>('neutral');
}
```

```ts
// projects/ui-kit/src/public-api.ts
export * from './lib/label/label.component';
```

```ts
@Component({
  standalone: true,
  imports: [LabelComponent],
  template: `<ui-label text="Build passed" tone="success" />`
})
export class BuildSummaryComponent {}
```

In a production library, add tests for each tone, document the public inputs, and make sure the component's text remains readable at the chosen contrast levels.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
