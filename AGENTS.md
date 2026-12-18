# AGENTS.md — TaskFlow

Guidance for AI coding agents working in this repository. Read this before making changes.

## Project overview

**TaskFlow** is a desktop-first project/task management app (workspace dashboard + project Kanban board) based on the TaskFlow Figma design.

Figma reference (Page 1):
- `01 — Overview Dashboard`
- `02 — Project Kanban Board`
- `03 — Design System & Components`

**Current phase:** backend/API + database. The frontend will be added later, so do **not** build or wire a Next.js frontend unless explicitly asked.

The Figma/shadcn notes are references for the future UI phase, not a request to implement UI now. See [`shadcn-components.md`](./shadcn-components.md).

## Current tech stack

- **Backend:** Express.js (Node.js), TypeScript preferred.
- **Database:** PostgreSQL on **Neon** (serverless Postgres).
- **DB access:** `@neondatabase/serverless` (Neon serverless driver) + **Drizzle ORM** (`drizzle-orm` / `drizzle-kit`) for schema, migrations, and typed queries.
- **API style:** JSON REST endpoints that can be consumed by a future frontend or other clients.
- **Agent tooling:** installed skills are pinned in `skills-lock.json` and stored as editable files under `.agents/skills/`.

## Deferred / planned stack — do not implement yet

- **Frontend (later):** Next.js (latest stable version), React, TypeScript, App Router.
- **UI (later):** shadcn/ui + Tailwind CSS.
- **Icons (later):** lucide-react unless the future frontend config specifies another icon library.
- **Loading/empty UI (later):** shadcn `Skeleton` for loading states and `Empty` for no-data/no-results states.
- **Frontend/backend integration (later):** CORS and API base URL configuration will be added when the frontend exists.

## Architecture

Use a backend-first structure for now:

```text
Group-38-TaskFlow/
├── backend/                  # Express API (current work)
│   ├── src/routes/           # Route handlers
│   ├── src/controllers/      # Request/response logic
│   ├── src/services/         # Business logic
│   ├── src/middleware/       # Validation, errors, future CORS/auth
│   ├── src/db/               # Neon/Drizzle DB config + schema
│   │   ├── index.ts          # DB client (Neon serverless + Drizzle)
│   │   └── schema.ts         # Drizzle schema definitions
│   ├── drizzle.config.ts     # Drizzle Kit config
│   ├── .env.example          # Required env vars (no secrets)
│   └── ...
├── .agents/skills/           # Installed editable agent skills
├── .gitignore                # Ignore secrets, deps, build output, local files
├── skills-lock.json          # Pins installed skill sources/versions
├── shadcn-components.md      # Future UI component plan (not current work)
└── AGENTS.md
```

Future structure, only when requested:

```text
frontend/                     # Next.js app (do not create yet)
```

> If the repo structure differs, follow the existing structure and update this file.

## Backend (Express) guidelines

- Use Express with a modular structure (`routes` / `controllers` / `services` / `middleware`).
- Use TypeScript where practical; validate request input at API boundaries.
- Return consistent JSON responses and errors.
- Keep secrets in environment variables (`.env`), never in source.
- Add a basic health endpoint: `GET /api/health`.
- Keep domain logic in `services`/`db` layers, not in route handlers.
- Do not add Next.js/frontend scaffolding, UI components, or API client code yet unless explicitly asked.

### CORS — deferred

CORS is not needed for the current backend-only phase. When a frontend is added, enable and configure CORS explicitly for the frontend origin(s):

```ts
import cors from "cors";

app.use(
  cors({
    origin: process.env.FRONTEND_URL ?? "http://localhost:3000",
    credentials: true,
  })
);
```

Do not use insecure wildcard settings in production.

## Database (PostgreSQL / Neon) guidelines

- Use **Neon PostgreSQL** as the primary database.
- Use **`@neondatabase/serverless`** with **Drizzle ORM** in the backend (`backend/src/db`).
- Store the connection string in `DATABASE_URL` (never commit real credentials). Provide `.env.example`.

Example DB client (Node/Express backend):

```ts
// backend/src/db/index.ts
import "dotenv/config";
import { neon } from "@neondatabase/serverless";
import { drizzle } from "drizzle-orm/neon-http";

const sql = neon(process.env.DATABASE_URL!);
export const db = drizzle({ client: sql });
```

