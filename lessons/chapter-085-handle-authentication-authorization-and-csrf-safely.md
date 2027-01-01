# Chapter 085 - Handle Authentication, Authorization, and CSRF Safely

| [Course home](../README.md) | Previous: [Chapter 084 - Prevent XSS and Configure Sanitization, CSP, and Trusted Types](./chapter-084-prevent-xss-and-configure-sanitization-csp-and-trusted-types.md) | Next: [Chapter 086 - Choose Client, Server, and Static Rendering Strategies](./chapter-086-choose-client-server-and-static-rendering-strategies.md) |

**Section:** Security and production readiness  
**Prerequisites:** Chapters 065, 080, and 083.  
**Core idea:** Authentication establishes who a user is. Authorization decides what that identity may do. CSRF protection prevents a browser from being tricked into sending an authenticated state-changing request. The server is authoritative for all three.

## Authentication versus authorization

- **Authentication:** Verify a user or service identity.
- **Authorization:** Check whether that identity may access a resource or perform an action.

Being signed in does not imply access to every record. The server must check permissions for each protected operation, including object-level access.

## Browser UI checks are not security controls

Angular guards and hidden controls improve navigation and user experience. A user can modify browser state or call the API directly. Treat all client checks as advisory, and enforce policy on the server.

## Session and token considerations

The right session design depends on the application architecture. Secure, HttpOnly, appropriately SameSite cookies can reduce script access to a session credential, but cookie-based authentication requires CSRF protections. Bearer tokens stored in browser-accessible storage can be exposed by XSS. Avoid blanket claims that one storage option is always safe; design around threats and server capabilities.

Never put credentials in URLs. Do not log tokens. Use HTTPS for authentication traffic, set secure cookie attributes, rotate and expire credentials appropriately, and make logout revoke or invalidate the session server-side when required.

## CSRF basics

Browsers automatically attach some credentials, especially cookies, to matching requests. A malicious site may attempt to cause a victim's browser to send a state-changing request. CSRF defenses can include SameSite cookie policy, anti-CSRF tokens, origin checks, and requiring appropriate request patterns.

Use the server framework's supported CSRF mechanism. Angular's HTTP support can integrate with cookie-to-header token patterns when configured to match the server. The client and server must agree on cookie and header names and token lifecycle.

## CORS is different

CORS determines whether browser JavaScript can read cross-origin responses under configured rules. It does not prevent every cross-site request and is not a substitute for CSRF defense or authorization.

## Use interceptors carefully

Attach a bearer token only to an explicitly trusted API origin. Do not forward credentials to arbitrary URLs. If using cookies, configure credential behavior narrowly and coordinate with the server's CORS and CSRF policy.

## Handle login and logout states

On logout, clear client-side user-specific state and cached records. Redirect to a safe route. On login, validate any requested return path so an external URL cannot become an open redirect. The server should invalidate or expire the session as appropriate.

## Common beginner mistakes

- Treating a route guard as authorization.
- Assuming CORS prevents CSRF.
- Storing credentials in query strings or logs.
- Sending bearer tokens to every host from a global interceptor.
- Keeping user-specific cached data after logout.
- Accepting arbitrary external return URLs after login.

## Quick questions with answers

1. **What does authentication answer?** Who the requester is.
2. **What does authorization answer?** Whether that identity may perform a requested action.
3. **Where must authorization be enforced?** On the server for every protected operation.
4. **What is CSRF?** A browser-based attack that attempts to cause authenticated requests using automatically attached credentials.
5. **Is CORS a replacement for CSRF defense?** No.

## Exercises with solutions

### Exercise 1: Hidden admin link

The Angular app hides an admin link for regular users. Is the admin API protected?

**Solution:** Only if the server independently checks the user's authorization on each admin request.

### Exercise 2: Cookie authentication

Why does cookie-based authentication need a CSRF design?

**Solution:** Browsers attach matching cookies automatically, so a hostile site may cause a request to carry the victim's session unless defenses prevent it.

### Exercise 3: CORS policy

Does allowing one frontend origin through CORS authorize its users to delete records?

**Solution:** No. CORS governs browser cross-origin access. The server still authenticates the user and authorizes each delete operation.

## Coding challenge: Security review checklist for an Angular feature

Review a feature that loads `/api/account/:id` and supports account updates. List the checks required before release.

**Solution:**

1. The server authenticates every request and authorizes access to the specific account ID.
2. Submitted fields are validated and allowlisted by the server.
3. CSRF defenses match the selected cookie/session architecture.
4. CORS permits only required origins and does not act as the authorization mechanism.
5. Interceptors never send credentials to an untrusted origin.
6. URLs, logs, and error messages do not expose credentials or sensitive account data.
7. Client guards and hidden buttons improve experience but are not relied on for protection.
8. Logout clears user-specific Angular state and server session credentials are expired or revoked as designed.

This review complements implementation testing; it does not replace a security review of the server and deployment configuration.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
