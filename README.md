# Angular Notes

A beginner-friendly, hands-on learning path for building Angular applications with TypeScript. The 114 chapters move from web and TypeScript foundations through components, templates, routing, forms, APIs, testing, rendering, security, performance, and deployment.

Every chapter contains original explanations, practical examples, quick review questions with answers, solved exercises, and a solved coding challenge. Examples are designed for beginners and should be checked against the Angular version used by your project, especially when a feature changes between releases.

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

These notes are for learners who want to understand Angular from the ground up, and for developers who want a structured refresher. You can study the chapters in sequence or use the course map to revisit one subject.

## Prerequisites

You do not need prior Angular experience. Before starting, it helps to know:

- Basic HTML elements, forms, and semantic markup.
- CSS selectors, layout, and responsive styles.
- JavaScript variables, functions, arrays, objects, modules, and promises.
- Basic TypeScript types and interfaces. The early chapters introduce the parts Angular uses.
- How to open a terminal, move between folders, and run commands.

If one of these topics is new, begin at Chapter 001 and use Chapters 003 to 008 to build the foundation.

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

1. Start with Chapter 001, then follow the numbered order for a full learning path.
2. Read the explanation, trace each example, and predict its result before running it.
3. Build a small local app and type the code yourself instead of only copying it.
4. Change one input or behavior at a time, then observe what changed.
5. Attempt review questions and exercises before checking the included answers.
6. Add each new concept to one small application as you progress through routing, forms, HTTP, testing, and deployment.
7. Revisit security, accessibility, performance, and production chapters before releasing an app.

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

The map is grouped by learning area. Each entry opens the corresponding lesson file. All 114 chapters are included.

### Start Here and Setup

- [Chapter 001 - Follow the Angular Learning Roadmap](notes/chapter-001-follow-the-angular-learning-roadmap.md)
- [Chapter 002 - Understand Angular and Single-Page Applications](notes/chapter-002-understand-angular-and-single-page-applications.md)
- [Chapter 003 - Review Browser, DOM, and HTTP Foundations](notes/chapter-003-review-browser-dom-and-http-foundations.md)
- [Chapter 004 - Learn the JavaScript Essentials Angular Uses](notes/chapter-004-learn-the-javascript-essentials-angular-uses.md)
- [Chapter 005 - Build a TypeScript Foundation](notes/chapter-005-build-a-typescript-foundation.md)
- [Chapter 006 - Review HTML and CSS for Angular Templates](notes/chapter-006-review-html-and-css-for-angular-templates.md)
- [Chapter 007 - Install Node.js, npm, and Development Tools](notes/chapter-007-install-node-js-npm-and-development-tools.md)
- [Chapter 008 - Install and Use the Angular CLI](notes/chapter-008-install-and-use-the-angular-cli.md)
- [Chapter 009 - Create, Run, and Explore an Angular Workspace](notes/chapter-009-create-run-and-explore-an-angular-workspace.md)
- [Chapter 010 - Understand Angular Workspace Files and Configuration](notes/chapter-010-understand-angular-workspace-files-and-configuration.md)

### Components, Templates, and Styling

