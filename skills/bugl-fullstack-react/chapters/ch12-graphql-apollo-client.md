# Chapter 12: Interfacing with GraphQL on the Frontend Using Apollo Client

## Core Idea
Replace REST fetching in the React frontend with Apollo Client: wrap the app in `ApolloProvider`, define `gql` queries/mutations, use `useQuery`/`useMutation` hooks, leverage variables and fragments, and resolve nested data (author usernames) in a single request.

## Key Concepts
- **Apollo Client**: Frontend GraphQL library with built-in caching (`InMemoryCache`) and React hooks.
- **`ApolloProvider`**: Context provider wrapping the app to supply the client.
- **`gql`**: Tagged template for parsing GraphQL query/mutation documents.
- **`useQuery` / `useMutation`**: Apollo React hooks (here aliased `useGraphQLQuery` / `useGraphQLMutation` to avoid clashing with TanStack React Query).
- **Variables**: Typed parameters (`$options`, `$author`) filled at execution time.
- **Fragment**: A named reusable set of fields on a type (`fragment PostFields on Post { ... }`).
- **`refetchQueries`**: Mutation option telling Apollo which queries to re-run after a mutation.

## Techniques & Steps
- **Set up**: `npm install @apollo/client@3.9.5 graphql@16.8.1`. Add `VITE_GRAPHQL_URL`. Create the client and wrap App in `ApolloProvider`. Add `graphql.config.json` (`schema` URL + `documents` glob) for VS Code autocomplete; restart extension if needed.
- **ESM workaround**: Import directly from index files, e.g. `@apollo/client/react/index.js`, `@apollo/client/core/index.js`.
- **First query**: Put queries in `src/api/graphql/`; `const postsQuery = useGraphQLQuery(GET_POSTS)`; read `postsQuery.data?.posts ?? []`. Note GraphQL returns `id` (not `_id`) — update `Post` props/propTypes.
- **Single-query author resolution**: Add `author { username }` to the query; simplify `User` to render the username directly — eliminates per-author requests.
- **Variables**: Add `($options: PostsOptions)` to the query, pass `{ variables: { options: { sortBy, sortOrder } } }` to the hook.
- **Fragments**: Define `POST_FIELDS`, interpolate `${POST_FIELDS}` into queries, spread with `...PostFields`; reuse across `GET_POSTS` and `GET_POSTS_BY_AUTHOR`.
- **Mutations**: `const [signupUser, { loading }] = useGraphQLMutation(SIGNUP_USER, { variables, onCompleted, onError })`; call the returned function in `handleSubmit`.

## Code Examples
```jsx
const apolloClient = new ApolloClient({
  uri: import.meta.env.VITE_GRAPHQL_URL,
  cache: new InMemoryCache(),
})

export function App({ children }) {
  return (
    <ApolloProvider client={apolloClient}>
      <QueryClientProvider client={queryClient}>
        <AuthContextProvider>{children}</AuthContextProvider>
      </QueryClientProvider>
    </ApolloProvider>
  )
}
```
- **What it demonstrates**: Creating the client with `InMemoryCache` and providing it via `ApolloProvider`.

```js
export const POST_FIELDS = gql`
  fragment PostFields on Post {
    id title contents tags updatedAt createdAt
    author { username }
  }
`
export const GET_POSTS = gql`
  ${POST_FIELDS}
  query getPosts($options: PostsOptions) {
    posts(options: $options) { ...PostFields }
  }
`
```
- **What it demonstrates**: Defining a fragment and reusing it across queries via interpolation + spread syntax.

```js
const [createPost, { loading, data }] = useGraphQLMutation(CREATE_POST, {
  variables: { title, contents },
  context: { headers: { Authorization: `Bearer ${token}` } },
  refetchQueries: [GET_POSTS, GET_POSTS_BY_AUTHOR],
})
```
- **What it demonstrates**: Authed mutation passing JWT via `context.headers` and auto re-fetching the post list with `refetchQueries`.

## Reference Tables / Commands & APIs
- Install: `npm install @apollo/client@3.9.5 graphql@16.8.1`
- Imports: `ApolloClient`, `InMemoryCache`, `gql` from `@apollo/client/core/index.js`; `ApolloProvider`, `useQuery`, `useMutation` from `@apollo/client/react/index.js`
- Query hook: `useQuery(DOC, { variables })` → `{ data, loading, error }`
- Mutation hook: `useMutation(DOC, { variables, context, refetchQueries, onCompleted, onError })` → `[mutateFn, { loading, error, data }]`
- API differences from TanStack: array return (not object), `onCompleted` (not `onSuccess`)
- Config: `graphql.config.json` with `schema` + `documents`

## Anti-patterns
- **Assuming `_id` from GraphQL**: REST returns `_id`, GraphQL returns `id` — update props and links.
- **Naming clash**: Two `useQuery`/`useMutation` (TanStack + Apollo) — alias the Apollo ones.
- **Separate author requests**: Resolving each author username individually wastes requests — fetch nested in one query.

## Key Takeaways
1. Apollo's caching, hooks, and `gql` make GraphQL far more convenient than raw `fetch` to `/graphql`.
2. Nested resolvers let you fetch posts + author usernames in a single round trip.
3. Variables make queries dynamic for sorting/filtering; choose query by condition (`author ? GET_POSTS_BY_AUTHOR : GET_POSTS`).
4. Fragments DRY up shared field sets across multiple queries.
5. `refetchQueries` is the simple, declarative way to refresh lists after a mutation.

## Connects To
- **Ch 11**: Consumes the Apollo Server schema, types, and mutations built there.
- **Ch 13**: Next, the book departs from request/response toward event-based architecture (Express + Socket.IO).
