# Chapter 008 - Install and Use the Angular CLI

| [Course home](../README.md) | Previous: [Chapter 007 - Install Node.js, npm, and Development Tools](./chapter-007-install-node-js-npm-and-development-tools.md) | Next: [Chapter 009 - Create, Run, and Explore an Angular Workspace](./chapter-009-create-run-and-explore-an-angular-workspace.md) |

**Section:** Start here and setup  
**Prerequisites:** Node.js and npm from Chapter 007.  
**Core idea:** Angular CLI is the command-line tool for creating workspaces, generating code, serving an app locally, building it, testing it, and applying supported updates.

## What the CLI does

The Angular CLI turns common project tasks into repeatable commands. It creates a consistent workspace, writes boilerplate, and invokes the build and test tools configured for the project. It does not replace understanding the files it creates. Read the generated source and learn what each command changed.

Check that the command is available:

```bash
ng version
```

If it is not installed globally, you can use a package runner or the project's local CLI after dependencies are installed. Keep the CLI and framework versions compatible with the workspace.

## Create a workspace

Start a new project with `ng new`:

```bash
ng new reading-list
```

The CLI may ask about styles, routing, and other project options. Choose the simple defaults while learning. To see available options for your installed CLI, use:

```bash
ng new --help
```

After project creation, move into the workspace directory. Commands such as `ng serve` and `ng build` should be run from the project root.

## Serve the application locally

```bash
cd reading-list
ng serve --open
```

The development server compiles the application and serves it locally. It watches source files and reports compile errors in the terminal. The `--open` option asks it to open the app in a browser. The exact options can vary, so `ng serve --help` is a reliable way to inspect the local tool.

## Generate code

The `ng generate` command, often shortened to `ng g`, creates common Angular artifacts:

```bash
ng generate component features/books/book-list
ng generate service core/book-api
ng generate directive shared/highlight
```

Generated paths and file naming follow the workspace configuration. Inspect the files and imports after generation. Avoid using the generator as a substitute for understanding a component's metadata and template.

## Build, test, and inspect help

```bash
ng build
ng test
ng --help
ng generate --help
```

`ng build` compiles the application for deployment. `ng test` runs the test setup configured by the workspace. Newer workspaces may offer different test runners or command choices. Read the scripts and configuration in your project when a command differs from an example.

## Keep CLI commands discoverable

The CLI supports help at the top level and for individual commands. This avoids relying on memory or copying options from a different CLI version:

```bash
ng serve --help
ng build --help
ng update --help
```

Use `ng update` only after reading the migration information and checking version compatibility. Make a source-control checkpoint first so you can review or revert an unintended change.

## Common beginner mistakes

- **Running a command outside the workspace:** change into the project folder containing `angular.json`.
- **Generating files without inspecting them:** review the generated template, class, stylesheet, and tests.
- **Assuming every CLI version has identical prompts:** consult command help from the installed CLI.
- **Updating dependencies blindly:** check supported versions and review migration changes.
- **Thinking `ng serve` is the production deployment:** it is a development server, not the final production hosting setup.

## Quick questions with answers

1. **What command creates a project?** `ng new project-name`.
2. **What command starts a local development server?** `ng serve` from the project root.
3. **How can you create a component with the CLI?** Run `ng generate component path/name`.
4. **How do you inspect command options?** Use `ng command --help`.
5. **Is the development server the production deployment?** No. Use a production build and deploy its output using an appropriate hosting setup.

## Exercises with solved answers

### Exercise 1: generate a service

Write a CLI command to create a `BookCatalogService` in a `core` folder.

**Solution:**

```bash
ng generate service core/book-catalog
```

### Exercise 2: find why a command fails

`ng build` says it cannot find an Angular workspace. What should you check first?

**Solution:** Confirm that the terminal is inside the project root and that the folder contains `angular.json`.

### Exercise 3: choose a help command

You need to know whether your installed CLI supports an option for `ng serve`. What should you run?

**Solution:** `ng serve --help`.

## Coding challenge: create and run a starter workspace

Create a workspace called `book-shelf`, enter the folder, start the development server, and create a `book-list` component under `features/books`.

**Solved solution:**

```bash
ng new book-shelf
cd book-shelf
ng serve --open
```

In a second terminal opened at the project root, generate the component:

```bash
ng generate component features/books/book-list
```

Then inspect the generated files and use the component from the application template or route. The next chapter explains the workspace structure and how the generated files fit together.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
