# TaskFlow API Reference

Base URL (local): `http://localhost:4000`

Versioned API prefix: `/api/v1`

Health check: `GET /api/health`

All request/response bodies are JSON. Protected endpoints require:

```http
Authorization: Bearer <access_token>
```

See [`architecture.md`](./architecture.md) for response envelopes and error codes, and [`data-models.md`](./data-models.md) for field definitions.

## Conventions

- IDs in paths and JSON are UUID strings.
- Dates in request bodies are ISO date strings (`YYYY-MM-DD`) for `due_date`/`start_date`; timestamps in responses are ISO 8601 UTC strings.
- Query booleans are `true`/`false` strings.
- List endpoints accept `page` (default `1`) and `limit` (default `20`, max `100`) unless stated otherwise.
- All list results are scoped to the current user's workspace memberships.
- Unknown request body fields are rejected.
- Endpoints marked **Workspace-scoped** require the user to be a member of `:workspaceId`.

---

## 1. Health

### `GET /api/health`

Public. Confirms the API is running.

Response `200`:

```json
{
  "success": true,
  "data": {
    "status": "ok",
    "uptimeSeconds": 123.45
  }
}
```

---

## 2. Authentication

### `POST /api/v1/auth/register`

Creates a user and a default personal workspace in one transaction. Returns an access token immediately.

Request body:

```json
{
  "name": "Davit Grdzelishvili",
  "email": "davit@example.com",
  "password": "strong-password"
}
```

Validation:

- `name`: trimmed, 1–120 chars
- `email`: valid email, normalized to lowercase
- `password`: minimum 8 chars, maximum 128 chars

Response `201`:

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "uuid",
      "name": "Davit Grdzelishvili",
      "email": "davit@example.com",
      "avatarUrl": null,
      "createdAt": "2026-12-18T10:00:00.000Z"
    },
    "workspace": {
      "id": "uuid",
      "name": "Acme Studio",
      "slug": "acme-studio"
    },
    "token": "jwt-token",
    "tokenType": "Bearer",
    "expiresIn": "7d"
  }
}
```

Errors: `400 VALIDATION_ERROR`, `409 CONFLICT` (email exists).

### `POST /api/v1/auth/login`

Request body:

```json
{
  "email": "davit@example.com",
  "password": "strong-password"
}
```

Response `200`:

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "uuid",
      "name": "Davit Grdzelishvili",
      "email": "davit@example.com",
      "avatarUrl": null
    },
    "token": "jwt-token",
    "tokenType": "Bearer",
    "expiresIn": "7d"
  }
}
```

Errors: `400 VALIDATION_ERROR`, `401 UNAUTHORIZED` (invalid email/password).

### `GET /api/v1/auth/me`

Protected. Returns the authenticated user.

Response `200`:

```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "name": "Davit Grdzelishvili",
    "email": "davit@example.com",
    "avatarUrl": null,
    "createdAt": "2026-12-18T10:00:00.000Z"
  }
}
```

---

## 3. Workspaces

### `GET /api/v1/workspaces`

Protected. Lists workspaces where the user is a member.

Query: `page`, `limit`.

Response `200`: list of:

```json
{
  "id": "uuid",
  "name": "Acme Studio",
  "slug": "acme-studio",
  "plan": "free",
  "role": "owner",
  "createdAt": "2026-12-01T10:00:00.000Z"
}
```

### `POST /api/v1/workspaces`

Protected. Creates a new workspace; creator becomes `owner`.

Request body:

```json
{
  "name": "Acme Studio",
  "description": "Design and product team"
}
```

Response `201`: full workspace object including `id`, `slug`, `plan`, `ownerId`, timestamps.

Errors: `400 VALIDATION_ERROR`, `409 CONFLICT` (slug derived from name already exists).

### `GET /api/v1/workspaces/:workspaceId`

Protected, workspace-scoped. Returns one workspace.

Response `200`: full workspace object plus `currentUserRole`.

### `PATCH /api/v1/workspaces/:workspaceId`

Protected. Requires `owner` or `admin`.

Request body (all optional, at least one required):

