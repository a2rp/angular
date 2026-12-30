# Chapter 038 - Use Component Lifecycle Hooks Deliberately

| [Course home](../README.md) | Previous: [Chapter 037 - Query Child Views and Projected Content](./chapter-037-query-child-views-and-projected-content.md) | Next: [Chapter 039 - Create and Load Dynamic Components](./chapter-039-create-and-load-dynamic-components.md) |

**Section:** Component composition and reactivity  
**Prerequisites:** Chapters 013, 032, 037, and basic TypeScript classes.  
**Core idea:** Lifecycle hooks let a component run code at meaningful points while Angular creates, checks, renders, and removes it. Use the narrowest hook that matches the job, and clean up work when the component is destroyed.

## A component has a lifecycle

Angular constructs a component, supplies its inputs, creates its view, checks it as data changes, and eventually destroys it. A lifecycle hook is a method with a known name that Angular calls at one of those stages. Hooks are not ordinary methods you call yourself.

```ts
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-greeting',
  standalone: true,
  template: '<p>Hello, {{ name }}!</p>',
})
export class GreetingComponent implements OnInit {
  name = 'Mira';

  ngOnInit(): void {
    console.log('Initial greeting is ready:', this.name);
  }
}
```

`implements OnInit` asks TypeScript to check that the class provides `ngOnInit`. Angular recognizes and invokes the method. The interface is useful but optional; the correctly named hook method is what Angular calls.

## Common hooks and when to use them

| Hook | Typical use | Frequency |
| --- | --- | --- |
| `ngOnChanges` | React to changed component inputs | Before checks when inputs change, including the first input value |
| `ngOnInit` | Set up initial component state after inputs are available | Once per component instance |
| `ngDoCheck` | Custom change detection for unusual cases | Frequently; keep it very cheap |
| `ngAfterContentInit` | Work with projected content after it is initialized | Once |
| `ngAfterContentChecked` | Respond after projected content checks | Frequently |
| `ngAfterViewInit` | Work with the component's view after initialization | Once |
| `ngAfterViewChecked` | Respond after view checks | Frequently |
| `ngOnDestroy` | Release resources before the instance is removed | Once |

The `Checked` hooks can run often. Avoid expensive calculations, changing rendered state repeatedly, or starting requests from them. Prefer signals, computed values, input changes, or an explicit event when possible.

## Initialize state after inputs arrive

For an input supplied by a parent, `ngOnInit` runs after Angular has assigned the initial input value. If the component must recalculate whenever that input changes later, use `ngOnChanges` or a signal-based input with a `computed` value.

```ts
import { Component, Input, OnInit } from '@angular/core';

@Component({
  selector: 'app-price-label',
  standalone: true,
  template: '<p>{{ label }}</p>',
})
export class PriceLabelComponent implements OnInit {
  @Input() amount = 0;
  label = '';

  ngOnInit(): void {
    this.label = `Total: $${this.amount.toFixed(2)}`;
  }
}
```

If `amount` can change after initialization, a one-time copy becomes stale. Derive the display value instead:

```ts
import { Component, computed, input } from '@angular/core';

@Component({
  selector: 'app-price-label',
  standalone: true,
  template: '<p>{{ label() }}</p>',
})
export class PriceLabelComponent {
  amount = input(0);
  label = computed(() => `Total: $${this.amount().toFixed(2)}`);
}
```

## React to input changes

The classic `ngOnChanges` hook receives a map of `SimpleChange` values. It is called when Angular assigns or changes inputs. The first change has `firstChange` set to `true`.

```ts
import { Component, Input, OnChanges, SimpleChanges } from '@angular/core';

@Component({
  selector: 'app-search-summary',
  standalone: true,
  template: '<p>Search: {{ normalizedQuery }}</p>',
})
export class SearchSummaryComponent implements OnChanges {
  @Input() query = '';
  normalizedQuery = '';

  ngOnChanges(changes: SimpleChanges): void {
    if (changes['query']) {
      this.normalizedQuery = this.query.trim().toLowerCase();
    }
  }
}
```

Check the specific input instead of assuming every input changed. For new Angular code, signal inputs and `computed` often express derived state with less manual synchronization.

## Work with a view after it exists

`ngAfterViewInit` runs after Angular initializes the component's own view. It is appropriate for reading a `viewChild` result or connecting a third-party widget that needs an actual DOM element. Prefer Angular bindings for normal UI work.

```ts
import { AfterViewInit, Component, ElementRef, viewChild } from '@angular/core';

@Component({
  selector: 'app-search-box',
  standalone: true,
  template: '<input #searchInput aria-label="Search">',
})
export class SearchBoxComponent implements AfterViewInit {
  searchInput = viewChild.required<ElementRef<HTMLInputElement>>('searchInput');

  ngAfterViewInit(): void {
    this.searchInput().nativeElement.focus();
  }
}
```

Direct DOM access should be limited and deliberate. In server-rendered applications a browser DOM may not exist, so browser-only actions need platform-aware handling.

## Clean up when a component is destroyed

