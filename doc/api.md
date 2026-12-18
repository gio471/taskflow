# TaskFlow — API Specification (v1)

> Status: design specification, pre-implementation.
> Companion documents: [`architecture.md`](./architecture.md) (system design, DB schema, RBAC, env) and [`erd.md`](./erd.md).
> This document is the HTTP contract. Implementation must match it; if a change is needed, update this file first.

---

## 1. Base URL and versioning

| Environment | Base URL |
| --- | --- |
| Local | `http://localhost:4000` |
| Versioned API prefix | `/api/v1` → e.g. `http://localhost:4000/api/v1/projects/:projectId/board` |
| Non-local (example) | `https://api.taskflow.example/api/v1` (HTTPS required) |
| Health check (unversioned) | `GET /api/health` |

- The major version lives in the path (`/api/v1`). Additive changes (new optional request fields, new response fields, new endpoints) ship inside `v1`; breaking changes go to `/api/v2`.
- Clients must ignore unknown response fields and tolerate newly added enum values.
- `GET /api/health` is the only endpoint outside `/api/v1`.

---

## 2. Transport, encoding, and data formats

- All request and response bodies are JSON (`application/json; charset=utf-8`), except `204 No Content` responses which have no body.
- Requests with a body (`POST`, `PUT`, `PATCH`) **must** send `Content-Type: application/json`; otherwise `415 UNSUPPORTED_MEDIA_TYPE`. An empty body with `Content-Type: application/json` is treated as `{}` and then fails schema validation where fields are required.
- Maximum request body size: `100kb` by default (`JSON_BODY_LIMIT`). Larger → `413 PAYLOAD_TOO_LARGE`. Malformed JSON → `400 VALIDATION_ERROR` ("Malformed JSON request body").
- JSON property names are `camelCase` in requests and responses. Database columns are `snake_case` and never exposed directly.
- IDs are UUID strings (`8-4-4-4-12` hex). A malformed UUID in a path/query/body → `400 VALIDATION_ERROR`; a well-formed UUID that doesn't exist or isn't accessible → `404 NOT_FOUND`.
- Calendar dates are `YYYY-MM-DD` strings (`startDate`, `dueDate`) or `null`. Timestamps returned by the server are ISO 8601 UTC with milliseconds, e.g. `2026-12-18T10:00:00.000Z`.
- Booleans are JSON `true`/`false` (query-string filters use `true`/`false` strings).
- Relative labels such as "2 min ago" or "Today" are **not** returned; the client formats them from timestamps and the server's `isOverdue` boolean.
- Empty lists are `[]`, never `null`. Absent optional values are `null` where the field is always present in the shape.

---

## 3. Conventions

### 3.1 Authentication header

Every endpoint marked **Auth: Bearer** requires:

```http
Authorization: Bearer <access_token>
```

- `<access_token>` is the JWT returned by `POST /api/v1/auth/register` or `POST /api/v1/auth/login`.
- Scheme and token are separated by a single space; `Bearer` is case-sensitive in the spec and matched case-insensitively in practice.
- Missing header, non-Bearer scheme, malformed JWT, invalid signature, wrong issuer/audience, or expired token → `401 UNAUTHORIZED` with `WWW-Authenticate: Bearer`. The response does not distinguish between these causes.
- Tokens contain `sub` (user id), `iss`, `aud`, `iat`, `exp`. They do not contain roles or email; roles are resolved from the database per request.
- Default token lifetime is 7 days (`expiresIn: 604800` seconds). There are no refresh tokens in v1.

Decoded token example (for reference only):

```json
{
  "sub": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
  "iss": "taskflow-api",
  "aud": "taskflow-web",
  "iat": 1797597600,
  "exp": 1798202400
}
```

### 3.2 Response envelope

**Single resource / action** (`200`, `201`):

```json
{
  "success": true,
  "data": { "id": "..." }
}
```

**Paginated list** (`200`):

```json
{
  "success": true,
  "data": [],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 0,
    "totalPages": 0
  }
}
```

- `total` counts all rows matching the filters before pagination. `totalPages = ceil(total / limit)`; it is `0` when `total` is `0`.
- Non-paginated lists (e.g., Kanban board columns, dashboard rows with only `limit`) return `{ "success": true, "data": [ ... ] }` without `meta`.
- `204 No Content` responses have an empty body (no envelope).

### 3.3 Pagination, filtering, sorting, search

| Param | Type | Rules |
| --- | --- | --- |
| `page` | integer | Default `1`, minimum `1`. `page` beyond the last page returns an empty `data` array with correct `meta`. |
| `limit` | integer | Default `20`, minimum `1`, maximum `100`. Other defaults are stated explicitly on the endpoint. |
| `sort` | enum | Per-endpoint allowlist; default stated on the endpoint. Unknown value → `400 VALIDATION_ERROR`. Every sort has a deterministic tiebreaker on `id`. |
| `search` | string | Trimmed, 1–100 chars; case-insensitive substring match (`ILIKE`) with `%`, `_`, and `\` escaped. Fields searched are stated per endpoint. |
| CSV enums | string | e.g. `status=todo,in_review`. Split on commas, trimmed; empty segments or unknown values → `400 VALIDATION_ERROR`. Duplicates are ignored. |
| `assigneeId` | uuid or `me` | `me` resolves to the authenticated user's id. |

- Invalid pagination values (e.g., `page=0`, `limit=101`, non-integer) → `400 VALIDATION_ERROR` with `details[].path` like `query.limit`.
- Date filters `due`:
  - `today` → `dueDate = current_date` (UTC date).
  - `week` → `current_date <= dueDate <= current_date + 7 days`.
  - `overdue` → `dueDate < current_date AND status <> 'done'`.
  - `all` → no date restriction (only where the endpoint lists it).
- The canonical "now"/"today" is the database/UTC date; the server computes it once per request and uses it consistently.
- Filtering never breaks tenant isolation: every list is restricted to the caller's workspaces (explicitly scoped by `:workspaceId`, `:projectId`, `:taskId`, or by membership joins).

### 3.4 Error response

All errors use the same envelope. `details` is included only for `VALIDATION_ERROR`; `requestId` matches the `X-Request-Id` response header.

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": [
      { "path": "body.email", "message": "Invalid email" }
    ],
    "requestId": "7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"
  }
}
```

`details[].path` always starts with `body`, `query`, or `params` and uses dotted paths including array indices (e.g., `body.assigneeIds.0`).

| HTTP | `error.code` | Meaning | Canonical example `error` object |
| --- | --- | --- | --- |
| 400 | `VALIDATION_ERROR` | Body/query/params failed validation, malformed JSON, or DB CHECK/invalid-text error | `{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"body.name","message":"Name is required"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}` |
| 401 | `UNAUTHORIZED` | Missing/invalid/expired token, or wrong login credentials | `{"code":"UNAUTHORIZED","message":"Missing or invalid access token","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}` |
| 403 | `FORBIDDEN` | Caller is a member of the workspace but lacks the role/permission for this action | `{"code":"FORBIDDEN","message":"You do not have permission to perform this action","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}` |
| 404 | `NOT_FOUND` | Resource does not exist, or exists in a workspace the caller is not a member of | `{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}` |
| 409 | `CONFLICT` | Unique/duplicate conflict or state conflict (e.g., duplicate email or membership) | `{"code":"CONFLICT","message":"Resource already exists","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}` |
| 413 | `PAYLOAD_TOO_LARGE` | JSON body exceeds `JSON_BODY_LIMIT` | `{"code":"PAYLOAD_TOO_LARGE","message":"Request body is too large","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}` |
| 415 | `UNSUPPORTED_MEDIA_TYPE` | Request has a body but `Content-Type` is not `application/json` | `{"code":"UNSUPPORTED_MEDIA_TYPE","message":"Content-Type must be application/json","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}` |
| 429 | `RATE_LIMITED` | Rate limit exceeded; see `Retry-After` | `{"code":"RATE_LIMITED","message":"Too many requests, please try again later","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}` |
| 500 | `INTERNAL_ERROR` | Unexpected server failure | `{"code":"INTERNAL_ERROR","message":"An unexpected error occurred","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}` |
| 503 | `SERVICE_UNAVAILABLE` | Reserved: dependency unavailable | `{"code":"SERVICE_UNAVAILABLE","message":"Service temporarily unavailable","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}` |

In the per-endpoint sections below, every full example body wraps that `error` object as `{"success": false, "error": { ... }}`.

**Access-hiding rule:** a non-member of a workspace (or a resource inside it) always receives `404 NOT_FOUND` with message `"Resource not found"`, never `403`. `403 FORBIDDEN` is returned only when the caller is a member and can see the resource but lacks the role/ownership for the specific action.

### 3.5 Rate limits and request tracing

| Scope | Limit | Applies to |
| --- | --- | --- |
| Global | 300 requests / 15 min / IP | All `/api/*` except `GET /api/health` |
| Auth | 10 requests / 15 min / IP | `POST /api/v1/auth/register`, `POST /api/v1/auth/login` (in addition to the global limit) |

- Responses include standard `RateLimit` / `RateLimit-Policy` headers where applicable. A `429` includes `Retry-After` in seconds and the standard `RATE_LIMITED` error body.
- Clients may send `X-Request-Id` (≤ 64 chars of `[A-Za-z0-9._-]`); otherwise the server generates a UUID. The effective value is returned in the `X-Request-Id` response header and in error bodies as `requestId`. Clients should log it for support.

### 3.6 Authorization shorthand used below

