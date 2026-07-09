# Chapter 16: Getting Started with Next.js

## Core Idea
Next.js is an enterprise-ready, batteries-included React framework; this chapter scaffolds a project with `create-next-app`, explains the file-system-based App Router (folders = routes, special files = `page/layout/loading/error`), and re-creates a static blog with pages, reusable components, and `next/link` navigation.

## Key Concepts
- **Next.js**: React framework bundling file-based routing, nested layouts, route handlers (API), SSR, React Server Components, Server Actions, caching, i18n, image/font/script optimization, and Vercel deploy.
- **App Router**: Routing driven by the `src/app/` folder tree; root `/` = `src/app/`, a route needs a `page.js` to render.
- **Special files**: `page.js` (route UI), `layout.js` (wraps children, enables nested layouts), `loading.js` (React Suspense fallback), `error.js` (error boundary), `route.js` (turns folder into an API route instead of a page).
- **Dynamic segment**: A folder named `[id]` exposes the param via the page's `params` prop (`params.id`).
- **`metadata` export**: Special exported object that produces `<title>`, `<meta name="description">`, etc.
- **Import alias `@`**: Maps to `src/`, enabling absolute imports like `@/components/Login`.

## Techniques & Steps
- **Scaffold**: `npx create-next-app@14.1.0` → answers: TypeScript No, ESLint Yes, Tailwind No, `src/` Yes, App Router Yes, custom alias No.
- **Add Prettier (not set up by create-next-app)**: install `prettier@2.8.4` + `eslint-config-prettier@8.6.0`, add `.prettierrc.json`, extend `.eslintrc.json` with `"prettier"`, set VS Code default formatter + format-on-save.
- **Define routes by folders**: create `src/app/{login,signup,create}/page.js` and `src/app/posts/[id]/page.js`; default export = the rendered component.
- **Root layout**: `src/app/layout.js` exports `metadata` and default `RootLayout({ children })` returning `<html><body><main>{children}</main></body></html>`.
- **Components folder**: reusable components in `src/components/` (Login, Signup, CreatePost, Post, PostList, FullPost, Navigation); pages/layouts stay in `src/app/`.
- **Navigation**: use `Link` from `next/link` with `href`; render `<Navigation />` inside the root layout so it appears on every page.

## Code Examples
```js
export const metadata = {
  title: 'Full-Stack Next.js Blog',
  description: 'A blog about React and Next.js',
}
export default function RootLayout({ children }) {
  return (
    <html lang="en"><body><main>{children}</main></body></html>
  )
}
```
- **What it demonstrates**: Root layout with the special `metadata` export and required default-exported component.

```js
export default function ViewPostPage({ params }) {
  return <strong>ViewPost {params.id}</strong>
}
```
- **What it demonstrates**: Reading a dynamic route param from the `[id]` folder via `params`.

```jsx
import Link from 'next/link'
export function Navigation({ username }) {
  return (
    <>
      <Link href='/'>Home</Link>
      {username ? <UserBar username={username} /> : <LoginSignupLinks />}
    </>
  )
}
```
- **What it demonstrates**: Client-side navigation with `next/link` and conditional logged-in UI.

## Reference Tables / Commands & APIs
| Item | Value |
|---|---|
| Scaffold | `npx create-next-app@14.1.0` |
| Dev server | `npm run dev` (http://localhost:3000) |
| Route file | `src/app/<path>/page.js` |
| Layout file | `src/app/<path>/layout.js` |
| Dynamic segment | `src/app/posts/[id]/page.js` → `params.id` |
| API route | `route.js` (covered in Ch 18) |
| Loading / Error | `loading.js` (Suspense) / `error.js` |
| Link | `import Link from 'next/link'`; `<Link href="...">` |
| Import alias | `@/...` → `src/...` |

## Anti-patterns
- **Folder without `page.js`**: visiting it yields 404 (e.g. a `dashboard/` with only `layout.js`).
- **Controlled inputs for Server-Action forms**: unnecessary — use uncontrolled inputs but always set the `name` attribute (that identifies the field on submit).
- **Relative import chains (`../../components/...`)**: prefer the `@` alias for maintainability in large projects.

## Key Takeaways
1. In the App Router, folder structure IS the routing — `page.js` makes a route renderable, `layout.js` wraps it.
2. Default export of any App Router file must be the component to render.
3. Dynamic routes use `[param]` folders, surfaced through the `params` prop.
4. Export `metadata` for SEO tags; `next/link` handles client-side navigation.
5. Keep reusable components in `src/components/` and use the `@` alias for absolute imports.
6. create-next-app omits Prettier — add it manually and extend ESLint with `prettier`.

## Connects To
- **Ch 6/3**: Re-creates the same blog (Login/Signup/CreatePost/Post/PostList) previously built with Vite + React Router.
- **Ch 17**: Uncontrolled forms here are intentional groundwork for React Server Components and Server Actions.
- **Ch 18**: `route.js` API routes, caching, metadata, and image/font optimization expanded later.
