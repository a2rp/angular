# Chapter 114 - Review Angular with Solved Practice

This final chapter reviews the ideas used throughout the Angular notes. Use it to check whether you can explain the purpose of each part, trace data through an app, and make a small feature maintainable. The examples use a task list, but the patterns apply to many applications.

## Core concepts at a glance

- **Component:** A class, template, and styles that describe one part of the interface.
- **Template binding:** A connection between component state and displayed values, attributes, or events.
- **Signal:** A reactive value that Angular can track and use to update dependent views and computations.
- **Service:** A class that holds reusable behavior or data access.
- **Dependency injection:** A way for Angular to provide a dependency to the code that needs it.
- **Directive:** Behavior or structure attached to an element in a template.
- **Pipe:** A template transformation for presenting a value.
- **Route:** A mapping from a URL to a page or component.
- **Form:** A model for collecting values, validating them, and reporting their state.
- **Test:** An executable check that verifies expected behavior.

Keep responsibilities clear. Components coordinate the view, services can own shared operations, and templates should present information with accessible semantics.

## Trace a signal through the view

```ts
import { Component, computed, signal } from '@angular/core';

@Component({
  selector: 'app-counter',
  standalone: true,
  template: `
    <p>Count: {{ count() }}</p>
    <p>Double: {{ doubled() }}</p>
    <button type="button" (click)="count.update(value => value + 1)">
      Add one
    </button>
  `
})
export class CounterComponent {
  count = signal(0);
  doubled = computed(() => this.count() * 2);
}
```

The click event updates the signal. The computed value depends on that signal, and the template reads both. No manual DOM update is needed.

## Separate UI from data operations

```ts
import { Injectable, signal } from '@angular/core';

export interface Task {
  id: number;
  title: string;
  done: boolean;
}

@Injectable({ providedIn: 'root' })
export class TaskStore {
  private readonly state = signal<Task[]>([]);
  readonly tasks = this.state.asReadonly();

  add(title: string): void {
    const cleanTitle = title.trim();
    if (!cleanTitle) return;

    const nextId = this.state().reduce((max, task) => Math.max(max, task.id), 0) + 1;
    this.state.update(tasks => [...tasks, { id: nextId, title: cleanTitle, done: false }]);
  }

  toggle(id: number): void {
    this.state.update(tasks => tasks.map(task =>
      task.id === id ? { ...task, done: !task.done } : task
    ));
  }
}
```

The service owns task changes. It exposes a read-only signal so consumers can observe the list without replacing the internal state directly.

## Choose a form based on the use case

Template-driven forms can be concise for small forms. Reactive forms make the form model explicit and are useful when validation or dynamic controls become more involved. In either approach, provide labels, validation feedback, and a clear submit state. Client-side validation improves usability, but the server must validate submitted data too.

## Handle asynchronous states

An HTTP request can be loading, successful, empty, or failed. Model these states directly instead of showing an endless spinner or an empty page that looks broken. When a request changes based on user input, avoid applying an older response after a newer one. Use cancellation or request identity where appropriate.

## Tests should verify behavior

Prefer tests that describe what a user can observe: submitting an empty form shows an error, filtering hides nonmatching tasks, and clicking a button changes its displayed state. Keep business rules in small functions or services when that makes them easier to test.

## Quick review with answers

1. **Why is direct DOM manipulation usually avoided for ordinary Angular rendering?**

   Angular templates and bindings keep the UI connected to application state and are easier to test and maintain.

2. **When should a value be a computed signal?**

   When it can be derived from other reactive values and should update automatically as those dependencies change.

3. **What does dependency injection provide?**

   It supplies dependencies such as services to classes without each consumer constructing and managing them manually.

4. **Why are route guards not enough to protect server data?**

   A browser is under the user's control. The server must independently authenticate and authorize every protected operation.

5. **Why should a loading state have an error state too?**

   Network operations can fail. An explicit error state lets the user understand the problem and retry or take another action.

6. **When is a shared library useful?**

   When code has a clear responsibility and multiple consumers, and the public API can be maintained deliberately.

## Exercises with solutions

### Exercise 1: Repair a mutation

This code changes an array in place:

```ts
this.tasks().push(newTask);
```

Rewrite it using the service's private writable signal.

**Solution:**

```ts
this.state.update(tasks => [...tasks, newTask]);
```

The update creates a new array and notifies signal consumers. In a real service, keep the writable signal private and validate `newTask` before adding it.

### Exercise 2: Correct the derived count

Given `tasks = signal<Task[]>([])`, create a value that counts unfinished tasks.

