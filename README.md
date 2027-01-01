# Angular Notes

![Angular Notes overview](screenshot.png)

A beginner-friendly, hands-on learning path for building Angular applications with TypeScript. The 114 lessons move from web and TypeScript foundations through components, templates, routing, forms, APIs, testing, rendering, security, performance, and deployment.

Every lesson contains original explanations, practical examples, quick review questions with answers, solved exercises, and a solved coding challenge. Examples are designed for beginners and should be checked against the Angular version used by your project, especially when a feature changes between releases.

## Contents

- [Who these notes are for](#who-these-notes-are-for)
- [Prerequisites](#prerequisites)
- [Set up and run an Angular app](#set-up-and-run-an-angular-app)
- [How to study](#how-to-study)
- [What you will learn](#what-you-will-learn)
- [Course map](#course-map)
- [Practice projects](#practice-projects)
- [How to use examples and solutions](#how-to-use-examples-and-solutions)
- [Repository layout](#repository-layout)
- [License](#license)

## Who these notes are for

These notes are for learners who want to understand Angular from the ground up, and for developers who want a structured refresher. You can study the lessons in sequence or use the course map to revisit one subject.

## Prerequisites

You do not need prior Angular experience. Before starting, it helps to know:

- Basic HTML elements, forms, and semantic markup.
- CSS selectors, layout, and responsive styles.
- JavaScript variables, functions, arrays, objects, modules, and promises.
- Basic TypeScript types and interfaces. The early lessons introduce the parts Angular uses.
- How to open a terminal, move between folders, and run commands.

If one of these topics is new, begin at Lesson 001 and use Lessons 003 to 008 to build the foundation.

## Set up and run an Angular app

Install a Node.js release supported by the Angular version you plan to use. Check that Node.js and npm are available:

```bash
node --version
npm --version
```

Install the Angular CLI, create a starter project, and run its development server:

```bash
npm install -g @angular/cli
ng new my-angular-app
cd my-angular-app
ng serve --open
```

The CLI asks setup questions such as stylesheet format and whether to configure routing. Choose options that match the examples you plan to follow. The development server watches source files and refreshes the browser as you make changes. Use the project-local tooling and generated configuration when commands or options differ between Angular versions.

## How to study

1. Start with Lesson 001, then follow the numbered order for a full learning path.
2. Read the explanation, trace each example, and predict its result before running it.
3. Build a small local app and type the code yourself instead of only copying it.
4. Change one input or behavior at a time, then observe what changed.
5. Attempt review questions and exercises before checking the included answers.
6. Add each new concept to one small application as you progress through routing, forms, HTTP, testing, and deployment.
7. Revisit security, accessibility, performance, and production lessons before releasing an app.

Study in short sessions and keep notes about errors you encountered and how you solved them. Angular examples can depend on a project's version and configuration, so use the project's compiler errors and generated setup as clues when a snippet needs an adjustment.

## What you will learn

By the end of the course, you should be able to:

- Create and organize Angular workspaces, standalone components, templates, styles, directives, and pipes.
- Pass data between components and manage reactive UI state with signals and RxJS.
- Build injectable services and choose appropriate provider scopes.
- Configure routes, navigation, guards, resolvers, and lazy-loaded features.
- Create accessible forms, validate input, and communicate useful error states.
- Call HTTP APIs, handle request lifecycle and errors, and organize remote data.
- Apply security boundaries, rendering and hydration strategies, localization, and accessibility practices.
- Measure and improve performance, test important behavior, and debug application issues.
- Configure production builds, deployment, monitoring, service workers, reusable libraries, and workspace tooling.
- Plan feature boundaries and complete a production-minded capstone application.

## Course map

The map is grouped by learning area. Each entry opens the corresponding lesson file. All 114 lessons are included.

### Start Here and Setup

- [Lesson 001 - Follow the Angular Learning Roadmap](lessons/chapter-001-follow-the-angular-learning-roadmap.md)
- [Lesson 002 - Understand Angular and Single-Page Applications](lessons/chapter-002-understand-angular-and-single-page-applications.md)
- [Lesson 003 - Review Browser, DOM, and HTTP Foundations](lessons/chapter-003-review-browser-dom-and-http-foundations.md)
- [Lesson 004 - Learn the JavaScript Essentials Angular Uses](lessons/chapter-004-learn-the-javascript-essentials-angular-uses.md)
- [Lesson 005 - Build a TypeScript Foundation](lessons/chapter-005-build-a-typescript-foundation.md)
- [Lesson 006 - Review HTML and CSS for Angular Templates](lessons/chapter-006-review-html-and-css-for-angular-templates.md)
- [Lesson 007 - Install Node.js, npm, and Development Tools](lessons/chapter-007-install-node-js-npm-and-development-tools.md)
- [Lesson 008 - Install and Use the Angular CLI](lessons/chapter-008-install-and-use-the-angular-cli.md)
- [Lesson 009 - Create, Run, and Explore an Angular Workspace](lessons/chapter-009-create-run-and-explore-an-angular-workspace.md)
- [Lesson 010 - Understand Angular Workspace Files and Configuration](lessons/chapter-010-understand-angular-workspace-files-and-configuration.md)

### Components, Templates, and Styling

- [Lesson 011 - Bootstrap a Standalone Angular Application](lessons/chapter-011-bootstrap-a-standalone-angular-application.md)
- [Lesson 012 - Understand NgModules and Existing Module-Based Projects](lessons/chapter-012-understand-ngmodules-and-existing-module-based-projects.md)
- [Lesson 013 - Build Your First Angular Component](lessons/chapter-013-build-your-first-angular-component.md)
- [Lesson 014 - Organize Component Templates and Styles](lessons/chapter-014-organize-component-templates-and-styles.md)
- [Lesson 015 - Display Values with Interpolation](lessons/chapter-015-display-values-with-interpolation.md)
- [Lesson 016 - Bind DOM Properties Safely](lessons/chapter-016-bind-dom-properties-safely.md)
- [Lesson 017 - Respond to User Actions with Event Binding](lessons/chapter-017-respond-to-user-actions-with-event-binding.md)
- [Lesson 018 - Connect View and State with Two-Way Binding](lessons/chapter-018-connect-view-and-state-with-two-way-binding.md)
- [Lesson 019 - Use Template Expressions and Local References](lessons/chapter-019-use-template-expressions-and-local-references.md)
- [Lesson 020 - Control Template Flow with if, for, and switch](lessons/chapter-020-control-template-flow-with-if-for-and-switch.md)
- [Lesson 021 - Render Collections with Stable Tracking](lessons/chapter-021-render-collections-with-stable-tracking.md)
- [Lesson 022 - Handle Empty, Loading, and Conditional Template States](lessons/chapter-022-handle-empty-loading-and-conditional-template-states.md)
- [Lesson 023 - Defer Non-Critical Views with Lazy Template Loading](lessons/chapter-023-defer-non-critical-views-with-lazy-template-loading.md)
- [Lesson 024 - Scope Component CSS with Encapsulation](lessons/chapter-024-scope-component-css-with-encapsulation.md)
- [Lesson 025 - Use Global Styles, CSS Variables, and Style Organization](lessons/chapter-025-use-global-styles-css-variables-and-style-organization.md)
- [Lesson 026 - Configure Component Host Elements and Attributes](lessons/chapter-026-configure-component-host-elements-and-attributes.md)
- [Lesson 027 - Understand Angular Directives](lessons/chapter-027-understand-angular-directives.md)
- [Lesson 028 - Create Attribute Directives for Reusable Behavior](lessons/chapter-028-create-attribute-directives-for-reusable-behavior.md)
- [Lesson 029 - Build Structural Directives and Work with TemplateRef](lessons/chapter-029-build-structural-directives-and-work-with-templateref.md)
- [Lesson 030 - Use Built-In Pipes for Display Formatting](lessons/chapter-030-use-built-in-pipes-for-display-formatting.md)

### Component Composition and Reactivity

- [Lesson 031 - Create and Test Custom Pipes](lessons/chapter-031-create-and-test-custom-pipes.md)
- [Lesson 032 - Understand Component Inputs and Outputs](lessons/chapter-032-understand-component-inputs-and-outputs.md)
- [Lesson 033 - Validate, Alias, and Transform Component Inputs](lessons/chapter-033-validate-alias-and-transform-component-inputs.md)
- [Lesson 034 - Emit Typed Events with Component Outputs](lessons/chapter-034-emit-typed-events-with-component-outputs.md)
- [Lesson 035 - Create Two-Way Component APIs with Model Inputs](lessons/chapter-035-create-two-way-component-apis-with-model-inputs.md)
- [Lesson 036 - Compose Components with Content Projection](lessons/chapter-036-compose-components-with-content-projection.md)
- [Lesson 037 - Query Child Views and Projected Content](lessons/chapter-037-query-child-views-and-projected-content.md)
- [Lesson 038 - Use Component Lifecycle Hooks Deliberately](lessons/chapter-038-use-component-lifecycle-hooks-deliberately.md)
- [Lesson 039 - Create and Load Dynamic Components](lessons/chapter-039-create-and-load-dynamic-components.md)
- [Lesson 040 - Use Host Directives and Reusable Component Behaviors](lessons/chapter-040-use-host-directives-and-reusable-component-behaviors.md)
- [Lesson 041 - Understand Angular Signals and Reactive State](lessons/chapter-041-understand-angular-signals-and-reactive-state.md)
- [Lesson 042 - Derive State with Computed Signals](lessons/chapter-042-derive-state-with-computed-signals.md)
- [Lesson 043 - Use Effects and Linked Signals Responsibly](lessons/chapter-043-use-effects-and-linked-signals-responsibly.md)
- [Lesson 044 - Use Signal-Based Inputs, Outputs, and Queries](lessons/chapter-044-use-signal-based-inputs-outputs-and-queries.md)
- [Lesson 045 - Choose Between Signals and Observables](lessons/chapter-045-choose-between-signals-and-observables.md)

### Services, Dependency Injection, and State

- [Lesson 046 - Create Reusable Services](lessons/chapter-046-create-reusable-services.md)
- [Lesson 047 - Understand Dependency Injection and inject()](lessons/chapter-047-understand-dependency-injection-and-inject.md)
- [Lesson 048 - Configure Providers and Provider Lifetimes](lessons/chapter-048-configure-providers-and-provider-lifetimes.md)
- [Lesson 049 - Use Injection Tokens and Environment Providers](lessons/chapter-049-use-injection-tokens-and-environment-providers.md)
- [Lesson 050 - Understand Hierarchical Injectors and Injection Context](lessons/chapter-050-understand-hierarchical-injectors-and-injection-context.md)
- [Lesson 051 - Test Services and Dependency Injection](lessons/chapter-051-test-services-and-dependency-injection.md)
- [Lesson 052 - Understand RxJS Observables and Subscriptions](lessons/chapter-052-understand-rxjs-observables-and-subscriptions.md)
- [Lesson 053 - Transform and Combine Streams with RxJS Operators](lessons/chapter-053-transform-and-combine-streams-with-rxjs-operators.md)
- [Lesson 054 - Handle RxJS Errors, Cancellation, and Cleanup](lessons/chapter-054-handle-rxjs-errors-cancellation-and-cleanup.md)
- [Lesson 055 - Connect RxJS Streams with Angular Signals](lessons/chapter-055-connect-rxjs-streams-with-angular-signals.md)
- [Lesson 056 - Choose a State Management Pattern for an Angular App](lessons/chapter-056-choose-a-state-management-pattern-for-an-angular-app.md)
- [Lesson 057 - Use Local and Shared State Across Components](lessons/chapter-057-use-local-and-shared-state-across-components.md)
- [Lesson 058 - Understand Change Detection and OnPush Components](lessons/chapter-058-understand-change-detection-and-onpush-components.md)
- [Lesson 059 - Build Applications with Zoneless Change Detection](lessons/chapter-059-build-applications-with-zoneless-change-detection.md)
- [Lesson 060 - Organize Features and Keep Angular Code Maintainable](lessons/chapter-060-organize-features-and-keep-angular-code-maintainable.md)

### Routing

- [Lesson 061 - Configure Angular Router and Define Routes](lessons/chapter-061-configure-angular-router-and-define-routes.md)
- [Lesson 062 - Navigate with RouterLink and Programmatic Navigation](lessons/chapter-062-navigate-with-routerlink-and-programmatic-navigation.md)
- [Lesson 063 - Read Route Parameters, Query Parameters, and Route Data](lessons/chapter-063-read-route-parameters-query-parameters-and-route-data.md)
- [Lesson 064 - Build Nested Routes and Router Outlets](lessons/chapter-064-build-nested-routes-and-router-outlets.md)
- [Lesson 065 - Protect Routes with Functional Guards](lessons/chapter-065-protect-routes-with-functional-guards.md)
- [Lesson 066 - Load Route Data with Resolvers](lessons/chapter-066-load-route-data-with-resolvers.md)
- [Lesson 067 - Lazy Load Routes and Feature Areas](lessons/chapter-067-lazy-load-routes-and-feature-areas.md)
- [Lesson 068 - Configure Redirects, Wildcards, Titles, and Navigation Errors](lessons/chapter-068-configure-redirects-wildcards-titles-and-navigation-errors.md)
- [Lesson 069 - Customize Route Reuse and Navigation Behavior](lessons/chapter-069-customize-route-reuse-and-navigation-behavior.md)
- [Lesson 070 - Test Angular Routing and Navigation](lessons/chapter-070-test-angular-routing-and-navigation.md)

### Forms and HTTP

- [Lesson 071 - Choose the Right Angular Forms Approach](lessons/chapter-071-choose-the-right-angular-forms-approach.md)
- [Lesson 072 - Build Template-Driven Forms](lessons/chapter-072-build-template-driven-forms.md)
- [Lesson 073 - Build Typed Reactive Forms](lessons/chapter-073-build-typed-reactive-forms.md)
- [Lesson 074 - Validate Forms and Present Useful Error Messages](lessons/chapter-074-validate-forms-and-present-useful-error-messages.md)
- [Lesson 075 - Build Dynamic Forms and Reusable Form Controls](lessons/chapter-075-build-dynamic-forms-and-reusable-form-controls.md)
- [Lesson 076 - Explore Signal Forms and Signal-Based Validation](lessons/chapter-076-explore-signal-forms-and-signal-based-validation.md)
- [Lesson 077 - Make Forms Accessible and Testable](lessons/chapter-077-make-forms-accessible-and-testable.md)
- [Lesson 078 - Configure HttpClient and Make HTTP Requests](lessons/chapter-078-configure-httpclient-and-make-http-requests.md)
- [Lesson 079 - Send Query Parameters, Headers, and Request Bodies](lessons/chapter-079-send-query-parameters-headers-and-request-bodies.md)
- [Lesson 080 - Add Authentication and Shared Behavior with HTTP Interceptors](lessons/chapter-080-add-authentication-and-shared-behavior-with-http-interceptors.md)

### Security, Rendering, and User Experience

- [Lesson 081 - Handle HTTP Errors, Retries, Timeouts, and Cancellation](lessons/chapter-081-handle-http-errors-retries-timeouts-and-cancellation.md)
- [Lesson 082 - Build Typed API Services and Manage Remote Data](lessons/chapter-082-build-typed-api-services-and-manage-remote-data.md)
- [Lesson 083 - Understand Angular Security Defaults and Trust Boundaries](lessons/chapter-083-understand-angular-security-defaults-and-trust-boundaries.md)
- [Lesson 084 - Prevent XSS and Configure Sanitization, CSP, and Trusted Types](lessons/chapter-084-prevent-xss-and-configure-sanitization-csp-and-trusted-types.md)
- [Lesson 085 - Handle Authentication, Authorization, and CSRF Safely](lessons/chapter-085-handle-authentication-authorization-and-csrf-safely.md)
- [Lesson 086 - Choose Client, Server, and Static Rendering Strategies](lessons/chapter-086-choose-client-server-and-static-rendering-strategies.md)
- [Lesson 087 - Build Components That Run Safely During Server Rendering](lessons/chapter-087-build-components-that-run-safely-during-server-rendering.md)
- [Lesson 088 - Hydrate Server-Rendered Pages in the Browser](lessons/chapter-088-hydrate-server-rendered-pages-in-the-browser.md)
- [Lesson 089 - Use Incremental Hydration and Event Replay](lessons/chapter-089-use-incremental-hydration-and-event-replay.md)
- [Lesson 090 - Configure Server Routes and Transfer Data Safely](lessons/chapter-090-configure-server-routes-and-transfer-data-safely.md)
- [Lesson 091 - Improve Search Previews with Titles, Metadata, and SEO](lessons/chapter-091-improve-search-previews-with-titles-metadata-and-seo.md)
- [Lesson 092 - Localize Angular Applications for Languages and Regions](lessons/chapter-092-localize-angular-applications-for-languages-and-regions.md)
- [Lesson 093 - Build Accessible Angular Interfaces](lessons/chapter-093-build-accessible-angular-interfaces.md)
- [Lesson 094 - Profile Angular Applications and Find Performance Bottlenecks](lessons/chapter-094-profile-angular-applications-and-find-performance-bottlenecks.md)
- [Lesson 095 - Reduce Initial Bundle Cost with Lazy Loading and Deferrable Views](lessons/chapter-095-reduce-initial-bundle-cost-with-lazy-loading-and-deferrable-views.md)

### Testing, Delivery, and Advanced Angular

- [Lesson 096 - Cache Data and Improve Runtime Performance](lessons/chapter-096-cache-data-and-improve-runtime-performance.md)
- [Lesson 097 - Handle Errors, Logging, and Diagnostics in Production](lessons/chapter-097-handle-errors-logging-and-diagnostics-in-production.md)
- [Lesson 098 - Test Angular Applications from Unit to End-to-End](lessons/chapter-098-test-angular-applications-from-unit-to-end-to-end.md)
- [Lesson 099 - Test Components, Services, and Forms](lessons/chapter-099-test-components-services-and-forms.md)
- [Lesson 100 - Test HTTP, Interceptors, and Router Features](lessons/chapter-100-test-http-interceptors-and-router-features.md)
- [Lesson 101 - Use Test Doubles, Harnesses, and Stable Test Patterns](lessons/chapter-101-use-test-doubles-harnesses-and-stable-test-patterns.md)
- [Lesson 102 - Debug Applications with Browser Tools and Angular DevTools](lessons/chapter-102-debug-applications-with-browser-tools-and-angular-devtools.md)
- [Lesson 103 - Configure Builds, Environments, and Runtime Settings](lessons/chapter-103-configure-builds-environments-and-runtime-settings.md)
- [Lesson 104 - Build, Deploy, and Monitor an Angular Application](lessons/chapter-104-build-deploy-and-monitor-an-angular-application.md)
- [Lesson 105 - Create Progressive Web Apps and Use Service Workers](lessons/chapter-105-create-progressive-web-apps-and-use-service-workers.md)
- [Lesson 106 - Create Reusable Angular Libraries](lessons/chapter-106-create-reusable-angular-libraries.md)
- [Lesson 107 - Use Angular Elements as Custom Elements](lessons/chapter-107-use-angular-elements-as-custom-elements.md)
- [Lesson 108 - Understand Workspace Tooling, Builders, and Schematics](lessons/chapter-108-understand-workspace-tooling-builders-and-schematics.md)
- [Lesson 109 - Upgrade Angular Projects and Apply Migrations](lessons/chapter-109-upgrade-angular-projects-and-apply-migrations.md)
- [Lesson 110 - Plan Monorepos, Feature Boundaries, and Microfrontends](lessons/chapter-110-plan-monorepos-feature-boundaries-and-microfrontends.md)
- [Lesson 111 - Use Web Workers and Browser Platform APIs](lessons/chapter-111-use-web-workers-and-browser-platform-apis.md)
- [Lesson 112 - Add Motion with CSS and Angular Animation APIs](lessons/chapter-112-add-motion-with-css-and-angular-animation-apis.md)
- [Lesson 113 - Build a Production-Ready Angular Capstone](lessons/chapter-113-build-a-production-ready-angular-capstone.md)
- [Lesson 114 - Review Core Concepts with Solved Exercises and Challenges](lessons/chapter-114-review-core-concepts-with-solved-exercises-and-challenges.md)

## Suggested project milestones

## Practice projects

Use one project throughout the course so that each topic builds on earlier work. A course planner, task tracker, recipe catalog, or small store can provide enough features for practice.

1. **Foundation:** Create a home page with reusable components and responsive styles.
2. **Interaction:** Add lists, filters, empty states, inputs, and component communication.
3. **Structure:** Split the app into features, services, and shared UI; add routes and a not-found page.
4. **Data:** Add a validated form and connect it to a mock or real API with loading, success, empty, and failure states.
5. **Quality:** Add unit and integration tests, keyboard support, accessibility checks, and useful diagnostics.
6. **Release:** Review security, performance, production configuration, deployment paths, and monitoring.
7. **Capstone:** Complete the production-minded app in Lesson 113 and use Lesson 114 to check your understanding.

## How to use examples and solutions

The solved material is provided for learning and self-checking. For the best practice:

- Try the question or coding task before reading its solution.
- Run code in a matching Angular project and confirm the behavior yourself.
- Treat illustrative data and API calls as examples. Add real validation, error handling, and tests before adapting them to a production app.
- Do not copy secrets, tokens, or private environment settings into source files.
- If a feature or API differs in your project, check the installed Angular version and adapt the example deliberately.

The lesson solutions demonstrate one valid approach. Real applications may use different patterns based on their requirements, team conventions, and supported browser environments.

## Repository layout

```text
angular-lessons/
|-- lessons/       # Numbered lessons, examples, and solved practice
|-- LICENSE         # MIT License
`-- README.md       # Course overview and lesson index
```

## License

These notes are available under the MIT License. See [LICENSE](LICENSE).
