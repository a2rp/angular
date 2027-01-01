# Chapter 003 - Review Browser, DOM, and HTTP Foundations

| [Course home](../README.md) | Previous: [Chapter 002 - Understand Angular and Single-Page Applications](./chapter-002-understand-angular-and-single-page-applications.md) | Next: [Chapter 004 - Learn the JavaScript Essentials Angular Uses](./chapter-004-learn-the-javascript-essentials-angular-uses.md) |

**Section:** Start here and setup  
**Prerequisites:** Chapters 001 and 002.  
**Core idea:** Angular runs inside the browser. Knowing how the browser loads HTML, builds the DOM, applies CSS, and exchanges HTTP messages helps you understand what Angular is managing.

## The browser renders a document

The browser receives a document, reads its HTML, creates a tree of elements called the Document Object Model (DOM), applies CSS, and runs JavaScript. A simplified page might look like this:

```html
<main>
  <h1>Reading list</h1>
  <p>Three books are in progress.</p>
</main>
```

The DOM is a structured representation of that markup. JavaScript can inspect and change it. Angular compiles templates into instructions that create and update DOM nodes as component state changes.

```text
HTML template + component state
             -> Angular rendering
             -> DOM nodes shown by the browser
```

Think of the template as a description of the desired interface. When data changes, Angular keeps the rendered DOM synchronized with that description.

## HTML structure and semantics

HTML gives meaning and structure to content. Use elements according to their purpose: `<main>` for the primary content, `<nav>` for navigation, `<button>` for an action, and `<a>` for navigation to another location. Semantic elements provide useful keyboard behavior and meaning to assistive technologies.

```html
<main>
  <h1>My reading list</h1>
  <button type="button">Add a book</button>
  <ul>
    <li>Build Better Habits</li>
  </ul>
</main>
```

Angular templates are HTML plus Angular syntax. They still need valid HTML. A `<button>` should not be placed inside another `<button>`, and labels should identify their form controls.

## CSS styles presentation

CSS controls presentation. A selector chooses elements and declarations set style properties:

```css
.book-card {
  border: 1px solid #cbd5e1;
  border-radius: 0.5rem;
  padding: 1rem;
}
```

Angular components can have their own styles. The framework scopes component styles by default, helping avoid accidental styling collisions. Global CSS is still useful for shared fonts, page defaults, and design tokens.

## JavaScript provides behavior

JavaScript can respond to events and update data. A direct DOM example is:

```js
const button = document.querySelector('#add-one');
const output = document.querySelector('#count');
let count = 0;

button?.addEventListener('click', () => {
  count += 1;
  if (output) output.textContent = String(count);
});
```

Angular expresses the same behavior declaratively with a component property, template binding, and click handler. This lets Angular coordinate UI updates rather than requiring application code to find and update each element manually.

## HTTP connects browser and server

HTTP is a request and response protocol. A browser client sends a request to a server. The server replies with a status code, headers, and often a body such as JSON.

```text
Request:  GET /api/books
Response: 200 OK
Body:     [{ "id": 1, "title": "Build Better Habits" }]
```

Common status codes include `200` for a successful response, `201` for a created resource, `400` for an invalid request, `401` for a missing or invalid login, `403` for insufficient permission, `404` for a missing resource, and `500` for a server failure. Later chapters show Angular's HTTP client and typed response patterns.

## Browser storage and browser-only APIs

The browser provides APIs such as `localStorage`, `document`, and `window`. These APIs do not exist in every JavaScript runtime. Server rendering executes some code outside a browser, so browser-only APIs must be accessed carefully. Do not read `window` at the top level of a file that may run on the server.

## Common beginner mistakes

- **Confusing HTML with the DOM:** HTML is markup; the DOM is the browser's live object tree created from the document.
- **Changing the DOM behind Angular's back:** direct mutations can become inconsistent with Angular state and can break hydration.
- **Using a link for an action:** use a button for an action and an anchor for navigation.
- **Assuming every HTTP response succeeds:** inspect status and handle errors, empty data, and slow connections.
- **Assuming browser globals exist everywhere:** code may execute in tests or on a server without `window` or `document`.

## Quick questions with answers

1. **What does the DOM represent?** The browser's structured, live representation of a document.
2. **What is the role of CSS?** It controls how document content is presented.
3. **What does an HTTP response contain?** A status code, headers, and optionally a body.
4. **When should you use a button?** For an action such as saving, opening a dialog, or changing a value.
5. **Why be careful with `window`?** It is available in browsers but not necessarily during server rendering or in some tests.

## Exercises with solved answers

### Exercise 1: identify the page layers

For a book card with a title, colored border, and Save button, identify the role of HTML, CSS, and JavaScript or Angular.

**Solution:** HTML defines the card, title, and button. CSS controls the border and layout. JavaScript or Angular responds to the Save action and updates application state.

### Exercise 2: interpret a response

An API returns status `404` when the app requests `/api/books/999`. What should the app infer?

**Solution:** The server did not find that resource. The interface can show a helpful not-found message instead of treating the response as a successful book result.

### Exercise 3: choose a semantic element

Should a control that opens a filter panel be an anchor or a button?

**Solution:** A button, because it performs an action on the current page rather than navigating to a URL.

## Coding challenge: inspect the browser document

Write plain JavaScript that reads a heading's text and changes a status paragraph after a button click. Use a null check so missing elements do not cause a runtime error.

**Solved solution:**

```html
<h1 id="page-title">Reading list</h1>
<button id="refresh" type="button">Refresh status</button>
<p id="status" aria-live="polite">Waiting</p>

<script>
  const title = document.querySelector('#page-title');
  const refresh = document.querySelector('#refresh');
  const status = document.querySelector('#status');

  refresh?.addEventListener('click', () => {
    if (title && status) {
      status.textContent = `Showing: ${title.textContent}`;
    }
  });
</script>
```

The code reads existing content and writes plain text with `textContent`. In an Angular application, the same UI would normally be driven by component state and template bindings.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