- [Chapter 011 - Bootstrap a Standalone Angular Application](notes/chapter-011-bootstrap-a-standalone-angular-application.md)
- [Chapter 012 - Understand NgModules and Existing Module-Based Projects](notes/chapter-012-understand-ngmodules-and-existing-module-based-projects.md)
- [Chapter 013 - Build Your First Angular Component](notes/chapter-013-build-your-first-angular-component.md)
- [Chapter 014 - Organize Component Templates and Styles](notes/chapter-014-organize-component-templates-and-styles.md)
- [Chapter 015 - Display Values with Interpolation](notes/chapter-015-display-values-with-interpolation.md)
- [Chapter 016 - Bind DOM Properties Safely](notes/chapter-016-bind-dom-properties-safely.md)
- [Chapter 017 - Respond to User Actions with Event Binding](notes/chapter-017-respond-to-user-actions-with-event-binding.md)
- [Chapter 018 - Connect View and State with Two-Way Binding](notes/chapter-018-connect-view-and-state-with-two-way-binding.md)
- [Chapter 019 - Use Template Expressions and Local References](notes/chapter-019-use-template-expressions-and-local-references.md)
- [Chapter 020 - Control Template Flow with if, for, and switch](notes/chapter-020-control-template-flow-with-if-for-and-switch.md)
- [Chapter 021 - Render Collections with Stable Tracking](notes/chapter-021-render-collections-with-stable-tracking.md)
- [Chapter 022 - Handle Empty, Loading, and Conditional Template States](notes/chapter-022-handle-empty-loading-and-conditional-template-states.md)
- [Chapter 023 - Defer Non-Critical Views with Lazy Template Loading](notes/chapter-023-defer-non-critical-views-with-lazy-template-loading.md)
- [Chapter 024 - Scope Component CSS with Encapsulation](notes/chapter-024-scope-component-css-with-encapsulation.md)
- [Chapter 025 - Use Global Styles, CSS Variables, and Style Organization](notes/chapter-025-use-global-styles-css-variables-and-style-organization.md)
- [Chapter 026 - Configure Component Host Elements and Attributes](notes/chapter-026-configure-component-host-elements-and-attributes.md)
- [Chapter 027 - Understand Angular Directives](notes/chapter-027-understand-angular-directives.md)
- [Chapter 028 - Create Attribute Directives for Reusable Behavior](notes/chapter-028-create-attribute-directives-for-reusable-behavior.md)
- [Chapter 029 - Build Structural Directives and Work with TemplateRef](notes/chapter-029-build-structural-directives-and-work-with-templateref.md)
- [Chapter 030 - Use Built-In Pipes for Display Formatting](notes/chapter-030-use-built-in-pipes-for-display-formatting.md)

### Component Composition and Reactivity

- [Chapter 031 - Create and Test Custom Pipes](notes/chapter-031-create-and-test-custom-pipes.md)
- [Chapter 032 - Understand Component Inputs and Outputs](notes/chapter-032-understand-component-inputs-and-outputs.md)
- [Chapter 033 - Validate, Alias, and Transform Component Inputs](notes/chapter-033-validate-alias-and-transform-component-inputs.md)
- [Chapter 034 - Emit Typed Events with Component Outputs](notes/chapter-034-emit-typed-events-with-component-outputs.md)
- [Chapter 035 - Create Two-Way Component APIs with Model Inputs](notes/chapter-035-create-two-way-component-apis-with-model-inputs.md)
- [Chapter 036 - Compose Components with Content Projection](notes/chapter-036-compose-components-with-content-projection.md)
- [Chapter 037 - Query Child Views and Projected Content](notes/chapter-037-query-child-views-and-projected-content.md)
- [Chapter 038 - Use Component Lifecycle Hooks Deliberately](notes/chapter-038-use-component-lifecycle-hooks-deliberately.md)
- [Chapter 039 - Create and Load Dynamic Components](notes/chapter-039-create-and-load-dynamic-components.md)
- [Chapter 040 - Use Host Directives and Reusable Component Behaviors](notes/chapter-040-use-host-directives-and-reusable-component-behaviors.md)
- [Chapter 041 - Understand Angular Signals and Reactive State](notes/chapter-041-understand-angular-signals-and-reactive-state.md)
- [Chapter 042 - Derive State with Computed Signals](notes/chapter-042-derive-state-with-computed-signals.md)
- [Chapter 043 - Use Effects and Linked Signals Responsibly](notes/chapter-043-use-effects-and-linked-signals-responsibly.md)
- [Chapter 044 - Use Signal-Based Inputs, Outputs, and Queries](notes/chapter-044-use-signal-based-inputs-outputs-and-queries.md)
- [Chapter 045 - Choose Between Signals and Observables](notes/chapter-045-choose-between-signals-and-observables.md)

### Services, Dependency Injection, and State