```json
{
  "name": "Acme Studio",
  "description": "Updated description",
  "plan": "free"
}
```

Response `200`: updated workspace.

### `DELETE /api/v1/workspaces/:workspaceId`

Protected. Requires `owner`.

Response `204` with no body.

### `GET /api/v1/workspaces/:workspaceId/members`

Protected, workspace-scoped.

Response `200`: array of:

```json
{
  "id": "uuid",
  "userId": "uuid",
  "name": "Sarah Chen",
  "email": "sarah@example.com",
  "avatarUrl": null,
  "role": "member",
  "joinedAt": "2026-12-02T10:00:00.000Z"
}
```

### `POST /api/v1/workspaces/:workspaceId/members`

Protected. Requires `owner` or `admin`. Adds an existing user by email.

Request body:

```json
{
  "email": "sarah@example.com",
  "role": "member"
}
```

Response `201`: membership object.

Errors: `404 NOT_FOUND` (no user with email), `409 CONFLICT` (already a member), `400 VALIDATION_ERROR` (invalid role).

### `PATCH /api/v1/workspaces/:workspaceId/members/:membershipId`

Protected. Requires `owner` or `admin`. Changes member role.

Request body:

```json
{
  "role": "admin"
}
```

Rules: the only `owner` cannot be demoted to `member`.

Response `200`: updated membership.

### `DELETE /api/v1/workspaces/:workspaceId/members/:membershipId`

Protected. Requires `owner` or `admin`. Removing the owner is not allowed.

Response `204`.

---

## 4. Projects

### `GET /api/v1/workspaces/:workspaceId/projects`

Protected, workspace-scoped.

Query:

| Param | Type | Notes |
| --- | --- | --- |
| `page`, `limit` | integer | Pagination |
| `status` | enum | Filter: `on_track`, `at_risk`, `off_track`, `completed` |
| `search` | string | Matches name/description, case-insensitive |
| `sort` | enum | `updated_desc`, `name_asc`, `created_desc` (default `updated_desc`) |

Response `200`: array of:

```json
{
  "id": "uuid",
  "name": "Website Redesign",
  "description": "A fresh look for the Acme Studio website.",
  "status": "on_track",
  "lead": {
    "id": "uuid",
    "name": "Sarah Chen",
    "avatarUrl": null
  },
  "progress": 72,
  "taskCount": 14,
  "completedTaskCount": 10,
  "createdAt": "2026-12-01T10:00:00.000Z",
  "updatedAt": "2026-12-18T08:00:00.000Z"
}
```

### `POST /api/v1/workspaces/:workspaceId/projects`

Protected, workspace-scoped. Requires `owner`, `admin`, or `member` (members may create projects; adjust to `owner`/`admin` if the team prefers stricter control).

Request body:

```json
{
  "name": "Website Redesign",
  "description": "A fresh look for the Acme Studio website.",
  "status": "on_track",
  "leadId": "uuid",
  "startDate": "2026-12-01",
  "dueDate": "2027-01-15",
  "progress": 0
}
```

Validation: `name` 1–160 chars; `progress` integer 0–100; dates are `YYYY-MM-DD`.

Response `201`: full project object.

### `GET /api/v1/projects/:projectId`

Protected. User must be a member of the project's workspace.

Response `200`: full project object with lead, counts, and `workspaceId`.

### `PATCH /api/v1/projects/:projectId`

Protected. Requires `owner`, `admin`, or project lead.

Request body: any subset of create fields. Setting `status` to `completed` is allowed; it does not automatically close tasks.

Response `200`.

### `DELETE /api/v1/projects/:projectId`

Protected. Requires `owner` or `admin`.

Response `204`. Cascades tasks, labels associations, comments, and activities referencing the project according to FK rules.

### `GET /api/v1/projects/:projectId/board`

Protected. Returns Kanban board data grouped by status.

Query: `search`, `assigneeId`, `labelId`, `priority`.

Response `200`:

