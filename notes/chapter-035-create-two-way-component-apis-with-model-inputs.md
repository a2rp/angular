# Chapter 035 - Create Two-Way Component APIs with Model Inputs

| [Course home](../README.md) | Previous: [Chapter 034 - Emit Typed Events with Component Outputs](./chapter-034-emit-typed-events-with-component-outputs.md) | Next: [Chapter 036 - Compose Components with Content Projection](./chapter-036-compose-components-with-content-projection.md) |

**Section:** Component composition and reactivity  
**Prerequisites:** Chapters 032 and 034.  
**Core idea:** A model input is a writable signal exposed by a component. It is useful when a child component edits a value that the parent owns and the change should flow in both directions.

## Create a model input

`model()` creates a writable signal and an associated change output:

```ts
import { Component, model } from '@angular/core';

@Component({
  selector: 'app-rating-stepper',
  template: `
    <p>Rating: {{ rating() }}</p>
    <button type="button" (click)="lower()" [disabled]="rating() <= 1">Lower</button>
    <button type="button" (click)="raise()" [disabled]="rating() >= 5">Raise</button>
  `,
})
export class RatingStepperComponent {
  rating = model(3);

  lower(): void {
    this.rating.update((value) => Math.max(1, value - 1));
  }

  raise(): void {
    this.rating.update((value) => Math.min(5, value + 1));
  }
}
```

The component can update the model. Angular notifies the parent through the generated change output. `model()` is writable in the child, unlike a normal signal input which the child should treat as read-only.

## Use two-way component binding

```ts
@Component({
  selector: 'app-rating-page',
  imports: [RatingStepperComponent],
  template: `
    <app-rating-stepper [(rating)]="selectedRating" />
    <p>Parent value: {{ selectedRating }}</p>
  `,
})
export class RatingPageComponent {
  selectedRating = 3;
}
```

The `[(rating)]` syntax combines an input binding and a `ratingChange` event binding. The parent property needs to be writable because it receives updates.

The expanded form makes the data flow visible:

```html
<app-rating-stepper
  [rating]="selectedRating"
  (ratingChange)="selectedRating = $event" />
```

## Use a model signal in the parent

A parent may also keep its state as a writable signal:

```ts
selectedRating = signal(3);
```

```html
<app-rating-stepper [(rating)]="selectedRating" />
<p>Current rating: {{ selectedRating() }}</p>
```

Two-way binding can pass the writable signal so the child model updates it. Keep the model's value type consistent between parent and child.

## When to use a model input

Use a model when a child control naturally edits a parent-owned value, such as a rating picker, date selector, or small slider. Use a normal input plus output when the child should report an event and let the parent decide whether and how to change state.

```text
Model input: child edits shared value as a control
Input + output: child reports an event, parent chooses the state update
```

Do not make every child property a model. Excessive two-way binding obscures ownership and can make state changes difficult to trace.

## Model aliases

The public name of a model is also used for its generated change output. A model alias can provide a different template binding name, but use aliases consistently and avoid confusing names.

```ts
value = model(0, { alias: 'currentValue' });
```

The parent uses `[(currentValue)]` and Angular pairs it with the corresponding change event. Check the exact generated binding name for the alias used by the project.

## Common beginner mistakes

- **Using `model()` for every input:** use a readonly input when the child only displays a value.
- **Forgetting the parent must be writable:** two-way binding assigns new values back to the parent.
- **Mutating a readonly `input()` value:** use a model only when child edits are part of the API.
- **Using two-way binding for an action event:** use a typed output for actions such as delete or save.
- **Hiding important parent logic:** choose explicit input and output bindings when the update needs validation or confirmation.

## Quick questions with answers

1. **What does `model()` create?** A writable signal input with an associated change output.
2. **What does `[(rating)]` combine?** A `rating` input and its `ratingChange` event.
3. **When is a model a good fit?** For a child control that edits a parent-owned value.
4. **When is an output better?** When the child reports an action and the parent must decide what state change to perform.
5. **Can a readonly signal input be changed by its child?** No. Use a model input if child editing is intentional.

## Exercises with solved answers

### Exercise 1: choose model or input

A child displays a book title but cannot edit it. Should the title be a model or regular input?

**Solution:** Use a regular input. The child only reads the value.

### Exercise 2: expand two-way binding

Write the expanded bindings for `[(value)]="volume"`.

**Solution:**

```html
<app-volume-control [value]="volume" (valueChange)="volume = $event" />
```

### Exercise 3: choose the parent type

The parent uses `[(rating)]` and wants its value to update. Can the target be a constant?

**Solution:** No. The target must be writable state, such as a mutable class property or writable signal.

## Coding challenge: create a bounded page selector

Create a child component with a model input for the current page. It should not allow the page to drop below 1 or rise above the total. Show the parent usage.

**Solved solution:**

```ts
import { Component, input, model } from '@angular/core';

@Component({
  selector: 'app-page-selector',
  template: `
    <button type="button" (click)="previous()" [disabled]="page() <= 1">Previous</button>
    <span>Page {{ page() }} of {{ totalPages() }}</span>
    <button type="button" (click)="next()" [disabled]="page() >= totalPages()">Next</button>
  `,
})
export class PageSelectorComponent {
  page = model(1);
  totalPages = input.required<number>();

  previous(): void {
    this.page.update((value) => Math.max(1, value - 1));
  }

  next(): void {
    this.page.update((value) => Math.min(this.totalPages(), value + 1));
  }
}
```

```ts
currentPage = signal(1);
totalPages = 12;
```

```html
<app-page-selector [(page)]="currentPage" [totalPages]="totalPages" />
```

The model keeps the current page synchronized, while the parent supplies the maximum as a readonly input. Both the buttons and methods preserve the valid range.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
