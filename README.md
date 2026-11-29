# kage

[![CI](https://github.com/fastagent-sh/kage/actions/workflows/ci.yml/badge.svg)](https://github.com/fastagent-sh/kage/actions/workflows/ci.yml)
[![CodeQL](https://github.com/fastagent-sh/kage/actions/workflows/codeql.yml/badge.svg)](https://github.com/fastagent-sh/kage/actions/workflows/codeql.yml)
[![license](https://img.shields.io/github/license/fastagent-sh/kage.svg)](LICENSE)
[![built on FastAgent](https://img.shields.io/badge/built%20on-FastAgent-0b7285.svg)](https://github.com/fastagent-sh/fastagent)

**The cross-platform cloud workbench for [FastAgent](https://github.com/fastagent-sh/fastagent) and [FastAgent Cloud](https://github.com/fastagent-sh/fastagent-cloud) instances.**

Connect to your deployed cloud agents like contacts, hand off long-running work and close your laptop, approve high-stakes tool calls or fill structured input requests from any device, and come back to clean, readable Markdown transcripts. `kage` speaks the standard `@fastagent-sh/client` `Agent API` over HTTPS/SSE — it embeds **zero local agent runtime** and maintains **zero second session database**.

<p align="center">
  <img src="docs/screenshots/reading-light.png" alt="kage: agent contacts in the sidebar beside a structured Markdown and code conversation" width="860">
</p>

> **Transition status:** `kage` has pivoted from an early macOS-only local runtime wrapper to a pure cloud thin client across Web, macOS, and mobile. The documentation in this repository specifies the v1 cloud-client architecture; `src/` currently retains the legacy Week 1 Electron UI prototype while the transport layer migrates from in-process `openAgent` to `@fastagent-sh/client` (`connectAgent` / `connectAuth`).

## Why kage

Cloud agents keep running on schedules, webhooks, and multi-step research loops whether your laptop is open or not — yet interacting with them through raw curl scripts, ephemeral terminal sessions, or chat-bot threads fragments long answers and makes human-in-the-loop approvals painful.

`kage` is the dedicated human surface for cloud-deployed FastAgent instances:

- **Agents as cloud contacts.** Connect self-hosted `fastagent start` endpoints, AWS Bedrock AgentCore deployments, or managed `fastagent-cloud` instances. Each contact row shows live status (`working`, `needs approval`, `needs input`, or latest output quote) and unread outcome counts.
- **Close your laptop; resume anywhere.** Runs execute in the cloud. Reopening `kage` on macOS, Web, or mobile fetches the latest `sessions.entries` page immediately and attaches `sessions.events` from the last entry cursor (`after: tailEntryId ?? "start"`), replaying committed entries, hydrating in-flight output from the initial `state` snapshot, and resuming live streaming.
- **First-class human-in-the-loop (`awaiting_approval` & `input_required`).** When a cloud agent parks on a `requiresApproval` tool or `api.requestInput({ prompt, schema })` (hibernating at `$0` compute on `fastagent-cloud`), `kage` renders an inline approval card or schema-validated form and wakes the turn via `messages.resolve`.
- **Steer, cancel, and branch.** Send a follow-up while a turn is running (`whenBusy: "steer"` or `"queue"`), stop active work (`sessions.cancel`), or fork a session (`sessions.create({ forkFrom })`) to explore another direction.
- **Per-session model, effort, and spend.** Pick from `info().models`, adjust `thinkingLevel` per conversation, and inspect live context-window occupancy (`contextUsage`) and cumulative token/cost `Usage`.
- **Remote provider sign-in (`/v1/auth/*`).** For personal cloud agents powered by Claude Pro/Max, ChatGPT, or API keys, `kage` drives remote OAuth and key setup via `connectAuth` so tokens live encrypted on the cloud instance (`FASTAGENT_CREDENTIALS_KEY`), never scattered across client devices.
- **Protected visitor sharing.** Connect to an agent someone shared via a `fastagent-cloud` visitor link — seeing only your own isolated conversations with zero access to owner credentials or other visitors' sessions.

## How it works

```text
kage UI (Web / macOS / Mobile) ── @fastagent-sh/client (HTTPS + SSE) ──▶ Cloud FastAgent / FastAgent Cloud
```

1. **One canonical contract:** Every screen is driven by `@fastagent-sh/client` (`info`, `sessions.*`, `messages.send`, `messages.stream`, `messages.resolve`) and, for owner contacts, `@fastagent-sh/client/auth` (`connectAuth`).
2. **Authoritative remote state:** Conversations, entries, pending interrupts, and token usage live in the remote instance's SQLite volume or fenced PostgreSQL database. `kage` stores only the user's contact list, secure endpoint credentials, unsent composer drafts, and read cursors.
3. **Orthogonal ecosystem:** External SaaS OAuth and progressive MCP tool discovery belong to [`duang`](https://github.com/fastagent-sh/duang); serverless hosting, R2 workspace persistence, and visitor ACLs belong to [`fastagent-cloud`](https://github.com/fastagent-sh/fastagent-cloud); the runtime kernel belongs to [`fastagent`](https://github.com/fastagent-sh/fastagent).

Read the full specifications:
- [Architecture](docs/architecture.md) — client boundaries, `@fastagent-sh/client` state synchronization, and credential security
- [Product design](docs/design.md) — cloud contacts, owner vs. visitor flows, approvals, and surfaces
- [Interaction](docs/interaction.md) — streaming, reconnect, interrupt resolution, and error recovery
- [Interface design](docs/ui.md) — typography, layout, status tiers, and visual tokens

## Known limitations

- **Migration in progress:** The repository's `src/` tree still runs the Week 1 macOS Electron prototype pinned to an earlier `@fastagent-sh/fastagent` build; replacing the Electron `openAgent` bridge with zero-Node `@fastagent-sh/client` (`connectAgent` / `connectAuth`), inline `messages.resolve` approval cards, and Web/mobile targets is the active next implementation milestone.
- Desktop builds in `dist/` are currently unsigned macOS Apple silicon (`arm64`) artifacts without auto-update.
- File/image upload in the composer and push notifications for `awaiting_approval` / `input_required` events on mobile are specified in [Product design](docs/design.md) and not yet implemented.

## Development

```bash
npm ci
npm test              # unit and UI token tests
npm run build         # TypeScript check + bundle build
npm run dev           # launch development workbench
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for the branch, verification, and PR workflow, and [SECURITY.md](SECURITY.md) for private vulnerability disclosure.

## License

[MIT](LICENSE). Bundled fonts are under the SIL Open Font License (`src/renderer/fonts/OFL-*.txt`); provider logos are LobeHub's (`src/renderer/provider-logos/LICENSE`); avatar styles are DiceBear's.
