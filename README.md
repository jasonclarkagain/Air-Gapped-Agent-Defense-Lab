# Air-Gapped Agent Defense Lab

**Redline Lab Console** — a Replit pnpm workspace for a "safe-by-default" operations console coordinating defensive AI agents across isolated Utah and Nevada research labs. Built as UI mockups plus a thin API scaffold; the front-end views (overview, tasks, fleet, sites, audit) are placeholder screens, not wired to real agents.

## What's inside

- `artifacts/redline-lab-console/` — Vite + React + Tailwind dashboard UI with a `wouter`-routed console (lucide icons, shadcn/ui components); includes an error boundary and a not-found page
- `artifacts/api-server/` — Express + TypeScript API scaffold; only a `health` route is implemented
- `artifacts/redline-lab-explainer/` — a React "video explainer" mockup: six animated scenes (`Scene1`–`Scene6`) with playback controls and a `validate-recording.sh` script
- `artifacts/mockup-sandbox/` — generic Vite UI sandbox
- `lib/` — pnpm workspace packages: OpenAPI spec with Orval-generated React Query hooks and Zod schemas, Drizzle Postgres schema, generated API client
- `replit.md` documents the stack (Node 24, TypeScript, Express 5, Drizzle, Zod)

## Run

From `replit.md`:

```bash
pnpm --filter @workspace/api-server run dev   # API server on port 5000
pnpm run typecheck                              # typecheck all packages
pnpm run build                                  # typecheck + build all packages
```

Requires `DATABASE_URL` (Postgres connection string). `pnpm --filter @workspace/db run push` pushes schema changes (dev only).

## Status

Early-stage mockup/scaffold — the console UI and explainer are mock screens, and the API is health-route-only. WIP, not production code.
