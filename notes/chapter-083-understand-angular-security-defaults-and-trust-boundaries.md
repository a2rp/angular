# Chapter 083 - Understand Angular Security Defaults and Trust Boundaries

| [Course home](../README.md) | Previous: [Chapter 082 - Build Typed API Services and Manage Remote Data](./chapter-082-build-typed-api-services-and-manage-remote-data.md) | Next: [Chapter 084 - Prevent XSS and Configure Sanitization, CSP, and Trusted Types](./chapter-084-prevent-xss-and-configure-sanitization-csp-and-trusted-types.md) |

**Section:** Security and production readiness  
**Prerequisites:** Chapters 015, 078, and 080.  
**Core idea:** Security depends on trust boundaries. Treat user input, server responses, URL values, and external messages as untrusted. Angular provides safe defaults for many template bindings, but application architecture and server controls remain essential.

## Identify trust boundaries

Common untrusted sources include:

- Text entered by a user.
- Query parameters, route parameters, and fragment values.
- API responses and uploaded files.
- Data from browser storage.
- Messages from windows, iframes, or extensions.
- Third-party scripts and content.

Data should remain data. Validate it against the expected shape and render it using safe Angular bindings.

## Angular template escaping

Interpolation treats a value as text:

```html
<p>{{ userProvidedText }}</p>
```

Angular sanitizes values in relevant security-sensitive contexts, such as HTML and URL bindings. Avoid bypass APIs such as `bypassSecurityTrustHtml` unless a rigorously reviewed, trusted sanitization pipeline makes the value safe.

## Do not build templates from user input

Do not compile arbitrary user-provided strings as Angular templates. A template is executable application logic, not a safe content format. Render user-authored text with interpolation, and use a carefully defined rich-text sanitization approach only if rich content is a real requirement.

## Server authorization is mandatory

Hiding a button, protecting a route, or checking a role in browser state does not secure an API. A user can call endpoints without your UI. The server must authenticate and authorize every protected operation and validate every submitted value.

## Keep credentials out of unsafe places

Do not put access tokens or passwords in URLs, logs, source control, or public runtime configuration. Prefer well-designed session handling, secure cookies where appropriate, and server-side controls. XSS can expose data available to client scripts, so prevent injection and limit token exposure.

## Content Security Policy and Trusted Types

A Content Security Policy (CSP) restricts which scripts and other resources a browser may load or execute. Trusted Types can help prevent dangerous DOM injection sinks. These protections require deployment headers and compatibility testing; a copied policy can break an application or create a false sense of security.

Use strict policies, avoid broad unsafe allowances where feasible, and test in report-only mode before enforcing a new policy in production.

## Cross-origin requests

CORS is enforced by browsers to control cross-origin access. It is not authentication or authorization. Configure the server to allow only necessary origins and methods, and never rely on CORS to protect an endpoint from non-browser clients.

## Keep dependencies and secrets safe

Review dependencies, keep secrets on the server, and avoid logging sensitive request bodies or headers. Client bundles are public to the person running the browser even when the repository is private.

## Common beginner mistakes

- Assuming Angular's safe bindings replace server-side authorization.
- Using `innerHTML` with untrusted data.
- Calling `bypassSecurityTrust...` to silence a warning.
- Treating CORS as authentication.
- Storing secrets in environment files that are bundled into the browser.
- Trusting route or query parameters without validation.

## Quick questions with answers

1. **What does interpolation do with a string?** It displays it as text rather than compiling it as a template.
2. **Does a client route guard protect a backend endpoint?** No.
3. **What is CORS?** A browser cross-origin access policy, not an authorization system.
4. **Where do server secrets belong?** On the server, outside client-delivered bundles.
5. **What should be done before bypassing Angular sanitization?** Avoid bypassing if possible; otherwise use a reviewed trusted sanitization process and security review.

## Exercises with solutions

### Exercise 1: Render a comment

A user submits `<script>...` as a comment. How should the standard UI display a plain-text comment?

**Solution:** Bind it with interpolation, such as `{{ comment }}`, not as executable HTML.

### Exercise 2: Secure admin access

An Angular route is guarded. What else must protect admin data?

**Solution:** The backend must authenticate and authorize every relevant request.

### Exercise 3: CSP and CORS

Does enabling CORS for an origin prove that user is authorized?

**Solution:** No. CORS controls browser cross-origin access; authorization is a server decision based on identity and policy.

## Coding challenge: Safe display of external content

Show an API-provided message as plain text with no HTML interpretation.

**Solution:**

```ts
@Component({
  selector: 'app-message',
  standalone: true,
  template: '<p>{{ message() }}</p>',
})
export class MessageComponent {
  message = input.required<string>();
}
```

Pass the API string as an input. Angular interpolation displays it as text. Validate the response shape at the API boundary and do not mark it trusted HTML.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
