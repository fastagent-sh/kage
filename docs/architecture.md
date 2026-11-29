# Architecture

`kage` is a pure thin client for cloud-deployed [FastAgent](https://github.com/fastagent-sh/fastagent) and [FastAgent Cloud](https://github.com/fastagent-sh/fastagent-cloud) instances. [Product design](design.md) defines the user objects and flows, [Interaction](interaction.md) specifies streaming and error behavior, and [Interface design](ui.md) governs layout and visual tokens.

> **Implementation note:** This document specifies the v1 cloud thin-client architecture. Legacy in-process `openAgent` Electron modules in `src/main/` are scheduled for clean removal as the client transport moves onto `@fastagent-sh/client`.

---

## 1. System Boundary

```text
┌──────────────────────────────────────────────────────────┐
│ kage Client (Web SPA / macOS Shell / Mobile Shell)       │
│  - Contact & token store (Keychain / Secure Storage)     │
│  - Ephemeral view store (drafts, scroll, unread cursors) │
│  - @fastagent-sh/client (connectAgent, connectAuth)      │
└────────────────────────────┬─────────────────────────────┘
                             │ HTTPS + Server-Sent Events (/v1/*)
                             ▼
┌──────────────────────────────────────────────────────────┐
│ Cloud FastAgent Endpoint                                 │
│  - Self-hosted `fastagent start` / embedded `openAgent`  │
│  - AWS Bedrock AgentCore (@fastagent-sh/client-agentcore)│
│  - FastAgent Cloud Edge Gateway (Owner or Visitor ACL)   │
└──────────────────────────────────────────────────────────┘
```

- **Zero embedded runtime:** `kage` never executes agent loops, spawns MCP servers, runs local `bash` tools, or opens `agent.sqlite` files. All compute and tool sandboxing happen on the remote FastAgent instance.
- **Zero second session store:** Remote FastAgent instances own `Session`, `Message`, `Entry`, `PendingInterrupt`, and `Usage`. `kage` never mirrors transcripts into a local SQLite/IndexedDB database that could drift from the server.

---

## 2. Transport & Client SDK Layer

`kage` communicates exclusively through zero-Node-dependency client packages from the `fastagent` workspace:

| Capability | SDK Entry | Endpoints Used |
| --- | --- | --- |
| Agent metadata, models, commands, tools | `connectAgent(url, { apiKey, fetch })` (`@fastagent-sh/client`) | `GET /v1/info` |
| Session lifecycle, pagination, fork, cancel | `agent.sessions.*` | `/v1/sessions`, `/v1/sessions/:id/entries`, `/v1/sessions/:id/cancel` |
| Live session & turn event streams | `agent.sessions.events`, `agent.messages.stream` | `GET /v1/sessions/:id/events?after=...`, `POST /v1/sessions/:id/messages` (SSE) |
| Human-in-the-loop approval & structured input | `agent.messages.resolve` | `POST /v1/sessions/:id/interrupts/:interruptId/resolve` |
| Remote provider OAuth & API-key setup (Owner only) | `connectAuth(url, { apiKey, fetch })` (`@fastagent-sh/client/auth`) | `/v1/auth/providers`, `/v1/auth/login/*` |
| AWS AgentCore SigV4 transport (optional) | `connectAgentCore` (`@fastagent-sh/client-agentcore`) | Signed AgentCore HTTPS invocations |

On desktop (macOS Electron/Tauri) and mobile, the native shell provides only:
1. OS Keychain storage for contact API keys / share tokens,
2. System browser launching (`https:` only) and optional loopback OAuth redirect capture during `connectAuth` flows,
3. Native window chrome, badge counts, and OS notifications.

---

## 3. State Ownership & Epoch Scoping

Client state is a plain TypeScript store consumed by React via `useSyncExternalStore`, partitioned into two strict tiers:

### 3.1 Persisted Local Client State (Small, Bounded)
- **`contacts`:** Ordered list of connected remote agents `{ contactId, label, url, role: "owner" | "visitor", transport: "http" | "agentcore", avatarStyle?, lastSessionId? }`. Secret bearer tokens (`apiKey` or `vis_...` visitor token) live in Keychain / secure credential storage keyed by `contactId`, never in plaintext JSON or URL query strings.
- **`drafts`:** Unsent composer text and pending per-new-session model/effort selections keyed by `(contactId, sessionId | "new")`.
- **`readState`:** Last seen `entryId` / `updatedAt` per `(contactId, sessionId)` for computing unread outcome badges, plus scroll anchor offsets.
- **`uiSettings`:** Theme, avatar style, and optional custom HTTP proxy on desktop.

### 3.2 Ephemeral Remote Projections (Keyed by Request Epoch)
Every async read or SSE subscription carries an immutable `(contactId, sessionId, epoch)` tuple:
- **Opening a conversation:**
  1. Fetch `sessions.get(sessionId)` and the tail page `sessions.entries(sessionId, { limit: 50 })` in parallel so the newest turn renders immediately.
  2. Open `sessions.events(sessionId, { after: tailEntryId })` so FastAgent replays any entries committed between the REST read and stream attach, then streams live `delta`, `entry`, `tool_progress`, `interrupt_requested`, `interrupt_resolved`, `state`, and `done` events.
  3. Scrolling upward paginates older history via `sessions.entries(sessionId, { before: oldestEntryId, limit: 50 })` and prepends deduplicated entries by `entry.id`.
- **Reconnect & Hibernate Recovery:**
  - If an SSE connection drops (laptop sleep, Wi-Fi handoff, or cloud runner scale-to-zero after parking on `awaiting_approval`), `kage` reconnects with `after: lastConfirmedEntryId` using bounded exponential backoff and refreshes `sessions.get(sessionId)`.
  - When a session is `idle`, `awaiting_approval`, or `input_required`, closing the view detaches its SSE stream cleanly so cloud runners on `fastagent-cloud` can hibernate to `$0`.
- **Interrupt Resolution Idempotency:**
  - Every user click on **Approve**, **Deny**, or **Submit Input** mints a deterministic `IdempotencyKey` stored on the pending UI action until settled. Retrying after a network drop (or resolving an interrupt already resolved in another open tab, which returns `409 conflict`) reconciles cleanly by re-reading `sessions.get(sessionId)`.

---

## 4. Credential & Access Security

1. **Zero Provider OAuth Tokens on Client:** When an owner signs a cloud agent into Claude, ChatGPT, or an API-key provider, `kage` drives `connectAuth` (`/v1/auth/login`). The remote FastAgent instance executes the token exchange and stores the encrypted refresh token in its own SQLite/PostgreSQL store (`FASTAGENT_CREDENTIALS_KEY`). Multiple `kage` devices therefore share the cloud agent's login without OAuth refresh-token races.
2. **Strict External URL Validation:** `authUrl` and `deviceCode.verificationUri` values received from a remote instance are validated to require `https:` before opening in the system browser.
3. **Owner vs. Visitor Capability Separation:** Visitor contacts (`role: "visitor"`) omit provider login controls (`/v1/auth/*`) and rely on the remote gateway (`fastagent-cloud`) to scope `sessions.list` and `sessions.get` strictly to that visitor's own sessions.
