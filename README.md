# tricoach-db

Tiny self-hosted REST API over a single SQLite file. Runs the data layer for [tri-coach](https://github.com/Arthurpfz/tri-coach), an AI-powered triathlon coaching system that talks to it from n8n workflows.

Built to replace a managed Airtable base after the upstream account got blocked. Single-writer, low-volume, low-latency, no ops — SQLite is the right tool here.

```
n8n workflows  ──HTTP──>  tricoach-db (Express + better-sqlite3)  ──>  tricoach.db (SQLite, WAL)
```

## Why this exists

The previous setup used Airtable as a database. Two problems:

1. The Airtable PAT got blocked at the account level — workflows started failing silently.
2. $30/month for one row of athlete config and a handful of weekly plans is silly.

Postgres + a managed host would also be silly for a single-athlete, single-writer workload. SQLite + Express in a Docker container on an existing VPS gets the job done in ~250 lines and zero recurring cost.

The API response shape mirrors the original Airtable field names (e.g. `Name`, `Race Name`, `Training Phase`, `Monday`–`Sunday`), so the n8n workflows that consume it didn't need to change a single expression — `$json["Training Phase"]` still works. The migration was an HTTP-node swap, nothing else.

## What's inside

| File | Purpose |
|---|---|
| `server.js` | Express app — auth middleware, routes for athletes / weekly plans / sessions |
| `schema.sql` | Three tables: `athletes`, `weekly_plans`, `sessions` (with WAL + foreign keys on) |
| `Dockerfile` | `node:20-alpine` + native build deps for `better-sqlite3` |
| `docker-compose.yml` | One service, named volume for the DB file |
| `.env.example` | Required env vars |

## API

Base URL: whatever you put it behind. Auth: `X-API-Key` header on every request.

| Method | Path | Notes |
|---|---|---|
| `GET` | `/health` | Liveness ping |
| `GET` | `/athletes` | List all |
| `GET` | `/athletes/:id` | One athlete |
| `PUT` | `/athletes/:id` | Update allowed fields (e.g. OAuth token rotation, last-coached date) |
| `GET` | `/weekly-plans?athlete_id=&week_start_date=` | Lookup by week, or all plans for the athlete |
| `GET` | `/weekly-plans/latest?athlete_id=` | Most recent plan |
| `POST` | `/weekly-plans` | Upsert on `(athlete_id, week_start_date)` |
| `GET` | `/sessions?athlete_id=&limit=&date_from=` | Reverse-chronological |
| `POST` | `/sessions` | Upsert on `(athlete_id, intervals_id)` (partial unique index) |
| `PATCH` | `/sessions/:id` | Attach analysis after coaching runs (`analysis`, `analyzed_at`, `rpe`, `notes`) |

The `sessions` table holds ~45 columns of FIT-file metrics — power (NP, VI, decoupling, efficiency factor), HR (LTHR, max, drift), load (TSS, IF, ATL, CTL, polarization index), elevation, cadence, plus a `raw_json` catch-all for anything not promoted to a column. Schema is auto-migrated on boot via a `PRAGMA table_info` diff against an in-code column list — no migration framework needed.

## Run it

```bash
cp .env.example .env  # set API_KEY
docker compose up -d
curl -H "X-API-Key: $API_KEY" http://localhost:3200/health
```

Behind a TLS reverse proxy (Traefik / Caddy / nginx) for production. The container exposes port 3000 internally, mapped to 3200 on the host in the default compose.

## Design notes

- **Single binary, single file.** No connection pool, no migration tool, no ORM. `better-sqlite3` is synchronous on purpose — there's one writer.
- **Idempotent boot.** Every server start runs `schema.sql` (uses `IF NOT EXISTS`) and diffs the current `sessions` columns against an in-code list, adding any missing ones. New columns ship by editing the array.
- **Upserts everywhere that matters.** Weekly plans upsert on `(athlete_id, week_start_date)`; sessions upsert on `(athlete_id, intervals_id)` via a partial unique index (the `WHERE intervals_id IS NOT NULL` clause has to be repeated in the conflict target — SQLite quirk, took an hour to find).
- **Auth is a single shared secret.** Fine for one consumer. Swap for proper OAuth / mTLS if multiple clients.
- **Backwards-compat field names.** The DB columns are `snake_case`; the response objects use Title Case to match the legacy Airtable schema. This is a deliberate adapter — it let me migrate the consumer with zero workflow edits.

## License

MIT.
