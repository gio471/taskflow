# TaskFlow Backend Architecture

## 1. Purpose

TaskFlow is a desktop-first project and task management application. This document defines the backend-only architecture for the current phase: an Express JSON REST API backed by PostgreSQL on Neon through Drizzle ORM.

The frontend is intentionally deferred. Do not add Next.js, React, Tailwind, shadcn/ui, CORS, or API client code until the frontend phase is explicitly requested.

The API design is derived from the TaskFlow Figma reference:

- `01 — Overview Dashboard`: workspace overview, stats, project progress, "My tasks", recent activity
- `02 — Project Kanban Board`: projects, board/list/timeline views, task cards, Kanban columns
- `03 — Design System & Components`: future UI tokens, not backend behavior

## 2. Technology stack

| Layer | Choice | Notes |
| --- | --- | --- |
| Runtime | Node.js with TypeScript | TypeScript is preferred for schemas, routes, and shared types. |
| HTTP framework | Express.js | Modular route/controller/service structure. |
| Validation | Zod | Validate every request body, query, and params at the API boundary. |
| Database | PostgreSQL on Neon | Serverless Postgres; one database per environment. |
| DB driver | `@neondatabase/serverless` | Neon HTTP serverless driver. |
| ORM/query builder | Drizzle ORM + Drizzle Kit | Typed queries, schema, migrations. |
| Auth | Email/password + Bearer JWT | Passwords hashed with Argon2id; JWT access tokens. |
| Config | Environment variables | `DATABASE_URL`, `JWT_SECRET`, `PORT`; no secrets in source. |

## 3. Directory structure

```text
Group-38-TaskFlow/
├── backend/
│   ├── src/
│   │   ├── db/
│   │   │   ├── index.ts          # Neon serverless + Drizzle client
│   │   │   └── schema.ts         # Drizzle table definitions
│   │   ├── routes/               # Express routers; path + middleware wiring
│   │   ├── controllers/          # HTTP request/response translation
│   │   ├── services/             # Domain/business logic; no HTTP details
│   │   ├── middleware/           # auth, validation, error handler
│   │   ├── schemas/              # Zod request/response schemas
│   │   ├── types/                # Shared TypeScript types
│   │   ├── utils/                # password, JWT, date helpers
│   │   ├── app.ts                # Express app assembly
│   │   └── server.ts             # listen() entrypoint
│   ├── drizzle/                  # Generated SQL migrations
│   ├── drizzle.config.ts
│   ├── .env.example
│   ├── package.json
│   └── tsconfig.json
├── docs/
│   ├── architecture.md
│   ├── data-models.md
│   ├── api-reference.md
│   └── glossary.md
└── AGENTS.md
```

## 4. Request flow

```text
HTTP request
  → Express router
  → auth middleware (requireAuth for protected routes)
  → Zod validation (body / query / params)
  → controller
  → service
  → Drizzle query through Neon driver
  → controller
  → JSON response or centralized error handler
```

Rules:

- Routers only declare paths and attach middleware/controllers.
- Controllers read validated input and call services; they do not contain business rules.
- Services own authorization checks that depend on domain data (for example, "is this user a member of the workspace?").
- Database access lives in services or repository modules, not in route handlers.
- All thrown errors flow to one error-handling middleware so response shapes stay consistent.

## 5. Configuration

`backend/.env.example` should document these variables with placeholder values only:

```dotenv
DATABASE_URL=postgresql://user:password@host/dbname?sslmode=require
PORT=4000
JWT_SECRET=replace-with-a-long-random-secret
JWT_EXPIRES_IN=7d
NODE_ENV=development
```

Notes:

- Use the Neon connection string that includes SSL requirements.
- Never commit `.env` or real credentials.
- `JWT_SECRET` must be a long random value in staging/production.
- The default local API port is `4000`.

## 6. Response conventions

All JSON responses use a consistent envelope.

Success with data:

```json
{
  "success": true,
  "data": {
    "id": "uuid"
  }
}
```

Success with a list and pagination:

```json
{
  "success": true,
  "data": [
    {
      "id": "uuid"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 42,
    "totalPages": 3
  }
}
```

