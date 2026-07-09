# Cheatsheet — Modern Full-Stack React Projects

## The Stack (MERN → event-based → Next.js)
| Layer | Library (pinned ver) |
|---|---|
| Frontend tooling | Vite, React 18, `@tanstack/react-query@5.12.2` |
| Routing (Vite) | `react-router-dom@6.21.0` |
| Backend | `express@4.18.2`, `mongoose@8.0.2`, `dotenv@16.3.1`, `nodemon` |
| Database | MongoDB 6.0.4 (Docker / Atlas) |
| Tests | `jest@29.7.0` + `mongodb-memory-server@9.1.1`; Playwright (E2E) |
| Auth | `bcrypt@5.1.1`, `jsonwebtoken@9.0.2`, `express-jwt@8.4.1` |
| GraphQL | `@apollo/server@4.10.0` / `@apollo/client@3.9.5`, `graphql@16.8.1` |
| Real-time | `socket.io@4.7.2` / `socket.io-client@4.7.2` |
| Charts | `victory@36.9.1` |
| Framework | `next@14.1.0` (App Router), `server-only` |
| Deploy | Docker, Docker Hub, Cloud Run, `vercel@33.5.3` |

## Choose Your Data Approach
| Need | Use | Chapter |
|---|---|---|
| Simple CRUD, cacheable, you own backend | REST + Express + TanStack Query | 3–4 |
| Flexible/nested queries, client picks fields | GraphQL + Apollo | 11–12 |
| Real-time, frequently-changing (chat/collab) | Socket.IO events | 13–15 |
| Full-stack, no separate API, server-first | Next.js RSC + Server Actions | 16–18 |

## REST Status Codes (Express)
GET 200 · POST 201 · PATCH 200/204 · DELETE 204 (404 if `deletedCount===0`) · bad query 400 · server error 500.
Prefix routes `/api/v1/` so future versions run in parallel.

## ESLint vs Prettier
ESLint = correctness/best practices. Prettier = formatting only. Extend `prettier` LAST in ESLint `extends`. Save settings to Workspace `.vscode/settings.json` for the team. Husky + lint-staged + commitlint make passing checks non-bypassable.

## SSR Rendering Decision
- **CSR** ships JS bundle that renders client-side → cascading fetches, weak SEO.
- **SSR** (`renderToString` + `hydrateRoot`) → content immediately, then hydrate.
- **Prefetch+hydrate** (`prefetchQuery`→`dehydrate`→`HydrationBoundary`) scales to nested data better than `initialData`.
- For redirects/SSG/code-splitting → graduate to Next.js.

## Next.js App Router Special Files
| File | Role |
|---|---|
| `page.js` | Route UI (required to render) |
| `layout.js` | Wraps children; nested layouts |
| `loading.js` / `error.js` | Suspense fallback / error boundary (`error.js` is `'use client'`) |
| `route.js` | API route (instead of page) |
| `[id]/` | Dynamic segment → `params.id` |
| `not-found.js` / `sitemap.js` / `robots.txt` | 404 / sitemap / crawl rules |

## Next.js: Server vs Client Components
Default = server. Add `'use client'` ONLY for hooks/state/effects/events/browser APIs. Data crossing the boundary must be serializable (`.lean()`). `'use server'` = Server Action. Guard DB modules with `import 'server-only'`.

## Next.js Caching (production is static-first)
| Cache | Scope | Revalidate with |
|---|---|---|
| Request memoization | one request | (automatic) |
| Data cache | across requests | `revalidateTag`, `revalidate`, `unstable_cache` |
| Full route cache | route HTML+RSC | invalidated with its data cache |
| Router cache | client session | time/navigation |
Make dynamic: `export const dynamic='force-dynamic'`, `cookies()`, `headers()`, `cache:'no-store'`. Verify with `npm run build && npm start`.

## Security Quick Rules
- Hash passwords (bcrypt) — never plaintext.
- JWT in React context or `httpOnly`+`Secure`+`SameSite=Strict` cookie — never localStorage; never in query string.
- Identify users by immutable `_id`, not username.
- Whitelist write fields; `.populate('author','username')` to hide password.
- Socket.IO/CORS `origin: '*'` is dev-only — set the deployed frontend URL.
- `.dockerignore` `node_modules` + `.env*`; never commit `.env` (ship `.env.template`).

## Key Commands
```
npm create vite@5.0.0 .            # scaffold Vite React
docker run -d --name dbserver -p 27017:27017 --restart unless-stopped mongo:6.0.4
docker build --platform linux/amd64 -t app .    # cross-build for cloud
npx playwright test                # run E2E (3 browsers)
npx create-next-app@14.1.0         # scaffold Next.js
npm run build && npm start         # Next.js production (caching ON)
vercel  /  vercel --prod           # Preview / Production deploy
```
`host.docker.internal` reaches the host's MongoDB from a container.
