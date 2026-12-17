# CollabHub — Canvas Service

> Collaborative design documents: Yjs CRDT relay, presence, and snapshot persistence.
> Read [Platform Conventions](./00-platform-conventions.md) first.

**Status:** Draft · **Runtime:** Python 3.12 / FastAPI + Socket.IO
**Owns:** documents, document membership/permissions, snapshot persistence
**Depends on:** PostgreSQL (own DB), Redis Real-time (R2), Redis Cache (R1), Redis Streams (R3)

---

## 1. Purpose & Responsibilities

The Figma-like half of CollabHub. Hosts real-time, conflict-free collaborative editing of
design documents.

**Critical design point:** **conflict resolution is defined by the Yjs CRDT and happens in the
clients**. This service is a **relay + persistence layer**. It moves Yjs binary updates between
clients and periodically snapshots document state to Postgres. It never interprets the
document's content (layers, components); at most it runs generic Yjs operations on the binary
(state vector, diff, compaction — see §2).

**Owns:** document metadata, membership/permissions, persisted Yjs state (snapshots),
awareness/presence routing.
**Does NOT own:** the document's semantic structure (layers/components live inside the Yjs
doc, opaque to the backend), thumbnails/exports (Asset + Worker), font/image blobs (Asset).

---

## 2. Runtime & Dependencies
- FastAPI REST (metadata + lifecycle) + a Socket.IO server on the `/canvas` namespace, on
  the R2 backplane. Both run on one Uvicorn process.
- SQLAlchemy 2.0 (async) + asyncpg; Yjs state stored as `bytea`/JSONB (see §4). Alembic migrations.
- `redis-py` (`redis.asyncio`): R2 (relay backplane + awareness), R1 (active-doc cache),
  R3 (export jobs).
- Relaying treats Yjs updates as opaque `bytes`. The sync handshake in §3.2 does more: answering
  with a state vector or a diff, and compacting snapshots, requires a Yjs implementation. In
  Python that is **`pycrdt`** (y-crdt binding), whose `get_state`, `get_update` and
  `merge_updates` functions work directly on update bytes. Without it, the server can only send
  its full stored state plus the update log, and clients must supply state vectors and snapshots
  (see Open Decisions).
- python-socketio rejects messages over 1 MB by default. Set `max_http_buffer_size` to cover the
  largest `sync_step2`/`sync_update` a client may send (up to `CANVAS_MAX_DOC_BYTES`).

---

## 3. Public Interface

### 3.1 REST (`/api/v1`)

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| GET | `/documents` | member | List documents the user can access. |
| POST | `/documents` | member | Create document (empty Yjs doc). |
| GET | `/documents/{id}` | doc viewer | Metadata (name, owner, updatedAt, members). |
| PATCH | `/documents/{id}` | doc editor | Rename / move / change visibility. |
| DELETE | `/documents/{id}` | doc owner | Soft-delete. |
| GET | `/documents/{id}/snapshot` | doc viewer | Latest persisted Yjs state (binary) for initial load over REST. |
| GET | `/documents/{id}/members` | doc viewer | Membership + roles. |
| POST | `/documents/{id}/members` | doc owner/editor | Share with a user/role. |
| DELETE | `/documents/{id}/members/{userId}` | doc owner | Unshare. |
| POST | `/documents/{id}/export` | doc viewer | Enqueue `canvas.export` on `jobs:export` (PNG/SVG/PDF) → returns job id. |

### 3.2 Socket.IO namespace — `/canvas`

The sync protocol mirrors the Yjs sync protocol carried over Socket.IO. All update payloads
are `bytes` (Yjs binary), opaque to the server. These event names follow the Yjs sync
protocol rather than the generic verb/past-tense convention.

**Client → Server**

| Event | Args | Effect |
|--------|------|--------|
| `join_document` | documentId | Authorize, join rooms `doc:{id}` + `presence:{id}`. Server responds with `sync_step1` (its state vector). |
| `sync_step1` | documentId, bytes | Client/server exchange of state vectors; server replies `sync_step2` with the diff it holds. |
| `sync_step2` | documentId, bytes | Client's reply to the server's `sync_step1`: the updates the server lacks. Requires `editor` or `owner`; handled like `sync_update`. |
| `sync_update` | documentId, bytes | Requires `editor` or `owner`. Broadcast a Yjs update to others in `doc:{id}` and buffer it for snapshotting. |
| `awareness_update` | documentId, bytes | Cursor/selection/presence; fan out to `presence:{id}`; **not persisted**. |
| `leave_document` | documentId | Leave rooms; emit awareness removal. |

**Server → Client (events)**

| Event | Payload | Notes |
|-------|---------|-------|
| `sync_step1` | documentId, `bytes` (state vector) | Sent on join so the client can compute its diff. |
| `sync_step2` | documentId, `bytes` (update) | The server's buffered/persisted state as a Yjs update. |
| `update` | documentId, `bytes` | A peer's `sync_update`, relayed. |
| `awareness_update` | documentId, `bytes` | A peer's awareness, relayed. |
| `peer_left` | `{ documentId, userId }` | For clearing remote cursors. |

Server events carry `documentId` because one connection can have several documents open.

**Join sequence:** client `join_document` → server `sync_step1` → client `sync_step1`/`sync_step2`
exchange → steady state where `sync_update`/`update` flow both ways. New updates are relayed via
the R2 backplane so any pod can serve any client.

