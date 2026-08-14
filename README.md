# hevy-trainer

Wire your [Hevy](https://www.hevyapp.com/) training log into a Claude conversation, so a coaching
chat can read your actual history and write next week's programming back into the app.

This repo is the supporting scaffolding: research notes, a Cloudflare Worker deployment recipe,
and a trainer-instructions template. The coach itself is a Claude Project, not code.

## Why this exists

Hevy has a real public REST API included with Hevy Pro, and Claude can reach it through a custom
connector. Two things make that less turnkey than it sounds:

1. **The trainer chat lives on claude.ai, not in a local tool**, so it needs a *remote* MCP server.
   Self-hosting one keeps your API key on infrastructure you control. The Hevy key is unscoped
   full read/write with no way to restrict it.
2. **Access alone is not coaching.** A connector answers questions about last week. Continuity,
   knowing your goals, your constraints and what you keep getting wrong, comes from the Project
   instructions. That's what most of the effort here goes into.

## What's in here

| Path | Purpose |
|---|---|
| `PLAN.md` | Research, verified API surface, options considered and rejected, execution steps |
| `project-instructions.template.md` | Trainer profile template to fill in |
| `.env.example` | Shape of `.env` |

Personal files (`.env`, `data/`, your filled-in `project-instructions.md`, `CLAUDE.local.md`) are
git-ignored by design.

## Getting started

1. **Get a Hevy API key** at <https://hevy.com/settings?developer> (needs Hevy Pro). Put it in
   `.env` as `HEVY_API_KEY=...`. Verify with a single request to `/v1/workouts/count`.
2. **Deploy the connector.** Follow `PLAN.md` → Step B. It deploys
   [`chrisdoc/hevy-mcp`](https://github.com/chrisdoc/hevy-mcp) to your own Cloudflare Worker,
   pinned to a tag. The OAuth 2.1 layer that makes claude.ai's custom-connector flow work
   activates automatically from a KV binding.
3. **Add the connector** in claude.ai under Settings → Connectors, then enable it per conversation
   via the **+** button in the composer. There is no project-level toggle.
4. **Build the Project.** Copy `project-instructions.template.md` to `project-instructions.md`,
   fill it in, and paste it into a Claude Project alongside your history exports.

## Connector permissions

Grant read tools plus **Create/Update Routine**. Withhold **Create/Update Workout**.

Your logged history is the one thing that cannot be reconstructed, and every trend the coach
reports depends on it being an accurate record of what you actually lifted. There is no reason to
let an assistant write to it when you log in the app yourself.

## Notes worth knowing

- `/v1/workouts` caps `pageSize` at **10**, and Hevy documents no rate limits. Assume they exist.
- `/v1/workouts/events?since=` reports **deletes as well as updates**. A local mirror that only
  upserts will silently corrupt.
- If your history spans more than one app, exercise names will not match across exports, or even
  within one. Normalising them is real work, not a detail.

## Credit

The connector is [`chrisdoc/hevy-mcp`](https://github.com/chrisdoc/hevy-mcp) (MIT), deployed
unmodified apart from account-specific config. This repo doesn't fork or vendor it.
