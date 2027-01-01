# Chapter 091 - Improve Search Previews with Titles, Metadata, and SEO

| [Course home](../README.md) | Previous: [Chapter 090 - Configure Server Routes and Transfer Data Safely](./chapter-090-configure-server-routes-and-transfer-data-safely.md) | Next: [Chapter 092 - Localize Angular Applications for Languages and Regions](./chapter-092-localize-angular-applications-for-languages-and-regions.md) |

**Section:** Rendering, hydration, and SEO  
**Prerequisites:** Chapters 061, 068, and 086.  
**Core idea:** Search previews and browser tabs use page titles and metadata. Set accurate, unique metadata for public routes and ensure important content is available in the rendered HTML when search discovery matters.

## Set route titles

Add a title to route configuration:

```ts
{
  path: 'courses',
  component: CourseListPageComponent,
  title: 'Courses',
}
```

Titles help identify pages in browser tabs, history, bookmarks, and assistive technologies. Avoid duplicating the same generic title on every route.

## Use the Title service

```ts
private title = inject(Title);

ngOnInit(): void {
  this.title.setTitle('Course details | Learning Hub');
}
```

For many routes, prefer route titles and a centralized `TitleStrategy` so formatting stays consistent. Dynamic titles should use validated content and remain concise.

## Set description metadata

```ts
private meta = inject(Meta);

setDescription(description: string): void {
  this.meta.updateTag({ name: 'description', content: description });
}
```

Descriptions should summarize the specific page in natural language. They are hints for search snippets, not a guarantee that a search engine will display the exact text.

## Social sharing metadata

Social platforms may read Open Graph or other metadata such as title, description, and image. Configure these for public pages when sharing previews are part of the product. Use absolute image URLs, appropriate image dimensions, and correct canonical host configuration.

## Canonical URLs and duplicate content

If the same public content is reachable by multiple URLs, configure canonical URL metadata at the server or rendering layer where appropriate. Avoid canonicalizing distinct content to one URL. Ensure redirects and canonical values agree.

## SEO and rendering mode

SSR and prerendering can provide rendered HTML for public content immediately. CSR can still be indexed in some cases, but search engines and social preview bots may not execute JavaScript consistently. Choose rendering strategy based on audience, content, performance, and hosting.

Private account pages generally should not be indexed. Do not expose private data in metadata or prerendered files.

## Structured data

Structured data can describe supported content types to crawlers, but it must accurately match visible page content and follow the relevant schema rules. Generate it safely; do not insert untrusted values as executable script text.

## Common beginner mistakes

- Reusing one title and description for every route.
- Expecting a meta description to force a specific search snippet.
- Putting private user information into public metadata.
- Using social preview metadata that references missing images.
- Setting canonical URLs that point to the wrong page.
- Adding structured data that does not match the visible content.

## Quick questions with answers

1. **What does a route title improve?** Page identification in browser tabs and other navigation contexts.
2. **Does a meta description guarantee a specific search snippet?** No.
3. **When are SSR or prerendering useful for public content?** When rendered HTML improves first content display and discovery previews.
4. **Should private profile details be included in metadata?** No.
5. **What must structured data represent?** Accurate information that also matches visible page content.

## Exercises with solutions

### Exercise 1: Distinct course page

What should a course details page's title contain?

**Solution:** A concise, page-specific course name, optionally followed by the site name through a shared title strategy.

### Exercise 2: Search snippet expectation

If a page sets a description, is that exact text guaranteed to appear in search results?

**Solution:** No. Search systems may choose other page text based on the query and their policies.

### Exercise 3: Private route

Should an authenticated billing page expose invoice details in Open Graph metadata?

**Solution:** No. Private information should not be placed in public metadata or cacheable previews.

## Coding challenge: Route title strategy

Create a title strategy that combines each route title with the application name.

**Solution:**

```ts
@Injectable()
export class SiteTitleStrategy extends TitleStrategy {
  private title = inject(Title);

  override updateTitle(snapshot: RouterStateSnapshot): void {
    const page = this.buildTitle(snapshot);
    this.title.setTitle(page ? `${page} | Learning Hub` : 'Learning Hub');
  }
}
```

Register it using the router's title strategy provider token. Add route-specific titles for public pages, and verify the initial HTML produced by SSR or prerendering contains the expected title.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
