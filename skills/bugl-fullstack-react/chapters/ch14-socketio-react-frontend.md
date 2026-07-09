# Chapter 14: Creating a Frontend to Consume and Send Events

## Core Idea
Wrap the Socket.IO client in a React Context so the connection is created lazily from the `AuthContext` token, exposed app-wide via a `useSocket` hook, and drive chat UI through a dedicated `useChat` hook that emits/listens to `chat.message` and runs slash commands via acknowledgments.

## Key Concepts
- **Socket.IO Context**: A React Context holding `{ socket, status, error }` so any component reaches the single connection without prop drilling.
- **Connection status state machine**: `waiting` (no token) → on token, attempt connect → `connected` | `error`; on drop → `disconnected`.
- **`useSocket` hook**: Returns the whole context (`useContext(SocketIOContext)`).
- **`useChat` hook**: Encapsulates message state, the `chat.message` listener, and `sendMessage`/command logic.
- **Listener cleanup**: `socket.off` must be returned from the effect to avoid duplicate listeners on re-render/unmount.
- **Chat command**: A message starting with `/` is parsed as a command (`/clear`, `/rooms`) instead of being emitted.
- **System message**: A message with no `username` (rendered in italics) used for command output.

## Techniques & Steps
- **Lazy auth-driven connect**: In the provider effect, only `io(...)` when `token` is truthy; pass `auth: { token }` from `useAuth` instead of `localStorage`. This removes the full-refresh requirement and the "connect while logged out" error.
- **Provider nesting**: `AuthContextProvider` → `SocketIOContextProvider` → `RouterProvider` so the socket can read the token.
- **Disconnect on logout**: In `Header`, `handleLogout` calls `socket.disconnect()` then `setToken(null)`.
- **Render-gated chat**: Show `<ChatRoom />` only when `status === 'connected'`.
- **Slash-command dispatch**: In `sendMessage`, if message starts with `/`, strip slash, `switch` on command; `clear` empties messages, `rooms` calls `emitWithAck('user.info', socket.id)` and filters out the own `socket.id` room; default = "Unknown command".

## Code Examples
```jsx
useEffect(() => {
  if (token) {
    const socket = io(import.meta.env.VITE_SOCKET_HOST, {
      query: window.location.search.substring(1),
      auth: { token },
    })
    socket.on('connect', () => { setStatus('connected'); setError(null) })
    socket.on('connect_error', (err) => { setStatus('error'); setError(err) })
    socket.on('disconnect', () => setStatus('disconnected'))
    setSocket(socket)
  }
}, [token, setSocket, setStatus, setError])
```
- **What it demonstrates**: Token-gated connection inside the context provider, tracking status/error in state.

```js
export function useChat() {
  const { socket } = useSocket()
  const [messages, setMessages] = useState([])
  function receiveMessage(message) {
    setMessages((messages) => [...messages, message])
  }
  useEffect(() => {
    socket.on('chat.message', receiveMessage)
    return () => socket.off('chat.message', receiveMessage)
  }, [])
  // sendMessage handles slash commands + socket.emit('chat.message', message)
  return { messages, sendMessage }
}
```
- **What it demonstrates**: Custom hook bundling receive (with cleanup) and send logic.

```jsx
export function ChatMessage({ username, message }) {
  return (
    <div>
      {username
        ? (<span><b>{username}</b>: {message}</span>)
        : (<i>{message}</i>)}
    </div>
  )
}
ChatMessage.propTypes = { username: PropTypes.string, /* optional */ }
```
- **What it demonstrates**: Same component renders user messages and system (no-username) messages; `username` made optional.

## Reference Tables / Commands & APIs
- Files created: `src/contexts/SocketIOContext.jsx`, `src/components/Status.jsx`, `src/pages/Chat.jsx`, `src/components/ChatMessage.jsx`, `src/components/EnterMessage.jsx`, `src/hooks/useChat.js`, `src/components/ChatRoom.jsx`
- Client APIs used: `io(host, { query, auth })`, `socket.on/off`, `socket.emit`, `socket.emitWithAck`, `socket.disconnect()`
- Commands: `/clear` (empty local list), `/rooms` (list joined rooms via `user.info` ack)

## Anti-patterns
- **Not removing listeners**: Forgetting `socket.off` in the effect cleanup leads to stacked listeners and duplicated messages.
- **Reading token from `localStorage` in components**: Context + `useAuth` gives the token dynamically without a page refresh.
- **Not calling `e.preventDefault()` in form submit**: the page reloads on send.

## Key Takeaways
1. One Socket.IO Context = one connection, shared via `useSocket`, no prop drilling.
2. Connect only when authenticated; derive UI (chat visibility, error banner) from `status`/`error`.
3. Always pair `socket.on` with `socket.off` in an effect cleanup.
4. Slash commands intercept input before emitting; acknowledgments (`emitWithAck`) power command output like `/rooms`.
5. Disconnect the socket explicitly on logout — it does not auto-disconnect.

## Connects To
- **Ch 13**: Consumes that backend's `chat.message`, `user.info` (ack), rooms, and JWT auth.
- **Ch 6**: Reuses `AuthContext`/`useAuth` and the `Header` component.
- **Ch 15**: Room joining via query param is broken here; ch15 refactors with a `/join` command and persistence.
