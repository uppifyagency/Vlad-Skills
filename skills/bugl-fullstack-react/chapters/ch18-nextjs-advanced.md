# Chapter 18: Advanced Next.js Concepts and Optimizations

## Core Idea
Next.js statically renders and caches aggressively in production by default; mastering Route Handlers, the four cache types and their revalidation, plus built-in SEO/metadata and Font/Image optimization lets you keep apps fast while serving fresh data when needed.

## Key Concepts
- **Route Handler**: An API endpoint defined in a `route.js` file (not `page.js`) inside `src/app/`, exporting functions named after HTTP methods (`GET`, `POST`, etc.).
- **Static rendering**: In production, pages/routes with only static content are pre-rendered to HTML/JSON at build time (a.k.a. automatic static optimization / SSG); cannot be revalidated.
- **Data cache**: Persistent server-side cache for data across requests and deployments; revalidatable.
- **Request memoization**: Server-side cache for repeated function calls within a single request.
- **Full route cache**: Persistent server-side cache of pre-rendered route HTML + RSC payload; invalidated when its data cache is.
- **Router cache**: Client-side cache of visited routes for instant back/forward navigation (per session / time-based).
- **Revalidation**: Marking cached data stale so the next request re-runs the function — via `revalidatePath`, `revalidateTag`, time-based `revalidate`, or Webhooks.
- **`generateMetadata`**: An exported async function that returns dynamic `title`/`description` per page; static metadata uses an exported `metadata` object.

## Techniques & Steps
- **Define an API route**: create `src/app/api/v1/posts/route.js`; `export async function GET()` → `Response.json({ posts })`. Versioned folder (`v1`) for forward compatibility. A folder is *either* a route or a page, never both.
- **Make a route dynamic**: add `export const dynamic = 'force-dynamic'` (also triggered by `cookies()`, `headers()`, `searchParams`, non-GET handlers, or `export const revalidate = 0`).
- **Cache a data-layer function**: wrap with `unstable_cache(fetchData, keyParts, options)` — keyParts uniquely identify it (args auto-appended); options take `tags` and `revalidate`.
- **Revalidate on write (Server Action)**: after creating data call `revalidateTag('posts')` (or `revalidatePath('/path')`); revalidates data cache, full route cache, and client router cache.
- **Revalidate third-party data via Webhook**: a Route Handler calling `revalidatePath('/time')`; or tag the fetch (`next: { tags: ['time'] }`) and call `revalidateTag('time')`. Real Webhooks are usually POST; a GET needs `force-dynamic`.
- **Time-based revalidation**: `fetch(url, { next: { revalidate: 10 } })` re-fetches at most every 10s; pages can `export const revalidate = 10`.
- **Opt out of cache**: `fetch(url, { cache: 'no-store' })`, or `export const dynamic = 'force-dynamic'` for routes/pages (data may still be cached).
- **SEO**: export `metadata` (static) or `generateMetadata` (dynamic, inherited from layouts); add `src/app/robots.txt`; create slugs via catch-all `[...path]` route + `slug` package; generate dynamic `src/app/sitemap.js`.
- **Fonts**: import from `next/font/google` (self-hosted, zero layout shift); `Inter({ subsets:['latin'], display:'swap' })`, apply via `className={inter.className}`. Non-variable fonts need explicit `weight`. Use `next/font/local` for custom files.
- **Images**: use `next/image` `<Image>` — auto resize per device (`srcset`), lazy loading, no layout shift; always set `width`/`height`. Needs `sharp` in production.

## Code Examples
```js
// Cache a data-layer function with a tag for later revalidation
import { unstable_cache as cache } from 'next/cache'

export const listAllPosts = cache(
  async function listAllPosts() {
    return await Post.find({})
      .sort({ createdAt: 'descending' })
      .populate('author', 'username')
      .lean()
  },
  ['posts', 'listAllPosts'], // keyParts: filename + function name
  { tags: ['posts'] },       // options: tag to revalidate on
)
```
- **What it demonstrates**: `unstable_cache` signature — fetchData, keyParts, and tag-based options.

