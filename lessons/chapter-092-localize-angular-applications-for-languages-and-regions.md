# Chapter 092 - Localize Angular Applications for Languages and Regions

| [Course home](../README.md) | Previous: [Chapter 091 - Improve Search Previews with Titles, Metadata, and SEO](./chapter-091-improve-search-previews-with-titles-metadata-and-seo.md) | Next: [Chapter 093 - Build Accessible Angular Interfaces](./chapter-093-build-accessible-angular-interfaces.md) |

**Section:** Rendering, hydration, and SEO  
**Prerequisites:** Chapters 006, 014, and 030.  
**Core idea:** Internationalization prepares an app for multiple languages and regional conventions. Localize user-facing text, dates, numbers, currency, layout direction, and routes in a way that preserves meaning and usability.

## Internationalization and localization

- **Internationalization (i18n):** Design the application so it can support multiple languages and conventions.
- **Localization (l10n):** Adapt the application for a specific language and region.

Text length, date order, decimal separators, currency, plural forms, and writing direction can all differ.

## Mark template text for translation

Angular's built-in i18n uses markers in templates:

```html
<h1 i18n="@@welcomeTitle">Welcome to the learning hub</h1>
<button i18n="@@saveButton">Save</button>
```

Add descriptions when context helps translators distinguish short labels with multiple meanings.

## Handle plural and interpolation meaning

Use ICU expressions for plural-sensitive messages:

```html
<p i18n>
  {taskCount, plural,
    =0 {No tasks}
    =1 {One task}
    other {{{taskCount}} tasks}
  }
</p>
```

Provide enough context for translators. Concatenating fragments such as `count + ' items'` can produce incorrect grammar in other languages.

## Mark TypeScript messages

Use `$localize` for messages created in TypeScript:

```ts
const message = $localize`:@@savedMessage:Your changes were saved.`;
```

Prefer template markers for visible template text. Keep message IDs stable and intentional when translations are maintained separately.

## Extract and provide translations

Angular CLI tooling can extract marked messages into translation files and build localized variants. Configure locale IDs, translation files, and output paths for the project's version. Review translation output with native speakers or qualified translators; automated extraction does not translate the text.

## Format locale-sensitive values

Use Angular pipes and locale data for dates, numbers, percentages, and currency:

```html
<p>{{ orderDate | date:'longDate' }}</p>
<p>{{ total | currency }}</p>
```

The displayed format depends on locale and configured currency. Avoid manually concatenating symbols or assuming decimal separators.

## Right-to-left languages

Set document language and direction appropriately. Use logical CSS properties such as `margin-inline-start` instead of left/right assumptions. Test menus, icons, charts, and mixed-direction text with RTL locales.

## Localize routes and SEO metadata

If each locale has a distinct URL, configure route and canonical behavior consistently. Localize titles, descriptions, accessible labels, validation messages, and social preview content. Avoid duplicating content across locales without clear language metadata.

## Common beginner mistakes

- Concatenating translatable sentence fragments.
- Assuming extraction automatically provides translated text.
- Hard-coding date and currency formats.
- Forgetting document `lang` and text direction.
- Using left/right CSS properties that break in RTL layouts.
- Translating visible text but not errors, titles, labels, or metadata.

## Quick questions with answers

1. **What is the difference between internationalization and localization?** Designing for multiple locales versus adapting for a specific locale.
2. **Why avoid sentence-fragment concatenation?** Word order and grammar vary by language.
3. **What is `$localize` used for?** Marking messages in TypeScript for translation.
4. **How should dates and currency be displayed?** Use locale-aware formatting tools and configured locale/currency values.
5. **What CSS helps support RTL?** Logical properties such as `margin-inline-start`.

## Exercises with solutions

### Exercise 1: Plural message

Why is `{{ count }} item(s)` a poor translation pattern?

**Solution:** It is grammatically awkward and cannot represent all language plural rules. Use an ICU plural message with locale-aware categories.

### Exercise 2: Currency formatting

Should code display `'$' + amount` for every locale?

**Solution:** No. Use locale-aware currency formatting and the correct currency code.

### Exercise 3: RTL support

What property can replace `margin-left` for a logical leading margin?

**Solution:** `margin-inline-start`.

## Coding challenge: Localized task count

Mark a task-count message for translation and format a due date using Angular's locale-aware date pipe.

**Solution:**

```html
<p i18n>
  {taskCount, plural,
    =0 {No tasks remain}
    =1 {One task remains}
    other {{{taskCount}} tasks remain}
  }
</p>
<p>Due {{ dueDate | date:'longDate' }}</p>
```

Configure the active locale and provide translated message catalogs for each supported locale. Test date formatting and plural behavior with representative locale values.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
