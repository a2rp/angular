# Chapter 029 - Build Structural Directives and Work with TemplateRef

| [Course home](../README.md) | Previous: [Chapter 028 - Create Attribute Directives for Reusable Behavior](./chapter-028-create-attribute-directives-for-reusable-behavior.md) | Next: [Chapter 030 - Use Built-In Pipes for Display Formatting](./chapter-030-use-built-in-pipes-for-display-formatting.md) |

**Section:** Components, templates, and styling  
**Prerequisites:** Chapters 020 and 027.  
**Core idea:** Structural directives control whether an embedded template is created or removed. `TemplateRef` represents a template fragment, and `ViewContainerRef` is where Angular can render it.

## Understand `ng-template`

An `ng-template` describes markup that is not rendered immediately. Angular can create that view later:

```html
<ng-template #emptyMessage>
  <p>Your reading list is empty.</p>
</ng-template>
```

The `#emptyMessage` reference names the template. It is a definition, not a visible paragraph by itself. A directive or `NgTemplateOutlet` can decide where and when to render it.

```ts
import { Component } from '@angular/core';
import { NgTemplateOutlet } from '@angular/common';

@Component({
  selector: 'app-empty-list',
  imports: [NgTemplateOutlet],
  template: `
    <ng-template #message><p>No items are available.</p></ng-template>
    <ng-container [ngTemplateOutlet]="message" />
  `,
})
export class EmptyListComponent {}
```

`ng-container` groups Angular template behavior without creating an extra DOM element.

## Structural directive shorthand

The asterisk syntax is shorthand for an `ng-template` wrapper:

```html
<p *appUnless="isSignedIn">Sign in to continue.</p>
```

Conceptually, Angular transforms it into an embedded template that the directive can create or clear. This is why an element with a structural directive can appear or disappear from the DOM.

Modern Angular provides built-in blocks such as `@if`, `@for`, and `@switch`. Prefer these for ordinary conditional rendering and loops. A custom structural directive is useful only when an application needs a reusable rule that the built-in blocks do not express clearly, or when maintaining existing structural directive code.

## Build an `appUnless` directive

`appUnless` displays its template when its input is false:

```ts
import { Directive, Input, TemplateRef, ViewContainerRef, inject } from '@angular/core';

@Directive({ selector: '[appUnless]' })
export class UnlessDirective {
  private readonly template = inject(TemplateRef<unknown>);
  private readonly container = inject(ViewContainerRef);
  private hasView = false;

  @Input() set appUnless(condition: boolean) {
    if (!condition && !this.hasView) {
      this.container.createEmbeddedView(this.template);
      this.hasView = true;
    } else if (condition && this.hasView) {
      this.container.clear();
      this.hasView = false;
    }
  }
}
```

Use it on an element:

```html
<p *appUnless="isSignedIn">Sign in to continue.</p>
```

If `isSignedIn` is false, the directive creates the view. If it becomes true, the directive clears the view. The `hasView` flag prevents repeatedly creating the same embedded view.

## Pass context to a template

An embedded template can receive context values. `NgTemplateOutlet` supports a context object, and `let-` variables read values from it:

```html
<ng-template #greeting let-name="name">
  <p>Hello, {{ name }}.</p>
</ng-template>

<ng-container
  [ngTemplateOutlet]="greeting"
  [ngTemplateOutletContext]="{ name: readerName }" />
```

Template context is useful for reusable fragments, but avoid making a template abstraction harder to understand than a small component.

## One structural shorthand per element

The `*` shorthand creates one implicit template wrapper. For multiple structural behaviors, use nested containers or built-in control flow:

```html
@if (books.length > 0) {
  @for (book of books; track book.id) {
    <p>{{ book.title }}</p>
  }
}
```

Do not put two `*` structural directives on one element. Use separate `ng-container` wrappers when legacy directives require nesting.

## Common beginner mistakes

- **Expecting `ng-template` content to appear automatically:** a template definition is not rendered until Angular instantiates it.
- **Creating a custom directive for ordinary `@if` behavior:** use the built-in block for simple conditions.
- **Creating duplicate views on every input change:** track whether the embedded view already exists.
- **Putting multiple `*` directives on one element:** use nested wrappers or built-in blocks.
- **Using `ElementRef` to construct markup manually:** let Angular manage embedded views through template APIs.

## Quick questions with answers

1. **What does `TemplateRef` represent?** A reusable embedded template definition.
2. **What does `ViewContainerRef` do?** It creates, inserts, or clears embedded views in a view container.
3. **Is `ng-template` visible by itself?** No. It is a template definition until instantiated.
4. **What should you use for a normal conditional in a modern template?** Angular's built-in `@if` block.
5. **Can one element have two `*` directives?** No. Use nested containers or built-in control-flow blocks.

## Exercises with solved answers

### Exercise 1: render a reusable template

What directive can render an `ng-template` fragment in a location without adding an extra element?

**Solution:** Use `NgTemplateOutlet` on an `ng-container`.

### Exercise 2: choose the built-in block

A page shows a notice when `hasWarning` is true. Should you build `appShowWhen` or use a built-in block?

**Solution:** Use `@if (hasWarning) { ... }`. A custom structural directive would add needless complexity.

### Exercise 3: fix duplicate rendering

A custom structural directive calls `createEmbeddedView` on every change, leaving repeated content. What should it do?

**Solution:** Track whether it has already created the view, or clear and recreate it intentionally when the context changes.

## Coding challenge: show content unless a task is complete

Create an `appUnless` directive and use it to show an instruction when a task is not complete.

**Solved solution:**

```ts
import { Directive, Input, TemplateRef, ViewContainerRef, inject } from '@angular/core';

@Directive({ selector: '[appUnless]' })
export class UnlessDirective {
  private readonly template = inject(TemplateRef<unknown>);
  private readonly container = inject(ViewContainerRef);
  private visible = false;

  @Input() set appUnless(complete: boolean) {
    if (!complete && !this.visible) {
      this.container.createEmbeddedView(this.template);
      this.visible = true;
    } else if (complete && this.visible) {
      this.container.clear();
      this.visible = false;
    }
  }
}
```

```html
<p *appUnless="task.complete">Finish this task to clear it.</p>
```

The directive owns the structural rule and reuses its embedded view. In most new code, compare this with the simpler `@if (!task.complete) { ... }` before choosing the custom directive.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
