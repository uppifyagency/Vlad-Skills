# Chapter 15: Adding Persistence to Socket.IO Using MongoDB

## Core Idea
Persist chat messages in MongoDB with a TTL so new joiners can see (replayed) history, then refactor both server and client around named service functions/message types to make rooms, joining, and switching easy to extend.

## Key Concepts
- **Message replay**: On connection, fetch a room's stored messages and `socket.emit` them back to only the joining user so they see recent history.
- **TTL / `expires`**: A Mongoose `Date` field with `expires` auto-deletes documents after N seconds (here `5 * 60`), keeping the DB uncluttered.
- **Message types**: `sendPublicMessage` (broadcast + persist), `sendPrivateMessage` (one socket, not persisted — used for replay), `sendSystemMessage` (room announcement, not persisted).
- **Service-function refactor**: Move chat logic into `backend/src/services/chat.js` (`joinRoom`, `sendPublicMessage`, `getUserInfoBySocketId`) so the Socket.IO handler stays thin.
- **`replayed` flag**: Boolean on replayed messages so the UI can visually distinguish history (lower opacity).
- **Client-side rooms**: `currentRoom` state plus `/join <room>` and `/switch <room>` commands; you can only switch to a room you have already joined.

## Techniques & Steps
- **Schema with TTL**: Define `messageSchema` with `username`, `message`, `room` (all required Strings) and `sent` Date with `expires: 5 * 60, default: Date.now`. Note: MongoDB checks expiry only once per minute.
- **Service functions (messages.js)**: `createMessage({username,message,room})` saves a doc; `getMessagesByRoom(room)` returns `Message.find({room}).sort({sent:1})` (oldest first).
- **Store + replay in handler**: On connect, `getMessagesByRoom` then emit each privately with `replayed: true`; on `chat.message`, broadcast to room AND `createMessage(...)`.
- **Server refactor**: `chat.message` signature changes to `(room, message)` so a room is explicit; add `socket.on('chat.join', room => joinRoom(io, socket, { room }))`.
- **Client refactor**: Extract `clearMessages`, `getRooms`, `switchRoom`, `joinRoom`; parse commands as `[command, ...args] = msg.substring(1).split(' ')` so `/join <room>` puts the room in `args[0]`.

## Code Examples
```js
const messageSchema = new Schema({
  username: { type: String, required: true },
  message: { type: String, required: true },
  room: { type: String, required: true },
  sent: { type: Date, expires: 5 * 60, default: Date.now, required: true },
})
export const Message = mongoose.model('message', messageSchema)
```
- **What it demonstrates**: TTL-based auto-expiring chat-message schema.

```js
export async function joinRoom(io, socket, { room }) {
  socket.join(room)
  sendSystemMessage(io, { room,
    message: `User "${socket.user.username}" joined room "${room}"` })
  const messages = await getMessagesByRoom(room)
  messages.forEach(({ username, message }) =>
    sendPrivateMessage(socket, { username, message, room, replayed: true }))
}
```
- **What it demonstrates**: Reusable join logic — announce to room + replay history privately to the joiner.

```js
case 'join': {
  if (args.length === 0)
    return receiveMessage({ message: 'Please provide a room name: /join <room>' })
  const room = args[0]
  const rooms = await getRooms()
  if (rooms.includes(room))
    return receiveMessage({ message: `You are already in room "${room}".` })
  joinRoom(room)
  break
}
```
- **What it demonstrates**: Client `/join` command with argument parsing and duplicate-join guard.

## Reference Tables / Commands & APIs
- New files: `backend/src/db/models/message.js`, `backend/src/services/messages.js`, `backend/src/services/chat.js`
- Service fns: `createMessage`, `getMessagesByRoom`, `sendPublicMessage`, `sendPrivateMessage`, `sendSystemMessage`, `joinRoom`, `getUserInfoBySocketId`
- Mongoose: `expires` (TTL seconds), `default: Date.now`, `.find().sort({ sent: 1 })`
- Events: `chat.message` now `(room, message)`; new `chat.join`
- Commands: `/clear`, `/rooms`, `/join <room>`, `/switch <room>`

## Anti-patterns
- **Persisting system/private messages**: System announcements and replayed/private messages must NOT be saved — only `sendPublicMessage` calls `createMessage`.
- **Switching to an unjoined room**: `/switch` rejects rooms you have not joined; you must `/join` first.
- **Unbounded message storage**: Without `expires`, the DB fills with stale chat — TTL keeps it lean.

## Key Takeaways
1. Replay = fetch room history on connect and emit privately to the new joiner only.
2. TTL indexes (`expires`) auto-clean ephemeral data; expect up to ~1 min lag past expiry.
3. Distinguish public (persisted, broadcast), private (replay, not persisted), and system (announce, not persisted) messages.
4. Pushing chat logic into named service functions makes adding `chat.join` / room switching trivial.
5. Making `room` an explicit argument of `chat.message` is what unlocks multi-room support.

## Connects To
- **Ch 13/14**: Builds directly on the Socket.IO backend and the React `useChat` frontend.
- **Ch 2**: Reuses Mongoose schema/model patterns and MongoDB setup.
- **Ch 16**: Last library-only chapter; next moves to the Next.js framework.