- Define tables in `backend/src/db/schema.ts` using Drizzle schema.
- Use Drizzle Kit for migrations (`drizzle.config.ts`); keep migrations in version control.
- Never hardcode connection strings; use `process.env.DATABASE_URL`.
- For local/dev/prod, use the appropriate Neon connection string (and SSL as required by Neon).

## Future frontend guidelines — not current work

When the frontend is explicitly added:

- Use the **Next.js App Router** unless configured otherwise.
- Use TypeScript for new code.
- Keep components small and composable; prefer existing shadcn/ui components before custom UI.
- Follow the TaskFlow design system:
  - Font: Inter
  - Radius: 9px (`0.5625rem`)
  - Primary button spec: height 42px, 12px horizontal padding
  - Type scale: 32/Bold, 24/SemiBold, 14/Regular, 11/Medium
  - Semantic colors mapped to theme tokens.
- Use semantic Tailwind/theme tokens (`bg-primary`, `text-muted-foreground`, etc.); avoid hard-coded hex values except when defining theme tokens.
- Use `gap-*` for spacing; avoid `space-x-*` / `space-y-*`.
- Put API calls in a small client layer (e.g. `src/lib/api.ts`) rather than scattering fetch logic across components.
- Use shadcn `Skeleton` for loading placeholders (dashboard stats, task cards, tables/board columns), including route-level `loading.tsx`.
- Use shadcn `Empty` for no-data/no-results screens (no projects, no tasks in a column, no search results), with a clear title, description, and primary action when appropriate.

## Future frontend/backend integration — deferred

When the frontend exists:

- The Next.js frontend calls the Express API via HTTP.
- Configure:
  - Frontend: `NEXT_PUBLIC_API_URL=http://localhost:4000`
  - Backend: `FRONTEND_URL=http://localhost:3000`
- Enable CORS on the Express side.
- Prefer JSON request/response bodies and standard HTTP status codes.

## Suggested local development flow — current backend phase

1. Add backend dependencies.
2. Copy `.env.example` to `.env` and set `DATABASE_URL` and `PORT`.
3. Run Drizzle migrations when schema changes.
4. Start the Express API (default `http://localhost:4000`).
5. Verify API connectivity with `GET /api/health`.

(Use the actual package scripts once backend `package.json` is added.)

## Coding conventions

- Prefer clear, descriptive names matching the TaskFlow domain (`Project`, `Task`, `Workspace`, `Status`).
- Do not commit secrets, `.env` files, or generated build artifacts.
- Keep changes small and consistent with existing patterns.
- For future UI work, check [`shadcn-components.md`](./shadcn-components.md) for the recommended shadcn component mapping.

## Agent skills / tooling

- Keep `skills-lock.json` in version control. It pins the exact source, commit, and hash of installed skills so the team/agents use consistent versions.
- Keep `.agents/skills/` in version control if these skills are part of the project workflow. Do not ignore it unless the team decides skills are local-only.
- Do not commit local agent state, temp files, secrets, or generated build output. Use `.gitignore`.
- If skills are updated, update them through the skills tooling and commit the resulting `skills-lock.json` + skill file changes together.

## Decision-making workflow

Use **mattpocock/skills** as the team's decision-making framework for non-trivial product, architecture, database, or implementation choices.

- Do not silently make large design decisions. Surface unresolved decisions, options, trade-offs, and a recommendation before coding.
- Prefer `/ask-matt` to choose the right skill/flow when the decision process is unclear.
- Use `/grill-me` or `/grill-with-docs` for planning/design decisions. Use `/grill-with-docs` when the decision should update shared docs such as a glossary or ADRs.
- Use `/to-spec` to record decisions that are already settled, then `/to-tickets` to break implementation work into small tickets when needed.
- Use `/wayfinder` only for work too large for one agent session and involving many decision tickets.
- Record durable architectural/database decisions in the project's configured decision-doc location. If no location is configured, ask before creating one.
- For small reversible choices, decide quickly and keep moving; for one-way or high-blast-radius choices, slow down and confirm with the user.

## Before committing / pushing

- Run lint/typecheck/tests for the area you changed.
- Ensure backend can connect to Neon (`DATABASE_URL` set) and migrations are applied when schema changes.
- Confirm significant decisions were made/recorded using the mattpocock/skills decision workflow where applicable.
- Do not add frontend files yet unless the task explicitly requires them.
- Do not include unrelated file changes.
- Update this `AGENTS.md` when stack or workflow decisions change.
