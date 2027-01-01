# Chapter 004 - Learn the JavaScript Essentials Angular Uses

| [Course home](../README.md) | Previous: [Chapter 003 - Review Browser, DOM, and HTTP Foundations](./chapter-003-review-browser-dom-and-http-foundations.md) | Next: [Chapter 005 - Build a TypeScript Foundation](./chapter-005-build-a-typescript-foundation.md) |

**Section:** Start here and setup  
**Prerequisites:** Chapters 001 to 003.  
**Core idea:** Angular applications use JavaScript behavior written in TypeScript. Variables, functions, objects, arrays, modules, and asynchronous operations are the everyday building blocks behind components and services.

## Values and variables

Use `const` for a binding that will not be reassigned and `let` when the binding needs a new value. Avoid `var` in new code because its function-scoped behavior is easier to misuse.

```js
const appName = 'Reading List';
let completedBooks = 0;
completedBooks += 1;
```

JavaScript has primitive values such as strings, numbers, booleans, `null`, and `undefined`, along with objects and arrays. A value can be absent, but application code should make that case clear instead of accidentally using `undefined`.

```js
const title = 'The Blue Door';
const pageCount = 240;
const isFinished = false;
const selectedBook = null;
```

## Functions describe reusable work

A function accepts inputs, performs work, and may return a result. Arrow functions are common in callbacks and small operations.

```js
function pagesRemaining(totalPages, pagesRead) {
  return totalPages - pagesRead;
}

const formatTitle = (title) => title.trim();

console.log(pagesRemaining(240, 80)); // 160
console.log(formatTitle('  The Blue Door  ')); // The Blue Door
```

In Angular, a component method can respond to an event. Keep methods focused so their behavior is easy to explain and test.

## Objects represent related properties

An object groups values under property names. Angular applications commonly receive objects representing users, products, or API results.

```js
const book = {
  id: 7,
  title: 'The Blue Door',
  pages: 240,
  finished: false,
};

console.log(book.title);
```

Destructuring can read selected properties into local variables:

```js
const { title, pages } = book;
console.log(`${title} has ${pages} pages.`);
```

Use the spread syntax to create a shallow copy with one changed field:

```js
const updatedBook = { ...book, finished: true };
```

The original `book` remains unchanged. This immutable update style is easier for UI code to track than silently changing a shared object.

## Arrays and useful transformations

Arrays hold ordered collections. `map` transforms each item, `filter` keeps matching items, and `find` returns the first match.

```js
const books = [
  { id: 1, title: 'North Wind', finished: true },
  { id: 2, title: 'Small Worlds', finished: false },
];

const titles = books.map((item) => item.title);
const unfinished = books.filter((item) => !item.finished);
const selected = books.find((item) => item.id === 2);
```

These methods return values rather than changing the original array. That is useful when a component derives a filtered view from its source data.

## Classes and modules

JavaScript classes group state and methods. TypeScript adds types to this familiar syntax. Angular components and services are classes with Angular metadata or dependency injection.

```js
class BookCounter {
  constructor() {
    this.total = 0;
  }

  addOne() {
    this.total += 1;
    return this.total;
  }
}
```

Modules let files export reusable declarations and import them elsewhere. Angular code frequently starts with imports such as `import { Component } from '@angular/core';` and exports a component class for use by the application.

## Asynchronous work

HTTP and timers finish later. A Promise represents a value that may arrive in the future. `async` and `await` make Promise-based code easier to read.

```js
async function loadBookCount() {
  const response = await fetch('/api/books');
  if (!response.ok) {
    throw new Error(`Request failed: ${response.status}`);
  }
  const books = await response.json();
  return books.length;
}
```

Angular also supports RxJS Observables for streams that can produce multiple values, be cancelled, or be combined. The later RxJS chapters explain when that model helps.

## Equality and conditions

Use strict equality such as `===` and `!==` to avoid unexpected type conversion. Use `if` when behavior depends on a condition.

```js
const role = 'reader';
if (role === 'reader') {
  console.log('Show the reading list');
}
```

In a template, Angular has explicit control-flow syntax for showing content conditionally. Keep complex decision logic in a method or derived state, not in a long template expression.

## Common beginner mistakes

- **Using `=` when checking a value:** assignment changes a value; `===` compares values.
- **Mutating shared objects unexpectedly:** prefer creating a new object or array when updating UI state.
- **Forgetting that `find` may return no result:** handle the missing case before reading properties.
- **Ignoring failed Promises:** asynchronous errors need handling and a visible error state.
- **Writing very large event handlers:** move focused logic into named methods or services when appropriate.

## Quick questions with answers

1. **When should you use `const`?** When the variable binding should not be reassigned.
2. **What does `filter` return?** A new array containing the items that pass its condition.
3. **What does strict equality do?** It compares values without implicit type coercion.
4. **Why spread an object during an update?** It creates a new object while preserving unchanged properties.
5. **What does `await` do?** It pauses the current async function until a Promise settles, without blocking the browser's main thread.

## Exercises with solved answers

### Exercise 1: select unfinished books

Given an array named `books`, keep only items whose `finished` property is false.

**Solution:**

```js
const unfinishedBooks = books.filter((book) => !book.finished);
```

### Exercise 2: create an updated object

Create a new `book` object with `pagesRead` changed to `50` without modifying the original.

**Solution:**

```js
const updatedBook = { ...book, pagesRead: 50 };
```

### Exercise 3: handle a missing search result

Find a book with id `12`. If no book is found, use the message `Book not found`.

**Solution:**

```js
const match = books.find((book) => book.id === 12);
const message = match ? match.title : 'Book not found';
```

## Coding challenge: summarize a reading list

Write a function that accepts books with `title` and `finished` fields and returns the number finished plus the titles of unfinished books.

**Solved solution:**

```js
function summarizeReadingList(books) {
  const finishedCount = books.filter((book) => book.finished).length;
  const remainingTitles = books
    .filter((book) => !book.finished)
    .map((book) => book.title);

  return { finishedCount, remainingTitles };
}

const summary = summarizeReadingList([
  { title: 'North Wind', finished: true },
  { title: 'Small Worlds', finished: false },
]);

console.log(summary);
// { finishedCount: 1, remainingTitles: ['Small Worlds'] }
```

The function does not change the input array. In a later Angular component, this summary can be calculated from state and displayed by a template.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
