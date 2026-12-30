# Chapter 044 - Use Signal-Based Inputs, Outputs, and Queries

| [Course home](../README.md) | Previous: [Chapter 043 - Use Effects and Linked Signals Responsibly](./chapter-043-use-effects-and-linked-signals-responsibly.md) | Next: [Chapter 045 - Choose Between Signals and Observables](./chapter-045-choose-between-signals-and-observables.md) |

**Section:** Component composition and reactivity  
**Prerequisites:** Chapters 032 through 037 and 041.  
**Core idea:** Angular provides signal-based APIs for receiving inputs, emitting outputs, and querying child elements or components. These APIs make reactive reads explicit while preserving clear parent-child data flow.

## Signal inputs with `input()`

An input is data provided by a parent. The `input()` function declares a read-only signal that the component can read but cannot set itself.

```ts
import { Component, input } from '@angular/core';

@Component({
  selector: 'app-profile-card',
  standalone: true,
  template: '<h2>{{ name() }}</h2><p>{{ role() }}</p>',
})
export class ProfileCardComponent {
  name = input.required<string>();
  role = input('Member');
}
```

Parent usage:

```html
<app-profile-card [name]="person.name" [role]="person.role" />
```

Use `input.required<T>()` when the parent must provide a value. Use `input(defaultValue)` when a sensible default exists. Read the input by calling it: `name()`.

### Transform inputs

An input transform converts an external value into the component's internal type. Keep transformations pure and easy to understand.

```ts
import { booleanAttribute, Component, input } from '@angular/core';

@Component({
  selector: 'app-disclosure',
  standalone: true,
  template: '<section [hidden]="!expanded()"><ng-content /></section>',
})
export class DisclosureComponent {
  expanded = input(false, { transform: booleanAttribute });
}
```

Transforms are particularly useful for boolean and numeric attribute values. If the component needs a complex conversion, use a clearly named helper function.

## Outputs with `output()`

An output notifies a parent that an event occurred. It does not change the parent's state by itself.

```ts
import { Component, output } from '@angular/core';

@Component({
  selector: 'app-rating-picker',
  standalone: true,
  template: `
    <button type="button" (click)="choose(5)">5 stars</button>
  `,
})
export class RatingPickerComponent {
  rated = output<number>();

  choose(value: number): void {
    this.rated.emit(value);
  }
}
```

Parent:

```html
<app-rating-picker (rated)="saveRating($event)" />
```

Use event names that describe what happened, such as `saved`, `selected`, or `closed`. Avoid output names that collide with native DOM events.

## Two-way component state with `model()`

When a component intentionally supports two-way binding, a model input provides a writable signal and a corresponding change output.

```ts
import { Component, model } from '@angular/core';

@Component({
  selector: 'app-stepper',
  standalone: true,
  template: `
    <button type="button" (click)="value.update(number => number - 1)">-</button>
    <span>{{ value() }}</span>
    <button type="button" (click)="value.update(number => number + 1)">+</button>
  `,
})
export class StepperComponent {
  value = model(0);
}
```

Parent can use banana-in-a-box syntax:

```html
<app-stepper [(value)]="quantity" />
```

Use `model()` only when the child is expected to update the bound value. For ordinary one-way data, use `input()` plus an event output. Make the data ownership clear.

## Signal queries

Signal query functions return signals that track matching elements or components in the view or projected content.

```ts
import { Component, ElementRef, viewChild } from '@angular/core';

@Component({
  selector: 'app-search',
  standalone: true,
  template: '<input #field aria-label="Search">',
})
export class SearchComponent {
  field = viewChild<ElementRef<HTMLInputElement>>('field');

  focus(): void {
    this.field()?.nativeElement.focus();
  }
}
```

Use `viewChild.required()` if the target must always exist. Optional queries return `undefined` when no match is available. Queries can change when conditional template blocks change, so read them as signals.

Content queries find content supplied by a parent. View queries find elements and child components declared in the component's own template. Respect this distinction and avoid querying private child implementation details unnecessarily.

## Combine signal APIs

Inputs, outputs, models, computed values, and queries can work together:

```ts
export class QuantityEditorComponent {
  quantity = model(1);
  label = input('Quantity');
  doubled = computed(() => this.quantity() * 2);
  changed = output<number>();

  increment(): void {
    this.quantity.update(value => value + 1);
    this.changed.emit(this.quantity());
  }
}
```

Use a model only if the parent should receive two-way updates. If both a model and output report the same value, make sure the API has a real reason for both to avoid duplicate notifications.

## Common beginner mistakes

- Forgetting to call a signal input, such as `title()`.
- Trying to call `.set()` on a read-only input signal.
- Using `model()` for all inputs, even when the child should not own updates.
- Emitting an output without a clear event name or typed payload.
- Treating a view query as guaranteed when its target is inside an `@if` block.
- Using DOM queries to reach into another component instead of a clear component API.

## Quick questions with answers

1. **Can a component write to an `input()` value?** No, it is read-only in the child.
2. **How does a component emit a typed event using `output()`?** Call its `.emit(value)` method.
3. **When is `model()` appropriate?** When the child is designed to update a value also bound by its parent.
4. **What is a view query for?** Finding elements or child components declared in the component's own template.
5. **What happens to an optional query when a conditional target is absent?** Its signal value can be `undefined`.

## Exercises with solutions

### Exercise 1: Required title

Declare a required string input called `title` using the signal API.

**Solution:** `title = input.required<string>();`.

### Exercise 2: Notify a parent

Declare an output that emits a numeric selected page and show the emission.

**Solution:** `selectedPage = output<number>();` then `this.selectedPage.emit(pageNumber);`.

### Exercise 3: Choose an API

A child displays a parent-provided `user` and reports a `followed` event. Should `user` be a model?

**Solution:** No. Use a read-only input for `user` and an output for the event. The child reports the action; the parent decides how to update the user's data.

## Coding challenge: Accessible rating control

Create a component with a required item name, a numeric rating model, and a typed output that reports each chosen rating.

**Solution:**

```ts
import { Component, input, model, output } from '@angular/core';

@Component({
  selector: 'app-rating-control',
  standalone: true,
  template: `
    <label>
      {{ itemName() }} rating
      <select [value]="rating()" (change)="onChange($event)">
        <option [value]="1">1</option>
        <option [value]="2">2</option>
        <option [value]="3">3</option>
        <option [value]="4">4</option>
        <option [value]="5">5</option>
      </select>
    </label>
  `,
})
export class RatingControlComponent {
  itemName = input.required<string>();
  rating = model(3);
  ratingChosen = output<number>();

  onChange(event: Event): void {
    const select = event.target;
    if (select instanceof HTMLSelectElement) {
      const value = Number(select.value);
      this.rating.set(value);
      this.ratingChosen.emit(value);
    }
  }
}
```

The control labels the native select, keeps its value in a model, and emits a typed event so the parent can save or react to the choice.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
