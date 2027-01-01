# Chapter 112 - Add Motion with CSS and Angular

Motion can explain that an item appeared, help connect a user action to its result, or draw attention to a state change. Use it sparingly. A fast, subtle transition can improve clarity, while constant or large motion can distract users or cause discomfort.

## Prefer CSS for new animations

Modern Angular supports `animate.enter` and `animate.leave` for elements entering or leaving the DOM. These bindings apply CSS classes for the duration of the animation. The styles can use CSS transitions or keyframes.

```ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-notice',
  standalone: true,
  template: `
    <button type="button" (click)="visible.update(value => !value)">
      Toggle notice
    </button>

    @if (visible()) {
      <p class="notice" animate.enter="notice-enter" animate.leave="notice-leave">
        Your changes have been saved.
      </p>
    }
  `,
  styleUrl: './notice.component.css'
})
export class NoticeComponent {
  visible = signal(true);
}
```

```css
.notice {
  padding: 1rem;
  border-radius: 0.5rem;
  background: #e3f5e8;
  color: #164b25;
}

.notice-enter {
  animation: notice-in 180ms ease-out both;
}

.notice-leave {
  animation: notice-out 120ms ease-in both;
}

@keyframes notice-in {
  from { opacity: 0; transform: translateY(-0.4rem); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes notice-out {
  from { opacity: 1; }
  to { opacity: 0; }
}
```

The exact class binding syntax is supported by current Angular templates. Confirm feature availability in the Angular version used by your workspace. The element must actually be inserted or removed from the DOM for enter or leave behavior to run. Hiding an element with only `visibility` or `opacity` does not create a DOM enter or leave event.

## Animate ordinary state changes with CSS classes

For an element that stays in the DOM, toggle a class and use CSS transitions:

```ts
@Component({
  selector: 'app-panel',
  standalone: true,
  template: `
    <button type="button" (click)="open.update(value => !value)">
      Toggle details
    </button>
    <section class="panel" [class.panel--open]="open()">
      Details are visible when the panel is expanded.
    </section>
  `,
  styles: [`
    .panel { opacity: 0; transform: translateY(-0.5rem); transition: opacity 160ms ease, transform 160ms ease; }
    .panel--open { opacity: 1; transform: translateY(0); }
  `
})
export class PanelComponent {
  open = signal(false);
}
```

In a real expandable panel, also use semantic disclosure markup such as a button with `aria-expanded` and a relationship to the panel. Animation should not replace correct interaction semantics.

## Legacy animation package

Older Angular applications may use the `@angular/animations` package with trigger metadata. That package is deprecated as of Angular 20.2. For new work, prefer native CSS with `animate.enter` and `animate.leave`. Existing applications can migrate gradually, checking each transition and test behavior. Avoid adding a dependency to new components just to reproduce a simple fade or slide.

There can be cases where a JavaScript animation library is useful for complex timelines or precise programmatic control. Keep it focused, account for bundle size, and test how it behaves when an element is removed or when the user prefers reduced motion.

## Respect reduced-motion preferences

Some people experience discomfort from movement. Use the `prefers-reduced-motion` media query to simplify or remove nonessential effects:

```css
@media (prefers-reduced-motion: reduce) {
  .notice-enter,
  .notice-leave {
    animation-duration: 1ms;
  }

  .panel {
    transition-duration: 1ms;
  }
}
```

Keep meaningful state changes perceivable without relying only on motion. A saved state should also have text or another non-motion cue.

## Choose properties carefully

Animating `transform` and `opacity` is often smoother than repeatedly changing layout-heavy properties such as width, height, or position in document flow. Avoid `transition: all`, because it can animate properties you did not intend. Specify the properties that should change and keep durations short for routine feedback.

## Test animations

- Confirm the element enters and leaves at the expected times.
- Check that leave transitions do not trap focus or block interactions unexpectedly.
- Verify the reduced-motion experience.
- Keep unit tests focused on DOM state and behavior. Do not make every test depend on exact animation timing.
- Check in a real browser, since test environments may not run CSS animation behavior exactly like a browser.

## Quick review

1. Which Angular bindings help animate DOM insertion and removal?
2. When does `animate.leave` run?
3. What is the status of the legacy `@angular/animations` package in current Angular?
4. How should an app respond to reduced-motion preference?

### Answers

1. `animate.enter` and `animate.leave` apply CSS classes or animation callbacks as elements enter or leave.
2. It runs when Angular removes the bound element from the DOM.
3. It is deprecated as of Angular 20.2, and new code should generally use native CSS with enter and leave support.
4. Reduce or remove nonessential motion while preserving a clear non-motion indication of state.

## Exercises with solutions

### Exercise 1: Choose an animation mechanism

An alert is conditionally added to the page and fades in. Which Angular mechanism fits?

**Solution:** Use `animate.enter` with a CSS class containing a short fade animation. If the alert is removed with a conditional block, pair it with `animate.leave` for removal.

### Exercise 2: Fix a nonfunctional leave animation

An element has `animate.leave`, but it is hidden by setting `opacity: 0` while remaining in the DOM. Why does the leave hook not run?

**Solution:** `animate.leave` responds to DOM removal. Toggling opacity leaves the element present. Use a conditional that removes it or use an ordinary state class and CSS transition for the visible state change.

### Exercise 3: Improve accessibility

A panel slides open, but screen readers are not told whether it is open. What should be added?

**Solution:** Use a real button to toggle the panel and bind its `aria-expanded` value to the open state. Connect the button to the panel with an appropriate `aria-controls` identifier.

## Coding challenge with solution

### Challenge: Build an accessible animated disclosure

Create a button that toggles a details panel. Animate the panel entering and leaving, expose the expanded state to assistive technology, and reduce motion when requested.

### Solution

```ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-help-disclosure',
  standalone: true,
  template: `
    <button
      type="button"
      aria-controls="help-details"
      [attr.aria-expanded]="expanded()"
      (click)="expanded.update(value => !value)">
      {{ expanded() ? 'Hide' : 'Show' }} help
    </button>

    @if (expanded()) {
      <div id="help-details" class="details" animate.enter="details-in" animate.leave="details-out">
        <p>Choose a topic to see its explanation.</p>
      </div>
    }
  `,
  styles: [`
    .details-in { animation: details-enter 160ms ease-out both; }
    .details-out { animation: details-leave 100ms ease-in both; }

    @keyframes details-enter {
      from { opacity: 0; transform: translateY(-0.25rem); }
      to { opacity: 1; transform: translateY(0); }
    }

    @keyframes details-leave {
      from { opacity: 1; }
      to { opacity: 0; }
    }

    @media (prefers-reduced-motion: reduce) {
      .details-in, .details-out { animation-duration: 1ms; }
    }
  `]
})
export class HelpDisclosureComponent {
  expanded = signal(false);
}
```

When the panel is collapsed, it is removed from the DOM, so its content is not focusable. The button remains available and announces the expanded state. For production, verify focus behavior and reduced-motion behavior in a browser.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
