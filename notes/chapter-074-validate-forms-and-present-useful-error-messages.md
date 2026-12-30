# Chapter 074 - Validate Forms and Present Useful Error Messages

| [Course home](../README.md) | Previous: [Chapter 073 - Build Typed Reactive Forms](./chapter-073-build-typed-reactive-forms.md) | Next: [Chapter 075 - Build Dynamic Forms and Reusable Form Controls](./chapter-075-build-dynamic-forms-and-reusable-form-controls.md) |

**Section:** Forms and validation  
**Prerequisites:** Chapters 071 through 073.  
**Core idea:** Validators express rules for form controls. Good validation gives users specific, accessible feedback at a useful time, while the server independently validates every submitted value.

## Built-in validators

Angular provides common validators such as `required`, `minLength`, `maxLength`, `email`, `min`, `max`, and `pattern`.

```ts
username: new FormControl('', {
  nonNullable: true,
  validators: [Validators.required, Validators.minLength(3), Validators.maxLength(24)],
}),
```

The control's `errors` property contains details when a validator fails:

```ts
const errors = this.form.controls.username.errors;
```

## Show errors at a useful time

```html
@if (username.invalid && (username.touched || submitted)) {
  @if (username.hasError('required')) {
    <p id="username-error">Enter a username.</p>
  } @else if (username.hasError('minlength')) {
    <p id="username-error">Use at least 3 characters.</p>
  }
}
```

Associate the error with the field:

```html
<input
  id="username"
  formControlName="username"
  [attr.aria-invalid]="username.invalid && (username.touched || submitted)"
  [attr.aria-describedby]="username.invalid && (username.touched || submitted) ? 'username-error' : null"
>
```

Use clear language that explains how to fix the field. Do not rely on color alone.

## Mark controls on submit

```ts
submitted = false;

submit(): void {
  this.submitted = true;
  if (this.form.invalid) {
    this.form.markAllAsTouched();
    return;
  }
  this.send(this.form.getRawValue());
}
```

This makes errors visible if a user submits without visiting each field.

## Custom synchronous validator

A validator is a function returning `null` when valid, or an error object when invalid:

```ts
function noWhitespaceOnly(control: AbstractControl): ValidationErrors | null {
  const value = String(control.value ?? '');
  return value.trim().length > 0 ? null : { whitespaceOnly: true };
}
```

Use the error key in the template:

```html
@if (name.hasError('whitespaceOnly')) {
  <p>Enter at least one visible character.</p>
}
```

Keep validators pure. They should inspect the value and return a result, not show alerts or mutate other controls.

## Cross-field validation

Attach a validator to the group when a rule depends on multiple fields:

```ts
const passwordsMatch: ValidatorFn = group => {
  const password = group.get('password')?.value;
  const confirmation = group.get('confirmPassword')?.value;
  return password === confirmation ? null : { passwordsMismatch: true };
};

form = new FormGroup({
  password: new FormControl('', { nonNullable: true }),
  confirmPassword: new FormControl('', { nonNullable: true }),
}, { validators: passwordsMatch });
```

Display the group error near the related fields. Avoid setting errors manually on one child from inside a group validator, which can create confusing update behavior.

## Async validation

Async validators return a Promise or Observable of errors or `null`. They are useful for checks that require a server, such as availability. Debounce expensive requests and ensure errors are handled. The server remains authoritative because availability can change between checking and saving.

## Server validation errors

Map safe server validation messages to the form or show a form-level message. Do not display raw stack traces, internal exception details, or untrusted HTML. Keep field errors and global errors distinct.

## Common beginner mistakes

- Showing every error before the user has interacted with the field.
- Using vague text such as "Invalid" without telling the user how to fix it.
- Relying on client validation instead of validating on the server.
- Putting side effects inside validator functions.
- Attaching a cross-field rule to the wrong control.
- Communicating errors only with red color.

## Quick questions with answers

1. **What does a valid Angular validator return?** `null`.
2. **What does an invalid validator return?** A validation error object.
3. **When is common to show field errors?** After touch or submit, depending on the form experience.
4. **Where does a password-match validator belong?** On the form group that owns both password controls.
5. **Who must validate submitted data authoritatively?** The server.

## Exercises with solutions

### Exercise 1: Required email

Which validators can enforce a non-empty email-shaped value?

**Solution:** `Validators.required` and `Validators.email` together. Server-side validation is still needed.

### Exercise 2: Validator return value

What should a custom validator return for the value `"  "` when visible text is required?

**Solution:** An error such as `{ whitespaceOnly: true }`, because trimming leaves an empty string.

### Exercise 3: Accessible association

How can an input identify its current error text for assistive technology?

**Solution:** Set `aria-describedby` to the error element's ID while the error is present, and set `aria-invalid` appropriately.

## Coding challenge: Password confirmation validation

Create a typed group validator that checks the password and confirmation, then show an error after interaction.

**Solution:**

```ts
const passwordMatch: ValidatorFn = (control: AbstractControl) => {
  const password = control.get('password')?.value;
  const confirmation = control.get('confirmation')?.value;
  return password === confirmation ? null : { passwordMismatch: true };
};

form = new FormGroup({
  password: new FormControl('', { nonNullable: true, validators: [Validators.required] }),
  confirmation: new FormControl('', { nonNullable: true, validators: [Validators.required] }),
}, { validators: passwordMatch });
```

```html
@if (form.hasError('passwordMismatch') && form.controls.confirmation.touched) {
  <p id="password-error" role="alert">The passwords do not match.</p>
}
```

The group owns the cross-field rule. Include the error ID in the confirmation input's `aria-describedby` while visible.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
