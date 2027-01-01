# Chapter 077 - Make Forms Accessible and Testable

| [Course home](../README.md) | Previous: [Chapter 076 - Explore Signal Forms and Signal-Based Validation](./chapter-076-explore-signal-forms-and-signal-based-validation.md) | Next: [Chapter 078 - Configure HttpClient and Make HTTP Requests](./chapter-078-configure-httpclient-and-make-http-requests.md) |

**Section:** Forms and validation  
**Prerequisites:** Chapters 071 through 076 and basic Angular testing.  
**Core idea:** Accessible forms have understandable labels, instructions, keyboard behavior, and errors. Test both form logic and the rendered interaction, including invalid and successful submission paths.

## Label every control

Use a visible `<label>` associated with an input through matching `for` and `id` values:

```html
<label for="account-email">Email address</label>
<input id="account-email" type="email" autocomplete="email">
```

Placeholder text is a hint, not a durable label. Group related controls with `fieldset` and `legend` when that improves comprehension.

## Explain expected input

Provide instructions before the field when a format is not obvious:

```html
<label for="postal-code">Postal code</label>
<p id="postal-help">Enter the code used for your delivery address.</p>
<input id="postal-code" aria-describedby="postal-help">
```

Do not make users guess formatting rules. Ensure instructions remain available when they are needed.

## Present validation accessibly

```html
<input
  id="email"
  formControlName="email"
  [attr.aria-invalid]="email.invalid && email.touched"
  [attr.aria-describedby]="email.invalid && email.touched ? 'email-error' : null"
>
@if (email.invalid && email.touched) {
  <p id="email-error">Enter a valid email address.</p>
}
```

For submit-level errors, provide a clear summary and move focus appropriately when the form has errors. Avoid unexpectedly stealing focus while the user is typing.

## Keyboard and focus

Users should be able to reach each control and submit button using a keyboard. Maintain a logical tab order. Do not remove the browser focus outline without an equally visible replacement. After submission failure, consider focusing the first invalid control or an error summary.

## Test form logic

Reactive form model tests can verify validators without rendering a component:

```ts
it('rejects an invalid email', () => {
  const control = new FormControl('', [Validators.required, Validators.email]);
  expect(control.invalid).toBeTrue();

  control.setValue('learner@example.test');
  expect(control.valid).toBeTrue();
});
```

Test custom validators with valid and invalid boundary values. For cross-field validation, test matching and mismatching combinations.

## Test the rendered experience

Component tests should verify that:

1. Inputs have accessible labels.
2. Invalid data shows a helpful error at the right time.
3. Submit is disabled or safely rejected when invalid.
4. Valid submission sends the expected payload.
5. Server failures produce understandable feedback.

Use accessible queries by label or role where your test library supports them. This often catches missing labels better than selecting elements by CSS class.

## Do not test only disabled buttons

A disabled submit button is useful feedback but is not a security or integrity guarantee. The handler should still check validity, and the server must validate the request. Test both the visual state and submit handler behavior.

## Common beginner mistakes

- Using placeholder text instead of labels.
- Showing an error visually but not associating it with the input.
- Removing visible keyboard focus styles.
- Testing only internal CSS classes instead of accessible behavior.
- Testing only a valid submission and not invalid or server-error states.
- Assuming a disabled button eliminates the need for submit validation.

## Quick questions with answers

1. **What is placeholder text?** A temporary hint, not a replacement for a label.
2. **How can an input refer to helper or error text?** With `aria-describedby` pointing to the text element ID.
3. **What should a component test query by when possible?** Accessible label or role.
4. **Should invalid submission be guarded in code even if the button is disabled?** Yes.
5. **Who validates data authoritatively?** The server, as well as client-side form validation for usability.

## Exercises with solutions

### Exercise 1: Improve a placeholder-only field

`<input placeholder="Email">` has no label. What should change?

**Solution:** Add an associated visible label such as `<label for="email">Email address</label>` and matching `id="email"`.

### Exercise 2: Connect an error

An email error has ID `email-error`. Which attribute connects the input to it?

**Solution:** Set `aria-describedby="email-error"` while that message is relevant, and set `aria-invalid="true"` when the field is invalid.

### Exercise 3: Test matching passwords

What combinations should a cross-field password test cover?

**Solution:** Matching values produce a valid group; mismatching values produce the expected group error. Also check required-field behavior if validators are configured.

## Coding challenge: Accessible email field test

Sketch a test that finds an email field by its label, enters invalid data, blurs it, and checks for the associated message.

**Solution:**

```ts
it('shows an email error after the field is touched', async () => {
  const user = userEvent.setup();
  const fixture = TestBed.createComponent(ContactFormComponent);
  fixture.detectChanges();

  const email = screen.getByRole('textbox', { name: /email address/i });
  await user.type(email, 'not-an-email');
  await user.tab();

  expect(await screen.findByText('Enter a valid email address.')).toBeVisible();
  expect(email).toHaveAttribute('aria-invalid', 'true');
});
```

Use the test utilities installed in the project. The component should associate the message with the input using `aria-describedby` while the error is shown.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
