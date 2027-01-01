# Chapter 005 - Build a TypeScript Foundation

| [Course home](../README.md) | Previous: [Chapter 004 - Learn the JavaScript Essentials Angular Uses](./chapter-004-learn-the-javascript-essentials-angular-uses.md) | Next: [Chapter 006 - Review HTML and CSS for Angular Templates](./chapter-006-review-html-and-css-for-angular-templates.md) |

**Section:** Start here and setup  
**Prerequisites:** Basic JavaScript, especially variables, functions, objects, and arrays.  
**Core idea:** TypeScript adds static type checking to JavaScript. Types help describe expected data and catch many mistakes while code is being edited or built.

## What TypeScript changes

TypeScript is a language that adds types and other development features to JavaScript. Angular application files are commonly written in TypeScript. A TypeScript compiler checks and transforms the code so browsers can run JavaScript. Type annotations do not create runtime validation by themselves.

```ts
let title: string = 'Small Worlds';
let pageCount: number = 280;
let isFinished: boolean = false;

// TypeScript reports an error because pageCount is a number.
// pageCount = 'many';
```

The annotation after `:` states the kind of value expected. TypeScript can often infer the type, so adding a redundant annotation to every local variable is unnecessary:

```ts
const shelfName = 'Weekend reading'; // inferred as string
```

## Type function inputs and outputs

Function parameter types document what a function accepts. A return type documents what it produces.

```ts
function pagesRemaining(total: number, read: number): number {
  return total - read;
}

const remaining = pagesRemaining(280, 45);
```

If a function intentionally returns nothing, use `void`:

```ts
function printTitle(title: string): void {
  console.log(title);
}
```

## Describe object shapes with interfaces

An interface names the properties an object should provide. This is useful for component state, service results, and input values.

```ts
interface Book {
  id: number;
  title: string;
  pages: number;
  finished: boolean;
  subtitle?: string;
}

const firstBook: Book = {
  id: 1,
  title: 'Small Worlds',
  pages: 280,
  finished: false,
};
```

The `?` makes `subtitle` optional. Optional values must be handled because they may be absent:

```ts
const displayTitle = firstBook.subtitle
  ? `${firstBook.title}: ${firstBook.subtitle}`
  : firstBook.title;
```

## Use union types for a small set of alternatives

A union allows a value to have one of several types. Literal unions are a clear way to represent a finite state:

```ts
type LoadState = 'idle' | 'loading' | 'success' | 'error';

let state: LoadState = 'idle';
state = 'loading';
// state = 'waiting'; // rejected because it is not an allowed state
```

For an object that carries different fields for each state, a discriminated union makes impossible combinations harder to represent:

```ts
type Result<T> =
  | { status: 'loading' }
  | { status: 'success'; value: T }
  | { status: 'error'; message: string };
```

## Narrow values before using them

When a variable could have more than one type, check which case is present before using a type-specific operation.

```ts
function formatId(id: string | number): string {
  if (typeof id === 'number') {
    return `book-${id.toFixed(0)}`;
  }
  return `book-${id.trim()}`;
}
```

The `typeof` check narrows `id` to `number` inside the first branch and to `string` after that branch. Prefer this kind of check over forcing a type with `as` when the value has not been verified.

## Arrays, readonly data, and generics

Add an element type to an array when useful:

```ts
const books: Book[] = [firstBook];
const ids: number[] = books.map((book) => book.id);
```

Generics let one function work with different value types while preserving useful type information:

```ts
function firstItem<T>(items: T[]): T | undefined {
  return items[0];
}

const firstTitle = firstItem(['North Wind', 'Small Worlds']);
const firstNumber = firstItem([10, 20, 30]);
```

The same function keeps its return type connected to the input type. This pattern appears in reusable libraries and typed application helpers.

## TypeScript inside an Angular component

```ts
import { Component, signal } from '@angular/core';

interface Task {
  id: number;
  label: string;
  done: boolean;
}

@Component({
  selector: 'app-task-list',
  template: `
    @for (task of tasks(); track task.id) {
      <p>{{ task.label }}: {{ task.done ? 'Done' : 'Open' }}</p>
    }
  `,
})
export class TaskListComponent {
  tasks = signal<Task[]>([
    { id: 1, label: 'Read the overview', done: true },
    { id: 2, label: 'Build a component', done: false },
  ]);
}
```

The interface explains the shape of each task. The signal stores an array of those objects. The template reads their properties. Later chapters explain each Angular feature in depth.

## Important limit: types do not validate external data

TypeScript checks code during development, but a JSON response from a server is still external runtime data. Declaring `const book: Book = response` does not prove that the response actually has the right fields. Validate data at a boundary when correctness or safety matters.

## Common beginner mistakes

- **Using `any` everywhere:** it disables many useful checks. Prefer a precise type or `unknown` followed by a check.
- **Assuming annotations validate JSON:** runtime values need validation when they come from an external source.
- **Using `as` to silence every error:** a type assertion does not convert or verify the value.
- **Making every property optional:** required data should remain required so mistakes are visible.
- **Using `==` in place of careful types:** use strict comparisons and explicit narrowing.

## Quick questions with answers

1. **Does TypeScript type information usually exist in the browser at runtime?** No. Types are primarily checked during development and compilation.
2. **What does an optional property look like?** A property name followed by `?`, such as `subtitle?: string`.
3. **What does a union type do?** It allows a value to be one of a specified set of types or values.
4. **What does narrowing mean?** Checking a value so TypeScript can safely treat it as a more specific type in a code path.
5. **Does `as Book` validate a server response?** No. It only tells the compiler to treat the value as `Book`.

## Exercises with solved answers

### Exercise 1: describe a profile

Create an interface for a profile with a numeric id, a name, and an optional biography.

**Solution:**

```ts
interface Profile {
  id: number;
  name: string;
  biography?: string;
}
```

### Exercise 2: define valid page states

Create a type that accepts only `loading`, `ready`, or `failed`.

**Solution:**

```ts
type PageState = 'loading' | 'ready' | 'failed';
```

### Exercise 3: safely format a number or string id

Write a function accepting `string | number` and returning a string.

**Solution:**

```ts
function asLabel(value: string | number): string {
  return typeof value === 'number' ? `Item ${value}` : value.trim();
}
```

## Coding challenge: type a reading-list summary

Create a typed `Book` shape and a function that accepts a list of books and returns the number finished and the remaining titles.

**Solved solution:**

```ts
interface Book {
  id: number;
  title: string;
  finished: boolean;
}

interface ReadingSummary {
  finishedCount: number;
  remainingTitles: string[];
}

function summarize(books: Book[]): ReadingSummary {
  return {
    finishedCount: books.filter((book) => book.finished).length,
    remainingTitles: books
      .filter((book) => !book.finished)
      .map((book) => book.title),
  };
}
```

The input shape, return shape, and transformation are all explicit. A component or service can now call this function and receive editor help for its result.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
