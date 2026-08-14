# hevy-trainer

Pipe Hevy workout data into Claude so a trainer chat on claude.ai can read training history
and write next week's programming back into the Hevy app.

**Read `PLAN.md` first.** It holds the full research, the verified API surface, the options that
were considered and rejected, and the concrete steps. This file is just the orientation.

> Personal context (deployment URLs, training data, the filled-in trainer profile) lives in
> `CLAUDE.local.md`, which is git-ignored. Read it if present.

## Context

The trainer conversation lives on **claude.ai web/mobile**, not in Claude Code, so it needs a
*remote* connector rather than a local stdio MCP server. This repo is the supporting data
pipeline, not the trainer itself. Hevy Pro is required for API access.

## Decisions already made — don't re-litigate without reason

- **Self-hosted** Cloudflare Worker on your own domain, not the hosted `mcp.hevy-mcp.dev`.
  Reason: the Hevy API key grants unscoped full read/write, so it shouldn't sit on a third
  party's server.
- **Deploy `chrisdoc/hevy-mcp` pinned to a tag, patching config only.** Its value is the OAuth 2.1
  implementation (dynamic client registration + RFC 9728 discovery) that makes claude.ai's
  custom-connector flow work. Writing a lean purpose-built Worker instead is a deliberate later
  decision, not a starting point. See PLAN.md → Step B for the config changes that are unavoidable.
- **Build the local sync repo** (raw session mirror + derived progression metrics), because a
  live connector can't cheaply give Claude a compact view of a year of training.
- TypeScript, to match the Worker toolchain.

## Hard rules

- `HEVY_API_KEY` lives in `.env`, git-ignored, and **never appears in a chat message, a commit,
  or a log line**. It is unscoped full read/write on the Hevy account. Don't open or read `.env`;
  an editor with that file open can leak it into a transcript as selection context.
- **Never commit training or health data.** `data/` is git-ignored in full.
- Store raw API responses verbatim; derive metrics in a separate pass. If the analysis is wrong
  it should be recomputable without re-fetching a year of history.
- `/v1/workouts` `pageSize` caps at **10**, and Hevy documents no rate limits — assume they
  exist and pace the backfill.
- `/v1/workouts/events?since=` reports **deletes as well as updates**. The local mirror must
  handle removals, not just upserts, or history silently corrupts.
- Grant the connector **read tools plus Create/Update Routine only**. Withhold Create/Update
  Workout so the trainer can never alter logged history, which is the one thing that cannot be
  reconstructed.

## Layout

| Path | Committed | Purpose |
|---|---|---|
| `PLAN.md` | yes | Research, API surface, execution steps |
| `project-instructions.template.md` | yes | Blank trainer profile to fill in |
| `.env.example` | yes | Shape of `.env` |
| `project-instructions.md` | **no** | Your filled-in trainer profile |
| `CLAUDE.local.md` | **no** | Your deployment details and training context |
| `data/` | **no** | Weight history, cleaned exports |
| `scripts/` | **no** | Local tooling, incl. the Apple Health export cleaner |
| `.env` | **no** | `HEVY_API_KEY` |

## State

- `PLAN.md` written. Steps 0, B and 2 complete. No sync code yet.
- Next code task: scaffold `src/client.ts`, `src/sync.ts`, `src/analyse.ts` per PLAN.md → Step C.
