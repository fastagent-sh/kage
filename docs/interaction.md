# Interaction

Behavioral, streaming, human-in-the-loop, and failure-handling rules for `kage`. [Product design](design.md) defines the surfaces, [architecture](architecture.md) defines state and transport boundaries, and [ui.md](ui.md) defines status tiers (§9).

---

## 1. Opening, Streaming & Multi-Device Continuity

- **Instant tail open:** Selecting a contact opens its last viewed conversation (or newest active/parked conversation). `kage` requests `sessions.get(id)` and `sessions.entries(id, { limit: 50 })` concurrently, renders the bottom of the conversation immediately without layout jump, and attaches `sessions.events(id, { after: lastEntryId ?? "start" })` so empty sessions do not miss entries committed before stream attach. On attach (and on reconnect after a drop or `stream_error`), the initial `state` snapshot hydrates in-flight `session.reply`, `session.activeTools`, and `session.interrupts` before appending live `delta` events.
- **Live end of a turn:** While `session.status === "running"`, the live tail shows one concise status line derived from `session.reply` and `session.activeTools` (active tool name + latest `tool_progress` line, streaming `delta` text/thinking, or quiet elapsed indicator). Once the `done` or `interrupt_requested` frame arrives, authoritative `Entry` records replace transient stream buffers.
- **Background & cross-device sync:** Runs initiated from `fastagent invoke --remote`, webhooks, cron schedules, or another `kage` device appear automatically via `sessions.list` / `sessions.events`. Unsent composer drafts stay bound to `(contactId, sessionId)` across navigation.

---

## 2. Human-in-the-Loop Interrupts (`awaiting_approval` & `input_required`)

1. **Parking:** When a turn emits `interrupt_requested` (or opens with `session.interrupts` non-empty), the contact row surfaces `needs approval` / `needs input` and the transcript focuses the pending interrupt card(s) at the live tail. Multiple concurrent tool interrupts in one round render in order; resolving one updates its card immediately (`Approved` / `Denied` / `Submitted`) while remaining items stay actionable until all are resolved and the turn resumes (`status: "running"`).
2. **Immediate async feedback:** Clicking **Approve**, **Deny**, or **Submit** immediately disables the card's controls with a pending spinner and calls `agent.messages.resolve({ sessionId, interruptId, resolution, idempotencyKey })`. Cold cloud instances on `fastagent-cloud` may take 1-3 seconds to wake and hydrate before streaming resumes; the card shows `Waking agent…` -> `Running tool…` so the user never wonders if the click registered.
3. **Validation & conflict recovery:**
   - Client-side form validation checks `interrupt.inputSchema` before sending; any server-side `400 invalid_request` highlights the offending field inline without losing typed values.
   - If another device or tab already resolved or canceled the interrupt (`409 conflict`), `kage` refreshes `sessions.get(sessionId)` and `sessions.entries`, transitioning the card cleanly to its settled state instead of showing a fatal error banner.
4. **Sending while parked:** While a session is `awaiting_approval` or `input_required`, the composer clearly indicates that a new message will be queued behind the pending approval (or the user can **Cancel turn** via `sessions.cancel` to abort the parked interrupt and start fresh).

---

## 3. Model Selection, Effort & Remote Provider Auth

- **Per-session agreement:** The model chip always reflects `session.model ?? info.defaultModel`. Changing the model or `thinkingLevel` calls `sessions.update(sessionId, { model, thinkingLevel })` while `session.status === "idle"`; whenever `session.status !== "idle"` (`running`, `awaiting_approval`, or `input_required`), the chip is disabled with *"Finish or stop the current turn to change model or effort"* so displayed and executing models never diverge. On a **Visitor** contact whose host share policy restricts or clamps `model` / `thinkingLevel` overrides, the chip renders as read-only rather than issuing rejected updates.
- **Empty model list (Owner vs. Visitor):**
  - On an **Owner** contact with no configured providers, the model picker offers **Connect a provider**, driving `connectAuth` (`auth.startLogin` -> browser `authUrl.url` / `deviceCode` or masked API-key prompt -> `auth.submitInput`) directly against the cloud instance.
  - On a **Visitor** contact whose host has no usable model, `kage` reports *"This shared agent has no model configured by its owner"* without exposing `/v1/auth/*` controls.

---

## 4. Failure Presentation & Recovery

Every failure preserves the server's `AgentError` (`code`, `message`, `retryable`) under **Technical details** while leading with plain human guidance and a direct recovery action ([ui.md](ui.md) §9b):

| Failure Condition | Primary Surface & Action |
| --- | --- |
| `401 unauthorized` / invalid API or share token | Contact strip/page: *"Access key rejected or revoked"* -> **Update key** (Owner) or **Ask owner for a new invite** (Visitor). |
| `403 forbidden` / visitor or share-policy restriction | Contact strip or inline card: *"This action isn't permitted by the agent's share policy"* -> degrade restricted controls (omit `/v1/auth/*` and instance-wide `/v1/usage`, lock disallowed `forkFrom` / model overrides) without breaking the active session, and offer **Ask owner for access** if needed. |
| `auth_required` / expired provider OAuth on turn | Inline turn error card -> **Reconnect provider** (opens `connectAuth` flow for that provider on Owner contacts). |
| `503 unavailable` / instance waking or held | Transient retryable status when `retryable: true`; manual **Retry** button without clearing the user's composer draft. |
| `unconfirmed` on `messages.send` or `messages.resolve` | Network dropped after request left client -> `kage` automatically reconciles using the stored `idempotencyKey` (`messages.get` / `messages.resolve` replay) before offering manual retry, preventing duplicate tool execution. |
| Failed turn after tool calls | Offers **Retry**, warning explicitly when tools already executed in the failed turn so the user confirms before re-running side-effecting work. |
