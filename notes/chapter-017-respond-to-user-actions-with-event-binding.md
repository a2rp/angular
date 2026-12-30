# Chapter 017 - Respond to User Actions with Event Binding

| [Course home](../README.md) | Previous: [Chapter 016 - Bind DOM Properties Safely](./chapter-016-bind-dom-properties-safely.md) | Next: [Chapter 018 - Connect View and State with Two-Way Binding](./chapter-018-connect-view-and-state-with-two-way-binding.md) |

**Section:** Components, templates, and styling  
**Prerequisites:** Chapters 013 to 016.  
**Core idea:** Event binding uses parentheses to listen for a DOM event and call a component expression. It connects a user action to application behavior.

## Listen for a click

```ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-like-button',
  template: `
    <p>{{ likes() }} likes</p>
    <button type="button" (click)="addLike()">Like</button>
  `,
})
export class LikeButtonComponent {
  likes = signal(0);

  addLike(): void {
    this.likes.update((value) => value + 1);
  }
}
```

The syntax `(click)="addLike()"` registers an event handler. When the user activates the native button with a mouse or keyboard, Angular calls the method. The method changes state, and the template reflects the new value.

## Handle other DOM events

Use the event name that matches the element and desired interaction:

```html
<input (input)="updateSearch($event)">
<select (change)="chooseSortOrder($event)">
  <option value="title">Title</option>
  <option value="author">Author</option>
</select>
<button type="button" (focus)="showHelp()">Help</button>
```

For text input, the event's target is typed by the browser as an EventTarget, so TypeScript may require narrowing or a template reference. Avoid passing loosely typed event values throughout an app.

```ts
updateSearch(event: Event): void {
  const input = event.target;
  if (input instanceof HTMLInputElement) {
    this.searchText.set(input.value);
  }
}
```

This direct target handling is useful to understand, but Angular forms and template references can provide more structured input handling for larger features.

## Pass the event object

Angular provides the event as `$event`:

```html
<button type="button" (click)="describeClick($event)">Inspect event</button>
```

```ts
describeClick(event: MouseEvent): void {
  console.log(event.type, event.clientX, event.clientY);
}
```

Use `$event` only when needed. A simple button should usually call a named method without passing an event object.

## Keep the method focused

The template should show what event calls what action. Put multi-step logic in a method with a clear name:

```html
<button type="button" (click)="archiveSelectedBook()">Archive</button>
```

```ts
archiveSelectedBook(): void {
  const selectedId = this.selectedBookId();
  if (selectedId === null) return;
  this.bookService.archive(selectedId);
}
```

Keep the event expression short. A named method can be unit tested and gives the template a readable intent.

## Use native controls for accessible interaction

Native buttons, inputs, selects, and links provide expected keyboard behavior. Prefer them over clickable generic elements. If a button action may take time, update its disabled state and provide a status message. Do not rely on color alone to communicate a result.

```html
<button type="button" (click)="save()" [disabled]="saving()">
  {{ saving() ? 'Saving...' : 'Save' }}
</button>
<p aria-live="polite">{{ statusMessage() }}</p>
```

## Common beginner mistakes

- **Using `click="method()"`:** use Angular's `(click)` event binding syntax.
- **Calling a method immediately:** `(click)="save()"` is evaluated when the event occurs, not during initial template setup.
- **Putting long logic in the template:** call a focused method instead.
- **Using a clickable `<div>` instead of a button:** native controls support keyboard interaction.
- **Trusting event target types without checking:** narrow the target before accessing element-specific properties.

## Quick questions with answers

1. **What do parentheses mean in `(click)`?** They declare an event listener.
2. **How can you access the browser event?** Use the `$event` template variable.
3. **When should `$event` be omitted?** When the method does not need event details.
4. **Why prefer a native button?** It provides built-in keyboard and accessibility behavior.
5. **Where should multi-step event logic live?** In a named component method or appropriate service.

## Exercises with solved answers

### Exercise 1: add a click handler

Make a button call `resetSearch()` when clicked.

**Solution:**

```html
<button type="button" (click)="resetSearch()">Clear search</button>
```

### Exercise 2: read an input value safely

Write a handler that accepts an `Event`, checks that its target is an input element, and logs the value.

**Solution:**

```ts
onInput(event: Event): void {
  if (event.target instanceof HTMLInputElement) {
    console.log(event.target.value);
  }
}
```

### Exercise 3: explain an event flow

What happens after `(click)="addLike()"` is activated when `addLike` updates a signal?

**Solution:** The event invokes the method, the method updates the signal, and Angular refreshes the template bindings that read that signal.

## Coding challenge: implement a reading progress control

Create a component with a page number starting at zero. Add and Reset buttons. The Add button should not increase beyond the total page count.

**Solved solution:**

```ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-page-progress',
  template: `
    <p>Page {{ page() }} of {{ totalPages }}</p>
    <button type="button" (click)="addPage()" [disabled]="page() >= totalPages">
      Add page
    </button>
    <button type="button" (click)="reset()">Reset</button>
  `,
})
export class PageProgressComponent {
  totalPages = 12;
  page = signal(0);

  addPage(): void {
    this.page.update((current) => Math.min(current + 1, this.totalPages));
  }

  reset(): void {
    this.page.set(0);
  }
}
```

The click events call small methods. The bound disabled property prevents an invalid extra increment, and the method also clamps the value so the state remains valid.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