Error:

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": [
      {
        "path": "body.title",
        "message": "Title is required"
      }
    ]
  }
}
```

Recommended error codes:

| Code | HTTP status | Meaning |
| --- | --- | --- |
| `VALIDATION_ERROR` | 400 | Zod validation failed |
| `UNAUTHORIZED` | 401 | Missing/invalid/expired access token |
| `FORBIDDEN` | 403 | Authenticated but not allowed |
| `NOT_FOUND` | 404 | Resource does not exist or is not visible to the user |
| `CONFLICT` | 409 | Duplicate email/slug, conflicting state |
| `INTERNAL_ERROR` | 500 | Unexpected server failure |

## 7. Validation strategy

- Define reusable Zod schemas in `backend/src/schemas/`.
- Derive TypeScript types with `z.infer` where possible.
- Validate before controllers run, using middleware such as `validate({ body, query, params })`.
- Coerce query parameters explicitly; do not trust strings from the query string.
- Reject unknown fields with `.strict()` for request bodies.
- Keep database row types separate from public response types so internal columns are never leaked.

Example validation policy:

| Input | Rule |
| --- | --- |
| Email | Normalize to lowercase; valid email format |
| Password | Minimum 8 characters; hashed before storage |
| Title/name | Trimmed; non-empty; max length in `data-models.md` |
| UUID path params | Must be a valid UUID |
| Pagination | `page >= 1`, `1 <= limit <= 100` |
| Dates | ISO 8601 date or timestamp; normalized to UTC |

## 8. Authentication and authorization

### Authentication

- `POST /api/v1/auth/register` creates a user and returns a JWT.
- `POST /api/v1/auth/login` verifies credentials and returns a JWT.
- Protected endpoints require `Authorization: Bearer <token>`.
- Access tokens are stateless JWTs containing at least `sub` (user id) and standard `iat`/`exp` claims.
- Passwords are stored as Argon2id hashes; plaintext passwords are never logged or returned.

### Authorization model

Authorization is workspace-centric:

1. A user must be a member of a workspace to access its projects and tasks.
2. Workspace roles: `owner`, `admin`, `member`.
3. Project roles: `lead`, `member` (derived from the project lead and project membership, if added).
4. Resource-scoped endpoints must verify workspace membership before returning data.
5. Missing resources and resources the user cannot access should both return `404` to avoid leaking existence.

Initial role permissions:

| Action | owner | admin | member |
| --- | --- | --- | --- |
| Update/delete workspace | Yes | No | No |
| Manage workspace members | Yes | Yes | No |
| Create/update/delete project | Yes | Yes | Project lead/member for update; owner/admin for delete |
| Create/update/delete task | Yes | Yes | Yes, within accessible projects |
| Move task between columns | Yes | Yes | Yes, within accessible projects |
| View dashboard/reports | Yes | Yes | Yes |

These rules should be enforced in services, not only in controllers.

## 9. Health check

Implement `GET /api/health` before versioned routes:

```json
{
  "success": true,
  "data": {
    "status": "ok",
    "uptimeSeconds": 123.45
  }
}
```

Keep this endpoint unauthenticated. A later version may add a database `SELECT 1` check; do not make health depend on frontend/CORS configuration.

## 10. Database and migrations

- Define all tables in `backend/src/db/schema.ts`.
- Generate SQL migrations with Drizzle Kit and commit them under `backend/drizzle/`.
- Apply migrations before running the API against a new database.
- Use UUID primary keys generated by PostgreSQL with `gen_random_uuid()`/`uuid` default where supported.
- Use `timestamptz` for all timestamps and store dates as `date` when no time is needed.
- Use enums or checked text values for statuses, roles, and priorities.
- Add indexes for foreign keys and common filters listed in `data-models.md`.

## 11. CORS and frontend integration — deferred

CORS is not enabled in this phase. When a frontend is added:

- Configure `FRONTEND_URL` in the backend.
- Configure `NEXT_PUBLIC_API_URL` in the frontend.
- Enable `cors({ origin: FRONTEND_URL, credentials: true })`.
- Avoid wildcard origins in production.

## 12. Implementation order

1. Initialize the Express + TypeScript backend and `.env.example`.
2. Add Drizzle schema and generate the initial migration.
3. Add auth module (register/login, password hashing, JWT, auth middleware).
4. Add workspace and membership CRUD.
5. Add project CRUD and board summary.
6. Add task CRUD and Kanban move/reorder.
7. Add dashboard endpoints (summary, project progress, my tasks, recent activity).
8. Add centralized validation/error handling and integration tests.
9. Run typecheck/tests and verify `GET /api/health`.

## 13. Decisions recorded here

- API base path: `/api/v1`, with unversioned `GET /api/health`.
- Auth: email/password with JWT access tokens; no sessions/refresh tokens in v1.
- Multi-tenancy: users belong to workspaces; projects and tasks belong to workspaces/projects.
- Kanban columns are fixed at the API level for v1: `todo`, `in_progress`, `in_review`, `done`.
- Percent complete is derived from task counts or stored as an integer that the service keeps in sync; response semantics are defined in `api-reference.md`.
- Soft delete is deferred; v1 uses hard deletes with FK constraints where appropriate.
