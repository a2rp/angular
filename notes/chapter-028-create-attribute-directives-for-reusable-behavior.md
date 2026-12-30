# Chapter 028 - Create Attribute Directives for Reusable Behavior

| [Course home](../README.md) | Previous: [Chapter 027 - Understand Angular Directives](./chapter-027-understand-angular-directives.md) | Next: [Chapter 029 - Build Structural Directives and Work with TemplateRef](./chapter-029-build-structural-directives-and-work-with-templateref.md) |

**Section:** Components, templates, and styling  
**Prerequisites:** Chapter 027.  
**Core idea:** An attribute directive attaches reusable behavior to an existing element. It can read an input, react to state, and control host properties without creating its own template.

## Build a simple highlight directive

Use a selector in square brackets to apply a directive to an element that has a matching attribute:

```ts
import { Directive, Input } from '@angular/core';

@Directive({
  selector: '[appHighlight]',
  host: {
    '[class.highlighted]': 'appHighlight',
  },
})
export class HighlightDirective {
  @Input() appHighlight = false;
}
```

The selector `[appHighlight]` matches an attribute on an element. The input value controls the `highlighted` class on the host. The directive has no template, so it enhances the element rather than creating a new UI region.

## Apply the directive

A standalone component imports the directive and binds its input:

```ts
@Component({
  selector: 'app-book-note',
  imports: [HighlightDirective],
  template: `
    <p [appHighlight]="important">Check the return date.</p>
  `,
  styles: '.highlighted { background: #fef3c7; }',
})
export class BookNoteComponent {
  important = true;
}
```

If the directive input name matches its selector, `[appHighlight]="important"` both applies the directive and passes the value. A static usage such as `appHighlight` supplies the attribute but no true input value unless the directive defines a suitable default.

## Use a directive for shared behavior

Attribute directives are useful for repeated behavior such as a visual emphasis rule, focus behavior, or an interaction policy. Keep the directive focused. If it starts building a large interface or holding unrelated application data, a component or service may be a better choice.

Consider these alternatives before creating one:

- One conditional class: use `[class.highlighted]="important"`.
- Several coordinated DOM behaviors: a directive may be a good fit.
- A reusable card with its own content: create a component.
- Shared data access: create a service.

## Work with host properties

The `host` metadata is a declarative way to bind host classes, attributes, and events. For direct element operations, Angular exposes APIs such as `ElementRef` and `Renderer2`; use them only when the behavior genuinely needs an element operation. Prefer host bindings for straightforward classes and attributes.

Directly accessing browser globals can cause problems during server rendering and tests. A directive should avoid assumptions about the DOM that are not guaranteed in every runtime.

## Make behavior keyboard-friendly

If a directive adds an interaction, make sure the host is a suitable interactive element. A visual highlight should not change keyboard behavior. A directive that adds keyboard shortcuts should document the keys and avoid interfering with standard input controls.

## Test a directive

A directive test can create a host component, apply the directive, change its input, and verify the resulting behavior. Test both the enabled and disabled cases. When a directive depends on a browser API, isolate or mock that dependency so the test remains deterministic.

## Common beginner mistakes

- **Creating a directive for a visual effect already handled by a class binding:** prefer the simpler API when there is no reusable behavior.
- **Forgetting to import the directive:** standalone consumers need it in `imports`.
- **Using a broad selector:** make the selector specific to your directive name.
- **Directly changing DOM nodes unnecessarily:** use host metadata or normal Angular bindings.
- **Giving a directive too many responsibilities:** keep one clear behavior per directive.

## Quick questions with answers

1. **Does an attribute directive create its own template?** No. It enhances the host element.
2. **What does `[appHighlight]` select?** An element carrying the `appHighlight` directive selector.
3. **How does a standalone component use the directive?** Import the directive in its `imports` array.
4. **When is a component a better choice?** When the reusable feature has its own markup and layout.
5. **What should be tested?** The directive's behavior for relevant input values and interactions.

## Exercises with solved answers

### Exercise 1: identify the selector

Write a directive selector for an attribute named `appFocusRing`.

**Solution:**

```ts
@Directive({ selector: '[appFocusRing]' })
```

### Exercise 2: choose a simpler solution

One paragraph needs a class when `warning` is true. There is no reusable behavior. Should you create a directive?

**Solution:** No. Use `[class.warning]="warning"` directly.

### Exercise 3: test both states

What two values should a boolean highlight directive test?

**Solution:** Test `true`, which applies the class, and `false`, which removes it.

## Coding challenge: make an important-note directive

Create a directive called `appImportant` that adds a CSS class when its input is true. Apply it to a paragraph in a standalone component.

**Solved solution:**

```ts
import { Directive, Input } from '@angular/core';

@Directive({
  selector: '[appImportant]',
  host: { '[class.important-note]': 'appImportant' },
})
export class ImportantDirective {
  @Input() appImportant = false;
}
```

```ts
@Component({
  selector: 'app-note',
  imports: [ImportantDirective],
  template: '<p [appImportant]="isImportant">Remember to return the book.</p>',
  styles: '.important-note { border-inline-start: 0.25rem solid #b45309; padding: 0.75rem; }',
})
export class NoteComponent {
  isImportant = true;
}
```

The directive owns a reusable host class binding. The component controls whether it is active through a typed boolean value.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
