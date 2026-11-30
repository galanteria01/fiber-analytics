# FiberAnalytics

[![CI](https://github.com/galanteria01/fiber-analytics/actions/workflows/ci.yml/badge.svg)](https://github.com/galanteria01/fiber-analytics/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![npm version](https://img.shields.io/npm/v/@fiber-analytics/core)](https://www.npmjs.com/search?q=%40fiber-analytics)
[![Node](https://img.shields.io/badge/node-%3E%3D20-brightgreen)](https://nodejs.org)
[![pnpm](https://img.shields.io/badge/pnpm-%3E%3D10-orange)](https://pnpm.io)

> **Component-aware, privacy-first analytics for React apps.**

Manual UI instrumentation is brittle — hand-written `track()` calls drift from the components they measure, generic page analytics loses per-component meaning, and cookie-based session stitching conflicts with privacy expectations. **FiberAnalytics** solves this by auto-tagging interactive JSX at build time, capturing semantic component context with a tiny non-blocking browser SDK, and storing it as columnar Parquet queried in-process by DuckDB. No always-on database, no cookies, no PII.

> **You should use this if** you build React apps (Vite, Next.js, or any Babel/webpack/Rollup/esbuild toolchain), want component-level analytics without manual `track()` calls, and prefer a privacy-first, local-first stack on your own infrastructure.

---

## Table of Contents

- [Why FiberAnalytics](#why-fiberanalytics)
- [How It Works](#how-it-works)
- [Installation](#installation)
- [Usage](#usage)
- [Prerequisites](#prerequisites)
- [Quickstart (local dev)](#quickstart-local-dev)
- [Architecture](#architecture)
- [Data Schema](#data-schema-v2)
- [Privacy](#privacy)
- [Deployment](#deployment)
- [Environment Variables](#environment-variables)
- [Scripts](#scripts)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## Why FiberAnalytics

| Concern | Manual instrumentation | Generic page analytics | **FiberAnalytics** |
| --- | --- | --- | --- |
| **Component identity** | Hand-coded string, drifts | Not tracked | Auto-tagged at build (`data-fa-comp` + props + source location) |
| **Prop capture** | Per-call, ad hoc | None | Safelisted primitive props, sensitive keys redacted at build + ingest |
| **Session model** | Cookies / cross-site ID | Cookie banner required | Cookieless `sessionStorage` + 30-min sliding window |
| **Privacy** | Depends on discipline | Third-party scripts, fingerprints | IP truncated (/24 / /48), daily secret rotation, DNT/GPC + consent gate |
| **Storage** | App's OLTP DB / vendor cloud | Vendor warehouse | Local filesystem or S3 + hive-partitioned Parquet |
| **Query cost** | DB load, ORM, migrations | Vendor pricing | In-process DuckDB `read_parquet` — no always-on server |
| **Data ownership** | Mixed | Vendor-locked | You own the Parquet files |

See [docs/positioning.md](docs/positioning.md) for a full comparison vs Segment, PostHog, Mixpanel, Plausible, and Umami.

## How It Works

1. **Build** — A Babel transform instruments interactive JSX with `data-fa-comp`, `data-fa-props`, and optional `data-fa-loc` attributes (Vite, Next.js, webpack, Rollup, esbuild, Astro, or bare Babel).
2. **Capture** — A lightweight browser SDK reads those attributes via delegated listeners, enriches events with session/pageview context, and ships them during idle time or on page hide.
3. **Ingest** — A hardened Next.js edge route validates, rate-limits, and enriches payloads, then writes NDJSON to your object store (local or S3).
4. **Store** — A standalone worker deduplicates and compacts raw NDJSON into hive-partitioned Parquet (`domain/year/month/day`), with automatic retention pruning.
5. **Query** — The dashboard reads Parquet directly via in-process DuckDB — no external database required.

```
Your React app  →  Compiler tags JSX  →  Browser SDK captures  →  Ingest edge  →  Object store  →  Worker compacts  →  DuckDB queries  →  Dashboard
```

## Installation

Add the packages you need to your own app:

```bash
# Compiler (build-time) — Vite example
pnpm add -D @fiber-analytics/compiler

# Browser SDK (runtime)
pnpm add @fiber-analytics/browser
```

Other adapters are available from the same package — see [Compiler docs](docs/integration-vite.md#other-bundlers).

> **Just exploring?** Clone the repo and follow the [Quickstart](#quickstart-local-dev) to run the included demo + dashboard locally — no extra setup needed.

## Usage

### 1. Tag your JSX at build time (Vite)

```ts
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import { fiberAnalytics } from '@fiber-analytics/compiler/vite';

export default defineConfig({
  plugins: [
    fiberAnalytics({ includeSourceLocation: true }),
    react(), // must come after fiberAnalytics
  ],
});
```

This injects `data-fa-comp`, `data-fa-props`, and `data-fa-loc` onto every interactive element — no per-component `track()` calls needed. Use `data-fa-ignore` on any element to opt out.

See [Compiler — Vite](docs/integration-vite.md) and [Compiler — Next.js](docs/integration-nextjs.md) for all options.

### 2. Capture events at runtime

```tsx
// src/main.tsx — call once at startup
import { init } from '@fiber-analytics/browser';

init({
  endpoint: 'https://your-dashboard.example.com/api/ingest',
  domain: 'app.example.com',
});
```

```tsx
// src/components/Checkout.tsx — zero instrumentation needed
export function Checkout({ price, tier }: { price: number; tier: string }) {
  return <button onClick={handleBuy}>Buy {tier} — ${price}</button>;
  // Build output: <button data-fa-comp="Checkout" data-fa-props='{"tier":"pro","price":29}' …>
}
```

For manual events and consent gating, see the [Browser SDK docs](docs/integration-react.md).

### Minimal example

A fully working minimal app lives in [`examples/minimal-vite`](examples/minimal-vite) — one button, one form, and a live overlay.

## Prerequisites

- **Node.js** >= 20 (tested on 20 and 22)
- **pnpm** >= 10 (`corepack enable` or `npm i -g pnpm`)

## Quickstart (local dev)

Run the included demo + dashboard with zero configuration:

```bash
pnpm install
pnpm build:packages        # build core, storage, compiler, browser SDK
pnpm dev                   # demo on http://localhost:5173 + dashboard on http://localhost:3000
```

Then:

1. Open **http://localhost:5173** and interact with the demo — click buttons, submit the form, open/close the modal. A floating overlay shows captured events live.
2. Flush buffered events into Parquet:

   ```bash
   pnpm sync
   ```

3. Open **http://localhost:3000** to explore the dashboard — overview, sessions, per-session timelines, and path analysis.

> **Full walkthrough:** [docs/quickstart.md](docs/quickstart.md)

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
| --- | --- | --- |
| **Compiler** | `@fiber-analytics/compiler` | Babel AST transform that auto-tags interactive JSX (adapters: Vite, webpack/Next.js, Rollup, esbuild, Astro, Babel) |
| **Client SDK** | `@fiber-analytics/browser` | Delegated event tracker with sessions, SPA pageviews, consent, and a retrying/chunked transport |
| **Shared core** | `@fiber-analytics/core` | Versioned event schema, validation, prop safelist + denylist, shared types |
| **Object storage** | `@fiber-analytics/storage` | `ObjectStore` abstraction with local-filesystem and S3/MinIO adapters |
| **Demo app** | `apps/demo` | Vite + React app exercising clicks, forms, modals, and client-side routing |
| **Edge + dashboard** | `apps/dashboard` | Hardened Next.js ingestion route + authenticated analytics & tracing UI |
| **Sync worker** | `apps/worker` | Standalone service: raw NDJSON → deduped Parquet, compaction, retention pruning |

See [docs/architecture.md](docs/architecture.md) for module boundaries, data flow, and ownership.

## Data Schema (v2)

Each telemetry record is normalized into a columnar-friendly shape. `schema_version` lets old and new Parquet coexist (`union_by_name`) during rollout.

| Column | Type | Description |
| --- | --- | --- |
| `event_id` | UUID | Unique id for the record (used for dedup) |
| `schema_version` | INT | Event schema version |
| `session_id` | VARCHAR | Primary journey key — ephemeral, cookieless, client-minted |
| `pageview_id` | VARCHAR | Single page view within a session |
| `seq` | BIGINT | Monotonic per-session ordering counter |
| `session_hash` | VARCHAR | Secondary server-side correlation key (bot/cross-check) |
| `timestamp` | TIMESTAMP | Server-authoritative receive time (clamped) |
| `occurred_at` | TIMESTAMP | Client event time |
| `event_type` | VARCHAR | `click`, `view`, `page_view`, `submit`, `input`, `state_change`, `custom` |
| `event_name` | VARCHAR | Optional name for custom/manual events |
| `component_name` | VARCHAR | Extracted UI component identifier |
| `properties` | JSON | Safelisted primitive props / metadata (sensitive keys redacted) |
| `url_path` | VARCHAR | Path where the action occurred |
| `referrer`, `page_title` | VARCHAR | Page context |
| `viewport_w`, `viewport_h` | INT | Viewport dimensions |
| `locale`, `device` | VARCHAR | Locale and device class hint |
| `utm_*` | VARCHAR | Optional campaign parameters |
| `source_loc` | VARCHAR | `file:line:col` of the component (trace-to-source) |

`@fiber-analytics/core` is the single source of truth — see [`packages/core/src/schema.ts`](packages/core/src/schema.ts) and [docs/architecture.md](docs/architecture.md).

## Privacy

Journeys are keyed on a **client `session_id`** — an ephemeral, cookieless id held in `sessionStorage` with a 30-minute sliding inactivity window. No cross-site identifier, no PII. A server-derived `session_hash` is kept only as a secondary correlation/bot-check signal:

```
session_hash = sha256(userAgent + truncatedIP + dailySecret)
```

- **IP truncation** — IPv4 → /24, IPv6 → /48; the raw IP is never persisted.
- **Daily secret rotation** — `session_hash` cannot be correlated across days.
- **DNT/GPC + consent gate** — the SDK honours browser opt-out signals and an explicit consent API.
- **Redaction** — sensitive property keys are stripped at both build and ingest time.
- **Retention pruning** — the worker deletes partitions older than `FA_RETENTION_DAYS`.

See [docs/privacy.md](docs/privacy.md) for full details.

## Deployment

### Full local cloud-like stack (MinIO + worker + dashboard)

```bash
cp .env.example .env
docker compose up --build
```

Starts MinIO (S3, console at http://localhost:9001), the dashboard + ingestion edge (http://localhost:3000), and the sync worker — all wired to `FA_STORAGE=s3`.

### Vercel (dashboard) + a worker host

- Deploy `apps/dashboard` to Vercel — [`apps/dashboard/vercel.json`](apps/dashboard/vercel.json) sets the monorepo build/install commands. Configure `FA_STORAGE=s3` and the `FA_S3_*` / auth / secret env vars in the project settings.
- Run the worker anywhere that can reach the same bucket (container host, ECS, a cron box) using [`apps/worker/Dockerfile`](apps/worker/Dockerfile). It owns all Parquet compaction and retention pruning.

See [docs/deployment.md](docs/deployment.md) for the full checklist, and [docs/production-checklist.md](docs/production-checklist.md) before going live.

### CI

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs lint + typecheck + build + test on every push and PR (Node 20 & 22).

## Environment Variables

All configuration is via environment variables. See [`.env.example`](.env.example) for the full annotated list — everything is optional for local dev. The most common knobs:

```bash
FA_STORAGE=local                 # local (default) | s3
FA_DAILY_SECRET=change-me        # session-hash secret (rotate per deploy)
FA_DASHBOARD_PASSWORD=change-me  # enables dashboard auth when set
```

Copy `.env.example` to `apps/dashboard/.env.local` (for `pnpm dev`) or to `.env` (for docker-compose).

## Scripts

| Command | Description |
| --- | --- |
| `pnpm build:packages` | Build the shared packages (`core`, `storage`, `compiler`, `browser`) |
| `pnpm dev` | Run demo + dashboard concurrently |
| `pnpm dev:demo` / `pnpm dev:dashboard` | Run demo or dashboard individually |
| `pnpm sync` | Run the worker once: compile raw NDJSON into Parquet partitions |
| `pnpm worker` | Run the worker as a long-lived service (poll + compact + prune) |
| `pnpm build` | Build packages + dashboard for production |
| `pnpm test` | Run all workspace tests (Vitest) |
| `pnpm lint` / `pnpm format` | Lint / format the workspace |

## Documentation

| Doc | What it covers |
| --- | --- |
| [Architecture](docs/architecture.md) | Module boundaries, data flow, ownership |
| [Quickstart](docs/quickstart.md) | Install → first event → sync → dashboard |
| [Compiler — Vite](docs/integration-vite.md) | Vite adapter, plugin options, denylist, `data-fa-ignore` |
| [Compiler — Next.js](docs/integration-nextjs.md) | Next.js adapter (Babel vs webpack hook) |
| [Browser SDK](docs/integration-react.md) | `init`, consent, manual `track`/`page`, teardown |
| [Privacy](docs/privacy.md) | Session id, IP truncation, DNT/GPC, redaction, retention |
| [Deployment](docs/deployment.md) | Vercel + worker, MinIO, env checklist |
| [Production Checklist](docs/production-checklist.md) | Allowlists, secrets, retention, auth, CORS, health |
| [Positioning](docs/positioning.md) | Elevator pitch, personas, comparison vs alternatives |
| [Troubleshooting](docs/troubleshooting.md) | Common issues and fixes |
| [Demo Script](docs/demo-script.md) | 2-minute walkthrough for demos and recordings |
| [Assets](docs/assets/README.md) | How to capture screenshots/GIFs for README and npm pages |

## Contributing

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for setup, project structure, code style, and the PR workflow. For security issues, see [SECURITY.md](SECURITY.md) — please do not file them as public issues.

## Troubleshooting

Common issues are documented in [docs/troubleshooting.md](docs/troubleshooting.md), including:

- Dashboard shows no data (empty Parquet store)
- `pnpm` fails with `value.replace is not a function` (global `~/.npmrc` issue)
- Ingest returns `429` or `403` (rate limiting / allowlists)
- Auth redirect loops

## License

[MIT](./LICENSE)