- [Chapter 046 - Create Reusable Services](notes/chapter-046-create-reusable-services.md)
- [Chapter 047 - Understand Dependency Injection and inject()](notes/chapter-047-understand-dependency-injection-and-inject.md)
- [Chapter 048 - Configure Providers and Provider Lifetimes](notes/chapter-048-configure-providers-and-provider-lifetimes.md)
- [Chapter 049 - Use Injection Tokens and Environment Providers](notes/chapter-049-use-injection-tokens-and-environment-providers.md)
- [Chapter 050 - Understand Hierarchical Injectors and Injection Context](notes/chapter-050-understand-hierarchical-injectors-and-injection-context.md)
- [Chapter 051 - Test Services and Dependency Injection](notes/chapter-051-test-services-and-dependency-injection.md)
- [Chapter 052 - Understand RxJS Observables and Subscriptions](notes/chapter-052-understand-rxjs-observables-and-subscriptions.md)
- [Chapter 053 - Transform and Combine Streams with RxJS Operators](notes/chapter-053-transform-and-combine-streams-with-rxjs-operators.md)
- [Chapter 054 - Handle RxJS Errors, Cancellation, and Cleanup](notes/chapter-054-handle-rxjs-errors-cancellation-and-cleanup.md)
- [Chapter 055 - Connect RxJS Streams with Angular Signals](notes/chapter-055-connect-rxjs-streams-with-angular-signals.md)
- [Chapter 056 - Choose a State Management Pattern for an Angular App](notes/chapter-056-choose-a-state-management-pattern-for-an-angular-app.md)
- [Chapter 057 - Use Local and Shared State Across Components](notes/chapter-057-use-local-and-shared-state-across-components.md)
- [Chapter 058 - Understand Change Detection and OnPush Components](notes/chapter-058-understand-change-detection-and-onpush-components.md)
- [Chapter 059 - Build Applications with Zoneless Change Detection](notes/chapter-059-build-applications-with-zoneless-change-detection.md)
- [Chapter 060 - Organize Features and Keep Angular Code Maintainable](notes/chapter-060-organize-features-and-keep-angular-code-maintainable.md)

### Routing

- [Chapter 061 - Configure Angular Router and Define Routes](notes/chapter-061-configure-angular-router-and-define-routes.md)
- [Chapter 062 - Navigate with RouterLink and Programmatic Navigation](notes/chapter-062-navigate-with-routerlink-and-programmatic-navigation.md)
- [Chapter 063 - Read Route Parameters, Query Parameters, and Route Data](notes/chapter-063-read-route-parameters-query-parameters-and-route-data.md)
- [Chapter 064 - Build Nested Routes and Router Outlets](notes/chapter-064-build-nested-routes-and-router-outlets.md)
- [Chapter 065 - Protect Routes with Functional Guards](notes/chapter-065-protect-routes-with-functional-guards.md)
- [Chapter 066 - Load Route Data with Resolvers](notes/chapter-066-load-route-data-with-resolvers.md)
- [Chapter 067 - Lazy Load Routes and Feature Areas](notes/chapter-067-lazy-load-routes-and-feature-areas.md)
- [Chapter 068 - Configure Redirects, Wildcards, Titles, and Navigation Errors](notes/chapter-068-configure-redirects-wildcards-titles-and-navigation-errors.md)
- [Chapter 069 - Customize Route Reuse and Navigation Behavior](notes/chapter-069-customize-route-reuse-and-navigation-behavior.md)
- [Chapter 070 - Test Angular Routing and Navigation](notes/chapter-070-test-angular-routing-and-navigation.md)

### Forms and HTTP

