# Chapter 036 - Compose Components with Content Projection

| [Course home](../README.md) | Previous: [Chapter 035 - Create Two-Way Component APIs with Model Inputs](./chapter-035-create-two-way-component-apis-with-model-inputs.md) | Next: [Chapter 037 - Query Child Views and Projected Content](./chapter-037-query-child-views-and-projected-content.md) |

**Section:** Component composition and reactivity  
**Prerequisites:** Chapters 013 and 032.  
**Core idea:** Content projection lets a parent provide markup that a child component places into a named location. The child owns the outer layout, while the parent supplies the inner content.

## Create one projection slot

The child uses `<ng-content>` as a slot:

```ts
@Component({
  selector: 'app-panel',
  template: `
    <section class="panel">
      <ng-content />
    </section>
  `,
  styles: '.panel { border: 1px solid #cbd5e1; padding: 1rem; }',
})
export class PanelComponent {}
```

The parent places content between the component tags:

```html
<app-panel>
  <h2>Reading goal</h2>
  <p>Finish one chapter tonight.</p>
</app-panel>
```

The panel provides its container and styling. The parent controls the projected heading and paragraph.

## Create multiple named slots

Use the `select` attribute to direct elements into different slots:

```ts
@Component({
  selector: 'app-card-shell',
  template: `
    <article class="card">
      <header><ng-content select="[card-title]" /></header>
      <section><ng-content /></section>
      <footer><ng-content select="[card-actions]" /></footer>
    </article>
  `,
})
export class CardShellComponent {}
```

Parent usage:

```html
<app-card-shell>
  <h2 card-title>North Wind</h2>
  <p>A story about a changing town.</p>
  <button card-actions type="button">Save</button>
</app-card-shell>
```

The title and action match their attribute selectors. The paragraph goes into the default slot. Make slot selectors clear and stable because they are part of the component contract.

## Projected content keeps its parent context

The parent creates the projected content. Bindings inside that content use the parent's component state, even though the child chooses where the content appears:

```html
<app-panel>
  <h2>{{ book.title }}</h2>
</app-panel>
```

The expression `book.title` belongs to the parent template's context. Projection is not the same as creating a child component with new inputs. Use component inputs when the child should own its markup and accept structured data.

## Use `ngProjectAs` for a matching slot

If projected markup cannot carry the exact selector attribute, `ngProjectAs` can make Angular treat it as matching a slot selector:

```html
<app-card-shell>
  <h2 ngProjectAs="[card-title]">Reading plan</h2>
  <p>Read for twenty minutes.</p>
</app-card-shell>
```

Use this deliberately because it changes how the element is matched for projection. A direct marker attribute is usually easier to understand.

## Projection versus a child component

Choose content projection when the parent supplies arbitrary markup and the child supplies a shell or layout. Choose a child component when the repeated feature has its own data contract, behavior, and internal view.

```text
Projection: reusable panel + parent-provided heading and controls
Child component: reusable book card + structured book input and actions
```

## Common beginner mistakes

- **Expecting projected expressions to use the child's class:** they use the parent template context.
- **Forgetting a matching slot selector:** unmatched content may go to the default slot or not appear where expected.
- **Using projection for structured state:** use inputs when the child should render its own data-driven UI.
- **Trying to conditionally create `ng-content`:** projection slots are compile-time composition points; condition projected views with a wrapper or design a different API.
- **Using unclear slot marker names:** document attributes such as `card-title` as part of the component API.

## Quick questions with answers

1. **What does `<ng-content>` do?** It marks where parent-provided content appears.
2. **Who owns the projected markup?** The parent component supplies it.
3. **Which context do projected bindings use?** The context of the parent template that authored them.
4. **How do named slots match content?** A `select` selector on the slot matches projected elements.
5. **When is a child component better than projection?** When the repeated feature has its own structured data, behavior, and template.

## Exercises with solved answers

### Exercise 1: add a default slot

Make a panel display arbitrary content from its parent.

**Solution:** Put `<ng-content />` inside the panel template.

### Exercise 2: create a named header slot

Create a slot that accepts elements marked with `panel-heading`.

**Solution:**

```html
<ng-content select="[panel-heading]" />
```

### Exercise 3: identify the binding context

The parent passes `<p>{{ readerName }}</p>` into a child panel. Where must `readerName` be defined?

**Solution:** In the parent component class, because the parent authored the projected template content.

## Coding challenge: build a reusable confirmation panel

Create a panel with named slots for a title and actions, plus a default body slot. Show the parent markup with a heading, explanatory paragraph, and confirm button.

**Solved solution:**

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-confirmation-panel',
  template: `
    <section class="confirmation" aria-labelledby="confirmation-title">
      <h2 id="confirmation-title"><ng-content select="[panel-title]" /></h2>
      <div class="body"><ng-content /></div>
      <div class="actions"><ng-content select="[panel-actions]" /></div>
    </section>
  `,
})
export class ConfirmationPanelComponent {}
```

```html
<app-confirmation-panel>
  <span panel-title>Remove this book?</span>
  <p>This action removes the book from your list.</p>
  <button panel-actions type="button" (click)="confirmRemoval()">Remove</button>
</app-confirmation-panel>
```

The child owns the panel structure. The parent supplies the message and action, so the same shell can be reused for different confirmation content.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
