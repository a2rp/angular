# Chapter 023 - Defer Non-Critical Views with Lazy Template Loading

| [Course home](../README.md) | Previous: [Chapter 022 - Handle Empty, Loading, and Conditional Template States](./chapter-022-handle-empty-loading-and-conditional-template-states.md) | Next: [Chapter 024 - Scope Component CSS with Encapsulation](./chapter-024-scope-component-css-with-encapsulation.md) |

**Section:** Components, templates, and styling  
**Prerequisites:** Chapters 013 and 020.  
**Core idea:** A `@defer` block postpones loading eligible components, directives, and pipes until they are needed. This can reduce the JavaScript required for the initial view.

## Defer an optional view

Suppose a page has a large review panel that appears below the main book details. It does not need to load before the user sees the page:

```html
<h1>{{ bookTitle }}</h1>
<p>{{ summary }}</p>

@defer {
  <app-review-panel />
} @placeholder {
  <p>Reviews appear when this section loads.</p>
}
```

Angular can place eligible dependencies inside the deferred block into separately loaded code. The placeholder appears before the deferred content loads. `@placeholder` content is optional, but a helpful placeholder improves the experience.

## Control when loading begins

An interaction can trigger the block:

```html
<button #showReviews type="button">Show reviews</button>

@defer (on interaction(showReviews)) {
  <app-review-panel />
} @placeholder {
  <p>Choose Show reviews to load this section.</p>
}
```

Other triggers can include viewport visibility, a timer, or an idle browser. Choose a trigger based on how the user reaches the content. Use viewport loading for below-the-fold content and interaction loading for optional panels.

```html
@defer (on viewport) {
  <app-related-books />
} @placeholder {
  <div class="related-placeholder" aria-hidden="true"></div>
}
```

## Show loading and error states

```html
@defer (on viewport; prefetch on idle) {
  <app-recommendations />
} @placeholder (minimum 300ms) {
  <p>Recommendations will load below.</p>
} @loading (after 100ms; minimum 300ms) {
  <p aria-live="polite">Loading recommendations...</p>
} @error {
  <p role="alert">Recommendations could not be loaded.</p>
}
```

`@loading` can appear while dependencies download. `@error` is shown if the deferred dependency fails to load. Prefetching can begin before the main trigger so later content becomes available sooner. Use these options only when they improve the user experience; unnecessary prefetching can increase network use.

## Know which dependencies can be deferred

Dependencies used inside a deferred block need to be eligible for code splitting. Standalone components, directives, and pipes are designed to be imported directly and are the most straightforward candidates. A dependency referenced eagerly elsewhere in the same file may be loaded with the main code instead.

```ts
@Component({
  selector: 'app-book-page',
  imports: [ReviewPanelComponent],
  template: `
    @defer {
      <app-review-panel />
    }
  `,
})
export class BookPageComponent {}
```

Check the production build output and network requests to confirm that the code was split as expected. A development build alone is not a reliable measure of final chunking.

## `@defer` and route lazy loading solve different scopes

Route lazy loading separates code at navigation boundaries. A defer block separates optional parts within a page. Many apps benefit from both: load the page when its route is opened, then load a heavy chart when the user scrolls to it.

## Common beginner mistakes

- **Deferring the main content:** the primary information should usually render immediately.
- **Providing no placeholder:** users may not know that more content is available.
- **Prefetching everything:** prefetch only content likely to be needed.
- **Expecting every dependency to split:** check whether it is also used eagerly elsewhere.
- **Skipping build verification:** inspect a production build and the browser network panel.

## Quick questions with answers

1. **What is the main purpose of `@defer`?** Delay eligible view dependencies until a trigger or condition requires them.
2. **What does `@placeholder` render?** Content displayed before the deferred view loads.
3. **What does `@loading` render?** Content displayed while deferred dependencies are loading.
4. **When is viewport loading useful?** For optional content below the initial visible area.
5. **How do route lazy loading and `@defer` differ?** Routes split page-level code; `@defer` can split optional content within a page.

## Exercises with solved answers

### Exercise 1: defer a chart until visible

Write a block that loads `app-reading-chart` when the block enters the viewport and shows a short placeholder first.

**Solution:**

```html
@defer (on viewport) {
  <app-reading-chart />
} @placeholder {
  <p>Reading chart will load here.</p>
}
```

### Exercise 2: choose a trigger

A large editor is optional and should load only after the user presses an Edit button. Which trigger fits?

**Solution:** Use an interaction trigger connected to the Edit button.

### Exercise 3: verify code splitting

What should you inspect to confirm a deferred component is not part of the initial production chunk?

**Solution:** Inspect production build output and the browser's network requests while opening the page and triggering the deferred block.

## Coding challenge: defer an optional notes panel

Create a button and defer a notes component until the user activates the button. Show a placeholder, loading message, and error message.

**Solved solution:**

```html
<button #openNotes type="button">Open notes</button>

@defer (on interaction(openNotes)) {
  <app-notes-panel />
} @placeholder {
  <p>Open the notes panel when you need it.</p>
} @loading {
  <p aria-live="polite">Opening notes...</p>
} @error {
  <p role="alert">The notes panel could not load.</p>
}
```

The notes panel is kept out of the initial view until the button interaction. In a real project, confirm that its component is eligible for deferral and that the production build creates a separate chunk.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