- **Public** — no token required.
- **Bearer** — valid access token required.
- **Member** — caller must be a member of the resource's workspace (else 404).
- **Owner / Admin / Project lead / Task creator / Comment author** — additional role/ownership gate (else 403) after membership is confirmed.
- Role rules are defined in [`architecture.md` §7.3](./architecture.md#73-rbac). Project access is inherited from workspace membership; "Project lead" means `projects.leadId == caller.id`.
- Role values: workspace `owner | admin | member`; project `on_track | at_risk | off_track | completed`; task status `todo | in_progress | in_review | done`; task priority `low | medium | high | urgent`.

### 3.7 Activity side effects

Mutations write `activities` rows in the same transaction as the change. Clients read them via `GET /api/v1/workspaces/:workspaceId/dashboard/activity`.

| Endpoint | Activity written |
| --- | --- |
| `POST /workspaces/:workspaceId/members` | `member_added` |
| `PATCH /workspaces/:workspaceId/members/:membershipId` | `member_role_changed` (only if role actually changed) |
| `DELETE /workspaces/:workspaceId/members/:membershipId` | `member_removed` (only when someone else removes the member) |
| `POST /workspaces/:workspaceId/projects` | `project_created` |
| `PATCH /projects/:projectId` | `project_updated` (only if at least one value changed) |
| `POST /projects/:projectId/tasks` | `task_created`; plus `task_assigned` when `assigneeIds` is non-empty |
| `PATCH /tasks/:taskId` | `task_updated` (only if at least one value changed) |
| `PATCH /tasks/:taskId/status` | `task_completed` when the task enters `done` (not when reordering inside `done`) |
| `PUT /tasks/:taskId/assignees` | `task_assigned` (only if the set changed) |

No activity is written for registration, workspace creation/update/delete, task reorder, non-`done` status moves, label changes, task deletion, or comments.

### 3.8 Shared input rules

| Field | Rule |
| --- | --- |
| `name` (user) | String, trimmed, 1–120 chars |
| `name` (workspace) | String, trimmed, 1–120 chars |
| `name` (project) | String, trimmed, 1–160 chars |
| `name` (label) | String, trimmed, 1–50 chars; unique per workspace, case-insensitive |
| `title` (task) | String, trimmed, 1–200 chars |
| `description` (workspace) | String, trimmed, ≤ 1000 chars, or `null` |
| `description` (project) | String, trimmed, ≤ 2000 chars, or `null` |
| `description` (task) | String, trimmed, ≤ 10000 chars, or `null` |
| `body` (comment) | String, trimmed, 1–5000 chars |
| `email` | Valid email, trimmed + lowercased, ≤ 254 chars |
| `password` | 8–128 chars, not trimmed, never returned; must be a string |
| `avatarUrl` | `null` or `http(s)` URL ≤ 2048 chars |
| `color` | `null` or `#RRGGBB` (hex) |
| `startDate`, `dueDate` | `null` or real calendar date `YYYY-MM-DD`; when both set, `dueDate >= startDate` |
| `progress` | Integer 0–100 |
| `assigneeIds`, `labelIds` | Array of ≤ 20 UUIDs; duplicates ignored; empty array clears the set; ordering in responses is by display name asc, then id |
| PATCH bodies | `.strict()` with at least one field present; unknown keys → 400 |
| Unknown body keys (any endpoint) | `400 VALIDATION_ERROR` (`Unrecognized key(s)`), never silently ignored |

Standard auth errors shown compactly on every Bearer endpoint: `401 UNAUTHORIZED` (canonical body, §3.4) and `429 RATE_LIMITED`. Standard validation error is `400 VALIDATION_ERROR` with `details`.

---

## 4. Health

### `GET /api/health`

- **Auth:** Public (excluded from rate limiting)
- **Request:** no params, no body.

**Success — `200 OK`**

```json
{
  "success": true,
  "data": {
    "status": "ok",
    "uptimeSeconds": 123.45,
    "timestamp": "2026-12-18T10:00:00.000Z"
  }
}
```

This is a liveness check only; it does not query the database. Errors: none expected beyond infrastructure-level failures (`500 INTERNAL_ERROR`).

---

## 5. Auth endpoints

### AUTH-01 · `POST /api/v1/auth/register`

- **Auth:** Public — auth rate limit applies (10 / 15 min / IP).

**Request body**

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `name` | string | Yes | Trimmed, 1–120 chars |
| `email` | string | Yes | Valid email, ≤ 254 chars, normalized to lowercase |
| `password` | string | Yes | 8–128 chars, not trimmed |

```json
{
  "name": "Davit Grdzelishvili",
  "email": "davit@example.com",
  "password": "strong-password"
}
```

Creates the user and a default personal workspace named `<name>'s Workspace` (truncated to 120 chars, unique slug generated) in one transaction; the user becomes its `owner`. Returns an access token immediately (no separate login needed).

**Success — `201 Created`**

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
      "name": "Davit Grdzelishvili",
      "email": "davit@example.com",
      "avatarUrl": null,
      "createdAt": "2026-12-18T10:00:00.000Z",
      "updatedAt": "2026-12-18T10:00:00.000Z"
    },
    "workspace": {
      "id": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
      "name": "Davit Grdzelishvili's Workspace",
      "slug": "davit-grdzelishvili-s-workspace",
      "description": null,
      "plan": "free",
      "ownerId": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
      "currentUserRole": "owner",
      "createdAt": "2026-12-18T10:00:00.000Z",
      "updatedAt": "2026-12-18T10:00:00.000Z"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "tokenType": "Bearer",
    "expiresIn": 604800
  }
}
```

**Errors**

- `400 VALIDATION_ERROR` — missing/invalid field, unknown key, or missing `Content-Type: application/json`.
  `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"body.email","message":"Invalid email"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `409 CONFLICT` — a user with this email already exists.
  `{"success":false,"error":{"code":"CONFLICT","message":"A user with this email already exists","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `413 PAYLOAD_TOO_LARGE`, `415 UNSUPPORTED_MEDIA_TYPE`, `429 RATE_LIMITED` — standard bodies (§3.4).

---

### AUTH-02 · `POST /api/v1/auth/login`

- **Auth:** Public — auth rate limit applies (10 / 15 min / IP).

**Request body**

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `email` | string | Yes | Valid email, normalized to lowercase |
| `password` | string | Yes | 8–128 chars |

```json
{
  "email": "davit@example.com",
  "password": "strong-password"
}
```

**Success — `200 OK`**

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
      "name": "Davit Grdzelishvili",
      "email": "davit@example.com",
      "avatarUrl": null,
      "createdAt": "2026-12-18T10:00:00.000Z",
      "updatedAt": "2026-12-18T10:00:00.000Z"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "tokenType": "Bearer",
    "expiresIn": 604800
  }
}
```

**Errors**

