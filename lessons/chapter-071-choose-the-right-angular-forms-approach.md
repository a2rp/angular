# Chapter 071 - Choose the Right Angular Forms Approach

| [Course home](../README.md) | Previous: [Chapter 070 - Test Angular Routing and Navigation](./chapter-070-test-angular-routing-and-navigation.md) | Next: [Chapter 072 - Build Template-Driven Forms](./chapter-072-build-template-driven-forms.md) |

**Section:** Forms and validation  
**Prerequisites:** Chapters 006, 013, 016, and 017.  
**Core idea:** Angular supports template-driven and reactive forms. Both can validate input and show errors. Choose based on form complexity, dynamic structure, and how much control and testability the feature needs.

## What a form needs to manage

A form usually tracks:

- Current field values.
- Whether controls are valid.
- Whether a user has interacted with each field.
- Submission state and server errors.
- Accessible labels and error descriptions.

Angular's forms APIs coordinate these concerns while native HTML input semantics remain important.

## Template-driven forms

Template-driven forms use directives in the template and are suitable for simple forms with a mostly static shape.

```html
<form #form="ngForm" (ngSubmit)="save(form)">
  <label for="displayName">Display name</label>
  <input id="displayName" name="displayName" [(ngModel)]="model.displayName" required>
  <button type="submit" [disabled]="form.invalid">Save</button>
</form>
```

The control needs a `name` when registered with the parent form. The component imports `FormsModule`.

## Reactive forms

Reactive forms define controls and validation in TypeScript. They work well for complex, dynamic, or heavily tested forms.

```ts
form = new FormGroup({
  email: new FormControl('', { nonNullable: true, validators: [Validators.required, Validators.email] }),
});
```

Template:

```html
<form [formGroup]="form" (ngSubmit)="save()">
  <label for="email">Email</label>
  <input id="email" formControlName="email" type="email">
</form>
```

The component imports `ReactiveFormsModule`.

## Compare the approaches

| Concern | Template-driven | Reactive |
| --- | --- | --- |
| Form shape | Mostly static | Static or dynamic |
| Main configuration | Template directives | TypeScript form model |
| Complex cross-field logic | Possible, less direct | Direct and explicit |
| Unit testing | Often template-oriented | Form model is easy to test independently |
| Beginner setup | Quick for small forms | More explicit structure |

Do not mix both approaches on the same form controls. Pick one approach per form unless a well-understood integration requires otherwise.

## Native HTML still matters

Use the correct input type, labels, autocomplete, and browser validation hints. Angular validation should complement accessible native form markup, not replace it.

## A simple decision guide

- Use template-driven forms for a small, straightforward form whose structure is mostly declared in the template.
- Use reactive forms when validation, form arrays, dynamic controls, or predictable unit tests are important.
- Explore signal forms when the project's Angular version and requirements support them; that approach has its own chapter later.

## Common beginner mistakes

- Importing `FormsModule` or `ReactiveFormsModule` in the wrong standalone component.
- Omitting `name` from a template-driven control.
- Mixing `ngModel` and `formControlName` on the same control.
- Forgetting labels and relying only on placeholder text.
- Disabling all native semantics while adding custom validation.
- Choosing a complex reactive model for a one-field form without a need.

## Quick questions with answers

1. **Which form style fits a simple static form?** Template-driven forms can be a good fit.
2. **Which style offers an explicit TypeScript control model?** Reactive forms.
3. **What is required for a named template-driven control?** A `name` attribute.
4. **Can one control use both `ngModel` and `formControlName`?** Avoid mixing them on the same control.
5. **What should every input have?** An accessible label and an appropriate native input type.

## Exercises with solutions

### Exercise 1: Pick an approach

A multi-step application form has conditional sections, cross-field rules, and dynamic addresses. Which approach is a strong default?

**Solution:** Reactive forms, because the form model and dynamic controls can be managed explicitly and tested independently.

### Exercise 2: Missing template registration

`ngModel` appears in the template but Angular reports an unknown directive. What is missing?

**Solution:** Import `FormsModule` in the standalone component or the appropriate module.

### Exercise 3: Labeling

Is a placeholder a replacement for a label?

**Solution:** No. Use a visible or properly associated accessible label; placeholders disappear when users type and may have poor contrast.

## Coding challenge: Choose and sketch a login form

Select an approach for a simple email/password form, then include the essential accessible fields and submit behavior.

**Solution:** A reactive form is shown because it makes validation state explicit:

```ts
form = new FormGroup({
  email: new FormControl('', { nonNullable: true, validators: [Validators.required, Validators.email] }),
  password: new FormControl('', { nonNullable: true, validators: [Validators.required, Validators.minLength(8)] }),
});

submit(): void {
  if (this.form.invalid) {
    this.form.markAllAsTouched();
    return;
  }
  this.auth.signIn(this.form.getRawValue());
}
```

```html
<form [formGroup]="form" (ngSubmit)="submit()">
  <label for="email">Email</label>
  <input id="email" type="email" autocomplete="username" formControlName="email">
  <label for="password">Password</label>
  <input id="password" type="password" autocomplete="current-password" formControlName="password">
  <button type="submit">Sign in</button>
</form>
```

The auth service should handle server errors safely. Never log or persist a raw password in client storage.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
