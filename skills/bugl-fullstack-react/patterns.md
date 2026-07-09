# Patterns & Techniques — Modern Full-Stack React Projects

## Data-Service-Route Backend Layering
**When to use**: Any Express/Node backend service that exposes data (no server-rendered UI).
**How**: Route layer parses the request and calls a service → Service layer holds CRUD/business logic → Data layer accesses the DB (Mongoose models) + basic validation. Keep even trivial wrappers (`getPostById`) as single chokepoints for future access control or provider swaps.
**Trade-offs**: More files, but each layer is independently testable and swappable. (Ch 3)

## Property Whitelisting on Writes
**When to use**: Every create/update that receives client input.
**How**: Destructure only allowed fields into the model — `createPost({ title, author, contents, tags })`, never `new Post(req.body)`. Use `{ new: true }` on `findOneAndUpdate` to return the updated doc.
**Trade-offs**: Must update the whitelist when adding fields; prevents users setting protected fields (permissions, ownership). (Ch 3)

## Test-Right-After-Implement with In-Memory Mongo
**When to use**: Unit-testing service functions.
**How**: `mongodb-memory-server` (pin `binary.version` to the prod version, e.g. 6.0.4) via Jest `globalSetup`/`globalTeardown`/`setupFilesAfterEnv`. Seed `beforeEach` with raw Mongoose inserts (not the function under test) for independent tests. Write the test immediately after the service function.
**Trade-offs**: Slight setup cost; gives fast, deterministic, isolated tests. (Ch 3, 9)

## TanStack Query Server-State Loop
**When to use**: React reading/writing remote data.
**How**: `useQuery({ queryKey: ['posts', params], queryFn })` for reads (put all params in the key so changes refetch); `useMutation({ mutationFn, onSuccess: () => queryClient.invalidateQueries(['posts']) })` for writes. Reflect `isPending`/`isSuccess` in the UI. Debounce inputs before feeding them to the key.
**Trade-offs**: Replaces most manual state/caching; learn the staleness model. (Ch 4)

## Build Static Components First, Integrate Later
**When to use**: Translating a mock-up into React.
**How**: Draw boxes (one responsibility each) → build static components composed top-down → render lists with `.map()` + unique `key` on the topmost element → only then wire data. Prefer named exports.
**Trade-offs**: Front-loads structure; avoids premature data coupling. (Ch 4)

## Docker Layer-Cache Ordering + Multi-Stage
**When to use**: Containerizing any Node/React app.
**How**: `FROM` → `WORKDIR` → `COPY package*.json` → `RUN npm install` → `COPY . .` → `CMD`. For frontends, build in one stage and serve via `FROM nginx` final stage (`COPY --from=build`). Add `.dockerignore` (`node_modules`, `.env*`). Cross-build with `--platform linux/amd64`.
**Trade-offs**: Tiny final images, fast rebuilds; multi-stage adds Dockerfile complexity. (Ch 5, 19)

## CI Matrix + CD Secret Chaining
**When to use**: GitHub Actions for a full-stack app.
**How**: CI job runs lint+test across a `node-version` matrix on `ubuntu-latest` with `actions/setup-node` (`cache: 'npm'`). CD stores credentials as repo secrets, builds+pushes images, then chains backend deploy → inject backend URL → build+deploy frontend.
**Trade-offs**: Matrix multiplies runtime; catches version-specific breakage. (Ch 5)

## JWT Auth (Issue → Protect → Scope)
**When to use**: Stateless authentication in Express.
**How**: Hash passwords with `bcrypt.hash(pw, 10)`; on login `jwt.sign({ sub: user._id }, JWT_SECRET, { expiresIn: '24h' })` (identify by immutable `_id`). Protect routes with `express-jwt` `requireAuth` (`secret` as a function, `algorithms: ['HS256']`); read user from `req.auth.sub` and scope DB queries to it. Frontend stores the token in context (not localStorage), sends `Authorization: Bearer`.
**Trade-offs**: Simple but revocation needs a blacklist; for production keys/cookies/revocation use Auth0/Okta/Firebase. (Ch 6)

## SSR with Prefetch-and-Hydrate
**When to use**: Collapsing a client-fetch cascade / improving FCP/LCP/SEO without a framework.
**How**: Share `routes.jsx`; client `createBrowserRouter`, server `createStaticHandler`+`createStaticRouter`. Convert the Express request to a Fetch `Request`. In the route `loader`, prefetch every query by key into a fresh `QueryClient`, `return dehydrate(queryClient)`; wrap the component in `<HydrationBoundary>`. Two entry points: `renderToString` (server) + `hydrateRoot` (client).
**Trade-offs**: Loaders must duplicate component default args — fragile; a real framework (Next.js) removes this. (Ch 7)

## Crawler-Friendly SEO
**When to use**: Content sites that need to be found.
**How**: `robots.txt` (`Allow: /` + `Sitemap:` line); one slugged URL per item (`/posts/:id/:slug`); dynamic `<title>`/`description` via React Helmet (`HelmetProvider`); dynamic `/sitemap.xml` from the item list; Open Graph `article` tags for embeds.
**Trade-offs**: `robots.txt` controls crawling, not hiding (use `noindex`); Lighthouse SEO only checks basics. (Ch 8)

