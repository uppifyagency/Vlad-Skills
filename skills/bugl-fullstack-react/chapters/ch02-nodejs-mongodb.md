# Chapter 2: Getting to Know Node.js and MongoDB

## Core Idea
Learn the backend foundations: run JavaScript server-side with Node.js (event-driven, single-threaded, async-by-default), run a MongoDB document database in a Docker container, perform CRUD via the MongoDB Shell, and connect the two with the official `mongodb` Node.js driver.

## Key Concepts
- **Node.js**: JavaScript runtime built on the V8 engine, adding OS-interfacing modules (filesystem, network) for backend services.
- **Event loop / call stack / task queue**: Sync code runs on the call stack; async operations register a callback in the task queue, executed by the event loop once the stack is empty.
- **libuv**: Assigns threads for I/O on the fly while exposing a single runtime thread to the developer—non-blocking by default.
- **Docker container**: Lightweight, isolated instance of a read-only image; bundles all dependencies. Image example: `mongo` is based on `ubuntu`.
- **Docker platform parts**: Docker Client (sends commands) → Docker Host (daemon, images, containers) → Docker Registry (Docker Hub by default).
- **MongoDB**: Most popular NoSQL document database; stores documents as BSON (binary JSON); flexible/schemaless.
- **Collection**: MongoDB equivalent of an SQL table; a set of documents (like a JSON array); auto-created on first insert.
- **ObjectId**: Auto-generated 12-byte unique `_id` (4 bytes timestamp + 5 bytes machine/process random + 3 bytes incrementing counter).
- **CRUD**: Create, Read, Update, Delete—the core backend operations.

## Techniques & Steps
- **Run a Node script**: write `.js`, run `node backend/file.js`. Copy folders with `cp -R` (capital `-R` on macOS; `-r` breaks symlinks/node_modules).
- **File handling**: `node:fs` is built-in (no npm install). Prefer async functions in production—`writeFileSync`/`readFileSync` block the main thread.
- **Create an HTTP server**: use `node:http` `createServer((req,res)=>{...})`, set `res.statusCode`, `res.setHeader('Content-Type', ...)`, `res.end(string)`, then `server.listen(port, host, cb)`.
- **Run MongoDB in Docker**: `docker run -d --name dbserver -p 27017:27017 --restart unless-stopped mongo:6.0.4`, then connect: `mongosh mongodb://localhost:27017/ch2`.
- **CRUD in mongosh**: `db.<collection>.<operation>()` — `insertOne`/`insertMany`, `find`/`findOne`, `updateOne`/`updateMany` (with `$set`, `upsert`), `deleteOne`/`deleteMany`.
- **Connect from Node.js**: install `mongodb`, `new MongoClient(url)`, `await client.connect()`, `client.db(name).collection('users').find().toArray()`.

## Code Examples
```js
import { createServer } from 'node:http'
import { MongoClient } from 'mongodb'
const url = 'mongodb://localhost:27017/'
const client = new MongoClient(url)
try { await client.connect() } catch (err) { console.error(err) }
const server = createServer(async (req, res) => {
  const users = client.db('ch2').collection('users')
  const usersList = await users.find().toArray()  // driver requires toArray()
  res.statusCode = 200
  res.setHeader('Content-Type', 'application/json')
  res.end(JSON.stringify(usersList))
})
```
- **What it demonstrates**: Low-level HTTP + MongoDB driver integration; note `find()` returns an iterator that must be resolved with `.toArray()`.

```js
console.log('first')
setTimeout(() => { console.log('second') }, 0)
console.log('third')   // prints: first, third, second
```
- **What it demonstrates**: Even with a 0ms timeout, the callback goes to the task queue and runs after the stack clears—async ordering.

## Reference Tables / Commands & APIs
| Tool/version | Command |
|---|---|
| Docker v24.0.6 / Desktop v4.25.2 / mongosh v2.1.0 | `docker -v`, `docker ps` |
| `mongodb` driver | `npm install mongodb@6.3.0` |
| Run Ubuntu shell | `docker run -i -t ubuntu:24.04 /bin/bash` (`-i` keep STDIN, `-t` pseudo-tty) |
| Query operators | `$gt`, `$gte`, `$set`, `$unset` |
| Sort | `db.users.find().sort({ age: 1 })` (1 asc, -1 desc) |
| Match by id | `db.users.findOne({ _id: ObjectId('...') })` |
| docker run flags | `-d` daemon, `--name`, `-p host:container`, `--restart unless-stopped` |

## Anti-patterns
- **Using `-r` instead of `-R` for `cp` on macOS**: Mishandles symlinks and breaks the `node_modules/` folder.
- **Synchronous I/O in production servers**: Blocks the single Node.js thread and slows the server; prefer async.
- **Querying an ObjectId as a plain string**: Must wrap with the `ObjectId()` constructor or it won't match.
- **Files as a production database**: Fine as an exercise, not for real apps—use MongoDB.

## Key Takeaways
1. Node.js runs the same V8 JavaScript as Chromium browsers but with OS modules instead of `document`/`window`.
2. Node.js handles concurrency via a single-threaded event loop + libuv—avoid blocking it with sync calls.
3. Run services (like MongoDB) in Docker containers for clean, reproducible, conflict-free local environments.
4. MongoDB CRUD maps directly to JSON/JS objects, making it a natural fit for a Node.js backend.
5. `--restart unless-stopped` keeps the DB container running across Docker restarts.
6. The raw `node:http` + `mongodb` APIs are verbose/low-level—motivating Express + Mongoose next.

## Connects To
- **Ch 1**: Builds on the ch1 Vite project (copied to ch2) and the pre-installed Docker/MongoDB VS Code extensions.
- **Ch 3**: Express abstracts `node:http` routes; Mongoose ODM adds schemas/validation atop the `mongodb` driver.
