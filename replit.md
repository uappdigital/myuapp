# UAPP Marketing Production Team Weekly Report Portal

A full-stack weekly reporting portal for the UAPP Marketing Production team. Features a public Trello-style board, role-based auth (admin/member), weekly project cards, time-off tracking, meeting recording links, and CSV report downloads.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080, proxied at `/api`)
- `pnpm --filter @workspace/uapp-portal run dev` — run the frontend (port 19828, proxied at `/`)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` (Postgres), `SESSION_SECRET`

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite + Tailwind v4 + shadcn/ui (artifact: `uapp-portal`, port 19828)
- API: Express 5 (artifact: `api-server`, port 8080)
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- Auth: express-session + bcryptjs (session stored in DB via `SESSION_SECRET`)
- API codegen: Orval (from `lib/api-spec/openapi.yaml`)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/api-spec/openapi.yaml` — source-of-truth OpenAPI spec
- `lib/api-client-react/src/generated/` — generated hooks + Zod schemas (do not edit)
- `lib/db/src/schema/` — Drizzle ORM table definitions
- `artifacts/api-server/src/routes/` — Express route handlers
- `artifacts/uapp-portal/src/pages/` — React page components (home, login, dashboard, admin)
- `artifacts/uapp-portal/src/lib/` — auth context, utils

## Architecture decisions

- Contract-first API: OpenAPI spec drives both server validation (Zod) and client hooks (React Query via Orval)
- Session auth via `express-session` + `bcryptjs`; NOT JWT — session is stored server-side
- Board endpoint is public (no auth required); admin/member endpoints require session
- Reports served as CSV download directly from Express (streamed response)
- `upsertMeetingLink` (POST `/api/meeting-links/upsert`) handles create+update in one endpoint

## Product

- **Public Board** (`/`): Trello-style view showing each team member's projects + off days for the selected week. Week navigation with prev/next/today.
- **Member Dashboard** (`/dashboard`): Logged-in members can add/edit/delete their own projects and time-off cards per week.
- **Admin Dashboard** (`/admin`): Full CRUD for members, projects, off cards, meeting recording links, and CSV report downloads (weekly + monthly).
- **Login** (`/login`): Username + password auth. Default admin: `admin` / `admin123`.

## Default credentials

- Admin: `username: admin`, `password: admin123`
- Sample members: sarah, marcus, priya (password: `member123`)

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- Use `bcryptjs` (pure JS), NOT `bcrypt` (native — build blocked in this environment)
- Week start dates must always be a Monday (`getCurrentMonday()` in `lib/utils.ts`)
- Run `pnpm --filter @workspace/api-spec run codegen` after any OpenAPI spec change
- `pnpm run typecheck:libs` before leaf checks when changing lib packages
- Never `pnpm run dev` at workspace root — run per-artifact workflows

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
