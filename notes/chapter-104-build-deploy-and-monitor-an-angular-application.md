# Chapter 104 - Build, Deploy, and Monitor an Angular Application

| [Course home](../README.md) | Previous: [Chapter 103 - Configure Builds, Environments, and Runtime Settings](./chapter-103-configure-builds-environments-and-runtime-settings.md) | Next: [Chapter 105 - Create Progressive Web Apps and Use Service Workers](./chapter-105-create-progressive-web-apps-and-use-service-workers.md) |

**Section:** Build, deployment, and maintenance  
**Prerequisites:** Chapters 086, 090, 094, and 103.  
**Core idea:** A reliable release builds a reproducible artifact, deploys all required assets consistently, verifies routes and runtime behavior, and monitors real errors and performance after release.

## Build a production artifact

```sh
ng build --configuration production
```

The exact output path depends on the Angular workspace and whether the build uses CSR, SSR, or static output. Inspect the build summary and preserve the full output needed by the chosen hosting model.

## Choose hosting based on rendering mode

- **CSR or static output:** Serve generated files from static hosting or a CDN with correct route fallback.
- **Prerendered output:** Serve generated HTML and assets; publish all generated paths.
- **SSR:** Deploy the server entry and runtime adapter in addition to browser assets.
- **Hybrid:** Configure host behavior to serve prerendered routes and route dynamic requests to the rendering server.

Confirm that deep links, redirects, headers, and caching work from a fresh browser request, not only client-side navigation.

## CI/CD pipeline

A useful pipeline can:

1. Install locked dependencies.
2. Run formatting, lint, type checking, and unit tests.
3. Build the production configuration.
4. Run selected browser tests against the artifact.
5. Publish the complete artifact to a staging environment.
6. Run smoke checks before promotion.

Do not deploy a partial set of lazy chunks while clients still use an older entry bundle. Deploy assets atomically or use versioned assets and a safe release strategy.

## Smoke tests after deployment

Check:

- Home page and representative deep links load directly.
- Authentication redirects and protected APIs behave as expected.
- Lazy routes and images load without 404s.
- The app runs under its deployed base path.
- Console and server logs show no critical errors.
- Cache headers do not expose personalized responses.

## Rollback and release identity

Keep the prior known-good artifact available for rollback. Include a release identifier in diagnostics, and verify that browser assets and server rendering code belong to the same release.

## Monitoring

Monitor client errors, server rendering failures, API failure rates, latency, bundle errors, and user-centered performance metrics. Sample and redact telemetry; never send secrets or sensitive form values. Define alert thresholds and an owner for each alert.

## Common beginner mistakes

- Uploading only the browser entry file and missing lazy chunks.
- Forgetting static-host route fallback for deep links.
- Deploying SSR without the server runtime configuration.
- Testing only client-side navigation after deployment.
- Overwriting assets before the new app is live, causing chunk version mismatch.
- Sending sensitive user content to monitoring tools.

## Quick questions with answers

1. **What should be deployed for a lazy-loaded app?** The complete build output, including all route chunks and assets.
2. **What must static hosting handle for Angular routes?** Direct requests to deep links should serve the app or prerendered route correctly.
3. **Why deploy assets atomically or version them?** To prevent old app code from requesting missing new or replaced chunks.
4. **What should monitoring include?** Errors, latency, rendering failures, and performance signals relevant to users.
5. **What should telemetry avoid collecting?** Secrets, credentials, and unnecessary sensitive user data.

## Exercises with solutions

### Exercise 1: Direct route 404

Client navigation to `/courses/intro` works, but refreshing it returns a host 404. What is likely misconfigured?

**Solution:** Hosting lacks a route fallback or prerendered file for that path. Configure routing behavior for the selected render strategy.

### Exercise 2: Lazy chunk failure after release

Users on an older tab see a missing chunk after deployment. What release strategy helps?

**Solution:** Use versioned immutable assets and atomic promotion, and retain old assets long enough for existing clients or provide a safe refresh/reload recovery path.

### Exercise 3: Rollback readiness

What must be retained to roll back an SSR app?

**Solution:** A complete compatible release artifact, including server runtime bundle and browser assets, plus its configuration and deployment metadata.

## Coding challenge: Deployment verification checklist

Write a release smoke checklist for a localized SSR application with lazy routes.

**Solution:**

```text
[ ] Request the home URL directly and confirm rendered HTML and locale metadata.
[ ] Request one deep route directly and confirm server routing works.
[ ] Navigate to a lazy route and confirm chunks load successfully.
[ ] Confirm personalized responses use safe private cache headers.
[ ] Run a sign-in and sign-out smoke test against a test account.
[ ] Check client console and server logs for hydration or render errors.
[ ] Confirm the release ID matches the server and browser asset versions.
[ ] Verify rollback artifact and on-call alert owner are available.
```

The list checks the deployed system rather than only the local development server.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
