# Chapter 6: Adding Authentication with JWT

## Core Idea
Add user accounts and authentication to the MERN blog using JSON Web Tokens — hash passwords with bcrypt, issue/verify JWTs in the Express backend, and consume them in a React frontend wired with React Router and an auth context.

## Key Concepts
- **JWT (RFC 7519)**: `header.payload.signature`, each part base64-encoded and joined by `.`; signature proves the claims weren't tampered with.
- **Claims**: Registered (`iss`, `exp`, `sub`, `aud`, `iat`, `nbf`, `jti`), public (IANA-listed), private (custom). Payload is publicly readable — never store secrets in it.
- **Signature**: `HMACSHA256(base64url(header)+"."+base64url(payload), secret)`; only a holder of the secret can mint a valid token.
- **Bearer auth**: Client sends `Authorization: Bearer <token>`; header avoids CORS issues that cookies introduce.
- **Password hashing**: One-way bcrypt hash with salt rounds; never store plaintext passwords.
- **Token storage**: Avoid localStorage (XSS-stealable); use a React context (runtime variable) for short-lived tokens, or an `httpOnly` cookie for longer-term.
- **Token revocation**: Resetting the client token is a *simple* logout; a *full* logout requires backend blacklisting (the JWT stays technically valid until expiry).

## Techniques & Steps
- **User model**: `userSchema` with required+unique `username` and required `password`; change post `author` to `{ type: Schema.Types.ObjectId, ref: 'user', required: true }`.
- **Signup**: `createUser` hashes password (`bcrypt.hash(password, 10)`), saves user; `POST /api/v1/user/signup` returns the username, 400 on duplicate.
- **Login**: `loginUser` finds user by username, `bcrypt.compare`s the password, then `jwt.sign({ sub: user._id }, process.env.JWT_SECRET, { expiresIn: '24h' })`. Identify users by `_id`, not username (future-proof).
- **Protect routes**: `express-jwt` middleware `requireAuth` (secret as a function — dotenv not yet initialized at import; `algorithms: ['HS256']` to block downgrade attacks). Pass it as 2nd arg to create/edit/delete post routes. Decoded claims land in `req.auth` (`req.auth.sub` = user ID).
- **Ownership**: Pass `req.auth.sub` as `userId` into `createPost`/`updatePost`/`deletePost`; queries match `{ _id, author: userId }` so users only mutate their own posts.
- **Frontend routing**: `react-router-dom` `createBrowserRouter` + `RouterProvider`; pages in `src/pages/`, navigate via `useNavigate`, link with `<Link>` (client-side, no full reload).
- **Auth context**: `AuthContext` holds `{ token, setToken }`; `useAuth()` hook returns `[token, setToken]`; wrap `RouterProvider` with `AuthContextProvider`. Login mutation calls `setToken(data.token)`; logout = `setToken(null)`.
- **Username resolution**: `getUserInfoById` returns only `{ username }` (never password); `User` component fetches it via React Query (auto-cached by `['users', id]` key).

## Code Examples
```js
const token = jwt.sign({ sub: user._id }, process.env.JWT_SECRET, {
  expiresIn: '24h',
})
```
- **What it demonstrates**: Signing a JWT with the user ID as subject and a 24h expiry.

```js
export const requireAuth = expressjwt({
  secret: () => process.env.JWT_SECRET,
  algorithms: ['HS256'],
})
// usage: app.post('/api/v1/posts', requireAuth, async (req, res) => {...})
```
- **What it demonstrates**: Route-level auth middleware; `secret` is a function so the env var resolves at request time.

```js
const createPost = async (token, post) => {
  const res = await fetch(`${import.meta.env.VITE_BACKEND_URL}/posts`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', Authorization: `Bearer ${token}` },
    body: JSON.stringify(post),
  })
  return await res.json()
}
```
- **What it demonstrates**: Frontend attaching the JWT as a Bearer token on a protected request.

## Reference Tables / Commands & APIs
| Package | Version | Role |
|---|---|---|
| `bcrypt` | 5.1.1 | Hash/compare passwords (backend) |
| `jsonwebtoken` | 9.0.2 | `jwt.sign` / `jwt.verify` (backend) |
| `express-jwt` | 8.4.1 | `requireAuth` middleware (backend) |
| `react-router-dom` | 6.21.0 | Frontend routing |
| `jwt-decode` | 4.0.0 | Decode token claims in frontend |
- **Routes**: `POST /api/v1/user/signup`, `POST /api/v1/user/login`, `GET /api/v1/users/:id`.
- **Env**: `JWT_SECRET` (also add to `.env.template`; use a strong unique value in production).

## Anti-patterns
- **Storing JWTs in localStorage**: Stealable via XSS — use React context or `httpOnly` cookies.
- **Putting roles/large data in JWT claims**: Headers cap ~8 KB; store rich role data in DB keyed by user ID.
- **Identifying users by username in the token**: Breaks if usernames become editable — use the immutable `_id`.
- **Storing plaintext passwords**: A DB leak exposes all users — always hash.

## Key Takeaways
1. A JWT is signed, not encrypted — payload is readable; tamper-proofing comes from the secret-held signature.
2. Hash passwords with bcrypt and salt rounds; compare on login, never decrypt.
3. Protect Express routes with `express-jwt`; read the authenticated user from `req.auth.sub` and scope DB queries to it.
4. In React, store the token in context, gate UI on its presence, and send it as a Bearer header.
5. For production-grade asymmetric keys, httpOnly cookies, and revocation, lean on Auth0/Okta/Firebase Auth — they work like this implementation underneath.

## Connects To
- **Ch 5**: `JWT_SECRET` must be added as a Cloud Run env var when redeploying.
- **Ch 7**: The cascading username fetches motivate server-side rendering/prefetching.
- **Ch 9**: Auth flows (signup/login) become end-to-end Playwright test scenarios.
