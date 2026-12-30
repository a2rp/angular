# Chapter 076 - Explore Signal Forms and Signal-Based Validation

| [Course home](../README.md) | Previous: [Chapter 075 - Build Dynamic Forms and Reusable Form Controls](./chapter-075-build-dynamic-forms-and-reusable-form-controls.md) | Next: [Chapter 077 - Make Forms Accessible and Testable](./chapter-077-make-forms-accessible-and-testable.md) |

**Section:** Forms and validation  
**Prerequisites:** Chapters 041, 042, and 071.  
**Core idea:** Signal Forms connect a writable signal model to a field tree and template controls. Validation and field behavior are defined with a schema, while the data model remains the source of truth. Confirm that the Angular version in your project supports this API before choosing it.

## Signal Forms at a glance

Signal Forms are an additional Angular forms approach for signal-oriented applications. They use a model signal, `form()` to create a typed field tree, and `FormField` to bind controls.

```ts
import { Component, signal } from '@angular/core';
import { form, FormField } from '@angular/forms/signals';

@Component({
  selector: 'app-login-form',
  standalone: true,
  imports: [FormField],
  template: `
    <label for="email">Email</label>
    <input id="email" type="email" [formField]="loginForm.email">
    <label for="password">Password</label>
    <input id="password" type="password" [formField]="loginForm.password">
    <p>Email entered: {{ loginModel().email }}</p>
  `,
})
export class LoginFormComponent {
  loginModel = signal({ email: '', password: '' });
  loginForm = form(this.loginModel);
}
```

The field tree mirrors the model structure. User edits update the model, and programmatic model updates flow back to the bound controls.

## Add a validation schema

Signal Forms validation functions are applied to paths in the form model:

```ts
import { email, form, FormField, required } from '@angular/forms/signals';

loginForm = form(this.loginModel, path => {
  required(path.email, { message: 'Email is required.' });
  email(path.email, { message: 'Enter a valid email address.' });
  required(path.password, { message: 'Password is required.' });
});
```

The exact available validators and options depend on the installed Angular version. Common rules include required, email, minimum/maximum, length, and pattern validation.

## Read field state and show errors

Field tree nodes expose reactive state, such as invalid status and errors. Templates can read the state and present accessible messages:

```html
@if (loginForm.email().invalid() && loginForm.email().touched()) {
  @for (error of loginForm.email().errors(); track error) {
    <p role="alert">{{ error.message }}</p>
  }
}
```

Consult the field state API for the installed version. Associate error text with the control using `aria-describedby`, and do not communicate errors only by color.

## Update the model programmatically

```ts
this.loginModel.update(value => ({
  ...value,
  email: 'learner@example.test',
}));
```

The form model remains the source of truth, and the field binding reflects the change. Avoid creating a parallel FormGroup that mirrors the same values.

## Conditional validation and field logic

Schema rules can express reactive behavior such as conditional requirements, disabled state, hidden state, read-only fields, debouncing, or metadata for custom controls. Keep rules close to the model and make conditions understandable.

For example, a business tax ID may be required only when the account type is `business`. Use the version's conditional schema helpers to apply the requirement rather than manually synchronizing multiple validators from event callbacks.

## Submission lifecycle

Signal Forms includes a submission helper for marking fields touched, checking validity, and running an action. The form can expose a submitting state to disable repeated submission and show progress.

```ts
submitForm = submit(this.loginForm, async ({ value }) => {
  await this.auth.signIn(value());
});
```

Use the exact `submit` signature supported by your Angular version. Handle server errors as structured form or root errors, and never expose raw internal exception details.

## Choose between Signal Forms and other approaches

- Use Signal Forms for a new signal-oriented project when its API is supported and suitable.
- Use Reactive Forms for mature complex form features or established codebases that already depend on its control tree.
- Use template-driven forms for small and straightforward forms.

Signal Forms are not automatically better for every project. Consider team familiarity, Angular version, custom control needs, dynamic structure, and ecosystem support.

## Common beginner mistakes

- Importing from `@angular/forms/signals` in an Angular version that does not support it.
- Confusing the form model signal with the `model()` component binding API.
- Forgetting to import `FormField` in a standalone component.
- Keeping a second writable copy of each form field.
- Assuming validators replace server validation.
- Rendering error state without accessible labels or descriptions.

## Quick questions with answers

1. **What is the source of truth in Signal Forms?** A writable signal containing the form data model.
2. **What does `form(model)` create?** A field tree that mirrors the model structure.
3. **What directive connects an input to a field?** `FormField` via `[formField]`.
4. **Where are validation rules defined?** In a schema passed to `form()`.
5. **Should Signal Forms be used in every Angular version?** No. Verify support in the project's installed version and choose based on project needs.

## Exercises with solutions

### Exercise 1: Bind a field

The model has `email` and `password`. What expression binds an email input to the email field?

**Solution:** `[formField]="loginForm.email"`.

### Exercise 2: Add a required rule

Where should a required rule for `password` be applied?

**Solution:** In the form schema, against `path.password`, using the `required` validator.

### Exercise 3: Avoid duplicate state

Why is it risky to keep the same email in both `loginModel` and a separate writable signal?

**Solution:** The two sources can drift out of sync. Read and update the canonical model signal instead.

## Coding challenge: Validated contact form

Create a signal model for name and email, bind fields, and apply required and email validation.

**Solution:**

```ts
import { Component, signal } from '@angular/core';
import { email, form, FormField, required } from '@angular/forms/signals';

@Component({
  selector: 'app-contact-form',
  standalone: true,
  imports: [FormField],
  template: `
    <label for="name">Name</label>
    <input id="name" [formField]="contactForm.name">

    <label for="contact-email">Email</label>
    <input id="contact-email" type="email" [formField]="contactForm.email">

    <p>Current name: {{ contactModel().name }}</p>
  `,
})
export class ContactFormComponent {
  contactModel = signal({ name: '', email: '' });
  contactForm = form(this.contactModel, path => {
    required(path.name, { message: 'Enter your name.' });
    required(path.email, { message: 'Enter your email.' });
    email(path.email, { message: 'Enter a valid email address.' });
  });
}
```

In a production template, render validation messages from each field's state, associate them with `aria-describedby`, and handle the form through its submission API. Confirm the precise state accessors for the Angular version in use.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
