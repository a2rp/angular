# Chapter 006 - Review HTML and CSS for Angular Templates

| [Course home](../README.md) | Previous: [Chapter 005 - Build a TypeScript Foundation](./chapter-005-build-a-typescript-foundation.md) | Next: [Chapter 007 - Install Node.js, npm, and Development Tools](./chapter-007-install-node-js-npm-and-development-tools.md) |

**Section:** Start here and setup  
**Prerequisites:** Basic HTML and CSS. Chapter 003 reviewed browser structure.  
**Core idea:** Angular templates are HTML enhanced with bindings. Valid semantic markup, clear labels, and well-scoped CSS make Angular screens easier to use and maintain.

## Use HTML for meaning

Choose an HTML element for its purpose. A heading describes a section. A button performs an action. An anchor navigates. A label names a form control. Semantic HTML gives browsers and assistive technologies useful information without extra code.

```html
<main>
  <h1>Reading list</h1>
  <section aria-labelledby="currently-reading">
    <h2 id="currently-reading">Currently reading</h2>
    <ul>
      <li>Small Worlds</li>
    </ul>
  </section>
  <button type="button">Add a book</button>
</main>
```

Use one clear page heading, then headings that describe nested sections. Do not choose an element only because its default visual appearance looks convenient. CSS controls appearance; HTML communicates structure.

## Forms need labels and useful controls

Connect a label to an input using matching `for` and `id` values. Give buttons an explicit type so a button inside a form does not submit accidentally.

```html
<label for="book-title">Book title</label>
<input id="book-title" name="title" required>
<button type="submit">Save book</button>
<button type="button">Cancel</button>
```

The input's `name` helps identify its value in form data. Native attributes such as `required`, `minlength`, and `type="email"` provide basic browser validation. Angular forms add application-level state and validation messages later.

## Angular adds template syntax to HTML

The markup remains HTML, with Angular expressions and bindings inserted where needed:

```html
<article class="book-card">
  <h2>{{ book.title }}</h2>
  <p>{{ book.pages }} pages</p>
  <button type="button" (click)="markFinished(book.id)">
    Mark finished
  </button>
</article>
```

The HTML defines the card. Interpolation displays values. The click binding calls component behavior. Prefer semantic elements and normal attributes wherever possible.

## CSS controls visual presentation

CSS rules have a selector and declarations. A class selector is a useful way to apply a component style to a group of elements:

```css
.book-card {
  display: grid;
  gap: 0.5rem;
  border: 1px solid #cbd5e1;
  border-radius: 0.75rem;
  padding: 1rem;
}

.book-card h2 {
  margin: 0;
}
```

Use layout systems such as flexbox and grid for layout. Prefer relative units such as `rem` for spacing and type scales. Keep contrast readable and ensure focused interactive controls have a visible focus style.

## Component styles and global styles

An Angular component can declare a style file or inline styles in its metadata. Component styles are scoped by Angular's default encapsulation behavior. Global styles are appropriate for shared page rules, fonts, resets, and design tokens.

```css
/* Global styles */
:root {
  --color-accent: #2457a7;
  --space-card: 1rem;
}

/* Component styles */
.book-card {
  border-color: var(--color-accent);
  padding: var(--space-card);
}
```

Use a consistent naming pattern for classes. Avoid extremely broad selectors that unintentionally affect unrelated controls.

## Responsive layout and keyboard use

Design the layout to work in narrow and wide viewports. A small grid can collapse to one column:

```css
.book-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr));
  gap: 1rem;
}
```

Test interfaces without a mouse. Use Tab to move through interactive elements and Enter or Space to activate them. Native buttons and links already support expected keyboard behavior. Avoid replacing them with clickable `<div>` elements.

## Common beginner mistakes

- **Using `<div>` for every purpose:** use semantic elements when they match the content.
- **Leaving form controls without labels:** visible labels clarify purpose and improve accessible names.
- **Using a click handler on a non-interactive element:** prefer a button or link with built-in keyboard behavior.
- **Styling by element position alone:** a named class is usually easier to understand.
- **Ignoring small screens and focus states:** test responsive layout and keyboard interaction early.

## Quick questions with answers

1. **What should an anchor represent?** Navigation to another URL or location.
2. **What should a button represent?** An action on the current interface.
3. **How do you connect a label to an input?** Set the label's `for` to the input's `id`.
4. **Where should shared colors be defined?** They can be placed in global CSS custom properties and reused in component styles.
5. **Why prefer semantic HTML?** It communicates structure and behavior to browsers, users, and assistive technologies.

## Exercises with solved answers

### Exercise 1: choose the correct control

Use an anchor or button for each action: open the book details route, delete a book from the current list.

**Solution:** Use an anchor for opening the details route and a button for deleting the book.

### Exercise 2: label an input

Add a visible label for an input whose id is `email-address`.

**Solution:**

```html
<label for="email-address">Email address</label>
<input id="email-address" name="email" type="email">
```

### Exercise 3: create a responsive two-column grid

Make a card grid that uses two columns when there is enough room and one column when cards do not fit.

**Solution:**

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 18rem), 1fr));
  gap: 1rem;
}
```

## Coding challenge: accessible book form markup

Create semantic markup for a form with a book title input, a page count input, a save button, and a cancel button. Both controls need labels and the cancel button must not submit the form.

**Solved solution:**

```html
<form>
  <label for="title">Book title</label>
  <input id="title" name="title" required>

  <label for="page-count">Number of pages</label>
  <input id="page-count" name="pageCount" type="number" min="1" required>

  <button type="submit">Save book</button>
  <button type="button">Cancel</button>
</form>
```

The labels name their controls, native constraints reject missing or invalid values, and the button types make each action clear. Angular will later bind this form to application state.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
