# Chapter 079 - Send Query Parameters, Headers, and Request Bodies

| [Course home](../README.md) | Previous: [Chapter 078 - Configure HttpClient and Make HTTP Requests](./chapter-078-configure-httpclient-and-make-http-requests.md) | Next: [Chapter 080 - Add Authentication and Shared Behavior with HTTP Interceptors](./chapter-080-add-authentication-and-shared-behavior-with-http-interceptors.md) |

**Section:** HTTP and data access  
**Prerequisites:** Chapter 078 and basic HTTP request structure.  
**Core idea:** Query parameters filter or page a request, headers carry request metadata, and the body carries data for methods such as POST or PATCH. Build each part with Angular's request options instead of manually concatenating strings.

## Query parameters with `HttpParams`

```ts
const params = new HttpParams()
  .set('category', 'books')
  .set('page', 2)
  .set('search', 'angular forms');

return this.http.get<Product[]>('/api/products', { params });
```

`HttpParams` is immutable. Each `set` returns a new instance, so keep the returned value as shown. Angular encodes parameter values when serializing the URL.

Build from optional filters:

```ts
let params = new HttpParams();
if (filters.category) params = params.set('category', filters.category);
if (filters.query.trim()) params = params.set('q', filters.query.trim());
params = params.set('page', filters.page);
```

Do not include undefined values accidentally. Validate page ranges before sending.

## Request headers

```ts
const headers = new HttpHeaders({
  'X-Request-Source': 'web-client',
});

return this.http.get<Product[]>('/api/products', { headers });
```

`HttpHeaders` is also immutable. Use `headers = headers.set(...)` when adding one at a time. Avoid setting `Content-Type` manually for ordinary JSON unless the API requires it; the client can infer it from the body.

## Request body

```ts
const newProduct: CreateProduct = {
  name: 'Notebook',
  price: 4.5,
};

return this.http.post<Product>('/api/products', newProduct);
```

Use a typed DTO for the request rather than sending an entire UI object containing fields the server should not accept.

## Observe response metadata

```ts
return this.http.get<Product[]>('/api/products', {
  observe: 'response',
  params,
});
```

The result includes status, headers, and body. TypeScript options sometimes need literal narrowing:

```ts
const options = { observe: 'response' as const, params };
return this.http.get<Product[]>('/api/products', options);
```

## FormData upload

```ts
const body = new FormData();
body.append('file', file, file.name);
return this.http.post<UploadResult>('/api/uploads', body);
```

Do not manually set a multipart content type with a missing boundary. Let the browser create the correct header for `FormData`.

## Credentials and security

Authentication headers should be added by a trusted, carefully scoped mechanism such as an interceptor. Never put passwords or tokens in query strings. Do not expose server-side secrets in client request configuration.

## Common beginner mistakes

- Reassigning `HttpParams` incorrectly because it is immutable.
- Manually concatenating query strings and mishandling spaces or special characters.
- Setting `Content-Type: application/json` for a `FormData` upload.
- Sending the full UI model when the API expects a limited DTO.
- Putting credentials in a URL.
- Assuming a response type annotation validates the body.

## Quick questions with answers

1. **Why assign the result of `HttpParams.set`?** `HttpParams` is immutable; `set` returns a new instance.
2. **What is a query parameter useful for?** Filters, search terms, sorting, and pagination.
3. **Should passwords or tokens be query parameters?** No.
4. **What should happen to multipart headers for browser FormData?** Let the browser set the boundary correctly.
5. **What is a DTO?** A purpose-shaped request or response data structure for an API boundary.

## Exercises with solutions

### Exercise 1: Add page and size

Create parameters for page 3 and page size 25.

**Solution:** `const params = new HttpParams().set('page', 3).set('size', 25);`.

### Exercise 2: Add a header immutably

Why does `headers.set('X-Mode', 'test')` alone not update `headers`?

**Solution:** `HttpHeaders` is immutable. Assign the returned value: `headers = headers.set('X-Mode', 'test')`.

### Exercise 3: Upload a file

Should the client manually set `Content-Type: multipart/form-data` when posting `FormData`?

**Solution:** Usually no. The browser must add a boundary parameter, so let it set the content type.

## Coding challenge: Filtered catalog request

Create a method that sends category, an optional trimmed search phrase, and page to the API.

**Solution:**

```ts
load(filters: { category: string; query: string; page: number }): Observable<Product[]> {
  let params = new HttpParams()
    .set('category', filters.category)
    .set('page', filters.page);

  const query = filters.query.trim();
  if (query) params = params.set('q', query);

  return this.http.get<Product[]>('/api/products', { params });
}
```

Validate category and page before the call. Query parameters are encoded by the request API and remain visible in URLs and logs, so do not put private values there.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
