# Architecture

`kage` is a pure thin client for cloud-deployed [FastAgent](https://github.com/fastagent-sh/fastagent) and [FastAgent Cloud](https://github.com/fastagent-sh/fastagent-cloud) instances. [Product design](design.md) defines the user objects and flows, [Interaction](interaction.md) specifies streaming and error behavior, and [Interface design](ui.md) governs layout and visual tokens.

> **Implementation note:** This document specifies the v1 cloud thin-client architecture. Legacy in-process `openAgent` Electron modules in `src/main/` are scheduled for clean removal as the client transport moves onto `@fastagent-sh/client`.

---

## 1. System Boundary

```text
┌──────────────────────────────────────────────────────────┐
│ kage Native Shell (macOS / Mobile)                       │
│  - Contact & token store (OS Keychain)                   │
│  - Ephemeral view store (drafts, scroll, unread cursors) │
│  - @fastagent-sh/client (+ optional client-agentcore)    │
└────────────────────────────┬─────────────────────────────┘
                             │ Direct HTTPS + SSE (/v1/*) or AWS SigV4
                             ▼
┌──────────────────────────────────────────────────────────┐
│ Cloud FastAgent Endpoint                                 │
│  - Self-hosted `fastagent start` (CORS disabled)         │
│  - AWS Bedrock AgentCore (SigV4 IAM)                     │
│  - FastAgent Cloud Edge Gateway (Owner or Visitor ACL)   │
└────────────────────────────▲─────────────────────────────┘
                             │ Same-origin BFF / CORS-enabled Gateway
┌────────────────────────────┴─────────────────────────────┐
│ kage Web SPA (Browser)                                   │
│  - Same-origin HttpOnly BFF session or memory-only token │
│  - Ephemeral view store (drafts, scroll, unread cursors) │
│  - @fastagent-sh/client (HTTP transport only)            │
└──────────────────────────────────────────────────────────┘
```

- **Zero embedded runtime:** `kage` never executes agent loops, spawns MCP servers, runs local `bash` tools, or opens `agent.sqlite` files. All compute and tool sandboxing happen on the remote FastAgent instance.
- **Zero second session store:** Remote FastAgent instances own `Session`, `Message`, `Entry`, `PendingInterrupt`, and `Usage`. `kage` never mirrors transcripts into a local SQLite/IndexedDB database that could drift from the server.
- **Browser CORS & AgentCore boundary:** FastAgent's built-in HTTP server (`fastagent start`) intentionally sends no CORS headers (`Access-Control-*`). Native desktop/mobile shells can connect directly to self-hosted HTTPS endpoints and use local AWS SigV4 credentials for AgentCore; the Web SPA connects exclusively through a same-origin BFF/reverse proxy or a CORS-enabled gateway (such as `fastagent-cloud` Edge Gateway) and never holds long-lived AWS IAM credentials in browser JS.

---

## 2. Transport & Client SDK Layer

`kage` communicates exclusively through zero-Node-dependency client packages from the `fastagent` workspace:

| Capability | SDK Entry | Endpoints Used |
| --- | --- | --- |
| Agent metadata, models, commands, tools, usage | `connectAgent(url, { apiKey, fetch })` (`@fastagent-sh/client`) | `GET /v1/agent`, `GET /v1/usage` |
| Session lifecycle, pagination, fork, cancel | `agent.sessions.*` | `/v1/sessions`, `/v1/sessions/:id/entries`, `/v1/sessions/:id/cancel` |
| Live session & turn event streams | `agent.sessions.events`, `agent.messages.stream` | `GET /v1/sessions/:id/events?after=...`, `POST /v1/sessions/:id/messages` (SSE) |
| Human-in-the-loop approval & structured input | `agent.messages.resolve` | `POST /v1/sessions/:id/interrupts/:interruptId/resolve` |
| Remote provider OAuth & API-key setup (Owner only) | `connectAuth(url, { apiKey, fetch })` (`@fastagent-sh/client/auth`) | `/v1/auth/providers`, `/v1/auth/login/*` |
| AWS AgentCore SigV4 transport (native shell or BFF) | `connectAgentCore({ runtimeArn, sessionId, qualifier? })` (`@fastagent-sh/client-agentcore`) | Signed `InvokeAgentRuntime` HTTPS calls (AWS SigV4 IAM) |

On desktop (macOS Electron/Tauri) and mobile, the native shell provides only:
1. OS Keychain storage for HTTP contact API keys / share tokens (and native AWS credential-chain access for AgentCore contacts),
2. System browser launching (`https:` only) and optional loopback OAuth redirect capture during `connectAuth` flows,
3. Native window chrome, badge counts, and OS notifications.

---

## 3. State Ownership & Epoch Scoping

Client state is a plain TypeScript store consumed by React via `useSyncExternalStore`, partitioned into two strict tiers:

### 3.1 Persisted Local Client State (Small, Bounded)
- **`contacts`:** Ordered list of connected remote agents, discriminated by `transport`:
  - HTTP contact: `{ contactId, label, role: "owner" | "visitor", transport: "http", url, avatarStyle?, lastSessionId? }`.
  - AgentCore contact (desktop/mobile native shell or server-side BFF only): `{ contactId, label, role: "owner", transport: "agentcore", runtimeArn, agentCoreSessionId, qualifier?, avatarStyle?, lastSessionId? }`, authenticated via the host's AWS SigV4 credential chain rather than a bearer token.
  - Secret HTTP bearer tokens (`apiKey` or `vis_...` visitor token) live in OS Keychain keyed by `contactId` on desktop/mobile. On Web, browsers have no JS-inaccessible Keychain (`localStorage` / `IndexedDB` are readable by same-origin XSS), so Web deployments isolate bearer credentials in a same-origin BFF using `HttpOnly; Secure; SameSite` cookies (preferred) or hold visitor/gateway tokens in memory for the current tab session only—never in plaintext JSON, `localStorage`/`IndexedDB`, or URL query strings.
- **`drafts`:** Unsent composer text and pending per-new-session model/effort selections keyed by `(contactId, sessionId | "new")`.
- **`readState`:** Last seen `entryId` / `updatedAt` per `(contactId, sessionId)` for computing unread outcome badges, plus scroll anchor offsets.
- **`uiSettings`:** Theme, avatar style, and optional custom HTTP proxy on desktop.

### 3.2 Ephemeral Remote Projections (Keyed by Request Epoch)
Every async read or SSE subscription carries an immutable `(contactId, sessionId, epoch)` tuple:
- **Opening a conversation:**
  1. Fetch `sessions.get(sessionId)` and the tail page `sessions.entries(sessionId, { limit: 50 })` in parallel so the newest turn renders immediately.
  2. Open `sessions.events(sessionId, { after: tailEntryId ?? "start" })` so FastAgent replays any entries committed between the REST read and stream attach (including on empty sessions where `tailEntryId` is absent), emits an initial `state` snapshot (hydrating in-flight `session.reply`, `activeTools`, and `interrupts`, since `delta` frames are live-only and not replayed), and then streams live `delta`, `entry`, `tool_started`, `tool_progress`, `interrupt_requested`, `interrupt_resolved`, `retrying`, `compaction_started`, `compaction_failed`, `state`, `done`, and `stream_error` events.
  3. Scrolling upward paginates older history via `sessions.entries(sessionId, { before: oldestEntryId, limit: 50 })` and prepends deduplicated entries by `entry.id`.
- **Reconnect & Hibernate Recovery:**
  - If an SSE connection drops or emits `stream_error` (laptop sleep, Wi-Fi handoff, or cloud runner scale-to-zero after parking on `awaiting_approval`), `kage` reconnects with `after: lastConfirmedEntryId ?? "start"` using bounded exponential backoff and refreshes `sessions.get(sessionId)` (hydrating in-flight output from the initial `state` snapshot).
  - When a session is `idle`, `awaiting_approval`, or `input_required`, closing the view detaches its SSE stream cleanly so cloud runners on `fastagent-cloud` can hibernate to `$0`.
- **Interrupt Resolution Idempotency:**
  - Every user click on **Approve**, **Deny**, or **Submit Input** mints a deterministic `IdempotencyKey` stored on the pending UI action until settled. Retrying after a network drop (or resolving an interrupt already resolved in another open tab, which returns `409 conflict`) reconciles cleanly by re-reading `sessions.get(sessionId)`.

---

## 4. Credential & Access Security

1. **Zero Provider OAuth Tokens on Client:** When an owner signs a cloud agent into Claude, ChatGPT, or an API-key provider, `kage` drives `connectAuth` (`/v1/auth/login`). The remote FastAgent instance executes the token exchange and stores the encrypted refresh token in its own SQLite/PostgreSQL store (`FASTAGENT_CREDENTIALS_KEY`). Multiple `kage` devices therefore share the cloud agent's login without OAuth refresh-token races.
2. **Strict External URL Validation:** `authUrl.url` and `deviceCode.verificationUri` values received from a remote instance are validated to require `https:` before opening in the system browser.
3. **Owner vs. Visitor Capability Separation:** Visitor contacts (`role: "visitor"`) omit both provider login controls (`/v1/auth/*`) and instance-wide usage calls (`agent.usage()` / `GET /v1/usage`, which `fastagent-cloud` refuses with `403 forbidden`), displaying only the visitor's own `session.usage`. They rely on the remote gateway (`fastagent-cloud` or reverse proxy) to scope `sessions.list` / `sessions.get` strictly to that visitor's own sessions and enforce share-policy restrictions on `forkFrom` and `sessions.create` / `sessions.update` overrides (`model`, `thinkingLevel`, `instructions`, `tools`, `maxSteps`).
