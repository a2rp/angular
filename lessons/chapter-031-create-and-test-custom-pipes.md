# Chapter 031 - Create and Test Custom Pipes

| [Course home](../README.md) | Previous: [Chapter 030 - Use Built-In Pipes for Display Formatting](./chapter-030-use-built-in-pipes-for-display-formatting.md) | Next: [Chapter 032 - Understand Component Inputs and Outputs](./chapter-032-understand-component-inputs-and-outputs.md) |

**Section:** Component composition and reactivity  
**Prerequisites:** Chapters 013 and 030.  
**Core idea:** A custom pipe packages a small, reusable display transformation for templates. Use it for formatting, not for business operations, data loading, or mutation.

## Create a pipe

The `@Pipe` decorator assigns a name used in templates. The class implements `PipeTransform` and returns the formatted value:

```ts
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({ name: 'truncateText' })
export class TruncateTextPipe implements PipeTransform {
  transform(value: string | null | undefined, limit = 40): string {
    if (!value) return '';
    if (value.length <= limit) return value;
    return `${value.slice(0, limit).trimEnd()}...`;
  }
}
```

The `transform` method receives the value to the left of the pipe, followed by any arguments. The nullish input handling avoids errors when the source is not ready.

## Import and use the pipe

```ts
@Component({
  selector: 'app-book-teaser',
  imports: [TruncateTextPipe],
  template: `
    <h2>{{ title }}</h2>
    <p>{{ summary | truncateText }}</p>
    <p>{{ summary | truncateText:80 }}</p>
  `,
})
export class BookTeaserComponent {
  title = 'North Wind';
  summary = 'A traveler returns to a quiet town and discovers that its old stories have changed.';
}
```

The second pipe passes `80` as the `limit` argument. A standalone component imports the pipe directly. In a module-based app, declare and export a non-standalone pipe according to that app's Angular version and conventions.

## Keep a pipe pure and predictable

Pipes should normally be pure functions: the same input and arguments produce the same output and cause no side effects. Do not make HTTP requests, change component state, or mutate the input in a pipe.

```ts
@Pipe({ name: 'readingLabel' })
export class ReadingLabelPipe implements PipeTransform {
  transform(finished: boolean): string {
    return finished ? 'Finished' : 'In progress';
  }
}
```

This pipe is easy to understand and test. A complex business rule is better expressed in the component, a service, or a dedicated domain function.

## Pipe arguments and chaining

Arguments follow the colon operator. Multiple arguments use additional colons:

```html
{{ summary | truncateText:80 }}
{{ price | currency:'USD':'symbol':'1.2-2' }}
{{ title | lowercase | truncateText:20 }}
```

A long pipe chain can be difficult to read. Use a named property when the view transformation needs several steps.

## Test the transform directly

A simple pipe can be tested by constructing it and checking the output:

```ts
describe('TruncateTextPipe', () => {
  const pipe = new TruncateTextPipe();

  it('returns short text unchanged', () => {
    expect(pipe.transform('Short', 10)).toBe('Short');
  });

  it('truncates long text', () => {
    expect(pipe.transform('A long summary', 6)).toBe('A long...');
  });

  it('handles a missing value', () => {
    expect(pipe.transform(null)).toBe('');
  });
});
```

Test boundary cases: an empty value, text shorter than the limit, text equal to the limit, and text longer than the limit.

## Pure and impure pipes

Pipes are pure by default. An impure pipe runs more often because it must check for changes inside mutable values. This can be expensive, especially for a large list. Prefer immutable input updates and pure pipes. Add `pure: false` only when there is a clear need and after measuring the impact.

## Common beginner mistakes

- **Putting data fetching in a pipe:** pipes should format values, not load data.
- **Mutating the input value:** return a new formatted value.
- **Forgetting the pipe import:** standalone consumers must import it.
- **Ignoring null input:** asynchronous and optional values may not exist yet.
- **Making an expensive impure pipe:** it can run frequently during change detection.

## Quick questions with answers

1. **Which method transforms a pipe value?** `transform`.
2. **How do you pass an argument to a pipe?** Add a colon, as in `value | truncateText:80`.
3. **Should a pipe make an HTTP request?** No. Use a service or resource for data loading.
4. **How should a standalone component use a custom pipe?** Add the pipe class to its `imports` array.
5. **Why test boundary values?** They reveal off-by-one and null-handling errors.

## Exercises with solved answers

### Exercise 1: add a pipe argument

Use a custom `initials` pipe with a separator argument `'-'`.

**Solution:**

```html
{{ fullName | initials:'-' }}
```

### Exercise 2: choose pipe or service

Should currency display formatting or loading the current exchange rate belong in a pipe?

**Solution:** Formatting a known numeric amount is a pipe concern. Loading an exchange rate is asynchronous data access and belongs in a service or resource.

### Exercise 3: make output deterministic

A pipe returns a different value every time because it reads the current clock. Why is this difficult to reason about?

**Solution:** The output is not determined by its input, and a pure pipe may not rerun when time passes. Pass time as an explicit argument or calculate time-dependent state elsewhere.

## Coding challenge: create an initials pipe

Create a pipe that turns a full name into up to two uppercase initials, handles extra spaces, and returns an empty string for missing input.

**Solved solution:**

```ts
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({ name: 'initials' })
export class InitialsPipe implements PipeTransform {
  transform(name: string | null | undefined): string {
    if (!name?.trim()) return '';
    return name
      .trim()
      .split(/\s+/)
      .slice(0, 2)
      .map((part) => part[0].toUpperCase())
      .join('');
  }
}
```

```html
<span>{{ 'Mira Stone' | initials }}</span>
```

The result is `MS`. The split handles repeated whitespace, while `slice(0, 2)` keeps the output limited to two initials.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
