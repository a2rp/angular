# Chapter 103 - Configure Builds, Environments, and Runtime Settings

| [Course home](../README.md) | Previous: [Chapter 102 - Debug Applications with Browser Tools and Angular DevTools](./chapter-102-debug-applications-with-browser-tools-and-angular-devtools.md) | Next: [Chapter 104 - Build, Deploy, and Monitor an Angular Application](./chapter-104-build-deploy-and-monitor-an-angular-application.md) |

**Section:** Build, deployment, and maintenance  
**Prerequisites:** Chapters 009, 010, and 094.  
**Core idea:** Build configurations control how Angular compiles an application for development, testing, and production. Environment settings should contain only public client configuration; secrets belong on trusted servers.

## Angular workspace build target

The workspace configuration defines build options and named configurations. A production configuration commonly enables optimization, output hashing, and stricter budgets. Use the workspace's configured targets rather than assuming every project has identical defaults.

```sh
ng build
ng build --configuration production
```

Inspect the generated output and test the built app, not just the development server.

## Build-time environment files

Some Angular CLI projects use environment files and file replacements to select public settings at build time:

```ts
export const environment = {
  apiBaseUrl: '/api',
  production: true,
};
```

The file is compiled into the browser bundle. Never put passwords, signing keys, database credentials, or private API secrets in it.

## Runtime configuration

If the same static bundle must run in several environments, fetch a public runtime configuration before bootstrap or through an application initializer. Validate its shape and provide safe defaults or fail clearly when required configuration is missing.

```ts
interface RuntimeConfig {
  apiBaseUrl: string;
  releaseName: string;
}
```

The configuration remains public because the browser receives it. Keep server-only secrets behind backend endpoints.

## Production budgets and source maps

Set bundle budgets to detect unexpected growth. Decide whether source maps are uploaded privately to monitoring, published, or disabled in production. Source maps improve diagnosis but can expose source and comments.

## Build for locale and base path

Configure localized outputs, base href, and deploy URL according to hosting. A wrong base path can break scripts, assets, routing, or lazy chunks after deployment.

## Reproducible builds

Use lockfiles, consistent Node and package manager versions, and CI to build the same configuration used for release. Record the version and commit that produced an artifact.

## Common beginner mistakes

- Treating environment files as secret storage.
- Testing only `ng serve` and not a production build.
- Deploying under a subpath without configuring the base URL.
- Ignoring build budgets until a release becomes too large.
- Publishing source maps without understanding exposure.
- Depending on developer machine settings not recorded in the repository.

## Quick questions with answers

1. **What is a build configuration?** A named set of compiler and bundler options for a target environment.
2. **Can client environment files contain secrets?** No. They are delivered to the browser.
3. **When is runtime configuration useful?** When one bundle must receive public settings that vary at deployment time.
4. **Why set bundle budgets?** To detect unexpected size growth early.
5. **What does a lockfile help ensure?** Reproducible dependency installation.

## Exercises with solutions

### Exercise 1: API key in environment

A developer adds a private API key to `environment.prod.ts`. Is it safe?

**Solution:** No. The value becomes part of client-delivered code. Keep private keys on the server.

### Exercise 2: Subpath deployment

The app works at `/` but fails at `/portal/`. What configuration should be checked?

**Solution:** Base href, deploy URL/assets, router fallback, and lazy chunk paths.

### Exercise 3: Build drift

CI installs different package versions than a developer. What repository file helps prevent this?

**Solution:** The package manager lockfile, combined with consistent runtime and package manager versions.

## Coding challenge: Public runtime configuration boundary

Define the shape of a public runtime config and validate the API base URL before use.

**Solution:**

```ts
function parseRuntimeConfig(value: unknown): RuntimeConfig {
  if (!value || typeof value !== 'object') {
    throw new Error('Runtime configuration is missing');
  }
  const config = value as Partial<RuntimeConfig>;
  if (typeof config.apiBaseUrl !== 'string' || !config.apiBaseUrl.startsWith('/')) {
    throw new Error('Invalid API base path');
  }
  if (typeof config.releaseName !== 'string') {
    throw new Error('Invalid release name');
  }
  return { apiBaseUrl: config.apiBaseUrl, releaseName: config.releaseName };
}
```

Load and validate this configuration before the app needs it. Keep credentials out of the JSON file because every visitor can inspect it.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
