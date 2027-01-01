# Chapter 108 - Understand Angular Workspace Tooling

Angular CLI commands are built from workspace configuration and reusable tooling. Two useful concepts are schematics and builders. A schematic generates or updates project files. A builder runs a task such as building, serving, testing, or linting. Understanding the difference helps you choose the right command and safely customize a team's workflow.

## Read the workspace configuration

An Angular workspace commonly has an `angular.json` file. It describes projects and the targets available to each project. A target names a builder and supplies options and configurations.

Simplified example:

```json
{
  "projects": {
    "portal": {
      "architect": {
        "build": {
          "builder": "@angular/build:application",
          "options": {
            "outputPath": "dist/portal"
          },
          "configurations": {
            "production": {
              "optimization": true
            },
            "development": {
              "optimization": false
            }
          }
        }
      }
    }
  }
}
```

The exact builder names and schema can vary with the Angular version and workspace setup. Treat this as a shape to recognize, not a complete configuration file. Prefer CLI-generated configuration for your installed version and inspect its schema before adding options.

Run a target with:

```bash
ng run portal:build:production
```

Many common targets have shorthand commands, such as `ng build`. The long form makes the project, target, and configuration explicit.

## Builders run tasks

A builder implements a workspace target. Typical targets include:

- `build` to compile an application or library.
- `serve` to run a development server.
- `test` to execute a project's test setup.
- `extract-i18n` to collect translatable text in configured projects.

The set of targets is determined by project configuration and installed tooling. Before changing a builder, identify its input options, outputs, and side effects. A build that writes into an unexpected folder can break deployment automation.

## Schematics generate or transform code

Schematics are code-generation rules used by Angular CLI commands such as `ng generate`. They can create files, update configuration, and apply migrations. A schematic collection may provide generators for a component, service, library, or workspace-specific feature.

Example commands:

```bash
ng generate component profile-card
ng generate service data/profile
ng generate library shared-ui
```

Generated output follows project conventions. Review the result, especially when a generator modifies existing files. Options can affect style, tests, standalone behavior, and path selection.

## Set defaults for generators

Workspace defaults can reduce repetitive options. A simplified configuration might look like:

```json
{
  "schematics": {
    "@schematics/angular:component": {
      "style": "scss",
      "standalone": true,
      "skipTests": false
    }
  }
}
```

Configuration structure can differ by CLI version. Use `ng generate component --help` to inspect the supported flags, and compare generated files after changing defaults. A global setting on one developer's machine is not a substitute for version-controlled workspace configuration.

## Use dry runs and review changes

Before applying a generator to a large project, ask it to report planned changes without writing them:

```bash
ng generate component profile-card --dry-run
```

Then run the command and inspect the diff. A safe workflow is:

1. Make sure the working tree has no unrelated unfinished edits.
2. Run the generator with the intended project and options.
3. Review each new or modified file.
4. Build and run relevant tests.
5. Commit the focused change.

## Migrations update projects

Package updates may include migrations that transform configuration or source code. Inspect the update plan and run migrations with the package manager and Angular CLI workflow appropriate to the project. Keep a clean version-control checkpoint before a migration so changes can be reviewed and reverted safely.

Do not blindly accept every migration result. Review modifications, especially code transformations that depend on patterns the tool may not understand. Then build and test the project.

## Create custom tooling only when useful

Custom builders and schematics can standardize a large team's tasks, but they add code to maintain. Consider them when a repeated process has stable inputs and meaningful validation. For a one-time task, a package script or documented command may be simpler.

When creating a schematic, define its options and validation. When creating a builder, define its schema, outputs, error reporting, and deterministic behavior. In both cases, test against a small fixture workspace so you can confirm both successful and invalid inputs.

## Common mistakes

- Editing `angular.json` using options that belong to a different builder version.
- Confusing a generator with a build task.
- Running a generator in the wrong project or folder.
- Assuming a dry run changed files.
- Accepting a migration without reviewing its diff.
- Using local global CLI versions that differ from the project's local toolchain.

## Quick review

1. What does a builder do?
2. What does a schematic do?
3. Where are project targets commonly configured?
4. Why is a dry run useful?
5. What should be checked after a migration?

### Answers

1. A builder runs a configured task such as a build, serve, or test operation.
2. A schematic generates files or applies structured changes to a workspace.
3. Project targets are commonly configured in `angular.json`.
4. A dry run previews intended changes without writing them, helping catch wrong paths or options.
5. Review the diff, build the affected projects, and run their relevant tests.

## Exercises with solutions

### Exercise 1: Identify the concept

`ng generate service data/profile` creates a service file. Is this primarily a builder or a schematic action?

**Solution:** It is a schematic action because it generates or modifies workspace files.

### Exercise 2: Diagnose an unknown option

An `angular.json` build option copied from another project produces a schema error. What is the best next step?

**Solution:** Identify the builder configured for this project and inspect its supported options for the installed version. Remove or correct the unsupported option rather than suppressing the validation error.

### Exercise 3: Safely generate a feature

Write a short safe sequence to add a new component to an existing application.

**Solution:** Check the working tree, confirm the project name, run the generator with `--dry-run`, apply the command, inspect the diff, and build or test the affected application.

## Coding challenge with solution

### Challenge: Add a workspace command

Create a package script called `check:portal` that builds the `portal` project in production mode, and show how to run it.

### Solution

```json
{
  "scripts": {
    "check:portal": "ng build portal --configuration production"
  }
}
```

Run it with:

```bash
npm run check:portal
```

The command should be adjusted if the workspace uses a different package manager or target name. This is a focused script, not a custom builder, because it composes an existing task without introducing new tooling code.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
