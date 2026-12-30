# Chapter 039 - Create and Load Dynamic Components

| [Course home](../README.md) | Previous: [Chapter 038 - Use Component Lifecycle Hooks Deliberately](./chapter-038-use-component-lifecycle-hooks-deliberately.md) | Next: [Chapter 040 - Use Host Directives and Reusable Component Behaviors](./chapter-040-use-host-directives-and-reusable-component-behaviors.md) |

**Section:** Component composition and reactivity  
**Prerequisites:** Chapters 013, 037, and 038.  
**Core idea:** A dynamic component is selected or created at runtime rather than being written directly into a template. Use `NgComponentOutlet` for declarative cases, and `ViewContainerRef.createComponent` when code needs explicit control over creation and removal.

## When is a component dynamic?

A statically declared template has a known component:

```html
<app-alert />
```

A dynamic component is useful when the component type depends on runtime data, such as selecting a settings panel, a dashboard widget, or a dialog body. Do not make ordinary conditional UI dynamic without a reason. `@if` and `@switch` are simpler when the choices are known in the template.

## Declarative rendering with `NgComponentOutlet`

`NgComponentOutlet` renders a component type held in a property. Import the directive in a standalone component. The value can be `null` when no component should be displayed.

```ts
import { Component, Type } from '@angular/core';
import { NgComponentOutlet } from '@angular/common';

@Component({
  selector: 'app-widget-host',
  standalone: true,
  imports: [NgComponentOutlet],
  template: '<ng-container *ngComponentOutlet="activeWidget"></ng-container>',
})
export class WidgetHostComponent {
  activeWidget: Type<unknown> | null = null;
}
```

For newer template syntax, control whether the outlet exists with `@if`, or use the directive syntax supported by the Angular version used in the project. An outlet can also receive an injector, an environment injector, and input values through its configuration. Keep the component type strongly typed in application code when possible.

Example selection:

```ts
import { Component, Type } from '@angular/core';

export class DashboardComponent {
  selected: 'summary' | 'activity' = 'summary';

  get widget(): Type<unknown> {
    return this.selected === 'summary' ? SummaryWidgetComponent : ActivityWidgetComponent;
  }
}
```

The host template renders `widget` through `NgComponentOutlet`. Import both widget components where this class is defined.

## Imperative rendering with `ViewContainerRef`

Use a view container when you must create a component in response to an action, provide inputs, subscribe to its output, or remove it later.

```ts
import { Component, ViewContainerRef, inject } from '@angular/core';

@Component({
  selector: 'app-notice-host',
  standalone: true,
  template: '<ng-container #slot></ng-container>',
})
export class NoticeHostComponent {
  private container = inject(ViewContainerRef);

  showNotice(): void {
    this.container.clear();
    const ref = this.container.createComponent(NoticeComponent);
    ref.setInput('message', 'Your changes were saved.');
  }

  clearNotice(): void {
    this.container.clear();
  }
}
```

The example injects the container associated with the host's template location. If you need a specific `<ng-container>` among several, query it with `viewChild` and use its `ViewContainerRef` after the view is ready.

### Pass inputs and listen for outputs

`ComponentRef` represents the created instance and its host view. Prefer `setInput` for inputs so Angular can process them as inputs. An output can be subscribed to and the subscription should be released when the dynamic component is destroyed.

```ts
const ref = this.container.createComponent(ConfirmDialogComponent);
ref.setInput('question', 'Remove this item?');

const subscription = ref.instance.confirmed.subscribe(() => {
  this.removeItem();
  ref.destroy();
});

ref.onDestroy(() => subscription.unsubscribe());
```

Do not assign arbitrary fields and expect Angular input behavior. Use `setInput` for component inputs. If your Angular version supports output subscriptions directly on `ComponentRef`, use its lifecycle-aware API; otherwise clean up the subscription explicitly.

## Create and destroy responsibly

Calling `ViewContainerRef.clear()` destroys all views in that container. `ComponentRef.destroy()` destroys one component. Decide which lifetime you want. Repeatedly creating instances without removing old ones can leak memory and duplicate UI.

```ts
private current?: ComponentRef<HelpPanelComponent>;

openHelp(): void {
  this.current?.destroy();
  this.current = this.container.createComponent(HelpPanelComponent);
}

closeHelp(): void {
  this.current?.destroy();
  this.current = undefined;
}
```

In general, components created through a view container belong to that container and are destroyed when the container is destroyed. Explicit cleanup still helps when the component should close sooner.

## Dynamic component security

Choose component types from trusted application code. Do not convert arbitrary user-provided text into executable component code, templates, or HTML. For user content, render text through normal interpolation and validate it according to the application requirement.

## Common beginner mistakes

- Using dynamic rendering for a simple known `@if` or `@switch` case.
- Forgetting to import `NgComponentOutlet` in a standalone host.
- Creating a new component on every click without clearing or destroying the previous one.
- Assigning an input field directly instead of calling `setInput`.
- Leaving output subscriptions active after the component is removed.
- Treating user-provided strings as component classes or templates.

## Quick questions with answers

1. **When is `NgComponentOutlet` a good fit?** When a component type is selected at runtime and a declarative outlet is enough.
2. **When is `ViewContainerRef.createComponent` useful?** When code needs precise control over creation, inputs, outputs, or removal.
3. **How should an input be set on a dynamically created component?** Use `ComponentRef.setInput`.
4. **What does `ViewContainerRef.clear()` do?** It removes and destroys every view in that container.
5. **Should user strings be treated as component templates?** No. Keep component types in trusted application code and render user text safely.

## Exercises with solutions

### Exercise 1: Choose an approach

A page has two known panels, `ProfilePanel` and `BillingPanel`, selected by a menu. Which is the simplest choice?

**Solution:** Use `@switch` or `@if` when both components are statically known in the template. Dynamic component APIs are unnecessary unless runtime selection requirements justify them.

### Exercise 2: Find the cleanup bug

```ts
show(): void {
  this.container.createComponent(HelpPanelComponent);
}
```

The method can be clicked many times. What should change?

**Solution:** Clear the container before creating, or store the returned `ComponentRef` and destroy the previous instance. Otherwise each click may add another panel.

### Exercise 3: Correct input assignment

```ts
const ref = this.container.createComponent(BannerComponent);
ref.instance.title = 'Welcome';
```

**Solution:** Use `ref.setInput('title', 'Welcome')` so Angular handles the property as an input and runs the normal input update behavior.

## Coding challenge: Switchable help panel

Build a host that creates one help component on demand, passes a topic input, and destroys the old instance before creating another.

**Solution:**

```ts
import { Component, ComponentRef, ViewContainerRef, inject } from '@angular/core';

@Component({
  selector: 'app-help-host',
  standalone: true,
  template: `
    <button type="button" (click)="open('keyboard')">Keyboard help</button>
    <button type="button" (click)="open('account')">Account help</button>
    <button type="button" (click)="close()">Close</button>
    <ng-container #slot></ng-container>
  `,
})
export class HelpHostComponent {
  private container = inject(ViewContainerRef);
  private active?: ComponentRef<HelpPanelComponent>;

  open(topic: string): void {
    this.active?.destroy();
    this.active = this.container.createComponent(HelpPanelComponent);
    this.active.setInput('topic', topic);
  }

  close(): void {
    this.active?.destroy();
    this.active = undefined;
  }
}
```

For a production host, query the intended `<ng-container>` if injecting the component's root container would not place the panel at the desired location. The lifetime remains explicit and only one help panel is active.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