## End-to-End Testing with Playwright Fixtures
**When to use**: Testing real user flows across the running stack.
**How**: Build (not dev) the frontend + run an in-memory-Mongo backend via `concurrently`; set `baseURL` + a `webServer` block. Use the recorder for a draft, then add unique usernames (`'test'+Date.now()`), `page.waitForURL` after navigations, and explicit web-first assertions. Extract reusable setup into custom fixtures (`baseTest.extend`).
**Trade-offs**: Slower than unit tests; only intra-file order is guaranteed. (Ch 9)

## MongoDB Aggregation for Stats
**When to use**: Computing metrics over many documents.
**How**: Pipeline `$match` first (cheap filtering, avoid double counting), `$group` to aggregate, `$dateTrunc` to bucket by day, `$project`+`$cond`+`$min`/`$max`+`$subtract` to pair start/end events and derive durations. Prototype in the MongoDB Playground, port to service functions. Map results to `{x, y, label}` for Victory.
**Trade-offs**: Pipeline syntax is dense; pushes work to the DB (fast at scale). (Ch 10)

## GraphQL Backend (Schema + Composable Resolvers)
**When to use**: You own the backend and clients need flexible/nested data.
**How**: Apollo Server via `expressMiddleware`; one file per type, aggregate `typeDefs`/`resolvers`. Define nested resolvers once (`Post.author`, `User.posts`). Pass JWT via `optionalAuth` (`credentialsRequired: false`) into `context`; guard mutations by throwing `GraphQLError` with `extensions.code`.
**Trade-offs**: Worth it when you design the backend; less so as a layer over REST you don't control. (Ch 11)

## Apollo Client Fragments + refetchQueries
**When to use**: Consuming GraphQL in React.
**How**: Wrap in `ApolloProvider` with `InMemoryCache`; define `gql` docs, reuse field sets with fragments. Fetch nested data (author username) in one query. Authed mutations pass JWT via `context.headers`; refresh lists with `refetchQueries`. Alias hooks (`useGraphQLQuery`) to avoid clashing with TanStack. Note GraphQL returns `id`, not `_id`.
**Trade-offs**: Two cache systems if mixed with TanStack; ESM index-import workaround needed. (Ch 12)

## Socket.IO Event Backend (Attach + Rooms + Ack + Auth)
**When to use**: Real-time/frequently-changing data (chat, collaboration).
**How**: Attach to a `node:http` `createServer(app)` (never Express directly), export the server. Use rooms for fan-out (`io.to(room).emit`); acknowledgments (`emitWithAck`+callback) for request-response semantics. Authenticate in `io.use` reading `socket.handshake.auth.token`, verify JWT, attach `socket.user`; always call `next()`.
**Trade-offs**: Stateful connections; use rooms+`fetchSockets()` (not instance refs) for cluster safety. (Ch 13)

## Socket.IO React Context + useChat Hook
**When to use**: Consuming Socket.IO in React.
**How**: One Context holds `{ socket, status, error }`, exposed via `useSocket`; connect lazily only when the `AuthContext` token exists (`auth: { token }`). Drive UI from `status`. A `useChat` hook bundles the `chat.message` listener (always paired with `socket.off` cleanup) and `sendMessage`; intercept `/`-prefixed input as commands. Disconnect explicitly on logout.
**Trade-offs**: Listener cleanup is mandatory or messages duplicate. (Ch 14)

## Message Persistence + Replay with TTL
**When to use**: Chat/event history that should expire.
**How**: Mongoose schema with `sent: { type: Date, expires: 5*60, default: Date.now }`. On join, fetch room history and emit privately to the joiner (`replayed: true`); only `sendPublicMessage` persists (system/private don't). Refactor logic into named service functions (`joinRoom`, `sendPublicMessage`) so adding `/join`/`/switch` is trivial.
**Trade-offs**: TTL expiry lags up to ~1 min; explicit message-type discipline required. (Ch 15)

## RSC Data Access Layer + Server Actions
**When to use**: Full-stack Next.js without a separate REST backend.
**How**: Server components by default; add `'use client'` only for interactivity. Put DB access in `src/data/*` functions starting with `import 'server-only'`; use `.populate('author','username')` + `.lean()` to limit fields and return serializable objects. Writes use Server Actions (`'use server'`, `(prevState, formData)`), wired client-side via `useFormState`; store JWT in a `secure`, `httpOnly` cookie.
**Trade-offs**: Pick ONE data approach (HTTP API / data layer / direct) — don't mix; error pages must be client components. (Ch 17)

## Next.js Caching + Targeted Revalidation
**When to use**: Keeping a static-first Next.js app fast yet fresh.
**How**: Wrap data-layer functions in `unstable_cache(fn, keyParts, { tags })`; after a write, call `revalidateTag('posts')` / `revalidatePath()` from the Server Action. Make routes dynamic only when needed (`export const dynamic = 'force-dynamic'`, or use `cookies()`/`headers()`). Time-based: `fetch(url, { next: { revalidate: 10 } })`. Verify with `npm run build && npm start`.
**Trade-offs**: `force-dynamic` kills caching wholesale — prefer per-function caching + tags. (Ch 18)

## Next.js Standalone Docker Deploy
**When to use**: Portable self-hosted Next.js (vs Vercel one-liner).
**How**: `output: 'standalone'` in `next.config.mjs`; multi-stage Dockerfile (`base`→`build`→`final`) installing `sharp`, copying `.next/standalone` + `.next/static` + `public`, running `node server.js` as a non-root `nextjs` user. Pass env vars at BOTH build (`--build-arg`) and run (`-e`) because some routes build statically.
**Trade-offs**: Multi-instance needs a shared cache volume (automatic on Vercel). (Ch 19)
