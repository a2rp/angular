# Chapter 007 - Install Node.js, npm, and Development Tools

| [Course home](../README.md) | Previous: [Chapter 006 - Review HTML and CSS for Angular Templates](./chapter-006-review-html-and-css-for-angular-templates.md) | Next: [Chapter 008 - Install and Use the Angular CLI](./chapter-008-install-and-use-the-angular-cli.md) |

**Section:** Start here and setup  
**Prerequisites:** Chapters 001 to 006.  
**Core idea:** Angular development uses Node.js and npm to run tools and manage packages. The application is served to the browser, but its build and development commands run through Node-based tooling.

## Node.js and npm have different jobs

Node.js is a JavaScript runtime that runs JavaScript outside a browser. Angular CLI and many build tools run with Node.js. npm is the package manager commonly installed with Node.js. It downloads packages and runs scripts declared by a project.

```text
Node.js: runs development tools
npm:     installs packages and runs project scripts
Angular: application framework used to build the browser UI
```

Installing Node.js does not mean the Angular app runs only in Node. The final browser application is still loaded by a browser. Optional server rendering can run Angular rendering code on a server as well.

## Check that the tools are available

Open a terminal and check the installed commands:

```bash
node --version
npm --version
```

If the terminal reports that a command is unknown, close and reopen the terminal after installation. On managed systems, use an approved Node.js installation method. Choose a Node.js version supported by the Angular release you plan to use.

## Understand a package.json file

The `package.json` file describes a JavaScript project. It can contain the project name, scripts, package dependencies, and other metadata.

```json
{
  "name": "reading-list",
  "scripts": {
    "start": "ng serve",
    "build": "ng build",
    "test": "ng test"
  },
  "dependencies": {},
  "devDependencies": {}
}
```

The exact scripts depend on the Angular CLI and project setup. Use the scripts already present in the generated project rather than assuming every workspace has identical names.

## Install and run project packages

When a project is cloned or opened for the first time, install the dependencies recorded by the project:

```bash
npm install
```

For a package already listed in `package.json`, npm installs its recorded version range. For a new application dependency, use `npm install package-name`. Tools needed only during development can be added with `npm install --save-dev package-name`.

Run a project script with:

```bash
npm run build
```

Some common scripts have short forms, such as `npm start`. The script definition in `package.json` determines what the command does.

## Lockfiles and dependency folders

The package lock file records the concrete dependency tree used for reproducible installation. Commit the lock file with the project. The `node_modules` directory contains installed packages and is typically ignored by Git because it can be recreated from package metadata and the lock file.

```text
package.json        declared scripts and dependencies
package-lock.json   resolved dependency versions
node_modules/       installed package files, usually not committed
```

If a project has a lock file, prefer the package manager and installation command expected by that project. Avoid mixing npm, pnpm, and Yarn lockfiles without an intentional migration.

## Basic terminal workflow

Move into the project directory before running its local commands:

```bash
cd reading-list
npm install
npm start
```

The development server usually prints a local address. Open that address in a browser. Stop the server with `Ctrl+C` in the terminal that started it.

## Common beginner mistakes

- **Running commands in the wrong directory:** first confirm the terminal is at the project root.
- **Deleting the lock file to fix every install issue:** inspect the error and keep the project lockfile unless there is a deliberate dependency refresh.
- **Committing `node_modules`:** it is large and can be recreated; follow the project's ignore rules.
- **Updating Node without checking support:** use a version compatible with the Angular CLI and framework version in the project.
- **Confusing package scripts and CLI commands:** `npm run build` invokes the named script; `ng build` directly invokes the CLI.

## Quick questions with answers

1. **Why does Angular development need Node.js?** The CLI and build tools run with Node.js.
2. **What does npm do?** It manages packages and runs project scripts.
3. **Why keep the lock file in source control?** It records resolved package versions for consistent installs.
4. **Should `node_modules` normally be committed?** No. The dependency folder is normally recreated from the manifest and lock file.
5. **How do you stop a local development server?** Press `Ctrl+C` in the terminal running it.

## Exercises with solved answers

### Exercise 1: identify each file

Match the purpose: `package.json`, `package-lock.json`, `node_modules`.

**Solution:** `package.json` declares project dependencies and scripts. `package-lock.json` records resolved dependency versions. `node_modules` stores installed package files.

### Exercise 2: run the build script

If `package.json` contains `"build": "ng build"`, which command runs it through npm?

**Solution:** `npm run build`.

### Exercise 3: start the application

What should you check if `npm start` says it cannot find a package script?

**Solution:** Open `package.json` in the current directory and inspect the `scripts` section. Also confirm that the terminal is inside the correct project root.

## Coding challenge: add a useful npm script

Assume the Angular CLI command `ng serve` should be available as `npm start`. Add that script while keeping the existing build script.

**Solved solution:**

```json
{
  "scripts": {
    "start": "ng serve",
    "build": "ng build"
  }
}
```

In a real project, edit the existing `scripts` object and keep its other entries. Then run `npm start` from the directory containing `package.json`.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
