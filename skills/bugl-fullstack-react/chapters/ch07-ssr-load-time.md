# Chapter 7: Improving the Load Time Using Server-Side Rendering

## Core Idea
Diagnose the blog's slow load (cascading client-side requests) with Lighthouse/DevTools, then implement server-side rendering with Vite + Express + React Router and prefetch all data via React Query so the full page (posts + author names) arrives in a single request.

## Key Concepts
- **Core Web Vitals**: FCP (<1.8s, first paint), LCP (<2.5s, largest element), TBT (<200ms, interactivity), CLS (visual stability/layout shift).
- **Cascading requests**: HTML → JS bundle → render+fetch posts → fetch each author = sequential latency stacking (≈9s on Slow 3G in the demo).
- **CSR vs SSR**: CSR ships minimal HTML + JS bundle that renders on the client; SSR renders React to HTML on the server so content shows immediately and JS hydrates later.
- **Isomorphic rendering**: Render initial page on server, continue on client — best of both.
- **Hydration**: `hydrateRoot` attaches React to existing server-rendered DOM instead of recreating it.
- **Vite SSR primitives**: `middlewareMode` (Vite as Express middleware), `appType: 'custom'`, `ssrLoadModule` (transforms ESM for Node + hot-reload), `transformIndexHtml`, `ssrFixStacktrace`.
- **React Query SSR strategies**: *initialData* (pass prefetched data into `useQuery`) vs *hydration* (prefetch by query key, `dehydrate`, then `HydrationBoundary`) — hydration scales to deeply nested fetches.

## Techniques & Steps
- **Benchmark**: `npm run build` then `serve dist/` (production-like) and run Lighthouse in an incognito tab; use Network tab + Slow 3G throttling to expose the cascade.
- **Set up SSR server (`server.js`)**: Create `createDevServer()` — Express app, dynamic-import Vite in middleware mode, catch-all route reads `index.html`, `transformIndexHtml`, `ssrLoadModule('/src/entry-server.jsx')`, calls `render(req)`, replaces `<!--ssr-outlet-->` placeholder, returns 200 HTML.
- **Two entry points**: `src/entry-server.jsx` uses `ReactDOMServer.renderToString`; `src/entry-client.jsx` (renamed from `main.jsx`) uses `ReactDOM.hydrateRoot`.
- **Wire scripts/HTML**: `index.html` `<div id="root"><!--ssr-outlet--></div>` + `<script src="/src/entry-client.jsx">`; `"dev": "node server"`; `build` runs `build:client` (`--outDir dist/client`) and `build:server` (`--ssr src/entry-server.jsx`).
- **Router for SSR**: Move route defs to `src/routes.jsx`; client uses `createBrowserRouter`, server uses `createStaticHandler` + `createStaticRouter` + `StaticRouterProvider`. Refactor `App` to accept `children`.
- **Express→Fetch**: `createFetchRequest(req)` builds a `Request` (origin+URL, `AbortController` on `req.on('close')`, mapped headers, body for non-GET/HEAD) so React Router's static handler can `query()` it.
- **Data prefetch (hydration)**: In the route `loader`, make a `new QueryClient()`, `prefetchQuery` posts with the same query key the component uses, derive unique author IDs and prefetch each, then `return dehydrate(queryClient)`; in `Component()` wrap `<Blog />` with `<HydrationBoundary state={dehydratedState}>`.
- **Production server**: `createProdServer()` uses `compression` + `serve-static` on `dist/client`, statically imports `dist/server/entry-server.js`; choose dev/prod by `NODE_ENV` (`cross-env NODE_ENV=production node server`).

## Code Examples
```js
// src/entry-server.jsx
const handler = createStaticHandler(routes)
export async function render(req) {
  const fetchRequest = createFetchRequest(req)
  const context = await handler.query(fetchRequest)
  const router = createStaticRouter(handler.dataRoutes, context)
  return ReactDOMServer.renderToString(
    <App><StaticRouterProvider router={router} context={context} /></App>,
  )
}
```
- **What it demonstrates**: Server-side rendering through React Router's static handler driven by a converted Fetch request.

```js
// route loader (hydration approach)
loader: async () => {
  const queryClient = new QueryClient()
  const posts = await getPosts({ author: '', sortBy: 'createdAt', sortOrder: 'descending' })
  await queryClient.prefetchQuery({ queryKey: ['posts', {author, sortBy, sortOrder}], queryFn: () => posts })
  for (const userId of uniqueAuthors)
    await queryClient.prefetchQuery({ queryKey: ['users', userId], queryFn: () => getUserInfo(userId) })
  return dehydrate(queryClient)
}
```
- **What it demonstrates**: Prefetching nested data by query key so hydrated `useQuery` hooks render fully on the server.

## Reference Tables / Commands & APIs
| Package | Version | Role |
|---|---|---|
| `express` | 4.18.2 | SSR web server |
| `dotenv` | 16.3.1 | Env vars |
| `compression` | 1.7.4 | Gzip in prod |
| `cross-env` | 7.0.3 | Cross-platform `NODE_ENV` |
| `serve` (global) | — | Static benchmark server |
- **React APIs**: `ReactDOMServer.renderToString`, `ReactDOM.hydrateRoot`, React Router `createStaticHandler`/`createStaticRouter`/`StaticRouterProvider`/`useLoaderData`, React Query `QueryClient`/`prefetchQuery`/`dehydrate`/`HydrationBoundary`/`initialData`.
- **Scripts**: `"build:client": "vite build --outDir dist/client"`, `"build:server": "vite build --outDir dist/server --ssr src/entry-server.jsx"`.

## Anti-patterns
- **Pure CSR for content sites**: Cascading fetches stack latency and hurt FCP/LCP and SEO.
- **Effect-based fetching on the server**: `useQuery`'s internal effect hooks don't run during SSR — prefetch + hydrate instead.
- **Duplicating loader default args**: Loader must repeat the component's default query args; fragile — a real framework (Next.js/Remix) avoids this.

## Key Takeaways
1. Benchmark production builds (not dev) and throttle the network to reveal real bottlenecks.
2. SSR collapses the HTML→JS→fetch cascade into one request and improves SEO.
3. Keep route definitions shared; swap `BrowserRouter` (client) for `StaticRouter` (server).
4. Convert Express requests to Fetch `Request`s for React Router's static handler.
5. The hydration approach (prefetch by key + `dehydrate`/`HydrationBoundary`) scales to nested data better than `initialData`; SSR here improved performance >40%.
6. For redirects, status codes, SSG caching, and code splitting, graduate to Next.js or Remix.

## Connects To
- **Ch 6**: SSR fixes the author-username cascade introduced by JWT user resolution.
- **Ch 8**: Server-rendered HTML lets crawlers read content without running JS — direct SEO win.
- **Ch 16**: Next.js provides this SSR stack out of the box.
