# Chapter 8: Making Sure Customers Find You with Search Engine Optimization

## Core Idea
Raise the blog's discoverability by making content crawler-friendly: add `robots.txt`, give each post its own slugged URL, set dynamic titles/meta tags with React Helmet, generate a dynamic XML sitemap, and add Open Graph tags for social embeds — pushing the Lighthouse SEO score to 100.

## Key Concepts
- **Crawler / indexing**: Automated bot (e.g., Googlebot) fetches URLs from a queue, optionally renders JS (render queue), extracts links, and adds parsed content to the search index.
- **`robots.txt`**: Per-user-agent `Allow`/`Disallow` rules; controls crawl traffic, *not* visibility — use `noindex` or password protection to truly hide pages.
- **URL slug**: Human-readable keywords in the path (`/posts/:id/:slug`); minor ranking factor, real UX/clarity win.
- **`rel="canonical"`**: Tells crawlers the authoritative URL to avoid indexing duplicate (e.g., wrong-slug) pages.
- **Meta tags**: `<title>` (most important — shown in results), `description` (50–160 chars), `robots` (`index,follow`/`noindex,nofollow`), `viewport`, `charset` (UTF-8) — last two auto-added by Vite.
- **Sitemap**: XML `<urlset>`/`<url>`/`<loc>`/`<lastmod>` list of all pages; optional but speeds/ensures crawling for content-heavy sites.
- **Open Graph (OG) tags**: Standard (from Facebook) for social embeds — `og:type`, `og:title`, `og:image`, `og:url`; `article` type adds published/modified time, author, tag.

## Techniques & Steps
- **robots.txt**: Create `public/robots.txt` with `User-agent: *` / `Allow: /`; later append `Sitemap: <url>`.
- **Per-post pages**: Add `_id` + `fullPost` props to `Post` (default `false`); in list show only title (linked) + author, on a single-post page show full contents. Add `getPostById`, a `ViewPost` page, and a `/posts/:postId` route with a loader prefetching the post and its author.
- **Slugs**: Change route path to `/posts/:postId/:slug?`; `npm install slug@8.2.3`; link with `` `/posts/${_id}/${slug(title)}` ``. No need to validate the slug — the ID is authoritative (optionally add a canonical link).
- **Dynamic titles/meta (React Helmet)**: `react-helmet-async@1.3.0`; wrap `App` in `<HelmetProvider>`; render `<Helmet>` with `<title>` and `<meta name='description'>`; on post pages set `` `${post.title} | Full-Stack React Blog` `` and a `truncate(post.contents, 160)` description.
- **Dynamic sitemap**: `generateSitemap.js` fetches posts, builds XML with static pages + one `<url>` per post (`<loc>` from id+slug, `<lastmod>` from `updatedAt ?? createdAt`); add a `/sitemap.xml` check in both `createProdServer` and `createDevServer` catch-all routes returning `Content-Type: application/xml`. Base URL from `FRONTEND_URL` env var.
- **OG article tags**: In `ViewPost`, resolve author via `getUserInfo` (`enabled: Boolean(post?.author)`); inside `<Helmet>` add `og:type=article`, `og:title`, `og:article:published_time`, `og:article:modified_time`, `og:article:author`, and one `og:article:tag` per tag (arrays = repeated properties).

## Code Examples
```js
function truncate(str, max = 160) {
  if (!str) return str
  if (str.length > max) return str.slice(0, max - 3) + '...'
  return str
}
```
- **What it demonstrates**: Producing a valid 50–160-char meta description from post content.

```jsx
{post && (
  <Helmet>
    <title>{post.title} | Full-Stack React Blog</title>
    <meta name='description' content={truncate(post.contents)} />
    <meta property='og:type' content='article' />
    <meta property='og:article:published_time' content={post.createdAt} />
    <meta property='og:article:author' content={userInfo.username} />
    {(post.tags ?? []).map((tag) => (
      <meta key={tag} property='og:article:tag' content={tag} />
    ))}
  </Helmet>
)}
```
- **What it demonstrates**: Dynamic per-post `<head>` with SEO + OG article tags; repeated `og:article:tag` props express an array.

## Reference Tables / Commands & APIs
| Package | Version | Role |
|---|---|---|
| `slug` | 8.2.3 | URL-safe, unicode-aware slugify |
| `react-helmet-async` | 1.3.0 | Dynamic `<head>` tags (fork supporting newer React) |
- **Files/routes**: `public/robots.txt`, `/posts/:postId/:slug?`, `/sitemap.xml`, `generateSitemap.js`.
- **Env**: `FRONTEND_URL` (base URL for sitemap links).
- **OG `og:type` values**: `website` (default), `article`, `profile`, `book`, `music.*`, `video.*`.
- **Operators/tools**: `site:` operator to check indexing; Google Search Console to submit/diagnose.

## Anti-patterns
- **Using `robots.txt` to hide pages**: It only manages crawl traffic — use `noindex`/auth to hide; blocked pages can still be indexed via links.
- **Single index page for all content**: Search engines can only link the index — give each post its own URL.
- **Static/duplicate titles**: `Vite + React` on every page wastes the strongest SERP signal — set dynamic titles per route.

## Key Takeaways
1. SSR (Ch 7) already lets crawlers read content without JS — SEO builds on that foundation.
2. One URL per post + meaningful slugs improves both ranking and click-through clarity.
3. `<title>` and `description` are the highest-leverage meta tags; set them dynamically with React Helmet wrapped in `HelmetProvider`.
4. Generate the sitemap dynamically from the post list and serve it at `/sitemap.xml`; reference it from `robots.txt`.
5. Add OG `article` tags for rich social embeds; X reads OG tags too, so OG alone suffices.
6. Lighthouse's SEO score covers only basics (title, description, viewport, robots.txt) — good URLs, content, and performance matter more than the number.

## Connects To
- **Ch 7**: Relies on the SSR/hydration setup so crawlers see fully rendered HTML; sitemap route hooks into the same `server.js`.
- **Ch 6**: Reuses `getUserInfo` to populate the `og:article:author` tag.
- **Ch 9**: Per-post pages and titles become assertions in Playwright end-to-end tests.
