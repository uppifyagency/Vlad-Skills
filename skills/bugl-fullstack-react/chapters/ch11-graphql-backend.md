# Chapter 11: Building a Backend with a GraphQL API

## Core Idea
Add a GraphQL API to the existing Express backend using Apollo Server, defining a typed schema (types, fields, resolvers) that lets clients selectively query deeply nested data and run mutations, with JWT auth passed through Express middleware as resolver context.

## Key Concepts
- **GraphQL**: A typed query language + server-side runtime where the client requests exactly the fields it needs and the response mirrors the query's shape.
- **Schema/type system**: The contract between client and server; queries and results are validated against defined types.
- **Resolver**: A function executed for each requested field; receives `(parent, args, context)`.
- **Query type**: The special entry-point type listing all queryable fields.
- **Mutation type**: Entry point for state-changing fields; mutation fields run in series (queries run in parallel).
- **Input type**: A type used to group field arguments (e.g. `PostsOptions { sortBy, sortOrder }`).
- **Apollo Server**: Production-ready GraphQL server integrable with Express via `expressMiddleware`.
- **Introspection**: Querying the schema itself (`__schema { types { name } }`); powers Apollo's docs/autocomplete.

## Techniques & Steps
- **Set up Apollo Server**: `npm install graphql@16.8.1 @apollo/server@4.10.0`. Create `new ApolloServer({ typeDefs, resolvers })`, then `apolloServer.start().then(() => app.use('/graphql', expressMiddleware(...)))` after other middleware, before routes.
- **Define schemas**: One file per type (`query.js`, `post.js`, `user.js`, `mutation.js`); aggregate `typeDefs`/`resolvers` arrays in `graphql/index.js`. Prefix template strings with `#graphql`.
- **Resolve nested relations**: `Post.author` resolver calls `getUserInfoById(post.author)`; `User.posts` calls `listPostsByAuthor(user.username)` — enabling deep nesting without extra client calls.
- **Add auth**: Create `optionalAuth` middleware (`credentialsRequired: false`), apply it to `/graphql`, and pass `context: async ({ req }) => ({ auth: req.auth })`.
- **Mutations**: In `createPost`, read `context.auth`; throw `GraphQLError` with `extensions.code: 'UNAUTHORIZED'` if missing, else `createPost(auth.sub, {...})`.

## Code Examples
```js
// query.js
export const querySchema = `#graphql
  type Query {
    test: String
    posts(options: PostsOptions): [Post!]!
    postsByAuthor(username: String!, options: PostsOptions): [Post!]!
    postById(id: ID!, options: PostsOptions): Post
  }
`
export const queryResolver = {
  Query: {
    posts: async (parent, { options }) => await listAllPosts(options),
    postById: async (parent, { id }) => await getPostById(id),
  },
}
```
- **What it demonstrates**: Schema with non-null modifiers `[Post!]!`, required args (`String!`), input-type args, and resolvers reading the args object.

```js
// mutation resolver with auth context
createPost: async (parent, { title, contents, tags }, { auth }) => {
  if (!auth) {
    throw new GraphQLError('You need to be authenticated to perform this action.', {
      extensions: { code: 'UNAUTHORIZED' },
    })
  }
  return await createPost(auth.sub, { title, contents, tags })
}
```
- **What it demonstrates**: Reading JWT auth from the third resolver arg (context) and guarding a mutation.

## Reference Tables / Commands & APIs
- VS Code: `GraphQL.vscode-graphql` extension
- Scalars: `Int` (32-bit signed), `Float` (double), `String` (UTF-8), `Boolean`, `ID` (string, non-human-readable)
- Type modifiers: `[T]` array, `T!` non-null, `[T!]` array of non-null, `[T!]!` non-null array of non-null
- Resolver signature: `(parent, args, context)`
- Auth: `optionalAuth = expressjwt({ secret, algorithms: ['HS256'], credentialsRequired: false })`
- Endpoint: Apollo sandbox at `http://localhost:3001/graphql`; pass `Authorization: Bearer <JWT>` header for authed mutations
- Advanced: `enum`, custom scalars, `fragment X on Type { ... }`, introspection `__schema`

## Anti-patterns
- **Returning the full user object**: Could expose `password`/internal fields — `getUserInfoById` returns only safe fields; GraphQL won't expose fields not on the type anyway.
- **Using `requireAuth` for GraphQL**: It rejects unauthenticated requests, but many queries are public — use `optionalAuth`.
- **`Int` for timestamps**: `createdAt`/`updatedAt` overflow 32-bit — use `Float`.

## Key Takeaways
1. The client picks fields; the response shape matches the query exactly.
2. Resolvers compose: define `Post.author` once and it works in queries and mutation results.
3. Mutations run serially to avoid race conditions; queries run in parallel.
4. GraphQL is worth it when you own/design the backend; less so as a layer over REST APIs you don't control.
5. Pass Express middleware results (JWT) into resolvers via the `context` function.

## Connects To
- **Ch 10**: ch11 copies ch10; GraphQL exposes the same nested blog data more flexibly than REST.
- **Ch 12**: The frontend consumes this schema with Apollo Client.
