# Chapter 026 - Configure Component Host Elements and Attributes

| [Course home](../README.md) | Previous: [Chapter 025 - Use Global Styles, CSS Variables, and Style Organization](./chapter-025-use-global-styles-css-variables-and-style-organization.md) | Next: [Chapter 027 - Understand Angular Directives](./chapter-027-understand-angular-directives.md) |

**Section:** Components, templates, and styling  
**Prerequisites:** Chapters 013 and 024.  
**Core idea:** Every component has a host element, the custom tag that contains its rendered template. Host metadata can bind classes, attributes, properties, and event listeners to that element.

## Identify the host

When a parent uses a component, the selector creates its host element:

```html
<app-status-badge></app-status-badge>
```

The `app-status-badge` element is the host. The component template renders inside it. Host styles can set its display or layout, and host bindings can reflect component state on that element.

```css
:host {
  display: inline-flex;
  align-items: center;
}
```

## Bind a host class or attribute

Use the `host` metadata property for a concise binding:

```ts
@Component({
  selector: 'app-status-badge',
  host: {
    '[class.is-warning]': 'warning',
    '[attr.aria-label]': 'accessibleLabel',
  },
  template: '<span>{{ text }}</span>',
})
export class StatusBadgeComponent {
  warning = false;
  accessibleLabel = 'Status: ready';
  text = 'Ready';
}
```

When `warning` becomes true, Angular adds the class to the host. The ARIA label gives the custom element an accessible name when that is appropriate. Choose a semantic role and name based on the actual interaction, not just the visual appearance.

## Bind properties and attributes intentionally

Use property binding for DOM properties and `attr.` for actual attributes:

```ts
host: {
  '[tabIndex]': 'focusable ? 0 : -1',
  '[attr.data-state]': 'state',
}
```

Attributes such as `aria-*` and `data-*` use attribute binding. A `tabIndex` property controls keyboard focusability. Do not add every custom element to the normal tab order. Only interactive controls should be keyboard-focusable.

## Listen to a host event carefully

The `host` metadata can register an event listener:

```ts
@Component({
  selector: 'app-help-panel',
  host: { '(keydown.escape)': 'closeHelp()' },
  template: '<ng-content />',
})
export class HelpPanelComponent {
  closeHelp(): void {
    console.log('Close help panel');
  }
}
```

Use host listeners only when the component genuinely needs that host event. A click bubbles from nested elements, so a host click listener may run when a child control is clicked. Prefer binding an event to the actual button or input when that is the true interaction target.

## Make styling hooks intentional

Host classes and attributes are useful when they form a clear component API. A parent should not depend on undocumented internal class names. Prefer documented inputs for behavior and CSS custom properties or explicit host classes for styling.

## Common beginner mistakes

- **Confusing host and template root:** the host is outside the component template.
- **Binding an ARIA attribute as a property:** use `[attr.aria-label]`.
- **Making every custom component focusable:** only interactive elements need keyboard focus.
- **Adding a bubbling click listener to a broad host:** clicks from nested controls can trigger it.
- **Using CSS to reach through component boundaries:** prefer host styles and documented customization hooks.

## Quick questions with answers

1. **What is the host element?** The custom element created where the component selector is used.
2. **How do you conditionally add a host class?** Bind it through `host` metadata, such as `'[class.active]': 'isActive'`.
3. **How do you set a host ARIA label?** Use an attribute binding such as `'[attr.aria-label]': 'accessibleLabel'`.
4. **Why can a host click listener receive unexpected clicks?** Click events bubble from child elements.
5. **Should every component host be in the tab order?** No. Only interactive controls should be keyboard-focusable.

## Exercises with solved answers

### Exercise 1: bind a selected class

Add `is-selected` to the host whenever the component property `selected` is true.

**Solution:**

```ts
host: { '[class.is-selected]': 'selected' }
```

### Exercise 2: set an accessible name

Bind the component property `description` to the host's `aria-label` attribute.

**Solution:**

```ts
host: { '[attr.aria-label]': 'description' }
```

### Exercise 3: diagnose a click handler

A child button click also triggers the component host click handler. Why?

**Solution:** The click bubbles from the button to its ancestor host. Attach the handler to the intended button or stop propagation only when the interaction design specifically requires it.

## Coding challenge: build an accessible status host

Create a status badge that adds a warning class, sets its accessible label, and displays the status text.

**Solved solution:**

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-status-badge',
  host: {
    '[class.warning]': 'warning',
    '[attr.aria-label]': 'label',
  },
  template: '<span>{{ status }}</span>',
  styles: `
    :host { display: inline-flex; border-radius: 999px; padding: 0.25rem 0.75rem; }
    :host(.warning) { background: #fef3c7; color: #78350f; }
  `,
})
export class StatusBadgeComponent {
  warning = true;
  label = 'Status: needs attention';
  status = 'Needs attention';
}
```

The host owns the reusable status class and accessible label. A parent can use the badge through its selector without targeting the internal span.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
