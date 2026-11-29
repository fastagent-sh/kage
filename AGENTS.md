# AGENTS.md

## Product matrix boundary

`kage` is the cross-platform thin client surface in a four-part orthogonal product matrix:

- **`kage` (this repository):** Pure cloud thin client (Web, macOS, mobile) speaking `@fastagent-sh/client` `Agent API` (`connectAgent`, `connectAuth`, `messages.resolve`) to cloud-deployed `fastagent` and `fastagent-cloud` instances — follow long runs with your laptop closed, approve parked actions or submit structured inputs from any device, and collaborate via visitor-isolated share links. Do not add embedded local `openAgent` runtimes, local `~/Agents/` project scaffolds, IDE/`ACP` stdio wrappers, second session stores, or third-party SaaS credential vaults here.
- **`fastagent`:** Open-source cloud agent runtime kernel, immutable `fastagent build` artifacts, server-grade `HarnessProvider` plugins (`pi-durable`, `dsh`), SQLite/PostgreSQL single-writer fenced state, and the canonical `Agent API`.
- **`fastagent-cloud`:** Managed serverless scale-to-zero hosting, visitor share-link ACL boundaries, R2 workspace persistence, and billing for compiled `fastagent` artifacts.
- **`duang`:** External data/SaaS capability catalog and team-scoped encrypted credential vault connected to cloud agents via standard remote HTTP `/mcp`.

## Product, authority, and transition status

`kage` treats deployed cloud agents as contacts: conversations, entries, pending interrupts, and usage belong exclusively to each remote FastAgent instance, never to a client-side transcript database.

- `README.md`: product positioning, cloud-client capabilities, and transition status.
- `docs/design.md`: product objects, contact types (owner vs. visitor), surfaces, and flows.
- `docs/interaction.md`: streaming, reconnect, approval/input resolution, and failure presentation.
- `docs/architecture.md`: client-only trust boundaries, `@fastagent-sh/client` integration, and state ownership.
- `docs/ui.md`: visual, typographic, avatar, and layout principles (`§` references enforced by renderer tests).
- `CONTRIBUTING.md`: GitHub, verification, review, and merge workflow.

**Honest status rule:** `README.md` and `docs/*.md` specify the cloud thin-client architecture. While `src/` still holds the legacy Week 1 Electron prototype pending the client-runtime code replacement, never claim unshipped Web/mobile or cloud-contact code is already implemented, and never add new features to the retired local `openAgent` path.

## Engineering & security boundaries

- **Zero local agent runtime:** Speak exclusively through `@fastagent-sh/client` (`connectAgent`, `connectAuth`) and `@fastagent-sh/client-agentcore` where applicable. Never import server-only `@fastagent-sh/fastagent` runtime modules into new client code.
- **No second transcript:** Drafts, unread markers, and scroll positions are local presentation state; sessions, entries, `PendingInterrupt` items, and `Usage` come from the remote `Agent API`. Keep late async reads scoped to `(contactId, sessionId, requestEpoch)` so switching contacts or sessions never leaks stale state.
- **Credential & token isolation:** Store endpoint API keys / visitor tokens only in OS Keychain on desktop/mobile; on Web, keep credentials behind a same-origin BFF (`HttpOnly; Secure; SameSite` cookies) or in memory for the active tab session only (never persist owner API keys in `localStorage`/`IndexedDB` or equate browser storage with OS Keychain). Provider OAuth sign-in (`connectAuth`) executes on the remote instance and persists in the instance's encrypted durable credential store — `kage` never stores provider OAuth refresh tokens locally.
- **Visitor safety:** Visitor share links must connect through a host-enforced visitor boundary (`fastagent-cloud` or reverse proxy); never expose an owner's instance-wide `FASTAGENT_API_KEY` in shareable links.
- **Clean cuts, zero legacy shims:** `kage` is pre-1.0. When replacing the legacy local prototype with the `@fastagent-sh/client` thin client, delete retired local-runtime modules cleanly rather than maintaining dual-mode shims.
- **Minimal comments:** Make names and types self-explanatory; comment only non-obvious constraints or invariants in 1-2 lines.

## Verification & collaboration

```bash
npm test
npm run build
```

Use a focused prefixed branch (`feat/`, `fix/`, `refactor/`, `docs/`, `chore/`, `ci/`, `test/`) and open a PR against `main`. Keep repository text and GitHub discussions in English. Report local verification results when opening a PR and merge only upon explicit maintainer confirmation.
