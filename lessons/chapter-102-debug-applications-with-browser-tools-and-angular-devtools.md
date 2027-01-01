# Chapter 102 - Debug Applications with Browser Tools and Angular DevTools

| [Course home](../README.md) | Previous: [Chapter 101 - Use Test Doubles, Harnesses, and Stable Test Patterns](./chapter-101-use-test-doubles-harnesses-and-stable-test-patterns.md) | Next: [Chapter 103 - Configure Builds, Environments, and Runtime Settings](./chapter-103-configure-builds-environments-and-runtime-settings.md) |

**Section:** Testing and developer tools  
**Prerequisites:** Chapters 094, 098, and browser developer tools basics.  
**Core idea:** Debug by reproducing the problem and inspecting the relevant layer: application state, template rendering, network, browser errors, build output, or server logs. Angular DevTools adds Angular-aware component and change-detection inspection.

## Reproduce and narrow the issue

Before changing code:

1. Record the exact route and user action.
2. Note expected and actual behavior.
3. Check whether the issue is consistent.
4. Identify whether it occurs in development, production, server rendering, or only a particular browser.
5. Reduce the scenario to the smallest failing case.

This turns a vague symptom into a testable question.

## Browser console

Use the console to inspect runtime exceptions, failed assertions, and logged state. Avoid leaving sensitive values in production logs. Use breakpoints rather than adding many temporary `console.log` statements, and remove temporary diagnostics before committing.

## Network panel

Inspect request URL, method, status, timing, response headers, payload size, and caching behavior. Check for duplicate requests, CORS failures, slow server responses, and failed lazy chunks. Do not share screenshots or exports containing authorization headers or private user data.

## Elements and accessibility inspection

Inspect the rendered DOM, computed styles, focus outline, accessible name, and ARIA state. A visually correct element may still be missing a label or keyboard behavior.

## Angular DevTools

Angular DevTools can inspect component hierarchy, inputs, state, and change-detection activity. Use it to find unexpectedly frequent checks, understand component relationships, and inspect the rendered app during development.

Tool availability and displayed features can vary by Angular version. Do not depend on development-only debugging APIs in production code.

## Performance panel and source maps

Record a repeatable interaction in the browser performance panel. Look for long tasks, script execution, layout, paint, and network waits. Source maps can connect minified code to source; use a deliberate policy for production source maps.

## Debug server rendering separately

SSR errors appear in server logs and may not show as browser exceptions. Reproduce the request on the server, inspect server stack traces securely, and check for browser globals or request-specific state leaks. Client hydration diagnostics are separate and may identify DOM mismatches.

## Common beginner mistakes

- Changing code before reproducing the issue.
- Inspecting only the browser console when the failure is on the server.
- Logging credentials or copying sensitive network payloads.
- Measuring performance only with development tooling active.
- Assuming a browser element's appearance proves its accessibility.
- Leaving temporary debug output in production code.

## Quick questions with answers

1. **What should be recorded before debugging?** Route, action, expected result, actual result, and runtime context.
2. **Which panel helps diagnose duplicate or slow requests?** The browser Network panel.
3. **What does Angular DevTools add?** Angular component and change-detection inspection.
4. **Where may an SSR error appear?** In the server runtime logs rather than the browser console.
5. **What should be redacted before sharing diagnostics?** Tokens, cookies, personal data, and private payloads.

## Exercises with solutions

### Exercise 1: Slow initial page

Which information can the Network panel provide?

**Solution:** Asset sizes, request timing, response status, caching, duplicated calls, and whether a lazy chunk is slow or missing.

### Exercise 2: SSR-only crash

The page works in the browser but fails on first server request. Where should debugging begin?

**Solution:** Inspect server logs and code executed during SSR for browser-only globals, request-specific providers, or server data failures.

### Exercise 3: Frequent view updates

Which tool can help inspect Angular component checks?

**Solution:** Angular DevTools, together with a browser performance trace to understand the user-visible cost.

## Coding challenge: Create a useful bug report

Write a minimal reproduction note for a list that duplicates items after navigation.

**Solution:**

```text
Route: /catalog
Steps: Open catalog, navigate to /help, use Back, wait for loading to finish.
Expected: Each product appears once.
Actual: Some products appear twice.
Environment: Production preview, current browser, signed-in test account.
Evidence to inspect: Network request count, route reuse behavior, list state owner, and console errors.
Sensitive data: Redact account ID and all request credentials before sharing logs.
```

A precise report narrows whether the issue is duplicate requests, stale shared state, route lifecycle, or rendering keys.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