- [Chapter 071 - Choose the Right Angular Forms Approach](notes/chapter-071-choose-the-right-angular-forms-approach.md)
- [Chapter 072 - Build Template-Driven Forms](notes/chapter-072-build-template-driven-forms.md)
- [Chapter 073 - Build Typed Reactive Forms](notes/chapter-073-build-typed-reactive-forms.md)
- [Chapter 074 - Validate Forms and Present Useful Error Messages](notes/chapter-074-validate-forms-and-present-useful-error-messages.md)
- [Chapter 075 - Build Dynamic Forms and Reusable Form Controls](notes/chapter-075-build-dynamic-forms-and-reusable-form-controls.md)
- [Chapter 076 - Explore Signal Forms and Signal-Based Validation](notes/chapter-076-explore-signal-forms-and-signal-based-validation.md)
- [Chapter 077 - Make Forms Accessible and Testable](notes/chapter-077-make-forms-accessible-and-testable.md)
- [Chapter 078 - Configure HttpClient and Make HTTP Requests](notes/chapter-078-configure-httpclient-and-make-http-requests.md)
- [Chapter 079 - Send Query Parameters, Headers, and Request Bodies](notes/chapter-079-send-query-parameters-headers-and-request-bodies.md)
- [Chapter 080 - Add Authentication and Shared Behavior with HTTP Interceptors](notes/chapter-080-add-authentication-and-shared-behavior-with-http-interceptors.md)

### Security, Rendering, and User Experience

- [Chapter 081 - Handle HTTP Errors, Retries, Timeouts, and Cancellation](notes/chapter-081-handle-http-errors-retries-timeouts-and-cancellation.md)
- [Chapter 082 - Build Typed API Services and Manage Remote Data](notes/chapter-082-build-typed-api-services-and-manage-remote-data.md)
- [Chapter 083 - Understand Angular Security Defaults and Trust Boundaries](notes/chapter-083-understand-angular-security-defaults-and-trust-boundaries.md)
- [Chapter 084 - Prevent XSS and Configure Sanitization, CSP, and Trusted Types](notes/chapter-084-prevent-xss-and-configure-sanitization-csp-and-trusted-types.md)
- [Chapter 085 - Handle Authentication, Authorization, and CSRF Safely](notes/chapter-085-handle-authentication-authorization-and-csrf-safely.md)
- [Chapter 086 - Choose Client, Server, and Static Rendering Strategies](notes/chapter-086-choose-client-server-and-static-rendering-strategies.md)
- [Chapter 087 - Build Components That Run Safely During Server Rendering](notes/chapter-087-build-components-that-run-safely-during-server-rendering.md)
- [Chapter 088 - Hydrate Server-Rendered Pages in the Browser](notes/chapter-088-hydrate-server-rendered-pages-in-the-browser.md)
- [Chapter 089 - Use Incremental Hydration and Event Replay](notes/chapter-089-use-incremental-hydration-and-event-replay.md)
- [Chapter 090 - Configure Server Routes and Transfer Data Safely](notes/chapter-090-configure-server-routes-and-transfer-data-safely.md)
- [Chapter 091 - Improve Search Previews with Titles, Metadata, and SEO](notes/chapter-091-improve-search-previews-with-titles-metadata-and-seo.md)
- [Chapter 092 - Localize Angular Applications for Languages and Regions](notes/chapter-092-localize-angular-applications-for-languages-and-regions.md)
- [Chapter 093 - Build Accessible Angular Interfaces](notes/chapter-093-build-accessible-angular-interfaces.md)
- [Chapter 094 - Profile Angular Applications and Find Performance Bottlenecks](notes/chapter-094-profile-angular-applications-and-find-performance-bottlenecks.md)
- [Chapter 095 - Reduce Initial Bundle Cost with Lazy Loading and Deferrable Views](notes/chapter-095-reduce-initial-bundle-cost-with-lazy-loading-and-deferrable-views.md)

### Testing, Delivery, and Advanced Angular

