# Chapter 033 - Validate, Alias, and Transform Component Inputs

| [Course home](../README.md) | Previous: [Chapter 032 - Understand Component Inputs and Outputs](./chapter-032-understand-component-inputs-and-outputs.md) | Next: [Chapter 034 - Emit Typed Events with Component Outputs](./chapter-034-emit-typed-events-with-component-outputs.md) |

**Section:** Component composition and reactivity  
**Prerequisites:** Chapter 032.  
**Core idea:** Signal inputs can be required, given public template aliases, or normalized with pure transform functions. Strong input contracts make reusable components easier to use correctly.

## Mark a value as required

Use `input.required<T>()` when a component cannot work without a value:

```ts
import { Component, input } from '@angular/core';

@Component({
  selector: 'app-book-heading',
  template: '<h2>{{ title() }}</h2>',
})
export class BookHeadingComponent {
  title = input.required<string>();
}
```

The parent must provide the value:

```html
<app-book-heading [title]="book.title" />
```

Angular's template type checker reports a missing required input in a statically checked template. It does not validate arbitrary values received from a server at runtime.

## Give an input a default value

Use a default when the component has a sensible behavior without a parent binding:

```ts
size = input<'small' | 'medium' | 'large'>('medium');
```

The input's signal value is read by calling it: `size()`. The parent can override the default:

```html
<app-book-cover size="large" />
```

For values derived from JavaScript expressions, use property binding:

```html
<app-book-cover [size]="selectedSize()" />
```

## Add a public alias

An alias changes the input name in templates while retaining the internal class property name:

```ts
title = input.required<string>({ alias: 'bookTitle' });
```

```html
<app-book-heading [bookTitle]="book.title" />
```

Aliases can help preserve a public API during a rename, but avoid creating a different name for every input without a clear reason. Consistent names are easier to discover.

## Normalize primitive attribute values

Static HTML attributes are strings. Angular provides transforms for common boolean and numeric inputs:

```ts
import { booleanAttribute, Component, input, numberAttribute } from '@angular/core';

@Component({
  selector: 'app-book-card',
  template: `
    <p>{{ copies() }} copies</p>
    @if (featured()) {
      <strong>Featured</strong>
    }
  `,
})
export class BookCardComponent {
  copies = input(1, { transform: numberAttribute });
  featured = input(false, { transform: booleanAttribute });
}
```

Both forms can then be used:

```html
<app-book-card copies="4" featured />
<app-book-card [copies]="availableCopies" [featured]="isFeatured" />
```

`numberAttribute` converts a string-like value to a number. `booleanAttribute` maps the presence of a static attribute to true and its absence to false, while property binding can provide a boolean expression. Test how empty and invalid values are handled for the desired input.

## Write a custom transform carefully

A transform function should be pure and predictable:

```ts
function normalizeLabel(value: string | null | undefined): string {
  return value?.trim() ?? '';
}

label = input('', { transform: normalizeLabel });
```

The transform parameter type can accept a wider set of values than the input's resulting type. A transform should not fetch data, mutate shared state, or depend on the current time.

## Do not confuse transforms with validation

A transform changes or normalizes a value. Validation decides whether the value is allowed. For example, converting `'12'` into `12` is a transform, while rejecting a negative page count is validation. Validate user and server data at the appropriate boundary.

## Common beginner mistakes

- **Using a required input where a default is sensible:** required contracts should reflect genuine needs.
- **Assuming a required input validates server data:** it only checks Angular template usage.
- **Treating static attributes as typed expressions:** use transforms or property binding.
- **Using transforms for business rules:** keep transforms pure and focused on input normalization.
- **Overusing aliases:** stable, predictable public names are easier for parent components.

## Quick questions with answers

1. **How do you define a required signal input?** `input.required<T>()`.
2. **What does an alias change?** The public template binding name, not the internal property name.
3. **Which transform helps convert a string attribute to a number?** `numberAttribute`.
4. **Does a transform validate that a value is allowed?** Not necessarily. Normalization and validation are separate concerns.
5. **Can a required input prove that a server response has the right shape?** No. Runtime data must be checked separately.

## Exercises with solved answers

### Exercise 1: define a required id

Create a required numeric input named `bookId`.

**Solution:**

```ts
bookId = input.required<number>();
```

### Exercise 2: use a boolean attribute

Define a boolean `compact` input that accepts a static `compact` attribute.

**Solution:**

```ts
compact = input(false, { transform: booleanAttribute });
```

### Exercise 3: alias an input

Keep the internal field `title` but expose it to templates as `heading`.

**Solution:**

```ts
title = input.required<string>({ alias: 'heading' });
```

## Coding challenge: design a safe book-cover input API

Create a component with a required title, a default size, and a numeric page count that can be supplied as a static attribute. Display all three values.

**Solved solution:**

```ts
import { Component, input, numberAttribute } from '@angular/core';

@Component({
  selector: 'app-book-cover',
  template: `
    <article [class]="'cover cover-' + size()">
      <h2>{{ title() }}</h2>
      <p>{{ pages() }} pages</p>
    </article>
  `,
})
export class BookCoverComponent {
  title = input.required<string>();
  size = input<'small' | 'medium' | 'large'>('medium');
  pages = input(1, { transform: numberAttribute });
}
```

```html
<app-book-cover title="North Wind" size="large" pages="320" />
```

The required title communicates a real dependency, the size input has a useful default, and the numeric transform supports an attribute value. Production code should also handle or validate invalid page counts.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
