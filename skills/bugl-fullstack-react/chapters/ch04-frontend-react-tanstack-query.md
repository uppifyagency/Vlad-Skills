# Chapter 4: Integrating a Frontend Using React and TanStack Query

## Core Idea
Complete the first full-stack app: merge the Vite React frontend with the Express backend, build fine-grained static React components from a mock-up, then wire them to the REST API with TanStack Query—using `useQuery` for fetching, `useMutation` for writes, and query invalidation to keep server state fresh.

## Key Concepts
- **Three principles of React**: Declarative (say *what*, not *how*), Component-based (encapsulated state + view, composable), Learn once write anywhere (stack-agnostic).
- **Single-responsibility principle**: Each component owns exactly one task/UI element; extract a component when you'd copy-paste.
- **PropTypes**: Runtime validation of props (`PropTypes.string.isRequired`, `PropTypes.shape()`, `PropTypes.arrayOf()`); TypeScript is the type-safe alternative.
- **TanStack Query (formerly React Query)**: Data-fetching library specialized for *server state*—caching, deduplication, background refetch, staleness handling.
- **Server state vs client state**: Server state is remote, async, shared-ownership, and goes stale—needing caching/refetch that client-state libraries don't provide.
- **queryKey**: Uniquely identifies a request for caching; include query params so changes trigger refetch.
- **useQuery / useMutation**: Queries read (idempotent); mutations create/update/delete via `.mutate()`.
- **Query invalidation**: `queryClient.invalidateQueries(['posts'])` marks matching queries stale to force a refetch after a mutation.

## Techniques & Steps
- **Merge projects**: `cp -R ch1 ch4` (frontend) → `cp -R ch3 ch4/backend` → `rm -rf ch4/backend/.git` → remove backend's Husky/lint-staged/commitlint (kept at root) → delete `backend/.husky`, `backend/.vscode` → `npm install` in both root and `backend/` → `npm run dev` (frontend at `:5173`).
- **Folder structure**: `src/api/` (backend integration) and `src/components/` (UI). Start simple; nest only when needed.
- **Build static components from mock-up**: draw boxes (one responsibility each) → `Post`, `CreatePost`, `PostFilter`, `PostSorting`, group `Post`s into `PostList`, compose all in `App`. Build the static UI first, integrate later.
- **List rendering**: `.map()` (declarative, preferred over for-loops) with a unique `key` on the topmost mapped element (move `key` to `Fragment` if wrapping with `<hr/>`); pass props via spread `<Post {...post} />`.
- **Set up TanStack Query**: `npm install @tanstack/react-query@5.12.2` → rename `App.jsx`→`Blog.jsx` (rename function too) → new `App.jsx` creates `const queryClient = new QueryClient()` and wraps `<Blog/>` in `<QueryClientProvider client={queryClient}>`.
- **Fetch posts**: `.env` with `VITE_BACKEND_URL` (Vite requires `VITE_` prefix) → `src/api/posts.js` `getPosts` builds `?` + `new URLSearchParams(queryParams)`, parses `res.json()` → in `Blog`, `useQuery({ queryKey:['posts'], queryFn })`, `const posts = postsQuery.data ?? []`.
- **Filters/sorting**: `useState` for `author`/`sortBy`/`sortOrder` → put them in `queryKey` so refetch triggers → make `PostFilter`/`PostSorting` controlled (`value`/`onChange` props).
- **Create posts (mutation)**: `createPost` POST in api → `useMutation({ mutationFn })` in `CreatePost` → `handleSubmit` calls `e.preventDefault()` then `.mutate()` → use `isPending`/`isSuccess` for button label/disabled state → `onSuccess: () => queryClient.invalidateQueries(['posts'])` to refresh the list.

## Code Examples
```jsx
// src/App.jsx — provide the query client via context
const queryClient = new QueryClient()
export function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <Blog />
    </QueryClientProvider>
  )
}
```
- **What it demonstrates**: One-time setup; `App` hosts providers, `Blog` holds app logic.

```jsx
// src/Blog.jsx — query params in queryKey drive refetching
const [author, setAuthor] = useState('')
const [sortBy, setSortBy] = useState('createdAt')
const [sortOrder, setSortOrder] = useState('descending')
const postsQuery = useQuery({
  queryKey: ['posts', { author, sortBy, sortOrder }],
  queryFn: () => getPosts({ author, sortBy, sortOrder }),
})
const posts = postsQuery.data ?? []
```
- **What it demonstrates**: Including params in `queryKey` means TanStack Query refetches on change (or serves cache).

```jsx
// src/components/CreatePost.jsx — mutation + invalidation
const queryClient = useQueryClient()
const createPostMutation = useMutation({
  mutationFn: () => createPost({ title, author, contents }),
  onSuccess: () => queryClient.invalidateQueries(['posts']),
})
const handleSubmit = (e) => { e.preventDefault(); createPostMutation.mutate() }
// <input type='submit' value={createPostMutation.isPending ? 'Creating...' : 'Create'}
//   disabled={!title || createPostMutation.isPending} />
```
- **What it demonstrates**: Mutate on submit, reflect `isPending`/`isSuccess` in UI, invalidate `['posts']` to auto-refresh the list.

## Reference Tables / Commands & APIs
| Item | Value |
|---|---|
| TanStack Query | `npm install @tanstack/react-query@5.12.2` |
| Env var (frontend) | `VITE_BACKEND_URL="http://localhost:3001/api/v1"`, read via `import.meta.env.VITE_BACKEND_URL` |
| Frontend port | Vite `http://localhost:5173/` |
| Query params | `new URLSearchParams(queryParams)` (auto-escapes) |
| Hooks | `useQuery`, `useMutation`, `useQueryClient`, `useState`, `useMemo`-free |
| Mutation/query states | `isIdle`, `isPending`, `isSuccess`, `isError` |
| Run both | `npm run dev` (frontend) + `cd backend && npm start` (or `npm run dev`) |

## Anti-patterns
- **Non-unique or static query keys**: Requests won't trigger/refetch properly; include all params and keep keys unique.
- **Imperative for-loops to render lists**: Not recommended in React; use declarative `.map()`.
- **Missing/incorrect `key` placement**: `key` must be on the topmost element returned by `map` (move to `Fragment` when wrapping).
- **Default exports for components**: Author prefers named exports—easier to re-group/re-export and avoids silent name drift.
- **Firing a request on every keystroke**: Debounce (e.g., `useDebounce`) and pass only the debounced value to the query param.

## Key Takeaways
1. Build static, fine-grained components first; add data integration after the UI structure settles.
2. TanStack Query manages server state out of the box (cache, dedupe, background refresh)—often enough without a separate state library.
3. Put query parameters inside the `queryKey` so the cache keys on them and refetches happen automatically.
4. Mutations (`useMutation.mutate()`) handle writes; pair `onSuccess` with `queryClient.invalidateQueries` to refresh dependent lists.
5. Expose UI feedback through `isPending`/`isSuccess`/`isError` (disable buttons, show "Creating…").
6. Frontend env vars must be prefixed `VITE_` and accessed via `import.meta.env`.
7. Keep providers (`QueryClientProvider`) in `App`, app logic in a child (`Blog`).

## Connects To
- **Ch 1**: Reuses the ch1 Vite/React boilerplate and the shared Husky/lint setup (deduplicated to the root).
- **Ch 3**: Consumes the `/api/v1/posts` Express REST API; CORS (enabled in ch3) permits the `:5173`→`:3001` cross-port calls.
- **Ch 5**: This complete full-stack app is next packaged with Docker and deployed via a CI/CD pipeline.