- [Chapter 096 - Cache Data and Improve Runtime Performance](notes/chapter-096-cache-data-and-improve-runtime-performance.md)
- [Chapter 097 - Handle Errors, Logging, and Diagnostics in Production](notes/chapter-097-handle-errors-logging-and-diagnostics-in-production.md)
- [Chapter 098 - Test Angular Applications from Unit to End-to-End](notes/chapter-098-test-angular-applications-from-unit-to-end-to-end.md)
- [Chapter 099 - Test Components, Services, and Forms](notes/chapter-099-test-components-services-and-forms.md)
- [Chapter 100 - Test HTTP, Interceptors, and Router Features](notes/chapter-100-test-http-interceptors-and-router-features.md)
- [Chapter 101 - Use Test Doubles, Harnesses, and Stable Test Patterns](notes/chapter-101-use-test-doubles-harnesses-and-stable-test-patterns.md)
- [Chapter 102 - Debug Applications with Browser Tools and Angular DevTools](notes/chapter-102-debug-applications-with-browser-tools-and-angular-devtools.md)
- [Chapter 103 - Configure Builds, Environments, and Runtime Settings](notes/chapter-103-configure-builds-environments-and-runtime-settings.md)
- [Chapter 104 - Build, Deploy, and Monitor an Angular Application](notes/chapter-104-build-deploy-and-monitor-an-angular-application.md)
- [Chapter 105 - Create Progressive Web Apps and Use Service Workers](notes/chapter-105-create-progressive-web-apps-and-use-service-workers.md)
- [Chapter 106 - Create Reusable Angular Libraries](notes/chapter-106-create-reusable-angular-libraries.md)
- [Chapter 107 - Use Angular Elements as Custom Elements](notes/chapter-107-use-angular-elements-as-custom-elements.md)
- [Chapter 108 - Understand Workspace Tooling, Builders, and Schematics](notes/chapter-108-understand-workspace-tooling-builders-and-schematics.md)
- [Chapter 109 - Upgrade Angular Projects and Apply Migrations](notes/chapter-109-upgrade-angular-projects-and-apply-migrations.md)
- [Chapter 110 - Plan Monorepos, Feature Boundaries, and Microfrontends](notes/chapter-110-plan-monorepos-feature-boundaries-and-microfrontends.md)
- [Chapter 111 - Use Web Workers and Browser Platform APIs](notes/chapter-111-use-web-workers-and-browser-platform-apis.md)
- [Chapter 112 - Add Motion with CSS and Angular Animation APIs](notes/chapter-112-add-motion-with-css-and-angular-animation-apis.md)
- [Chapter 113 - Build a Production-Ready Angular Capstone](notes/chapter-113-build-a-production-ready-angular-capstone.md)
- [Chapter 114 - Review Core Concepts with Solved Exercises and Challenges](notes/chapter-114-review-core-concepts-with-solved-exercises-and-challenges.md)

## Suggested project milestones

## Practice projects

Use one project throughout the course so that each topic builds on earlier work. A course planner, task tracker, recipe catalog, or small store can provide enough features for practice.

1. **Foundation:** Create a home page with reusable components and responsive styles.
2. **Interaction:** Add lists, filters, empty states, inputs, and component communication.
3. **Structure:** Split the app into features, services, and shared UI; add routes and a not-found page.
4. **Data:** Add a validated form and connect it to a mock or real API with loading, success, empty, and failure states.
5. **Quality:** Add unit and integration tests, keyboard support, accessibility checks, and useful diagnostics.
6. **Release:** Review security, performance, production configuration, deployment paths, and monitoring.
7. **Capstone:** Complete the production-minded app in Chapter 113 and use Chapter 114 to check your understanding.

## How to use examples and solutions

The solved material is provided for learning and self-checking. For the best practice:

- Try the question or coding task before reading its solution.
- Run code in a matching Angular project and confirm the behavior yourself.
- Treat illustrative data and API calls as examples. Add real validation, error handling, and tests before adapting them to a production app.
- Do not copy secrets, tokens, or private environment settings into source files.
- If a feature or API differs in your project, check the installed Angular version and adapt the example deliberately.

The chapter solutions demonstrate one valid approach. Real applications may use different patterns based on their requirements, team conventions, and supported browser environments.

## Repository layout

```text
angular-notes/
|-- notes/       # Numbered lessons, examples, and solved practice
|-- LICENSE         # MIT License
`-- README.md       # Course overview and chapter index
```

## License

These notes are available under the MIT License. See [LICENSE](LICENSE).
