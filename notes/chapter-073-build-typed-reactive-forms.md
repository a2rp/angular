# Chapter 073 - Build Typed Reactive Forms

| [Course home](../README.md) | Previous: [Chapter 072 - Build Template-Driven Forms](./chapter-072-build-template-driven-forms.md) | Next: [Chapter 074 - Validate Forms and Present Useful Error Messages](./chapter-074-validate-forms-and-present-useful-error-messages.md) |

**Section:** Forms and validation  
**Prerequisites:** Chapters 071 and 072, plus TypeScript interfaces.  
**Core idea:** Reactive forms define controls in TypeScript and connect them to a template. Typed controls help catch invalid form access during development and make complex form behavior explicit.

## Import ReactiveFormsModule

```ts
@Component({
  selector: 'app-profile-form',
  standalone: true,
  imports: [ReactiveFormsModule],
  templateUrl: './profile-form.html',
})
export class ProfileFormComponent {}
```

## Build a typed form group

```ts
import { FormControl, FormGroup, Validators } from '@angular/forms';

profileForm = new FormGroup({
  displayName: new FormControl('', {
    nonNullable: true,
    validators: [Validators.required, Validators.maxLength(40)],
  }),
  email: new FormControl('', {
    nonNullable: true,
    validators: [Validators.required, Validators.email],
  }),
});
```

`nonNullable: true` means reset returns the control to its initial non-null value instead of `null`. This keeps the TypeScript type useful for fields that must always be strings.

## Connect the template

```html
<form [formGroup]="profileForm" (ngSubmit)="save()">
  <label for="display-name">Display name</label>
  <input id="display-name" formControlName="displayName">

  <label for="profile-email">Email</label>
  <input id="profile-email" type="email" formControlName="email">

  <button type="submit" [disabled]="profileForm.invalid">Save profile</button>
</form>
```

Each `formControlName` must match a control in the group. The component imports `ReactiveFormsModule`.

## Read values and status

```ts
const email = this.profileForm.controls.email.value;
const valid = this.profileForm.valid;
const values = this.profileForm.getRawValue();
```

`value` can omit disabled controls. `getRawValue()` includes disabled controls. Select the right behavior deliberately, and do not assume a disabled value has been validated by the server.

## Set, patch, and reset

`setValue` requires a complete object matching the group shape. `patchValue` updates only supplied controls:

```ts
this.profileForm.patchValue({ displayName: 'Ari' });
```

Use `setValue` when a complete value is expected, because it catches shape mismatches. Reset the controls and interaction state with:

```ts
this.profileForm.reset();
```

For non-nullable controls, reset returns to the initial value. You can also pass a specific value object.

## Add and remove controls dynamically

Use `FormArray` for repeated controls, such as multiple phone numbers:

```ts
phones = new FormArray<FormControl<string>>([
  new FormControl('', { nonNullable: true }),
]);
```

Use `FormRecord` when keys are dynamic but controls share a common type. Dynamic forms are covered in Chapter 075.

## Disable a submit until valid

```html
<button type="submit" [disabled]="profileForm.invalid || saving">Save</button>
```

Also guard in the submit handler. The UI state can change between rendering and a click, and server validation remains necessary.

## Common beginner mistakes

- Forgetting to import `ReactiveFormsModule`.
- Mismatching a `formControlName` with the group keys.
- Using `setValue` with a partial object.
- Assuming `form.value` includes disabled controls.
- Creating nullable controls when the domain value should always exist.
- Trusting client-side form validation as the only data validation.

## Quick questions with answers

1. **Where is a reactive form's structure created?** In the component's TypeScript form model.
2. **What does `nonNullable: true` change?** It keeps the control value type non-null and resets to its initial value.
3. **When should you use `patchValue`?** When updating a subset of a group.
4. **What does `getRawValue()` include?** Values from disabled controls as well as enabled controls.
5. **Which module provides reactive form directives?** `ReactiveFormsModule`.

## Exercises with solutions

### Exercise 1: Define a required username

Create a non-nullable required string control.

**Solution:** `new FormControl('', { nonNullable: true, validators: [Validators.required] })`.

### Exercise 2: Partial update

Update only the `city` field of an address group. Which method is suitable?

**Solution:** `addressForm.patchValue({ city: 'Pune' });`.

### Exercise 3: Disabled field in payload

The API needs an immutable account ID from a disabled form control. Which form read includes it?

**Solution:** `form.getRawValue()`. The server must still verify the ID and authorization.

## Coding challenge: Typed registration form

Create a typed form for name, email, and password, and guard submission when invalid.

**Solution:**

```ts
registrationForm = new FormGroup({
  name: new FormControl('', { nonNullable: true, validators: [Validators.required] }),
  email: new FormControl('', { nonNullable: true, validators: [Validators.required, Validators.email] }),
  password: new FormControl('', { nonNullable: true, validators: [Validators.required, Validators.minLength(10)] }),
});

submit(): void {
  if (this.registrationForm.invalid) {
    this.registrationForm.markAllAsTouched();
    return;
  }

  const registration = this.registrationForm.getRawValue();
  this.accountService.register(registration);
}
```

The server must validate all fields again. Never log or store the raw password as ordinary client state.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
