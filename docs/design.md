# Product design

Product objects, contact roles, surfaces, and user flows for `kage`, the cross-platform cloud thin client for [FastAgent](https://github.com/fastagent-sh/fastagent) and [FastAgent Cloud](https://github.com/fastagent-sh/fastagent-cloud). [README.md](../README.md) covers product positioning, [interaction.md](interaction.md) defines streaming, interrupt, and failure behavior, [architecture.md](architecture.md) owns transport, state, and security boundaries, and [ui.md](ui.md) governs visual principles and tokens.

> **Transition status:** This document specifies the v1 cloud thin-client design. The `src/` tree currently retains the legacy Week 1 macOS Electron prototype built on an in-process `openAgent` runtime; cloud contacts, inline `messages.resolve` interrupt cards, Web/mobile targets, composer file/image uploads, and mobile push notifications are specified here and not yet implemented.

---

## 1. Product Objects

`kage` treats deployed cloud agents as contacts. All durable conversation history, pending approvals, and usage totals live on the remote FastAgent instance—never in a second local transcript database.

| Object | Owner & Meaning |
| --- | --- |
| **Cloud Agent (Contact)** | One remote FastAgent instance (self-hosted `fastagent start`, AWS Bedrock AgentCore runtime, or `fastagent-cloud` deployment) exposed through the `Agent API`. Shown as a single contact row in the sidebar. |
| **Session (Conversation)** | One durable conversation inside a remote instance (`Session`), with its own `status` (`idle`, `running`, `awaiting_approval`, `input_required`), history (`Entry[]`), settings (`model`, `thinkingLevel`, `instructions`, `tools`, `maxSteps`), `contextUsage`, and cumulative `usage`. |
| **Turn (Run)** | One user `Message` and the agent's work to settle it (`completed`, `incomplete`, `failed`, or `canceled`). Stopping a turn (`sessions.cancel`) halts further work without undoing completed tool calls. |
| **Pending Interrupt** | A durable human-in-the-loop pause (`PendingInterrupt`) where a turn parks at `awaiting_approval` (a `requiresApproval` tool call) or `input_required` (`api.requestInput` with a JSON Schema) until resolved via `messages.resolve`. |
| **Share Access (Visitor Link)** | A host-enforced, revocable visitor credential (such as a `fastagent-cloud` `vis_...` share token) granting isolated access to a shared agent without exposing the owner's API key, provider logins, or other people's sessions. |
| **Usage** | Cumulative token and cost accounting reported by the remote instance (`Session.usage` per conversation; instance-wide `agent.usage()` for owners only). |

---

## 2. Contact Types: Owner vs. Visitor

An agent contact in `kage` has one of two roles, determined by its credential and gateway boundary:

| Capability | Owner Contact | Visitor Contact |
| --- | --- | --- |
| **Connection** | Self-hosted `fastagent start` (native shell or CORS/BFF gateway), AWS Bedrock AgentCore (native shell or BFF), or `fastagent-cloud` owner endpoint | Host-enforced visitor gateway (`fastagent-cloud` or reverse proxy) with a revocable visitor token |
| **Session visibility** | All sessions on the instance (`sessions.list`), including runs triggered by CLI, webhooks, or schedules | Strictly the visitor's own sessions as filtered by the remote gateway |
| **Model & effort settings** | Full `sessions.create` / `sessions.update` control across `info().models` and `thinkingLevels` | Subject to host share policy (overrides may be clamped or read-only) |
| **Session branching (`forkFrom`)** | Allowed | Allowed only when permitted by the host share policy |
| **Usage visibility** | Per-session `session.usage` and instance-wide `agent.usage()` (`GET /v1/usage`) | Per-session `session.usage` only (instance-wide `/v1/usage` is refused `403 forbidden`) |
| **Remote provider sign-in (`/v1/auth/*`)** | Available via `connectAuth` (OAuth or API keys stored encrypted on the remote instance) | Hidden and refused (`403 forbidden`) |

---

## The workbench

The primary surface pairs a quiet contact roster with an opaque, readable conversation column ([ui.md](ui.md) §1). Conversations live one level down under their contact so the roster stays a list of agents rather than a flat chat archive.

```text
┌ Contacts ──────────────────┬ Conversation / Result ─────────────────────┐
│ My agents (Owner)          │ Contact · Session picker                   │
│   status / unread / quote  │                                            │
│                            │ Readable Markdown transcript               │
│ Shared with me (Visitor)   │  - expandable tool traces                  │
│   status / unread / quote  │  - inline approval / input interrupt cards │
│                            │  - live tail status while running          │
│                            │                                            │
│ Settings                   │ Composer · Model & effort · steer / cancel │
└────────────────────────────┴────────────────────────────────────────────┘
                       optional detail view on demand
```

- **Contact roster:** Groups **My agents** (owner contacts) separately from **Shared with me** (visitor contacts). Each row shows live urgency only when it matters ([ui.md](ui.md) §9): `needs approval`, `needs input`, `working`, or the latest settled quote plus unread outcome count.
- **Session switcher:** Lives in the active contact's header so parallel conversations (interactive sessions, forked branches, and background webhook/schedule runs on owner contacts) stay visible without cluttering the top-level roster.
- **Reading column:** Starts with the agent's description and optional `info().starters` on an empty session, then becomes a clean Markdown record of prompts, answers, collapsed tool work, and turn outcomes. Recovered tool errors remain quiet when folded and read as `failed` when expanded; turn failures and unresolved interrupts stay prominent.
- **Inline interrupt cards:** When a turn parks on `awaiting_approval` or `input_required`, approval cards (tool summary, safe argument preview, **Approve** / **Deny** with optional reason) or schema-driven input forms render directly at the live tail so the human sees full surrounding context before acting.
- **Composer:** Holds per-`(contactId, sessionId)` drafts, model and `thinkingLevel` pickers (locked while `session.status !== "idle"`), and controls to send, steer/queue during active work, or cancel a running/parked turn.
- **Optional detail view:** Opens on demand for the active contact. Owners see loaded metadata (`info()`: program name, models, commands, tools), connection status, and instance/session usage; visitors see public metadata and their own session usage. `kage` does not include an in-app code editor or remote filesystem browser.

---

## 3. Core Flows

1. **Connect a cloud contact:**
   - **Owner:** Adds an HTTP endpoint (`url` + bearer key in OS Keychain on desktop/mobile, or through a same-origin BFF / `fastagent-cloud` session on Web) or an AWS Bedrock AgentCore target (`runtimeArn`, `agentCoreSessionId`, optional `qualifier` via native AWS credentials). `kage` verifies connectivity with `agent.info()` before saving.
   - **Visitor:** Opens a share link or pastes a visitor endpoint + share token. `kage` validates `agent.info()` without requesting `/v1/auth/*` or `/v1/usage` and adds the contact under **Shared with me**.
2. **Hand off long work and return anywhere:**
   - The user starts a turn and closes the laptop or switches devices. Execution continues on the remote instance.
   - Reopening `kage` on desktop, Web, or mobile loads the latest `sessions.entries` tail, attaches `sessions.events` from the last entry cursor (`after: tailEntryId ?? "start"`), hydrates any in-flight `state` snapshot, and resumes live updates.
3. **Approve or supply structured input:**
   - A parked turn raises `needs approval` or `needs input` on the contact row and opens an inline card in the transcript.
   - Submitting **Approve**, **Deny**, or a validated form calls `agent.messages.resolve` with a deterministic `idempotencyKey`, waking hibernated `fastagent-cloud` runners and resuming the turn seamlessly.
4. **Steer, cancel, or branch:**
   - While a turn runs, the user can send a steering or queued follow-up (`whenBusy: "steer"` or `"queue"`) or halt work via `sessions.cancel`.
   - From any settled point in a conversation (where permitted by role/share policy), the user can branch via `sessions.create({ forkFrom })`.
5. **Configure remote model providers (Owner only):**
   - From Settings or an empty model picker (**Connect a provider**), an owner drives `connectAuth` (`/v1/auth/login`) for OAuth (system browser `https:` URL or device code) or masked API keys. Credentials are exchanged and stored encrypted on the remote instance, immediately usable across all the owner's `kage` devices.

---

## 4. Planned Capabilities (Not Yet Implemented)

The following capabilities are part of the v1/v1.x cloud-client specification and remain unimplemented while `src/` transitions off the legacy Electron prototype:

- **Cloud transport & multi-platform shells:** Replacing the legacy local `openAgent` Electron bridge with `@fastagent-sh/client` (`connectAgent`, `connectAuth`), inline `messages.resolve` interrupt UI, Web SPA (via `fastagent-cloud` or a same-origin BFF/gateway), and mobile native shells.
- **Composer file & image attachments:** Attaching images in the composer as `ImagePart` payloads on `messages.send` / `messages.stream` and rendering persisted `ImageRef` entries via `sessions.attachment(sessionId, ref)`.
- **Mobile push notifications:** Delivering OS push alerts when a subscribed session enters `awaiting_approval` or `input_required` (and optionally when a long background run settles), deep-linking straight to the parked interrupt card.

---

## 5. Explicit Non-Goals

In line with the orthogonal four-product matrix ([AGENTS.md](../AGENTS.md)):

- No embedded local `openAgent` runtime, local `~/Agents/` project scaffolding, or IDE/`ACP` stdio wrappers.
- No second client-side transcript database or offline transcript sync engine.
- No third-party SaaS OAuth catalog or team credential vault (owned by `duang`).
- No built-in code editor, Git client, general remote file manager, or native multi-human group chat (external channels such as Slack, Feishu, and Telegram already serve group threads).
