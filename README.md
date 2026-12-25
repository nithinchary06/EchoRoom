# EchoRoom

A lightweight, real-time chat app for conversations that do not need a permanent archive. Create a room, invite people with a short code, and let the room expire after 24 hours.

## What it does

- **Private rooms** for up to two people.
- **Group rooms** for larger conversations.
- **Shareable room codes** so guests can join without creating an account.
- **Live messaging** over WebSockets.
- **Room expiry** after 24 hours, with the option for the creator to delete a room sooner.

## Run locally

Requires Node.js 18 or later.

```bash
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000).

For development with automatic server restarts:

```bash
npm run dev
```

## Project structure

```text
EchoRoom/
├── server.js
├── package.json
├── package-lock.json
└── public/
    ├── index.html
    ├── index.css
    └── index.js
```

## How room expiry works

Rooms and messages are held in the server's memory and are removed when the room expires or the server process stops. This version does not use a persistent database. A server restart therefore clears all active rooms and messages.

## Important limitations

- A display name is not an authenticated account.
- Anyone with a room code can attempt to join until the room expires or reaches its member limit.
- Messages are not end-to-end encrypted. Do not use this version for sensitive or confidential conversations.
- Because room state is in memory, this version is intended for learning, demos and small deployments rather than horizontally scaled production use.

## Environment

| Variable | Default | Purpose |
|---|---:|---|
| `PORT` | `3000` | HTTP and WebSocket server port |
