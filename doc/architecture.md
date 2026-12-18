# TaskFlow — Backend Architecture

> Status: design specification, pre-implementation.
> Scope: Express + TypeScript JSON API backed by PostgreSQL on Neon, accessed with Drizzle ORM.
> Companion documents: [`api.md`](./api.md) (HTTP contract) and [`erd.md`](./erd.md) (entity relationship diagram).
> The frontend (Next.js, React, shadcn/ui, Tailwind) is intentionally deferred and is **not** part of this design.

Existing draft notes live in `docs/`. This `doc/` set is the working specification for implementation; where the two differ, the differences are listed in [§16 Open decisions](#16-open-decisions-to-confirm-before-coding).

---

## 1. Purpose and scope

TaskFlow is a desktop-first project and task management application. The API must support the flows shown in the Figma reference (Overview Dashboard, Project Kanban Board, Design System):

- Registering and signing in with email/password.
- Workspaces ("Acme Studio") with `owner` / `admin` / `member` roles.
- Projects with a health status (`on_track`, `at_risk`, `off_track`, `completed`), a project lead, dates, and derived progress.
- Tasks grouped on a Kanban board with four fixed columns (`todo`, `in_progress`, `in_review`, `done`), ordering/position within columns, priority, due dates, multiple assignees, and labels.
- Comments on tasks.
- A workspace activity feed and dashboard summary.

**Out of scope for v1:** frontend code, CORS, social login, refresh tokens, password reset, email delivery, workspace invitations by email, notifications, file attachments, timeline/dependencies, billing, soft deletes, and historical analytics comparisons.

All HTTP behavior (envelopes, endpoints, request/response examples, status codes) is specified in [`api.md`](./api.md).

---

## 2. System overview

```text
┌──────────────────────┐        HTTPS / JSON        ┌──────────────────────────────────────────┐
│ Future frontend      │ ─────────────────────────▶ │ Express API (Node.js 22 + TypeScript)    │
│ (Next.js, deferred)  │ ◀───────────────────────── │  routes → controllers → services → db    │
└──────────────────────┘                            └───────────────────┬──────────────────────┘
                                                                        │ Drizzle ORM
                                                                        ▼
                                                        ┌──────────────────────────────────────┐
                                                        │ PostgreSQL on Neon                   │
                                                        │ (serverless Postgres, pooled conn.)  │
                                                        └──────────────────────────────────────┘
```

The backend is a stateless REST API. All durable state lives in PostgreSQL. Authentication uses stateless Bearer JWTs, so no server-side session store is required in v1. A running server also needs no local filesystem state or in-memory cache for correctness — the only in-memory component is the rate limiter (single-instance only; see [§11](#11-rate-limiting)).

### 2.1 Core domain model

| Concept | Description | Primary table |
| --- | --- | --- |
| User | Registered person who authenticates, joins workspaces, creates content, and can be assigned tasks. | `users` |
| Workspace | Top-level tenant and authorization boundary. Every project, task, label, and activity belongs to exactly one workspace. | `workspaces` |
| Workspace member | Join between a user and a workspace, carrying the user's workspace role. | `workspace_members` |
| Project | A container of tasks inside a workspace, with a lead, health status, dates, and progress. | `projects` |
| Task | A unit of work inside a project, placed in one Kanban column and ordered by `position`. | `tasks` |
| Assignee | Workspace member assigned to a task (many-to-many). | `task_assignees` |
| Label | Workspace-scoped category chip (Website, Design, Content, …) attached to tasks. | `labels`, `task_labels` |
| Comment | Discussion message on a task. | `comments` |
| Activity | Feed event describing a project/task/member change ("Sarah completed a task"). | `activities` |

### 2.2 Statuses, priorities, and derived states

- **Project status** (`project_status`): `on_track` (default), `at_risk`, `off_track`, `completed`. It is a manually managed health indicator; setting it to `completed` does not automatically close tasks.
- **Task status** (`task_status`), which is also the Kanban column: `todo` (default), `in_progress`, `in_review`, `done`. Columns are fixed and always returned in that order.
- **Task priority** (`task_priority`): `low`, `medium` (default), `high`, `urgent`. Priority is not the same thing as labels/category chips.
- **Overdue** is not stored. A task is overdue when `dueDate < current_date` and `status != 'done'`.
- **Project progress** is derived on read when the project has tasks: `round(100 * completedTaskCount / taskCount)`. When a project has no tasks, the stored `projects.progress` value (0–100) is returned, which lets seeded/prototype projects display a value.
- **`completedAt`** is set when a task enters `done` and cleared when it leaves `done`. The database enforces that it is non-null exactly when `status = 'done'`.
- **`position`** is a zero-based, contiguous ordering within `(project_id, status)`: `0..n-1`.

### 2.3 Response envelope

Every JSON response uses one of three shapes. Full definitions and error codes are in [`api.md`](./api.md).

```json
{ "success": true, "data": { } }
```

```json
{ "success": true, "data": [ ], "meta": { "page": 1, "limit": 20, "total": 42, "totalPages": 3 } }
```

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": [{ "path": "body.email", "message": "Invalid email" }],
    "requestId": "9b2f4c6e-1a3d-4f5b-8c7e-2d4f6a8b0c1e"
  }
}
```

---

## 3. Recommended stack

| Layer | Choice | Why |
| --- | --- | --- |
| Runtime | Node.js 22 LTS | Matches the repo's Node/TypeScript direction; has native `fetch`, `crypto.randomUUID`, and global WebSocket. |
| Language | TypeScript 5 (strict, ESM) | Shared types across validation, services, and DB layer. |
| HTTP framework | Express 5 | Specified in `AGENTS.md`; Express 5 forwards rejected promises to the error handler, so no wrapper library is needed. |
| Validation | Zod (v4) | One schema drives request validation and inferred TypeScript types; strict object schemas reject unknown fields. |
| Database | PostgreSQL on Neon | Serverless Postgres, branching for dev/test/preview. |
| DB driver | `@neondatabase/serverless` — `Pool` over WebSocket | Supports interactive SQL transactions (needed for registration and Kanban ordering). See [§3.2](#32-database-client-and-transactions). |
| ORM / migrations | Drizzle ORM + Drizzle Kit | Typed schema and queries; SQL migrations committed in the repo. |
| Password hashing | `argon2` (Argon2id) | OWASP-recommended memory-hard hash. Params: `memoryCost: 19456` KiB, `timeCost: 2`, `parallelism: 1`. |
| Tokens | `jose` (HS256 JWT) | Modern, typed, ESM-native JWT signing/verification with explicit algorithm pinning. |
| Security headers | `helmet` | Sensible defaults; CORS is intentionally not enabled yet. |
| Rate limiting | `express-rate-limit` | Simple IP-based limits for v1; standard `RateLimit` headers. |
| Logging | `pino` + `pino-http` | Structured JSON logs, low overhead, built-in redaction. |
| Config | `dotenv` + Zod-validated env module | Fail fast on missing/invalid environment variables. |
| Testing | Vitest + Supertest | Unit tests for pure helpers; HTTP integration tests against a dedicated Neon test database/branch. |
| Dev tooling | `tsx` (dev runner), `drizzle-kit` (migrations), `@types/*`, `pino-pretty` (dev logs) | Minimal, standard toolchain. |

### 3.1 Dependencies

Runtime:

```text
express  @neondatabase/serverless  drizzle-orm  zod  argon2  jose
helmet  express-rate-limit  pino  pino-http  dotenv
```

Install `ws` only if the API runs on Node < 22 (to set `neonConfig.webSocketConstructor`).

Dev:

```text
typescript  tsx  drizzle-kit  vitest  supertest  @types/express  @types/node
@types/supertest  pino-pretty  eslint  typescript-eslint
```

Scripts (planned `backend/package.json`):

| Script | Purpose |
| --- | --- |
| `dev` | `tsx watch src/server.ts` |
| `build` | `tsc -p tsconfig.json` |
| `start` | `node dist/server.js` |
| `typecheck` | `tsc --noEmit` |
| `lint` | `eslint .` |
| `test` | `vitest run` |
| `db:generate` | `drizzle-kit generate` (creates SQL migration from schema) |
| `db:migrate` | `drizzle-kit migrate` (applies committed migrations) |
| `db:studio` | `drizzle-kit studio` (local inspection) |

### 3.2 Database client and transactions

`AGENTS.md` shows a `neon-http` example. The HTTP driver is fast for single statements but **cannot run interactive transactions**, and registering a user, moving tasks between columns, and reordering a column all need read-then-write atomicity.

**Recommendation:** use one client for the whole API — the Neon serverless `Pool` (WebSocket) with `drizzle-orm/neon-serverless`:

```ts
// backend/src/db/index.ts (planned)
import { Pool, neonConfig } from "@neondatabase/serverless";
import { drizzle } from "drizzle-orm/neon-serverless";
import * as schema from "./schema";
import { env } from "../config/env";

// Node 22 has a global WebSocket. On older Node: neonConfig.webSocketConstructor = ws;

export const pool = new Pool({ connectionString: env.DATABASE_URL });
export const db = drizzle({ client: pool, schema });
```

- Use Neon's **pooled** connection string (`-pooler` host) for the API runtime.
- Drizzle Kit migrations use a **direct** (non-pooled) connection: `MIGRATION_DATABASE_URL` if set, otherwise `DATABASE_URL` (see `drizzle.config.ts`).
- All write operations that touch more than one row/table use `db.transaction(async (tx) => { ... })`.
- Read-only operations use `db` directly.
- If the deployment target later becomes an edge/HTTP-only runtime, services can be migrated to `neon-http` with single-statement SQL/`db.batch`, but that is a deliberate later change, not part of v1.

### 3.3 Migrations

- Schema lives in `backend/src/db/schema.ts` (Drizzle table definitions + enums + indexes).
- Generate SQL with `drizzle-kit generate`; files land in `backend/drizzle/` and **are committed**.
- Apply with `drizzle-kit migrate` before starting the API against a new database or branch.
- Postgres-specific items (partial unique index for one owner per workspace, functional unique index on `lower(name)` for labels, CHECK constraints) are written in Drizzle schema/index definitions; if Drizzle Kit cannot express one, add it in the generated migration and document it in `schema.ts`.
- Never edit an applied migration; add a new one instead.

---

## 4. Folder and module structure

Only `backend/` is to be created during the implementation phase:

```text
Group-38-TaskFlow/
├── backend/
│   ├── src/
│   │   ├── app.ts                  # Express app assembly (no listen())
│   │   ├── server.ts               # env load, DB check, listen(), graceful shutdown
│   │   ├── config/
│   │   │   └── env.ts              # Zod-validated process.env
│   │   ├── db/
│   │   │   ├── index.ts            # Neon Pool + drizzle client
│   │   │   ├── schema.ts           # tables, enums, indexes, relations
│   │   │   └── migrate.ts          # optional programmatic migration runner
│   │   ├── routes/
│   │   │   ├── index.ts            # mounts every router under /api and /api/v1
│   │   │   ├── auth.routes.ts
│   │   │   ├── users.routes.ts
│   │   │   ├── workspaces.routes.ts
│   │   │   ├── projects.routes.ts
│   │   │   ├── tasks.routes.ts
│   │   │   ├── labels.routes.ts
│   │   │   ├── comments.routes.ts
│   │   │   └── dashboard.routes.ts
│   │   ├── controllers/            # one per route module; HTTP only
│   │   ├── services/               # business rules + SQL
│   │   │   ├── auth.service.ts
│   │   │   ├── users.service.ts
│   │   │   ├── workspaces.service.ts
│   │   │   ├── projects.service.ts
│   │   │   ├── tasks.service.ts
│   │   │   ├── board-order.ts      # pure functions for column position math
│   │   │   ├── labels.service.ts
│   │   │   ├── comments.service.ts
│   │   │   ├── activity.service.ts
│   │   │   ├── dashboard.service.ts
│   │   │   └── access.service.ts   # membership/role/ownership checks
│   │   ├── schemas/                # Zod input schemas per module
│   │   ├── middleware/
│   │   │   ├── request-id.ts
│   │   │   ├── require-auth.ts
│   │   │   ├── validate.ts         # validates body / query / params
│   │   │   ├── content-type.ts     # 415 when a body is sent as non-JSON
│   │   │   ├── rate-limit.ts
│   │   │   ├── not-found.ts
│   │   │   └── error-handler.ts
│   │   ├── lib/
│   │   │   ├── app-error.ts        # AppError class + error codes
│   │   │   ├── password.ts         # Argon2id hash/verify + dummy hash
│   │   │   ├── jwt.ts              # sign/verify, duration parsing
│   │   │   ├── pagination.ts       # page/limit parsing + meta builder
│   │   │   ├── dates.ts            # YYYY-MM-DD helpers, overdue check
│   │   │   ├── slug.ts             # slugify + unique suffix
│   │   │   └── logger.ts           # pino instance + redaction
│   │   ├── types/
│   │   │   ├── express.d.ts        # req.auth, req.id augmentation
│   │   │   └── dto.ts              # response mapper types
│   │   └── utils/
│   │       └── async.ts            # only if a helper is needed; Express 5 handles rejections
│   ├── tests/
│   │   ├── setup.ts                # test DB env, migrate/truncate helpers
│   │   ├── helpers/                # factories: createUser, createWorkspace, ...
│   │   ├── unit/                   # board-order, slug, dates, jwt, password
│   │   └── integration/            # one spec per route module
│   ├── drizzle/                    # generated SQL migrations + meta (committed)
│   ├── drizzle.config.ts
│   ├── .env.example
│   ├── package.json
│   └── tsconfig.json
├── doc/                            # this specification
├── docs/                           # earlier draft notes (left untouched)
├── AGENTS.md
└── README.md
```

### 4.1 Layer rules

| Layer | May do | Must not do |
| --- | --- | --- |
| `routes` | Declare paths, attach `requireAuth`, `validate`, controller | Contain logic or access DB |
| `controllers` | Read validated `req.body/query/params/auth`, call one service function, send envelope with status code | Contain business rules, authorization logic, SQL |
| `services` | Business rules, authorization checks that need data, transactions, SQL via Drizzle, activity writes, DTO mapping | Read `req`/`res` or set HTTP status |
| `schemas` | Zod input parsing/coercion; shared primitives (uuid, date, email, pagination) | Import Express |
| `middleware` | Cross-cutting request concerns | Domain logic |
| `db` | Schema, client, connection | HTTP knowledge |

Controllers never return raw DB rows. Services return explicit DTOs (camelCase keys, no `passwordHash`, no internal-only columns) assembled in one place per module (e.g., `toTaskDto(row)`).

---

## 5. Request lifecycle

```text
Client
  → request-id middleware        assigns req.id; sets X-Request-Id response header
  → pino-http                    structured access log on response finish
  → helmet                       security headers
  → express.json({ limit })      parses JSON; 413 handled by error handler
  → content-type guard           POST/PUT/PATCH with a body must be application/json (415)
  → rate limiter                 global limit (auth routes get an extra stricter limiter)
  → router
      → requireAuth (if protected)   verifies Bearer JWT → req.auth = { userId }
      → validate({ body, query, params })   Zod parse → 400 VALIDATION_ERROR on failure
      → controller
          → service
              → access.service (membership / role checks) → SQL via Drizzle
              → domain mutation + activity in one transaction (when needed)
              → DTO
  → res.status(...).json(envelope)
  → (on any error) centralized error handler → standard error envelope
```

Rules:

- 404 middleware runs after all routers for unknown routes → `NOT_FOUND`.
- Every async controller is `async (req, res)`; Express 5 forwards rejections to the error handler automatically.
- The error handler is registered last and is the only place that formats error responses.
- `app.ts` exports the app without calling `listen()` so Supertest can exercise it directly; `server.ts` calls `listen()`.

---

## 6. Database schema

All primary keys are `uuid NOT NULL DEFAULT gen_random_uuid()` unless stated otherwise. All timestamps are `timestamptz NOT NULL DEFAULT now()`. Calendar dates are `date` (`YYYY-MM-DD`). Application code sets `updated_at` explicitly on updates (no triggers in v1). Soft deletes are not used.

### 6.1 Enums

| Enum | Values |
| --- | --- |
| `workspace_role` | `owner`, `admin`, `member` |
| `project_status` | `on_track`, `at_risk`, `off_track`, `completed` |
| `task_status` | `todo`, `in_progress`, `in_review`, `done` |
| `task_priority` | `low`, `medium`, `high`, `urgent` |
| `activity_type` | `task_created`, `task_updated`, `task_completed`, `task_assigned`, `project_created`, `project_updated`, `member_added`, `member_role_changed`, `member_removed` |

### 6.2 `users`

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `id` | `uuid` | PK, default `gen_random_uuid()` | |
| `email` | `text` | NOT NULL, UNIQUE, CHECK `email = lower(email)` AND length 3–254 | Normalized (trim + lowercase) in service before write |
| `name` | `text` | NOT NULL, CHECK `char_length(btrim(name)) BETWEEN 1 AND 120` | |
| `avatar_url` | `text` | NULL, CHECK `char_length(avatar_url) <= 2048` | Optional URL |
| `password_hash` | `text` | NOT NULL | Argon2id encoded hash; never returned or logged |
| `created_at` | `timestamptz` | NOT NULL, default `now()` | |
| `updated_at` | `timestamptz` | NOT NULL, default `now()` | Set by service on update |

Indexes: `UNIQUE (email)`.

### 6.3 `workspaces`

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `id` | `uuid` | PK | |
| `name` | `text` | NOT NULL, CHECK trimmed length 1–120 | e.g. "Acme Studio" |
| `slug` | `text` | NOT NULL, UNIQUE, CHECK `slug ~ '^[a-z0-9]+(-[a-z0-9]+)*$'` AND length ≤ 80 | Server-generated, immutable in v1 |
| `description` | `text` | NULL, CHECK length ≤ 1000 | |
| `plan` | `text` | NOT NULL, default `'free'`, CHECK `plan IN ('free','pro')` | Not client-editable in v1; billing deferred |
| `owner_id` | `uuid` | NOT NULL, FK → `users.id` ON DELETE RESTRICT | Mirrors the single `owner` membership |
| `created_at` | `timestamptz` | NOT NULL, default `now()` | |
| `updated_at` | `timestamptz` | NOT NULL, default `now()` | |

Indexes: `UNIQUE (slug)`; index on `(owner_id)`.

### 6.4 `workspace_members`

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `id` | `uuid` | PK | |
| `workspace_id` | `uuid` | NOT NULL, FK → `workspaces.id` ON DELETE CASCADE | |
| `user_id` | `uuid` | NOT NULL, FK → `users.id` ON DELETE CASCADE | |
| `role` | `workspace_role` | NOT NULL, default `'member'` | |
| `joined_at` | `timestamptz` | NOT NULL, default `now()` | |

Indexes and constraints:

- `UNIQUE (workspace_id, user_id)` — a user joins a workspace at most once.
- Index `(user_id)` — "list my workspaces".
- Partial unique index `ON workspace_members (workspace_id) WHERE role = 'owner'` — at most one owner membership per workspace.
- Service keeps `workspaces.owner_id`, the `owner` membership row, and the absence of any other owner role in sync inside one transaction. Ownership transfer is deferred, so after creation this invariant never changes in v1.

### 6.5 `projects`

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `id` | `uuid` | PK | |
| `workspace_id` | `uuid` | NOT NULL, FK → `workspaces.id` ON DELETE CASCADE | Tenant boundary |
| `name` | `text` | NOT NULL, CHECK trimmed length 1–160 | e.g. "Website Redesign" |
| `description` | `text` | NULL, CHECK length ≤ 2000 | |
| `status` | `project_status` | NOT NULL, default `'on_track'` | Health status |
| `lead_id` | `uuid` | NULL, FK → `users.id` ON DELETE SET NULL | Must be a member of the project's workspace |
| `start_date` | `date` | NULL | |
| `due_date` | `date` | NULL | |
| `progress` | `integer` | NOT NULL, default `0`, CHECK `progress BETWEEN 0 AND 100` | Fallback value only when the project has no tasks |
| `created_by` | `uuid` | NOT NULL, FK → `users.id` ON DELETE RESTRICT | |
| `created_at` | `timestamptz` | NOT NULL, default `now()` | |
| `updated_at` | `timestamptz` | NOT NULL, default `now()` | Bumped by project updates only; task changes do not touch it in v1 |

Table CHECK: `start_date IS NULL OR due_date IS NULL OR due_date >= start_date`.

Indexes: `(workspace_id, updated_at DESC)`, `(workspace_id, status)`, `(lead_id)`.

Progress returned by the API (`effectiveProgress`): if the project has at least one task, `round(100 * completedTaskCount / taskCount)`; otherwise the stored `progress`. This is computed on read and never written back during task mutations.

### 6.6 `tasks`

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `id` | `uuid` | PK | |
| `workspace_id` | `uuid` | NOT NULL, FK → `workspaces.id` ON DELETE CASCADE | Denormalized for workspace-scoped queries; always equals the project's workspace |
| `project_id` | `uuid` | NOT NULL, FK → `projects.id` ON DELETE CASCADE | |
| `title` | `text` | NOT NULL, CHECK trimmed length 1–200 | |
| `description` | `text` | NULL, CHECK length ≤ 10000 | |
| `status` | `task_status` | NOT NULL, default `'todo'` | Kanban column |
| `priority` | `task_priority` | NOT NULL, default `'medium'` | |
| `start_date` | `date` | NULL | |
| `due_date` | `date` | NULL | |
| `position` | `integer` | NOT NULL, default `0`, CHECK `position >= 0` | Zero-based order within `(project_id, status)` |
| `created_by` | `uuid` | NOT NULL, FK → `users.id` ON DELETE RESTRICT | |
| `completed_at` | `timestamptz` | NULL | Set on entering `done`, cleared on leaving `done` |
| `created_at` | `timestamptz` | NOT NULL, default `now()` | |
| `updated_at` | `timestamptz` | NOT NULL, default `now()` | Set by the service whenever the task changes (including moves) |

Table CHECKs:

- `start_date IS NULL OR due_date IS NULL OR due_date >= start_date`
- `(status = 'done') = (completed_at IS NOT NULL)` — prevents inconsistent completion state.
- `workspace_id` cannot be checked against `projects` by a simple CHECK; the service always derives it from the project row and never accepts it from a client.

Indexes: `(project_id, status, position)`, `(workspace_id, status)`, `(workspace_id, due_date)`, `(created_by)`.

Position invariant: for each `(project_id, status)` group, positions are exactly `0..n-1` with no gaps or duplicates. This is maintained by services inside a project-level advisory lock (see [§6.12](#612-transactions-and-concurrency)); a plain unique index on `(project_id, status, position)` is deliberately **not** added because shifting positions in place would transiently violate it. If desired later, add a `DEFERRABLE INITIALLY DEFERRED` unique constraint in a migration.

### 6.7 `task_assignees`

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `id` | `uuid` | PK | |
| `task_id` | `uuid` | NOT NULL, FK → `tasks.id` ON DELETE CASCADE | |
| `user_id` | `uuid` | NOT NULL, FK → `users.id` ON DELETE CASCADE | Must be a member of the task's workspace |
| `assigned_by` | `uuid` | NULL, FK → `users.id` ON DELETE SET NULL | Audit |
| `created_at` | `timestamptz` | NOT NULL, default `now()` | |

Indexes: `UNIQUE (task_id, user_id)`; index `(user_id, task_id)` for "tasks assigned to me".

### 6.8 `labels` and `task_labels`

`labels`:

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `id` | `uuid` | PK | |
| `workspace_id` | `uuid` | NOT NULL, FK → `workspaces.id` ON DELETE CASCADE | Labels are workspace-scoped |
| `name` | `text` | NOT NULL, CHECK trimmed length 1–50 | |
| `color` | `text` | NULL, CHECK `color ~ '^#[0-9A-Fa-f]{6}$'` | `#RRGGBB` or null |
| `created_at` | `timestamptz` | NOT NULL, default `now()` | |

Indexes: `UNIQUE INDEX ON labels (workspace_id, lower(name))` — case-insensitive unique name per workspace.

`task_labels`:

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `task_id` | `uuid` | NOT NULL, FK → `tasks.id` ON DELETE CASCADE | |
| `label_id` | `uuid` | NOT NULL, FK → `labels.id` ON DELETE CASCADE | Must belong to the task's workspace |
| `created_at` | `timestamptz` | NOT NULL, default `now()` | |

Constraints: `PRIMARY KEY (task_id, label_id)`; index `(label_id)`.

### 6.9 `comments`

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `id` | `uuid` | PK | |
| `task_id` | `uuid` | NOT NULL, FK → `tasks.id` ON DELETE CASCADE | |
| `author_id` | `uuid` | NOT NULL, FK → `users.id` ON DELETE RESTRICT | |
| `body` | `text` | NOT NULL, CHECK trimmed length 1–5000 | |
| `created_at` | `timestamptz` | NOT NULL, default `now()` | |
| `updated_at` | `timestamptz` | NOT NULL, default `now()` | `updated_at > created_at` is exposed as `isEdited` |

Indexes: `(task_id, created_at)`.

### 6.10 `activities`

| Column | Type | Constraints | Notes |
| --- | --- | --- | --- |
| `id` | `uuid` | PK | |
| `workspace_id` | `uuid` | NOT NULL, FK → `workspaces.id` ON DELETE CASCADE | Feed scope |
| `actor_id` | `uuid` | NOT NULL, FK → `users.id` ON DELETE RESTRICT | User who performed the action |
| `type` | `activity_type` | NOT NULL | |
| `project_id` | `uuid` | NULL, FK → `projects.id` ON DELETE SET NULL | Null once the project is deleted |
| `task_id` | `uuid` | NULL, FK → `tasks.id` ON DELETE SET NULL | Null once the task is deleted |
| `metadata` | `jsonb` | NOT NULL, default `'{}'::jsonb` | Snapshot for rendering, e.g. `{ "taskTitle": "...", "projectName": "..." }` |
| `created_at` | `timestamptz` | NOT NULL, default `now()` | Drives "2 min ago" in the UI (formatted client-side) |

Indexes: `(workspace_id, created_at DESC)`, `(project_id)`, `(task_id)`.

`metadata` keys by type:

| Type | Written when | Metadata keys |
| --- | --- | --- |
| `project_created` | Project created | `projectName` |
| `project_updated` | Project fields changed | `projectName`, `changedFields` (string[]) |
| `member_added` | Membership created | `userId`, `userName`, `role` |
| `member_role_changed` | Membership role changed | `userId`, `userName`, `fromRole`, `toRole` |
| `member_removed` | Membership removed (not self-leave) | `userId`, `userName`, `role` |
| `task_created` | Task created | `taskTitle`, `projectName`, `status` |
| `task_updated` | Task content fields changed | `taskTitle`, `projectName`, `changedFields` |
| `task_assigned` | Assignee set changed | `taskTitle`, `projectName`, `assigneeIds` |
| `task_completed` | Task moved into `done` | `taskTitle`, `projectName` |

No activity is written for reorders, non-`done` status moves, label changes, comments, or task deletion in v1. Writes that produce an activity do so **in the same transaction** as the mutation, with `actor_id` = authenticated user.

### 6.11 Cascade and delete behavior

| Deleted row | Effect |
| --- | --- |
| Workspace | Cascades: `workspace_members`, `projects` (+ tasks + comments + joins + activities of the workspace), `labels`, `activities`. |
| Project | Cascades its `tasks` (and their `task_assignees`, `task_labels`, `comments`). `activities.project_id` and `activities.task_id` become `NULL`. |
| Task | Cascades `task_assignees`, `task_labels`, `comments`. `activities.task_id` becomes `NULL`. |
| Label | Cascades `task_labels`. |
| User | Not supported in v1 (no endpoint). `RESTRICT` foreign keys on authored content prevent accidental user deletion. |

### 6.12 Transactions and concurrency

| Operation | Transaction contents |
| --- | --- |
| Register | Insert user; insert workspace; insert `owner` membership. Hash password **before** opening the transaction. |
| Create workspace | Insert workspace; insert `owner` membership. |
| Add member / change role / remove member | Membership change + activity row. |
| Create / update project | Project write + activity row. |
| Create task | Advisory lock → compute position → insert task (+ assignees, labels) → activities. |
| Move / reorder / delete task | Advisory lock → mutate task rows → re-index affected column(s) → activity (if completed). |
| Replace assignees | Update join rows + activity if set changed. |
| Delete workspace / project | Single `DELETE`; FK cascades do the rest. |

Board mutation locking:

- For any operation that can change task ordering within a project, open a transaction and first run `SELECT pg_advisory_xact_lock(hashtextextended($projectId, 0))`. This serializes board mutations per project without table locks; the lock releases automatically at commit/rollback.
- The service then reads the affected column(s) `ORDER BY position ASC, id ASC`, computes the new ordering in memory (`board-order.ts` pure functions), and writes the changed rows.
- **Create task**: position omitted → append at the end. Position out of range (greater than current length) → append at the end. Position in range → insert at index, shifting existing rows at/after it by +1.
- **Move status** (`PATCH /tasks/:id/status`): remove from source column (compact `0..n-2`); insert into destination column at `position` clamped to `0..destinationLength`; if `status` is unchanged, it behaves as a reorder.
- **Reorder** (`PATCH /tasks/:id/reorder`): move within current column; `position` is clamped to `0..columnLength-1`.
- **Delete task**: remove and compact the remaining rows in its column.
- Every changed task row gets `updated_at = now()`; re-indexed neighbours that only changed `position` also have their `position` updated (no need to bump their `updated_at`; keep `updated_at` for content/status changes only).

Drizzle error handling: unique violations surface as PostgreSQL error code `23505` (check both `err.code` and `err.cause?.code`); the error handler maps them to `409 CONFLICT` (see [§9](#9-error-handling)).

### 6.13 Service-level integrity rules

Enforced in services (in addition to DB constraints):

1. A workspace-scoped request loads a membership for `(req.auth.userId, workspaceId)`. If the workspace does not exist or there is no membership → `404 NOT_FOUND` (generic message; do not reveal existence).
2. Role-gated actions on a resource the caller can already see → `403 FORBIDDEN`.
3. Resources addressed by their own id (`/projects/:projectId`, `/tasks/:taskId`, `/comments/:commentId`, `/labels/:labelId`) resolve their workspace through joins; the caller must be a member of that workspace, else `404 NOT_FOUND`.
4. `task.workspace_id` is always copied from the project; `project_id` is never changeable after creation.
5. `assigneeIds` must all be members of the task's workspace; `leadId` must be a member of the project's workspace; `labelIds` must all belong to the task's workspace. Violations → `400 VALIDATION_ERROR` with a `details` entry naming the offending field.
6. `startDate <= dueDate` whenever both are present, checked on the **merged** state for PATCH requests.
7. `completedAt` is set/cleared only by the status-change logic; PATCH content never touches it.
8. `progress` input is only stored on `projects.progress`; read responses always return the effective (derived-first) value.
9. After any task mutation, the affected column(s) satisfy the contiguous `0..n-1` invariant.
10. Activity rows are inserted by the same service call that performs the mutation.

---

## 7. Authentication and authorization

### 7.1 Registration and login

- `POST /api/v1/auth/register`:
  1. Validate body (`name`, `email`, `password`); trim `name`, normalize `email` (`trim().toLowerCase()`).
  2. Hash password with Argon2id before opening the DB transaction.
  3. Transaction: insert `users`; generate workspace name `${name}'s Workspace` (truncated to 120 chars) and a unique slug; insert `workspaces` (`owner_id = user.id`); insert `workspace_members` (`role = 'owner'`).
  4. Sign access token; respond `201` with user, default workspace, token.
  5. A concurrent duplicate email is caught via PG `23505` → `409 CONFLICT`.
- `POST /api/v1/auth/login`:
  1. Validate body; normalize `email`.
  2. Look up user by email. If not found, verify the password against a precomputed dummy Argon2id hash anyway (constant-ish response time), then return the same `401 UNAUTHORIZED` "Invalid email or password".
  3. Verify hash with `argon2.verify`; on failure return the same generic 401.
  4. Sign token; respond `200`.
- Password rules: 8–128 characters, no trim; no composition rules (NIST-style length guidance). Max length bounds Argon2 work.
- Passwords and hashes are never returned in any response or written to logs.

### 7.2 JWT access tokens

- Algorithm: `HS256` only; verification pins `algorithms: ['HS256']`, `issuer`, and `audience`.
- Secret: `JWT_SECRET` (at least 32 characters, validated at startup). No default value.
- Claims: `sub` (user UUID), `iss` (`JWT_ISSUER`, default `taskflow-api`), `aud` (`JWT_AUDIENCE`, default `taskflow-web`), `iat`, `exp`. No roles or email in the token — workspace roles are read from the database on each request so role changes take effect immediately.
- Lifetime: `JWT_EXPIRES_IN`, default `7d`. No refresh tokens in v1. Auth responses return `tokenType: "Bearer"` and `expiresIn` as **seconds**.
- Header format: `Authorization: Bearer <token>`. Missing header, wrong scheme, malformed token, bad signature, wrong issuer/audience, or expired token all → `401 UNAUTHORIZED` with `WWW-Authenticate: Bearer`. The client must log in again; no distinction between "expired" and "invalid" is exposed.
- `requireAuth` does not query the database; it only verifies the token and sets `req.auth = { userId: payload.sub }`. Authorization checks in services load the membership row.

### 7.3 RBAC

Workspace roles: `owner`, `admin`, `member`. There are no project-level membership rows in v1; access to a project is inherited from workspace membership. "Project lead" is a designation (`projects.lead_id`), not a role, and grants a few project-scoped permissions to a `member`.

| Action | owner | admin | member |
| --- | --- | --- | --- |
| View workspace, members, projects, tasks, comments, labels, dashboard | Yes | Yes | Yes |
| Create projects | Yes | Yes | Yes |
| Update workspace name/description | Yes | Yes | No |
| Delete workspace | Yes | No | No |
| Add a `member` (existing registered user) | Yes | Yes | No |
| Add an `admin` | Yes | No | No |
| Remove a `member` | Yes | Yes | No |
| Remove an `admin` | Yes | No | No |
| Change a role (`admin` ↔ `member`) | Yes | No | No |
| Change/remove the `owner` membership | No | No | No (ownership transfer deferred) |
| Leave workspace (remove own membership) | No | Yes | Yes |
| Update project | Yes | Yes | Only if project lead |
| Delete project | Yes | Yes | No |
| Create, edit, move, reorder, assign tasks and set labels | Yes | Yes | Yes |
| Delete task | Yes | Yes | Only if task creator or project lead |
| Create/edit/delete labels | Yes | Yes | No |
| Create comments | Yes | Yes | Yes |
| Edit/delete any comment | Yes | Yes | Only own comments |

Enforcement helper in `access.service.ts` (always called from the service layer, never only from controllers):

```ts
type WorkspaceAccess = { membershipId: string; role: 'owner' | 'admin' | 'member' };

// Throws NOT_FOUND (404) when the workspace is missing or the user is not a member.
async function requireWorkspaceMember(userId: string, workspaceId: string, tx?): Promise<WorkspaceAccess>;

// Throws FORBIDDEN (403) when the caller's role is not in the allowed set.
function assertWorkspaceRole(access: WorkspaceAccess, allowed: WorkspaceRole[], message?: string): void;
```

- Owner protection: the owner's membership row cannot be updated or deleted; `PATCH`/`DELETE` on it → `403 FORBIDDEN` with a clear message ("The workspace owner cannot be modified in v1").
- Self-leave: `DELETE /workspaces/:workspaceId/members/:membershipId` where the membership belongs to the caller is allowed for `admin`/`member`; not for the `owner`. It does not write `member_removed` (the actor is the removed user).
- Removing/demoting the last admin is allowed (no minimum-admin rule).
- `currentUserRole` is computed per request from the caller's membership and included on workspace responses.

---

## 8. Validation strategy

- All input is validated at the boundary by `validate({ body?, query?, params? })` middleware using Zod schemas from `src/schemas/`.
- Request bodies: `.strict()` objects — unknown keys → `400 VALIDATION_ERROR`. PATCH bodies require at least one known field.
- Query strings: explicit coercion and bounds (`page` integer ≥ 1; `limit` integer 1–100). CSV list params (e.g. `status=todo,in_review`) are split, trimmed, de-duplicated, and each item validated against its enum.
- Params: `z.string().uuid()` for ids; malformed UUID → `400 VALIDATION_ERROR` at `params.<name>`. Well-formed but unknown/inaccessible id → `404 NOT_FOUND`.
- Strings are trimmed for names/titles/descriptions/comment bodies before length checks; lengths in the schema match the DB CHECK constraints.
- Dates are validated as real calendar dates in `YYYY-MM-DD` form and as ISO 8601 timestamps only where timestamps are accepted (none in v1). Output timestamps are `toISOString()` (UTC, milliseconds, `Z`).
- Unknown request media types: a POST/PUT/PATCH with a body must declare `Content-Type: application/json`, else `415 UNSUPPORTED_MEDIA_TYPE`; malformed JSON → `400 VALIDATION_ERROR` ("Malformed JSON request body"); body over `JSON_BODY_LIMIT` → `413 PAYLOAD_TOO_LARGE`.
- Error details use `{ path: "body.assigneeIds.0", message: "..." }`, where `path` starts with `body`, `query`, or `params`.

---

## 9. Error handling

### 9.1 Mechanism

- `lib/app-error.ts` defines `AppError(statusCode, code, message, details?)` and the error-code union.
- Services throw `AppError` for expected failures (`NOT_FOUND`, `FORBIDDEN`, `CONFLICT`, `UNAUTHORIZED`). Controllers never build error responses.
- `middleware/error-handler.ts` (last middleware) maps errors:

| Thrown thing | Response |
| --- | --- |
| `AppError` | Its status/code/message/details |
| `ZodError` (from validation middleware) | `400 VALIDATION_ERROR`, message "Request validation failed", details array |
| JSON parse error (`SyntaxError` with `status === 400` and `body` property) | `400 VALIDATION_ERROR`, message "Malformed JSON request body" |
| Body too large (`type === 'entity.too.large'`) | `413 PAYLOAD_TOO_LARGE` |
| PG error `23505` (unique violation) | `409 CONFLICT`, generic message for the constraint (services usually pre-check and throw a specific one first) |
| PG error `23503` (FK violation, e.g. race where a referenced row was deleted) | `409 CONFLICT` or `400 VALIDATION_ERROR` if caused by client-supplied ids |
| PG error `23514` (CHECK violation) | `400 VALIDATION_ERROR` |
| PG error `22P02` (invalid enum/uuid text) | `400 VALIDATION_ERROR` |
| Anything else | Log at `error` with requestId and stack; respond `500 INTERNAL_ERROR` with a generic message |

- PG errors from Drizzle may be wrapped; read `err.code ?? err.cause?.code`.
- In production, unexpected-error responses never include stack traces, driver messages, or SQL.
- `detail` (DB constraint message) may be used in the log, not in the response.
- If `res.headersSent`, delegate to Express's default handler.

### 9.2 Error response shape

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": [{ "path": "body.email", "message": "Invalid email" }],
    "requestId": "9b2f4c6e-1a3d-4f5b-8c7e-2d4f6a8b0c1e"
  }
}
```

`details` is present only for `VALIDATION_ERROR`. `requestId` always matches the `X-Request-Id` response header and the corresponding log line. Canonical examples for every error code are in [`api.md`](./api.md#34-error-response).

| Code | HTTP | Typical cause |
| --- | --- | --- |
| `VALIDATION_ERROR` | 400 | Zod failure, malformed JSON, bad enum/UUID text, CHECK failure |
| `UNAUTHORIZED` | 401 | Missing/invalid/expired token, wrong login credentials |
| `FORBIDDEN` | 403 | Authenticated member lacks the role/permission for a visible resource |
| `NOT_FOUND` | 404 | Resource missing, or hidden because the caller is not a member |
| `CONFLICT` | 409 | Duplicate email, duplicate membership, duplicate label name, state conflict |
| `PAYLOAD_TOO_LARGE` | 413 | JSON body over the limit |
| `UNSUPPORTED_MEDIA_TYPE` | 415 | Non-JSON content type on a request with a body |
| `RATE_LIMITED` | 429 | Rate limit exceeded |
| `INTERNAL_ERROR` | 500 | Unexpected server/DB failure |
| `SERVICE_UNAVAILABLE` | 503 | Reserved: DB unreachable at startup/readiness check |

---

## 10. API versioning and compatibility

- Versioned base prefix: `/api/v1` (full URL in [`api.md`](./api.md)).
- `GET /api/health` is unversioned and public.
- Additive changes (new optional fields, new endpoints, new nullable fields in responses) ship within `v1`. Clients must ignore unknown response fields.
- Breaking changes (renamed/removed fields, changed semantics, stricter validation) require `/api/v2`.
- Adding enum values is treated as additive but announced in release notes; clients should render unknown values gracefully.
- Deprecations: `Deprecation` and `Sunset` response headers plus changelog notes before removal.
- No content negotiation beyond JSON; errors and successes are always `application/json` (except `204`, which has no body).

---

## 11. Rate limiting

Applied after the body parser and before routers, keyed by client IP (`req.ip`; configure `TRUST_PROXY` correctly when deployed behind a proxy/load balancer).

| Scope | Default | Env override | Notes |
| --- | --- | --- | --- |
| Global limiter on `/api` | 300 requests / 15 min / IP | `RATE_LIMIT_WINDOW_MS`, `RATE_LIMIT_MAX` | `/api/health` is excluded |
| Auth limiter on `POST /api/v1/auth/register` and `POST /api/v1/auth/login` | 10 requests / 15 min / IP | `AUTH_RATE_LIMIT_MAX` (same window) | Stacks on top of the global limiter |

- 429 response: standard error envelope with `RATE_LIMITED`, plus `Retry-After` (seconds) and standard `RateLimit` / `RateLimit-Policy` headers (provided by `express-rate-limit`). Successful/limited responses also carry `RateLimit` headers.
- Disable or raise limits only in tests (`NODE_ENV=test` uses a no-op limiter unless `RATE_LIMIT_TEST=1`).
- v1 uses the default in-memory store, which is per-process. If the API runs multiple instances behind a load balancer, switch to a shared store (e.g., Redis/Upstash) before scaling out; this is a deployment-time change with no API impact.
- Rate limiting complements but does not replace the constant-time login behavior in [§7.1](#71-registration-and-login).

---

## 12. Logging and observability

- `pino` JSON logs to stdout. `LOG_LEVEL` (`trace|debug|info|warn|error|fatal|silent`, default `info`). `pino-pretty` is a dev-only transport when `NODE_ENV=development`.
- `pino-http` logs one line per completed request: `requestId`, `method`, `path` (without query string when sensitive), `statusCode`, `durationMs`, `userId` (when authenticated), `ip`. It does not log request/response bodies.
- `request-id` middleware: accept `X-Request-Id` from the client if it matches `^[A-Za-z0-9._-]{1,64}$`; otherwise generate `crypto.randomUUID()`. Echo it on the response and put it on `req.id`. The error handler includes it in error bodies as `requestId`.
- Redaction paths: `req.headers.authorization`, `req.headers.cookie`, `res.headers["set-cookie"]`, `password`, `*.password`, `token`, `*.token`, `passwordHash`, `*.passwordHash`.
- Never log: passwords, password hashes, full JWT tokens, `Authorization` header values, or raw request bodies. Login failures are logged at `warn` with `requestId` and IP only (no email, to avoid PII sprawl).
- Errors: expected `AppError`s (4xx) are logged at `info`/`warn` without stack traces. Unexpected errors are logged at `error` with stack, `requestId`, and route context.
- Server lifecycle: `server.ts` logs startup (port, environment — not secrets) and handles `SIGINT`/`SIGTERM` by closing the HTTP server and the Neon pool.
- Domain audit/feed lives in the `activities` table, separate from operational logs. Metrics/tracing (OpenTelemetry, Prometheus) are deferred.

---

## 13. Configuration and environment variables

`backend/.env.example` (placeholders only; copy to `.env`, never commit `.env`):

```dotenv
# Server
NODE_ENV=development
PORT=4000
TRUST_PROXY=false
LOG_LEVEL=info
JSON_BODY_LIMIT=100kb

# Database (Neon)
# Runtime: pooled connection string (host contains "-pooler")
DATABASE_URL=postgresql://user:password@ep-xxxx-pooler.region.aws.neon.tech/taskflow?sslmode=require
# Migrations: direct (non-pooled) connection string; falls back to DATABASE_URL if unset
MIGRATION_DATABASE_URL=postgresql://user:password@ep-xxxx.region.aws.neon.tech/taskflow?sslmode=require

# Auth
JWT_SECRET=replace-with-at-least-32-random-characters
JWT_EXPIRES_IN=7d
JWT_ISSUER=taskflow-api
JWT_AUDIENCE=taskflow-web

# Password hashing (Argon2id)
ARGON2_MEMORY_COST=19456
ARGON2_TIME_COST=2
ARGON2_PARALLELISM=1

# Rate limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX=300
AUTH_RATE_LIMIT_MAX=10

# Reserved for the future frontend phase; unused in v1 (CORS stays disabled)
# FRONTEND_URL=http://localhost:3000
```

Rules:

- `src/config/env.ts` parses `process.env` with Zod at import time and exits with a readable error if a required variable is missing/invalid.
- Required: `DATABASE_URL`, `JWT_SECRET`. `JWT_SECRET` must be ≥ 32 characters; the placeholder value is rejected when `NODE_ENV=production`.
- Defaults: `NODE_ENV=development`, `PORT=4000`, `TRUST_PROXY=false`, `LOG_LEVEL=info`, `JSON_BODY_LIMIT=100kb`, `JWT_EXPIRES_IN=7d`, `JWT_ISSUER=taskflow-api`, `JWT_AUDIENCE=taskflow-web`, `ARGON2_MEMORY_COST=19456`, `ARGON2_TIME_COST=2`, `ARGON2_PARALLELISM=1`, `RATE_LIMIT_WINDOW_MS=900000`, `RATE_LIMIT_MAX=300`, `AUTH_RATE_LIMIT_MAX=10`.
- `TRUST_PROXY`: `false` (default), a number of proxy hops (e.g. `1`), or an Express trust-proxy string. Must be set correctly for rate limiting to see real client IPs.
- Tests set `NODE_ENV=test` and point `DATABASE_URL` at a dedicated Neon test branch/database. Never run tests against development or production data.
- In production, terminate TLS at the hosting proxy; the app still expects `sslmode=require` in the Neon connection string.
- `FRONTEND_URL` is documented but unused until the frontend phase enables CORS with an explicit origin allowlist.

---

## 14. Data flow for key operations

### 14.1 Register

```text
POST /api/v1/auth/register {name, email, password}
  → validate (Zod strict) → normalize email
  → argon2.hash(password)                                  [outside transaction]
  → BEGIN
      INSERT users
      generate slug (slugify(name) + suffix on collision)
      INSERT workspaces (owner_id = user.id)
      INSERT workspace_members (role = 'owner')
    COMMIT
  → sign JWT (sub = user.id) → 201 { user, workspace, token, tokenType, expiresIn }
On unique-violation (23505 on users.email) → 409 CONFLICT
```

### 14.2 Authenticated request

```text
Authorization: Bearer <jwt>
  → requireAuth: verify signature/iss/aud/exp (HS256) → req.auth = { userId }
  → validate params/query/body
  → controller → service:
        requireWorkspaceMember(userId, workspaceId)  // joins via workspace_members; else 404
        assertWorkspaceRole(...)                     // if role-gated; else 403
        query/mutate via Drizzle (transaction when required)
        map rows → DTO
  → 200/201 { success: true, data }   (or 204 with no body)
```

### 14.3 Add workspace member

```text
POST /api/v1/workspaces/:workspaceId/members {email, role}
  → requireAuth → validate
  → requireWorkspaceMember(caller, workspaceId)
  → owner: may add member|admin; admin: may add member only (role=admin → 403)
  → look up user by normalized email (none → 404 "No user with that email exists")
  → BEGIN
      INSERT workspace_members
      INSERT activities (member_added, metadata { userId, userName, role })
    COMMIT
  → 201 membership DTO
On unique (workspace_id, user_id) → 409 CONFLICT "already a member"
```

### 14.4 Create task

```text
POST /api/v1/projects/:projectId/tasks {title, description?, status?, priority?, startDate?, dueDate?, position?, assigneeIds?, labelIds?}
  → requireAuth → validate body
  → load project + caller membership in one query; not found / not member → 404
  → validate merged dates (startDate <= dueDate)
  → verify every assigneeId is a workspace member, every labelId is in the workspace
  → BEGIN
      pg_advisory_xact_lock(hashtextextended(projectId, 0))
      read target column ordered by position
      compute insert index (append if position omitted/out of range)
      INSERT task (workspace_id = project.workspace_id, created_by = caller, position = index)
      shift rows at/after index by +1 (single UPDATE ... SET position = position + 1)
      INSERT task_assignees / task_labels
      INSERT activities (task_created; plus task_assigned if assignees non-empty)
    COMMIT
  → reload task DTO (assignees, labels, commentCount) → 201
```

### 14.5 Move task between columns (`PATCH /tasks/:taskId/status`)

```text
  → requireAuth → validate { status, position? }
  → resolve task + caller membership; not found / not member → 404
  → BEGIN
      pg_advisory_xact_lock(hashtextextended(task.project_id, 0))
      SELECT task FOR UPDATE; re-check project_id/status
      source = tasks WHERE project_id AND status = oldStatus ORDER BY position
      destination = (same list if status unchanged, else tasks WHERE project_id AND status = newStatus ORDER BY position)
      remove task from source; insert into destination at clamp(position ?? end, 0..destLength)
      applyPositionWrites(changed rows)        // 0..n-1 in both columns
      UPDATE task SET status, position, updated_at,
             completed_at = CASE WHEN newStatus='done' THEN COALESCE(completed_at, now())
                                 ELSE NULL END
      if newStatus = 'done' AND oldStatus <> 'done':
          INSERT activities (task_completed, metadata { taskTitle, projectName })
    COMMIT
  → 200 task DTO
```

### 14.6 Reorder / delete task

- Reorder: same lock and in-memory reorder as above, limited to the task's current column; clamp to `0..columnLength-1`; no activity unless nothing else applies.
- Delete: load task + caller membership and evaluate delete permission (owner/admin, task creator, or project lead; else 403). Transaction: advisory lock → delete row (assignees, labels, comments cascade) → re-index remaining rows in its column → `204`. Activity rows referencing the task get `task_id = NULL`.

### 14.7 Read board

```text
GET /api/v1/projects/:projectId/board?search=&assigneeId=&labelId=&priority=
  → requireAuth → validate query
  → load project + membership; else 404
  → query tasks for project matching filters, ordered by status column order then position ASC
  → batch-load assignees and labels for the returned task ids (no N+1 queries)
  → batch-load comment counts grouped by task_id
  → group into fixed columns [todo, in_progress, in_review, done] with counts
  → compute effective progress from unfiltered task counts
  → 200 { project: header, columns: [...] }
```

### 14.8 Dashboard summary

```text
GET /api/v1/workspaces/:workspaceId/dashboard/summary
  → requireAuth → requireWorkspaceMember
  → in parallel, scoped to workspaceId:
      count projects
      count tasks WHERE status = 'done'
      count workspace_members
      count tasks WHERE status <> 'done' AND due_date < CURRENT_DATE
  → 200 { totalProjects, tasksCompleted, teamMembers, overdueTasks }
```

### 14.9 Comments

- Create: member check on the task's workspace → insert comment (body trimmed, 1–5000) → `201`. No activity row.
- List: member check → paginate `ORDER BY created_at ASC, id ASC` (or `DESC` when `sort=desc`) → `{ data, meta }`.
- Update/delete: member check first (non-member without access gets 404); then allow only the author, workspace `owner`, or workspace `admin`; otherwise `403`. Update sets `updated_at = now()`; `isEdited` is `updated_at > created_at`.

### 14.10 Delete project / workspace

- Project delete: workspace `owner`/`admin` → single `DELETE FROM projects WHERE id = ...`; cascades tasks/joins/comments; activities keep their rows with `project_id`/`task_id` set to null → `204`.
- Workspace delete: `owner` only → single `DELETE FROM workspaces WHERE id = ...`; cascades memberships, projects, tasks, labels, activities → `204`. The owner's JWT remains cryptographically valid until expiry but grants access to nothing (all workspace-scoped checks return 404).

---

## 15. Testing and security checklist

### 15.1 Testing

- **Unit** (no DB): `board-order.ts` (insert, move, reorder, delete, clamping, empty columns), `slug.ts`, `dates.ts` (overdue, week window, date validation), `jwt.ts` (sign/verify, expiry, wrong issuer/audience/algo), `password.ts`.
- **Integration** (Vitest + Supertest, real Neon test branch): one spec per route module, using `tests/setup.ts` to run committed migrations once and truncate tables between tests. Factories create users/workspaces/projects/tasks through service/HTTP helpers.
- Required cases for every protected route: missing token (401), malformed/expired token (401), non-member (404), wrong role (403), invalid body/params (400), success status + envelope.
- Required domain cases: duplicate email (409), duplicate membership (409), owner protection (403), single-owner invariant, task position invariant after create/move/reorder/delete, `completedAt` set/cleared, `task_completed` activity only on entering `done`, progress derivation with and without tasks, cascade behavior on project/workspace delete, label/assignee cross-workspace rejection.
- `GET /api/health` smoke test.
- CI order: `typecheck` → `lint` → `test`. Integration tests run against a dedicated test database URL secret; never committed.

### 15.2 Security checklist

- `helmet()` enabled; no CORS middleware in v1.
- JSON body size capped (`JSON_BODY_LIMIT`); 415 guard for non-JSON bodies.
- All SQL goes through Drizzle parameterized queries; no string-concatenated SQL.
- Argon2id parameters as in [§3](#3-recommended-stack); plaintext passwords only exist in memory during register/login.
- JWT algorithm pinned to HS256; secret ≥ 32 chars; placeholder rejected in production.
- Strict Zod schemas on body/query/params; output DTOs built explicitly so `password_hash` and internal fields can never leak.
- Generic 404 for resources outside the caller's workspaces; logs record 4xx outcomes without secrets.
- Rate limits on global and auth scopes; `TRUST_PROXY` documented for correct IP detection.
- No secrets in source or logs; `.env` ignored by `.gitignore`; `.env.example` is placeholder-only.
- Dependency updates reviewed; `npm audit` in CI (non-blocking advisory check acceptable for v1).

---

## 16. Open decisions to confirm before coding

These are deliberate choices made in this design that differ from, or refine, the older draft notes in `docs/` or the example in `AGENTS.md`. Confirm before implementation starts.

1. **DB client: Neon `Pool` (WebSocket) instead of `neon-http`.** Needed for interactive transactions in register, task move/reorder, and member management. Uses `drizzle-orm/neon-serverless`. If an HTTP-only/edge runtime is required later, we would need single-statement SQL or `db.batch()` instead.
2. **`expiresIn` is returned in seconds** (OAuth-style numeric value, e.g. `604800`) rather than the string `"7d"`.
3. **`PATCH /api/v1/tasks/:taskId` edits content fields only** (`title`, `description`, `priority`, `startDate`, `dueDate`). Status, position, assignees, and labels use their dedicated endpoints (`/status`, `/reorder`, `/assignees`, `/labels`), keeping board ordering logic in one place.
4. **Label endpoints are included** (`/workspaces/:workspaceId/labels`, `/labels/:labelId`) because task cards expose label chips and `PUT /tasks/:taskId/labels` needs labels to exist.
5. **Users endpoints added:** `GET /api/v1/users/me`, `PATCH /api/v1/users/me`, and `GET /api/v1/users/:userId` (limited profile only when the caller shares a workspace). Email/password changes and account deletion are not in v1.
6. **Ownership transfer is not supported in v1.** The owner membership cannot be changed or removed; admins cannot grant the owner role. Admins can add/remove `member`s and manage only `member` roles; only the owner can grant/revoke `admin`.
7. **Workspace `plan` is not client-editable** (removed from `PATCH /workspaces/:workspaceId`); slug is server-generated and immutable in v1. Creating a workspace never conflicts on slug (a short random suffix resolves collisions).
8. **`progress` is derived on read when tasks exist** (stored `projects.progress` is used only for projects with no tasks). `PATCH /projects/:id` still accepts a stored `progress` value for empty projects.
9. **Dashboard `comparisons`, `timeLabel`, `dueLabel` are not returned.** Relative time/labels are formatted in the frontend from raw timestamps (`createdAt`, `dueDate`) plus server-derived booleans (`isOverdue`). No fake "% vs last month" data.
10. **Activity rows are written only for meaningful mutations** as listed in [§6.10](#610-activities); reorders, non-`done` moves, comments, and label changes don't create activity noise. Activity types add `member_role_changed` and `member_removed` to the earlier draft list.
11. **Soft deletes are omitted from v1** (no `deleted_at` columns).
12. **`docs/` vs `doc/`:** the older drafts in `docs/` remain untouched. After approval, decide whether `docs/` should be removed/redirected to `doc/` or maintained separately.




