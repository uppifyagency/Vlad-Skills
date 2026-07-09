# Chapter 3: Implementing a Backend Using Express, Mongoose ODM, and Jest

## Core Idea
Build a production-shaped blog backend by layering concerns (data-service-route), modeling documents with Mongoose, writing service functions with Jest unit tests (against an in-memory MongoDB), and exposing them as a versioned REST API with Express.

## Key Concepts
- **Data-service-route pattern**: An MVC variant for backend services that don't render UI. Route layer (handle request, call services) → Service layer (CRUD business logic) → Data layer (DB access + basic validation).
- **Mongoose ODM**: Object Data Modeling library over MongoDB; reduces boilerplate, adds schemas, validation, type casting, and automatic timestamps.
- **Schema / Model**: `Schema` defines structure/types; `mongoose.model('post', schema)` produces a `Post` model. Singular name → pluralized collection (`posts`).
- **Jest**: Test runner for defining/executing unit tests (`describe`, `test`, `expect`, matchers).
- **mongodb-memory-server**: Spins up a fresh in-memory MongoDB so tests run on a clean, isolated DB instance.
- **REST API**: HTTP interface; methods GET (read, idempotent, 200), POST (create, 201), PUT (replace), PATCH (partial update, 200/204), DELETE (200/204).
- **Express middleware**: Runs before/after requests; only routes defined *after* `app.use(mw)` get it—order matters.
- **dotenv / nodemon**: Load env vars from `.env`; auto-restart server on file changes.
- **CORS**: Browser safety feature; `cors()` middleware allows requests from other origins (e.g., frontend on a different port).

## Techniques & Steps
- **Convert ch2 to a backend**: `cp -R ch2 ch3` → ESLint env `browser`→`node`/`es6`, remove react/jsx-a11y → delete `index.html`, `vite.config.js`, `public/`, `src/` → `npm uninstall react react-dom` and vite/react dev deps → create `src/db/`, `src/services/`, `src/routes/`.
- **Init Mongoose**: `npm install mongoose@8.0.2`; in `src/db/init.js`, `initDatabase()` reads `DATABASE_URL`, listens to `connection.on('open')`, returns `mongoose.connect(url)`.
- **Define model with timestamps**: pass `{ timestamps: true }` as 2nd `Schema` arg → auto `createdAt`/`updatedAt`.
- **Set up Jest + memory server**: install `jest@29.7.0 mongodb-memory-server@9.1.1`; create `globalSetup.js` (create `MongoMemoryServer` with binary `6.0.4`, store URI in `process.env.DATABASE_URL`), `globalTeardown.js` (`.stop()`), `setupFileAfterEnv.js` (`beforeAll(initDatabase)`, `afterAll(mongoose.disconnect)`); `jest.config.json` wires them; test script: `NODE_OPTIONS=--experimental-vm-modules jest`.
- **Write services + tests in tandem**: service functions in `src/services/posts.js`; tests in `src/__tests__/posts.test.js`; use `beforeEach` to reset DB to sample posts via Mongoose directly (not via `createPost`) for independent tests.
- **Set up Express**: `npm install express@4.18.2`; `src/app.js` creates/exports `app`; `src/index.js` calls `initDatabase()` then `app.listen(PORT)`; add `dotenv` (`dotenv.config()` first), `nodemon.json` watching `./src`, `.env`, `package-lock.json`.
- **Mount routes / parse JSON / CORS**: `app.use(cors())` and `app.use(bodyParser.json())` after init (before routes); `postsRoutes(app)` defines all `/api/v1/posts` routes using `req.query`, `req.params.id`, `req.body`.

## Code Examples
```js
// src/services/posts.js — whitelist allowed properties for security
export async function createPost({ title, author, contents, tags }) {
  const post = new Post({ title, author, contents, tags })
  return await post.save()
}
async function listPosts(query = {}, { sortBy = 'createdAt', sortOrder = 'descending' } = {}) {
  return await Post.find(query).sort({ [sortBy]: sortOrder })
}
export async function updatePost(postId, { title, author, contents, tags }) {
  return await Post.findOneAndUpdate(
    { _id: postId }, { $set: { title, author, contents, tags } }, { new: true })
}
```
- **What it demonstrates**: Destructure to a whitelist (never pass raw `req.body` into the model); `{ new: true }` returns the updated doc; `[sortBy]` computed key.

