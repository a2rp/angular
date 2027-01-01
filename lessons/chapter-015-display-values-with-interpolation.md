# Chapter 015 - Display Values with Interpolation

| [Course home](../README.md) | Previous: [Chapter 014 - Organize Component Templates and Styles](./chapter-014-organize-component-templates-and-styles.md) | Next: [Chapter 016 - Bind DOM Properties Safely](./chapter-016-bind-dom-properties-safely.md) |

**Section:** Components, templates, and styling  
**Prerequisites:** Chapters 013 and 014.  
**Core idea:** Interpolation uses `{{ expression }}` to display a component value as text in an Angular template. Angular updates the rendered text when the value changes.

## Display a component property

```ts
@Component({
  selector: 'app-book-title',
  template: '<h1>{{ title }}</h1>',
})
export class BookTitleComponent {
  title = 'Small Worlds';
}
```

Angular evaluates `title` in the component context and writes its value as text inside the heading. Interpolation is useful for text content, labels, and simple textual expressions.

## Interpolate different values

```ts
export class BookSummaryComponent {
  title = 'North Wind';
  pageCount = 320;
  finished = false;
}
```

```html
<p>Title: {{ title }}</p>
<p>Pages: {{ pageCount }}</p>
<p>Finished: {{ finished ? 'Yes' : 'Not yet' }}</p>
```

Numbers and booleans are converted to text for display. For objects, choose a specific property such as `book.title`; printing a full object is rarely a useful user interface.

## Use small expressions

Angular template expressions allow simple calculations and conditional results:

```html
<p>Pages left: {{ totalPages - pagesRead }}</p>
<p>{{ isAvailable ? 'Available' : 'Checked out' }}</p>
<p>{{ firstName + ' ' + lastName }}</p>
```

Keep expressions readable. If formatting requires several steps or branching logic, calculate a value in the component or a computed signal and display the result:

```ts
fullName = computed(() => `${this.firstName()} ${this.lastName()}`.trim());
```

```html
<p>{{ fullName() }}</p>
```

## Read signal values in templates

Signals are functions that return their current value. Read a signal by calling it:

```ts
title = signal('North Wind');
```

```html
<h1>{{ title() }}</h1>
```

If you write `{{ title }}` instead of `{{ title() }}`, the template refers to the signal function rather than the value it contains. This is a frequent source of confusing output.

## Interpolation treats content as text

Interpolation is for text. Angular escapes text values so a string containing markup is displayed rather than executed as HTML:

```ts
notice = '<strong>Read this</strong>';
```

```html
<p>{{ notice }}</p>
```

The browser shows the angle-bracket text. Do not use a raw HTML rendering path just to make text appear bold. Prefer ordinary template elements and bindings. Security-specific guidance appears later in the course.

## Interpolation is not for every binding

Interpolation creates text. To set a DOM property, such as an image source or a disabled state, use property binding with square brackets. To respond to an event, use event binding with parentheses. The next chapter introduces property binding.

```html
<p>{{ message }}</p>
<img [src]="coverUrl" alt="Book cover">
<button type="button" (click)="save()">Save</button>
```

Use the binding form that communicates the intent of the value.

## Common beginner mistakes

- **Forgetting to call a signal:** use `{{ count() }}` for a signal value.
- **Putting complex business logic in the template:** derive a named value in the component.
- **Expecting interpolation to set an attribute or property:** use property binding when controlling a DOM property.
- **Printing a whole object:** display meaningful fields such as `book.title` and `book.author`.
- **Assuming text interpolation executes HTML:** it renders text safely; use semantic template markup instead.

## Quick questions with answers

1. **What syntax displays a value as text?** `{{ expression }}`.
2. **How do you interpolate a signal's value?** Call it, for example `{{ count() }}`.
3. **Is interpolation appropriate for an image source?** No. Use property binding such as `[src]="coverUrl"`.
4. **What happens if a string contains HTML tags?** Interpolation displays the string as text rather than interpreting it as markup.
5. **Where should complex formatting logic live?** In a named component method or a derived value such as a computed signal.

## Exercises with solved answers

### Exercise 1: display a nested field

Given `book = { title: 'North Wind', author: 'Mira Stone' }`, show the author's name.

**Solution:**

```html
<p>{{ book.author }}</p>
```

### Exercise 2: show a status label

Display `Complete` when `finished` is true and `In progress` otherwise.

**Solution:**

```html
<p>{{ finished ? 'Complete' : 'In progress' }}</p>
```

### Exercise 3: fix a signal interpolation

The class defines `total = signal(4)`, but the template shows `{{ total }}`. Correct it.

**Solution:**

```html
<p>{{ total() }}</p>
```

## Coding challenge: create a book summary

Create a component with a book title, author, and page count. Render a heading and a complete sentence with interpolation.

**Solved solution:**

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-book-summary',
  template: `
    <article>
      <h1>{{ title }}</h1>
      <p>Written by {{ author }} and {{ pageCount }} pages long.</p>
    </article>
  `,
})
export class BookSummaryComponent {
  title = 'Small Worlds';
  author = 'Mira Stone';
  pageCount = 280;
}
```

The template reads three class properties and displays them as text. The following lesson explains how to bind values to DOM properties instead of text nodes.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
