# Chapter 001 - Follow the Angular Learning Roadmap

| [Course home](../README.md) | Next: [Chapter 002 - Understand Angular and Single-Page Applications](./chapter-002-understand-angular-and-single-page-applications.md) |

**Section:** Start here and setup  
**Prerequisites:** Basic computer use. Familiarity with HTML, CSS, and JavaScript helps, but the early chapters review them.  
**Core idea:** Learn Angular in layers. Understand the web platform and TypeScript, build small components, then add navigation, forms, server communication, testing, and production skills.

## What you will build toward

Angular is a framework for building interactive web applications. It gives an application a consistent way to organize screens, reusable UI pieces, data flow, navigation, and services. A large framework can feel like many unrelated tools at first. The roadmap connects those tools into one application.

Start with a small picture:

```text
Browser page
  -> Angular application
      -> components describe the screen
      -> services provide shared behavior and data
      -> router selects a screen for the current URL
      -> forms collect and validate user input
      -> HTTP client talks to a server
```

The order matters. A route loads a component, so components should feel familiar before routing. A form submits data, so templates and event handling should come first. An API request has loading and error states, so state and asynchronous basics are useful before HTTP.

## The learning path

1. **Foundations and setup:** browser, JavaScript, TypeScript, Node.js, npm, the CLI, and project files.
2. **Components and templates:** display data, listen to events, conditionally render elements, and compose screens.
3. **Reusable behavior:** inputs, outputs, directives, pipes, projected content, and lifecycle.
4. **Reactivity and architecture:** signals, observables, services, dependency injection, and state ownership.
5. **Application features:** routes, forms, and HTTP requests.
6. **Production skills:** testing, accessibility, security, performance, server rendering, and deployment.

Keep one practice app across the course. A useful beginner project is a reading list. First show a title and a few book cards. Then add a form, filters, multiple routes, saved data, and tests. Each new concept has a concrete place to go.

## Your first Angular-shaped example

A component combines a TypeScript class with a template. The class holds the value and the template displays it:

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-greeting',
  template: `
    <h1>{{ heading }}</h1>
    <p>{{ message }}</p>
  `,
})
export class GreetingComponent {
  heading = 'Hello, Angular';
  message = 'This screen is rendered by a component.';
}
```

`@Component` describes the component to Angular. The selector names its host element when another template uses it. The class provides state. Double braces in the template display a value as text. Later chapters explain each part carefully, including why user-provided text should be rendered as text instead of trusted markup.

## Set up when you are ready to practice

Install a supported Node.js release, then use the Angular CLI to create and run a project:

```bash
npm install -g @angular/cli
ng new reading-list
cd reading-list
ng serve --open
```

The CLI asks setup questions and creates a project with a working starting point. Keep the initial choices simple. Use the generated files and scripts for your installed Angular version because defaults can change over time. If a command fails, read the first useful error line, confirm that Node.js and npm are available, and check that the terminal is inside the project directory.

## How to study each chapter

- Read the explanation once, then type the example instead of only copying it.
- Predict what the page will show before running the code.
- Change one thing at a time and explain the result in your own words.
- Try each exercise before reading its solution.
- Keep a short note of mistakes and how you corrected them.
- Finish a small feature before moving to the next subject.

You do not need to memorize every API. Learn how to identify the problem, find the Angular concept that owns it, and verify the behavior in a running app and a test.

## Common beginner mistakes

- **Learning syntax without making a page:** small features help connect class, template, and browser behavior.
- **Mixing every concern into one component:** split a screen when a part has its own responsibility or can be reused.
- **Skipping TypeScript basics:** Angular examples become harder to read when types, classes, and imports are unfamiliar.
- **Adding libraries before understanding built-in tools:** first learn the framework features that solve the basic case.
- **Treating a successful build as proof of a good app:** also check keyboard use, validation, loading states, errors, and tests.

## Quick questions with answers

1. **What is the recommended learning order?** Start with web and TypeScript foundations, then components and templates, followed by services, routing, forms, HTTP, and production practices.
2. **Why learn components before routing?** Routes display components, so understanding components makes route configuration easier to reason about.
3. **Do you need to memorize every API?** No. Understand the purpose and data flow, then practice looking up exact syntax in your installed project and its tooling.
4. **What should you build while learning?** A small app that grows gradually, such as a reading list or task tracker.
5. **What does a component contain?** A TypeScript class and metadata, plus a template and optionally styles.

## Exercises with solved answers

### Exercise 1: put topics in order

Arrange these topics for a beginner: routing, TypeScript basics, components, HTTP requests.

**Solution:** TypeScript basics, components, routing, then HTTP requests. HTTP can be introduced before routing in a tiny example, but this order gives a smooth app-building path.

### Exercise 2: plan one feature

For a reading list screen, name one responsibility for a component, one for a service, and one for a route.

**Solution:** A component displays books and handles screen interactions. A service can load or save reading-list data. A route maps a URL such as `/books` to the reading-list screen component.

### Exercise 3: identify the displayed values

In the example above, which class properties are shown in the template?

**Solution:** `heading` and `message` are displayed by the two interpolation expressions.

## Coding challenge: make a welcome component

Create a component that displays a course title, a short sentence, and three learning milestones. Use a typed array so the milestones can be rendered as a list.

**Solved solution:**

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-course-welcome',
  template: `
    <main>
      <h1>{{ title }}</h1>
      <p>{{ introduction }}</p>
      <ol>
        @for (milestone of milestones; track milestone.id) {
          <li>{{ milestone.label }}</li>
        }
      </ol>
    </main>
  `,
})
export class CourseWelcomeComponent {
  title = 'Learn Angular by building';
  introduction = 'Start with a small feature and improve it step by step.';
  milestones = [
    { id: 1, label: 'Build a reusable component' },
    { id: 2, label: 'Add a validated form' },
    { id: 3, label: 'Load data from a service' },
  ];
}
```

The `@for` block repeats one list item per milestone. Tracking by a stable `id` helps Angular match each item when the list changes. The next chapters unpack these ideas in order.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
