# Chapter 002 - Understand Angular and Single-Page Applications

| [Course home](../README.md) | Previous: [Chapter 001 - Follow the Angular Learning Roadmap](./chapter-001-follow-the-angular-learning-roadmap.md) | Next: [Chapter 003 - Review Browser, DOM, and HTTP Foundations](./chapter-003-review-browser-dom-and-http-foundations.md) |

**Section:** Start here and setup  
**Prerequisites:** Chapter 001 and basic familiarity with a web page.  
**Core idea:** Angular organizes a browser application as components and provides a router, dependency injection, forms, HTTP tools, and build tooling so larger interfaces can grow in a consistent way.

## What Angular is

Angular is a front-end web framework. It runs code in the browser and helps turn application state into a user interface. A framework gives a team conventions and connected building blocks. Instead of every screen inventing its own way to display data, handle events, or share behavior, the app can use Angular's common patterns.

Angular is not the server or database. A typical full application has several parts:

```text
Angular app in the browser <---- HTTP ----> server API <----> database
          HTML and CSS                  business rules      stored data
```

The browser renders the interface. A server usually verifies access and performs trusted data operations. Never put private server credentials into front-end code because users can inspect files delivered to their browser.

## What a single-page application means

A single-page application, or SPA, starts by loading an application shell. After startup, the app can update the visible screen and navigate between views without asking the browser to download an entirely new document for every route. The URL still changes, and the browser's back and forward buttons should still work.

An SPA is not literally one screen. A shop may have product, search, cart, and account screens. A router maps URLs to those views. A component describes each piece of the rendered interface.

| Concern | Typical Angular building block |
| --- | --- |
| A reusable piece of screen | Component |
| A value displayed in markup | Template binding |
| Reusable non-visual behavior or data access | Service |
| Moving between URLs | Router |
| Supplying a dependency to a class | Dependency injection |
| Collecting and validating user input | Forms |
| Talking to an API | HTTP client |

## A tiny interactive component

This standalone component stores a count and changes it when a button is pressed:

```ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-counter',
  template: `
    <h1>Angular counter</h1>
    <p>Current value: {{ count() }}</p>
    <button type="button" (click)="increase()">Add one</button>
  `,
})
export class CounterComponent {
  count = signal(0);

  increase(): void {
    this.count.update((value) => value + 1);
  }
}
```

The class owns the counter state. `signal(0)` creates a value that can notify Angular when it changes. Calling `count()` reads the current value in the template. The click binding invokes the class method. This is one complete path from user action to state change to updated view.

## Angular compared with plain DOM code

With plain JavaScript, code often finds an element and changes it directly. In Angular, code usually changes application state and lets the template describe the resulting screen. The separation makes it easier to reason about a growing interface.

```ts
// Direct DOM style: change one element manually
document.querySelector('#status')!.textContent = 'Saved';

// Angular style: update state and let the template render it
status.set('Saved');
```

The Angular approach does not mean browser APIs are forbidden. It means templates and framework APIs should own ordinary application rendering. Direct DOM manipulation can become difficult to keep in sync and can conflict with server rendering.

## What Angular provides

- **Components and templates** organize the screen and its behavior.
- **Signals and RxJS integration** help represent changing values and asynchronous streams.
- **Dependency injection** supplies services to the parts that need them.
- **Router** maps URLs to views and supports guards, data loading, and lazy loading.
- **Forms** support user input and validation.
- **HTTP client** sends requests to a server API.
- **CLI and build system** create projects, run a local development server, test, and build production output.

These tools are connected. For example, a route can load a component, the component can receive a service, the service can make an HTTP request, and the template can display loading, success, or error state.

## Common misconceptions

- **Angular replaces JavaScript:** Angular is written for TypeScript and runs as JavaScript in the browser. JavaScript knowledge remains useful.
- **An SPA has no URLs:** SPAs use URLs and should support browser navigation.
- **The browser is a trusted environment:** browser code is visible and can be changed by its user. The server must enforce permissions.
- **Every app needs server rendering:** rendering strategy depends on content, SEO, performance, and hosting needs.
- **A component should do everything:** components should coordinate the view. Shared data access or business logic often belongs in a service.

## Quick questions with answers

1. **Is Angular a back-end framework?** No. It primarily builds the client-side interface. A server API handles trusted operations and persistence.
2. **Does a SPA contain only one view?** No. It can have many views selected by URL through a router.
3. **What changes after the user clicks the counter button?** The signal changes, and Angular updates the text that reads it.
4. **Where should authorization rules be enforced?** On the server. Hiding a button in the browser is not sufficient security.
5. **Why use a framework for a large interface?** Shared conventions make rendering, navigation, data flow, and testing more consistent.

## Exercises with solved answers

### Exercise 1: trace the data flow

In the counter example, trace the click from the user's action to the new paragraph text.

**Solution:** The button's `(click)` binding calls `increase()`. The method updates the `count` signal. The template reads `count()`, so Angular refreshes the displayed value.

### Exercise 2: choose the right layer

A user selects a new route. Which part chooses the view for that URL?

**Solution:** The Angular Router matches the URL to a route configuration and displays the configured component.

### Exercise 3: identify trusted work

Should the browser decide that a user is allowed to delete another person's account?

**Solution:** No. The server must verify the authenticated identity and permission before performing the deletion. The browser can offer a convenient interface, but it cannot be trusted to enforce the rule.

## Coding challenge: a two-state status panel

Create a component that shows `Not saved` at first. Clicking the button should change the message to `Saved` and change the button label to `Edit again`.

**Solved solution:**

```ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-save-status',
  template: `
    <p aria-live="polite">{{ saved() ? 'Saved' : 'Not saved' }}</p>
    <button type="button" (click)="toggle()">
      {{ saved() ? 'Edit again' : 'Save' }}
    </button>
  `,
})
export class SaveStatusComponent {
  saved = signal(false);

  toggle(): void {
    this.saved.update((value) => !value);
  }
}
```

The live region makes the changing message easier to notice for assistive technology. The boolean signal is the single source of truth for both the message and button label.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
