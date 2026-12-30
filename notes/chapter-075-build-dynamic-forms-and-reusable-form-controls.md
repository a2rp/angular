# Chapter 075 - Build Dynamic Forms and Reusable Form Controls

| [Course home](../README.md) | Previous: [Chapter 074 - Validate Forms and Present Useful Error Messages](./chapter-074-validate-forms-and-present-useful-error-messages.md) | Next: [Chapter 076 - Explore Signal Forms and Signal-Based Validation](./chapter-076-explore-signal-forms-and-signal-based-validation.md) |

**Section:** Forms and validation  
**Prerequisites:** Chapters 073 and 074.  
**Core idea:** Dynamic forms change their control structure while the app runs. `FormArray` models repeated controls, `FormRecord` models dynamic keys, and `ControlValueAccessor` connects a custom UI component to Angular forms.

## Use `FormArray` for repeated fields

For a list of phone numbers:

```ts
phones = new FormArray<FormControl<string>>([
  new FormControl('', { nonNullable: true, validators: [Validators.required] }),
]);

form = new FormGroup({ phones: this.phones });

addPhone(): void {
  this.phones.push(new FormControl('', {
    nonNullable: true,
    validators: [Validators.required],
  }));
}

removePhone(index: number): void {
  this.phones.removeAt(index);
}
```

Template:

```html
<div formArrayName="phones">
  @for (control of phones.controls; track $index; let i = $index) {
    <label [for]="'phone-' + i">Phone {{ i + 1 }}</label>
    <input [id]="'phone-' + i" [formControlName]="i">
    <button type="button" (click)="removePhone(i)">Remove</button>
  }
</div>
<button type="button" (click)="addPhone()">Add phone</button>
```

Choose a stable tracking key for repeated groups when controls represent entities with IDs. Tracking by index is acceptable for simple positional fields but can be unsuitable when items reorder.

## Use `FormGroup` for each repeated record

```ts
type AddressGroup = FormGroup<{
  city: FormControl<string>;
  postalCode: FormControl<string>;
}>;

addresses = new FormArray<AddressGroup>([]);

createAddress(): AddressGroup {
  return new FormGroup({
    city: new FormControl('', { nonNullable: true }),
    postalCode: new FormControl('', { nonNullable: true }),
  });
}
```

This is suitable for repeatable structured values such as multiple addresses.

## Use `FormRecord` for dynamic keys

```ts
preferences = new FormRecord<FormControl<boolean>>({});

addPreference(key: string): void {
  this.preferences.addControl(key, new FormControl(false, { nonNullable: true }));
}
```

Use `FormRecord` when control keys are not known in advance but all controls share a compatible type. Use `FormArray` when order and repeated items are the main concern.

## Build a form from metadata

```ts
interface Question {
  key: string;
  label: string;
  required: boolean;
}

function createControl(question: Question): FormControl<string> {
  return new FormControl('', {
    nonNullable: true,
    validators: question.required ? [Validators.required] : [],
  });
}
```

Treat metadata as data, not executable HTML. Validate the question schema and render labels using normal Angular interpolation.

## Custom controls with `ControlValueAccessor`

`ControlValueAccessor` is the bridge between a custom UI component and Angular forms. It lets a custom component work with `formControlName` or `ngModel`.

The interface has four important methods:

- `writeValue(value)`: update the component from the form model.
- `registerOnChange(fn)`: save the callback to report user changes.
- `registerOnTouched(fn)`: save the callback to report that the control was touched.
- `setDisabledState(disabled)`: reflect disabled state.

Example sketch:

```ts
@Component({
  selector: 'app-rating-input',
  standalone: true,
  template: `<button type="button" (click)="choose(1)">1</button>
             <button type="button" (click)="choose(2)">2</button>`,
  providers: [{ provide: NG_VALUE_ACCESSOR, useExisting: forwardRef(() => RatingInputComponent), multi: true }],
})
export class RatingInputComponent implements ControlValueAccessor {
  value = 0;
  disabled = false;
  private onChange = (_: number) => {};
  private onTouched = () => {};

  writeValue(value: number | null): void { this.value = value ?? 0; }
  registerOnChange(fn: (value: number) => void): void { this.onChange = fn; }
  registerOnTouched(fn: () => void): void { this.onTouched = fn; }
  setDisabledState(disabled: boolean): void { this.disabled = disabled; }

  choose(value: number): void {
    if (this.disabled) return;
    this.value = value;
    this.onChange(value);
    this.onTouched();
  }
}
```

Production custom controls must also provide accessible labels, keyboard behavior, focus handling, and a clear disabled appearance.

## Common beginner mistakes

- Using `FormGroup` for a truly variable number of ordered items instead of `FormArray`.
- Forgetting to remove a control from the form model when removing its UI.
- Reusing array indices as stable IDs when items can reorder.
- Omitting `registerOnTouched` behavior in a custom control.
- Updating the custom component value without calling the registered change callback.
- Treating server-provided form metadata as trusted HTML.

## Quick questions with answers

1. **What models an ordered list of controls?** `FormArray`.
2. **What models dynamic keys with controls of a shared type?** `FormRecord`.
3. **Which method writes a form-model value into a custom control?** `writeValue`.
4. **How does a custom control report user edits?** Call the function registered through `registerOnChange`.
5. **What else must a custom control implement?** Accessibility, focus, keyboard, touched, and disabled behavior.

## Exercises with solutions

### Exercise 1: Pick the container

A user can add and reorder multiple emergency contacts. Which form structure fits?

**Solution:** A `FormArray` of `FormGroup` contact controls, with stable IDs for rendering if contacts can reorder.

### Exercise 2: Notify the form

A custom date picker changes its internal value. How does Angular learn about the change?

**Solution:** The component calls the callback received through `registerOnChange` with the new value.

### Exercise 3: Remove a visible control

Why is hiding a field not the same as removing it from a `FormArray`?

**Solution:** The hidden control may remain in the form value and validation. Remove it from the form model when it should no longer participate.

## Coding challenge: Dynamic contact numbers

Create a typed form array of phone fields with add and remove methods.

**Solution:**

```ts
phoneNumbers = new FormArray<FormControl<string>>([]);

addPhone(): void {
  this.phoneNumbers.push(new FormControl('', {
    nonNullable: true,
    validators: [Validators.required],
  }));
}

removePhone(index: number): void {
  if (index >= 0 && index < this.phoneNumbers.length) {
    this.phoneNumbers.removeAt(index);
  }
}
```

```html
<form [formGroup]="form">
  <div formArrayName="phoneNumbers">
  @for (control of phoneNumbers.controls; track $index; let i = $index) {
    <label [for]="'contact-' + i">Contact number {{ i + 1 }}</label>
    <input [id]="'contact-' + i" [formControlName]="i" type="tel">
    <button type="button" (click)="removePhone(i)">Remove</button>
  }
</div>
  <button type="button" (click)="addPhone()">Add number</button>
</form>
```

The parent form group must include `phoneNumbers`, for example `form = new FormGroup({ phoneNumbers: this.phoneNumbers })`; the `formArrayName` directive connects the rendered repeated inputs to that array.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
