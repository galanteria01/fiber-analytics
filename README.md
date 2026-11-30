# FiberAnalytics

[![CI](https://github.com/galanteria01/fiber-analytics/actions/workflows/ci.yml/badge.svg)](https://github.com/galanteria01/fiber-analytics/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![npm version](https://img.shields.io/npm/v/@fiber-analytics/core)](https://www.npmjs.com/search?q=%40fiber-analytics)
[![Node >= 20](https://img.shields.io/badge/node-%3E%3D20-brightgreen)](https://nodejs.org)
[![pnpm >= 10](https://img.shields.io/badge/pnpm-%3E%3D10-orange)](https://pnpm.io)

**Component-aware analytics for React — zero manual `track()` calls, no cookies, no vendor lock-in.**

FiberAnalytics auto-tags your JSX at build time, captures rich component context with a tiny browser SDK, and stores it as Parquet queried in-process by DuckDB. You own the data, you run the infra.

```tsx
// You write this — no track() calls needed
function PricingCard({ tier, price }: { tier: string; price: number }) {
  return <button onClick={handleBuy}>Buy {tier} — ${price}</button>;
}

// Compiler emits this at build time (automatic)
// <button data-fa-comp="PricingCard" data-fa-props='{"tier":"pro","price":29}' …>
```

---

## Table of Contents

- [Features](#features)
- [How It Works](#how-it-works)
- [Why FiberAnalytics](#why-fiberanalytics)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Quickstart](#quickstart)
- [Environment](#environment)
- [Deployment](#deployment)
- [Data Schema](#data-schema-v2)
- [Privacy](#privacy)
- [Scripts](#scripts)
- [Documentation](#documentation)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## Features

- **Zero instrumentation** — Babel/Vite/webpack compiler auto-tags every interactive element with component name, props, and source location
- **Cookieless sessions** — `sessionStorage` + 30-min sliding window; no banners, no cross-site IDs
- **Privacy by default** — IP truncation (/24 / /48), daily secret rotation, DNT/GPC + consent gate, sensitive-key redaction at build *and* ingest
- **Own your data** — local filesystem or S3/MinIO, hive-partitioned Parquet; no warehouse, no vendor lock-in
- **No always-on DB** — DuckDB reads Parquet in-process via `read_parquet`; fast, cheap, serverless-safe
- **Hardened ingestion** — origin/domain allowlists, rate limiting, bot filtering, body caps, timestamp clamping
- **Works everywhere React does** — Vite, Next.js, webpack, Rollup, esbuild, Astro, plain Babel

---

## How It Works

```
  Your React JSX  →  [Compiler] auto-tags interactive elements
       ↓
  Instrumented App  →  [Browser SDK] captures events via delegated listeners
       ↓                POST JSON (idle / beacon, chunked)
  Ingestion API  →  validates, enriches, writes NDJSON to object store
       ↓
  Sync Worker  →  dedup → Parquet (hive-partitioned) → compact → prune
       ↓
  Dashboard  →  DuckDB queries Parquet in-process → sessions, traces, funnels
```

Three steps to go from JSX to insights: **compile → capture → query.**

---

## Why FiberAnalytics

| Concern | Manual instrumentation | Generic page analytics | **FiberAnalytics** |
|---|---|---|---|
| Component identity | Hand-coded string, drifts | Not tracked | Auto-tagged at build (`data-fa-comp` + props + source location) |
| Prop capture | Per-call, ad hoc | None | Safelisted primitive props, sensitive keys redacted at build + ingest |
| Session model | Cookies / cross-site ID | Cookie banner required | Cookieless `sessionStorage` + 30-min sliding window |
| Privacy | Depends on discipline | Third-party scripts, fingerprints | IP truncated (/24 / /48), daily secret rotation, DNT/GPC + consent gate |
| Storage | App's OLTP DB / vendor cloud | Vendor warehouse | Local filesystem or S3 + hive-partitioned Parquet |
| Query cost | DB load, ORM, migrations | Vendor pricing | In-process DuckDB `read_parquet` — no always-on server |
| Data ownership | Mixed | Vendor-locked | You own the Parquet files |

---

## Architecture

```mermaid
flowchart TD
  Build["Compiler (build): data-fa-comp / props / loc"] --> App["Instrumented app"]
  App --> SDK["Browser SDK: sessions, pageviews, queue, retry, consent"]
  SDK -->|"POST JSON (idle / beacon, chunked)"| Ingest["/api/ingest (validate, allowlist, rate-limit, enrich, clamp)"]
  Ingest -->|"PutObject NDJSON"| Raw["ObjectStore raw/ (S3 or local)"]
  Raw --> Worker["Sync + compaction worker"]
  Worker -->|"dedup -> Parquet, compact, prune"| Analytics["ObjectStore analytics/**.parquet"]
  Analytics -->|"read_parquet via httpfs"| DuckDB["DuckDB in-process"]
  DuckDB --> Dash["Next.js dashboard (auth): filters, sessions, trace, paths"]
```

| Module | Package | Role |
|---|---|---|
| Compiler | `@fiber-analytics/compiler` | Babel AST transform that auto-tags JSX with `data-fa-comp` / `data-fa-props` / `data-fa-loc` (adapters: Vite, webpack/Next.js, Rollup, esbuild, Astro, Babel) |
| Client SDK | `@fiber-analytics/browser` | Delegated event tracker — sessions, SPA pageviews, consent, retrying/chunked transport |
| Shared core | `@fiber-analytics/core` | Versioned event schema, validation, prop safelist + denylist, shared types |
| Object storage | `@fiber-analytics/storage` | `ObjectStore` abstraction — local filesystem and S3/MinIO adapters |
| Demo app | `apps/demo` | Vite + React demo exercising clicks, forms, modals, and client-side routing |
| Edge + dashboard | `apps/dashboard` | Hardened Next.js ingestion route + authenticated analytics & tracing UI |
| Sync worker | `apps/worker` | Raw NDJSON → deduped Parquet, compaction, retention pruning |

See [docs/architecture.md](docs/architecture.md) for module boundaries, data flow, and ownership.

---

## Prerequisites

| Requirement | Version | Install |
|---|---|---|
| Node.js | >= 20 (tested on 20 & 22) | [nodejs.org](https://nodejs.org) |
| pnpm | >= 10 | `corepack enable` or `npm i -g pnpm` |

---

## Quickstart

### 1 · Install & build

```bash
pnpm install
pnpm build:packages        # builds core, storage, compiler, browser SDK
```

### 2 · Start demo + dashboard

```bash
pnpm dev                  # demo on :5173  +  dashboard on :3000
```

### 3 · Generate events

Open **http://localhost:5173** and interact — click buttons, submit the form, open/close the modal. The on-screen overlay (bottom-right) shows captured events live. No `track()` calls needed.

### 4 · Flush to Parquet

The ingestion edge buffers events as NDJSON. Compile them into queryable Parquet:

```bash
pnpm sync                 # one-shot: raw NDJSON → hive-partitioned Parquet
```

### 5 · Explore the dashboard

Open **http://localhost:3000** — filter by date, domain, event type, or component. Drill into per-session timelines and path analysis.

> Full walkthrough: [docs/quickstart.md](docs/quickstart.md)

---

## Environment

All configuration is via environment variables. Everything is **optional for local dev** — defaults give a working local-first setup. See [`.env.example`](.env.example) for the full annotated list.

| Variable | Default | Description |
|---|---|---|
| `FA_STORAGE` | `local` | `local` (filesystem) or `s3` |
| `FA_DAILY_SECRET` | `change-me` | Session-hash secret — **rotate per deploy in prod** |
| `FA_DASHBOARD_PASSWORD` | _(unset)_ | Set to enable dashboard auth |
| `FA_DATA_DIR` | `./data` | Local storage root (ignored when `FA_STORAGE=s3`) |

Copy `.env.example` to `apps/dashboard/.env.local` (for `pnpm dev`) or to `.env` (for `docker-compose`).

---

## Deployment

### Docker — full local stack (MinIO + worker + dashboard)

```bash
cp .env.example .env
docker compose up --build
```

| Service | URL | Description |
|---|---|---|
| MinIO | :9000 (S3) · :9001 (console) | S3-compatible store with healthcheck-gated readiness |
| Dashboard | http://localhost:3000 | Next.js dashboard + ingestion edge (`FA_STORAGE=s3`) |
| Worker | — | Polling worker over the same bucket |

### Vercel + worker host

- **Dashboard** — deploy `apps/dashboard` to Vercel. [`vercel.json`](apps/dashboard/vercel.json) sets monorepo build commands. Configure `FA_STORAGE=s3` and `FA_S3_*` / auth env vars in project settings.
- **Worker** — run anywhere that can reach the same bucket (container, ECS, cron box) via [`apps/worker/Dockerfile`](apps/worker/Dockerfile). It owns compaction and retention pruning.

See [docs/deployment.md](docs/deployment.md) for the full checklist.

### CI

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs lint + typecheck + build + test on every push and PR.

---

## Data Schema (v2)

Each record is normalized into a columnar-friendly shape. `schema_version` lets old and new Parquet coexist (`union_by_name`) during rollouts.

| Column | Type | Description |
|---|---|---|
| `event_id` | UUID | Unique record id (used for dedup) |
| `schema_version` | INT | Schema version |
| `session_id` | VARCHAR | Primary journey key — ephemeral, cookieless, client-minted |
| `pageview_id` | VARCHAR | Single page view within a session |
| `seq` | BIGINT | Monotonic per-session ordering counter |
| `session_hash` | VARCHAR | Secondary server-side correlation key (bot/cross-check) |
| `timestamp` | TIMESTAMP | Server-authoritative receive time (clamped) |
| `occurred_at` | TIMESTAMP | Client event time |
| `event_type` | VARCHAR | `click` · `view` · `page_view` · `submit` · `input` · `state_change` · `custom` |
| `event_name` | VARCHAR | Optional name for custom/manual events |
| `component_name` | VARCHAR | UI component identifier |
| `properties` | JSON | Safelisted primitive props (sensitive keys redacted) |
| `url_path` | VARCHAR | Path where the action occurred |
| `referrer` · `page_title` | VARCHAR | Page context |
| `viewport_w` · `viewport_h` | INT | Viewport dimensions |
| `locale` · `device` | VARCHAR | Locale and device class hint |
| `utm_*` | VARCHAR | Campaign parameters |
| `source_loc` | VARCHAR | `file:line:col` of the component (trace-to-source) |

`@fiber-analytics/core` is the single source of truth — see [`packages/core/src/schema.ts`](packages/core/src/schema.ts) and [docs/architecture.md](docs/architecture.md).

---

## Privacy

Journeys are keyed on a **client `session_id`** — ephemeral, cookieless, held in `sessionStorage` with a 30-minute sliding window. No cross-site identifier, no PII. A server-derived `session_hash` serves only as a secondary correlation/bot-check signal:

```
session_hash = sha256(userAgent + truncatedIP + dailySecret)
```

- IPv4 truncated to /24, IPv6 to /48; secret rotates per UTC day — no cross-day correlation
- SDK honours **DNT/GPC** and an explicit consent gate
- Sensitive property keys redacted at both build and ingest time
- Worker **prunes** partitions older than `FA_RETENTION_DAYS`

Details: [docs/privacy.md](docs/privacy.md)

---

## Scripts

| Command | Description |
|---|---|
| `pnpm build:packages` | Build shared packages (`core`, `storage`, `compiler`, `browser`) |
| `pnpm dev` | Run demo + dashboard concurrently |
| `pnpm sync` | One-shot: raw NDJSON → Parquet partitions |
| `pnpm worker` | Long-lived worker (poll + compact + prune) |
| `pnpm build` | Build packages + dashboard for production |
| `pnpm test` | Run all workspace tests (Vitest) |
| `pnpm lint` / `pnpm format` | Lint / format the workspace |

---

## Documentation

| Guide | What it covers |
|---|---|
| [Architecture](docs/architecture.md) | Module boundaries, data flow, ownership |
| [Quickstart](docs/quickstart.md) | Install → first event → sync → dashboard |
| [Compiler — Vite](docs/integration-vite.md) | Vite adapter, plugin options, denylist, `data-fa-ignore` |
| [Compiler — Next.js](docs/integration-nextjs.md) | Next.js adapter (Babel vs webpack hook) |
| [Browser SDK](docs/integration-react.md) | `init()`, consent, manual `track()`/`page()`, teardown |
| [Privacy](docs/privacy.md) | Session model, IP truncation, DNT/GPC, redaction, retention |
| [Deployment](docs/deployment.md) | Vercel + worker, MinIO, env checklist |
| [Production Checklist](docs/production-checklist.md) | Allowlists, secrets, retention, auth, CORS, health |
| [Positioning](docs/positioning.md) | Elevator pitch, personas, comparison vs alternatives |
| [Troubleshooting](docs/troubleshooting.md) | Common issues and fixes |
| [Demo Script](docs/demo-script.md) | 2-minute walkthrough for demos and recordings |

---

## Troubleshooting

### `pnpm` fails with `value.replace is not a function`

Caused by your global `~/.npmrc`, not this project — pnpm cannot parse a **registry-scoped** CA entry with array syntax (`//registry/:ca[]=`). See [docs/troubleshooting.md](docs/troubleshooting.md) for the fix.

<details>
<summary>Quick fix</summary>

```bash
# Remove scoped CA lines (back up first)
cp ~/.npmrc ~/.npmrc.bak
sed -i '' '/:ca\[\]=/d' ~/.npmrc   # macOS; use sed -i '/:ca\[\]=/d' on Linux

# Or bypass global config per-command
printf 'registry=https://registry.npmjs.org/\n' > /tmp/clean.npmrc
npm_config_userconfig=/tmp/clean.npmrc pnpm install
```

For a per-registry CA, use a file reference instead: `//registry/:cafile=/path/to/ca.pem`

</details>

---

## License

[MIT](./LICENSE)
