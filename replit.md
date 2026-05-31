# VeridianWealth

A premium fintech SaaS platform — institutional-quality investment research for serious investors. Covers equity research, IPO analysis, mutual funds, market screeners, courses, and a blog.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string
- Required env: `ADMIN_EMAILS` — comma-separated list of admin email addresses enforced server-side (e.g. `you@example.com,other@example.com`). Must be set in every deployment environment or all admin API calls will return 403.
- Required env: `VITE_ADMIN_EMAILS` — same list as `ADMIN_EMAILS`, used by the React frontend to gate the Admin Panel UI

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite + Wouter (routing) + TanStack React Query + shadcn/ui + Tailwind v4
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec → `lib/api-spec`)
- Build: esbuild (CJS bundle)

## Where things live

- `artifacts/veridian-wealth/` — React + Vite frontend
- `artifacts/api-server/` — Express API backend
- `lib/api-spec/` — OpenAPI 3.0 spec + Orval codegen config
- `lib/api-client-react/src/generated/api.ts` — Generated React Query hooks (do not edit manually)
- `artifacts/api-server/src/db/schema.ts` — Database schema (Drizzle)
- `artifacts/api-server/src/routes/` — All API route handlers
- `artifacts/veridian-wealth/src/pages/` — All page components
- `artifacts/veridian-wealth/src/index.css` — Design tokens, glass-card, btn-glow, card-hover classes

## Architecture decisions

- Contract-first API: OpenAPI spec in `lib/api-spec` drives all generated hooks and validation schemas. Never hand-write fetch calls.
- Routing: Wouter (lightweight, no nested Router issues). Admin routes bypass the site Layout component.
- Screener hooks: Use `{ query: { enabled: boolean } }` pattern to conditionally enable — all 4 screener queries are always called (React Rules of Hooks).
- Navbar navigation: Uses `useLocation()` hook from wouter + `onClick` with `navigate()` to avoid nested `<a>` hydration warnings from NavigationMenuLink.
- Design: glassmorphism white (#ffffff bg) + green primary (#1a9c5b) + amber accent. `glass-card` and `card-hover` CSS classes used across pages.

## Product

- **Home** (`/`) — Hero with live market ticker, services, featured research, testimonial, contact form
- **Markets** (`/markets/*`) — Daily overview, IPO updates, sector analysis, technical levels, global markets
- **Insights** (`/insights/*`) — Research hub, equity/IPO/case-study/result reports, mutual funds, download center
- **Academy** (`/academy/*`) — Free courses, paid courses, workshops, webinars
- **Screeners** (`/screeners/*`) — Swing trades, equity stocks, high ROE, low debt
- **Blog** (`/blog`, `/blog/:id`) — Article listing + detail view
- **About** (`/about`) — Team, story, stats, regulatory disclosure
- **Contact** (`/contact`) — Contact form with API integration
- **Admin** (`/admin/*`) — Dashboard stats, CRUD for reports, blogs, and contact submissions

## User preferences

- SEBI regulatory language and Indian financial market context throughout
- Green primary (#1a9c5b), amber accent, white glassmorphism design
- Inter font, smooth card hover animations, btn-glow on primary CTAs
- Marathi language toggle in navbar (decorative)

## Gotchas

- Run `pnpm --filter @workspace/api-spec run codegen` after any OpenAPI spec changes before editing frontend hooks.
- The `card-hover` class is defined in `index.css` — it's separate from the `glass-card` hover effect.
- Screener hooks must all be called unconditionally (hooks rules), then select the right result by type.
- Admin routes must NOT be wrapped in the site `<Layout>` — they use `AdminLayout` instead.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