```json
{
  "success": true,
  "data": {
    "project": {
      "id": "uuid",
      "name": "Website Redesign",
      "status": "on_track",
      "progress": 72,
      "memberCount": 8,
      "updatedAt": "2026-12-18T08:00:00.000Z"
    },
    "columns": [
      {
        "status": "todo",
        "label": "To do",
        "count": 4,
        "tasks": [
          {
            "id": "uuid",
            "title": "Research competitor websites",
            "status": "todo",
            "priority": "medium",
            "dueDate": "2026-12-18",
            "position": 0,
            "labels": [
              { "id": "uuid", "name": "Website", "color": "#4f5cf0" }
            ],
            "assignees": [
              { "id": "uuid", "name": "Sarah Chen", "avatarUrl": null }
            ],
            "commentCount": 3
          }
        ]
      }
    ]
  }
}
```

Columns are always returned in this order: `todo`, `in_progress`, `in_review`, `done`.

---

## 5. Tasks

### `GET /api/v1/workspaces/:workspaceId/tasks`

Protected, workspace-scoped. Useful for "My Tasks" and cross-project lists.

Query:

| Param | Type | Notes |
| --- | --- | --- |
| `page`, `limit` | integer | Pagination |
| `projectId` | uuid | Filter by project |
| `status` | enum or csv | One or more statuses |
| `assigneeId` | uuid | Filter by assignee; use `me` for current user |
| `due` | enum | `today`, `week`, `overdue` |
| `search` | string | Matches title/description |
| `sort` | enum | `due_asc`, `created_desc`, `updated_desc`, `position_asc` |

Response `200`: array of task objects (same shape as board tasks plus `project` summary and `isOverdue`).

### `GET /api/v1/tasks/:taskId`

Protected. Returns full task detail.

Response `200`:

```json
{
  "id": "uuid",
  "workspaceId": "uuid",
  "projectId": "uuid",
  "title": "Finalize homepage wireframes",
  "description": "Prepare final wireframes for review.",
  "status": "in_progress",
  "priority": "high",
  "dueDate": "2026-12-18",
  "startDate": null,
  "position": 1,
  "isOverdue": false,
  "assignees": [],
  "labels": [],
  "createdBy": { "id": "uuid", "name": "Davit Grdzelishvili" },
  "completedAt": null,
  "createdAt": "2026-12-10T10:00:00.000Z",
  "updatedAt": "2026-12-18T09:00:00.000Z"
}
```

### `POST /api/v1/projects/:projectId/tasks`

Protected. Creates a task in a project. Workspace is inferred from the project.

Request body:

```json
{
  "title": "Research competitor websites",
  "description": "Review 5 competitor sites.",
  "status": "todo",
  "priority": "medium",
  "dueDate": "2026-12-18",
  "assigneeIds": ["uuid"],
  "labelIds": ["uuid"]
}
```

Validation: `title` 1–200 chars; `status` defaults `todo`; IDs must belong to the project's workspace; assignees must be workspace members.

Behavior: if `position` is omitted, append to the target column; write `task_created` and optional `task_assigned` activity.

Response `201`: full task object.

### `PATCH /api/v1/tasks/:taskId`

Protected. Updates task fields. Use this for edits that are not a board move.

Request body: any subset of create fields, excluding `projectId`.

Response `200`: full task object.

### `DELETE /api/v1/tasks/:taskId`

Protected. Requires workspace `owner`/`admin`, task creator, or project lead.

Response `204`. Normalizes remaining positions in the column.

### `PATCH /api/v1/tasks/:taskId/status`

Protected. Moves a task to another Kanban column and updates ordering.

Request body:

```json
{
  "status": "in_review",
  "position": 0
}
```

Behavior:

- Validate transition against allowed statuses.
- Recompute `position` values in source and destination columns.
- Set `completed_at` when moving to `done`; clear it when moving out.
- Write `task_completed` activity when moving to `done`.

Response `200`: updated task object.

### `PATCH /api/v1/tasks/:taskId/reorder`

Protected. Reorders a task within its current status column.

Request body:

```json
{
  "position": 2
}
```

Response `200`: updated task object. Out-of-range positions are clamped to the column length.

### `PUT /api/v1/tasks/:taskId/assignees`

Protected. Replaces the full assignee list.

Request body:

