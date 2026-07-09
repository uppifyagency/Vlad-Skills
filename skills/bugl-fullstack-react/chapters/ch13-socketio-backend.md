# Chapter 13: Building an Event-Based Backend Using Express and Socket.IO

## Core Idea
Replace the request-response polling pattern with a persistent, bidirectional event-based connection: implement a Socket.IO server attached to a `node:http` server, emit/broadcast/room events, and authenticate sockets with JWT via middleware.

## Key Concepts
- **Event-based vs. request-response**: Server and client stay connected; either side emits events the other listens to — no periodic polling needed.
- **WebSocket**: Browser API for a single full-duplex connection; established by HTTP `Upgrade: websocket`, server replies `101 Switching Protocols`, then both sides talk the WebSocket protocol (OSI Layer 7, over TCP).
- **Socket.IO**: Event library over WebSockets that adds metadata; falls back to HTTP long-polling, plus auto-reconnect, packet buffering, acknowledgments, broadcasting, multiplexing (namespaces).
- **Room**: Server-controlled group of clients; events sent `.to(room)` reach only members. Socket.IO auto-creates a per-socket room named after `socket.id`.
- **Acknowledgment**: A callback passed as the last event arg, turning an emit into a synchronous request-response (client uses `emitWithAck`).
- **Socket.IO middleware**: `io.use((socket, next) => ...)` runs before connection is processed; must always call `next()` or the connection hangs until timeout.

## Techniques & Steps
- **Attach Socket.IO to Express**: You can't connect Socket.IO directly to Express. Create `const server = createServer(app)` from `node:http`, then `new Server(server, {...})`, and export the `server` (not `app`).
- **Rooms via handshake query**: Read `socket.handshake.query?.room ?? 'public'`, call `socket.join(room)`, and emit with `io.to(room).emit(...)`.
- **JWT auth flow**: In `io.use`, reject if no `socket.handshake.auth.token`; else `jwt.verify(token, JWT_SECRET, cb)`; store decoded token on `socket.auth` and fetched user on `socket.user`.

## Code Examples
```js
import { createServer } from 'node:http'
import { Server } from 'socket.io'
const server = createServer(app)
const io = new Server(server, { cors: { origin: '*' } })
handleSocket(io)
export { server as app }
```
- **What it demonstrates**: Wiring Socket.IO onto the Express HTTP server.

```js
io.use((socket, next) => {
  if (!socket.handshake.auth?.token)
    return next(new Error('Authentication failed: no token provided'))
  jwt.verify(socket.handshake.auth.token, process.env.JWT_SECRET,
    async (err, decodedToken) => {
      if (err) return next(new Error('Authentication failed: invalid token'))
      socket.auth = decodedToken
      socket.user = await getUserInfoById(socket.auth.sub)
      return next()
    })
})
```
- **What it demonstrates**: JWT verification as Socket.IO middleware, attaching the user to the socket.

```js
socket.on('user.info', async (socketId, callback) => {
  const sockets = await io.in(socketId).fetchSockets()
  if (sockets.length === 0) return callback(null)
  return callback({ socketId, rooms: Array.from(sockets[0].rooms) })
})
```
- **What it demonstrates**: An acknowledgment event using a `callback`; fetching a socket by ID via its auto-room (cluster-safe).

## Reference Tables / Commands & APIs
- Install: backend `npm install socket.io@4.7.2`; frontend `npm install socket.io-client@4.7.2`
- Server: `io.on('connection', socket => ...)`, `socket.on('disconnect', ...)`, `io.emit`, `io.to(room).emit`, `socket.broadcast.emit`, `socket.join(room)`, `io.in(id).fetchSockets()`, `io.use(mw)`
- Client: `io(host, { query, auth: { token } })`, `socket.emit`, `socket.on`, `socket.emitWithAck(event, arg)`
- Handshake data: `socket.handshake.query`, `socket.handshake.auth`
- Env: `VITE_SOCKET_HOST="localhost:3001"` (host:port only — no `http://`, Socket.IO connects via WebSocket)

## Anti-patterns
- **`cors: { origin: '*' }` in production**: lets phishing sites send requests to your backend — set origin to the deployed frontend URL.
- **JWT in query string**: ends up in the URL/browser history where attackers can extract it — send the token via the `auth` object (request payload) instead.
- **JWT in `localStorage`**: readable by injected JS; production should use a cookie with `Secure`, `HttpOnly`, `SameSite="Strict"`.
- **Directly accessing instance sockets**: breaks in a multi-instance cluster — use room/`fetchSockets()` to look up a socket by ID.
- **Forgetting `next()` in middleware**: connection stays open until timeout.

## Key Takeaways
1. Pick event-based for frequently-changing data (chat, collab); pick REST for cacheable/infrequent data (blog posts).
2. Socket.IO needs a `node:http` server in the middle — never bind it to Express directly.
3. Socket.IO can emit any serializable data (objects, arrays), not just strings.
4. Rooms give server-controlled fan-out and a natural place for permission checks before joining.
5. Acknowledgments (`emitWithAck` + `callback`) recreate request-response semantics inside an event system.
6. Authenticate via `io.use` middleware reading `handshake.auth.token`, then enrich the socket with `socket.user`.

## Connects To
- **Ch 6**: Reuses the JWT auth boilerplate (`getUserInfoById`, `JWT_SECRET`) as the ch13 starting point.
- **Ch 14**: Frontend consumes these events via a React context and `useChat` hook.
- **Ch 15**: Adds MongoDB persistence/replay on top of this backend.
