# Glossary — Modern Full-Stack React Projects

**Acknowledgment** — A callback passed as the last argument of a Socket.IO emit, turning a fire-and-forget event into request-response; client side uses `emitWithAck` (Ch 13, 14).
**Aggregation pipeline** — An ordered array of stage objects (`$match`, `$group`, `$project`, `$sort`…) that MongoDB processes to summarize documents (Ch 10).
**Apollo Client** — Frontend GraphQL library with `InMemoryCache` and React hooks (`useQuery`/`useMutation`) (Ch 12).
**Apollo Server** — Production GraphQL server, integrated with Express via `expressMiddleware` (Ch 11).
**App Router** — Next.js routing driven by the `src/app/` folder tree; special files (`page/layout/loading/error/route`) define behavior (Ch 16).
**ARG vs ENV** — Dockerfile build-time variable (`ARG`, set via `--build-arg`) vs runtime variable (`ENV`) (Ch 5, 19).
**bcrypt** — One-way password hashing with salt rounds; `hash`/`compare`, never decrypt (Ch 6).
**Bearer auth** — Sending a token via `Authorization: Bearer <token>` header (Ch 6).
**Claims (JWT)** — Registered (`iss`, `exp`, `sub`…), public, or private fields in a JWT payload; readable, not secret (Ch 6).
**Client component** — A React component marked `'use client'`; can use hooks/state/effects/browser APIs (Ch 17).
**Core Web Vitals** — FCP, LCP, TBT, CLS — Google's load/interactivity/stability metrics (Ch 7).
**CORS** — Browser cross-origin policy; `cors()` middleware permits cross-port frontend→backend calls (Ch 3).
**CRUD** — Create, Read, Update, Delete database operations (Ch 2).
**Data access layer** — Dedicated server-only functions mediating DB access (vs querying inside components); recommended for RSC apps (Ch 17).
**Data-service-route pattern** — Backend layering: route (handle request) → service (business logic) → data (DB access) (Ch 3).
**Data cache** — Next.js persistent server-side cache of data across requests/deployments; revalidatable (Ch 18).
**dehydrate / HydrationBoundary** — React Query SSR: serialize prefetched cache on server, restore on client (Ch 7).
**Docker Compose** — `compose.yaml` defining/running multi-container apps together (Ch 5).
**Dockerfile** — Step-by-step image build instructions, beginning with `FROM` (Ch 5).
**Dynamic segment** — Next.js `[id]` folder exposing a route param via `params` (Ch 16).
**ESLint** — Static analyzer for correctness/best practices (distinct from formatting) (Ch 1).
**Event loop** — Node.js mechanism running async callbacks from the task queue once the call stack clears (Ch 2).
**Event-based architecture** — Persistent bidirectional connection where either side emits events (vs request-response polling) (Ch 13).
**Fixture (Playwright)** — Reusable, composable test context provided on demand (e.g. `page`, custom `auth`) (Ch 9).
**Fragment (GraphQL)** — Named reusable set of fields on a type, spread into queries (Ch 12).
**Full route cache** — Next.js persistent cache of pre-rendered route HTML + RSC payload (Ch 18).
**generateMetadata** — Exported async Next.js function returning dynamic `title`/`description` per page (Ch 18).
**gql** — Tagged template parsing GraphQL query/mutation documents (Ch 12).
**GraphQL** — Typed query language + runtime; client requests exactly the fields it needs (Ch 11).
**Husky** — Manages Git hooks (e.g. pre-commit) so checks run before committing (Ch 1).
**Hydration** — `hydrateRoot` attaches React to existing server-rendered DOM (Ch 7).
**Image layer caching** — Docker reuses unchanged layers; copy deps + install before source to maximize hits (Ch 5).
**InMemoryCache** — Apollo Client's normalized client-side cache (Ch 12).
**Input type (GraphQL)** — A type grouping field arguments, e.g. `PostsOptions` (Ch 11).
**Isomorphic rendering** — Render initial page on server, continue on client (Ch 7).
**Jest** — Test runner (`describe`/`test`/`expect`) for unit tests (Ch 3).
**JWT** — JSON Web Token: `header.payload.signature`, signed not encrypted (RFC 7519) (Ch 6).
**lint-staged** — Runs linters/formatters only on staged files during a Git hook (Ch 1).
**.lean()** — Mongoose option returning plain serializable objects (needed to cross the RSC network boundary) (Ch 17).
**libuv** — Library giving Node.js non-blocking I/O via a thread pool behind a single JS thread (Ch 2).
**Middleware (Express)** — Function running before/after a request; only routes defined after `app.use(mw)` get it (Ch 3).
**Middleware (Socket.IO)** — `io.use((socket, next) => …)`; must call `next()` or the connection hangs (Ch 13).
**Mongoose ODM** — Object Data Modeling layer over MongoDB adding schemas, validation, timestamps (Ch 3).
**mongodb-memory-server** — In-memory MongoDB for fast isolated tests (Ch 3, 9).
**Multi-stage build** — Dockerfile with a `build` stage and a smaller `final` stage discarding build tooling (Ch 5, 19).
**Mutation type** — GraphQL entry point for state-changing fields; mutations run serially (Ch 11).
**Network boundary** — Where `'use client'` marks data crossing server→client; only serializable data passes (Ch 17).
**next/font, next/image** — Self-hosted fonts (zero layout shift) and auto-optimized images (needs `sharp`) (Ch 18).
**Node.js** — V8 JavaScript runtime with OS modules for backend services (Ch 2).
**ObjectId** — MongoDB's 12-byte auto-generated `_id` (Ch 2).
**Open Graph (OG) tags** — Meta tags (`og:type`, `og:title`, `og:image`) controlling social embeds (Ch 8).
**Prettier** — Opinionated code formatter (style only); extend `prettier` last in ESLint (Ch 1).
**PropTypes** — Runtime prop validation in React (Ch 4).
**Query invalidation** — `queryClient.invalidateQueries(['posts'])` marking queries stale to refetch (Ch 4).
**queryKey** — Uniquely identifies a TanStack Query request for caching; include params (Ch 4).
**refetchQueries** — Apollo mutation option re-running listed queries after a mutation (Ch 12).
**Request memoization** — Next.js cache for repeated function calls within a single request (Ch 18).
**Resolver** — GraphQL function run per requested field; signature `(parent, args, context)` (Ch 11).
**REST API** — HTTP interface using GET/POST/PUT/PATCH/DELETE with status codes (Ch 3).
**Revalidation** — Marking Next.js cached data stale via `revalidatePath`/`revalidateTag`/time/Webhook (Ch 18).
**Room (Socket.IO)** — Server-controlled group of clients; `io.to(room).emit(...)` (Ch 13).
**robots.txt** — Per-user-agent `Allow`/`Disallow` rules; controls crawl traffic, not visibility (Ch 8).
**Route Handler** — Next.js API endpoint in `route.js` exporting HTTP-method functions (Ch 18).
**Router cache** — Next.js client-side cache of visited routes for instant navigation (Ch 18).
**RSC (React Server Component)** — Component running only on the server, excluded from the JS bundle, no hydration (Ch 17).
**Server Action** — `'use server'` function callable from the client (e.g. `<form action={fn}>`); works without JS (Ch 17).
**server-only** — Package guaranteeing a module never gets bundled to the client (Ch 17).
**Server state vs client state** — Remote, async, shared, stale-prone data needing caching/refetch vs local UI state (Ch 4).
**Slug** — Human-readable keywords in a URL path (`/posts/:id/:slug`) (Ch 8).
**Socket.IO** — Event library over WebSockets adding reconnect, rooms, acknowledgments, fallback polling (Ch 13).
**SSR (Server-Side Rendering)** — Rendering React to HTML on the server; content shows before JS hydrates (Ch 7).
**Standalone output** — Next.js `output: 'standalone'` emitting a self-contained run folder for Docker (Ch 19).
**Static rendering** — Next.js pre-rendering static routes to HTML/JSON at build time (Ch 18).
**TanStack Query** — Data-fetching library for server state (caching, dedupe, background refetch) (Ch 4).
**Trace viewer** — Playwright step-by-step visual replay of a test run (Ch 9).
**TTL / expires** — Mongoose `Date` field with `expires` auto-deleting documents after N seconds (Ch 15).
**unstable_cache** — Next.js wrapper caching a data-layer function with keyParts + `{ tags, revalidate }` (Ch 18).
**useFormState** — React-dom hook wiring a Server Action `[state, formAction]` (renamed `useActionState` in React 19) (Ch 17).
**Vercel** — Hosting platform from Next.js's makers; `vercel` (Preview) / `vercel --prod` (Production) (Ch 19).
**Victory** — React charting library (`VictoryChart`/`VictoryBar`/`VictoryLine`) (Ch 10).
**Vite** — Frontend tooling serving native ESM; fast dev server (Ch 1).
**Voronoi container** — Victory component positioning tooltips on continuous line charts (Ch 10).
**WebSocket** — Browser API for a single full-duplex connection (HTTP `Upgrade` → `101 Switching Protocols`) (Ch 13).
