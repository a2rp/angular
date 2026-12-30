# Chapter 089 - Use Incremental Hydration and Event Replay

| [Course home](../README.md) | Previous: [Chapter 088 - Hydrate Server-Rendered Pages in the Browser](./chapter-088-hydrate-server-rendered-pages-in-the-browser.md) | Next: [Chapter 090 - Configure Server Routes and Transfer Data Safely](./chapter-090-configure-server-routes-and-transfer-data-safely.md) |

**Section:** Rendering, hydration, and SEO  
**Prerequisites:** Chapters 023 and 088.  
**Core idea:** Incremental hydration keeps selected server-rendered sections visible while delaying their client-side activation until a trigger occurs. Event replay captures supported user interactions before hydration and replays them after the relevant code becomes active.

## Full and incremental hydration

Full hydration attaches Angular behavior across the rendered app. Incremental hydration lets parts of the page remain dehydrated and activate when needed. It builds on SSR, hydration, and deferrable views.

Incremental hydration is useful when a page contains below-the-fold or rarely used interactive sections whose JavaScript need not run immediately. It can reduce initial work while preserving server-rendered content.

## Configure hydration

Start with server rendering and client hydration. In current Angular versions, incremental hydration is integrated with the hydration setup; exact defaults and APIs depend on the installed version. Check the generated configuration for the project rather than copying a version-specific setup blindly.

```ts
bootstrapApplication(AppComponent, {
  providers: [provideClientHydration()],
});
```

Some versions expose an explicit `withIncrementalHydration()` feature. Use it only as required by that version's API. Incremental hydration enables event replay in current versions; if incremental hydration is disabled, event replay may be configured independently.

## Hydrate a deferred section on interaction

```html
@defer (on idle; hydrate on interaction) {
  <app-comparison-chart [data]="data()" />
} @placeholder {
  <section aria-label="Comparison chart">
    <p>Comparison chart is ready to open.</p>
  </section>
}
```

For an SSR route, the main template can be present in server HTML while its client-side dependencies remain deferred until the hydration trigger. The exact behavior depends on the defer and hydration configuration for the Angular version.

Hydration triggers include event-based, viewport-based, and condition-based forms. Choose a trigger that matches how the user discovers the section. Ensure placeholder and main content reserve similar space to avoid layout shifts.

## Event replay

Users may click or focus visible server HTML before Angular has attached listeners. Event replay can capture supported interactions and replay them when hydration completes. This reduces the chance that an early click is lost.

Event replay does not make arbitrary events reliable or replace accessible, responsive UI. Test the exact event types and user journeys the feature depends on.

## Hydration hierarchy

Hydrating a nested component generally requires its parent view to be hydrated. A trigger on a deeply nested block may therefore involve ancestor components. Design boundaries around meaningful feature regions, not every individual element.

## Avoid overusing deferred hydration

Do not delay activation for controls that users need immediately, such as the primary navigation or form submission. Incremental hydration adds timing and state concerns. Measure the route and choose a few high-impact boundaries rather than applying it everywhere.

## Testing and diagnostics

Test with a production-like server render, slow network, keyboard input, touch, and early interaction before hydration completes. Confirm that the expected action occurs once, not twice, after replay. Monitor hydration mismatches and chunk-load failures.

## Common beginner mistakes

- Trying incremental hydration without SSR and hydration support.
- Assuming a deferred component's main template is always rendered on the server.
- Deferring essential controls until after the user needs them.
- Forgetting that ancestor views may need hydration first.
- Treating event replay as a replacement for testing early interactions.
- Copying configuration from another Angular version without checking current defaults.

## Quick questions with answers

1. **What does incremental hydration delay?** Client-side activation of selected server-rendered sections.
2. **What does event replay do?** Captures supported early interactions and replays them after hydration.
3. **What must be in place first?** Server rendering and client hydration.
4. **Why preserve space in a placeholder?** To reduce layout shift when deferred content activates.
5. **Should the main submit button be deferred?** Usually not if users need it immediately.

## Exercises with solutions

### Exercise 1: Analytics chart below the fold

A large interactive chart is far below the fold. What hydration trigger could activate it when the user reaches it?

**Solution:** A viewport-based hydration trigger, with a placeholder that reserves suitable space.

### Exercise 2: Early click

A user clicks a server-rendered control before its listener is attached. What feature can preserve the interaction?

**Solution:** Event replay, provided the event type and control are supported and configured by the app's hydration mode.

### Exercise 3: Exactly-once behavior

Why verify that replayed actions happen only once?

**Solution:** The feature must not duplicate a submission or other side effect when an early event is captured and then replayed.

## Coding challenge: Delay a secondary interactive panel

Design a deferred help panel that hydrates when the user interacts with its visible trigger, while keeping primary navigation immediately active.

**Solution:**

```html
<app-primary-navigation />

@defer (on idle; hydrate on interaction) {
  <app-help-panel />
} @placeholder {
  <button type="button" aria-label="Open help panel">
    Help is available
  </button>
}
```

Use a real component button whose behavior is supported by the hydration strategy, and test an early keyboard and pointer interaction. Do not defer the primary navigation. Adjust the syntax and configuration for the Angular version in the workspace.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