Timers, event listeners, subscriptions, and external resources can outlive a component unless they are released. Use `ngOnDestroy` for explicit cleanup, or Angular's `DestroyRef` and RxJS interop helpers for lifecycle-bound work.

```ts
import { Component, OnDestroy, OnInit } from '@angular/core';

@Component({
  selector: 'app-clock',
  standalone: true,
  template: '<p>Seconds: {{ seconds }}</p>',
})
export class ClockComponent implements OnInit, OnDestroy {
  seconds = 0;
  private timerId?: ReturnType<typeof setInterval>;

  ngOnInit(): void {
    this.timerId = setInterval(() => this.seconds++, 1000);
  }

  ngOnDestroy(): void {
    if (this.timerId !== undefined) {
      clearInterval(this.timerId);
    }
  }
}
```

Modern alternative with `DestroyRef`:

```ts
import { Component, DestroyRef, inject } from '@angular/core';

@Component({
  selector: 'app-clock',
  standalone: true,
  template: '<p>Clock is running.</p>',
})
export class ClockComponent {
  private destroyRef = inject(DestroyRef);

  constructor() {
    const timerId = setInterval(() => console.log('tick'), 1000);
    this.destroyRef.onDestroy(() => clearInterval(timerId));
  }
}
```

Avoid putting long-lived application state in a component timer. The examples teach cleanup mechanics; for shared or remote state, put appropriate work in a service.

## Hook order and practical rules

For a typical component, Angular first constructs the class, assigns inputs, calls `ngOnChanges` for initial input values, calls `ngOnInit`, initializes content and the view, then runs the corresponding after-init and check hooks. Before removing the instance it calls `ngOnDestroy`.

Use these rules:

1. Put one-time initialization in `ngOnInit`, not in the constructor when it depends on inputs or a fully created view.
2. Use `ngOnChanges` only when input changes require imperative work.
3. Use `ngAfterViewInit` when a view query or real rendered element is required.
4. Keep frequently called check hooks tiny, or avoid them.
5. Release resources in `ngOnDestroy` or register cleanup with `DestroyRef`.
6. Prefer declarative bindings and derived state over manually updating the DOM.

## Common beginner mistakes

- Calling `ngOnInit()` manually. Angular owns the lifecycle; manual calls can make setup run twice.
- Treating the constructor and `ngOnInit` as identical. The constructor creates the class; `ngOnInit` runs after initial inputs are set.
- Copying an input once and expecting the copy to track later input changes.
- Starting timers or subscriptions without a cleanup path.
- Mutating state inside `ngAfterViewChecked` and causing repeated change detection.
- Assuming the browser DOM exists during server rendering.

## Quick questions with answers

1. **When does `ngOnInit` run?** Once for each component instance, after initial inputs have been assigned.
2. **Which hook observes input changes?** `ngOnChanges`; signal inputs can instead feed reactive derived values.
3. **Which hook is suitable for reading an initialized view query?** `ngAfterViewInit`.
4. **Why should check hooks stay inexpensive?** Angular can invoke them frequently during change detection.
5. **What should happen to an interval when its component is removed?** Clear it in `ngOnDestroy` or register equivalent `DestroyRef` cleanup.

## Exercises with solutions

### Exercise 1: Select the hook

You need to focus an input element found by a view query. Which hook should contain the focus call?

**Solution:** `ngAfterViewInit`, because the view and its query result are initialized at that point. For server rendering, guard browser-only focus behavior appropriately.

### Exercise 2: Find the stale value

```ts
@Input() title = '';
displayTitle = '';

ngOnInit(): void {
  this.displayTitle = this.title.toUpperCase();
}
```

What happens if the parent changes `title` later, and how can you fix it?

**Solution:** `displayTitle` keeps the original uppercase title. Use `ngOnChanges` to recompute after input changes, or use `input()` and `computed(() => title().toUpperCase())`.

### Exercise 3: Identify the leak

```ts
ngOnInit(): void {
  setInterval(() => this.refresh(), 5000);
}
```

**Solution:** The timer has no saved identifier, so it cannot be stopped. Store the timer ID and clear it in `ngOnDestroy`, or register a cleanup callback with `DestroyRef`.

## Coding challenge: A temporary status message

Create a component that displays a status message, changes it to `Ready` after two seconds, and clears its timer if the component is removed first.

**Solution:**

```ts
import { Component, OnDestroy, OnInit } from '@angular/core';

@Component({
  selector: 'app-status-message',
  standalone: true,
  template: '<p role="status">{{ message }}</p>',
})
export class StatusMessageComponent implements OnInit, OnDestroy {
  message = 'Preparing...';
  private timerId?: ReturnType<typeof setTimeout>;

  ngOnInit(): void {
    this.timerId = setTimeout(() => {
      this.message = 'Ready';
      this.timerId = undefined;
    }, 2000);
  }

  ngOnDestroy(): void {
    if (this.timerId !== undefined) {
      clearTimeout(this.timerId);
    }
  }
}
```

The timer ID is retained, the display updates when the callback runs, and destruction cancels pending work.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
