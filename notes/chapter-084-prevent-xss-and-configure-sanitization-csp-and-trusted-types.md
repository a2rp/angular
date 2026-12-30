# Chapter 084 - Prevent XSS and Configure Sanitization, CSP, and Trusted Types

| [Course home](../README.md) | Previous: [Chapter 083 - Understand Angular Security Defaults and Trust Boundaries](./chapter-083-understand-angular-security-defaults-and-trust-boundaries.md) | Next: [Chapter 085 - Handle Authentication, Authorization, and CSRF Safely](./chapter-085-handle-authentication-authorization-and-csrf-safely.md) |

**Section:** Security and production readiness  
**Prerequisites:** Chapter 083 and basic HTML security concepts.  
**Core idea:** Cross-site scripting (XSS) occurs when attacker-controlled content is interpreted as executable code. Use safe template bindings, sanitize genuinely necessary rich content, and strengthen browser protections with a carefully tested CSP and Trusted Types policy.

## Understand XSS contexts

Browsers interpret values differently depending on context: text, HTML, URL, CSS, or script. A string safe to display as text may be dangerous if inserted as HTML or executed as code. Keep dynamic values in their intended context and avoid building markup with string concatenation.

Safe text display:

```html
<p>{{ profile.bio }}</p>
```

Risky pattern:

```ts
element.innerHTML = profile.bio;
```

If the requirement is rich text, sanitize it with an appropriate, maintained sanitizer and allow only the subset of markup the product needs.

## Angular sanitization contexts

Angular applies sanitization in security-sensitive template bindings. Security contexts include HTML, style, URL, and resource URL. Resource URLs are especially sensitive because they can load executable content. Do not assume every arbitrary string can be safely bound in every context.

Avoid `DomSanitizer.bypassSecurityTrustHtml`, `bypassSecurityTrustUrl`, and related methods for untrusted data. These methods declare that the application already trusts a value; they do not sanitize it.

## Safe URL handling

Validate navigation and resource URLs against allowed schemes and origins. Reject `javascript:` and unexpected data URLs where a normal web address is expected. Use router links for app navigation, and never treat a sanitized URL as authorization.

## Content Security Policy

CSP is delivered by the server as an HTTP response header. It limits allowed script, style, image, connection, and other resource sources. Prefer nonce-based or hash-based script policies where appropriate. Avoid broad `'unsafe-inline'` and `'unsafe-eval'` allowances unless a measured compatibility requirement exists and the risks are understood.

Build a policy from the app's actual resource needs. Start with reporting where available, inspect violations, then enforce. Test production builds, lazy chunks, styles, analytics, and third-party integrations.

## Trusted Types

Trusted Types can require values passed to dangerous DOM sinks to be created through approved policies. Angular has framework support and may require a policy name configuration for the app's version and build setup. Deploy and test the browser policy carefully; do not create a permissive policy that simply wraps arbitrary strings as trusted.

Trusted Types supplements safe coding. It does not replace validation, sanitization, safe Angular templates, or server controls.

## Security testing

Test that untrusted values appear as inert text, URLs reject disallowed schemes, and rich content is stripped or constrained. Include malicious-looking values in tests, such as tags, event-handler attributes, and script-like URLs. Verify the actual browser output in integration testing when the security boundary is important.

## Common beginner mistakes

- Treating `bypassSecurityTrust...` as a sanitizer.
- Inserting user content through `innerHTML` without an explicit rich-text requirement.
- Creating a CSP with permissive script directives without evaluating the impact.
- Allowing every resource origin to make a restrictive policy appear to work.
- Assuming Trusted Types fixes all injection paths.
- Trusting a URL because Angular accepted the binding.

## Quick questions with answers

1. **What does `bypassSecurityTrustHtml` do?** It marks a value as trusted; it does not sanitize it.
2. **What is the safest default for user-authored plain text?** Display it with interpolation.
3. **Where is CSP configured?** As a server-delivered HTTP response header, or an appropriate deployment mechanism.
4. **What do Trusted Types help protect?** Dangerous DOM injection sinks from receiving arbitrary strings.
5. **Do these browser protections replace server authorization?** No.

## Exercises with solutions

### Exercise 1: Plain text or HTML

A profile bio should display line breaks but no user-supplied tags. Should the app trust HTML or render text and format it safely?

**Solution:** Render it as text and apply safe CSS or controlled formatting. Do not bypass sanitization for untrusted HTML.

### Exercise 2: Trusted value API

Does a `SafeHtml` wrapper prove the source has been sanitized?

**Solution:** No. It may have been marked trusted through a bypass API. The application must ensure the value is genuinely safe before trusting it.

### Exercise 3: CSP rollout

Why test a policy in report-only mode before enforcing it?

**Solution:** It reveals resources the app currently uses and policy violations without immediately breaking production behavior.

## Coding challenge: Constrain rich content

Design a safe strategy for rendering a user-authored formatted announcement.

**Solution:**

1. Decide the minimum allowed formatting, for example paragraphs, emphasis, and lists.
2. Sanitize the submitted markup with a maintained sanitizer configured to allow only that subset.
3. Store and serve the sanitized form according to the product's trust model.
4. Bind the result through Angular's normal HTML context so framework sanitization remains active.
5. Do not call a `bypassSecurityTrust...` method unless a reviewed boundary proves the exact value is safe and the bypass is necessary.
6. Test malicious tags, event attributes, and unsafe URLs, and enforce CSP/Trusted Types as additional layers.

For ordinary profile text or comments, use interpolation instead of rich HTML. The safest implementation is the one that avoids creating an HTML injection requirement.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
