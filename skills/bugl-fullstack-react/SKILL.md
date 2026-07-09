---
name: bugl-fullstack-react
description: "Knowledge base from \"Modern Full-Stack React Projects\" by Daniel Bugl (Packt, 3rd ed). Use when building/maintaining/deploying full-stack apps with React, Node.js, Express, MongoDB/Mongoose, TanStack Query, JWT auth, SSR, GraphQL/Apollo, Socket.IO, or Next.js (App Router, RSC, Server Actions), studying the book, or referencing its concepts."
allowed-tools:
  - Read
  - Grep
argument-hint: [topic, library, or chapter number e.g. ch11]
---

# Modern Full-Stack React Projects
**Author**: Daniel Bugl | **Pages**: ~505 | **Chapters**: 19 | **Generated**: 2026-06-14

A project-based MERN-to-Next.js book. It builds one blog/chat app repeatedly, each chapter copying the prior project (`cp -R chN chN+1`) and adding a layer: REST → auth → SSR → SEO → testing → GraphQL → real-time → Next.js. This skill captures the techniques, exact APIs, and decisions — not a recap.

## How to Use This Skill

- **Without arguments** — load the core patterns below.
- **With a topic** — ask about `TanStack Query`, `JWT`, `SSR`, `GraphQL`, `Socket.IO`, `RSC`, `Next.js caching`, `Docker`… I find and read the relevant chapter.
- **With a chapter** — ask for `ch11`; I load that file.
- **Browse** — see the Chapter Index; reference tables live in [cheatsheet.md](cheatsheet.md), terms in [glossary.md](glossary.md), reusable recipes in [patterns.md](patterns.md).

When a topic isn't fully covered below, I read the relevant chapter file before answering.

---

## Core Frameworks & Mental Models

**Iterative project layering.** Each chapter `cp -R`s the previous app and adds one capability. The mental model: a real full-stack app is built in layers (data → API → UI → auth → performance → SEO → tests → alternative protocols → framework), each independently shippable. Master one layer before adding the next.

