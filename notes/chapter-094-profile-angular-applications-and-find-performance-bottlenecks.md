# Chapter 094 - Profile Angular Applications and Find Performance Bottlenecks

| [Course home](../README.md) | Previous: [Chapter 093 - Build Accessible Angular Interfaces](./chapter-093-build-accessible-angular-interfaces.md) | Next: [Chapter 095 - Reduce Initial Bundle Cost with Lazy Loading and Deferrable Views](./chapter-095-reduce-initial-bundle-cost-with-lazy-loading-and-deferrable-views.md) |

**Section:** Accessibility, performance, and quality  
**Prerequisites:** Chapters 058 through 060 and browser developer tools basics.  
**Core idea:** Performance work starts with measurement. Reproduce a real slow interaction, identify whether time is spent downloading, parsing, rendering, or requesting data, then make a focused change and measure again.

## Define the user-visible problem

Examples include:

- The first page takes too long to become useful.
- Typing into a filter feels delayed.
- Scrolling stutters on a long list.
- A route change takes too long.
- A mobile device runs out of memory.

Choose the relevant route, device class, network condition, and interaction. Record a baseline before changing code.

## Separate startup and runtime costs

Startup can be affected by transfer size, JavaScript parse/execute time, rendering, and initial data requests. Runtime responsiveness can be affected by change detection, expensive computations, large DOM trees, layout, painting, and repeated requests.

Use browser network and performance tools to identify which category dominates. Angular DevTools can help inspect component and change-detection activity.

## Profile a repeatable interaction

1. Use a production build or representative preview.
2. Reproduce the interaction with consistent input.
3. Record a browser performance trace.
4. Look for long tasks, repeated rendering, layout thrashing, expensive scripts, or network waits.
5. Change one likely cause.
6. Repeat the same trace and compare.

Development builds include extra checks and may not represent production cost. Use them for diagnosis, then measure the production configuration too.

## Inspect Angular work

Look for components that update more often than needed, expensive template methods, missing stable tracking, broad shared state invalidations, and unnecessary subscriptions. Signals and OnPush can help target work, but they do not replace profiling.

## Measure bundle composition

Inspect build output and bundle analysis to find large dependencies or eagerly loaded features. A large initial bundle may come from a library, locale data, icons, or a feature that could be lazy-loaded.

Do not optimize by removing functionality before checking whether the dependency is actually on the critical path.

## Real user monitoring

Lab tests are repeatable but may not match every user's device and network. Monitor field metrics and errors with privacy-conscious telemetry. Avoid collecting sensitive form values or identifiers unnecessarily.

## Common beginner mistakes

- Guessing at a bottleneck without measuring.
- Measuring only development mode.
- Changing several factors at once and not knowing what helped.
- Optimizing a microbenchmark unrelated to a real user journey.
- Ignoring slow networks and low-end devices.
- Collecting more user performance telemetry than necessary.

## Quick questions with answers

1. **What is the first step in performance optimization?** Define and measure a reproducible user-visible problem.
2. **Why use a production build for measurement?** Development tooling can add overhead not present in production.
3. **What can Angular DevTools help inspect?** Component activity and change-detection behavior.
4. **Why change one cause at a time?** It reveals which change affected the measured result.
5. **What privacy concern applies to field telemetry?** Do not collect sensitive user input or unnecessary identifiers.

## Exercises with solutions

### Exercise 1: Slow typing

Typing into a list filter causes lag. What measurements can help distinguish computation from rendering cost?

**Solution:** Record a performance trace while typing, inspect scripting and rendering tasks, and profile the filtering function and DOM updates with a realistic list size.

### Exercise 2: Production bundle

Why might a production bundle be much smaller than a development bundle?

**Solution:** Production builds apply optimization such as dead-code elimination, minification, and build-time transformations.

### Exercise 3: Repeat a test

Why use the same route, data, device class, and interaction before and after a change?

**Solution:** It makes the comparison meaningful and reduces noise from different workload conditions.

## Coding challenge: Performance investigation plan

Create a concise plan for a slow catalog route without making an unmeasured code change.

**Solution:**

1. Record a production-like load on a mid-range mobile profile.
2. Capture network requests, initial JavaScript size, and browser performance trace.
3. Check whether the delay is dominated by data response, script execution, or rendering.
4. If script cost dominates, inspect bundle composition and lazy route boundaries.
5. If rendering dominates, inspect list size, tracking, and repeated computations.
6. Apply one change and repeat the same profile.
7. Compare before/after metrics and check error and accessibility behavior.

This plan avoids premature optimization and produces evidence for the next implementation step.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