```json
{
  "assigneeIds": ["uuid", "uuid"]
}
```

Response `200`: task object with updated `assignees`. Writes `task_assigned` activity.

### `PUT /api/v1/tasks/:taskId/labels`

Protected. Replaces the full label list.

Request body:

```json
{
  "labelIds": ["uuid"]
}
```

Response `200`: task object with updated `labels`.

---

## 6. Labels

### `GET /api/v1/workspaces/:workspaceId/labels`

Protected, workspace-scoped. Lists label chips for filtering/card display.

Response `200`: array of `{ id, name, color, createdAt }`.

### `POST /api/v1/workspaces/:workspaceId/labels`

Protected. Requires `owner` or `admin`.

Request body:

```json
{
  "name": "Website",
  "color": "#4f5cf0"
}
```

Response `201`.

### `PATCH /api/v1/labels/:labelId`

Protected. Requires `owner` or `admin`.

Response `200`.

### `DELETE /api/v1/labels/:labelId`

Protected. Requires `owner` or `admin`.

Response `204`. Removes label from all tasks via cascade.

---

## 7. Comments

### `GET /api/v1/tasks/:taskId/comments`

Protected. Paginated, oldest first by default.

Query: `page`, `limit`, `sort=asc|desc`.

Response `200`: array of `{ id, author, body, createdAt, updatedAt }`.

### `POST /api/v1/tasks/:taskId/comments`

Protected.

Request body:

```json
{
  "body": "Wireframes are ready for review."
}
```

Response `201`: comment object.

### `PATCH /api/v1/comments/:commentId`

Protected. Only the author, workspace owner, or admin may edit.

Request body: `{ "body": "Updated comment." }`

Response `200`.

### `DELETE /api/v1/comments/:commentId`

Protected. Only the author, workspace owner, or admin may delete.

Response `204`.

---

## 8. Dashboard and reports

### `GET /api/v1/workspaces/:workspaceId/dashboard/summary`

Protected, workspace-scoped. Powers the four stat cards.

Response `200`:

```json
{
  "success": true,
  "data": {
    "totalProjects": 12,
    "tasksCompleted": 84,
    "teamMembers": 18,
    "overdueTasks": 6,
    "comparisons": null
  }
}
```

`comparisons` is `null` until historical snapshots exist. Do not invent percentage changes.

### `GET /api/v1/workspaces/:workspaceId/dashboard/project-progress`

Protected, workspace-scoped. Powers "Project progress".

Query: `limit` (default 4), `status`.

Response `200`: array of:

```json
{
  "id": "uuid",
  "name": "Website Redesign",
  "lead": { "id": "uuid", "name": "Sarah Chen" },
  "progress": 72,
  "completedTasks": 10,
  "totalTasks": 14
}
```

### `GET /api/v1/workspaces/:workspaceId/dashboard/my-tasks`

Protected, workspace-scoped. Alias for `GET /api/v1/workspaces/:workspaceId/tasks?assigneeId=me`, but optimized for the dashboard table.

Query: `due=today|week|overdue|all` (default `today`), `limit` (default 5).

Response `200`: array of task table rows:

```json
{
  "id": "uuid",
  "title": "Finalize homepage wireframes",
  "project": { "id": "uuid", "name": "Website Redesign" },
  "dueDate": "2026-12-18",
  "dueLabel": "Today",
  "assignees": [{ "id": "uuid", "name": "Sarah Chen", "avatarUrl": null }],
  "status": "in_progress"
}
```

### `GET /api/v1/workspaces/:workspaceId/dashboard/activity`

Protected, workspace-scoped. Powers "Recent activity".

Query: `page`, `limit` (default 5).

Response `200`: array of:

```json
{
  "id": "uuid",
  "actor": { "id": "uuid", "name": "Sarah Chen", "avatarUrl": null },
  "type": "task_completed",
  "description": "completed a task",
  "target": {
    "projectId": "uuid",
    "taskId": "uuid",
    "title": "Homepage wireframes"
  },
  "createdAt": "2026-12-18T09:58:00.000Z",
  "timeLabel": "2 min ago"
}
```

---