```js
// Revalidate the cache from a Server Action after a write
import { revalidateTag } from 'next/cache'

async function createPostAction(formData) {
  'use server'
  const userId = getUserIdByToken(token?.value)
  await initDatabase()
  const post = await createPost(userId, {
    title: formData.get('title'),
    contents: formData.get('contents'),
  })
  revalidateTag('posts')
  redirect(`/posts/${post._id}`)
}
```
- **What it demonstrates**: Tying cache revalidation to a write so cached lists/routes refresh immediately.

```js
// Dynamic per-page metadata
export async function generateMetadata({ params }) {
  const id = params.id
  const post = await getPostById(id)
  if (!post) notFound()
  return {
    title: `${post.title} | Full-Stack Next.js Blog`,
    description: `Written by ${post.author.username}`,
  }
}
```
- **What it demonstrates**: Dynamic SEO title/description generated from fetched data.

## Reference Tables / Commands & APIs
- `cp -R ch17 ch18`; `npm install slug@8.2.3`.
- `npm run build && npm start` — production mode (caching/static rendering ON); `npm run dev` — caching mostly OFF.
- **HTTP methods supported**: `GET POST PUT PATCH DELETE HEAD OPTIONS`; unsupported → 405. Response via web `Response.json(...)`; Next.js extends to `NextRequest`/`NextResponse`.
- **Dynamic opt-out triggers**: dynamic functions (`cookies()`, `headers()`, `searchParams`); `dynamic = 'force-dynamic'`; `revalidate = 0`; non-GET Route Handler.
- **Revalidation APIs** (`next/cache`): `revalidatePath(path)`, `revalidateTag(tag)`, `unstable_cache(fn, keyParts, { tags, revalidate })`; fetch options `next: { tags, revalidate }` and `cache: 'no-store'`.
- **Static export**: `output: 'export'` in `next.config.js`.
- **SEO files**: `metadata` object / `generateMetadata` fn; `robots.txt` (`User-agent: *` / `Allow: /`) or dynamic `robots.js`; `sitemap.js` → auto `sitemap.xml`.
- **Build output**: shows each route as "prerendered as static content" vs "server-rendered on demand using Node.js".

## Anti-patterns
- **Assuming dynamic data without checking**: routes/pages are static by default in production — `Date.now()`/DB reads freeze at build time unless made dynamic.
- **Disabling cache wholesale with `force-dynamic`**: kills all caching benefits; prefer per-function `unstable_cache` + targeted revalidation.
- **Forgetting `force-dynamic` on a GET Webhook**: a GET stays statically rendered and won't run; POST routes opt out automatically.

## Key Takeaways
1. Production Next.js is static-first — explicitly mark dynamic routes and verify behavior with `npm run build && npm start`.
2. Cache data-layer functions with `unstable_cache` and revalidate precisely via tags/paths from Server Actions.
3. Use Webhooks (or `next.tags`/`next.revalidate`) to refresh third-party data you can't change directly.
4. `cookies()` in the root layout makes the *whole* app dynamic — isolate static pages with route groups if you want them pre-rendered.
5. Get SEO almost for free with `metadata`/`generateMetadata`, `robots.txt`, slugs, and a generated `sitemap.js`.
6. `next/font` self-hosts Google Fonts with zero layout shift; `next/image` auto-optimizes images (set width/height, ship `sharp`).

## Connects To
- **Ch 17**: Caches and revalidates the RSC data layer and Server Actions built there.
- **Ch 8**: Reuses SEO fundamentals (robots.txt, sitemaps, metadata, slugs) now done the Next.js way.
- **Ch 19**: Static/standalone output and the `sharp` image dependency feed directly into Vercel and Docker deployment.
