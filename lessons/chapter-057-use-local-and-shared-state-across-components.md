# Chapter 057 - Use Local and Shared State Across Components

| [Course home](../README.md) | Previous: [Chapter 056 - Choose a State Management Pattern for an Angular App](./chapter-056-choose-a-state-management-pattern-for-an-angular-app.md) | Next: [Chapter 058 - Understand Change Detection and OnPush Components](./chapter-058-understand-change-detection-and-onpush-components.md) |

**Section:** Services and dependency injection  
**Prerequisites:** Chapters 041, 046, 048, and 056.  
**Core idea:** Put state near its owner. Use component state for isolated interactions, inputs and outputs for nearby parent-child communication, and a shared service when multiple branches need one coordinated value.

## Local state belongs near its view

```ts
export class PasswordFieldComponent {
  reveal = signal(false);
}
```

Only this field needs to know whether the password is temporarily visible, so the state can remain local. This keeps the rest of the application independent from an implementation detail.

## Parent-child communication

For a direct parent-child relationship, data flows down through an input and events flow up through an output.

```ts
@Component({
  selector: 'app-task-row',
  standalone: true,
  template: `
    <span>{{ task().title }}</span>
    <button type="button" (click)="remove.emit(task().id)">Remove</button>
  `,
})
export class TaskRowComponent {
  task = input.required<Task>();
  remove = output<number>();
}
```

Parent:

```html
<app-task-row [task]="task" (remove)="removeTask($event)" />
```

The parent owns the task list. The row presents one item and reports an intent; it does not secretly mutate the parent's collection.

## Shared service for distant consumers

When distant components need the same state, let a root service own it:

```ts
@Injectable({ providedIn: 'root' })
export class NoticeStore {
  private state = signal<Notice[]>([]);
  readonly notices = this.state.asReadonly();

  publish(notice: Notice): void {
    this.state.update(items => [...items, notice]);
  }

  dismiss(id: string): void {
    this.state.update(items => items.filter(item => item.id !== id));
  }
}
```

Header, page, and notification outlet can inject the same store. The service exposes intentional operations and read-only state.

## Feature-scoped state

If a feature's state should disappear with that feature, provide the store at the route or feature boundary. If each repeated widget should have isolated state, provide it at the component boundary. Provider placement should match the intended ownership and lifetime.

## Avoid passing state through too many levels

Passing an input through many components that do not use it can create prop drilling. A service can be a better fit when many distant descendants need a shared value. Still, do not replace a simple two-level input/output relationship with global state just to avoid one clear binding.

## Reset state deliberately

Shared services can outlive a page. Decide whether data should persist across navigation, be cleared on sign-out, or reset when a workflow ends. A state owner should expose a clear reset operation when needed.

```ts
reset(): void {
  this.state.set(initialState);
}
```

Do not rely on a component being destroyed to reset root state; root services usually live for the entire application session.

## Common beginner mistakes

- Sharing a local display flag globally for no reason.
- Duplicating shared state across components and trying to synchronize each copy.
- Using a service for a simple parent-child event that inputs and outputs handle clearly.
- Providing a shared store at each consumer and receiving separate instances.
- Forgetting to reset sensitive or workflow-specific state at the appropriate boundary.
- Letting a child mutate an input object owned by its parent.

## Quick questions with answers

1. **Where should one component's temporary menu state live?** In that component.
2. **How does a child report an action to a parent?** Emit a typed output event.
3. **When is a shared service useful?** When distant components need one consistent owner for state.
4. **What determines whether a feature store persists across navigation?** Its provider scope and the relevant injector lifetime.
5. **Who should decide to remove an item from a parent-owned list?** The parent or shared store that owns the list.

## Exercises with solutions

### Exercise 1: Direct communication

A parent list renders child rows. A row needs to request deletion. What is the data flow?

**Solution:** Parent passes the item through an input. The row emits the item's ID through an output. The parent updates its owned list.

### Exercise 2: Global notification

Several unrelated screens need to show notifications from a save operation. What is a suitable owner?

**Solution:** A shared notification service/store with methods such as `publish` and `dismiss`.

### Exercise 3: Sign-out reset

A root-level profile store holds user data. What should happen on sign-out?

**Solution:** The sign-out flow should explicitly clear the store so stale user data is not displayed in a later session.

## Coding challenge: Parent-owned task list

Create a task list parent that owns an array signal and a row component that emits a completion event.

**Solution:**

```ts
@Component({
  selector: 'app-task-row',
  standalone: true,
  template: `
    <span>{{ task().title }}</span>
    <button type="button" (click)="completed.emit(task().id)">Done</button>
  `,
})
export class TaskRowComponent {
  task = input.required<Task>();
  completed = output<number>();
}

@Component({
  selector: 'app-task-list',
  standalone: true,
  imports: [TaskRowComponent],
  template: `
    @for (task of tasks(); track task.id) {
      <app-task-row [task]="task" (completed)="markCompleted($event)" />
    }
  `,
})
export class TaskListComponent {
  tasks = signal<Task[]>([]);

  markCompleted(id: number): void {
    this.tasks.update(items => items.map(task =>
      task.id === id ? { ...task, completed: true } : task,
    ));
  }
}
```

The child emits intent; the parent remains the single owner of the task collection.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
