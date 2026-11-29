<div align="center">

<img width="350" height="250" alt="ochre" src="https://github.com/user-attachments/assets/8213820a-86e2-45c0-8138-0ee25aa5e963" />

# **ochre.**

*A collaborative code editor with real-time multi-cursor sync, powered by Yjs CRDTs, WebSockets, and Monaco.*

<br/>

[Demo Video](https://www.youtube.com/watch?v=QoFjLHuWyBI) · [Architecture](#architecture) · [How Sync Works](#how-sync-works) · [Quickstart](#getting-started) · [Roadmap](#roadmap)

</div>

---

## Why Ochre?

Most collaborative editors rely on centralized operational transformation (OT) servers that serialize and rewrite keystrokes. When latency fluctuates or connections drop, OT systems can produce race conditions and merge conflicts.

Ochre uses **Conflict-free Replicated Data Types (CRDTs)** via Yjs. Edits commute and resolve deterministically on each client:

* **Zero merge conflicts:** Concurrent edits at the exact same buffer position resolve without server locks.
* **Compact binary protocol:** Mutations are encoded as binary state-vector updates (`Uint8Array`) rather than bloated JSON payloads.
* **Debounced disk persistence:** Edits stream through in-memory document state and write to disk in binary format (`.bin`) after 2 seconds of inactivity.
* **Presence & awareness:** Remote cursor positions, selections, and user tags are propagated as ephemeral awareness states without polluting the document history.

---

## Architecture

```mermaid
flowchart LR
    A[Client A<br/>Monaco Editor] <-->|Binary Delta| B[WebSocket Server<br/>Node.js + ws]
    C[Client B<br/>Monaco Editor] <-->|Binary Delta| B
    B <--> D[(In-Memory<br/>Y.Doc Registry)]
    D -->|2s Debounce| E[Disk Storage<br/>.bin Snapshots]
```

### How sync works

1. **Connection & Handshake:** When a client connects to a room (`/yjs/:roomName`), the server retrieves or instantiates the room's `Y.Doc` and sends the server's current state vector.
2. **State Reconciliation:** The client computes missing local updates relative to the server vector and replies with its delta. The server applies it and sends any missing server-side updates back.
3. **Live Editing:** Keystrokes in Monaco trigger Yjs `Y.Text` mutations, which broadcast compact binary deltas over the WebSocket connection to all peers in the room.
4. **Persistence:** The server buffers updates in memory and flushes a snapshot to disk (`ochre_docs/<room>.bin`) after 2 seconds of inactivity. Empty rooms remain cached in memory for 60 seconds before eviction.

---

## Tech Stack

* **Frontend:** React 19, TypeScript, Tailwind CSS, Vite
* **Editor:** Monaco Editor (`@monaco-editor/react`) with custom Yjs bindings
* **CRDT & Sync:** Yjs, `y-websocket`, `y-monaco`
* **Backend:** Node.js, Express, `ws`
* **Storage:** Yjs binary document snapshots (`.bin`), PostgreSQL (with JSON fallback)
* **Auth:** Salted PBKDF2 password hashing + session tokens

---

## Project Structure

```
ochre/
├── client/              # React 19 + TypeScript frontend with Monaco editor
│   └── src/
│       ├── components/  # Workspace, file tree, chat, and UI
│       ├── editor/      # Monaco editor & Yjs binding layer
│       ├── hooks/       # WebSocket, presence, and state hooks
│       └── services/    # API and auth helpers
├── server/              # Node.js + WebSocket synchronization hub
│   └── src/
│       ├── database/    # Postgres pool & fallback store
│       ├── routes/      # Auth & project REST endpoints
│       └── websocket/   # Yjs sync hub & disk persistence
├── prototype/           # Standalone browser prototype (Noir)
└── package.json         # Root monorepo scripts
```

---

## Getting Started

### Prerequisites

* Node.js 18+
* npm 9+

Install dependencies across the monorepo with:

```bash
npm run install:all
```

### 1. Start the Server

```bash
cd server
npm install
npm run dev
```

The server will run on `http://localhost:5000` with the WebSocket endpoint at `ws://localhost:5000/yjs`.

### 2. Start the Client

In a new terminal:

```bash
cd client
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

### 3. Testing Real-time Sync

1. Open `http://localhost:5173` in two separate browser windows (or one incognito window).
2. Log in and open the same project.
3. Type in one window: cursors, selections, and text changes will reflect in real time across both editors.

---

## Environment Variables

### Server (`server/.env`)

```env
PORT=5000
DATABASE_URL=postgresql://user:password@localhost:5432/ochre  # Optional; uses local JSON fallback if omitted
YJS_PERSISTENCE_DIR=./ochre_docs
JWT_SECRET=your_jwt_secret_here
```

### Client (`client/.env`)

```env
VITE_API_URL=http://localhost:5000
VITE_WS_URL=ws://localhost:5000/yjs
```

---

## Roadmap

* [ ] Redis pub/sub adapter for multi-instance WebSocket horizontal scaling
* [ ] Language Server Protocol (LSP) proxy for remote autocompletion & diagnostics
* [ ] WebAssembly-based client-side syntax indexing

---

## License

[MIT](License)
