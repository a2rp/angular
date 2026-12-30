# Chapter 107 - Use Angular Components as Browser Custom Elements

Angular Elements packages an Angular component as a browser custom element. A custom element has a dash-separated tag name, such as `<user-greeting>`, and can be used in ordinary HTML after the browser registers it. This is useful when an Angular component must be embedded in a non-Angular page or shared across applications that do not use the same framework.

Use this approach when framework interoperability is a real requirement. If all consumers already run the same Angular app, a normal Angular component or library is usually simpler.

## Understand the two parts

An Angular custom element needs:

1. An Angular component that defines the template and behavior.
2. A browser custom element definition that associates a tag name with the component.

The browser's custom element registry rejects duplicate registrations of the same name. Register each name once, and use a unique prefix to avoid collisions with other scripts.

## Create a component for embedding

```ts
import { Component, input } from '@angular/core';

@Component({
  selector: 'app-user-greeting',
  standalone: true,
  template: `<p class="greeting">Hello, {{ name() }}!</p>`,
  styles: [`.greeting { font-weight: 600; }`]
})
export class UserGreetingComponent {
  name = input('Guest');
}
```

The component uses a modern signal input. When a component is turned into a custom element, Angular maps its inputs to element attributes and properties. Attribute names are converted to dash-case, so the `userName` input conventionally appears as `user-name` in HTML. Verify the exact mapping for the Angular version and component API in use.

## Register the element

Angular Elements provides `createCustomElement` to adapt an Angular component. A simplified registration looks like this:

```ts
import { createApplication } from '@angular/platform-browser';
import { createCustomElement } from '@angular/elements';
import { UserGreetingComponent } from './user-greeting.component';

async function registerGreeting(): Promise<void> {
  const app = await createApplication({
    providers: []
  });

  const elementConstructor = createCustomElement(UserGreetingComponent, {
    injector: app.injector
  });

  if (!customElements.get('study-user-greeting')) {
    customElements.define('study-user-greeting', elementConstructor);
  }
}

void registerGreeting();
```

The application's bootstrap and bundling arrangement may differ. Make sure the Angular runtime and component code are included in the generated JavaScript bundle that the host page loads.

## Consume the element in HTML

After the registration script has loaded, a plain HTML page can use the element:

```html
<study-user-greeting name="Mira"></study-user-greeting>
<script src="dist/greeting-element.js" defer></script>
```

For elements registered after the parser encounters the tag, the browser upgrades matching elements after registration. Using `defer` helps load scripts without blocking HTML parsing, but ensure registration finishes before relying on custom-element behavior.

## Pass properties and listen for events

Attributes are strings. For objects, arrays, booleans with complex semantics, or values that should not be serialized, set a DOM property from JavaScript:

```js
const widget = document.querySelector('study-user-greeting');
widget.name = 'Mira';
```

Angular outputs can be exposed as custom DOM events. A component can emit an event, and a host page can listen using the standard DOM API:

```js
document
  .querySelector('study-user-picker')
  .addEventListener('userSelected', event => {
    console.log('Selected user:', event.detail);
  });
```

The exact event name and event detail depend on the Angular output mapping. Document them as part of the element's public contract. Consumers should not need to know Angular internals.

## Style and isolate the element

Component styles can be encapsulated by Angular's view encapsulation mode, but the host page still needs to account for layout, fonts, and global CSS. Define a clear host display behavior where needed:

```css
study-user-greeting {
  display: block;
  margin-block: 1rem;
}
```

Do not assume the custom element will automatically inherit the host page's design system. Decide which styles are owned by the element and which are configured by the host. Shadow DOM is a separate browser feature and is not automatically required for Angular Elements.

## Accessibility and lifecycle

Custom elements should have meaningful semantics, keyboard behavior, labels, and focus handling. If the component represents a button or form control, implement the corresponding behavior rather than using a generic tag with misleading visuals.

When the element is detached, Angular can clean up its component instance through the custom-element adapter lifecycle. Avoid global listeners or timers that outlive the element. Test adding, removing, and re-adding an element in the host page.

## When not to use Angular Elements

- The component is only used inside one Angular application.
- A shared Angular library already solves the reuse requirement.
- The embed needs a very small bundle and loading the Angular runtime would be excessive.
- Consumers need a stable framework-neutral API but the current component exposes framework-specific types.

In those cases, consider a framework-neutral web component or a shared library appropriate to the consumers.

## Quick review

1. What is a browser custom element?
2. Why must a custom element name contain a hyphen?
3. When should a value be assigned as a DOM property instead of an HTML attribute?
4. Why should the element's events be documented?

### Answers

1. It is a browser-registered element with a custom tag name and defined behavior.
2. The hyphen distinguishes custom names from built-in HTML element names.
3. Use a property for values that are not naturally represented as strings, such as objects, arrays, or complex state.
4. Host applications need a stable contract describing event names and payloads without depending on framework internals.

## Exercises with solutions

### Exercise 1: Choose an integration style

Three Angular applications in the same workspace share a date picker. There is no non-Angular host. Should it be a custom element?

**Solution:** A shared Angular library is usually a better fit. It avoids custom-element registration and provides a direct Angular API.

### Exercise 2: Avoid a duplicate registration error

Two scripts both call `customElements.define('study-user-greeting', ...)`. What should the registration code do?

**Solution:** Ensure registration runs once or check `customElements.get('study-user-greeting')` before defining the name. The tag names should also be unique to the project.

### Exercise 3: Attribute or property?

The host page needs to pass an array of selected records to a custom element. Which mechanism is suitable?

**Solution:** Assign the array as a DOM property, for example `element.records = records`. An HTML attribute is text and would require serialization and parsing.

## Coding challenge with solution

### Challenge: Add a reset event to an embedded counter

Create an Angular component with a number input and a button. Clicking the button resets the value and emits a `counterReset` output carrying the new value. Show the host page listening for that event.

### Solution

```ts
import { Component, input, output } from '@angular/core';

@Component({
  selector: 'app-embedded-counter',
  standalone: true,
  template: `
    <p>Current count: {{ count() }}</p>
    <button type="button" (click)="reset()">Reset</button>
  `
})
export class EmbeddedCounterComponent {
  count = input(0);
  counterReset = output<number>();

  reset(): void {
    this.counterReset.emit(0);
  }
}
```

```js
const counter = document.querySelector('study-embedded-counter');
counter.addEventListener('counterReset', event => {
  console.log('Counter reset to', event.detail);
});
```

When packaging the component, map and document the output event name and its `detail` payload, then test the element from a plain HTML page without Angular-specific host code.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
