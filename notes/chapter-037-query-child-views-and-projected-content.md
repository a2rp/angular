# Chapter 037 - Query Child Views and Projected Content

| [Course home](../README.md) | Previous: [Chapter 036 - Compose Components with Content Projection](./chapter-036-compose-components-with-content-projection.md) | Next: [Chapter 038 - Use Component Lifecycle Hooks Deliberately](./chapter-038-use-component-lifecycle-hooks-deliberately.md) |

**Section:** Component composition and reactivity  
**Prerequisites:** Chapters 013 and 036.  
**Core idea:** Angular queries let a component find child elements or components in its own view, or find content projected by a parent. Signal query results update when the matching view changes.

## Query a child in the component's own view

Use `viewChild` when component code needs an element or child component declared in its template:

```ts
import { Component, ElementRef, viewChild } from '@angular/core';

@Component({
  selector: 'app-search-box',
  template: `
    <label for="search">Search books</label>
    <input #searchInput id="search">
    <button type="button" (click)="focusSearch()">Focus search</button>
  `,
})
export class SearchBoxComponent {
  private searchInput = viewChild.required<ElementRef<HTMLInputElement>>('searchInput');

  focusSearch(): void {
    this.searchInput().nativeElement.focus();
  }
}
```

The local template reference `#searchInput` is the query target. `ElementRef` provides access to the native element. Use direct DOM access only when a framework binding cannot express the behavior, such as moving keyboard focus.

## Query a child component

A query can locate a child component instance as well as an element:

```ts
private childCard = viewChild(BookCardComponent);
```

The result is optional when the child might not be present. Read it as a signal with `this.childCard()`. Avoid using a query as the normal communication path between parent and child. Inputs and outputs make data flow clearer. Queries are intended for coordination such as focus, measurement, or working with a child API that the parent truly needs.

## Query projected content

Use `contentChild` or `contentChildren` for content provided by the parent through `<ng-content>`:

```ts
import { Component, contentChild } from '@angular/core';

@Component({
  selector: 'app-panel-shell',
  template: '<section><ng-content /></section>',
})
export class PanelShellComponent {
  heading = contentChild(PanelHeadingComponent);
}
```

The parent might provide a `PanelHeadingComponent`. Content queries look through projected content, not through the component's own template. `contentChildren` returns a collection when multiple matches are expected.

## Optional and required query results

Use an optional query when conditional rendering or projection can omit the target:

```ts
private helpButton = viewChild<ElementRef<HTMLButtonElement>>('helpButton');

openHelp(): void {
  this.helpButton()?.nativeElement.focus();
}
```

Use `viewChild.required` only when the element is guaranteed to exist in the component view. If the element can be inside an `@if` branch, the result can be absent and should be handled as such.

## Query updates and lifecycle

Signal queries reflect changes to the view, including embedded views that appear or disappear. Read query results when needed instead of storing a stale reference. Decorator-based APIs such as `@ViewChild` and `@ContentChild` appear in existing code; signal query functions are the current style in modern Angular projects.

## Avoid broad DOM manipulation

Queries do not mean a component should manually construct or rearrange its DOM. Angular controls rendering. Use query results for focused operations such as calling `.focus()` or measuring an element. For style changes, prefer classes, host bindings, and CSS. Direct mutation can make state diverge from the template and interfere with server rendering.

## Common beginner mistakes

- **Using a view query for projected content:** use content queries for parent-provided content.
- **Assuming an optional query always exists:** handle `undefined` or use a required query only when guaranteed.
- **Using queries for ordinary parent-child data:** use inputs, outputs, or a service.
- **Accessing an element before it exists:** conditional views can change query results over time.
- **Changing the DOM structure manually:** let Angular render from state and templates.

## Quick questions with answers

1. **Which query looks inside a component's own template?** `viewChild` or `viewChildren`.
2. **Which query looks at content supplied by a parent?** `contentChild` or `contentChildren`.
3. **What does a signal query return?** A reactive query result that can be read by calling it.
4. **When is direct access to `nativeElement` reasonable?** For a focused browser task such as keyboard focus, when a normal binding is insufficient.
5. **Should a parent query a child just to read its title input?** No. The parent already owns that value and should use normal data flow.

## Exercises with solved answers

### Exercise 1: choose the query type

A component needs to focus an input defined in its own template. Which query family fits?

**Solution:** Use `viewChild` to query the input by its template reference.

### Exercise 2: choose a content query

A panel needs to find a heading component supplied between its tags by the parent. Which query family fits?

**Solution:** Use `contentChild` or `contentChildren`, depending on whether one or many headings are supported.

### Exercise 3: handle a conditional element

An input is inside `@if (editing)`. Should its query be required?

**Solution:** No. The input is absent while editing is false, so use an optional query and check the result before accessing it.

## Coding challenge: focus a conditional editor

Create a component that displays an Edit button, shows a labeled input after the button is clicked, and focuses the input when it becomes available.

**Solved solution:**

```ts
import { Component, ElementRef, signal, viewChild } from '@angular/core';

@Component({
  selector: 'app-title-editor',
  template: `
    <button type="button" (click)="startEditing()">Edit title</button>
    @if (editing()) {
      <label for="title">New title</label>
      <input #titleInput id="title" [value]="title()">
    }
  `,
})
export class TitleEditorComponent {
  title = signal('North Wind');
  editing = signal(false);
  private titleInput = viewChild<ElementRef<HTMLInputElement>>('titleInput');

  startEditing(): void {
    this.editing.set(true);
    setTimeout(() => this.titleInput()?.nativeElement.focus());
  }
}
```

In a production implementation, prefer Angular's render lifecycle utilities over arbitrary timers when coordinating focus after a view update. The optional query is necessary because the input exists only while editing. The test should verify keyboard focus and the absence case.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
