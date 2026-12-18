# TaskFlow Glossary

Shared vocabulary for the API, database schema, and future frontend. Use these terms consistently in code, routes, and documentation.

## Core concepts

### User

A registered person who can log in, belong to workspaces, create projects/tasks, and be assigned work. Represented by `users`. The API never returns `password_hash`.

### Workspace

The top-level tenant and authorization boundary. The Figma design shows `Acme Studio` as the active workspace. Every project, task, label, and activity belongs to exactly one workspace. Users access workspaces through `workspace_members`.

### Workspace member

A user's membership in a workspace. Membership determines whether the user can see workspace data and which actions they can perform. Roles: `owner`, `admin`, `member`.

### Project

A container for related tasks. Shown in the sidebar, dashboard progress list, and Kanban board header. Examples from the design: `Website Redesign`, `Mobile App`, `Brand Identity`, `Marketing Campaign`. Represented by `projects`.

### Project lead

The user responsible for a project, shown as "Project lead: Sarah Chen" on the dashboard. Stored as `projects.lead_id`. Distinct from the workspace owner and task assignees.

### Task

A unit of work inside a project. Shown in the dashboard "My tasks" table and as a Kanban card. Represented by `tasks`.

### Assignee

A user assigned to a task. A task can have multiple assignees; the UI shows one avatar plus "+ 2" overflow. Stored in `task_assignees`.

### Label

A workspace-scoped category chip shown on Kanban cards: `Website`, `Design`, `Content`, `Research`, `Product`. Stored in `labels` and joined to tasks through `task_labels`. Do not confuse labels with priority.

### Comment

Text discussion attached to a task. Stored in `comments`.

### Activity

An audit-like feed event for recent updates ("Sarah Chen completed a task"). Stored in `activities` and rendered in the dashboard feed.

## Status vocabulary

### Project status

Health of a project, shown next to the project title on the board:

- `on_track` — healthy, green
- `at_risk` — needs attention, orange
- `off_track` — blocked/delayed
- `completed` — finished

### Task status / Kanban column

The four fixed columns from the board frame:

- `todo` — "To do"
- `in_progress` — "In progress"
- `in_review` — "In review"
- `done` — "Done"

"Overdue" is not a task status; it is derived from `due_date < today` while status is not `done`.

### Task priority

Internal importance filter: `low`, `medium`, `high`, `urgent`. Default is `medium`.

## Data and API terms

### Bearer token

JWT returned by register/login and sent as `Authorization: Bearer <token>` on protected routes.

### Workspace-scoped endpoint

An endpoint whose `:workspaceId` must match a workspace where the authenticated user is a member.

### Progress

Integer 0–100 shown as a project percentage. Derived from completed tasks when tasks exist; otherwise uses stored `projects.progress` for seed/prototype data.

### Position

Zero-based sort order of a task within its Kanban column. Recomputed after create, move, delete, and reorder.

### Response envelope

All API responses use `{ "success": true, "data": ... }` or `{ "success": false, "error": { ... } }`. Lists may include `meta` for pagination.

## Deferred terms

These appear in the design but are not implemented in v1:

- **Notification** — bell icon with unread dot
- **Timeline** — project view tab; no dependency/scheduling model yet
- **Member count** — shown on board header; v1 derives from workspace membership
- **Historical comparison** — "+12% vs last month"; requires snapshot data