## 9. Search (global, optional for v1)

### `GET /api/v1/workspaces/:workspaceId/search`

Protected, workspace-scoped.

Query:

| Param | Type | Notes |
| --- | --- | --- |
| `q` | string | Required, min 1 char |
| `type` | enum | `all`, `projects`, `tasks`, `users` |

Response `200`: grouped arrays of projects, tasks, and users matching the query. Keep this endpoint optional until the search box in the header is wired.

---

## 10. Endpoint summary

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| GET | `/api/health` | No | Health check |
| POST | `/api/v1/auth/register` | No | Register + default workspace |
| POST | `/api/v1/auth/login` | No | Login |
| GET | `/api/v1/auth/me` | Yes | Current user |
| GET | `/api/v1/workspaces` | Yes | List workspaces |
| POST | `/api/v1/workspaces` | Yes | Create workspace |
| GET | `/api/v1/workspaces/:id` | Yes | Get workspace |
| PATCH | `/api/v1/workspaces/:id` | Yes | Update workspace |
| DELETE | `/api/v1/workspaces/:id` | Yes | Delete workspace |
| GET | `/api/v1/workspaces/:id/members` | Yes | List members |
| POST | `/api/v1/workspaces/:id/members` | Yes | Add member |
| PATCH | `/api/v1/workspaces/:id/members/:membershipId` | Yes | Change role |
| DELETE | `/api/v1/workspaces/:id/members/:membershipId` | Yes | Remove member |
| GET | `/api/v1/workspaces/:id/projects` | Yes | List projects |
| POST | `/api/v1/workspaces/:id/projects` | Yes | Create project |
| GET | `/api/v1/projects/:id` | Yes | Get project |
| PATCH | `/api/v1/projects/:id` | Yes | Update project |
| DELETE | `/api/v1/projects/:id` | Yes | Delete project |
| GET | `/api/v1/projects/:id/board` | Yes | Kanban board |
| GET | `/api/v1/workspaces/:id/tasks` | Yes | List/filter tasks |
| GET | `/api/v1/tasks/:id` | Yes | Get task |
| POST | `/api/v1/projects/:id/tasks` | Yes | Create task |
| PATCH | `/api/v1/tasks/:id` | Yes | Update task |
| DELETE | `/api/v1/tasks/:id` | Yes | Delete task |
| PATCH | `/api/v1/tasks/:id/status` | Yes | Move task |
| PATCH | `/api/v1/tasks/:id/reorder` | Yes | Reorder task |
| PUT | `/api/v1/tasks/:id/assignees` | Yes | Replace assignees |
| PUT | `/api/v1/tasks/:id/labels` | Yes | Replace labels |
| GET | `/api/v1/workspaces/:id/labels` | Yes | List labels |
| POST | `/api/v1/workspaces/:id/labels` | Yes | Create label |
| PATCH | `/api/v1/labels/:id` | Yes | Update label |
| DELETE | `/api/v1/labels/:id` | Yes | Delete label |
| GET | `/api/v1/tasks/:id/comments` | Yes | List comments |
| POST | `/api/v1/tasks/:id/comments` | Yes | Create comment |
| PATCH | `/api/v1/comments/:id` | Yes | Update comment |
| DELETE | `/api/v1/comments/:id` | Yes | Delete comment |
| GET | `/api/v1/workspaces/:id/dashboard/summary` | Yes | Stat cards |
| GET | `/api/v1/workspaces/:id/dashboard/project-progress` | Yes | Project progress |
| GET | `/api/v1/workspaces/:id/dashboard/my-tasks` | Yes | My tasks table |
| GET | `/api/v1/workspaces/:id/dashboard/activity` | Yes | Recent activity |
| GET | `/api/v1/workspaces/:id/search` | Yes | Global search |

## 11. Deferred endpoints

Do not implement in v1 unless requested:

- OAuth/social login, refresh tokens, password reset, email verification
- Notification list and unread state
- Workspace invitations with email delivery
- Timeline scheduling endpoints and dependency links
- File attachments
- Historical dashboard snapshots and advanced reports
- CORS preflight handling (frontend phase)
