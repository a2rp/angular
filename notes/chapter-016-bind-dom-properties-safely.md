# Chapter 016 - Bind DOM Properties Safely

| [Course home](../README.md) | Previous: [Chapter 015 - Display Values with Interpolation](./chapter-015-display-values-with-interpolation.md) | Next: [Chapter 017 - Respond to User Actions with Event Binding](./chapter-017-respond-to-user-actions-with-event-binding.md) |

**Section:** Components, templates, and styling  
**Prerequisites:** Chapters 013 to 015.  
**Core idea:** Property binding uses square brackets to set a DOM property from component state. It keeps values dynamic and is preferable to manually constructing markup strings.

## Bind a DOM property

```ts
export class BookCoverComponent {
  coverUrl = '/images/north-wind.jpg';
  coverDescription = 'Cover of North Wind';
}
```

```html
<img [src]="coverUrl" [alt]="coverDescription">
```

The brackets mean Angular evaluates the expression and assigns the result to the element's `src` and `alt` properties. Without brackets, `src="coverUrl"` would be the literal string `coverUrl`.

## Bind booleans and values

Property binding is useful for boolean properties such as `disabled`:

```ts
canSubmit = false;
```

```html
<button type="submit" [disabled]="!canSubmit">Save</button>
```

When `canSubmit` is false, `disabled` becomes true. Use the actual boolean value, not the string `'false'`.

```html
<progress [value]="pagesRead" [max]="totalPages"></progress>
<input [value]="searchText">
<button [disabled]="isSaving">{{ isSaving ? 'Saving...' : 'Save' }}</button>
```

For a signal, call it in the template: `[disabled]="isSaving()"`.

## Property binding and interpolation

Interpolation is usually for text content. Property binding is for a DOM property:

```html
<p>{{ title }}</p>
<img [src]="coverUrl" [alt]="title">
```

Angular can also interpolate some attribute values, but property binding clearly expresses that the result should be assigned as a property. Use the syntax that communicates the intent and follows the element's API.

## Bind an attribute when there is no matching property

Most bindings set a DOM property. Some values are HTML attributes and need the `attr.` prefix:

```html
<button [attr.aria-label]="buttonDescription">Save</button>
<td [attr.colspan]="columnCount">Reading status</td>
```

Accessibility attributes such as ARIA labels are attributes. If the binding value is `null`, Angular removes the attribute. Prefer native HTML properties when they express the behavior, and use `attr.` when you need an actual attribute.

## Bind common classes and styles

Class and style bindings have dedicated forms, covered in depth in a later lesson:

```html
<p [class.is-finished]="book.finished">{{ book.title }}</p>
<div [style.width.%]="progressPercent"></div>
```

The value stays in component state, and Angular updates the DOM when the value changes. Avoid building a large style string in the component.

## Security and trust

Angular applies security handling to many template bindings. Still, do not assume every string is safe simply because it came from your app. Validate external data, use trusted URL sources, and avoid bypassing Angular's built-in security without a specific reviewed reason. Security topics later explain safe handling in more detail.

## Common beginner mistakes

- **Forgetting square brackets:** `src="coverUrl"` is a literal value, while `[src]="coverUrl"` reads component state.
- **Binding a string to a boolean:** use `true` or `false`, not `'false'`.
- **Using interpolation for an element property:** prefer `[disabled]`, `[src]`, or the relevant property binding.
- **Binding an ARIA value as a property:** use `[attr.aria-label]` when an attribute binding is needed.
- **Setting arbitrary HTML through a binding:** keep rendering declarative and follow Angular's security model.

## Quick questions with answers

1. **What do square brackets mean?** Evaluate the expression and bind its value to a property.
2. **How do you disable a button based on state?** Use `[disabled]="condition"`.
3. **How do you bind an ARIA label?** Use an attribute binding such as `[attr.aria-label]="description"`.
4. **What is the difference between `src="coverUrl"` and `[src]="coverUrl"`?** The first is literal text; the second evaluates the component property.
5. **Should a disabled binding use the string `'false'`?** No. Use a boolean expression.

## Exercises with solved answers

### Exercise 1: bind an image description

The component has `description = 'Book cover'`. Bind it to the image alt property.

**Solution:**

```html
<img [alt]="description">
```

### Exercise 2: disable while saving

The component has `isSaving: boolean`. Disable the button when a save is underway.

**Solution:**

```html
<button type="button" [disabled]="isSaving">Save</button>
```

### Exercise 3: fix a literal binding

`<img src="coverUrl">` should use the value of the component property. Correct the markup.

**Solution:**

```html
<img [src]="coverUrl" alt="Book cover">
```

## Coding challenge: add a bound progress display

Create component state for 45 pages read out of 120 pages. Bind it to a progress element and show a disabled button when all pages are read.

**Solved solution:**

```ts
export class ReadingProgressComponent {
  pagesRead = 45;
  totalPages = 120;

  get finished(): boolean {
    return this.pagesRead >= this.totalPages;
  }
}
```

```html
<label for="reading-progress">Reading progress</label>
<progress id="reading-progress" [value]="pagesRead" [max]="totalPages"></progress>
<button type="button" [disabled]="finished">Mark next page</button>
```

The progress element receives numeric properties, while the button receives a boolean. In a larger reactive component, `finished` can be a computed signal instead of a getter.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
