# SkillForge

Full-stack skill verification & portfolio platform. Engineers take AI-graded tests, earn tamper-proof certificates, build a public portfolio, and get discovered via a recruiter search portal.

## Architecture

Monorepo (pnpm workspaces, TypeScript project references).

- **`artifacts/api-server`** — Express API at `/api`, Drizzle ORM over PostgreSQL.
  - Routes: `users`, `tests` (with cert minting + tab-switch penalty), `certificates` (verifiable by id), `projects`, `leaderboard`, `recruiters/candidates`, `dashboard`, `stats/platform`, `challenges`, `ai/coach`, `ai/interview`.
  - Cert ID format: `SF-XXXX-XXXX`. Tier rule: gold ≥ 90, silver ≥ 80, bronze ≥ 70.
- **`artifacts/skillforge`** — React + Vite frontend at `/`. Wouter routing with `import.meta.env.BASE_URL` base. Tailwind v4, dark futuristic glassmorphism with light-mode toggle.
- **`lib/db`** — Drizzle schema (users, tests, certificates, projects, challenges).
- **`lib/api-spec`** — Zod schemas + OpenAPI spec.
- **`lib/api-client-react`** — generated React Query hooks.
- **`scripts`** — `pnpm --filter @workspace/scripts run seed` reseeds DB.

## Auth & demo flow

No real auth. Identity persists via `localStorage`:
- `skillforge:userId` / `skillforge:username` set the current user.
- `skillforge:recruiterMode` toggles a recruiter UI affordance.
- `skillforge:theme` controls dark/light.

Onboarding modal lets users either pick a seeded engineer or create a fresh account.

## Frontend pages

- `/` Landing — hero, stats, featured tracks, leaderboard preview, how-it-works, CTA.
- `/tests` — searchable/filterable skill-track grid.
- `/tests/:id` — exam UI: timer, AI proctor (visibility detection), per-question pager, result modal with cert + breakdown.
- `/dashboard` — score ring, stat tiles, animated skill bars, recent certs, recommended tests.
- `/certificates` — owned certs with verify/share.
- `/verify/:certId` — public verification page (anyone can open the URL).
- `/portfolio` — profile editor + project CRUD.
- `/u/:username` — public profile (hire CTA, skills, certs, projects).
- `/leaderboard` — top-3 podium + ranked list, skill filter.
- `/recruiters` — candidate search by skill, location, min score, open-to-work.
- `/ai-coach` — gap analysis tab + mock interview chat tab.
- `/challenges` — time-boxed challenge cards.

## Conventions

- All API access via `@workspace/api-client-react` hooks. Pattern: `useGetX(id, { query: { enabled: !!id, queryKey: getGetXQueryKey(id) } })`.
- All interactive elements have `data-testid` attributes.
- No emojis in UI. Icons via `lucide-react`.
- Theme initialized once in `App.tsx` via `initThemeOnce()`.

## Common commands

- `pnpm --filter @workspace/scripts run seed` — reseed DB (10 tests, 8 users, 1 recruiter, 4 challenges).
- `pnpm run typecheck:libs` — rebuild composite library typescript.
- `pnpm --filter @workspace/skillforge run typecheck` — typecheck the web app.

## Workflows

- `artifacts/api-server: API Server` — Express on its own port, exposed at `/api`.
- `artifacts/skillforge: web` — Vite dev server, exposed at `/`.
- `artifacts/mockup-sandbox: Component Preview Server` — design canvas previews.