---

## 4. Data Model (PostgreSQL)

```sql
CREATE TABLE documents (
    id            uuid PRIMARY KEY,
    workspace_id  uuid NOT NULL,
    name          text NOT NULL,
    owner_id      uuid NOT NULL,
    visibility    text NOT NULL DEFAULT 'private',  -- private | workspace | link
    created_at    timestamptz NOT NULL DEFAULT now(),
    updated_at    timestamptz NOT NULL DEFAULT now(),
    deleted_at    timestamptz NULL,
    version       integer NOT NULL DEFAULT 0
);

CREATE TABLE document_members (
    document_id   uuid NOT NULL REFERENCES documents(id),
    user_id       uuid NOT NULL,
    role          text NOT NULL DEFAULT 'editor',   -- owner | editor | viewer
    PRIMARY KEY (document_id, user_id)
);

-- Persisted Yjs state. Two viable storage strategies (pick one — see Open Decisions):
--  (a) latest compacted snapshot only
--  (b) snapshot + an append log of updates since the snapshot
CREATE TABLE document_state (
    document_id   uuid PRIMARY KEY REFERENCES documents(id),
    yjs_state     bytea NOT NULL,            -- compacted Yjs document (binary)
    state_vector  bytea NOT NULL,            -- for fast SyncStep1
    snapshot_at   timestamptz NOT NULL DEFAULT now(),
    update_seq    bigint NOT NULL DEFAULT 0  -- updates folded into this snapshot
);

-- Optional append log (strategy b): durable between snapshots, replayed on recovery.
CREATE TABLE document_updates (
    document_id   uuid NOT NULL REFERENCES documents(id),
    seq           bigint NOT NULL,
    update        bytea NOT NULL,
    created_at    timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (document_id, seq)
);
```

> The architecture mentions storing canvas docs as **JSONB**. Yjs state is binary, so `bytea`
> is the natural fit; a JSONB column can hold a *derived, human-readable* representation for
> search indexing if needed. Confirm in Open Decisions.

### 4.1 Redis usage
- **R2:** Socket.IO backplane for relaying `update`/`awareness_update`; awareness is ephemeral
  and lives only in R2/in-memory, never Postgres.
- **R1:** cache of the active document's latest state vector + recent updates to serve fast
  `sync_step1`/`sync_step2` without a Postgres round-trip while a doc is "hot".

---

## 5. Internal Design — Edit & Snapshot
Mirrors the architecture's sequence diagram:
1. Client A emits `sync_update(documentId, update)`.
2. Server relays via R2 to room `doc:{id}`; other clients receive `update`.
3. Server buffers the update (and, in strategy b, appends to `document_updates`).
4. **Snapshot trigger** — whichever comes first: every N seconds (default 10) of activity, or
   every M buffered updates (default 200), or on last-editor-leaves. Server folds buffered
   updates into `document_state.yjs_state`, refreshes `state_vector`, bumps `update_seq`, and (in
   strategy b) deletes the `document_updates` rows it folded in (`seq <= update_seq`).
5. On cold start / first joiner, load `yjs_state` (+ replay `document_updates` for strategy b)
   to seed the relay.

Snapshotting requires applying Yjs updates server-side; either compute it with the `pycrdt`
(y-crdt) binding, or store the latest full state the client sends on a debounce. (Open Decision.)

---

## 6. Configuration
Common vars (Conventions §8), including `REDIS_STREAMS_URL`. Plus `CANVAS_SNAPSHOT_INTERVAL_SECONDS` (10),
`CANVAS_SNAPSHOT_EVERY_UPDATES` (200), `CANVAS_MAX_DOC_BYTES` (e.g. 25 MB),
`CANVAS_AWARENESS_TIMEOUT_SECONDS` (30).

## 7. Cross-Cutting
Auth on the Socket.IO connection per Conventions §6 (handshake `auth` payload). Errors, health,
observability per Conventions. Metrics: `canvas_updates_relayed_total`,
`canvas_snapshots_total`, `canvas_active_docs` gauge, `canvas_awareness_msgs_total`.

## 8. Non-Functional & Limits
- Update relay p99 < 500 ms.
- Max document size cap (`CANVAS_MAX_DOC_BYTES`) enforced on snapshot.
- Awareness is best-effort and lossy by design. Document updates must converge: Redis pub/sub can
  drop a message, so clients repeat the sync handshake on every reconnect.
- No update is acknowledged to a peer until relayed; persistence is async to keep latency low,
  and the append log (strategy b) limits loss in a server crash to updates not yet written.
  Connected clients still hold those and resend them in the next sync handshake.

## 9. Open Decisions
- **Storage strategy:** (a) snapshot-only with periodic client-driven full state, vs.
  (b) snapshot + append log replayed on recovery (stronger durability). Recommend (b).
- **Server-side Yjs:** use the `pycrdt` (y-crdt) binding to compute snapshots server-side, vs.
  trust a debounced full-state push from a designated client. Affects correctness on crash.
- **JSONB vs bytea** for `yjs_state` (architecture says JSONB; binary suggests bytea + optional
  derived JSONB for search).
- Whether canvas content is indexed in Elasticsearch (the architecture lists "canvas content"
  under search) — requires a derived text projection produced by the Worker.
