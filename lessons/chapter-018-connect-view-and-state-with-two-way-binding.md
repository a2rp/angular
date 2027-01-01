# Chapter 018 - Connect View and State with Two-Way Binding

| [Course home](../README.md) | Previous: [Chapter 017 - Respond to User Actions with Event Binding](./chapter-017-respond-to-user-actions-with-event-binding.md) | Next: [Chapter 019 - Use Template Expressions and Local References](./chapter-019-use-template-expressions-and-local-references.md) |

**Section:** Components, templates, and styling  
**Prerequisites:** Chapters 015 to 017.  
**Core idea:** Two-way binding keeps a view value and component state synchronized. Angular's familiar syntax is `[(...)]`, sometimes called banana-in-a-box because the parentheses are inside square brackets.

## Understand the two directions

Property binding sends a value from the component to the view. Event binding sends a user action from the view back to the component. Two-way binding combines both directions for a value that is edited in the interface.

```text
component value -> input property
user edits input -> component value changes
```

This is convenient for simple editable values. For complex forms, validation, and submission workflows, Angular's forms APIs provide a more structured model.

## Use `ngModel` in a standalone component

`ngModel` is provided by Angular's forms package. A standalone component needs to import `FormsModule`:

```ts
import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-name-editor',
  imports: [FormsModule],
  template: `
    <label for="display-name">Display name</label>
    <input id="display-name" [(ngModel)]="displayName">
    <p>Hello, {{ displayName || 'reader' }}.</p>
  `,
})
export class NameEditorComponent {
  displayName = '';
}
```

When a learner types in the input, `displayName` changes and the paragraph updates. If the component value changes, the input reflects the new value. The label connects to the input using its `id`.

## The syntax is shorthand

Two-way binding can be understood as a property binding plus a matching change event:

```html
<input
  [ngModel]="displayName"
  (ngModelChange)="displayName = $event">
```

The shorthand is easier to read:

```html
<input [(ngModel)]="displayName">
```

Use the matching property and event names. For a component's own two-way API, Angular's `model()` feature is a different pattern and is covered later.

## Avoid putting a standalone `ngModel` input in a form without a name

Inside a template-driven form, controls generally need a `name` so the form can register them:

```html
<form>
  <label for="nickname">Nickname</label>
  <input id="nickname" name="nickname" [(ngModel)]="nickname">
</form>
```

For a standalone control inside a form, you can configure it not to register with the parent form, but use that intentionally. The forms chapters explain form registration and validation in detail.

## When two-way binding is a good fit

Two-way binding works well for a small editor, a search value, or a simple preference. It can hide how state changes, so avoid making every component field two-way bound. For complex forms, prefer typed reactive forms or the appropriate form approach for the project.

```html
<label for="search">Search books</label>
<input id="search" [(ngModel)]="searchText">
<p>Searching for: {{ searchText || 'anything' }}</p>
```

## Common beginner mistakes

- **Using `[(ngModel)]` without importing `FormsModule`:** add the forms module to the component imports or owning module.
- **Forgetting the label:** connect a label to the input.
- **Using two-way binding for every value:** keep state flow intentional and visible.
- **Forgetting `name` in a template-driven form:** named controls register with their parent form.
- **Confusing component model inputs with `ngModel`:** model inputs define a child component API; `ngModel` is a form control directive.

## Quick questions with answers

1. **What does `[(ngModel)]` do?** It synchronizes an input value with a component property.
2. **Which module provides `ngModel`?** `FormsModule` from `@angular/forms`.
3. **What does two-way binding combine?** A property binding and its corresponding change event.
4. **Do template-driven form controls usually need a `name`?** Yes, to register with the parent form.
5. **Is two-way binding the best choice for a large complex form?** Usually not; reactive forms provide explicit structure and validation control.

## Exercises with solved answers

### Exercise 1: add a two-way input

The component defines `searchText = ''`. Create a labeled search field that updates this property.

**Solution:**

```html
<label for="book-search">Search books</label>
<input id="book-search" name="search" [(ngModel)]="searchText">
```

The component must import `FormsModule`.

### Exercise 2: expand the shorthand

Write the property and event bindings equivalent to `[(ngModel)]="nickname"`.

**Solution:**

```html
<input [ngModel]="nickname" (ngModelChange)="nickname = $event">
```

### Exercise 3: select the right form approach

A form has nested groups, dynamic validation, and many fields. Should you choose a single `ngModel` binding for each field or investigate reactive forms?

**Solution:** Investigate typed reactive forms. They make the form structure and validation logic explicit and are easier to test for complex workflows.

## Coding challenge: live book-title preview

Create a standalone component that lets a user edit a book title and immediately shows a preview. Provide a label and a fallback message for an empty value.

**Solved solution:**

```ts
import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-title-preview',
  imports: [FormsModule],
  template: `
    <label for="book-title">Book title</label>
    <input id="book-title" name="title" [(ngModel)]="title">
    <p aria-live="polite">Preview: {{ title.trim() || 'Untitled book' }}</p>
  `,
})
export class TitlePreviewComponent {
  title = '';
}
```

The input updates the class property, and interpolation displays its latest value. For more elaborate validation, move to a form model instead of growing this simple example indefinitely.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