**Solution:**

```ts
unfinishedCount = computed(() => this.tasks().filter(task => !task.done).length);
```

Read `unfinishedCount()` in the template. Since it depends on `tasks()`, it recalculates when the signal changes.

### Exercise 3: Make a button accessible

A clickable `<div>` toggles a task. Name a semantic improvement.

**Solution:** Use a `<button type="button">` for the action. It supports keyboard activation and communicates its role. If the control represents a checked state, use a checkbox or button with an accurate accessible state.

### Exercise 4: Handle an unknown route parameter

A detail URL contains an ID that is not in the task list. What should the page do?

**Solution:** Render an explicit not-found message or redirect to a known route. Do not assume a lookup always succeeds or dereference an undefined task.

### Exercise 5: Protect an API request

A route guard hides an admin page, but the API endpoint returns admin records to any caller. Is the data protected?

**Solution:** No. The backend must authenticate the caller and authorize access to the records. A route guard only controls client navigation and presentation.

## Coding challenge with solution

### Challenge: Complete a reactive task list

Implement a standalone task list that can add a non-empty task, toggle completion, filter all/active/completed tasks, and display the number remaining. Use signals, stable tracking, and semantic buttons. Include a solved behavior check.

### Solution

```ts
import { Component, computed, signal } from '@angular/core';

type TaskFilter = 'all' | 'active' | 'completed';

interface TaskItem {
  id: number;
  title: string;
  done: boolean;
}

@Component({
  selector: 'app-task-list',
  standalone: true,
  template: `
    <h1>Tasks</h1>

    <form (submit)="addTask($event)">
      <label for="new-task">New task</label>
      <input id="new-task" [value]="draft()" (input)="setDraft($event)" />
      <button type="submit">Add task</button>
    </form>

    <label for="task-filter">Show</label>
    <select id="task-filter" [value]="filter()" (change)="setFilter($event)">
      <option value="all">All</option>
      <option value="active">Active</option>
      <option value="completed">Completed</option>
    </select>

    <ul>
      @for (task of visibleTasks(); track task.id) {
        <li>
          <button
            type="button"
            [attr.aria-pressed]="task.done"
            (click)="toggle(task.id)">
            {{ task.done ? 'Completed' : 'Mark complete' }}: {{ task.title }}
          </button>
        </li>
      } @empty {
        <li>No tasks in this view.</li>
      }
    </ul>

    <p role="status">{{ remainingCount() }} task(s) remaining</p>
  `
})
export class TaskListComponent {
  private readonly tasks = signal<TaskItem[]>([]);
  draft = signal('');
  filter = signal<TaskFilter>('all');

  remainingCount = computed(() => this.tasks().filter(task => !task.done).length);

  visibleTasks = computed(() => {
    const selected = this.filter();
    return this.tasks().filter(task => {
      if (selected === 'active') return !task.done;
      if (selected === 'completed') return task.done;
      return true;
    });
  });

  setDraft(event: Event): void {
    this.draft.set((event.target as HTMLInputElement).value);
  }

  setFilter(event: Event): void {
    this.filter.set((event.target as HTMLSelectElement).value as TaskFilter);
  }

  addTask(event: SubmitEvent): void {
    event.preventDefault();
    const title = this.draft().trim();
    if (!title) return;

    const id = this.tasks().reduce((max, task) => Math.max(max, task.id), 0) + 1;
    this.tasks.update(tasks => [...tasks, { id, title, done: false }]);
    this.draft.set('');
  }

  toggle(id: number): void {
    this.tasks.update(tasks => tasks.map(task =>
      task.id === id ? { ...task, done: !task.done } : task
    ));
  }
}
```

**Solved behavior check:** Start with an empty list. Submitting only spaces adds nothing. Submitting `Read Angular notes` creates one active task and shows `1 task(s) remaining`. Clicking its button marks it completed and the count becomes `0`. Selecting `Active` hides it, while selecting `Completed` shows it.

For a larger application, move task state into an injectable store, persist through a repository or API, add unit tests for transitions, and include explicit loading and failure states for remote operations.

## Final self-check

Before considering an Angular feature complete, confirm that:

- Its state has a clear owner and updates predictably.
- Templates use semantic HTML and accessible labels.
- Async operations show loading, success, empty, and failure outcomes as needed.
- Routes handle unknown IDs and direct navigation.
- Tests cover important rules and user-visible behavior.
- Browser-only capabilities have a fallback where possible.
- Production builds, deployment paths, and error handling have been checked.
- No secret values are committed to source control.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