- `400 VALIDATION_ERROR` — missing/invalid field or unknown key.
  `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"body.password","message":"Password is required"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — unknown email or wrong password (identical response for both; no user enumeration).
  `{"success":false,"error":{"code":"UNAUTHORIZED","message":"Invalid email or password","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `413 PAYLOAD_TOO_LARGE`, `415 UNSUPPORTED_MEDIA_TYPE`, `429 RATE_LIMITED` — standard bodies (§3.4).

---

### AUTH-03 · `GET /api/v1/auth/me`

- **Auth:** Bearer

Returns the authenticated user. Equivalent to `GET /api/v1/users/me` (USR-01).

**Success — `200 OK`**

```json
{
  "success": true,
  "data": {
    "id": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
    "name": "Davit Grdzelishvili",
    "email": "davit@example.com",
    "avatarUrl": null,
    "createdAt": "2026-12-18T10:00:00.000Z",
    "updatedAt": "2026-12-18T10:00:00.000Z"
  }
}
```

**Errors**

- `401 UNAUTHORIZED` — missing, malformed, or expired token.
  `{"success":false,"error":{"code":"UNAUTHORIZED","message":"Missing or invalid access token","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

## 6. User endpoints

There is no user deletion, email change, password change, or password reset endpoint in v1.

### USR-01 · `GET /api/v1/users/me`

- **Auth:** Bearer

**Success — `200 OK`**

```json
{
  "success": true,
  "data": {
    "id": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
    "name": "Davit Grdzelishvili",
    "email": "davit@example.com",
    "avatarUrl": null,
    "createdAt": "2026-12-18T10:00:00.000Z",
    "updatedAt": "2026-12-18T10:00:00.000Z"
  }
}
```

**Errors**

- `401 UNAUTHORIZED` — `{"success":false,"error":{"code":"UNAUTHORIZED","message":"Missing or invalid access token","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### USR-02 · `PATCH /api/v1/users/me`

- **Auth:** Bearer

**Request body** (at least one field; unknown keys rejected)

| Field | Type | Rules |
| --- | --- | --- |
| `name` | string | Trimmed, 1–120 chars |
| `avatarUrl` | string \| null | `http(s)` URL ≤ 2048 chars, or `null` to clear |

```json
{
  "name": "Davit G.",
  "avatarUrl": "https://cdn.example.com/avatars/davit.png"
}
```

**Success — `200 OK`**

```json
{
  "success": true,
  "data": {
    "id": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
    "name": "Davit G.",
    "email": "davit@example.com",
    "avatarUrl": "https://cdn.example.com/avatars/davit.png",
    "createdAt": "2026-12-18T10:00:00.000Z",
    "updatedAt": "2026-12-18T10:15:00.000Z"
  }
}
```

**Errors**

- `400 VALIDATION_ERROR` — empty body, unknown key, or invalid value.
  `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"body","message":"At least one of name or avatarUrl must be provided"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `429 RATE_LIMITED` — standard body (§3.4).

---

### USR-03 · `GET /api/v1/users/:userId`

- **Auth:** Bearer
- **Path params:** `userId` (uuid)

Returns the limited public profile of a user who shares **at least one workspace** with the caller. Used to render assignee/lead/author summaries. Email is never returned by this endpoint.

**Success — `200 OK`**

```json
{
  "success": true,
  "data": {
    "id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e",
    "name": "Sarah Chen",
    "avatarUrl": null
  }
}
```

**Errors**

- `400 VALIDATION_ERROR` — `userId` is not a UUID.
  `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"params.userId","message":"Invalid UUID"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `404 NOT_FOUND` — user does not exist **or** shares no workspace with the caller (indistinguishable).
  `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

## 7. Workspace endpoints

A workspace is the tenant and authorization boundary. Workspaces are also where members are managed, which is required before projects/tasks can be shared.

### WS-01 · `GET /api/v1/workspaces`

- **Auth:** Bearer

Lists workspaces the caller belongs to. Each item includes the caller's role.

**Query params**

| Param | Type | Default | Rules |
| --- | --- | --- | --- |
| `page`, `limit` | integer | `1`, `20` | Standard pagination |
| `sort` | enum | `name_asc` | `name_asc`, `updated_desc`, `joined_desc` |

**Success — `200 OK`**

```json
{
  "success": true,
  "data": [
    {
      "id": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
      "name": "Acme Studio",
      "slug": "acme-studio",
      "description": "Design and product team",
      "plan": "free",
      "ownerId": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
      "currentUserRole": "owner",
      "createdAt": "2026-12-01T10:00:00.000Z",
      "updatedAt": "2026-12-18T08:00:00.000Z"
    }
  ],
  "meta": { "page": 1, "limit": 20, "total": 1, "totalPages": 1 }
}
```

**Errors**

- `400 VALIDATION_ERROR` — invalid `page`/`limit`/`sort`. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"query.limit","message":"Number must be less than or equal to 100"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED`, `429 RATE_LIMITED` — standard bodies (§3.4).

---

### WS-02 · `POST /api/v1/workspaces`

- **Auth:** Bearer

Creates a workspace; the caller becomes its `owner`. Slug is generated by the server from `name` (lowercase, ASCII kebab-case) and made unique with a short random suffix on collision; slug is immutable in v1.

**Request body**

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `name` | string | Yes | Trimmed, 1–120 chars |
| `description` | string \| null | No | Trimmed, ≤ 1000 chars; defaults to `null` |

```json
{
  "name": "Acme Studio",
  "description": "Design and product team"
}
```

**Success — `201 Created`**

```json
{
  "success": true,
  "data": {
    "id": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
    "name": "Acme Studio",
    "slug": "acme-studio",
    "description": "Design and product team",
    "plan": "free",
    "ownerId": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
    "currentUserRole": "owner",
    "createdAt": "2026-12-18T10:00:00.000Z",
    "updatedAt": "2026-12-18T10:00:00.000Z"
  }
}
```

**Errors**

- `400 VALIDATION_ERROR` — missing/invalid `name`/`description` or unknown key. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"body.name","message":"Name is required"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED`, `413 PAYLOAD_TOO_LARGE`, `415 UNSUPPORTED_MEDIA_TYPE`, `429 RATE_LIMITED` — standard bodies (§3.4).

---

### WS-03 · `GET /api/v1/workspaces/:workspaceId`

- **Auth:** Bearer; **Member** of `:workspaceId`.

**Success — `200 OK`**

```json
{
  "success": true,
  "data": {
    "id": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
    "name": "Acme Studio",
    "slug": "acme-studio",
    "description": "Design and product team",
    "plan": "free",
    "ownerId": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
    "currentUserRole": "owner",
    "createdAt": "2026-12-01T10:00:00.000Z",
    "updatedAt": "2026-12-18T08:00:00.000Z"
  }
}
```

**Errors**

- `400 VALIDATION_ERROR` — invalid UUID in `workspaceId`. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"params.workspaceId","message":"Invalid UUID"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `404 NOT_FOUND` — workspace does not exist or caller is not a member. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### WS-04 · `PATCH /api/v1/workspaces/:workspaceId`

- **Auth:** Bearer; **Member**, then workspace `owner` or `admin` (else `403`).

Updates workspace profile fields. `plan`, `slug`, and `ownerId` cannot be changed here.

**Request body** (at least one field)

| Field | Type | Rules |
| --- | --- | --- |
| `name` | string | Trimmed, 1–120 chars |
| `description` | string \| null | Trimmed, ≤ 1000 chars, or `null` to clear |

```json
{
  "name": "Acme Studio HQ",
  "description": "Updated description"
}
```

**Success — `200 OK`**

```json
{
  "success": true,
  "data": {
    "id": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
    "name": "Acme Studio HQ",
    "slug": "acme-studio",
    "description": "Updated description",
    "plan": "free",
    "ownerId": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
    "currentUserRole": "admin",
    "createdAt": "2026-12-01T10:00:00.000Z",
    "updatedAt": "2026-12-18T10:20:00.000Z"
  }
}
```

**Errors**

- `400 VALIDATION_ERROR` — empty body, unknown key (including `plan`/`slug`/`ownerId`), or invalid value. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"body.slug","message":"Unrecognized key: \"slug\""}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `403 FORBIDDEN` — caller is a `member`. Example: `{"success":false,"error":{"code":"FORBIDDEN","message":"Requires workspace owner or admin role","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `404 NOT_FOUND` — workspace missing or caller not a member. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `409 CONFLICT` — concurrent modification conflict (rare; e.g., workspace deleted mid-request). Example: `{"success":false,"error":{"code":"CONFLICT","message":"Workspace could not be updated","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### WS-05 · `DELETE /api/v1/workspaces/:workspaceId`

- **Auth:** Bearer; **Member**, then workspace `owner` (else `403`).

Permanently deletes the workspace and, by cascade, its memberships, projects, tasks, comments, labels, and activities. Not recoverable in v1. The owner membership cannot be removed individually, so this is the only way an owner can leave a workspace.

**Success — `204 No Content`** (empty body)

**Errors**

- `400 VALIDATION_ERROR` — invalid UUID in `workspaceId`. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"params.workspaceId","message":"Invalid UUID"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `403 FORBIDDEN` — caller is admin or member. Example: `{"success":false,"error":{"code":"FORBIDDEN","message":"Only the workspace owner can delete the workspace","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `404 NOT_FOUND` — workspace missing or caller not a member. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### WS-06 · `GET /api/v1/workspaces/:workspaceId/members`

- **Auth:** Bearer; **Member** of `:workspaceId`.

**Query params**

| Param | Type | Default | Rules |
| --- | --- | --- | --- |
| `page`, `limit` | integer | `1`, `20` | Standard pagination |
| `sort` | enum | `name_asc` | `name_asc`, `joined_asc` |

**Success — `200 OK`**

```json
{
  "success": true,
  "data": [
    {
      "id": "f6a7b8c9-0d1e-4f2a-9b4c-5d6e7f8091a2",
      "workspaceId": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
      "userId": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e",
      "name": "Sarah Chen",
      "email": "sarah@example.com",
      "avatarUrl": null,
      "role": "member",
      "joinedAt": "2026-12-02T10:00:00.000Z"
    }
  ],
  "meta": { "page": 1, "limit": 20, "total": 8, "totalPages": 1 }
}
```

**Errors**

- `400 VALIDATION_ERROR` — invalid pagination/sort or `workspaceId`. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"query.sort","message":"Invalid option: expected one of \"name_asc\"|\"joined_asc\""}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `404 NOT_FOUND` — workspace missing or caller not a member. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### WS-07 · `POST /api/v1/workspaces/:workspaceId/members`

- **Auth:** Bearer; **Member**, then:
  - `owner` may add `member` or `admin`.
  - `admin` may add `member` only (`role: "admin"` → `403`).
  - `member` → `403`.

Adds an **already registered** user (looked up by email) to the workspace. There is no email invitation flow in v1. The new member gets access to all workspace projects/tasks immediately.

**Request body**

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `email` | string | Yes | Valid email; normalized; matched against existing users |
| `role` | enum | No | `member` (default) or `admin`; `owner` is rejected as invalid |

```json
{
  "email": "sarah@example.com",
  "role": "member"
}
```

**Success — `201 Created`**

```json
{
  "success": true,
  "data": {
    "id": "f6a7b8c9-0d1e-4f2a-9b4c-5d6e7f8091a2",
    "workspaceId": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
    "userId": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e",
    "name": "Sarah Chen",
    "email": "sarah@example.com",
    "avatarUrl": null,
    "role": "member",
    "joinedAt": "2026-12-18T10:30:00.000Z"
  }
}
```

Writes an activity: `member_added` with `metadata { userId, userName, role }`.

**Errors**

- `400 VALIDATION_ERROR` — missing/invalid `email`, invalid `role` (including `owner`), or unknown key. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"body.role","message":"Invalid option: expected one of \"admin\"|\"member\""}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `403 FORBIDDEN` — caller is a `member`, or an `admin` trying to add an `admin`. Example: `{"success":false,"error":{"code":"FORBIDDEN","message":"Only the workspace owner can add an admin","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `404 NOT_FOUND` — workspace missing/caller not a member (**generic** message), or no registered user has that email (**specific**). Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"No user with that email exists","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `409 CONFLICT` — user is already a member of this workspace. Example: `{"success":false,"error":{"code":"CONFLICT","message":"User is already a member of this workspace","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### WS-08 · `PATCH /api/v1/workspaces/:workspaceId/members/:membershipId`

- **Auth:** Bearer; **Member**, then workspace `owner` only (else `403`).

Changes a member's workspace role between `admin` and `member`. The `owner` role cannot be assigned or changed (ownership transfer is deferred).

**Request body**

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `role` | enum | Yes | `admin` or `member` |

```json
{
  "role": "admin"
}
```

**Success — `200 OK`**

```json
{
  "success": true,
  "data": {
    "id": "f6a7b8c9-0d1e-4f2a-9b4c-5d6e7f8091a2",
    "workspaceId": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
    "userId": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e",
    "name": "Sarah Chen",
    "email": "sarah@example.com",
    "avatarUrl": null,
    "role": "admin",
    "joinedAt": "2026-12-02T10:00:00.000Z"
  }
}
```

Idempotent: setting the role the member already has returns `200` with no activity row. Otherwise writes `member_role_changed` with `metadata { userId, userName, fromRole, toRole }`.

**Errors**

- `400 VALIDATION_ERROR` — invalid `role` (including `owner`), missing `role`, or invalid UUID params. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"body.role","message":"Invalid option: expected one of \"admin\"|\"member\""}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `403 FORBIDDEN` — caller is not the owner, or the target membership is the workspace owner. Example (target is owner): `{"success":false,"error":{"code":"FORBIDDEN","message":"The workspace owner's role cannot be changed in v1","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `404 NOT_FOUND` — workspace not accessible, or membership does not exist in this workspace. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### WS-09 · `DELETE /api/v1/workspaces/:workspaceId/members/:membershipId`

- **Auth:** Bearer; **Member**, then one of:
  - caller is the workspace `owner` and the target is an `admin` or `member`;
  - caller is an `admin` and the target is a `member` (not another admin);
  - caller is removing **their own** membership (`admin` self-leave, or `member` self-leave).
- The `owner` membership can never be removed (`403`). Removing the owner's access is done by deleting the workspace (WS-05) or is deferred to an ownership-transfer feature.

**Success — `204 No Content`** (empty body)

- Removing someone else writes `member_removed` with `metadata { userId, userName, role }`.
- Self-leave writes no activity. The caller's token stays valid but returns `404` for this workspace's resources afterwards.

**Errors**

- `400 VALIDATION_ERROR` — invalid UUID in `workspaceId` or `membershipId`. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"params.membershipId","message":"Invalid UUID"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `403 FORBIDDEN` — target is the owner, or caller lacks permission (member removing someone else; admin removing another admin). Example: `{"success":false,"error":{"code":"FORBIDDEN","message":"The workspace owner cannot be removed in v1","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `404 NOT_FOUND` — workspace not accessible or membership not found in this workspace. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

## 8. Project endpoints

The **Project** object returned by these endpoints:

```json
{
  "id": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f",
  "workspaceId": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
  "name": "Website Redesign",
  "description": "A fresh look for the Acme Studio website.",
  "status": "on_track",
  "lead": {
    "id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e",
    "name": "Sarah Chen",
    "avatarUrl": null
  },
  "progress": 71,
  "taskCount": 14,
  "completedTaskCount": 10,
  "startDate": "2026-12-01",
  "dueDate": "2027-01-15",
  "createdBy": {
    "id": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
    "name": "Davit Grdzelishvili"
  },
  "createdAt": "2026-12-01T10:00:00.000Z",
  "updatedAt": "2026-12-18T08:00:00.000Z"
}
```

- `lead` is the `UserSummary` object or `null`.
- `progress` is the **effective** progress: `round(100 * completedTaskCount / taskCount)` when `taskCount > 0`, otherwise the stored `projects.progress` value. `taskCount` and `completedTaskCount` are always the unfiltered totals for the project.
- `createdBy` is `{ id, name }` (no `avatarUrl`).

### PRJ-01 · `GET /api/v1/workspaces/:workspaceId/projects`

- **Auth:** Bearer; **Member** of `:workspaceId`.

**Query params**

| Param | Type | Default | Rules |
| --- | --- | --- | --- |
| `page`, `limit` | integer | `1`, `20` | Standard pagination |
| `status` | enum | — | One of `on_track`, `at_risk`, `off_track`, `completed` |
| `leadId` | uuid | — | Filter by project lead |
| `search` | string | — | Substring match on `name` or `description` (case-insensitive) |
| `sort` | enum | `updated_desc` | `updated_desc`, `created_desc`, `name_asc`, `due_asc` (nulls last) |

**Success — `200 OK`**

```json
{
  "success": true,
  "data": [
    {
      "id": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f",
      "workspaceId": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
      "name": "Website Redesign",
      "description": "A fresh look for the Acme Studio website.",
      "status": "on_track",
      "lead": {
        "id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e",
        "name": "Sarah Chen",
        "avatarUrl": null
      },
      "progress": 71,
      "taskCount": 14,
      "completedTaskCount": 10,
      "startDate": "2026-12-01",
      "dueDate": "2027-01-15",
      "createdBy": {
        "id": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
        "name": "Davit Grdzelishvili"
      },
      "createdAt": "2026-12-01T10:00:00.000Z",
      "updatedAt": "2026-12-18T08:00:00.000Z"
    }
  ],
  "meta": { "page": 1, "limit": 20, "total": 4, "totalPages": 1 }
}
```

**Errors**

- `400 VALIDATION_ERROR` — invalid query param (e.g., unknown `status`, bad `leadId`, bad pagination). Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"query.status","message":"Invalid option"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `404 NOT_FOUND` — workspace missing or caller not a member. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### PRJ-02 · `POST /api/v1/workspaces/:workspaceId/projects`

- **Auth:** Bearer; **Member** of `:workspaceId` (any workspace member may create a project).

**Request body**

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `name` | string | Yes | Trimmed, 1–160 chars |
| `description` | string \| null | No | Trimmed, ≤ 2000 chars; default `null` |
| `status` | enum | No | `on_track` (default), `at_risk`, `off_track`, `completed` |
| `leadId` | uuid \| null | No | Must be a member of this workspace; default `null` |
| `startDate` | date \| null | No | `YYYY-MM-DD`; default `null` |
| `dueDate` | date \| null | No | `YYYY-MM-DD`; default `null`; must be `>= startDate` when both set |
| `progress` | integer | No | 0–100; default `0`; stored fallback shown only while the project has no tasks |

```json
{
  "name": "Website Redesign",
  "description": "A fresh look for the Acme Studio website.",
  "status": "on_track",
  "leadId": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e",
  "startDate": "2026-12-01",
  "dueDate": "2027-01-15"
}
```

Writes activity `project_created` with `metadata { projectName }`.

**Success — `201 Created`**

```json
{
  "success": true,
  "data": {
    "id": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f",
    "workspaceId": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
    "name": "Website Redesign",
    "description": "A fresh look for the Acme Studio website.",
    "status": "on_track",
    "lead": {
      "id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e",
      "name": "Sarah Chen",
      "avatarUrl": null
    },
    "progress": 0,
    "taskCount": 0,
    "completedTaskCount": 0,
    "startDate": "2026-12-01",
    "dueDate": "2027-01-15",
    "createdBy": {
      "id": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
      "name": "Davit Grdzelishvili"
    },
    "createdAt": "2026-12-18T10:40:00.000Z",
    "updatedAt": "2026-12-18T10:40:00.000Z"
  }
}
```

**Errors**

- `400 VALIDATION_ERROR` — invalid field, `leadId` not a workspace member, or `dueDate < startDate`. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"body.leadId","message":"Project lead must be a member of the workspace"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `404 NOT_FOUND` — workspace missing or caller not a member. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### PRJ-03 · `GET /api/v1/projects/:projectId`

- **Auth:** Bearer; **Member** of the project's workspace.

**Success — `200 OK`**

```json
{
  "success": true,
  "data": {
    "id": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f",
    "workspaceId": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
    "name": "Website Redesign",
    "description": "A fresh look for the Acme Studio website.",
    "status": "on_track",
    "lead": {
      "id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e",
      "name": "Sarah Chen",
      "avatarUrl": null
    },
    "progress": 71,
    "taskCount": 14,
    "completedTaskCount": 10,
    "startDate": "2026-12-01",
    "dueDate": "2027-01-15",
    "createdBy": {
      "id": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
      "name": "Davit Grdzelishvili"
    },
    "createdAt": "2026-12-01T10:00:00.000Z",
    "updatedAt": "2026-12-18T08:00:00.000Z"
  }
}
```

**Errors**

- `400 VALIDATION_ERROR` — invalid UUID in `projectId`. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"params.projectId","message":"Invalid UUID"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `404 NOT_FOUND` — project missing or caller not a member of its workspace. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### PRJ-04 · `PATCH /api/v1/projects/:projectId`

- **Auth:** Bearer; **Member**, then workspace `owner`, workspace `admin`, or the project's lead (else `403`).

**Request body** (at least one field; any subset of create fields; unknown keys including `workspaceId`, `createdBy`, `slug` rejected)

| Field | Type | Rules |
| --- | --- | --- |
| `name` | string | Trimmed, 1–160 chars |
| `description` | string \| null | Trimmed, ≤ 2000 chars, or `null` |
| `status` | enum | `on_track`, `at_risk`, `off_track`, `completed` (does not change tasks) |
| `leadId` | uuid \| null | `null` clears the lead; otherwise must be a workspace member |
| `startDate` | date \| null | `null` clears |
| `dueDate` | date \| null | `null` clears; merged `dueDate >= startDate` enforced |
| `progress` | integer | 0–100; stored fallback (returned only while the project has no tasks) |

```json
{
  "status": "at_risk",
  "dueDate": "2027-01-31"
}
```

Bumps `updatedAt`. Writes `project_updated` with `metadata { projectName, changedFields }` only if at least one value actually changed.

**Success — `200 OK`**

```json
{
  "success": true,
  "data": {
    "id": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f",
    "workspaceId": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
    "name": "Website Redesign",
    "description": "A fresh look for the Acme Studio website.",
    "status": "at_risk",
    "lead": {
      "id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e",
      "name": "Sarah Chen",
      "avatarUrl": null
    },
    "progress": 71,
    "taskCount": 14,
    "completedTaskCount": 10,
    "startDate": "2026-12-01",
    "dueDate": "2027-01-31",
    "createdBy": {
      "id": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
      "name": "Davit Grdzelishvili"
    },
    "createdAt": "2026-12-01T10:00:00.000Z",
    "updatedAt": "2026-12-18T11:00:00.000Z"
  }
}
```

**Errors**

- `400 VALIDATION_ERROR` — empty body, unknown key, invalid value, non-member `leadId`, or merged dates out of order. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"body.dueDate","message":"dueDate must be on or after startDate"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `403 FORBIDDEN` — caller is a `member` who is not the project lead. Example: `{"success":false,"error":{"code":"FORBIDDEN","message":"Only workspace owners, admins, or the project lead can update this project","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `404 NOT_FOUND` — project missing or caller not a member. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### PRJ-05 · `DELETE /api/v1/projects/:projectId`

- **Auth:** Bearer; **Member**, then workspace `owner` or `admin` (else `403`).

Deletes the project and cascades its tasks, task assignees, task labels, and comments. Activity rows for the workspace are kept with `projectId`/`taskId` set to `null`. Not recoverable in v1.

**Success — `204 No Content`** (empty body)

**Errors**

- `400 VALIDATION_ERROR` — invalid UUID in `projectId`. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"params.projectId","message":"Invalid UUID"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `403 FORBIDDEN` — caller is a `member`. Example: `{"success":false,"error":{"code":"FORBIDDEN","message":"Requires workspace owner or admin role","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `404 NOT_FOUND` — project missing or caller not a member. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### PRJ-06 · `GET /api/v1/projects/:projectId/board`

- **Auth:** Bearer; **Member** of the project's workspace.

Returns the Kanban board. All four columns are **always** present in this order: `todo`, `in_progress`, `in_review`, `done`. Not paginated. Filters apply to the tasks inside columns; the `project` header always shows unfiltered totals and progress.

**Query params**

| Param | Type | Rules |
| --- | --- | --- |
| `search` | string | Substring match on task `title` or `description` |
| `assigneeId` | uuid or `me` | Tasks assigned to this user |
| `labelId` | uuid | Tasks carrying this label |
| `priority` | enum (CSV allowed) | `low`, `medium`, `high`, `urgent` |

Card object used inside columns:

```json
{
  "id": "d4e5f6a7-8b9c-4d0e-9f2a-3b4c5d6e7f80",
  "title": "Research competitor websites",
  "status": "todo",
  "priority": "medium",
  "dueDate": "2026-12-18",
  "position": 0,
  "isOverdue": false,
  "assignees": [
    { "id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e", "name": "Sarah Chen", "avatarUrl": null }
  ],
  "labels": [
    { "id": "a7b8c9d0-1e2f-4a3b-8c5d-6e7f8091a2b3", "name": "Website", "color": "#4f5cf0" }
  ],
  "commentCount": 3
}
```

- `position` is the task's stored position in its column; after filtering, the remaining cards may have non-consecutive stored positions (the client should render them in returned order).
- `isOverdue` = `dueDate < today AND status != 'done'`, computed by the server at request time.

**Success — `200 OK`**

```json
{
  "success": true,
  "data": {
    "project": {
      "id": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f",
      "workspaceId": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
      "name": "Website Redesign",
      "description": "A fresh look for the Acme Studio website.",
      "status": "on_track",
      "lead": {
        "id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e",
        "name": "Sarah Chen",
        "avatarUrl": null
      },
      "progress": 71,
      "taskCount": 14,
      "completedTaskCount": 10,
      "startDate": "2026-12-01",
      "dueDate": "2027-01-15",
      "createdBy": {
        "id": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
        "name": "Davit Grdzelishvili"
      },
      "createdAt": "2026-12-01T10:00:00.000Z",
      "updatedAt": "2026-12-18T08:00:00.000Z"
    },
    "columns": [
      {
        "status": "todo",
        "label": "To do",
        "count": 1,
        "tasks": [
          {
            "id": "d4e5f6a7-8b9c-4d0e-9f2a-3b4c5d6e7f80",
            "title": "Research competitor websites",
            "status": "todo",
            "priority": "medium",
            "dueDate": "2026-12-18",
            "position": 0,
            "isOverdue": false,
            "assignees": [
              { "id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e", "name": "Sarah Chen", "avatarUrl": null }
            ],
            "labels": [
              { "id": "a7b8c9d0-1e2f-4a3b-8c5d-6e7f8091a2b3", "name": "Website", "color": "#4f5cf0" }
            ],
            "commentCount": 3
          }
        ]
      },
      { "status": "in_progress", "label": "In progress", "count": 0, "tasks": [] },
      { "status": "in_review", "label": "In review", "count": 0, "tasks": [] },
      { "status": "done", "label": "Done", "count": 0, "tasks": [] }
    ]
  }
}
```

**Errors**

- `400 VALIDATION_ERROR` — invalid filter or UUID. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"query.priority","message":"Invalid option"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `404 NOT_FOUND` — project missing or caller not a member. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

## 9. Task endpoints

The **Task** object returned by single-task endpoints (`GET /tasks/:taskId`, `POST`, `PATCH`, `PUT`):

```json
{
  "id": "d4e5f6a7-8b9c-4d0e-9f2a-3b4c5d6e7f80",
  "workspaceId": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
  "projectId": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f",
  "project": { "id": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f", "name": "Website Redesign" },
  "title": "Research competitor websites",
  "description": "Review five competitor sites.",
  "status": "todo",
  "priority": "medium",
  "startDate": null,
  "dueDate": "2026-12-18",
  "position": 0,
  "isOverdue": false,
  "completedAt": null,
  "assignees": [
    { "id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e", "name": "Sarah Chen", "avatarUrl": null }
  ],
  "labels": [
    { "id": "a7b8c9d0-1e2f-4a3b-8c5d-6e7f8091a2b3", "name": "Website", "color": "#4f5cf0" }
  ],
  "commentCount": 3,
  "createdBy": {
    "id": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
    "name": "Davit Grdzelishvili",
    "avatarUrl": null
  },
  "createdAt": "2026-12-10T10:00:00.000Z",
  "updatedAt": "2026-12-18T09:00:00.000Z"
}
```

- `isOverdue` = `dueDate < today AND status != 'done'` (server-computed).
- `completedAt` is non-null exactly when `status == 'done'`.
- `assignees` are `UserSummary` objects; `labels` are `{ id, name, color }`.
- `PATCH /tasks/:taskId` (TSK-04) changes **content fields only**. Status moves use TSK-06, ordering uses TSK-06/TSK-07, assignees use TSK-08, and labels use TSK-09.

### TSK-01 · `GET /api/v1/workspaces/:workspaceId/tasks`

- **Auth:** Bearer; **Member** of `:workspaceId`.

Cross-project task list, used for "My Tasks" and filtered task views. Each item is a full Task object (including `project` summary).

**Query params**

| Param | Type | Default | Rules |
| --- | --- | --- | --- |
| `page`, `limit` | integer | `1`, `20` | Standard pagination |
| `projectId` | uuid | — | Restrict to a project in this workspace |
| `status` | enum (CSV allowed) | — | `todo`, `in_progress`, `in_review`, `done` |
| `priority` | enum (CSV allowed) | — | `low`, `medium`, `high`, `urgent` |
| `assigneeId` | uuid or `me` | — | Tasks with this assignee |
| `due` | enum | — | `today`, `week`, `overdue` (semantics in §3.3) |
| `search` | string | — | Substring match on `title` or `description` |
| `sort` | enum | `updated_desc` | `updated_desc`, `created_desc`, `due_asc` (nulls last), `position_asc` |

**Success — `200 OK`**

```json
{
  "success": true,
  "data": [
    {
      "id": "d4e5f6a7-8b9c-4d0e-9f2a-3b4c5d6e7f80",
      "workspaceId": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
      "projectId": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f",
      "project": { "id": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f", "name": "Website Redesign" },
      "title": "Research competitor websites",
      "description": "Review five competitor sites.",
      "status": "todo",
      "priority": "medium",
      "startDate": null,
      "dueDate": "2026-12-18",
      "position": 0,
      "isOverdue": false,
      "completedAt": null,
      "assignees": [
        { "id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e", "name": "Sarah Chen", "avatarUrl": null }
      ],
      "labels": [
        { "id": "a7b8c9d0-1e2f-4a3b-8c5d-6e7f8091a2b3", "name": "Website", "color": "#4f5cf0" }
      ],
      "commentCount": 3,
      "createdBy": {
        "id": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
        "name": "Davit Grdzelishvili",
        "avatarUrl": null
      },
      "createdAt": "2026-12-10T10:00:00.000Z",
      "updatedAt": "2026-12-18T09:00:00.000Z"
    }
  ],
  "meta": { "page": 1, "limit": 20, "total": 14, "totalPages": 1 }
}
```

**Errors**

- `400 VALIDATION_ERROR` — invalid filter, sort, enum, or UUID. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"query.due","message":"Invalid option: expected one of \"today\"|\"week\"|\"overdue\""}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `404 NOT_FOUND` — workspace missing or caller not a member. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### TSK-02 · `GET /api/v1/tasks/:taskId`

- **Auth:** Bearer; **Member** of the task's workspace.

**Success — `200 OK`**

```json
{
  "success": true,
  "data": {
    "id": "d4e5f6a7-8b9c-4d0e-9f2a-3b4c5d6e7f80",
    "workspaceId": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
    "projectId": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f",
    "project": { "id": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f", "name": "Website Redesign" },
    "title": "Research competitor websites",
    "description": "Review five competitor sites.",
    "status": "todo",
    "priority": "medium",
    "startDate": null,
    "dueDate": "2026-12-18",
    "position": 0,
    "isOverdue": false,
    "completedAt": null,
    "assignees": [
      { "id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e", "name": "Sarah Chen", "avatarUrl": null }
    ],
    "labels": [
      { "id": "a7b8c9d0-1e2f-4a3b-8c5d-6e7f8091a2b3", "name": "Website", "color": "#4f5cf0" }
    ],
    "commentCount": 3,
    "createdBy": {
      "id": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
      "name": "Davit Grdzelishvili",
      "avatarUrl": null
    },
    "createdAt": "2026-12-10T10:00:00.000Z",
    "updatedAt": "2026-12-18T09:00:00.000Z"
  }
}
```

**Errors**

- `400 VALIDATION_ERROR` — invalid UUID in `taskId`. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"params.taskId","message":"Invalid UUID"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `404 NOT_FOUND` — task missing or caller not a member of its workspace. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### TSK-03 · `POST /api/v1/projects/:projectId/tasks`

- **Auth:** Bearer; **Member** of the project's workspace (any member may create tasks).

Creates a task; `workspaceId` is derived from the project and `createdBy` from the token.

**Request body**

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `title` | string | Yes | Trimmed, 1–200 chars |
| `description` | string \| null | No | Trimmed, ≤ 10000 chars; default `null` |
| `status` | enum | No | `todo` (default), `in_progress`, `in_review`, `done` |
| `priority` | enum | No | `medium` (default), `low`, `high`, `urgent` |
| `startDate` | date \| null | No | `YYYY-MM-DD`; default `null` |
| `dueDate` | date \| null | No | `YYYY-MM-DD`; default `null`; `>= startDate` when both set |
| `position` | integer | No | `>= 0`; appended to the target column when omitted or greater than the column length; otherwise inserted at that index |
| `assigneeIds` | uuid[] | No | ≤ 20 unique ids; every user must be a workspace member; default `[]` |
| `labelIds` | uuid[] | No | ≤ 20 unique ids; every label must belong to the workspace; default `[]` |

```json
{
  "title": "Research competitor websites",
  "description": "Review five competitor sites.",
  "status": "todo",
  "priority": "medium",
  "dueDate": "2026-12-18",
  "assigneeIds": ["1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e"],
  "labelIds": ["a7b8c9d0-1e2f-4a3b-8c5d-6e7f8091a2b3"]
}
```

Behavior: positions in the target column are normalized to `0..n-1`; if `status == 'done'`, `completedAt` is set to now. Writes `task_created` activity, plus `task_assigned` when `assigneeIds` is non-empty.

**Success — `201 Created`**

```json
{
  "success": true,
  "data": {
    "id": "d4e5f6a7-8b9c-4d0e-9f2a-3b4c5d6e7f80",
    "workspaceId": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
    "projectId": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f",
    "project": { "id": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f", "name": "Website Redesign" },
    "title": "Research competitor websites",
    "description": "Review five competitor sites.",
    "status": "todo",
    "priority": "medium",
    "startDate": null,
    "dueDate": "2026-12-18",
    "position": 0,
    "isOverdue": false,
    "completedAt": null,
    "assignees": [
      { "id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e", "name": "Sarah Chen", "avatarUrl": null }
    ],
    "labels": [
      { "id": "a7b8c9d0-1e2f-4a3b-8c5d-6e7f8091a2b3", "name": "Website", "color": "#4f5cf0" }
    ],
    "commentCount": 0,
    "createdBy": {
      "id": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
      "name": "Davit Grdzelishvili",
      "avatarUrl": null
    },
    "createdAt": "2026-12-18T11:10:00.000Z",
    "updatedAt": "2026-12-18T11:10:00.000Z"
  }
}
```

**Errors**

- `400 VALIDATION_ERROR` — validation failure, assignee not a workspace member, or label from another workspace. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"body.assigneeIds.0","message":"User is not a member of this workspace"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `404 NOT_FOUND` — project missing or caller not a member of its workspace. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### TSK-04 · `PATCH /api/v1/tasks/:taskId`

- **Auth:** Bearer; **Member** of the task's workspace (any member may edit task content).

Edits content fields only. `status`, `position`, `assigneeIds`, `labelIds`, `projectId`, and `workspaceId` are **not** accepted here — they are rejected as unknown keys.

**Request body** (at least one field)

| Field | Type | Rules |
| --- | --- | --- |
| `title` | string | Trimmed, 1–200 chars |
| `description` | string \| null | Trimmed, ≤ 10000 chars, or `null` |
| `priority` | enum | `low`, `medium`, `high`, `urgent` |
| `startDate` | date \| null | `YYYY-MM-DD`, or `null`; merged `dueDate >= startDate` enforced |
| `dueDate` | date \| null | `YYYY-MM-DD`, or `null`; merged `dueDate >= startDate` enforced |

```json
{
  "title": "Research top five competitor websites",
  "priority": "high"
}
```

Bumps `updatedAt`; writes `task_updated` with `metadata { taskTitle, projectName, changedFields }` only when at least one value actually changed.

**Success — `200 OK`**

```json
{
  "success": true,
  "data": {
    "id": "d4e5f6a7-8b9c-4d0e-9f2a-3b4c5d6e7f80",
    "workspaceId": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
    "projectId": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f",
    "project": { "id": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f", "name": "Website Redesign" },
    "title": "Research top five competitor websites",
    "description": "Review five competitor sites.",
    "status": "todo",
    "priority": "high",
    "startDate": null,
    "dueDate": "2026-12-18",
    "position": 0,
    "isOverdue": false,
    "completedAt": null,
    "assignees": [
      { "id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e", "name": "Sarah Chen", "avatarUrl": null }
    ],
    "labels": [
      { "id": "a7b8c9d0-1e2f-4a3b-8c5d-6e7f8091a2b3", "name": "Website", "color": "#4f5cf0" }
    ],
    "commentCount": 3,
    "createdBy": {
      "id": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
      "name": "Davit Grdzelishvili",
      "avatarUrl": null
    },
    "createdAt": "2026-12-10T10:00:00.000Z",
    "updatedAt": "2026-12-18T11:20:00.000Z"
  }
}
```

**Errors**

- `400 VALIDATION_ERROR` — empty body, unknown key (e.g., `status`, `position`, `assigneeIds`, `labelIds`, `projectId`), invalid value, or merged dates out of order. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"body.status","message":"Unrecognized key: \"status\"; use PATCH /api/v1/tasks/:taskId/status"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `404 NOT_FOUND` — task missing or caller not a member. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### TSK-05 · `DELETE /api/v1/tasks/:taskId`

- **Auth:** Bearer; **Member** of the task's workspace, then one of:
  - workspace `owner` or `admin`;
  - the task's creator (`createdBy`);
  - the project's lead (`project.leadId`).
  - Any other member → `403`.

Deletes the task (assignees, labels, and comments cascade). Remaining tasks in the same column are re-indexed to `0..n-1`. Activity rows referencing the task keep their history with `taskId: null`.

**Success — `204 No Content`** (empty body)

**Errors**

- `400 VALIDATION_ERROR` — invalid UUID in `taskId`. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"params.taskId","message":"Invalid UUID"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `403 FORBIDDEN` — caller is a member who is not an owner/admin, the creator, or the project lead. Example: `{"success":false,"error":{"code":"FORBIDDEN","message":"Only a workspace owner/admin, the task creator, or the project lead can delete this task","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `404 NOT_FOUND` — task missing or caller not a member. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### TSK-06 · `PATCH /api/v1/tasks/:taskId/status`

- **Auth:** Bearer; **Member** of the task's workspace (any member may move tasks).

Moves a task to a Kanban column and/or appends it to a column. This is the primary Kanban drag-and-drop endpoint.

**Request body**

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `status` | enum | Yes | `todo`, `in_progress`, `in_review`, `done` |
| `position` | integer | No | Zero-based target index `>= 0` |

```json
{
  "status": "in_review",
  "position": 0
}
```

Behavior:

- **Different status:** remove the task from its source column (remaining tasks compact to `0..n-2`); insert it into the destination column at `position` (omitted → append to the end; greater than destination length → append). Destination positions become `0..m`.
- **Same status and `position` provided:** behaves as a reorder to `position` clamped to `0..columnLength-1`.
- **Same status and `position` omitted:** no-op; returns the unchanged task with `200`.
- Completion: transitioning **into** `done` sets `completedAt = now()` if it was null; transitioning **out of** `done` clears `completedAt` to `null`.
- Activity: `task_completed` is written only when the task enters `done` from another status. No activity for moves between non-`done` columns or reorders.
- `updatedAt` is bumped only when status/position actually changes.

**Success — `200 OK`**

```json
{
  "success": true,
  "data": {
    "id": "d4e5f6a7-8b9c-4d0e-9f2a-3b4c5d6e7f80",
    "workspaceId": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
    "projectId": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f",
    "project": { "id": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f", "name": "Website Redesign" },
    "title": "Research top five competitor websites",
    "description": "Review five competitor sites.",
    "status": "in_review",
    "priority": "high",
    "startDate": null,
    "dueDate": "2026-12-18",
    "position": 0,
    "isOverdue": false,
    "completedAt": null,
    "assignees": [
      { "id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e", "name": "Sarah Chen", "avatarUrl": null }
    ],
    "labels": [
      { "id": "a7b8c9d0-1e2f-4a3b-8c5d-6e7f8091a2b3", "name": "Website", "color": "#4f5cf0" }
    ],
    "commentCount": 3,
    "createdBy": {
      "id": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
      "name": "Davit Grdzelishvili",
      "avatarUrl": null
    },
    "createdAt": "2026-12-10T10:00:00.000Z",
    "updatedAt": "2026-12-18T11:30:00.000Z"
  }
}
```

**Errors**

- `400 VALIDATION_ERROR` — missing/invalid `status`, invalid `position`, or unknown key. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"body.status","message":"Invalid option: expected one of \"todo\"|\"in_progress\"|\"in_review\"|\"done\""}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `404 NOT_FOUND` — task missing or caller not a member. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### TSK-07 · `PATCH /api/v1/tasks/:taskId/reorder`

- **Auth:** Bearer; **Member** of the task's workspace.

Reorders a task **within its current status column**. To move to another column, use TSK-06.

**Request body**

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `position` | integer | Yes | Target index `>= 0`; clamped to `0..columnLength-1` |

```json
{
  "position": 2
}
```

Behavior: the entire column is re-indexed `0..n-1`; the moved task gets `updatedAt = now()`; no activity is written.

**Success — `200 OK`**

```json
{
  "success": true,
  "data": {
    "id": "d4e5f6a7-8b9c-4d0e-9f2a-3b4c5d6e7f80",
    "workspaceId": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
    "projectId": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f",
    "project": { "id": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f", "name": "Website Redesign" },
    "title": "Research top five competitor websites",
    "description": "Review five competitor sites.",
    "status": "in_review",
    "priority": "high",
    "startDate": null,
    "dueDate": "2026-12-18",
    "position": 2,
    "isOverdue": false,
    "completedAt": null,
    "assignees": [
      { "id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e", "name": "Sarah Chen", "avatarUrl": null }
    ],
    "labels": [
      { "id": "a7b8c9d0-1e2f-4a3b-8c5d-6e7f8091a2b3", "name": "Website", "color": "#4f5cf0" }
    ],
    "commentCount": 3,
    "createdBy": {
      "id": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
      "name": "Davit Grdzelishvili",
      "avatarUrl": null
    },
    "createdAt": "2026-12-10T10:00:00.000Z",
    "updatedAt": "2026-12-18T11:35:00.000Z"
  }
}
```

**Errors**

- `400 VALIDATION_ERROR` — missing/invalid `position` (must be an integer `>= 0`) or unknown key. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"body.position","message":"Position must be a non-negative integer"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `404 NOT_FOUND` — task missing or caller not a member. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### TSK-08 · `PUT /api/v1/tasks/:taskId/assignees`

- **Auth:** Bearer; **Member** of the task's workspace.

Replaces the task's full assignee set. Idempotent: sending the same set again returns `200` without a new activity.

**Request body**

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `assigneeIds` | uuid[] | Yes | 0–20 unique UUIDs; `[]` clears all assignees; every user must be a member of the task's workspace |

```json
{
  "assigneeIds": [
    "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e",
    "2c3d4e5f-6a7b-4c8d-9e0f-1a2b3c4d5e6f"
  ]
}
```

Writes `task_assigned` with `metadata { taskTitle, projectName, assigneeIds }` only when the resulting set differs from the previous one, and bumps `updatedAt`.

**Success — `200 OK`**

```json
{
  "success": true,
  "data": {
    "id": "d4e5f6a7-8b9c-4d0e-9f2a-3b4c5d6e7f80",
    "workspaceId": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
    "projectId": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f",
    "project": { "id": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f", "name": "Website Redesign" },
    "title": "Research top five competitor websites",
    "description": "Review five competitor sites.",
    "status": "in_review",
    "priority": "high",
    "startDate": null,
    "dueDate": "2026-12-18",
    "position": 2,
    "isOverdue": false,
    "completedAt": null,
    "assignees": [
      { "id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e", "name": "Sarah Chen", "avatarUrl": null },
      { "id": "2c3d4e5f-6a7b-4c8d-9e0f-1a2b3c4d5e6f", "name": "Alex Morgan", "avatarUrl": null }
    ],
    "labels": [
      { "id": "a7b8c9d0-1e2f-4a3b-8c5d-6e7f8091a2b3", "name": "Website", "color": "#4f5cf0" }
    ],
    "commentCount": 3,
    "createdBy": {
      "id": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
      "name": "Davit Grdzelishvili",
      "avatarUrl": null
    },
    "createdAt": "2026-12-10T10:00:00.000Z",
    "updatedAt": "2026-12-18T11:40:00.000Z"
  }
}
```

**Errors**

- `400 VALIDATION_ERROR` — missing `assigneeIds`, more than 20 items, invalid UUID, or a user who is not a workspace member (cross-workspace assignment is rejected as a validation error, not 404). Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"body.assigneeIds.1","message":"User is not a member of this workspace"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `404 NOT_FOUND` — task missing or caller not a member. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### TSK-09 · `PUT /api/v1/tasks/:taskId/labels`

- **Auth:** Bearer; **Member** of the task's workspace.

Replaces the task's full label set. Idempotent. Write-only from the task side; return values use the stored label `color` (possibly `null`).

**Request body**

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `labelIds` | uuid[] | Yes | 0–20 unique UUIDs; `[]` clears all labels; every label must belong to the task's workspace |

```json
{
  "labelIds": [
    "a7b8c9d0-1e2f-4a3b-8c5d-6e7f8091a2b3",
    "b8c9d0e1-2f3a-4b4c-9d6e-7f8091a2b3c4"
  ]
}
```

Bumps `updatedAt` when the set changes. No activity row is written.

**Success — `200 OK`**

```json
{
  "success": true,
  "data": {
    "id": "d4e5f6a7-8b9c-4d0e-9f2a-3b4c5d6e7f80",
    "workspaceId": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
    "projectId": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f",
    "project": { "id": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f", "name": "Website Redesign" },
    "title": "Research top five competitor websites",
    "description": "Review five competitor sites.",
    "status": "in_review",
    "priority": "high",
    "startDate": null,
    "dueDate": "2026-12-18",
    "position": 2,
    "isOverdue": false,
    "completedAt": null,
    "assignees": [
      { "id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e", "name": "Sarah Chen", "avatarUrl": null },
      { "id": "2c3d4e5f-6a7b-4c8d-9e0f-1a2b3c4d5e6f", "name": "Alex Morgan", "avatarUrl": null }
    ],
    "labels": [
      { "id": "a7b8c9d0-1e2f-4a3b-8c5d-6e7f8091a2b3", "name": "Website", "color": "#4f5cf0" },
      { "id": "b8c9d0e1-2f3a-4b4c-9d6e-7f8091a2b3c4", "name": "Research", "color": null }
    ],
    "commentCount": 3,
    "createdBy": {
      "id": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
      "name": "Davit Grdzelishvili",
      "avatarUrl": null
    },
    "createdAt": "2026-12-10T10:00:00.000Z",
    "updatedAt": "2026-12-18T11:45:00.000Z"
  }
}
```

**Errors**

- `400 VALIDATION_ERROR` — missing `labelIds`, more than 20 items, invalid UUID, or a label that belongs to another workspace. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"body.labelIds.0","message":"Label does not belong to this workspace"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `404 NOT_FOUND` — task missing or caller not a member. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

## 10. Label endpoints

Labels are workspace-scoped category chips ("Website", "Design", "Content", …) attached to tasks through `PUT /api/v1/tasks/:taskId/labels` (TSK-09). Task cards expose them as `{ id, name, color }`.

**Label object**

```json
{
  "id": "a7b8c9d0-1e2f-4a3b-8c5d-6e7f8091a2b3",
  "workspaceId": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
  "name": "Website",
  "color": "#4f5cf0",
  "createdAt": "2026-12-01T10:00:00.000Z"
}
```

### LBL-01 · `GET /api/v1/workspaces/:workspaceId/labels`

- **Auth:** Bearer; **Member** of `:workspaceId`.

**Query params:** `page`, `limit` (standard pagination). Sorted by `name` ascending, then `id`.

**Success — `200 OK`**

```json
{
  "success": true,
  "data": [
    {
      "id": "a7b8c9d0-1e2f-4a3b-8c5d-6e7f8091a2b3",
      "workspaceId": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
      "name": "Website",
      "color": "#4f5cf0",
      "createdAt": "2026-12-01T10:00:00.000Z"
    }
  ],
  "meta": { "page": 1, "limit": 20, "total": 7, "totalPages": 1 }
}
```

**Errors**

- `400 VALIDATION_ERROR` — invalid pagination or `workspaceId`. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"params.workspaceId","message":"Invalid UUID"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `404 NOT_FOUND` — workspace missing or caller not a member. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### LBL-02 · `POST /api/v1/workspaces/:workspaceId/labels`

- **Auth:** Bearer; **Member**, then workspace `owner` or `admin` (else `403`).

**Request body**

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `name` | string | Yes | Trimmed, 1–50 chars; unique in the workspace, case-insensitive |
| `color` | string \| null | No | `#RRGGBB` or `null`; default `null` |

```json
{
  "name": "Website",
  "color": "#4f5cf0"
}
```

**Success — `201 Created`**

```json
{
  "success": true,
  "data": {
    "id": "a7b8c9d0-1e2f-4a3b-8c5d-6e7f8091a2b3",
    "workspaceId": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
    "name": "Website",
    "color": "#4f5cf0",
    "createdAt": "2026-12-18T12:00:00.000Z"
  }
}
```

**Errors**

- `400 VALIDATION_ERROR` — invalid `name`/`color` or unknown key. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"body.color","message":"Color must be a hex value like #4f5cf0"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `403 FORBIDDEN` — caller is a `member`. Example: `{"success":false,"error":{"code":"FORBIDDEN","message":"Requires workspace owner or admin role","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `404 NOT_FOUND` — workspace missing or caller not a member. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `409 CONFLICT` — a label with this name already exists in the workspace (case-insensitive). Example: `{"success":false,"error":{"code":"CONFLICT","message":"A label with this name already exists in the workspace","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### LBL-03 · `PATCH /api/v1/labels/:labelId`

- **Auth:** Bearer; **Member** of the label's workspace, then workspace `owner` or `admin` (else `403`).

**Request body** (at least one field)

| Field | Type | Rules |
| --- | --- | --- |
| `name` | string | Trimmed, 1–50 chars; unique in the workspace, case-insensitive |
| `color` | string \| null | `#RRGGBB` or `null` to clear |

```json
{
  "color": "#2563eb"
}
```

**Success — `200 OK`**

```json
{
  "success": true,
  "data": {
    "id": "a7b8c9d0-1e2f-4a3b-8c5d-6e7f8091a2b3",
    "workspaceId": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
    "name": "Website",
    "color": "#2563eb",
    "createdAt": "2026-12-01T10:00:00.000Z"
  }
}
```

**Errors**

- `400 VALIDATION_ERROR` — empty body, unknown key, or invalid value. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"body","message":"At least one of name or color must be provided"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `403 FORBIDDEN` — caller is a `member`. Example: `{"success":false,"error":{"code":"FORBIDDEN","message":"Requires workspace owner or admin role","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `404 NOT_FOUND` — label missing or caller not a member of its workspace. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `409 CONFLICT` — another label in the workspace already uses this name. Example: `{"success":false,"error":{"code":"CONFLICT","message":"A label with this name already exists in the workspace","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### LBL-04 · `DELETE /api/v1/labels/:labelId`

- **Auth:** Bearer; **Member** of the label's workspace, then workspace `owner` or `admin` (else `403`).

Deletes the label; `task_labels` rows cascade so it disappears from all tasks.

**Success — `204 No Content`** (empty body)

**Errors**

- `400 VALIDATION_ERROR` — invalid UUID in `labelId`. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"params.labelId","message":"Invalid UUID"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `403 FORBIDDEN` — caller is a `member`. Example: `{"success":false,"error":{"code":"FORBIDDEN","message":"Requires workspace owner or admin role","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `404 NOT_FOUND` — label missing or caller not a member. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

## 11. Comment endpoints

Comments are attached to a task. Any workspace member of the task's workspace can read and create comments. Only the comment's author, a workspace `owner`, or a workspace `admin` can edit or delete a comment.

**Comment object**

```json
{
  "id": "e5f6a7b8-9c0d-4e1f-8a3b-4c5d6e7f8091",
  "taskId": "d4e5f6a7-8b9c-4d0e-9f2a-3b4c5d6e7f80",
  "author": {
    "id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e",
    "name": "Sarah Chen",
    "avatarUrl": null
  },
  "body": "Wireframes are ready for review.",
  "isEdited": false,
  "createdAt": "2026-12-17T15:00:00.000Z",
  "updatedAt": "2026-12-17T15:00:00.000Z"
}
```

`isEdited` is `true` when `updatedAt > createdAt`. `author` is a `UserSummary` (`{ id, name, avatarUrl }`). Comments do not write activity rows.

### CMT-01 · `GET /api/v1/tasks/:taskId/comments`

- **Auth:** Bearer; **Member** of the task's workspace.

**Query params**

| Param | Type | Default | Rules |
| --- | --- | --- | --- |
| `page`, `limit` | integer | `1`, `20` | Standard pagination |
| `sort` | enum | `asc` | `asc` (oldest first) or `desc` (newest first); `created_at`, then `id` |

**Success — `200 OK`**

```json
{
  "success": true,
  "data": [
    {
      "id": "e5f6a7b8-9c0d-4e1f-8a3b-4c5d6e7f8091",
      "taskId": "d4e5f6a7-8b9c-4d0e-9f2a-3b4c5d6e7f80",
      "author": {
        "id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e",
        "name": "Sarah Chen",
        "avatarUrl": null
      },
      "body": "Wireframes are ready for review.",
      "isEdited": false,
      "createdAt": "2026-12-17T15:00:00.000Z",
      "updatedAt": "2026-12-17T15:00:00.000Z"
    }
  ],
  "meta": { "page": 1, "limit": 20, "total": 1, "totalPages": 1 }
}
```

**Errors**

- `400 VALIDATION_ERROR` — invalid UUID in `taskId`, pagination, or `sort`. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"query.sort","message":"Invalid option: expected one of \"asc\"|\"desc\""}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `404 NOT_FOUND` — task missing or caller not a member of its workspace. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### CMT-02 · `POST /api/v1/tasks/:taskId/comments`

- **Auth:** Bearer; **Member** of the task's workspace.

**Request body**

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `body` | string | Yes | Trimmed, 1–5000 chars |

```json
{
  "body": "Wireframes are ready for review."
}
```

**Success — `201 Created`**

```json
{
  "success": true,
  "data": {
    "id": "e5f6a7b8-9c0d-4e1f-8a3b-4c5d6e7f8091",
    "taskId": "d4e5f6a7-8b9c-4d0e-9f2a-3b4c5d6e7f80",
    "author": {
      "id": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
      "name": "Davit Grdzelishvili",
      "avatarUrl": null
    },
    "body": "Wireframes are ready for review.",
    "isEdited": false,
    "createdAt": "2026-12-18T12:10:00.000Z",
    "updatedAt": "2026-12-18T12:10:00.000Z"
  }
}
```

**Errors**

- `400 VALIDATION_ERROR` — missing/empty/too-long `body`, unknown key, or invalid `taskId`. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"body.body","message":"Comment body is required"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `404 NOT_FOUND` — task missing or caller not a member. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### CMT-03 · `PATCH /api/v1/comments/:commentId`

- **Auth:** Bearer; **Member** of the comment's task workspace, then the comment's **author**, a workspace `owner`, or a workspace `admin` (else `403`).

**Request body**

| Field | Type | Required | Rules |
| --- | --- | --- | --- |
| `body` | string | Yes | Trimmed, 1–5000 chars |

```json
{
  "body": "I'll review the wireframes this afternoon."
}
```

Sets `updatedAt = now()`; if the new body equals the existing body, returns `200` without bumping `updatedAt`.

**Success — `200 OK`**

```json
{
  "success": true,
  "data": {
    "id": "e5f6a7b8-9c0d-4e1f-8a3b-4c5d6e7f8091",
    "taskId": "d4e5f6a7-8b9c-4d0e-9f2a-3b4c5d6e7f80",
    "author": {
      "id": "8a1f0c2e-3b4d-4e5f-9a6b-7c8d9e0f1a2b",
      "name": "Davit Grdzelishvili",
      "avatarUrl": null
    },
    "body": "I'll review the wireframes this afternoon.",
    "isEdited": true,
    "createdAt": "2026-12-18T12:10:00.000Z",
    "updatedAt": "2026-12-18T12:20:00.000Z"
  }
}
```

**Errors**

- `400 VALIDATION_ERROR` — missing/empty/too-long `body`, unknown key, or invalid `commentId`. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"body.body","message":"Comment body is required"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `403 FORBIDDEN` — caller is a member but neither the author nor a workspace owner/admin. Example: `{"success":false,"error":{"code":"FORBIDDEN","message":"Only the comment author or a workspace owner/admin can modify this comment","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `404 NOT_FOUND` — comment missing or caller not a member of the task's workspace. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### CMT-04 · `DELETE /api/v1/comments/:commentId`

- **Auth:** Bearer; **Member** of the comment's task workspace, then the comment's **author**, a workspace `owner`, or a workspace `admin` (else `403`).

**Success — `204 No Content`** (empty body)

**Errors**

- `400 VALIDATION_ERROR` — invalid UUID in `commentId`. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"params.commentId","message":"Invalid UUID"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `403 FORBIDDEN` — caller is a member but neither the author nor a workspace owner/admin. Example: `{"success":false,"error":{"code":"FORBIDDEN","message":"Only the comment author or a workspace owner/admin can delete this comment","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `404 NOT_FOUND` — comment missing or caller not a member. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

## 12. Dashboard endpoints

All dashboard endpoints are scoped to `:workspaceId` and require the caller to be a **Member** of that workspace. They read directly from projects, tasks, memberships, and activities — there is no separate reporting store.

### DSH-01 · `GET /api/v1/workspaces/:workspaceId/dashboard/summary`

- **Auth:** Bearer; **Member**.

**Query params:** none.

**Success — `200 OK`**

```json
{
  "success": true,
  "data": {
    "totalProjects": 4,
    "tasksCompleted": 23,
    "teamMembers": 8,
    "overdueTasks": 2
  }
}
```

| Field | Definition (scoped to `:workspaceId`) |
| --- | --- |
| `totalProjects` | Count of projects in the workspace |
| `tasksCompleted` | Count of tasks with `status = 'done'` |
| `teamMembers` | Count of workspace memberships (owner, admins, members) |
| `overdueTasks` | Count of tasks with `status <> 'done'` and `dueDate < today` |

Historical comparisons ("+12% vs last month") are **not** included in v1: there is no snapshot table, and the API does not return fabricated values. A `comparisons` field will be added only when historical data exists.

**Errors**

- `400 VALIDATION_ERROR` — invalid UUID in `workspaceId`. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"params.workspaceId","message":"Invalid UUID"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `404 NOT_FOUND` — workspace missing or caller not a member. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### DSH-02 · `GET /api/v1/workspaces/:workspaceId/dashboard/project-progress`

- **Auth:** Bearer; **Member**.

Not paginated; returns up to `limit` rows sorted by `updatedAt` desc (then `id`).

**Query params**

| Param | Type | Default | Rules |
| --- | --- | --- | --- |
| `limit` | integer | `4` | 1–20 |
| `status` | enum | — | `on_track`, `at_risk`, `off_track`, `completed` |

**Success — `200 OK`**

```json
{
  "success": true,
  "data": [
    {
      "id": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f",
      "name": "Website Redesign",
      "status": "on_track",
      "lead": {
        "id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e",
        "name": "Sarah Chen",
        "avatarUrl": null
      },
      "progress": 71,
      "taskCount": 14,
      "completedTaskCount": 10,
      "dueDate": "2027-01-15"
    }
  ]
}
```

`progress` uses the same derived-first rule as the Project object (`round(100 * completedTaskCount / taskCount)` when `taskCount > 0`, otherwise stored `progress`).

**Errors**

- `400 VALIDATION_ERROR` — invalid `limit`/`status`/`workspaceId`. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"query.limit","message":"Number must be less than or equal to 20"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `404 NOT_FOUND` — workspace missing or caller not a member. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### DSH-03 · `GET /api/v1/workspaces/:workspaceId/dashboard/my-tasks`

- **Auth:** Bearer; **Member**.

Returns tasks in this workspace assigned to the authenticated user. Not paginated; capped by `limit`. Sorted by `dueDate` asc (nulls last), then `id` asc.

**Query params**

| Param | Type | Default | Rules |
| --- | --- | --- | --- |
| `due` | enum | `today` | `today`, `week`, `overdue`, `all` (§3.3). `today`/`week` include tasks in any status; `overdue` excludes `done`; `all` includes tasks without a due date |
| `limit` | integer | `5` | 1–50 |

**Success — `200 OK`**

```json
{
  "success": true,
  "data": [
    {
      "id": "d4e5f6a7-8b9c-4d0e-9f2a-3b4c5d6e7f80",
      "title": "Research top five competitor websites",
      "project": { "id": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f", "name": "Website Redesign" },
      "status": "in_review",
      "priority": "high",
      "dueDate": "2026-12-18",
      "isOverdue": false,
      "assignees": [
        { "id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e", "name": "Sarah Chen", "avatarUrl": null },
        { "id": "2c3d4e5f-6a7b-4c8d-9e0f-1a2b3c4d5e6f", "name": "Alex Morgan", "avatarUrl": null }
      ]
    }
  ]
}
```

**Errors**

- `400 VALIDATION_ERROR` — invalid `due`/`limit`/`workspaceId`. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"query.due","message":"Invalid option: expected one of \"today\"|\"week\"|\"overdue\"|\"all\""}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `404 NOT_FOUND` — workspace missing or caller not a member. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

### DSH-04 · `GET /api/v1/workspaces/:workspaceId/dashboard/activity`

- **Auth:** Bearer; **Member**.

Workspace activity feed, newest first (`createdAt` desc, then `id` desc). Events whose project/task was deleted remain in the feed with `projectId`/`taskId` set to `null`; `metadata` keeps the snapshot (e.g., `taskTitle`) so the UI can still render a sentence.

**Query params:** `page`, `limit` (standard pagination; default `20`).

**Success — `200 OK`**

```json
{
  "success": true,
  "data": [
    {
      "id": "c1d2e3f4-5a6b-4c7d-8e9f-0a1b2c3d4e5f",
      "workspaceId": "b2c3d4e5-6f70-4a8b-9c1d-2e3f4a5b6c7d",
      "type": "task_completed",
      "actor": {
        "id": "1b2c3d4e-5f6a-4b7c-8d9e-0f1a2b3c4d5e",
        "name": "Sarah Chen",
        "avatarUrl": null
      },
      "projectId": "c3d4e5f6-7a8b-4c9d-8e1f-2a3b4c5d6e7f",
      "taskId": "d4e5f6a7-8b9c-4d0e-9f2a-3b4c5d6e7f80",
      "metadata": {
        "taskTitle": "Homepage wireframes",
        "projectName": "Website Redesign"
      },
      "createdAt": "2026-12-18T09:58:00.000Z"
    }
  ],
  "meta": { "page": 1, "limit": 20, "total": 1, "totalPages": 1 }
}
```

`type` is one of `task_created`, `task_updated`, `task_completed`, `task_assigned`, `project_created`, `project_updated`, `member_added`, `member_role_changed`, `member_removed`. `metadata` keys per type are listed in [`architecture.md` §6.10](./architecture.md#610-activities). The relative timestamp ("2 min ago") is rendered by the client from `createdAt`; it is not returned by the API.

**Errors**

- `400 VALIDATION_ERROR` — invalid pagination or `workspaceId`. Example: `{"success":false,"error":{"code":"VALIDATION_ERROR","message":"Request validation failed","details":[{"path":"query.page","message":"Number must be greater than or equal to 1"}],"requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `401 UNAUTHORIZED` — standard body (§3.4).
- `404 NOT_FOUND` — workspace missing or caller not a member. Example: `{"success":false,"error":{"code":"NOT_FOUND","message":"Resource not found","requestId":"7c1e2f3a-4b5d-4c6e-8f7a-9b0c1d2e3f4a"}}`
- `429 RATE_LIMITED` — standard body (§3.4).

---

## 13. Endpoint summary

All versioned paths are relative to `/api/v1`. "Bearer" means a valid JWT is required. "Member", role names, and ownership checks apply after membership is confirmed; non-members receive `404`.

| ID | Method | Path | Auth |
| --- | --- | --- | --- |
| — | GET | `/api/health` | Public |
| AUTH-01 | POST | `/auth/register` | Public (auth rate limit) |
| AUTH-02 | POST | `/auth/login` | Public (auth rate limit) |
| AUTH-03 | GET | `/auth/me` | Bearer |
| USR-01 | GET | `/users/me` | Bearer |
| USR-02 | PATCH | `/users/me` | Bearer |
| USR-03 | GET | `/users/:userId` | Bearer (shared workspace) |
| WS-01 | GET | `/workspaces` | Bearer |
| WS-02 | POST | `/workspaces` | Bearer |
| WS-03 | GET | `/workspaces/:workspaceId` | Bearer; Member |
| WS-04 | PATCH | `/workspaces/:workspaceId` | Bearer; Owner or Admin |
| WS-05 | DELETE | `/workspaces/:workspaceId` | Bearer; Owner |
| WS-06 | GET | `/workspaces/:workspaceId/members` | Bearer; Member |
| WS-07 | POST | `/workspaces/:workspaceId/members` | Bearer; Owner, or Admin for `role: member` |
| WS-08 | PATCH | `/workspaces/:workspaceId/members/:membershipId` | Bearer; Owner |
| WS-09 | DELETE | `/workspaces/:workspaceId/members/:membershipId` | Bearer; Owner/Admin/self (owner protected) |
| PRJ-01 | GET | `/workspaces/:workspaceId/projects` | Bearer; Member |
| PRJ-02 | POST | `/workspaces/:workspaceId/projects` | Bearer; Member |
| PRJ-03 | GET | `/projects/:projectId` | Bearer; Member |
| PRJ-04 | PATCH | `/projects/:projectId` | Bearer; Owner, Admin, or Project lead |
| PRJ-05 | DELETE | `/projects/:projectId` | Bearer; Owner or Admin |
| PRJ-06 | GET | `/projects/:projectId/board` | Bearer; Member |
| TSK-01 | GET | `/workspaces/:workspaceId/tasks` | Bearer; Member |
| TSK-02 | GET | `/tasks/:taskId` | Bearer; Member |
| TSK-03 | POST | `/projects/:projectId/tasks` | Bearer; Member |
| TSK-04 | PATCH | `/tasks/:taskId` | Bearer; Member |
| TSK-05 | DELETE | `/tasks/:taskId` | Bearer; Owner, Admin, Task creator, or Project lead |
| TSK-06 | PATCH | `/tasks/:taskId/status` | Bearer; Member |
| TSK-07 | PATCH | `/tasks/:taskId/reorder` | Bearer; Member |
| TSK-08 | PUT | `/tasks/:taskId/assignees` | Bearer; Member |
| TSK-09 | PUT | `/tasks/:taskId/labels` | Bearer; Member |
| LBL-01 | GET | `/workspaces/:workspaceId/labels` | Bearer; Member |
| LBL-02 | POST | `/workspaces/:workspaceId/labels` | Bearer; Owner or Admin |
| LBL-03 | PATCH | `/labels/:labelId` | Bearer; Owner or Admin |
| LBL-04 | DELETE | `/labels/:labelId` | Bearer; Owner or Admin |
| CMT-01 | GET | `/tasks/:taskId/comments` | Bearer; Member |
| CMT-02 | POST | `/tasks/:taskId/comments` | Bearer; Member |
| CMT-03 | PATCH | `/comments/:commentId` | Bearer; Author, Owner, or Admin |
| CMT-04 | DELETE | `/comments/:commentId` | Bearer; Author, Owner, or Admin |
| DSH-01 | GET | `/workspaces/:workspaceId/dashboard/summary` | Bearer; Member |
| DSH-02 | GET | `/workspaces/:workspaceId/dashboard/project-progress` | Bearer; Member |
| DSH-03 | GET | `/workspaces/:workspaceId/dashboard/my-tasks` | Bearer; Member |
| DSH-04 | GET | `/workspaces/:workspaceId/dashboard/activity` | Bearer; Member |

---

## 14. Deferred and out-of-scope endpoints

Not implemented in v1; listed so they are not accidentally assumed by clients:

- **Auth:** refresh tokens, logout/token revocation, OAuth/social login, password reset/change, email verification, account deletion, ownership transfer.
- **Workspaces:** email invitations, accept-invite flow, leaving as owner without deleting the workspace, changing slug or plan, billing.
- **Projects/tasks:** project membership table or project-level roles, timeline/dependency endpoints, bulk task operations, file attachments, task archive/restore (no soft delete), CSV export.
- **Comments:** replies/threads, mentions, reactions, attachments, moderation history.
- **Labels:** workspace label reordering, merging labels.
- **Dashboard/reporting:** global search endpoint, historical snapshots/comparisons, custom reports, notifications (in-app or email).
- **Infrastructure:** CORS preflight handling (`OPTIONS`), webhooks, API keys, OpenAPI/Swagger hosting (an `openapi.yaml` can be generated later from these docs).











