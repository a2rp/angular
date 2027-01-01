# Chapter 093 - Build Accessible Angular Interfaces

| [Course home](../README.md) | Previous: [Chapter 092 - Localize Angular Applications for Languages and Regions](./chapter-092-localize-angular-applications-for-languages-and-regions.md) | Next: [Chapter 094 - Profile Angular Applications and Find Performance Bottlenecks](./chapter-094-profile-angular-applications-and-find-performance-bottlenecks.md) |

**Section:** Accessibility, performance, and quality  
**Prerequisites:** Chapters 006, 014, 017, 020, and 071.  
**Core idea:** Accessible interfaces let people use the application with different abilities, devices, and input methods. Start with semantic HTML, keyboard support, visible focus, clear names, and announced state changes before adding custom ARIA behavior.

## Use semantic HTML first

Use headings for page structure, buttons for actions, anchors for navigation, labels for form controls, and lists for collections. Native elements already provide keyboard and assistive technology behavior.

```html
<main>
  <h1>Course catalog</h1>
  <nav aria-label="Course sections">...</nav>
  <button type="button" (click)="refresh()">Refresh</button>
</main>
```

Avoid using a clickable `<div>` when a button is appropriate. Custom controls require careful roles, keyboard handling, focus, and state management.

## Keyboard access and focus

Ensure every interactive control can be reached and used with a keyboard. Preserve a visible focus indicator, follow a logical tab order, and do not trap focus unless implementing a proper modal dialog.

```css
:focus-visible {
  outline: 3px solid currentColor;
  outline-offset: 2px;
}
```

Do not remove browser focus styling without a visible replacement that meets contrast needs.

## Names, roles, and states

Give controls accessible names. Associate labels with inputs. Use ARIA only to fill gaps that semantic HTML cannot express.

```html
<button type="button" [attr.aria-expanded]="expanded()" (click)="toggle()">
  Filters
</button>
<section [hidden]="!expanded()" aria-label="Product filters">...</section>
```

Keep ARIA state synchronized with the actual UI. Incorrect ARIA can make an interface less accessible than native markup.

## Images and media

Provide meaningful alternative text for informative images. Use empty alt text for decorative images so they are ignored by screen readers. Provide captions or transcripts for media when needed.

## Color, contrast, and motion

Do not convey status by color alone. Check text and control contrast. Respect reduced-motion preferences and avoid flashing content. Motion should support understanding and remain controllable.

## Announce dynamic updates

Use appropriate live regions for important dynamic feedback such as saved status or validation summaries:

```html
<p role="status">{{ saveMessage() }}</p>
```

Do not make every changing value a live announcement. Excessive announcements interrupt users.

## Dialogs and menus

Use native dialog or a well-tested accessible component. A modal should have an accessible name, move focus inside when opened, keep keyboard focus within the modal, close predictably, and return focus to the trigger. Menus need expected keyboard behavior, not only `role="menu"` attributes.

## Test accessibility

Test with keyboard only, browser zoom, screen reader spot checks, automated accessibility checks, and real user feedback where possible. Automated tools catch some issues but cannot determine whether content is understandable or a workflow is usable.

## Common beginner mistakes

- Using ARIA roles instead of choosing a semantic element.
- Creating clickable non-button elements without keyboard support.
- Removing focus outlines.
- Relying on color alone to explain success or error.
- Using `aria-live` for every tiny update.
- Assuming automated scans prove complete accessibility.

## Quick questions with answers

1. **What should be preferred before adding ARIA?** Semantic HTML elements.
2. **What must keyboard users be able to see?** The current focus location.
3. **Should decorative images have descriptive alt text?** Usually no; use empty alternative text.
4. **What does a status live region help with?** Announcing important dynamic feedback to assistive technology.
5. **Do automated tools catch every accessibility issue?** No.

## Exercises with solutions

### Exercise 1: Navigation or action

A control moves to another page. Which semantic element is appropriate?

**Solution:** An anchor with a router link, because it represents navigation.

### Exercise 2: Icon-only button

An icon button has no text. What is needed?

**Solution:** An accessible name, such as `aria-label="Close dialog"`, or visually hidden text.

### Exercise 3: Success indicator

A form changes a border to green after save. Is that sufficient feedback?

**Solution:** No. Provide text or another non-color cue, and consider a concise status announcement.

## Coding challenge: Accessible disclosure

Build a button that exposes a panel and keeps `aria-expanded` synchronized with its visibility.

**Solution:**

```ts
@Component({
  selector: 'app-disclosure',
  standalone: true,
  template: `
    <button type="button" [attr.aria-expanded]="open()" (click)="open.update(value => !value)">
      Delivery details
    </button>
    <section [hidden]="!open()" aria-label="Delivery details">
      <ng-content />
    </section>
  `,
})
export class DisclosureComponent {
  open = signal(false);
}
```

The native button supports keyboard activation, and its expanded state reflects the panel state. Verify focus visibility and that hidden content is not focusable.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