**Pick the data-transport per workload** (the book's central decision):
- **REST + Express + TanStack Query** — simple, cacheable CRUD you own (Ch 3–4).
- **GraphQL + Apollo** — clients need flexible/nested field selection; you design the backend (Ch 11–12).
- **Socket.IO events** — frequently-changing/real-time data: chat, collaboration (Ch 13–15).
- **Next.js RSC + Server Actions** — full-stack with no separate API, server-first (Ch 16–18).

**Data-Service-Route backend layering.** Route (handle request, status codes) → Service (business logic) → Data (Mongoose models + validation). Keep even trivial wrappers as chokepoints for future access control. Whitelist write fields — never `new Post(req.body)`. Wrap DB calls in try/catch; version routes `/api/v1/`. (Ch 3)

**TanStack Query manages server state.** `useQuery({ queryKey: ['posts', params], queryFn })` — put every param in the key so it refetches. `useMutation({ mutationFn, onSuccess: () => invalidateQueries(['posts']) })`. Drive UI from `isPending`/`isSuccess`. Server state (remote, stale-prone, shared) ≠ client state — don't hand-roll caching. (Ch 4)

**Build static components first, integrate later.** One responsibility per component; compose top-down; render lists with `.map()` + a unique `key` on the topmost element; prefer named exports. Add data only after the UI structure settles. (Ch 4)

**JWT auth = issue → protect → scope.** `bcrypt.hash(pw, 10)`; `jwt.sign({ sub: user._id }, JWT_SECRET, {expiresIn:'24h'})` (identify by immutable `_id`). Protect with `express-jwt` (`algorithms:['HS256']`), read `req.auth.sub`, scope queries to it. Token lives in React context or an `httpOnly` cookie — never localStorage, never a query string. (Ch 6, 13, 17)

**SSR collapses the fetch cascade.** CSR stacks HTML→JS→fetch→fetch latency and hurts SEO. SSR = `renderToString` (server) + `hydrateRoot` (client) over a shared router. Prefetch all data by query key into a `QueryClient`, `dehydrate`, restore with `<HydrationBoundary>` — scales to nested data better than `initialData`. Benchmark production builds with throttling. When loaders get fragile, graduate to Next.js. (Ch 7)

**Docker: order for cache, multi-stage for size.** Copy `package*.json` + `npm install` before `COPY . .`. Build frontends in one stage, serve from `FROM nginx` final stage. `.dockerignore` `node_modules`/`.env*`. Cross-build `--platform linux/amd64`. CI = lint+test matrix over Node versions; CD chains backend deploy → inject URL → frontend deploy via repo secrets. (Ch 5)

**MongoDB aggregation pushes stats to the DB.** Pipeline: `$match` first (cheap, avoid double-count) → `$group`/`$dateTrunc`/`$project`+`$cond` → derive durations with `$min`/`$max`/`$subtract`. Prototype in the Playground, port verbatim. (Ch 10)

**Next.js: server-first, static-first.** Components are server components by default; add `'use client'` only for interactivity (data across the boundary must be serializable — `.lean()`). Writes use Server Actions (`'use server'` + `<form action>`), degrading gracefully without JS. Put DB access in a `server-only` data layer. Production is static by default — mark routes dynamic explicitly; cache data-layer functions with `unstable_cache` and refresh precisely via `revalidateTag`/`revalidatePath`. Verify with `npm run build && npm start`. (Ch 16–18)

**Real-time with Socket.IO.** Attach to a `node:http` server (never Express directly). Rooms for fan-out, acknowledgments (`emitWithAck`) for request-response semantics, `io.use` middleware for JWT auth. In React: one Context + `useSocket`, connect lazily on token, always pair `socket.on` with `socket.off` cleanup. Persist with a TTL (`expires`) schema and replay history privately to new joiners. (Ch 13–15)

---

## Chapter Index

| # | Title | Key Topics |
|---|-------|------------|
| [ch01](chapters/ch01-preparing-fullstack-dev.md) | Preparing for Full-Stack Development | Vite, ESLint/Prettier, Husky, lint-staged, commitlint |
| [ch02](chapters/ch02-nodejs-mongodb.md) | Getting to Know Node.js and MongoDB | event loop, `node:http`, Docker, MongoDB CRUD, `mongodb` driver |
| [ch03](chapters/ch03-backend-express-mongoose-jest.md) | Backend with Express, Mongoose ODM, Jest | data-service-route, schemas, Jest + mongodb-memory-server, REST API |
| [ch04](chapters/ch04-frontend-react-tanstack-query.md) | Frontend with React and TanStack Query | React principles, components, `useQuery`/`useMutation`, invalidation |
| [ch05](chapters/ch05-deploy-docker-cicd.md) | Deploying with Docker and CI/CD | Dockerfile, multi-stage, Compose, Docker Hub, Cloud Run, GitHub Actions |
| [ch06](chapters/ch06-auth-jwt.md) | Adding Authentication with JWT | JWT, bcrypt, express-jwt, React Router, auth context |
| [ch07](chapters/ch07-ssr-load-time.md) | Improving Load Time with SSR | Core Web Vitals, Vite SSR, renderToString/hydrateRoot, prefetch+hydrate |
| [ch08](chapters/ch08-seo.md) | Search Engine Optimization | robots.txt, slugs, React Helmet, sitemap, Open Graph |
| [ch09](chapters/ch09-e2e-playwright.md) | End-to-End Tests with Playwright | fixtures, `page`, recorder, webServer, CI |
| [ch10](chapters/ch10-aggregation-victory.md) | Aggregating & Visualizing with MongoDB + Victory | aggregation pipeline, event tracking, Victory charts |
| [ch11](chapters/ch11-graphql-backend.md) | Backend with a GraphQL API | Apollo Server, schema/types/resolvers, input types, auth context |
| [ch12](chapters/ch12-graphql-apollo-client.md) | GraphQL Frontend with Apollo Client | ApolloProvider, gql, variables, fragments, refetchQueries |
| [ch13](chapters/ch13-socketio-backend.md) | Event-Based Backend with Express + Socket.IO | WebSocket, rooms, acknowledgments, `io.use` JWT auth |
| [ch14](chapters/ch14-socketio-react-frontend.md) | Frontend to Consume & Send Events | Socket.IO Context, `useSocket`/`useChat`, listener cleanup, commands |
| [ch15](chapters/ch15-socketio-mongodb-persistence.md) | Persistence with MongoDB (Socket.IO) | TTL `expires`, replay, message types, room join/switch |
| [ch16](chapters/ch16-nextjs-getting-started.md) | Getting Started with Next.js | create-next-app, App Router, special files, `next/link`, metadata |
| [ch17](chapters/ch17-react-server-components.md) | Introducing React Server Components | RSC vs client, `'use client'`/`'use server'`, data layer, Server Actions, cookies |
| [ch18](chapters/ch18-nextjs-advanced.md) | Advanced Next.js & Optimizations | Route Handlers, 4 cache types, revalidation, SEO, next/font, next/image |
| [ch19](chapters/ch19-nextjs-deployment.md) | Deploying a Next.js App | Vercel CLI, `output:'standalone'`, multi-stage Docker |

## Topic Index

- **Apollo (Client/Server)** → ch11, ch12
- **App Router / special files** → ch16, ch18
- **Authentication / JWT** → ch06, ch13, ch17
- **bcrypt / password hashing** → ch06
- **Caching (Next.js) / revalidation** → ch18
- **CI/CD / GitHub Actions** → ch05
- **Core Web Vitals / Lighthouse** → ch07, ch08
- **Docker / Compose / standalone** → ch05, ch19
- **ESLint / Prettier / Husky / commitlint** → ch01, ch16
- **Express / middleware / REST** → ch03, ch06
- **GraphQL (schema, resolvers, fragments)** → ch11, ch12
- **MongoDB / CRUD / aggregation** → ch02, ch10
- **Mongoose (schema, model, TTL, populate)** → ch03, ch15, ch17
- **Next.js** → ch16, ch17, ch18, ch19
- **Node.js / event loop / `node:http`** → ch02, ch13
- **Playwright / E2E / fixtures** → ch09
- **React components / principles** → ch04, ch16
- **React Server Components / Server Actions** → ch17, ch18
- **React Router** → ch06, ch07
- **SEO / sitemap / Open Graph / slugs** → ch08, ch18
- **Server-Side Rendering / hydration** → ch07
- **Socket.IO / rooms / events / acks** → ch13, ch14, ch15
- **TanStack Query / server state** → ch04, ch07
- **Testing (Jest, in-memory Mongo)** → ch03, ch09
- **Vercel deployment** → ch19
- **Victory / charts** → ch10
- **Vite / tooling** → ch01, ch04

## Supporting Files

- [glossary.md](glossary.md) — all key terms with one-line definitions + chapter refs
- [patterns.md](patterns.md) — 19 reusable recipes (when/how/trade-offs)
- [cheatsheet.md](cheatsheet.md) — stack table, decision tables, security rules, key commands

---

## Scope & Limits

Covers the book's content (React 18 / Next.js 14 / Node 20 era, App Router). Library versions are pinned to the 3rd-edition stack — newer majors (e.g. React 19's `useActionState`, Next.js 15) may differ; verify against current docs for production. For hands-on work in a real codebase, combine with project tools. Code samples are distilled, not copy-paste-complete — the book's GitHub repo (`PacktPublishing/Modern-Full-Stack-React-Projects`) holds full sources.
