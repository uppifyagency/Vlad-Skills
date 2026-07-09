# Chapter 17: Introducing React Server Components

## Core Idea
React Server Components (RSCs) execute solely on the server and stream only their output to the client, letting you access the database/filesystem directly from React components; paired with Server Actions, this builds full-stack apps without writing a separate REST backend.

## Key Concepts
- **RSC**: A component that runs only on the server (build-time or per-request), excluded from the JS bundle, with output sent to the client — no hydration needed.
- **Client component**: A component marked `'use client'` so it can use hooks, state, effects, event listeners, or browser APIs; it runs on both server (SSR) and client.
- **Network boundary**: The `'use client'` directive marks where data crosses from server to client; everything passed must be serializable, and all modules imported into a client file become part of the client bundle.
- **Server Action**: A server-side function tagged `'use server'`, callable from the client (e.g. via `<form action={fn}>`); works even with JS disabled, and can be passed to client components as props (regular functions can't).
- **Data access layer**: A set of dedicated functions (not direct DB calls in components) that mediate DB access — the recommended pattern for RSC apps; isolates security concerns, improves reuse/testability.
- **`server-only` package**: Imported at top of DB/data modules to guarantee that code never gets bundled to the client.
- **Composition slotting**: Server components can be passed as props (children) into client components, but components *imported* inside a client component are forced to be client components.

## Techniques & Steps
- **Default-server, opt-in-client**: In Next.js every component is a server component by default. Add `'use client'` only when you need interactivity/hooks/browser APIs. Prefer server components; fall back to client when splitting is too complex.
- **Three data-handling approaches**: HTTP APIs (large orgs / separate teams), Data access layer (recommended for new RSC projects), Component-level direct DB access (prototyping only — never production). Pick one; don't mix.
- **Set up DB layer**: install `server-only`, `mongoose`; create `src/db/init.js` (`initDatabase()`), `src/db/models/{user,post}.js`, and `src/db/models/index.js` re-exporting all models (so `.populate()` resolves refs).
- **Data layer functions**: `src/data/posts.js`, `src/data/users.js` — each starts with `import 'server-only'`; use `.lean()` to return plain serializable objects so data can cross the network boundary.
- **Fetch in RSC**: make the page an `async function`, `await initDatabase()` then `await listAllPosts()`. Single post: `notFound()` throws `NEXT_NOT_FOUND`, caught by a `not-found.js` file.
- **Server Action via form**: client component uses `useFormState(action, initialState)` → `[state, formAction]`, pass `formAction` to `<form action={...}>`. Define the action with `'use server'`, read fields via `formData.get('name')`, return `{ error }` on failure or `redirect()` on success.
- **JWT in httpOnly cookie**: on login set `cookies().set({ name:'AUTH_TOKEN', secure:true, httpOnly:true, maxAge: 60*60*24 })`; read in layout to show user state; logout deletes the cookie.

## Code Examples
```js
// Data layer — returns a serializable object so it can cross to a client component
import 'server-only'
import { Post } from '@/db/models'

export async function listAllPosts() {
  return await Post.find({})
    .sort({ createdAt: 'descending' })
    .populate('author', 'username') // JOIN-like; only exposes username, hides hashed password
    .lean()
}
```
- **What it demonstrates**: A data-layer function that is server-only, limits exposed fields, and returns a plain object via `.lean()`.

```js
// Server Action triggered by a form submit
async function signupAction(prevState, formData) {
  'use server'
  try {
    await initDatabase()
    await createUser({
      username: formData.get('username'),
      password: formData.get('password'),
    })
  } catch (err) {
    return { error: err.message }
  }
  redirect('/login')
}
export default function SignupPage() {
  return <Signup signupAction={signupAction} />
}
```
- **What it demonstrates**: `'use server'` directive, `(prevState, formData)` signature, FormData API, returning an error vs redirecting.

```jsx
'use client'
import { useFormState } from 'react-dom'
export function Signup({ signupAction }) {
  const [state, formAction] = useFormState(signupAction, {})
  return (
    <form action={formAction}>
      <input type='submit' value='Sign Up' />
      {state.error ? <strong>Error signing up: {state.error}</strong> : null}
    </form>
  )
}
```
- **What it demonstrates**: Client-side wiring of a Server Action with `useFormState` and inline error display.

## Reference Tables / Commands & APIs
- `npm install server-only@0.0.1 mongoose@8.0.2 bcrypt@5.1.1 jsonwebtoken@9.0.2`
- `cp -R ch16 ch17` — start a chapter by copying the prior project.
- **Directives**: `'use client'` (top of file → client boundary); `'use server'` (top of function or top of file → Server Action). `server-only` package enforces server-only execution.
- **`useFormState(fn, initialState)`** → `[state, formAction]` (renamed `useActionState` in React 19, from `react-dom`).
- **Server Action signatures**: form-bound `(previousState, formData)`; or simple `(formData)` when you don't need the result on the client.
- **Next.js helpers**: `cookies()` (`.get/.set/.delete`), `redirect()` from `next/navigation`, `notFound()` from `next/navigation`.
- **Special files**: `not-found.js` (catches `NEXT_NOT_FOUND`), `error.js` (must be `'use client'` — uses ErrorBoundary/`componentDidCatch`, which are class components), app-level `app/not-found.js` for unmatched URLs.
- **Mongoose model guard**: `mongoose.models.post ?? mongoose.model('post', postSchema)` avoids `OverwriteModelError`.

## Anti-patterns
- **`'use client'` on everything**: works but forfeits all RSC benefits (smaller bundle, no hydration, streaming) — server-render whenever possible.
- **Component-level direct DB access in production**: scalability and security risks; use a data access layer.
- **Passing non-serializable data across the boundary**: only serializable data crosses to client components; use `.lean()` for Mongoose docs.

## Key Takeaways
1. Server components are the default in Next.js; reach for `'use client'` only for interactivity.
2. Use a dedicated data access layer guarded by `server-only` rather than querying the DB inside components.
3. Server Actions (`'use server'` + `<form action>`) replace REST endpoints for client→server writes and degrade gracefully without JS.
4. Restrict `.populate()` fields and use `.lean()` to avoid leaking sensitive data and to keep results serializable.
5. Store JWTs in `secure`, `httpOnly` cookies so sessions persist and can't be read by client JS.
6. Error pages must be client components; not-found handling uses dedicated `not-found.js` files.

## Connects To
- **Ch 7**: Hydration and SSR concepts that RSCs improve upon (no client hydration for server components).
- **Ch 16**: The static Next.js blog/app router this chapter makes dynamic and database-connected.
- **Ch 18**: Caching, revalidation of cached data layer functions, and SEO build directly on this RSC/Server Action foundation.