```js
// Jest unit test
describe('creating posts', () => {
  test('with all parameters should succeed', async () => {
    const createdPost = await createPost(post)
    expect(createdPost._id).toBeInstanceOf(mongoose.Types.ObjectId)
    const foundPost = await Post.findById(createdPost._id)
    expect(foundPost).toEqual(expect.objectContaining(post))
    expect(foundPost.createdAt).toBeInstanceOf(Date)
  })
})
```
- **What it demonstrates**: `expect.objectContaining` to match a subset; verifying timestamps; for failure tests, `try/catch` and `expect(err).toBeInstanceOf(mongoose.Error.ValidationError)`.

```js
// Express route with query params + error handling
app.get('/api/v1/posts', async (req, res) => {
  const { sortBy, sortOrder, author, tag } = req.query
  const options = { sortBy, sortOrder }
  try {
    if (author && tag) return res.status(400).json({ error: 'query by either author or tag, not both' })
    else if (author) return res.json(await listPostsByAuthor(author, options))
    else if (tag) return res.json(await listPostsByTag(tag, options))
    else return res.json(await listAllPosts(options))
  } catch (err) { return res.status(500).end() }
})
```
- **What it demonstrates**: Mapping query string to service args; status codes; try/catch around DB calls.

## Reference Tables / Commands & APIs
| Dependency | Install |
|---|---|
| mongoose | `npm install mongoose@8.0.2` |
| jest + mem server | `npm install --save-dev jest@29.7.0 mongodb-memory-server@9.1.1` |
| express | `npm install express@4.18.2` |
| dotenv / nodemon | `dotenv@16.3.1` / `--save-dev nodemon@3.0.2` |
| body-parser / cors | `body-parser@1.20.2` / `cors@2.8.5` |
| Jest VS Code ext | `Orta.vscode-jest` |

REST routes: `GET /api/v1/posts` (+`?sortBy=&sortOrder=&author=&tag=`), `GET /api/v1/posts/:id`, `POST /api/v1/posts`, `PATCH /api/v1/posts/:id`, `DELETE /api/v1/posts/:id` (204 on delete, 404 if `deletedCount===0`).

## Anti-patterns
- **Passing whole `req.body`/object to `new Post()`**: May let users set protected fields (e.g., permissions) later; always whitelist allowed properties.
- **Calling `createPost` inside `beforeEach` to seed tests**: Couples tests to the function under test; insert via raw Mongoose for independence.
- **Defining routes before `body-parser`/`cors` middleware**: They won't receive parsed body / CORS headers—middleware order is significant.
- **Committing `.env`**: Add `.env` to `.gitignore`; ship a credential-free `.env.template` instead.

## Key Takeaways
1. Separate data/service/route layers so each handles one step and can be swapped or test-verified independently.
2. Write the unit test right after the service function—behavior is fresh and regressions are caught later.
3. Use `mongodb-memory-server` (matching the prod binary `6.0.4`) for fast, isolated, deterministic tests; pin `binary.version`.
4. Trivial service wrappers (e.g., `getPostById`) are worth keeping as single chokepoints for future access control / provider swaps.
5. Wrap every route's DB call in try/catch and return proper status codes (400/404/500).
6. Prefix routes with `/api/v1/` so future versions (`/api/v2/`) can run in parallel during migration.
7. Use env vars (dotenv) + nodemon for backend hot-reload parity with the frontend.

## Connects To
- **Ch 2**: Reuses MongoDB-in-Docker and CRUD knowledge; Mongoose/Express abstract the raw `mongodb`/`node:http` APIs.
- **Ch 4**: This `/api/v1/posts` REST API is consumed by the React frontend via TanStack Query (CORS enabled for cross-port access).
