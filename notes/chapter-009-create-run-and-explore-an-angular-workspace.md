# Chapter 009 - Create, Run, and Explore an Angular Workspace

| [Course home](../README.md) | Previous: [Chapter 008 - Install and Use the Angular CLI](./chapter-008-install-and-use-the-angular-cli.md) | Next: [Chapter 010 - Understand Angular Workspace Files and Configuration](./chapter-010-understand-angular-workspace-files-and-configuration.md) |

**Section:** Start here and setup  
**Prerequisites:** Chapters 007 and 008.  
**Core idea:** An Angular workspace is the project directory and configuration that the CLI uses to build, serve, test, and generate application code.

## Create a first workspace

Run the CLI from the parent directory where you keep projects:

```bash
ng new reading-list
cd reading-list
```

The project name becomes the workspace folder and a starting application. Depending on CLI version and selected options, the generated files can differ. Your generated project's configuration is the source of truth for its available scripts and features.

## Start the development server

```bash
ng serve --open
```

The CLI compiles the application and prints a local address. The development server watches your source files. When you save a change, it recompiles and updates the page. Keep the terminal open while working. Stop the process using `Ctrl+C`.

If compilation fails, read the error from the first relevant source location. Common causes include a misspelled import, invalid TypeScript, a missing template import, or invalid Angular template syntax. Fix one error and wait for the next compile before making unrelated changes.

## Run a production build

```bash
ng build
```

A build checks that the project can be compiled and produces deployable output under the configured output directory. Development and production builds can differ in optimization and diagnostics. A successful development server start does not replace checking a production build before release.

## Typical project tasks

```bash
ng generate component features/books/book-list
ng generate service core/book-catalog
ng test
ng build
```

Generated code should fit the project's existing structure. `features` can contain code belonging to a user-facing area. `core` can contain application-wide services. These names are conventions, not special directories that Angular requires.

## A repeatable development loop

1. Start the server from the project root.
2. Make one small change to a component or template.
3. Save and check the terminal for compiler output.
4. Inspect the result in the browser.
5. Run the relevant test or build when behavior changes.
6. Commit a coherent change in source control.

This loop makes errors easier to locate because only a small change happened since the last known-good state.

## Distinguish workspace from application

An Angular workspace is the overall project managed by one CLI configuration. It may contain one application or multiple applications and libraries. Beginners usually create one workspace with one application. A larger organization can use the workspace to share libraries and tooling between several related projects.

```text
workspace
  application A
  shared library
  application B (optional)
```

Start with one app until there is a real reason to share code across apps. Multiple projects add configuration and should solve a concrete need.

## Common beginner mistakes

- **Running commands in a nested folder:** run workspace commands where `angular.json` is located.
- **Closing the terminal that runs `ng serve`:** the server stops when its process stops.
- **Editing generated output instead of source:** build output is recreated; edit source files.
- **Treating a local development server as production hosting:** use a production build and a real hosting environment for deployment.
- **Changing many things before compiling:** make small edits and use compiler feedback to isolate errors.

## Quick questions with answers

1. **What is a workspace?** The project directory and configuration managed by the Angular CLI.
2. **What does `ng serve` do?** Compiles and serves the app locally for development.
3. **What does `ng build` do?** Compiles the app and writes its build output.
4. **Can a workspace contain multiple applications?** Yes, though a beginner can start with one.
5. **Where should you run Angular CLI workspace commands?** From the workspace root, which contains `angular.json`.

## Exercises with solved answers

### Exercise 1: recover from a missing workspace error

You ran `ng serve` in a folder and the CLI says it cannot find workspace configuration. What is the first fix to try?

**Solution:** Change to the project root containing `angular.json`, then run `ng serve` again.

### Exercise 2: pick the right command

Which command should you run to check that the project compiles for deployment?

**Solution:** Run `ng build` from the workspace root.

### Exercise 3: stop the development server

How do you stop a server started in the terminal?

**Solution:** Focus the terminal running the command and press `Ctrl+C`.

## Coding challenge: establish a small project workflow

Create a workspace named `daily-notes`, start the server, generate a `note-list` component under `features/notes`, and build the app.

**Solved solution:**

```bash
ng new daily-notes
cd daily-notes
ng serve --open
```

In another terminal with the current directory set to `daily-notes`, generate the component and then build:

```bash
ng generate component features/notes/note-list
ng build
```

Inspect the generated component and add it to the application through its template or route. The following chapter explains the files that make these commands work.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
