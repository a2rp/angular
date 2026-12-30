# Chapter 072 - Build Template-Driven Forms

| [Course home](../README.md) | Previous: [Chapter 071 - Choose the Right Angular Forms Approach](./chapter-071-choose-the-right-angular-forms-approach.md) | Next: [Chapter 073 - Build Typed Reactive Forms](./chapter-073-build-typed-reactive-forms.md) |

**Section:** Forms and validation  
**Prerequisites:** Chapter 071 and basic HTML forms.  
**Core idea:** Template-driven forms use directives such as `ngModel`, `ngForm`, and validation attributes to connect HTML controls to Angular form state.

## Import FormsModule

For a standalone form component, import `FormsModule`:

```ts
@Component({
  selector: 'app-contact-form',
  standalone: true,
  imports: [FormsModule],
  templateUrl: './contact-form.html',
})
export class ContactFormComponent {
  model = { name: '', email: '' };
}
```

## Bind fields with `ngModel`

```html
<form #contactForm="ngForm" (ngSubmit)="submit(contactForm)">
  <label for="name">Name</label>
  <input id="name" name="name" [(ngModel)]="model.name" required>

  <label for="email">Email</label>
  <input id="email" name="email" type="email" [(ngModel)]="model.email" required email>

  <button type="submit" [disabled]="contactForm.invalid">Send</button>
</form>
```

Two-way binding keeps the component model and input value connected. The `name` attribute lets Angular register each control inside the parent form.

## Read validation state

Template-driven controls expose state such as `valid`, `invalid`, `touched`, and `dirty`:

```html
<input
  id="email"
  name="email"
  type="email"
  [(ngModel)]="model.email"
  required
  email
  #emailControl="ngModel"
>
@if (emailControl.invalid && emailControl.touched) {
  <p role="alert">Enter a valid email address.</p>
}
```

Show errors after interaction or submit, not immediately on a pristine empty field unless that is the intended experience.

## Submit valid data

```ts
submit(form: NgForm): void {
  if (form.invalid) {
    form.control.markAllAsTouched();
    return;
  }

  this.contactService.send({ ...this.model });
}
```

Copy the submitted values if the service or async workflow may outlive subsequent editing. Handle server validation errors and success feedback separately.

## Reset a form

```ts
reset(form: NgForm): void {
  form.resetForm({ name: '', email: '' });
}
```

`resetForm` resets values and form interaction state. Resetting only the model may leave controls marked dirty or touched.

## Disable a control

```html
<input name="reference" [(ngModel)]="model.reference" disabled>
```

Disabled controls are not editable and are generally excluded from form value semantics. If a value should be visible but not editable and still submitted, choose a suitable read-only or hidden-data design and validate on the server.

## Build a select and checkbox

```html
<label for="topic">Topic</label>
<select id="topic" name="topic" [(ngModel)]="model.topic" required>
  <option value="" disabled>Select a topic</option>
  <option value="billing">Billing</option>
  <option value="technical">Technical support</option>
</select>

<label>
  <input type="checkbox" name="updates" [(ngModel)]="model.acceptUpdates">
  Send occasional updates
</label>
```

## Common beginner mistakes

- Forgetting to import `FormsModule`.
- Omitting the `name` attribute on a form control.
- Using duplicate names for distinct controls in one form.
- Showing validation errors before a useful interaction point.
- Assuming browser validation replaces server-side validation.
- Resetting the model but leaving the form's dirty/touched state unchanged.

## Quick questions with answers

1. **Which module provides `ngModel`?** `FormsModule`.
2. **Why does a registered field need `name`?** Angular uses it to register the control with the form.
3. **What does `touched` indicate?** The user has focused and left the control.
4. **How do you reset values and form state?** Call `resetForm` with the desired model value.
5. **Does client-side validation secure the server?** No. Validate submitted data on the server as well.

## Exercises with solutions

### Exercise 1: Register a phone control

What two attributes connect a field named `phone` to a template-driven form model?

**Solution:** `name="phone"` and `[(ngModel)]="model.phone"`.

### Exercise 2: Error timing

When is a common time to show a required-field error?

**Solution:** After the control has been touched or after a submit attempt, so the initial pristine form does not show premature errors.

### Exercise 3: Reset behavior

Why might assigning `model = initialModel` be insufficient for a full reset?

**Solution:** The form controls can retain dirty and touched status. Use `NgForm.resetForm()` to reset both value and interaction state.

## Coding challenge: Newsletter signup

Build a template-driven email signup form with required and email validation, a submit button, and a success message.

**Solution:**

```ts
@Component({
  selector: 'app-newsletter-form',
  standalone: true,
  imports: [FormsModule],
  template: `
    <form #form="ngForm" (ngSubmit)="submit(form)">
      <label for="newsletter-email">Email address</label>
      <input id="newsletter-email" name="email" type="email"
        [(ngModel)]="email" required email #emailField="ngModel">
      @if (emailField.invalid && emailField.touched) {
        <p role="alert">Enter a valid email.</p>
      }
      <button type="submit" [disabled]="form.invalid">Subscribe</button>
    </form>
    @if (submitted) { <p role="status">Thanks for subscribing.</p> }
  `,
})
export class NewsletterFormComponent {
  email = '';
  submitted = false;

  submit(form: NgForm): void {
    if (form.invalid) {
      form.control.markAllAsTouched();
      return;
    }
    this.submitted = true;
  }
}
```

The form uses native input semantics, Angular validation state, and an accessible status message.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
