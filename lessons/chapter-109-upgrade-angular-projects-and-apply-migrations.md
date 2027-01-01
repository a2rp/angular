# Chapter 109 - Upgrade Angular Projects with Confidence

Angular projects evolve through framework, CLI, TypeScript, and package updates. A controlled upgrade keeps the app buildable and helps isolate breaking changes. The basic pattern is to inspect the current project, update a supported version range, apply migrations, review the diff, then build and test.

## Before an upgrade

Start with a clean working tree and a known-good baseline:

```bash
git status --short
ng version
```

Record the current framework, CLI, Node.js, and package manager versions. Run the existing build and tests before changing dependencies. If the project already fails, capture those failures so they are not confused with upgrade regressions.

Check compatibility between the target Angular version, Node.js, TypeScript, and RxJS versions. Upgrade one major version at a time when moving across multiple majors, following the supported update path for the project. Do not assume the newest versions of every dependency are mutually compatible.

## Use the update workflow

The Angular CLI can guide framework and CLI updates. A common form is:

```bash
ng update @angular/core @angular/cli
```

The command may propose package updates and run migrations. Follow the exact prompts and package manager output in your project. Some applications use additional Angular packages such as Material, which may need their own update command and migrations.

For a large version jump, update a single major release at a time. After each step, review changes and get the app into a known-good state before continuing. This makes failures easier to identify.

## Understand migrations

A migration is a tool-assisted transformation that updates source files or configuration for a new version. It may rename APIs, adjust project configuration, or modernize generated patterns. Migrations can save repetitive work, but they cannot understand every custom use of an API.

After an update:

1. Review package manifest and lockfile changes.
2. Read the migration output and inspect every modified source file.
3. Search for deprecated APIs that remain.
4. Build each affected application and library.
5. Run unit, integration, and end-to-end tests that the project has.
6. Check key user flows in a browser.

Keep a version-control checkpoint before running migrations. This gives you a clear way to compare, review, or revert the transformation.

## Deal with dependency conflicts

When installation reports a peer dependency conflict, do not immediately force the install. First identify which package requires which version and whether a compatible release exists. Upgrade related packages together when their maintainers require aligned versions. If a package is unmaintained, replace it or isolate a temporary workaround with a written follow-up plan.

Avoid editing the lockfile by hand. Use the project's package manager to resolve versions so the manifest and lockfile stay consistent.

## Handle breaking changes

Breaking changes can include removed APIs, changed defaults, stricter template checking, altered build behavior, or updated browser support. Search the codebase for affected usage, migrate it, and add tests around behavior that matters.

Example: if a library input changes from accepting an optional value to requiring one, find every use and either pass a valid value or intentionally define a default. Do not silence a TypeScript error with `any` just to finish the upgrade. That hides a contract mismatch instead of repairing it.

## Upgrade workflow for a team

Use a focused branch and record the target version. Keep the update diff separate from unrelated feature work. Run checks consistently in local development and continuous integration. If the app is large, upgrade a representative library or application first, then apply the same tested process to the others.

Communicate runtime and tooling requirements to teammates. If the Node.js version changes, update the version file or team setup instructions used by the repository. A project that builds only on one developer's machine is not a completed upgrade.

## Common mistakes

- Skipping several major versions without checking supported migration paths.
- Updating packages before confirming the current build and tests pass.
- Forcing dependency installation instead of understanding a peer conflict.
- Accepting generated migrations without reviewing the diff.
- Upgrading Angular packages but leaving an incompatible Node.js or TypeScript version.
- Mixing a large feature change into the framework upgrade commit.

## Quick review

1. Why should you run the build and tests before an upgrade?
2. What is a migration?
3. Why is forcing a peer dependency conflict risky?
4. What should be reviewed after a CLI update?
5. How can a team make an upgrade repeatable?

### Answers

1. It establishes a baseline so existing failures are not mistaken for upgrade regressions.
2. A migration is a tool-assisted change to project code or configuration to adapt it to a newer version.
3. It can install incompatible packages and hide a real runtime or compile-time problem.
4. Review package and lockfile changes, migration output, source diffs, build results, and tests.
5. Use a focused branch, document tool versions and commands, run consistent automated checks, and record the upgrade steps.

## Exercises with solutions

### Exercise 1: Choose the safer update

A project is on Angular major version N, and the desired target is N+3. Should you update all major versions in one command without intermediate checks?

**Solution:** First inspect the supported update path and compatibility requirements. In general, move through the supported major-version steps and validate between them, especially when migrations or breaking changes exist.

### Exercise 2: Resolve a peer conflict

An update fails because a UI library supports an older Angular peer range. What should you do first?

**Solution:** Check for a compatible UI library release and its migration instructions, then update the related packages together. If no compatible release exists, decide whether to replace, temporarily pin, or defer the framework upgrade. Do not force installation without understanding the consequence.

### Exercise 3: Review a migration

A migration changes application source and `angular.json`. List three checks before committing.

**Solution:** Review each changed source file, validate the configuration against the installed builder, then build and run the affected tests. Also inspect package and lockfile consistency.

## Coding challenge with solution

### Challenge: Write a repeatable upgrade checklist

Create a shell checklist that shows the current status and versions, runs project checks, then prints the update command for a maintainer to run deliberately.

### Solution

```bash
#!/usr/bin/env bash
set -euo pipefail

echo 'Check for uncommitted changes'
git status --short

echo 'Record tool versions'
node --version
npx ng version

echo 'Run the existing production build and tests'
npx ng build --configuration production
npx ng test --watch=false

echo 'Baseline checks passed. Review the target compatibility, then run:'
echo 'npx ng update @angular/core @angular/cli'
```

This script intentionally prints the update command instead of changing dependencies automatically. A maintainer should confirm the target compatibility and commit or checkpoint the baseline before proceeding.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
