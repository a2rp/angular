# Chapter 040 - Use Host Directives and Reusable Component Behaviors

| [Course home](../README.md) | Previous: [Chapter 039 - Create and Load Dynamic Components](./chapter-039-create-and-load-dynamic-components.md) | Next: [Chapter 041 - Understand Angular Signals and Reactive State](./chapter-041-understand-angular-signals-and-reactive-state.md) |

**Section:** Component composition and reactivity  
**Prerequisites:** Chapters 027, 028, and 032.  
**Core idea:** A host directive lets a component reuse the behavior of a directive on its own host element. This keeps behavior modular while allowing components to expose only the directive inputs and outputs that belong in their public API.

## What is a host directive?

A directive can add behavior to an element, such as tracking focus or applying a reusable class. A component also has a host element. Angular's `hostDirectives` metadata lets a component apply one or more directives to that host without writing the directive selector in the component template.

```ts
import { Directive, HostBinding } from '@angular/core';

@Directive({
  standalone: true,
})
export class FocusRingDirective {
  @HostBinding('class.focus-ready') focusReady = true;
}
```

The directive can be composed into a component:

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-action-button',
  standalone: true,
  hostDirectives: [FocusRingDirective],
  template: '<ng-content />',
})
export class ActionButtonComponent {}
```

The host directive is instantiated on the component's host. It is not added as a visible nested element. A consumer uses `<app-action-button>` and gets the directive behavior.

## Expose selected inputs and outputs

By default, a host directive's inputs and outputs are not automatically part of the component's public API. This is useful: a component can deliberately expose only the behavior consumers should configure.

```ts
import { Directive, input } from '@angular/core';

@Directive({
  standalone: true,
})
export class TooltipBehaviorDirective {
  tooltipText = input('');
}

@Component({
  selector: 'app-help-button',
  standalone: true,
  hostDirectives: [{
    directive: TooltipBehaviorDirective,
    inputs: ['tooltipText: helpText'],
  }],
  template: '<ng-content />',
})
export class HelpButtonComponent {}
```

Now a consumer can use the aliased component input:

```html
<app-help-button helpText="Opens account help">Help</app-help-button>
```

The public input is called `helpText`; the directive's internal input is `tooltipText`. This lets the component keep a clear API even if the directive changes internally.

Output aliases use the same idea:

```ts
hostDirectives: [{
  directive: PressTrackerDirective,
  outputs: ['pressed: actionPressed'],
}]
```

The component consumer listens to `(actionPressed)` rather than depending on the directive's internal output name.

## Compose multiple behaviors

Components can compose more than one standalone host directive.

```ts
@Component({
  selector: 'app-card',
  standalone: true,
  hostDirectives: [
    FocusRingDirective,
    { directive: AnalyticsMarkerDirective, inputs: ['eventName'] },
  ],
  template: '<ng-content />',
})
export class CardComponent {}
```

Keep each directive focused on one reusable behavior. Avoid composing directives that compete for the same host attribute, class, or event unless their interaction is intentional and tested.

## Host directives compared with template directives

Use a template directive when the consumer should choose where to apply it:

```html
<button appFocusRing>Save</button>
```

Use a host directive when a component always needs that behavior as part of its implementation:

```html
<app-action-button>Save</app-action-button>
```

The component can then expose selected inputs or outputs. Host directives also make behavior reusable across components without duplicating event handling.

## Keep the component API intentional

Host directives do not make every detail of the directive public. List the required inputs and outputs explicitly. Consumers should configure a component according to what it promises, not according to an implementation detail that may change.

Avoid using host directives as a hidden way to attach unrelated features. A button component should not silently gain networking or global state behavior simply because a directive can be composed.

## Common beginner mistakes

- Forgetting that a host directive must be standalone.
- Assuming all directive inputs and outputs automatically become component inputs and outputs.
- Using a host directive where a normal template directive would give the consumer clearer control.
- Exposing every internal setting instead of a small component API.
- Attaching multiple directives that write conflicting host attributes.
- Putting unrelated responsibilities into one directive.

## Quick questions with answers

1. **What does a host directive do?** It applies directive behavior to a component's host element.
2. **Are directive inputs automatically public on the component?** No. Expose selected inputs and outputs in `hostDirectives` metadata.
3. **When should a behavior be a host directive?** When a component always needs that reusable behavior on its host.
4. **Can an exposed input have another public name?** Yes. Use an alias such as `tooltipText: helpText`.
5. **Why keep directives focused?** Small behaviors are easier to reuse, compose, and test independently.

## Exercises with solutions

### Exercise 1: Choose the right composition

Every `app-loading-button` must display a consistent busy state. Should each consumer add a directive manually, or should the component compose the behavior?

**Solution:** If the behavior is intrinsic to every loading button, compose it as a host directive and expose only the inputs the button's public API needs.

### Exercise 2: Diagnose the missing public input

A component lists `hostDirectives: [TooltipBehaviorDirective]`, but `<app-help-button tooltipText="Help">` is rejected as an unknown input. Why?

**Solution:** Host directive inputs are not automatically exposed. Add an `inputs` mapping in the host directive configuration, optionally aliasing it to a component-friendly name.

### Exercise 3: Pick the better API

The directive input is `rawPlacementMode`, but component users need a simple option called `placement`. How can the host mapping help?

**Solution:** Expose `rawPlacementMode: placement` in `hostDirectives.inputs`. The directive retains its internal name while consumers use the component's stable public API.

## Coding challenge: An accessible busy behavior

Create a standalone directive that binds `aria-busy` to an input, then compose it into a panel component and expose the input as `loading`.

**Solution:**

```ts
import { Directive, HostBinding, input } from '@angular/core';

@Directive({
  standalone: true,
})
export class BusyStateDirective {
  busy = input(false);

  @HostBinding('attr.aria-busy')
  get ariaBusy(): string | null {
    return this.busy() ? 'true' : null;
  }
}

@Component({
  selector: 'app-data-panel',
  standalone: true,
  hostDirectives: [{
    directive: BusyStateDirective,
    inputs: ['busy: loading'],
  }],
  template: '<ng-content />',
})
export class DataPanelComponent {}
```

Usage:

```html
<app-data-panel [loading]="isLoading">
  <p>Account details</p>
</app-data-panel>
```

The reusable directive supplies the host accessibility state, while the component publishes the friendly `loading` input.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
