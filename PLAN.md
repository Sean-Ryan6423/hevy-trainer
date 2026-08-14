# Hevy → Claude training log: research + plan

Research date: 2026-08-14

## The short version

You do **not** need to upload sessions manually. Hevy has a real public REST API included
with Hevy Pro, and Claude can talk to it directly via a **custom connector** (remote MCP
server). Once that is wired up, your trainer chat can read your workout history on demand
*and write next week's routine back into the Hevy app on your phone*.

The "Hevy connector" you heard about is two different things:

- **HevyGPT** — an official Hevy *custom GPT*, ChatGPT-only. Not usable from Claude.
  (Repo: `github.com/hevyapp/hevy-gpt` — it's just a GPT config wrapping the same public API.)
- **hevy-mcp** — a third-party open-source MCP server (MIT) that wraps the same API for
  Claude/Cursor/Claude Code. This is the Claude-side equivalent, and it's the better one:
  it exposes read *and* write, not just routine creation.

Both sit on top of the identical public API, so nothing is locked to ChatGPT.

## What the Hevy API actually gives you

- Base URL: `https://api.hevyapp.com/v1`
- Auth: `api-key: <uuid>` HTTP header. Key from **https://hevy.com/settings?developer**
  (requires active Hevy Pro — you have it).
- Spec: `https://api.hevyapp.com/docs.json` (OpenAPI 3.0, human view at `/docs/`).

Endpoints confirmed from the live spec:

| Method | Path | Notes |
|---|---|---|
| GET | `/workouts` | paginated, `pageSize` **max 10** |
| POST | `/workouts` | log a session programmatically |
| GET | `/workouts/count` | total sessions on account |
| GET | `/workouts/events?since=` | **incremental sync** — updates + deletes since a timestamp |
| GET/PUT | `/workouts/{id}` | full detail / edit |
| GET | `/user/info` | account info |
| GET/POST | `/routines`, GET/PUT `/routines/{id}` | **create/update programs** |
| GET/POST | `/routine_folders`, GET `/routine_folders/{id}` | organise programs |
| GET/POST | `/exercise_templates`, GET `/exercise_templates/{id}` | catalog + custom exercises |
| GET | `/exercise_history/{templateId}?start_date&end_date` | per-exercise history — the progression endpoint |
| GET/POST | `/body_measurements`, GET/PUT `/body_measurements/{date}` | weight/bodyfat/etc. |

Two things worth flagging:

1. **`pageSize` maxes out at 10.** A year of 4x/week training is ~200 sessions = ~20 requests
   for a full backfill. Fine once; not something to redo every chat. That's what
   `/workouts/events?since=` exists for — cheap incremental catch-up.
2. **Rate limits are undocumented.** Not in the spec, not in the docs. Assume they exist,
   backfill politely (small delay between pages), cache locally.

## DECIDED PATH (2026-08-14)

- Trainer chat lives on **claude.ai web/mobile** → needs a remote connector.
- **Self-hosted** Cloudflare Worker on your own domain → your API key never leaves your infra.
- **Build the local sync repo** (Phase 3) as well.

So: Options **B + C** below. Concrete steps in "Execution" at the bottom.

## Options, ranked

### Option A — Hosted third-party connector (zero code, ~10 minutes)

Add `https://mcp.hevy-mcp.dev/mcp` as a custom connector in claude.ai
(Settings → Connectors → Add custom connector). Browser OAuth sign-in, no install.
Third-party, MIT-licensed, ~400 stars, actively developed — **but not affiliated with Hevy,
and your Hevy API key (full read/write on your account) is held by someone else's server.**

Best as a same-day proof that the whole idea works.

### Option B — Self-hosted connector on your own domain (recommended end state)

Same open-source server, deployed to *your* Cloudflare Worker:
`npx wrangler deploy` gives you a `*.workers.dev` HTTPS URL, and you can point the domain
you already own at it. Your key stays in your own Worker secret. Free tier is far more than
enough for personal use. This is where that unused URL earns its keep.

Cost: an hour of setup, a Cloudflare account, and you own the whole path.

### Option C — Local sync repo (complements A or B, doesn't replace it)

A small script in this directory that pulls your history into versioned JSON/markdown:

```
hevy-trainer/
  data/workouts/          # one file per session, git-tracked
  data/snapshots/         # e1RM + volume per exercise over time
  scripts/sync.ts         # full backfill, then /workouts/events?since= incremental
```

Why bother when the connector exists: the connector answers questions *live*, but it can't
give Claude a compact, pre-computed view of 12 months of progression without burning a lot of
context on raw JSON. A nightly sync that derives per-exercise trends (best set, estimated 1RM,
weekly tonnage) turns "analyse my squat progress" from 20 API calls into one file read. It also
means you own your data if Hevy or the API ever goes away, and git history gives you a free
audit trail of every session.

### Option D — Claude Code only (stdio MCP, 5 minutes, no hosting)

`claude mcp add hevy -e HEVY_API_KEY=... -- npx -y hevy-mcp`

Instant, private, no deployment — but only works *here*, in Claude Code on this machine.
Your trainer chat on claude.ai/mobile won't see it. Good for building and testing Option C.

## Recommended sequence

**Phase 0 — Get the key and prove it works (10 min).**
Generate the key at hevy.com/settings?developer. Verify with a single curl against
`/v1/workouts/count`. Store it in `.env` (git-ignored) — never in a chat message, never committed.

**Phase 1 — Wire up the trainer chat (same day).**
Pick A or B. If you want it working tonight, do A and plan to migrate. If you'd rather not hand
your key to a third party at all, go straight to B.

**Phase 2 — Set up the Claude Project (30 min, no code).**
The connector gives Claude *access*; a Project gives it *continuity*. Create a "Training" Project
on claude.ai, attach the connector, and write project instructions covering your goals, injury
history, equipment, programming preferences, and how you want progress reported. Without this,
every new chat starts from zero regardless of how good the data access is.

**Phase 3 — Local sync + progression analysis (a few hours, this directory).**
Build Option C. Backfill once, then incremental via `/workouts/events`. Derive the metrics that
actually drive programming decisions: estimated 1RM per lift, weekly tonnage per muscle group,
session frequency, stalled-lift detection.

**Phase 4 — Close the loop (optional).**
Have the trainer chat push next week's program back as a Hevy routine via `POST /routines`,
so it lands in the app before you get to the gym.

## Execution

### Blockers — only you can do these

1. **Generate the Hevy API key** at https://hevy.com/settings?developer.
   Put it in `hevy-trainer/.env` as `HEVY_API_KEY=...`. Do **not** paste it into chat.
   It grants full read/write on your Hevy account and there's no scoping.
2. **Cloudflare account** (free tier) with your domain added, and `npx wrangler login` done.

### Step B — self-hosted Worker ✅ DONE 2026-08-14

**Deployed and live at `https://hevy.yourdomain.com/mcp`**, running `chrisdoc/hevy-mcp` pinned to
**v3.4.1**, cloned to `../hevy-mcp` (deliberately outside this repo).

What actually happened, versus what this section predicted:

- **Not an nx monorepo.** v3.4.1 is a plain npm project with a static `wrangler.jsonc`. Deploy is
  `npm run worker:deploy`, validate with `npm run worker:dry-run`. No `mise`, no generated config.
- **The config had to be edited**, contrary to "deploy it unmodified". `wrangler.jsonc` ships the
  maintainer's own KV namespace id, so it must be replaced with your own from
  `npx wrangler kv namespace create OAUTH_KV`. A `routes` entry with `custom_domain: true` was
  added for `hevy.yourdomain.com`. Config only — the OAuth code is untouched, so the spirit holds.
- **`MCP_ALLOWED_ORIGINS` defaults to *no* browser origins**, not to an allowlist containing
  claude.ai as claimed below. It turned out not to matter: Anthropic's MCP calls are server-side
  and carry no `Origin`, and the `/authorize` page is same-origin. Set it only if CORS errors appear.
- **The OAuth 2.1 layer activates purely from the `OAUTH_KV` binding.** Discovery, dynamic client
  registration and PKCE all worked against claude.ai first try.

Gotcha worth remembering: a brand-new custom-domain record gets negatively cached by local
resolvers. `nslookup` against 1.1.1.1 succeeded while the local router returned NXDOMAIN
for ~30 minutes (the zone's SOA default TTL). Nothing was wrong with the deploy.

Historical note, kept because the reasoning still applies to future upgrades:

**Recommendation: deploy it unmodified, pinned to a tag. Do not fork or patch it.** The valuable
part is its OAuth 2.1 implementation — dynamic client registration plus RFC 9728 discovery, which
is what makes claude.ai's "Add custom connector" flow work at all. That's the genuinely hard piece
to write yourself, and it's already done and tested. If we ever outgrow it, writing a small
purpose-built Worker is a deliberate later decision, not the starting point.

```bash
git clone https://github.com/chrisdoc/hevy-mcp && cd hevy-mcp
npm install
npx wrangler login
npx wrangler kv namespace create OAUTH_KV      # note the returned namespace id
```

Then set, in `.env`:

| Variable | Value |
|---|---|
| `CLOUDFLARE_WORKER_NAME` | e.g. `hevy-mcp` |
| `CLOUDFLARE_OAUTH_KV_NAMESPACE_ID` | id from the command above |
| `CLOUDFLARE_WORKER_ROUTE` | your domain, e.g. `hevy.yourdomain.com/*` |

Deploy with `npx nx run repository:worker:deploy`
(wraps `wrangler deploy --x-new-config --env production`).
Validate the bundle first with `npm run worker:dry-run`.

Then in claude.ai: **Settings → Connectors → Add custom connector →**
`https://hevy.yourdomain.com/mcp`, and complete the browser OAuth sign-in, which is where you
hand your Hevy key to *your own* Worker (encrypted into your KV namespace).

Note: the Worker validates browser `Origin` against a default allowlist that already includes
claude.ai, so no `MCP_ALLOWED_ORIGINS` override is needed for our case.

### Step C — local sync repo (this directory)

TypeScript, to match the Worker toolchain.

```
hevy-trainer/
  .env                    # HEVY_API_KEY — git-ignored, never committed
  src/client.ts           # thin typed wrapper over api.hevyapp.com/v1
  src/sync.ts             # backfill (pageSize=10) then incremental via /workouts/events?since=
  src/analyse.ts          # derived metrics
  data/workouts/*.json    # one file per session, git-tracked
  data/state.json         # last sync cursor
```

Derived metrics worth computing (these are what actually drive programming decisions):
estimated 1RM per lift over time, weekly tonnage per muscle group, session frequency,
and stalled-lift detection (no e1RM progress in N weeks).

Design notes carried over from the research:
- Backfill respects `pageSize` max 10 and inserts a small delay between pages — rate limits
  are undocumented, so assume they exist.
- Incremental sync uses `/workouts/events?since=`, which reports **deletes as well as updates**,
  so the local mirror must handle removals, not just upserts.
- Store raw API responses verbatim; derive metrics separately. If we get the analysis wrong we
  can recompute without re-fetching a year of history.

### Step 2 — Claude Project (do this once B works, no code)

Create a "Training" Project on claude.ai, attach the connector, and write project instructions
covering goals, injury history, available equipment, programming preferences, and how you want
progress reported. The connector supplies data; the Project supplies continuity. Skipping this
is the most common way a setup like this ends up feeling useless despite working perfectly.

## Sources

- Hevy OpenAPI spec — https://api.hevyapp.com/docs.json
- Hevy API docs — https://api.hevyapp.com/docs/
- API key — https://hevy.com/settings?developer
- hevy-mcp (server) — https://github.com/chrisdoc/hevy-mcp
- hevy-mcp hosted — https://hevy-mcp.dev/
- HevyGPT (ChatGPT-only) — https://www.hevyapp.com/features/hevy-gpt/ · https://github.com/hevyapp/hevy-gpt
- Claude custom connectors — https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp
